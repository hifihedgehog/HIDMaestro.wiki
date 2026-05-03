# References

Authoritative sources for every load-bearing claim in this wiki. Each entry covers a specific topic plus the wiki pages that cite it. Group order is rough import order: HID spec first (foundational), then Windows internals, then library source code, then internal HIDMaestro investigations.

If a wiki page makes a claim that isn't backed by something here, it falls into one of three buckets: (a) author-empirical, validated by the regression battery in `test/regression/swap_regression.ps1`; (b) directly traceable to HIDMaestro's own source under [github.com/hifihedgehog/HIDMaestro](https://github.com/hifihedgehog/HIDMaestro); (c) Ghidra decomp from this project's investigations, archived under [`docs/investigations/`](https://github.com/hifihedgehog/HIDMaestro/tree/master/docs/investigations).

---

## HID specification

The USB-IF specifications are the canonical source for every byte-layout, descriptor-item, and usage-code claim.

- **USB HID 1.11 specification** &mdash; [usb.org/sites/default/files/hid1_11.pdf](https://www.usb.org/sites/default/files/hid1_11.pdf). Defines report descriptors, input/output/feature reports, the Item Format encoding (used by `HidDescriptorBuilder.AddRaw`), and `HidD_GetPreparsedData` semantics. Backs every byte-level descriptor claim in [[HID Descriptor Builder]] and [[Profile System]].

- **USB HID Usage Tables 1.5** &mdash; [usb.org/sites/default/files/hut1_5.pdf](https://www.usb.org/sites/default/files/hut1_5.pdf). Defines the Generic Desktop Page (Usage Page 0x01), where:
  - 0x30 X, 0x31 Y, 0x32 Z, 0x33 Rx, 0x34 Ry, 0x35 Rz, 0x39 Hat Switch
  - **0x40 Vx, 0x41 Vy** &mdash; the velocity usages used in [[Cross-API Coverage#directinput]] for the separate-trigger trick.
  - 0x04 Joystick, 0x05 Game Pad &mdash; the application TLCs used by `HidDescriptorBuilder.Joystick()` / `Gamepad()`.

- **HID Physical Interface Device (PID) 1.0** &mdash; [usb.org/sites/default/files/pid1_01.pdf](https://www.usb.org/sites/default/files/pid1_01.pdf). Defines Report IDs 0x11 Create New Effect, 0x12 Block Load, 0x13 PID Pool, 0x14 PID State, 0x1A Effect Operation, 0x1B Block Free, 0x1C Device Control, 0x1D Device Gain. Backs [[Force Feedback]] section by section.

- **HID Physical Interface Device Usage Tables** (in PID 1.0 §5) &mdash; defines the Physical Interface Device usage page (0x0F) and every effect-type code referenced by `HidDescriptorBuilder.AddPidFfbBlock`'s emitted bytes.

---

## Microsoft Windows driver framework

- **Windows User-Mode Driver Framework (UMDF) 2** &mdash; [learn.microsoft.com/en-us/windows-hardware/drivers/wdf/getting-started-with-umdf-version-2](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/getting-started-with-umdf-version-2). Defines the framework HIDMaestro.dll runs under: `EvtIoDeviceControl`, `WDFDEVICE` lifetime, queue dispatch policies, the WUDFRd reflector model. Backs [[UMDF2 Driver Internals]] and [[Architecture Overview]].

- **`UmdfHostProcessSharing` directive** &mdash; [learn.microsoft.com/en-us/windows-hardware/drivers/wdf/wdf-directives](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/wdf-directives) (the WDF Section reference). Documents `ProcessSharingEnabled` (default) vs `ProcessSharingDisabled` (HIDMaestro's choice). Backs the per-instance WUDFHost claim in [[Architecture Overview]] and [[Multi-Controller]].

- **`mshidumdf.sys` Windows-shipped HID minidriver** &mdash; [learn.microsoft.com/en-us/windows-hardware/drivers/hid/](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/). The kernel-mode HID minidriver proxy that hosts UMDF2 HID drivers. The vhidmini2 sample (the direct ancestor of HIDMaestro.dll's pattern) lives in [github.com/microsoft/Windows-driver-samples/tree/main/hid/vhidmini2](https://github.com/microsoft/Windows-driver-samples/tree/main/hid/vhidmini2).

- **`SwDeviceCreate` (cfgmgr32)** &mdash; [learn.microsoft.com/en-us/windows/win32/api/swdevice/nf-swdevice-swdevicecreate](https://learn.microsoft.com/en-us/windows/win32/api/swdevice/nf-swdevice-swdevicecreate). The `pContainerId` parameter is the linchpin of the slot-1-skip fix in [[SwDevice and PnP]]. The `SWDeviceLifetimeParentPresent` lifetime flag and the only-documented-teardown-path are described in the same Microsoft Learn topic.

- **`SetupDiCreateDeviceInfoW`** &mdash; [learn.microsoft.com/en-us/windows/win32/api/setupapi/nf-setupapi-setupdicreatedeviceinfow](https://learn.microsoft.com/en-us/windows/win32/api/setupapi/nf-setupapi-setupdicreatedeviceinfow). The older device-creation API used by HIDMaestro for plain HID profiles. Does NOT expose ContainerID assignment (the gap that forced the SwDevice migration).

- **`DEVPKEY_Device_ContainerId`** &mdash; [learn.microsoft.com/en-us/windows-hardware/drivers/install/devpkey-device-containerid](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/devpkey-device-containerid). Defines the GUID that groups multiple devnodes as one logical device, including the null sentinel `{00000000-...-FFFF-FFFFFFFFFFFF}` that triggers the slot-1-skip path documented in [[SwDevice and PnP]].

- **`pnputil`** &mdash; [learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax). The `/add-driver`, `/install`, `/delete-driver`, `/remove-device` semantics referenced in [[Driver Install and Signing]] and [[Lifecycle and Teardown]].

- **CM Notify (`CM_NOTIFY_ACTION_DEVICEINSTANCEREMOVED`)** &mdash; [learn.microsoft.com/en-us/windows/win32/api/cfgmgr32/ne-cfgmgr32-cm_notify_action](https://learn.microsoft.com/en-us/windows/win32/api/cfgmgr32/ne-cfgmgr32-cm_notify_action). The PnP notification used as the kernel-side guarantee in [[SwDevice and PnP]]'s SwD-first removal ordering.

- **WDM HID class architecture (HidClass.sys)** &mdash; [learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-architecture). Backs the stack diagram in [[UMDF2 Driver Internals]].

- **`xinputhid.inf [GIP_Hid]`** &mdash; the inbox INF that binds `xinputhid.sys` as a HID upper filter for Xbox Series / One / Elite v2 BT controllers. Lives at `C:\Windows\INF\xinputhid.inf` on every Win10/11 install. Match section is the documented mechanism for [[Profile System#3-xinputhid-xbox-150-600-ms-create-500-ms-dispose]].

---

## XInput / Xbox controller protocol

- **XInput documentation** &mdash; [learn.microsoft.com/en-us/windows/win32/xinput/](https://learn.microsoft.com/en-us/windows/win32/xinput/). The 4-slot cap, `XInputGetState` / `XInputSetState`, the `XINPUT_STATE` packet layout. Backs [[Cross-API Coverage#xinput]].

- **`XInputGetStateEx` (undocumented Guide button)** &mdash; ordinal 100 export of `xinput1_3.dll` / `xinput1_4.dll`. Returns `XINPUT_GAMEPAD_GUIDE` (0x0400) in `wButtons`. The behavior is documented at [github.com/Wojtekko/xboxgesture/blob/master/XInput.cpp](https://github.com/wojtekko/xboxgesture/blob/master/XInput.cpp) and many community projects; not in Microsoft's public XInput docs. Backs the Guide button claims throughout the wiki.

- **`GUID_DEVINTERFACE_XUSB`** = `{EC87F1E3-C13B-4100-B5F7-8B84D54260CB}`. Defined in `windows.h` / `Xinput.h`. The interface class `xinput1_4.dll` walks for discovery.

- **XUSB / GIP wire format** &mdash; not officially documented by Microsoft. HIDMaestro's understanding comes from Ghidra decomp of `xinput1_4.dll` and `xusb22.sys` plus empirical probing of `xinputhid.sys`, archived in [`docs/investigations/`](https://github.com/hifihedgehog/HIDMaestro/tree/master/docs/investigations). The IOCTL codes (`0x80006000` `IOCTL_XUSB_GET_INFORMATION`, `0x8000E004` `IOCTL_XUSB_GET_CAPABILITIES`, etc.) match the empirical probe results in [[XUSB Companion]].

---

## Windows.Gaming.Input / Microsoft GameInput

- **Microsoft GameInput** (the modern API) &mdash; [learn.microsoft.com/en-us/gaming/gdk/_content/gc/input/overviews/input-overview](https://learn.microsoft.com/en-us/gaming/gdk/_content/gc/input/overviews/input-overview). The product name HIDMaestro user-facing copy uses (per the [[Glossary]] entry).

- **Windows.Gaming.Input** (the older WinRT surface) &mdash; [learn.microsoft.com/en-us/uwp/api/windows.gaming.input](https://learn.microsoft.com/en-us/uwp/api/windows.gaming.input). The WinRT API exposed by `Windows.Gaming.Input.dll`.

- **GameInput device mapping registry** &mdash; the `HKLM\SYSTEM\CurrentControlSet\Control\GameInput\Devices\` hive. Not Microsoft-documented; HIDMaestro's understanding is reverse-engineered. Investigation: [`docs/investigations/wgi-silent-sink-2026-04/`](https://github.com/hifihedgehog/HIDMaestro/tree/master/docs/investigations/wgi-silent-sink-2026-04).

- **`ProviderManagerWorker::OnPnpDeviceAdded` classifier pass-list** &mdash; reverse-engineered via Ghidra decomp of `Windows.Gaming.Input.dll` on Win11 26200. Source: same investigation. Backs the dispatch claims in [[Cross-API Coverage#wgi-classifier-pass-list]] and the System-class choice in [[XUSB Companion]].

- **`IsDeviceOrAncestorFilteredBy` `wcsncmp` against `"xinputhid"`** &mdash; same Ghidra source. Backs the UpperFilter tripwire in [[XUSB Companion]].

---

## DirectInput / DInput8 / pid.dll

- **DirectInput documentation** &mdash; [learn.microsoft.com/en-us/previous-versions/windows/desktop/dxapi/directinput](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/dxapi/directinput). The 8-axis enumeration (X, Y, Z, Rx, Ry, Rz, Slider0, Slider1), POVs, button caps. Backs the [[Cross-API Coverage#directinput]] claims.

- **`pid.dll` PID FFB enumerator** &mdash; the DirectInput-shipped DLL that walks HID PID descriptors and exposes effects to DI consumers. The Gamepad-TLC AV in `PID_EffectOperation+0x52` is documented in HIDMaestro's [issue #16](https://github.com/hifihedgehog/HIDMaestro/issues/16). pid.dll itself is a closed-source Microsoft component; the AV is reproducible against the canonical four-feature vJoy descriptor on Windows 10/11.

- **vJoy reference descriptor** &mdash; [github.com/jshafer817/vJoy/blob/master/driver/sys/hidReportDescSingle.h](https://github.com/jshafer817/vJoy/blob/master/driver/sys/hidReportDescSingle.h) (mirror at [github.com/njz3/vJoy](https://github.com/njz3/vJoy/blob/master/driver/sys/hidReportDescSingle.h)). The four-feature descriptor that triggers the pid.dll AV.

---

## Library source code (input)

- **HIDAPI** &mdash; [github.com/libusb/hidapi](https://github.com/libusb/hidapi). The Windows backend at [`windows/hid.c`](https://github.com/libusb/hidapi/blob/master/windows/hid.c) is where the bus type detection (USB / Bluetooth / SPI) and `&IG_` skip logic live. The `BTHLEDEVICE` CompatibleIDs check that backs the Bluetooth-spoof claim in [[Cross-API Coverage#sdl3--hidapi]] is in this file.

- **HIDAPI preparsed-data reconstruction** &mdash; the algorithm `HMDeviceExtractor` ports lives in [`windows/hidapi_descriptor_reconstruct.c`](https://github.com/libusb/hidapi/blob/master/windows/hidapi_descriptor_reconstruct.c) (originally contributed by the Chromium WebHID team). Backs [[Profile Extractor]].

- **SDL3** &mdash; [github.com/libsdl-org/SDL](https://github.com/libsdl-org/SDL). The XInput / RawInput / HIDAPI fallback hierarchy is in [`src/joystick/windows/`](https://github.com/libsdl-org/SDL/tree/main/src/joystick/windows). The `SDL_HINT_JOYSTICK_XINPUT` hint is documented at [wiki.libsdl.org/SDL3/SDL_HINT_JOYSTICK_XINPUT](https://wiki.libsdl.org/SDL3/SDL_HINT_JOYSTICK_XINPUT).

- **SDL gamepad mapping database** &mdash; [github.com/mdqinc/SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB). The community-maintained `gamecontrollerdb.txt`. Spoofed-VID/PID profiles in [[Custom Profiles]] inherit mappings from here.

- **Chromium gamepad implementation** &mdash; [source.chromium.org/chromium/chromium/src/+/main:device/gamepad/](https://source.chromium.org/chromium/chromium/src/+/main:device/gamepad/). The platform-specific backends are in `device/gamepad/{windows,linux,mac}/`. The `&IG_` skip in the Raw Input backend is at `raw_input_data_fetcher_win.cc`.

---

## Reference virtual-controller projects

- **DsHidMini** &mdash; [github.com/nefarius/DsHidMini](https://github.com/nefarius/DsHidMini). The architectural ancestor of HIDMaestro: UMDF2 + xinputhid for DualShock 3 emulation. Provides the proven UMDF2-as-HID-minidriver pattern. Credits page: [[Glossary]].

- **ViGEmBus** &mdash; [github.com/nefarius/ViGEmBus](https://github.com/nefarius/ViGEmBus). The retired-but-still-used kernel-mode virtual controller bus driver. Referenced as "what HIDMaestro replaces." Project status: [github.com/nefarius/ViGEmBus#-status](https://github.com/nefarius/ViGEmBus#-status).

- **vJoy** &mdash; primary fork at [github.com/jshafer817/vJoy](https://github.com/jshafer817/vJoy), with active-maintenance fork at [github.com/njz3/vJoy](https://github.com/njz3/vJoy) and an unrelated commercial spinoff at [vjoy.brunner-innovation.com](https://vjoy.brunner-innovation.com). The fixed-shape kernel-mode driver HIDMaestro replaces; descriptor-encoding source (`hidReportDesc.h`, `hidReportDescSingle.h`, `hidReportDescFfb.h`) backs the four-feature pid.dll AV trap.

- **VHF (Microsoft Virtual HID Framework)** &mdash; kernel-only. Documented at [learn.microsoft.com/en-us/windows-hardware/drivers/hid/virtual-hid-framework--vhf-](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/virtual-hid-framework--vhf-). Mentioned in the [[Architecture Overview]] context as another approach HIDMaestro deliberately avoids (kernel-only).

---

## .NET / SDK

- **.NET 10 self-signed certificate generation** &mdash; [`System.Security.Cryptography.X509Certificates.CertificateRequest`](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.x509certificates.certificaterequest). The API HIDMaestro uses in [[Driver Install and Signing]] to mint the per-machine self-signed cert.

- **Code signing for Windows drivers** &mdash; [learn.microsoft.com/en-us/windows-hardware/drivers/install/code-signing-for-driver-packages](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/code-signing-for-driver-packages). The trust path that lets a self-signed cert in TrustedPublisher install a UMDF2 driver without WHQL submission.

- **`Inf2Cat.exe`** &mdash; [learn.microsoft.com/en-us/windows-hardware/drivers/devtest/inf2cat](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/inf2cat). Embedded in the SDK alongside the WDK-required dependencies.

- **`signtool.exe`** &mdash; [learn.microsoft.com/en-us/windows/win32/seccrypto/signtool](https://learn.microsoft.com/en-us/windows/win32/seccrypto/signtool).

---

## Internal HIDMaestro investigations

These archive Ghidra decomp output, ProcMon traces, registry dumps, and empirical probe results that back claims throughout the wiki.

- [`docs/investigations/issue3-dual-xinputhid-saturation-2026-04/`](https://github.com/hifihedgehog/HIDMaestro/tree/master/docs/investigations/issue3-dual-xinputhid-saturation-2026-04) &mdash; the multi-controller WUDFHost CPU saturation investigation. Backs the `UmdfHostProcessSharing = ProcessSharingDisabled` claim in [[Architecture Overview]] and [[Multi-Controller]].

- [`docs/investigations/wgi-silent-sink-2026-04/`](https://github.com/hifihedgehog/HIDMaestro/tree/master/docs/investigations/wgi-silent-sink-2026-04) &mdash; the WGI dispatch / `IsDeviceOrAncestorFilteredBy` / classifier pass-list / IOCTL_XUSB_WAIT_FOR_INPUT 29-byte format reverse engineering. Backs all of [[XUSB Companion]] and [[Cross-API Coverage#wgi]].

- [HIDMaestro README](https://github.com/hifihedgehog/HIDMaestro/blob/master/README.md) &mdash; primary source for the catalog count, performance numbers, and validation results referenced in [[Multi-Controller]] and [[Lifecycle and Teardown]].

- [HIDMaestro issue #16](https://github.com/hifihedgehog/HIDMaestro/issues/16) &mdash; the four-feature pid.dll AV report. Backs [[Force Feedback]]'s "only one Feature report" rule.

- [HIDMaestro issue #19](https://github.com/hifihedgehog/HIDMaestro/issues/19) &mdash; the Xbox 360 d-pad XInput regression. Backs the v1.3.3 fix in [[XUSB Companion]].

- [`test/regression/swap_regression.ps1`](https://github.com/hifihedgehog/HIDMaestro/blob/master/test/regression/swap_regression.ps1) &mdash; the 28-scenario battery that empirically validates lifecycle latency, multi-controller behavior, force-kill recovery, and PID FFB round-trip. Backs every "verified" / "tested" claim in [[Lifecycle and Teardown]] and [[Testing and Verification]].

---

## Network / web standards

- **W3C Gamepad API** &mdash; [w3.org/TR/gamepad/](https://www.w3.org/TR/gamepad/). The W3C standard implemented by Chromium (Edge / Chrome / Brave / Opera), Firefox, Safari, and others. The `mapping = "standard"` STANDARD_GAMEPAD bucket referenced in [[Cross-API Coverage#browser-gamepad]] is at [w3.org/TR/gamepad/#remapping](https://www.w3.org/TR/gamepad/#remapping).

- **WebHID API** &mdash; [wicg.github.io/webhid/](https://wicg.github.io/webhid/). The browser API that motivated the Chromium WebHID team's Windows preparsed-data reconstruction algorithm now ported into HIDMaestro's `HMDeviceExtractor`.

---

## How to verify a specific claim

1. **Code-traceable** (function names, line numbers, byte layouts) &rarr; check the file path + line in [github.com/hifihedgehog/HIDMaestro](https://github.com/hifihedgehog/HIDMaestro).
2. **Spec-traceable** (HID descriptor items, PID Report IDs, usage codes) &rarr; cross-reference the appropriate USB-IF spec above.
3. **Microsoft-API-traceable** &rarr; the Microsoft Learn link cited above is the contract; pnputil command output is the runtime behavior.
4. **Library-behavior-traceable** &rarr; the GitHub source links above are authoritative; behavior changes by version are tracked in their release notes.
5. **Reverse-engineered** &rarr; the `docs/investigations/` directory has the Ghidra output, ProcMon traces, and registry dumps that back the claim.
6. **Author-empirical** &rarr; reproduce via `swap_regression.ps1` or the `verify.py` cross-API harness on Windows 11 26100/26200 with the latest HIDMaestro release.

If a claim is contested and none of the above apply, file an issue: [github.com/hifihedgehog/HIDMaestro/issues](https://github.com/hifihedgehog/HIDMaestro/issues).

---

## See also

- [[Glossary]] &mdash; one-line definitions for every term.
- [[Architecture Overview]] &mdash; the assembled architecture every other page refers back to.
- [HIDMaestro README](https://github.com/hifihedgehog/HIDMaestro/blob/master/README.md) &mdash; the primary author-curated summary.
