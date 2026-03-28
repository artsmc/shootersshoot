# PRD 5 -- Remotion App

**Product:** Shooters Shoot -- Live Stream Fundraising Control System
**Phase:** 2 (post-Design Harness)
**Author:** PRD Generator
**Date:** 2026-03-28
**Status:** Draft

---

## Table of Contents

1. [Overview](#overview)
2. [Goals](#goals)
3. [Phase 2 Rationale](#phase-2-rationale)
4. [Composition Catalog](#composition-catalog)
5. [Design-to-Remotion Pipeline](#design-to-remotion-pipeline)
6. [Render Pipeline](#render-pipeline)
7. [Integration with Express API](#integration-with-express-api)
8. [Asset Management](#asset-management)
9. [Preview & Development](#preview--development)
10. [Performance Considerations](#performance-considerations)
11. [Tech Stack](#tech-stack)
12. [Acceptance Criteria](#acceptance-criteria)

---

## Overview

The Remotion App is the motion-design and video-rendering layer of the Shooters Shoot live stream fundraising system. It wraps the same pure-React overlay components created in the Design Harness (Phase 1) and layers on animation sequences, particle effects, and timed transitions using Remotion's declarative video framework.

The app serves two distinct production roles:

1. **Pre-production** -- Rendering polished video assets (intro, outro, fundraising highlight clips) before the stream goes live.
2. **Live production** -- Rendering milestone celebration videos and donor shoutout clips on-demand during the stream, triggered by the Express API when fundraising thresholds are crossed or notable donations arrive.

Remotion does **not** replace the CSS-animated browser-source overlays that run in real time during the stream. Instead it produces higher-fidelity MP4 files that are played through OBS media sources for moments that warrant extra visual polish. The live overlay system (Phase 1) remains the primary, zero-latency feedback path; Remotion adds a premium layer on top.

This is a one-time fundraising event. The system is designed for a single stream, not ongoing reuse. Decisions favour simplicity and reliability over configurability.

---

## Goals

| # | Goal | Success Metric |
|---|------|---------------|
| G1 | Wrap every overlay component from `@shootersshoot/overlay-components` in a Remotion composition without duplicating visual design code | Zero forked component copies; overlay package is the single source of truth |
| G2 | Render milestone celebration videos in under 30 seconds on the production machine | Measured from API trigger to MP4 file written to disk |
| G3 | Produce broadcast-quality pre-rendered assets (intro, outro, highlight) at 1920x1080 30fps | Visual review sign-off before event day |
| G4 | Provide a one-command render for each composition via CLI and a single API endpoint for programmatic triggering | `npx remotion render <composition-id>` succeeds; POST to Express triggers render |
| G5 | Maintain the design-first pipeline: any visual change in the Design Harness automatically propagates into Remotion compositions | Change a color in the overlay component, re-render, confirm the change appears |
| G6 | All rendered MP4 files land in `/output/videos/` with predictable, machine-readable filenames | Filenames follow the pattern defined in the Render Pipeline section |

---

## Phase 2 Rationale

### Why not animate in Phase 1?

The Design Harness exists so that overlay components can be designed, reviewed, and approved as static (or CSS-transition-level) React components without the overhead of a video rendering pipeline. Separating design from animation provides three advantages:

1. **Faster iteration on visual design.** Hot-reload in the Design Harness is instantaneous. Remotion Studio is fast but introduces a rendering step. Designers and stakeholders can approve layouts and color palettes without waiting for video encodes.

2. **Clean separation of concerns.** Overlay components are responsible for *what* appears on screen. Remotion compositions are responsible for *how* and *when* things move. This means the same `<MilestoneOverlay />` component renders correctly as a static browser source in OBS and as an animated frame inside a Remotion video.

3. **Graceful degradation.** If Remotion rendering is too slow during the live stream or encounters errors, the system falls back to the CSS-animated browser source overlays. The stream is never blocked on a render completing.

### When does Phase 2 begin?

Phase 2 starts after the overlay component designs are approved in the Design Harness. The trigger is: "the static design looks right, now make it move."

### What if we skip Phase 2?

The stream still works. CSS animations in the overlay app handle real-time donor alerts, milestone banners, and progress bar updates. The stream simply lacks pre-rendered intro/outro videos and the higher-fidelity milestone celebration clips. This is an acceptable fallback.

---

## Composition Catalog

Each composition is a self-contained Remotion `<Composition>` registered in the project's root component. Every composition imports one or more overlay components from `@shootersshoot/overlay-components` and adds animation.

### 5.1 Milestone Celebration

| Property | Value |
|----------|-------|
| **ID** | `MilestoneCelebration` |
| **Duration** | ~5 seconds (150 frames at 30fps) |
| **Resolution** | 1920x1080 |
| **Display** | Full screen |
| **Output** | `/output/videos/milestone-{n}.mp4` |

**Description:**
Plays when the fundraiser crosses a predefined milestone amount ($500, $1000, $2500, etc.). This is the flagship Remotion composition -- the one most likely to be seen by viewers and shared on social media.

**Input Props (Zod schema):**

```typescript
{
  milestoneNumber: z.number(),        // e.g. 1, 2, 3
  milestoneAmount: z.number(),        // e.g. 1000
  totalRaised: z.number(),            // current running total
  nextMilestoneAmount: z.number(),    // the next target
  eventName: z.string(),              // "Shooters Shoot"
  brandColors: z.object({
    primary: z.string(),
    secondary: z.string(),
    accent: z.string(),
  }),
}
```

**Animation Sequence:**

| Frame Range | Action |
|-------------|--------|
| 0--15 | Entrance: composition scales up from 0 with spring physics, background blur fades in |
| 15--30 | Milestone overlay component fades to full opacity; milestone number animates with a counting effect |
| 30--90 | Confetti / particle burst from edges; progress bar animates from previous milestone to current amount |
| 90--120 | Hold at full display; subtle shimmer on the milestone number |
| 120--150 | Exit: scale down + fade out; background blur lifts |

**Particle / Confetti System:**
Use a lightweight canvas-based confetti component (e.g., `react-confetti` or a custom Remotion-compatible particle emitter). Particles must be deterministic (seeded RNG) so re-renders produce identical output.

**Trigger Flow:**
Express API detects milestone hit --> POST to render endpoint --> Remotion renders MP4 --> Express notifies OBS to play the file via media source.

---

### 5.2 Fundraising Highlight

| Property | Value |
|----------|-------|
| **ID** | `FundraisingHighlight` |
| **Duration** | 10--15 seconds (300--450 frames at 30fps) |
| **Resolution** | 1920x1080 |
| **Display** | Full screen |
| **Output** | `/output/videos/highlight-{timestamp}.mp4` |

**Description:**
A periodic summary card showing the current state of the fundraiser. Can be triggered automatically (e.g., every 30 minutes) or manually from the remote control interface.

**Input Props (Zod schema):**

```typescript
{
  totalRaised: z.number(),
  goalAmount: z.number(),
  topDonors: z.array(z.object({
    name: z.string(),
    amount: z.number(),
  })).max(5),
  donorCount: z.number(),
  elapsedTime: z.string(),            // "2h 15m"
  eventName: z.string(),
  brandColors: z.object({
    primary: z.string(),
    secondary: z.string(),
    accent: z.string(),
  }),
}
```

**Animation Sequence:**

| Frame Range | Action |
|-------------|--------|
| 0--30 | Card slides in from bottom with spring easing; background dims |
| 30--60 | Total raised number counts up from $0 to current value |
| 60--150 | Top donor list items stagger in (each with a 10-frame delay); bar chart or progress ring animates |
| 150--270 | Data visualization: animated donut chart or horizontal bar showing progress toward goal |
| 270--300 | Donor count and elapsed time fade in |
| 300--360 | Hold |
| 360--420 | Card slides out; background restores |

Exact duration is configurable via a `durationInSeconds` input prop (default: 12).

---

### 5.3 Donor Shoutout

| Property | Value |
|----------|-------|
| **ID** | `DonorShoutout` |
| **Duration** | ~5 seconds (150 frames at 30fps) |
| **Resolution** | 1920x1080 |
| **Display** | Lower third |
| **Output** | `/output/videos/shoutout-{donor}-{timestamp}.mp4` |

**Description:**
An animated lower-third banner for large donations that deserve extra visual flair beyond the standard CSS overlay alert. Reserved for donations above a configurable threshold.

**Input Props (Zod schema):**

```typescript
{
  donorName: z.string(),
  amount: z.number(),
  message: z.string().optional(),      // donor's optional message
  tier: z.enum(['gold', 'platinum', 'diamond']),  // visual treatment level
  brandColors: z.object({
    primary: z.string(),
    secondary: z.string(),
    accent: z.string(),
  }),
}
```

**Animation Sequence:**

| Frame Range | Action |
|-------------|--------|
| 0--20 | Lower-third bar slides in from left with a subtle bounce |
| 20--40 | Donor name and amount text fade in with a typewriter or scale-up effect |
| 40--60 | If message present: message text fades in below the name |
| 60--110 | Hold; subtle glow or shimmer on the amount based on tier |
| 110--150 | Bar slides out to the right |

**Tier Visual Treatment:**

| Tier | Threshold (example) | Visual |
|------|---------------------|--------|
| Gold | $50+ | Gold accent border, standard confetti |
| Platinum | $100+ | Platinum shimmer, expanded bar height |
| Diamond | $250+ | Full particle burst, pulsing glow, widest bar |

---

### 5.4 Intro Video

| Property | Value |
|----------|-------|
| **ID** | `IntroVideo` |
| **Duration** | 10--15 seconds (300--450 frames at 30fps) |
| **Resolution** | 1920x1080 |
| **Display** | Full screen |
| **Output** | `/output/videos/intro.mp4` |

**Description:**
A pre-rendered opening video for the stream. Played once at the start. Only needed if the user does not already have an intro MP4 from another source.

**Input Props (Zod schema):**

```typescript
{
  eventName: z.string(),               // "Shooters Shoot"
  eventDate: z.string(),               // "March 28, 2026"
  tagline: z.string().optional(),      // "Every dollar counts"
  sponsorLogos: z.array(z.string()),   // paths relative to /assets/
  brandColors: z.object({
    primary: z.string(),
    secondary: z.string(),
    accent: z.string(),
  }),
}
```

**Animation Sequence:**

| Frame Range | Action |
|-------------|--------|
| 0--30 | Black to brand-color gradient wipe |
| 30--90 | Event logo / name scales in with spring physics; tagline fades in below |
| 90--150 | Date and time text animate in |
| 150--300 | Sponsor logos appear in a staggered row; each fades and scales in |
| 300--360 | All elements hold |
| 360--420 | Fade to transparent or fade to stream scene |

This composition is rendered once before the event and reviewed. It is not rendered during the live stream.

---

### 5.5 Outro Video

| Property | Value |
|----------|-------|
| **ID** | `OutroVideo` |
| **Duration** | 10--15 seconds (300--450 frames at 30fps) |
| **Resolution** | 1920x1080 |
| **Display** | Full screen |
| **Output** | `/output/videos/outro.mp4` |

**Description:**
A closing video rendered during the stream with the final fundraising numbers. Played at the end of the broadcast. Because it uses live data (final total, top donors), it must be rendered during the stream -- but since it plays at the very end, there is ample time for the render to complete.

**Input Props (Zod schema):**

```typescript
{
  eventName: z.string(),
  finalTotal: z.number(),
  goalAmount: z.number(),
  goalReached: z.boolean(),
  topDonors: z.array(z.object({
    name: z.string(),
    amount: z.number(),
  })).max(10),
  totalDonors: z.number(),
  streamDuration: z.string(),          // "4h 32m"
  sponsorLogos: z.array(z.string()),
  thankYouMessage: z.string().optional(),
  brandColors: z.object({
    primary: z.string(),
    secondary: z.string(),
    accent: z.string(),
  }),
}
```

**Animation Sequence:**

| Frame Range | Action |
|-------------|--------|
| 0--30 | "Thank You" text fades in large, centered |
| 30--90 | Final total counts up with emphasis animation; if goal reached, confetti burst |
| 90--180 | Top donors scroll or stagger in |
| 180--270 | Total donor count and stream duration animate in |
| 270--360 | Sponsor logos appear in a row |
| 360--420 | Fade to black or brand color with closing message |

---

## Design-to-Remotion Pipeline

This is the architectural core of the Remotion App's relationship to the rest of the system.

### Principle: Design First, Animate Later

```
 Phase 1 (Design Harness)          Phase 2 (Remotion App)
 ===========================       ===========================
 @shootersshoot/                   @shootersshoot/
   overlay-components/               remotion-app/
     <MilestoneOverlay />    ------>   <MilestoneCelebration />
     <DonorAlert />          ------>   <DonorShoutout />
     <SummaryCard />         ------>   <FundraisingHighlight />
     <EventBranding />       ------>   <IntroVideo />, <OutroVideo />
 ===========================       ===========================
   Pure React + CSS                  Remotion wraps + animates
   Props in, JSX out                 useCurrentFrame(), interpolate()
   No animation logic                spring(), <Sequence>
   Hot-reload in harness             Preview in Remotion Studio
```

### How It Works

1. **Overlay components are pure React.** They accept props, return JSX, and use CSS for styling. They contain zero animation logic and zero Remotion imports. They render correctly in any React environment: the Design Harness, a unit test, a browser source, or a Remotion composition.

2. **Remotion compositions import overlay components.** A composition like `<MilestoneCelebration>` imports `<MilestoneOverlay>` and renders it inside a Remotion `<AbsoluteFill>`. The composition owns all animation: it reads the current frame via `useCurrentFrame()`, calculates interpolated values, and passes them as style props or CSS custom properties to the overlay component.

3. **Animation is additive.** The overlay component's static design is always preserved. Remotion adds opacity, transform, scale, and position changes on top. The overlay component does not need to know it is being animated.

4. **Shared dependency, not a copy.** The `@shootersshoot/overlay-components` package is installed as a workspace dependency. There is one copy of the component code. If a designer changes the background color of `<MilestoneOverlay>` in the Design Harness and that change is committed, the Remotion composition will reflect it on the next render without any additional work.

### Component Contract

Overlay components must adhere to a contract to remain compatible with both the Design Harness and Remotion:

- Accept all visual configuration via props (no internal state for appearance)
- Use a single root `<div>` with a stable `className` or `data-testid` for targeting
- Do not use `position: fixed` or `position: absolute` relative to the viewport (Remotion controls the coordinate space)
- Do not use CSS animations with `animation-fill-mode: forwards` that could conflict with Remotion's frame-based overrides
- Expose a `style` prop pass-through on the root element so Remotion can inject `opacity`, `transform`, etc.

### Escape Hatch

If a composition needs visual elements that do not exist in the overlay component library (e.g., confetti particles, animated backgrounds), those are implemented directly in the Remotion composition as Remotion-specific components. They live in the Remotion app package, not in the shared overlay-components package.

---

## Render Pipeline

### Rendering Model

Remotion rendering is **not real-time**. Each frame is rendered as a headless browser screenshot, and frames are stitched into an MP4 via FFmpeg. A 5-second composition (150 frames) typically takes 10--30 seconds to render depending on hardware and composition complexity.

### Output Directory

All rendered files write to:

```
/output/videos/
```

This directory is created at application startup if it does not exist. It is excluded from version control (`.gitignore`).

### Filename Conventions

| Composition | Filename Pattern | Example |
|-------------|-----------------|---------|
| Milestone Celebration | `milestone-{n}.mp4` | `milestone-3.mp4` |
| Fundraising Highlight | `highlight-{ISO-timestamp}.mp4` | `highlight-2026-03-28T19-30-00.mp4` |
| Donor Shoutout | `shoutout-{sanitized-name}-{timestamp}.mp4` | `shoutout-jane-doe-2026-03-28T20-15-00.mp4` |
| Intro Video | `intro.mp4` | `intro.mp4` |
| Outro Video | `outro.mp4` | `outro.mp4` |

Names are sanitized: lowercase, spaces replaced with hyphens, special characters removed.

### Render Methods

**1. CLI (development & pre-production):**

```bash
npx remotion render MilestoneCelebration /output/videos/milestone-1.mp4 \
  --props='{"milestoneNumber":1,"milestoneAmount":1000,...}'
```

**2. Programmatic API (live production):**

```typescript
import { renderMedia, selectComposition } from "@remotion/renderer";

const composition = await selectComposition({
  serveUrl: bundleLocation,
  id: "MilestoneCelebration",
  inputProps: { milestoneNumber: 1, milestoneAmount: 1000, ... },
});

await renderMedia({
  composition,
  serveUrl: bundleLocation,
  codec: "h264",
  outputLocation: `/output/videos/milestone-1.mp4`,
});
```

**3. Express API trigger (live production):**

The Express server exposes an endpoint that triggers a render via the programmatic API. See the Integration with Express API section.

### Render Settings

| Setting | Value | Rationale |
|---------|-------|-----------|
| Codec | H.264 | Universal compatibility with OBS media sources |
| Resolution | 1920x1080 | Standard broadcast HD |
| FPS | 30 | Matches OBS canvas FPS |
| CRF | 18 | High quality, reasonable file size |
| Pixel format | yuv420p | Required for broad player compatibility |
| Audio | None (silent) | Overlays do not include audio; stream audio is handled by OBS |

### Concurrency

Only one render should run at a time during the live stream. Concurrent renders compete for CPU and memory, increasing render time unpredictably. The Express API maintains a render queue (simple in-memory FIFO) and processes jobs sequentially.

---

## Integration with Express API

The Express API server (defined in a separate PRD) is the central coordination layer of the live stream system. It communicates with the Remotion App to trigger renders and track their status.

### Render Endpoint

```
POST /api/render
```

**Request Body:**

```json
{
  "compositionId": "MilestoneCelebration",
  "inputProps": {
    "milestoneNumber": 3,
    "milestoneAmount": 2500,
    "totalRaised": 2537,
    "nextMilestoneAmount": 5000,
    "eventName": "Shooters Shoot",
    "brandColors": {
      "primary": "#FF6B35",
      "secondary": "#1A1A2E",
      "accent": "#FFD700"
    }
  }
}
```

**Response (immediate, render started):**

```json
{
  "jobId": "render-abc123",
  "status": "queued",
  "estimatedDuration": 20
}
```

### Render Status Endpoint

```
GET /api/render/:jobId
```

**Response:**

```json
{
  "jobId": "render-abc123",
  "status": "complete",
  "outputPath": "/output/videos/milestone-3.mp4",
  "durationMs": 18432,
  "startedAt": "2026-03-28T19:45:00.000Z",
  "completedAt": "2026-03-28T19:45:18.432Z"
}
```

**Status Values:** `queued` | `rendering` | `complete` | `failed`

### Milestone Detection Flow

```
1. Donation webhook arrives at Express API
2. Express updates running total in state
3. Express checks: did we cross a milestone threshold?
4. If yes:
   a. Immediately trigger the CSS overlay milestone animation (real-time, via WebSocket to overlay app)
   b. Simultaneously POST to /api/render with MilestoneCelebration props
   c. Render completes (~15-30 seconds later)
   d. Express tells OBS (via obs-websocket) to set the media source file path and play it
   e. Streamer can replay the celebration video or use it in a highlight reel
```

### Dual-Path Strategy

The CSS overlay fires **immediately** when a milestone is hit (zero latency). The Remotion render produces a higher-fidelity version **seconds later**. This means:

- Viewers see an instant celebration (CSS overlay)
- The streamer can optionally play the polished Remotion version afterward as a "replay"
- The Remotion MP4 is available for the post-stream highlight reel regardless

**Default: pre-rendered only during the live stream.** By default, Remotion renders are disabled during the live stream to avoid CPU contention. The dual-path strategy uses CSS animations for real-time overlays. Remotion live rendering should only be enabled after successful load testing on the production machine.

### Error Handling

| Scenario | Behavior |
|----------|----------|
| Render fails (FFmpeg error, OOM) | Log error, mark job as `failed`, do not retry automatically. The CSS overlay already handled the moment. |
| Render takes > 60 seconds | Log a warning. Do not kill the process -- it may still complete. |
| Express server restarts mid-render | The child process is orphaned and will complete on its own. On restart, Express scans `/output/videos/` for any new files. |
| Queue backs up (>3 pending jobs) | Log a warning. Consider skipping lower-priority renders (highlights) in favor of milestones. |

---

## Asset Management

### Shared Assets Directory

```
/assets/
  logos/
    event-logo.png
    event-logo.svg
    sponsor-{name}.png
  fonts/
    {brand-font}.woff2
    {brand-font}.ttf
  brand/
    brand-config.json       # colors, font names, sizing tokens
```

This directory is shared with the Design Harness. Both apps reference the same files. In the Nx monorepo workspace, this is either a shared package or a symlinked directory.

### Brand Config

`brand-config.json` is the single source of truth for visual identity:

```json
{
  "eventName": "Shooters Shoot",
  "colors": {
    "primary": "#FF6B35",
    "secondary": "#1A1A2E",
    "accent": "#FFD700",
    "background": "#0D0D1A",
    "text": "#FFFFFF"
  },
  "fonts": {
    "heading": "MonumentExtended",
    "body": "Inter"
  },
  "logo": "logos/event-logo.svg"
}
```

### Remotion staticFile()

In Remotion, assets that are not imported via JavaScript modules must be loaded via `staticFile()`:

```typescript
import { staticFile } from "remotion";

const logoSrc = staticFile("logos/event-logo.svg");
```

The Remotion project's `public/` directory should symlink to (or copy from) the shared `/assets/` directory. A build script or workspace configuration handles this so the assets are available to both the Design Harness and Remotion Studio.

### Font Loading

Custom fonts are loaded via a `@font-face` declaration in a shared CSS file or via Remotion's `<FontFace>` component. Fonts must be loaded before the first frame renders to avoid FOUT (flash of unstyled text). Remotion handles this automatically when fonts are declared in the composition's root component.

---

## Preview & Development

### Remotion Studio

Remotion Studio is the primary development environment for compositions. It provides:

- **Live preview** of any composition with adjustable playback
- **Props editor** in the sidebar for tweaking input props without code changes
- **Timeline** showing frame-by-frame progression
- **Render button** for one-click MP4 export

Start it with:

```bash
npx remotion studio --port 4400
```

URL: `http://localhost:4400` (port 4400 is allocated to Remotion Studio per PRD-0 port assignments)

### Remotion Player (In-Browser)

For embedding a preview in the remote control dashboard or admin UI:

```typescript
import { Player } from "@remotion/player";

<Player
  component={MilestoneCelebration}
  inputProps={props}
  durationInFrames={150}
  fps={30}
  compositionWidth={1920}
  compositionHeight={1080}
  style={{ width: 640, height: 360 }}
  controls
/>
```

This renders in real time in the browser (no MP4 encode) and is useful for previewing what a render will look like before triggering it.

### Development Workflow

```
1. Design overlay component in Design Harness (Phase 1)
2. Approve static design
3. Create Remotion composition that imports the overlay component
4. Add animation sequences using useCurrentFrame(), interpolate(), spring()
5. Preview in Remotion Studio -- iterate on timing and easing
6. Render to MP4 via CLI
7. Review MP4 -- iterate if needed
8. Integrate with Express API render endpoint
9. Test end-to-end: trigger event -> render -> OBS playback
```

### Hot Reload

Remotion Studio supports hot module replacement. Changes to overlay components or animation code are reflected in the preview without a full page reload. Changes to input props via the Studio sidebar are instant.

---

## Performance Considerations

### Render Time Budget

| Composition | Target Render Time | Priority |
|-------------|-------------------|----------|
| Milestone Celebration | < 30 seconds | Highest (live event moment) |
| Donor Shoutout | < 20 seconds | High (live event moment) |
| Fundraising Highlight | < 45 seconds | Medium (periodic, can wait) |
| Intro Video | < 2 minutes | Low (pre-rendered) |
| Outro Video | < 2 minutes | Low (rendered during wrap-up) |

### Optimization Strategies

1. **Minimize DOM complexity per frame.** Remotion screenshots each frame as a headless browser page. Fewer DOM nodes = faster screenshots. Overlay components should not render unnecessary wrapper divs.

2. **Avoid heavy CSS filters during render.** `blur()`, `drop-shadow()` with large radii, and complex `backdrop-filter` values slow down frame rendering. Use them sparingly or only on frames where they are visible.

3. **Pre-bundle the Remotion app.** Use `bundle()` from `@remotion/bundler` at server startup rather than on each render request. The bundle is reused across all renders.

4. **Use `concurrency` wisely.** Remotion's `renderMedia` accepts a `concurrency` parameter controlling how many frames render in parallel. Higher values use more RAM. For a live stream machine, test with `concurrency: 2` and increase only if render times are too slow and RAM allows.

5. **Deterministic confetti.** Confetti particles must use a seeded random number generator so that re-renders produce identical output. This avoids surprises when re-rendering a milestone celebration with the same props.

6. **Keep compositions short.** Every additional second adds 30 frames. A 5-second composition at 30fps is 150 frames; a 15-second one is 450. Prefer concise, impactful compositions.

7. **Disk space management.** The Express API should enforce a maximum of 50 rendered files in `/output/videos/`. When the limit is reached, the oldest fundraising highlight videos are deleted (milestone videos are preserved). This prevents disk space exhaustion during long streams.

### Hardware Requirements

The production machine running the stream must handle both OBS encoding and Remotion rendering. Recommended:

- CPU: 8+ cores (Remotion benefits from parallelism)
- RAM: 16GB+ (OBS uses ~2-4GB, Remotion's headless browsers use ~2-4GB, OS and other services use the rest)
- GPU: Not required for Remotion (CPU rendering), but needed for OBS's hardware encoder
- Storage: SSD for `/output/videos/` (fast writes reduce render time)

### Fallback: Skip Remotion During Stream

If the production machine cannot handle simultaneous OBS encoding and Remotion rendering without frame drops in the stream:

1. Disable live Remotion rendering entirely
2. Rely on CSS overlay animations for all live moments
3. Use Remotion only for pre-produced assets (intro, outro) rendered before the stream starts
4. Render milestone celebration and highlight videos **after** the stream for the highlight reel

This is a valid configuration. The system is designed to work with or without live Remotion rendering.

---

## Tech Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Video framework | Remotion | 4.x (latest stable) | Composition definition, rendering, Studio |
| React | React | 18.x or 19.x (match overlay-components) | Component rendering |
| Bundler | @remotion/bundler (Webpack) | Matches Remotion version | Bundle compositions for rendering |
| Renderer | @remotion/renderer | Matches Remotion version | Programmatic MP4 rendering |
| Player | @remotion/player | Matches Remotion version | In-browser preview |
| Schema validation | Zod | 3.x | Input prop validation for compositions |
| Video encoder | FFmpeg | 6.x+ (bundled by Remotion) | Frame stitching into MP4 |
| Animation utilities | Remotion built-ins | -- | `interpolate()`, `spring()`, `Sequence`, `useCurrentFrame()` |
| Particle effects | Custom or react-confetti (adapted) | -- | Confetti in milestone celebrations |
| Type safety | TypeScript | 5.x | All composition and pipeline code |
| Monorepo tool | Nx | 20.x | Task orchestration, dependency graph, caching |
| Package manager | npm (workspaces) | 10.x | Dependency management |

### Package Structure (within Nx monorepo)

```
apps/
  remotion/
    src/
      compositions/
        MilestoneCelebration.tsx
        FundraisingHighlight.tsx
        DonorShoutout.tsx
        IntroVideo.tsx
        OutroVideo.tsx
      Root.tsx                    # registers all compositions
      animations/
        confetti.tsx              # Remotion-specific particle system
        transitions.ts            # shared interpolation helpers
        springs.ts                # shared spring configs
    remotion.config.ts
    package.json
    tsconfig.json
  api/                            # Express API -- triggers renders via apps/remotion
libs/
  overlay-components/             # @shootersshoot/overlay-components -- imported by apps/remotion
```

---

## Acceptance Criteria

### Composition Rendering

- [ ] **AC-1:** `npx remotion render MilestoneCelebration` produces a valid MP4 file at `/output/videos/milestone-{n}.mp4` that plays correctly in VLC and OBS media source.
- [ ] **AC-2:** `npx remotion render FundraisingHighlight` produces a valid MP4 with animated data visualization showing total raised, top donors, and progress toward goal.
- [ ] **AC-3:** `npx remotion render DonorShoutout` produces a valid MP4 with a lower-third animation that does not obscure more than the bottom 25% of the frame.
- [ ] **AC-4:** `npx remotion render IntroVideo` produces a valid MP4 with event branding, date, and sponsor logos.
- [ ] **AC-5:** `npx remotion render OutroVideo` produces a valid MP4 with final fundraising totals and sponsor acknowledgment.

### Design Pipeline

- [ ] **AC-6:** Every Remotion composition imports at least one component from `@shootersshoot/overlay-components`. No visual design code is duplicated in the Remotion app.
- [ ] **AC-7:** Changing a color value in the overlay component and re-rendering the Remotion composition produces a video reflecting the new color without any changes to Remotion code.
- [ ] **AC-8:** Overlay components render correctly in both the Design Harness and Remotion Studio from the same source code.

### Render Pipeline

- [ ] **AC-9:** The Express API's `POST /api/render` endpoint accepts a composition ID and input props, triggers a render, and returns a job ID within 500ms.
- [ ] **AC-10:** The Express API's `GET /api/render/:jobId` endpoint returns accurate status (`queued`, `rendering`, `complete`, `failed`) and the output file path on completion.
- [ ] **AC-11:** Milestone Celebration renders complete in under 30 seconds on the target production hardware.
- [ ] **AC-12:** Rendered MP4 files conform to the filename conventions specified in the Render Pipeline section.
- [ ] **AC-13:** Only one render executes at a time; additional requests are queued and processed sequentially.

### Integration

- [ ] **AC-14:** When a milestone is hit during the live stream, the CSS overlay animation fires immediately (< 1 second) AND the Remotion render is triggered in the background.
- [ ] **AC-15:** The rendered milestone MP4 can be played in OBS via media source without manual file path configuration (Express API updates the source path programmatically via obs-websocket).
- [ ] **AC-16:** If Remotion rendering fails, the live stream is unaffected -- the CSS overlay already handled the visual feedback.

### Preview & Development

- [ ] **AC-17:** `npx remotion studio` starts successfully and displays all five compositions in the sidebar with editable props.
- [ ] **AC-18:** The Remotion Player component can be embedded in a React page and previews any composition with supplied props without triggering a file render.

### Asset Management

- [ ] **AC-19:** Brand colors, fonts, and logos defined in `brand-config.json` are used consistently across all compositions.
- [ ] **AC-20:** Custom fonts render correctly in all compositions (no fallback font visible in rendered MP4s).

---

*End of PRD 5 -- Remotion App*
