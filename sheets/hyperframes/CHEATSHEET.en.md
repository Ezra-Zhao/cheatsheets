# 🎬 HyperFrames — Quick Guide (English)

> Commands verified against the [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) README (2026-10-12).
> What it is: you write HTML, you get a rendered video. An open-source framework that turns HTML, CSS, media and seekable animations into deterministic MP4 files — same input, same output, every time.

**Requirements:** Node.js 22+ and FFmpeg.

---

## 0. Install

Two routes: let an AI coding agent drive it (the intended one), or use the CLI yourself.

**Claude Code plugin:**

```bash
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```

Then call `/hyperframes:hyperframes` in the agent. The plugin also has guides for Copilot, VS Code, Cursor and Gemini CLI.

**Standalone skills (any agent, incl. OpenCode):**

```bash
npx skills add heygen-com/hyperframes                 # interactive picker; pick the Core Skills group
npx skills add heygen-com/hyperframes --all            # all 21 published skills, no picker
npx skills add heygen-com/hyperframes --skill figma    # just one skill (bare name, no slash)
npx hyperframes skills update                          # non-interactive: installs/updates exactly the core set
```

The core set is enough: the `/hyperframes` router pulls each creation workflow on demand.

---

## 1. First video with the CLI

```bash
npx hyperframes init my-video
cd my-video
npx hyperframes preview      # browser preview with live reload
npx hyperframes render       # render to MP4
```

No build step: the composition is a plain `index.html` that plays as-is. The CLI also covers `lint`, `check`, `snapshot`, `publish` and `doctor`.

---

## 2. The 21 skills, by use case

Counted in the upstream `skills/` folder: 21. Start every request with the router:

| Skill | Use when |
|---|---|
| `/hyperframes` | **Read first.** Any "make me a video / deck / animation" request. It confirms the brief and routes to the right workflow below. |

**Creation workflows** (installed on demand by the router):

| Skill | Use case |
|---|---|
| `/product-launch-video` | Product demos and launch videos from a website URL, a brief or a script; site tours and social clips (sweet spot 30–90 s, up to ~3 min) |
| `/faceless-explainer` | Explaining a topic from plain text; every visual is generated (typography, diagrams, data-viz) |
| `/pr-to-video` | A GitHub pull request turned into a changelog / feature-reveal video (reads the PR via the `gh` CLI) |
| `/talking-head-recut` | Podcast-to-video packaging: an existing talking-head or interview video gets lower-thirds, data callouts, kinetic titles, pull-quotes, PiP |
| `/embedded-captions` | Captions/subtitles burned into an existing talking-head video; the footage itself stays untouched |
| `/motion-graphics` | Short unnarrated pieces (under ~10 s): kinetic type, a stat or chart hit, logo sting, animated headline — the home of quick data/chart animations and vertical social clips. MP4 or transparent overlay |
| `/music-to-video` | A music track becomes a beat-synced video: lyric video, slideshow or kinetic promo |
| `/slideshow` | Pitch decks and presentations as a navigable deck (not a rendered video) |
| `/general-video` | Everything else: multi-scene pieces, brand reels, title cards, loops |
| `/remotion-to-hyperframes` | Porting an existing Remotion (React) composition to HyperFrames HTML |

**Domain skills** (atomic layers the workflows compose):

| Skill | Covers |
|---|---|
| `/hyperframes-core` | The composition contract: `data-*` timing attributes, `class="clip"`, tracks, sub-compositions, determinism rules |
| `/hyperframes-animation` | Motion rules, scene blueprints, transitions; adapters for GSAP, Lottie, Three.js, Anime.js, CSS, WAAPI |
| `/hyperframes-keyframes` | Seek-safe keyframes across runtimes, plus `hyperframes keyframes` diagnostics |
| `/hyperframes-creative` | Direction: `frame.md` / `design.md`, palettes, typography, narration, beat planning |
| `/hyperframes-cli` | The CLI loop, plus HeyGen cloud rendering (`cloud render`) and AWS Lambda (`lambda deploy / render / progress`) |
| `/hyperframes-audio` | Mixing audio already in the composition: voiceover carve, EQ/compressor/limiter chain, automation, submix buses |
| `/hyperframes-registry` | Finding and wiring catalog blocks/components with `hyperframes catalog` / `hyperframes add` |
| `/hyperframes-studio` | The Studio browser editor surface |
| `/media-use` | Media sourcing: BGM, SFX, images, voice, captions, background removal — resolved to local files |
| `/figma` | Importing Figma assets, tokens and storyboards into a composition |

---

## 3. Three starter workflows

**1. Product intro, agent route.** Install the skills, then prompt the router:

> Using `/hyperframes`, make a 10-second intro for my product: title fading in over a background video, soft music underneath.

**2. Release notes as video.** Point the PR workflow at a pull request:

> `/pr-to-video` — turn `owner/repo#123` into a 45-second changelog video with narration and captions.

**3. Podcast clip, no agent.** Scaffold by hand and dress up an interview recording:

```bash
npx hyperframes init podcast-clip
# drop your talking-head file in, add overlays with /talking-head-recut,
# or burn captions in with /embedded-captions
npx hyperframes preview
npx hyperframes render
```

---

## 4. The composition contract in 10 lines

A composition is one HTML element tree. Timing lives in `data-*` attributes; animated clips carry `class="clip"`; GSAP timelines register on `window.__timelines`.

```html
<div data-composition-id="intro" data-start="0" data-width="1920" data-height="1080">
  <video class="clip" data-start="0" data-duration="6" data-track-index="0" src="bg.mp4" muted playsinline></video>
  <h1 class="clip" data-start="1" data-duration="4" data-track-index="1">Launch day</h1>
</div>
```

The renderer seeks every frame in headless Chrome and encodes with FFmpeg — frame-accurate and reproducible, which is why it fits CI pipelines.

---

## 5. Catalog blocks

Ready-made transitions, overlays and charts:

```bash
npx hyperframes add flash-through-white   # shader transition
npx hyperframes add instagram-follow      # social overlay
npx hyperframes add data-chart            # animated chart
```

Browse: https://hyperframes.heygen.com/catalog

---

## 6. Links

- Repo: https://github.com/heygen-com/hyperframes
- Docs & quickstart: https://hyperframes.heygen.com
- Studio / playground: https://www.hyperframes.dev
- License: Apache 2.0 (upstream)

---

*Stuck? The upstream Discord and GitHub Issues are the support channels.*
