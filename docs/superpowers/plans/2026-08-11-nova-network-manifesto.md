# NOVA Network Manifesto Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single self-contained, bilingual (PT/EN) HTML manifesto page for NOVA Network.

**Architecture:** One static HTML file (`index.html`) with inline `<style>` and `<script>` — no build step, no external requests, no framework. Both language versions of the manifesto text live in the DOM at all times; a toggle button switches which is visible and persists the choice in `localStorage`. Visual identity (color tokens, logo mark, paper-boat motif) is original artwork (inline SVG + CSS), not a traced copy of the low-resolution screenshot the user shared — that screenshot is a compressed preview card, not a usable brand asset.

**Tech Stack:** Plain HTML5, CSS custom properties (light/dark theme tokens), vanilla JavaScript. Verification via Playwright (Chromium) run through Node — same tool already used and proven working in this session's other projects.

## Global Constraints

- Single file, no external dependencies, no build step, no framework (spec: "Abordagem técnica").
- Bilingual PT/EN with a toggle, no page reload, no duplicated pages (spec: "Abordagem técnica").
- Content is manifesto-only for this version: no alumni map, no program list, no contact form, no login (spec: "Fora de escopo").
- No content, data, or material from the user's Google Drive `missao-diplomatica/` folder (spec: "Contexto").
- No hosting/domain decision in this plan — the deliverable is the HTML file itself (spec: "Abordagem técnica").
- Footer contains only "NOVA Network" and the year — no email/contact (spec: "Conteúdo e estrutura").

## File Structure

- Create: `nova-network-site/index.html` — the entire deliverable (structure, styles, content, behavior).
- Verification scripts (not part of the deliverable) go in the session scratchpad, not in the project folder: `<scratchpad>/nn_validate_1.js`, `nn_validate_2.js`, etc., one per task.

---

### Task 1: HTML shell, color tokens, and type stacks

**Files:**
- Create: `nova-network-site/index.html`
- Verify: `<scratchpad>/nn_validate_1.js`

**Interfaces:**
- Produces: CSS custom properties `--paper`, `--ink`, `--nova-deep`, `--nova-mid`, `--nova-sky`, `--rule`, `--font-display`, `--font-body`, defined on `:root` (light) and redefined under `@media (prefers-color-scheme: dark)` guarded as `:root:not([data-theme="light"])` and under `:root[data-theme="dark"]`. Produces empty containers `<header id="site-header">`, `<main id="manifesto">`, `<footer id="site-footer">` for later tasks to fill.

- [ ] **Step 1: Write `nova-network-site/index.html`**

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NOVA Network</title>
<style>
  :root{
    --paper:#f6f1e6;
    --ink:#1b2635;
    --nova-deep:#16325c;
    --nova-mid:#2f6fb0;
    --nova-sky:#8fc1e8;
    --rule:rgba(27,38,53,.14);
    --font-display:"Iowan Old Style","Palatino Linotype",Palatino,Georgia,"Times New Roman",serif;
    --font-body:-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial,sans-serif;
  }
  @media (prefers-color-scheme:dark){
    :root:not([data-theme="light"]){
      --paper:#0f1b2b;
      --ink:#eef2f6;
      --nova-deep:#9fd0f5;
      --nova-mid:#6fb3e6;
      --nova-sky:#3a5f82;
      --rule:rgba(238,242,246,.14);
    }
  }
  :root[data-theme="dark"]{
    --paper:#0f1b2b;
    --ink:#eef2f6;
    --nova-deep:#9fd0f5;
    --nova-mid:#6fb3e6;
    --nova-sky:#3a5f82;
    --rule:rgba(238,242,246,.14);
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:var(--paper);
    color:var(--ink);
    font-family:var(--font-body);
    min-height:100vh;
  }
  #site-header, #manifesto, #site-footer{
    max-width:100%;
    overflow-x:auto;
  }
</style>
</head>
<body>
  <header id="site-header"></header>
  <main id="manifesto"></main>
  <footer id="site-footer"></footer>
</body>
</html>
```

- [ ] **Step 2: Write `<scratchpad>/nn_validate_1.js`**

```js
const { chromium } = require("playwright");
const path = require("path");
const FILE = path.join("__PROJECT_DIR__", "nova-network-site", "index.html");

(async () => {
  const browser = await chromium.launch({ channel: "chrome", headless: true });
  const results = [];

  for (const scheme of ["light", "dark"]) {
    const page = await browser.newPage();
    await page.emulateMedia({ colorScheme: scheme });
    const errors = [];
    page.on("pageerror", e => errors.push(e.message));
    await page.goto("file:///" + FILE, { waitUntil: "load" });
    const title = await page.title();
    const paper = await page.evaluate(() => getComputedStyle(document.documentElement).getPropertyValue("--paper").trim());
    const ink = await page.evaluate(() => getComputedStyle(document.documentElement).getPropertyValue("--ink").trim());
    results.push({ scheme, title, paper, ink, errors });
    await page.close();
  }
  console.log(JSON.stringify(results, null, 2));
  await browser.close();
})();
```

Replace `__PROJECT_DIR__` with the absolute path to `NOVOS PROJETOS - CLAUDE E DRIVE PESSOAL` before running.

- [ ] **Step 3: Run it**

Run: `node nn_validate_1.js`

Expected: two entries, `title` is `"NOVA Network"` in both, `errors` is `[]` in both, and the `light` entry's `paper`/`ink` differ from the `dark` entry's `paper`/`ink` (confirms the dark-mode override actually applies, not just falls back to light values).

---

### Task 2: Bilingual manifesto content and language toggle

**Files:**
- Modify: `nova-network-site/index.html` (fills `#manifesto`, adds toggle to `#site-header`, adds toggle script)
- Verify: `<scratchpad>/nn_validate_2.js`

**Interfaces:**
- Consumes: `#manifesto`, `#site-header` containers from Task 1.
- Produces: `<button id="lang-toggle">`, content blocks `[data-lang="en"]` / `[data-lang="pt"]` inside `#manifesto`, function `setLang(lang)` (sets `documentElement.lang`, toggles `hidden` on the two blocks, writes `localStorage.novaLang`), applied on load from `localStorage.novaLang` (default `"en"` when unset).

- [ ] **Step 1: Add the toggle button to `#site-header`**

In `index.html`, replace:

```html
  <header id="site-header"></header>
```

with:

```html
  <header id="site-header">
    <button id="lang-toggle" type="button" aria-label="Switch language"></button>
  </header>
```

- [ ] **Step 2: Add the bilingual content blocks to `#manifesto`**

Replace:

```html
  <main id="manifesto"></main>
```

with:

```html
  <main id="manifesto">
    <div data-lang="en">
      <p>Building an independent, transnational network where ideas and connections outlast institutions and government administrations.</p>
      <p>At NOVA, my work is about creating space beyond programs, borders, and political cycles, bringing people together through shared values, curiosity, and purpose to turn exchange experiences into lasting collaboration, leadership, and real-world impact.</p>
      <p>NOVA is not just about launching another network.</p>
      <p>It's about creating safe, open spaces for ideas to grow and communities to form — spaces designed to endure independently of administrations, institutions, or political spectrums.</p>
    </div>
    <div data-lang="pt" hidden>
      <p>Construindo uma rede independente e transnacional, onde ideias e conexões duram mais que instituições e governos.</p>
      <p>Na NOVA, meu trabalho é criar um espaço além de programas, fronteiras e ciclos políticos — reunindo pessoas através de valores, curiosidade e propósito compartilhados, para transformar experiências de intercâmbio em colaboração duradoura, liderança e impacto real.</p>
      <p>A NOVA não é só mais uma rede sendo lançada.</p>
      <p>É sobre criar espaços seguros e abertos para que ideias cresçam e comunidades se formem — espaços projetados para durar, independentemente de governos, instituições ou espectros políticos.</p>
    </div>
  </main>
```

- [ ] **Step 3: Add the toggle script before `</body>`**

Replace:

```html
</body>
```

with:

```html
<script>
  const LABEL = { en: "PT", pt: "EN" };
  function setLang(lang){
    document.documentElement.lang = lang;
    document.querySelector('[data-lang="en"]').hidden = lang !== "en";
    document.querySelector('[data-lang="pt"]').hidden = lang !== "pt";
    document.getElementById("lang-toggle").textContent = LABEL[lang];
    localStorage.setItem("novaLang", lang);
  }
  document.getElementById("lang-toggle").addEventListener("click", () => {
    setLang(document.documentElement.lang === "en" ? "pt" : "en");
  });
  setLang(localStorage.getItem("novaLang") || "en");
</script>
</body>
```

- [ ] **Step 4: Write `<scratchpad>/nn_validate_2.js`**

```js
const { chromium } = require("playwright");
const path = require("path");
const FILE = path.join("__PROJECT_DIR__", "nova-network-site", "index.html");

(async () => {
  const browser = await chromium.launch({ channel: "chrome", headless: true });
  const page = await browser.newPage();
  await page.goto("file:///" + FILE, { waitUntil: "load" });

  const initialLang = await page.evaluate(() => document.documentElement.lang);
  const enVisible = await page.isVisible('[data-lang="en"]');
  const ptHidden = await page.isHidden('[data-lang="pt"]');

  await page.click("#lang-toggle");
  const afterClickLang = await page.evaluate(() => document.documentElement.lang);
  const ptVisibleNow = await page.isVisible('[data-lang="pt"]');
  const enHiddenNow = await page.isHidden('[data-lang="en"]');

  await page.reload();
  const langAfterReload = await page.evaluate(() => document.documentElement.lang);

  console.log(JSON.stringify({
    initialLang, enVisible, ptHidden,
    afterClickLang, ptVisibleNow, enHiddenNow,
    langAfterReload
  }, null, 2));
  await browser.close();
})();
```

Replace `__PROJECT_DIR__` as in Task 1.

- [ ] **Step 5: Run it**

Run: `node nn_validate_2.js`

Expected: `initialLang: "en"`, `enVisible: true`, `ptHidden: true`, `afterClickLang: "pt"`, `ptVisibleNow: true`, `enHiddenNow: true`, `langAfterReload: "pt"` (confirms the choice persisted across reload via `localStorage`).

---

### Task 3: Logo mark, paper-boat motif, and page layout

**Files:**
- Modify: `nova-network-site/index.html` (styles `#site-header`/`#manifesto` layout, adds inline SVG logo mark and background motif)
- Verify: `<scratchpad>/nn_validate_3.js`

**Interfaces:**
- Consumes: `#site-header`, `#manifesto`, `#lang-toggle`, and the color tokens from Task 1.
- Produces: no new IDs consumed by later tasks; this task is purely visual layout on top of existing structure.

- [ ] **Step 1: Add layout and typography CSS**

In `index.html`, inside the existing `<style>` block, append (before `</style>`):

```css
  body{
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    padding:6vh 6vw;
    gap:6vh;
    position:relative;
    overflow:hidden;
  }
  #site-header{
    display:flex;
    align-items:center;
    gap:.75rem;
    z-index:1;
  }
  #logo-mark{ width:44px; height:44px; flex:none; }
  #logo-word{
    font-family:var(--font-display);
    font-weight:700;
    font-size:1.5rem;
    letter-spacing:.04em;
    color:var(--nova-deep);
  }
  #lang-toggle{
    margin-left:1rem;
    border:1px solid var(--rule);
    background:transparent;
    color:var(--nova-mid);
    font-family:var(--font-body);
    font-size:.85rem;
    letter-spacing:.06em;
    padding:.35rem .8rem;
    border-radius:999px;
    cursor:pointer;
  }
  #lang-toggle:hover{ background:var(--rule); }
  #lang-toggle:focus-visible{ outline:2px solid var(--nova-mid); outline-offset:2px; }
  #manifesto{
    max-width:640px;
    text-align:center;
    font-family:var(--font-display);
    font-size:clamp(1.15rem,2.4vw,1.6rem);
    line-height:1.55;
    z-index:1;
  }
  #manifesto p{ margin:0 0 1.3em; }
  #manifesto p:first-of-type{
    font-weight:700;
    color:var(--nova-deep);
  }
  #manifesto p:last-of-type{ margin-bottom:0; }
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

- [ ] **Step 2: Add the inline SVG logo mark and wordmark to `#site-header`**

Replace:

```html
  <header id="site-header">
    <button id="lang-toggle" type="button" aria-label="Switch language"></button>
  </header>
```

with:

```html
  <header id="site-header">
    <svg id="logo-mark" viewBox="0 0 48 48" fill="none" aria-hidden="true">
      <path d="M24 6 C13 6 6 14 6 24 C6 30 10 34 15 34 C20 34 22 30 20 26 C18 22 21 19 25 21 C30 23 30 30 25 34 C19 39 9 37 5 30"
            stroke="var(--nova-mid)" stroke-width="3" stroke-linecap="round" fill="none"/>
      <path d="M24 42 C35 42 42 34 42 24 C42 18 38 14 33 14 C28 14 26 18 28 22 C30 26 27 29 23 27 C18 25 18 18 23 14 C29 9 39 11 43 18"
            stroke="var(--nova-sky)" stroke-width="3" stroke-linecap="round" fill="none"/>
    </svg>
    <span id="logo-word">NOVA</span>
    <button id="lang-toggle" type="button" aria-label="Switch language"></button>
  </header>
```

- [ ] **Step 3: Add the paper-boat motif before `</body>`**

Replace:

```html
<script>
```

with:

```html
<svg id="boat-motif" viewBox="0 0 200 160" aria-hidden="true">
  <path d="M20 100 L100 60 L180 100 L150 130 L50 130 Z" fill="none" stroke="var(--nova-mid)" stroke-width="3"/>
  <path d="M100 60 L100 20 L130 40 Z" fill="var(--nova-sky)" stroke="var(--nova-mid)" stroke-width="2"/>
</svg>
<script>
```

- [ ] **Step 4: Write `<scratchpad>/nn_validate_3.js`**

```js
const { chromium } = require("playwright");
const path = require("path");
const FILE = path.join("__PROJECT_DIR__", "nova-network-site", "index.html");

(async () => {
  const browser = await chromium.launch({ channel: "chrome", headless: true });
  const results = [];
  for (const w of [1440, 390]) {
    const page = await browser.newPage({ viewport: { width: w, height: 900 } });
    const errors = [];
    page.on("pageerror", e => errors.push(e.message));
    await page.goto("file:///" + FILE, { waitUntil: "load" });
    const scrollWidth = await page.evaluate(() => document.documentElement.scrollWidth);
    const clientWidth = await page.evaluate(() => document.documentElement.clientWidth);
    await page.screenshot({ path: path.join("__SCRATCHPAD__", `nn_layout_${w}.png`) });
    results.push({ width: w, scrollWidth, clientWidth, noHorizontalOverflow: scrollWidth <= clientWidth, errors });
    await page.close();
  }
  console.log(JSON.stringify(results, null, 2));
  await browser.close();
})();
```

Replace `__PROJECT_DIR__` and `__SCRATCHPAD__` with the absolute project and scratchpad paths before running.

- [ ] **Step 5: Run it and review the screenshots**

Run: `node nn_validate_3.js`

Expected: `noHorizontalOverflow: true` and `errors: []` for both widths. Then open `nn_layout_1440.png` and `nn_layout_390.png` and visually confirm: logo mark + "NOVA" + toggle in the header, the four manifesto paragraphs centered below, the boat motif visible faintly in a back corner without overlapping the text.

---

### Task 4: Footer, accessibility polish, and full validation pass

**Files:**
- Modify: `nova-network-site/index.html` (fills `#site-footer`, adds reduced-motion guard)
- Verify: `<scratchpad>/nn_validate_4.js`

**Interfaces:**
- Consumes: `#site-footer` from Task 1, `#lang-toggle`/`setLang` from Task 2, color tokens from Task 1.
- Produces: no new interfaces — this is the final task.

- [ ] **Step 1: Add footer content and its style**

Replace:

```html
  <footer id="site-footer"></footer>
```

with:

```html
  <footer id="site-footer">
    <span id="footer-name">NOVA Network</span>
    <span id="footer-year"></span>
  </footer>
```

Append to the `<style>` block (before `</style>`):

```css
  #site-footer{
    display:flex;
    gap:.5rem;
    font-size:.8rem;
    letter-spacing:.05em;
    color:var(--nova-mid);
    z-index:1;
  }
  @media (prefers-reduced-motion:reduce){
    *{ transition:none !important; }
  }
```

- [ ] **Step 2: Fill the year at load time**

In the existing `<script>` block, replace:

```js
  setLang(localStorage.getItem("novaLang") || "en");
```

with:

```js
  setLang(localStorage.getItem("novaLang") || "en");
  document.getElementById("footer-year").textContent = String(new Date().getFullYear());
```

- [ ] **Step 3: Write `<scratchpad>/nn_validate_4.js`**

```js
const { chromium } = require("playwright");
const path = require("path");
const FILE = path.join("__PROJECT_DIR__", "nova-network-site", "index.html");

(async () => {
  const browser = await chromium.launch({ channel: "chrome", headless: true });
  const page = await browser.newPage({ viewport: { width: 1280, height: 900 } });
  const errors = [];
  page.on("pageerror", e => errors.push(e.message));
  page.on("console", m => { if (m.type() === "error") errors.push(m.text()); });

  await page.goto("file:///" + FILE, { waitUntil: "load" });
  const footerName = await page.textContent("#footer-name");
  const footerYear = await page.textContent("#footer-year");

  await page.emulateMedia({ colorScheme: "dark" });
  await page.screenshot({ path: path.join("__SCRATCHPAD__", "nn_final_dark.png") });
  await page.emulateMedia({ colorScheme: "light" });
  await page.screenshot({ path: path.join("__SCRATCHPAD__", "nn_final_light.png") });

  await page.click("#lang-toggle");
  await page.screenshot({ path: path.join("__SCRATCHPAD__", "nn_final_pt.png") });

  console.log(JSON.stringify({ footerName, footerYear, errors }, null, 2));
  await browser.close();
})();
```

Replace `__PROJECT_DIR__` and `__SCRATCHPAD__` as before.

- [ ] **Step 4: Run it**

Run: `node nn_validate_4.js`

Expected: `footerName: "NOVA Network"`, `footerYear` equal to the current year, `errors: []`. Then open `nn_final_dark.png`, `nn_final_light.png`, and `nn_final_pt.png` and confirm: both themes render legibly with correct colors, the footer shows name+year, and the PT screenshot shows the Portuguese manifesto text with the toggle now reading "EN".

## Self-Review

**Spec coverage:** Header+toggle+logo (spec §Conteúdo 1) → Tasks 2-3. Manifesto text PT/EN (spec §Conteúdo 2) → Task 2. Footer, no email (spec §Conteúdo 3) → Task 4. Palette/motif/type from logo (spec §Identidade visual) → Tasks 1 and 3. Single self-contained file, no build, no dependency, toggle without duplicating the page, no backend/CMS (spec §Abordagem técnica) → all tasks. Fora de escopo items (map, program list, contact form, login, hosting) → deliberately absent from every task, confirmed against the Global Constraints section.

**Placeholder scan:** No TBD/TODO/"add appropriate" phrases; every step has literal code. The two path placeholders (`__PROJECT_DIR__`, `__SCRATCHPAD__`) are substitution points for absolute paths that differ per machine, not unresolved decisions — resolved by the executor before running each script.

**Type/name consistency:** `setLang(lang)` defined in Task 2, called identically in Task 4 Step 2. `#lang-toggle` id introduced in Task 2 Step 1, referenced the same way in Tasks 2's script, Task 3's CSS, and Task 4's validation script. `data-lang="en"`/`data-lang="pt"` attribute values used consistently in Task 2's HTML and its own validation script. Color token names (`--paper`, `--ink`, `--nova-deep`, `--nova-mid`, `--nova-sky`, `--rule`) defined once in Task 1 and only ever consumed, never redefined with different names, in Tasks 3-4.
