# PRD-2: Express API — Live Stream Fundraising Control System

**Product:** Shooters Shoot
**Document:** PRD-2 — Express API
**Status:** Draft
**Date:** 2026-03-28
**Author:** Engineering

---

## Table of Contents

1. [Overview](#1-overview)
2. [Goals](#2-goals)
3. [Architecture](#3-architecture)
4. [Stripe Integration](#4-stripe-integration)
5. [Donation Engine](#5-donation-engine)
6. [Donor Moderation & Anonymity](#6-donor-moderation--anonymity)
7. [Macro Engine](#7-macro-engine)
8. [OBS Integration](#8-obs-integration)
9. [WebSocket Protocol](#9-websocket-protocol)
10. [File Manager](#10-file-manager)
11. [Simulation Engine](#11-simulation-engine)
12. [API Reference](#12-api-reference)
13. [Error Handling](#13-error-handling)
14. [Tech Stack](#14-tech-stack)
15. [Acceptance Criteria](#15-acceptance-criteria)

---

## 1. Overview

The Express API is the central nervous system of the Shooters Shoot live stream fundraising event. It is a single Node.js/Express server that:

- Receives and verifies Stripe webhooks for real-time donation processing.
- Manages all donation state in memory (running total, donor log, milestone tracking).
- Moderates donor names before on-screen display via a configurable review queue with auto-approve, manual block, and blocklist support.
- Orchestrates OBS Studio scenes, sources, and transitions via WebSocket.
- Serves a macro engine that translates single commands into multi-step production sequences.
- Broadcasts real-time state to all connected clients (remote PWA, overlay app) over WebSocket.
- Manages overlay files on disk for OBS browser-source consumption.
- Provides a simulation engine that generates fake donations through the exact same pipeline as real ones, enabling full end-to-end testing without Stripe.

This is a **one-time event system**. There is no database, no user authentication, no multi-tenancy. Every design decision optimizes for reliability during a single live broadcast. The server starts, runs for the duration of the stream, and shuts down.

---

## 2. Goals

| # | Goal | Measure |
|---|------|---------|
| G1 | Process Stripe donations in real time with zero missed events | Every `payment_intent.succeeded` webhook is acknowledged, parsed, and forwarded to the donation engine within 500ms |
| G2 | Provide a single command interface for complex production actions | Any macro executes its full step sequence and confirms completion within 3 seconds (excluding media playback durations) |
| G3 | Keep all connected clients in sync | State broadcasts arrive at all WebSocket clients within 200ms of the triggering event |
| G4 | Enable full-fidelity testing without real money | Simulation engine produces donations indistinguishable from real Stripe donations at the donation-engine layer and below |
| G5 | Survive OBS restarts without operator intervention | OBS WebSocket client automatically reconnects and resumes normal operation within 10 seconds of OBS becoming available again |
| G6 | Never corrupt overlay files mid-read | File manager uses atomic write (temp + rename) so OBS never reads a partially written file |

---

## 3. Architecture

### 3.1 High-Level Topology

```
┌──────────────┐      HTTPS       ┌─────────────────────────────────────────────┐
│  Stripe API  │ ───────────────► │              EXPRESS API SERVER              │
└──────────────┘   webhook POST   │                                             │
                                  │  ┌─────────────┐   ┌──────────────────────┐ │
┌──────────────┐    WebSocket     │  │   Stripe     │   │   Donation Engine    │ │
│  Remote PWA  │ ◄──────────────► │  │   Webhook    │──►│  (state, milestones) │ │
└──────────────┘                  │  │   Handler    │   └──────────┬───────────┘ │
                                  │  └─────────────┘              │             │
┌──────────────┐    WebSocket     │  ┌─────────────┐              │             │
│  Overlay App │ ◄──────────────► │  │   Macro      │   ┌─────────▼───────────┐ │
└──────────────┘                  │  │   Engine      │──►│   WebSocket Server  │ │
                                  │  └──────┬──────┘   └──────────┬───────────┘ │
┌──────────────┐   OBS WS v5     │         │                     │             │
│  OBS Studio  │ ◄───────────────│─────────┤   ┌────────────────┐│             │
└──────────────┘                  │         └──►│  File Manager  ││             │
                                  │             └────────────────┘│             │
                                  │  ┌──────────────────┐         │             │
                                  │  │ Simulation Engine │─────────┘             │
                                  │  └──────────────────┘                       │
                                  └─────────────────────────────────────────────┘
```

### 3.2 Package Structure (Monorepo)

```
apps/
  api/                         ← Express API (this PRD)
  remote/                      ← Remote PWA (separate PRD)
  overlay/                     ← Overlay App (separate PRD)
  design-harness/              ← Design harness for overlay rendering
  remotion/                    ← Remotion compositions for video rendering

libs/
  types/                       ← Shared TypeScript interfaces
  obs-client/                  ← OBS WebSocket client wrapper
  donation-engine/             ← Donation processing logic
  macros/                      ← Macro definitions (shared lib)
  overlay-components/          ← Shared overlay React components
  ui/                          ← Shared UI primitives
```

Each app and lib has its own `project.json` for Nx task configuration. The root `nx.json` defines cacheable targets and task pipelines. The API app (`apps/api/`) imports `@shootersshoot/macros` and `@shootersshoot/obs-client` as workspace dependencies. The remote and overlay apps also import `@shootersshoot/macros` (to render macro buttons with correct names, icons, and descriptions) but never import the API app directly.

### 3.3 Process Model

Single-process, single-thread Node.js. The Express HTTP server and the WebSocket server share the same underlying HTTP server instance (same port). All state lives in module-scoped variables. No clustering, no workers, no child processes.

### 3.4 Port Configuration

| Service | Default Port | Env Var |
|---------|-------------|---------|
| Express + WebSocket | 4000 | `PORT` |
| OBS WebSocket (outbound connection) | 4455 | `OBS_WS_PORT` |

---

## 4. Stripe Integration

### 4.1 Webhook Endpoint

```
POST /webhooks/stripe
```

This is the only entry point for real donation data. Stripe sends a webhook payload whenever a payment event occurs. The server listens for `payment_intent.succeeded` as the primary event (with `checkout.session.completed` as a supported alternative if checkout sessions are used).

### 4.2 Signature Verification

Every incoming webhook request MUST be verified against the Stripe webhook signing secret before any processing occurs. This requires access to the **raw request body** (not the parsed JSON body).

Implementation requirements:

- Express must be configured to capture the raw body on the webhook route. Use `express.raw({ type: 'application/json' })` as middleware on the `/webhooks/stripe` route specifically, NOT on the entire app.
- The parsed JSON body middleware (`express.json()`) applies to all other routes.
- Verification uses `stripe.webhooks.constructEvent(rawBody, signature, webhookSecret)`.
- If verification fails, respond `400` immediately. Do not process the event. Log the failure.

### 4.3 Event Processing

On a verified `payment_intent.succeeded` (or `checkout.session.completed`) event, extract:

| Field | Source | Notes |
|-------|--------|-------|
| `amount` | `event.data.object.amount` | In cents. Divide by 100 for display dollars. |
| `donorName` | `event.data.object.metadata.donor_name` | Falls back to `"Anonymous"` if missing. |
| `anonymous` | `event.data.object.metadata.anonymous` | Boolean. `true` if the donor opted to remain anonymous via checkout. Defaults to `false` if missing. |
| `timestamp` | `Date.now()` | Server receipt time, not Stripe's event creation time. |
| `stripeEventId` | `event.id` | For idempotency and logging. |

#### Checkout Anonymity

The Stripe Checkout form includes a "Remain Anonymous" checkbox. When the donor checks this box, the checkout session stores the following in payment metadata:

```json
{ "anonymous": "true", "donor_name": "Jane Smith" }
```

The server parses `metadata.anonymous` as a boolean (`"true"` string -> `true`). When `anonymous` is `true`, the donation's `donorName` is retained internally for logging but is **never** displayed on stream. Anonymous donations bypass the moderation queue entirely (see section 6).

After extraction, the donation object is forwarded to the Donation Engine via a direct function call (not HTTP, not a queue).

### 4.4 Idempotency

Stripe may deliver the same event more than once. The server maintains a `Set<string>` of processed Stripe event IDs. If a duplicate `event.id` arrives, respond `200` (to prevent Stripe from retrying) but do not re-process the donation.

### 4.5 Stripe Configuration

| Setting | Value | Env Var |
|---------|-------|---------|
| Mode | **Test** for all development and rehearsal; **Live** only on event day | — |
| Secret Key | `sk_test_...` or `sk_live_...` | `STRIPE_SECRET_KEY` |
| Webhook Signing Secret | `whsec_...` | `STRIPE_WEBHOOK_SECRET` |

### 4.6 Local Development

During local development, Stripe cannot reach `localhost`. Use the Stripe CLI to forward events:

```bash
stripe listen --forward-to localhost:4000/webhooks/stripe
```

The CLI prints a temporary webhook signing secret (`whsec_...`). Set this as `STRIPE_WEBHOOK_SECRET` in `.env` for the local session.

To trigger test events manually:

```bash
stripe trigger payment_intent.succeeded
```

---

## 5. Donation Engine

### 5.1 Responsibilities

The Donation Engine is a stateful in-memory module that:

1. Accepts individual donation objects (from Stripe handler or simulation engine).
2. Maintains aggregate state (total, count, average).
3. Maintains a full ordered log of every donation.
4. Tracks time-windowed donation activity (from "Go Live" to "End").
5. Detects $100 milestone crossings and emits milestone events.
6. Notifies the WebSocket server after every state change.
7. Forwards eligible donations to the Moderation Queue for on-screen display approval (see section 6).

**Important:** The donation engine always updates the running total, progress bar, and milestone tracking for every donation -- regardless of moderation status. Moderation only controls whether a donor's name appears on stream, not whether the amount is counted.

### 5.2 State Shape

```typescript
interface DonationState {
  total: number;            // Running total in dollars (e.g., 427.00)
  count: number;            // Number of donations received
  average: number;          // total / count, rounded to 2 decimal places
  goalAmount: number;       // Target amount (set at go-live or simulation start)
  currentMilestone: number; // How many $100 milestones have been crossed
  timeWindowStart: number | null;  // Epoch ms when "Go Live" was triggered
  timeWindowEnd: number | null;    // Epoch ms when stream ended (null while live)
  isLive: boolean;          // Whether the donation window is active
}

interface Donation {
  id: string;               // UUID v4
  amount: number;           // In dollars (e.g., 25.00)
  donorName: string;        // Display name or "Anonymous"
  anonymous: boolean;       // true if donor opted to remain anonymous
  timestamp: number;        // Epoch ms
  stripeEventId: string | null; // Stripe event ID (null for simulated)
  simulated: boolean;       // true if generated by simulation engine
}

interface DonationLog {
  donations: Donation[];    // Ordered by timestamp ascending
}
```

### 5.3 Time Window

The donation window opens when the `go-live` macro is triggered (or when the simulation engine starts). All donations received while `isLive === true` are counted. Donations received while `isLive === false` are still logged (Stripe webhooks could arrive before or after the stream) but are flagged and do not trigger milestone events or broadcasts.

### 5.4 Milestone Detection

A milestone occurs every time the running `total` crosses a $100 boundary. The engine tracks `currentMilestone` as the number of milestones crossed.

Algorithm on each new donation:

```
previousMilestone = Math.floor(previousTotal / 100)
newMilestone = Math.floor(newTotal / 100)

if (newMilestone > previousMilestone) {
  for each milestone from (previousMilestone + 1) to newMilestone:
    emit milestone event (milestoneNumber, totalAtMilestone)
}
```

A single large donation can trigger multiple milestones (e.g., a $250 donation when total is $80 crosses $100, $200, and $300).

When a milestone is detected:

1. A `donation:milestone` event is broadcast to all WebSocket clients.
2. The `show-milestone` macro is triggered automatically (if not suppressed by configuration).
3. The overlay file for the milestone graphic is updated via the file manager.

### 5.5 Public Methods

| Method | Description |
|--------|-------------|
| `processDonation(donation)` | Accept a donation, update state, check milestones, broadcast, route to moderation |
| `getState(): DonationState` | Return current aggregate state |
| `getLog(): DonationLog` | Return full donation log |
| `startWindow(goalAmount?)` | Open the donation time window |
| `stopWindow()` | Close the donation time window |
| `reset()` | Clear all state (for testing/rehearsal) |

### 5.6 Display Flow (Post-Moderation)

After the donation engine processes a donation (updates totals, milestones, broadcasts `donation:new` and `donation:state`), the display flow determines whether the donor receives an on-screen shoutout:

1. **Every donation** -- always update running total, progress bar, milestone tracking immediately. These values are never gated by moderation.
2. **Shoutout eligibility check:**
   - If `anonymous === true` -- skip shoutout entirely. No name ever appears on stream.
   - If `amount < 20` -- skip shoutout (small donations do not get on-screen name display).
   - If `amount >= 20` and `anonymous === false` -- route to the Moderation Queue (section 6).
3. **Moderation outcome:**
   - **Approved** (auto or manual) -- push donor name + amount to VinciFlow/overlay for on-screen shoutout.
   - **Blocked** (auto or manual) -- name never appears on stream. Amount still counts toward total.

---

## 6. Donor Moderation & Anonymity

### 6.1 Purpose

The moderation system prevents inappropriate or unwanted donor names from appearing on a live broadcast. It provides a review window for high-value non-anonymous donations while ensuring that donation totals and milestones are never delayed.

### 6.2 Moderation Queue

All donations that meet the following criteria enter the moderation queue before their donor name is displayed on stream:

- Amount >= $20 **AND**
- `anonymous === false` **AND**
- Donor name does **not** match the blocklist

Donations that are anonymous, under $20, or from blocklisted names skip the queue entirely. Their amounts still count toward totals.

### 6.3 Queue States

```
                         ┌─── manual approve ──► approved (display shoutout)
                         │
donation ──► pending ────┤
                         │
                         ├─── auto-approve (10s delay) ──► approved (display shoutout)
                         │
                         └─── manual block ──► blocked (no display)

blocklisted name ──► auto-blocked immediately (never enters pending)
```

States: `pending` -> `approved` | `blocked`

### 6.4 Auto-Approve Delay

Donations in the `pending` state are automatically approved after a configurable delay (default: **10 seconds**). This gives the operator time to review and manually block if needed. If no action is taken within the delay, the donation is auto-approved and the shoutout is pushed to the overlay.

The auto-approve delay is configurable via environment variable:

| Var | Default | Description |
|-----|---------|-------------|
| `MODERATION_AUTO_APPROVE_MS` | `10000` | Milliseconds before pending donations auto-approve |

### 6.5 Blocklist

The server maintains an in-memory blocklist of donor names (case-insensitive). If an incoming donation's `donorName` matches any entry on the blocklist, the donation is **auto-blocked** immediately -- it never enters the `pending` state and the name never appears on stream.

The blocklist can be managed at runtime via API endpoints (see section 12.6). It is initialized as an empty array on server start. Operators can pre-populate it before going live.

### 6.6 TypeScript Interfaces

```typescript
interface ModerationEntry {
  donationId: string;           // References Donation.id
  donorName: string;            // Display name from donation
  amount: number;               // In dollars
  timestamp: number;            // Epoch ms when donation was received
  status: 'pending' | 'approved' | 'blocked';
  anonymous: boolean;           // Always false for entries in the queue
  reviewedAt: number | null;    // Epoch ms when status changed from pending
  reviewedBy: 'auto' | 'manual' | null; // How the status was resolved
}

interface ModerationState {
  queue: ModerationEntry[];     // Currently pending entries
  autoApproveDelayMs: number;   // Configurable delay
  blocklist: string[];          // Lowercased blocked names
  stats: {
    totalReviewed: number;
    autoApproved: number;
    manualApproved: number;
    manualBlocked: number;
    autoBlocked: number;        // Matched blocklist
  };
}
```

### 6.7 Moderation Flow Detail

When `processDonation()` completes its core work (update totals, milestones, broadcasts), it calls the moderation module:

1. **Check anonymity:** If `donation.anonymous === true`, skip moderation. No shoutout.
2. **Check amount:** If `donation.amount < 20`, skip moderation. No shoutout.
3. **Check blocklist:** If `donation.donorName` (case-insensitive) is on the blocklist, auto-block. Emit `moderation:blocked` via WebSocket. No shoutout.
4. **Enter queue:** Create a `ModerationEntry` with `status: 'pending'`. Emit `moderation:pending` via WebSocket (to remote PWA only, so the operator sees the review prompt).
5. **Start auto-approve timer:** Set a `setTimeout` for `autoApproveDelayMs`. When it fires:
   - If the entry is still `pending`, change to `approved`, set `reviewedBy: 'auto'`.
   - Emit `moderation:auto_approved` via WebSocket.
   - Push the shoutout to VinciFlow/overlay.
6. **Manual override:** If the operator approves or blocks before the timer fires:
   - Clear the auto-approve timer.
   - Set `reviewedBy: 'manual'` and the appropriate status.
   - If approved, push shoutout. If blocked, no shoutout.

---

## 7. Macro Engine

### 7.1 Concept

A macro is a named, ordered sequence of production steps triggered by a single command. Macros exist so that during the live stream, an operator (or the host via the remote PWA) can press one button and have a complex multi-step production change execute reliably every time.

### 7.2 Macro Definition Format

Each macro is defined as a plain object:

```typescript
interface MacroStep {
  action: MacroAction;
  params: Record<string, any>;
  delayAfter?: number; // ms to wait after this step completes before next step
}

type MacroAction =
  | 'obs:switchScene'
  | 'obs:setSourceVisibility'
  | 'obs:triggerTransition'
  | 'obs:setSourceFile'
  | 'obs:muteSource'
  | 'obs:unmuteSource'
  | 'file:swap'
  | 'ws:broadcast'
  | 'internal:savePreviousScene'
  | 'internal:restorePreviousScene';

interface MacroDefinition {
  name: string;           // kebab-case identifier (e.g., "go-live")
  displayName: string;    // Human-readable label (e.g., "Go Live")
  description: string;    // Short description for the remote UI
  icon: string;           // Icon identifier for the remote UI
  category: 'scene' | 'overlay' | 'utility';
  steps: MacroStep[];
  cooldown?: number;      // ms — prevent rapid re-triggering
}
```

### 7.3 Pre-Defined Macros

#### `go-live`
Opens the donation window, switches to the main camera scene, unmutes the microphone, and shows the lower-third overlay.

| Step | Action | Params | Delay After |
|------|--------|--------|-------------|
| 1 | `internal:savePreviousScene` | — | 0 |
| 2 | `obs:switchScene` | `{ scene: "Main Camera" }` | 500ms |
| 3 | `obs:unmuteSource` | `{ source: "Mic/Aux" }` | 0 |
| 4 | `obs:setSourceVisibility` | `{ scene: "Main Camera", source: "Lower Third", visible: true }` | 0 |
| 5 | `ws:broadcast` | `{ event: "scene:changed", data: { scene: "Main Camera" } }` | 0 |

The donation engine's `startWindow()` is also called when this macro executes.

#### `go-to-break`
Fades to the break scene, mutes the mic, and shows the BRB overlay.

| Step | Action | Params | Delay After |
|------|--------|--------|-------------|
| 1 | `internal:savePreviousScene` | — | 0 |
| 2 | `obs:triggerTransition` | `{ transition: "Fade", duration: 1000 }` | 0 |
| 3 | `obs:switchScene` | `{ scene: "Break" }` | 500ms |
| 4 | `obs:muteSource` | `{ source: "Mic/Aux" }` | 0 |
| 5 | `obs:setSourceVisibility` | `{ scene: "Break", source: "BRB Overlay", visible: true }` | 0 |
| 6 | `ws:broadcast` | `{ event: "scene:changed", data: { scene: "Break" } }` | 0 |

#### `show-qa`
Switches to the Q&A scene and displays the Q&A lower-third.

| Step | Action | Params | Delay After |
|------|--------|--------|-------------|
| 1 | `internal:savePreviousScene` | — | 0 |
| 2 | `obs:switchScene` | `{ scene: "Q&A" }` | 500ms |
| 3 | `obs:setSourceVisibility` | `{ scene: "Q&A", source: "QA Lower Third", visible: true }` | 0 |
| 4 | `ws:broadcast` | `{ event: "scene:changed", data: { scene: "Q&A" } }` | 0 |

#### `show-milestone`
Displays a full-screen milestone overlay for 5 seconds, then returns to the previous scene.

| Step | Action | Params | Delay After |
|------|--------|--------|-------------|
| 1 | `internal:savePreviousScene` | — | 0 |
| 2 | `obs:setSourceVisibility` | `{ scene: "*current*", source: "Milestone Overlay", visible: true }` | 5000ms |
| 3 | `obs:setSourceVisibility` | `{ scene: "*current*", source: "Milestone Overlay", visible: false }` | 0 |
| 4 | `internal:restorePreviousScene` | — | 0 |

Note: `*current*` is resolved at execution time to whatever scene is active.

#### `go-to-pause`
Fades to a pause scene (similar to break, but without the BRB overlay -- a silent hold screen).

| Step | Action | Params | Delay After |
|------|--------|--------|-------------|
| 1 | `internal:savePreviousScene` | — | 0 |
| 2 | `obs:triggerTransition` | `{ transition: "Fade", duration: 800 }` | 0 |
| 3 | `obs:switchScene` | `{ scene: "Pause" }` | 500ms |
| 4 | `obs:muteSource` | `{ source: "Mic/Aux" }` | 0 |
| 5 | `ws:broadcast` | `{ event: "scene:changed", data: { scene: "Pause" } }` | 0 |

#### `show-intro`
Plays the intro video (MP4 media source in OBS).

| Step | Action | Params | Delay After |
|------|--------|--------|-------------|
| 1 | `internal:savePreviousScene` | — | 0 |
| 2 | `obs:switchScene` | `{ scene: "Intro" }` | 0 |
| 3 | `obs:setSourceVisibility` | `{ scene: "Intro", source: "Intro Video", visible: true }` | 0 |
| 4 | `ws:broadcast` | `{ event: "scene:changed", data: { scene: "Intro" } }` | 0 |

#### `show-outro`
Plays the outro video.

| Step | Action | Params | Delay After |
|------|--------|--------|-------------|
| 1 | `internal:savePreviousScene` | — | 0 |
| 2 | `obs:switchScene` | `{ scene: "Outro" }` | 0 |
| 3 | `obs:setSourceVisibility` | `{ scene: "Outro", source: "Outro Video", visible: true }` | 0 |
| 4 | `ws:broadcast` | `{ event: "scene:changed", data: { scene: "Outro" } }` | 0 |

#### `coach-overlay`
Switches to the main camera scene, shows the coach lower-third overlay, and applies a fade transition.

| Step | Action | Params | Delay After |
|------|--------|--------|-------------|
| 1 | `internal:savePreviousScene` | — | 0 |
| 2 | `obs:triggerTransition` | `{ transition: "Fade", duration: 800 }` | 0 |
| 3 | `obs:switchScene` | `{ scene: "Main Camera" }` | 500ms |
| 4 | `obs:setSourceVisibility` | `{ scene: "Main Camera", source: "Coach Lower Third", visible: true }` | 0 |
| 5 | `ws:broadcast` | `{ event: "scene:changed", data: { scene: "Main Camera" } }` | 0 |

#### `fundraising-highlight`
Switches to the fundraising highlight scene, pushes donation state to the overlay, waits 8 seconds, then switches back to the previous scene.

| Step | Action | Params | Delay After |
|------|--------|--------|-------------|
| 1 | `internal:savePreviousScene` | — | 0 |
| 2 | `obs:switchScene` | `{ scene: "Fundraising Highlight" }` | 500ms |
| 3 | `ws:broadcast` | `{ event: "overlay:update", data: { overlayType: "fundraising-highlight", content: { pushDonationState: true }, visible: true } }` | 8000ms |
| 4 | `internal:restorePreviousScene` | — | 0 |
| 5 | `ws:broadcast` | `{ event: "scene:changed", data: { scene: "*previous*" } }` | 0 |

### 7.4 Macro Execution

The macro executor processes steps sequentially. For each step:

1. Resolve any dynamic parameters (e.g., `*current*` scene).
2. Dispatch the action to the appropriate handler (OBS client, file manager, WebSocket server, or internal state).
3. Wait for the action to complete (OBS commands return promises).
4. If `delayAfter` is specified, wait that many milliseconds.
5. Proceed to the next step.

If any step fails:

- Log the error with full context (macro name, step index, action, params, error message).
- Continue executing remaining steps (do not abort the macro). Production must keep going.
- The final `macro:executed` broadcast includes a `warnings` array listing any failed steps.

### 7.5 Cooldown

Each macro can define an optional `cooldown` in milliseconds. If a macro is triggered again before its cooldown expires, the trigger is rejected with a `429 Too Many Requests` response and the rejection is logged. This prevents accidental double-taps from causing visual glitches.

### 7.6 Shared Library (`@shootersshoot/macros`)

The macro definitions live in `libs/macros/` and are importable by both the server and the remote PWA:

```typescript
// libs/macros/src/index.ts
export const macros: MacroDefinition[] = [ /* ... */ ];
export function getMacro(name: string): MacroDefinition | undefined;
export function getMacrosByCategory(category: string): MacroDefinition[];
```

The server imports these definitions and wires them to the execution engine. The remote PWA imports them to render buttons with the correct `displayName`, `description`, `icon`, and `category`.

---

## 8. OBS Integration

### 8.1 Shared Library (`@shootersshoot/obs-client`)

The OBS WebSocket client is a shared library at `libs/obs-client/`. It wraps `obs-websocket-js` (the official JavaScript client for OBS WebSocket v5) and provides a simplified, typed interface.

### 8.2 Connection

```typescript
interface OBSClientConfig {
  host: string;     // default: "localhost"
  port: number;     // default: 4455
  password?: string; // OBS WebSocket password, if configured
}
```

The client connects on server startup and maintains the connection for the lifetime of the process.

### 8.3 Reconnect Logic

If the connection drops (OBS crashes, restarts, or the network blips):

1. Detect disconnection via the `ConnectionClosed` event from `obs-websocket-js`.
2. Log the disconnection.
3. Begin reconnect attempts: every 2 seconds, up to 30 attempts (1 minute total).
4. On successful reconnect, log the event and broadcast `obs:reconnected` to WebSocket clients.
5. If all 30 attempts fail, log a critical error and broadcast `obs:disconnected` to WebSocket clients. Continue attempting every 10 seconds indefinitely after that.
6. The server remains fully operational during OBS disconnection. Macro steps targeting OBS will fail gracefully (logged, skipped) but WebSocket broadcasts, donation processing, and API endpoints continue working.

### 8.4 Methods

| Method | OBS WebSocket Call | Description |
|--------|--------------------|-------------|
| `switchScene(sceneName)` | `SetCurrentProgramScene` | Switch the active program scene |
| `setSourceVisibility(sceneName, sourceName, visible)` | `SetSceneItemEnabled` | Show or hide a source within a scene |
| `triggerTransition(transitionName, duration?)` | `SetCurrentSceneTransition` + `SetCurrentSceneTransitionDuration` | Set and trigger a scene transition |
| `setSourceFile(sourceName, filePath)` | `SetInputSettings` | Update the file path of an image or media source |
| `muteSource(sourceName)` | `SetInputMute` | Mute an audio source |
| `unmuteSource(sourceName)` | `SetInputMute` | Unmute an audio source |
| `getCurrentScene()` | `GetCurrentProgramScene` | Get the name of the active scene |
| `getSceneList()` | `GetSceneList` | List all available scenes |
| `getSourceSettings(sourceName)` | `GetInputSettings` | Get current settings for a source |

All methods return `Promise<void>` (or `Promise<T>` for getters) and throw on failure. The macro engine catches these errors.

### 8.5 Environment Variables

| Var | Default | Description |
|-----|---------|-------------|
| `OBS_WS_HOST` | `localhost` | OBS WebSocket host |
| `OBS_WS_PORT` | `4455` | OBS WebSocket port |
| `OBS_WS_PASSWORD` | (none) | OBS WebSocket password |

---

## 9. WebSocket Protocol

### 9.1 Transport

The WebSocket server runs on the same HTTP server and port as Express (`4000` by default). It uses the `ws` library (not Socket.IO) for minimal overhead. Clients connect to `ws://HOST:PORT`.

### 9.2 Message Format

All messages are JSON strings with a consistent envelope:

```typescript
interface WSMessage {
  type: string;       // Event type identifier
  data: any;          // Event-specific payload
  timestamp: number;  // Server epoch ms
  id: string;         // Unique message ID (UUID v4)
}
```

### 9.3 Server-to-Client Events

#### `donation:new`
Sent when a new donation is processed.

```json
{
  "type": "donation:new",
  "data": {
    "id": "uuid",
    "amount": 25.00,
    "donorName": "Jane Smith",
    "simulated": false
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `donation:milestone`
Sent when the running total crosses a $100 boundary.

```json
{
  "type": "donation:milestone",
  "data": {
    "milestoneNumber": 3,
    "totalAmount": 312.00,
    "message": "$300 milestone reached!"
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `donation:state`
Full state sync. Sent after every donation and periodically (every 5 seconds while live) so newly connected clients get current state.

```json
{
  "type": "donation:state",
  "data": {
    "total": 312.00,
    "count": 18,
    "average": 17.33,
    "goalAmount": 1000,
    "currentMilestone": 3,
    "isLive": true,
    "timeWindowStart": 1711580400000,
    "timeWindowEnd": null
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `overlay:update`
Push content to a specific overlay type on the overlay app.

```json
{
  "type": "overlay:update",
  "data": {
    "overlayType": "qa",
    "content": {
      "question": "What inspired this fundraiser?",
      "askedBy": "@viewer123"
    },
    "visible": true
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `scene:changed`
Broadcast when the active OBS scene changes (triggered by macros).

```json
{
  "type": "scene:changed",
  "data": {
    "scene": "Main Camera",
    "previousScene": "Break"
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `macro:executed`
Sent after a macro completes all steps.

```json
{
  "type": "macro:executed",
  "data": {
    "macro": "go-live",
    "success": true,
    "warnings": [],
    "durationMs": 1247
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `obs:reconnected` / `obs:disconnected`
Connection status changes for the OBS WebSocket client.

```json
{
  "type": "obs:disconnected",
  "data": {
    "message": "Lost connection to OBS. Reconnecting..."
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `moderation:pending`
Sent when a new donation enters the moderation queue awaiting review. This event is sent to the **remote PWA only** (not the overlay app) so the operator can see the review prompt.

```json
{
  "type": "moderation:pending",
  "data": {
    "donationId": "uuid",
    "donorName": "Jane Smith",
    "amount": 25.00,
    "timestamp": 1711584000000,
    "status": "pending",
    "anonymous": false,
    "autoApproveAt": 1711584010000
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `moderation:auto_approved`
Sent when a pending donation is automatically approved after the configured delay (no manual action was taken).

```json
{
  "type": "moderation:auto_approved",
  "data": {
    "donationId": "uuid",
    "donorName": "Jane Smith",
    "amount": 25.00,
    "status": "approved",
    "reviewedBy": "auto"
  },
  "timestamp": 1711584010000,
  "id": "msg-uuid"
}
```

#### `moderation:blocked`
Sent when a donation is blocked (manually by the operator, or automatically via blocklist match).

```json
{
  "type": "moderation:blocked",
  "data": {
    "donationId": "uuid",
    "donorName": "Blocked Name",
    "amount": 50.00,
    "status": "blocked",
    "reviewedBy": "manual",
    "reason": "manual_block"
  },
  "timestamp": 1711584005000,
  "id": "msg-uuid"
}
```

The `reason` field is one of: `"manual_block"` (operator action), `"blocklist"` (matched blocklist entry).

#### `donation:simulation-toggled`
Sent when a donation simulation starts or stops.

```json
{
  "type": "donation:simulation-toggled",
  "data": {
    "active": true
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `qa:question-added`
Sent when a new question is added to the Q&A queue.

```json
{
  "type": "qa:question-added",
  "data": {
    "id": "uuid",
    "question": "What inspired this fundraiser?",
    "askedBy": "@viewer123",
    "status": "queued"
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `qa:question-pushed`
Sent when a question is pushed to the overlay for on-screen display.

```json
{
  "type": "qa:question-pushed",
  "data": {
    "id": "uuid",
    "question": "What inspired this fundraiser?",
    "askedBy": "@viewer123"
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `qa:question-dismissed`
Sent when a question is dismissed from the overlay.

```json
{
  "type": "qa:question-dismissed",
  "data": {
    "id": "uuid"
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `qa:queue-updated`
Sent when the Q&A queue is reordered or otherwise modified.

```json
{
  "type": "qa:queue-updated",
  "data": {
    "questions": [ /* ordered Question objects */ ]
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `announcement:pushed`
Sent when an announcement is pushed to the overlay.

```json
{
  "type": "announcement:pushed",
  "data": {
    "id": "uuid",
    "text": "Thank you for $500!",
    "duration": 8000
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

#### `announcement:dismissed`
Sent when an announcement is dismissed from the overlay.

```json
{
  "type": "announcement:dismissed",
  "data": {
    "id": "uuid"
  },
  "timestamp": 1711584000000,
  "id": "msg-uuid"
}
```

### 9.4 Client-to-Server Commands

Clients send commands as JSON with the same envelope format.

#### `macro:trigger`
Trigger a named macro.

```json
{
  "type": "macro:trigger",
  "data": {
    "macro": "go-live"
  }
}
```

Server responds with `macro:executed` when complete, or an error message if the macro does not exist or is on cooldown.

#### `overlay:push`
Push content to an overlay (same effect as the REST endpoint).

```json
{
  "type": "overlay:push",
  "data": {
    "overlayType": "announcement",
    "content": {
      "text": "Thank you for $500!",
      "duration": 8000
    }
  }
}
```

#### `overlay:dismiss`
Hide/dismiss a specific overlay.

```json
{
  "type": "overlay:dismiss",
  "data": {
    "overlayType": "announcement"
  }
}
```

#### `moderation:approve`
Operator approves a pending donation for on-screen display.

```json
{
  "type": "moderation:approve",
  "data": {
    "donationId": "uuid"
  }
}
```

Server responds with `moderation:auto_approved` (reusing the same event shape with `reviewedBy: "manual"`) to all clients, and pushes the shoutout to the overlay.

#### `moderation:block`
Operator blocks a pending donation from on-screen display.

```json
{
  "type": "moderation:block",
  "data": {
    "donationId": "uuid"
  }
}
```

Server responds with `moderation:blocked` to all clients. The donation amount remains counted toward the total.

### 9.5 Authentication

WebSocket authentication is **required**. On connection upgrade, the server validates a shared secret token passed as a query parameter:

```
ws://localhost:4000?token=SECRET
```

The token is compared against the `WS_AUTH_TOKEN` environment variable. If the token is missing, empty, or does not match, the server rejects the upgrade with HTTP 401 and closes the socket immediately. This prevents unauthorized clients on the local network from connecting.

### 9.6 Connection Lifecycle

1. Client connects with `?token=SECRET` query parameter. Server validates the token (see section 9.5).
2. On successful authentication, server sends a `donation:state` message immediately (current snapshot).
3. Client receives broadcasts for the lifetime of the connection.
4. If the client disconnects, the server removes it from the broadcast list. No cleanup needed beyond that.

### 9.7 Heartbeat

The server sends a `ping` frame every 30 seconds. If a client does not respond with `pong` within 10 seconds, the connection is terminated and cleaned up. This prevents zombie connections from accumulating.

---

## 10. File Manager

### 10.1 Purpose

The file manager handles the `/output/overlays/` directory. OBS browser sources and image sources watch files in this folder. By writing updated files here, the server can change what OBS displays without any OBS API calls.

### 10.2 Directory Structure

```
output/
  overlays/
    lower-third.png
    milestone.png
    announcement.png
    qa.png
    donation-ticker.png
    brb.png
```

### 10.3 Atomic Write

To prevent OBS from reading a partially written file:

1. Write the new content to a temporary file in the same directory: `lower-third.png.tmp`.
2. Use `fs.rename()` (which is atomic on the same filesystem) to replace the target: `lower-third.png.tmp` -> `lower-third.png`.
3. If the rename fails, log the error and retry once.

### 10.4 Design Harness Integration

The file manager can trigger the design harness export pipeline to re-render overlay PNGs with updated data (e.g., new milestone number, new donation total). This is done by:

1. Writing updated data to a JSON sidecar file (e.g., `milestone.json` with `{ milestoneNumber: 3, total: 312 }`).
2. Invoking the design harness export command (details in a separate PRD).
3. The design harness reads the JSON, renders the updated overlay, and writes the PNG.
4. The file manager detects the new PNG and ensures it is in place.

For the initial implementation, the file manager can also directly copy pre-rendered PNGs from a library of static assets if the design harness is not yet available.

### 10.5 Methods

| Method | Description |
|--------|-------------|
| `writeOverlay(name, buffer)` | Atomically write a PNG buffer to the overlays directory |
| `writeOverlayData(name, data)` | Write a JSON sidecar for the design harness |
| `copyAsset(source, targetName)` | Copy a pre-rendered asset to the overlays directory |
| `ensureDirectories()` | Create `/output/overlays/` if it does not exist |

---

## 11. Simulation Engine

### 11.1 Purpose

The simulation engine generates fake donations at regular intervals. These donations flow through the exact same pipeline as real Stripe donations: they hit the donation engine, trigger milestone checks, broadcast via WebSocket, and update overlay files. This makes it possible to:

- Test the full system end-to-end without Stripe.
- Rehearse the live stream with realistic donation flow.
- Demo the system to stakeholders.
- Develop the remote PWA and overlay app against live-updating data.

### 11.2 State

```typescript
interface SimulationState {
  running: boolean;
  intervalMs: number;       // Default: 20000 (20 seconds)
  donationsGenerated: number;
  startedAt: number | null; // Epoch ms
  goalAmount: number;       // Set at simulation start
}
```

### 11.3 Fake Donation Generation

When the simulation is running, a timer fires every `intervalMs` milliseconds and generates a donation:

| Field | Value |
|-------|-------|
| `amount` | Random whole dollar amount from $1 to $30 (uniform distribution) |
| `donorName` | Random selection from a preset list of 30+ names (or from the naughty list, see below) |
| `anonymous` | Randomly `true` for ~20% of donations, `false` for the rest |
| `timestamp` | `Date.now()` |
| `stripeEventId` | `null` |
| `simulated` | `true` |

Preset name list (examples):

```
"Alex Thompson", "Jordan Rivera", "Casey Morgan", "Taylor Chen",
"Riley Patel", "Morgan Kim", "Avery Johnson", "Quinn Williams",
"Jamie Garcia", "Drew Martinez", "Sage Robinson", "Blake Lee",
"Finley Clark", "Hayden Lewis", "Rowan Walker", "Parker Hall",
"Cameron Young", "Reese Allen", "Dakota King", "Emerson Wright",
"Phoenix Scott", "Skyler Green", "Marley Adams", "Lennox Baker",
"Harper Nelson", "Sawyer Hill", "Remy Carter", "Sterling Mitchell",
"Kendall Roberts", "Arden Turner", "Anonymous"
```

#### Naughty List (Blocklist Testing)

A small set of intentionally problematic names are included in the simulation pool to exercise the blocklist and moderation queue. Approximately 10% of non-anonymous simulated donations use a name from this list:

```
"Test Troll", "Naughty Name", "Block Me Please", "Inappropriate User", "Ban Hammer"
```

These names should be added to the blocklist during testing to verify that the auto-block behavior works correctly. Simulated donations from these names follow the exact same moderation pipeline as real donations -- if the name is on the blocklist, the donation is auto-blocked; if not, it enters the moderation queue normally.

### 11.4 Pipeline

```
Timer fires
  → Generate fake donation (with random anonymous flag and possible naughty-list name)
  → Call donationEngine.processDonation(donation)
    → Updates state (total, count, average — always, regardless of moderation)
    → Checks milestones
    → Broadcasts donation:new via WebSocket
    → Broadcasts donation:state via WebSocket
    → If milestone: broadcasts donation:milestone, triggers show-milestone macro
    → Routes to moderation queue (if eligible: ≥$20, not anonymous, not blocklisted)
      → If blocklisted: auto-blocked, emits moderation:blocked
      → If pending: auto-approves after delay or awaits manual action
```

This is the exact same `processDonation` call used by the Stripe webhook handler. There is no separate code path. Simulated donations go through the full moderation pipeline, making simulation a complete end-to-end test of the moderation system.

### 11.5 Simulation Safeguards

**Go-live auto-stop:** When the `go-live` macro fires, any running simulation is automatically stopped and a warning is logged (`"Simulation stopped automatically on go-live"`). This prevents simulated donations from mixing with real donations during a live broadcast.

**Live-state rejection:** The server rejects `POST /api/simulation/start` with `403 Forbidden` and `{ "error": "Cannot start simulation while live" }` if `isLive === true` and the live state was activated by the `go-live` macro (not by the simulation engine itself). This is a server-side enforcement to prevent accidental simulation during a real broadcast.

**Client-side constraint:** The Remote PWA should hide or disable the simulation toggle when `isLive === true`. This is a UX safeguard; the server-side rejection above is the authoritative enforcement.

### 11.6 Controls

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/simulation/start` | POST | Start the simulation. Accepts optional `{ goalAmount, intervalMs }` in body. Calls `donationEngine.startWindow()` if not already live. |
| `/api/simulation/stop` | POST | Stop the simulation timer. Does NOT close the donation window (real donations may still be coming in). |
| `/api/simulation/status` | GET | Return current `SimulationState`. |

Starting the simulation when it is already running returns `409 Conflict`. Starting the simulation while the system is live (via `go-live`) returns `403 Forbidden` (see section 11.5).

### 11.7 Remote PWA Integration

The remote PWA includes a "Simulate" toggle in its dev/testing mode. This toggle calls `POST /api/simulation/start` and `POST /api/simulation/stop`. The toggle shows the current simulation state (running, donation count, etc.) by reading `GET /api/simulation/status`.

---

## 12. API Reference

### 12.1 Stripe Webhook

```
POST /webhooks/stripe
Content-Type: application/json
Stripe-Signature: t=...,v1=...

Body: raw Stripe event JSON

Responses:
  200 — Event processed (or duplicate, already processed)
  400 — Signature verification failed
  500 — Internal error
```

### 12.2 Macros

```
POST /api/macros/:name
Content-Type: application/json

Body (optional): { "params": { ... } }    // Override params for specific steps

Responses:
  200 — { "success": true, "macro": "go-live", "warnings": [], "durationMs": 1247 }
  404 — { "error": "Macro not found", "name": "unknown-macro" }
  429 — { "error": "Macro on cooldown", "name": "go-live", "retryAfterMs": 2400 }
  500 — { "error": "Macro execution failed", "details": "..." }
```

The macro name is provided in the URL path (e.g., `POST /api/macros/go-live`). The optional body can contain parameters such as transition type overrides that are merged into the macro step params at execution time.

### 12.3 Overlays

```
POST /api/overlays/:type
Content-Type: application/json

Body: { "content": { ... } }

  :type is one of: "qa", "announcement", "milestone", "lower-third", "donation-ticker"

Responses:
  200 — { "success": true, "overlayType": "qa" }
  400 — { "error": "Invalid overlay type" }
  500 — { "error": "Failed to update overlay" }
```

```
DELETE /api/overlays/:type

Responses:
  200 — { "success": true, "overlayType": "qa", "dismissed": true }
  400 — { "error": "Invalid overlay type" }
```

### 12.4 Donations

```
GET /api/donations

Response:
  200 — {
    "total": 312.00,
    "count": 18,
    "average": 17.33,
    "windowStart": 1711580400000,
    "windowEndsAt": null,
    "recentDonations": [ /* last 10 Donation objects */ ],
    "currentMilestone": 3,
    "nextMilestoneAt": 400,
    "simulationActive": false,
    "isLive": true
  }
```

This is the full shape expected by the Remote PWA (PRD-3). `recentDonations` returns the last 10 donations (most recent first). `nextMilestoneAt` is `(currentMilestone + 1) * 100`. `simulationActive` reflects whether the simulation engine is currently running. `windowStart` and `windowEndsAt` map to `timeWindowStart` and `timeWindowEnd` from the internal `DonationState`.

```
POST /api/donations/manual
Content-Type: application/json

Body: { "amount": 25.00, "donorName": "Jane Smith", "anonymous": false }

Responses:
  200 — { "success": true, "donation": Donation }
  400 — { "error": "Amount is required and must be positive" }
```

Manual donation entry for emergency use when the Stripe webhook tunnel drops during the live stream. The donation flows through the same `processDonation()` pipeline as Stripe and simulated donations (milestone detection, moderation queue, WebSocket broadcasts). The `stripeEventId` is set to `null` and `simulated` is set to `false`. The `anonymous` field defaults to `false` if omitted.

```
GET /api/donations/log

Query params:
  ?limit=50     — Return last N donations (default: all)
  ?since=<ms>   — Return donations after this epoch timestamp

Response:
  200 — { "donations": Donation[], "total": number }
```

### 12.5 Simulation

```
POST /api/simulation/start
Content-Type: application/json

Body (optional): { "goalAmount": 1000, "intervalMs": 20000 }

Responses:
  200 — { "success": true, "state": SimulationState }
  409 — { "error": "Simulation already running" }
```

```
POST /api/simulation/stop

Responses:
  200 — { "success": true, "state": SimulationState }
  409 — { "error": "Simulation not running" }
```

```
GET /api/simulation/status

Response:
  200 — SimulationState object (see section 11.2)
```

### 12.6 Moderation

```
GET /api/moderation/queue

Response:
  200 — { "queue": ModerationEntry[], "stats": ModerationState.stats }
```

Returns all donations currently in `pending` status awaiting review.

```
POST /api/moderation/:id/approve

Responses:
  200 — { "success": true, "entry": ModerationEntry }
  404 — { "error": "Moderation entry not found" }
  409 — { "error": "Entry already resolved", "status": "approved" | "blocked" }
```

Manually approves a pending donation for on-screen display. Clears the auto-approve timer if still active.

```
POST /api/moderation/:id/block

Responses:
  200 — { "success": true, "entry": ModerationEntry }
  404 — { "error": "Moderation entry not found" }
  409 — { "error": "Entry already resolved", "status": "approved" | "blocked" }
```

Manually blocks a pending donation from on-screen display. The donation amount still counts toward the total.

```
POST /api/moderation/blocklist
Content-Type: application/json

Body: { "name": "Offensive Name" }

Responses:
  200 — { "success": true, "blocklist": string[] }
  400 — { "error": "Name is required" }
  409 — { "error": "Name already on blocklist" }
```

Adds a name to the blocklist (case-insensitive). Future donations from this name are auto-blocked.

```
GET /api/moderation/blocklist

Response:
  200 — { "blocklist": string[] }
```

Returns the current blocklist.

```
DELETE /api/moderation/blocklist/:name

Responses:
  200 — { "success": true, "blocklist": string[] }
  404 — { "error": "Name not on blocklist" }
```

Removes a name from the blocklist.

### 12.7 Q&A

```
POST /api/qa/questions
Content-Type: application/json

Body: { "question": "What inspired this fundraiser?", "askedBy": "@viewer123" }

Responses:
  200 — { "success": true, "question": { "id": "uuid", "question": "...", "askedBy": "...", "status": "queued", "createdAt": 1711584000000 } }
  400 — { "error": "Question text is required" }
```

```
GET /api/qa/questions

Query params:
  ?status=queued|pushed|dismissed   — Filter by status (default: all)

Response:
  200 — { "questions": Question[] }
```

```
POST /api/qa/questions/:id/push

Responses:
  200 — { "success": true, "question": Question }
  404 — { "error": "Question not found" }
```

Pushes the question to the overlay for on-screen display. Broadcasts `qa:question-pushed` via WebSocket.

```
POST /api/qa/questions/:id/dismiss

Responses:
  200 — { "success": true, "question": Question }
  404 — { "error": "Question not found" }
```

Dismisses the question from the overlay. Broadcasts `qa:question-dismissed` via WebSocket.

```
DELETE /api/qa/questions/:id

Responses:
  200 — { "success": true }
  404 — { "error": "Question not found" }
```

Removes a question from the queue entirely.

```
PATCH /api/qa/questions/reorder
Content-Type: application/json

Body: { "orderedIds": ["uuid-1", "uuid-2", "uuid-3"] }

Responses:
  200 — { "success": true, "questions": Question[] }
  400 — { "error": "orderedIds must be an array of question IDs" }
```

Reorders the question queue. Broadcasts `qa:queue-updated` via WebSocket.

### 12.8 Announcements

```
POST /api/announcements
Content-Type: application/json

Body: { "text": "Thank you for $500!", "duration": 8000 }

Responses:
  200 — { "success": true, "announcement": { "id": "uuid", "text": "...", "duration": 8000, "createdAt": 1711584000000 } }
  400 — { "error": "Announcement text is required" }
```

Pushes an announcement to the overlay for on-screen display. Broadcasts `announcement:pushed` via WebSocket.

```
POST /api/announcements/:id/dismiss

Responses:
  200 — { "success": true }
  404 — { "error": "Announcement not found" }
```

Dismisses an active announcement from the overlay. Broadcasts `announcement:dismissed` via WebSocket.

```
GET /api/announcements

Response:
  200 — { "announcements": Announcement[] }
```

Returns the announcement history (all announcements created during this session).

### 12.9 Graphics Library

```
GET /api/graphics

Response:
  200 — { "graphics": [{ "id": "lower-third", "filename": "lower-third.png", "path": "/output/overlays/lower-third.png" }, ...] }
```

Lists all available overlay PNGs from the `/output/overlays/` directory.

```
GET /api/graphics/:id/thumbnail

Response:
  200 — PNG image (Content-Type: image/png)
  404 — { "error": "Graphic not found" }
```

Returns a thumbnail preview of the specified graphic.

```
POST /api/graphics/deploy
Content-Type: application/json

Body: { "graphicId": "lower-third", "obsSourceName": "Lower Third Image" }

Responses:
  200 — { "success": true, "graphicId": "lower-third", "deployed": true }
  404 — { "error": "Graphic not found" }
  500 — { "error": "Failed to deploy graphic to OBS" }
```

Deploys a graphic to OBS by swapping the file or updating the source via `obs-client.setSourceFile()`.

```
POST /api/graphics/dismiss
Content-Type: application/json

Body: { "obsSourceName": "Lower Third Image" }

Responses:
  200 — { "success": true, "dismissed": true }
  500 — { "error": "Failed to dismiss graphic" }
```

Removes the active graphic from the specified OBS source (hides or clears the source).

### 12.10 Render

```
POST /api/render
Content-Type: application/json

Body: { "composition": "MilestoneVideo", "inputProps": { "milestoneNumber": 3, "total": 312 } }

Responses:
  200 — { "success": true, "jobId": "uuid", "status": "queued" }
  400 — { "error": "Composition is required" }
```

Triggers a Remotion render job. The composition name maps to a Remotion composition in `apps/remotion/`. The `inputProps` are passed to the composition as props.

```
GET /api/render/:jobId

Responses:
  200 — { "jobId": "uuid", "status": "queued" | "rendering" | "completed" | "failed", "outputPath": "/output/renders/uuid.mp4", "progress": 0.75, "error": null }
  404 — { "error": "Render job not found" }
```

Checks the status of a render job. When `status` is `"completed"`, the render-completion handler automatically calls `obs-client.setSourceFile()` to load the rendered MP4 into the appropriate OBS media source and optionally triggers playback. This enables rendered videos (e.g., milestone animations) to appear on stream without manual intervention.

### 12.11 Health

```
GET /api/health

Response:
  200 — {
    "status": "ok",
    "uptime": 3600,
    "obsConnected": true,
    "wsClients": 3,
    "donationState": { "total": 312, "count": 18, "isLive": true },
    "simulationRunning": false
  }
```

---

## 13. Error Handling

### 13.1 Principles

1. **Never crash.** The server must stay running for the entire live stream. All errors are caught and logged.
2. **Fail open for production.** If OBS is unreachable, macros log the error and skip OBS steps. Donations still process. WebSocket still broadcasts.
3. **Respond to every HTTP request.** No hanging requests. Timeouts on all async operations.
4. **Log everything.** Every error, every warning, every donation, every macro execution. Use structured logging (JSON format) with severity levels.

### 13.2 Error Categories

| Category | Handling |
|----------|----------|
| Stripe signature verification failure | 400 response, log as warning, do not process |
| Duplicate Stripe event | 200 response (to stop retries), log as info, do not re-process |
| OBS WebSocket disconnection | Log error, start reconnect loop, degrade gracefully |
| OBS command failure | Log error, skip step, continue macro, include in warnings |
| WebSocket broadcast failure | Log error, remove failed client from broadcast list |
| File write failure | Log error, retry once, report failure to caller |
| Macro step failure | Log error, continue remaining steps, report in macro:executed |
| Unknown API route | 404 with JSON error body |
| Unhandled exception | Global handler logs the error, does NOT crash the process |
| Unhandled promise rejection | Global handler logs the rejection, does NOT crash the process |

### 13.3 Structured Logging

All log entries follow this format:

```json
{
  "level": "info|warn|error",
  "timestamp": "2026-03-28T19:30:00.000Z",
  "module": "stripe|donation|moderation|macro|obs|ws|file|simulation",
  "message": "Human-readable message",
  "data": { }
}
```

Use a lightweight logging library (e.g., `pino`) configured to write to stdout. No log files — the operator watches the terminal during the live stream.

### 13.4 CORS

CORS is enabled for all origins (`*`). This is a local-network, single-event system. There is no security benefit to restricting origins, and restricting them would complicate development with the PWA and overlay app running on different ports.

---

## 14. Tech Stack

| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| Runtime | Node.js | 20 LTS | Stability over bleeding edge |
| Language | TypeScript | 5.x | Strict mode enabled |
| HTTP Framework | Express | 4.x | Mature, well-understood |
| WebSocket Server | ws | 8.x | Lightweight, no Socket.IO overhead |
| OBS Client | obs-websocket-js | 5.x | Official OBS WebSocket v5 client |
| Stripe SDK | stripe (Node) | latest | Webhook verification, test mode |
| Logging | pino | 8.x | Fast structured JSON logging |
| UUID | crypto.randomUUID() | built-in | Node 19+, no external dependency |
| Environment | dotenv | 16.x | `.env` file loading |
| Build | tsup or tsc | — | Fast TypeScript compilation |
| Monorepo | Nx | latest | Workspace orchestration via `nx.json`, `project.json` per app/lib, `@nx/*` plugins |
| Dev | tsx | — | TypeScript execution without build step during dev |
| Linting | ESLint + Prettier | — | Consistent code style |

### 14.1 Environment Variables

```
PORT=4000
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
OBS_WS_HOST=localhost
OBS_WS_PORT=4455
OBS_WS_PASSWORD=
WS_AUTH_TOKEN=your-shared-secret-token
MODERATION_AUTO_APPROVE_MS=10000
NODE_ENV=development
```

### 14.2 Project Scripts

```json
{
  "dev": "tsx watch src/index.ts",
  "build": "tsup src/index.ts",
  "start": "node dist/index.js",
  "lint": "eslint src/",
  "typecheck": "tsc --noEmit"
}
```

---

## 15. Acceptance Criteria

Each criterion must pass before this PRD is considered fully implemented.

### Stripe Integration

- [ ] `POST /webhooks/stripe` verifies the Stripe signature and returns 400 for invalid signatures.
- [ ] A valid `payment_intent.succeeded` event is parsed into a donation and forwarded to the donation engine.
- [ ] Duplicate Stripe events (same `event.id`) are idempotently ignored (200 response, no re-processing).
- [ ] Stripe test mode webhooks forwarded via `stripe listen --forward-to` are processed correctly.
- [ ] The raw body is preserved for signature verification while all other routes use parsed JSON.
- [ ] The `anonymous` metadata field is extracted from checkout sessions and stored on the donation object.
- [ ] Donations with `anonymous: true` never have their donor name displayed on stream.

### Donation Engine

- [ ] `processDonation()` increments the running total, count, and updates the average.
- [ ] `startWindow()` opens the time window and sets `isLive = true`.
- [ ] `stopWindow()` closes the time window and sets `isLive = false`.
- [ ] Milestone detection fires for every $100 boundary crossed, including multiple milestones from a single large donation.
- [ ] A `donation:new` WebSocket broadcast is sent for every processed donation.
- [ ] A `donation:state` WebSocket broadcast is sent after every donation.
- [ ] A `donation:milestone` WebSocket broadcast is sent for every milestone.
- [ ] `getState()` returns accurate current state at any time.
- [ ] `getLog()` returns all donations in chronological order.

### Donor Moderation & Anonymity

- [ ] Anonymous donations (`anonymous: true`) never show the donor name on stream.
- [ ] Donations >= $20 from non-anonymous donors enter the moderation queue before on-screen display.
- [ ] Donations < $20 or anonymous skip the moderation queue entirely (totals still update).
- [ ] The moderation queue auto-approves pending donations after the configured delay (default: 10 seconds).
- [ ] Manual block via `POST /api/moderation/:id/block` or `moderation:block` WebSocket command prevents on-screen display.
- [ ] Manual approve via `POST /api/moderation/:id/approve` or `moderation:approve` WebSocket command triggers on-screen shoutout immediately.
- [ ] Blocklisted names are auto-blocked on arrival (never enter `pending` state).
- [ ] The blocklist is manageable at runtime via `POST/GET/DELETE /api/moderation/blocklist` endpoints.
- [ ] Blocked donations still count toward the running total, progress bar, and milestone tracking.
- [ ] `moderation:pending`, `moderation:auto_approved`, and `moderation:blocked` WebSocket events fire at the correct times.
- [ ] The `moderation:pending` event is sent only to the remote PWA (operator), not the overlay app.

### Macro Engine

- [ ] All pre-defined macros (`go-live`, `go-to-break`, `show-qa`, `show-milestone`, `go-to-pause`, `show-intro`, `show-outro`, `coach-overlay`, `fundraising-highlight`) are registered and executable.
- [ ] `POST /api/macros/:name` triggers the named macro and returns a result with timing.
- [ ] Macros execute steps sequentially, respecting `delayAfter` between steps.
- [ ] A failing step does not abort the macro; remaining steps execute and the failure is reported in `warnings`.
- [ ] Cooldown prevents rapid re-triggering (429 response within cooldown window).
- [ ] `macro:executed` is broadcast to all WebSocket clients on completion.
- [ ] Macro definitions are importable from `@shootersshoot/macros` by both server and client apps.

### OBS Integration

- [ ] The OBS client connects to OBS WebSocket v5 on startup.
- [ ] All wrapper methods (`switchScene`, `setSourceVisibility`, `triggerTransition`, `setSourceFile`, `muteSource`, `unmuteSource`) call the correct OBS WebSocket requests.
- [ ] On disconnection, the client attempts reconnection every 2 seconds for up to 30 attempts.
- [ ] After 30 failed attempts, reconnection continues every 10 seconds indefinitely.
- [ ] `obs:disconnected` and `obs:reconnected` events are broadcast to WebSocket clients.
- [ ] The server remains operational (donations, WebSocket, API) while OBS is disconnected.

### WebSocket Protocol

- [ ] The WebSocket server accepts connections on the same port as Express.
- [ ] WebSocket connections require a valid `?token=SECRET` query parameter matching `WS_AUTH_TOKEN`. Connections without a valid token are rejected with HTTP 401.
- [ ] Newly connected (and authenticated) clients receive a `donation:state` message immediately.
- [ ] All specified server-to-client events are broadcast correctly, including Q&A events (`qa:question-added`, `qa:question-pushed`, `qa:question-dismissed`, `qa:queue-updated`), announcement events (`announcement:pushed`, `announcement:dismissed`), and `donation:simulation-toggled`.
- [ ] Client `macro:trigger` commands execute the named macro.
- [ ] Client `overlay:push` and `overlay:dismiss` commands work correctly.
- [ ] Heartbeat pings every 30 seconds; unresponsive clients are terminated after 10 seconds.
- [ ] All messages follow the `{ type, data, timestamp, id }` envelope format.

### File Manager

- [ ] `writeOverlay()` uses atomic write (temp file + rename).
- [ ] `ensureDirectories()` creates `/output/overlays/` if missing.
- [ ] OBS never reads a partially written overlay file.

### Simulation Engine

- [ ] `POST /api/simulation/start` begins generating fake donations every 20 seconds (configurable).
- [ ] `POST /api/simulation/stop` stops generation.
- [ ] `GET /api/simulation/status` returns current simulation state.
- [ ] Starting an already-running simulation returns 409.
- [ ] Simulated donations flow through `processDonation()` -- the same path as real Stripe donations.
- [ ] Simulated donations are marked with `simulated: true`.
- [ ] Simulated donations trigger milestone detection, WebSocket broadcasts, and file updates.
- [ ] Fake donor names are randomly selected from a preset list of 30+ names.
- [ ] Fake amounts are random whole dollars from $1 to $30.
- [ ] ~20% of simulated donations are randomly flagged as `anonymous: true`.
- [ ] ~10% of non-anonymous simulated donations use names from the naughty list to test blocklist behavior.
- [ ] Simulated donations go through the full moderation queue pipeline (same as real donations).
- [ ] Anonymous simulated donations never trigger on-screen name display.
- [ ] Naughty-list simulated donations are auto-blocked when the name is on the blocklist.
- [ ] When the `go-live` macro fires, any running simulation is automatically stopped and a warning is logged.
- [ ] `POST /api/simulation/start` returns 403 when `isLive === true` (set by `go-live`, not by simulation).
- [ ] The `donation:simulation-toggled` WebSocket event fires when simulation starts or stops.

### API Endpoints

- [ ] All endpoints listed in section 12 are implemented and return the specified response shapes.
- [ ] `GET /api/health` returns server status including OBS connection state and WebSocket client count.
- [ ] Unknown routes return 404 with a JSON error body.
- [ ] CORS headers allow all origins.

### Operational

- [ ] Unhandled exceptions and promise rejections are caught globally and logged without crashing the process.
- [ ] All log output is structured JSON written to stdout.
- [ ] The server starts with `npm run dev` (development) or `npm start` (production) with no additional setup beyond environment variables.
- [ ] The server runs stably for 4+ hours under simulated load without memory leaks or degraded performance.
