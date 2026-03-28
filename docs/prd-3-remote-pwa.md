# PRD-3: Remote PWA -- Production Control Surface

**Product**: Shooters Shoot Live Stream Fundraising Control System
**Document**: PRD-3 -- Remote PWA
**Status**: Draft
**Date**: 2026-03-28
**Author**: System Architect

---

## Table of Contents

1. [Overview](#overview)
2. [Goals](#goals)
3. [User Flows](#user-flows)
4. [Tab Structure & Wireframes](#tab-structure--wireframes)
5. [Scene Control](#scene-control)
6. [Graphics Library](#graphics-library)
7. [QA System](#qa-system)
8. [Announcements](#announcements)
9. [Donation Dashboard](#donation-dashboard)
10. [Donor Moderation](#donor-moderation)
11. [Settings / Status](#settings--status)
12. [Technical Architecture](#technical-architecture)
13. [PWA Requirements](#pwa-requirements)
14. [Network Requirements](#network-requirements)
15. [Tech Stack](#tech-stack)
16. [Acceptance Criteria](#acceptance-criteria)

---

## Overview

The Remote PWA is the primary interface the operator uses to run the entire "Shooters Shoot" fundraising live stream. It is a mobile-first Progressive Web App installed on the operator's phone that connects to the Express API server over WebSocket and provides full production control of OBS, overlays, live Q&A, announcements, and donation tracking.

This is not a simple scene switcher. Each scene button is a **macro trigger** -- a single tap fires a coordinated sequence of actions on the Express API (scene transition + overlay swap + audio routing changes). The app also provides a graphics library for deploying overlay PNGs, a Q&A queue system for pushing questions to the broadcast, an announcement system, a real-time donation dashboard, and connection health monitoring.

The operator will be away from the OBS computer for the duration of the stream. The phone is the only control surface. Every action that matters during the live broadcast must be reachable from this app in two taps or fewer.

### Key Constraint: One-Time Live Event

This is a single fundraising live stream, not a recurring production. The design prioritizes:

- **Reliability over elegance** -- the operator cannot debug mid-stream
- **Speed of interaction** -- large touch targets, no scrolling to reach critical actions
- **Visibility of state** -- the operator must always know what is live, what is queued, and whether connections are healthy
- **Graceful failure** -- if the WebSocket drops, the app must auto-reconnect and resync state without operator intervention

---

## Goals

| # | Goal | Measure |
|---|------|---------|
| G1 | Full stream control from a single phone | All scene transitions, overlay deployments, Q&A pushes, and announcements can be triggered from the Remote PWA without touching the OBS computer |
| G2 | Two-tap maximum for any critical action | Scene switches, overlay deploys, and Q&A pushes require at most two taps (one to select, one to confirm if destructive) |
| G3 | Real-time state synchronization | Current scene, active overlay, donation total, and connection status update within 500ms of server state change |
| G4 | Zero training required | The operator should be able to run the stream after a single walkthrough; the UI must be self-explanatory |
| G5 | Survive network instability | Auto-reconnect on WebSocket drop; queue actions during brief disconnects; show clear offline indicator |
| G6 | Installable PWA | App is installable to the home screen on iOS Safari and Android Chrome with no app store dependency |

---

## User Flows

### UF-1: Start the Stream

1. Operator opens the PWA from their phone home screen.
2. Status bar at the top shows green indicators for WebSocket, OBS, and Stripe.
3. Operator taps the **Scene Control** tab (default tab).
4. Operator taps **"Go Live"** button.
5. Confirmation dialog appears: "Go live? This will start the broadcast."
6. Operator confirms. The Express API fires the Go Live macro (switches OBS scene, enables main cam overlay, unmutes audio).
7. The "Go Live" button transitions to an **active** state (solid highlight, pulsing border).
8. Donation dashboard tab badge starts showing the live running total.

### UF-2: Switch Scenes During Stream

1. On the Scene Control tab, operator taps **"Coach Overlay"**.
2. No confirmation required (non-destructive).
3. The Express API fires the Coach Overlay macro.
4. The previous active button de-highlights; "Coach Overlay" highlights.
5. Transition type (fade/cut) is whatever is currently selected in the transition selector.

### UF-3: Deploy an Overlay Graphic

1. Operator navigates to the **Graphics Library** tab.
2. A grid of thumbnail previews loads (pulled from `/output/overlays/`).
3. Operator taps a thumbnail to see a full-size preview.
4. Operator taps **"Deploy"** on the preview.
5. The graphic is pushed to OBS via the Express API.
6. The deployed graphic shows a "LIVE" badge on its thumbnail.
7. Operator taps **"Dismiss"** (persistent button at top of tab) to remove the overlay.

### UF-4: Push a Q&A Question to Screen

1. Operator navigates to the **Q&A** tab.
2. Types a question into the text input. Optionally enters the asker's name.
3. Taps **"Add to Queue"**.
4. Question appears in the queue list.
5. Operator can add more questions to build a buffer.
6. When ready, taps **"Push to Screen"** on a specific question.
7. The Express API broadcasts the question to the overlay app, which renders it on-screen in OBS.
8. Operator taps **"Dismiss"** to remove it from the screen. The question moves to the "Shown" history.

### UF-5: Monitor Donations

1. Operator swipes to the **Donation Dashboard** tab.
2. The running total, time remaining, and recent donations are visible immediately.
3. As donations arrive via Stripe webhook, they animate into the feed in real time.
4. Milestone progress bar updates automatically.
5. Donations requiring moderation (>=$20, non-anonymous) appear in the **Moderation Feed** with approve/block actions. See [UF-8: Moderate a Donation](#uf-8-moderate-a-donation) for the full moderation flow.

### UF-6: End the Stream

1. Operator taps **"Outro"** on the Scene Control tab.
2. Confirmation dialog: "Switch to Outro? This signals the end of the stream."
3. Operator confirms. Outro macro fires.
4. After the outro, OBS can be stopped from the Settings tab or manually.

### UF-7: Recover from Disconnection

1. WebSocket drops (network blip, phone switches from Wi-Fi to cellular).
2. Status bar turns red. A banner appears: "Reconnecting..."
3. The PWA retries connection with exponential backoff (1s, 2s, 4s, 8s, max 30s).
4. On reconnect, the PWA requests full state sync from the Express API.
5. All indicators (active scene, active overlay, donation total) update to current truth.
6. Banner clears. Status bar returns to green.

### UF-8: Moderate a Donation

1. A donation of $20 or more arrives via Stripe webhook. The Express API tags it as `pending` moderation.
2. The operator's phone vibrates and a badge appears on the **Donation Dashboard** tab showing the count of pending reviews.
3. Operator switches to the Donation Dashboard tab and scrolls to the **Moderation Feed** section.
4. The pending donation is displayed with the donor name, amount, timestamp, and a countdown timer (e.g., "auto-approving in 7s...").
5. Operator taps **Approve** -- the donor name is immediately sent to the stream overlay for on-screen display.
6. OR operator taps **Block** -- the donor name is never shown on-screen; the donation amount is still counted toward the total.
7. OR operator does nothing -- the donation auto-approves after the configured delay (default 10s) and the name appears on-screen.
8. If the donation is anonymous, it appears in the feed marked with an anonymous icon, requires no moderation, and never displays a name on-screen.
9. Donations under $20 appear in the feed grayed out and are auto-processed with no moderation needed.

---

## Tab Structure & Wireframes

The app uses a bottom tab bar with five tabs. The active tab is highlighted. Tab badges show contextual counts (e.g., Q&A queue count, pending moderation items on the Donations tab).

### Tab Bar Layout

```
+------------------------------------------------------------------+
|  [Status Bar: WS:green  OBS:green  Stripe:green]   [Settings]    |
+------------------------------------------------------------------+
|                                                                  |
|                      << Active Tab Content >>                    |
|                                                                  |
+------------------------------------------------------------------+
|  Scenes  |  Graphics  |   Q&A   |  Announce  |  Donations       |
|   (icon)    (icon)      (icon)     (icon)       (icon)           |
+------------------------------------------------------------------+
```

### Scene Control Tab Wireframe

```
+------------------------------------------------------------------+
| STATUS BAR                                                       |
+------------------------------------------------------------------+
|                                                                  |
|  Transition: [ Fade v ]  [ Cut ]         (toggle, sticky)       |
|                                                                  |
|  +---------------------------+  +---------------------------+    |
|  |                           |  |                           |    |
|  |        GO LIVE            |  |      COACH OVERLAY        |    |
|  |       (main cam)          |  |                           |    |
|  |                           |  |                           |    |
|  +---------------------------+  +---------------------------+    |
|                                                                  |
|  +---------------------------+  +---------------------------+    |
|  |                           |  |                           |    |
|  |         INTRO             |  |         OUTRO             |    |
|  |                           |  |                           |    |
|  |                           |  |                           |    |
|  +---------------------------+  +---------------------------+    |
|                                                                  |
|  +---------------------------+  +---------------------------+    |
|  |                           |  |                           |    |
|  |   FUNDRAISING HIGHLIGHT   |  |         PAUSE             |    |
|  |                           |  |                           |    |
|  |                           |  |                           |    |
|  +---------------------------+  +---------------------------+    |
|                                                                  |
|  +---------------------------+  +---------------------------+    |
|  |                           |  |                           |    |
|  |         BREAK             |  |          Q&A              |    |
|  |                           |  |                           |    |
|  |                           |  |                           |    |
|  +---------------------------+  +---------------------------+    |
|                                                                  |
+------------------------------------------------------------------+
| BOTTOM TAB BAR                                                   |
+------------------------------------------------------------------+
```

- Active scene button has a solid colored border and filled background.
- "Go Live" and "Outro" buttons have distinct colors (green and red respectively) to signal their importance.
- All buttons are minimum 64px tall for comfortable thumb tapping.

### Graphics Library Tab Wireframe

```
+------------------------------------------------------------------+
| STATUS BAR                                                       |
+------------------------------------------------------------------+
|                                                                  |
|  Active Overlay: [ sponsor-logo-01.png ]  [ DISMISS ]           |
|                                                                  |
|  Filter: [ All ] [ Lower Thirds ] [ Full Screen ] [ Branded ]   |
|                                                                  |
|  +--------+  +--------+  +--------+                             |
|  | thumb  |  | thumb  |  | thumb  |                             |
|  |  img   |  |  img   |  |  img   |                             |
|  | name   |  | name   |  | name   |                             |
|  +--------+  +--------+  +--------+                             |
|                                                                  |
|  +--------+  +--------+  +--------+                             |
|  | thumb  |  | thumb  |  | thumb  |                             |
|  |  img   |  |  img   |  |  img   |                             |
|  | name   |  | name   |  | name   |                             |
|  +--------+  +--------+  +--------+                             |
|                                                                  |
+------------------------------------------------------------------+
| BOTTOM TAB BAR                                                   |
+------------------------------------------------------------------+
```

- Tapping a thumbnail opens a full-screen preview with a **Deploy** button.
- The currently deployed overlay has a "LIVE" badge overlaid on its thumbnail.
- Dismiss button is always visible at the top when an overlay is active.

### Q&A Tab Wireframe

```
+------------------------------------------------------------------+
| STATUS BAR                                                       |
+------------------------------------------------------------------+
|                                                                  |
|  On Screen: "What inspired the fundraiser?" -- @Mike  [DISMISS]  |
|                                                                  |
|  +------------------------------------------------------+       |
|  | Question: [________________________________]          |       |
|  | Name:     [________________] (optional)               |       |
|  |                                  [ ADD TO QUEUE ]     |       |
|  +------------------------------------------------------+       |
|                                                                  |
|  QUEUE (3)                                                       |
|  +------------------------------------------------------+       |
|  | "How can people donate?"  -- @Sarah    [PUSH] [DEL]  |       |
|  | "Where does the money go?" -- @Jordan  [PUSH] [DEL]  |       |
|  | "Can we get a shoutout?"  -- @Alex     [PUSH] [DEL]  |       |
|  +------------------------------------------------------+       |
|                                                                  |
|  HISTORY (shown)                                                 |
|  +------------------------------------------------------+       |
|  | "What inspired the fundraiser?" -- @Mike  (2 min ago)|       |
|  +------------------------------------------------------+       |
|                                                                  |
+------------------------------------------------------------------+
| BOTTOM TAB BAR                                                   |
+------------------------------------------------------------------+
```

- **Push** sends the question to the screen immediately, replacing any current question.
- **Dismiss** removes the on-screen question without advancing the queue.
- Queue items can be reordered by drag handle (nice-to-have).
- History section shows previously displayed questions, most recent first.

### Announcements Tab Wireframe

```
+------------------------------------------------------------------+
| STATUS BAR                                                       |
+------------------------------------------------------------------+
|                                                                  |
|  On Screen: "We just hit $500!!"                     [DISMISS]   |
|                                                                  |
|  +------------------------------------------------------+       |
|  | Announcement: [________________________________]      |       |
|  |                           [ PUSH TO SCREEN ]          |       |
|  +------------------------------------------------------+       |
|                                                                  |
|  HISTORY                                                         |
|  +------------------------------------------------------+       |
|  | "We just hit $500!!"                    (1 min ago)   |       |
|  | "Welcome everyone!"                     (5 min ago)   |       |
|  +------------------------------------------------------+       |
|                                                                  |
+------------------------------------------------------------------+
| BOTTOM TAB BAR                                                   |
+------------------------------------------------------------------+
```

- Simpler than Q&A: no queue, direct push.
- Push replaces any current on-screen announcement.
- History for reference only.

### Donation Dashboard Tab Wireframe

```
+------------------------------------------------------------------+
| STATUS BAR                                                       |
+------------------------------------------------------------------+
|                                                                  |
|  +------------------------------------------------------+       |
|  |         TOTAL RAISED           TIME LEFT              |       |
|  |          $1,247                 02:34:15              |       |
|  +------------------------------------------------------+       |
|                                                                  |
|  +------------------------------------------------------+       |
|  |  Milestone: $1,300    [=========>------]  96%         |       |
|  +------------------------------------------------------+       |
|                                                                  |
|  MODERATION FEED (2 pending)              [Auto: ON 10s v]       |
|  +------------------------------------------------------+       |
|  |  ! Jordan K.    $100    just now         PENDING      |       |
|  |    auto-approving in 7s...                            |       |
|  |                         [ APPROVE ]  [ BLOCK ]        |       |
|  +------------------------------------------------------+       |
|  |  ! Sarah M.     $50     30s ago          PENDING      |       |
|  |    auto-approving in 3s...  (urgent)                  |       |
|  |                         [ APPROVE ]  [ BLOCK ]        |       |
|  +------------------------------------------------------+       |
|  |  ~ Anonymous    $25     1 min ago        (anon)       |       |
|  |    (no moderation needed)                             |       |
|  +------------------------------------------------------+       |
|  |  - Mike T.      $10     5 min ago        (auto)       |       |
|  |    (below threshold, auto-processed)                  |       |
|  +------------------------------------------------------+       |
|  |  ~~Blocked B.~~ $75     8 min ago        BLOCKED      |       |
|  |    (strikethrough styling)                            |       |
|  +------------------------------------------------------+       |
|                                                                  |
|  [ Blocklist (3) ]                                               |
|                                                                  |
|  RECENT DONATIONS                                                |
|  +------------------------------------------------------+       |
|  |  Sarah M.           $50          just now             |       |
|  |  Anonymous          $25          1 min ago            |       |
|  |  Jordan K.          $100         3 min ago            |       |
|  |  Mike T.            $10          5 min ago            |       |
|  |  ...                                                  |       |
|  +------------------------------------------------------+       |
|                                                                  |
|  [ Sim: OFF ]   (toggle for test mode)                           |
|                                                                  |
+------------------------------------------------------------------+
| BOTTOM TAB BAR                                                   |
+------------------------------------------------------------------+
```

- Total and countdown are large, glanceable text.
- Recent donations list live-updates with new items animating in at the top.
- Milestone progress auto-advances to next $100 mark when crossed.
- Simulation toggle at the bottom for pre-show testing.

#### Moderation Feed Layout Notes

- The moderation feed sits between the milestone bar and the recent donations list, giving it prime visibility.
- Each pending entry shows: donor name, amount, relative timestamp, status pill (`PENDING` / `APPROVED` / `BLOCKED`).
- **Approve** button is green; **Block** button is red. Both are large enough for thumb tapping (minimum 44px).
- The auto-approve countdown is shown inline below the donor info. When the countdown reaches the last 3 seconds, the entry gets an urgent styling (pulsing amber border).
- Anonymous donations are marked with a `~` icon and have no Approve/Block buttons -- they never show a name on-stream.
- Donations below $20 appear grayed out with an `(auto)` label -- they are auto-processed and need no moderation.
- Blocked donations are rendered with strikethrough text styling.
- Swipe left on an entry to quick-block; swipe right to quick-approve.
- The **Auto: ON 10s** control in the section header is a dropdown to toggle auto-approve on/off and set the delay (5s, 10s, 15s, 30s).
- The **Blocklist** button opens a modal to view and edit the list of blocked donor names.

---

## Scene Control

### Scene Macros

Each button on the Scene Control tab triggers a **named macro** on the Express API. A macro is a server-side sequence of OBS WebSocket commands that execute atomically.

| Button | Macro Name | Actions |
|--------|-----------|---------|
| Go Live | `macro:go-live` | Switch to Main Camera scene, enable camera overlay source, unmute main audio, hide standby graphic |
| Coach Overlay | `macro:coach-overlay` | Switch to Coach scene, show coach lower-third graphic, adjust audio mix |
| Intro | `macro:intro` | Switch to Intro scene, play intro video/animation source, mute main audio |
| Outro | `macro:outro` | Switch to Outro scene, play outro sequence, fade main audio |
| Fundraising Highlight | `macro:fundraising-highlight` | Switch to Highlight scene, show donation ticker overlay, play highlight music |
| Pause | `macro:pause` | Switch to Pause scene, show "Be Right Back" graphic, mute main audio, play hold music |
| Break | `macro:break` | Switch to Break scene, show break timer graphic, mute main audio |
| Q&A | `macro:qa` | Switch to Q&A scene, show Q&A overlay frame, unmute main audio |

### Transition Selector

- Two-option toggle: **Fade** and **Cut**.
- Selection persists until changed. Default is **Fade**.
- The selected transition type is sent as a parameter with every macro trigger: `POST /api/macros/go-live` with body `{ "transition": "fade" }`.
- The Express API passes the transition type to OBS WebSocket.

### Active Scene Indicator

- The Express API pushes the current scene name over WebSocket whenever a scene transition completes.
- The PWA highlights the corresponding button with a distinct active style (filled background, colored border, subtle pulse animation).
- Only one button is active at a time.
- If the scene was changed from OBS directly (not via the Remote PWA), the indicator still updates because it listens to the Express API state, which listens to OBS events.

### Destructive Action Confirmations

The following buttons require a confirmation dialog before firing:

| Button | Confirmation Message |
|--------|---------------------|
| Go Live | "Go live now? This starts the broadcast." |
| Outro | "Switch to Outro? This signals the end of the stream." |

The confirmation dialog is a modal overlay with two buttons: **Cancel** (left, muted) and **Confirm** (right, primary color). The dialog auto-dismisses after 10 seconds without action (no-op, returns to previous state).

---

## Graphics Library

### Data Source

- The Express API exposes `GET /api/overlays` which returns a JSON array of overlay objects scanned from `/output/overlays/`.
- Each object: `{ id, filename, url, category, width, height }`.
- Categories are derived from subfolder structure or filename prefix convention:
  - `lt-*` or `lower-thirds/` = Lower Thirds
  - `fs-*` or `full-screen/` = Full Screen
  - `br-*` or `branded/` = Branded
  - Everything else = Uncategorized
- Thumbnails are served from the Express API at `GET /api/overlays/:id/thumbnail` (auto-generated, max 200px wide).

### Interaction Model

1. **Browse**: Grid of thumbnails, 3 columns on phone. Filter chips at the top for categories.
2. **Preview**: Tap thumbnail to open a full-screen modal showing the overlay at actual resolution (fit-to-screen). Modal has a **Deploy** button and a **Close** button.
3. **Deploy**: `POST /api/overlays/deploy { overlayId }` via REST. The Express API either swaps the source file that OBS is watching (file swap method) or uses OBS WebSocket to set the image source directly. The Express API broadcasts the new active overlay state over WebSocket.
4. **Dismiss**: `POST /api/overlays/dismiss` via REST. Removes the current overlay. Express API broadcasts cleared state.

### Active Overlay Indicator

- When an overlay is deployed, its thumbnail in the grid shows a "LIVE" badge (small red pill in the corner).
- The top of the tab shows a persistent bar: "Active: [filename]" with a **Dismiss** button.
- If no overlay is active, the bar reads "No active overlay".

---

## Q&A System

### Data Model

```
Question {
  id: string (uuid)
  text: string
  askerName: string | null
  status: "queued" | "on-screen" | "dismissed"
  createdAt: timestamp
  shownAt: timestamp | null
  dismissedAt: timestamp | null
}
```

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/qa/questions` | Add a question to the queue |
| GET | `/api/qa/questions` | List all questions (queued, on-screen, dismissed) |
| POST | `/api/qa/questions/:id/push` | Push a question to the on-screen overlay |
| POST | `/api/qa/questions/:id/dismiss` | Dismiss the currently shown question |
| DELETE | `/api/qa/questions/:id` | Remove a question from the queue |
| PATCH | `/api/qa/questions/reorder` | Reorder queue (nice-to-have) |

### WebSocket Events

| Event | Direction | Payload |
|-------|-----------|---------|
| `qa:question-added` | Server -> Client | `{ question }` |
| `qa:question-pushed` | Server -> Client | `{ question }` |
| `qa:question-dismissed` | Server -> Client | `{ questionId }` |
| `qa:queue-updated` | Server -> Client | `{ questions[] }` |

### Behavior

- Only one question can be on-screen at a time.
- Pushing a new question while one is on-screen automatically dismisses the current one first.
- The on-screen question is displayed at the top of the tab with a clear visual distinction (highlighted card).
- The queue is below the input form, ordered by creation time (or manual reorder if implemented).
- The "Shown" history is collapsed by default, expandable, and sorted most recent first.

---

## Announcements

### Data Model

```
Announcement {
  id: string (uuid)
  text: string
  status: "pending" | "on-screen" | "dismissed"
  createdAt: timestamp
  shownAt: timestamp | null
  dismissedAt: timestamp | null
}
```

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/announcements` | Create and immediately push an announcement to screen |
| POST | `/api/announcements/:id/dismiss` | Dismiss current on-screen announcement |
| GET | `/api/announcements` | List all announcements (history) |

### WebSocket Events

| Event | Direction | Payload |
|-------|-----------|---------|
| `announcement:pushed` | Server -> Client | `{ announcement }` |
| `announcement:dismissed` | Server -> Client | `{ announcementId }` |

### Behavior

- Unlike Q&A, announcements are pushed immediately on creation (no queue).
- Pushing a new announcement dismisses the current one.
- History is displayed below the input for reference.
- The currently on-screen announcement is shown prominently at the top of the tab.

---

## Donation Dashboard

### Data Source

- The Express API receives donations from the Stripe webhook handler and broadcasts them over WebSocket.
- The PWA also fetches the initial state via `GET /api/donations` on load/reconnect.

### Response Shape (`GET /api/donations`)

```json
{
  "total": 1247,
  "count": 42,
  "average": 29.69,
  "windowStart": "2026-03-28T18:00:00Z",
  "windowEndsAt": "2026-03-28T23:00:00Z",
  "recentDonations": [
    { "id": "d1", "name": "Sarah M.", "amount": 50, "timestamp": "..." },
    { "id": "d2", "name": "Anonymous", "amount": 25, "timestamp": "..." }
  ],
  "currentMilestone": { "target": 1300, "progress": 0.96 },
  "nextMilestoneAt": 1400,
  "simulationActive": false,
  "isLive": true
}
```

### WebSocket Events

| Event | Direction | Payload |
|-------|-----------|---------|
| `donation:new` | Server -> Client | `{ donation }` |
| `donation:state` | Server -> Client | `{ total, count, average, windowStart, windowEndsAt, recentDonations, currentMilestone, nextMilestoneAt, simulationActive, isLive }` |

### Display Components

1. **Total Raised**: Large, centered number. Animates up on each new donation (counter roll effect).
2. **Time Remaining**: Countdown timer to `windowEndsAt`. Updates every second client-side. Shows "ENDED" in red when expired.
3. **Milestone Progress**: Horizontal progress bar. Label shows next $100 mark. When a milestone is crossed, the bar resets to track the next one and a brief celebration animation plays (confetti or flash).
4. **Recent Donations Feed**: Scrollable list, newest at top. Each entry shows donor name (or "Anonymous"), amount, and relative time. New donations animate in (slide down from top). Maximum 50 entries kept in the list for performance.
5. **Simulation Toggle**: Small toggle switch at the bottom. When enabled, the Express API generates fake donations at random intervals for testing. Label shows "SIM MODE" in yellow when active. The simulation state is received via the `simulationActive` field in the `donation:state` WebSocket event (no separate event). The toggle is disabled when `isLive === true`, with warning text: "Cannot simulate during live event."

---

## Donor Moderation

The Donor Moderation system gives the operator control over which donor names appear on the stream overlay. It lives within the Donation Dashboard tab as a dedicated Moderation Feed section. The purpose is to prevent offensive, inappropriate, or unwanted names from appearing on the live broadcast while keeping the process fast enough to not bottleneck the stream.

### Moderation Rules

| Condition | Behavior |
|-----------|----------|
| Donation >= $20 and non-anonymous | Enters moderation queue as `pending`. Operator must approve or block before auto-approve timer expires. |
| Donation < $20 | Auto-processed. Name never shown on stream overlay regardless of moderation. Appears in moderation feed grayed out for awareness. |
| Anonymous donation (any amount) | Marked with anonymous icon. Skips moderation entirely. Name is never shown on stream. Amount still counted. |
| Blocked donation | Name never shown on stream overlay. Amount still counted toward total. Entry shown with strikethrough in feed. |
| Approved donation | Name immediately sent to stream overlay for on-screen display. |
| No action taken (timer expires) | Auto-approved. Name appears on stream overlay. |

### Data Model

```
ModerationEntry {
  id: string (uuid)
  donationId: string           // references the Donation
  donorName: string
  amount: number
  isAnonymous: boolean
  status: "pending" | "approved" | "blocked" | "auto-approved" | "auto-processed"
  createdAt: timestamp
  resolvedAt: timestamp | null
  resolvedBy: "operator" | "auto" | "system"
  autoApproveAt: timestamp     // when the countdown expires
}

Blocklist {
  names: string[]              // case-insensitive list of blocked donor names
}
```

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/moderation/pending` | List all pending moderation entries |
| POST | `/api/moderation/:id/approve` | Approve a donation for on-screen display |
| POST | `/api/moderation/:id/block` | Block a donation from on-screen display |
| GET | `/api/moderation/blocklist` | Get the current blocklist of names |
| POST | `/api/moderation/blocklist` | Add a name to the blocklist |
| DELETE | `/api/moderation/blocklist/:name` | Remove a name from the blocklist |
| PATCH | `/api/moderation/settings` | Update moderation settings (auto-approve toggle, delay) |
| GET | `/api/moderation/settings` | Get current moderation settings |

### WebSocket Events

| Event | Direction | Payload |
|-------|-----------|---------|
| `moderation:new` | Server -> Client | `{ entry }` -- new donation requiring moderation |
| `moderation:resolved` | Server -> Client | `{ entryId, status }` -- entry was approved/blocked/auto-approved |
| `moderation:countdown-tick` | Server -> Client | `{ entryId, secondsRemaining }` -- countdown update (sent every second for pending entries) |
| `moderation:blocklist-updated` | Server -> Client | `{ blocklist }` -- blocklist was changed |
| `moderation:settings-updated` | Server -> Client | `{ settings }` -- moderation settings changed |

### Moderation Controls

1. **Approve Button** (green): Tapping sends `POST /api/moderation/:id/approve`. The donor name is immediately broadcast to the overlay app for on-screen display.
2. **Block Button** (red): Tapping sends `POST /api/moderation/:id/block`. The donation amount still counts; the name is never shown.
3. **Quick-Block Swipe**: Swiping left on a moderation entry triggers a block action without tapping the button.
4. **Quick-Approve Swipe**: Swiping right on a moderation entry triggers an approve action.
5. **Add to Blocklist**: A small menu option on each entry (e.g., long-press or `...` menu) allows adding the donor name directly to the blocklist. Future donations from that name will be auto-blocked.
6. **Auto-Approve Toggle**: In the moderation feed header, a toggle to enable or disable auto-approve. When disabled, all moderation entries remain pending indefinitely until the operator acts.
7. **Auto-Approve Delay Selector**: Dropdown next to the toggle to configure the countdown duration: 5s, 10s, 15s, or 30s. Default is 10s.
8. **Blocklist Management**: A button to open a modal listing all blocked names. Names can be removed from the blocklist in this modal. Names can also be added manually via a text input.

### Notification & Alert Behavior

| Trigger | Alert |
|---------|-------|
| New donation >= $20, non-anonymous | Phone vibrates (Vibration API). Prominent in-app banner briefly flashes at top of screen. |
| Badge on Donation Dashboard tab | Shows count of pending moderation entries (e.g., red circle with "3"). Clears when all pending items are resolved. |
| Countdown in last 3 seconds | The moderation entry gets urgent styling: pulsing amber border, countdown text turns red. |
| Donation auto-approves | Brief toast notification: "Auto-approved: [Name] - $[Amount]". |
| Donation blocked | Entry transitions to strikethrough styling with a muted color. |

### Moderation Settings

```json
{
  "autoApproveEnabled": true,
  "autoApproveDelay": 10,
  "moderationThreshold": 20,
  "vibrateOnNew": true
}
```

- `autoApproveEnabled`: When `true`, pending donations auto-approve after the delay. When `false`, they stay pending until the operator acts.
- `autoApproveDelay`: Seconds before auto-approve (5, 10, 15, or 30).
- `moderationThreshold`: Dollar amount at or above which donations enter the moderation queue. Default $20.
- `vibrateOnNew`: Whether the phone vibrates on new moderation items. Uses the Vibration API (`navigator.vibrate(200)`).

---

## Settings / Status

The Settings/Status panel is accessed via a gear icon in the top-right corner of the status bar. It opens as a slide-over panel or full-screen modal.

### Connection Status

| Indicator | Source | Green | Yellow | Red |
|-----------|--------|-------|--------|-----|
| WebSocket | PWA -> Express API | Connected | Reconnecting | Disconnected |
| OBS | Express API -> OBS WebSocket | Connected | N/A | Disconnected |
| Stripe | Express API webhook status | Webhook verified | Untested | Error/unreachable |

- Each indicator is a colored dot with a label.
- The same indicators are summarized in the persistent top status bar (dots only, no labels).

### Simulation Controls

| Control | Description |
|---------|-------------|
| Start/Stop Simulation | Toggle to generate fake donation events. **Start Simulation button is disabled when `isLive === true`.** Shows warning text: "Cannot simulate during live event." If simulation was running when go-live fires, it stops automatically and the UI reflects this. |
| Set Goal | Numeric input to set the fundraising goal amount |
| Set Window Duration | Time picker to set how long the fundraising window lasts |
| Reset Totals | Reset donation total to $0 (confirmation required) |

### Additional Settings

| Setting | Description |
|---------|-------------|
| Server URL | Display (not editable at runtime) showing the Express API URL the PWA is connected to |
| Force Reconnect | Button to manually drop and re-establish the WebSocket connection |
| App Version | Build version for debugging |

---

## Technical Architecture

### System Diagram

```
+------------------+          +--------------------+         +---------+
|                  |  WS/REST |                    |  OBS WS |         |
|   Remote PWA     | <------> |   Express API      | <-----> |   OBS   |
|   (Phone)        |          |   (localhost:4000)  |         |         |
|                  |          |                    |         +---------+
+------------------+          +--------------------+
                                    |         ^
                                    |         |
                                    v         |
                              +-----------+   |
                              |  Stripe   |---+
                              |  Webhook  |
                              +-----------+
```

### Communication Protocols

1. **WebSocket (primary)**: Persistent connection from PWA to Express API for real-time state sync. Used for:
   - Receiving state updates (active scene, active overlay, donations, Q&A changes)
   - Receiving connection health pings
   - Receiving moderation events (new entries, countdown ticks, resolutions, blocklist updates)

2. **REST (secondary)**: Used for one-off imperative actions where request/response semantics are clearer:
   - Triggering scene macros
   - Deploying/dismissing overlays
   - Adding Q&A questions
   - Pushing announcements
   - Fetching overlay list and thumbnails
   - Fetching initial state on connect/reconnect
   - Approving/blocking moderation entries
   - Managing the blocklist (view, add, remove)
   - Updating moderation settings (auto-approve toggle, delay)

### State Management

The PWA maintains a local state store synchronized with the Express API:

```
AppState {
  connection: {
    websocket: "connected" | "reconnecting" | "disconnected"
    obs: "connected" | "disconnected"
    stripe: "ok" | "error" | "untested"
  }
  scene: {
    active: string          // current macro/scene name
    transition: "fade" | "cut"
  }
  overlay: {
    active: OverlayInfo | null
    available: OverlayInfo[]
  }
  qa: {
    queue: Question[]
    onScreen: Question | null
    history: Question[]
  }
  announcements: {
    onScreen: Announcement | null
    history: Announcement[]
  }
  donations: {
    total: number
    goal: number
    windowEndsAt: string
    recent: Donation[]
    milestone: { target: number, progress: number }
    simulationActive: boolean
  }
  moderation: {
    pending: ModerationEntry[]
    resolved: ModerationEntry[]
    blocklist: string[]
    settings: {
      autoApproveEnabled: boolean
      autoApproveDelay: number
      moderationThreshold: number
      vibrateOnNew: boolean
    }
  }
}
```

### WebSocket Protocol

- **Connection**: `ws://<server-ip>:4000?token=SECRET` (token is required; see [Security Considerations](#security-considerations))
- **Heartbeat**: Server sends `ping` every 30 seconds. Client responds with `pong` within 10 seconds or the server considers the connection dead.
- **State Sync**: On initial connection and on reconnect, the client sends `{ type: "sync" }`. The server responds with the full `AppState` payload.
- **Event Format**: All events use a consistent envelope:

```json
{
  "type": "event-name",
  "payload": { ... },
  "timestamp": "2026-03-28T18:30:00.000Z"
}
```

### Error Handling

| Scenario | Behavior |
|----------|----------|
| REST call fails (network) | Show toast with error message. Retry button on the toast. Do not change local state. |
| REST call fails (4xx/5xx) | Show toast with server error message. Log to console. |
| WebSocket drops | Switch to "reconnecting" state. Show banner. Exponential backoff reconnect (1s, 2s, 4s, 8s, max 30s). On reconnect, request full state sync. |
| WebSocket message parse error | Log to console. Ignore malformed message. |
| OBS disconnected (reported by server) | Show red indicator for OBS. Scene buttons remain tappable (they queue on the Express API). Toast: "OBS disconnected -- actions may not take effect." |
| Macro execution error | Server returns error response. Toast: "Macro failed: [reason]". Button stays in previous state. |

---

## PWA Requirements

### Service Worker

- Precache the app shell (HTML, CSS, JS, icons).
- Cache overlay thumbnails with a cache-first strategy (thumbnails are static during the stream).
- Network-first for API calls (no stale data for state-sensitive operations).
- Provide an offline fallback page if the app is opened with no network.

### Web App Manifest

```json
{
  "name": "Shooters Shoot Remote",
  "short_name": "SS Remote",
  "description": "Live stream production control surface",
  "start_url": "/remote",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#0a0a0a",
  "theme_color": "#1a1a2e",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/icons/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

### Installation

- On first visit, the app should show an "Install" prompt banner (custom, not the browser default).
- On iOS Safari, show instructions: "Tap Share > Add to Home Screen" (iOS does not support automatic install prompts).
- Once installed, the app opens in standalone mode (no browser chrome).

### Viewport & Display

- `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no">`
- Support safe areas on notched iPhones (CSS `env(safe-area-inset-*)` for tab bar and status bar).
- Lock to portrait orientation via manifest and CSS.
- Dark theme by default (reduces glare when operating in dim environments).

---

## Network Requirements

### LAN Access

- The Express API runs on the OBS machine (e.g., `192.168.1.x:4000`).
- The Remote PWA is served from the same Express server or from the Nx dev server on the same machine.
- The operator's phone must be on the same Wi-Fi network as the OBS machine.
- The PWA connects to the Express API using the LAN IP (not `localhost`).

### ngrok Tunnel (Fallback)

- If the operator's phone cannot reach the LAN (e.g., using cellular data), an ngrok tunnel provides external access.
- The tunnel URL is configured in the PWA at startup (environment variable or settings page).
- ngrok adds latency (~100-200ms). This is acceptable for this use case.

### Bandwidth

- WebSocket messages are small JSON payloads (< 1KB each). Minimal bandwidth.
- Overlay thumbnails are the heaviest assets (~50-200KB each). Loaded once and cached.
- No video streaming through the PWA. All video goes through OBS directly.

### Mixed Content Constraint

- If serving the PWA over HTTPS (e.g., via Tailscale), WebSocket connections must also use WSS (secure WebSocket) -- browsers block mixed content (HTTPS page opening a plain `ws://` connection). The WebSocket must go through Tailscale as well in this case.
- For simplicity, serve the PWA from `http://` on the LAN and use it as a browser tab or installed PWA. Alternatively, configure Tailscale for full HTTPS + WSS end-to-end.

### Security Considerations

- The PWA is a control surface with full production access. It must not be publicly accessible without protection.
- **Required**: A shared secret token must be passed as a query parameter on WebSocket connect (`ws://localhost:4000?token=SECRET`) and as a Bearer token on REST calls. The Express API rejects connections and requests that do not include a valid token.
- The token is configured in the Express API environment (`AUTH_TOKEN`) and entered once in the PWA settings screen, where it is stored in localStorage.
- Over LAN, this prevents unauthorized devices on the same network from controlling the stream. Over ngrok, it prevents random internet users from controlling the stream.

---

## Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Framework | React 18+ | Component model fits the tab-based UI. Available in the Nx workspace. |
| State Management | Zustand or React Context + useReducer | Lightweight. No need for Redux complexity. Zustand preferred for WebSocket integration. |
| Styling | Tailwind CSS | Rapid mobile-first styling. Utility classes for touch targets and responsive layout. |
| WebSocket Client | Native WebSocket API (wrapped in reconnecting logic) | The server uses the `ws` library; the client uses the native browser WebSocket API. |
| HTTP Client | `fetch` API | No need for Axios; native fetch is sufficient. |
| PWA Tooling | Workbox (via `@vite-plugin-pwa` or manual config) | Industry standard for service worker generation and caching strategies. |
| Build | Nx + Vite | Fast builds, HMR during development. Consistent with monorepo tooling. |
| Icons | Lucide React or Heroicons | Clean, recognizable iconography. Tree-shakeable. |
| Drag & Drop (Q&A reorder) | `@dnd-kit/core` | Lightweight, touch-optimized drag and drop. Nice-to-have feature. |
| Swipe Gestures (Moderation) | `@use-gesture/react` + Framer Motion | Touch-optimized swipe detection for quick-approve/quick-block on moderation entries. |
| Animations | CSS transitions + Framer Motion (minimal) | Smooth scene indicator transitions and donation counter animations. |

### Project Structure (within Nx monorepo)

```
apps/
  remote/
    public/
      manifest.json
      icons/
    src/
      main.tsx
      App.tsx
      components/
        StatusBar.tsx
        TabBar.tsx
        ConfirmDialog.tsx
      tabs/
        SceneControl/
          SceneControl.tsx
          SceneButton.tsx
          TransitionSelector.tsx
        GraphicsLibrary/
          GraphicsLibrary.tsx
          OverlayGrid.tsx
          OverlayPreview.tsx
        QA/
          QA.tsx
          QuestionInput.tsx
          QuestionQueue.tsx
          QuestionHistory.tsx
        Announcements/
          Announcements.tsx
          AnnouncementInput.tsx
          AnnouncementHistory.tsx
        DonationDashboard/
          DonationDashboard.tsx
          TotalDisplay.tsx
          Countdown.tsx
          MilestoneBar.tsx
          DonationFeed.tsx
          ModerationFeed.tsx
          ModerationEntry.tsx
          ModerationControls.tsx
          BlocklistModal.tsx
      settings/
        SettingsPanel.tsx
        ConnectionStatus.tsx
        SimulationControls.tsx
      hooks/
        useWebSocket.ts
        useAppState.ts
        useDonations.ts
        useSceneControl.ts
        useOverlays.ts
        useQA.ts
        useAnnouncements.ts
        useModeration.ts
      services/
        api.ts
        websocket.ts
      store/
        index.ts
        slices/
      types/
        index.ts
      styles/
        globals.css
```

---

## Acceptance Criteria

### Scene Control

- [ ] AC-1: Tapping a scene button sends the current transition type to `POST /api/macros/:name` where `:name` is the macro ID (e.g., `POST /api/macros/go-live`).
- [ ] AC-2: The currently active scene button is visually distinct from inactive buttons (different background color, border, or animation).
- [ ] AC-3: When the active scene changes (via WebSocket event from server), the UI updates within 500ms.
- [ ] AC-4: Tapping "Go Live" shows a confirmation dialog. The macro only fires on explicit confirmation.
- [ ] AC-5: Tapping "Outro" shows a confirmation dialog. The macro only fires on explicit confirmation.
- [ ] AC-6: The transition selector (Fade/Cut) persists its selection across tab switches.
- [ ] AC-7: All scene buttons are at least 48x48 CSS pixels (WCAG touch target minimum) and visually at least 64px tall.

### Graphics Library

- [ ] AC-8: The overlay grid loads thumbnails from `GET /api/overlays` and displays them in a responsive 3-column grid.
- [ ] AC-9: Tapping a thumbnail opens a full-size preview modal.
- [ ] AC-10: Tapping "Deploy" in the preview sends `POST /api/overlays/deploy` and closes the modal.
- [ ] AC-11: The currently deployed overlay shows a "LIVE" badge on its thumbnail.
- [ ] AC-12: Tapping "Dismiss" sends `POST /api/overlays/dismiss` and clears the active overlay indicator.
- [ ] AC-13: Category filter chips filter the grid without a full reload.
- [ ] AC-14: If no overlays are available, a helpful empty state message is shown.

### Q&A System

- [ ] AC-15: Submitting the question form adds a question to the queue via `POST /api/qa/questions`.
- [ ] AC-16: The queue displays all queued questions in order with "Push" and "Delete" buttons on each.
- [ ] AC-17: Tapping "Push" on a queue item sends `POST /api/qa/questions/:id/push` and the question moves to "on-screen" status.
- [ ] AC-18: Only one question is on-screen at a time. Pushing a new question dismisses the previous one.
- [ ] AC-19: Tapping "Dismiss" removes the on-screen question and moves it to history.
- [ ] AC-20: The history section displays previously shown questions sorted by most recent.
- [ ] AC-21: The question input field clears after successful submission.

### Announcements

- [ ] AC-22: Submitting the announcement form sends `POST /api/announcements` and the announcement appears on-screen.
- [ ] AC-23: Tapping "Dismiss" removes the on-screen announcement.
- [ ] AC-24: Announcement history displays all past announcements.
- [ ] AC-25: The input field clears after successful submission.

### Donation Dashboard

- [ ] AC-26: The total raised number updates in real time as `donation:new` events arrive over WebSocket.
- [ ] AC-27: The countdown timer counts down every second and shows "ENDED" when the window expires.
- [ ] AC-28: The milestone progress bar reflects the current progress toward the next $100 mark.
- [ ] AC-29: New donations animate into the recent donations feed at the top of the list.
- [ ] AC-30: The simulation toggle sends a request to start/stop simulation mode on the Express API.
- [ ] AC-31: The feed displays a maximum of 50 recent donations (older ones are removed from the DOM).

### Donor Moderation

- [ ] AC-32m: The moderation feed shows pending donations (>=$20, non-anonymous) with a visible auto-approve countdown timer.
- [ ] AC-33m: Tapping the Approve button sends `POST /api/moderation/:id/approve` and triggers immediate on-screen display of the donor name.
- [ ] AC-34m: Tapping the Block button sends `POST /api/moderation/:id/block` and prevents the donor name from appearing on-screen. The donation amount is still counted.
- [ ] AC-35m: Swiping left on a moderation entry triggers a block action (quick-block gesture).
- [ ] AC-36m: Swiping right on a moderation entry triggers an approve action (quick-approve gesture).
- [ ] AC-37m: The blocklist is viewable and editable via a modal accessible from the moderation feed.
- [ ] AC-38m: A donor name can be added to the blocklist directly from a moderation entry (long-press or menu).
- [ ] AC-39m: The auto-approve delay is configurable via dropdown (5s, 10s, 15s, 30s) and persists across tab switches.
- [ ] AC-40m: The auto-approve toggle can be switched off, causing all pending entries to remain pending until manually resolved.
- [ ] AC-41m: A badge on the Donation Dashboard tab shows the count of pending moderation items. The badge clears when all items are resolved.
- [ ] AC-42m: The phone vibrates (Vibration API) when a new donation enters the moderation queue (>=$20, non-anonymous).
- [ ] AC-43m: Anonymous donations appear in the moderation feed with a distinct icon and no Approve/Block buttons.
- [ ] AC-44m: Donations below $20 appear in the moderation feed grayed out with an "(auto)" label and require no operator action.
- [ ] AC-45m: When a pending entry's countdown reaches the last 3 seconds, the entry displays urgent styling (pulsing amber border, red countdown text).
- [ ] AC-46m: Blocked donations are displayed with strikethrough text styling in the moderation feed.
- [ ] AC-47m: Auto-approved donations trigger a brief toast notification confirming the auto-approval.

### Settings / Status

- [ ] AC-32: The settings panel shows connection status for WebSocket, OBS, and Stripe with colored indicators.
- [ ] AC-33: Connection status updates in real time as connections change.
- [ ] AC-34: The "Force Reconnect" button drops the WebSocket and re-establishes the connection.
- [ ] AC-35: Simulation controls (start/stop, set goal, set window) send the appropriate API calls.
- [ ] AC-36: Resetting totals requires a confirmation dialog.

### PWA

- [ ] AC-37: The app is installable on iOS Safari (Add to Home Screen) and Android Chrome (install prompt).
- [ ] AC-38: When installed, the app opens in standalone mode (no browser chrome).
- [ ] AC-39: The service worker caches the app shell for offline access to the UI.
- [ ] AC-40: On first load, the app shows an install prompt or instructions.

### Network & Resilience

- [ ] AC-41: The WebSocket auto-reconnects with exponential backoff (1s, 2s, 4s, 8s, capped at 30s) on disconnection.
- [ ] AC-42: On reconnect, the app requests and applies a full state sync from the server.
- [ ] AC-43: A visible "Reconnecting..." banner appears when the WebSocket is disconnected.
- [ ] AC-44: REST call failures show a toast notification with the error message.
- [ ] AC-45: The app functions over LAN (direct IP) and over ngrok tunnel.

### Mobile & Touch

- [ ] AC-46: The app is fully usable in portrait orientation on screens 375px wide and larger.
- [ ] AC-47: All interactive elements meet the 48x48px minimum touch target size.
- [ ] AC-48: Tab switching is possible via bottom tab bar taps and horizontal swipe gestures.
- [ ] AC-49: Safe area insets are respected on notched devices (iPhone X and later).
- [ ] AC-50: The app uses a dark theme by default.

---

## Appendix: Scene Macro Sequence Example

To illustrate how a single button tap translates into a coordinated production action:

**Operator taps "Go Live" and confirms.**

```
1. PWA sends: POST /api/macros/go-live
   Body: { "transition": "fade" }

2. Express API receives the request and executes the macro:
   a. OBS WebSocket: SetCurrentProgramScene("Main Camera")
      with transition override = "Fade", duration = 500ms
   b. OBS WebSocket: SetSourceFilterEnabled("standby-graphic", false)
   c. OBS WebSocket: SetInputMute("Main Mic", false)
   d. Internal: Set overlay state to null (clear any standby overlay)

3. Express API confirms scene change via OBS event listener.

4. Express API broadcasts over WebSocket:
   { "type": "scene:changed", "payload": { "active": "go-live" } }

5. PWA receives the event. Updates local state. "Go Live" button highlights.
```

Total latency budget: < 300ms from tap to visual confirmation on the PWA (excluding OBS transition animation time).

---

## Appendix: Risk Mitigation for Live Event

| Risk | Mitigation |
|------|-----------|
| Phone battery dies | Keep phone plugged in. PWA is lightweight (no video decoding). |
| Wi-Fi drops mid-stream | Auto-reconnect. Fallback: ngrok over cellular. OBS continues last scene until reconnected. |
| OBS crashes | Express API detects OBS disconnect. PWA shows red OBS indicator. Operator restarts OBS manually (or via remote desktop as last resort). Express API reconnects automatically. |
| Wrong button press | Confirmation on destructive actions. Non-destructive actions are instantly reversible (just tap the correct scene). |
| Overlay deploy fails | Toast error. Retry button. Fallback: use OBS directly if all else fails. |
| Stripe webhook goes down | Donations still process (Stripe handles payment). Dashboard stops updating. The "donation:simulate" mode can fill the visual gap. |
| Multiple operators (accidental) | Auth token limits access. Only one Remote PWA should be connected. Server could enforce single-client mode. |
| Offensive donor name displayed on stream | Moderation feed catches >=$20 donations before they hit the overlay. Auto-approve delay (default 10s) gives operator time to block. Blocklist auto-blocks known bad names. Under-$20 donations never show names. |
| Operator misses moderation item | Phone vibrates on new items. Badge count on Donation tab. Urgent styling in last 3 seconds. Auto-approve is a safe default for non-offensive names. |
