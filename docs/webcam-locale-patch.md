# Mainland-China "remote sentinel / live camera" principle notes: hasWebcamLocale patch

> Source: real-car analysis screenshots provided by the user on 2026-12-26, extracted and organized as in the original. This file is documentation only; not verified on a real car in this project.
> The screenshots show the "1. Core" part; the original mentions two parts, the second not shown in the screenshots.
> Version note: the car version for this group of `hasWebcamLocale` offsets is not stated. The separate r211 / 2026.2.11 15-point analysis is in [remote-camera-p12-r211.md](remote-camera-p12-r211.md); the two offset groups must not be mixed. iOS app gating is in [ios-hermes-camera-patch.md](ios-hermes-camera-patch.md).

## In one line

Three binaries each patch one `VehicleUtils::hasWebcamLocale()` function entry; the original bytes are identical, all replaced with
`b0 01 c3 90 90` (`mov al,1; ret; nop; nop`), making this locale gate always return `true`.

## Patch table

| File | Car path | File offset | Function |
| --- | --- | --- | --- |
| GUI library | `/usr/tesla/UI/lib/libQtCarGUI.so.1.0.0` | `0x3736ba0` (57895840) | `VehicleUtils::hasWebcamLocale()` |
| VAPI library | `/usr/tesla/UI/lib/libQtCarVAPI.so.1.0.0` | `0x6ed0c0` (7262400) | `VehicleUtils::hasWebcamLocale()` |
| QtCarServer | dynamic lookup (usually `/usr/tesla/UI/bin/QtCarServer`) | `0xb7f2e0` (12055264) | the Server copy of the same function |

## Replacement bytes

Original: each of the three files changes one function entry; the original bytes are identical, all replaced with

```text
b0 01 c3 90 90  →  mov al, 1 ; ret ; nop ; nop
```

i.e. the function always returns true (the screenshots don't give the original byte values; disassemble to confirm before doing it).

## How to understand it

- `VehicleUtils::hasWebcamLocale()` is the car's function that decides "whether the camera is allowed" by locale (region); in mainland China it returns
  false, so the "remote sentinel / live camera remote view" entry is not open.
- Changing all three binaries' function entries to always return true removes the locale gate.
- `QtCarServer`'s path needs dynamic lookup (usually `/usr/tesla/UI/bin/QtCarServer`); it contains "the Server copy of the same function",
  which must be changed too.

## The config switch to enable alongside: `FEATURE_CamViewerServiceEnabled`

**This switch must also be turned on**: `FEATURE_CamViewerServiceEnabled` (feature switch / entertainment/media → live camera view service) must be set to `true`.
The screenshot's current car value is "off (false)"; the initial value has not been read from the car yet; in "Car Root SSH → ② car config switches" select it,
click "opened (true)", write via `sdv` and read back to verify.

Other camera/sentry-related candidates visible on the same screen (`rootssh/catalog.tsv`, reference only; relevance determined by the real car):

- `FEATURE_webcamEnabled` — in-car camera (default true)
- `FEATURE_SentryMode` — sentry mode (default true)
- `FEATURE_cameraEnabled` — camera (default true)

Note: the `hasWebcamLocale` binary patch and this config switch are two layers; both are needed (per the screenshot's note "this also has to be on").

## Operation reminders (unverified, at your own risk)

- File offsets are only valid for the same car library version (the screenshots give no version/hash); before changing, `sha256sum`, disassemble to confirm the target function and original bytes, and back up (`.bak`) first.
- Own vehicle / authorized security research only; breaking a system library may affect the car UI, so confirm the recovery path first. If it doesn't take effect after changing, roll back the `.bak`.