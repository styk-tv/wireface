# wireface

[![npm](https://img.shields.io/npm/v/wireface.svg?logo=npm&color=cb3837&label=npm)](https://www.npmjs.com/package/wireface)
[![downloads](https://img.shields.io/npm/dm/wireface.svg?color=blue)](https://www.npmjs.com/package/wireface)
[![bundle](https://img.shields.io/bundlephobia/minzip/wireface?label=min%2Bgzip)](https://bundlephobia.com/package/wireface)
[![jsDelivr](https://img.shields.io/jsdelivr/npm/hm/wireface.svg?label=jsDelivr)](https://www.jsdelivr.com/package/npm/wireface)
[![license](https://img.shields.io/npm/l/wireface.svg?color=blue)](LICENSE)
[![stars](https://img.shields.io/github/stars/styk-tv/wireface?style=flat&logo=github)](https://github.com/styk-tv/wireface)
[![babylon](https://img.shields.io/badge/babylon.js-v9-bb464b)](https://www.babylonjs.com/)

**A drop-in lipsync renderer for stylized character profiles — no rigged avatar, no ML inference, no server roundtrip.** wireface analyses voice or TTS audio in the browser and drives a wireframe face mesh through **30 expression channels** — 15 visemes from the [Oculus Lipsync](https://developer.oculus.com/documentation/native/audio-ovrlipsync-viseme-reference/) phoneme alphabet plus 15 [ARKit-style](https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation) face blendshapes (jaw, lips, blinks, eye gaze, squint, brows, nose, head rotation). Each character is one JSON preset — mesh resolution, colors, depth fade, glow, mood weights, channel gains — saved from the bundled editor and replayed by a single JS file. One canvas, one peer dependency (Babylon.js v9), one `createWireface(canvas)` call. Each instance is fully independent, so a page can host as many talking heads as it has audio sources.

![wireface](docs/wireface.png)

- repo: <https://github.com/styk-tv/wireface>
- npm: <https://www.npmjs.com/package/wireface>
- one source file: [`wireface.js`](wireface.js)
- three runnable examples: [`examples/demo.html`](examples/demo.html) (consumer), [`examples/behaviours.html`](examples/behaviours.html) (several faces, behaviours, streamed speech), [`examples/editor.html`](examples/editor.html) (preset authoring)
- four preset samples: [`examples/presets/`](examples/presets/)
- preset format: plain JSON (drop a `.json` saved by the editor onto a panel)
- audio: any browser-decodable file (`mp3`, `wav`, `ogg`, `m4a`, `flac`, `aac`, `opus`)

---

## Install

### npm

```bash
npm install wireface
```

### CDN (no build step)

Two flavors are published — pick by file extension:

| Flavor | jsDelivr | unpkg |
|---|---|---|
| **indented** (readable, debuggable) | `https://cdn.jsdelivr.net/npm/wireface@1/wireface.js` | `https://unpkg.com/wireface@1/wireface.js` |
| **minified** (smaller, production) | `https://cdn.jsdelivr.net/npm/wireface@1/dist/wireface.min.js` | `https://unpkg.com/wireface@1/dist/wireface.min.js` |

Pin to a major (`@1`), a minor (`@1.0`), or an exact version (`@1.0.0`) — `latest` works too but isn't recommended for production.

`wireface` has one **peer dependency**: [Babylon.js](https://www.babylonjs.com/) (`babylonjs >= 6.0.0`). Load it from CDN or bundle it yourself before `wireface.js` runs.

---

## Quick start

```html
<!-- Babylon.js v9 as a global, loaded BEFORE wireface.js -->
<script src="https://cdn.jsdelivr.net/npm/babylonjs@9/babylon.js"></script>
<!-- pick one — minified for production, indented for debugging -->
<script src="https://cdn.jsdelivr.net/npm/wireface@1/dist/wireface.min.js"></script>

<canvas id="face" style="width:480px;height:480px"></canvas>

<script>
  const wf = createWireface(document.getElementById('face'));

  // Optional: load a saved preset (see "Preset JSON" below)
  fetch('preset.json').then(r => r.json()).then(p => wf.loadPreset(p));

  // Pull an audio file (or use a File from a drop / file input)
  fetch('voice.mp3').then(r => r.blob()).then(blob => wf.loadAudio(blob));

  // Drive it
  wf.setMood('happy');
  wf.setLoop(true);
  wf.play();
</script>
```

That's the entire surface. Everything else is presets, channels, and moods.

---

## Public API

```ts
createWireface(canvas: HTMLCanvasElement, options?: object) → WireFace

interface WireFace {
  // audio + preset
  loadAudio(file_or_blob): Promise<void>
  loadPreset(presetObject): void           // the JSON saved by the editor
  setRenderConfig(partial): void           // apply one-or-more renderConfig fields live
  getRenderConfig(): object                // snapshot of current renderConfig
  getPreset(): object                      // the face's whole design — the JSON loadPreset() takes

  // lips from audio that is not a loaded file (v1.2, on a clock since v1.3)
  pushAudio(samples, sampleRate, opts?): number   // streamed PCM chunks; opts { at, run, end, delay, lead, release, audible }
  cutAudio(run?): void                     // a person cut in: drop queued speech, and late chunks of that run
  isSpeaking(): boolean
  on(event, fn): () => void                // 'speechstart' | 'speechend' | 'underrun' | 'behaviour'
  attachAudio(source): void                // a MediaStream or AudioNode; never made audible
  detachAudio(): void
  setMuted(bool): void                     // analyse the loaded audio without sounding it
  isMuted(): boolean

  // lip-sync method and its tuning
  setLipSync(partial): void                // { method: 'blend' | 'classic', gate, smoothing, bands }
  getLipSync(): object                     // { method, blend: { gate, smoothing, bands }, classic: { … } }

  // transport
  play(fromOffset?: number): void
  pause(): void
  stop(): void
  setLoop(bool): void
  isPlaying(): boolean
  getDuration(): number                    // seconds (0 if no audio loaded)
  getPosition(): number                    // seconds since playback start

  // expression
  setMood(name): void                      // 'neutral'|'happy'|'sad'|'angry'|'fear'|'surprise'|'sleep'
  getActiveMood(): string
  setChannel(name, value, opts?): void     // manual override (auto-releases after ~1.2s);
                                           // opts { hold } keeps it, { smooth } eases to it
  releaseChannel(name): void
  setChannelGain(name, gain): void
  getChannel(name): number                 // current smoothed value (0..1 or -1..1)
  getChannelTarget(name): number           // latest target before smoothing
  getChannelGain(name): number
  getChannelNames(): string[]
  getMoodNames(): string[]

  // behaviours — named framing: yaw, pitch, zoom, brightness, mood (v1.2)
  setBehaviour(name, opts?): boolean       // 'speak'|'listen'|'idle'|'busy'|'point'|'closeup'|'jump'|…
  defineBehaviours(recipes): void          // add or replace recipes on this instance
  getBehaviour(): string | null
  getBehaviourNames(): string[]
  getBehaviours(): object

  // camera
  setView(view): void                      // 'front'|'three-q'|'profile'|'orbit'

  // teardown
  dispose(): void
}
```

Multiple instances are independent — see [`examples/demo.html`](examples/demo.html) for a two-panel example with per-panel drag/drop, transport buttons, and mood pills.

### Behaviours, streamed speech, designs (v1.2)

For a page that knows what is going on and wants the faces to show it:

```js
wf.loadPreset(design);                         // pick a design (background colour included)
wf.setBehaviour('listen');                     // named framing — no camera code in your page
wf.setBehaviour('idle', { side: -1 });         // turned toward whoever holds the floor
wf.setBehaviour('jump');                       // hops for attention, then returns by itself
wf.pushAudio(chunk, 22050, { at, run, end });  // speech as it streams in, on a clock — lips match play()
wf.cutAudio();                                 // a person cut in
wf.on('speechstart', () => wf.setBehaviour('speak'));
wf.on('speechend',   () => wf.setBehaviour('listen'));
store(wf.getPreset());                         // keep this face's design
```

Streamed speech is analysed the moment a chunk arrives and scheduled against the sound: measured in this repo's suite, the mouth opens 50 ms ahead of the sound, is closed 66 ms after it ends, and closes 83 ms after a cut. [`SPEC.WIREFACE.STREAM.v1.3`](SPEC.WIREFACE.STREAM.v1.3.md) has the contract.

Built-in behaviours: `asleep` `parked` `idle` `waiting` `busy` `listen` `speak` `attend` `important` `cut`, and the shots `point` `distant` `away` `work` `jump` `closeup` `closeup-eyes` `closeup-nose` `closeup-mouth`. Recipes, rules and the stored design format are specified in [`SPEC.WIREFACE.BEHAVIOURS.v1.2`](SPEC.WIREFACE.BEHAVIOURS.v1.2.md); [`examples/behaviours.html`](examples/behaviours.html) runs all of it with four faces.

### Lip-sync methods

Two analyses turn sound into mouth shapes, and a face can change between them at any time:

- **`blend`** (the default) — the jaw follows the loudest frequency band, and several mouth shapes are held at once, each in proportion to its band.
- **`classic`** — the jaw follows the loudness of the waveform, and one mouth shape is chosen per frame by the band that leads. Measured in this repo's suite on the bundled sample, the mouth holds 2.3 shapes at once against 3.9 for `blend`.

Each method keeps its own `gate` (the level under which the mouth stays shut: band energy for `blend`, waveform rms for `classic`; `0…1`), `smoothing` (how much of the last spectrum is kept from frame to frame, `0…0.95`) and five frequency `bands` in Hz (`low`, `mid`, `high`, `sib`, `air`; `20…20000`).

```js
wf.setLipSync({ method: 'classic' });                          // change method
wf.setLipSync({ gate: 0.02, bands: { sib: [4500, 9000] } });   // tune the method in use
wf.setLipSync({ blend: { smoothing: 0.5 } });                  // tune one without changing to it
wf.getLipSync();   // { method, blend: { gate, smoothing, bands }, classic: { gate, smoothing, bands } }
```

The settings hold for `play()`, `attachAudio()` and `pushAudio()` alike. They are part of the design: `getPreset()` returns them as `lipSync`, and `loadPreset()` applies them when the preset has them.

### Tests

```bash
npm test             # the suite: a real headless Chrome against wireface.js (Node 22+, no dependencies)
npm run test:min     # the same checks against the minified build
```

The suite is [`test/index.html`](test/index.html) — open it in a browser to watch it run. CI runs both on every push.

---

## Preset JSON

A preset is one plain object — exactly the shape produced by the editor's **save** button and by `getPreset()`. Four examples ship with this repo:

- [`examples/presets/asset-8pgwi9.json`](examples/presets/asset-8pgwi9.json) — `17×23` red-wire face, heavy white brows, jaw pushed forward
- [`examples/presets/asset-kln33e.json`](examples/presets/asset-kln33e.json) — blocky `9×9` low-poly red-wire face, wide spread
- [`examples/presets/asset-th5rha.json`](examples/presets/asset-th5rha.json) — dense `21×21` red-wire face, glowy iris, deep eye sockets
- [`examples/presets/asset-ydr7de.json`](examples/presets/asset-ydr7de.json) — sparse `7×9` low-poly blue-wire face, exaggerated mouth scale

### Top-level fields

| Field | Type | Meaning |
|---|---|---|
| `version` | string | preset format version (e.g. `"wireface-v010"`) |
| `createdAt` | ISO string | when the preset was saved |
| `renderConfig` | object | mesh + render + style — see below |
| `channelGains` | object | per-channel gain (`0..N`); scales how much each input drives the face |
| `channelGainSliders` | object | UI-side slider position; `loadPreset` reads `channelGains` |
| `activeMood` | string | one of `neutral`, `happy`, `sad`, `angry`, `fear`, `surprise`, `sleep` |
| `lipSync` | object | lip-sync method and tuning, as `getLipSync()` returns it; a preset without it leaves them as they are |
| `moodTargetWeights` | object | per-mood target weight `0..1` (sum is normally 1) |
| `audioName` | string | hint of the audio that was paired with this preset (informational) |
| `lineColor` / `pupilColor` | hex | top-level color overrides applied after `renderConfig` |
| `id` / `name` | string | UI identifier |

### `renderConfig` fields

| Group | Field | Range | Notes |
|---|---|---|---|
| **mesh** | `meshCols` / `meshRows` | int | grid resolution; rebuild on change. e.g. `21×21` (smooth) or `7×9` (low-poly) |
|  | `mode` | `"wire"` / `"solid"` / etc. | render mode |
|  | `meshVisible` | bool | show the underlying grid |
|  | `minimal` | bool | thin line overlays for mouth/eyes/brows/nose |
|  | `fragment` | bool | break the wire mesh into per-tri fragments |
|  | `flipFace` | bool | mirror the face left↔right |
|  | `lineThickness` | `0.1..2` | overlay tube radius |
| **face shape** | `scaleNose` / `scaleEyes` / `scaleMouth` | `0..2+` | per-feature scaling |
|  | `spread` | `0..1` | how widely shapes spread across the mesh |
|  | `reactivity` | `0..1` | overall morph amplitude in response to audio |
|  | `lipVertAmp` | `0..N` | vertical amplitude of lip motion |
|  | `lipPressForce` | `0..N` | "press" force for closure visemes (`PP`, `MM`-like) |
|  | `jawExtend` / `mouthGrow` | offsets | static mouth shape biases |
| **lips** | `mouthWidth` | `0.5..1.8` | width of the mouth, corner to corner (default `1`) |
|  | `lipUpperAmp` / `lipLowerAmp` | `0..3` | how far the upper lip lifts and the lower lip drops as the mouth opens (default `1`) |
|  | `lipPeak` | `0.15..0.85` | where a lip reaches its full height, from the middle (`0`) to the corner (`1`) (default `0.45`) |
|  | `lipBow` | `-2..4` | how far the middle of each lip sits below its two high points; `0` is level, below `0` the middle rises above them (default `1`) |
|  | `lipRound` | `0..1` | `0` draws each lip through five points, corners pointed; `1` as the arc of an ellipse (default `0`) |
| **holes / depth** | `mouthHole` / `eyeHoles` | bool | cut holes in the mesh |
|  | `mouthHoleSize` | `~0.4..2` | mouth-hole ellipse radius multiplier |
|  | `eyeHoleSize` | `~0.4..2` | eye-hole ellipse radius multiplier (per-eye) |
|  | `eyeDepth` | `0..5+` | how deep eye sockets recess into the parametric warp |
|  | `mouthAnchor` / `eyeAnchor` | bool | pin anchor rings to track shape changes |
|  | `overlayTracksMesh` | bool | minimal-line overlays follow mesh deformation |
| **style** | `lineColor` | hex | wire color |
|  | `baseColor` | hex | mesh base color |
|  | `fadeColor` | hex | depth-fade target |
|  | `backgroundColor` | hex | scene background behind the face (v1.2, default `#000000`) |
|  | `depthFade` | `0..1` | depth attenuation strength |
|  | `pupilColor` / `irisColor` / `irisSize` | hex / `1..4` | eye styling |
|  | `browColor` | hex | brow line color |
|  | `glow` | bool | bloom-style glow on emissive lines |
|  | `pupils` | bool | render pupils at all |
| **mood** | `moodTransitionTime` | seconds | crossfade time between moods |

The six **lips** fields shape the drawn lip lines and, with `mouthAnchor` on, the mesh around the mouth. At their defaults the mouth is the one earlier versions draw. Values outside a field's range are clamped to it.

### Channels (drives)

Channels are the live signal surface. Audio analysis writes them; `setChannel()` overrides them; `channelGains` scales them; the renderer reads them every frame.

```
viseme_sil viseme_PP viseme_FF viseme_TH viseme_DD viseme_kk
viseme_CH  viseme_SS viseme_nn viseme_RR viseme_aa viseme_E
viseme_I   viseme_O  viseme_U
jawOpen mouthSmile mouthPucker
eyeBlinkLeft eyeBlinkRight eyeLookH eyeLookV eyeSquint
browInnerUp browOuterUp browDown
noseSneer
headRotateX headRotateY headRotateZ
```

Manual overrides via `setChannel(name, value)` lock the channel for ~1.2s, then auto-release back to its driver. `setChannel(name, value, { hold: true })` keeps the value until `releaseChannel(name)`; `{ smooth: true }` eases to it instead of jumping.

### Moods

Moods are convenience presets that fade across a fixed subset of channels (`browInnerUp`, `browOuterUp`, `browDown`, `mouthSmile`, `eyeSquint`, `noseSneer`, `eyeBlinkLeft`, `eyeBlinkRight`):

| Mood | Effect |
|---|---|
| `neutral` | all-zero |
| `happy` | brows up, smile, slight squint |
| `sad` | inner-brow up, slight brow down, frown, half-blink |
| `angry` | brow down, frown, sneer, squint |
| `fear` | brows up, frown, eyes wide |
| `surprise` | brows up, jaw open |
| `sleep` | eyes closed, brows down |

Crossfade time is controlled by `renderConfig.moodTransitionTime`.

### Views

`setView(view)` snaps the camera; `'orbit'` engages a slow auto-orbit.

| View | Camera |
|---|---|
| `front` | dead-on |
| `three-q` | three-quarter |
| `profile` | side |
| `orbit` | slow continuous orbit |

---

## Examples

| File | Purpose |
|---|---|
| [`examples/demo.html`](examples/demo.html) | minimal **library consumer** — two side-by-side instances, drag-drop preset/audio, transport buttons, mood pills. Use this as your reference for embedding wireface into your own page. |
| [`examples/behaviours.html`](examples/behaviours.html) | **several faces driven by events** — four designs from the bundled presets, each varied and with its own background; `setBehaviour` states and shots; speech streamed as PCM chunks through `pushAudio`. |
| [`examples/editor.html`](examples/editor.html) | full **preset authoring** UI. Panels dock to the edges of the window and fold down to an icon each: a knob and an LED for each of the 30 channels, both lip-sync methods with their gate, smoothing and frequency bands (a band can be muted in the sound itself, to hear what it carries), the shape of the lip line, mesh, eyes, jaw, lines, colours and moods, in a light or a dark theme. The player draws the sound as a waveform to click or drag through, and goes full screen (F). Faces are saved by name, each with a small picture, as **personas** in the browser's private file system (OPFS) and exported as the `.json` the library consumes. Self-contained: it ships its own copy of the rendering pipeline. |

To run them locally:

```bash
npm run demo
# → opens a static server at http://localhost:5173 — visit /examples/demo.html
#   or /examples/editor.html
```

Then drop the bundled presets onto each panel of the demo:

```
examples/presets/asset-th5rha.json   →   left
examples/presets/asset-ydr7de.json   →   right
```

…and drop any `.mp3` of speech on top of either panel.

---

## How it sounds → how it moves

1. `loadAudio()` decodes via `AudioContext` and wires through an `AnalyserNode`.
2. Each frame, the renderer reads frequency-band energies and translates them into viseme channel targets (`viseme_aa`, `viseme_O`, …) plus jaw open / lip press / smile.
3. Active mood blends in across mood-channels with `moodTransitionTime` crossfade.
4. Idle micro-motion adds blinks, eye darts and head sway. A blink lies over the mood's eyelids: `sleep` stays shut, `fear` keeps its wide eyes between blinks.
5. Per-channel smoothing prevents the face from snapping (visemes get heavier smoothing, brows lighter — see `SMOOTH` table in [`wireface.js`](wireface.js)).
6. Final channel state drives mesh morphs + minimal overlay line meshes (mouth lips, eyelids, brows, nose).

---

## Contribute

Issues, PRs, and ideas are very welcome. Anything that's fair game:

- new viseme / expression channels, or better channel mapping for non-English phonetics
- mood blends, idle micro-motion presets, eye-look behaviors
- performance / memory tweaks (smaller draws, tighter geometry rebuilds, WebGPU path)
- alternative renderers (svg, 2d-canvas) sharing the same channel surface
- editor UX: undo, multi-channel keyframing, more keyboard shortcuts
- docs, typos, clearer onboarding

Open an [issue](https://github.com/styk-tv/wireface/issues) or send a PR — small ones are perfect.

### 🎨 Send us your presets!

The single most useful contribution is **a preset of your own face**. Take
the [editor](examples/editor.html), tune sliders + colours + channel gains
until you've got something that feels like a character to you, then name
it, hit **save**, point at its picture in the persona list, press the **↓**
on it, and submit
a PR adding the JSON to
[`examples/presets/`](examples/presets/) with a one-line README entry
describing the vibe (e.g. "scared crocodile", "neon priest", "low-poly
robot"). Author yourself in the filename or a comment — we'll keep
attribution intact.

The two presets bundled today (`asset-th5rha`, `asset-ydr7de`) are
starting points, not the canon. The library's whole point is character
variety, and the only way that scales is community-built preset packs.
Same kind of generosity that built the demoscene.

## Show & tell

Built something with wireface? Please share it. There's a dedicated space:

- 👉 **[GitHub Discussions → Show & Tell](https://github.com/styk-tv/wireface/discussions/categories/show-and-tell)** — drop a screenshot, a video, a CodePen, a deployed URL, or a `.json` preset you're proud of. Other people's presets are the best kind of docs.

If you build a public tool / site / experiment with it, a star on the repo is a small thank-you that makes a real difference.

---

## References

The channel grammar is the union of two well-established blendshape
inventories. Pick one to read end-to-end and the other will look familiar.

### Oculus Lipsync · 15 visemes (mouth-shape primitives)

The 15 viseme channels (`viseme_sil`, `viseme_PP`, `viseme_FF`, `viseme_TH`,
`viseme_DD`, `viseme_kk`, `viseme_CH`, `viseme_SS`, `viseme_nn`, `viseme_RR`,
`viseme_aa`, `viseme_E`, `viseme_I`, `viseme_O`, `viseme_U`) come from the
Oculus Lipsync SDK's phoneme alphabet. The same set ships with HeadTTS,
Kokoro, ovrlipsync, and most "phoneme alignment" pipelines. Audio FFT
estimates the active viseme each frame and the renderer weighted-sums the
`(open, width, round, smile, lipPress, jaw)` targets.

- [Oculus Audio SDK — Viseme Reference](https://developer.oculus.com/documentation/native/audio-ovrlipsync-viseme-reference/)
  — the canonical 15-viseme table plus example audio cues per phoneme.
- [Oculus Lipsync overview](https://developer.oculus.com/documentation/native/audio-ovrlipsync-native/)
  — what the SDK does and why the 15-viseme split.

### ARKit · 15-of-52 face blendshapes (additive face shape)

The remaining 15 channels (`jawOpen`, `mouthSmile`, `mouthPucker`,
`eyeBlinkLeft/Right`, `eyeLookH/V`, `eyeSquint`, `browInnerUp/OuterUp/Down`,
`noseSneer`, `headRotateX/Y/Z`) are a curated subset of Apple ARKit's full
52-blendshape inventory, named to match. ARKit blendshapes are the
de-facto industry standard for face animation since iPhone X / TrueDepth;
glTF face blendshapes, MetaHuman, NVIDIA Audio2Face, and Ready Player Me
all use compatible naming.

- [ARKit `BlendShapeLocation` reference](https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation)
  — full 52-blendshape list with semantic names + face-region grouping.
- [ARKit Face Tracking overview](https://developer.apple.com/documentation/arkit/tracking_and_visualizing_faces)
  — what ARKit's blendshapes mean and how they're estimated from the
  TrueDepth depth+IR camera.

### Why this split?

A renderer that only knew Oculus visemes would lipsync audio but couldn't
emote. A renderer that only knew ARKit blendshapes would emote but
lipsync poorly (ARKit's mouth blendshapes are continuous 0..1 dilations,
not phoneme-aligned). Combining both gives **mouth that lipsyncs from
audio + face that emotes from explicit channels** — they layer additively
in `computeMouthParams()` so both signals can drive the face simultaneously
without conflict.

The full grammar (channel names, ranges, smoothing, drive maps, preset
JSON shape, invariants) is in
[`SPEC.WIREFACE.GRAMMAR.v1.0.md`](SPEC.WIREFACE.GRAMMAR.v1.0.md).
Babylon.js setup details (multi-instance scenes, multi-canvas pages,
playground integration) are in
[`SPEC.WIREFACE.BABYLON.9.0.md`](SPEC.WIREFACE.BABYLON.9.0.md).

---

## License

MIT © 2026 Peter Styk — see [`LICENSE`](LICENSE).
