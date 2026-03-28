# PRD-0: Infrastructure -- Shooters Shoot Live Stream Fundraising Control System

**Status:** Draft
**Date:** 2026-03-28
**Author:** Operator
**Scope:** Monorepo scaffold, networking, OBS configuration, shared libraries, dev environment

---

## Table of Contents

1. [Overview](#overview)
2. [Goals](#goals)
3. [Architecture](#architecture)
4. [Folder Structure](#folder-structure)
5. [Port Allocation](#port-allocation)
6. [Networking](#networking)
7. [OBS Configuration](#obs-configuration)
8. [Shared Libraries](#shared-libraries)
9. [Dev Environment](#dev-environment)
10. [Dependencies](#dependencies)
11. [Risks and Mitigations](#risks-and-mitigations)

---

## Overview

"Shooters Shoot" is a one-time live stream fundraising event. The entire system runs on a single Windows 11 machine (localhost). An operator controls OBS, triggers scenes, manages graphics, handles donations, and runs Q&A -- all from their phone via a Progressive Web App.

The system is built as an Nx monorepo containing five applications and six shared libraries. It orchestrates OBS Studio via WebSocket, processes Stripe donations in real time, renders dynamic overlays as browser sources, and provides a phone-based remote control surface for the operator.

This PRD (PRD-0) covers the foundational infrastructure: project scaffolding, configuration, networking, OBS scene setup, shared library architecture, and dev environment. It does not cover application-level features (those belong in subsequent PRDs). After reading this document, a developer should be able to scaffold the entire monorepo, configure OBS, and have all five apps running on their local network.

### Lifecycle Phases

The infrastructure must support three distinct operational phases:

| Phase | Description | What's Active |
|---|---|---|
| **Pre-production** | Design overlays, build macros, test scenes, rehearse transitions | Design Harness, Remotion, Express API (dev mode), OBS |
| **Live stream** | Event is live; operator controls everything from phone | Express API, Remote PWA, Overlay App, OBS (streaming) |
| **On the fly** | Mid-stream adjustments: swap graphics, edit text, trigger ad-hoc macros | Remote PWA graphics library, Design Harness (hot PNG export), Express API macro engine |

---

## Goals

| # | Goal | Measure of Success |
|---|---|---|
| G1 | Single-command monorepo bootstrap | `npm install` at root installs all apps and libs |
| G2 | Type-safe cross-app communication | All apps import from `@shootersshoot/*` with full IntelliSense |
| G3 | Phone-operable during live stream | Remote PWA is reachable from operator's phone on the same LAN |
| G4 | Stripe webhooks work on localhost | ngrok or Tailscale Funnel tunnels webhook traffic to Express API |
| G5 | OBS scenes fully configured before first rehearsal | All 8 scenes, browser sources, and image sources are defined and wired |
| G6 | Hot-swappable graphics | Static PNGs written to `/output/overlays/` are picked up by OBS image sources within seconds |
| G7 | Zero external runtime dependencies | No cloud databases, no hosted APIs (except Stripe); everything is localhost + flat files |
| G8 | Resilient to mid-stream crashes | Express API auto-restarts; overlay app reconnects WebSocket; donation state persists to disk |

---

## Architecture

### High-Level System Diagram

```
+---------------------+       +----------------------+
|   Operator Phone    |       |   Audience / Stream  |
|   (Remote PWA)      |       |   (Twitch/YouTube)   |
+--------+------------+       +----------+-----------+
         |                               ^
         | LAN / Tailscale               | RTMP
         v                               |
+--------+----------------------------+--+------------+
|              Windows 11 Machine (localhost)          |
|                                                      |
|  +-------------+    WebSocket     +---------------+  |
|  | Remote PWA  +----------------->| Express API   |  |
|  | dev server  |    (commands)    | :4000         |  |
|  | :4200       |                  +---+---+---+---+  |
|  +-------------+                      |   |   |      |
|                          +------------+   |   +---+  |
|                          |                |       |  |
|                    OBS WS v          WS   v   File   |
|               +----------+--+   +----+------+ writes |
|               | OBS Studio  |   | Overlay   |    |   |
|               | WS :4455    |   | App :4100 |    |   |
|               | Scenes/     |   | Browser   |    v   |
|               | Sources     |   | Sources   | /output|
|               +------+------+   +-----------+ /over- |
|                      |                         lays/  |
|                      v                                |
|               RTMP to streaming platform              |
|                                                      |
|  +---------------+        +--------------------+     |
|  | Design Harness|------->| /output/overlays/  |     |
|  | :4300         | PNG    | (watched by OBS)   |     |
|  +---------------+ export +--------------------+     |
|                                                      |
|  +---------------+        +--------------------+     |
|  | Remotion App  |------->| /output/videos/    |     |
|  | :4400         | render | (MP4 files for OBS)|     |
|  +---------------+        +--------------------+     |
|                                                      |
|  +-------------------------------------------+      |
|  |          ngrok / Tailscale Funnel          |      |
|  |  Public URL --> localhost:4000/webhooks    |      |
|  +-------------------------------------------+      |
+------------------------------------------------------+
```

### Data Flow Summary

1. **Operator** opens Remote PWA on phone, connects via WebSocket to Express API.
2. **Express API** receives commands (scene switch, graphic trigger, announcement) and dispatches them:
   - To **OBS** via obs-websocket-js (scene transitions, source visibility).
   - To **Overlay App** via WebSocket (dynamic content updates).
   - To **disk** (`/output/overlays/`) for static image swaps.
3. **Stripe** sends webhook events to Express API (via ngrok/Tailscale tunnel). Express API updates donation state and pushes totals to Overlay App.
4. **Overlay App** renders React components as OBS browser sources (donation tickers, lower thirds, alerts).
5. **Design Harness** lets the operator pre-build or live-edit graphics, exports PNGs to `/output/overlays/`.
6. **OBS** composites all sources and streams to the platform.

### Macro Engine Flow

```
Operator taps "Fundraising Highlight" macro on Remote PWA
  --> Remote PWA sends { type: "macro:trigger", data: { id: "fundraising-highlight" }, timestamp, id } via WS
  --> Express API looks up macro definition in @shootersshoot/macros
  --> Macro executes sequence:
      1. Fade to "Fundraising Highlight" scene (OBS WS)
      2. Send latest donation data to overlay (WS)
      3. Wait 8 seconds
      4. Fade back to "Main Cam" scene (OBS WS)
```

---

## Folder Structure

```
shootersshoot/
├── apps/
│   ├── api/                          # Express API (orchestration hub)
│   │   ├── src/
│   │   │   ├── main.ts               # Entry point
│   │   │   ├── routes/               # HTTP route handlers
│   │   │   │   ├── webhooks.ts       # Stripe webhook endpoint
│   │   │   │   ├── health.ts         # Health check
│   │   │   │   └── overlays.ts       # Overlay content endpoints
│   │   │   ├── ws/                   # WebSocket handlers
│   │   │   │   ├── server.ts         # WS server setup
│   │   │   │   ├── remote.ts         # Remote PWA connection handler
│   │   │   │   └── overlay.ts        # Overlay App connection handler
│   │   │   ├── macros/               # Macro execution engine
│   │   │   │   └── executor.ts       # Runs macro action sequences
│   │   │   ├── services/             # Business logic
│   │   │   │   ├── obs.service.ts    # OBS control via @shootersshoot/obs-client
│   │   │   │   ├── donation.service.ts
│   │   │   │   └── state.service.ts  # In-memory + disk-persisted state
│   │   │   └── config.ts             # Environment and port config
│   │   ├── project.json              # Nx project config
│   │   └── tsconfig.json
│   │
│   ├── remote/                       # Remote PWA (phone controller)
│   │   ├── src/
│   │   │   ├── main.tsx
│   │   │   ├── app/
│   │   │   │   ├── App.tsx
│   │   │   │   ├── pages/
│   │   │   │   │   ├── SceneControl.tsx    # Scene trigger buttons
│   │   │   │   │   ├── GraphicsLibrary.tsx # Browse & push graphics
│   │   │   │   │   ├── QandA.tsx           # Q&A queue management
│   │   │   │   │   ├── Announcements.tsx   # Text announcements
│   │   │   │   │   └── MacroBoard.tsx      # One-tap macro triggers
│   │   │   │   └── components/
│   │   │   ├── hooks/
│   │   │   │   └── useWebSocket.ts
│   │   │   └── assets/
│   │   ├── public/
│   │   │   └── manifest.json         # PWA manifest
│   │   ├── index.html
│   │   ├── project.json
│   │   └── tsconfig.json
│   │
│   ├── overlay/                      # Overlay App (OBS browser sources)
│   │   ├── src/
│   │   │   ├── main.tsx
│   │   │   ├── routes/               # Each route = one browser source in OBS
│   │   │   │   ├── DonationTicker.tsx
│   │   │   │   ├── LowerThird.tsx
│   │   │   │   ├── DonationAlert.tsx
│   │   │   │   ├── MilestoneBar.tsx
│   │   │   │   ├── QandADisplay.tsx
│   │   │   │   └── Announcement.tsx
│   │   │   ├── hooks/
│   │   │   │   └── useOverlaySocket.ts
│   │   │   └── styles/
│   │   ├── project.json
│   │   └── tsconfig.json
│   │
│   ├── design-harness/               # 1920x1080 template builder + PNG export
│   │   ├── src/
│   │   │   ├── main.tsx
│   │   │   ├── app/
│   │   │   │   ├── App.tsx
│   │   │   │   ├── TemplateEditor.tsx
│   │   │   │   ├── ExportPanel.tsx   # Triggers Playwright screenshot, saves PNG
│   │   │   │   └── Preview.tsx       # 1920x1080 live preview
│   │   │   ├── templates/            # Template configs/layouts (components come from libs/overlay-components/)
│   │   │   └── export/               # PNG export logic (Playwright headless screenshot)
│   │   ├── project.json
│   │   └── tsconfig.json
│   │
│   └── remotion/                     # Remotion App (phase 2 -- animated video)
│       ├── src/
│       │   ├── Root.tsx
│       │   ├── compositions/
│       │   │   ├── Intro.tsx
│       │   │   ├── Outro.tsx
│       │   │   └── DonationHighlight.tsx
│       │   └── assets/
│       ├── remotion.config.ts
│       ├── project.json
│       └── tsconfig.json
│
├── libs/
│   ├── types/                        # @shootersshoot/types
│   │   ├── src/
│   │   │   ├── index.ts              # Barrel export
│   │   │   ├── donations.ts          # Donation, DonationEvent, Milestone
│   │   │   ├── obs.ts                # Scene, Source, SceneTransition
│   │   │   ├── ws-messages.ts        # All WebSocket message types
│   │   │   ├── macros.ts             # MacroDefinition, MacroAction
│   │   │   ├── overlays.ts           # Overlay content payloads
│   │   │   └── remote.ts             # Remote command types
│   │   ├── project.json
│   │   └── tsconfig.json
│   │
│   ├── obs-client/                   # @shootersshoot/obs-client
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── client.ts             # obs-websocket-js wrapper
│   │   │   ├── scenes.ts             # Scene switching helpers
│   │   │   ├── sources.ts            # Source visibility toggles
│   │   │   └── transitions.ts        # Transition helpers
│   │   ├── project.json
│   │   └── tsconfig.json
│   │
│   ├── donation-engine/              # @shootersshoot/donation-engine
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── state.ts              # Donation accumulator, persistence
│   │   │   ├── tracker.ts            # Time-windowed tracking (last 5m, 15m, 1h)
│   │   │   ├── milestones.ts         # Milestone definitions and detection
│   │   │   └── formatters.ts         # Currency formatting helpers
│   │   ├── project.json
│   │   └── tsconfig.json
│   │
│   ├── macros/                       # @shootersshoot/macros
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── definitions.ts        # All macro definitions
│   │   │   ├── actions.ts            # Action type implementations
│   │   │   └── scheduler.ts          # Timed/sequenced action runner
│   │   ├── project.json
│   │   └── tsconfig.json
│   │
│   ├── overlay-components/           # @shootersshoot/overlay-components
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── DonationTicker/
│   │   │   │   ├── DonationTicker.tsx
│   │   │   │   └── DonationTicker.css
│   │   │   ├── LowerThird/
│   │   │   │   ├── LowerThird.tsx
│   │   │   │   └── LowerThird.css
│   │   │   ├── DonationAlert/
│   │   │   ├── MilestoneBar/
│   │   │   ├── QandACard/
│   │   │   └── Announcement/
│   │   ├── project.json
│   │   └── tsconfig.json
│   │
│   └── ui/                           # @shootersshoot/ui (shared React components)
│       ├── src/
│       │   ├── index.ts
│       │   ├── Button.tsx
│       │   ├── Card.tsx
│       │   └── StatusIndicator.tsx
│       ├── project.json
│       └── tsconfig.json
│
├── assets/                           # Brand materials (checked into repo)
│   ├── logos/
│   │   ├── logo-primary.png
│   │   ├── logo-white.png
│   │   └── logo-icon.png
│   ├── fonts/
│   │   └── (custom fonts)
│   └── brand/
│       ├── colors.json               # Brand color palette
│       └── guidelines.md
│
├── output/                           # Generated files (gitignored except structure)
│   ├── overlays/                     # Static PNGs watched by OBS image sources
│   │   └── .gitkeep
│   └── videos/                       # Rendered MP4s from Remotion
│       └── .gitkeep
│
├── obs/                              # OBS configuration reference
│   ├── scene-collection.json         # Exportable OBS scene collection
│   └── README.md                     # Setup instructions for OBS
│
├── docs/                             # PRDs and documentation
│   ├── prd-0-infra.md                # This document
│   └── (future PRDs)
│
├── tools/                            # Nx workspace generators / scripts
│   └── scripts/
│       ├── start-all.sh              # Starts all dev servers
│       ├── start-stream.sh           # Starts only live-stream apps (api, overlay, remote)
│       └── export-overlay.ts         # CLI helper to export a PNG to /output/overlays/
│
├── state/                            # Persisted runtime state (gitignored)
│   ├── donations.json                # Accumulated donation data
│   └── macros-state.json             # Last-run macro states
│
├── nx.json                           # Nx workspace configuration
├── package.json                      # Root package.json
├── tsconfig.base.json                # Base TypeScript config with path aliases
├── .env                              # Environment variables (gitignored)
├── .env.example                      # Template for .env
├── .gitignore
└── README.md
```

### Key Structural Decisions

- **`/output/overlays/`** is the bridge between Design Harness and OBS. OBS image sources point at specific filenames in this folder (e.g., `lower-third.png`, `sponsor-banner.png`). When Design Harness re-exports a file with the same name, OBS picks up the change within its refresh interval (configured to 1 second).
- **`/state/`** stores runtime state to disk so the Express API can recover after a crash without losing donation totals.
- **`/obs/`** contains an exportable OBS scene collection JSON that can be imported to recreate all scenes and sources from scratch.
- **`/assets/`** is checked into the repo. These are static brand materials referenced by overlay components and the design harness.

---

## Port Allocation

| Port | Application | Protocol | Notes |
|------|-------------|----------|-------|
| **4000** | Express API | HTTP + WS | Orchestration hub. HTTP for Stripe webhooks and health checks. WebSocket for Remote PWA and Overlay App connections. |
| **4100** | Overlay App | HTTP | Vite dev server. Each route is a separate browser source URL for OBS. |
| **4200** | Remote PWA | HTTP | Vite dev server. Operator accesses from phone browser. |
| **4300** | Design Harness | HTTP | Vite dev server. Used pre-production and on-the-fly for PNG export. |
| **4400** | Remotion Studio | HTTP | Remotion preview server. Phase 2 only. |
| **4455** | OBS WebSocket | WS | OBS Studio built-in WebSocket server (default port). |

### Port Allocation Rationale

- Ports 4000--4400 are in the 4xxx range to avoid conflicts with common services.
- 100-increment spacing leaves room for ancillary services (e.g., a future HMR port or debug port).
- OBS WebSocket uses its default port (4455) to minimize configuration.

### Environment Variable Definitions

```bash
# .env.example

# Express API
API_PORT=4000
API_HOST=0.0.0.0

# OBS WebSocket
OBS_WS_HOST=localhost
OBS_WS_PORT=4455
OBS_WS_PASSWORD=your-obs-websocket-password

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PUBLISHABLE_KEY=pk_test_...

# Networking
NGROK_AUTHTOKEN=your-ngrok-token
PUBLIC_TUNNEL_URL=               # Set after ngrok/Tailscale starts

# Overlay App
OVERLAY_PORT=4100
OVERLAY_HOST=0.0.0.0

# Remote PWA
REMOTE_PORT=4200
REMOTE_HOST=0.0.0.0

# Design Harness
DESIGN_PORT=4300

# Remotion
REMOTION_PORT=4400

# State persistence
STATE_DIR=./state
OUTPUT_DIR=./output
```

---

## Networking

### LAN Access (Phone to Localhost)

The operator's phone must reach both the Remote PWA dev server and the Express API WebSocket. All Vite dev servers and the Express API bind to `0.0.0.0` so they are accessible on the LAN.

**Setup steps:**

1. On the Windows 11 machine, find the LAN IP:
   ```bash
   ipconfig | grep "IPv4"
   # Example: 192.168.1.100
   ```
2. Configure Windows Firewall to allow inbound TCP on ports 4000, 4100, 4200:
   ```powershell
   # Run in elevated PowerShell
   New-NetFirewallRule -DisplayName "ShootersShoot API" -Direction Inbound -Port 4000 -Protocol TCP -Action Allow
   New-NetFirewallRule -DisplayName "ShootersShoot Overlay" -Direction Inbound -Port 4100 -Protocol TCP -Action Allow
   New-NetFirewallRule -DisplayName "ShootersShoot Remote" -Direction Inbound -Port 4200 -Protocol TCP -Action Allow
   ```
3. On the phone, open `http://192.168.1.100:4200` (substitute actual LAN IP).
4. The Remote PWA's WebSocket connects to `ws://192.168.1.100:4000`.

**PWA Install:**

The Remote PWA includes a `manifest.json` for Add to Home Screen. On the phone, the operator opens the URL in Chrome/Safari and installs it for a full-screen, app-like experience. Note: PWA install over plain HTTP only works on `localhost`; for LAN access, either use Tailscale (HTTPS) or accept the browser-tab experience.

### Stripe Webhooks (Public Tunnel)

Stripe must POST webhook events to the Express API. Since the machine is on a private network, a tunnel is required.

**Option A: ngrok (recommended for simplicity)**

```bash
ngrok http 4000
# Returns: https://abc123.ngrok-free.app
# Set Stripe webhook endpoint to: https://abc123.ngrok-free.app/webhooks/stripe
```

**Option B: Stripe CLI (for local testing only)**

```bash
stripe listen --forward-to localhost:4000/webhooks/stripe
# Returns a webhook signing secret (whsec_...)
```

**Option C: Tailscale Funnel (recommended for stability)**

```bash
tailscale funnel 4000
# Returns: https://your-machine.tailnet-name.ts.net:443
# Stable URL -- no rotation like ngrok free tier
```

Tailscale also solves LAN access for the phone if both the phone and the machine are on the same Tailnet. This eliminates the need for firewall rules and provides HTTPS (enabling PWA install).

### Recommended Production-Day Networking Stack

| Concern | Solution |
|---------|----------|
| Phone to Remote PWA | Tailscale (HTTPS, enables PWA install) or plain LAN |
| Phone to Express API WS | Same as above (Tailscale or LAN) |
| Stripe webhooks | Tailscale Funnel or ngrok |
| OBS to Overlay App | localhost (same machine, no network hop) |
| Express API to OBS WS | localhost |

### Mixed Content Constraint

> If serving the Remote PWA over HTTPS (via Tailscale), the Express API WebSocket must also go through Tailscale for TLS. Browsers block mixed content (an HTTPS page opening a `ws://` connection). Alternatively, serve the PWA from `http://` on LAN and accept the browser-tab experience (no PWA install).

### Network Resilience

- The Remote PWA WebSocket client implements auto-reconnect with exponential backoff (1s, 2s, 4s, max 30s).
- The Overlay App WebSocket client does the same.
- The Express API's OBS client reconnects automatically if OBS restarts.
- If the tunnel drops, Stripe queues webhooks and retries. The Express API processes them idempotently using Stripe event IDs.

---

## OBS Configuration

### Scene Collection: "Shooters Shoot"

OBS will be configured with a single scene collection containing 8 scenes. Below is the full specification.

### Scenes

| # | Scene Name | Purpose | When Used |
|---|------------|---------|-----------|
| 1 | **Main Cam** | Primary camera view with persistent overlays | Default scene during live stream |
| 2 | **Coach Lower-Third** | Main cam + coach name/title lower third | When coach is speaking |
| 3 | **Intro** | Full-screen intro video (MP4) | Stream start |
| 4 | **Outro** | Full-screen outro video (MP4) | Stream end |
| 5 | **Fundraising Highlight** | Donation total, recent donors, milestone progress | Triggered periodically or at milestones |
| 6 | **Pause** | "We'll be right back" holding screen | Bathroom break, technical issue |
| 7 | **Break** | Scheduled break screen with countdown or sponsor logos | Halftime, planned intermission |
| 8 | **Q&A** | Question display with camera inset | Reading audience questions |

### Sources by Scene

#### Scene 1: Main Cam

| Source Name | Type | Configuration |
|-------------|------|---------------|
| Camera | Video Capture (DroidCam OBS) | Phone camera via DroidCam OBS plugin (WiFi + USB supported) |
| Audio | Audio Input Capture | USB mixing board input |
| Donation Ticker | Browser Source | `http://localhost:4100/overlay/lower-third/donation` -- 1920x60, bottom of screen |
| Donation Alert | Browser Source | `http://localhost:4100/overlay/fullscreen/alert` -- 800x200, center-top, hidden by default (toggled by API) |
| Milestone Bar | Browser Source | `http://localhost:4100/overlay/fullscreen/milestone` -- 400x80, top-right corner |
| Logo Watermark | Image Source | `/assets/logos/logo-icon.png` -- top-left corner, 80x80, 60% opacity |

#### Scene 2: Coach Lower-Third

| Source Name | Type | Configuration |
|-------------|------|---------------|
| Camera | (nested from Main Cam) | Same camera source |
| Audio | (nested from Main Cam) | Same audio source |
| Lower Third | Browser Source | `http://localhost:4100/overlay/lower-third/announcement` -- 1920x200, bottom |
| Donation Ticker | (nested from Main Cam) | Same ticker |
| Logo Watermark | (nested from Main Cam) | Same watermark |

#### Scene 3: Intro

| Source Name | Type | Configuration |
|-------------|------|---------------|
| Intro Video | Media Source (VLC) | `/output/videos/intro.mp4` -- full screen 1920x1080 |
| Audio | (from media source) | Embedded audio in MP4 |

#### Scene 4: Outro

| Source Name | Type | Configuration |
|-------------|------|---------------|
| Outro Video | Media Source (VLC) | `/output/videos/outro.mp4` -- full screen 1920x1080 |
| Audio | (from media source) | Embedded audio in MP4 |

#### Scene 5: Fundraising Highlight

| Source Name | Type | Configuration |
|-------------|------|---------------|
| Fundraising Overlay | Browser Source | `http://localhost:4100/overlay/lower-third/fundraising` -- full screen 1920x1080 |
| Background | Image Source | `/output/overlays/fundraising-bg.png` -- full screen, behind browser source |

#### Scene 6: Pause

| Source Name | Type | Configuration |
|-------------|------|---------------|
| Pause Screen | Image Source | `/output/overlays/pause-screen.png` -- full screen 1920x1080 |
| Background Music | Audio Input/Media | Optional looping audio file |

#### Scene 7: Break

| Source Name | Type | Configuration |
|-------------|------|---------------|
| Break Screen | Image Source | `/output/overlays/break-screen.png` -- full screen 1920x1080 |
| Countdown | Browser Source | `http://localhost:4100/overlay/fullscreen/alert` -- centered overlay (optional) |
| Background Music | Audio Input/Media | Optional looping audio file |

#### Scene 8: Q&A

| Source Name | Type | Configuration |
|-------------|------|---------------|
| Camera | Video Capture (DroidCam OBS, inset) | Same camera, scaled to 640x360 PiP in corner |
| Q&A Display | Browser Source | `http://localhost:4100/overlay/lower-third/qa` -- 1920x1080, full screen behind camera inset |
| Audio | (nested from Main Cam) | Same audio |

### Browser Source Settings (All)

| Setting | Value |
|---------|-------|
| Width | Per source (see above) |
| Height | Per source (see above) |
| FPS | 60 |
| CSS | `body { background-color: rgba(0,0,0,0); margin: 0; overflow: hidden; }` |
| Shutdown source when not visible | **Unchecked** (keep WebSocket alive) |
| Refresh browser when scene becomes active | **Unchecked** (state is pushed via WS) |
| Custom CSS Override | None (styles are in the Overlay App) |

### Image Source Settings

| Setting | Value |
|---------|-------|
| File path | Absolute path to file in `/output/overlays/` |
| Unload when not showing | **Unchecked** |
| Close file when inactive | **Unchecked** |

OBS monitors the file on disk. When the file changes, OBS reloads it. The Design Harness writes to the same filename to trigger a live swap.

### OBS Global Settings

| Setting | Value |
|---------|-------|
| Canvas Resolution | 1920x1080 |
| Output Resolution | 1920x1080 |
| FPS | 30 (or 60 if hardware allows) |
| WebSocket Server | Enabled, port 4455, password set |
| Scene Transition | Fade, 300ms (default; macros can override per-transition) |
| Recording Path | `./output/recordings/` (optional, for archival) |

### OBS Plugins

| Plugin | Purpose | Install |
|--------|---------|---------|
| **DroidCam OBS** | Phone camera as video source (WiFi + USB) | Download from dev47apps.com |
| **Exeldro's Source Dock** | Dockable panels for individual sources; serves as a backup control surface | Install via OBS plugin browser or GitHub |

### OBS Windows Notes

> **Efficiency Mode:** On Windows, disable Efficiency Mode for OBS in Task Manager to prevent browser source stuttering when OBS loses focus. Right-click the OBS process in Task Manager > Details tab and ensure "Efficiency mode" is off.

### OBS Scene Collection Export

The `/obs/scene-collection.json` file should be generated after manual OBS setup and exported via **Scene Collection > Export**. This allows the scene collection to be re-imported on a fresh OBS install. The file is checked into the repo.

---

## Shared Libraries

### @shootersshoot/types

**Purpose:** Single source of truth for all TypeScript interfaces and type definitions shared across apps and libs.

**Key types:**

```typescript
// donations.ts
// NOTE: Stripe returns amounts in cents. The webhook handler in
// apps/api/src/routes/webhooks.ts converts cents → dollars at the
// boundary so every downstream consumer works in whole dollars.
interface Donation {
  id: string;
  stripeEventId: string;
  amount: number;          // dollars (e.g., 25.00)
  displayAmount: string;   // "$25.00"
  donorName: string;
  message?: string;
  timestamp: number;       // Unix ms
}

interface DonationState {
  total: number;           // dollars (e.g., 1250.00)
  count: number;
  recentDonations: Donation[];  // last N
  milestones: Milestone[];
  windows: TimeWindowTotals;
}

interface Milestone {
  id: string;
  label: string;           // "First $1,000!"
  targetAmount: number;    // dollars (e.g., 1000.00)
  reached: boolean;
  reachedAt?: number;
}

interface TimeWindowTotals {
  last5m: number;
  last15m: number;
  last1h: number;
  allTime: number;
}

// ws-messages.ts
// All messages use a standard envelope: { type, data, timestamp, id }
// Event names use colon:separated format (not SCREAMING_SNAKE_CASE).
interface WSEnvelope<T = unknown> {
  type: string;            // colon:separated event name
  data: T;                 // event-specific payload
  timestamp: number;       // Unix ms
  id: string;              // unique message ID (uuid)
}

// Server → Client events
//   donation:new          — new donation received
//   donation:milestone    — milestone reached
//   donation:state        — full donation state update
//   overlay:push          — push content to an overlay
//   overlay:dismiss       — dismiss / hide an overlay
//   macro:trigger         — macro execution started
//   macro:executed        — macro execution completed
//   scene:changed         — OBS scene switched
//   moderation:pending    — item awaiting moderation
//   moderation:auto_approved — item auto-approved
//   moderation:blocked    — item blocked
//   qa:question-added     — new question in queue
//   qa:question-pushed    — question pushed to overlay
//   qa:question-dismissed — question dismissed from overlay
//   qa:queue-updated      — full queue state update
//   announcement:pushed   — announcement pushed to overlay
//   announcement:dismissed — announcement dismissed
//   state:sync            — full state sync on reconnect
//   heartbeat             — keep-alive ping

// Client → Server events
//   moderation:approve    — approve a moderation item
//   moderation:block      — block a moderation item
//   macro:trigger         — request macro execution
//   scene:changed         — request scene switch
//   overlay:push          — request overlay content push
//   overlay:dismiss       — request overlay dismiss

type SceneName =
  | 'main-cam'
  | 'coach-lower-third'
  | 'intro'
  | 'outro'
  | 'fundraising-highlight'
  | 'pause'
  | 'break'
  | 'qa';

type OverlayTarget =
  | 'donation-ticker'
  | 'lower-third'
  | 'donation-alert'
  | 'milestone-bar'
  | 'fundraising-highlight'
  | 'countdown'
  | 'qa-display'
  | 'announcement';

// macros.ts
interface MacroDefinition {
  id: string;
  label: string;           // Display name on Remote PWA
  icon?: string;           // Icon identifier
  actions: MacroAction[];
}

type MacroAction =
  | { type: 'SCENE_SWITCH'; scene: SceneName; transition?: string; durationMs?: number }
  | { type: 'OVERLAY_UPDATE'; target: OverlayTarget; data: unknown }
  | { type: 'SOURCE_VISIBILITY'; source: string; visible: boolean }
  | { type: 'WAIT'; durationMs: number }
  | { type: 'PLAY_SOUND'; file: string }
  | { type: 'ANNOUNCE'; text: string; duration?: number };
```

### @shootersshoot/obs-client

**Purpose:** Thin wrapper around `obs-websocket-js` that provides typed, promise-based helpers.

**API surface:**

```typescript
class OBSClient {
  connect(host: string, port: number, password: string): Promise<void>;
  disconnect(): void;
  onDisconnect(cb: () => void): void;

  // Scenes
  switchScene(scene: SceneName): Promise<void>;
  getCurrentScene(): Promise<SceneName>;
  getSceneList(): Promise<SceneName[]>;

  // Sources
  setSourceVisibility(scene: SceneName, source: string, visible: boolean): Promise<void>;
  refreshBrowserSource(source: string): Promise<void>;

  // Transitions
  setTransition(name: string, durationMs: number): Promise<void>;

  // Streaming
  isStreaming(): Promise<boolean>;
  startStream(): Promise<void>;
  stopStream(): Promise<void>;
}
```

**Reconnection:** The client wraps the connection in an auto-reconnect loop. If OBS is restarted, the client reconnects transparently. All pending calls during disconnection are queued and replayed.

### @shootersshoot/donation-engine

**Purpose:** Manages all donation state, computes time-windowed aggregates, detects milestones, and persists to disk.

**Key behaviors:**

- `addDonation(donation)` -- adds to state, recomputes windows, checks milestones, writes state to disk.
- `getState()` -- returns current `DonationState`.
- `getTimeWindows()` -- returns current time-windowed totals (recomputed on read).
- `checkMilestones()` -- returns newly reached milestones since last check.
- `loadFromDisk(path)` / `saveToDisk(path)` -- JSON persistence to `/state/donations.json`.
- State is saved after every donation and loaded on startup.

**Time windows** use a circular buffer of timestamped amounts. On each read, donations outside the window are excluded. No external dependencies (no Redis, no database).

### @shootersshoot/macros

**Purpose:** Defines all macro sequences and provides an executor.

**Canonical macro list:**

| Macro ID | Label | Actions |
|----------|-------|---------|
| `go-live` | Go Live | Switch to Main Cam scene, start streaming |
| `go-to-break` | Go to Break | Switch to Break scene, start countdown timer |
| `show-qa` | Show Q&A | Switch to Q&A scene, push current question to overlay |
| `show-milestone` | Show Milestone | Switch to Fundraising Highlight scene, push milestone progress to overlay, wait 8s, switch back |
| `go-to-pause` | Go to Pause | Switch to Pause scene |
| `show-intro` | Show Intro | Switch to Intro scene, play intro video |
| `show-outro` | Show Outro | Switch to Outro scene, play outro video |
| `coach-overlay` | Coach Overlay | Show coach name/title lower-third, wait 5s, hide lower-third |
| `fundraising-highlight` | Fundraising Highlight | Switch to Fundraising Highlight scene, push latest donation state to overlay, wait 8s, switch back to Main Cam |

**Executor:** The macro executor processes actions sequentially. `WAIT` actions use `setTimeout`. The executor emits events so the Remote PWA can show progress (e.g., "Running macro... step 3/5").

### @shootersshoot/overlay-components

**Purpose:** The actual React components that render overlay content. Components are authored in `libs/overlay-components/` (NOT in the Design Harness's own `src/templates/`). All consumers import from this shared library.

Consumers:

1. **Overlay App** -- renders them live in OBS browser sources.
2. **Design Harness** -- imports from `@shootersshoot/overlay-components` and renders them at 1920x1080 for PNG export. The Design Harness does NOT contain its own overlay implementations.
3. **Remotion App** -- renders them in animated compositions.

**Components:** `DonationTicker`, `LowerThird`, `DonationAlert`, `MilestoneBar`, `QandACard`, `Announcement`, `FundraisingHighlight`, `Countdown`.

**Design constraints:**
- All components accept props (no internal data fetching).
- All components render on a transparent background by default.
- All components are designed at 1920x1080 coordinate space.
- CSS uses absolute positioning and px units (not responsive -- these are fixed-size OBS sources).
- Fonts are loaded from `/assets/fonts/` and bundled via `@font-face`.

### @shootersshoot/ui

**Purpose:** Shared React UI components for the Remote PWA and Design Harness (the operator-facing apps). Buttons, cards, status indicators, form elements.

**Not used by:** Overlay App or Remotion (those use `overlay-components`).

---

## Dev Environment

### Prerequisites

| Tool | Version | Purpose | Install |
|------|---------|---------|---------|
| **Node.js** | 20 LTS (or 22 LTS) | Runtime for all apps | `nvm install 20` or download from nodejs.org |
| **npm** | 10+ | Package manager (ships with Node) | Included with Node.js |
| **Nx** | 20+ | Monorepo orchestration | Installed as devDependency; global optional via `npm i -g nx` |
| **OBS Studio** | 30+ | Streaming software | Download from obsproject.com |
| **OBS WebSocket** | 5.x (built-in) | API control of OBS | Enabled in OBS: Tools > WebSocket Server Settings |
| **Stripe CLI** | Latest | Local webhook testing | `winget install Stripe.StripeCLI` or scoop |
| **ngrok** | Latest | Public tunnel for Stripe webhooks | `winget install ngrok.ngrok` or download |
| **Tailscale** | Latest (optional) | Stable tunnel + LAN access | Download from tailscale.com |
| **Git** | 2.40+ | Version control | Pre-installed with Git Bash |

### Initial Setup Commands

```bash
# 1. Clone and install
cd /c/Users/artsm/Applications
# (repo is already at shootersshoot/)
cd shootersshoot
npm install

# 2. Copy environment file
cp .env.example .env
# Edit .env with your Stripe keys, OBS password, etc.

# 3. Create output directories (if not already present)
mkdir -p output/overlays output/videos output/recordings state

# 4. Verify Nx workspace
npx nx show projects
# Should list: api, remote, overlay, design-harness, remotion,
#              types, obs-client, donation-engine, macros, overlay-components, ui

# 5. Start everything for development
npx nx run-many --target=serve --projects=api,overlay,remote,design-harness

# 6. Or use the convenience script
bash tools/scripts/start-all.sh
```

### Nx Workspace Configuration

**`nx.json`** (key settings):

```jsonc
{
  "targetDefaults": {
    "serve": {
      "dependsOn": ["^build"],
      "cache": false
    },
    "build": {
      "dependsOn": ["^build"],
      "cache": true
    },
    "test": {
      "cache": true
    }
  },
  "namedInputs": {
    "default": ["{projectRoot}/**/*"],
    "production": ["default", "!{projectRoot}/**/*.spec.ts"]
  }
}
```

### TypeScript Configuration

**`tsconfig.base.json`** (root):

```jsonc
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "jsx": "react-jsx",
    "baseUrl": ".",
    "paths": {
      "@shootersshoot/types": ["libs/types/src/index.ts"],
      "@shootersshoot/obs-client": ["libs/obs-client/src/index.ts"],
      "@shootersshoot/donation-engine": ["libs/donation-engine/src/index.ts"],
      "@shootersshoot/macros": ["libs/macros/src/index.ts"],
      "@shootersshoot/overlay-components": ["libs/overlay-components/src/index.ts"],
      "@shootersshoot/ui": ["libs/ui/src/index.ts"]
    }
  },
  "exclude": ["node_modules", "dist"]
}
```

Each app and lib has its own `tsconfig.json` that extends `tsconfig.base.json`:

```jsonc
// Example: apps/api/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "../../dist/apps/api",
    "types": ["node"]
  },
  "include": ["src/**/*.ts"]
}
```

### App Technology Choices

| App | Framework | Bundler | Notes |
|-----|-----------|---------|-------|
| Express API | Express 4 + ws | esbuild (via Nx) | No framework beyond Express. `ws` for WebSocket server. |
| Remote PWA | React 18 + React Router | Vite | PWA via vite-plugin-pwa. Mobile-first CSS. |
| Overlay App | React 18 + React Router | Vite | Each route = one OBS browser source. Transparent backgrounds. |
| Design Harness | React 18 | Vite | Playwright for headless PNG export (screenshot at 1920x1080). |
| Remotion App | React 18 + Remotion | Remotion bundler | Phase 2. Uses @remotion/cli for rendering. |

### Convenience Scripts

**`tools/scripts/start-all.sh`:**

```bash
#!/bin/bash
# Start all dev servers in parallel
npx nx run-many --target=serve --projects=api,overlay,remote,design-harness --parallel=4
```

**`tools/scripts/start-stream.sh`:**

```bash
#!/bin/bash
# Start only the apps needed for live streaming
npx nx run-many --target=serve --projects=api,overlay,remote --parallel=3
```

**`package.json` scripts:**

```jsonc
{
  "scripts": {
    "dev": "nx run-many --target=serve --projects=api,overlay,remote,design-harness --parallel=4",
    "stream": "nx run-many --target=serve --projects=api,overlay,remote --parallel=3",
    "build": "nx run-many --target=build --all",
    "test": "nx run-many --target=test --all",
    "lint": "nx run-many --target=lint --all",
    "tunnel:ngrok": "ngrok http 4000",
    "tunnel:stripe": "stripe listen --forward-to localhost:4000/webhooks/stripe",
    "export:overlay": "npx ts-node tools/scripts/export-overlay.ts"
  }
}
```

---

## Dependencies

### Runtime Dependencies

| Package | Version | Used By | Purpose |
|---------|---------|---------|---------|
| `express` | ^4.21 | api | HTTP server |
| `ws` | ^8.18 | api | WebSocket server |
| `obs-websocket-js` | ^5.0 | obs-client lib | OBS WebSocket protocol client |
| `stripe` | ^17.0 | api | Stripe SDK for webhook verification and API calls |
| `react` | ^18.3 | remote, overlay, design-harness, remotion, overlay-components, ui | UI framework |
| `react-dom` | ^18.3 | remote, overlay, design-harness | React DOM renderer |
| `react-router-dom` | ^6.28 | remote, overlay | Client-side routing |
| `playwright` | ^1.49 | design-harness | Headless browser screenshot for PNG export |
| `remotion` | ^4.0 | remotion | Video composition framework (phase 2) |
| `@remotion/cli` | ^4.0 | remotion | Remotion rendering CLI (phase 2) |
| `dotenv` | ^16.4 | api | Environment variable loading |
| `cors` | ^2.8 | api | CORS middleware for cross-origin requests |
| `uuid` | ^11.0 | api, donation-engine | ID generation |

### Dev Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `nx` | ^20.0 | Monorepo orchestration |
| `@nx/js` | ^20.0 | JS/TS project support |
| `@nx/react` | ^20.0 | React app and lib generators |
| `@nx/node` | ^20.0 | Node app support (Express) |
| `@nx/vite` | ^20.0 | Vite integration |
| `@nx/web` | ^20.0 | Web project support |
| `vite` | ^6.0 | Dev server and bundler for React apps |
| `typescript` | ^5.6 | TypeScript compiler |
| `@types/express` | ^5.0 | Express type definitions |
| `@types/ws` | ^8.5 | ws type definitions |
| `@types/react` | ^18.3 | React type definitions |
| `@types/react-dom` | ^18.3 | React DOM type definitions |
| `@types/cors` | ^2.8 | CORS type definitions |
| `@types/uuid` | ^10.0 | UUID type definitions |
| `eslint` | ^9.0 | Linting |
| `prettier` | ^3.4 | Code formatting |
| `vite-plugin-pwa` | ^0.21 | PWA support for Remote app |

---

## Risks and Mitigations

### R1: OBS Browser Source Memory Leaks

**Risk:** OBS browser sources (Chromium Embedded Framework) can accumulate memory over a multi-hour stream, leading to dropped frames or OBS crashes.

**Mitigation:**
- Keep overlay components lightweight. Avoid heavy animations or frequent DOM mutations.
- Use CSS transforms and opacity for animations (GPU-composited, no reflow).
- The Express API can force-reload a specific browser source via OBS WebSocket if memory climbs.
- Monitor OBS memory usage during rehearsal. Set a baseline.

### R2: WebSocket Disconnection During Live Stream

**Risk:** The WebSocket connection between the Remote PWA and Express API drops (phone screen lock, Wi-Fi hiccup), leaving the operator unable to control OBS.

**Mitigation:**
- Auto-reconnect with exponential backoff on all WebSocket clients.
- Remote PWA requests a wake lock (`navigator.wakeLock`) to prevent screen sleep.
- On reconnect, the Express API sends a full `state:sync` message so the Remote PWA has current state.
- Fallback: operator can use OBS directly on the machine (keyboard shortcuts) if phone control fails entirely.

### R3: Stripe Webhook Delivery Failure

**Risk:** The ngrok/Tailscale tunnel drops and Stripe cannot deliver webhook events, causing missed donations on the overlay.

**Mitigation:**
- Stripe retries failed webhooks for up to 3 days. When the tunnel reconnects, queued events arrive.
- The Express API processes webhooks idempotently (deduplicates by `stripeEventId`).
- The donation engine can also be fed manually via an admin endpoint (`POST /api/donations/manual`) for emergency manual entry.
- Monitor tunnel health: the Express API periodically pings its own public URL and logs warnings if unreachable.

### R4: Machine Crash or Power Loss

**Risk:** The Windows machine crashes mid-stream, losing all in-memory state.

**Mitigation:**
- Donation state is persisted to `/state/donations.json` after every donation event.
- On Express API startup, state is loaded from disk.
- OBS auto-reconnects to the WebSocket server when the Express API restarts.
- The overlay app and remote PWA reconnect automatically.
- Use a UPS (uninterruptible power supply) for the machine.

### R5: Port Conflicts

**Risk:** Another application is already using one of the allocated ports (4000, 4100, 4200, 4300, 4400, 4455).

**Mitigation:**
- All ports are configurable via `.env`.
- The startup script checks for port availability before launching servers.
- Use `netstat -ano | findstr :4000` to diagnose conflicts.

### R6: Phone Battery / Overheating

**Risk:** The operator's phone runs out of battery or overheats during a multi-hour stream while running the PWA.

**Mitigation:**
- Keep the phone plugged in to a charger during the stream.
- The Remote PWA is lightweight (no video rendering, no heavy computation).
- If the phone dies, OBS can be controlled directly from the machine.

### R7: OBS WebSocket Authentication

**Risk:** OBS WebSocket password is not set, allowing anyone on the LAN to control OBS.

**Mitigation:**
- Always set a WebSocket password in OBS settings.
- Store the password in `.env` (gitignored).
- The `obs-client` lib reads the password from environment variables.

### R8: PNG Export Timing (On-the-Fly Graphics)

**Risk:** During a live stream, the operator edits a graphic in Design Harness and exports it, but OBS takes too long to pick up the changed file, showing a stale image.

**Mitigation:**
- OBS image sources check the file modification time. The refresh is typically under 1 second.
- As a backup, the Express API can trigger an OBS source refresh via WebSocket after writing the file.
- The Design Harness export function calls the Express API after writing the PNG, which then tells OBS to refresh the specific image source.

### R9: Latency Between Phone and Localhost

**Risk:** Wi-Fi latency between the phone and the machine causes noticeable delay between tapping a button and seeing the scene change.

**Mitigation:**
- On a local network, round-trip latency is typically <10ms. This is not expected to be an issue.
- Use 5GHz Wi-Fi band (less interference) rather than 2.4GHz.
- If using Tailscale, the connection is direct (DERP relay is only used as fallback).

### R10: Single Point of Failure

**Risk:** The entire system runs on one machine. Any hardware failure stops the stream.

**Mitigation:**
- This is accepted as a constraint of a one-time event on a budget.
- Rehearse thoroughly. Have a "sorry, technical difficulties" pre-recorded video ready in OBS as a media source.
- Keep OBS and the Express API as the only critical-path processes. The overlay app and remote PWA are helpful but not strictly required (OBS can run scenes with just image sources).

---

## Appendix A: Scaffolding Checklist

Use this checklist to scaffold the project from zero.

```
[ ] 1. Initialize Nx workspace
      npx create-nx-workspace@latest shootersshoot --preset=ts --pm=npm
      cd shootersshoot

[ ] 2. Install Nx plugins
      npm install -D @nx/react @nx/node @nx/vite @nx/js @nx/web

[ ] 3. Generate apps
      npx nx g @nx/node:app apps/api
      npx nx g @nx/react:app apps/remote --bundler=vite
      npx nx g @nx/react:app apps/overlay --bundler=vite
      npx nx g @nx/react:app apps/design-harness --bundler=vite
      # Remotion app: manual setup (phase 2)

[ ] 4. Generate libs
      npx nx g @nx/js:lib libs/types
      npx nx g @nx/js:lib libs/obs-client
      npx nx g @nx/js:lib libs/donation-engine
      npx nx g @nx/js:lib libs/macros
      npx nx g @nx/react:lib libs/overlay-components
      npx nx g @nx/react:lib libs/ui

[ ] 5. Configure tsconfig.base.json path aliases
      Add @shootersshoot/* paths as specified above

[ ] 6. Create directory structure
      mkdir -p assets/logos assets/fonts assets/brand
      mkdir -p output/overlays output/videos output/recordings
      mkdir -p state
      mkdir -p obs
      mkdir -p tools/scripts
      mkdir -p docs

[ ] 7. Create .env.example and .gitignore
      Add all env vars from Port Allocation section
      Gitignore: node_modules, dist, .env, state/, output/overlays/*.png,
                 output/videos/*.mp4, output/recordings/

[ ] 8. Install runtime dependencies
      npm install express ws obs-websocket-js stripe dotenv cors uuid
      npm install react react-dom react-router-dom
      npm install playwright

[ ] 9. Install dev dependencies
      npm install -D @types/express @types/ws @types/cors @types/uuid
      npm install -D @types/react @types/react-dom
      npm install -D vite-plugin-pwa
      npm install -D eslint prettier

[ ] 10. Configure OBS
       - Open OBS Studio
       - Enable WebSocket server (Tools > WebSocket Server Settings)
       - Set port 4455, set password, copy to .env
       - Create scene collection "Shooters Shoot"
       - Add all 8 scenes per OBS Configuration section
       - Add sources per scene specification
       - Export scene collection to /obs/scene-collection.json

[ ] 11. Set up networking
       - Find LAN IP (ipconfig)
       - Add Windows Firewall rules for ports 4000, 4100, 4200
       - Install and configure ngrok or Tailscale
       - Verify phone can reach http://<LAN_IP>:4200

[ ] 12. Create convenience scripts
       - tools/scripts/start-all.sh
       - tools/scripts/start-stream.sh
       - Add npm scripts to package.json

[ ] 13. Verify
       - Run `npm run dev` -- all 4 servers start
       - Open http://localhost:4000/health -- API responds
       - Open http://localhost:4100 -- Overlay app loads
       - Open http://<LAN_IP>:4200 on phone -- Remote PWA loads
       - OBS browser source at http://localhost:4100/overlay/lower-third/donation renders
```

---

## Appendix B: File Naming Conventions

| Category | Convention | Example |
|----------|-----------|---------|
| Apps | kebab-case directory | `apps/design-harness/` |
| Libs | kebab-case directory | `libs/obs-client/` |
| Source files | camelCase.ts / PascalCase.tsx | `donation.service.ts`, `DonationTicker.tsx` |
| Output PNGs | kebab-case.png | `lower-third.png`, `pause-screen.png` |
| Types | PascalCase interfaces | `DonationState`, `MacroDefinition` |
| WebSocket messages | colon:separated type in envelope | `{ type: 'scene:changed', data, timestamp, id }` |
| Scenes (OBS) | Title Case display, kebab-case ID | Display: "Main Cam", ID: `main-cam` |
| Macros | kebab-case IDs | `fundraising-highlight`, `coach-overlay` |
| Environment variables | SCREAMING_SNAKE | `OBS_WS_PASSWORD`, `STRIPE_SECRET_KEY` |

---

## Appendix C: Expected Output File Map

These are the specific filenames that OBS image sources will reference. The Design Harness must export to these exact names.

| Filename | Used By Scene | Dimensions | Notes |
|----------|---------------|------------|-------|
| `output/overlays/pause-screen.png` | Pause | 1920x1080 | Full-screen holding image |
| `output/overlays/break-screen.png` | Break | 1920x1080 | Full-screen break image |
| `output/overlays/fundraising-bg.png` | Fundraising Highlight | 1920x1080 | Background behind browser source |
| `output/overlays/sponsor-banner.png` | Main Cam (optional) | 1920x200 | Bottom sponsor strip |
| `output/overlays/lower-third.png` | Coach Lower-Third (fallback) | 1920x200 | Static fallback if browser source fails |
| `output/videos/intro.mp4` | Intro | 1920x1080 | Pre-rendered intro video |
| `output/videos/outro.mp4` | Outro | 1920x1080 | Pre-rendered outro video |
