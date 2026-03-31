# Design System Reference

This file contains the CSS foundation and reusable component patterns for Obsidian interactive explainer pages. Read this before writing any HTML.

## CSS Variables

Always define these at `:root`. The dark palette below works well with most Obsidian themes, but you can adjust hues to match the topic's personality (e.g., warmer tones for design topics, cooler for systems/networking).

```css
:root {
  /* Backgrounds */
  --bg: #0a0a0f;
  --surface: #12121a;
  --surface2: #1a1a28;
  --border: #2a2a3e;

  /* Text */
  --text: #e8e6f0;
  --text-dim: #8884a2;

  /* Accents — pick 3-4 per page */
  --accent: #c084fc;      /* purple — primary */
  --accent2: #818cf8;     /* indigo — secondary */
  --accent3: #34d399;     /* emerald — success/positive */
  --accent4: #fb923c;     /* orange — warning/highlight */

  /* Effects */
  --glow: rgba(192, 132, 252, 0.15);
}
```

## Typography

Load fonts via `@import` inside `<style>`, not via `<link>` tags (HTML Reader may strip `<head>` content).

```css
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600;700&family=Noto+Sans+KR:wght@300;400;500;700;900&display=swap');

body {
  font-family: 'Noto Sans KR', sans-serif;
  line-height: 1.7;
}

/* Use JetBrains Mono for: code, paths, commands, labels, badges */
code, .mono, .code-body, .path, .badge {
  font-family: 'JetBrains Mono', monospace;
}
```

**Font size scale** — use `clamp()` for responsive sizing:
- Hero title: `clamp(2.5rem, 6vw, 4.5rem)` weight 900
- Section title: `clamp(1.6rem, 4vw, 2.4rem)` weight 700
- Section label: `0.75rem` uppercase, letter-spacing 0.15em, monospace
- Body text: `0.95-1.05rem` weight 300-400
- Small/caption: `0.82-0.88rem`
- Code: `0.8-0.82rem` monospace

## Page Structure

```
hero
section (01 — concept overview)
divider
section (02 — main interactive content)
divider
section (03 — details/taxonomy)
divider
section (04 — examples)
divider
section (05 — tips/best practices)
footer
```

### Hero

```css
.hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 2rem;
  position: relative;
}

/* Subtle background glow */
.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse 600px 400px at 30% 40%, rgba(129,140,248,0.08), transparent),
    radial-gradient(ellipse 500px 500px at 70% 60%, rgba(192,132,252,0.06), transparent);
  pointer-events: none;
}
```

Hero elements: badge (topic category) → h1 (with gradient text) → subtitle paragraph → scroll hint.

### Section

```css
section {
  max-width: 900px;
  margin: 0 auto;
  padding: 5rem 2rem;
}
```

Each section starts with: `.section-label` (numbered, monospace, accent color) → `.section-title` → `.section-desc` (dim text).

### Divider

```css
.divider {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, var(--accent), var(--accent2));
  border-radius: 3px;
  margin: 0 auto;
}
```

## Component Patterns

### 1. Concept Cards (grid)

For "What is it?" sections. 2-3 cards in a responsive grid.

```css
.concept-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
}

.concept-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 2rem;
  transition: all 0.3s ease;
}

.concept-card:hover {
  border-color: var(--accent);
  box-shadow: 0 0 30px var(--glow);
  transform: translateY(-2px);
}
```

Each card: emoji icon in colored box → h3 title → p description.

### 2. CSS-Only Accordion (step flow)

For sequential processes. Uses `checkbox` inputs.

```html
<input type="checkbox" id="step1" class="toggle" checked>
<label for="step1" class="step-label">
  <div class="step-node">01</div>
  <div class="step-body">
    <h4>Step Title</h4>
    <p>Brief description</p>
    <div class="step-detail">
      <div class="step-detail-inner">
        Expanded content here. Can include <code>code</code> and <strong>bold</strong>.
      </div>
    </div>
  </div>
</label>
```

```css
.toggle { position: absolute; opacity: 0; pointer-events: none; }

.step-label {
  display: flex;
  gap: 1.5rem;
  padding: 1rem 0;
  cursor: pointer;
  opacity: 0.4;
  transition: opacity 0.4s;
}

.step-label:hover { opacity: 0.75; }

.step-detail {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.5s cubic-bezier(0.22, 1, 0.36, 1);
}

.toggle:checked + .step-label { opacity: 1; }
.toggle:checked + .step-label .step-node {
  border-color: var(--accent);
  background: linear-gradient(135deg, rgba(192,132,252,0.15), rgba(129,140,248,0.1));
  box-shadow: 0 0 20px var(--glow);
}
.toggle:checked + .step-label .step-detail { max-height: 300px; margin-top: 0.75rem; }
```

Connect steps visually with `.flow-connector` (2px wide bar between steps).

### 3. CSS-Only Tabs

For comparing alternatives or showing categorized content. Uses `radio` inputs.

```html
<div class="tabs-container">
  <input type="radio" name="tabgroup1" id="tab-a" class="tab-radio" checked>
  <input type="radio" name="tabgroup1" id="tab-b" class="tab-radio">

  <div class="tab-bar">
    <label for="tab-a" class="tab-label tab-a">Tab A</label>
    <label for="tab-b" class="tab-label tab-b">Tab B</label>
  </div>

  <div class="tab-panel" id="panel-a">Content A</div>
  <div class="tab-panel" id="panel-b">Content B</div>
</div>
```

**Critical**: All `<input>` radios must be direct children of the container, placed **before** both the tab bar and panels, so the `~` selector can reach the panels.

```css
.tab-radio { position: absolute; opacity: 0; pointer-events: none; }
.tab-panel { display: none; padding: 1.5rem; }

#tab-a:checked ~ .tab-bar .tab-a,
#tab-b:checked ~ .tab-bar .tab-b {
  color: var(--accent);
  border-bottom-color: var(--accent);
}

#tab-a:checked ~ #panel-a,
#tab-b:checked ~ #panel-b {
  display: block;
}
```

### 4. Expandable Hierarchy

For layered concepts (priority levels, inheritance chains, etc.).

```css
.h-toggle { position: absolute; opacity: 0; pointer-events: none; }

.h-label {
  display: flex;
  align-items: center;
  gap: 1.2rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 1.2rem 1.5rem;
  cursor: pointer;
  transition: all 0.3s;
  flex-wrap: wrap;  /* so the expand content wraps below */
}

.h-expand {
  width: 100%;
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s ease;
}

.h-toggle:checked + .h-label {
  background: var(--surface2);
  border-color: var(--accent);
}

.h-toggle:checked + .h-label .h-expand {
  max-height: 200px;
  padding-top: 1rem;
}
```

Use colored left borders (via `::before` pseudo-element) to distinguish levels.

### 5. Code Block

For showing config, commands, or file structures.

```css
.code-block {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 14px;
  overflow: hidden;
}

.code-header {
  background: var(--surface2);
  padding: 0.7rem 1.2rem;
  display: flex;
  align-items: center;
  gap: 0.6rem;
  border-bottom: 1px solid var(--border);
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.8rem;
  color: var(--text-dim);
}

/* macOS-style dots */
.dots { display: flex; gap: 6px; }
.dots span { width: 10px; height: 10px; border-radius: 50%; display: inline-block; }
.dots span:nth-child(1) { background: #ff5f56; }
.dots span:nth-child(2) { background: #ffbd2e; }
.dots span:nth-child(3) { background: #27c93f; }

.code-body {
  padding: 1.5rem;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.82rem;
  line-height: 1.8;
  white-space: pre-wrap;
  overflow-x: auto;
}
```

Use `<span>` with color classes for syntax highlighting: `.s-heading` (accent), `.s-key` (accent2), `.s-value` (accent3), `.s-cmd` (accent4), `.s-dim` (muted comment), `.s-warn` (red).

### 6. Tip Cards (grid)

For best practices or quick tips at the end.

```css
.tips-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1rem;
}

.tip-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 1.5rem;
  transition: all 0.3s;
}

.tip-card:hover {
  border-color: var(--accent3);
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(52,211,153,0.08);
}
```

Each card: emoji → h4 title → p description.

## Animations (CSS-only, safe for Obsidian)

```css
/* Hero entrance */
@keyframes fadeDown {
  from { opacity: 0; transform: translateY(-16px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Scroll hint bounce */
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(6px); }
}

/* Status dot pulse */
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}
```

Apply with `animation: fadeDown 0.8s ease 0.1s both;` and stagger delays for sequential elements.

## Naming Conventions

- IDs for inputs: descriptive, like `flow-step-1`, `tab-overview`, `h-global`
- Tab radio groups: use unique `name` per tab set, like `name="detail-tabs"`
- Classes: kebab-case, semantic (`.concept-card`, `.flow-node`, `.tip-card`)
- CSS color spans: `.s-heading`, `.s-key`, `.s-value`, `.s-cmd`, `.s-dim`, `.s-warn`
