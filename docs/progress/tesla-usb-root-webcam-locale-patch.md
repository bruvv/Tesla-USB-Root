# Tesla-USB-Root: mainland-China "remote sentinel / live camera" principle notes

The screenshot content has been extracted and added to the project `main`:

- PR #6 (merge `107d992`): added `docs/webcam-locale-patch.md`; the README gained the section "Appendix: mainland-China 'remote sentinel / live camera' principle (hasWebcamLocale patch)" with a link
- PR #7 (merge `4391927`): per the second screenshot, added "also enable `FEATURE_CamViewerServiceEnabled`" to the docs and README

## Extracted hasWebcamLocale patch content

| File | Car path | File offset | Function |
| --- | --- | --- | --- |
| GUI library | `/usr/tesla/UI/lib/libQtCarGUI.so.1.0.0` | `0x3736ba0` (57895840) | `VehicleUtils::hasWebcamLocale()` |
| VAPI library | `/usr/tesla/UI/lib/libQtCarVAPI.so.1.0.0` | `0x6ed0c0` (7262400) | `VehicleUtils::hasWebcamLocale()` |
| QtCarServer | dynamic lookup (usually `/usr/tesla/UI/bin/QtCarServer`) | `0xb7f2e0` (12055264) | the Server copy of the same function |

Three binaries each change one function entry; the original bytes are identical, all replaced with `b0 01 c3 90 90` (`mov al,1; ret; nop; nop`) → the function always returns true.

## Second screenshot: the config switch to also enable

`FEATURE_CamViewerServiceEnabled` (feature switch / entertainment/media → live camera view service) **must also be turned on to true**.
The screenshot shows the car's current value as "off (false)" and the initial value not yet read from the car; in "Car Root SSH → ② car config switches" select it and click "opened (true)".
Same-screen reference: `FEATURE_webcamEnabled`, `FEATURE_SentryMode`, `FEATURE_cameraEnabled`.