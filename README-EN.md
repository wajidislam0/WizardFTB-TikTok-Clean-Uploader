# WizardFTB Uploader

## WizardFTB fork contacts

- TikTok: @wizardftb1
- Telegram channel: https://t.me/TopazClip
- Telegram account: @wizardftbl
- Discord: @wizardftbl

Original MIT license and original credits are preserved.

Intercepts and cleans TikTok upload metadata to preserve FPS and quality. It works in two layers: browser hooks + local MP4 patching.

## What this extension does

TikTok still lets a lot of recompression logic start from the front-end. If it sees fields like `tiktok_snap_shot_lite_params`, `canvas_config` or cloud-edit signals, it tends to recompress. If those signals are removed and the file reaches upload with the right structure, quality can be preserved.

In this extension I:

- intercept `JSON.stringify`, `fetch` and `XMLHttpRequest` to clean the payload before it leaves the browser
- keep the `WizardFTB method` caption signature in the final payload, with `@wizardftb1` as a clickable mention
- apply the local MP4 patch directly from the popup
- removed the old `moov/mvhd.matrix_b = 1` method
- also removed any dependency on the older `elst + 8` patch

## What gets cleaned during upload

```javascript
// Completely removed
draft
canvas_config
vedit_segment_info
tiktok_snap_shot_lite_params

// Forced to avoid recompression
cloud_edit_is_use_video_canvas = false
enter_post_page_from = 1
post_type = 3
has_original_audio = 1
application = 1 (when audio is selected)
```

## Clickable signature

The signature is injected only into the final publish payload:

```text
⚡︎ upload method ⚡︎ @wizardftb1
```

`@wizardftb1` is sent as a mention entity:

```text
user_id = 7414927374225081349
type    = 0
start/end calculated against the final caption
markup  = <m id="...">@wizardftb1</m>
```

## Technical flow

### Layer 1: JSON.stringify hook

Intercepts object serialization and cleans metadata before TikTok builds the final body.

### Layer 2: fetch interceptor

Intercepts publish/upload requests and reapplies cleanup to the body.

### Layer 3: XMLHttpRequest hook

Fallback because TikTok web switches between `fetch` and XHR depending on the screen/flow.

### Layer 4: offline MP4 patch

The current method no longer touches `mvhd.matrix_b`.

The patch now rebuilds the video track sample tables and adds fake samples at the end of the file:

```text
real video samples     = original stsz sample_count
fake video samples     = 8573
fake sample size       = 8 bytes
fake sample bytes      = 00 00 00 04 00 00 00 00
fake sample offset     = end of mdat, where those 8 bytes are appended
video mdhd.timescale   = 90000
video mdhd.duration    = 2269500
video elst.media_time  = 3000
video stts delta       = 1500
```

The popup recalculates `stco` for every track because `moov` grows. This matters: if `mdat` moves and only the video offsets are corrected, audio breaks. The new patch shifts audio and video correctly, but adds the 8573 fake offsets only to the video track.

## Current method: fake EOF video samples

The method was validated with this pair:

```text
original.mp4
patched.mp4
```

The working `patched.mp4` had:

```text
real video samples      = 1513
fake video samples      = 8573
total stsz sample_count = 10086
fake sample size        = 8
fake sample offset      = 32506323
fake sample bytes       = 00 00 00 04 00 00 00 00
preserved audio MD5     = da55cc811b2de67dac26e8621c8078f2
```

`apply_copy_attempt.py` recreated the concept on `original.mp4` without re-encoding:

```text
mdhd.timescale: 1000000 -> 90000
mdhd.duration: 25216667 -> 2269500
elst.media_time: 0 -> 3000
stts: 1513 real frames + 8573 fake samples
stsz: 1513 -> 10086 samples
stco: adds 8573 fake offsets pointing to the same end-of-file position
fake bytes: 00 00 00 04 00 00 00 00
```

Then I ported the script into `popup.js`. The JS output matched the Python output byte-for-byte:

```text
copy attempt.mp4    SHA256 FDB258A12A0E3A426ADD2EC3823F23DC231ACB640BE6575D9E9BACD21F246844
copy attempt js.mp4 SHA256 FDB258A12A0E3A426ADD2EC3823F23DC231ACB640BE6575D9E9BACD21F246844
```

Audio validation:

```text
audio MD5 original = da55cc811b2de67dac26e8621c8078f2
audio MD5 patched  = da55cc811b2de67dac26e8621c8078f2
```

The H.264 warning is expected:

```text
missing picture in access unit with size 8
Last message repeated 8572 times
```

That confirms the 8573 fake 8-byte samples are declared.

## How to use

Important: use both steps.

### Step 1: offline patch

1. Click the extension icon.
2. Select the MP4.
3. Click **Patch & Download**.
4. Use the generated `_clean.mp4`.

### Step 2: upload with the extension active

1. Open TikTok Studio.
2. Upload the `_clean.mp4`.
3. The extension cleans payload metadata.
4. Publish.

## Structure

```text
manifest.json        MV3 extension config
content.js           injects inject.js into the page
inject.js            JSON.stringify, fetch and XHR hooks
popup.html           local patch UI
popup.js             fake EOF video samples MP4 patch
repost_injected.js   Repost Remover
icons/icon128.png    icon
```

## Compatibility

- Chrome 90+
- Edge Chromium
- Firefox unsupported
- Safari unsupported

## Validation

```bash
node --check popup.js
node --check inject.js
node --check repost_injected.js
```

Functional test performed:

```text
popup.js generated the same file as apply_copy_attempt.py
audio preserved byte-for-byte
ffprobe read normal 25.216871s duration
video declared 10086 samples
```

## Troubleshooting

**"MP4 missing required tables"**

The file needs `mdhd`, `elst`, `stts`, `stsc`, `stsz` and `stco` in the video track.

**"This method does not support co64 yet"**

The file uses 64-bit chunk offsets. For now, the popup patch supports 32-bit `stco`.

**Broken audio**

This usually happens when `moov` grows and only the video `stco` is recalculated. The current version recalculates every track; if it still breaks, the file has a different structure and needs analysis.

**Video is still compressed**

- Confirm you uploaded the `_clean.mp4`
- Reload TikTok Studio
- Confirm the extension is active
- Test without selected promotional audio

## Disclaimer

- Use at your own risk
- Not affiliated with ByteDance
- Comply with TikTok ToS at your own risk
- Made for personal/educational use

## Credits

Reverse engineering based on:

- Editing News - original metadata interception concept
- Kuronai - initial upload-flow investigation
- NXT_Shark537 - current local fake EOF video samples method
- WizardFTB - rebuilt package/profile customization

Old methods used private remote servers. The point here is to keep everything 100% local: no file, payload or session gets sent to an external server.
