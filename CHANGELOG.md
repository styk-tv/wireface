# Changelog

All notable changes to **wireface** are recorded here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions follow [SemVer](https://semver.org/).

## [Unreleased]

## [1.5.0] — 2026-12-08

The live editor gets its address, and the faults found by the first site to
embed the 1.4 editor are mended. No call changes its signature or meaning.

### Changed
- The README leads with the live demo, [styk.tv/research/wireface](https://styk.tv/research/wireface):
  the editor of this release's line, running in a page, with that site's faces.
  The package's homepage, on npm, is the same page.
- The design notes (`SPEC.WIREFACE.*`) are no longer kept in the repository;
  the README, the examples and this changelog describe the library.

### Fixed
- **A channel gain of 0 was read as 1.** `setChannelGain(name, 0)`, and a
  preset carrying a gain of 0, left the channel moving the face at full
  strength (`gain || 1`). A gain of 0 now switches the channel off: the face
  is drawn with that channel at 0. Only a gain that is not a number counts as
  1. In the editor this is what the light on each channel knob sets, so a
  channel switched off there went on moving the face, the idle sway and the
  blinks included (measured at a channel value of 0.4: `jawOpen` moved the
  mesh 0.0703 with its light on and 0.0703 with it off; off is now the face at
  rest). For 29 of the 30 channels, 0 is where they rest; `viseme_sil` rests
  at 1, so switching it off takes the silence shape away instead.
- **Editor: the player's buttons ran into each other on a narrow deck** (a
  window 900–1320 px wide with the panels open). The views on the right are no
  longer squeezed, and under 500 px of deck the transport takes a line of its
  own.
- **Editor: the label under the waveform could name a sound that was not
  loaded.** Choosing a face tuned on another sound wrote "… (re-load to play)"
  over the loaded one, and a first open could end on "test-tone (re-load to
  play)" with the sample voice loaded. The label now always names the loaded
  sound; the sound a face was tuned on is a hint in its tooltip.
- Editor: `window.WIREFACE.captureBuffer` (a handle for tests) reads the live
  recording, not the empty one from start-up.
- The suite's jump checks read the hop at every frame drawn, not by the wall
  clock: on a slow software renderer (a CI runner) they had failed while the
  face hopped as it should.

## [1.4.1] — 2026-12-05

The release that carries 1.4.0's work. The `v1.4.0` tag was never published:
the publish gate ran the suite on a Linux runner and refused it, for the fault
fixed here.

### Fixed
- **The first streamed run of an instance could carry a 20 ms step in its sound
  on Linux.** An audible run waits for the audio clock before its chunks are
  placed, and took the clock's first reading as good. Where the output is slow
  to start — Chromium on Linux, a null output device — that first pairing of
  the audio clock with the page clock is a whole device buffer away from every
  one after it (measured: 20.0–21.4 ms from the rest, which stay within 5 ms of
  each other; on macOS every reading agrees to 0.1 ms). The run's first chunks
  were placed by it, and the chunks after them, placed properly, overlapped
  them or left a gap; its sound also started that much off its lips. The run
  now waits until two readings in a row agree, within 5 ms — one more 10 ms
  step before the first run of an instance starts. A context that is brand new
  can no longer be taken as ready on its first reading either, which made a
  run cut at once sometimes sound for an instant. Covered by a new check that
  gives the clock a first reading 30 ms off.

## [1.4.0] — 2026-12-05 (tagged, not published)

Two lip-sync methods, the shape of the lips, and a rebuilt editor. Additive:
every 1.3 call keeps its signature and meaning, and at their defaults the new
settings draw the face 1.3.0 drew.

### Added
- **Two lip-sync methods, switchable and tunable:** `setLipSync(partial)` and
  `getLipSync()`. `blend`, the analysis the library has used so far, stays the
  default and its output is unchanged. `classic` is the analysis the editor
  example carried as its own, now in the library: the jaw follows the
  loudness of the waveform, and one mouth shape is chosen per frame by the
  band that leads. On the bundled sample the mouth holds 2.3 shapes at once
  under `classic`, 3.9 under `blend`. Each method has its own `gate`,
  `smoothing` and five frequency `bands` (`low`, `mid`, `high`, `sib`, `air`,
  in Hz). The settings hold for `play()`, `attachAudio()` and `pushAudio()`;
  sound already queued by `pushAudio` keeps the settings it was pushed under.
- Presets carry the lip-sync settings: `getPreset()` returns them as
  `lipSync`, and `loadPreset()` applies them when present. A preset without
  the key leaves the settings as they are.
- **Six `renderConfig` keys for the shape of the lips**, apart from what the
  sound does to them. At their defaults the mouth is the one v1.3.0 draws.

  | Key | Range | Default | |
  |---|---|---|---|
  | `mouthWidth` | `0.5..1.8` | `1` | width of the mouth, corner to corner |
  | `lipUpperAmp` | `0..3` | `1` | how far the upper lip lifts as the mouth opens |
  | `lipLowerAmp` | `0..3` | `1` | how far the lower lip drops |
  | `lipPeak` | `0.15..0.85` | `0.45` | where a lip reaches its full height, from the middle (`0`) to the corner (`1`) |
  | `lipBow` | `-2..4` | `1` | how far the middle of each lip sits below its two high points; `0` is level, below `0` the middle rises above them |
  | `lipRound` | `0..1` | `0` | `0` draws each lip through five points, corners pointed; `1` draws it as the arc of an ellipse |

  They shape the drawn lip lines and, with `mouthAnchor` on, the mesh around
  the mouth, at rest as well as in speech. They are set with
  `setRenderConfig()` without a rebuild and travel in presets; a preset
  without them leaves them as they are. A value outside its range is clamped
  to it, and one that is not a number is ignored.

### Fixed
- **The face never blinked.** The idle blink wrote the eyelid targets, and
  the mood blend, which runs later in the same frame, wrote them again with
  the mood's own value, so the eyelids only ever showed the mood. A blink
  is now a pulse of 0.2 s laid over the mood's eyelids, every
  1.5 to 5 s: `sleep` stays shut, `fear` keeps its wide eyes between blinks,
  and a blink is not stepped over at a few frames a second. As before, no
  blink starts while an eyelid is held with `setChannel`.
- **Audible streams crackled.** With `{ audible: true }` every chunk is its
  own buffer source, and three things spoiled the joins between them:
  - *Placement.* Each chunk was placed by a fresh reading of the audio clock,
    which is good to about a tenth of a millisecond: most joins were a few
    samples open or doubled. A chunk that continues its run now starts on the
    sample the last one ended on.
  - *Rendering.* A browser renders each source alone. Where the chunk's rate
    is not the context's, the last sample of a chunk has no successor to be
    interpolated towards and the frames after it are extrapolated — a click
    wherever the speech turns at a join. Chunks of a run now overlap by 5 ms
    and crossfade.
  - *Start-up.* A new `AudioContext` cannot say when a chunk will sound until
    its output device has started (75 ms; most of a second on a cold device).
    Chunks placed in that time sounded late, and the ones after them played
    on top of them. The first run of an instance now waits for the clock and
    starts whole, its lips with it. Where the browser refuses audio (no user
    gesture yet) the lips go on alone after 0.3 s and nothing is scheduled.

  Recorded at the output and compared with the same speech as one buffer
  (12 s, 50 ms chunks of 22.05 kHz in a 48 kHz context): 203 of 238 joins
  were not sample-exact and the first chunks overlapped by up to 57 ms; now
  0 of 235, no overlap, and the worst sample is off by 0.004 of full scale.
- `examples/behaviours.html`: giving another face the floor mid-utterance
  had both faces sounding at once; the speech now changes hands as the first
  face runs out. A second click while the sample was loading left a second
  sender running.
- `examples/playground.html`: the first click on play paused instead of
  playing when the page had started "playing" before any user gesture.

### Changed
- **`examples/editor.html`, rebuilt** (its own tag moves from v011 to v013):
  - *Both lip-sync methods.* The editor has `classic` (its own analysis so
    far, and still what it opens on) and `blend` (the library's), a switch
    between them, and for each its gate, smoothing and five bands. A band is
    a bar on a logarithmic axis whose edges are dragged or typed in hertz;
    an LED beside it shows what the band holds as the sound plays.
  - *Band mutes.* A click on a band's name mutes it; Shift-click mutes the
    others, to hear it alone. A muted band is cut out of the sound itself
    (a sixteenth-order low-pass below it and high-pass above it, added), and
    the lips listen after the cut, so the ear and the mouth lose the same
    thing. Recorded at the output on the bundled sample, for the four bands
    the sample fills: the middle of a muted band is 33 to 87 dB down, the
    band as a whole 11 to 19 dB (a cut is 3 dB down at the band's edge),
    and the middles of the other bands are within 0.1 dB. Mutes are for
    listening and are not saved in a persona.
  - *Channels.* The thirty horizontal bars are now a strip of micro knobs,
    an LED over each, in four groups by what moves the channel: the sound
    (nine), a recorded track (eight), the mood (six) and the idle motion
    (seven). The knob is the channel's gain, as before; the LED is its live
    value, and a click on it switches the channel off; Shift-drag sets a
    value by hand.
  - *The lip line.* Six sliders for the six new `renderConfig` keys, so the
    mouth can be shaped on its own, with the mesh hidden or not. A double
    click on any slider puts it back.
  - *Panels on the edges.* Eleven compact panels dock left and right of the
    face; the channel strip and the player sit below it. Every panel has a
    small icon on its own edge that puts it away and brings it back, and a
    switch per side does the whole side. The panels left open pack toward
    their own edge, the player takes the width that is freed, and the face
    moves to the middle of the room that is left. What is open is
    remembered. With everything open nothing scrolls at 1512 × 807 and up
    (the one scrolling column of v011 held 2,536 px of controls in 835 px);
    smaller windows get one scrolling column a side.
  - *Player.* The sound is drawn as a waveform that works as a player's
    timeline. A click moves the place, and a playing sound goes on from
    there at once. Pressed and moved, the sound waits and the face shows
    each place the pointer passes; let go, it plays on from there. Paused,
    the face holds the shape the sound has at that place and follows the
    lip-sync settings as they are changed, so one sound can be worked on
    standing still. The place is read from the samples the way the live
    analyser reads them: against the live sound at the same moments the jaw
    correlates at 0.997 (`classic`) and 0.985 (`blend`). Under the
    waveform: load, back to the start, play or pause, loop and sound, then
    the four views, a Controls switch (L) and Full screen (F). Space plays,
    M mutes, ← and → move 5 s (1 s with Shift), Home goes back to the
    start, and a sound dropped anywhere on the page is loaded. Three faults
    of the old bar are gone: a click on the timeline while playing started
    the sound again from zero and then froze the face with the sound still
    running; pause lost its place; and with loop on, the time ran past the
    end and the line stayed there.
  - *Light and dark* (T). The theme is the panels'. A face still in the
    stock colours changes with it; one with colours of its own keeps them.
  - *Personas.* What the editor called presets are saved by name as files in
    the browser's Origin Private File System, or in localStorage where the
    browser has none: save, load, rename, delete, export one or all, import.
    Each is listed as a small picture of the face with its name under it.
    A persona is the preset document with `lipSync` in it, so `loadPreset()`
    reads it as it is; its picture is a file of its own beside it. Presets
    the earlier editor kept in localStorage are copied in once, the
    originals left in place.
  - *The bundled faces.* The first time the editor opens, the four faces in
    `examples/presets/` are put in the persona list, each with its picture.
    Once only: one that is deleted stays deleted.
  - *Embedding.* A page that embeds the editor can name one file of its own
    in the address, `editor.html?host=editor.host.js` (a file beside the
    page). It runs before the editor starts and may set
    `window.WIREFACE_EDITOR_HOST` to give a copy of Babylon.js to load
    before the CDNs (`babylon`), a place to keep personas instead of the
    browser's storage (`store`), and the faces to list and to open on
    (`bundled`); the top of the page's script describes each. Babylon.js
    already on the page is used as it is. In a frame with no storage at all
    (a sandboxed one) personas are kept in memory and the editor still runs.
    Without a host file the page behaves as before.
  - The editor's own engine has the library's blink fix and lip-shape keys,
    and lays a mood's `jawOpen` under speech as the library does.
- **The four bundled presets** in `examples/presets/` are brought up to the
  current document: each carries every `renderConfig` key the library holds
  (its own values unchanged, the rest at the defaults it was drawn with), a
  `lipSync` block at the library's defaults, and a short `name`
  (`red brows`, `red blocks`, `red dense`, `blue sparse`). They draw the
  faces they drew in v1.3.0. As before they name no background and no
  camera view, so loading one keeps the page's.
- `examples/demo.html` and `examples/editor.html` load the bundled sample on
  open, so play works without choosing a file.

## [1.3.0] — 2026-11-24

Streamed speech on a clock. Specified in
`SPEC.WIREFACE.STREAM.v1.3`. Additive: every
1.2 call keeps its signature and meaning.

### Added
- **The speech timeline.** `pushAudio` now analyses each chunk the moment it
  arrives — the spectrum an `AnalyserNode` reports, computed on the samples —
  and schedules the lip frames against the sound. The lips run slightly ahead
  (`opts.lead`, default 0.08 s) and close *into* a silence they can see coming
  (`opts.release`, default 0.18 s) instead of after it.
- **`opts.at`** — the wall-clock time a chunk's first sample sounds. Arrival
  jitter no longer moves the lips.
- **Runs.** `opts.run` names the utterance a chunk belongs to, `opts.end`
  flags its last chunk. **`cutAudio(run?)`** drops queued speech when a person
  cuts in, and chunks of a cut run that land late are dropped instead of
  reopening the mouth.
- **Events.** `on('speechstart' | 'speechend' | 'underrun' | 'behaviour', fn)`
  returns its unsubscribe function; `isSpeaking()`. `speechend` says whether
  the run ended, was cut, or ran dry.
- **A test suite.** `npm test` runs `test/index.html` in a headless Chrome
  over the DevTools protocol — no dependencies — against the source, and
  `npm run test:min` against the minified build. CI runs both on every push.

### Changed
- A silent `pushAudio` creates no `AudioContext`, so no user gesture is
  needed before the lips move. `{ audible: true }` is what creates one.
- After `cutAudio()` / `detachAudio()` the mouth closes at three times its
  normal rate.
- Releases reach npm through trusted publishing (OIDC), so no npm token is
  stored, and only after the suite passes on the exact bundles being shipped.

### Fixed
- **Everything ran in slow motion below 20 fps.** The frame time was capped
  at 50 ms, so glides, hops and lip smoothing fell behind real time on a slow
  device. The cap is now 250 ms; every update is stable for any step.
- **A face with `glow: false` still paid for the glow passes** every frame.
  The layer is switched off when unused: 61 ms → 17 ms per frame for one
  face under software rendering.
- **`setView()` did not forget the lasting behaviour**, so a later transient
  behaviour returned to the framing from before the `setView`.
- **`surprise` never opened the jaw.** The mood declares `jawOpen: 0.5` and
  the docs say "brows up, jaw open", but the mood blend only read the eight
  mood channels. A mood's jaw is now laid under the speech-driven jaw
  (`jaw = mood + speech × (1 − mood)`), so `surprise` — and the behaviours
  built on it: `important`, `cut`, `jump` — drops the jaw, and the face still
  opens further when it speaks. Found by judging the library's own constants
  against its grammar.

Measured by the suite on a steady tone, 60 fps (mouth open / closed taken at
a jaw opening of 0.05, relative to the sound):

| | opens | open as the sound ends | closed | cut → closed |
|---|---|---|---|---|
| `lead 0`, `release 0` (how 1.2 behaved) | +34 ms | 100% | +250 ms | 215 ms |
| 1.3 defaults, run flagged with `end` | −50 ms | 18% | +66 ms | 83 ms |
| 1.3 defaults, no `end` flag | −48 ms | 49% | +166 ms | 83 ms |

The lips themselves are unchanged: on the bundled sample the live analyser
gives 3.93 visemes active at once and a mean jaw opening of 0.526; the
timeline gives 3.92 and 0.529.

## [1.2.0] — 2026-11-24

Behaviours, stream input and stored designs — for pages that run faces from
live events and streamed speech. Specified in
`SPEC.WIREFACE.BEHAVIOURS.v1.2`. Additive:
every 1.1.5 call keeps its signature.

**Tagged, not on npm.** The registry refused the tag's publish run (an expired
npm token). 1.3.0 is the first npm release that contains this work.

### Added
- **Behaviours — named framing.** `setBehaviour(name, opts?)` glides a face
  to a recipe of yaw, pitch, zoom, brightness and mood, the way `setMood`
  fades an expression. No camera object is exposed. Built in: the states
  `asleep` `parked` `idle` `waiting` `busy` `listen` `speak` `attend`
  `important` `cut` and the shots `point` `distant` `away` `work` `jump`
  `closeup` `closeup-eyes` `closeup-nose` `closeup-mouth`. `opts.side`
  mirrors the turn (toward whoever holds the floor), `opts.for` makes any
  behaviour transient — it returns to where the face was. `defineBehaviours`
  adds or replaces recipes per instance; `getBehaviour`,
  `getBehaviourNames`, `getBehaviours` read them back.
- **Stream input.** `pushAudio(samples, sampleRate, opts?)` takes speech as
  PCM chunks (Float32, Int16 or an int16 ArrayBuffer) as they arrive;
  `attachAudio(source)` takes a `MediaStream` or an `AudioNode`;
  `setMuted(true)` analyses loaded audio without sounding it. All three run
  through the same analysis as `loadAudio`/`play`.
- **`renderConfig.backgroundColor`** — the scene background, saved and
  loaded with the preset; picker added to `examples/editor.html`.
- **`getPreset()`** — the face's whole design as the JSON `loadPreset` takes.
- **`setChannel(name, value, { hold, smooth })`** and **`releaseChannel`** —
  hold a value until released; ease to a value instead of jumping.
- **`examples/behaviours.html`** — four faces from the bundled presets, each
  varied, with behaviours and chunk-streamed speech.

### Fixed
- **`setChannel` on a driven channel was overwritten in the frame it was
  set** — head rotation (idle sway), eye look (saccades), the mood channels,
  and visemes during playback. Manual values are now kept apart from the
  driven targets and hold for the documented ~1.2 s. A held head pose keeps
  the idle sway on top.
- **Lips could freeze open when a stream went quiet.** An analyser whose
  input stops can keep answering with its last spectrum; the attached and
  chunk-stream paths keep it running and treat a dry chunk queue as silence.

### Changed
- `setView()` now recentres the shot. It only differs from 1.1.5 after a
  close-up behaviour moved the shot centre.

Verified with playwright on the bundled Kokoro TTS sample (6 s, 60 fps):

| Lips driven by | Visemes active at once | Frames where the mouth changes | Mean jaw opening |
|---|---|---|---|
| `loadAudio` + `play` | 4.0 | 98% | 0.50 |
| muted playback | 4.0 | 99% | 0.50 |
| `attachAudio(MediaStream)` | 4.0 | 98% | 0.50 |
| `attachAudio(AudioNode)` | 4.0 | 99% | 0.50 |
| `pushAudio`, 50 ms chunks of 22.05 kHz int16 | 4.0 | 100% | 0.51 |
| one loudness + one shape every 50 ms via `setChannel` | 1.0 | 29% | 0.00 |

## [1.1.5] — 2026-05-01

### Fixed
- **Audio analyzer was winner-takes-all → `viseme_aa` dominated at avg
  0.77 on TTS speech**, leaving the mouth stuck wide-open and
  unreactive. Replaced the branch-tree heuristic with proportional
  band-share allocation: each viseme's target gets a slice of the
  current amp weighted by its corresponding frequency band's share of
  total energy. Sibilants (`SS`, `FF`) get a separate boost so they
  register as distinct mouth shapes even at modest absolute energy.

  Verified with playwright on the bundled Kokoro TTS sample:

  | Channel | 1.1.4 avg | 1.1.5 avg | 1.1.4 max | 1.1.5 max |
  |---------|-----------|-----------|-----------|-----------|
  | `viseme_aa` | 0.77 | 0.32 | 0.98 | 0.41 |
  | `viseme_O`  | 0.10 | 0.66 | 0.52 | 0.79 |
  | `viseme_SS` | 0.01 | 0.23 | 0.12 | 0.73 |
  | `viseme_FF` | 0.01 | 0.22 | 0.12 | 0.55 |

  The mouth now shapes through the audio's formant spectrum frame-by-
  frame instead of pinning to one viseme.

## [1.1.4] — 2026-05-01

### Fixed
- **The 180° bug, finally finally.** Three releases of "fix" attempts all
  missed the actual root cause: `updateFace` writes
  `faceRoot.rotation.y = state.headRotateY * 0.50` every frame to drive
  the head-pose channel, which **wipes out** the π rotation set by
  `applyFaceFlip` at init. The flip lasted exactly one frame, then got
  stomped. The face has therefore been at its native orientation since
  v1.0 — back of head facing camera. Front view hid this because the
  face is L-R symmetric; user reported the bug was only visible at
  3/4 view, where you can see depth ordering (irises sat behind the
  wireframe).

  Confirmed empirically with bounding-box probes:
  - Before fix: `faceRoot.rotation.y ≈ -0.045` (just idle micro-motion);
    face's nose at z=+0.469 → distance to camera = 4.869 (FAR);
    face's back at z=-0.060 → distance = 4.340 (CLOSE) ⇒ camera saw back
  - After fix: `faceRoot.rotation.y ≈ 3.122` (= π + idle);
    rotated nose at z=-0.453 → distance = 3.947 (CLOSE);
    rotated back at z=+0.039 → distance = 4.439 (FAR) ⇒ camera sees front

  Fix: include the flipFace base rotation in the per-frame Y write so
  it persists.
  ```js
  // before:  faceRoot.rotation.y = state.headRotateY * 0.50;
  // after:   const flipBase = config.flipFace ? Math.PI : 0;
  //          faceRoot.rotation.y = flipBase + state.headRotateY * 0.50;
  ```
  Reverted the bogus 1.1.3 inversion of `applyFaceFlip` (the original
  semantic was right; the bug was elsewhere). Both lib and editor get
  the same two-line fix.

### Reverted
- 1.1.3's `applyFaceFlip` inversion (`flipFace ? 0 : Math.PI`). It
  produced visually-correct front view by accident (mesh symmetry) but
  was structurally backwards. Restored to `flipFace ? Math.PI : 0`.

## [1.1.3] — 2026-05-01

### Fixed
- **The 180° bug, finally.** v1.1.2 successfully switched the Scene to
  `useRightHandedSystem: true` (verified at runtime), but I missed the
  consequence: in RH the face's native orientation (built by
  `warpToFace` with `+Z = nose forward`) already faces the default
  `ArcRotateCamera`. Applying `flipFace: true` (the legacy default)
  then rotated the face **180° AWAY** from the camera — exactly the
  reversed view the user reported, including in incognito.

  Fix: invert `applyFaceFlip`'s effect.
  - `flipFace: true` (legacy default) → **no rotation** → face toward
    camera (correct, the visible behavior of every preset saved under
    LH is preserved).
  - `flipFace: false` → 180° rotation around Y → face away from camera
    (matches the OLD `flipFace: false` visual; toggle still does
    "flip the face").

  Two-line fix in lib + editor:
  ```js
  // before:  faceRoot.rotation.y = config.flipFace ? Math.PI : 0;
  // after:   faceRoot.rotation.y = config.flipFace ? 0 : Math.PI;
  ```
  Existing presets render visually identical to their LH-era behavior.
  New default first-load shows face front-on. Verified in editor (fresh
  load + incognito): front view face front-on, profile view face's
  right side, three-quarter the conventional portrait angle.

## [1.1.2] — 2026-05-01

### Fixed
- **`useRightHandedSystem` now actually sticks at scene init.** v1.1.1 set
  `scene.useRightHandedSystem = true` via property assignment AFTER the
  Scene constructor returned. Empirically, on Babylon 9.5.0 that
  assignment does not survive the rest of scene initialisation — a
  runtime probe shortly after createWireface returned read
  `scene.useRightHandedSystem === false` despite the source assignment.
  The face still rendered visibly because of the default `flipFace: true`
  rotation, but profile / three-quarter views were mirrored (camera at
  `+X` saw the face's left because the geometry was implicitly flipped
  by the runtime LH→fix-by-rotation path).

  Fix: pass the option to the Scene constructor —
  `new BABYLON.Scene(engine, { useRightHandedSystem: true })`. Verified
  with playwright: scene now reports `useRightHandedSystem: true` from
  the first frame and profile / three-quarter views render the
  conventionally-correct sides of the face. Both lib and editor get
  the fix; the editor's view buttons now map naturally without any
  view-alpha rewiring or geometry flip. The post-construction property
  assign is also kept (belt-and-braces).

## [1.1.1] — 2026-05-01

### Fixed
- **`scene.useRightHandedSystem = true`** at scene creation in both
  lib (`wireface.js`) and editor (`examples/editor.html`). Babylon's
  default left-handed coordinate system put the face's `+Z`
  nose-forward away from the default `ArcRotateCamera`, so `front`
  view showed the back of the head and `profile` showed the wrong
  side of the face. The right-handed system makes `+Z` out-of-screen,
  so geometry naturally faces the camera and the four view presets
  (`front`, `three-q`, `profile`, `orbit`) map to conventionally
  correct sides — no geometry change, no `faceRoot.rotation` flip,
  no view-alpha rewiring. This is the canonical Babylon answer the
  user hinted at ("find a way to flip or relax those on init"). See
  `SPEC.WIREFACE.BABYLON.9.0` §3.

### Added
- **`SPEC.WIREFACE.BABYLON.9.0.md`** — how wireface uses Babylon.
  Covers: minimum API surface (~15 symbols), CDN vs ESM bundling,
  the right-handed coordinate decision, multi-instance pages,
  multi-canvas pages, multi-face-in-one-scene status (not yet
  supported, workarounds documented), the playground.babylonjs.com
  approach, per-frame cost breakdown, known gotchas, forward grammar.
- **`examples/playground.html`** — minimal CDN-loaded consumer in
  ~100 lines. Two baked-in presets (red wire / low-poly blue) +
  audio drag-drop + play/stop. Designed as the "reference example" a
  Babylon Playground snippet derives from.
- **README**: References section explaining the 30-channel grammar's
  origin — 15 visemes from
  [Oculus Lipsync](https://developer.oculus.com/documentation/native/audio-ovrlipsync-viseme-reference/)'s
  phoneme alphabet plus 15 [ARKit-style](https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation)
  face blendshapes (curated subset of Apple's 52). Fixes the prior
  "28 channels" claim in the abstract — actual count is 30.

## [1.1.0] — 2026-05-01

Geometry knobs, fade fix, per-feature minimal-line controls, full
editor UI reorg + a comprehensive grammar spec.

### Added
- **Per-feature minimal-line overlay controls** for mouth / eyes / nose /
  brows. Each feature now has its own:
  - **color** (`mouthColor`, `eyeColor`, `noseColor` — `browColor` was
    already separate). All default `null` = inherit `lineColor`, so v1.0
    presets render identically. Setting any to a hex overrides the
    inherited color for that feature only.
  - **line thickness multiplier** (`mouthLineThickness`,
    `eyeLineThickness`, `noseLineThickness`, `browLineThickness`) —
    multiplies on top of the global `lineThickness`. Lets you make the
    mouth thick + nose thin without changing the others. Range `0.2..4`,
    default `1.0`.
  - **visibility toggle** (`minimalMouth`, `minimalEyes`, `minimalNose`,
    `minimalBrows`) — independent of the master `minimal` toggle (which
    still hides the whole overlay). Default `true`.
  - Internally backed by separate Babylon materials (`mouthMat`, `eyeMat`,
    `noseMat`, `browMat`) so colors don't bleed between features.
- `depthFadeCurve` config (`0.3..3`, default `1.0`) — exponent applied to the
  per-vertex fade weight so edges can reach **true black** even when the wire
  segments interpolate from inner-bright vertices. `>1` darkens the back
  faster, `<1` brightens it.
- `upperJawProtrude` and `lowerJawProtrude` config (`0..3`, default `0`) —
  static z push of the upper-mouth and lower-jaw regions. Stack on top of the
  existing `jawExtend` (which is jawOpen-driven). Used together they form the
  forward snout / animal / crocodile-mouth distortion the editor couldn't
  previously achieve. Independent so you can dial only the chin or only the
  upper lip out.
- **Editor UI** for all of the above:
  - new **OVERLAY FEATURES** panel section (4 visibility toggles + 4
    thickness sliders).
  - new **upper jaw fwd** and **lower jaw fwd** sliders in the JAW + GROWTH
    section.
  - new **fade curve** slider in the COLORS section.
  - new **mouth / eyes / nose** colour pickers in the COLORS section
    (next to the existing line / brow / pupil / iris pickers).

### Changed
- Eye-socket warp recess moved from `yRel = 0.30` (UV `v ≈ 0.35`) down to
  `yRel = 0.20` (UV `v = 0.40`), aligning the parametric recess centre with
  the eye opening / minimal-line eyelid overlay / eye-hole puncture
  (all at `v = 0.40`). Fixes the visual mismatch where the bowl sat above
  where the eyes actually were. Editor's `warpToFace` updated to match.
- `makeTube(name, points, radius, mat, featureMul, instance)` — signature
  changed to accept a per-feature material and per-feature thickness
  multiplier. Backward compat: passing `null` for either uses the
  `mouthMat` and `featureMul = 1` defaults respectively.

### Fixed
- `loadPreset` now correctly re-applies `glow` (and re-registers the
  GlowLayer with the freshly-rebuilt mesh) on preset load. Previously the
  glow flag was stored but the GlowLayer's intensity wasn't always updated
  after a `rebuildMesh()`, so toggling glow on, saving, and loading another
  preset left the user's last glow state stuck on screen.
- Editor `applyPreset` previously updated `renderConfig.glow` and the
  toggle UI class but never re-applied `glow.intensity`. Now syncs glow +
  rebuilds pupils on preset load.
- **Editor `setRcfgVal` rounding bug** for `step=2` odd-only sliders
  (`meshCols`, `meshRows`): old `Math.round(v/step)*step` shifted every
  saved odd value up by 2 on reload (`9 → 11`, `11 → 13`). User's preset
  with `meshCols=9, meshRows=11` was reloading as `11/13`, distorting the
  face geometry. Fixed by snapping relative to `min`:
  `min + Math.round((v-min)/step)*step`.
- **Editor `applyPreset` rebuild ordering**: boolean fields (`fragment`,
  `mouthHole`, `eyeHoles`, `pupils`) were assigned via direct property
  write inside the iteration loop, which doesn't trigger their
  corresponding rebuild. The mesh therefore reflected the *previous*
  state of those flags. Now `applyPreset` ends with a coordinated
  `rebuildMesh + rebuildPupils + rebuildMinimalLines + applyMinimalSubVisibility`
  so a preset roundtrip is faithful.
- **Per-feature line thickness was a one-frame ghost in WIRE mode**
  (lib + editor). `rebuildMinimalLines` correctly built each tube with
  `radius × featureMul × lineThickness`, but `updateMinimal` (called
  every frame to refresh the tube path) used Babylon's
  `MeshBuilder.CreateTube` *instance form* — which **re-applies
  `opts.radius` on every call**, it does not preserve the construction
  radius. The per-frame `makeTube` invocations passed `featureMul =
  null` (defaulting to 1), so each frame the tube collapsed back to
  `base × 1 × lineThickness`. The per-feature slider's visible effect
  lasted exactly one frame after each rebuild — too brief to see while
  dragging. Fix: `updateMinimal` now passes the current per-feature
  multiplier from config on every call, and `makeTube` always applies
  the multiplier in both new and instance forms. Verified visually in
  WIRE mode at `mouthLineThickness = 0.20` (hairline) vs `4.00` (thick
  bar).

### Added (continued)
- **Editor: `eyeHoleSize` slider** in the EYES panel (was missing from the
  editor UI even though the lib supported it since v1.0.1). Editor's
  rebuildMesh now applies `eyeHoleSize` multiplier to the eye-puncture
  ellipse, matching the lib's behavior. Default `1.0`.

### Changed (continued)
- **Editor UI completely reorganised** per
  `SPEC.WIREFACE.GRAMMAR.v1.0` §5.
  The single oversize "render" panel was split into eight focused panels:
  **MESH · MOUTH · EYES · JAW · OVERLAY · STYLE · COLOURS · MOOD**. Each
  panel groups a single concern. Per-feature overlay controls
  (visibility toggles + thickness sliders) are now interleaved per
  feature for easier scanning. The CHANNELS panel on the left and the
  AUDIO / MOODS / VIEW / SESSION panels are unchanged.

### Documentation
- **`SPEC.WIREFACE.GRAMMAR.v1.0.md`** added — authoritative grammar of
  the runtime: 28 channels, ~50 renderConfig fields, all element types,
  preset format, channel→element drive map, config→pass map, UI
  organisation, invariants, and future-grammar notes. Use this as the
  single source of truth for naming and shape.

---

## [1.0.2] — 2026-05-01

### Fixed
- **`warpToFace` ported verbatim from the v011 editor source.** The previous
  lib version was a rewrite with different math — cosine-product base z
  (peak 0.18) with linear feature falloffs, leaving silhouette vertices at
  z=0. v011's quadratic base z (peak 0.22) plus gaussian feature bumps gives
  a real z-spread of ~0.46, which:
  - restored deep eye sockets (gaussian recess scaled by `eyeDepth` —
    `eyeDepth=5` from the th5rha preset bowls 0.225 deep instead of the old
    tight 0.150 with sharp falloff)
  - made `depthFade` visibly correct — old code put silhouette at z=0 so
    any `depthFade > 0` painted the whole outline pitch black; new range
    gives a smooth front-bright / edge-shaded gradient
  - added chin extension + forehead squash (`yRel` y-remap)
  - added mouth z push and proper cheekbone bumps
- `computeMorphs` drift: `mouth_open_upper` was driven at `p.open` instead
  of `p.open * 0.4` — upper lip was over-aggressive on jaw-open.
- `computeMorphs` drift: negative `browOuterUp` was lumped into `brow_down`
  at `1.0×` instead of v011's `0.6×` branch — angry brows pulled too far.

## [1.0.1] — 2026-05-01

### Fixed
- Eye-hole puncture too small to be visible at typical mesh densities.
  Bumped base ellipse from `0.085 × 0.045` to `0.105 × 0.075` so the cut
  roughly matches the eye feature radius (`0.11`) used elsewhere. ~20 tris
  cut per eye on 21×21 mesh, clearly visible (was ~12, effectively
  invisible).
- `loadPreset` partial-refresh: `rebuildPupils()` now also fires when
  `rc.pupils` changes (was only firing on `rc.irisSize`, so toggling pupils
  off left existing iris/pupil discs floating).

### Added
- `eyeHoleSize` config field (multiplier, default `1.0`) mirroring the
  existing `mouthHoleSize` design.

## [1.0.0] — 2026-05-01

Initial release.

### Added
- `wireface.js` — minimal embeddable wireframe lipsync face renderer.
  Single source file, one peer dep on Babylon.js v9.
- `createWireface(canvas)` factory — fully independent instances, multi-mount
  on the same page.
- 28 expression channels: 15 visemes + jaw/lips/blinks/eye-gaze/squint/
  brows/nose/head rotation.
- 7 mood presets (`neutral`, `happy`, `sad`, `angry`, `fear`, `surprise`,
  `sleep`) with `moodTransitionTime` crossfade.
- `BABYLON.GlowLayer` integration gated by `config.glow`.
- `setRenderConfig` / `getRenderConfig` / `getChannel` getters for editor
  consumption.
- `examples/demo.html` — two-instance side-by-side consumer reference,
  drag-drop preset/audio.
- `examples/editor.html` — full preset authoring UI (currently still
  self-contained; library-consuming rewrite tracked separately).
- `examples/presets/asset-th5rha.json`, `examples/presets/asset-ydr7de.json`
  — bundled sample presets.
- GitHub Actions `publish.yml` — npm publish on `v*` tag push, with SLSA v1
  provenance attestation.
- CDN distribution via jsDelivr + unpkg, both indented (`wireface.js`) and
  minified (`dist/wireface.min.js`) flavors.

[Unreleased]: https://github.com/styk-tv/wireface/compare/v1.5.0...HEAD
[1.5.0]: https://github.com/styk-tv/wireface/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/styk-tv/wireface/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/styk-tv/wireface/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/styk-tv/wireface/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/styk-tv/wireface/compare/v1.1.5...v1.2.0
[1.1.5]: https://github.com/styk-tv/wireface/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/styk-tv/wireface/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/styk-tv/wireface/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/styk-tv/wireface/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/styk-tv/wireface/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/styk-tv/wireface/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/styk-tv/wireface/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/styk-tv/wireface/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/styk-tv/wireface/releases/tag/v1.0.0
