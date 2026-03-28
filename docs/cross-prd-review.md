# Cross-PRD Consistency Review

**Date:** 2026-03-28
**Scope:** PRD-0 through PRD-5 + OBS Research Document
**Reviewer:** System Architect (automated cross-reference analysis)

---

## 1. Conflicts & Contradictions

### 1.1 Express API Port: 4000 vs 3069

**Severity: CRITICAL**

PRD-0 (Infrastructure) assigns the Express API to port **4000** throughout the document -- in the port allocation table, the architecture diagram, the `.env.example`, the firewall rules, and the ngrok/Stripe CLI commands.

PRD-2 (Express API) assigns the Express API to port **3069** in its port configuration table (Section 3.4), its Stripe CLI example (`stripe listen --forward-to localhost:3069/webhooks/stripe`), and its environment variables section (`PORT=3069`).

PRD-3 (Remote PWA) references the Express API at port **3000** in two separate places: the system diagram (`localhost:3000`) and the WebSocket connection URL (`ws://<server-ip>:3000/ws/remote`).

Three different ports for the same service across three PRDs. This will cause connection failures on day one.

**Resolution:** Pick one port and update all three PRDs. Port 4000 (from PRD-0) is the most consistently used and fits the 4xxx allocation scheme.

---

### 1.2 WebSocket Message Format: Two Incompatible Schemas

**Severity: CRITICAL**

PRD-0 (`@shootersshoot/types`, `ws-messages.ts`) defines WebSocket messages using a discriminated union with `SCREAMING_SNAKE_CASE` type names:

```
{ type: 'SCENE_SWITCH', scene: SceneName }
{ type: 'MACRO', id: string }
{ type: 'OVERLAY_UPDATE', target: OverlayTarget, data: unknown }
{ type: 'DONATION', donation: Donation }
{ type: 'DONATION_STATE', state: DonationState }
{ type: 'HEARTBEAT' }
{ type: 'STATE_SYNC', state: FullState }
```

PRD-2 (Express API) defines a completely different message envelope with `kebab-case` event names and a `{ type, data, timestamp, id }` wrapper:

```
{ type: "donation:new", data: { ... }, timestamp: ..., id: "msg-uuid" }
{ type: "donation:milestone", data: { ... }, timestamp: ..., id: "msg-uuid" }
{ type: "overlay:push", data: { overlayType, content }, ... }
{ type: "macro:trigger", data: { macro: "go-live" } }
```

PRD-4 (Overlay App) follows PRD-2's convention (`donation:new`, `overlay:push`, `overlay:dismiss`, etc.).

PRD-3 (Remote PWA) is inconsistent internally -- the Scene Control section uses `macro:go-live` as the macro name, but the WebSocket protocol section references the PRD-2 convention.

**Resolution:** Adopt PRD-2's envelope format (`{ type, data, timestamp, id }` with `colon:separated` event names) as the canonical standard and update the `@shootersshoot/types` definitions in PRD-0 to match.

---

### 1.3 Macro Name Collisions Between PRD-0 and PRD-2

**Severity: IMPORTANT**

PRD-0's `@shootersshoot/macros` library defines macros with these IDs:

```
fundraising-highlight, coach-intro, donation-alert, qa-show, qa-hide,
break-start, break-end, pause-toggle, emergency-cut
```

PRD-2's macro engine defines macros with these names:

```
go-live, go-to-break, show-qa, show-milestone, go-to-pause,
show-intro, show-outro
```

PRD-3 (Remote PWA) references a third set of names in the Scene Macros table:

```
macro:go-live, macro:coach-overlay, macro:intro, macro:outro,
macro:fundraising-highlight, macro:pause, macro:break, macro:qa
```

There is no single authoritative macro list. Some macros appear in only one PRD (e.g., `emergency-cut` in PRD-0, `coach-overlay` in PRD-3, `show-milestone` in PRD-2). The `show-milestone` macro in PRD-2 has no corresponding button in PRD-3's Remote PWA -- it fires automatically from the donation engine instead.

**Resolution:** Consolidate all macro definitions into one authoritative table in PRD-2 (the macro engine owner). PRD-0's `@shootersshoot/macros` library should contain the definitions; PRD-2 should document them; PRD-3 should only reference the buttons needed on the remote.

---

### 1.4 Donation State: Dollars vs Cents

**Severity: CRITICAL**

PRD-0's `@shootersshoot/types` defines `Donation.amount` in **cents** and `DonationState.total` in **cents**:

```typescript
// PRD-0
interface Donation { amount: number; /* cents */ }
interface DonationState { total: number; /* cents */ }
```

PRD-2 defines `Donation.amount` in **dollars** and `DonationState.total` in **dollars**:

```typescript
// PRD-2
interface Donation { amount: number; /* In dollars (e.g., 25.00) */ }
interface DonationState { total: number; /* Running total in dollars (e.g., 427.00) */ }
```

PRD-4 (Overlay App) shows amounts in dollars in its WebSocket examples (e.g., `"amount": 25`, `"total": 1250`).

This is a data integrity issue. If one module stores cents and another reads it as dollars, every display will be off by 100x.

**Resolution:** Pick dollars as the canonical unit (simpler for display, matches Stripe metadata after division), and update PRD-0's type definitions. Add a comment on the Stripe handler that converts from cents at the boundary.

---

### 1.5 OBS Browser Source URLs Don't Match Overlay App Routes

**Severity: IMPORTANT**

PRD-0 (OBS Configuration, Sources by Scene) defines these browser source URLs:

```
http://localhost:4100/donation-ticker
http://localhost:4100/donation-alert
http://localhost:4100/milestone-bar
http://localhost:4100/lower-third
http://localhost:4100/fundraising-highlight
http://localhost:4100/countdown
http://localhost:4100/qa-display
```

PRD-4 (Overlay App) defines these routes:

```
/overlay/lower-third/qa
/overlay/lower-third/announcement
/overlay/lower-third/donation
/overlay/lower-third/fundraising
/overlay/fullscreen/milestone
/overlay/fullscreen/alert
```

Not a single URL matches. The PRD-0 OBS scene collection would load 404 pages in every browser source.

Additionally, PRD-0 lists 7 browser source routes while PRD-4 defines 6 overlay routes. The `donation-alert` and `countdown` routes from PRD-0 do not exist in PRD-4. The `announcement` and `alert` routes in PRD-4 do not appear in PRD-0's OBS config.

**Resolution:** Update PRD-0's OBS scene collection to use PRD-4's route paths. Reconcile the route catalog -- decide whether `donation-alert` is a separate route or handled by the donation ticker, and whether `countdown` is a separate route or part of the break scene.

---

### 1.6 Package Manager: npm vs pnpm

**Severity: MINOR**

PRD-0 uses **npm** throughout (npm install, npm workspaces). PRD-1 uses **npm**. PRD-5 (Remotion) specifies **pnpm** as the package manager in the tech stack table (`pnpm 9.x`).

**Resolution:** Pick npm (as PRD-0 specifies) and update PRD-5's tech stack table.

---

### 1.7 Monorepo Tooling: Nx vs Turborepo vs npm Workspaces

**Severity: IMPORTANT**

PRD-0 uses **Nx** throughout with Nx-specific conventions (project.json, nx.json, `@nx/*` plugins, `npx nx run-many`).

PRD-2's tech stack lists "Turborepo or npm workspaces" as the monorepo tool.

PRD-5 references `packages/` as the top-level directory for apps (consistent with pnpm workspaces), while PRD-0 uses `apps/` and `libs/`.

**Resolution:** Standardize on Nx as specified in PRD-0. Update PRD-2 and PRD-5 to reference Nx conventions and the `apps/` + `libs/` directory structure.

---

### 1.8 Folder Structure: apps/ vs packages/

**Severity: IMPORTANT**

PRD-0 uses:
```
apps/api/
apps/remote/
apps/overlay/
apps/design-harness/
apps/remotion/
libs/types/
libs/obs-client/
libs/donation-engine/
libs/macros/
libs/overlay-components/
libs/ui/
```

PRD-2 uses:
```
packages/@shootersshoot/server
packages/@shootersshoot/macros
packages/@shootersshoot/obs-client
packages/@shootersshoot/remote
packages/@shootersshoot/overlay
```

PRD-5 uses:
```
packages/remotion-app/
packages/overlay-components/
packages/express-api/
```

Three different directory structures.

**Resolution:** Adopt PRD-0's `apps/` + `libs/` structure as the standard. It is the most detailed and internally consistent.

---

### 1.9 Design Harness: Playwright vs html2canvas

**Severity: MINOR**

PRD-1 (Design Harness) specifies **Playwright** for PNG export (Section 9 Tech Stack).

PRD-0 references **html2canvas / dom-to-image** for PNG export in the Design Harness folder structure comments.

**Resolution:** Use Playwright as PRD-1 specifies -- it provides more reliable full-page screenshots with correct font rendering.

---

### 1.10 WebSocket: Native vs Socket.IO vs ws

**Severity: MINOR**

PRD-0 and PRD-2 specify the **ws** library for the server side. PRD-3 (Remote PWA) says "Native WebSocket API or `socket.io-client` if the server uses Socket.IO". PRD-4 (Overlay App) explicitly says "No socket.io dependency; raw WebSocket is sufficient."

This is not a hard conflict -- all PRDs lean toward native/ws -- but PRD-3 leaves the door open for Socket.IO when the server is confirmed to use ws.

**Resolution:** Remove the Socket.IO mention from PRD-3. The server uses ws; clients use native WebSocket.

---

### 1.11 Heartbeat Interval: 15s vs 30s

**Severity: MINOR**

PRD-2 (Express API) specifies heartbeat pings every **30 seconds** with a 10-second timeout.

PRD-3 (Remote PWA) references heartbeat pings every **15 seconds** with 3-missed-ping detection.

**Resolution:** Use one heartbeat interval. The 30-second interval with 10-second timeout from PRD-2 (the server) is authoritative.

---

### 1.12 WebSocket Reconnect Backoff Cap: 15s vs 30s

**Severity: MINOR**

PRD-0 specifies max backoff of **30s** for the Remote PWA and Overlay App.

PRD-3 specifies max backoff of **30s** for the Remote PWA.

PRD-4 specifies max backoff of **15s** for the Overlay App.

**Resolution:** Standardize on 15s for the Overlay App (it runs on localhost, so a 30s wait is unnecessary) and 30s for the Remote PWA (which may be on a flaky phone connection).

---

### 1.13 Styling: CSS Modules vs Tailwind

**Severity: MINOR**

PRD-1 (Design Harness) and PRD-4 (Overlay App) both specify **CSS Modules**.

PRD-3 (Remote PWA) specifies **Tailwind CSS**.

PRD-0 (Infrastructure) does not mandate a choice.

This is acceptable -- different apps can use different styling approaches -- but the `@shootersshoot/overlay-components` shared library uses CSS Modules (per PRD-0 and PRD-4) and is consumed by apps using both approaches. This is fine as long as the shared library does not use Tailwind utility classes.

**Resolution:** No change needed, but note that overlay-components must stick to CSS Modules since it is consumed by non-Tailwind apps.

---

## 2. Gaps

### 2.1 Q&A and Announcement Endpoints Not Defined in PRD-2

**Severity: CRITICAL**

PRD-3 (Remote PWA) calls these API endpoints:

```
POST /api/qa/questions
GET  /api/qa/questions
POST /api/qa/questions/:id/push
POST /api/qa/questions/:id/dismiss
DELETE /api/qa/questions/:id
PATCH /api/qa/questions/reorder

POST /api/announcements
POST /api/announcements/:id/dismiss
GET  /api/announcements
```

PRD-2 (Express API) does not define any Q&A or Announcement endpoints in its API Reference (Section 11). The API reference covers Stripe webhooks, macros, overlays, donations, simulation, and health -- but Q&A and announcements are completely missing.

PRD-3 also defines WebSocket events (`qa:question-added`, `qa:question-pushed`, `qa:question-dismissed`, `qa:queue-updated`, `announcement:pushed`, `announcement:dismissed`) that are not listed in PRD-2's WebSocket protocol.

**Resolution:** Add Q&A and Announcement sections to PRD-2's API Reference and WebSocket Protocol.

---

### 2.2 Graphics Library Endpoints Not Defined in PRD-2

**Severity: IMPORTANT**

PRD-3 calls:

```
GET  /api/overlays              (list overlay images)
GET  /api/overlays/:id/thumbnail (get thumbnail)
POST /api/overlays/deploy       (deploy an overlay to OBS)
POST /api/overlays/dismiss      (remove active overlay)
```

PRD-2 defines a different overlay API:

```
POST   /api/overlays/:type     (push content to a dynamic overlay)
DELETE /api/overlays/:type     (dismiss a dynamic overlay)
```

These are fundamentally different operations. PRD-3's overlay API manages static PNG images from the filesystem. PRD-2's overlay API pushes content to dynamic browser-source overlays via WebSocket. Both are needed, but PRD-2 does not define the static image management API at all.

**Resolution:** Add a "Graphics Library" section to PRD-2's API Reference for the static image file operations (list, thumbnail, deploy, dismiss).

---

### 2.3 Donation Summary Endpoint Missing from PRD-2

**Severity: IMPORTANT**

PRD-3 (Remote PWA) fetches initial donation state via `GET /api/donations/summary` on load/reconnect. PRD-2 defines `GET /api/donations` (returns DonationState) and `GET /api/donations/log`, but there is no `/api/donations/summary` endpoint. The response shape PRD-3 expects (with fields like `windowEndsAt`, `recentDonations`, `currentMilestone`, `simulationActive`) is more comprehensive than what PRD-2's `GET /api/donations` returns.

**Resolution:** Either rename PRD-3's endpoint to `GET /api/donations` and expand PRD-2's response shape, or add `GET /api/donations/summary` to PRD-2 with the full response shape PRD-3 needs.

---

### 2.4 Macro Trigger Endpoint: Path Mismatch

**Severity: IMPORTANT**

PRD-2 defines macro triggering via: `POST /api/macros/:name`

PRD-3 references: `POST /api/macros/trigger` (in acceptance criteria AC-1)

These are different URL shapes. PRD-2 passes the macro name as a URL parameter; PRD-3 implies a fixed endpoint with the macro name in the body.

**Resolution:** Align PRD-3 to use PRD-2's `POST /api/macros/:name` pattern, or decide on one approach and update both.

---

### 2.5 Who Tells OBS to Play the Milestone Video?

**Severity: IMPORTANT**

PRD-5 (Remotion) describes the milestone flow: Express detects milestone -> triggers Remotion render -> render completes -> "Express tells OBS (via obs-websocket) to set the media source file path and play it."

However, PRD-2 (Express API) does not define any endpoint or handler for this. There is no OBS integration logic for playing media source files after a Remotion render completes. The `obs-client` methods in PRD-2 include `setSourceFile(sourceName, filePath)` but the Remotion render completion callback that would invoke it is not defined anywhere.

**Resolution:** Add a render-completion handler to PRD-2 that: (a) listens for render job completion, (b) calls `setSourceFile` on the OBS media source, and (c) optionally switches scenes or triggers playback.

---

### 2.6 Render Endpoints Not Defined in PRD-2

**Severity: IMPORTANT**

PRD-5 defines `POST /api/render` and `GET /api/render/:jobId` as Express API endpoints. PRD-2 does not include these endpoints in its API Reference.

**Resolution:** Add the render endpoints to PRD-2's API Reference section.

---

### 2.7 Manual Donation Entry Endpoint

**Severity: MINOR**

PRD-0 mentions `POST /api/donations/manual` as an emergency fallback for manually entering donations when the tunnel drops. PRD-2 does not define this endpoint.

**Resolution:** Add `POST /api/donations/manual` to PRD-2's API Reference.

---

### 2.8 Coach Overlay Scene Missing from PRD-2 Macros

**Severity: MINOR**

PRD-3's Remote PWA has a "Coach Overlay" button that triggers `macro:coach-overlay`. PRD-0 defines a `coach-intro` macro. PRD-2's pre-defined macros list does not include either one.

**Resolution:** Add a coach overlay macro to PRD-2.

---

### 2.9 Fundraising Highlight Macro: PRD-0 vs PRD-2 Mismatch

**Severity: MINOR**

PRD-0's `@shootersshoot/macros` defines `fundraising-highlight` as: switch to scene, push donation state, wait 8s, switch back.

PRD-2 does not define a `fundraising-highlight` macro at all (it has `show-milestone` instead).

PRD-3's Remote PWA has a "Fundraising Highlight" button.

**Resolution:** Add the `fundraising-highlight` macro to PRD-2.

---

### 2.10 Donation Dashboard WebSocket Events: donation:total-updated

**Severity: MINOR**

PRD-3 lists `donation:total-updated` as a WebSocket event for the Donation Dashboard. PRD-2 does not define this event -- it uses `donation:state` for all state updates. The `donation:total-updated` event is redundant with `donation:state`.

**Resolution:** Remove `donation:total-updated` from PRD-3 and use `donation:state` instead.

---

### 2.11 donation:simulation-toggled Event

**Severity: MINOR**

PRD-3 lists `donation:simulation-toggled` as a WebSocket event. PRD-2 does not define this event.

**Resolution:** Either add this event to PRD-2 or have the Remote PWA poll `GET /api/simulation/status` instead.

---

### 2.12 Overlay App Missing from Remotion Studio Default Port

**Severity: MINOR**

PRD-5 says Remotion Studio's default URL is `http://localhost:3000`. PRD-0 assigns Remotion to port 4400. Remotion Studio defaults to 3000, but PRD-0 expects it at 4400.

**Resolution:** PRD-5 should note that the port must be configured to 4400 to match PRD-0's allocation (e.g., `npx remotion studio --port 4400`).

---

## 3. OBS Research Integration Opportunities

### 3.1 VinciFlow Could Replace Custom Lower-Third Overlay Code

**Severity: IMPORTANT (opportunity)**

The research document identifies VinciFlow (Smart Lower Thirds) as a key finding: "JSON data API + WebSocket vendor API, built-in animations." It recommends using VinciFlow for lower thirds.

PRD-4 builds an entirely custom lower-third system with custom CSS animations, a custom WebSocket protocol, and custom React components for Q&A, announcements, and donation tickers.

VinciFlow could handle the Q&A and announcement lower-thirds out of the box (write JSON, VinciFlow renders and animates). This would eliminate 2 of the 6 overlay routes and reduce the custom code footprint significantly.

The donation ticker and fundraising progress bar likely need custom code due to their queue logic and continuous update behavior, but the simpler lower-thirds (Q&A display, announcement display) are prime candidates for VinciFlow.

**Recommendation:** Evaluate VinciFlow for LT-2 (Q&A) and LT-3 (Announcement) overlays. Keep custom code for the donation ticker, progress bar, milestone celebration, and alert overlays.

---

### 3.2 Advanced Scene Switcher Could Offload Macro Logic

**Severity: IMPORTANT (opportunity)**

The research document notes: "Advanced Scene Switcher could replace significant Express API orchestration logic." It supports file-watch triggers, macro chains, scene switches, source visibility control, and parallel execution.

PRD-2 builds a custom macro engine with 7+ pre-defined macros. Several of these macros are simple scene-switch-plus-source-toggle sequences that Advanced Scene Switcher handles natively:

- `go-to-break`: scene switch + mute + show source
- `go-to-pause`: scene switch + mute
- `show-intro` / `show-outro`: scene switch + show media

Moving these simpler macros to Advanced Scene Switcher would reduce the Express API's complexity and make OBS more self-contained. The Express API would only need custom macro logic for operations that involve WebSocket broadcasts or donation engine calls.

**Recommendation:** Use Advanced Scene Switcher for pure-OBS macros (scene + source + audio changes). Keep Express API macros for operations that involve data (donation milestones, overlay content pushes).

---

### 3.3 OBS Lua Scripting for File-Based Bridge

**Severity: MINOR (opportunity)**

The research recommends "Timer + file polling for anything plugins can't handle." PRD-2 uses an atomic file write system for overlay PNGs, and PRD-0 expects OBS to poll file changes.

An OBS Lua script could actively poll specific JSON files and update text sources, image sources, or trigger scene changes without going through the Express API at all. For example, the donation total could be written to a JSON file, and a Lua script could read it and update a text source directly.

This is a supplementary approach -- not a replacement for the WebSocket-driven overlays -- but it provides a resilient fallback if the browser sources have issues.

**Recommendation:** Consider a Lua script that reads `/state/donations.json` and updates a text source with the donation total as a fallback display.

---

### 3.4 DroidCam OBS vs Larix: PRDs Are Inconsistent with Research

**Severity: IMPORTANT**

The research document recommends **DroidCam OBS** as the winner for phone camera integration: "native plugin, WiFi for flexible placement, USB mixer stays independent."

PRD-0's OBS scene configuration lists the camera source as: `Camera | Video Capture (Larix/NDI/USB)` -- explicitly naming Larix as an option.

The research found that Larix "requires RTMP server" and rates it as "High" setup complexity, making it the worst option.

**Recommendation:** Update PRD-0 to specify DroidCam OBS as the camera source, consistent with the research recommendation.

---

### 3.5 Source Dock Plugin Not Referenced in Any PRD

**Severity: MINOR (opportunity)**

The research recommends Exeldro's Source Dock for "quick access to key sources during live." None of the PRDs mention configuring Source Dock. While the Remote PWA handles most control, Source Dock would give the operator direct OBS-side control of critical sources as a backup.

**Recommendation:** Add Source Dock configuration to PRD-0's OBS setup section as a fallback control surface.

---

## 4. Architecture Concerns

### 4.1 Simulation + Real Donations: Race Condition

**Severity: IMPORTANT**

PRD-2 states that the simulation engine can run simultaneously with real Stripe donations (Section 10.6: "Stopping simulation does NOT close the donation window -- real donations may still be coming in"). Both paths call `processDonation()`.

If a real donation and a simulated donation arrive at the same moment, both will attempt to update the in-memory state. Since Node.js is single-threaded, there is no true data race, but there is a logic issue: simulated donations inflate the total during a live stream, and there is no way to subtract them after the fact. If someone accidentally leaves simulation running during the live event, the displayed totals will be wrong.

**Recommendation:** Add a safeguard: when `go-live` macro fires and opens the donation window, automatically stop any running simulation and log a warning. Add a visual lock-out in the Remote PWA that prevents starting simulation while `isLive === true` (or at minimum shows a prominent warning).

---

### 4.2 Single Process, Single Machine

**Severity: IMPORTANT**

PRD-0 acknowledges this as Risk R10 and accepts it. However, the Express API is a single-process Node.js server handling: HTTP, WebSocket, OBS WebSocket client, file I/O, and potentially Remotion rendering (which spawns headless browser processes).

During a milestone, the system simultaneously: processes the donation, broadcasts WebSocket events, triggers the CSS overlay, fires a Remotion render (spawning multiple Chromium instances for frame rendering), and writes files to disk. This could cause event loop blocking or memory pressure.

**Recommendation:** PRD-5 addresses this by suggesting a fallback to skip live Remotion rendering, which is wise. Consider making this the default and only enabling live rendering after a successful load test on the production machine.

---

### 4.3 No Authentication on WebSocket Connections

**Severity: IMPORTANT**

PRD-2 (Section 8.5) explicitly states: "No authentication on WebSocket connections (local network only)."

PRD-3 (Security Considerations) mentions a shared secret token but frames it as optional ("Minimum: a shared secret token").

If the stream uses ngrok for any purpose, the Express API's WebSocket port is potentially exposed to the internet. An attacker could connect and trigger macros, push fake donation data, or disrupt the stream.

**Recommendation:** Implement the shared secret token described in PRD-3 as a requirement, not an option. The token should be validated on WebSocket upgrade and on REST API calls when accessed through a tunnel.

---

### 4.4 Stripe Webhook Endpoint Has No Rate Limiting

**Severity: MINOR**

PRD-2 does not mention rate limiting on the webhook endpoint. While Stripe's own retry logic is well-behaved, the ngrok tunnel URL could be discovered and abused (even with signature verification, processing invalid requests consumes CPU).

**Recommendation:** Add basic IP-based rate limiting (e.g., 60 requests/minute) on the webhook endpoint as a defense-in-depth measure.

---

### 4.5 No Disk Space Monitoring for /output/videos/

**Severity: MINOR**

Each Remotion render produces an MP4 file. During a long stream with many milestones and highlights, the `/output/videos/` directory could accumulate significant data. PRD-5 does not address disk space management.

**Recommendation:** Add a maximum file count or total size limit, with automatic cleanup of the oldest highlight videos (keeping milestone videos which are higher priority).

---

### 4.6 OBS Browser Source Efficiency Mode (Windows Gotcha)

**Severity: MINOR**

The research document notes: "OBS sets browser processes to Efficiency Mode -- stuttering when OBS loses focus." This is a known Windows issue that could cause animation jank if the operator alt-tabs to a different application on the streaming PC.

PRD-0 and PRD-4 do not mention this issue or its mitigation.

**Recommendation:** Add to PRD-0's OBS configuration section: disable Efficiency Mode for OBS in Windows Task Manager, or use the registry workaround to prevent Windows from throttling OBS child processes.

---

### 4.7 Mixed Content: HTTPS PWA Cannot Connect to ws://

**Severity: IMPORTANT**

The research document warns: "HTTPS PWA cannot connect to `ws://` -- serve PWA from `http://localhost` to avoid this."

PRD-0 discusses using Tailscale for HTTPS to enable PWA installation on the phone. If the PWA is served over HTTPS (via Tailscale), it cannot connect to `ws://` for the Express API WebSocket -- it would need `wss://`.

The Express API (PRD-2) does not set up TLS. The research document also notes: OBS WebSocket is "plain `ws://`, not `wss://`."

**Recommendation:** Document this constraint explicitly. If using Tailscale for PWA install, the Express API must also be accessed through Tailscale (which provides TLS termination). Alternatively, serve the PWA from `http://` on the LAN and accept the browser-tab experience (no home screen install).

---

## 5. Build Order Validation

### 5.1 Proposed Build Order Analysis

The proposed build order is: **0 -> 1 -> 2 -> 4 -> 3 -> 5**

This translates to:
1. PRD-0: Infrastructure (monorepo, shared libs, OBS config)
2. PRD-1: Design Harness (template components, PNG export)
3. PRD-2: Express API (server, macros, WebSocket, donations)
4. PRD-4: Overlay App (dynamic browser sources)
5. PRD-3: Remote PWA (phone control surface)
6. PRD-5: Remotion (animated video rendering)

**Verdict: The order is mostly correct, with one concern.**

#### Dependencies validated:

- **PRD-0 first** is correct. All shared libraries (`@shootersshoot/types`, `obs-client`, `macros`, `overlay-components`, `donation-engine`, `ui`) must exist before any app can be built.

- **PRD-1 second** is correct. The Design Harness produces the overlay components in `@shootersshoot/overlay-components` that are consumed by the Overlay App (PRD-4) and Remotion (PRD-5). It must come before both.

- **PRD-2 third** is correct. The Express API is the hub. Both the Overlay App (PRD-4) and Remote PWA (PRD-3) depend on it for WebSocket connections and REST API calls.

- **PRD-4 before PRD-3** is correct. The Overlay App can be developed and tested against the Express API independently. The Remote PWA needs both the Express API and the Overlay App to be functional for full integration testing (pushing a Q&A question should result in the overlay displaying it).

- **PRD-5 last** is correct. Remotion wraps existing overlay components and integrates with the Express API's render endpoint. It has the most dependencies and is explicitly designed as an optional enhancement.

#### Concern: Design Harness vs Overlay Components Library

PRD-1 describes the Design Harness as a standalone Vite app with its own component directory (`/src/templates/`). PRD-0 defines `@shootersshoot/overlay-components` as a shared library in `libs/overlay-components/`.

The build order should clarify that PRD-1's primary output is populating the `@shootersshoot/overlay-components` library, not just building a standalone app. The overlay components should be authored in the shared library, and the Design Harness should import from it. Currently, PRD-1 describes components living in the harness's own `/src/templates/` directory, which contradicts the shared library approach.

**Recommendation:** Clarify that PRD-1 builds overlay components into `libs/overlay-components/` and the Design Harness imports them for preview and export.

---

### 5.2 Circular Dependencies

No circular dependencies were found. The dependency graph is a clean DAG:

```
PRD-0 (libs)
  |
  v
PRD-1 (overlay-components) --> PRD-4 (overlay app)
  |                              |
  v                              v
PRD-2 (express API) <-----------+
  |                              |
  v                              v
PRD-3 (remote PWA) ----------->+
  |
  v
PRD-5 (remotion) -- depends on overlay-components + express API
```

---

### 5.3 Minimum Viable Demo Slice

The minimum viable slice to demonstrate end-to-end functionality:

1. **From PRD-0:** Monorepo scaffold, `@shootersshoot/types`, `@shootersshoot/donation-engine`, basic Express API skeleton.
2. **From PRD-2:** Stripe webhook handler, donation engine integration, simulation engine, one macro (`go-live`), WebSocket server broadcasting `donation:new` and `donation:state`.
3. **From PRD-4:** One overlay route -- the donation ticker (`/overlay/lower-third/donation`) connected via WebSocket.
4. **From OBS:** One scene with the camera and the donation ticker browser source.

This proves: Stripe webhook -> Express -> WebSocket -> OBS overlay. It can be demoed with the simulation engine (no real Stripe needed).

The Remote PWA (PRD-3), Design Harness (PRD-1), and Remotion (PRD-5) can all come later. The operator can use the Express API's REST endpoints directly (via curl or a simple HTML page) for the initial demo.

---

## 6. Recommended Action List

### Priority 1: Fix Before Any Code Is Written

| # | Action | Affected PRDs |
|---|--------|--------------|
| 1 | **Standardize Express API port to 4000** across all PRDs | PRD-0, PRD-2, PRD-3 |
| 2 | **Standardize WebSocket message format** to PRD-2's `{ type, data, timestamp, id }` envelope with `colon:separated` event names. Update `@shootersshoot/types` in PRD-0 | PRD-0, PRD-2, PRD-3, PRD-4 |
| 3 | **Standardize donation amounts to dollars** (not cents) in type definitions | PRD-0, PRD-2 |
| 4 | **Fix OBS browser source URLs** to match PRD-4's route paths | PRD-0 |
| 5 | **Add Q&A, Announcement, and Graphics Library endpoints** to PRD-2's API Reference | PRD-2 |
| 6 | **Consolidate macro definitions** into one authoritative list in PRD-2, referenced by PRD-0 and PRD-3 | PRD-0, PRD-2, PRD-3 |

### Priority 2: Fix Before Development of the Affected PRD

| # | Action | Affected PRDs |
|---|--------|--------------|
| 7 | **Standardize folder structure** to PRD-0's `apps/` + `libs/` pattern | PRD-2, PRD-5 |
| 8 | **Standardize on npm** as the package manager | PRD-5 |
| 9 | **Standardize on Nx** as the monorepo tool | PRD-2 |
| 10 | **Add render endpoints** (`POST /api/render`, `GET /api/render/:jobId`) to PRD-2 | PRD-2 |
| 11 | **Add render-completion handler** in PRD-2 that tells OBS to play the milestone MP4 | PRD-2, PRD-5 |
| 12 | **Add manual donation entry endpoint** to PRD-2 | PRD-2 |
| 13 | **Add `donation:simulation-toggled`** event to PRD-2 or remove from PRD-3 | PRD-2, PRD-3 |
| 14 | **Align macro trigger endpoint** (`POST /api/macros/:name` vs `POST /api/macros/trigger`) | PRD-2, PRD-3 |
| 15 | **Align donation summary endpoint** (`GET /api/donations` vs `GET /api/donations/summary`) | PRD-2, PRD-3 |
| 16 | **Clarify Design Harness component location** -- components belong in `libs/overlay-components/`, not in the harness's own `src/templates/` | PRD-0, PRD-1 |

### Priority 3: Improvements and Optimizations

| # | Action | Affected PRDs |
|---|--------|--------------|
| 17 | **Update camera source** from "Larix/NDI/USB" to "DroidCam OBS" per research recommendation | PRD-0 |
| 18 | **Evaluate VinciFlow** for Q&A and announcement lower-thirds to reduce custom overlay code | PRD-4, Research |
| 19 | **Evaluate Advanced Scene Switcher** for pure-OBS macros to simplify Express API | PRD-2, Research |
| 20 | **Add simulation safeguard**: auto-stop simulation on `go-live`, prevent start while `isLive === true` | PRD-2, PRD-3 |
| 21 | **Implement WebSocket authentication** via shared secret token (required, not optional) | PRD-2, PRD-3 |
| 22 | **Document mixed content constraint** (HTTPS PWA vs ws:// WebSocket) | PRD-0, PRD-3 |
| 23 | **Add OBS Efficiency Mode workaround** to PRD-0 OBS configuration | PRD-0 |
| 24 | **Configure Remotion Studio port to 4400** in PRD-5 | PRD-5 |
| 25 | **Add Source Dock** to PRD-0's OBS plugin list as a backup control surface | PRD-0 |
| 26 | **Default to pre-rendered-only Remotion** during live stream until load-tested | PRD-5 |
| 27 | **Add disk space management** for `/output/videos/` | PRD-5 |

---

*End of Cross-PRD Consistency Review*
