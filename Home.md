<div align="center">

<img src="images/icon.png" alt="HIDMaestro" width="128">

# HIDMaestro

**A user-mode virtual game controller platform for Windows**

HIDMaestro creates profile-driven virtual controllers without a kernel driver, an EV certificate, or a reboot cycle. DirectInput, XInput, SDL3, the W3C Gamepad API, and Microsoft GameInput all see the device identity and behavior the profile defines. Built on UMDF2 + xinputhid, the same architecture [Nefarius](https://nefarius.at/) used in [DsHidMini](https://github.com/nefarius/DsHidMini).

![Cross-API verification](images/screenshot-xbox-360-wired.png)

</div>

---

> **What this is.** A C# SDK and matching UMDF2 driver. Add the SDK to your app, call `HMContext.InstallDriver()` once, and `HMContext.CreateController(profile)` whenever you need a virtual gamepad. Replaces ViGEmBus and vJoy with one user-mode driver, 225 embedded profiles (126 deployable; each with an authored physical-layout block, 96 with full structured layouts and 30 marked `unspecified` rather than fabricated), runtime-built custom profiles, HID PID 1.0 force feedback, and live-swap teardown that does not leak PnP state.

> **What this is not.** A standalone app. There is no UI to drive HIDMaestro on its own &mdash; consumers like [PadForge](https://github.com/hifihedgehog/PadForge) wrap the SDK with their own input pipeline. If you want to use HIDMaestro through a UI, install PadForge.

---

## Getting started

The SDK quickstart, system requirements, and a 5-minute first-controller walkthrough.

| | Page | Description |
|:---:|------|-------------|
| &#x2B07; | [[Installation]] | Reference `HIDMaestro.Core.dll` from a [release ZIP](https://github.com/hifihedgehog/HIDMaestro/releases), or build from source via `scripts\build_all.cmd`. Driver install is self-bootstrapping: no EV certificate, no `bcdedit /set testsigning`, no manual signing. Windows 10/11 x64, .NET 10, admin required for `CreateController`. |
| &#x1F680; | [[Quickstart]] | The `example/SdkDemo` walkthrough: load the embedded profile catalog, install the driver, create a DualSense and an Xbox 360 Wired side by side, push input, capture rumble. Verifiable in `joy.cpl` and `scripts/verify.py` while it runs. |
| &#x1F4D6; | [[Glossary]] | XUSB, WinExInput, SWD, ContainerID, UpperFilter tripwire, &amp;IG_, Vx/Vy, mshidumdf, GIP. The terms that show up everywhere else in this wiki. |
| &#x1F4DA; | [[References]] | Authoritative sources for every load-bearing claim in this wiki: USB HID 1.11 + HID Usage Tables 1.5 + HID PID 1.0 specs, Microsoft Learn references for UMDF2 / SwDeviceCreate / pnputil, library source links (HIDAPI, SDL3, Chromium gamepad, vJoy reference descriptor), reverse-engineered material (Ghidra decomp under `docs/investigations/`), and HIDMaestro issues. |

---

## SDK reference

The public C# surface a consumer talks to. Every method, struct, and event documented in `HIDMaestro.Core.dll`.

| | Page | Description |
|:---:|------|-------------|
| &#x1F4DA; | [[SDK Reference]] | `HMContext` (driver lifecycle, profile catalog, controller allocation), `HMController` (input submit, output events, PID FFB publish), `HMProfile` (immutable identity + parsed descriptor layout), `HMGamepadState` (abstract input frame &mdash; sticks, triggers, buttons, hat). Every method with thread-safety, throw conditions, and example usage. |
| &#x1F527; | [[HID Descriptor Builder]] | `HidDescriptorBuilder` fluent API: `Gamepad()` / `Joystick()`, `AddStick("Left", 16)`, `AddTrigger("Right", 8)`, `AddButtons(N)`, `AddHat(positions)`, `AddPidFfbBlock()`. Why `AddTrigger` rejects non-byte-aligned bits, why `AddButtons` rounds up to a byte boundary instead of emitting Const padding, and why `AddPidFfbBlock` rejects a Gamepad TLC. |
| &#x223F; | [[Force Feedback]] | HID PID 1.0 round-trip: descriptor authoring with `AddPidFfbBlock`, the four shared-section reports (Pool 0x13, Block Load 0x12, State 0x14, Create Effect 0x11), driver-side EBI auto-allocation (mirrors vJoy's `Ffb_GetNextFreeEffect`), the four-feature pid.dll AV trap, and the canonical Set Effect &rarr; Set Constant Force &rarr; Effect Operation Start packet ordering. |
| &#x1F50A; | [[Output Passthrough]] | The 64-slot output ring buffer, `HMController.OutputReceived` (raw bytes), `HMController.OutputDecoded` (parsed-field events surfaced via the v1.3.5 `extendedOutputReport` JSON spec), `HMOutputEncoder.Encode` for the inverse direction, `HMOutputSource` decoding (HidOutput / HidFeature / XInput), seqlock semantics, and the 512 ms reader-stall threshold past which packets get overwritten. |
| &#x1F3F7; | [[OEM Name Override]] | `HMOemNameOverride.Set(vid, pid, label)` writes three registry locations transactionally so `joy.cpl` and DirectInput consumers show the label you want. Crash-safe via the pending-override hive at `HKLM\SOFTWARE\HIDMaestroOemOverrides`; orphan recovery on startup. |

---

## Profile system

Every controller HIDMaestro can emulate is a JSON file. 225 ship in the embedded catalog (126 deployable, the rest placeholders for future descriptor work). Each deployable profile carries an authored `layout` block declaring its physical kind: gamepad, joystick, flight_stick, hotas, wheel, pedals, shifter, handbrake, single_axis_accessory, arcade_stick, dance_pad, guitar, motion_wand, remote, controller_adapter, or unspecified. Runtime-built profiles authored via `HMProfileBuilder` work identically.

| | Page | Description |
|:---:|------|-------------|
| &#x1F4C2; | [[Profile System]] | `profiles/<vendor>/<slug>.json` schema and every field (`vid`, `pid`, `productString`, `descriptor`, `inputReportSize`, `triggerMode`, `connection`, `driverMode`, `buttonMap`, `axisMap`, `triggerButtons`, `nativeDescriptor`, `notes`, `extendedReport` / `extendedOutputReport` for vendor-blob layouts like Sony BT 0x31). The three runtime classifications (plain HID / non-xinputhid Xbox / xinputhid Xbox) and how `vid == 0x045E` plus `driverMode` determine which device-tree shape ships at `CreateController` time. 32 vendors, types, the field-type vocabulary for vendor blobs (`uint8-axis`, `hat-octant`, `button-mask`, `crc32-le`, etc.), and a verbatim Xbox 360 Wired profile dissection. |
| &#x1F500; | [[Custom Profiles]] | Three custom-profile patterns: clone-and-modify (DualSense + extra button), build-from-scratch (custom HOTAS with arbitrary VID/PID and 16-position hat), spoof (declare yourself a real device that isn't in the catalog). Walks through the `HMProfileBuilder` &rarr; `HidDescriptorBuilder` &rarr; `FromDescriptorBuilder` chain with concrete examples and a deep-dive on the `+1` Report ID byte trap. |
| &#x1F4E4; | [[Profile Extractor]] | The standalone WPF tool (`HIDMaestroProfileExtractor.exe`) that ships in every release ZIP. Calls `HMDeviceExtractor.Extract` against any connected HID device, reconstructs the descriptor from `HidD_GetPreparsedData` via the libusb/hidapi C# port, and emits a ready-to-deploy profile JSON. No admin required, no live input capture, no gameplay involvement. |
| &#x1F91D; | [[Contributing Profiles]] | The user-facing flow for submitting a profile. Run the extractor, copy or save the JSON, open the GitHub issue via the **Profile contribution** template. What the maintainer reviews (descriptor sanity, declared `inputReportSize`, BT vs USB connection inference, naming conventions). What goes into `notes`. The PR path for vendors who want to upstream their own catalog entries. |

---

## Architecture

Every layer of HIDMaestro from the C# SDK down to the kernel-side HID stack. Read these in order if you want the full picture.

| | Page | Description |
|:---:|------|-------------|
| &#x1F3D7;&#xFE0F; | [[Architecture Overview]] | The stack diagram: SDK &rarr; `hmswd.exe` &rarr; SwDeviceCreate &rarr; UMDF2 reflector (WUDFRd) &rarr; `mshidumdf` &rarr; `HIDMaestro.dll`. Per-controller WUDFHost via `UmdfHostProcessSharing = ProcessSharingDisabled`. The three architecture groups (plain HID, non-xinputhid Xbox, xinputhid Xbox) and which API each downstream consumer reads from. Mermaid diagram + per-component responsibilities. |
| &#x1F9E9; | [[UMDF2 Driver Internals]] | `driver.c` and `driver.h`. The IOCTL dispatch table (`IOCTL_UMDF_HID_GET_FEATURE`, `READ_REPORT`, `WRITE_REPORT`, `GET_INPUT_REPORT`), the device context layout, the seqno-gated worker thread that replaced the 1ms WdfTimer busy-poll, the `STATUS_NO_SUCH_DEVICE` "FFB not enabled" gate, the per-instance configuration via `HKLM\SOFTWARE\HIDMaestro\Controller<N>`. Why MsHidUmdf is the function driver and HIDMaestro.dll is the lower filter. |
| &#x1F517; | [[XUSB Companion]] | `companion.c` and `HMXInput.dll`. The 14-byte GIP-format buffer the SDK packs into shared memory and the companion unpacks into `IOCTL_XUSB_GET_STATE`. Async `IOCTL_XUSB_WAIT_FOR_INPUT` pump (29-byte response, `state[9]=0x00` magic). Why the System class is the right setup class (avoids XnaComposite duplicate-Gamepad classifier). The `xinputhid` UpperFilter tripwire that admits the System-class companion to WGI's XUSB dispatch path. |
| &#x1F46A; | [[SwDevice and PnP]] | The SWD migration story: pre-fix `SetupDiCreateDeviceInfoW` under ROOT triggered `xinput1_4!FUN_18000de2c`'s null-sentinel ContainerID branch and skipped XInput slot 0. Fix: explicit `pContainerId = {48494430-4D41-4553-5452-4F00...<idx>}` via `SwDeviceCreate`. The session-unique instance-ID suffix (per-process PID prefix + per-call atomic sequence) that bypasses Windows' sticky per-`(enumerator + suffix + ContainerId)` reuse-fast-path. Why `hmswd.exe` is a separate native binary (.NET P/Invoke incompatibility on Win11 26200). |
| &#x1F4E6; | [[Shared Memory Protocol]] | The three pagefile-backed sections per controller: `Global\HIDMaestroInput<N>` (278 bytes: SeqNo + DataSize + Data[256] + GipData[14]), `Global\HIDMaestroOutput<N>` (64-slot ring × 256-byte payload), `Global\HIDMaestroPidState<N>` (HID PID 1.0 wire-format mirror with `PidEnabled` gate and EBI free-list bitmap). Seqlock write protocol, named events for wake-up (`Global\HIDMaestroInputEvent<N>`), DACL allowing all users so unelevated WGI/GameInput can read input. |
| &#x1F310; | [[Cross-API Coverage]] | Per-API surface mechanics. **DirectInput**: 5 axes via Vx/Vy velocity-usage trick, no `STATUS_NOT_SUPPORTED` on PID Pool/Block Load. **XInput**: separate triggers, single-slot allocation, Guide button via `XInputGetStateEx`. **SDL3 / HIDAPI**: BTHLEDEVICE CompatibleIDs spoof, &amp;IG_ enumerator trick, RawInput fallback. **Browser Gamepad**: STANDARD_GAMEPAD layout, `put_Vibration` round-trip via XUSB companion or HID path. **WGI / GameInput**: ClassGuid pass-list + xinputhid UpperFilter tripwire, `GameInput\Devices` registry override for trigger axes. |
| &#x1F465; | [[Multi-Controller]] | Verified up to 6 mixed (2× Xbox Series BT + 2× Xbox 360 Wired + 2× DualSense). XInput's 4-slot cap applies only to Xbox-family profiles; non-Xbox profiles (DualSense, Switch Pro, wheels, sticks) run beyond 4 simultaneously. Per-controller WUDFHost (~8 MB, ~10 threads each) instead of one shared host. Friendly-name re-application after PnP settles (`HMContext.FinalizeNames`). Per-controller serial number (`HM-CTL-<index>`) for SDL3/HIDAPI bucketing. |
| &#x1F501; | [[Lifecycle and Teardown]] | The `SetupController` create path (3 wait budgets: HidChild 10s / DeviceStarted 5s / XInputSlotClaim 500ms post-v1.3.2), v1.3.1's SwD-first removal ordering (close handle &rarr; wait `CM_NOTIFY_ACTION_DEVICEINSTANCEREMOVED` &rarr; mop up surviving HID children), `DisposeControllersInParallel` and the suppress-orphan-sweep path, the per-process self-heal `RemoveAllVirtualControllers` on `InstallDriver`. Round-trip latencies by archetype: plain HID ~280 ms, Xbox 360 Wired ~350-850 ms, Xbox Series BT ~650-1100 ms. |

---

## Build and operations

| | Page | Description |
|:---:|------|-------------|
| &#x1F510; | [[Driver Install and Signing]] | The embedded payload (`HIDMaestro.dll`, `HMXInput.dll`, both INFs, `hmswd.exe`, `signtool.exe`, `Inf2Cat.exe`, the Microsoft hardware-workflow catalog DLLs) extracted to `%TEMP%` on first run. Self-signed certificate generation via .NET `CertificateRequest`, install to Root + TrustedPublisher, `Inf2Cat` catalog generation, Authenticode signing, `pnputil /add-driver`. Idempotent &mdash; `IsDriverInstalled` checks the manifest hash so repeat calls no-op. The proactive ghost sweep that runs FIRST so a stale INF can't pin the install. |
| &#x1F528; | [[Build and Release]] | The two-phase build: phase 1 compiles native (driver.c &rarr; `HIDMaestro.dll`, companion.c &rarr; `HMXInput.dll`, hmswd.c &rarr; `hmswd.exe`) via `scripts\build.cmd` + `scripts\build_companion.cmd`. Phase 2 runs `dotnet build` twice on `HIDMaestro.Core.csproj` so the freshly stamped INFs and binaries get embedded as resources. INF version stamping (`scripts\stamp_inf.ps1` produces `1.x.y.HHmm` so pnputil never collides with a prior DriverStore directory). The release recipe: bump `Directory.Build.props`, run `pre-tag-validate.cmd`, tag, build, ship the ZIP with `HIDMaestroProfileExtractor/` included. |
| &#x2705; | [[Testing and Verification]] | `scripts/verify.py` cross-API validation (XInput slot count, DirectInput axes, HIDAPI bus type, browser STANDARD_GAMEPAD layout, WGI presence). `test/regression/swap_regression.ps1` &mdash; the 41-scenario battery covering single create, alternating swap, multi-controller, force-kill recovery, custom profiles, PID FFB round-trip, the Xbox 360 d-pad XInput regression, the v1.3.4 hat-resolution encoder, and the v1.3.5 Sony BT Report 0x31 vendor-blob input + output round-trip. Event-driven harness (`[ACK]`-on-stdout, no fixed sleeps). Validated 41/41 PASS on the Ryzen-class fixture. The Intel Atom Z8350 fixture runs the same battery as the slow-hardware gate. |
| &#x2753; | [[Troubleshooting]] | Driver install fails ("device(s) using INF"), virtual not in `joy.cpl`, XInput slot 1 skipped, only 4 controllers in browser, rumble not reaching consumer, PID FFB not enabling, `hmswd.exe` returns `E_FAIL`, subsequent same-boot run produces empty-shell devnodes, WUDFHost CPU saturation. Symptom &rarr; cause &rarr; fix table. |

---

<div align="center">

Built on UMDF2, mshidumdf, xinputhid, .NET 10, and self-signed certificates. MIT licensed.

[GitHub](https://github.com/hifihedgehog/HIDMaestro) &middot; [Releases](https://github.com/hifihedgehog/HIDMaestro/releases) &middot; [Profile contribution](https://github.com/hifihedgehog/HIDMaestro/issues/new?template=profile-contribution.yml) &middot; [DsHidMini](https://github.com/nefarius/DsHidMini) (the architectural ancestor)

</div>
