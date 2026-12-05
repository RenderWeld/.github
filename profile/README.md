# RenderWeld

**Self-hosted video rendering your AI agent drives.**
Agents write the manifest. RenderWeld renders the video.

[Website](https://renderweld.com) · [Docs](https://renderweld.com/docs) · [Quick start](https://renderweld.com/docs/start/quick-start) · [Connect your agent](https://renderweld.com/agents) · [Gallery](https://renderweld.com/gallery) · [Pricing](https://renderweld.com/pricing) · [Changelog](https://renderweld.com/changelog)

Your AI agent plans each scene over MCP or REST. RenderWeld renders it on your own server at the size and frame rate you ask for, then checks the file before returning it. No AI model is included: you bring your own agent.

## Who it's for

Developers and teams who want their AI agents to turn a plan into finished video on their own server. It's free for hobby projects, study, research and noncommercial organisations, and a one-time Commercial licence covers anything that earns money.

## What it does

- **Every size from one manifest:** one render call can start a render per size and file type, with the layout adjusted for each frame. Even dimensions from 16 to 3840 px by default, including 4K in either orientation.
- **Frame rates:** 23.976 to 60 fps, including NTSC rates, checked in the finished file.
- **Files:** MP4 (H.264), ProRes MOV with alpha, WebM (VP9 or AV1), GIF, PNG sequence, or audio-only M4A and WAV.
- **Layouts and captions:** split screen, picture-in-picture, lower thirds and grids; captions burned in or as SRT, WebVTT or ASS.
- **Four engines, one timeline:** Motion Canvas, HTML and CSS, HyperFrames, and Remotion as an optional add-on with its own licence. Clips are joined with exact frame counts.
- **A checked video out:** every render is checked before it's returned to your agent.
- **Ready for the server room:** workspaces, a web dashboard, scoped API keys stored hashed, audit logs, signed webhooks, logs and metrics. Storage on local disk, S3-compatible, Google Cloud Storage or Azure Blob; SQLite, PostgreSQL, MySQL or MariaDB. A hardened non-root image for amd64 and arm64.
- **Your server, your files, your keys:** no telemetry, update checks or error reports. Data leaves only when you configure it: the licence check, and any voice, storage, webhook or other service you add.

## Get started

1. **Run the server** with Docker. The image is `docker.io/renderweld/renderweld`.
2. **Add your licence key.** A Personal key for noncommercial use is free.
3. **Connect your agent** with one line, then ask it for a reel:

```bash
claude mcp add --transport http renderweld http://127.0.0.1:4321/mcp \
  --header "Authorization: Bearer rf_..."
```

The full steps are in the [quick start](https://renderweld.com/docs/start/quick-start). Any MCP client or REST caller can connect; Claude Code is the agent we've tested.

## Licence

RenderWeld is source-available, not open source. Noncommercial use is free under the PolyForm Noncommercial License 1.0.0. Anything that earns money needs a one-time [RenderWeld Commercial licence](https://renderweld.com/pricing), with no subscription and no per-video fees. Read the [licence terms](https://renderweld.com/licence).

"RenderWeld" and its logo are trademarks of Jagodana LLC and aren't licensed for forks or other products. See [TRADEMARK.md](https://github.com/RenderWeld/.github/blob/main/TRADEMARK.md).

## Get help

- **Questions and FAQ:** [renderweld.com/help](https://renderweld.com/help)
- **Bugs and feature requests:** open an issue in the repository, following [CONTRIBUTING.md](https://github.com/RenderWeld/.github/blob/main/CONTRIBUTING.md).
- **Security problems:** report privately, never in public. See [SECURITY.md](https://github.com/RenderWeld/.github/blob/main/SECURITY.md).
- **Licences, orders and partnerships:** [renderweld.com/contact](https://renderweld.com/contact)

## Source code

The RenderWeld server, engines and Docker image are developed in [buildbase-app/reelforge-studio](https://github.com/buildbase-app/reelforge-studio).

---

RenderWeld is a product of Jagodana LLC. Built with [BuildBase](https://www.buildbase.app/). © 2026 Jagodana LLC.
