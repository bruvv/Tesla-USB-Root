# P12 remote camera access · change notes

> Repository note: this file records the analysis for r211 / 2026.2.11 / AMD Ryzen (MCU3). Tesla-USB-Root only archives the approach; there is no automatic patch implementation; before applying, check against the factory file SHA-256, length and the original bytes at each patch point.

- Applies to: Tesla r211 car, 2026.2.11 firmware, platform AMD Ryzen / x86-64 (MCU3 generation)
- Conclusion: **all binary byte patches, 3 files, 15 points total. No DataValue was modified and no ConfigValue key was written.**
- Result: the phone's "live camera" now shows a picture

---

## 1. Direct answer: "change the value" or "patch the bytes"

**Patch the bytes.**

| Method | Used here | Notes |
| --- | --- | --- |
| Change DataValue (GUI_xxx / VAPI_xxx runtime data values) | ✗ not used | only read current values read-only (`ldvs`); not one byte written |
| Change ConfigValue (config keys, e.g. `vapi/forceWebcamAvailable`) | ✗ not used | only confirmed in disassembly that it is one of the conditions; not changed |
| **Binary byte patch (change machine code, bind override)** | **✓ used** | 15 points, 67 bytes changed total, all three files keep their length |

One point to make clear to avoid misunderstanding: on the car `GUI_mobileCameraAccessEnabled` did indeed go from `false` to `true`, but **that is not a value I wrote**. It is written by the factory logic itself after "the camera capability check returns true" — I made the capability check function always true, so the factory flow naturally opened it. That is the difference between patching and changing a value: the value is computed by the logic, not stuffed in.

---

## 2. Why the factory has no this feature in China

The camera chain itself is fully normal (captured live: all 7 cameras Streaming, cabin camera model identified, webcam total feature true). What blocks it are three region/capability checks:

| Check | Factory behavior | China result |
| --- | --- | --- |
| `hasWebcamLocale()` | only allows a European country-code whitelist (IL/FI/BE/AE/FR…) | CN not on the list → false |
| `hasMobileDashcamViewer()` | `countryCode == "CN"` returns false directly (`cmp ebp,0x434e` + `jne`) | hardcoded exclusion |
| `hasWebcamFeature()` | `ConfigBoolValue("vapi/forceWebcamAvailable")` (default false) or premium connectivity + capability check | false |
| `webcamEnabled()` | the three above AND `GUI_mobileCameraAccessEnabled` | false |

There is also an easily missed point: **the check logic exists in two places**.

- `libQtCarGUI.so` — the car UI (whether the switch is visible, labels, sentry preview)
- `libQtCarVAPI.so` — the vehicle interface layer (capability values reported to the phone)
- `QtCarServer` (qtcar-carserver process) — **its own statically compiled third copy**, not loading the two libraries above; the phone request's allow decision (`WebcamCommandHandler::checkWebcamAllowed`) goes through it

Changing only the first two libraries, the car UI allows it, but the phone still shows "the vehicle disabled remote camera access" — because the carserver copy wasn't touched. All three files must be changed together.

---

## 3. Which three files were changed

| File (car path) | Points | Size before | Size after | Diff | Bytes actually changed | sha256 (factory) | sha256 (patched) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| /usr/tesla/UI/lib/libQtCarGUI.so.1.0.0 | 5 | 77,012,104 B (73.45 MiB) | 77,012,104 B (73.45 MiB) | **0** | 23 B | `617b909e03160bc00c3cc45a8463d74581f68053bcf5fbe64e108b234293e8ae` | `e3f93941a133a3bb7496b4230bd7706eb3474a29be3a9cc1adba4917022e604b` |
| /usr/tesla/UI/lib/libQtCarVAPI.so.1.0.0 | 5 | 15,243,008 B (14.54 MiB) | 15,243,008 B (14.54 MiB) | **0** | 23 B | `ad20aa76dc44a8e0d73cf92fec5553994d5d2c0f61da09f23468e829327f3bc1` | `7d086a86aeaed23fa5949452f3680607bbc381e490ccbf02995cea4d3748579b` |
| /usr/tesla/UI/bin/QtCarServer | 5 | 24,895,720 B (23.74 MiB) | 24,895,720 B (23.74 MiB) | **0** | 21 B | `d8edbe6c73f59e4ef3f9233fe0d341ff4a83d245be94674713d115d8583792ee` | `2cfa7743a8f40126fcd32f9badfa0061d3af887c9b1a67e5af941c4cc68cb76c` |

All three files are equal-length replacements, diff 0, ELF header `7f 45 4c 46` unchanged. 67 bytes changed total.

---

## 4. Point-by-point list (15 points)

Byte meanings: `b0 01` = `mov al,1`, `c3` = `ret`, `90` = `nop`; `75→eb` turns "jump if not equal" into "jump unconditionally", the relative offset `0x27` unchanged, so the jump target is still the original "non-China" branch.

### 4.1 libQtCarGUI.so (car UI)

| # | Offset | Factory bytes | Patched bytes | Symbol | Effect |
| --- | --- | --- | --- | --- | --- |
| 1 | 59454320 | `55534883ec28` | `b001c3909090` | hasWebcamCapabilities | always true: considered to have camera capability |
| 2 | 59416519 | `7527` | `eb27` | hasMobileDashcamViewer | removes the `"CN"` region exclusion |
| 3 | 59454624 | `4883ec08` | `b001c390` | hasWebcamFeature | always true: equivalent to forced available |
| 4 | 59454688 | `55534883ec38` | `b001c3909090` | webcamEnabled | always true: sentry live preview entry |
| 5 | 59416592 | `55534883ec38` | `b001c3909090` | mobileDashcamViewerEnabled | always true |

### 4.2 libQtCarVAPI.so (vehicle interface layer, reported to phone)

| # | Offset | Factory bytes | Patched bytes | Symbol | Effect |
| --- | --- | --- | --- | --- | --- |
| 6 | 6480880 | `55534883ec28` | `b001c3909090` | hasWebcamCapabilities | always true |
| 7 | 6443079 | `7527` | `eb27` | hasMobileDashcamViewer | removes CN exclusion |
| 8 | 6481184 | `4883ec08` | `b001c390` | hasWebcamFeature | always true |
| 9 | 6481248 | `55534883ec38` | `b001c3909090` | webcamEnabled | always true |
| 10 | 6443152 | `55534883ec38` | `b001c3909090` | mobileDashcamViewerEnabled | always true |

### 4.3 QtCarServer (the phone request's allow decision, critical)

| # | Offset | Factory bytes | Patched bytes | Symbol | Effect |
| --- | --- | --- | --- | --- | --- |
| 11 | 13090832 | `55534883ec28` | `b001c3909090` | hasWebcamCapabilities | always true |
| 12 | 13091248 | `415455534883` | `b001c3909090` | hasWebcamFeature | always true |
| 13 | 13091488 | `5553488d3557` | `b001c3909090` | **webcamEnabled** | **always true — this is the only capability check in `checkWebcamAllowed`** |
| 14 | 13048071 | `7527` | `eb27` | hasMobileDashcamViewer | removes CN exclusion |
| 15 | 13048224 | `5553488d35f7` | `b001c3909090` | mobileDashcamViewerEnabled | always true |

Additional confirmation: the two fields you mentioned do exist, appearing in `libSharedProto.so` as protobuf field descriptors — `CarServer.VehicleConfig.webcam_supported` and `CarServer.VehicleState.mobile_dashcam_viewer_enabled`. They are not plain string constants, so scanning strings directly finds nothing (this was the earlier misjudgment that "the firmware doesn't have these two keys").

---

## 5. How it takes effect and how to roll back

1. Copy each of the three files to `/var/car-menu/` (`libGUI.patch`, `libVAPI.patch`, `QtCarServer.patch`)
2. `chmod 755` (copies from USB often lack the exec bit)
3. `mount --bind copy original-path` to override
4. `mount -o remount,bind,exec,nosuid,nodev original-path` — `noexec` must be removed, otherwise library load / program execution fails
5. Restart the corresponding services: `sv restart qtcar`, `sv restart qtcar-vehicle`, `sv restart qtcar-carserver` (already-running processes have the old library mapped; without restart it won't take effect)

**Rollback**: after power-off or reboot the bind mounts disappear automatically; the original libraries are untouched, so the feature returns to factory. No rollback package needed. To roll back temporarily without reboot, `umount` the corresponding path then `sv restart`.

---

## 6. Verification results

| Check | Result |
| --- | --- |
| sha256 of the three files read back via the real path | identical to the copies (proves the bind took effect) |
| `sv status` | qtcar / qtcar-vehicle / qtcar-carserver all run, no crash loop |
| Car-side `GUI_mobileCameraAccessEnabled` | false → true (written by the factory logic itself) |
| Phone app "live camera" | **picture shown** |

---

## 7. Notes

When changing car or firmware version, the sha256 and offsets must be re-checked; they can't be applied directly.