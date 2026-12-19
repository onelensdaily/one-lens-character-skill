# Part 2 — Motion Director

Turns a topic in simple words into a scene spec, then into a video.
Original in-house system; the spec format lives in code at
`~/workspace/one-lens-daily-animated/src/studio/sceneSpec.ts`
(type `SceneSpec`, worked example `EXAMPLE_SPEC`, checks `validateSpec`).
A fill-in copy is at `templates/scene-spec.example.json`.

## Step 1 — Topic to message

- Topic stays in motivation / psychology / money facts.
- Write the message as one English sentence a child reads in one look.
  That sentence becomes the title. Max 8 words. One gold word.
  - Good: "Your **phone** is eating your life"
  - Good: "Small steps **every day** win"
  - Bad: anything needing the caption to understand.
- If sk sent a reference Reel: analyse it in detail, tell him the style
  and the proposed original topic, build only after his yes. Same style
  family, different metaphor/labels/title/music — never copy the scene.

## Step 2 — Fill the scene spec

Every field, no blanks:

- `topic`, `title`, `goldWord` (must be a word in the title)
- `sceneType`: one of `two-character-contrast`, `daily-vs-big-effort`,
  `time-passing`, `money-flow`, `phone-distraction` (see SCENE_LIBRARY.md)
- `scene`: one locked black scene, props named, 60–70% empty black space
- `characters[]`: English ALL-CAPS label (1–2 words), pose names from
  `poses.ts` in story order, one-sentence action, tempo
  (`fast` repeats the full cycle 2–3 times, `slow` hesitates and never
  completes the act, `steady` progresses to the end)
- `accent`: the single accent colour and where it sits — decision point
  only (gold flag/coins/sun, tiny red tip). Everything else black/white/grey
  plus at most muted prop colour.
- `durationSeconds`: 15 default, 18 only when cycles need room
- `hook`: what reads in the first 2 seconds
- `endHold`: end contrast held ~2s, then seamless loop, no end card
- `music: "music-v2.wav"`, `voice: "none"` — always. Slow piano only,
  self-generated royalty-free track; never a reference video's audio.
- `caption`: English hook line, 2–3 line explanation, takeaway, hashtags.
  Follow line: "Follow @onelensdaily for daily motivation and psychology
  facts — new Reels at 7:30 AM and 7:00 PM." No location/tags/phone.

Run the spec past `validateSpec` mentally (or in code): gold word in
title, title ≤8 words, labels ALL CAPS ≤2 words, hook and end hold set.

## Step 3 — Timing plan (15s default)

- 0.0–1.0s: title fades/slides in; hook contrast already visible.
- 0.5–12.2s: action. Fast character repeats full cycle; slow character
  holds hesitation poses with small increments. Growth (wall, steps, sun,
  draining sand) progresses steadily so the end state is earned.
- 12.3–13.1s: winner reaches end pose (arms raised / seated bowed).
- 13.1–15.0s: end contrast held ~2s. Loop back to start state.
- Movement: smoothstep `seg()` windows and sine swings only. Slow, tired,
  heavy. Fast character may move at walk/run speed; never bouncy.

## Step 4 — Build from the spec

1. Tell sk topic + exact scene/message first; build only on his yes.
   Give a time estimate (~15–20 min) and a progress note if it slips.
2. New file `src/V<n>.tsx`, import `{ Figure, Title, SideLabel, Watermark,
   ...poses, seg, lerp }` from `./studio`. Register `OneLensV<n>` in
   `Root.tsx` (1080×1920, 30 fps). Do not edit old V files.
3. One locked scene, pure black, English title top whole duration,
   tiny English labels, "+ ONE LENS DAILY" watermark low in frame.
4. Render CRF 16–18 to `~/workspace/your_files/` with a dated name.
5. Quality check (QUALITY_CHECK.md), then show sk first.
   **Upload only after his explicit approval.**
