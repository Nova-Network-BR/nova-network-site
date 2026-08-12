# NOVA Network Motion & Visual Polish Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add subtle load/toggle motion, an ambient boat animation, and light visual refinement to the already-published NOVA Network manifesto page, without changing its architecture.

**Architecture:** All changes are inline edits to the existing single `index.html` — new `@keyframes`/`transition` CSS and small additions to the existing `setLang` function. No new files, no new dependencies, no build step.

**Tech Stack:** Plain CSS animations/transitions, vanilla JavaScript. Verification via Playwright (Chromium) through Node, same tool used throughout this project.

## Global Constraints

- Single file, no build step, no external dependency (spec: "Restrições herdadas").
- No new content sections — manifesto-only (spec: "Fora de escopo").
- `#motif-layer` stays exactly `position:fixed; inset:0; overflow:hidden;` — unchanged. Any boat animation is a `transform` on `#boat-motif` itself only, never on `#motif-layer` or `body` (spec: "Restrições herdadas" — this is what fixed the prior round's critical scroll-lock bug; regressing it is the single worst outcome this plan could produce).
- The existing accessibility fixes (the `<h1>`, the localized `aria-label`, the `localStorage` try/catch guards) must remain unbroken.
- `prefers-reduced-motion: reduce` must fully disable every new animation/transition added by this plan (spec: "1. Movimento").
- No-JS users must still see the full manifesto text immediately, unstyled by any animation (this plan must not regress the no-JS static-fallback hardening from the prior round).

## File Structure

- Modify: `index.html` — the only file this plan touches.
- Verification scripts (not part of the deliverable) go in the session scratchpad: `<scratchpad>/nn2_validate_1.js` … `nn2_validate_5.js`.

---

### Task 1: Typography contrast, spacing tokens, and divider rule

**Files:**
- Modify: `index.html:8-17` (root tokens), `index.html:50-92` (header/manifesto CSS), `index.html:123-134` (header/manifesto markup)
- Verify: `<scratchpad>/nn2_validate_1.js`

**Interfaces:**
- Produces: new CSS custom properties `--space-xs` (0.75rem), `--space-sm` (1rem); new element `<hr id="divider">` between `</header>` and `<main id="manifesto">`.
- Consumes: existing `--rule`, `--nova-deep` tokens from the current `:root` block.

- [ ] **Step 1: Add spacing tokens to `:root`**

In `index.html`, find:
```css
    --rule:rgba(27,38,53,.14);
    --font-display:"Iowan Old Style","Palatino Linotype",Palatino,Georgia,"Times New Roman",serif;
```
Replace with:
```css
    --rule:rgba(27,38,53,.14);
    --space-xs:0.75rem;
    --space-sm:1rem;
    --font-display:"Iowan Old Style","Palatino Linotype",Palatino,Georgia,"Times New Roman",serif;
```

- [ ] **Step 2: Use the new tokens for existing hardcoded spacing**

Find:
```css
  #site-header{
    display:flex;
    align-items:center;
    gap:.75rem;
    z-index:1;
  }
```
Replace with:
```css
  #site-header{
    display:flex;
    align-items:center;
    gap:var(--space-xs);
    z-index:1;
  }
```

Find:
```css
  #lang-toggle{
    margin-left:1rem;
```
Replace with:
```css
  #lang-toggle{
    margin-left:var(--space-sm);
```

- [ ] **Step 3: Add the divider rule's CSS**

Find:
```css
  #manifesto{
    max-width:640px;
    text-align:center;
    font-family:var(--font-display);
    font-size:clamp(1.15rem,2.4vw,1.6rem);
    line-height:1.55;
    z-index:1;
  }
```
Replace with (widens the contrast between the opening line and the body, and adds the divider's style):
```css
  #divider{
    width:48px;
    height:1px;
    border:none;
    background:var(--rule);
    flex:none;
    z-index:1;
  }
  #manifesto{
    max-width:640px;
    text-align:center;
    font-family:var(--font-display);
    font-size:clamp(1.05rem,2vw,1.45rem);
    line-height:1.55;
    z-index:1;
  }
  #manifesto p:first-of-type{
    font-size:clamp(1.4rem,3.2vw,2rem);
  }
```

- [ ] **Step 4: Add the divider element to the markup**

Find:
```html
  <main id="manifesto">
```
Replace with:
```html
  <hr id="divider">
  <main id="manifesto">
```

- [ ] **Step 5: Write `<scratchpad>/nn2_validate_1.js`**

```js
const { chromium } = require("playwright");
const FILE = "C:/Users/ferna_sdj9vy0/Documents/NOVOS PROJETOS - CLAUDE E DRIVE PESSOAL/nova-network-site/.claude/worktrees/nova-network-manifesto/index.html";

(async () => {
  const browser = await chromium.launch({ channel: "chrome", headless: true });
  const page = await browser.newPage({ viewport: { width: 1280, height: 900 } });
  const errors = [];
  page.on("pageerror", e => errors.push(e.message));
  await page.goto("file:///" + FILE, { waitUntil: "load" });

  const dividerVisible = await page.isVisible("#divider");
  const firstSize = await page.evaluate(() => parseFloat(getComputedStyle(document.querySelector("#manifesto p:first-of-type")).fontSize));
  const bodySize = await page.evaluate(() => parseFloat(getComputedStyle(document.querySelectorAll("#manifesto p")[1]).fontSize));
  const headerGap = await page.evaluate(() => getComputedStyle(document.getElementById("site-header")).gap);

  console.log(JSON.stringify({ dividerVisible, firstSize, bodySize, firstBiggerThanBody: firstSize > bodySize, headerGap, errors }, null, 2));
  await browser.close();
})();
```

- [ ] **Step 6: Run it**

Run: `node nn2_validate_1.js`

Expected: `dividerVisible: true`, `firstBiggerThanBody: true` (the opening paragraph's computed font size is now larger than the second paragraph's), `headerGap: "12px"` (0.75rem at the default 16px root size), `errors: []`.

---

### Task 2: Manifesto load-reveal animation

**Files:**
- Modify: `index.html` (adds `@keyframes` + `.reveal`/`.revealed` CSS rules, adds a few lines to the bottom `<script>` block)
- Verify: `<scratchpad>/nn2_validate_2.js`

**Interfaces:**
- Consumes: `#manifesto` element from Task 1 (or the original file if Task 1 hasn't touched that ID's presence — it exists since the original file).
- Produces: CSS classes `.reveal` and `.revealed` on `#manifesto`, used only internally by this task's own script addition — no other task touches these.

- [ ] **Step 1: Add the keyframes and reveal/revealed rules**

Find (this is the `#manifesto p:last-of-type` rule already in the file):
```css
  #manifesto p:last-of-type{ margin-bottom:0; }
```
Replace with:
```css
  #manifesto p:last-of-type{ margin-bottom:0; }
  @keyframes manifesto-reveal{
    from{ opacity:0; transform:translateY(8px); }
    to{ opacity:1; transform:translateY(0); }
  }
  #manifesto.reveal p{ animation: manifesto-reveal .5s ease-out both; }
  #manifesto.reveal p:nth-child(2){ animation-delay:.08s; }
  #manifesto.reveal p:nth-child(3){ animation-delay:.16s; }
  #manifesto.reveal p:nth-child(4){ animation-delay:.24s; }
  #manifesto.revealed p{ animation:none; opacity:1; transform:none; }
```

This deliberately does NOT set `opacity`/`transform` on the bare `#manifesto p` rule — a no-JS visitor (who never gets the `.reveal`/`.revealed` classes added) sees the paragraphs at their natural, fully-visible state with no animation at all.

- [ ] **Step 2: Trigger the reveal from the existing script, and lock it after it finishes**

Find (the last two lines of the existing bottom `<script>` block):
```js
  setLang(storedLang === "pt" ? "pt" : "en");
  document.getElementById("footer-year").textContent = String(new Date().getFullYear());
```
Replace with:
```js
  setLang(storedLang === "pt" ? "pt" : "en");
  document.getElementById("footer-year").textContent = String(new Date().getFullYear());
  const manifestoEl = document.getElementById("manifesto");
  manifestoEl.classList.add("reveal");
  setTimeout(() => {
    manifestoEl.classList.remove("reveal");
    manifestoEl.classList.add("revealed");
  }, 750);
```

`750` is comfortably after the last paragraph's animation finishes (0.24s delay + 0.5s duration = 0.74s). Once `.revealed` is applied, later language toggles (Task 3) will not replay this animation, because `#manifesto.revealed p{ animation:none; }` wins by then.

- [ ] **Step 3: Write `<scratchpad>/nn2_validate_2.js`**

```js
const { chromium } = require("playwright");
const FILE = "C:/Users/ferna_sdj9vy0/Documents/NOVOS PROJETOS - CLAUDE E DRIVE PESSOAL/nova-network-site/.claude/worktrees/nova-network-manifesto/index.html";

(async () => {
  const browser = await chromium.launch({ channel: "chrome", headless: true });
  const page = await browser.newPage({ viewport: { width: 1280, height: 900 } });
  await page.goto("file:///" + FILE, { waitUntil: "load" });

  const classesRightAfterLoad = await page.evaluate(() => document.getElementById("manifesto").className);
  await page.waitForTimeout(900);
  const classesAfterSettle = await page.evaluate(() => document.getElementById("manifesto").className);
  const firstParagraphOpacity = await page.evaluate(() => getComputedStyle(document.querySelector('[data-lang="en"] p:first-of-type')).opacity);
  const animationNameAfterSettle = await page.evaluate(() => getComputedStyle(document.querySelector('[data-lang="en"] p:first-of-type')).animationName);

  // toggle language after settling -- the reveal must NOT replay
  await page.click("#lang-toggle");
  await page.waitForTimeout(400);
  const ptAnimationNameAfterToggle = await page.evaluate(() => getComputedStyle(document.querySelector('[data-lang="pt"] p:first-of-type')).animationName);

  console.log(JSON.stringify({
    classesRightAfterLoad, classesAfterSettle,
    firstParagraphOpacity, animationNameAfterSettle,
    ptAnimationNameAfterToggle
  }, null, 2));
  await browser.close();
})();
```

- [ ] **Step 4: Run it**

Run: `node nn2_validate_2.js`

Expected: `classesRightAfterLoad: "reveal"`, `classesAfterSettle: "revealed"`, `firstParagraphOpacity: "1"`, `animationNameAfterSettle: "none"`, `ptAnimationNameAfterToggle: "none"` (confirms the reveal keyframe does not replay when the Portuguese block becomes visible via a later toggle).

---

### Task 3: Language toggle crossfade

**Files:**
- Modify: `index.html` (adds a `[data-lang].fading` transition rule, rewrites `setLang` and its two call sites)
- Verify: `<scratchpad>/nn2_validate_3.js`

**Interfaces:**
- Consumes: `setLang`, `LABEL`, `ARIA_LABEL`, `[data-lang="en"]`/`[data-lang="pt"]`, `#lang-toggle` from the existing script (all already in the file).
- Produces: `setLang(lang, animate)` — now takes a second parameter. `animate` defaults to a truthy call from the click handler; the initial-load call passes `false` explicitly. No other task calls `setLang`, so this signature change is self-contained.

- [ ] **Step 1: Add the fade transition CSS**

Find:
```css
  #manifesto p:last-of-type{ margin-bottom:0; }
```
(this is now preceded by Task 2's additions if done in order — find this exact line, it is unchanged by Task 2) and add immediately after it, before the `@keyframes manifesto-reveal` block Task 2 added (or anywhere inside `<style>` if Task 2 hasn't run yet — the two additions don't overlap):
```css
  [data-lang]{ transition: opacity .15s ease; }
  [data-lang].fading{ opacity:0; }
```

- [ ] **Step 2: Rewrite `setLang` and its call sites**

Find the entire existing function and its two call sites:
```js
  function setLang(lang){
    const normalized = lang === "pt" ? "pt" : "en";
    document.documentElement.lang = normalized;
    document.querySelector('[data-lang="en"]').hidden = normalized !== "en";
    document.querySelector('[data-lang="pt"]').hidden = normalized !== "pt";
    const toggle = document.getElementById("lang-toggle");
    toggle.textContent = LABEL[normalized];
    toggle.setAttribute("aria-label", ARIA_LABEL[normalized]);
    try { localStorage.setItem("novaLang", normalized); } catch (e) {}
  }
  document.getElementById("lang-toggle").addEventListener("click", () => {
    setLang(document.documentElement.lang === "en" ? "pt" : "en");
  });
  let storedLang = null;
  try { storedLang = localStorage.getItem("novaLang"); } catch (e) {}
  setLang(storedLang === "pt" ? "pt" : "en");
```
Replace with:
```js
  function setLang(lang, animate){
    const normalized = lang === "pt" ? "pt" : "en";
    const en = document.querySelector('[data-lang="en"]');
    const pt = document.querySelector('[data-lang="pt"]');
    const showing = normalized === "en" ? en : pt;
    const hiding = normalized === "en" ? pt : en;

    function apply(){
      document.documentElement.lang = normalized;
      hiding.hidden = true;
      showing.hidden = false;
      const toggle = document.getElementById("lang-toggle");
      toggle.textContent = LABEL[normalized];
      toggle.setAttribute("aria-label", ARIA_LABEL[normalized]);
      try { localStorage.setItem("novaLang", normalized); } catch (e) {}
    }

    if (animate && !hiding.hidden){
      hiding.classList.add("fading");
      setTimeout(() => {
        apply();
        showing.classList.add("fading");
        requestAnimationFrame(() => showing.classList.remove("fading"));
      }, 150);
    } else {
      apply();
    }
  }
  document.getElementById("lang-toggle").addEventListener("click", () => {
    setLang(document.documentElement.lang === "en" ? "pt" : "en", true);
  });
  let storedLang = null;
  try { storedLang = localStorage.getItem("novaLang"); } catch (e) {}
  setLang(storedLang === "pt" ? "pt" : "en", false);
```

The initial-load call now explicitly passes `false` so the very first paint never fades — it shows the stored/default language immediately, and Task 2's `.reveal` animation (unaffected by this task) still runs on that initial content.

- [ ] **Step 3: Write `<scratchpad>/nn2_validate_3.js`**

```js
const { chromium } = require("playwright");
const FILE = "C:/Users/ferna_sdj9vy0/Documents/NOVOS PROJETOS - CLAUDE E DRIVE PESSOAL/nova-network-site/.claude/worktrees/nova-network-manifesto/index.html";

(async () => {
  const browser = await chromium.launch({ channel: "chrome", headless: true });
  const page = await browser.newPage({ viewport: { width: 1280, height: 900 } });
  const errors = [];
  page.on("pageerror", e => errors.push(e.message));
  await page.goto("file:///" + FILE, { waitUntil: "load" });

  const initialLang = await page.evaluate(() => document.documentElement.lang);
  const initialOpacityEn = await page.evaluate(() => getComputedStyle(document.querySelector('[data-lang="en"]')).opacity);

  await page.click("#lang-toggle");
  await page.waitForTimeout(60); // mid fade-out
  const midFadeOpacity = await page.evaluate(() => getComputedStyle(document.querySelector('[data-lang="en"]')).opacity);
  await page.waitForTimeout(500); // settle
  const finalLang = await page.evaluate(() => document.documentElement.lang);
  const ptVisible = await page.isVisible('[data-lang="pt"]');
  const finalOpacityPt = await page.evaluate(() => getComputedStyle(document.querySelector('[data-lang="pt"]')).opacity);

  console.log(JSON.stringify({
    initialLang, initialOpacityEn,
    midFadeOpacity, finalLang, ptVisible, finalOpacityPt,
    errors
  }, null, 2));
  await browser.close();
})();
```

- [ ] **Step 4: Run it**

Run: `node nn2_validate_3.js`

Expected: `initialLang: "en"`, `initialOpacityEn: "1"`, `midFadeOpacity` strictly between `"0"` and `"1"` (confirms the fade is genuinely mid-transition partway through, not an instant jump), `finalLang: "pt"`, `ptVisible: true`, `finalOpacityPt: "1"`, `errors: []`.

---

### Task 4: Ambient boat animation and silhouette refinement

**Files:**
- Modify: `index.html` (adds `@keyframes boat-float` + animation rule, replaces the two `<path>` elements inside `#boat-motif`)
- Verify: `<scratchpad>/nn2_validate_4.js`

**Interfaces:**
- Consumes: `#boat-motif`, `#motif-layer` from the existing file — this task does not touch `#motif-layer`'s CSS at all.
- Produces: no new interfaces consumed by later tasks.

- [ ] **Step 1: Add the float animation**

Find:
```css
  #boat-motif{
    position:absolute;
    bottom:-8vh;
    right:-6vw;
    width:38vw;
    max-width:420px;
    opacity:.14;
    z-index:0;
    pointer-events:none;
  }
```
Replace with:
```css
  @keyframes boat-float{
    0%, 100%{ transform:translateY(0) rotate(0deg); }
    50%{ transform:translateY(-10px) rotate(-2deg); }
  }
  #boat-motif{
    position:absolute;
    bottom:-8vh;
    right:-6vw;
    width:38vw;
    max-width:420px;
    opacity:.14;
    z-index:0;
    pointer-events:none;
    animation: boat-float 10s ease-in-out infinite;
    transform-origin:50% 50%;
  }
```

This animates only `#boat-motif`'s own `transform` — `#motif-layer` (the fixed, viewport-clipping wrapper introduced in the previous round's critical-bug fix) is untouched by this task, so its `position:fixed; inset:0; overflow:hidden;` keeps clipping the motif exactly as before; a `transform` on a child never changes the parent's `scrollWidth`/layout.

- [ ] **Step 2: Refine the boat silhouette**

Find:
```html
  <svg id="boat-motif" viewBox="0 0 200 160">
    <path d="M20 100 L100 60 L180 100 L150 130 L50 130 Z" fill="none" stroke="var(--nova-mid)" stroke-width="3"/>
    <path d="M100 60 L100 20 L130 40 Z" fill="var(--nova-sky)" stroke="var(--nova-mid)" stroke-width="2"/>
  </svg>
```
Replace with:
```html
  <svg id="boat-motif" viewBox="0 0 200 160">
    <path d="M15 105 L70 80 L100 68 L130 80 L185 105 L155 132 L45 132 Z" fill="none" stroke="var(--nova-mid)" stroke-width="3" stroke-linejoin="round"/>
    <path d="M100 68 L100 22 L134 44 Z" fill="var(--nova-sky)" stroke="var(--nova-mid)" stroke-width="2"/>
  </svg>
```

This replaces the single sharp symmetric peak (which the previous round's reviewer noted reads as an abstract triangle) with a bow-midship-stern silhouette — the hull's top edge now has two shoulders (at 70,80 and 130,80) either side of a lower central peak (100,68), closer to a paper boat's folded profile, with rounded joints (`stroke-linejoin="round"`) matching the logo mark's rounded-line aesthetic. The sail keeps the same mast position and general shape.

- [ ] **Step 3: Write `<scratchpad>/nn2_validate_4.js`**

```js
const { chromium } = require("playwright");
const path = require("path");
const FILE = "C:/Users/ferna_sdj9vy0/Documents/NOVOS PROJETOS - CLAUDE E DRIVE PESSOAL/nova-network-site/.claude/worktrees/nova-network-manifesto/index.html";

(async () => {
  const browser = await chromium.launch({ channel: "chrome", headless: true });
  const page = await browser.newPage({ viewport: { width: 1280, height: 900 } });
  const errors = [];
  page.on("pageerror", e => errors.push(e.message));
  await page.goto("file:///" + FILE, { waitUntil: "load" });

  const t0 = await page.evaluate(() => document.getElementById("boat-motif").getBoundingClientRect().top);
  await page.waitForTimeout(2500); // quarter to half of the 10s cycle, transform should have moved
  const t1 = await page.evaluate(() => document.getElementById("boat-motif").getBoundingClientRect().top);
  const animationName = await page.evaluate(() => getComputedStyle(document.getElementById("boat-motif")).animationName);

  await page.screenshot({ path: path.join("__SCRATCHPAD__", "nn2_boat_still.png"), clip: { x: 900, y: 550, width: 380, height: 350 } });

  console.log(JSON.stringify({ animationName, positionChanged: t0 !== t1, t0, t1, errors }, null, 2));
  await browser.close();
})();
```

Replace `__SCRATCHPAD__` with the absolute scratchpad path before running.

- [ ] **Step 4: Run it and review the screenshot**

Run: `node nn2_validate_4.js`

Expected: `animationName: "boat-float"`, `positionChanged: true` (the boat has visibly moved between the two samples, confirming the animation is actually running), `errors: []`. Then open `nn2_boat_still.png` and visually confirm the new hull silhouette reads more like a small boat than the previous sharp diamond — if it still doesn't read clearly, that's a legitimate note for the task reviewer, not a validation failure (the animation and non-regression checks are the hard requirements; the exact silhouette is a visual judgment call, same as the original boat motif in the prior round).

---

### Task 5: Reduced-motion guard, no-regression check, and final validation

**Files:**
- Modify: `index.html:118-120` (the existing `prefers-reduced-motion` media query)
- Verify: `<scratchpad>/nn2_validate_5.js`

**Interfaces:**
- Consumes: every class/animation name introduced by Tasks 2-4 (`.reveal`, `.revealed`, `manifesto-reveal`, `[data-lang].fading`, `boat-float`).
- Produces: nothing consumed by later tasks — this is the final task.

- [ ] **Step 1: Extend the reduced-motion guard**

Find:
```css
  @media (prefers-reduced-motion:reduce){
    *{ transition:none !important; }
  }
```
Replace with:
```css
  @media (prefers-reduced-motion:reduce){
    *{
      transition:none !important;
      animation:none !important;
    }
    #manifesto p{ opacity:1 !important; transform:none !important; }
    #boat-motif{ transform:none !important; }
  }
```

The `animation:none !important` on `*` already neutralizes `#manifesto.reveal p`'s keyframe and `#boat-motif`'s float animation (an `!important` universal rule wins over a more specific non-`!important` rule regardless of selector specificity); the two extra lines are an explicit safety net so the final visible state never depends on that reasoning chain holding up under future edits.

- [ ] **Step 2: Write `<scratchpad>/nn2_validate_5.js`** — full regression + reduced-motion + short-viewport scroll check

```js
const { chromium } = require("playwright");
const path = require("path");
const FILE = "C:/Users/ferna_sdj9vy0/Documents/NOVOS PROJETOS - CLAUDE E DRIVE PESSOAL/nova-network-site/.claude/worktrees/nova-network-manifesto/index.html";

(async () => {
  const browser = await chromium.launch({ channel: "chrome", headless: true });
  const results = {};

  // 1. Reduced motion: everything must be static and fully visible immediately
  {
    const page = await browser.newPage({ viewport: { width: 1280, height: 900 }, reducedMotion: "reduce" });
    const errors = [];
    page.on("pageerror", e => errors.push(e.message));
    await page.goto("file:///" + FILE, { waitUntil: "load" });
    const pOpacity = await page.evaluate(() => getComputedStyle(document.querySelector('[data-lang="en"] p:first-of-type')).opacity);
    const pAnimName = await page.evaluate(() => getComputedStyle(document.querySelector('[data-lang="en"] p:first-of-type')).animationName);
    const boatAnimName = await page.evaluate(() => getComputedStyle(document.getElementById("boat-motif")).animationName);
    results.reducedMotion = { pOpacity, pAnimName, boatAnimName, errors };
    await page.close();
  }

  // 2. THE critical regression check from the prior round: short viewport, real wheel scroll must still reach the footer
  {
    const page = await browser.newPage({ viewport: { width: 1366, height: 625 } });
    const errors = [];
    page.on("pageerror", e => errors.push(e.message));
    await page.goto("file:///" + FILE, { waitUntil: "load" });
    await page.waitForTimeout(900); // let the load-reveal settle first
    await page.mouse.move(683, 300);
    for (let i = 0; i < 15; i++) await page.mouse.wheel(0, 200);
    await page.waitForTimeout(200);
    const footerBox = await page.locator("#site-footer").boundingBox();
    const scrollY = await page.evaluate(() => window.scrollY);
    const scrollWidth = await page.evaluate(() => document.documentElement.scrollWidth);
    const clientWidth = await page.evaluate(() => document.documentElement.clientWidth);
    results.shortViewportScroll = { scrollY, footerReachable: footerBox && footerBox.y < 625 && footerBox.y >= 0, noHorizontalOverflow: scrollWidth <= clientWidth, errors };
    await page.close();
  }

  // 3. Full normal-motion pass with screenshots for visual review
  {
    const page = await browser.newPage({ viewport: { width: 1280, height: 900 } });
    const errors = [];
    page.on("pageerror", e => errors.push(e.message));
    page.on("console", m => { if (m.type() === "error") errors.push(m.text()); });
    await page.goto("file:///" + FILE, { waitUntil: "load" });
    await page.waitForTimeout(900);
    await page.screenshot({ path: path.join("__SCRATCHPAD__", "nn2_final_light.png") });
    await page.emulateMedia({ colorScheme: "dark" });
    await page.screenshot({ path: path.join("__SCRATCHPAD__", "nn2_final_dark.png") });
    await page.emulateMedia({ colorScheme: "light" });
    await page.click("#lang-toggle");
    await page.waitForTimeout(400);
    await page.screenshot({ path: path.join("__SCRATCHPAD__", "nn2_final_pt.png") });
    results.normalPass = { errors };
    await page.close();
  }

  console.log(JSON.stringify(results, null, 2));
  await browser.close();
})();
```

Replace `__SCRATCHPAD__` with the absolute scratchpad path before running.

- [ ] **Step 3: Run it**

Run: `node nn2_validate_5.js`

Expected: `reducedMotion.pOpacity: "1"`, `reducedMotion.pAnimName: "none"`, `reducedMotion.boatAnimName: "none"`, `reducedMotion.errors: []`; `shortViewportScroll.footerReachable: true`, `shortViewportScroll.noHorizontalOverflow: true`, `shortViewportScroll.errors: []` (this is the non-negotiable regression check against the prior round's critical bug); `normalPass.errors: []`. Then open `nn2_final_light.png`, `nn2_final_dark.png`, and `nn2_final_pt.png` and visually confirm: the divider and larger opening line read well in both themes, and the Portuguese screenshot shows the crossfade's settled end state (fully opaque PT text, toggle reading "EN").

## Self-Review

**Spec coverage:** Load-reveal (spec §1) → Task 2. Toggle crossfade (spec §1) → Task 3. Boat ambient bob (spec §1) → Task 4 Step 1. `prefers-reduced-motion` actually disabling everything (spec §1) → Task 5. Typography contrast (spec §2) → Task 1 Steps 3-4. Spacing tokens (spec §2) → Task 1 Steps 1-2. Divider (spec §2) → Task 1 Steps 3-4. Boat silhouette (spec §2) → Task 4 Step 2. "Fora de escopo" (no icons, no new deps, no new content, no architecture change) → no task touches any of these. `#motif-layer` untouched / no-JS fallback intact → explicitly called out in Tasks 4 and 2 respectively, and re-verified end-to-end in Task 5's regression check.

**Placeholder scan:** No TBD/TODO/"add appropriate" phrasing; every step has literal code. `__SCRATCHPAD__` is a path substitution point resolved by whoever runs the script, not an unresolved design decision.

**Type/name consistency:** `setLang(lang, animate)` signature introduced in Task 3 Step 2 is used identically at both its call sites in that same step (the click handler passes `true`, the initial-load line passes `false`) — no other task calls `setLang`. `.reveal`/`.revealed` classes are added and read only within Task 2's own CSS and script addition. `#boat-motif`'s `animation: boat-float …` (Task 4) and the reduced-motion override `#boat-motif{ transform:none !important; }` (Task 5) target the same element by the same id. `[data-lang].fading` (Task 3's CSS) matches the `classList.add("fading")`/`remove("fading")` calls in Task 3's script — no other task uses the string `"fading"`.
