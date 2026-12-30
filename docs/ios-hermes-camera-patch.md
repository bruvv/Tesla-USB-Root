# Tesla iOS app feature gating unlock: Hermes byte-patch method

> Repository note: this method's patch table is bound to the Hermes v96 bundle recorded here (92,103,629 bytes, SHA-256 `fe918e2ac9558541aeef0a36ecc3de4f69343d593e45bef94be4cd7daac407cc`). This repo only archives the notes; it does not rewrite the IPA; other bundles must be re-analyzed and the original bytes verified — offsets can't be reused directly.

Scope: Tesla iOS client (React Native + Hermes bytecode). The goal is to unlock and show two gated feature entries in the client — the **dashcam viewer** and the **live camera**.

---

## 0. Summary

- These two features aren't missing; the code, pages, native player and WebRTC chain are all present — only the entry rendering is blocked by a triple condition of "vehicle-reported capability bit + car switch + phone-key authorization".
- The unlock isn't changing business logic but making several **pure boolean check functions** always true, plus two **forced branches**.
- All changes are **equal-length in-place replacements**; the bundle byte count is unchanged (diff 0), so on a problem just swap back the original bundle — no persistent trace.

---

## 1. Analysis chain (reproducible)

### 1.1 Unpack and engine detection

```
unzip app.ipa -d out
# main artifact: Payload/<App>.app/main.jsbundle
```

To tell whether it's Hermes bytecode, look at the first 4 bytes of the file header:

```
c6 1f bc 03
```

That magic plus the version number that follows (here `0x60` = 96) determines all subsequent opcode numbers and instruction lengths; **a version mismatch makes every patch byte wrong**, so read the real version from the header first.

### 1.2 String coarse filter

Before looking at code, grab strings to pull out feature names and native class names:

```
strings -a -n 3 main.jsbundle | grep -iE 'dashcam|sentry|webcam|live.?camera'
```

Note the Hermes string table is stored contiguously, so `strings` often packs several entries on one line; cross-check against the disassembly.

### 1.3 Disassembly and decompilation

```
hbc-disassembler main.jsbundle out.asm      # ~570 MB, greppable
hbc-decompiler  main.jsbundle out.js        # ~320 MB, recovered into pseudo-JS with if/else
```

The disassembly gives per-instruction + in-function offsets (`==> 00000cd3: <JmpTrue>: <Addr8: 100, Reg8: 7> # Address: 00000d37`); the decompiler gives readable control flow. Use both: **read the logic in the pseudo-JS first, then locate byte offsets in the disassembly**.

### 1.4 Function table (the key step)

Don't guess offsets by grep; walk Hermes' function headers directly to get "function name → file offset → bytecode length":

```python
from hermes_dec.parsers.hbc_file_parser import HBCReader
r = HBCReader(); r.read_whole_file(open('main.jsbundle','rb'))
for i, h in enumerate(r.function_headers):
    print(i, r.strings[h.functionName], hex(h.offset), h.bytecodeSizeInBytes)
```

Once you have `offset`, the file position of any instruction in the function = `function offset + instruction relative offset`.

### 1.5 Opcode table

You must use the table matching the bytecode version (here v96):

| Instruction | opcode | Length |
|---|---|---|
| LoadConstTrue | `0x78` | 2 (opcode + Reg8) |
| Ret | `0x5C` | 2 |
| Jmp | `0x8E` | 2 |
| JmpTrue | `0x90` | 3 |
| JmpFalse | `0x8F` | 3 (same family, unused here) |
| Unreachable | `0x00` | 1 |

**Offset base**: Hermes' branch instructions `Addr8 / Addr32` are relative to the **current instruction's start address**, not the next instruction. Get this backwards and every jump lands mid-instruction and crashes at runtime.

Verification: take any disassembly line; `instruction offset + Addr value` should equal the `# Address:` in the comment exactly.

---

## 2. Feature location results

| Feature | Label key | RN page/component | Native support |
|---|---|---|---|
| Dashcam viewer | `vehicle_dashcam_clips_row_title` | `dashcam_viewer_row` in `SecurityControls` → `VehicleDashcamEventListScreen` → `VehicleDashcamEventPlayerScreen` | `DashcamViewer_VideoView` / `_WebRTC` / `_Cache` / `_VideoDownloader` / `_VideoDecoder` |
| Live camera | `vehicle_cameras_screen_header`, `cameras_view_live_camera` | page id `vehicle-cameras-screen`, component `VehicleCamerasScreen`, entry row `VehicleCameraRow` | `WebRTC.framework`, `WebcamLogicController.startWebcamPeerConnection` |

Native class names can be `strings`'d straight from the main Mach-O to confirm "the feature really exists, the UI just isn't rendered".

---

## 3. Gating chain (original logic)

### 3.1 Live camera

```js
shouldShowVehicleCameraRow = (props) =>
  props.canUseCamera &&
  props.phoneKeyAuthorized &&
  (props.sentryModeEnabled ||
   (props.supportsSentryCamWithDogMode && props.dogModeEnabled))

canUseCamera = !!webcamData
            && canShowWebcam(webcamData)
            && isWebcamAvailable(vehicleState)

isWebcamSupported = (vehicle) => vehicle?.getWebcamSupported() === true
```

That is: when the vehicle reports `webcam_supported !== true`, `isWebcamSupported` is false and the whole entry row isn't rendered.

### 3.2 Dashcam viewer

In `SecurityControls` this line is decided by two branches; pseudo-JS structure:

```js
if (gateFlag) {                       // points to the dashcam branch
  if (sentryModeExists == null) {
    rows.push(<dashcam_viewer_row title="Dashcam viewer" .../>)
  } else {
    rows.push(<sentry_preview_row title="Sentry mode clip preview" .../>)
  }
} else if (...) {
  ...
}
```

So: **cars that support sentry mode see "Sentry mode clip preview"; cars that don't see "Dashcam viewer"** — both enter the same player.

The enable bit comes from `isMobileDashcamViewerEnabled` → vehicle reports `mobile_dashcam_viewer_enabled`.

### 3.3 Second in-page gating

`VehicleCamerasScreen.canShowWebcam()`:

```js
const prompts = [cancelOTAPrompt, carNotParkedPrompt, turnSentryOnPrompt,
                 updateFirmwarePrompt, enableMobileCameraAccessPrompt];
if (props.isUsingStaticVehicleData) return true;
if (prompts.includes(true)) return false;      // any prompt active → don't show the picture
if (!props.hermesConnected) return false;
return true;
```

Here `enableMobileCameraAccessPrompt` corresponds to the car's **Controls > Safety > View cameras via mobile app** (`cameras_allow_mobile_access`) being off.

### 3.4 Conclusion: why the user can't see it

1. The vehicle doesn't report `webcam_supported` / `mobile_dashcam_viewer_enabled` → the entry isn't rendered;
2. The car hasn't enabled "View cameras via mobile app" → even with an entry you can't get in;
3. Phone key not authorized, not sentry/dog mode → the row is filtered out.

---

## 4. Byte patch table

All applied to `main.jsbundle`; offsets are absolute file offsets.

### 4.1 Boolean functions always true (5 places, uniformly `78 00 5C 00`)

| Offset | Target function | Original bytes | New bytes |
|---|---|---|---|
| `0x028D8DC4` | `shouldShowVehicleCameraRow` | `6C 03 01 37` | `78 00 5C 00` |
| `0x0220C41D` | `isMobileDashcamViewerEnabled` | `6C 02 01 77` | `78 00 5C 00` |
| `0x021D57A3` | `isWebcamSupported` | `6C 02 01 77` | `78 00 5C 00` |
| `0x021D582B` | `isWebcamAvailable` | `6C 02 01 77` | `78 00 5C 00` |
| `0x02D5FFF2` | `VehicleCamerasScreen.canShowWebcam` | `7C 01 36 00` | `78 00 5C 00` |

`78 00` = `LoadConstTrue r0`, `5C 00` = `Ret r0`. The rest of the original function body stays; after `Ret` it never executes, so **no padding, no Nop needed** (Hermes has no Nop).

### 4.2 Forced branches (2 places)

| Offset | Location | Original bytes | New bytes | Notes |
|---|---|---|---|---|
| `0x02D4CAE0` | `SecurityControls` branch gate | `90 64 07` (JmpTrue Addr8=0x64, Reg8=7) | `8E 64 00` (Jmp Addr8=0x64 + Unreachable) | unconditionally enter the dashcam branch |
| `0x02D4CB44` | `SecurityControls` row selection | `B8 59 0B 01` (JEqual Addr8=0x59, Reg11, Reg1) | `8E 59 00 00` (Jmp Addr8=0x59 + 2×Unreachable) | force `dashcam_viewer_row` |

Why this substitution: `JmpTrue`(3B) → `Jmp`(2B) is 1 byte short, padded with one `Unreachable`; `JEqual`(4B) → `Jmp`(2B) is 2 bytes short, padded with two `Unreachable`. **Total length must be identical**, otherwise every following function address shifts and all jumps break.

The `Jmp` Addr8 value is the same as `JmpTrue`'s, because Hermes' offset base is the current instruction address — this makes the substitution very clean, no offset recomputation needed.

---

## 5. How offsets were located (the key technique)

Don't count decompiler line numbers; locate in three steps:

1. In the pseudo-JS find the target check, e.g. `if(r8) { _fun106305_ip = 3745; }`, note the `case` number;
2. In the disassembly search the matching `JmpTrue` / `JEqual`, get the `<in-function offset>`;
3. File offset = `function header offset + in-function offset`; confirm the original bytes match the disassembly in a hex editor, then change.

After changing, re-parse with the disassembler to confirm the instruction name at that position is now `Jmp`, not "looks right".

---

## 6. Integrity check (the easiest to miss)

The Hermes bytecode file's **last 20 bytes are a SHA-1 checksum** covering everything before:

```
assert sha1(file[:-20]) == file[-20:]
```

After any byte change you must recompute the tail, or the parser throws `AssertionError` and runtime treats the file as corrupt:

```python
import hashlib
d = bytearray(open('main.jsbundle','rb').read())
# ... apply patches ...
d[-20:] = hashlib.sha1(bytes(d[:-20])).digest()
open('main.jsbundle','wb').write(d)
```

After changing, re-parse the whole file as a smoke test: total function count and string count should match the original (here 163124 functions / 443080 strings); a mismatch means you broke the structure.

---

## 7. Repack

```
# keep the directory structure, don't reorganize levels
zip -qry out.ipa Payload
```

After packing, verify the bundle inside the package matches the tested patched version's sha256, to avoid the "edited dir A, packed dir B" mistake.

---

## 8. Signing

`main.jsbundle` is part of the app's main bundle; after changing it the existing `_CodeSignature` is invalid, so it **must be re-signed** to install:

- With TrollStore: install directly, no certificate needed;
- Otherwise use Sideloadly / AltStore / iTools self-sign, needs an Apple ID or certificate.

Signing isn't part of this method, but missing it shows as "install failed / crash" and is easily misread as a wrong patch.

---

## 9. Artifacts and checksums

| Item | Value |
|---|---|
| Bundle before | 92,103,629 bytes (87.8 MiB) |
| Bundle after | 92,103,629 bytes (87.8 MiB) |
| Diff | **0** |
| Actually changed | 27 bytes of instructions + 20 bytes tail SHA-1 |
| sha256 before | `fe918e2ac9558541aeef0a36ecc3de4f69343d593e45bef94be4cd7daac407cc` |
| sha256 after | `b135ea348aad83cf6c8c8f8120cd7427e911ed88b6eccce5c7505f9655267f3a` |
| Whole IPA | 318,866,950 bytes (304.1 MiB) |
| Whole IPA sha256 | `07849d9f27f58a77b053ed885461faaf63f0e75667a649ea662de8b2a910d325` |

---

## 10. Boundaries and risks

1. **The patch only fixes "the entry is visible"**. The live picture depends on the car actually streaming (`webcam_supported` true + sentry on + car allows mobile access + data link reachable). If the car doesn't stream, you land on "waiting for connection" or a prompt page — a link problem, not something UI gating fixes.
2. **Making `canShowWebcam` always true skips OTA-in-progress, not-parked, firmware-too-old prompts**; these were safety prompts, and forcing them away only hides them — when the real connection conditions aren't met it still fails.
3. **The two forced branches replace the "Sentry mode clip preview" entry with "Dashcam viewer"**. Both enter the same player but with different titles and stats; if you want to keep the original form, don't apply the second patch of section 4.2.
4. **Version-sensitive**. All offsets are bound to this package's Hermes version and RN build; after an app update all offsets invalidate and must be re-located per section 5 — the byte table can't be reused.
5. **Zero rollback cost**: swap back the original `main.jsbundle` and re-sign; no persistent writes.

---

## 11. Two pitfalls during location

- **Don't judge logic from the string table**. Hermes stores identifiers (property names, selector names) and string constants in separate tables; the same identifier appears a dozen-plus times in export objects, selector tables and i18n big objects, and most `grep` hits are export declarations, not the real check point. Only a "function-body `GetById` + following `JmpFalse`" counts as a logic point.
- **Decompiling a big bundle eats memory**. A 320 MB artifact on a 3 GB machine tends to OOM at the end and truncate the output; either add memory, or disassemble only and parse per function, and don't expect one full decompile to succeed.

---

## Appendix: full-flow quick reference

```
1. unzip → take main.jsbundle
2. read header 4 bytes to confirm Hermes + version
3. strings coarse filter for feature keywords → confirm feature and native classes exist
4. hbc-disassembler → full instructions; hbc-decompiler → pseudo-JS for logic
5. walk function_headers → name/offset/size
6. pseudo-JS locates the logic point → disassembly locates the instruction offset → file offset = function offset + instruction offset
7. apply equal-length replacements (boolean functions 78 00 5C 00 / branches Jmp + Unreachable padding)
8. recompute tail SHA-1
9. re-parse smoke test (function/string counts match)
10. zip → verify in-package sha256 → re-sign → install
```