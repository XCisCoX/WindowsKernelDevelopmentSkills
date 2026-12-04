---
name: wk-minifilter-basics
description: Use when filtering file I/O with the Filter Manager (antivirus, EDR, anti-ransomware, file auditing), when FltRegisterFilter or FltStartFiltering fails, when choosing an altitude or load order group, when deciding between FLT_PREOP_COMPLETE / SUCCESS / SUCCESS_WITH_CALLBACK / PENDING, when FltGetFileNameInformation returns STATUS_FLT_INVALID_NAME_REQUEST or deadlocks, or when wiring a user-mode communication port to a minifilter. Covers the registration and lifecycle model, callback-data and pre/post semantics, altitude placement, instance setup, name querying rules, and the communication port contract.
---

# Minifilter basics: registering callbacks with the Filter Manager instead of owning a device stack

A minifilter is a kernel driver that registers per-operation callbacks with the Filter Manager (`fltmgr.sys`) and lets the Filter Manager place it in the file I/O path. You never create a device object for filtering, never attach to a volume stack, and never forward IRPs. You register an operation table once and the Filter Manager calls you before and after the underlying file system processes each I/O.

## When to use

- Building any file-system filtering product: antivirus on-access scan, EDR file telemetry, anti-ransomware protection, audit logging, transparent encryption.
- `FltRegisterFilter` fails at load time, or the driver loads but never receives callbacks.
- Choosing an altitude and load order group, or arguing with another vendor's filter about ordering.
- Deciding what a pre-operation callback should return (`FLT_PREOP_COMPLETE` vs `FLT_PREOP_SUCCESS_WITH_CALLBACK` vs `FLT_PREOP_PENDING`).
- `FltGetFileNameInformation` returns `STATUS_FLT_INVALID_NAME_REQUEST`, returns a surprising name, or hangs.
- A user-mode service must talk to the filter (commands, scan results, verdict queries).
- Do not use for: intercepting object handle opens on processes and threads (`wk-object-callbacks`); watching registry changes from kernel mode (registry operations callbacks, a sibling skill); legacy sfilter-style device attachment (`wk-irp-basics`, deprecated model); designing the IOCTL surface of a control device (`wk-ioctl-design`); the IRQL rules that dominate minifilter callbacks (`wk-irql`).

## Prerequisites and related skills

- Kernel C with `<fltkernel.h>`; WDK 10 targeting Windows 7 or later. The Filter Manager is in-box since Windows Vista; on Windows XP it exists only after the filter rollup, so treat Vista as the floor.
- You must be comfortable with IRQL discipline: most pre/post callbacks run at `PASSIVE_LEVEL` inside an arbitrary worker thread, but fast I/O and synchronous post paths can run at `APC_LEVEL` or `DISPATCH_LEVEL` (`wk-irql`).
- Sibling skills: `wk-driver-anatomy` (where `DriverEntry` and unload fit), `wk-driver-build-deploy` (INF, signing, `fltmc` install), `wk-kernel-memory-pools` (pool flags for per-stream context), `wk-irql` (the contract every callback obeys), `wk-object-callbacks` (the non-file counterpart), `wk-kernel-debugging` (`!fltkd` filter/instance dumps), `wk-crash-dump-analysis` (reading the resulting dumps).

## Mental model

The I/O Manager hands every file I/O to the file system. The Filter Manager interposes itself once per volume (via its own attached device objects) and then walks a **height-ordered list of registered minifilters**, calling each one's pre-callback top-down and post-callback bottom-up. Your driver is a table of function pointers plus metadata; the Filter Manager owns the stack, the ordering, and the dispatch mechanics.

```text
  user mode:  CreateFile("report.docx")
      |
  I/O Manager  ->  volume device stack
      |
  Filter Manager (fltmgr.sys)   -- one attach per volume
      |
  walks altitude-sorted minifilter instance list for that volume:
      |   pre-op:  AV(320100) -> EDR(328000) -> scanner(320900) ...
      |             (each may COMPLETE, or pass down)
      v
  file system (NTFS) processes the request
      |
  post-op: scanner <- EDR <- AV   (reverse order, usually a worker thread)
```

Four consequences follow directly from that picture.

1. **Altitude is your identity in the ordering.** The Filter Manager sorts instances by the altitude string in your INF (a numeric value written as a decimal string). Higher altitude = called later in pre-op and earlier in post-op. Pick the official FSFilter range that matches your product class; a self-invented number invites conflicts.
2. **One driver, many instances.** Registration happens once per driver; the Filter Manager then creates one **instance** per volume where your `InstanceSetup` callback accepts it. Per-volume state belongs to an instance context, not to globals.
3. **You see callback data, not IRPs.** Every operation arrives as `FLT_CALLBACK_DATA` with a `FLT_PARAMETERS` union. Modify parameters only through documented helpers and mark the data dirty; never assume an IRP layout.
4. **The Filter Manager threads post-ops for you.** Unless you request synchronous completion, your post-callback runs in a Filter Manager worker thread at `<= DISPATCH_LEVEL` with no relation to the original caller's thread. Anything you must do in the original context needs `FLT_PREOP_SYNCHRONOUS` (subject to strict restrictions) or `FltDoCompletionProcessingWhenComplete`.

### Altitude load order groups (official FSFilter ranges)

| Load order group | Altitude range | Typical products |
|---|---|---|
| `FSFilter Activity Monitor` | 36000 – 38999 | Auditing, telemetry |
| `FSFilter Content Screener` | 100000 – 109999 | DLP content inspection |
| `FSFilter Compression` | 120000 – 129999 | Compression filters |
| `FSFilter Replication` | 140000 – 149999 | Sync/replication engines |
| `FSFilter Encryption` | 170000 – 179999 | Transparent encryption |
| `FSFilter HSM` | 180000 – 189999 | Hierarchical storage |
| `FSFilter Anti-Virus` | 320000 – 329999 | AV/EDR on-access scan, anti-ransomware |
| `FSFilter Undocumented use` | everything else | Reserved for Microsoft; do not self-assign |

Rule: take the group that matches what the driver **does**, then take a specific altitude inside that range from Microsoft (vendors request distinct altitudes to avoid collisions). Never reuse another vendor's number: two filters at the same altitude on one volume is an installation failure, not a tie-break.

## Key APIs and structures

| API / structure | Purpose | Notes |
|---|---|---|
| `FltRegisterFilter` | Register `FLT_REGISTRATION` with the Filter Manager | Call once from `DriverEntry`; fails with `STATUS_OBJECT_NAME_COLLISION` on an altitude clash |
| `FltStartFiltering` | Begin receiving I/O for all instances | Call after successful registration; callbacks can arrive before it returns |
| `FltUnregisterFilter` | Deregister on unload | Only after all pending post-ops drained; filter may not unload until then |
| `FLT_REGISTRATION` | Per-driver table: size, version, flags, `InstanceSetup/Teardown`, operation array, context cleanup | `Size == sizeof(FLT_REGISTRATION)` or registration fails |
| `FLT_OPERATION_REGISTRATION` | Array of `{MajorFunction, PreCallback, PostCallback}` | Terminated by an entry with `MajorFunction == 0`; `IRP_MJ_OPERATION_END` sentinel |
| `FLT_CALLBACK_DATA` | One I/O operation: flags, `IoStatus`, `FLT_PARAMETERS` | `FLT_IS_IRP_OPERATION` / `_FASTIO_OPERATION` / `_FS_FILTER_OPERATION` tell the transport |
| `FLT_PARAMETERS` | Union of per-operation parameters | Pre-create: `SecurityContext`, `Options`, `FileAttributes`, `ShareAccess`, `DesiredAccess`; must call `FltSetCallbackDataDirty` after mutating |
| `FltGetFileNameInformation` | Query opened/normalized names | Pre-create cannot normalize; see the name rules below |
| `FltGetVolumeProperties` / `FltGetInstancesOnVolume` | Instance setup decisions | Used inside `InstanceSetup` to accept or reject a volume |
| `FltCreateCommunicationPort` | Kernel-side endpoint `\??\Name` for user-mode clients | Pairs with connect/disconnect/message callbacks; `FilterConnectCommunicationPort` on user side |
| `FltCloseClientPort` / `FltCloseCommunicationPort` | Tear down ports on unload | Close client ports before unregistering the filter |
| `fltmc` | User-mode control: `filters`, `instances`, `volumes`, `attach`, `detach`, `load`, `unload` | First tool for every "why is my filter not attached" question |

### Pre-operation return values

| Return | Meaning | When |
|---|---|---|
| `FLT_PREOP_SUCCESS` | No post-op; operation proceeds | Read-only observation with no post work |
| `FLT_PREOP_SUCCESS_WITH_CALLBACK` | Want the post-op | Scan-on-open results, status capture |
| `FLT_PREOP_COMPLETE` | You finish the operation now | Deny: set `CallbackData->IoStatus.Status` (e.g. `STATUS_ACCESS_DENIED`), return complete |
| `FLT_PREOP_PENDING` | You will finish it later asynchronously | Queue to a worker; must eventually call `FltCompletePendedPreOperation` |
| `FLT_PREOP_DISALLOW_FASTIO` | Force the fast I/O path to fail into IRP path | You need IRP semantics for this operation |
| `FLT_PREOP_SYNCHRONOUS` | Post-op on the caller's thread, at `<= APC_LEVEL` | You need the original context; only legal for a restricted set (not paging I/O, not `IRP_MJ_CREATE` on certain paths), blocks the caller until post completes |

### Post-operation return values

| Return | Meaning |
|---|---|
| `FLT_POSTOP_FINISHED_PROCESSING` | Done; Filter Manager continues completion |
| `FLT_POSTOP_MORE_PROCESSING_REQUIRED` | You pended the completion (paired with `FltCompletePendedPostOperation`) |

### Which operations to register

| `IRP_MJ_*` | Pre / post | Why |
|---|---|---|
| `CREATE` | yes / yes | Opens: first legal name query point for `opened` names; scan-on-open verdicts |
| `READ` / `WRITE` | yes / yes | Content access; the post-write capture point |
| `SET_INFORMATION` | yes / yes | Rename, delete (`FileDispositionInformation`), attribute changes |
| `CLEANUP` | yes / yes | Last handle closed: final name is available, flush decisions |
| `QUERY_INFORMATION` / `DIRECTORY_CONTROL` | optional | Only if the product inspects listings |
| `NETWORK_QUERY_OPEN` / `FASTIO` classes | usually skip | Use `FLT_PREOP_DISALLOW_FASTIO` instead of handling them |

Start minimal: `CREATE`, `READ`, `WRITE`, `SET_INFORMATION`, `CLEANUP` cover AV/EDR needs. Every callback you register is filter-wide overhead; add operations when the design needs them.

## Name queries: the rule that causes the most deadlocks

`FltGetFileNameInformation` has hard context rules:

| Call site | `FLT_FILE_NAME_OPENED` | `FLT_FILE_NAME_NORMALIZED` | Notes |
|---|---|---|---|
| pre-`CREATE` | yes | **no** (`STATUS_FLT_INVALID_NAME_REQUEST`) | The file is not open yet; short-name resolution is impossible |
| pre/post on most ops | yes | yes | May require file system round-trips (`FLT_FILE_NAME_QUERY_DEFAULT`) |
| paging I/O | **no** | **no** | Never query names on paging I/O; check `FLT_IS_FS_FILTER_OPERATION` and paging flags first |
| post-`CLEANUP` | yes | yes | The canonical "log the final path" point |

Two disciplines follow. First, guard every name query: `if (FLT_IS_IRP_OPERATION(Data) && !FlagOn(Data->Iopb->IrpFlags, IRP_PAGING_IO))` before calling, wrapped in `__try` because the name path can fault user-derived data. Second, prefer opening names (`OPENED`) for verdicts keyed to what the caller asked for, and take `NORMALIZED` in post-create or cleanup when you need a canonical path for reporting. Querying normalized names in pre-create is the single most common minifilter bug: it fails, or worse, it deadlocks against the very file system operation you are inside.

## Failure modes and diagnosis

| Symptom | Likely cause | Fix / first command |
|---|---|---|
| `FltRegisterFilter` returns `STATUS_OBJECT_NAME_COLLISION` | Altitude already taken on some volume | Pick your assigned altitude; `fltmc instances` to see occupants |
| Driver loads, `fltmc filters` does not list it | INF altitude/service misconfig, or registration failed before `FltStartFiltering` | Check `Event Viewer` Setup log, then `fltmc load <service>`; verify the INF `ServiceType` is `2` (file system) with the `FSFilter` group |
| `STATUS_FLT_INVALID_NAME_REQUEST` in logs | Normalized name query in pre-create or paging I/O | Move the query to post-create/cleanup or use `OPENED` names |
| Deadlock inside `FltGetFileNameInformation` on create | Name query forces file system recursion on the same file | Do not normalize in pre-create; cache from post-create |
| Bugcheck in post-op on a freed structure | Filter Manager worker thread touched per-request state freed in pre-op | Keep per-request state in `FltAllocateContext` contexts, never in stack-lifetime structures |
| `0xC4` verifier violation naming `FltMgr` checks | Verifier caught a callback-contract break (dirty data not marked, invalid completion) | `verifier /standard /driver yourdrv.sys`, reboot, rerun |
| User client `FilterSendMessage` hangs | Connect callback did not reference the client port, or message callback returned without completing | Check `FltCreateCommunicationPort` callback pair; `!fltkd.port <addr>` |
| Filter never sees removable-USB traffic | `InstanceSetup` rejected the volume, or volume is FAT with fast I/O bypass | Log decisions in `InstanceSetup`; `fltmc instances` per volume |
| Random `0x7A`/`0xF5` under disk stress | State saved across pre/post without context, or paging I/O touched | Enable special pool and verifier; audit paging-I/O guards |
| Two products fight: file blocked only when both loaded | Altitude ordering surprise vs another vendor | `fltmc instances` ordering; document and request altitude adjustment |

## Safety and correctness checklist

- [ ] `FLT_REGISTRATION.Size` is `sizeof(FLT_REGISTRATION)` and `Version` is `FLT_MAJOR_VERSION`/`FLT_MINOR_VERSION` from the build-time headers.
- [ ] The operation array ends with an entry whose `MajorFunction` is `IRP_MJ_OPERATION_END`.
- [ ] Every pre-op that denies sets `CallbackData->IoStatus.Status` **and** calls `FltSetCallbackDataDirty` if it mutated parameters, then returns `FLT_PREOP_COMPLETE`.
- [ ] No name query without the paging-I/O and fast-I/O guards; no normalized query in pre-create.
- [ ] Per-request state lives in filter/instance/stream/stream-handle contexts (`FltAllocateContext`, `FltSetCallbackDataDirty` on context-bearing operations), never across pre/post in stack memory.
- [ ] Post-op never assumes the pre-op thread, process, or IRQL; nothing in post-op waits indefinitely.
- [ ] `InstanceSetup` rejects volumes it cannot handle (network volumes without name support, read-only media) instead of failing later.
- [ ] Unload path: `FltCloseCommunicationPort`, close all client ports, drain pending post-ops, then `FltUnregisterFilter`; `DriverEntry` failure path unregisters a half-registered filter.
- [ ] Denials return a status the caller understands (`STATUS_ACCESS_DENIED`, or `STATUS_VIRUS_INFECTED`-class AV codes only when the client maps them); never `STATUS_SUCCESS` with no completion.
- [ ] Verifier (standard + Filter Manager checks) enabled for every test run.

## Verification

1. Build and install on a test VM (`wk-driver-build-deploy`); confirm `fltmc filters` lists the filter with your altitude and `fltmc instances` shows one instance per expected volume.
2. `fltmc detach <filter> C:` then `fltmc attach <filter> C:`; every attach/detach cycle must produce clean events and no bugcheck.
3. Run the user client over the communication port: connect, exchange one command and one notification, disconnect. Repeat with the client killed mid-request; the next connect must succeed (port state not poisoned).
4. Negative test the deny path: `CREATE` on the protected extension must fail with the chosen status from a plain `type > file` command and from a service opening the same file, at least once with the file already open (share-conflict interplay).
5. Stress: parallel builds (`msbuild /m`) plus file copies on the protected volume for 10 minutes under Driver Verifier (standard + special pool on the filter) — zero bugchecks, zero verifier violations, memory in `!fltkd` steady (no context leak).
6. Name correctness: log opened vs normalized names for create/cleanup on short-name (8.3) and junction paths; normalized output must resolve the real target, and no query may appear in paging I/O.
