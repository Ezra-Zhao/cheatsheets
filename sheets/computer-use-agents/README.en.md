# Desktop Computer-Use Agents Cheatsheet: AI That Sees Your Screen and Does the Clicking — Read This Before You Install Anything

On December 14, 2026, OpenAI launched Skydive: ChatGPT can watch your Mac screen, listen to you talk, and click, type, and switch apps for you. Within two days, open-source alternatives started appearing one after another. The names are loud and the permissions are large — screen recording, accessibility, input monitoring. You are handing a model the whole machine.

This page puts the current desktop computer-use / voice-and-screen agents in one table: who is open source, which models they can use, what they cost, and what permissions they demand. It also includes quick-start commands and a permissions-and-safety checklist. Read the table before you pick one; read the checklist before you decide which machine it goes on.

Full cheatsheet (quick-start commands + safety checklist + picks): [CHEATSHEET.md](CHEATSHEET.md) · 中文： [README.md](README.md)

## Comparison

| Tool | GitHub ★ | Open source / license | Models | Platforms | Price | Getting started | Permissions | Notes |
|---|---|---|---|---|---|---|---|---|
| OpenAI Skydive | closed | Not open source; a mode inside ChatGPT | OpenAI's own (GPT-6.1 Terra) | macOS (Windows announced as coming) | ChatGPT Pro at $100/$200/$500 per month, or Business Premium seats; not on Free/Plus | Update the ChatGPT Mac app and click the Skydive icon at bottom left | Screen Recording + Accessibility; Microphone for voice | Launched 2026-12-14. Your screen goes to OpenAI's cloud; OpenAI says screen images and audio are not saved |
| Freefall | 17,079 | Open source, MIT | Any: OpenAI / Anthropic / Gemini / OpenRouter / local models | macOS first; Windows and Linux in preview | Free; you pay your own model API costs, local models cost nothing | Download the DMG, or a one-line install script; source build also available | Screen Recording + Accessibility + Input Monitoring + Microphone | Appeared in the early hours after Skydive launched. The app is unsigned, so the first open needs a manual allow in System Settings. The author says he studied Skydive with Skydive itself and built the first version in about 30 minutes — that claim has not been independently verified |
| OpenSky | 2,418 | Open source, MIT | ChatGPT or Gemini Live; Ollama + Whisper for fully offline use | macOS / Windows / Linux | Free; you pay your own model API costs, offline mode costs nothing | Download the installer for your OS (dmg / exe / AppImage) | Screen Recording + Accessibility; Microphone for voice | The Mac build is signed and notarized by Apple; the Windows build is signed. You can try two built-in local commands before entering any key |
| DeskDive | 884 | Open source, Apache-2.0 | DeepSeek / Gemini Live / Ollama / any model | Linux / Windows / macOS | Free; you pay your own model API costs | One-line script installs the binary, or build with cargo; ships a doctor self-check command | Screen capture plus simulated input, granted per OS; native Wayland mode can watch but cannot act yet | Written in Rust, a single binary of about 16 MB. Exposes a stdio MCP interface, so other agents can use it as their hands |
| UI-TARS Desktop | 39,604 | Open source, Apache-2.0 | UI-TARS and other vision models, via provider APIs | macOS / Windows / browser | Free; you pay your own model API costs | Install the desktop app, or the Agent TARS CLI via npm | Needs Accessibility and similar system grants on macOS | From ByteDance. Aimed at developers and automation, not voice companionship |
| Cua | 36,040 | Open source, MIT | Bring your own agent and model; the framework is model-agnostic | macOS / Windows / Linux (mostly inside sandboxes and VMs) | The framework is free; the official hosted cloud sandboxes are a commercial service, see their site for pricing | Install the SDK with pip, or spin up a macOS VM with Lume | Permissions stay inside the VM/sandbox; host grants are only needed for the host driver | Infrastructure for building computer use: drivers, sandboxes, benchmarks. Not a point-and-click app for beginners |
| Anthropic Computer Use reference implementation | 22,717 (whole repo) | Open source, MIT (sample code) | Claude (Anthropic API) | A virtual desktop inside a Docker container | Code is free; you pay Anthropic API usage | Clone the quickstarts repo and follow the computer-use-demo instructions to run it with Docker | Never touches your host desktop; permissions exist only inside the container | The official reference implementation — a good way for developers to learn how these agents work in an isolated environment |

> Star counts are a snapshot checked live through the GitHub API on 2026-12-16; they will change. Skydive has no star count (closed product). The Anthropic row's count is for the whole anthropics/claude-quickstarts repo; computer-use-demo is one directory inside it.

## One-line picks

- Already paying for ChatGPT Pro, Mac only, want zero fuss: **Skydive** — official, easy, and the price is money plus your screen leaving the machine.
- Want a free alternative on Mac with your choice of model: **Freefall** — but it is unsigned and asks for every permission; try it on a spare machine first.
- Use all three operating systems, or care about signing and offline use: **OpenSky** — signed builds, and a fully offline mode.
- Linux user who lives in the terminal and wants to give your own agent a pair of hands: **DeskDive**.
- Building automation or running tasks in bulk: **UI-TARS Desktop** or **Cua** — developer toolboxes.
- Just want to understand how these things work without risking a real machine: **the Anthropic reference implementation**, watched safely inside Docker.

## Read this before installing any of them

These tools ask for the highest tier of permissions any software can request: they can see your entire screen and operate your keyboard and mouse for you. Whatever crosses your screen — chats, documents, one-time codes, banking pages — the model may see it too. Minimum sensible precautions:

1. First try: install on a spare machine or a fresh OS account, not your main machine.
2. Prefer a local model first. If you use a cloud model, get three answers first: where do the frames go, are they stored, are they used for training.
3. While it runs, close or exclude your password manager, banking, and chat apps from capture.
4. For unsigned apps, check the download against the checksum published on the official site before opening it.

The full permissions breakdown and safety checklist are in [CHEATSHEET.md](CHEATSHEET.md).

## Sources

Star counts, licenses, and creation dates in the table were checked repo by repo through the GitHub API on 2026-12-16. Skydive's pricing, platforms, and permissions come from OpenAI's official announcement and help center, cross-checked against reporting by MacRumors and others. Install and permission descriptions for the open-source tools are paraphrased from each project's public documentation; no text was copied.
