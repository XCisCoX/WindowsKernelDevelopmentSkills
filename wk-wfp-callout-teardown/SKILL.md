---
name: wk-wfp-callout-teardown
description: Use when a WFP callout driver must unregister its callouts at DriverUnload, when FwpsCalloutUnregisterById0 returns STATUS_DEVICE_BUSY, when unload bugchecks inside fwpkclnt or msrpc on Win7 x86, or when a callout's classifyFn must be safely drained before the image is unloaded.
---

# Unloading a WFP callout driver without bugchecking

DriverUnload does not cancel unloading. When it returns, the loader frees the image no matter
what is still registered, so every WFP object the driver created becomes a dangling pointer into
freed code. A teardown that gives up halfway converts a clean stop into a bugcheck on the next
packet — the worst kind of failure to diagnose, because the faulting address is long gone by the
time a dump is written.

This skill covers the teardown order that survives real traffic, the STATUS_DEVICE_BUSY retry
loop, and a Win7 x86 fwpkclnt defect that turns a documented API sequence into a 0x7E bugcheck.

## When to use

- A WFP callout driver stops cleanly when idle but bugchecks at unload under load.
- `FwpsCalloutUnregisterById0` returns `STATUS_DEVICE_BUSY` and the unload path must wait.
- A stop code lands inside `fwpkclnt.sys` or `msrpc.sys` while the driver's own frames are
  shredded in the dump.
- You are reviewing a teardown path that mixes `Fwpm*` engine objects with `Fwps*` runtime
  callout objects.

Sibling skills: `wk-wfp-basics` and `wk-wfp-callouts` for registration and layer choice;
`wk-kernel-debugging` for breaking in on a live target; `wk-crash-dump-analysis` for the
post-mortem side.

## The invariants

1. **DriverUnload returning means the image dies.** Never structure the teardown as
   "unregister or give up and leave objects for reboot" — the kernel will free the image and
   the surviving callout becomes a pointer into freed code. Either finish the teardown or the
   machine pays later.
2. **Classify callbacks may still be running on other CPUs.** `FwpsCalloutUnregisterById0`
   returns `STATUS_DEVICE_BUSY` while a `classifyFn` invocation is in flight. Freeing anything
   a classify touches (event buffers, lookasides, contexts) before all callouts are unregistered
   is a use-after-free.
3. **Delete filters before unregistering callouts.** Filters route traffic into callouts;
   `FwpmFilterDeleteById0` stops new classify dispatches, which is what lets the unregister
   succeed instead of looping on DEVICE_BUSY forever.

## The teardown order that works

```c
// DriverUnload — order matters at every step
InterlockedExchange(&g_unloading, 1);   // block re-entry from classify first
g.enabled = 0;

// 1. Remove the filters so no new classify is dispatched.
if (g.filterV4Id) FwpmFilterDeleteById0(g.engine, g.filterV4Id);
if (g.filterV6Id) FwpmFilterDeleteById0(g.engine, g.filterV6Id);
g.filterV4Id = g.filterV6Id = 0;

// 2. Tear down ENGINE-side objects and close the session BEFORE
//    FwpsCalloutUnregisterById0 (see the Win7 x86 defect below).
FwpmCalloutDeleteByKey0(g.engine, &G_CALLOUT_V4);
FwpmCalloutDeleteByKey0(g.engine, &G_CALLOUT_V6);
FwpmSubLayerDeleteByKey0(g.engine, &G_SUBLAYER);
FwpmProviderDeleteByKey0(g.engine, &G_PROVIDER);
FwpmEngineClose0(g.engine);
g.engine = NULL;

// 3. Unregister the kernel callouts last, with a bounded busy-drain.
NTSTATUS st4 = UnregisterCalloutWait(g.calloutV4Id);
NTSTATUS st6 = UnregisterCalloutWait(g.calloutV6Id);
g.calloutV4Id = g.calloutV6Id = 0;

// 4. Only now free buffers the classify callback touches, then device/symlink.
ExFreePoolWithTag(g.events, TAG);
if (g_symLinkCreated) IoDeleteSymbolicLink(&g_symLinkName);
if (drv->DeviceObject) IoDeleteDevice(drv->DeviceObject);
```

```c
// STATUS_DEVICE_BUSY drain: bounded retry, never give up the teardown
static NTSTATUS UnregisterCalloutWait(UINT32 calloutId)
{
    if (!calloutId) return STATUS_SUCCESS;
    for (int i = 0; i < 3000; ++i)            // up to ~30 s at 10 ms
    {
        NTSTATUS st = FwpsCalloutUnregisterById0(calloutId);
        if (NT_SUCCESS(st) || st == STATUS_NOT_FOUND) return STATUS_SUCCESS;
        if (st != STATUS_DEVICE_BUSY) return st;
        LARGE_INTEGER d = { .QuadPart = -100000 };   // 10 ms, relative
        KeDelayExecutionThread(KernelMode, FALSE, &d);
    }
    return STATUS_DEVICE_BUSY;   // caller continues teardown anyway
}
```

`FwpmFilterDeleteById0` takes the engine handle plus the `UINT64` filter id returned by
`FwpmFilterAdd0`.

## The Win7 x86 fwpkclnt defect: order changes the crash

**Symptom.** A callout driver unloads cleanly when idle but 0x7E-bugchecks at unload with
`C0000005`. The faulting EIP sits inside `fwpkclnt.sys` (Win7 SP1 RTM file, timestamp
2010-11-20, `7601.17514` base on x86), and the dump's context and trap frames are corrupted, so
`!analyze` points nowhere useful.

**Faulting instruction.** A real fwpkclnt helper, not a wild jump:

```
mov  ecx,[ebp+8]       ; the argument
xor  eax,eax
cmp  [ecx+24h],eax     ; faults when the argument is NULL
setne al
ret  4
```

**Mechanism.** `FwpsCalloutUnregisterById0` performs a synchronous RPC to the BFE service over
ALPC (`msrpc!NdrClientCall2` → `ZwAlpcSendWaitReceivePort` → `nt!AlpcpProcessSynchronousRequest`)
while the caller runs on an `ExpWorkerThread` (the `IopLoadUnloadDriver` work item thread). On
this file revision the post-RPC validation receives a NULL object pointer and dereferences it.
Calling the engine-side teardown first — deleting the `Fwpm*` callout objects, sublayer,
provider and closing the engine session — removes that RPC round trip from the unregister path
and the bugcheck disappears.

**Fix.** Reorder: engine-side objects and `FwpmEngineClose0` **before**
`FwpsCalloutUnregisterById0`. Verified on Win7 7601 x86: previously the unload bugchecked on
effectively every stop; after the reorder, eight consecutive start/stop cycles (three with live
traffic) completed with zero bugchecks and zero new minidumps.

**The debugging chain that found it** (see `wk-kernel-debugging` for the live-attach details):

- The stop code was `0x7E` whose EIP, translated to an RVA, was identical across every dump —
  but the context and trap frames were garbage in all of them.
- Live kernel debug with `ba e1 nt!ExWorkerQueue+0x3e` (the NX data page the crash EIP always
  pointed at) caught the transfer **before** it executed, with the stack still intact.
- Per-call-site breakpoints along the teardown (`bp <addr> ".printf \"<TAG>\\n\"; gc"` from a
  script) bisected which call died: filters deleted, then the first unregister, and the V6 site
  never reached.
- x86 calling conventions were verified by disassembling every callback epilogue — remember a
  `UINT64` argument occupies **two** stack slots, so a 7-parameter WFP classify with one
  `UINT64 flowContext` correctly ends in `ret 0x20`, and a 2-parameter dispatch in `ret 8`.

## Pitfalls

- **Zeroing state before the wait finishes.** Clearing `g.calloutXId` before
  `UnregisterCalloutWait` returns makes a later retry read 0 and silently skip registration
  cleanup; zero only after the wait returns.
- **Unbounded BUSY loops without logging.** If the loop can spin 30 s, print the status once per
  exit path; otherwise the unload looks hung and nobody can tell busy from broken.
- **Deleting the device object while callouts reference it.** `FwpsCalloutRegister1` binds the
  callout to a device object; `IoDeleteDevice` must come after every unregister returned.
- **Trusting a dump whose context record is garbage.** `0x7E` with corrupted `.cxr`/trap frames
  means the bugcheck thread's stack was already destroyed — go live, not post-mortem.
