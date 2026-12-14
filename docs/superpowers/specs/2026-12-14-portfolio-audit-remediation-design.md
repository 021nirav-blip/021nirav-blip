# Portfolio audit remediation — design

Date: 2026-12-14
Status: approved for planning
Scope: `index.html`, `reactor.css` (read-only), no new files shipped

## Context

The portfolio at `021nirav-blip.github.io/021nirav-blip/` is a single static
`index.html` (1,289 lines, ~141 KB) that presents Nirav Sharma's work as a
fictional "STARK/OS" desktop. An external audit scored it 58/100 and raised
fifteen findings. The findings that matter most are structural, not visual:
a mandatory 5.6 s boot gate, no call to action in the first view, four
competing navigation surfaces, and an accessibility model that declares
non-modal windows to be dialogs.

The audit's recommendations 3 and 11 (delete the boot gate, cut three of the
four themes) conflict with a standing constraint: the per-theme centerpiece
animations must survive. This design keeps every theme and every animation
and satisfies both findings by changing *when* the boot runs and which layer
owns navigation.

Verified against source before writing (line numbers are from commit
`d0472aa`):

- `role="dialog"` with no `aria-modal`, line 848
- `html,body { width:100%;height:100%;overflow:hidden }`, line 43
- `body { user-select:none }`, line 44
- 5.6 s boot gate, lines 1257–1285
- no CTA in `.desktop-intro`, lines 427–433
- `Escape` closes overlays and panels but never windows, line 1230

## Decisions

Four decisions were made with the user before design:

1. **Scope: all fifteen findings.** Including the two that need
   reinterpretation to coexist with the animation constraint.
2. **Navigation: persistent top nav.** About · Projects · Experience ·
   Resume · Contact becomes the real IA. The dock stays as the decorative
   OS layer.
3. **Boot: first visit only.** The full sequence runs once per browser,
   then a local flag skips it. `?boot=1` replays, `?skipBoot` still skips.
4. **Type: 15 px body / 13 px secondary / 10 px floor.** Mono labels may sit
   at 10 px; 9 px survives only on decorative chrome.

## Goals

- A first-time visitor can reach projects, résumé and contact without
  learning the desktop metaphor.
- A keyboard or screen-reader user gets a coherent, honest interaction
  model: real regions, working `Escape`, deterministic focus return.
- The page reflows instead of clipping at 320 CSS px and 400 % zoom.
- All four visual profiles and every centerpiece animation remain.
- No invented content: project case studies use only facts already in the
  repository.

## Non-goals

- Rewriting the terminal command dictionary (lines 979–1203). It is the
  personality of the site, not the defect.
- Splitting the single HTML file into modules or adding a build step.
- Measured performance work beyond trimming unused font weights. The
  915 KB `ironAssemble.svg` is already theme-gated and on-demand; removing
  it would mean removing a theme.
- A modal focus trap. The windows are deliberately non-modal.

## Design

### 1. Entry and hero

Current behaviour: `firstVisit` (line 1247) controls only whether the
Getting Started window auto-opens. The boot screen always runs unless
reduced motion or `?skipBoot` is present.

New behaviour:

- On load, boot runs when the `nirav021-starkos-welcomed` flag is absent,
  or when `?boot=1` is present.
- Otherwise `#bootScreen` is removed from the DOM before first paint, so
  there is no flash of an overlay that is about to disappear.
- `finishBoot()` writes `nirav021-starkos-welcomed`.
- `?skipBoot` and `prefers-reduced-motion` keep their existing behaviour
  and take precedence over `?boot=1`.
- The `openApp('readme')` call at line 1255 is removed. The Getting Started
  app remains reachable from Activities and `F1`.

Hero CTAs: a `.intro-actions` row after the intro paragraph, using the
existing `.action-btn` / `.action-btn.secondary` classes and the existing
`data-open` click delegate, so no new routing code is added.

- `VIEW PROJECTS` — primary
- `VIEW RESUME` — secondary
- `CONTACT` — secondary

`.desktop-intro` is `pointer-events:none` (line 136) with a later override
for `h1` and `p` (line 335). The action row needs its own
`pointer-events:auto`.

Accepted trade-off: a brand-new visitor still waits 5.6 s once. This is the
direct consequence of decision 3 and is recorded as a known cost, not a bug.

### 2. Information architecture

A new `.primary-nav` bar, 34 px tall, directly beneath the topbar:

- A `nav` element with `aria-label="Primary"`, five buttons: About,
  Projects, Experience, Resume, Contact.
- Buttons carry `data-open` and reuse the existing delegate. That delegate
  currently lives on `desktopArea` (line 1218), which would miss a nav bar
  rendered outside it; it moves to `desktop` (the `main` element). Dock
  buttons use `data-app`, not `data-open`, so the move cannot double-handle
  a click. No second routing mechanism is introduced.
- The open destination carries `aria-current="true"`. Both the nav and the
  dock are synchronised inside `updateDockRunning()`, which already runs on
  every open, focus, minimize and close transition.
- A new `--navh:34px` custom property; `.desktop-area` inset grows by it.
- At ≤620 px the nav becomes a horizontally scrollable strip
  (`overflow-x:auto`, no visible scrollbar) so five labels fit a 320 px
  viewport without shrinking below 13 px.

Dock changes:

- Buttons keep their current roles. Files, Terminal, Browser, JARVIS and
  Settings are now visibly secondary to the nav.
- The desktop icon labelled `Home` that opens the Files app is renamed
  `Files`.
- `.dock-button` gains `aria-current` on the active app, synchronised in
  `updateDockRunning()`.

Skills is not a primary destination. The Skills app stays in Activities and
is linked from the About window (`VIEW SKILLS`).

Vocabulary: fictional framing is removed from content headings and kept in
decorative chrome.

| Current kicker | New |
|---|---|
| `IDENTITY FILE // 021` | `ABOUT` |
| `R&D ARCHIVE // SELECTED BUILDS` | `PROJECTS` |
| `TECHNICAL INVENTORY // TOOLKIT` | `SKILLS` |
| `CONTRIBUTION LOG // OPEN SOURCE` | `EXPERIENCE` |
| `WEB // TRUSTED DESTINATIONS` | `LINKS` |
| `COMMUNICATIONS // CHANNELS OPEN` | `CONTACT` |
| `PERSONNEL FILE // RENDERED VIEWER` | `RESUME` |
| `CONTROL CENTER // PERSONALIZATION` | `SETTINGS` |
| `LOCAL CONSOLE // PORTFOLIO COMMANDS` | `TERMINAL` |
| `STARK AI INTERFACE // LOCAL BRIEFING` | `BRIEFING` |

Retained as decoration: the `STARK/OS` brand mark, the `.hud-corner`
readouts, `ARC CORE // 021`, the boot screen copy, and the JARVIS app name.

### 3. Window semantics and keyboard

Windows are non-modal desktop windows. The current `role="dialog"` promises
modality that is not implemented and is not wanted.

- `createWindow` (line 848) sets `role="region"` and
  `aria-labelledby="win-<id>-title"`.
- `titlebar()` emits `id="win-<id>-title"` on the `.window-title` span.
- No `aria-modal`, no `inert`, no focus trap. Background content stays
  reachable, which matches the pointer behaviour.
- The window content keeps `tabindex="-1"` and still receives focus on open.

`Escape` order in the existing document handler (line 1228):

1. If the Activities overlay is open, close it and focus the Activities
   button (current behaviour).
2. Else if a floating panel is open, close it (current behaviour).
3. Else if `focusedApp` is set and focus is not inside a text input or
   textarea, close that window and focus its dock button.

Keyboard parity for drag and resize: maximize/restore is already a real
button and is the keyboard path for "make this bigger". Drag and resize stay
pointer-only decoration, with a comment recording that decision. No
arrow-key window management is added.

### 4. Reflow

- `html,body` (line 43) becomes `min-height:100%; overflow-x:hidden`.
- `.desktop` (line 55) gains `min-height:100dvh`.
- In the ≤620 px block (line 301), `.desktop` becomes
  `height:auto; overflow:visible`, so content that exceeds the viewport
  scrolls the page instead of being clipped.
- Windows already become viewport-sized with internal scrolling at that
  breakpoint (line 305) and are left as they are.
- Desktop widths keep the fixed canvas and per-window scrolling.

### 5. Type scale

15 px body, 13 px secondary, 10 px floor:

| Rule | Now | New |
|---|---|---|
| `.window-content p` | 12 | 15 |
| `.window-content h3` | 14 | 16 |
| `.project-card p` | 11 | 14 |
| `.info-tile strong`, `.data-card strong` | 12 | 14 |
| `.data-card p` | 11 | 13 |
| `.browser-link strong` | 12 | 14 |
| `.browser-link small` | 9 | 11 |
| `.contact-row strong` | 12 | 14 |
| `.contact-row small` | 9 | 10 |
| `.setting-row strong` | 11 | 14 |
| `.setting-row small` | 10 | 12 |
| `.action-btn` | 10 | 12 |
| `.skill-chip` | 10 | 12 |
| `.launcher-app` | 11 | 13 |
| `.toast span` | 10 | 12 |
| `.terminal-shell` | 11 | 13 |
| `.desktop-intro p` | 13 | 15 |
| `.desktop-icon` | 10 | 11 |
| `.resume-doc` | 12 | 14 |
| `.tag`, `.timeline-item .date` | 9 | 10 |

Unchanged at 9 px because they are decoration: `.window-tag`,
`.hud-corner`, `.reactor-label`, `.project-card .project-code`.

### 6. Minor findings

- Remove `body { user-select:none }`. Reapply `user-select:none` to
  `.topbar`, `.dock`, `.window-titlebar`, `.desktop-icons`, `.hud-corner`
  and `.boot-card` only.
- Dock state stops being colour-only. The active app's `::before` label
  becomes permanently visible (it is currently hover-only, line 128) and
  the button carries `aria-current="true"`. Text and shape, not just glow.

### 7. Project case studies

Each project card becomes a short case study using only facts already in
`README.md` and the rendered résumé:

**Lazy Notes** — problem: students' messy handwritten notes; built: an
AI handwriting-to-text web app on the Gemma 4 31B API with a responsive
React upload and transcription interface; decisions: Gemini-family model
call instead of a local OCR pipeline, TypeScript end to end; stack: React,
TypeScript, Gemini API.

**FoodPolicer** — problem: nutrition labels are unreadable in a shop;
built: packaged-food analyser producing a personalised health score, a
weekly "Junk Budget" tracker, and a Good/Bad/Ugly ingredient breakdown;
decisions: personalisation from allergies, diet and conditions rather than
one score for everyone; stack: React Native, Expo, Next.js, PostgreSQL,
Gemini API, Google ML Kit.

`REPOSITORY PRIVATE — AVAILABLE ON REQUEST` is replaced by
`REQUEST A WALKTHROUGH ↗` linking to
`mailto:021nirav@gmail.com?subject=Project%20walkthrough%20%E2%80%94%20<project>`
with the project name substituted. No metrics, screenshots or claims that
are not in the repository.

Each card also gets a commented-out block ready for a real screenshot:

```html
<!-- <figure class="case-shot"><img src="assets/case-lazy-notes.png" alt="Lazy Notes" loading="lazy"></figure> -->
```

plus the matching `.case-shot` CSS rule. Nothing visible ships until a real
image exists.

### 8. Performance

The only change is trimming the Google Fonts request. Measured against the
stylesheet: Manrope uses all five requested weights (400 default, 500 on
meta labels, 600, 700 on the brand mark and tile headings, 800 on headings),
so it stays as is. IBM Plex Mono references 400, 500 and 600 but never 700,
so `700` is dropped from the request. That is the entire available win
without redesigning type.

The 915 KB workshop SVG is already `display:none` outside its theme and
`src`-set on demand (line 696). The boot SVG leaves the DOM after its
single run. The HTML itself is ~30 KB gzipped.

No LCP, INP or CLS claim will be made, because none will be measured.

### 9. Themes

No change. All four profiles, the view-transition wipe, the armour draw
loop, the stealth rings, the workshop SVG and the desktop reactor are
preserved.

## Acceptance criteria

1. A first load shows the boot screen; dismissing it and reloading lands
   directly on the desktop.
2. `?boot=1` replays the sequence; `?skipBoot` skips it.
3. The first view contains `VIEW PROJECTS`, `VIEW RESUME` and `CONTACT`.
4. The primary nav opens all five destinations; `aria-current` follows the
   focused window.
5. `Escape` closes the focused app window and returns focus to its dock
   button, and does not close the window while focus is in the terminal
   input.
6. App windows expose `role="region"` and an accessible name; no
   `role="dialog"` remains.
7. At 320 px and at 400 % zoom no content is clipped and the page itself
   requires no horizontal scrolling. The primary nav may scroll horizontally
   within its own strip.
8. No 9 px reading text remains; body copy inside windows renders at 15 px.
9. Portfolio text (name, project titles, email) is selectable.
10. Project cards contain problem/built/decisions/stack and a walkthrough
    link; no "available on request" dead end.
11. All four themes still render and their centerpiece animations still
    run.

## Verification

No test runner exists in this repository. Verification is a headless
browser pass against the local file:

- boot gate behaviour across a reload and `?boot=1`
- nav opens each destination
- `Escape` closes a window and focus lands on the dock button
- 320 px viewport has no horizontal overflow
- each of the four themes renders with its animation present
- `role="dialog"` count is zero

## Risks

- **First-visit cost remains.** Decision 3 keeps 5.6 s in front of a new
  visitor. Reversible in one line if it proves costly in practice.
- **Larger type changes the HUD's visual density.** Window content will
  look less like a terminal readout. This is intended, and the decoration
  keeps its 9 px scale.
- **Reflow is only exercised at mobile widths.** Desktop keeps a clipped
  canvas by design, so ultrawide + heavy zoom is not covered beyond the
  ≤620 px path.
- **Case studies rely on résumé claims.** If a claim is wrong, the fix is
  editing the card, not the layout.
