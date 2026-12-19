# Part 3 — Scene Library

Reusable scene types, mapped to the videos already built. Pick a type,
change topic/title/labels/props, keep the movement grammar. Original
scenes every time — same family, new metaphor.

Project: `~/workspace/one-lens-daily-animated/` · Studio: `src/studio/`

## 1. two-character-contrast
Two identical figures, opposite behaviour. Fast one repeats the full
cycle 2–3 times; slow one approaches, hesitates in held poses, steps
back, never completes the act. Tempo difference IS the message.
- Pattern: V6 diving boards (hesitator never jumps, doer dives 3 cycles,
  splash + ladder climb). Poses: `peerDown`, `recoil`, `walk`, `dive`.
- Reuse for: overthinking vs action, fear vs courage, waiting vs starting.
- Props: symmetrical set cropped by frame edges, central void, one tiny
  accent at the decision point (red board tip).

## 2. daily-vs-big-effort
One does a little daily and visibly grows; the other strains at one huge
effort and ends seated. Growth must be physical: wall rows, steps, sun.
- Pattern: V5 brick wall vs rock (shrinking brick pile, walk-carry-bend-
  place cycle, sun rising with wall height, strain + slip + sit bowed).
  Poses: `carry`, `walk`, `climb`, `armsRaised`, `strain`, `sitBowed`,
  `wipeHead`.
- Reuse for: consistency, saving money, learning, fitness.
- English example title: "Small steps **every day** win",
  labels EVERY DAY / ONE DAY.

## 3. time-passing
Time shown visually, never explained in text: calendar pages flipping
JAN–DEC, sun rising, pile shrinking, hourglass draining, alarm snoozed
again and again while the year passes.
- Pattern: V3 alarm + calendar (one character, snooze beats, final line).
  Poses: `sleep`, `sitBowed`. Props: `Hourglass`, calendar pages in scene.
- Reuse for: procrastination, "tomorrow" lies, ageing parents, deadlines.
- Keep it to one character and one clear cause-effect if in doubt.

## 4. money-flow
Gold coins travel; who receives how much is the message. Keep density
LOW — V2 (tiers + coins pipe + friends walking) was rejected because sk
could not read the message. One flow, one contrast, nothing else moving.
- Pattern: simplified V2. Props: `GoldCoin` along a path with `cycle()`
  + `pulse()` fade, piles growing. Poses: `push`/`strain` for the worker,
  `idle` relaxed for the receiver, `sitBowed` at the end.
- Reuse for: salary vs boss, spending vs saving, rent, debt.
- Rule: if a viewer needs the caption, simplify until they don't.

## 5. phone-distraction
Chained to a glowing phone while time drains, vs phone face-down and
steady climb to a goal.
- Pattern: V7 (DISTRACTED scrolls, chain tightens, hourglass + time-coins
  into phone; FOCUSED climbs 5 steps to gold flag, arms raised).
  Poses: `scrollPhone`, `climb`, `armsRaised`.
  Props: `GlowingPhone`, `FaceDownPhone`, `Chain`, `Hourglass`, `Steps`,
  `Flag`, `SunGlow`.
- Reuse for: focus, attention, social media, study, deep work.

## Choosing and reusing

1. Match the topic to one type above; write the scene spec
   (MOTION_DIRECTOR.md) before coding.
2. Start from the pattern video's structure, but build the new file from
   `./studio` imports — do not copy an old V file wholesale.
3. Change at least: title, labels, main prop/metaphor, end state detail.
4. Approved topics so far: "Tomorrow never comes" (V3, Hindi original),
   brick wall (V5), diving boards (V6), phone (V7, first English).
   Hindi-title versions are not uploaded; English from V7 onward.
