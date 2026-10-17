Because decoding is the bottleneck, a faster GPU does little; these help:

- **Frame cache** — sized automatically to a quarter of your RAM (max 24 GB),
  so a whole working region of 4K frames stays in memory and re-scrubbing a
  stretch you are correcting is instant. Override with the `KINETRACE_CACHE_GB`
  environment variable if you want more or less.
- **Scrub window (several cameras)** — that one budget is shared by every
  camera shown in Sync all: each keeps up to about ±20 frames around the
  playhead (two thirds the way you are moving; behind, one keyframe interval
  when that fits, since a step back past it re-decodes a whole interval),
  filled in the background with the same decoder, so the pictures are exactly
  the ones reading the file from the start gives. Help → System Check… shows
  the window each camera got and a verdict; hiding cameras or Active view only
  gives the others more. 4 cameras at 4K need about 4 GB for ±20 (a 16 GB
  computer's whole budget); 10 cameras on 16 GB get about ±7.
- **Decode backend** — hardware decode roughly doubles *sequential* decode
  (long tracking runs) but is not automatically better for seeking. Measure
  your own footage, then apply the winner:

  ```
  .venv\Scripts\python.exe tools\bench_decode.py "D:\path\to\your4k.mp4"
  ```

  Apply with `KINETRACE_DECODE` = `auto` (default) | `msmf` | `hw` | `ffmpeg`.
  Pick one and keep it for a project: backends agree on frame numbering but
  differ marginally in color conversion.

---

[← Accuracy](Accuracy) &nbsp;|&nbsp; [Home](Home) &nbsp;|&nbsp; [Limitations →](Limitations)
