---
name: relay-style
description: Look and feel of the Relay apps (Relay Workflow, Relay Sketch) for new pages, artifacts and tools. Use when an app should be built or restyled "in the Relay style", "like Relay Workflow/Sketch", or to match the other Relay apps.
---

# Relay style

Calm single-column apps for the phone that widen on desktop. Light on warm paper or dark on warm grey-brown, one terracotta accent, serif headings, soft motion. Short, friendly English copy.

## Colors and type

Light is the default; dark follows the system or the theme toggle.

```css
:root{color-scheme:light dark;
 --bg:#f5f4ed;--card:#faf9f5;--fg:#141413;--mut:#6b6862;--line:#e3e0d5;
 --acc:#c5623f;--paper:#faf9f5;--ok:#5f8f55;--soon:#b9802d;--warn:#c0392b;
 --head:"Source Serif 4",Georgia,serif;--body:"Source Sans 3",system-ui,sans-serif}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;
 --bg:#262624;--card:#30302e;--fg:#ece8de;--mut:#a8a296;--line:#3e3d39;
 --acc:#d97757;--ok:#7fc08f;--soon:#e8a94d;--warn:#f08a80}}
:root[data-theme=dark]{color-scheme:dark;/* same dark values as above */}
:root[data-theme=light]{color-scheme:light}
```
```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Source+Serif+4:opsz,wght@8..60,400;8..60,500&family=Source+Sans+3:wght@400;600&display=swap">
```
- Body text: `17px/1.45 var(--body)`. h1: `400 36px/1.15 var(--head)`. h2: `500 20px var(--head)`. Large main inputs: serif, 19–20px.
- Accent only for the primary action, the active state and focus. Secondary text in `--mut`. Numbers with `font-variant-numeric:tabular-nums`.
- Delete button in dialogs: `#c0392b` with white text. Soft delete button in lists: background `#e5655518`, border `#e5655566`, text `#ee7a6b`.
- Drawing surfaces and previews sit on `--paper` in both themes.
- Dark is warm grey-brown (`#262624`), not near-black; the accent gets a little lighter there (`#d97757`).
- Light: cards barely stand out, only through `--line` and a very soft shadow `0 1px 2px #1414130d, 0 4px 16px #1414130a`. Hard shadows like `#0009` only for the floating bar in dark mode (use a `--shadow` variable).

### Theme toggle

Round 40px button at the right of the h1 (`h1{display:flex}`, `#theme{margin-left:auto}`), icon a half-filled circle, `aria-label="Light or dark"`. It sets `data-theme="light|dark"` on `<html>` and stores it in `localStorage('relay-theme')`; with no choice, the system setting applies.

**Switch animation:** the new theme grows as a circle from the button across the whole page (View Transitions, 650 ms, `cubic-bezier(.4,0,.2,1)`). Without `startViewTransition` or with reduced motion, switch instantly:

```css
::view-transition-old(root),::view-transition-new(root){animation:none;mix-blend-mode:normal}
```
```js
$('theme').onclick=e=>{const r=document.documentElement,t=(r.dataset.theme?r.dataset.theme==='dark':matchMedia('(prefers-color-scheme:dark)').matches)?'light':'dark';
  const apply=()=>{setTheme(t);try{localStorage.setItem('relay-theme',t)}catch(x){}};
  if(!document.startViewTransition||matchMedia('(prefers-reduced-motion:reduce)').matches){apply();return}
  const q=e.currentTarget.getBoundingClientRect(),x=q.left+q.width/2,y=q.top+q.height/2,R=Math.hypot(Math.max(x,innerWidth-x),Math.max(y,innerHeight-y));
  try{document.startViewTransition(apply).ready.then(()=>r.animate({clipPath:[`circle(0px at ${x}px ${y}px)`,`circle(${R}px at ${x}px ${y}px)`]},{duration:650,easing:'cubic-bezier(.4,0,.2,1)',pseudoElement:'::view-transition-new(root)'})).catch(()=>{})}catch(x){apply()}};
```

**Same in both themes:** the logo, app icon, drawing paper (`--paper`) and accents baked into images use fixed colors, never theme variables. Only backgrounds, text, lines and shadows switch.

## Details

- **Lots of air:** generous spacing (sections 28–40px, card padding 14–18px); fewer elements per screen.
- **Serif for content:** headings and large inputs in `--head`. Controls (buttons, labels, tabs) always in `--body`.
- **The input is the centerpiece:** the main input is a large rounded card (18–24px radius) with serif text, placeholder in `--mut` and the primary button inside it.
- **Three corner radii:** 10px (buttons, fields), 14px (lists, menus), 18–24px (cards, dialogs, bars).
- **Calm, not colorful:** no colors beyond the accent and status colors (ok/soon/warn). No gradients, glass or neon.
- **Small labels:** section labels above lists can be `13px var(--body)` in `--mut`, sentence case (not UPPERCASE).
- **No borrowed branding:** do not use Claude's or Anthropic's name, logo or wording as your own. Use your own logo and app name (like Relay); only the colors and mood carry over.

## Layout

- `main{max-width:620px;margin:auto;padding:24–32px 16px}` plus room at the bottom (≈112px) for the floating bar.
- Title on top (h1, one line in `--mut` below it), then the input card, then lists.
- From `min-width:900px`: wider (up to 1280px), a grid with content left and a 320px side column right; the toolbar turns vertical and sits centered on the left.

## Components

- **Card:** `background:var(--card);border:1px solid var(--line);border-radius:18px;padding:12px`. List groups 14px radius, rows separated by `border-top:1px solid var(--line)`.
- **Button:** `min-height:40px;border-radius:10px;border:1px solid var(--line);background:var(--card)`. Primary: accent background, white, 600. Pressed: `aria-pressed="true"` → accent border and text.
- **Bottom bar (tabs/tools):** `position:fixed;left:12px;right:12px;bottom:12px;max-width:596px;margin:auto;border-radius:18px;padding:4px;box-shadow:0 8px 28px var(--shadow)`. Icon (22px) above a label (11–13px). The active state is **one** accent shape (`::before`) that slides with `transform:translateX(i*100%)`, `.28s cubic-bezier(.3,.7,.2,1)`.
- **Popover above the bar:** same card look, slides in from below (`translateY(14px)` → 0, .2s).
- **Dialog:** `<dialog>` with `showModal()`, `width:min(92vw,440px)`, 18px radius, `::backdrop{background:#000a}`, buttons in an even row (cancel left, action right).
- **Toast with undo:** above the bar, 14px radius, visible 3.5 s. Delete right away and offer undo, rather than "Are you sure?" prompts.
- **Custom pickers instead of native ones:** date/time as a calendar with scroll wheels, selects as a card-style menu. The native field stays hidden as the value store.
- **Icons:** inline SVG, `viewBox="0 0 24 24"`, `fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"`, `aria-hidden="true"`. One path per icon, no icon library.
- **App logo:** cream square `#F5F4ED` with a 56/256 (≈22 %) radius and terracotta `#C5623F` strokes with round caps. The same tile in light and dark: never invert it, never color it with `currentColor` or a variable. Inline SVG at the left of the h1 (≈42 px, `flex:none`, `aria-hidden="true"`). On light paper the tile blends into the background, so give it a hairline there (`box-shadow:0 0 0 1px var(--line)` on the SVG, matching `border-radius`). The desktop app gets exactly the same drawing via canvas and `desktop.app.dock.setIcon()`; `thumb.png` (1200×630) shows it large on `#F5F4ED`.

## Motion

- Easing: `cubic-bezier(.3,.7,.2,1)` for entering/switching, `cubic-bezier(.22,.61,.36,1)` for reordering. 200–460 ms, never overshoot.
- Buttons: `button:active{transform:scale(.97)}`. New elements enter with `opacity 0` and a 6–14px offset.
- Reorder lists with FLIP (measure the old position, glide with `animate()`). Changing numbers roll vertically.
- Touch gestures: swipe left reveals edit/delete; a long press (≈600 ms) asks to delete or lifts objects (shadow, `scale(1.08–1.12)`, `navigator.vibrate(30)`).
- Always add `@media(prefers-reduced-motion:reduce){*,*::before,*::after{transition:none!important;animation:none!important}}` and check `matchMedia('(prefers-reduced-motion:reduce)')` in JS.
- Do not redraw unchanged data, or running animations get cut off.
- **Small menus** (e.g. a selection menu above an object): `.18s cubic-bezier(.3,.7,.2,1)` from `translateY(6px)` + `opacity:0`, 50 px buttons with icon above label; accent fill while pressed.
- **Selection:** the selected object glows softly in the accent color (soft shadow around the shape, pulsing `2.6s ease-in-out infinite` between 60 % and 100 % opacity); no pulse with reduced motion.
- **Zoom/pan:** only button zoom animates (`.26s cubic-bezier(.3,.7,.2,1)`); pinch and mouse wheel follow directly with no delay.
- **Status lines** enter with `opacity:0, translateY(6px)` → 0 over 240 ms.
- **Fixed colors in animations** only where needed (a loupe with a white ring, a dark label); otherwise always `var(--card)`, `var(--line)`, `var(--shadow)`, so light and dark feel the same.

## Polish

- `*{-webkit-tap-highlight-color:transparent}`, buttons and bars `user-select:none`, `:focus-visible{outline:2px solid var(--acc);outline-offset:2px}`, `[hidden]{display:none!important}`.
- Every icon button has an `aria-label`; tabs use `role="tab"` and `aria-selected`; the status line has `role="status"`.
- Copy: short, friendly ("No notes yet.", "Saved.", "Saving failed. Please try again."). Empty states and errors always as their own line in `--mut`, never `alert()`.
- Data through `claude.use('db')` with `onSnapshot`; show save errors, never swallow them.
