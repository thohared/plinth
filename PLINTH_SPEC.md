# PLINTH_SPEC — 3D mockup studio in the browser

**Version:** v0.1 (2026-09-05) · **Status:** document of record for the Build Games entry
**Codename:** Plinth (working name; rename is a one-line C-entry, not a ticket)
**Window:** build starts on first commit, ends 2026-09-30 23:59 New York. Submission
needs a public repo whose history sits inside the window, and a public demo URL.

This file plays the role `SHELL_PLAN.md` plays in Gearfall: the agent does not edit it.
Gaps are escalated as `TODO(spec)` and the agent stops. Amendments enter as **P-entries**
(§9) in a separate commit.

---

## §1 What it replaces, and the one-line promise

**Promise:** drop a screenshot, get a studio-lit 3D product shot or a 4-second clip,
in the browser, free, no account.

**Paid products whose core job this covers** (death list verdicts in brackets):
- Shots.so / Xnapper — $5/mo, listed, verdict YES.
- Rotato — paid desktop app for 3D device mockups with animated export.
- The "3D device mockup" tier of design tools in general (Pika-style generators).

**Judging map.** Best Replacement: it does the whole job of a Shots.so session end to
end, including export. Most Creative: real-time 3D with studio lighting and video export
is not what a vibecoded-clone field produces. Most Polished: CI, tests, screenshot
baselines and a measured perf gate visible in the public repo from day one.

## §2 Hard rules (non-negotiable, checked by guard where possible)

1. **No brands.** No device names, logos, wordmarks, or replicas of a specific
   manufacturer's device design. Devices are *parametric generic slabs* (§4.2) with
   sliders; presets are named by class ("phone", "tablet", "laptop", "browser window",
   "card"), never by product. Guard: grep test over `src/` and `README.md` for a
   denylist of manufacturer and product names — fails CI.
2. **No network at runtime.** No CDN, no HDRI download, no fonts from third parties, no
   telemetry, no analytics call. Everything ships in the bundle. Guard: Playwright test
   asserts zero requests to hosts other than the page origin during a full session.
3. **No backend, no accounts, no storage server.** State lives in the URL hash and in
   memory. Nothing the user uploads leaves the tab.
4. **MIT licence** on the repo. Every dependency's licence is recorded in
   `LICENSES.md` at the point it is added (vault rule: respect licences at point of use).
5. **Builder does not grade itself.** PG baselines (§7) are blessed by Thohared in a
   separate commit. Fixtures and baselines are read-only to the implementing agent
   (`protect-files.py` ported from Gearfall).
6. **One agent per ticket, one deliverable, review in a fresh context.** No parallel
   writers on this repo (general vault decision record 2026-08-31).
7. **Research pass before every non-trivial ticket** from T-P2 onward (general vault
   decision record 2026-09-03): which §§ of this spec the ticket touches, which
   `file:symbol` implements them, and what is in the spec with no surface / in the code
   with no §. The finding travels inside the ticket.

## §3 Stack and pins

- Vite + TypeScript strict, vanilla DOM for the panel (no React), Three.js for the
  stage. **Pin Three.js to one release at T-P1 and record the version here as P-1.**
  Later upgrades are a ticket with PG re-bless, never a drive-by.
- Vitest for unit tests, Playwright for PG capture, lefthook (typecheck pre-commit),
  GitHub Actions `ci.yml` (`guards → tsc → vitest`) and `pg-capture.yml` — all ported
  from Gearfall's shape.
- Video muxing: WebCodecs (`VideoEncoder`, H.264/AVC) with a muxer library **only if its
  licence is permissive and recorded**; WebM via `MediaRecorder` on
  `canvas.captureStream()` is the mandatory fallback and the Safari path.
- Deploy: Cloudflare Pages or Netlify from `main`, configured in T-P1. The live URL is
  a deliverable of the first ticket, not the last.
- Assets: **zero external files.** Environment lighting is generated procedurally
  (§4.4). The demo screenshot in the empty state is Thohared's own image committed to the
  repo.

## §4 Product scope — v1 (everything a ticket may cite)

### §4.1 Input
- Drop, paste (Ctrl/Cmd+V) or file-pick one raster image (PNG/JPG/WebP). Max
  8192 px on the long side; larger is downscaled client-side with a visible note.
- Image is applied as the **screen texture**, colour space sRGB, with `fit: contain |
  cover` and a `pad` value. Screen corners are rounded in the shader via a signed
  distance mask, not by geometry cutting.
- Empty state shows the demo screenshot already mounted, so the first frame is a
  finished shot, never a blank stage.

### §4.2 Devices (parametric, generic)
One `DeviceSpec` type drives all devices:
`{ w, h, depth, cornerRadius, bezel, screenInset, frameMetalness, frameRoughness,
  glassClearcoat, standType: none | plate | hinge }`.
Presets (values chosen by eye, recorded in `src/devices/presets.ts`):
- `phone` — portrait slab, thin bezel.
- `tablet` — landscape or portrait slab, medium bezel.
- `laptop` — screen slab hinged to a base plate at an adjustable angle.
- `browser` — flat card with a neutral title bar strip (three plain circles, no glyphs).
- `card` — flat rounded card, no bezel; the "just make my screenshot float" case.
Every preset field is editable in the panel. Unit tests assert bounding-box dimensions
and that `screenInset < bezel < cornerRadius` invariants hold for all presets.

### §4.3 Camera and posing
- Orbit with constraints (no under-floor, no gimbal flip). `damp()`-based transitions,
  frame-rate independent (Jajce rig pattern, threejs vault Entry 2 E).
- Pose presets: `front`, `hero` (three-quarter, slight tilt), `top`, `lean` (device
  resting back on the floor). Each is a named camera + device rotation pair.
- **Responsive rule: change the camera, never the crop** (threejs vault Entry 2 E,
  `aspectFix`). Switching output aspect (§4.5) steps the camera back along its view
  axis and widens FOV; it does not letterbox.

### §4.4 Lighting and materials
- Frame: `MeshPhysicalMaterial`, metalness/roughness from `DeviceSpec`. Glass: clearcoat
  layer over the screen with a subtle fresnel; no transmission (cost, and it does not
  read on a screenshot).
- Environment: PMREM from a **procedurally generated gradient sky + one soft "window"
  patch**, regenerated per scene preset. No HDR files.
- **Contact shadow** under the device: depth captured from below into a 256² target,
  blurred twice, projected (threejs vault Entry 1 C). This is what grounds the shot.
- Scene presets (light + env + background colour): `soft studio`, `dark glass`,
  `warm sunset`, `clean white`. Four, not more, until v1 ships.
- Tone mapping: **AgX by default**, ACES selectable; exposure per preset (threejs vault
  night-street finding: ACES crushes warm light).
- **Anti-aliasing: MSAA off by default, opt-in toggle** (vault dead-end: default MSAA
  black-screens on ANGLE-D3D11). Export path (§4.6) supersamples instead.

### §4.5 Output frame
- Canvas aspect presets: `1:1`, `4:5`, `16:9`, `9:16`, `3:1` (banner). Padding slider.
- Background: preset colour, custom solid, two-stop gradient, or **transparent**
  (alpha preserved into PNG export).

### §4.6 PNG export
- Renders into an offscreen `WebGLRenderTarget` at `scale ∈ {1, 2, 3}` with
  `renderer.setPixelRatio(1)` and composites (threejs vault line-449 pattern), so
  export resolution is independent of the display's DPR and of the panel layout.
- Transparent background exports alpha. File name carries preset + aspect + scale.
- Acceptance: exported PNG dimensions equal `aspectPreset × scale × base` exactly;
  pixel diff between a 1× export and the on-screen PG capture under a threshold.

### §4.7 Video export
- Motion presets, each 3–6 s, easing curves from general vault Entry 1 (Reactiive
  spring/easing numbers): `turntable` (360° yaw), `tilt reveal` (rise from lean to
  hero), `float` (slow bob + parallax, loopable).
- **Rendering is driven by a virtual clock** — `stage.seek(frame / fps)` — never by
  wall-clock rAF, so frame N is identical on every machine and export is deterministic
  (threejs vault Entry 15 recording pattern).
- Primary: WebCodecs H.264 → MP4 at 1080p, 30 fps, 2× supersample per §4.6.
  Fallback: `MediaRecorder` WebM from `captureStream()`.
- The UI shows **the real render-to-realtime ratio** during export; it does not pretend
  to be realtime.
- Acceptance: frame count = `duration × fps` exactly; first and last frame PG-captured
  and compared against baselines; MP4 opens in Chrome, Firefox, and the OS default
  player on Windows and macOS.

### §4.8 State and shareability
- Full studio state serialised to the URL hash (`#s=<base64url json>`), **excluding
  the image** — a shared link opens the same scene with the demo image mounted and a
  "drop your screenshot" prompt.
- Keyboard: `1–5` devices, `Q/W/E/R` poses, `Shift+E` export PNG, `Shift+V` export
  video, `Space` toggle motion preview.

### §4.9 Layout
- Desktop: stage left, panel right (fixed 320 px).
- Mobile: full-bleed stage with a **bottom sheet** panel (Jajce pattern, threejs vault
  Entry 2 B). Export works on mobile for PNG; video export shows a capability check and
  degrades to WebM or a clear "desktop only for MP4" message.

## §5 Out of scope for v1 (recorded so nobody re-argues it)
- Multiple devices in one scene; text annotations; browser-chrome variants; cloud save;
  accounts; AI-generated backdrops (a Banana Pro / Higgsfield prompt exporter is a
  plausible v2 hook, not a v1 ticket); Lottie/Rive overlays; batch export; Safari MP4
  (WebM fallback only); WebGPU renderer.

## §6 Performance gate (portal-standard Gate 5b, adapted)
The **named segment** is a scripted 60 s Playwright sequence: load with demo image →
cycle all 5 devices → cycle all 4 scene presets → 3 pose transitions → start `float`
preview. ≥ 1,500 frames. Report **p50 and p99 frame time and hitch count (>50 ms)**,
median across **5 runs with CoV and n**. Budgets: desktop Chrome p50 ≤ 8.3 ms,
p99 ≤ 16.7 ms, 0 hitches; mid-tier phone p50 ≤ 16.7 ms, p99 ≤ 33.3 ms, 0 hitches.
Verdict is **PASS / FAIL / LOW-TRUST** (CoV > 20 % or n < 3 is LOW-TRUST, not a pass).
Shader warm-up at load so the first preset switch is not a compile hitch.

## §7 Evidence rules (PG pipeline)
- `?pg=1` puts the stage in deterministic mode: fixed camera, motion frozen at t=0,
  demo image, DPR 1, fixed canvas size. Every device × scene preset has a baseline.
- Baselines live in `fixtures/pg/` and are **read-only to the agent**. A change is a
  human bless in its own commit with a one-line rationale (PG-3(b) form).
- A ticket is not done on the agent's word. Done = CI green + PG diff within threshold
  or blessed + the reviewer's fresh-context pass.

## §8 Ticket ladder

Sequential unless marked. One agent, one ticket, one PR. Sizes are calendar guesses
for part-time work alongside Gearfall; the buffer at the end is real, not decorative.

| # | Ticket | Cites | Deliverable | Guess |
|---|---|---|---|---|
| T-P1 | **Scaffold + live URL.** Public repo, MIT, Vite+TS+Three (pinned → P-1), lefthook, `ci.yml`, `protect-files.py`, denylist guard (§2.1), no-network guard skeleton (§2.2), Cloudflare/Netlify deploy, README stub with the promise (§1). | §2, §3 | A placeholder page live at a public URL, CI green. | 1–2 d |
| T-P2 | **Parametric device set.** `DeviceSpec`, 5 presets, rounded-slab geometry, hinge for `laptop`, unit tests on invariants, first PG baselines (flat lit). | §4.2, §7 | 5 devices switchable, tests green, baselines proposed for bless. | 2–3 d |
| T-P3 | **Screenshot to screen.** Drop/paste/pick, sRGB texture, fit modes, SDF rounded-corner mask shader, downscale rule, demo-image empty state. | §4.1 | Any screenshot lands correctly on any device. | 2 d |
| T-P4 | **Studio lighting + materials.** Physical materials, procedural PMREM env, contact shadow, 4 scene presets, AgX/ACES, MSAA opt-in. Critic loop: one contact sheet of all device × scene captures reviewed before PR. | §4.4 | Four presets that look like product photography; contact sheet in the PR. | 3 d |
| T-P5 | **Camera + posing.** Constrained orbit, `damp()` transitions, 4 poses, `aspectFix`. | §4.3 | Poses and aspect switches without crop. | 1–2 d |
| T-P6 | **Output frame + background.** Aspect presets, padding, solid/gradient/transparent. | §4.5 | Frame controls; transparent renders correctly on screen. | 1 d |
| T-P7 | **PNG export.** Offscreen RT, `setPixelRatio(1)` composite, 1×/2×/3×, alpha, naming; dimension + diff tests. | §4.6 | Pixel-exact PNG downloads. | 1–2 d |
| T-P8 | **Video export.** Virtual clock, 3 motion presets, WebCodecs MP4 + WebM fallback, honest progress ratio; frame-count and first/last-frame tests; muxer licence into `LICENSES.md`. | §4.7 | 4-second MP4 that opens everywhere listed. | 3–4 d |
| T-P9 | **State, shortcuts, mobile.** URL hash state, keyboard map, bottom sheet, capability messaging for video on mobile. | §4.8, §4.9 | Shareable links; usable on a phone. | 2 d |
| T-P10 | **Release pass.** Gate-5b segment + 5-run report, no-network Playwright assertion, README with GIF, OG tags, favicon, submission fields (name, demo URL, repo, 200-char blurb). | §2, §6, §7 | Report committed to `reports/`; entry submitted. | 2 d |
| T-P11 | **Fixups** from fresh-context review of T-P7–T-P10. | — | — | buffer 3 d |

Rough total: 21–26 working slots against 25 calendar days shared with Gearfall. If the
calendar slips, **T-P8 video export is the first cut** (ship PNG-only, keep the motion
presets as on-screen preview) — Best Replacement and Most Polished survive that cut;
Most Creative weakens. Do not cut T-P4 or T-P10 under any schedule.

## §9 P-entries (amendments)
- P-1 — Three.js pinned at T-P1 (2026-09-05): `three@0.185.1`, `@types/three@0.185.4`.
  Upgrade is a ticket with PG re-bless (§3).
- P-2 — Deploy provider (2026-09-05): **Vercel**, production from `main`, preview
  deploy per PR. Replaces "Cloudflare Pages or Netlify" in §3; the T-P1 GitHub Pages
  workflow is removed. Vercel Analytics and Speed Insights stay OFF (§2.2).
  Live URL: https://plinth-phi.vercel.app/
- P-3 — `card` bezel (2026-09-05): §4.2 "no bezel" means *minimal* bezel, so the
  `screenInset < bezel < cornerRadius` invariant holds for every preset with no special
  case. `card.bezel = 1 mm`, `card.screenInset = 0.5 mm`. (T-P2 research pass, F1.)
- P-4 — Panel ticket (2026-09-05): §4.2 "editable in the panel" and §4.9 describe a panel
  that no §8 row builds. The panel scaffold (vanilla DOM, §4.9 layout) lands in **T-P6**,
  and every later ticket adds its own section to it. T-P2..T-P5 switch state through
  `?device=` / `?pg=1` query params and the `window.__plinth` QA hook, which are dev and
  capture affordances, not user state (§4.8 hash state remains T-P9). (T-P2 research
  pass, F2.)
- P-5 — Paper trail (2026-09-05): every §2.7 research pass is committed as
  `docs/tickets/T-Pn-research.md` (or the research section of `docs/tickets/T-Pn.md`),
  every ticket as `docs/tickets/T-Pn.md`, every review verdict as a GitHub review on the
  PR. A finding or verdict that exists only in a chat does not exist. Conventions in
  `docs/tickets/README.md`.
- P-6 — §4.4 decisions from the T-P4 research pass (2026-09-05,
  `docs/tickets/T-P4-research.md`): (1) on-screen anti-aliasing is an SMAA pass by
  default; the §4.4 MSAA opt-in lives on the composer's render target (`samples: 4`),
  never on the WebGL context, and is ignored in `?pg=1` (F6, F7). (2) The screen is one
  `MeshPhysicalMaterial`: black base, the picture as emissive, the §4.4.1 glass as its
  clearcoat layer, `toneMapped = false`, and it must stay exempt through the composer
  (F2, F3). *Corrected during T-P4:* the research proposed a second additive glass
  plane. The composer's targets are sRGB-encoded per fragment, so the blend unit sums
  ENCODED values — `enc(a) + enc(b)`, never `enc(a + b)` — and the transfer function
  lifts a small linear reflection into a large step (measured +64…+92 at the screen
  centre under the bright presets). Nothing is counted twice; the reflection is encoded
  before it is added. Glass and picture are therefore one material, and the reflection
  is added in linear light inside the fragment. (3) The contact-shadow plane is the only floor visual; `scene.background` is
  the sweep (F5). (4) The F8 preset table is the recorded starting point for the T-P4
  critic loop; final values are reported in the PR.

- P-7 — T-P4 review fixes (2026-09-06, PR #5 fresh-context review): (1) the composer's
  render targets are **half float**. `isXRRenderTarget` forces the linear internal
  format for a multisample renderbuffer while the resolve texture is allocated without
  it, so an 8-bit target gives `RGBA8` against `SRGB8_ALPHA8`, the multisampled blit is
  `INVALID_OPERATION`, and the §4.4.6 MSAA opt-in drew nothing; an `SRGB8_ALPHA8`
  attachment also round-trips the transfer function a second time and loses the top
  highlight levels (232→233, 252→253, 254→255 measured). Half float fixes both and is
  guarded by `guards/screen-exempt.test.ts`. (2) Recorded numbers that until now lived
  only in code: `SCREEN_GLARE_INTENSITY = 0.35` (`envMapIntensity` of the screen's
  clearcoat — how much of the environment the glass shows), `GLARE_MAX = 24/255` (the
  bound the guard holds that glare to at the screen centre), and the window intensity
  of `dark-glass` = 24, which is outside the 4–12 range the research proposed and is
  the value the critic loop settled on.

- P-8 — Laptop deck (2026-09-06): §4.2 describes the `laptop` as a screen slab hinged to a
  base plate, and a bare plate does not read as a laptop. The base carries a **generic key
  grid and a trackpad**: 14 × 5 plain rounded caps in one `InstancedMesh` (one draw call) on
  a darker panel, plus a rounded trackpad rectangle. No glyphs, no legends, no key layout,
  no proportions taken from any manufacturer's machine (§2.1) — the caps are a uniform grid,
  which no real keyboard is. Proportions are fractions of the base plate, in
  `BUILDER_RATIOS`. This is device geometry, so it belongs to §4.2 rather than §4.4; it
  landed during T-P4 because the missing keyboard was found on the T-P4 contact sheet and
  no baseline had been blessed yet, which made it free to change.

- P-9 — §4.1 input semantics (2026-09-08, `docs/tickets/T-P3-research-2.md`; authored
  by GPT-6 Astra, landed as its own commit per P-5): (1) `pad ∈ [0, 0.25]` is a
  fraction of the shorter screen side, applied as an equal margin on all four sides;
  the margin uses `padColor`, default `#ffffff`, and both are state fields T-P9
  serialises into the URL hash (§4.8). This is a spec fact because it fixes the
  meaning of the visible margin and shared state across tickets. (F10; T-P3 v1 F2.)
  (2) The texture cap is `cap = min(8192, renderer.capabilities.maxTextureSize)`;
  images whose long side exceeds `cap` are downscaled client-side to that cap, and
  the visible note names the cap that applied (§4.1.1). This is a spec fact because
  it defines the image-size limit and user-visible behaviour on each device. (F10;
  T-P3 v1 F5.) (3) EXIF orientation is applied at decode through `createImageBitmap`
  with `imageOrientation: 'from-image'`; no manual rotation UI in v1. This is a spec
  fact because it defines the orientation of imported images and the boundary of the
  v1 controls. (F10; T-P3 v1 F8.) (4) The demo is `public/demo.png`, Thohared's own
  image (§3), committed in a standalone human commit before T-P3 v2 opens; the empty
  state mounts it before the first frame (§4.1.3). This is a spec fact because it
  fixes the required asset's provenance and availability and the first-frame
  promise. (F6, F8; T-P3 v1 F6.)

- P-10 — Competition release plan (2026-09-11; Thohared accepted the direction;
  planning research: `docs/tickets/RELEASE-PLAN-research.md`, F1–F15):
  1. **Positioning (§1; F1/F12).** Prioritise a finished, reliable product for
     Most Polished and a complete screenshot-to-promotional-image workflow for
     Best Replacement. Creativity is supported by composed looks and motion.
     The historical price/platform claims in §1 are not current evidence:
     browser delivery alone is not unique, and Plinth does not claim to replace
     every feature of a capture tool or a full animation editor. Publish only
     verified product capabilities and pricing comparisons. The product promise,
     the stack and §2 hard rules remain in force.
  2. **Delivery order (§8, P-4; F2/F3).** After the merged T-P1–T-P4 work,
     including T-P3 v2, the remaining order is **T-P5 → T-P6 → T-P7 → T-P9
     core → T-P8a (motion) → T-P8b (conditional video export) → T-P10 →
     T-P11**. T-P8a/T-P8b replace the original combined T-P8 ticket; each
     has its own research, implementation ticket, PR and fresh review.
     This supersedes the old relative order of T-P8 and T-P9. T-P6 owns the responsive panel scaffold
     on desktop and mobile, including touch-safe primary controls; T-P7 owns
     actual PNG download on both. T-P9 core owns the remaining mobile polish,
     validated/versioned URL hash state and non-video shortcuts. Mandatory
     T-P8a owns the virtual clock, all three §4.7 on-screen motion presets,
     preview controls, Space and motion-state integration with T-P9.
     Conditional T-P8b owns MP4/WebM export, export capability messages,
     progress and Shift+V, using T-P8a's clock and T-P9's infrastructure.
     Until those features exist, no
     inactive shortcut or unavailable export is presented as working.
  3. **Panel scope (§4.2–§4.5, P-4; F4/F8).** T-P6 adds exactly four curated
     composition presets built from the existing device/scene choices and
     T-P5 poses, with preview thumbnails; it adds a reset of composition
     settings that preserves the loaded image. The ticket defines each
     preset's complete settings, reset defaults and interaction semantics.
     Primary controls cover image fit/padding, device, composition, scene,
     background and output frame; detailed geometry/material controls are
     grouped under Advanced, without removing the §4.2 editable fields.
     Establish a shared in-memory settings contract for controls and reset;
     persistent URL serialization remains T-P9. This adds no scene-lighting
     presets beyond the four in §4.4, external assets, extra devices,
     multi-device scenes, batch export, account or backend.
  4. **Research gates (F5–F9).** T-P5 must cover rotated world bounds,
     contact-shadow updates, floor constraints, deterministic timing and
     preservation of the accepted wide-screen perspective. Before opening
     their implementation tickets, T-P6/T-P7 must settle transparent preview,
     the colour-preserving export path, exact base dimensions/rounding for
     each aspect, the pixel-comparison method/threshold and behaviour when a
     requested size cannot be supported. Before T-P8b, research must verify
     encoder/format capabilities and whether each path meets the exact
     frame-count contract. Any missing normative decision is a separate
     P-entry before the affected build, not an implementation guess. This
     entry does not reduce dimensions silently, relax the video contract,
     change the Safari policy or weaken any guard/baseline/test.
  5. **Milestones and cut decision (§8; F2/F3/F9/F13/F14).** Target usable PNG plus
     mobile controls by September 17, video decision on September 19, and a
     stable video implementation by September 23 if retained. The existing
     first cut remains T-P8b video export: if it threatens the complete PNG/mobile
     flow or release verification, Thohared chooses the already permitted
     PNG-only release. T-P8a remains required, including `float` for the
     unchanged §6 segment; the cut does not remove the three on-screen
     motion presets. Reflect the selected
     scope in the UI, README and submission. Do not claim a cut feature works.
     Target T-P10 on September 24–25 and the full three-day T-P11 repair
     buffer on September 26–28. Submit only after blocking review findings
     are closed and affected checks pass on the final commit; September
     28 is the target, with September 29–30 reserved for contingency.
     T-P10 and the T-P11 repair buffer are protected. Dates in
     `docs/RELEASE-PLAN.md` are planning targets, never permission to skip
     research, CI, independent review or a required baseline bless.
  6. **Evidence and handoff (§6–§7; F10–F12).** Observe performance during
     T-P5/T-P6; retain the full five-run §6 release gate and report its actual
     hardware and trust level. A proposed usability target is four of five
     first-time participants independently downloading a usable PNG within
     one minute after readiness; record the observations, not an invented
     success rate. T-P3 v2 is merged with an explicitly recorded owner merge
     exception, not a retroactive fresh review or fixture bless. Obtain a
     fresh-session post-merge audit and prepare the CI contact sheet for
     Thohared's first bless after T-P5, or earlier at his direction. Only Thohared
     blesses fixtures. Prepare the submission for September 28, ahead of the
     published September 30 New York deadline; submission and merge remain
     Thohared's decisions. No prize outcome is guaranteed by this plan.
  7. **Environment gate before T-P5 implementation (F15).** Verify scoped
     Git read/write access, the supported Node/dependency installation and
     Chromium in the selected build surface. Record a then-current main
     SHA with successful `npm ci`, `npm run ci` and `npm run build`
     results from that surface. If using Astra, the approved T-P5 ticket
     write set must drive a separately scoped and authorized runner profile,
     with verified base/candidate checks before implementation packets are
     sent. The T-P3 profile is not authorization for later tickets. A cloud
     pass does not establish local CI, and the documentation-only exception
     for this planning PR does not apply to T-P5. Read-only research may
     proceed before the gate passes; implementation may not. Failure moves
     the schedule and any video-cut decision, never removes the gate.

- P-11 — Predlog ugovora kamere i poziranja (2026-09-11, planska Codex sesija;
  tačan backend identifikator nije izložen; `docs/tickets/T-P5-research.md`,
  F1–F3/F6–F7/F10–F13). **Predlog na PR grani; postaje važeći tek posle
  Thoharedove odluke i merge-a.** Ne predstavlja implementaciju ili potvrdu slika.
  1. **Izvor i koordinatni ugovor (§4.3; F10–F12).** Referenca za damp/aspectFix
     je `threejs-technique-vault` Entry 6 F, ne Entry 2 E. Prenosi se matematički
     princip; kage kod bez odobrene licence se ne kopira. World jedinica ostaje
     metar, +Y je gore, pod je y=0, +Z je prednja strana osnovnog uspravnog
     ekrana. Kamera gleda u centar posedovanih world granica uređaja, sa up=(0,1,0).
     Poza obuhvata ceo uređaj, uključujući laptop bazu; ne menja `DeviceSpec`,
     hinge, sliku ili crop. Rotacija je lokalna XYZ Euler rotacija u stepenima
     u tabeli ispod, konvertovana u quaternion za prelaz. Pre rotacije uređaj
     koristi builder-ov lokalni pod i centriranje; posle nje prevesti ceo uređaj
     tako da je centar njegovog world raspona X/Z na (0,0), a njegova stvarna
     najniža tačka na y=0. Isto važi tokom prelaza, bez kumulativnog pomeranja.
  2. **Četiri poze i prihvaćeni kadar (§4.3; F1/F12).** Podrazumevana poza je
     `hero`. Smer u tabeli je vektor od target-a ka kameri, normalizovan pre
     određivanja udaljenosti. „Široki” su klase tablet/browser/card po ID-u,
     kao u prihvaćenom T-P3 v2 kadru; ta klasifikacija ne zavisi od upload slike.
     Početne vrednosti za implementaciju su:

     | Poza | Rotacija celog uređaja XYZ | Smer ka kameri |
     |---|---|---|
     | `front` | (0,0,0) | (0,tan(5°),1) |
     | `hero` | (0,0,0) | široki (0.2,0.16,1); phone/laptop (0.28,0.38,1) |
     | `top` | laptop (0,0,0); ostali (-90,0,0) | laptop (0,sin(65°),cos(65°)); ostali (0,sin(80°),cos(80°)) |
     | `lean` | (-20,0,0) | (0.2,0.16,1) |

     `top` pokazuje ekran položenih slabova i ekran/bazu otvorenog laptopa;
     `lean` naginje ceo uređaj unazad, sa osloncem na pod. Hero zadržava mali
     ugao pogleda postojećeg kadra, naročito širokih ekrana. Na referentnom
     aspektu a0=1280/800 hero zadržava postojeće smerove, vertikalni FOV
     (24° široki, 32° phone/laptop) i postojeću `frame()` udaljenost na osnovi
     `67afe76b`, osim ako dokaz projekcije zahteva dodatno udaljavanje.
     To nije dopuštenje da se ponovo iskrive široke ivice: CI kontaktni list
     svih poza i širokih uređaja ide Thoharedu na vizuelnu potvrdu pre prihvatanja.
  3. **Responzivno uokviravanje (§4.3/§4.5; F1/F2/F12).** Za pozitivan konačan
     aspekt a, r=clamp(a0/a-1,0,1), FOV=FOV0+4°*r. FOV0 je navedena vrednost
     klase uređaja; zato široki ekrani ostaju u rasponu 24–28°, a ostali 32–36°.
     Manji aspekt menja FOV i udaljenost duž iste ose, ne rotaciju/target,
     proporcije geometrije ili mapiranje slike. Za svaki trenutni pogled prvo
     odrediti referentnu udaljenost za a0 i FOV0 po postojećem `frame()` izrazu
     (FRAME_FILL=0.6, sada primenjenom na posedovane world granice). Stvarna
     udaljenost je najmanje ta referentna udaljenost i mora zadovoljiti
     projekciju svih osam uglova konzervativnog world AABB-a: konačne vrednosti,
     pozitivna dubina između near/far i |NDC x|, |NDC y| ≤ 0.9. Near/far moraju
     obuhvatiti ceo uređaj; dodatna udaljenost je dozvoljena kad je potrebna.
     Na širokom aspektu ne približavati uređaj samo da bi popunio širinu.
     Ne uvoditi letterbox ili crop. Ova margina je zaštita uređaja u T-P5;
     korisnički output padding dolazi zasebno u T-P6.
  4. **Orbit i prekid (§4.3; F6/F7).** Azimut se meri od +Z ka +X i ograničen
     je na [-75°,75°]; elevacija iznad XZ poda na [5°,85°]. Nema roll-a kamere,
     gimbal flip-a ili pogleda ispod poda. Jedan aktivan pointer drag menja
     orbit; pan, wheel/pinch zoom nisu deo ovog ticketa. Prvi stvarni pomeraj
     prekida automatski prelaz iz tada prikazanog stanja, zadržava tadašnju
     rotaciju uređaja i postavlja stanje poze na custom (`null` ID); ne vraća
     početak ili cilj prelaza. Sledeći izbor poze kreće iz tog stanja. Resize
     čuva izabranu/custom pozu i orbit. Promena uređaja/spec-a čuva stanje
     poziranja, ponovo meri geometriju i uokvirava je. Ulaz van domena, NaN ili
     beskonačnost na QA API-ju se odbija bez delimične promene stanja; delta
     orbita se ograničava navedenim granicama. Kontroler poseduje i uklanja
     sve svoje listenere, pointer capture i zakazane callback-ove pri gašenju.
  5. **Prelazi i PG (§4.3/§7; F7/F12).** Trajanje prelaza je 0.75 s, lambda=8
     s⁻¹. Iz fiksnog početka ka nepromenjenom cilju za ukupno vreme t koristiti
     težinu 1-exp(-8*t), a pri t≥0.75 tačno postaviti cilj i zaustaviti rad.
     Quaternion interpolacija ide kraćim lukom; smer kamere preko azimuta i
     elevacije u zadatom opsegu. Floor korekcija i bezbedan framing računaju
     se iz trenutne interpolirane poze, ne interpoliraju se samo krajnji AABB-i.
     Novi cilj pre završetka hvata trenutno prikazano stanje i vraća t na 0.
     Čista vremenska funkcija prima konačan dt≥0 u sekundama; dt=0 ne menja
     stanje. Bez inputa i promene cilja, isto ukupno vreme daje isto stanje
     nezavisno od podele na kadrove. Interaktivni adapter koristi timestamp
     iz requestAnimationFrame callback-a; ne uvodi Date, performance.now ili
     random u `src/`. Pauza vidljivosti zaustavlja raspored i resetuje samo
     prethodni rAF timestamp pri povratku, bez skrivenog skoka vremena.
     PG ne priključuje orbit input ili interaktivni raspored; izbor poze i
     query stanje postavlja odmah. Odvojena čista funkcija dozvoljava precizno
     uzorkovanje prelaza za testove; PG se ne oslanja na čekanje realnog vremena.
     Postojeći default ?pg=1 ostaje 1280×800/DPR1/demo; dodatni capture slučajevi
     za aspekte su eksplicitni QA izbori. Puni seek i motion pripadaju T-P8a.
  6. **Pod, senka i odgovornost (§4.4/P-6/P-7; F2/F3/F11).** Posle rotacije
     ažurirati world matrice, uraditi centriranje/floor korekciju, ponovo
     izmeriti granice, uokviriti i tek onda osvežiti senku/prikaz. Floor dokaz
     uključuje geometriju instanci; konzervativni AABB bez dodira najniže
     stvarne tačke nije dovoljan za tvrdnju da uređaj stoji na podu. Senku
     invalidira promena world geometrije/poze ili scene preset-a; čista promena
     kamere/aspekta ne zahteva novi depth capture. Snapshot svih privremeno
     izmenjenih render/scene stanja i njihovo vraćanje u finally važe i kada
     depth/blur baci izuzetak. Greška ne ostavlja lažan uspešan capture ili
     sakrivenu ravan. P-6/P-7 boja, materijali, pipeline i postojeći guardovi
     ostaju; P-10(7), nezavisan review, Thoharedova PG potvrda i merge nisu ovim
     predlogom zamenjeni ili odobreni.

- P-12 — Numerički neizvodljiv aspekt (2026-09-12; T-P5, F14;
  `docs/tickets/T-P5-research.md`; Thohared je odobrio konkretan tekst u razgovoru):
  Ulazni aspekt mora biti pozitivan konačan broj. Uslovi uokviravanja iz
  P-11(3), uključujući NDC marginu, near/far, propisani FOV, očuvanje slike
  i minimalnu referentnu udaljenost, ostaju obavezni. Ako se za zahtev ne
  može izračunati konačna kamera i validna projekcija u korišćenoj IEEE-754
  aritmetici, zahtev se odbija uz grešku pre bilo kakve promene vidljivog
  stanja. Ne stezati, zaokruživati ili menjati traženi aspekt da bi prošao.
  Ograničen broj iteracija ili sporo izvršavanje algoritma sami po sebi nisu
  numerička neizvodljivost. Svih pet propisanih izlaznih aspekata ostaje
  obavezno podržano. Pri neuspehu postojećeg Stage setter-a sačuvati prethodnu
  kameru, pozu, uređaj i sliku. Ova dopuna ne određuje PNG dimenzije,
  maksimalnu veličinu izvoza ili kasnije T-P6/T-P7 odluke.

### P-13 — Izlazni okvir, alpha i PNG ugovor (2026-09-12)

Thohared je u razgovoru izričito odobrio odluke 1–6 iz
`docs/tickets/T-P6-decisions-proposal.md` na commitu
`da8c54cb7dbdad29e414cfb3971a6b8d41f0f26e`. Ova dopuna prenosi taj
ugovor u specifikaciju; odobrenje nije test PASS, visual bless ili merge.
Autor upisa: Codex. Cites: §4.2, §4.4–§4.6, P-6/P-7/P-9/P-10/P-11/P-12;
T-P6 research F2–F8/F11/F15.

#### 1. Tačne PNG dimenzije — F6

| Aspekt | 1× | 2× | 3× |
|---|---|---|---|
| 1:1 | 1080×1080 | 2160×2160 | 3240×3240 |
| 4:5 | 1080×1350 | 2160×2700 | 3240×4050 |
| 16:9 | 1920×1080 | 3840×2160 | 5760×3240 |
| 9:16 | 1080×1920 | 2160×3840 | 3240×5760 |
| 3:1 | 1920×640 | 3840×1280 | 5760×1920 |

Tabela je ugovor; obe integer dimenzije množe se celim scale 1/2/3.
Nema računanja iz CSS viewport-a, DPR-a ili približnog decimalnog aspekta,
nema zaokruživanja ni dodatnog skrivenog faktora supersampling-a. Scale znači
renderovanje i sačuvan PNG upravo navedenih dimenzija, bez naknadnog spuštanja
na 1×. Izlazni DPR=1; preview DPR ne određuje PNG. Default scale=1.

Banner je namerno 1920×640 na 1×, umesto ranije ilustracije 3240×1080:
najveća stranica u celoj tabeli je 5760, ne 9720. To smanjuje trošak, ali
**ne garantuje** podršku na svakom GPU-u. Najveći kadar ima 18.662.400 piksela.
Sve veličine su izbori koje aplikacija proverava, ne obećanje univerzalnog 3×.

#### 2. Velike slike, ograničenja i oporavak — F7

Politika prijema zahteva:

- Najviše 20.000.000 izlaznih piksela po slici i jedan izvoz istovremeno.
- Obe stranice moraju stati u relevantne MAX_TEXTURE_SIZE,
  MAX_RENDERBUFFER_SIZE i obe MAX_VIEWPORT_DIMS komponente stvarnog konteksta.
  P-9 cap za uvoz slike nije export limit i ne koristi se kao dokaz podrške.
- Dodatni planski budžet izvoza: 48 bajtova po izlaznom pikselu + 32 MiB,
  najviše 1024 MiB po zahtevu. To je **politika prijema**, ne očitana slobodna
  memorija, garantovana gornja granica browser procesa ili tvrdnja o telefonu.
  Obuhvata planirane full-size color/depth/AA/readback/konverzione površine;
  postojeći preview, upload, driver overhead i encoder interne kopije mogu
  povećati stvarnu potrošnju. T-P7 ticket mora popisati žive alokacije i koristiti
  veći izračun ako izabrana implementacija prelazi ovaj planski model; ne sme
  potcenjivanjem proći budžet. Najveći kadar je po ovom modelu ~886,3 MiB.
- Export koristi SMAA bez multisample renderbuffer-a na odabranoj 1×/2×/3×
  veličini; preview MSAA opt-in ostaje. To precizira §4.4/§4.6 supersampling:
  ne kombinovati visoku izlaznu rezoluciju sa skrivenim dodatnim 4× MSAA troškom.

Preflight odbija zahtev pre promene vidljivog stanja. UI navodi tražene
W×H i razlog, uz izbor manje skale koju korisnik sam potvrđuje. **Nema tihog
smanjenja rezolucije, automatskog ponovnog izvoza ili predstavljanja nižeg
kvaliteta kao 3×.** Ako ni 1× nije moguć, jasno odbiti PNG na tom uređaju.

Prolaz preflight-a nije garancija alokacije. Neuspeh target-a, framebuffer-a,
render/readback-a ili enkodiranja ne daje download/uspeh. Privremene resurse
osloboditi, a renderer/scene/camera stanje vratiti u finally. Sačuvati settings
i učitanu sliku; ne preći na demo. Ako GPU izgubi kontekst, trenutni prikaz
može privremeno nestati: prikazati oporavak, obnoviti GPU resurse iz sačuvanog
stanja kada je moguće, a inače ponuditi jasno ponovno učitavanje. Ne obećavati
neprekidan preview posle stvarnog context loss-a. Negativni testovi pokrivaju
svaku od ovih faza bez lažnog uspeha ili automatskog smanjenja dimenzija.

#### 3. Boja i providnost — F4/F5/F15

Preview i export dele alpha-aware SMAA neighborhood blend potvrđen kontrolisanom
probom. P-6/P-7 per-material tone mapping, screen exemption, half-float put i
postojeća gamma-2.2 SMAA interpolacija ostaju; ne dodavati globalni OutputPass.
MSAA ostaje opt-in za preview. Transparent pozadina koristi clear alpha=0;
kontaktna senka zadržava delimičnu alpha. Checkerboard je samo UI, ne PNG.

Render put prenosi premultiplied encoded RGB/alpha. PNG dobija straight RGB,
alpha i top-down redove: razdvojiti RGB od alpha samo jednom, normirati RGB=0
kada je alpha=0, bez drugog tone mapping-a ili transfer konverzije. Detalj
konverzije pre/posle RGBA8 mora proći navedena poređenja; ne clamp-ovati
neispravan SMAA RGB na alpha umesto korekcije mešanja.

#### 4. Poređenja i pragovi — F8

Acceptance granice su odvojene od postojećih PG baseline pravila:

1. PNG dimensions: tačne integer vrednosti iz tabele za svih 15 izbora.
   Dekodirana alpha i lossless PNG zapis moraju odgovarati ulazu enkodera;
   eksplicitno proveriti orijentaciju asimetričnim uzorkom.
2. Opaque 1× PNG naspram preview/PG reference: identično stanje, izlazne
   dimenzije iz 1× tabele, DPR1, SMAA, motion frozen i završen warm-up; max
   razlika 1/255 po RGB kanalu, alpha tačno 255. Referenca mora doći iz canvas
   izlaza, ne iz istog export target-a. To su dodatni QA capture slučajevi;
   postojeći default PG 1280×800 i njegov diff loop ne menjaju se.
3. Transparent: dekodirani PNG i nezavisni premultiplied preview readback,
   istog foreground-a i istih dimenzija, kompozitovati preko crne, bele i
   obojene šahovnice; max 2/255 po RGB kanalu i max 1/255 alpha. Gde je alpha=0
   RGB se ne poredi kao vidljiva boja, ali se zahteva normalizacija PNG RGB=0.
   Ne koristiti opaque rerender sa promenjenom pozadinom kao alpha oracle.
4. Kontrolisani SMAA blend oracle: max 1/255 po RGBA kanalu, opaque parity max
   1/255; originalni pogrešni shader mora pasti. PNG greške flip/lost-alpha/
   missing-unpremultiply i dodatni double-tone-map moraju pasti na relevantnoj
   proveri. Prag se ne podiže da neispravan put prođe.

Dokazi do sada: 128 blend slučajeva prolaze, opaque byte parity 0; osam PNG
kadrova ima max 0 preko crne/bele i 1 preko šahovnice; tri transportne greške
padaju. **Puna gornja acceptance matrica još nije izvršena.** Postojeće probe
su 320×200, phone/laptop, soft-studio, Linux/SwiftShader. Budući ticket zahteva
svih pet uređaja/četiri scene, oba tone mapper-a, sve aspekte i transparent
input. Velike veličine i mobilni download/capability proveravaju se u T-P7;
T-P6 mora dokazati stvarni transparent preview. Usvajanje praga nije test PASS.

#### 5. Output padding — F2

Posebno stanje `outputPad` u [0,0.25], UI 0–25%, korak 1 procentni poen,
default 0. Označava dodatno udaljavanje uređaja u kadru, **ne** image margin.
Prvo izračunati P-11/P-12 bezbednu osnovnu kameru sa udaljenošću d0, zatim
zahtevati udaljenost najmanje d0/(1-2*outputPad) od istog target-a duž iste
ose; near/far i bezbednu projekciju ponovo potvrditi. FOV ostaje propisani.
0 čuva postojeći kadar; 25% zahteva dvostruku osnovnu udaljenost. Vrednost
nije obećanje da je prazna ivica tačno toliko piksela/procenata slike.
Promena ne menja pozu, orbit, DeviceSpec, upload, image fit ili P-9 image pad.
Ne dodavati letterbox. Test mora dokazati formulu i monotono smanjenje
projektovanog uređaja kroz vrednosti i aspekte, uz očuvanje P-11 margine.

#### 6. Pozadina i hinge — F3/F11

Background stanje: preset, solid, gradient ili transparent. Preset prati boju
izabrane lighting scene; u ostala tri režima promena scene čuva custom izbor.
Solid boja je sRGB #RRGGBB. Gradient u v1 ide vertikalno od gornje do donje
boje, linearno interpolira encoded sRGB kanale u izlaznim koordinatama, bez
dodatnog tone mapping-a, alpha=1. Izbor smera nije dodatna kontrola u v1.
Početne custom boje: solid #ffffff; gradient top #f2f4f8, bottom #c8d3e3.
Reset bira preset režim. Promena moda čuva prethodno unete custom boje.

Hinge je **slider 60–150°, korak 1°**, u Advanced, aktivan kada je standType
hinge. Runtime ostaje u radijanima. Ne menjati postojeći laptop default 1.85
rad (~106°) radi UI zaokruživanja; prikaz može zaokružiti, tek korisnikov unos
zadaje ceo stepen. Reset vraća tačan preset. Neaktivno polje čuva vrednost i
ne menja geometriju slab-a. Ovim se rešava §10 slider/two-values pitanje;
puni ostali Advanced rasponi i četiri kompozicije pripadaju T-P6 ticketu.


### P-14 — Shareable state, shortcuts and mobile contract (2026-09-13)

Thohared approved the complete six-part proposal in
`docs/tickets/T-P9-decisions-proposal.md` at PR #20 head
`49d4fc2b08ad547c3c3facfedfafba9c064fda29` with “Odobravam”.
This standalone planning amendment transfers those approved sections unchanged
apart from heading depth. Author: Codex (backend identifier not exposed).
Cites §2, §4.1–4.6, §4.8–4.9, P-9/P-10/P-11/P-12/P-13;
`docs/tickets/T-P9-research.md`, F1–F12.
The approval defines the contract, not implementation, review or merge success.
This amendment becomes active on main when the planning PR is merged.

#### 1. What a link contains — F2/F5/F6

Keep `#s=<unpadded base64url UTF-8 JSON>`. Version 1 has exactly:

```text
{ v: 1, device, spec, view, scene, tone, msaa, aspect,
  outputPad, background, fit, pad, padColor, pngScale }
view = { pose: "front" | "hero" | "top" | "lean" }
    OR { pose: null, rotation: [x,y,z,w], direction: [x,y,z] }
```

`spec` contains every existing DeviceSpec field, including inactive hinge;
`background` contains mode, solid, top, bottom. pngScale is integer 1/2/3,
default 1, and becomes shared in-memory state used by the select and Shift+E.
No filenames, dimensions/identity of the uploaded file, pixel bytes, URLs to
images, blob download URLs, busy/recovery status, device-specific GPU caps,
viewport/DPR, panel scroll/open/focus or animation progress. Composition
identity is derived only from exact agreement with its actual settings and
settled pose; otherwise Custom. No redundant identity that can override fields.
Colors canonicalize to lower-case six-digit hex; numbers keep round-trip
precision. Default hinge remains 1.85 radians, without UI step rounding.

For public links, geometry/material numbers must lie within existing visible
control ranges in panel.ts (metres/radians in DTO). Steps constrain user entry,
not deserialization: precise defaults and finite fractional values in range
remain valid. All Stage invariants and legal orbit limits also apply. This
bounded public input domain does not narrow the existing QA API; attempting
to share an out-of-domain QA state fails visibly without mutating the studio.
Reject unknown keys at every schema level, arrays of wrong length, null where
an object is required, wrong types, non-finite numbers, zero/non-unit vectors
and quaternions, invalid invariants and prototype keys before resource creation.
Do not recursively merge parsed objects or normalize invalid data into validity.
Use existing unit-vector tolerance and numeric framing validation. Reject input
above 8192 encoded payload characters before base64/JSON decoding; this is an
application limit, not a claim about universal browser URL limits.

#### 2. A shared view is the view currently displayed — F3/F4

A settled named pose serializes its ID. During a transition, or after orbit,
serialize the currently displayed rotation/direction as custom. The sender's
animation continues; sharing must not jump it to the target or finish it.
Position, camera distance/FOV/near/far are derived again by P-11/P-12/P-13
from the device, view and output aspect, not imported as arbitrary transforms.
Restore immediately without replaying a pose transition. Do not reuse the PG
flag to do so: restoring MSAA=true must retain it in the interactive editor.
A pending image decode retains existing latest-request-wins ownership.
A GPU failure during application is a recovery/error state, never a successful
partial restore; retain recoverable CPU state and user image per P-13.

#### 3. Loading, navigation and errors — F4/F7/F11

A fresh shared URL opens the demo image and an English notice:
“Scene loaded. Add your screenshot — images are not included in links.”
A valid hash takes precedence over legacy scene/device/composition/background
queries in the normal editor. PG continues its existing explicit query contract
and ignores hashes, synchronization and studio shortcuts entirely.
On a fresh invalid/oversized/unsupported-version link, show the ordinary default
demo scene plus a clear invalid/unsupported-link message. Do not partially apply
its fields. Preserve the original hash until an explicit user settings change
or Copy link action; do not silently erase a future-version link on startup.
In-tab hash navigation restores valid settings while preserving the current
uploaded image. Invalid navigation preserves previous settings/image and shows
an error. Removing the hash restores default studio settings and pngScale=1,
while retaining the in-tab image. Repeated navigation must not create a loop.
Listen to relevant hash/history navigation; dispose all listeners/timers.
While recovery is unavailable, defer the latest navigation request until ready;
a failed recovery retains the reload path instead of applying into dead GPU state.
Version 1 must remain readable when T-P8a introduces a later version. A future
unknown version is explicitly unsupported, never interpreted as version 1.

#### 4. Copy link and automatic synchronization — F5/F8

Add an English “Copy link” action and a persistent brief explanation that the
image is excluded. Copy a URL for the current origin/path plus canonical hash;
remove legacy QA/query flags from the copied URL. Do not hard-code the production
host into preview links and do not retain arbitrary query tokens in copied links.
No server, shortener, remote upload or external dependency.

Normal editing updates the current address via replaceState, not one pushState
per input/frame. Coalesce changes (250ms idle delay) and avoid serializing
unchanged settings, image-only changes, viewport/layout or transient status.
Copy link always snapshots the latest displayed state immediately, independent
of a pending delayed URL write. Successful clipboard write alone shows “Link
copied”. If copying is unavailable or rejected, show a selectable read-only URL
with “Copy this link manually”; preserve editing/export and never claim success.
A failed History API update shows a non-destructive notice; the explicit Copy
link URL is still built from current state, not from stale location.hash.
Reload represents the latest completed address update; this is not disk/cloud
storage or undo history. An unchanged empty-start page need not gain a hash.

#### 5. Shortcuts and mobile scope — F9/F10

1/2/3/4/5 select phone/tablet/laptop/browser/card. Q/W/E/R select
front/hero/top/lean (case-insensitive unmodified letter keys). Shift+E invokes
the same PNG action at the current scale; afterwards the user activates the
existing Download PNG link. No automatic OS-save claim or second job.
Ignore repeat, composing text, Ctrl/Meta/Alt combinations, defaultPrevented events
and input/textarea/select/contenteditable targets (including composed event path).
Only prevent defaults for commands actually handled. Preserve native paste and
numeric/select keyboard interaction. Shortcuts respect recovery and export gates.
Space and Shift+V remain unhandled and unadvertised until T-P8a/T-P8b.
Show only implemented commands in an accessible help disclosure.

Retain the existing nonmodal bottom sheet and 320px desktop panel. Ensure controls
and notices remain reachable with touch, Tab and virtual keyboard. Restore focus
to a visible control after closing or crossing desktop/mobile breakpoint; do not
focus the hidden mobile opener on desktop. Keep existing numeric Escape-cancel
before sheet-close behavior. No new swipe/drag/zoom or modal focus trap.
All new product text is English. Real Safari proof remains a release obligation
under the owner's PR #19 deferral, not an emulator-based PASS.

#### 6. Implementation ticket and evidence after approval — F1/F12

The later T-P9.md must cite F1–F12 and the adopted P-entry, with exact write set:
new `src/state/` codec/navigation/share modules and unit tests; shortcut module
under `src/ui/`; narrow integration in settings, Stage snapshot/hydration,
main, panel TS/CSS and their unit tests; additive `guards/state-share.test.ts`
and `guards/shortcuts.test.ts`, additive panel/no-network coverage; README and
T-P9 ticket. Add explicit named PG captures through the existing script only
if needed for new visible UI, preserving every current case and threshold.
No dependency/pin/workflow/spec/fixture edits in the implementation.

Required acceptance categories:
- Independent literal v1 fixtures for all device classes, aspects, named and
  custom/interrupted poses; every settings field, exact default hinge, padding,
  remembered colors, scale. Round-trip tests alone are insufficient.
- Fresh second tab restores scene/demo/prompt; in-tab navigation retains upload;
  immediate display is correct, including MSAA, without replaying a transition.
- Malformed base64/JSON, oversize, future version, extra/prototype keys, wrong
  vector shapes, non-finite/extreme geometry, invalid invariants and invalid
  hashes cause no partial mutation/resource allocation or arbitrary HTML.
- Sentinel image data/name/metadata and query tokens absent from encoded/copied
  state; no added off-origin requests, storage or backend.
- History deduplication, no feedback loop, navigation during recovery, pending
  update vs immediate copy, clipboard denial and disposal of pending callbacks.
- All nine non-export selectors plus Shift+E; editable/IME/modifier/repeat/native
  paste conflicts; one actual PNG download after restoration and keyboard export.
- Mobile sheet scroll/focus/breakpoint/virtual-viewport tests, visible copy failure
  and export messages. Record physical observations separately from emulation.
- New browser guards fail on seeded missing validation, wrong restore, shortcut
  leakage or privacy violations, then pass on correct code. Preserve 66 existing
  guards, 161 unit tests and all PG/PNG acceptance cases (counts may grow).
- Linux local npm run ci and build before publication; exact commit/tree cloud
  CI/PG evidence, new named UI images inspected, independent review. No new
  paid runner, macOS job, duplicate dispatch or baseline blessing.

Scope explicitly excludes motion/video, presets/geometry redesign, cloud saves,
accounts, external assets and a new UI framework. T-P8a follows T-P9 core;
T-P10's measured performance gate and outstanding Safari test remain required.

### P-15 — Prihvaćeni veći phone kadar (2026-09-15)

Autor: Codex, planski upis pre T-P9c implementacije. Vlasnik je prihvatio
konkretni phone/soft-studio prikaz iz T-P9c istraživanja, zatim odobrio
prenos u aplikaciju i doradu ostalih uređaja. Cites: §4.3, P-11(2–3),
P-12/P-13 i `docs/tickets/T-P9c-research.md` F4/F15.

Za referentnu udaljenost u P-11(3), klasa phone koristi FRAME_FILL=0.82;
tablet/laptop/browser/card zadržavaju 0.6. Ovo je jedina izmena ugovora
kamere: prihvaćeni ugao i FOV, konzervativne world granice, NDC margina
|x|,|y|≤0.9, near/far, numeričko odbijanje, orbit i outputPad ostaju.
Izbor se zasniva na device ID-u, nikada na dimenzijama upload slike.
Kamera se i dalje udaljava kada je potrebno da zaštiti ceo uređaj.
Postojeći v1 linkovi zadržavaju sve svoje zapisane spec/view vrednosti;
izvedena udaljenost se računa ovim pravilom i za njih. Ne uvodi se zoom
polje, nova verzija state-a, crop ili letterbox.

Odobrenje vizuelnog pravca nije CI/PG prolaz, baseline bless, nezavisan
review, merge ili release. Izmena je u zasebnom planskom commitu po P-5.

### P-16 — All-side device views and generic hardware (2026-09-21)

Planning amendment by Codex before T-P9g implementation; owner explicitly approved
“Uradi sve to” after requesting rear/underside views and hardware details.
Cites §2.1–2.3, §4.2–4.4, §4.8–4.9, P-8/P-11/P-14/P-15 and
T-P9g-research F1–F9. This commit contains only the specification.

1. Add an explicit **Free view** interaction tool. One-finger/mouse drag rotates
   the device continuously about camera-relative axes using a normalized
   quaternion, including full turns, back and underside. Camera up stays stable;
   its P-11 direction domain remains intact. Existing default constrained camera
   orbit and four named angles remain available. **Reset view** returns to the
   class's Three-quarter pose and exits Free view, preserving image, geometry,
   scene, framing, export size and other settings. Choosing a named angle/look or
   Reset look also exits Free view. Mode changes themselves do not alter the pose.
2. Input mode is transient UI state, initially off. The displayed free rotation
   is an ordinary custom pose in the existing v1 quaternion schema; copy/reload,
   PNG export and resize preserve it. No new URL field, camera zoom, timer,
   analytics, storage or network. PG never enables live pointer controls.
3. Extend generic phone/tablet slabs with opaque rear covers, unbranded camera
   lenses/flash, side buttons, charging sockets and speaker/microphone openings.
   Laptop keeps its generic key grid and touchpad; add webcam, side sockets,
   ventilation and underside feet. Browser/Card remain simple flat objects.
   Details are original procedural geometry, sized from DeviceSpec and class,
   not a manufacturer's design. They may read as recessed dark apertures with
   rims/contact inserts; no costly boolean modelling or external assets required.
4. All hardware participates in real mesh bounds, floor correction, contact
   shadow, safe NDC framing and resource lifecycle. Repeated details use shared
   or instanced geometry. No coplanar flicker or screenshot seen through the
   back. Spec edits rebuild details; materials and image changes retain ownership.
   Screenshot texture, UV, filtering, dimensions and PNG resolution contracts do
   not change. Existing named-camera fill and mobile export layout remain.
5. Acceptance includes continuous turns/reversal/underside, interruption of an
   in-flight named pose, floor/framing across device classes, v1 round-trip and
   real PNG export, finite-input rejection, disposal, additive browser guards
   with seeded failure and inspected high-resolution front/rear/underside images.
   Target added hardware budget: at most 30 draw calls and 40,000 submitted
   vertices per rig, with measured counts reported. Full §6 target-device gate
   remains; software-renderer measurements are not physical mobile performance.
   All old PG cases/thresholds and owner-owned baselines remain. Geometry-related
   differences need explicit disclosure and owner blessing, not a builder bless.

### P-17 — Symmetric Browser Hero perspective (2026-09-26)

Owner direction: Thohared identified the Browser right edge appearing taller
than the left in the T-P9h candidate and requested “E to. Ispravi”.
Author: Codex; planning amendment based on T-P9i research F1–F6.
This narrow exception to P-11(2) centers only the `browser` class's named
`hero` camera direction on (0,0.16,1), normalized. Its device rotation remains
(0,0,0). Equal-height left/right screen edges must project to equal heights;
top and bottom edge endpoints must each share an image-space Y coordinate.
The modest elevated perspective remains; this is not an orthographic view.

Other devices and named poses, explicit custom views, the Browser dimensions,
image mapping, 24–28° wide-device lens policy, framing/floor/orbit limits,
output padding and PNG sizes remain governed by their existing contracts.
Named Browser Hero links use the corrected preset; stored custom directions
are preserved. P-16 is reserved by the separate, still-open T-P9g PR #31.
This owner's correction request authorizes implementation of the exception,
not approval of yet-unseen images, CI success, a baseline bless or merge.

### P-18 — Stable Free view framing (2026-09-27)

Owner requested “Popravi” after observing distance pumping during Free view.
Planning amendment for T-P9j, based on research F1–F6; standalone P-5 commit.

For poses created by a nonzero Free view drag, replace the pose-dependent P-11
framing box with a rotation-invariant cube enclosing the local mesh bounding
sphere. Center that cube on the sphere center transformed by the current pose
and exact floor correction. Reuse the existing FOV, fill, padding, safe NDC and
near/far rules on this enclosure. For unchanged geometry/aspect/padding/direction,
full rotation must preserve camera distance to this center and camera orientation.
The first drag may widen the named-pose framing once to reserve rotation space.
Floor contact remains exact; named poses and ordinary preexisting custom views
retain their framing. A named pose exits the stable framing policy.

Exception to P-16(2): custom v1 views may include the optional literal field
`framing: "rotation"`, written only for this policy; absence keeps legacy behavior.
Reject other values and unknown keys. This is derived framing policy, not a zoom
control or persisted Free view input mode. Preserve it through ordinary orbit,
resize, settings edits, custom copy/reload and PNG export. Old v1 links remain valid.
No fixture edits, tolerance relaxation or baseline blessing. Independent review,
CI and owner visual approval remain separate gates.

### P-19: Approved PNG competition release contract (2026-09-30)

Planning amendment by Codex (backend identifier not exposed), based on
`docs/tickets/T-P10a-research.md` F4–F6 and the six-part proposal in
`docs/tickets/T-P10-decisions-proposal.md` at
`6ad29737f947c4e691f68c8b5b416976f3eb9c07`.
The owner approved that linked proposal with “Odobravam” on 2026-09-30
at 01:25 Europe/Belgrade, after being asked to approve the PNG scope,
Plinth name and replacement performance workload. This is a standalone
specification-only planning commit under P-5, not implementation work.
The amendment becomes active on main after independent review and owner merge.

For this competition release, the confirmed product name is **Plinth**.
The following approved contract supersedes the incompatible clip promise in
section 1, mandatory T-P8a/float requirements in P-10(2,5), and corresponding
section 8 dependencies. Section 4.7 motion/video remains future scope rather
than a shipped feature or a prerequisite for this PNG release. Section 6's
workload is changed only as described below; its evidence and budgets remain.
All section 2 hard rules and section 7 ownership/review requirements remain.

1. Confirm the existing product name **Plinth** for this release (§10).
2. Ship the current screenshot-to-PNG workflow. Defer T-P8a motion preview and
   T-P8b video export beyond this competition release, including Space/Shift+V.
   Preserve manual Free view and existing pose transitions. Replace the §1
   release promise with screenshot-to-studio-lit-3D-image plus PNG export.
3. Replace only the missing float step of §6 with a named, repeated interaction
   workload using shipped features. The approved 60-second measured segment after
   explicit shader warm-up: 0–10s cycle all five devices at 2-second intervals;
   10–18s cycle four scene presets at 2-second intervals; 18–24s select Front,
   Top and Lean at 2-second intervals; 24–60s enable Free view and alternate
   horizontal and vertical drags every 3 seconds, on laptop, with the default
   demo. Specify exact coordinates, viewport, DPR and timestamps in the later
   measurement ticket before collecting results; freeze that trace for all runs.
4. Retain five runs, ≥1,500 measured frame samples per run, p50/p99, hitches
   above 50ms, CoV, sample counts and hardware/browser/viewport/DPR disclosure.
   Keep §6 desktop 8.3/16.7ms and phone 16.7/33.3ms budgets, zero hitches,
   and LOW-TRUST for CoV >20% or n<3. Report insufficient-frame runs explicitly;
   do not fill samples, remove slow frames or substitute software GPU results
   for physical hardware evidence. Document the frame-time measurement method
   separately from displayed refresh cadence before making a budget verdict.
5. Preserve PNG/PG acceptance and real browser/mobile checks. Linux automated
   correctness is not physical-device performance or Safari verification.
   Unperformed checks stay pending. A measured failure requires remediation or
   an explicit owner release decision; changing the workload is not a waiver.
6. T-P10 media may use a static product image and a recorded real interaction
   walkthrough. A demonstration recording is not an in-app animation/export
   feature. Never manufacture a recording or present a storyboard as a capture.

Approval and this amendment are not an implementation, measurement PASS,
independent review, merge or competition submission. The later measurement
ticket must freeze the concrete trace and measurement method before runs;
missing evidence remains open. All other specification provisions are preserved.

### P-20 — Narrow production Web Analytics exception (2026-10-25)

Owner approved retaining Vercel Web Analytics with a narrow spec/implementation/
test exception after the three network-guard failures were explained ("moze").
Planning amendment based on T-P10g research F1–F10; this commit changes only
the specification under P-5.

1. Exception to §2.2 and P-2: permit Vercel Web Analytics for basic visits to
   the root page of `https://plinth-phi.vercel.app`, only in a production build.
   Local development, localhost, preview/alternate origins, non-root paths and
   URLs carrying any query parameters (including PG/QA/performance flags) do
   not initialize Analytics. Shared scene hashes may open the production editor.
2. Pageviews may contain only the canonical root URL, never query/fragment,
   scene settings, image data, filenames or custom event properties. Reject
   custom events. No explicit interaction/export/image tracking is authorized.
   Provider-generated browser/device, coarse location and origin-level referrer
   statistics remain part of the visit service. This is not a claim that no
   visitor metadata is processed. Suppress initialization for incoming referrers
   carrying credentials, a non-root path, query or fragment.
3. Load the production script from the page's `/_vercel/insights/script.js`
   path, with explicit production mode. Use the provider's same-origin intake.
   Set no-referrer for outgoing HTTP requests, so query-bearing page URLs
   cannot become Referer headers. A failed or blocked analytics script must
   not stop input, editing, sharing or PNG export.
4. §2.3 remains: user uploads never leave the tab; there is no application
   backend, account, remote image service, persistent user identifier added by
   Plinth, session replay or additional telemetry provider. Dependency 2.0.1
   is pinned and its MIT licence recorded (§2.4). No broader network exception.
5. Preserve every existing guard and fixture. Add production-origin browser
   coverage using the real bundled SDK and a local collector double, plus
   independent unit fixtures and seeded violations of the privacy/gating rules.
   Tests must cover a real image input, copied scene link and downloaded PNG.
   Report SDK-contract tests separately from live collector/dashboard evidence.
   Linux CI, existing PG/PNG gates and a fresh-context review remain required.

This authorization is not a baseline bless, test PASS, review, merge or release.
All unrelated specification requirements remain unchanged.

### P-21: Čitljive adrese scena (2026-10-28)

Vlasnik je uz snimak dugog `#s=` URL-a zatražio „sredi ovo da bude
citljivije na celom sajtu”. Planski upis: Codex (GPT-6), T-P10m research
F1–F6. Ovaj zaseban P-5 commit određuje traženu promenu pre implementacije;
ne predstavlja merge, potvrdu slika ili test PASS.

1. Umesto novog base64 izlaza iz §4.8/P-14(1,4), adresa i Copy link koriste
   `#v2/<device>` i opcioni `?key=value&...` unutar fragmenta. Device je jedan
   od pet postojećih ID-jeva. Parametri imaju čitljiva imena i sadrže samo
   odstupanja od zamrznute v2 osnove. To nije HTTP query ili nova ruta.
   Primer: `#v2/phone?scene=warm-sunset&pose=front&aspect=16:9`.
2. Osnova v2 čuva geometriju po uređaju iz `src/devices/presets.ts` na
   `55812329bc4838f57f6bd7a1f5b7308756d6604b`, uključujući tačan hinge
   `Math.PI/2`, odnosno `1.85` za laptop. Kopija tih brojeva pripada formatu,
   ne budućim UI presetima. Ostalo: hero, soft-studio, agx, MSAA false,
   4:5, outputPad 0, background preset/solid #ffffff/top #f2f4f8/bottom
   #c8d3e3, fit contain, image pad 0/#ffffff, PNG scale 1. Odsustvo polja
   znači upravo ove vrednosti, nezavisno od ekrana, demo slike i UI default-a.
3. Zapisuje se svako odstupanje svih postojećih deljivih polja, uključujući
   neaktivne boje/hinge i custom quaternion/direction/framing. Decimalni
   brojevi zadržavaju round-trip preciznost bez zaokruživanja. Parametri:
   scene, pose, tone, msaa, aspect, outputPad, background, solid, top, bottom,
   fit, pad, padColor, scale; geometrija w, h, depth, cornerRadius, bezel,
   screenInset, frameMetalness, frameRoughness, glassClearcoat, standType,
   hingeAngle. Custom poza koristi pose=custom, rotation i direction
   kao zarezom razdvojene brojeve, i opcioni framing=rotation.
4. P-14/P-18 validacija i preciznost ostaju. Odbiti nepoznate/duple ključeve,
   prazan ili pogrešan tip vrednosti, pogrešan broj komponenti, custom polja
   uz named pose, nepoznatu verziju i više od 8192 znaka fragmenta bez `#`
   pre parsiranja. Ne normalizovati neispravne brojeve/vektore u ispravne.
   Validirani interni DTO ostaje v1; v2 je novi transport, ne širi domen.
5. Svaki raniji v1 `#s=` link ostaje čitljiv. Posle uspešnog učitavanja
   prepisati ga u čitljiv v2 oblik koristeći replaceState. Neispravan ili
   nepodržan link ostaje u adresi uz postojeću poruku; bez delimičnog restore-a.
   Empty-start može ostati bez fragmenta. Reload, Back/Forward, upload u tabu,
   recovery, PG izuzetak, 250 ms coalescing i clipboard fallback ostaju.
6. Nema skraćivača, servera, storage-a, slike ili query tokena u linku, nove
   zavisnosti, analitike ili HTTP rute. Canonical/analytics ostaju bez fragmenta.
   Prilagoditi samo transportne base64 pretpostavke postojećih guardova uz
   iste scene/image/pose/privacy asercije i sve postojeće literalne v1 ulaze.
   Dodati nezavisne literalne v2 fixture-e, proveru svih polja/uređaja,
   stvarnog reload/copy/navigacije i seeded odbijanja loše validacije i
   vraćenog base64 izlaza. Svi postojeći slučajevi i pragovi ostaju.
   Linux CI, PG/PNG dokaz i nezavisan fresh-context review su obavezni.

### P-22: Trenutna adresa izabranog pogleda (2026-10-30)

Vlasnik traži da se novi URL pojavi odmah kada izabere drugi pogled, npr.
Dark studio, bez zadržavanja stare adrese tokom prelaza. Planski upis:
Codex (GPT-6), T-P10n research F1–F6; zaseban P-5 commit pre implementacije.

1. Uski izuzetak od P-14(4)/P-21(5): posle uspešno prihvaćenog izbora
   ready-made look-a, uređaja, scene, imenovanog ugla ili Reset look/view,
   automatski upisati novi fragment u istom UI događaju, preko replaceState.
   Ne čekati idle timer ili završetak animacije. Ne upisivati neuspešne izbore.
2. Automatska adresa tokom imenovanog prelaza predstavlja izabranu ciljnu pozu
   i sva trenutno prihvaćena podešavanja. Koristi isti v2 encoder. Ne prikazuje
   privremeni custom quaternion između starog i konačnog linka, niti menjanje
   URL-a po frejmu. Sam vizuelni prelaz ostaje neizmenjen. Ako je pogled custom,
   zapisuje se njegova puna prikazana rotacija/direction/framing kao do sada.
3. Ovo je izuzetak od P-14(2) samo za automatsku adresu. Eksplicitni Copy link
   i dalje odmah snima stvarno prikazanu pozu, uključujući prekinuti prelaz;
   ne završava animaciju i ne preusmerava PNG na ciljnu pozu. Reload automatske
   adrese odmah obnavlja izabrani pogled. Kopirani link obnavlja kopirani kadar.
4. Drag i ostale učestale promene podešavanja zadržavaju 250 ms coalescing.
   Trenutni izbor poništava zastareli odloženi upis. Završetak animacije ne
   poništava tekući clipboard zahtev. Očuvati validaciju, v1 kompatibilnost,
   hash/history navigaciju, query sanitizaciju, recovery, PG izuzetak, disposal
   i prikaz History/clipboard grešaka. Bez servera, storage-a ili slike u URL-u.
5. Dokaz mora zabeležiti URL u istom stvarnom click/change događaju, pre rAF-a
   ili tajmera, za desktop/mobile. Proveriti named cilj tokom aktivnog prelaza,
   stabilnost adrese i reload, te seed-ove odlaganja i pogrešne custom poze.
   Sačuvati sve postojeće guardove/pragove. Linux CI, PG/PNG i nezavisan review
   ostaju obavezni. Ovo ne odobrava merge, fixture bless ili release PASS.

### P-23: In-memory Undo/Redo for studio settings (proposal, 2026-10-31)

Owner requested the second suggested improvement, Undo/Redo. Codex (GPT-6)
planning amendment based on T-P10s research F1–F6. Effective after owner
approval and merge; this standalone specification commit is not implementation.

1. Add visible Undo and Redo buttons, minimum44px targets, in desktop and
mobile Settings. Disable unavailable actions. Keep at most50 completed user
edits in tab memory; no storage, backend, image copies or new URL format.
New successful edits after Undo clear the redo stack; rejected/no-op edits
do not create entries. Reset look and Reset view are undoable.
2. History includes existing validated scene/device/material/image-fit/output
settings and full custom pose/framing. A selector/button action is one entry;
one pointer drag or continuous slider gesture is one entry, not one per event
or frame. Numeric/text edits commit on change/blur; invalid intermediate input
does not create history. Keyboard slider repeats form one gesture until keyup.
Theme, help, Settings visibility, Free view input mode, upload bytes, clipboard,
export progress, resize, animation frames and recovery events are excluded.
3. Capture the actual view before an edit, including an interrupted transition.
After a named selection, the entry's result is its selected named target.
Undo/Redo restores a validated snapshot immediately without replaying animation;
custom snapshots retain quaternion/direction/framing. End active gestures
before traversal, exit Free view input mode, preserve the currently loaded image.
Do not advance the history cursor if restore fails; use existing recovery/error
handling and never claim successful partial application.
4. Initially history is empty after startup/shared-link restoration. Successful
external hash/history navigation establishes a fresh baseline; invalid navigation
does not clear history. Each successfully accepted upload establishes a new
baseline after existing Fill screen behavior; failed uploads leave history intact.
Disable traversal while uploading, exporting or graphics recovery is unavailable.
Reload starts fresh history from the restored scene; images remain excluded.
5. Narrow exception to P-14(5): outside editable controls, Ctrl/Meta+Z invokes
Undo, Ctrl/Meta+Shift+Z invokes Redo, and Ctrl+Y also invokes Redo.
Preserve native text/form undo, IME, Alt, defaultPrevented and repeat behavior;
prevent defaults only when an available action is handled. Advertise only shipped
shortcuts. Buttons provide equivalent touch and keyboard operation.
6. Narrow addition to P-22: successful Undo/Redo updates the existing readable
scene URL in the same action and cancels stale queued writes. Preserve Copy link,
browser navigation, v1/v2 compatibility, validation, image privacy and PNG fidelity.
7. Implementation requires its own ticket/research, independent literal history
expectations, grouped-drag/slider and branching tests, upload/nav/error boundaries,
editable-field shortcut tests, actual mobile/desktop Undo→Redo→PNG journeys and
seeded failures. Preserve all existing guards/thresholds and owner-only baselines.
CI/PG/PNG and independent fresh-context review remain required. No performance,
Safari or release PASS is implied.

### P-24: Screenshot zoom and crop position (proposal, 2026-10-31)

Owner requested the third suggested improvement: positioning the screenshot
inside its device screen. Planning amendment by Codex, T-P10t research F1–F6.
Effective after owner approval and merge. This specification-only commit is
not implementation, visual approval or a test PASS.

1. In Screen image, add Zoom (100–300%, step 1%), Horizontal position and
   Vertical position (-100–100%, step 1%), plus Reset crop. Use labeled
   keyboard/touch controls with minimum 44px targets and visible values on
   desktop/mobile. These controls operate only in Fill screen (cover); Fit
   image (contain) keeps showing the entire centered picture and disables
   crop controls with an explanation. Switching fit retains crop settings.
   Canvas gestures retain their camera/device behavior; no new drag mode.
2. Crop state is `{zoom, x, y}`: finite zoom in [1,3], x/y in [-1,1],
   default `{zoom:1,x:0,y:0}`. First calculate the existing padded inner
   screen rectangle. For cover, multiply its existing uniform cover scale
   by zoom. For the resulting picture dimensions W/H and inner dimensions
   Iw/Ih, its center offset in screen coordinates (+X right, +Y up) is
   `(-x*(W-Iw)/2, y*(H-Ih)/2)`. Thus x=-1/1 reveals the source's left/right
   edge; y=-1/1 reveals its top/bottom edge. Zero centers it. With no overflow
   on an axis its position has no visible effect; keep the stored value.
   Clip to the existing inner rectangle and rounded screen mask. Do not
   expose empty bands inside the inner rectangle, stretch the image, alter
   padding or resample/replace uploaded pixels. Contain ignores crop values.
3. Device, geometry, look, scene, pose, output aspect, resize and export
   preserve crop settings. Reset crop changes only these three values to
   defaults. Reset look also resets crop; Reset view preserves it. Every
   successfully accepted new upload starts with centered 100% Fill screen
   and establishes the P-23 history baseline. Failed, rejected or superseded
   uploads preserve the prior crop/image/history; recovery retains recoverable
   CPU state. Initial shared-link loading applies the saved crop to the demo;
   it is not a new user upload. In-tab navigation preserves the user image.
4. Narrow exception to P-14(1)/P-21(3–4): permit an optional `crop` object
   in the internal/legacy v1 DTO with exactly zoom/x/y. Absence means defaults;
   presence requires all three finite in-range numbers. Reject null, partial,
   unknown/prototype keys and invalid values before application. Existing v1
   links remain valid. Readable v2 adds only `imageZoom`, `imageX`, `imageY`;
   defaults are 1/0/0 and are omitted on output. Preserve precise non-default
   values, including inactive contain values. All other fixed v2 defaults,
   duplicate/unknown-key rejection and length limits stay unchanged. Links
   contain settings only, never image bytes, filenames or image dimensions.
5. Crop participates in P-23 Undo/Redo as ordinary settings, with one entry
   per continuous slider gesture or Reset crop action. No-op/invalid edits
   create no entry. Successful history restore updates the readable URL
   immediately; crop input otherwise uses existing 250ms coalescing. Copy link
   snapshots current values immediately. Preview, recovery and PNG use the
   same image mapping without changing camera framing, color/alpha, texture
   quality or PNG dimensions. No dependency, persistence or network additions.
6. Implementation follows in its own research-backed ticket. Acceptance must
   include independent literal fit/UV expectations for portrait/landscape,
   equal-aspect, zoom endpoints, padding and source corners; all five devices;
   contain preservation; reset/device/look/upload/navigation boundaries;
   old v1/v2 fixtures and malformed crop links; grouped Undo/Redo; actual
   desktop/mobile upload→crop→Copy/reload→PNG journeys with an asymmetric
   image. Seed reversed axes, ignored zoom and dropped serialization and
   require failure. Preserve all existing guards, PG/PNG cases and thresholds,
   and owner-only baselines. Local CI/build, cloud CI/PG/PNG and an independent
   fresh-context review remain required; no physical performance/Safari claim.

### P-25: Free view controls without dragging (proposal, 2026-10-31)

Owner requested the fourth suggested improvement, non-drag Free view controls
and keyboard access. Codex planning amendment; T-P10u research F1–F6.
Effective after owner approval and merge. This standalone P-5 commit defines
behavior only; implementation follows in a separate ticket.

1. Beside Free view/Reset view, provide a labeled group of four native buttons:
   Turn left, Turn right, Turn up, Turn down. Each has a minimum 44px target
   and visible focus on desktop/mobile. Keep them visible but disabled when
   Free view is off; explain that Free view enables them. Enabling the mode
   itself still changes no pose. Existing canvas dragging remains available.
2. One activation immediately rotates the device by 5 degrees around the
   same camera-relative axis as the corresponding screen-space drag:
   left/right use horizontal -/+5 degrees, up/down use vertical -/+5 degrees.
   Reuse the normalized quaternion composition and exact floor correction of
   P-16, plus P-18 rotation-invariant framing. Start from the actual displayed
   view, interrupting an active named transition. Do not alter camera direction,
   image mapping, geometry, output padding or PNG dimensions. The first step
   may reserve rotation space once as P-18 permits; subsequent steps must not
   pump camera distance for unchanged geometry/aspect/padding/direction.
3. Tab reaches each native button; Enter/Space uses its native click action.
   While focus is on any enabled rotation button, unmodified arrow keys invoke
   the corresponding direction. This is local to the group, never a global
   arrow shortcut. Ignore repeated arrow, composing/defaultPrevented events and
   Ctrl/Meta/Alt/Shift arrow combinations; preserve arrows in editable fields
   and page scrolling outside the group. For focused enabled rotation buttons,
   suppress repeated Enter/Space keydown defaults so holding a key cannot cause
   repeated native activation. The initial Enter/Space uses native activation
   exactly once; do not invoke rotation separately from its native click.
   Prevent default only for a handled arrow or this native-repeat suppression.
   Do not synthesize a second click or add press-and-hold timers. Pointer/touch
   activation and each non-repeating key activation are one discrete step.
4. Each successful step is one P-23 Undo/Redo entry; finish active pointer/panel
   gestures before it and capture the actual view. Rejected or no-op actions
   create no entry. Undo/Redo and named/reset actions retain their existing
   mode-exit behavior. Disable new actions during upload, PNG export or
   unavailable recovery, and in PG mode; recheck these gates in handlers.
   End pending interaction on blur/disposal without a delayed rotation.
5. Store the resulting pose in the existing custom quaternion/direction/framing
   fields. No input-mode field, new wire schema or persistence. Rotation uses
   existing 250ms URL coalescing; explicit Copy snapshots immediately, and
   history traversal retains its immediate update. Copy/reload, recovery and
   PNG must agree with the displayed view. Preserve P-24 crop when implemented.
   Advertise these keys only alongside the shipped controls. No dependencies,
   network, analytics, zoom/pan, motion export or new rendering policy.
6. Implementation requires independent literal axis/quaternion expectations,
   inverse steps, all five devices, stable framing after the initial step,
   transition interruption, editable/focus/modifier/repeat/IME/defaultPrevented
   boundaries, disabled busy/PG states, single native activation, history and
   listener disposal. Exercise real desktop/mobile button and keyboard journeys
   through Copy/reload and downloaded PNG. Seed reversed axes, double activation,
   shortcut leakage and missing history; the relevant guards must fail.
   Preserve all existing cases, thresholds and owner-only fixtures. Linux CI,
   build, cloud CI/PG/PNG, inspected images and independent fresh-context review
   remain required. Planning is not runtime, Safari or performance PASS.

### P-26: Turn buttons select constrained view endpoints (2026-11-04)

Owner correction to P-25, confirmed after reviewing the shipped controls:
one activation selects the farthest allowed ordinary viewing angle in that
direction, without requiring Free view. Research: T-P10w F1–F5, Codex.
This standalone planning amendment becomes effective on merge; runtime work
and independent acceptance follow separately.

1. Replace P-25's 5° device-rotation actions and Free-view prerequisite.
   Turn left selects camera azimuth -75°, Turn right +75°, Turn up elevation
   85°, Turn down 5°, matching the existing ordinary orbit limits. Change only
   the selected orbit coordinate; preserve the other coordinate and the actual
   displayed device quaternion. Interrupt an active transition at its displayed
   state and apply the endpoint immediately. Do not accumulate 5° steps.
2. Buttons work with Free view off. A handled endpoint selection exits Free view;
   ordinary dragging subsequently remains ordinary orbit. Free view itself
   remains available as the separate existing unrestricted rotation tool.
   Use ordinary orbit framing, preserving an existing framing policy where
   applicable; do not introduce rotation-space reservation just for this action.
   No new zoom, pan, image crop, quaternion rotation or geometry change. Aspect,
   padding and existing fit-to-frame behavior remain in force; no promise of
   identical projected size across different viewing angles is introduced.
3. Preserve P-25's four native buttons, 44px targets, focus visibility and local
   arrow-key mapping. Enter/Space activates natively once; repeat, modifier,
   IME/defaultPrevented and editable-field boundaries remain unchanged.
   Replace the helper text so it describes endpoint selection, not a Free-view
   prerequisite. Disable actions while upload/export/recovery/PG prevents edits;
   validate these gates again in the handler. Reset view remains unchanged.
4. Each changed endpoint is one P-23 Undo/Redo edit, including an interrupted
   transition's actual prior view. Finish pending gestures first. Repeated
   selection of the same endpoint creates no history entry. Free-view mode is
   still excluded from history. Preserve current image and settings, existing
   custom pose/framing serialization, URL coalescing, Copy/reload, recovery and
   PNG agreement. No new schema, dependencies, persistence or network activity.
5. Implementation must verify literal -75/+75/5/85 degree endpoints on all five
   devices, unchanged other axis/device quaternion, transition interruption,
   endpoint idempotence, mode exit, busy/PG and keyboard boundaries, Undo/Redo,
   actual desktop/mobile actions and Copy/reload/downloaded PNG agreement.
   Seed wrong endpoint/sign, retained Free-view gate and unintended device
   rotation; corresponding tests must fail. Only assertions specifically
   superseded by this amendment may be replaced with the new contract; preserve
   equivalent coverage and all unrelated tests/thresholds/owner-only fixtures.
   Linux CI/build, cloud CI/PG/PNG and independent review remain required.

### P-27: Aligned upper view and Front view

Owner correction to P-26. Turn up centers azimuth at zero and levels the device
to its neutral rotation. Use 65° elevation for laptop to show both screen and
keyboard, and 85° for the upright slab devices. This is a centered custom view.
Replace Turn down with Front view, selecting the existing named front pose.
ArrowUp and ArrowDown invoke the respective actions within the focused group.
Apply immediately from any displayed pose. Preserve history, input gates,
uploads, share/reload and PNG agreement. Horizontal buttons retain P-26.
Research: T-P10x F1–F4. Verify all five devices and a prior custom rotation.

### P-28: Lokalna screenshot ekstenzija (predlog, 2026-11-06)

Vlasnik je zatražio početak Plinth ekstenzije posle istraživanja tržišta.
Planski upis Codex (GPT-6); T-P10y research F1–F8. Ova dopuna je poseban
P-5 commit. Postaje važeća posle vlasnikovog odobrenja i merge-a.
Runtime implementacija, stvarna provera paketa i Store objava slede odvojeno.

1. Dodati Manifest V3 ekstenziju za desktop Chrome. Eksplicitni klik na
   ikonicu snima vidljivi deo aktivne HTTP(S) stranice i otvara novu karticu
   sa lokalno upakovanim Plinth editorom i tom slikom. Koristiti isti izvor
   editora/renderer-a i postojeće uređaje, scene i PNG 1×/2×/3×. Nema naloga,
   backend-a, plaćenog API-ja, video snimanja, full-page/region capture-a,
   responsive emulacije, automatskog praćenja stranica ili nove galerije.
   Ponavljanje nakon završenog prenosa otvara novi editor; postojeća obrada
   se ne prepisuje. Dok je jedan prenos pending, novi klik jasno prikazuje busy.

2. Dozvole su samo activeTab, storage i alarms. Nema host_permissions,
   optional_host_permissions, tabs, scripting, debugger, cookies, history,
   downloads, clipboardRead, unlimitedStorage, content scripts ili
   externally_connectable. Browser/Store/internal, file, data i extension
   stranice i incognito su van početnog podržanog ulaza; odbiti ih jasno.
   Identitet izvornog taba/prozora i navigaciju proveriti pre, tokom i nakon
   capture-a, pre stvaranja editora. Odbaciti rezultat pri promeni cilja;
   ne snimati drugi tab kao zamenu. Izvorni DOM se ne čita niti menja.

3. Uski izuzetak od §2.3: jedan pending screenshot sme privremeno biti u
   memorijskom chrome.storage.session prostoru, samo trusted kontekstima
   iste ekstenzije. Nema persistent local/sync/IndexedDB skladištenja slike.
   Ukupan UTF-8 JSON zapis je najviše 8 MiB, sa PNG podacima i minimalnim
   request ID/editor tab ID/expiry/status metapodacima. Izvorni URL/title,
   istorija, lozinke ili izvučeni tekst se ne čuvaju. PNG sadržaj može
   prikazivati osetljiv tekst koji korisnik već vidi, što pomoć objašnjava.
   Prevelik capture ili storage greška daju jasan neuspeh, bez tihog
   smanjivanja slike radi kvote ili dodatnih dozvola. Minimalni podržani
   Chrome je 120; proveriti sve korišćene API-je i stvarnu kvotu.

4. Pending capture se vezuje za jednokratni request i tačan novootvoreni
   editor tab. Worker prihvata zahtev samo od top-frame upakovane editor
   stranice te ekstenzije sa odgovarajućim sender.id/tab.id/URL-om i request
   identitetom. Nema proizvoljne destinacije, web postMessage mosta ili javnog
   resursa sa slikom. TTL za claim/import je 120 s; proveriti rok i vlasništvo
   pri svakoj poruci. ACK se šalje samo za uspešno prihvaćen konkretan upload.
   ACK/error/close brišu pending zapis. Alarm pokreće expiry čišćenje;
   worker startup i svaka operacija takođe čiste istekle zapise. Alarm može
   kasniti pri sleep-u, pa fizičko brisanje tačno u 120. sekundi nije obećano.
   Browser restart/extension reload brišu session po Chrome ugovoru.
   Prekinuti, istekli, superseded ili ponovljeni zahtevi ne daju lažni uspeh,
   replay ili automatsko novo snimanje; prikazati uputstvo za ponovni klik.

5. Editor prvo završava postojeći startup, pa kroz zajednički upload put
   dekodira capture kao novi PNG. P-9 validacija/cap i napomena o downscale-u
   ostaju. Uspešan unos bira Fill screen i prazni history kao ostali upload-i.
   Noviji ručni unos ima prednost nad zakasnelim capture-om. Result mora
   razlikovati accepted/superseded/error za konkretni request; samo resolved
   Promise<void> nije ACK. Greška čuva postojeću sliku/settings gde postoje,
   uz postojeći recovery tok; nikad ne predstavlja demo kao uspešan capture.
   Očuvati sve default-e, boju, alpha, izvoz, poze, Undo/Redo i P-24 kada je
   implementiran. Reload posle potrošenog transfera ne vraća screenshot.

6. §2.2/P-20: extension build nema analytics, telemetry, CDN, remote kod,
   mrežni upload ili remote image loader. Svi assets/kod su u paketu iz istog
   repo izvora. CSP dozvoljava samo upakovane skriptove; nema unsafe-eval,
   inline JS ili sandbox za zaobilaženje. Dozvoliti samo neophodne lokalne
   blob/data slike. Sačuvati P-20 ponašanje običnog web build-a. Privacy copy
   objašnjava privremeni lokalni capture prenos i da slike ne idu na server.

7. Uski izuzetak od P-14(4): Copy link u upakovanom editoru pravi javni
   https://plinth-phi.vercel.app/ link sa postojećim validiranim v2 settings
   fragmentom. Prenosi samo podešavanja, nikada sliku, request ID ili interni
   extension URL. Automatski lokalni URL zadržava postojeće scene stanje;
   transfer metapodaci ne ulaze u scene codec. Web/preview Copy link ostaje
   na trenutnom origin/path-u. Otvaranje kopiranog javnog linka je obična
   web poseta po P-20; korisnik tamo sam dodaje sliku.

8. Implementacija mora imati zaseban research-backed ticket, additive
   guardove, unit i stvarni loaded-extension test: klik na poznati HTTP
   fixture -> screenshot -> editor -> downloaded PNG, sa nezavisnom
   proverom asimetričnih piksela. Proveriti source tab/window race, navigation,
   dupli klik, worker restart, timeout/late alarm, quota/storage/API greške,
   wrong sender/tab/frame, replay, korisnikov noviji upload, startup/GPU
   failure, cleanup i odsustvo slike/URL-a u mreži, logovima i share linku.
   Seed-ovati pogrešnog primaoca, lažni ACK i image-bearing URL.
   Proveriti packaged CSP/assets i offline editor posle instalacije.
   Web CI/build i postojeći PG/PNG slučajevi/pragovi ostaju; nezavisni review
   nad tačnim head-om i owner-only fixtures. Docs plan nije runtime PASS.

9. Kod ostaje u thohared/plinth, extension/ plus minimalni zajednički adapteri
   i posebna build/package skripta. Nema ručno održavanog drugog editora,
   promene zavisnosti bez licence ili novih Actions workflow-a u ovom planu.
   Najpre testabilan unpacked paket; Store tekst, ikone i stvarni screenshots
   zatim. Store nalog, taksa/uslovi, upload, listing i javna objava su zaseban
   vlasnikov korak. Ne tvrditi instalacije, visoku poziciju ili market volume
   bez dokaza. Ova dopuna ne odobrava merge implementacije ili javnu objavu.

### P-29: Portfolio invitation in PNG feedback (2026-12-16)

Owner requested an invitation to visit thohared.dev when exporting an image.
Planning amendment by Codex (GPT-6), T-P10z research F1–F5; standalone P-5 commit.

After a PNG is successfully prepared, show a secondary English
“Visit thohared.dev ↗” link in the existing export feedback. Keep it available
after the user activates Download PNG; hide it during a new export, after a
failure/invalidation or while graphics recovery is unavailable. The link opens
https://thohared.dev/ in a new tab only on explicit activation, with noopener
and noreferrer and an accessible new-tab description. Keep it touch/keyboard
accessible within the existing scrollable feedback on desktop/mobile.

This is a narrow §2.2 clarification for user-initiated external navigation:
no background request, prefetch, redirect, new analytics event or image data
transfer is added. P-20's existing visit analytics contract is unchanged.
PNG pixels, filenames, dimensions, download flow and scene state are unchanged;
no watermark or branding is added to the exported image. No dependency,
storage, backend or render change. Reuse existing CI/PNG/PG checks and verify
success/error visibility, ordinary download and link behavior on the preview.
Independent fresh-context review remains required; no fixture changes.

## §10 Open TODO(spec)
- Product-name question resolved by P-19: **Plinth**, effective when that amendment merges.
