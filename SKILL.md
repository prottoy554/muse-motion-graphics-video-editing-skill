---
name: prottoy-reference-editing
description: PREMIUM MASTER editing style derived from Prottoy's 14 reference videos (Drive "skill video" folder, analyzed 2026-12-12; report ~/workspace/skill-videos/ANALYSIS.md, videos+contact sheets in ~/workspace/skill-videos/). Use for ALL of Prottoy's faceless Shorts/explainers, thumbnails and motion graphics unless he directs otherwise. Binding: ONLY his 5 colour palettes (UI + text colours from those codes only, one palette per design), his fonts (Orbitron/Hoover/Li Kaium Simanto/Hind Siliguri), Helio voice only, light premium cinematic + cartoon, fresh music every video, SFX everywhere no gap >3s, never reuse a clip/image, real images only, privacy blur rules. His direct instructions override this skill.
---

# Prottoy Reference Editing — Premium Master Skill

Derived ONLY from the 14 reference videos in `~/workspace/skill-videos/`
(ref-01…ref-14; contact sheets in `sheets/`). Every number below is
measured from those files (ffprobe, scene detection @0.4, loudnorm,
silencedetect, 2 fps contact sheets inspected frame by frame), not generic
advice. When a reference technique conflicts with Prottoy's standing rules
(dark bases in ref-12/13, emoji in ref-11, hot true peaks), the standing
rule wins and the technique is translated, not copied raw.

## 0. The style in one paragraph

One designed canvas, camera always moving (push/pan/track), almost no hard
cuts. Light palette background with a living grid/shadow layer. Kinetic
typography IS the caption system: small lead-in + ONE huge keyword, built
in sync with the voice inside the composition. One hero cutout object or UI
card per beat. One accent family (one of Prottoy's 5 palettes). A new
visual beat every 1.5–3 s, one dark pattern-interrupt beat at the pivot,
and a held CTA card for the final 2–3.5 s.

## 1. COLOUR LAW (Prottoy, 2026-12-12 — binding, everywhere)

App UI, video, thumbnail, graphics: **ONLY these 5 palettes. No other
colours for UI or text.** One palette per video/design. Light shade =
background, dark shade = text/accent. (Real photos/B-roll keep their own
colours; every designed element — bg, cards, type, shapes, highlights,
furniture — uses palette codes only. No pure white/black text: use the
palette's lightest/darkest shade instead.)

| Palette | Codes (dark → light) |
|---|---|
| Blue | #001D39 #0A4174 #49769F #4E8EA2 #6EA2B3 #7BBDE8 #BDD8E9 |
| Teal | #0B3D2E #145C46 #1E7A5D #2E9D74 #61B795 #A7D6C0 #EAF6F0 |
| Olive | #354C2B #4E653D #697E50 #859864 #A4B17B #C3CA92 |
| Light green | #688F4D #88B06D #A6CC8F #C6E6B3 #DBF2CE #EBFAE3 #F8FFF5 |
| Purple | #140917 #231029 #371B3E #4F2E52 #7A5B7E #AD97B0 #E2D8E4 |

### Role mapping (use exactly these pairings; contrast-safe)

| Role | Blue | Teal | Olive | Light green | Purple |
|---|---|---|---|---|---|
| Background | #BDD8E9 | #EAF6F0 | #C3CA92 | #F8FFF5 | #E2D8E4 |
| Surface / card | #7BBDE8 | #A7D6C0 | #A4B17B | #DBF2CE | #AD97B0 |
| Primary text | #001D39 | #0B3D2E | #354C2B | #688F4D* | #140917 |
| Accent (keyword/shape) | #0A4174 | #1E7A5D | #4E653D | #688F4D | #4F2E52 |
| Highlight box bg → text | #0A4174 → #BDD8E9 | #145C46 → #EAF6F0 | #354C2B → #C3CA92 | #688F4D → #F8FFF5 | #371B3E → #E2D8E4 |
| Dark beat bg → text | #001D39 → #7BBDE8 | #0B3D2E → #61B795 | #354C2B → #C3CA92 | #688F4D → #F8FFF5 | #140917 → #AD97B0 |
| Ghost word / grid lines | #6EA2B3 @ 25–40% | #61B795 @ 25–40% | #859864 @ 30–45% | #A6CC8F @ 35–50% | #7A5B7E @ 25–40% |

\* Light-green's darkest shade (#688F4D) is only mid-tone: use it for
LARGE bold type and shapes, never small body text on #F8FFF5. For
text-heavy videos pick Blue/Teal/Purple instead.

Rules:
- Rotate palette per video; log the palette in the production notes.
  Never mix two palettes in one design, never rainbow.
- Reference accents translate INTO the palette: ref-12's neon green →
  Teal accent on light teal bg (dark base only as the pivot beat);
  ref-13's deep red glass UI → Purple or Blue surface cards on light bg;
  ref-02 teal, ref-07 purple, ref-09 lime already map to Teal/Purple/
  Light-green. Red/orange/yellow/pink accents from references are NOT
  used — pick the nearest palette family instead.
- Shadows/glows use the palette's darkest shade at low opacity, never
  neutral black/grey.

## 2. Fonts (Prottoy's, in `~/workspace/brand-assets/fonts/`)

- **Li Kaium Simanto** (Unicode version, `Unicode/` folder) — big Bangla
  keywords and headings. This is the hero Bangla display face.
- **Hind Siliguri** — Bangla lead-ins, body, small text, captions support.
- **Orbitron** (`static/`, weights Regular→Black) — English tech/display
  headings, numbers, HUD/furniture labels, app names.
- **Hoover** (`Hoover_Complete/Fonts/OTF/`, Thin→Bold) — clean English
  sans for lead-ins, UI labels, pills, cards.
- Script/brush accent: only 1–2 emotional words per video (references:
  "fame", "Branding", "else will"); if no script face is loaded, use
  italic Hoover/Hind Siliguri instead — never fake it with an emoji font.

## 3. Canvas‌‌‌‍‌‌‌‍‌‌‌‌‌‌‌‍‌‍‍‍‌‌‍‍‌‌‌‍‌‍‌‍‌‌‌‍‌‌‍‍‌‌‍‍‌‍‌‍‌‍‌‍‌‍‍‍‌‌‌‍‌‌, layout zones, format

- Render **1080×1920, 30 fps** (references are 720×1280 masters; we render
  full HD). Duration: 12–30 s single-idea Short; up to ~60 s story/essay;
  5–10 s only for loops/background plates (ref-04/08/14).
- Safe zones (1080×1920): side margins 64 px; keep key text inside
  x 64–900 (right rail = platform buttons), y 200–1500 (bottom 250 px =
  platform caption/UI). Nothing important in the corners except furniture.
- Zones: furniture strip y 60–180 (channel/HUD/barcode, small);
  type zone y 220–780 (lead-in + keyword); hero zone y 720–1480 (cutout /
  card / character); footer/CTA zone y 1520–1700.
- Background is a designed, living layer, never flat: palette-light base +
  graph-paper or diamond grid in ghost shade (ref-01/02/14), soft
  window-light shadow drift, gentle vignette, dashed arcs/orbit lines,
  corner HUD marks (+, tiny labels), barcode/footer strip. Organic blob/
  star corner shapes with soft shadow (ref-14, ref-06) in surface/dark
  shade. Nothing fully static >3 s — shadow drift or slow scale always on.
- Ghost word: one oversized word (320 px+, ghost shade, cropped at frame
  edge) behind the subject for depth (ref-03/10).

## 4. Hook (first 1 second — non-negotiable)

Frame 1 already contains the hook: ONE giant word, a question, or a
striking object ("HIM?", "Wanna hear something crazy?", "STRATEGY", red
circle + rock-head, one lit figure in a grey crowd in ref-12). No logo
intro, no fade from black, no empty establishing shot, no greeting
preamble. Opening voice slow and clear (Prottoy's rule), payoff
hinted inside the first 3 s.

## 5. Kinetic typography‍‌‌‌‍‌‍‌‍‍‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‌‌‍‍‍‍‌‍‍‌‍‍‌‍‌‍‍‍‌‍‍‍‌‍‌‍‌‍‌‍‍‍‌‍‍‌‍ = the caption system

- NO bottom subtitle bar. Words live inside the composition (type zone or
  wrapped around the subject), appearing in sync with the voice,
  word-by-word; letter-by-letter only for short keywords.
- Every sentence = two levels:
  - **Lead-in:** 44–56 px, Hoover/Hind Siliguri regular or italic,
    primary-text shade.
  - **Keyword:** ONE word/phrase at **3–6× lead-in (150–260 px)**, Li
    Kaium Simanto (Bangla) or Orbitron Black/Hoover Bold (English), in
    primary-text or accent shade.
- Kinetic emphasis on ~5–20% of words only — never every word huge.
- **Marker highlight:** highlight-box pairing (dark box, light text)
  behind the single most important phrase per section (ref-05/13).
- **List build:** list items appear one per beat, stacked, earlier items
  stay visible (ref-12 "Clarity / Consistency / Confidence"; ref-05
  polaroids). Recap frame shows all items + the question/CTA.
- Numbers count up (ref-13 view counts); stats land with a pop + ding.
- Furniture type 28–36 px Orbitron, letterspaced, ghost/accent shade.

## 6. Imagery & UI components

- **One hero per beat:** real photo / 3D-object cutout with soft palette
  shadow (statue, chess piece, watch, phone, product, logo, character),
  centred or lower-third, slow push-in (scale +5–10% over the beat) or
  gentle rotate/float. Fresh downloaded media every video; never reuse
  the same clip/image twice in one video (hero bookend start/end is the
  only allowed repeat) and never reuse last video's media.
- **Real images only** — no glyph/SVG/emoji substitutes (ref-11's emoji
  is explicitly not copied). Nano Banana generation when no good real
  image exists.
- B-roll/clips only as small rounded-corner inset cards or polaroids
  (paper-clip/string motif for lists) — never full-screen.
- **UI component kit (from ref-13, translated to palette):** pill/badge
  labels that expand ("my portfolio" → section title), surface cards with
  soft shadow + 24–32 px radius stacked with parallax, progress/skill
  bars that fill left→right over ~600 ms, avatar circles + star rows for
  reviews/social proof, count-up numbers, phone-in-hands card with app
  icons + role label chip (ref-12 "Designer/Developer").
- **Recurring character motif (ref-12):** one faceless/silhouette figure
  can carry a whole video (crowd → spotlight → podium). Use sparingly;
  cartoon elements allowed (Prottoy's light-cinematic + cartoon rule),
  whole character moves (hands/feet), inner parts animate separately —
  never whole-image bob.
- Persistent furniture across beats: footer name/channel strip, barcode,
  corner marks. Telegram promo per standing rules, small.

## 7. Pacing, motion‌‌‍‍‍‌‌‍‍‌‌‌‍‌‍‍‌‌‍‌‍‌‍‌‍‌‍‌‍‌‌‍‍‌‍‍‍‌‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‌‍‌‍‌‌‌‍, transitions (measured)

- **One-canvas continuous motion.** Hard cuts are rare: references run
  0–10 cuts/video, median ≈0.2 cuts/s (ref-12: 1, ref-13: 0, ref-14: 0).
  Camera pushes/pans/tracks; elements enter/exit inside the shot. Do not
  jump-cut every sentence.
- **Beat cadence:** new visual beat (word/object/card) every **1.5–3 s**;
  re-hook at ~15/30/50 s on longer pieces. Holds of 2–3 s on statement
  frames are fine if bg/character keeps micro-motion (ref-12).
- **Entrances 250–400 ms ease-out:** scale-pop (0.9→1.0 + fade), slide
  40–80 px, whip-blur, palette flash, morph (pill→card, icon→label,
  ref-13). Vary entrance direction beat to beat. Exits: scale past
  camera, blur out, or slide — never vanish/pop-off.
- **Contrast rhythm:** light beats alternate with ONE dark beat at the
  emotional pivot (~40–60% in): dark-beat pairing, small light text,
  then back to light (ref-03/05/06/10/11). ref-12/13 run dark bases —
  do NOT copy the base; Prottoy rejected dark UI. Borrow their motion,
  character and UI kit on a light palette base.
- Section changes can flip light↔surface tint (ref-13 dark→pink→white
  sections become light→surface→light in palette shades).

## 8. Audio

- **Helio voice only**, Bangla, slow clear opening; voice explains each
  action at the exact moment it happens on screen.
- **Fresh downloaded background music EVERY video** (Mixkit first, free
  licence), track logged; never rotate Carefree/Spring In My Step.
- **SFX everywhere**, varied/layered: whoosh on transitions, pop on
  keyword, ding on highlight/stat, riser into the dark beat, sting on
  CTA. **No SFX gap >3 s**, full timeline.
- Continuous bed, no silence gaps ≥0.7 s. Master **−14 LUFS integrated,
  true peak ≤ −1 dBTP**, music 18–24 dB under voice. (References run
  −8.7…−23 LUFS with peaks up to +2.5 dBTP — do not copy the hot peaks.)

## 9. End card

Final **2–3.5 s**: ONE held CTA card — comment keyword / DM / channel +
Telegram (t.me/codingbrother1) per promo rules. Static
hold, subtle zoom only, no new elements. Statement endings ("NOBODY else
will", "Grateful For Your Time") count as CTA cards when paired with the
promo furniture.

## 10. Production workflow (step by step)

1. Pick ONE palette + log it. Pick fresh music (Mixkit) + log track.
2. Script → beat map: one beat per 1.5–3 s; mark hook (≤1 s), keyword
   per sentence, list builds, dark pivot beat, CTA card.
3. Assets: fresh real cutouts/cards/B-roll per beat (no repeats);
   Nano Banana if no good real image. Privacy check on any screen
   recording (sticky spot blur on personal details only; site/section
   names stay visible).
4. Build canvas: palette bg + grid/ghost word/furniture living layer.
5. Animate beats on the one canvas (entrances §7), kinetic type synced
   to Helio voice (§5).
6. SFX pass: fill every transition/keyword/highlight; verify no gap >3 s.
7. Mix −14 LUFS / TP ≤ −1 dBTP. Render Remotion with `--concurrency=1`
   (default concurrency bakes mosaic tiling on this box).
8. Frame-by-frame self-QA (contact sheet 1–2 fps + spot-check joins);
   fix and re-render if below bar — never upload mediocre/broken.
9. Thumbnail from the same palette + keyword type; upload pack with
   honest conditions card for offers (never lead with "BD not eligible").

## 11. QC checklist (before delivery/upload)

- [ ] Hook visible in first 1 s; opening voice slow/clear
- [ ] ONLY palette codes for UI/text; one palette; roles per §1 table
- [ ] Light base; dark only as pivot beat; living grid/shadow bg
- [ ] Every sentence: small lead-in + one huge keyword, synced to voice
- [ ] Fonts: Li Kaium Simanto Bangla keyword / Hind Siliguri body /
      Orbitron-Hoover English; no Bangla in Orbitron/Hoover
- [ ] Beat every 1.5–3 s; nothing static >3 s; entrances 250–400 ms
- [ ] No repeated clip/image; fresh music track logged; SFX gap ≤3 s
- [ ] Real images only; no emoji/SVG substitutes; privacy blur sticky
- [ ] End CTA held 2–3.5 s; −14 LUFS, TP ≤ −1 dBTP
- [ ] Frame-by-frame QA done; comments ON verified after upload

## 12. Adding new references (Prottoy keeps uploading)

New videos land in Drive folder "skill video"
(id `1KhVwo3u2e1kdubO6ZP9dA8NVdTzbemqD`). To extend this skill:
1. List the folder (`hatch_gws_cli drive files list`), diff IDs against
   `~/workspace/skill-videos/` + ANALYSIS.md, download new ones as
   ref-NN.mp4 (`drive files get --output … alt=media`).
2. Analyze each: ffprobe, scene cuts @0.4, loudnorm, silencedetect
   (−40 dB, 0.7 s), 2 fps contact sheet into `sheets/`, inspect visually.
3. Append findings to `~/workspace/skill-videos/ANALYSIS.md`; fold only
   genuinely new techniques into this skill (standing rules and the
   colour law‌‍‌‍‌‍‌‍‍‍‌‌‌‍‌‌‌‍‌‌‍‍‌‍‌‌‌‍‍‍‌‌‌‍‌‌‌‍‌‌‌‍‌‍‍‍‌‌‍‍‌‍‌‍‌‌‍‍‌‍‌ always win over reference habits).
4. Report what the new references added/changed — never invent details
   not seen in frames or measured in audio. SFX type/music genre cannot
   be identified by measurement alone; say so when relevant.

## 13. Motion density‍‍‌‍‍‍‌‍‍‌‌‍‌‍‍‍‌‍‍‍‌‍‌‍‌‍‌‌‌‍‌‌‌‍‌‍‍‌‌‍‌‌‍‌‌‍‌‌‌‍‍‌‍‍‍‍‌‍‍‌‍ + image/lighting law (added 2026-12-12 after demo V1 rejection)

Prottoy rejected demo V1: "motion graphics koi?" + "ulta palta image".
V1 failed because elements entered once then sat still, and heroes were
rectangular photo cards with their own baked-in background. Binding fixes:

### Motion density — something moves in EVERY second
- No 1-second window without visible motion. Verify with frame-diff
  (tblend=difference + signalstats): lowest 0.5 s window mean YAVG diff
  must stay > ~0.5; overall mean ~3 (demo V2 measured 0.58 min / 3.0 mean).
- Every element has TWO motions: an entrance (250–400 ms, varied
  direction, spring overshoot) AND a continuous idle motion (float bob
  ±12–20 px, tilt ±2°, pulse scale ±1.5–3%, shimmer sweep, orbit rotate,
  particle drift, grid drift, ghost-word slide, barcode/bar animation).
- Kinetic type is per WORD (lead-in words stagger 3–4 frames, slide+rotate)
  and per LETTER for short English keywords (slam from above/below,
  elastic settle). Keyword: elastic spring (damping ~8.5) + rotation
  settle + living pulse + pulsing glow shadow.
- Transitions whip/morph: outgoing beat exits opposite direction with
  zoom-through scale + rotation; never fade-only, never hard cut.
- Camera never stops: push/pan/tilt oscillation + 3-layer parallax
  (bg grid slow, ghost/orbits mid, hero fast).
- UI kit animates: skill/progress bars fill with % count-up + shimmer,
  pills pulse with shine sweep, stacked cards fan in with rotation,
  swatch/list cards stagger-pop and bob out of phase, count-up numbers
  pop per integer with orbiting dots, CTA confetti burst + pulsing buttons.

### Image treatment (from ref-02/05/06/10/13)
- Heroes are CUTOUTS sitting directly on the canvas — never rectangular
  photo cards with baked-in background. Remove bg (rembg isnet model in
  ~/workspace/skill-videos/demo/v2/venv), trim to bbox, place large
  (hero height ~40–45% of frame), often overlapping the accent disc.
- Accent disc/shape BEHIND hero (ref-10 red disc → palette gradient disc,
  centred on hero, pulsing), glow halo behind hero, soft contact shadow
  ellipse under hero that breathes opposite the bob.
- Directional drop-shadow on cutout: offset down-right (~26/38 px),
  blur ~30 px, palette-dark at 35–55% — light comes from upper-left.
- Every image must belong to the beat (camera character for hook,
  clapper for motion, megaphone for keyword, rocket for pivot) —
  no random stock, no fake text/hex labels inside images; regenerate
  or crop clean. Fresh images every video, never repeated in one video.
- Inset clips/cards: rounded 24–36 px, soft shadow, slight tilt,
  ~55–80% frame width, staggered fan/stack entrances.

### Lighting model (from ref-02/05/06/10)
- Light canvas: radial gradient, palette-light centre glow → surface
  shade at edges; vignette (palette-dark ~22% at corners).
- Window-light: 1–2 diagonal translucent light bands drifting slowly
  across the canvas (ref-02), plus faint graph grid drifting diagonally.
- Hero lit upper-left: bright rim/glow halo behind, shadow down-right,
  contact shadow grounding it. Text gets soft palette glow shadow,
  never flat. Dark pivot beat: radial accent→dark gradient + glow disc
  behind hero so the subject pops (ref-10/12 spotlight).

### Font limit (measured in demo V1/V2)
- Li Kaium Simanto breaks Bangla conjuncts in Chrome/Remotion
  (স্টা, দ্দ render broken). Use Kaium ONLY for simple non-conjunct
  Bangla keywords (চলমান, বিশাল, নয়, নীল); conjunct-heavy keywords
  (নতুন স্টাইলে, চৌদ্দটা ভিডিও, subscribe করো) use Hind Siliguri 600.
  Orbitron = English display/numbers, Hoover = small English labels.

## 14. Premium polish round (demo V3, 2026-12-12 — Prottoy approved V2, asked more)
- Heroes: photoreal-leaning 3D product/object cutouts (glossy materials, glass/chrome reflections, studio rim light) beat cute flat cartoon for "premium"; character only where the beat needs one. Prompt: plain solid light bg (easy rembg), upper-left light, no text.
- Keyword motion: anticipation squash (~0.82 scale, 5 frames before) -> elastic slam -> shine sweep clipped to glyphs (background-clip:text gradient) -> living pulse. Marker highlight draws on (scaleX 0->1, origin left).
- Fill every zone: no empty lower third. Filler UI kit: dancing waveform bars, self-drawing mini chart (stroke-dashoffset + pulsing end dot), orbiting label chips around hero (ellipse orbit, counter-rotate labels upright).
- Transitions: whip + blur proportional to transition velocity (max ~14px) for motion-blur feel.
- Lighting: 3 drifting window-light bands, hero rim glow (light drop-shadow upper-left) + directional shadow down-right, disc pulse synced ~2Hz.
- Type contrast: lead-in ~48px, keyword as large as fits WITHOUT clipping — check sheet: multi-word Bangla keyword caps ~182px, subscribe-type mixed ~138px at 1080 wide; single Kaium word can go 260px.
- Audio: fresh SFX pool per video too (Mixkit preview files assets.mixkit.co/active_storage/sfx/{id}/{id}-preview.mp3 work when plain path 403s); two-pass loudnorm to hit exactly -14 LUFS.

## 15. Image sourcing system (Prottoy, 2026-12-12 — binding)
1. **Human images FIRST.** For every beat/hero, search the web (Google-style
   image search, e.g. /opt/hatch/bin/image-search) and download a REAL HUMAN
   photo that fits the beat (creator with camera, editor at desk, presenter/
   megaphone, celebrating creator). Cut out with rembg (isnet), trim bbox,
   premium lighting treatment per §13 (glow disc, directional shadow,
   contact shadow, float/tilt, orbiting chips) — like ref-06/10 heroes.
2. **Cartoon ONLY when no good real image exists** for that beat after a real
   search. Justify the cartoon fallback in the production notes. Generated
   3D/cartoon heroes (Nano Banana) are the fallback, not the default.
3. **Licence:** prefer free-licence human photos — Pexels / Pixabay /
   Unsplash / Wikimedia. Never watermarked stock (Shutterstock etc.),
   never clearly-copyrighted celebrity photos. Log source URL + licence
   per image in production notes. Check the cutout visually before render:
   subject + prop must survive rembg (camera in hands etc.), edges clean,
   no halo/fringe; if a cutout fails, pick another photo, don't ship it.
4. **Use ALL our skills/repos together** for video work: pro-video-editor,
   faceless-shorts, ai-video-editor, video-editing-skill,
   tutorial_video_production, contentskills, prottoy-reference-editing
   (this skill), video_delivery_qc (~/workspace/custom-skills/). Apply the
   relevant technique from each (pipeline, captions, QC, upload pack) and
   note in production notes which skills were used.

## 16. Deep re-analysis‌‍‍‍‍‍‍‍‌‌‍‌‌‍‍‌‌‌‍‌‌‌‍‍‌‌‍‌‍‍‍‌‍‍‍‌‍‌‍‍‍‌‍‍‍‌‍‍‍‌‍‌‌‌‍‌‌‌‍‌‌ 2026-12-13 (Prottoy order — binding additions)
Full per-video frame-by-frame notes: `ANALYSIS-DEEP.md` in this folder
(14 videos, 2 fps sheets inspected, cuts/durations measured). Key additions:
- **One canvas + moving camera** (push/pan/track/zoom-past); cuts ≤~0.25/s.
  Premium refs (05/13/12/07) have fewest cuts. Morph/whip/flash/split-wipe.
- **Background designed**: grid (graph/dot/diamond) + drifting window-light
  shadow + corner organic shapes cropped by frame + furniture (barcode,
  microtext, + marks) + ghost word behind hero. Never flat, never static.
- **Foreground layer mandatory**: particles (dust/money/sparkles) or blurred
  props whipping past camera; 3 depth layers minimum.
- **Metaphor per beat + assembly animation**: draw-on lines (heartbeat,
  map, orbit), puzzle snap, highlight draw, bars fill, count-up, polaroid
  string, disc stage. Fades alone are below bar.
- **Type choreography**: tiny lead-in vs giant keyword (3–6×), stacked,
  overlapping hero, inside shapes, travelling with camera; one serif-italic/
  script emotional word per video. No bottom captions.
- **List-build + recap**: items stay visible; recap frame + question/CTA.
  Bookend motif returns; held CTA 2–3.5s.
- **Design changes EVERY video** (Prottoy 2026-12-13): same language, new
  palette (rotate his 5), new hero items/characters, new layout/metaphors.
  Literal demo copy and box-type card graphics are REJECTED. Logos (app/
  site/channel/any) small at side, animated, never big in centre.
- Missing in current edits: camera choreography, ghost/furniture layers,
  window-light drift, foreground particles, metaphor assembly, type-hero
  overlap, list+recap, bookend. Fix these before claiming premium.

---

## Credit (do not remove)

This skill was created by **Prottoy Das (প্রত্যয় দাশ) — Coding Brother**.
- Telegram: https://t.me/codingbrother1
- YouTube: https://youtube.com/@codingbrother-b7c

© 2026 Prottoy Das. All rights reserved. If you share this skill or make videos with it, keep this credit intact and mention Coding Brother.
