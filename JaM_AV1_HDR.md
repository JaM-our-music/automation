# JaM — AV1 and HDR video encoding

## Production standards

- Preserve the source resolution, frame rate and intended colour appearance unless the delivery format requires a change.
- Prioritise musical audio quality. Use the original mixed/mastered audio where possible and avoid unnecessary lossy re-encoding. For YouTube stereo delivery, use high-quality AAC-LC or Opus at 48 kHz, with 384 kbps as the published upload bitrate recommendation.
- Retain the original footage and high-quality production master. A compressed AV1 delivery file is not a replacement for them.
- Use AV1 when its compression efficiency justifies the encoding time and the intended platform or player supports it. YouTube accepts AV1 for HDR uploads.

## Encoding workflow

### 1. Inspect the input

```sh
ffprobe -v error -show_streams -show_format -of json "INPUT.mp4"
ffmpeg -version
ffmpeg -h encoder=libsvtav1
```

Identify the source codec, pixel format/bit depth, colour primaries, transfer function, matrix, range, frame rate, resolution and audio streams. Inspect existing HDR mastering and content-light metadata where present. For DJI footage, verify the recording mode if metadata is inconclusive.

### 2. Establish the colour workflow

- **PQ HDR:** preserve BT.2020/PQ and valid mastering-display/content-light metadata when the source is correctly graded.
- **HLG HDR:** preserve HLG if it is the intended delivery format, or perform a proper HLG-to-PQ conversion if PQ is required.
- **D-Log M or other log footage:** apply the appropriate colour-managed transform and grading for the intended SDR/HDR delivery.
- **SDR:** preserve SDR for normal SDR delivery; do not relabel it as HDR.

**Changing metadata does not convert colour values or create HDR.** A wrong transfer function or colour-space label can significantly distort the image.

For YouTube HDR delivery, use 10- or 12-bit video, Rec. 2020 colour primaries, a Rec. 2020 non-constant-luminance matrix, and PQ or HLG transfer characteristics. For PQ delivery, preserve accurate mastering-display and light-level metadata where available.

### 3. Encode a representative test

- Use `libsvtav1` when software AV1 encoding is appropriate. Select the preset and CRF based on the source, quality requirements, file size and encoding time. Use `yuv420p10le` when a 10-bit 4:2:0 deliverable is appropriate.
- Check the installed FFmpeg and SVT-AV1 versions before generating the command. Use the options supported by those versions.
- Ensure any required colour conversion is performed before tagging the output.
- If setting mastering and light-level metadata through SVT-AV1 parameters, use its documented `mastering-display` and `content-light` syntax: normalised chromaticity coordinates (0–1) and luminance in nits for the display; actual MaxCLL and MaxFALL values for the content. Do not copy integer-scaled coordinates intended for another encoder or invent mastering/light-level values.
- Compare picture quality, audio quality, output size and encode time using a representative clip before encoding the full film.

### 4. Verify the output

```sh
ffprobe -v error -select_streams v:0 -show_entries \
  stream=codec_name,pix_fmt,color_range,color_space,color_transfer,color_primaries \
  -of default=noprint_wrappers=1 "OUTPUT.mkv"

ffprobe -v error -show_streams -show_format -of json "OUTPUT.mkv"
```

Expected colour tags for HDR delivery:

| Field | PQ (HDR10) | HLG |
| --- | --- | --- |
| `color_space` | `bt2020nc` | `bt2020nc` |
| `color_transfer` | `smpte2084` | `arib-std-b67` |
| `color_primaries` | `bt2020` | `bt2020` |

These tags alone do not prove that the video was correctly graded. Check the bit depth, metadata and actual playback against the production master.

### 5. Delivery checklist

- [ ] Correct colour appearance in a colour-managed player.
- [ ] Expected resolution, frame rate, bit depth and audio streams.
- [ ] Accurate mastering-display and MaxCLL/MaxFALL metadata where applicable.
- [ ] No unacceptable compression defects or audible degradation.
- [ ] YouTube's HDR quality indicator appears after processing, if HDR delivery was intended.
- [ ] SDR playback also looks acceptable.

## Troubleshooting missing MKV HDR metadata

If valid HDR video has missing or incorrect Matroska container metadata, use `mkvmerge` to repair the container without re-encoding. Identify the actual video track first:

```sh
mkvmerge -J "INPUT.mkv"
```

Relevant `mkvmerge` options include `--colour-matrix`, `--colour-range`, `--colour-transfer-characteristics`, `--colour-primaries`, `--max-content-light` and `--max-frame-light`.

Only apply verified values consistent with the bitstream and actual grade. Remuxing does not change pixel values or repair an incorrect colour transform. Inspect the result with `mkvinfo` and `ffprobe`. Prefer producing correct metadata directly during encoding when supported by the installed tools.

## Maintenance

- Keep this document limited to current production standards and validated workflows. Remove superseded instructions; Git tracks changes.
- Generate commands for the actual source, intended delivery target and installed tool versions. Verify them against current upstream documentation before execution.
- Update JaM-specific settings or defaults when representative testing establishes a better configuration. Keep benchmark logs separately if needed.

## Reference documentation

- [YouTube HDR video requirements](https://support.google.com/youtube/answer/7126552?hl=en)
- [YouTube recommended upload encoding settings](https://support.google.com/youtube/answer/1722171?hl=en)
- [FFmpeg codec documentation — libsvtav1](https://ffmpeg.org/ffmpeg-codecs.html#libsvtav1)
- [SVT-AV1 source and documentation](https://gitlab.com/AOMediaCodec/SVT-AV1)
