[![HIDMaestro](https://raw.githubusercontent.com/hifihedgehog/HIDMaestro/master/docs/readme/header.png)](https://hidmaestro.org/docs/)

HIDMaestro's documentation is at **[hidmaestro.org/docs](https://hidmaestro.org/docs/)**. It has a search, and it describes the newest release. These are its pages.

### [Start](https://hidmaestro.org/docs/start/)

Three steps lead from an empty project to a controller that Windows and its games can see.

| Page | What it covers |
|---|---|
| [Installation](https://hidmaestro.org/docs/start/installation/) | Add one DLL to your project and call `HMContext.InstallDriver()`. Both drivers and every profile are inside it. |
| [Quickstart](https://hidmaestro.org/docs/start/quickstart/) | From a copy of the source to a DualSense and an Xbox 360 controller in `joy.cpl`, with input going out and rumble coming back. |
| [Glossary](https://hidmaestro.org/docs/start/glossary/) | The terms these pages use, most of them from Windows internals and the HID specification, with what they mean in HIDMaestro. |
| [Platform support](https://hidmaestro.org/docs/start/platform-support/) | One `HIDMaestro.Core.dll` runs every profile on x64 and ARM64 Windows, and picks the driver that each computer allows. |
| [Removing HIDMaestro](https://hidmaestro.org/docs/start/removing-hidmaestro/) | One tool, or one call from your program, takes the controllers, the drivers, the certificate and the files off a computer, and says what stays and why. |
| [Moving from 1.x](https://hidmaestro.org/docs/start/migration/) | What a program built on HIDMaestro 1.x meets when it moves to 2.0.0 or later, with the reason for each change. |

### [SDK](https://hidmaestro.org/docs/sdk/)

Everything a program can call in `HIDMaestro.Core.dll`, and a page for each kind of device that does more than buttons and sticks.

| Page | What it covers |
|---|---|
| [SDK reference](https://hidmaestro.org/docs/sdk/sdk-reference/) | Every public type in `HIDMaestro.Core.dll`: what each call does, which threads may call it and what it throws. |
| [Output passthrough](https://hidmaestro.org/docs/sdk/output-passthrough/) | How rumble, lights, trigger effects and force feedback travel from the game to your program, byte for byte. |
| [Force feedback](https://hidmaestro.org/docs/sdk/force-feedback/) | HID PID 1.0 force feedback for DirectInput games, from the descriptor to the effect packets your program receives. |
| [HID descriptor builder](https://hidmaestro.org/docs/sdk/hid-descriptor-builder/) | Describe a controller in sticks, buttons and triggers, and `HidDescriptorBuilder` writes the report descriptor. |
| [OEM name override](https://hidmaestro.org/docs/sdk/oem-name-override/) | Give a virtual controller the name you want in `joy.cpl` and in DirectInput games, and get the old name back afterward. |
| [Programs side by side](https://hidmaestro.org/docs/sdk/programs-side-by-side/) | Two or more programs that embed HIDMaestro run on one computer, and each keeps its own controllers. |
| [Controllers with sound](https://hidmaestro.org/docs/sdk/usb-audio-composite/) | Three PlayStation profiles are the whole USB device, so Windows shows the controller's speaker and microphone as sound devices, and games can send a DualSense its haptics. |
| [Steam Deck and Steam Controllers](https://hidmaestro.org/docs/sdk/steam-devices/) | Valve's own hardware as Steam knows it: the Steam Deck's controls, the Steam Controller of 2015 and the one of 2026. |
| [DualShock 3 and pressure](https://hidmaestro.org/docs/sdk/dualshock-3/) | A DualShock 3 with pressure-sensitive buttons, in the form PCSX2 and RPCS3 read. |
| [Switch 2 Pro with motion](https://hidmaestro.org/docs/sdk/switch2-pro/) | Nintendo's Switch 2 Pro Controller as it appears over USB, with the motion that Steam and SDL read. |
| [Wii U GameCube adapter](https://hidmaestro.org/docs/sdk/gamecube-adapter/) | Nintendo's four-port adapter, the one Melee players use, for Dolphin, Slippi and SDL. |
| [Keyboards and mice](https://hidmaestro.org/docs/sdk/keyboards-and-mice/) | 51 keyboards and 52 mice copied from real devices. Every report arrives, and nothing stays pressed when a program lets go. |
| [Touchscreens, touchpads and pens](https://hidmaestro.org/docs/sdk/touch-and-pen/) | A profile can be a touchscreen, a precision touchpad or a pen, and Windows reads each as it reads the hardware. |
| [VR controllers](https://hidmaestro.org/docs/sdk/vr-controllers/) | A pair of virtual hands inside SteamVR, moved and pressed by your program. |

### [Profiles](https://hidmaestro.org/docs/profiles/)

Every device HIDMaestro can be is a JSON file. 344 of them come with it, from 74 vendors, and yours works the same way.

| Page | What it covers |
|---|---|
| [Every profile](https://hidmaestro.org/docs/profiles/catalog/) | Every device that ships with HIDMaestro, by kind and maker. |
| [Profile system](https://hidmaestro.org/docs/profiles/profile-system/) | Every device HIDMaestro can be is a JSON file. This page explains each field, how a file is checked, and how it becomes a device. |
| [Report formats](https://hidmaestro.org/docs/profiles/report-formats/) | Some devices need more than a list of controls: bytes the descriptor leaves open, several report formats, or commands to answer. This page explains how a profile describes them. |
| [Custom profiles](https://hidmaestro.org/docs/profiles/custom-profiles/) | Three ways to build a controller the catalog lacks: change a copy, start from nothing, or take another device's identity. |
| [Profile extractor](https://hidmaestro.org/docs/profiles/profile-extractor/) | A small Windows tool that reads any HID device plugged into the computer and writes its HIDMaestro profile. |
| [Contributing profiles](https://hidmaestro.org/docs/profiles/contributing-profiles/) | Send in the profile of a controller you own, and everyone who uses HIDMaestro can create it. |

### Help

| Page | What it covers |
|---|---|
| [Troubleshooting](https://hidmaestro.org/docs/troubleshooting/) | What you see, what causes it and what to do, from the driver install to the last controller removed. |

### [Technical reference](https://hidmaestro.org/docs/reference/)

How HIDMaestro works inside: the drivers, the shared memory between them and your program, and the tests every release has to pass. Nothing here is required to use the SDK.

| Page | What it covers |
|---|---|
| [Architecture overview](https://hidmaestro.org/docs/reference/architecture-overview/) | The parts of HIDMaestro, what each one does, and the way of one input from your program to the game. |
| [UMDF2 driver internals](https://hidmaestro.org/docs/reference/umdf2-driver-internals/) | How `HIDMaestro.dll` answers Windows' requests for a controller, and how it takes input from your program. |
| [XUSB companion](https://hidmaestro.org/docs/reference/xusb-companion/) | `HMXInput.dll`, the second driver of an Xbox 360 controller, gives it the interface that XInput reads. |
| [Shared memory protocol](https://hidmaestro.org/docs/reference/shared-memory-protocol/) | The memory sections and events between the SDK and the drivers, byte by byte. |
| [SwDevice and PnP](https://hidmaestro.org/docs/reference/swdevice-and-pnp/) | How a virtual controller comes to exist in Windows, and what gives it the same identity every time. |
| [Lifecycle and teardown](https://hidmaestro.org/docs/reference/lifecycle-and-teardown/) | What happens when a controller is created and when it goes, in which order, and how long it takes. |
| [How programs share a computer](https://hidmaestro.org/docs/reference/coexistence/) | The claims, numbers, cleanup rules and locks that keep programs built on HIDMaestro out of each other's way. |
| [Driver install and signing](https://hidmaestro.org/docs/reference/driver-install-and-signing/) | What `InstallDriver` puts on a computer: the driver packages, the certificate made there, and the check that skips a finished install. |
| [What each API sees](https://hidmaestro.org/docs/reference/cross-api-coverage/) | One controller, read by DirectInput, XInput, SDL, browsers and Windows.Gaming.Input: what each of them gets, and where it comes from. |
| [Several controllers](https://hidmaestro.org/docs/reference/multi-controller/) | How many controllers can run at once, which numbers they get, and what each of them costs. |
| [Build and release](https://hidmaestro.org/docs/reference/build-and-release/) | From the source to the release ZIPs, for x64 and ARM64. |
| [Testing and verification](https://hidmaestro.org/docs/reference/testing-and-verification/) | The 115 scenarios every release has to pass, how to run them, and a script that checks one running controller. |
| [References](https://hidmaestro.org/docs/reference/references/) | The specifications, documents and projects that the facts in these pages come from. |

The source, the downloads and the bug reports are in the [repository](https://github.com/hifihedgehog/HIDMaestro).
