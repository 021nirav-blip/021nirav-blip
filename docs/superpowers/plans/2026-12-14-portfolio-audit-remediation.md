# Portfolio Audit Remediation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the STARK/OS portfolio reachable, honest and accessible without removing any visual theme or centerpiece animation.

**Architecture:** One static `index.html` is edited in nine small passes. Entry flow and hero are fixed first, then a primary nav becomes the real information architecture, then window semantics and keyboard, then reflow, type, minor findings, project content, and finally a font trim. Each pass is verified in a real browser through `agent-browser` and committed on its own.

**Tech Stack:** Vanilla HTML/CSS/JS in a single file. `reactor.css` is read-only. Verification uses `agent-browser` (CDP + embedded axe-core) against a local `python3 -m http.server`. No npm dependency, no build step, no test framework is added to the repository.

**Spec:** `docs/superpowers/specs/2026-12-14-portfolio-audit-remediation-design.md`

## Global Constraints

- All four visual profiles (`stark`, `ironman`, `stealth`, `workshop`) and every centerpiece animation must survive. Do not delete a theme, SVG, keyframe, or the view-transition wipe. `reactor.css` is read-only.
- Body copy inside windows renders at 15 px, secondary copy at 13 px, and nothing that a person reads sits below 10 px.
- Content may only state facts already present in `README.md`, the rendered résumé, or the existing page. No invented metrics, users, screenshots or outcomes.
- Windows are non-modal. No `aria-modal`, no `inert`, no focus trap.
- No new runtime dependency, no build step, no file split. Only `index.html` and files under `docs/` change.
- Every verification command uses `--session audit` and expects a server on `http://localhost:8123`.
- Commit after every task. One task per commit.

## Pre-flight

- [ ] **Start the local server**

```bash
cd /home/noddy021/Work/021nirav-blip
python3 -m http.server 8123
```

Run it in the background. Every `http://localhost:8123/` URL below assumes it.

- [ ] **Confirm the harness works**

```bash
agent-browser --session audit open http://localhost:8123/?skipBoot
agent-browser --session audit get title
agent-browser --session audit get count "#bootScreen"
```

Expected: title `Nirav-021 | Stark Systems`, `#bootScreen` count `1` (the `skipBoot` path shows the login card, it does not remove the screen — that behaviour is preserved by Task 1).

- [ ] **Capture the accessibility baseline**

```bash
agent-browser --session audit a11y --tags wcag2a,wcag2aa --json > /tmp/opencode/a11y-before.json
```

Record the count of `critical` and `serious` violations. Task 10 compares against this file. Do not paste the whole report into a commit.

---

### Task 1: Entry gate and hero calls to action

Implements spec §1 (findings 3 and 4).

**Files:**
- Modify: `index.html:427-433` (hero markup)
- Modify: `index.html:96-98` area or the polish block near line 335 (CSS)
- Modify: `index.html:1247-1285` (boot gating)
- Modify: `index.html:1249-1256` (`finishBoot`)

**Interfaces:**
- Consumes: `readStore`, `writeStore`, `windowMotionDisabled`, `showLogin`, `finishBoot` — all already defined.
- Produces: `shouldBoot` and `skipBootRequested` booleans scoped to the IIFE; the `nirav021-starkos-welcomed` localStorage key is now written on boot completion, not on page load. Later tasks rely on that key being set so the desktop loads directly.

- [ ] **Step 1: Verify the current failure**

```bash
agent-browser --session audit eval "localStorage.clear()"
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit wait --text "ENTER DESKTOP"
agent-browser --session audit wait --fn "!document.querySelector('#enterDesktop').disabled"
agent-browser --session audit find text "ENTER DESKTOP" click
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit get count "#bootScreen"
agent-browser --session audit get count ".desktop-intro [data-open]"
```

Expected now: boot screen count `1` (it runs again on the second load) and CTA count `0`. Both are the bugs.

- [ ] **Step 2: Add the hero CTAs**

In the `.desktop-intro` block, insert the action row directly after the `<p>` and before `.intro-line`:

```html
        <div class="action-row intro-actions">
          <button class="action-btn" type="button" data-open="projects">VIEW PROJECTS ↗</button>
          <button class="action-btn secondary" type="button" data-open="resume">VIEW RESUME</button>
          <button class="action-btn secondary" type="button" data-open="contact">CONTACT</button>
        </div>
```

Add this rule next to the other `.desktop-intro` polish rules (after line 335):

```css
    .desktop-intro .intro-actions { pointer-events:auto; margin-top:20px; }
```

- [ ] **Step 3: Gate the boot screen on first visit only**

Replace lines 1247-1248:

```js
    const firstVisit=!readStore('nirav021-starkos-welcomed',false);
    if(firstVisit)writeStore('nirav021-starkos-welcomed',true);
```

with:

```js
    const urlParams=new URLSearchParams(location.search);
    const firstVisit=!readStore('nirav021-starkos-welcomed',false);
    const forceBoot=urlParams.has('boot');
    const skipBootRequested=urlParams.has('skipBoot')||windowMotionDisabled();
    const shouldBoot=firstVisit||forceBoot;
```

- [ ] **Step 4: Replace the boot launch block**

Replace the `if(windowMotionDisabled()||new URLSearchParams(location.search).has('skipBoot')) {...} else {...}` block at lines 1272-1285 with:

```js
    if(!shouldBoot) {
      $('#bootScreen')?.remove();
    } else if(skipBootRequested) {
      showLogin(true);
    } else {
      // Restart the SVG animations now so CSS and JS share the same t=0.
      const arc=$('#loginArc');if(arc)arc.replaceWith(arc.cloneNode(true));
      const loginStart=performance.now();
      loginTimers.push(setTimeout(()=>{$('#bootStatus').textContent='CHARGING ARC CORE…';},LOGIN_CHARGING));
      loginTimers.push(setTimeout(()=>showLogin(false),LOGIN_REVEAL));
      loginProgressTimer=setInterval(()=>{
        const p=Math.min(100,(performance.now()-loginStart)/LOGIN_TOTAL*100);
        $('#bootProgress').style.width=p+'%';
        if(p>=100)clearInterval(loginProgressTimer);
      },100);
    }
```

- [ ] **Step 5: Move the first-visit flag into `finishBoot` and drop the readme auto-open**

Replace the body of `finishBoot` lines 1249-1256 with:

```js
    function finishBoot() {
      if(!loginReady)return;
      writeStore('nirav021-starkos-welcomed',true);
      loginTimers.forEach(clearTimeout);clearInterval(loginProgressTimer);
      const screen=$('#bootScreen');if(!screen||screen.classList.contains('done'))return;
      screen.classList.add('done');setTimeout(()=>screen.remove(),550);
      setTimeout(()=>notify(preferences.theme==='ironman'?'IRON MAN ARMOR READY':'J.A.R.V.I.S. online',preferences.theme==='ironman'?'Mark 021 suit interface initialized. Press Ctrl+Alt+T for the armor console or Ctrl+K to search.':'Stark desktop initialized. Press Ctrl+Alt+T for Terminal or Ctrl+K to search.'),380);
    }
```

The `if(firstVisit)setTimeout(()=>openApp('readme'),650);` line is gone. `firstVisit` remains used by `shouldBoot`.

- [ ] **Step 6: Verify the pass**

```bash
agent-browser --session audit eval "localStorage.clear()"
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit wait --text "ENTER DESKTOP"
agent-browser --session audit wait --fn "!document.querySelector('#enterDesktop').disabled"
agent-browser --session audit find text "ENTER DESKTOP" click
agent-browser --session audit wait --fn "localStorage.getItem('nirav021-starkos-welcomed')==='true'"
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit get count "#bootScreen"
agent-browser --session audit get count ".desktop-intro [data-open]"
agent-browser --session audit open "http://localhost:8123/?boot=1"
agent-browser --session audit wait --text "ENTER DESKTOP"
```

Expected: `#bootScreen` count `0` on reload, CTA count `3`, and `?boot=1` brings `ENTER DESKTOP` back.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "feat: boot on first visit only, add hero CTAs"
```

---

### Task 2: Primary navigation and dock state

Implements spec §2 (findings 5, 6, 9) and the routing part of §2.

**Files:**
- Modify: `index.html:405` (insert nav before the dock)
- Modify: `index.html:17-29` (`--navh` custom property)
- Modify: `index.html:131` and `index.html:304` (desktop-area inset)
- Modify: `index.html:423` (rename the Home icon)
- Modify: `index.html:773-781` (`updateDockRunning`)
- Modify: `index.html:1218` (move the `data-open` delegate)

**Interfaces:**
- Consumes: `openApp`, `focusedApp`, `appWindows`, `updateDockRunning`.
- Produces: `.primary-nav button[data-open]` elements; `updateDockRunning()` now also sets `aria-current="true"` on the nav button and dock button matching `focusedApp`. Task 4 and later tasks rely on that synchronisation.

- [ ] **Step 1: Verify the current failure**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit get count ".primary-nav"
agent-browser --session audit click ".desktop-icon:nth-child(3)"
agent-browser --session audit get text ".desktop-icon:nth-child(3) span"
```

Expected now: `.primary-nav` count `0`, and the third desktop icon reads `Home`.

- [ ] **Step 2: Add the nav markup**

Insert after `</header>` (line 403), before `<nav class="dock"`:

```html
    <nav class="primary-nav" aria-label="Primary">
      <button type="button" data-open="about">About</button>
      <button type="button" data-open="projects">Projects</button>
      <button type="button" data-open="experience">Experience</button>
      <button type="button" data-open="resume">Resume</button>
      <button type="button" data-open="contact">Contact</button>
    </nav>
```

- [ ] **Step 3: Add the nav CSS and the height variable**

Add `--navh:34px;` to the `:root` block next to `--topbar:36px;`.

Add after the `.topbar` rules:

```css
    .primary-nav { position:absolute;z-index:690;inset:var(--topbar) 0 auto;height:var(--navh);display:flex;align-items:center;gap:2px;padding:0 10px;background:rgba(3,9,16,.72);border-bottom:1px solid rgba(111,203,223,.14);backdrop-filter:blur(18px);overflow-x:auto;scrollbar-width:none; }
    .primary-nav::-webkit-scrollbar { display:none; }
    .primary-nav button { flex:none;border:0;background:transparent;color:#b9d2de;padding:7px 10px;border-radius:6px;cursor:pointer;font:600 13px var(--font-ui); }
    .primary-nav button:hover { color:var(--text);background:rgba(75,225,244,.09); }
    .primary-nav button[aria-current="true"] { color:var(--cyan);background:rgba(75,225,244,.12); }
```

`z-index:690` is deliberate: it sits above the desktop (`2`), dock (`100`) and windows, but below the Activities overlay (`700`), so the overview still reads as one clean surface. The topbar (`1000`) stays above both, as it does today.

- [ ] **Step 4: Make room for the nav**

Line 131 becomes:

```css
    .desktop-area { position:absolute;inset:calc(var(--topbar) + var(--navh) + 12px) 14px 78px 14px;z-index:2; }
```

Line 304 becomes:

```css
      .desktop-area { inset:calc(var(--topbar) + var(--navh) + 8px) 6px 72px 6px; }
```

- [ ] **Step 5: Rename the mislabelled icon and sync `aria-current`**

Line 423: `<span>Home</span>` becomes `<span>Files</span>`.

Replace the body of `updateDockRunning` (lines 773-781) with:

```js
    function updateDockRunning() {
      $$('.dock-button[data-app]').forEach(b=>{
        const item=appWindows.get(b.dataset.app);b.classList.toggle('running',!!item);
        const active=!!item&&focusedApp===b.dataset.app&&!item.minimized;
        b.classList.toggle('active',active);
        if(active)b.setAttribute('aria-current','true');else b.removeAttribute('aria-current');
      });
      $$('.primary-nav [data-open]').forEach(b=>{
        if(focusedApp===b.dataset.open)b.setAttribute('aria-current','true');else b.removeAttribute('aria-current');
      });
      // Stage light: room dims while any window is actually on screen.
      $('#desktop').classList.toggle('is-focus',[...appWindows.values()].some(w=>!w.minimized&&!w.closing&&!w.minimizing));
      updateEnvState();
    }
```

- [ ] **Step 6: Move the `data-open` delegate out to the desktop shell**

Line 1218 becomes:

```js
    desktop.addEventListener('click',e=>{const id=e.target.closest('[data-open]')?.dataset.open;if(id)openApp(id);});
```

Dock buttons use `data-app`, so this cannot double-handle them.

- [ ] **Step 7: Verify the pass**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit get count ".primary-nav button"
agent-browser --session audit click ".primary-nav button:nth-child(3)"
agent-browser --session audit get text ".app-window .window-title"
agent-browser --session audit eval "[...document.querySelectorAll('.primary-nav button')].filter(b=>b.getAttribute('aria-current')==='true').map(b=>b.textContent)"
agent-browser --session audit get text ".desktop-icon:nth-child(3) span"
```

Expected: count `5`; the window title is `Experience`; the aria-current array is `["Experience"]`; the third icon reads `Files`.

- [ ] **Step 8: Commit**

```bash
git add index.html
git commit -m "feat: add primary nav, sync dock state, fix Home label"
```

---

### Task 3: Remove fiction from content headings

Implements spec §2 vocabulary table (findings 6 and 14).

**Files:**
- Modify: `index.html:807-841` (`appContent` kickers)

**Interfaces:**
- Consumes: nothing new.
- Produces: kicker strings only. Task 8 rewrites the `projects` case body and must keep its `PROJECTS` kicker.

- [ ] **Step 1: Verify the current failure**

```bash
agent-browser --session audit click ".primary-nav button:nth-child(1)"
agent-browser --session audit get text ".window-kicker"
```

Expected now: `IDENTITY FILE // 021`.

- [ ] **Step 2: Replace each content kicker**

Apply these ten single-string substitutions inside `appContent`. Leave `STARK/OS`, `.hud-corner`, `ARC CORE // 021`, the boot copy and the app name `J.A.R.V.I.S.` untouched.

| Find | Replace with |
|---|---|
| `IDENTITY FILE // 021` | `ABOUT` |
| `R&amp;D ARCHIVE // SELECTED BUILDS` | `PROJECTS` |
| `TECHNICAL INVENTORY // TOOLKIT` | `SKILLS` |
| `CONTRIBUTION LOG // OPEN SOURCE` | `EXPERIENCE` |
| `WEB // TRUSTED DESTINATIONS` | `LINKS` |
| `COMMUNICATIONS // CHANNELS OPEN` | `CONTACT` |
| `PERSONNEL FILE // RENDERED VIEWER` | `RESUME` |
| `CONTROL CENTER // PERSONALIZATION` | `SETTINGS` |
| `LOCAL CONSOLE // PORTFOLIO COMMANDS` | `TERMINAL` |
| `STARK AI INTERFACE // LOCAL BRIEFING` | `BRIEFING` |

- [ ] **Step 3: Link Skills from About**

In the `case 'about'` action row, add a fourth button after `CONTACT`:

```html
<button class="action-btn secondary" data-open-app="skills">VIEW SKILLS</button>
```

Window-embedded buttons use `data-open-app`, not `data-open`. Keep that distinction.

- [ ] **Step 4: Verify the pass**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit click ".primary-nav button:nth-child(1)"
agent-browser --session audit get text ".window-kicker"
agent-browser --session audit get count "[data-open-app='skills']"
agent-browser --session audit click "[data-open-app='skills']"
agent-browser --session audit get text ".app-window:last-child .window-title"
```

Expected: kicker `ABOUT`, one Skills button, and a `Skills` window opens from it.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "content: plain headings, link Skills from About"
```

---

### Task 4: Window semantics, Escape and focus return

Implements spec §3 (findings 1 and 8).

**Files:**
- Modify: `index.html:802` (`titlebar`)
- Modify: `index.html:848` (`createWindow`)
- Modify: `index.html:875-880` (`finishClosingWindow`)
- Modify: `index.html:1228-1238` (Escape branch)

**Interfaces:**
- Consumes: `focusedApp`, `closeWindow`, `appWindows`.
- Produces: every `.app-window` carries `role="region"` and `aria-labelledby="win-<id>-title"`; the titlebar span carries that id. `finishClosingWindow` no longer focuses the next window; it returns focus to the closing app's dock button.

- [ ] **Step 1: Verify the current failure**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit click ".primary-nav button:nth-child(2)"
agent-browser --session audit eval "document.querySelectorAll('[role=dialog]').length"
agent-browser --session audit press Escape
agent-browser --session audit get count ".app-window"
```

Expected now: `role=dialog` count `1`, and the window still open after Escape.

- [ ] **Step 2: Give the title element an id**

In `titlebar` (line 802), change the title span to:

```html
<span class="window-title" id="win-${id}-title">${title}</span>
```

- [ ] **Step 3: Declare windows as regions**

In `createWindow` (line 848), replace `el.setAttribute('role','dialog')` and `el.setAttribute('aria-label',app.name)` with:

```js
el.setAttribute('role','region');el.setAttribute('aria-labelledby','win-'+id+'-title');
```

- [ ] **Step 4: Return focus to the opener on close**

Replace `finishClosingWindow` (lines 875-880) with:

```js
    function finishClosingWindow(id,item) {
      if(appWindows.get(id)!==item)return;
      const hadFocus=item.el.contains(document.activeElement);
      item.closing=false;clearWindowMotion(item);item.el.remove();appWindows.delete(id);
      if(focusedApp===id){focusedApp=null;setTopApp(null);}
      updateDockRunning();
      if(hadFocus)document.querySelector(`.dock-button[data-app="${id}"]`)?.focus({preventScroll:true});
    }
```

- [ ] **Step 5: Add the Escape branch**

Replace the Escape line in the document keydown handler (line 1230) with:

```js
      if(e.key==='Escape'){
        if($('#activitiesOverlay').classList.contains('open')){toggleActivities(false);$('#activitiesButton').focus({preventScroll:true});return;}
        if($('#quickPanel').classList.contains('open')||$('#calendarPanel').classList.contains('open')){closeFloatingPanels();return;}
        if(focusedApp&&!typing)closeWindow(focusedApp);
        return;
      }
```

`typing` is already computed in that handler, so Escape inside the terminal input will not close the window.

- [ ] **Step 6: Verify the pass**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit click ".primary-nav button:nth-child(2)"
agent-browser --session audit eval "document.querySelectorAll('[role=dialog]').length"
agent-browser --session audit eval "document.querySelector('.app-window').getAttribute('aria-labelledby')+':'+document.getElementById('win-projects-title').textContent"
agent-browser --session audit eval "document.querySelector('.app-window .window-content').focus()"
agent-browser --session audit press Escape
agent-browser --session audit wait --fn "!document.querySelector('.app-window')"
agent-browser --session audit eval "document.activeElement.dataset.app"
```

Expected: dialog count `0`; `win-projects-title:Projects`; after Escape the window is gone and `document.activeElement.dataset.app` is `projects`.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "a11y: non-modal window regions, Escape close, focus return"
```

---

### Task 5: Reflow at 320 px and 400 % zoom

Implements spec §4 (finding 2).

**Files:**
- Modify: `index.html:43` (`html,body`)
- Modify: `index.html:301-308` (mobile block)

**Interfaces:**
- Consumes: nothing.
- Produces: vertical page scrolling at ≤620 px; the desktop shell stops clipping below that breakpoint.

- [ ] **Step 1: Verify the current failure**

```bash
agent-browser --session audit set viewport 320 640
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit eval "getComputedStyle(document.documentElement).overflowY"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.desktop')).overflow"
```

Expected now: `overflowY` is `hidden` and `.desktop` overflow is `hidden`.

- [ ] **Step 2: Allow vertical page scroll**

Line 43 becomes:

```css
    html,body { width:100%;height:100%;margin:0;overflow-x:hidden;background:var(--bg);color:var(--text);font-family:var(--font-ui); }
```

With one axis hidden and the other `visible`, CSS computes the vertical axis to `auto` — that is the intended, spec-compliant behaviour.

- [ ] **Step 3: Let the shell grow on small screens**

Inside the existing `@media (max-width:620px)` block (line 301), add as the first rule:

```css
      .desktop { height:auto;min-height:100dvh;overflow:visible; }
```

- [ ] **Step 4: Verify the pass**

```bash
agent-browser --session audit set viewport 320 640
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit eval "getComputedStyle(document.documentElement).overflowY"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.desktop')).overflow"
agent-browser --session audit eval "document.scrollingElement.scrollWidth<=window.innerWidth"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.primary-nav')).overflowX"
```

Expected: `auto`, `visible`, `true`, `auto`.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "a11y: reflow the shell at 320px instead of clipping"
```

---

### Task 6: Type scale

Implements spec §5 (finding 7).

**Files:**
- Modify: the CSS rules named in the table below, lines 133-296.

**Interfaces:**
- Consumes: nothing.
- Produces: 15 px body copy, 13-14 px secondary copy, 10 px floor for anything read. Task 8's case-study `dd` rule is written against this scale.

- [ ] **Step 1: Verify the current failure**

```bash
agent-browser --session audit set viewport 1280 800
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit click ".primary-nav button:nth-child(2)"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.window-content p')).fontSize"
```

Expected now: `12px`.

- [ ] **Step 2: Apply the scale**

Change only the `font-size` (or the `font:` shorthand weight+size) value in each rule. Everything else in the rule stays.

| Rule | Now | New |
|---|---|---|
| `.desktop-icon` | `10px` | `11px` |
| `.desktop-intro p` | `13px` | `15px` |
| `.desktop-meta` | `9px` | `10px` |
| `.window-content h3` | `14px` | `16px` |
| `.window-content p` | `12px` | `15px` |
| `.window-content p` `line-height` | `1.8` | `1.62` |
| `.window-kicker` | `9px` | `10px` |
| `.info-tile small,.data-card small` | `9px` | `10px` |
| `.info-tile strong,.data-card strong` | `12px` | `14px` |
| `.data-card p` | `11px` | `13px` |
| `.tag` | `9px` | `10px` |
| `.action-btn` | `10px` | `12px` |
| `.skill-group h3` | `10px` | `11px` |
| `.skill-chip` | `10px` | `12px` |
| `.timeline-item .date` | `9px` | `10px` |
| `.project-card .project-code` | `9px` | `10px` |
| `.project-card p` | `11px` | `14px` |
| `.file-nav` | `10px` | `12px` |
| `.file-item` | `10px` | `12px` |
| `.browser-bar` | `10px` | `11px` |
| `.browser-link strong` | `12px` | `14px` |
| `.browser-link small` | `9px` | `11px` |
| `.contact-row small` | `9px` | `10px` |
| `.contact-row strong` | `12px` | `14px` |
| `.setting-row strong` | `11px` | `14px` |
| `.setting-row small` | `10px` | `12px` |
| `.setting-row select,.setting-row input` | `10px` | `12px` |
| `.terminal-shell` | `11px` | `13px` |
| `.terminal-input` | `11px` | `13px` |
| `.launcher-app` | `11px` | `13px` |
| `.quick-tile strong` | `10px` | `12px` |
| `.quick-tile small` | `9px` | `10px` |
| `.calendar-panel strong` | `10px` | `11px` |
| `.calendar-panel p` | `10px` | `12px` |
| `.toast strong` | `10px` | `11px` |
| `.toast span` | `10px` | `12px` |
| `.resume-doc` | `12px` | `14px` |
| `.resume-doc h3` | `15px` | `16px` |
| `.mobile .desktop-icon` (line 304) | `9px` | `10px` |
| `.mobile .launcher-app` (line 306) | `10px` | `12px` |
| `.mobile .toast span` (line 306) | `9px` | `10px` |

Leave at 9 px because they are decoration, not reading: `.window-tag`, `.hud-corner`, `.reactor-label`.

- [ ] **Step 3: Verify the pass**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit click ".primary-nav button:nth-child(2)"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.window-content p')).fontSize"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.desktop-meta')).fontSize"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.window-tag')).fontSize"
```

Expected: `15px`, `10px`, `9px` (the last one is the retained decoration).

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "style: raise reading type to 15px, 10px floor"
```

---

### Task 7: Text selection and non-colour dock state

Implements spec §6 (findings 12 and 13).

**Files:**
- Modify: `index.html:44` (`body`)
- Modify: `index.html:123-129` (dock rules)

**Interfaces:**
- Consumes: `aria-current` set by Task 2.
- Produces: selectable portfolio text; the active dock button carries a visible label on desktop and a heavier icon stroke everywhere.

- [ ] **Step 1: Verify the current failure**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit eval "getComputedStyle(document.body).userSelect"
agent-browser --session audit click ".primary-nav button:nth-child(1)"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.dock-button[data-app=about]'),'::before').opacity"
```

Expected now: `none` and `0`.

- [ ] **Step 2: Scope the selection block**

Line 44 becomes:

```css
    body { -webkit-font-smoothing:antialiased; }
```

Add directly after it:

```css
    .topbar,.dock,.window-titlebar,.desktop-icons,.hud-corner,.boot-card { user-select:none; }
```

- [ ] **Step 3: Make the active dock state visible without colour**

Add after the `.dock-button:hover::before` rule (line 128):

```css
    .dock-button[aria-current="true"]::before { opacity:1;transform:translate(-50%,0); }
    .dock-button[aria-current="true"] .icon { stroke-width:2.4; }
```

- [ ] **Step 4: Verify the pass**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit eval "getComputedStyle(document.body).userSelect"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.topbar')).userSelect"
agent-browser --session audit click ".primary-nav button:nth-child(1)"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.dock-button[data-app=about]'),'::before').opacity"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.dock-button[data-app=about] .icon')).strokeWidth"
```

Expected: `auto`, `none`, `1`, `2.4px`.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "a11y: selectable text, non-colour dock state"
```

---

### Task 8: Project case studies

Implements spec §7 (finding 15).

**Files:**
- Modify: `index.html:808` (`case 'projects'`)
- Modify: `index.html:227` (project card CSS)

**Interfaces:**
- Consumes: the `PROJECTS` kicker from Task 3; the type scale from Task 6.
- Produces: `.case-facts` definition lists, `.case-link` mailto links, and a commented `.case-shot` slot per card.

- [ ] **Step 1: Verify the current failure**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit click ".primary-nav button:nth-child(2)"
agent-browser --session audit eval "document.querySelector('.window-content').textContent.includes('AVAILABLE ON REQUEST')"
agent-browser --session audit get count ".case-facts"
```

Expected now: `true` and `0`.

- [ ] **Step 2: Replace the projects content**

Replace the whole `case 'projects': return ...` string with:

```js
        case 'projects': return `<div class="window-kicker">PROJECTS</div><h2>Projects</h2><p>Two products built end to end. Both repositories are private while the work is unfinished — ask for a walkthrough and I will open the code and the decisions behind it.</p><div class="project-list">
<article class="project-card"><span class="project-code">PROJECT 001 / AI PRODUCTIVITY</span><h3>Lazy Notes</h3>
<dl class="case-facts"><dt>Problem</dt><dd>Handwritten student notes are slow to re-read and impossible to search.</dd><dt>Built</dt><dd>An AI handwriting-to-text web app that turns photographed notes into clean text, with a responsive React upload and transcription interface built for use between lectures.</dd><dt>Decisions</dt><dd>A hosted Gemini-family model (Gemma 4 31B API) instead of a local OCR pipeline, so accuracy improves without shipping a model to the browser. TypeScript across the app.</dd></dl>
<div class="tag-row"><span class="tag">React</span><span class="tag">TypeScript</span><span class="tag">Gemini API</span></div>
<a class="case-link" href="mailto:021nirav@gmail.com?subject=Project%20walkthrough%20%E2%80%94%20Lazy%20Notes">REQUEST A WALKTHROUGH ↗</a>
<!-- <figure class="case-shot"><img src="assets/case-lazy-notes.png" alt="Lazy Notes transcription screen" loading="lazy"></figure> -->
</article>
<article class="project-card"><span class="project-code">PROJECT 002 / MOBILE + WEB</span><h3>FoodPolicer</h3>
<dl class="case-facts"><dt>Problem</dt><dd>Nutrition labels are unreadable in a shop, and a single score says nothing about your own allergies or diet.</dd><dt>Built</dt><dd>A packaged-food analyser that scans ingredients and returns a personalised health score, a weekly Junk Budget tracker, and a Good / Bad / Ugly ingredient breakdown.</dd><dt>Decisions</dt><dd>Personalisation from allergies, dietary preference and existing conditions rather than one score for everyone. React Native and Expo for one codebase on both platforms, Postgres for the weekly history.</dd></dl>
<div class="tag-row"><span class="tag">React Native</span><span class="tag">Expo</span><span class="tag">Next.js</span><span class="tag">PostgreSQL</span><span class="tag">Gemini API</span><span class="tag">ML Kit</span></div>
<a class="case-link" href="mailto:021nirav@gmail.com?subject=Project%20walkthrough%20%E2%80%94%20FoodPolicer">REQUEST A WALKTHROUGH ↗</a>
<!-- <figure class="case-shot"><img src="assets/case-foodpolicer.png" alt="FoodPolicer verdict screen" loading="lazy"></figure> -->
</article>
</div>`;
```

- [ ] **Step 3: Add the case-study CSS**

Add after the `.project-card a` rules (line 227):

```css
    .case-facts { margin:0 0 14px; }
    .case-facts dt { font:600 10px var(--font-mono);letter-spacing:.12em;text-transform:uppercase;color:var(--gold);margin-top:10px; }
    .case-facts dd { margin:3px 0 0;color:#a6bdc9;font-size:14px;line-height:1.6; }
    .case-shot { margin:14px 0 0;border:1px solid var(--line);border-radius:8px;overflow:hidden; }
    .case-shot img { display:block;width:100%;height:auto; }
```

- [ ] **Step 4: Verify the pass**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit click ".primary-nav button:nth-child(2)"
agent-browser --session audit get count ".case-facts"
agent-browser --session audit eval "document.querySelector('.window-content').textContent.includes('AVAILABLE ON REQUEST')"
agent-browser --session audit eval "[...document.querySelectorAll('.case-link')].every(a=>a.href.startsWith('mailto:')&&a.href.includes('walkthrough'))"
agent-browser --session audit get count ".case-shot"
```

Expected: two `.case-facts`, `false`, `true`, and `0` visible screenshots (no placeholder box shipped).

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "content: project case studies replace private-repo dead end"
```

---

### Task 9: Font request trim

Implements spec §8 (finding 10).

**Files:**
- Modify: `index.html:14`

**Interfaces:**
- Consumes: nothing.
- Produces: nothing that later tasks depend on.

- [ ] **Step 1: Verify the current failure**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit eval "document.querySelector('link[href*=fonts.googleapis]').href.includes('Plex+Mono:wght@400;500;600;700')"
```

Expected now: `true`.

- [ ] **Step 2: Drop the unused mono weight**

Line 14's `family=IBM+Plex+Mono:wght@400;500;600;700` becomes `family=IBM+Plex+Mono:wght@400;500;600`. Manrope keeps all five weights because all five are used.

- [ ] **Step 3: Verify the pass**

```bash
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit eval "document.querySelector('link[href*=fonts.googleapis]').href.includes('Plex+Mono:wght@400;500;600;700')"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.window-kicker')).fontFamily"
```

Expected: `false`, and the kicker still resolves to `IBM Plex Mono`.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "perf: drop unused mono font weight"
```

---

### Task 10: Theme regression and accessibility audit

Implements spec §9 and the acceptance criteria that span tasks.

**Files:** none. Verification only.

**Interfaces:**
- Consumes: everything produced above.
- Produces: the final evidence block for the completion report.

- [ ] **Step 1: Check every theme still renders its animation**

Run for each value in `stark`, `ironman`, `stealth`, `workshop`:

```bash
agent-browser --session audit eval "localStorage.setItem('nirav021-starkos', JSON.stringify({theme:'stealth',reduceMotion:false}))"
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit eval "document.documentElement.dataset.theme"
agent-browser --session audit eval "getComputedStyle(document.querySelector('.stealth-jarvis')).display"
agent-browser --session audit eval "document.querySelectorAll('.sd-rot').length && document.querySelector('.sd-rot').getAnimations().length"
```

Expected per theme: dataset theme matches; the theme's centerpiece is `block` and reports at least one running animation.

| Theme | Centerpiece | Hidden profiles that must be `none` |
|---|---|---|
| `stark` | `.desktop-reactor` block, `.d-rot` animating | `.ironman-helmet`, `.stealth-jarvis`, `.workshop-assemble` |
| `ironman` | `.ironman-helmet` block, `.im-path` animating | `.desktop-reactor`, `.stealth-jarvis` |
| `stealth` | `.stealth-jarvis` block, `.sd-rot` animating | `.desktop-reactor`, `.ironman-helmet` |
| `workshop` | `.workshop-assemble` block with `src` set | `.desktop-reactor`, `.stealth-jarvis` |

- [ ] **Step 2: Run the accessibility audit**

```bash
agent-browser --session audit a11y --tags wcag2a,wcag2aa --json > /tmp/opencode/a11y-after.json
agent-browser --session audit eval "document.querySelectorAll('[role=dialog]').length"
```

Expected: no `critical` or `serious` violation that was not already in `/tmp/opencode/a11y-before.json`, and dialog count `0`. Investigate every new violation before calling the task done; a new rule firing means the design is wrong, not that the audit is.

- [ ] **Step 3: Walk the acceptance criteria**

```bash
agent-browser --session audit set viewport 1280 800
agent-browser --session audit open http://localhost:8123/
agent-browser --session audit get count ".primary-nav button"
agent-browser --session audit get count ".desktop-intro [data-open]"
agent-browser --session audit eval "getComputedStyle(document.body).userSelect"
agent-browser --session audit get count "[role=dialog]"
agent-browser --session audit set viewport 320 640
agent-browser --session audit eval "document.scrollingElement.scrollWidth<=window.innerWidth"
```

Expected: `5`, `3`, `auto`, `0`, `true`.

- [ ] **Step 4: Commit any fix the audit forced, or nothing**

If Step 1 or 2 required a correction, commit it:

```bash
git add index.html
git commit -m "fix: <what the audit caught>"
```

If nothing changed, no commit — say so explicitly in the completion report.

---

## Self-review

**Spec coverage:** §1 → Task 1. §2 nav → Task 2. §2 vocabulary → Task 3. §3 → Task 4. §4 → Task 5. §5 → Task 6. §6 → Task 7. §7 → Task 8. §8 → Task 9. §9 and cross-cutting acceptance → Task 10. No spec section is unimplemented.

**Placeholder scan:** no TBD, no "handle edge cases", no "similar to Task N". Every code step contains the literal replacement text. The two commented-out `<figure>` blocks in Task 8 are intentional product content, not plan placeholders, and the plan verifies they ship invisible.

**Type consistency:** `data-open` (nav, desktop icons) is never confused with `data-open-app` (inside windows); Task 3 and Task 8 both state the distinction. `win-<id>-title` is created in Task 4 Step 2 and consumed in Task 4 Step 3 and Step 6. `aria-current` is produced in Task 2 Step 5 and consumed by Task 7 Step 3 and Task 10.

**Known deviation from the approved spec:** spec acceptance criterion 5 says focus returns to "its dock button". Task 4 implements exactly that and drops the current next-window focus behaviour. This is a deliberate simplification toward the audit's "focus returns to the opener" and should be noted in the completion report.
