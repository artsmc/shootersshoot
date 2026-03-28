# PRD-1: Design Harness

**Product**: Shooters Shoot -- Live Stream Fundraising Control System
**Phase**: Pre-Production (Design)
**Author**: Claude
**Date**: 2026-03-28
**Status**: Draft

---

## 1. Overview

"Shooters Shoot" is a one-time live stream fundraising event. The stream runs through OBS at a 1920x1080 canvas. Before the event, every overlay graphic -- lower thirds, full-screen cards, progress bars, tickers -- must be designed, reviewed, and finalized as static templates.

The **Design Harness** is a local development tool that lets a designer/developer:

1. Author overlay templates as React components at exactly 1920x1080.
2. Preview them in a browser gallery with live hot-reload.
3. Tweak props (text, amounts, colors) via an interactive editor and see instant updates.
4. Export any template to a pixel-perfect 1920x1080 PNG with transparent backgrounds where needed.
5. Hand off clean, prop-driven React components that can later be wrapped in Remotion compositions for animation (Phase 2).

The harness is throwaway tooling. It exists to accelerate design iteration and produce export-ready overlay PNGs. It is not the production control system; it feeds into it.

---

## 2. Goals

| # | Goal | Measure of success |
|---|------|--------------------|
| G1 | Rapid visual iteration | A designer can change text/colors and see the result in under 1 second (hot reload). |
| G2 | Pixel-accurate OBS overlays | Every exported PNG is exactly 1920x1080 and composites correctly in OBS. |
| G3 | Transparent overlay support | Lower-third PNGs have transparent backgrounds; full-screen cards have opaque backgrounds. |
| G4 | Batch and individual export | A single command exports all templates; another command exports one template with custom props. |
| G5 | Clean Remotion handoff | Components contain zero animation logic. Motion is added only in the Remotion layer later. |
| G6 | Centralized brand system | All templates pull from one shared brand config. A color change in the config propagates everywhere. |

---

## 3. Template Catalog

Each template is a React component that accepts a typed props interface. Templates are organized into two categories by their OBS usage.

### 3.1 Lower Thirds (partial overlays, transparent background)

These sit at the bottom of the stream frame, composited over video.

| ID | Template | Key Props | Notes |
|----|----------|-----------|-------|
| LT-1 | **Coach Info** | `name`, `title`, `socialHandles[]` | Displays during coach segments. Social icons + handles. |
| LT-2 | **Q&A Question** | `questionText`, `askerName` | Displayed when reading a viewer question on-air. |
| LT-3 | **Announcement** | `text`, `variant?` | Generic text banner for ad-hoc announcements. |
| LT-4 | **Fundraising Progress Bar** | `currentTotal`, `goalAmount`, `timeRemaining?` | Persistent progress bar. Shows dollar amount and percentage fill. Optional countdown. |
| LT-5 | **Donation Ticker** | `donorName`, `amount` | Pops in when a new donation arrives. Displays name and formatted dollar amount. |

### 3.2 Full Screen (opaque, 1920x1080)

These replace the entire OBS scene.

| ID | Template | Key Props | Notes |
|----|----------|-----------|-------|
| FS-1 | **$100 Milestone Celebration** | `progressAmount`, `message` | Triggered at every $100 increment. Celebratory design. |
| FS-2 | **Pause / BRB Screen** | `brandingVariant?` | Shown when host steps away briefly. Branding + "Be Right Back" messaging. |
| FS-3 | **Break Time Screen** | `duration?`, `showTimer?` | Longer break. Optionally displays a countdown timer value (static in design; animated in Remotion). |
| FS-4 | **Q&A Mode Screen** | `promptText?` | Signals Q&A segment. "Send your questions" call-to-action with submission instructions. |
| FS-5 | **Intro Card** | `eventName`, `tagline?` | Displayed before the intro MP4 video plays. Sets the stage. |
| FS-6 | **Outro Card** | `totalRaised?`, `thankYouMessage?` | Post-stream card. Final fundraising total and thank-you. |

### 3.3 Prop Contracts

Every template component exports a TypeScript interface for its props:

```typescript
// Example: LT-4 Fundraising Progress Bar
export interface FundraisingProgressBarProps {
  currentTotal: number;       // e.g., 1250
  goalAmount: number;         // e.g., 5000
  timeRemaining?: string;     // e.g., "2:30:00" -- optional
}
```

Each template also exports a `defaultProps` object with realistic sample data, used by the gallery preview and batch export.

---

## 4. Asset Management

### 4.1 Directory Structure

```
/assets/
  /fonts/
    PrimaryFont-Bold.woff2
    PrimaryFont-Regular.woff2
    SecondaryFont-Regular.woff2
  /logos/
    logo-full.svg
    logo-mark.svg
    logo-white.svg
  /images/
    sample-frame.jpg          # Sample video frame for composite preview
```

### 4.2 Brand Config

A single TypeScript module defines the brand system. Every template imports from it.

```
/src/brand/
  brand.config.ts             # Colors, font names, spacing scale, logo paths
  fonts.css                   # @font-face declarations
  types.ts                    # BrandConfig type definition
```

**brand.config.ts** exports:

```typescript
export const brand = {
  colors: {
    primary: '#FF6B00',       // placeholder -- actual values TBD
    secondary: '#1A1A2E',
    accent: '#FFD700',
    background: '#0F0F1A',
    text: '#FFFFFF',
    textMuted: '#A0A0B0',
    success: '#00C853',
    progressBar: {
      fill: '#FF6B00',
      track: '#2A2A3E',
    },
  },
  fonts: {
    primary: 'PrimaryFont',   // display / headings
    secondary: 'SecondaryFont', // body / UI text
  },
  logos: {
    full: '/assets/logos/logo-full.svg',
    mark: '/assets/logos/logo-mark.svg',
    white: '/assets/logos/logo-white.svg',
  },
  layout: {
    canvas: { width: 1920, height: 1080 },
    lowerThird: {
      maxHeight: 200,         // px from bottom
      padding: 40,
    },
  },
} as const;
```

### 4.3 Custom Fonts

Fonts are loaded via a `fonts.css` file imported at the app root:

```css
@font-face {
  font-family: 'PrimaryFont';
  src: url('/assets/fonts/PrimaryFont-Bold.woff2') format('woff2');
  font-weight: 700;
  font-display: swap;
}
/* ... additional weights and families */
```

Fonts must be embedded/available during PNG export (Playwright must wait for font load before screenshot).

---

## 5. Export Pipeline

### 5.1 Architecture

The export pipeline uses a headless browser to screenshot React components at exact pixel dimensions. This guarantees the PNG output matches what the designer sees in the preview.

```
Template Component + Props
        |
        v
  Vite Dev Server (serves component in 1920x1080 viewport)
        |
        v
  Playwright (navigates to component URL, waits for render + fonts)
        |
        v
  Screenshot at 1920x1080 (with transparent background for overlays)
        |
        v
  /output/overlays/<template-id>.png
```

### 5.2 Export Modes

**Batch export** -- renders every template with its `defaultProps`:

```bash
npm run export:all
# Output: /output/overlays/lt-1-coach-info.png
#         /output/overlays/lt-2-qa-question.png
#         /output/overlays/lt-3-announcement.png
#         ... etc for all 11 templates
```

**Individual export** -- renders one template with custom props:

```bash
npm run export -- --template lt-4-progress-bar --props '{"currentTotal":2500,"goalAmount":5000,"timeRemaining":"1:45:00"}'
# Output: /output/overlays/lt-4-progress-bar.png
```

**Individual export to custom path** -- for integration with the control system later:

```bash
npm run export -- --template lt-5-donation-ticker --props '{"donorName":"Jane D.","amount":50}' --out /output/live/donation-ticker.png
```

### 5.3 Transparency Handling

- Lower thirds (LT-*): The component root has `background: transparent`. Playwright captures with `omitBackground: true` to produce a PNG with alpha channel.
- Full screens (FS-*): The component root has an opaque background (from brand config). Standard screenshot.

### 5.4 Export Script Contract

The export script exposes a programmatic API so the Express server (Phase 3) can call it directly:

```typescript
// apps/design-harness/src/export/renderTemplate.ts
export async function renderTemplate(options: {
  templateId: string;
  props: Record<string, unknown>;
  outputPath: string;
  transparent?: boolean;
}): Promise<{ path: string; width: number; height: number }>;
```

### 5.5 Font Loading

Before taking a screenshot, the export script must:

1. Navigate to the component page.
2. Wait for `document.fonts.ready` to resolve.
3. Optionally wait an additional frame (`requestAnimationFrame`) to ensure layout is settled.
4. Take the screenshot.

---

## 6. Design Preview System

### 6.1 Gallery View

The dev server root (`/`) shows a gallery of all templates rendered as thumbnails. Each entry displays:

- Template name and ID
- Category badge (Lower Third / Full Screen)
- Scaled-down preview (e.g., 480x270 thumbnail)
- Link to full-size preview

### 6.2 Full-Size Preview

Navigating to `/preview/:templateId` shows:

- The template rendered at actual 1920x1080 inside a scrollable/zoomable viewport.
- A **Props Editor Panel** on the right side (or collapsible drawer) with form inputs for each prop, auto-generated from the prop types.
- A **Copy Props JSON** button to grab the current prop values for use with the export CLI.
- An **Export PNG** button that triggers a server-side export and offers the file for download.

### 6.3 Props Editor

The props editor is auto-generated from the component's TypeScript interface:

| Prop type | Editor control |
|-----------|---------------|
| `string` | Text input |
| `number` | Number input with increment/decrement |
| `boolean` | Toggle switch |
| `string[]` | Tag-style multi-input |
| `enum / union` | Dropdown select |

The editor initializes with the template's `defaultProps` and updates the preview on every change.

### 6.4 Composite Preview (Nice to Have)

A toggle in the preview view composites the template over a sample video frame (`/assets/images/sample-frame.jpg`) to show how the overlay will look on-stream. This is implemented with CSS layering -- the sample frame as a background image behind the template.

### 6.5 Routes

| Route | View |
|-------|------|
| `/` | Gallery -- all templates as thumbnails |
| `/preview/:templateId` | Full-size preview with props editor |
| `/preview/:templateId?composite=true` | Preview composited over sample frame |

---

## 7. Component Architecture

### 7.1 Directory Layout

Overlay components are authored in the shared library `libs/overlay-components/` (package `@shootersshoot/overlay-components`). The Design Harness imports them for preview and PNG export. The harness's own `src/templates/` directory contains harness-specific wrapper and preview code (e.g., the template registry, composite helpers), **not** the overlay component source files.

```
libs/overlay-components/          # Shared library: @shootersshoot/overlay-components
  src/
    /lower-thirds/
      CoachInfo.tsx
      QAQuestion.tsx
      Announcement.tsx
      FundraisingProgressBar.tsx
      DonationTicker.tsx
    /full-screen/
      MilestoneCelebration.tsx
      PauseBRB.tsx
      BreakTime.tsx
      QAMode.tsx
      IntroCard.tsx
      OutroCard.tsx
    /brand/
      brand.config.ts
      fonts.css
      types.ts
    index.ts                      # Public API -- exports all components + types

apps/design-harness/              # The Design Harness app
  src/
    /templates/
      index.ts                    # Template registry -- imports from @shootersshoot/overlay-components
    /preview/
      Gallery.tsx
      PreviewPage.tsx
      PropsEditor.tsx
      CompositeOverlay.tsx
    /export/
      renderTemplate.ts           # Programmatic export API
      exportAll.ts                # Batch export script
      exportOne.ts                # Single template CLI
    /app/
      App.tsx                     # Router setup
      main.tsx                    # Entry point
```

### 7.2 Template Registry

All templates are registered in a central index so the gallery, preview, and export systems can discover them dynamically:

```typescript
// apps/design-harness/src/templates/index.ts
import { CoachInfo, coachInfoDefaultProps } from '@shootersshoot/overlay-components';
// ... other imports from @shootersshoot/overlay-components

export interface TemplateEntry {
  id: string;                          // e.g., 'lt-1-coach-info'
  name: string;                        // e.g., 'Coach Info'
  category: 'lower-third' | 'full-screen';
  component: React.ComponentType<any>;
  defaultProps: Record<string, unknown>;
  transparent: boolean;                // true for lower-thirds
}

export const templates: TemplateEntry[] = [
  {
    id: 'lt-1-coach-info',
    name: 'Coach Info',
    category: 'lower-third',
    component: CoachInfo,
    defaultProps: coachInfoDefaultProps,
    transparent: true,
  },
  // ... all 11 templates
];
```

### 7.3 Component Rules

Every template component must follow these rules:

1. **Pure React + CSS.** No animation libraries, no `requestAnimationFrame`, no CSS transitions or keyframes. Animation is added in Remotion (Phase 2).
2. **Props-only data.** No internal state, no data fetching, no side effects. The component is a pure function of its props.
3. **Explicit dimensions.** The root element is exactly 1920x1080 (`width: 1920px; height: 1080px`). Lower thirds render their content within the bottom portion of this frame, with the rest transparent.
4. **Brand imports only.** Colors, fonts, and logos come from `brand.config.ts`. No hardcoded color values in component files.
5. **Styled with CSS Modules or Tailwind.** Pick one approach for the project and use it consistently. CSS Modules recommended for pixel-precise control.
6. **No external runtime dependencies.** Templates must render identically in the browser preview and in headless Playwright.

### 7.4 Lower Third Positioning

Lower thirds render within a 1920x1080 container but only occupy the bottom portion. The rest of the container is transparent. This means:

```tsx
function CoachInfo({ name, title, socialHandles }: CoachInfoProps) {
  return (
    <div style={{ width: 1920, height: 1080, position: 'relative' }}>
      {/* Content anchored to bottom */}
      <div style={{
        position: 'absolute',
        bottom: 0,
        left: 0,
        right: 0,
        height: brand.layout.lowerThird.maxHeight,
        padding: brand.layout.lowerThird.padding,
      }}>
        {/* ... lower third content ... */}
      </div>
    </div>
  );
}
```

---

## 8. Design-to-Remotion Bridge

### 8.1 Separation of Concerns

The design harness produces **static visual components**. Remotion (Phase 2) wraps them with **motion logic**. The boundary is clean:

| Layer | Responsibility | Lives in |
|-------|---------------|----------|
| Template component | Layout, typography, colors, positioning | `libs/overlay-components/` (`@shootersshoot/overlay-components`) |
| Remotion composition | Entrance/exit animations, interpolations, sequencing | `apps/remotion/` (Phase 2) |

### 8.2 How It Works

A Remotion composition imports the template component and animates its props or wraps it in motion containers:

```tsx
// Phase 2 -- NOT built in the design harness
import { CoachInfo } from '@shootersshoot/overlay-components';
import { useCurrentFrame, interpolate } from 'remotion';

export const CoachInfoAnimation: React.FC = () => {
  const frame = useCurrentFrame();
  const opacity = interpolate(frame, [0, 15], [0, 1]);
  const translateY = interpolate(frame, [0, 15], [50, 0]);

  return (
    <div style={{ opacity, transform: `translateY(${translateY}px)` }}>
      <CoachInfo name="Coach Smith" title="Head Coach" socialHandles={['@coach']} />
    </div>
  );
};
```

### 8.3 What This Means for Design Harness Components

- No `opacity` animations, no `transform` transitions, no `@keyframes`.
- Components render in their "fully visible" final state.
- Any element that will later animate in/out should be a distinct DOM node that Remotion can target (avoid collapsing divs unnecessarily).
- Props that Remotion might interpolate (e.g., `currentTotal` on the progress bar) should accept numbers, not pre-formatted strings.

---

## 9. Tech Stack

| Concern | Tool | Rationale |
|---------|------|-----------|
| UI framework | **React 18** | Component model matches Remotion; shared templates. |
| Language | **TypeScript** | Typed props are essential for the prop editor and export API. |
| Build / Dev server | **Vite** | Fast HMR, simple config, good for dev tooling. |
| Styling | **CSS Modules** | Scoped styles, no runtime overhead, pixel-precise control. Full Tailwind is overkill for 11 components. |
| PNG export | **Playwright** | Reliable headless Chromium screenshots. Better cross-platform support than Puppeteer on Windows. Font rendering consistent with Chrome. |
| Props editor | **Custom React** | Simple form generation from TypeScript types at runtime. Alternatively, use a lightweight JSON schema form library. |
| Package manager | **npm** | Standard. No strong reason to introduce pnpm/yarn for a dev tool. |

### 9.1 Key Dependencies

```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.x"
  },
  "devDependencies": {
    "typescript": "^5.x",
    "vite": "^5.x",
    "@vitejs/plugin-react": "^4.x",
    "playwright": "^1.x"
  }
}
```

---

## 10. Acceptance Criteria

### 10.1 Template System

- [ ] All 11 template components exist and render without errors.
- [ ] Each component accepts typed props and exports a `defaultProps` object.
- [ ] Each component renders at exactly 1920x1080.
- [ ] Lower thirds have transparent backgrounds outside their content area.
- [ ] Full-screen templates have opaque backgrounds.
- [ ] All colors, fonts, and logos come from `brand.config.ts` -- no hardcoded values in templates.
- [ ] Components contain zero animation logic (no transitions, keyframes, or requestAnimationFrame).

### 10.2 Asset Management

- [ ] `/assets/fonts/` contains font files and `fonts.css` has `@font-face` declarations.
- [ ] `/assets/logos/` contains logo files referenced in brand config.
- [ ] `brand.config.ts` is the single source of truth for all brand values.
- [ ] Changing a color in `brand.config.ts` propagates to all templates that use it.

### 10.3 Export Pipeline

- [ ] `npm run export:all` produces 11 PNG files in `/output/overlays/`, each at 1920x1080.
- [ ] `npm run export -- --template <id> --props '<json>'` produces a single PNG with the given props.
- [ ] `npm run export -- --template <id> --props '<json>' --out <path>` writes to the specified path.
- [ ] Lower-third PNGs have a transparent alpha channel (verified by opening in an image editor or compositing in OBS).
- [ ] Full-screen PNGs have opaque backgrounds.
- [ ] Fonts render correctly in exported PNGs (no fallback font substitution).
- [ ] The `renderTemplate()` function is callable programmatically from Node.js (for Phase 3 Express integration).

### 10.4 Design Preview

- [ ] `npm run dev` starts the Vite dev server and shows the gallery at `localhost`.
- [ ] Gallery displays scaled thumbnails of all 11 templates with names and category badges.
- [ ] Clicking a template navigates to `/preview/:templateId` with full-size view.
- [ ] Props editor panel shows editable fields for each prop.
- [ ] Changing a prop value updates the preview in real time (no page reload).
- [ ] "Export PNG" button in the preview triggers a download of the current template with current props.
- [ ] Hot module reload works -- saving a template file updates the preview without a full page refresh.

### 10.5 Remotion Readiness

- [ ] Template components can be imported and rendered inside a Remotion `<Composition>` without modification.
- [ ] No template depends on browser-only APIs that would break in Remotion's rendering environment.
- [ ] Animated elements are distinct DOM nodes that can be wrapped/targeted by Remotion interpolations.

---

## Appendix A: File Tree (Complete)

```
shootersshoot/                      # Nx monorepo root
  /assets/                          # Shared assets (referenced by all apps/libs)
    /fonts/
      PrimaryFont-Bold.woff2
      PrimaryFont-Regular.woff2
      SecondaryFont-Regular.woff2
    /logos/
      logo-full.svg
      logo-mark.svg
      logo-white.svg
    /images/
      sample-frame.jpg
  /output/
    /overlays/                      # Generated PNGs land here
  /libs/
    /overlay-components/            # @shootersshoot/overlay-components
      src/
        /lower-thirds/
          CoachInfo.tsx
          CoachInfo.module.css
          QAQuestion.tsx
          QAQuestion.module.css
          Announcement.tsx
          Announcement.module.css
          FundraisingProgressBar.tsx
          FundraisingProgressBar.module.css
          DonationTicker.tsx
          DonationTicker.module.css
        /full-screen/
          MilestoneCelebration.tsx
          MilestoneCelebration.module.css
          PauseBRB.tsx
          PauseBRB.module.css
          BreakTime.tsx
          BreakTime.module.css
          QAMode.tsx
          QAMode.module.css
          IntroCard.tsx
          IntroCard.module.css
          OutroCard.tsx
          OutroCard.module.css
        /brand/
          brand.config.ts
          fonts.css
          types.ts
        index.ts                    # Public API
      package.json
      tsconfig.json
  /apps/
    /design-harness/
      src/
        /templates/
          index.ts                  # Template registry (imports from @shootersshoot/overlay-components)
        /preview/
          Gallery.tsx
          Gallery.module.css
          PreviewPage.tsx
          PreviewPage.module.css
          PropsEditor.tsx
          PropsEditor.module.css
          CompositeOverlay.tsx
        /export/
          renderTemplate.ts
          exportAll.ts
          exportOne.ts
        /app/
          App.tsx
          main.tsx
      index.html
      package.json
      tsconfig.json
      vite.config.ts
  /docs/
    prd-1-design-harness.md         # This document
  nx.json
  package.json                      # Root workspace package.json
  tsconfig.base.json
```

---

## Appendix B: NPM Scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "export:all": "tsx src/export/exportAll.ts",
    "export": "tsx src/export/exportOne.ts"
  }
}
```

---

## Appendix C: Open Questions

| # | Question | Impact | Default if unresolved |
|---|----------|--------|-----------------------|
| 1 | What are the actual brand colors, fonts, and logos? | Asset management, all templates | Use placeholders; swap in final assets when provided. |
| 2 | Should the progress bar show percentage, dollar amount, or both? | LT-4 design | Show both: "$2,500 / $5,000 (50%)". |
| 3 | What social platforms need icons in the coach lower third? | LT-1 design | Twitter/X, Instagram, TikTok. |
| 4 | Is there a target fundraising goal amount for milestone math? | FS-1 logic | Use $5,000 as default; make configurable. |
| 5 | Does the break timer need to actually count down, or is it a static display in the design phase? | FS-3 design | Static display in design harness; animated countdown added in Remotion phase. |
| 6 | What submission method for Q&A questions (chat, form, etc.)? | FS-4 copy | Generic "Send your questions in chat" -- update copy when decided. |
