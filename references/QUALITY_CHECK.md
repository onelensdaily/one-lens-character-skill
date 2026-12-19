# Part 4 — Quality Check

Run every video through this before showing sk. Script:
`scripts/quality-check.sh <video.mp4>` (ffprobe + frame sheet).

## Automated (script)

- ffprobe: duration 15s or 18s, 1080×1920, 30 fps, H.264 + AAC.
- Frame sheet at ~1s / 5s / 10s / end extracted next to the video.
- Flat black animation compresses to roughly 1–2.5 MB at CRF 16–18;
  that is expected, not a quality fault. Render CRF 16–18 always.

## Visual (look at the frame sheet)

- [ ] English title readable on a phone, gold word clear, not clipped
- [ ] English labels readable, not hidden behind heads or props
- [ ] Message clear in one look at 1s and at the end frame
- [ ] Character proper: round faceless white head, grey far limbs,
      every limb attached, no broken/floating limbs, smooth poses
- [ ] One locked scene, pure black, 60–70% empty space, one accent colour
- [ ] End contrast held ~2s, loop point clean, no end card
- [ ] Watermark "+ ONE LENS DAILY" present, no other creator's marks
- [ ] No subtitles, no big captions, no emojis, no Hindi text

## Audio

- [ ] No voiceover. Slow piano `music-v2.wav` only (royalty-free,
      self-generated). State plainly if music mood was not checked by ear.

## Caption (English, global audience)

- [ ] Hook line = title message
- [ ] 2–3 line explanation, one takeaway line
- [ ] Follow line with 7:30 AM / 7:00 PM slots, @onelensdaily
- [ ] Hashtags: motivation/psychology/focus family, no location,
      no tags, no phone number

## Delivery rules

- Deliverable in `~/workspace/your_files/` with a dated name.
- Show sk the video first with upload / change options.
- **Upload only after his explicit approval.** Rejected or Hindi-title
  versions are never uploaded.
- Tell sk anything not verified (e.g. music not checked by ear).
