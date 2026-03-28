# PRD-4: Overlay App

**Product**: Shooters Shoot -- Live Stream Fundraising Control System
**Component**: Overlay App (Dynamic Browser Sources for OBS)
**Status**: Draft
**Date**: 2026-03-28

---

## 1. Overview

The Overlay App is a lightweight React application that serves dynamic browser-source pages to OBS Studio for the "Shooters Shoot" one-time fundraising live stream. Each route renders a transparent 1920x1080 canvas that OBS loads as an independent Browser Source, layered on top of camera feeds and static content.

All dynamic data -- donations, Q&A questions, announcements, fundraising progress, and milestone celebrations -- flows from the Express API over a single WebSocket connection per overlay instance. The overlays are pure display surfaces: they hold minimal local state, render what the server tells them to render, and animate in/out on command.

Static overlays (logos, break screens, sponsor cards) are **not** part of this app. Those are PNG files managed through the watched folder system defined elsewhere. This PRD covers only the six dynamic overlay routes and the infrastructure that supports them.

### Why a Separate App

OBS Browser Sources are isolated Chromium instances. Each one loads a URL independently. By giving every overlay its own route, we get:

- **Isolation** -- a crash or error in one overlay cannot affect another.
- **Independent layering** -- the operator stacks overlays in OBS's scene hierarchy and can show/hide them per-scene without application logic.
- **Minimal resource usage** -- each page loads only the code it needs.

---

## 2. Goals

| # | Goal | Measure |
|---|------|---------|
| G1 | Real-time overlay updates with no perceptible lag | Data-to-render < 200ms over localhost WebSocket |
| G2 | Rock-solid stability for a multi-hour live stream | Zero unrecoverable failures; graceful reconnect on WebSocket drop |
| G3 | Transparent, compositable canvases | Every route renders correctly in OBS Browser Source with no background bleed, no scrollbars, no overflow |
| G4 | Smooth, broadcast-quality animations | All entrance/exit animations run at 60fps in OBS Chromium; no jank, no layout thrashing |
| G5 | Operator-friendly show/hide control | All lower-thirds and full-screen overlays respond to push/dismiss commands within one animation frame |
| G6 | Resilient to network hiccups | Overlays auto-reconnect, request state refresh, and never display stale data |
| G7 | Fast development iteration | Vite dev server starts in < 2 seconds; hot-reload works for styling and component changes |

---

## 3. Overlay Catalog

Six overlay routes, organized into two spatial categories: **lower-third** (positioned at the bottom ~20% of the frame) and **fullscreen** (covering the entire 1920x1080 canvas).

### 3.1 Lower-Third: Q&A Question Display

**Route**: `/overlay/lower-third/qa`
**Trigger**: `overlay:push { type: "qa", data }` / `overlay:dismiss { type: "qa" }`

| Property | Value |
|----------|-------|
| Position | Bottom-left, 80px from bottom edge, 60px from left edge |
| Width | ~1200px max (text wraps if needed, max 3 lines) |
| Height | Dynamic, ~120-200px depending on text length |
| Background | Semi-transparent dark panel (rgba(0,0,0,0.75)), rounded corners (12px) |
| Typography | Question text: 36px, white, semi-bold. Asker name: 24px, accent color, regular weight |
| Layout | Accent-colored left border (4px). Asker name on first line with "asks:" label. Question text below, larger |

**Wireframe Description**:
```
+--1920x1080 transparent canvas----------------------------+
|                                                          |
|                                                          |
|                                                          |
|                                                          |
|  +-- dark panel, rounded, left accent border ----------+ |
|  | [accent] Sarah M. asks:                             | |
|  | "What inspired you to start this fundraiser?"       | |
|  +-----------------------------------------------------+ |
|                                                          |
+----------------------------------------------------------+
```

**Animation**: Slides in from left (-100% translateX to 0) over 400ms ease-out. Holds until dismissed. Slides out to left (0 to -100% translateX) over 300ms ease-in.

---

### 3.2 Lower-Third: Announcement Display

**Route**: `/overlay/lower-third/announcement`
**Trigger**: `overlay:push { type: "announcement", data }` / `overlay:dismiss { type: "announcement" }`

| Property | Value |
|----------|-------|
| Position | Bottom-center, 80px from bottom edge, horizontally centered |
| Width | ~1400px max |
| Height | Dynamic, ~100-160px |
| Background | Semi-transparent branded panel (rgba(primary-color, 0.85)), rounded corners (12px) |
| Typography | Announcement text: 40px, white, bold. Optional subtitle: 28px, white, regular |
| Layout | Centered text, optional icon/emoji prefix |

**Wireframe Description**:
```
+--1920x1080 transparent canvas----------------------------+
|                                                          |
|                                                          |
|                                                          |
|                                                          |
|                                                          |
|     +-- branded panel, centered, rounded --------+       |
|     |     We just hit $500! Keep it going!       |       |
|     +--------------------------------------------+       |
|                                                          |
+----------------------------------------------------------+
```

**Animation**: Slides up from bottom (translateY 100% to 0) over 400ms ease-out. Holds until dismissed. Slides down (translateY 0 to 100%) over 300ms ease-in.

---

### 3.3 Lower-Third: Donation Ticker

**Route**: `/overlay/lower-third/donation`
**Trigger**: `donation:new { name, amount }` (auto-shows on receipt, auto-hides after hold duration)

| Property | Value |
|----------|-------|
| Position | Bottom-right, 80px from bottom edge, 60px from right edge |
| Width | ~600px max |
| Height | ~100px |
| Background | Semi-transparent dark panel with subtle gradient border or glow |
| Typography | Donor name: 28px, white, semi-bold. Amount: 36px, accent/green color, bold |
| Layout | Dollar amount on left (large), donor name on right. Compact single-line |
| Auto-dismiss | 7 seconds default (configurable 5-10s via data payload) |

**Wireframe Description**:
```
+--1920x1080 transparent canvas----------------------------+
|                                                          |
|                                                          |
|                                                          |
|                                                          |
|                                                          |
|                                                          |
|                    +-- dark panel, right-aligned ------+  |
|                    |  $25  ·  John D.                  |  |
|                    +-----------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

**Animation**: Slides in from right (translateX 100% to 0) over 350ms ease-out. Holds for 7 seconds. Slides out right (translateX 0 to 100%) over 300ms ease-in. If a new donation arrives while one is showing, the current one exits immediately and the new one enters after a 150ms gap.

**Queue Behavior**: Donations queue up. If multiple arrive in rapid succession, each shows for a minimum of 3 seconds before yielding to the next. The queue drains FIFO. If the queue exceeds 5 items, intermediate items collapse to 2-second holds to catch up.

---

### 3.4 Lower-Third: Fundraising Progress Bar

**Route**: `/overlay/lower-third/fundraising`
**Trigger**: `donation:state { total, count, timeRemaining, goal }` (persistent -- always visible when active)

| Property | Value |
|----------|-------|
| Position | Bottom of canvas, full width with 40px horizontal padding, 20px from bottom edge |
| Width | 1840px (1920 - 2 * 40px padding) |
| Height | ~80px |
| Background | Semi-transparent dark bar (rgba(0,0,0,0.6)), rounded corners (8px) |
| Progress fill | Accent/brand gradient, left-to-right, rounded left corners |
| Typography | Current total: 32px, white, bold, left side. Goal: 28px, white, regular, right side. Time remaining: 24px, white, center-right. Donation count: 20px, muted white, below total |
| Layout | Full-width bar with internal progress fill. Text overlaid |

**Wireframe Description**:
```
+--1920x1080 transparent canvas----------------------------+
|                                                          |
|                                                          |
|                                                          |
|                                                          |
|                                                          |
|                                                          |
|                                                          |
| +-- full-width dark bar, progress fill inside ---------+ |
| | $1,250 raised        2:15:30 remaining    Goal $5000 | |
| | [====gradient fill========>                         ] | |
| | 47 donations                                         | |
| +----- bottom edge, 20px margin ----------------------+ |
+----------------------------------------------------------+
```

**Animation**: The progress fill width animates smoothly via CSS transition (600ms ease-in-out) whenever the total changes. The dollar amount uses a counting animation (incrementing digits over 400ms). Time remaining counts down live via a local `setInterval` synchronized to the server's `timeRemaining` value on each state update.

**Visibility**: Controlled by `overlay:push { type: "fundraising" }` and `overlay:dismiss { type: "fundraising" }`. While active, it continuously updates from `donation:state` events.

---

### 3.5 Fullscreen: Milestone Celebration

**Route**: `/overlay/fullscreen/milestone`
**Trigger**: `donation:milestone { total, milestone, milestoneNumber }`

| Property | Value |
|----------|-------|
| Position | Centered on 1920x1080 canvas |
| Coverage | Full 1920x1080 -- semi-transparent dark backdrop with centered content |
| Center content | Milestone number badge (large circle, 200px diameter), amount text, congratulatory message |
| Particle effects | CSS-based confetti/sparkle particles (30-50 elements, randomized positions, colors, fall speed) |
| Auto-dismiss | 5 seconds, then fades out over 500ms |

**Wireframe Description**:
```
+--1920x1080 transparent canvas----------------------------+
|  *  .    *       .   *        *    .       *             |
|       .      *           .        *    .       *    .    |
|    *     .        *   .       *        .    *            |
|                 +-------------------+                    |
|          .      |  MILESTONE #5    |     .   *           |
|     *           |    [ * $500 * ]  |           .         |
|        .        |  You're amazing! |  *                  |
|                 +-------------------+        .           |
|   *        .         *       .        *           .      |
|        *        .        *       .         *             |
+----------------------------------------------------------+
```

**Animation Sequence**:
1. **0ms**: Backdrop fades in (opacity 0 to 0.7, 200ms).
2. **200ms**: Center badge scales in (scale 0 to 1, 400ms, spring easing via Framer Motion).
3. **300ms**: Confetti particles spawn, animate downward with rotation over 3 seconds.
4. **600ms**: Amount text and congratulatory message fade in (200ms).
5. **4500ms**: Everything fades out together (500ms).
6. **5000ms**: Overlay clears, returns to transparent idle state.

---

### 3.6 Fullscreen: General Alert

**Route**: `/overlay/fullscreen/alert`
**Trigger**: `overlay:push { type: "alert", data }` / `overlay:dismiss { type: "alert" }` (also supports `data.autoDismiss` in seconds)

| Property | Value |
|----------|-------|
| Position | Centered on 1920x1080 canvas |
| Coverage | Full 1920x1080 |
| Content | Alert text (large, centered), optional subtitle, type-based styling |
| Types | `info` (blue accent), `success` (green accent), `warning` (amber accent), `hype` (brand gradient + glow) |

**Wireframe Description**:
```
+--1920x1080 transparent canvas----------------------------+
|                                                          |
|                                                          |
|                                                          |
|           +------------------------------+               |
|           |    [icon based on type]      |               |
|           |                              |               |
|           |   MATCHING DONATIONS NOW     |               |
|           |   DOUBLED FOR 10 MINUTES!    |               |
|           |                              |               |
|           +------------------------------+               |
|                                                          |
|                                                          |
+----------------------------------------------------------+
```

**Animation**: Center card scales in from 0.8 to 1.0 with opacity 0 to 1 (300ms, ease-out). If auto-dismiss is set, fades out at the specified time. Otherwise holds until `overlay:dismiss` is received.

---

## 4. Route Architecture

```
overlay-app/
  src/
    main.tsx                    # React entry, router setup
    routes/
      lower-third/
        QaOverlay.tsx           # /overlay/lower-third/qa
        AnnouncementOverlay.tsx # /overlay/lower-third/announcement
        DonationOverlay.tsx     # /overlay/lower-third/donation
        FundraisingOverlay.tsx  # /overlay/lower-third/fundraising
      fullscreen/
        MilestoneOverlay.tsx    # /overlay/fullscreen/milestone
        AlertOverlay.tsx        # /overlay/fullscreen/alert
    hooks/
      useOverlaySocket.ts       # WebSocket connection + reconnect logic
      useOverlayState.ts        # State management per overlay type
      useAnimationQueue.ts      # Queue management for donation ticker
      useCountdown.ts           # Local countdown timer for time remaining
      useCountUp.ts             # Animated number counting
    components/                 # Imported from @shootersshoot/overlay-components
    styles/
      global.css                # Base transparent canvas styles
      animations.css            # Shared keyframe definitions
      fonts.css                 # @font-face declarations (embedded)
    lib/
      socket.ts                 # WebSocket singleton, event parsing, reconnect
      constants.ts              # Timing, sizing, z-index constants
  public/
    fonts/                      # Self-hosted font files (woff2)
  index.html                    # Vite entry HTML
  vite.config.ts                # Vite configuration
  package.json
  tsconfig.json
```

### Route Definitions (React Router)

Each route renders a single overlay component inside a `<Canvas>` wrapper that enforces the 1920x1080 transparent viewport:

```
/overlay/lower-third/qa          -> <Canvas><QaOverlay /></Canvas>
/overlay/lower-third/announcement -> <Canvas><AnnouncementOverlay /></Canvas>
/overlay/lower-third/donation    -> <Canvas><DonationOverlay /></Canvas>
/overlay/lower-third/fundraising -> <Canvas><FundraisingOverlay /></Canvas>
/overlay/fullscreen/milestone    -> <Canvas><MilestoneOverlay /></Canvas>
/overlay/fullscreen/alert        -> <Canvas><AlertOverlay /></Canvas>
```

The `<Canvas>` component:
- Sets `width: 1920px; height: 1080px; position: relative; overflow: hidden; background: transparent;`
- Applies global font loading
- Mounts the `useOverlaySocket` hook to establish the WebSocket connection
- Provides socket context to children

---

## 5. WebSocket Protocol

### 5.1 Connection

Each overlay page connects to the Express API WebSocket endpoint on mount:

```
ws://localhost:<PORT>/ws/overlay
```

On connection, the client sends a registration message:

```json
{
  "type": "overlay:register",
  "overlayType": "lower-third/qa"
}
```

The server may respond with current state (for persistent overlays like the progress bar):

```json
{
  "type": "overlay:state",
  "overlayType": "lower-third/fundraising",
  "data": {
    "total": 1250,
    "count": 47,
    "timeRemaining": 8130,
    "goal": 5000,
    "visible": true
  }
}
```

### 5.2 Server-to-Client Events

| Event | Payload | Target Overlays | Description |
|-------|---------|-----------------|-------------|
| `overlay:push` | `{ type: string, data: object }` | Matching `type` | Show overlay with given data |
| `overlay:dismiss` | `{ type: string }` | Matching `type` | Hide overlay (trigger exit animation) |
| `overlay:update` | `{ type: string, data: object }` | Matching `type` | Update data without re-triggering entrance animation |
| `donation:new` | `{ name: string, amount: number, id: string }` | `lower-third/donation` | New donation received; show ticker |
| `donation:milestone` | `{ total: number, milestone: number, milestoneNumber: number }` | `fullscreen/milestone` | $100 boundary crossed; trigger celebration |
| `donation:state` | `{ total: number, count: number, timeRemaining: number, goal: number }` | `lower-third/fundraising` | Updated fundraising state; update progress bar |

### 5.3 Client-to-Server Events

| Event | Payload | Description |
|-------|---------|-------------|
| `overlay:register` | `{ overlayType: string }` | Identify which overlay this client is |
| `overlay:ready` | `{ overlayType: string }` | Overlay has finished animating in and is visible |
| `overlay:dismissed` | `{ overlayType: string }` | Overlay has finished exit animation and is hidden |
| `overlay:requestState` | `{ overlayType: string }` | Request full state (used on reconnect) |

### 5.4 Reconnection Protocol

1. On WebSocket close/error, wait 1 second, then attempt reconnect.
2. Use exponential backoff: 1s, 2s, 4s, 8s, max 15s.
3. On successful reconnect, send `overlay:register` followed by `overlay:requestState`.
4. While disconnected, hide all overlay content (do not show stale data).
5. On state restoration after reconnect, skip entrance animations for already-visible persistent overlays -- just snap to current state.

---

## 6. Animation System

### 6.1 Technology Choices

| Concern | Tool | Rationale |
|---------|------|-----------|
| Lower-third slide in/out | CSS transitions + classes | Lightweight, GPU-accelerated, no JS overhead |
| Progress bar fill | CSS `transition: width 600ms ease-in-out` | Smooth, no layout thrash (width on a positioned element) |
| Number counting | `requestAnimationFrame` loop in `useCountUp` hook | Smooth digit animation without DOM churn |
| Milestone celebration | Framer Motion (`motion.div`) | Spring physics for the badge scale-in; orchestrated sequence via `variants` |
| Confetti particles | CSS `@keyframes` on absolutely-positioned divs | 30-50 lightweight elements; no canvas/WebGL overhead; GPU-composited via `transform` and `opacity` |
| Donation ticker queue | CSS transitions triggered by React state | Queue logic in JS, animations in CSS |

### 6.2 Animation Constants

```typescript
const ANIMATION = {
  lowerThird: {
    enterDuration: 400,   // ms
    exitDuration: 300,     // ms
    enterEasing: 'cubic-bezier(0.16, 1, 0.3, 1)',  // ease-out expo
    exitEasing: 'cubic-bezier(0.7, 0, 0.84, 0)',   // ease-in expo
  },
  donationTicker: {
    enterDuration: 350,
    exitDuration: 300,
    holdDuration: 7000,    // default, overridable
    minHoldDuration: 2000, // when queue is long
    queueGap: 150,         // gap between consecutive items
    maxQueueLength: 5,     // beyond this, accelerate display
  },
  milestone: {
    totalDuration: 5000,
    backdropFadeIn: 200,
    badgeScaleIn: 400,
    confettiDuration: 3000,
    textFadeIn: 200,
    fadeOutDuration: 500,
  },
  progressBar: {
    fillTransition: 600,   // ms for width change
    countUpDuration: 400,  // ms for number increment animation
  },
  alert: {
    enterDuration: 300,
    exitDuration: 300,
  },
} as const;
```

### 6.3 Animation State Machine

Every overlay follows a simple state machine:

```
IDLE  -->  ENTERING  -->  VISIBLE  -->  EXITING  -->  IDLE
              ^                            |
              |                            |
              +--- (new push while idle) --+
```

- **IDLE**: Nothing rendered. Transparent canvas.
- **ENTERING**: Entrance animation playing. On animation end, transition to VISIBLE, send `overlay:ready`.
- **VISIBLE**: Content displayed. Waiting for dismiss command or auto-dismiss timer.
- **EXITING**: Exit animation playing. On animation end, transition to IDLE, send `overlay:dismissed`.

Interruption rules:
- If `overlay:push` arrives during ENTERING, ignore (already entering with latest data).
- If `overlay:push` arrives during VISIBLE, update data in place (no re-entrance) via `overlay:update`. Exception: donation ticker queues new items.
- If `overlay:push` arrives during EXITING, queue it -- after exit completes, immediately enter with new data.
- If `overlay:dismiss` arrives during ENTERING, allow entrance to complete, then immediately begin exit.

---

## 7. Component Architecture

### 7.1 Shared Components (from `@shootersshoot/overlay-components`)

These components are shared with the design harness (PRD-3, if applicable) and live in a shared package:

| Component | Description |
|-----------|-------------|
| `<Canvas>` | 1920x1080 transparent viewport wrapper. Sets base styles, provides socket context |
| `<LowerThirdPanel>` | Configurable panel with background, border-radius, accent border. Slots for content |
| `<ProgressBar>` | Animated fill bar with configurable gradient, transition timing, and label slots |
| `<AnimatedNumber>` | Displays a number with counting animation between old and new values |
| `<Countdown>` | Displays time remaining as HH:MM:SS, counts down locally between server syncs |
| `<ConfettiEffect>` | Spawns N CSS-animated particles with randomized properties |
| `<FadeTransition>` | Wrapper for opacity-based entrance/exit |
| `<SlideTransition>` | Wrapper for translateX/translateY-based entrance/exit with configurable direction |

### 7.2 Overlay Page Components

Each overlay page component follows this pattern:

```typescript
function QaOverlay() {
  const { state, isConnected } = useOverlayState('qa');

  if (!isConnected || !state?.visible) return null;

  return (
    <SlideTransition
      direction="left"
      show={state.visible}
      onExited={() => sendDismissed('qa')}
    >
      <LowerThirdPanel accent="brand" position="bottom-left">
        <AskerName>{state.data.askerName} asks:</AskerName>
        <QuestionText>{state.data.question}</QuestionText>
      </LowerThirdPanel>
    </SlideTransition>
  );
}
```

### 7.3 Hook Contracts

**`useOverlaySocket(overlayType: string)`**
- Returns: `{ socket, isConnected, lastEvent }`
- Manages WebSocket lifecycle, reconnection, and registration
- Provides socket instance for sending client events

**`useOverlayState(overlayType: string)`**
- Returns: `{ state: { visible, data }, isConnected }`
- Consumes socket events, maintains local visibility and data state
- Handles push/dismiss/update events for the given overlay type

**`useAnimationQueue(options: { holdDuration, minHold, maxQueue })`**
- Returns: `{ currentItem, next, queueLength }`
- FIFO queue for donation ticker
- Manages hold timers, accelerated display when queue is long

**`useCountdown(serverTimeRemaining: number)`**
- Returns: `{ display: string, seconds: number }`
- Local countdown between server syncs
- Re-syncs whenever a new `donation:state` arrives

**`useCountUp(target: number, duration: number)`**
- Returns: `{ display: number }`
- Animates from previous value to new value over `duration` ms

---

## 8. OBS Browser Source Configuration

### 8.1 Recommended Settings per Source

| Setting | Value |
|---------|-------|
| URL | `http://localhost:<PORT>/overlay/lower-third/qa` (etc.) |
| Width | 1920 |
| Height | 1080 |
| FPS | 60 |
| CSS (custom) | `body { background: transparent; margin: 0; overflow: hidden; }` |
| Shutdown source when not visible | **Disabled** (overlays must stay connected to receive WebSocket events even when OBS scene is not active) |
| Refresh browser when scene becomes active | **Disabled** (would cause reconnect flash) |
| Hardware acceleration | **Enabled** (for CSS animation performance) |

### 8.2 Scene Layering Guide

Recommended OBS scene layer order (bottom to top):

```
1. Camera feed / content            (base layer)
2. Static PNG overlays              (logos, frames)
3. /overlay/lower-third/fundraising (progress bar -- persistent)
4. /overlay/lower-third/qa          (Q&A lower third)
5. /overlay/lower-third/announcement (announcements)
6. /overlay/lower-third/donation    (donation ticker)
7. /overlay/fullscreen/milestone    (milestone celebration)
8. /overlay/fullscreen/alert        (general alerts)
```

Fullscreen overlays are on top so they overlay everything. Lower-thirds are ordered by priority (donation ticker on top of Q&A, etc.).

### 8.3 Pre-Stream Checklist

- [ ] All six Browser Sources added and sized to 1920x1080
- [ ] Each source connects successfully (check browser source console in OBS: right-click source > Interact > DevTools)
- [ ] WebSocket connection confirmed (source sends `overlay:register`, server acknowledges)
- [ ] Test each overlay type via the operator dashboard
- [ ] Confirm transparent backgrounds (no white/black flash on show/hide)
- [ ] Confirm font rendering matches design
- [ ] Test milestone celebration at least once (confetti performance)
- [ ] Verify donation ticker queue behavior with rapid-fire test donations
- [ ] Confirm progress bar animates smoothly on donation state updates
- [ ] Test WebSocket reconnect by restarting Express API -- overlays should reconnect and restore state

---

## 9. State Management

### 9.1 Principles

1. **Server is the single source of truth.** Overlays never compute derived state (e.g., they do not track donation totals locally).
2. **Minimal local state.** Each overlay holds only: `visible` (boolean), `data` (current payload), and `animationState` (IDLE/ENTERING/VISIBLE/EXITING).
3. **No shared state between overlays.** Each Browser Source is an isolated page. There is no cross-overlay communication.
4. **Stale data is worse than no data.** On disconnect, overlays hide content immediately. They do not cache or replay.

### 9.2 State Flow

```
Express API
    |
    | WebSocket event (overlay:push, donation:new, etc.)
    v
useOverlaySocket (per-page hook)
    |
    | Parsed event
    v
useOverlayState (per-page hook)
    |
    | { visible, data }
    v
Overlay Component
    |
    | Renders based on state
    v
Animation Wrapper (SlideTransition / FadeTransition / Framer Motion)
    |
    | Calls onEntered / onExited callbacks
    v
useOverlayState updates animationState, sends overlay:ready / overlay:dismissed
```

### 9.3 Persistent vs. Transient Overlays

| Overlay | Type | Behavior |
|---------|------|----------|
| Q&A | Transient | Shown on push, hidden on dismiss. Operator controls timing. |
| Announcement | Transient | Shown on push, hidden on dismiss. Operator controls timing. |
| Donation ticker | Auto-transient | Shown on `donation:new`, auto-hides after hold duration. Queue-managed. |
| Fundraising bar | Persistent | Shown on push, stays visible, continuously updated by `donation:state`. Hidden on dismiss. |
| Milestone | Auto-transient | Shown on `donation:milestone`, auto-dismisses after 5 seconds. |
| Alert | Configurable | Shown on push. Auto-dismisses if `data.autoDismiss` is set (seconds), otherwise waits for dismiss command. |

---

## 10. Performance Requirements

### 10.1 Hard Constraints

| Metric | Target | Rationale |
|--------|--------|-----------|
| Page load (cold) | < 500ms | OBS Browser Source must render quickly on scene switch |
| WebSocket connect | < 100ms | Localhost connection, should be near-instant |
| Event-to-render | < 200ms | From server emit to pixels on screen (including animation start) |
| Animation framerate | 60fps | No dropped frames during entrance/exit animations |
| Memory per overlay | < 50MB | OBS allocates Chromium per source; 6 sources = 300MB ceiling |
| CPU per overlay (idle) | < 2% | Must not burden the streaming PC |
| JS bundle per route | < 100KB gzipped | Minimal code per page for fast load |

### 10.2 Performance Strategies

- **Code splitting by route.** Each overlay page is a separate chunk. No overlay loads code for other overlays.
- **No heavy dependencies.** Framer Motion is the largest dependency; it tree-shakes well. No Three.js, no Lottie, no heavy animation libraries.
- **CSS animations over JS animations** wherever possible (confetti, slide transitions, progress bar fill). CSS animations are compositor-accelerated and do not block the main thread.
- **`will-change` hints.** Applied to elements that animate `transform` and `opacity` to promote them to compositor layers.
- **Minimal DOM.** Lower-thirds: < 20 DOM nodes. Milestone confetti: < 60 nodes (particles). Progress bar: < 15 nodes.
- **No polling.** All updates are push-based via WebSocket. The only timer is the local countdown (`setInterval` at 1-second intervals).
- **Font preloading.** Fonts are self-hosted woff2, declared with `font-display: block` and preloaded in HTML `<head>` to prevent FOIT/FOUT.

### 10.3 What to Avoid

- **No `setInterval` for animations.** Use CSS transitions/keyframes or `requestAnimationFrame`.
- **No `innerHTML` or uncontrolled re-renders.** React reconciliation only.
- **No external CDN requests.** Everything is bundled. OBS Browser Source may have restricted network access.
- **No `console.log` in production.** Strip with Vite's `define` or `drop` options.
- **No large images.** If any imagery is needed, use inline SVG or CSS gradients.
- **No layout-triggering animations.** Never animate `width`, `height`, `top`, `left` on elements that cause reflow. Exception: the progress bar fill, which animates `width` on an absolutely-positioned element (isolated from document flow).

---

## 11. Tech Stack

| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| Framework | React | 18.x | Minimal feature usage -- no Suspense, no RSC |
| Build tool | Vite | 5.x | Fast HMR, native ESM, CSS module support |
| Routing | React Router | 6.x | Client-side routing for overlay routes |
| Animation | Framer Motion | 11.x | Used for milestone celebration spring physics; tree-shake unused modules |
| Animation | CSS Transitions/Keyframes | -- | Primary animation approach for lower-thirds and progress bar |
| WebSocket | Native WebSocket API | -- | No socket.io dependency; raw WebSocket is sufficient for localhost |
| Language | TypeScript | 5.x | Strict mode enabled |
| Styling | CSS Modules | -- | Scoped styles per component, no CSS-in-JS runtime overhead |
| Fonts | Self-hosted woff2 | -- | Embedded or served from Vite public directory |
| Shared components | `@shootersshoot/overlay-components` | workspace | Shared with design harness |
| Linting | ESLint + Prettier | -- | Standard React + TypeScript config |

### 11.1 Explicitly Not Included (Phase 1)

| Technology | Reason for Exclusion |
|-----------|---------------------|
| Remotion | Phase 2 upgrade for milestone video rendering. Too heavy for Phase 1. |
| Socket.io | Unnecessary abstraction over native WebSocket for localhost communication |
| Redux / Zustand | Overkill. Each overlay's state is 2-3 fields managed by a custom hook. |
| Tailwind CSS | Adds build complexity for minimal benefit in a small, design-specific app. CSS Modules are sufficient. |
| Canvas API / WebGL | Not needed. DOM-based rendering is sufficient and easier to maintain. |

---

## 12. Font Strategy

Fonts must render identically across OBS Browser Source and development preview. External font loading (Google Fonts CDN) is **prohibited** -- OBS Chromium may not reliably fetch external resources, and loading delays cause FOUT.

### Approach

1. Select fonts during design phase. Recommended: one display font (for amounts, milestones) and one body font (for text content).
2. Convert to woff2 format.
3. Place in `public/fonts/` directory.
4. Declare in `styles/fonts.css` with `font-display: block` (prevents invisible text during load).
5. Preload in `index.html`:
   ```html
   <link rel="preload" href="/fonts/display-bold.woff2" as="font" type="font/woff2" crossorigin>
   ```
6. As a fallback safety net, critical fonts can be base64-encoded directly into CSS for guaranteed synchronous availability.

---

## 13. Error Handling and Resilience

### 13.1 WebSocket Failures

| Scenario | Behavior |
|----------|----------|
| Initial connection fails | Retry with exponential backoff (1s, 2s, 4s, 8s, max 15s). Show nothing (blank transparent canvas). |
| Connection drops mid-stream | Immediately hide all visible overlay content. Begin reconnect sequence. On reconnect, request state refresh. |
| Malformed message received | Log warning (dev only), ignore message. Do not crash. |
| Server sends unknown event type | Ignore silently. Forward compatibility. |

### 13.2 Data Validation

All incoming WebSocket payloads are validated before updating state:

- `donation:new` must include `name` (string) and `amount` (positive number).
- `donation:state` must include `total` (number >= 0), `count` (number >= 0), `timeRemaining` (number >= 0).
- `overlay:push` must include `type` (string matching overlay's registered type) and `data` (object).
- Invalid payloads are discarded with a dev-mode console warning.

### 13.3 React Error Boundaries

Each overlay page wraps its content in an error boundary. If a rendering error occurs:

- The error boundary catches it and renders nothing (transparent canvas).
- An error event is sent to the WebSocket: `overlay:error { overlayType, message }`.
- The overlay attempts to recover on the next incoming event by resetting state.

---

## 14. Development Workflow

### 14.1 Local Development

```bash
# Start the overlay app dev server
cd overlay-app
npm run dev
# Vite serves at http://localhost:5174 (or configured port)

# Open individual overlays in browser for development:
# http://localhost:5174/overlay/lower-third/qa
# http://localhost:5174/overlay/fullscreen/milestone
# etc.
```

For development without the Express API running, provide a mock WebSocket server or a `?mock=true` query parameter that uses a local event emitter to simulate server events. This enables designing and testing animations without the full backend.

### 14.2 Mock Mode

When `?mock=true` is appended to any overlay URL:

- The overlay does not attempt a real WebSocket connection.
- Instead, it renders a small control panel (top-right corner, semi-transparent) with buttons to trigger events manually.
- Example: the Q&A overlay mock panel has fields for "asker name" and "question text" and "Show" / "Hide" buttons.
- Mock mode is for development only and is stripped from production builds.

### 14.3 Design Harness Integration

The overlay components from `@shootersshoot/overlay-components` are also rendered in the design harness (a separate Storybook-like environment). Changes to shared components are reflected in both the harness and the overlay app via the monorepo workspace link.

---

## 15. Acceptance Criteria

### 15.1 Core Functionality

- [ ] **AC-1**: Each of the six overlay routes (`/overlay/lower-third/qa`, `/overlay/lower-third/announcement`, `/overlay/lower-third/donation`, `/overlay/lower-third/fundraising`, `/overlay/fullscreen/milestone`, `/overlay/fullscreen/alert`) loads successfully in both Chrome and OBS Browser Source.
- [ ] **AC-2**: All overlays render on a 1920x1080 transparent canvas with no background color, no scrollbars, and no overflow.
- [ ] **AC-3**: Each overlay connects to the Express API WebSocket on mount and registers its type.
- [ ] **AC-4**: Q&A overlay displays asker name and question text on `overlay:push`, animates in from the left, and animates out on `overlay:dismiss`.
- [ ] **AC-5**: Announcement overlay displays announcement text on `overlay:push`, animates up from bottom, and animates out on `overlay:dismiss`.
- [ ] **AC-6**: Donation ticker displays donor name and amount on `donation:new`, auto-hides after hold duration, and correctly queues multiple rapid donations.
- [ ] **AC-7**: Fundraising progress bar displays current total, donation count, time remaining, and goal. Progress fill animates smoothly on value changes. Countdown ticks locally between server updates.
- [ ] **AC-8**: Milestone celebration triggers on `donation:milestone`, shows full-screen confetti and badge for ~5 seconds, then auto-dismisses.
- [ ] **AC-9**: General alert displays on `overlay:push` with type-appropriate styling, supports both manual dismiss and auto-dismiss.

### 15.2 Animation Quality

- [ ] **AC-10**: All entrance/exit animations run at 60fps in OBS Browser Source (verified by visual inspection -- no jank, no stutter).
- [ ] **AC-11**: Lower-third animations (slide in/out) complete within specified durations (300-400ms).
- [ ] **AC-12**: Progress bar fill transitions smoothly (no snapping) when donation total increases.
- [ ] **AC-13**: Milestone confetti particles render and animate without frame drops.
- [ ] **AC-14**: Number counting animation (donation total) increments smoothly over 400ms.

### 15.3 Resilience

- [ ] **AC-15**: On WebSocket disconnect, all visible overlay content hides within 1 second.
- [ ] **AC-16**: On WebSocket reconnect, overlays re-register and request state refresh. Persistent overlays (progress bar) restore to current state without entrance animation replay.
- [ ] **AC-17**: Malformed WebSocket messages do not crash any overlay.
- [ ] **AC-18**: React error boundaries catch rendering errors and recover gracefully (transparent canvas, no frozen content).

### 15.4 Performance

- [ ] **AC-19**: Each overlay page loads in < 500ms (measured from URL load to first render in OBS Browser Source).
- [ ] **AC-20**: Six simultaneous Browser Sources (all overlays) consume < 300MB total RAM and < 10% CPU at idle on the streaming PC.
- [ ] **AC-21**: No external network requests are made at runtime (all assets bundled or served locally).

### 15.5 Developer Experience

- [ ] **AC-22**: `npm run dev` starts the Vite dev server in < 2 seconds.
- [ ] **AC-23**: Mock mode (`?mock=true`) allows testing all overlay types without a running Express API.
- [ ] **AC-24**: Shared components from `@shootersshoot/overlay-components` render identically in both the overlay app and the design harness.

### 15.6 OBS Integration

- [ ] **AC-25**: Documented OBS Browser Source settings (URL, dimensions, custom CSS, FPS) work correctly for all six overlays.
- [ ] **AC-26**: Pre-stream checklist has been executed successfully in a rehearsal run.
- [ ] **AC-27**: Overlays remain connected and functional when OBS switches between scenes (sources are not destroyed/recreated).

---

## Appendix A: WebSocket Message Examples

### Server sends Q&A push:
```json
{
  "type": "overlay:push",
  "data": {
    "type": "qa",
    "data": {
      "askerName": "Sarah M.",
      "question": "What inspired you to start this fundraiser?"
    }
  }
}
```

### Server sends donation:
```json
{
  "type": "donation:new",
  "data": {
    "id": "don_abc123",
    "name": "John D.",
    "amount": 25
  }
}
```

### Server sends milestone:
```json
{
  "type": "donation:milestone",
  "data": {
    "total": 500,
    "milestone": 500,
    "milestoneNumber": 5
  }
}
```

### Server sends fundraising state update:
```json
{
  "type": "donation:state",
  "data": {
    "total": 1250,
    "count": 47,
    "timeRemaining": 8130,
    "goal": 5000
  }
}
```

### Server dismisses Q&A:
```json
{
  "type": "overlay:dismiss",
  "data": {
    "type": "qa"
  }
}
```

### Client registers on connect:
```json
{
  "type": "overlay:register",
  "data": {
    "overlayType": "lower-third/qa"
  }
}
```

### Client requests state refresh on reconnect:
```json
{
  "type": "overlay:requestState",
  "data": {
    "overlayType": "lower-third/fundraising"
  }
}
```

---

## Appendix B: CSS Base Styles

Applied to every overlay page via `global.css`:

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body, #root {
  width: 1920px;
  height: 1080px;
  background: transparent;
  overflow: hidden;
  font-family: 'DisplayFont', 'BodyFont', system-ui, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  /* OBS Browser Source custom CSS also sets this, but we set it here as defense-in-depth */
  background: transparent !important;
}
```

---

## Appendix C: Confetti Particle CSS Pattern

Lightweight CSS-only confetti for the milestone celebration:

```css
@keyframes confetti-fall {
  0% {
    transform: translateY(-10vh) rotate(0deg);
    opacity: 1;
  }
  100% {
    transform: translateY(110vh) rotate(720deg);
    opacity: 0;
  }
}

.confetti-particle {
  position: absolute;
  width: 10px;
  height: 10px;
  border-radius: 2px;
  will-change: transform, opacity;
  animation: confetti-fall var(--fall-duration, 3s) var(--fall-delay, 0s) ease-in forwards;
  top: 0;
  left: var(--x-position);
  background-color: var(--particle-color);
}
```

Each particle is a `<div>` with randomized CSS custom properties set via inline styles:
- `--x-position`: random 0-100vw
- `--fall-duration`: random 2-4s
- `--fall-delay`: random 0-0.5s
- `--particle-color`: random from palette of 6-8 brand/festive colors

This approach uses zero JavaScript for the actual animation -- JS only spawns the elements and sets their initial custom properties.
