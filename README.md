# FrameLUT v0.1.0

FrameLUT applies an explicitly supplied **3D `.cube` LUT** to a new, numerically verified RGB8 review movie. It does not change the input or choose a creative grade. This initial functional CLI is not a color-managed grading or mastering application.

## Install and run

Python 3.10+ with NumPy 1.24+, plus FFmpeg/ffprobe on PATH (tested with FFmpeg 7.1.6). A source checkout or extracted source archive:

```sh
python -m pip install .
python -m framelut --version
python -m framelut original.mov approved-look.cube new-review.mov
python -m framelut tagged-bt709.mp4 approved-look.cube new-review.mov --allow-bt709-yuv
```

Windows with Python launcher:

```powershell
py -m framelut "D:\Media\input.mov" "D:\Looks\look.cube" "D:\Review\graded.mov"
```

Use `--max-frames` (default 1,000; maximum 10,000), `--timeout` (default 300 seconds per operation), or `--ffmpeg` / `--ffprobe` for explicit trusted binary paths. Choose a new `.mov` path in a compatible local filesystem; an existing destination is refused. Output is **lossless PNG-coded RGB24 MOV** (after the requested LUT and, where explicitly permitted, conversion), not a small H.264 distribution file. It may be substantially larger than compressed camera media; playback compatibility depends on the player. Input and LUT hashes, output hash, actual decoded source/output frame hashes, audio verification and exact timing are printed as a JSON report to stdout after success. Redirect output to a new report path if desired; do not redirect to your original. Errors return 1; user interruption returns 130.

## Explicit code-value scope

- The supported LUT subset is 3D `.cube` only, `LUT_3D_SIZE` 2–64, optional `TITLE` and `DOMAIN_MIN`/`DOMAIN_MAX`, exactly N³ RGB triples in standard red-fastest order. No 1D, combined 1D+3D, unknown headers, nonfinite values or extrapolation. The LUT is supplied by the operator; rights and intended domain are their responsibility.
- Inputs are decoded 8-bit `rgb24`, `bgr24` or planar `gbrp` within documented full-range SDR scope. The LUT transforms normalized 8-bit RGB **code values**, not scene-linear light. For 8-bit YUV420/422/444 only, `--allow-bt709-yuv` opts into FFmpeg's explicit BT.709 matrix/range to full-range RGB8 conversion. Source stream must have known BT.709 primaries, matrix, transfer and TV/PC range; changing/unknown tags cause refusal. RGB conversion and chroma upsampling are not native YUV byte preservation. HDR, log, wide-gamut, alpha, high-bit-depth, interlacing, rotation and nonsquare pixels are not supported.
- Coordinates are clipped to the declared per-channel domain and evaluated with trilinear interpolation on the RGB grid. Output components are clipped to [0,1] and rounded half-up to the nearest 8-bit code. Out-of-range LUT values can therefore clip. For a self-authored identity LUT, this leaves accepted RGB8 decoded bytes identical. For a channel-swap LUT, actual decoded output equals the independently measured RGB channel permutation. This does not guarantee that a LUT from another tool reproduces that tool's tetrahedral interpolation, tone mapping, OCIO/ACES, gamut mapping, transfer handling or floating-point results.
- Output uses explicit RGB24 PNG-in-MOV. It is not tagged with assumed source/target primaries/transfer; actual output tags are reported, container metadata and chapters are not copied. Review files must be interpreted according to the explicitly chosen LUT/code-value workflow in a suitable player. Do not use this as an ACES/HDR/10-bit or production mastering substitute. A technical pass is not artistic approval.

## Media/timing/audio boundaries

Exactly one ordinary video stream with optional native audio streams, no extra data/timecode/subtitle/cover-art/attachment tracks. Local MOV/MP4 and Matroska family only, FFmpeg file protocol with an allowlist. Exact zero-origin constant decoded frame presentation times are required; supported rational rates are positive integer rates up to 60 fps and 24000/1001, 30000/1001, 48000/1001, 60000/1001. Frame dimensions and format must remain constant; maximum 4.2 million pixels/frame and the selected frame cap. Matroska's rounded timebase may fail exact timing for fractional rates. Trusted source media and trusted decoder binaries only; not a hostile-media sandbox.

PCM signed 16/24/32-bit little-endian, AAC and ALAC audio are eligible for stream copy into MOV if all decoded native audio timelines, metadata shape and canonical sample hashes survive exactly. Actual decoded audio sample frames must be continuous, nonnegative start and native rate/channels; no resampling, mixing, trimming, offset guessing or padding. Stream copy that changes gap/padding, timing or decoded sample hash is refused. Silent/video-only input is supported. Other audio/file cases fail closed. This does not prove encoded audio packet bit equality.

## Verification and safety

1. Compute SHA-256 and stat signature of source and LUT. Parse LUT locally. Probe actual decoded frame metadata and exact rational timing; audit audio frames and canonical decoded PCM float64 little-endian hashes/counts/shape/timing.
2. Decode source RGB8 frames and apply the chosen LUT, building expected frame hashes and a bounded-memory temporary RGB spool. Preflight disk storage conservatively.
3. Encode lossless PNG candidate in a private staging directory with the exact rational frame cadence; stream-copy eligible audio.
4. Independently probe and decode candidate. Verify every actual decoded RGB frame hash against expected transformed bytes, exact frame count/PTS/duration/fps/geometry, and canonical decoded audio hash, count, start, end, rate, layout and codec against source. The report distinguishes expected/source frame hashes and changed-frame count.
5. Rehash both source and LUT; if anything changed, refuse. Publish the verified candidate only via atomic no-clobber hard-link, or Windows no-clobber rename fallback. Filesystems without a suitable primitive refuse safely; existing files never overwritten. Links/reparse points refused. This does not establish a concurrent filesystem snapshot guarantee. Temporary candidates are removed on ordinary failures; no source deletion. A process crash may leave staging directory behind without altering existing originals.

## Tests

```sh
python -m unittest discover -s tests -v
```

Includes mathematical tests for independently evaluated nontrivial trilinear interpolation and RGB8 identity/channel swaps; actual synthetic media output/decoded PCM equality, fractional timing and YUV explicit conversion; malformed LUTs, partial output, unsupported timing/metadata, source mutation, hash mismatch and no-overwrite tests. Hosted Windows/Linux CI configuration is supplied; local synthetic tests do not verify production-footage QC, native Windows/macOS behavior, commercial installers, NLE import or grading/export compatibility.

Functional CLI only. No GUI or branding. No license added; repository visibility is not a redistribution license.
