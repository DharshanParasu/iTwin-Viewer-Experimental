#AtkinsRéalis Brand & UI/UX Skill
### For use in Antigravity — Design Insights Hub

> **Trigger phrases:** "apply the branding", "update the theme", "make it AtkinsRéalis", "rebrand this page", "update the UI", "apply brand guidelines", "fix the colours", "use company branding", "redesign this component"

---

## 1. WHAT THIS SKILL DOES

When invoked, this skill instructs Claude to:

1. Audit the target file for non-compliant colours, fonts, and component styles
2. Replace every value with AtkinsRéalis-approved brand tokens
3. Apply correct dark **and** light mode variants
4. Preserve all functionality — only visual/theme changes are made
5. Validate the result against the quality checklist at the bottom of this file

The primary application is the **Design Insights Hub** — a React 19 + Vite + Tailwind CSS + Chart.js BIM analytics dashboard connected to Autodesk Platform Services (APS).

---

## 2. BRAND IDENTITY

**Company:** AtkinsRéalis
**Source:** [brand.atkinsrealis.com](https://brand.atkinsrealis.com) (Color ID 110037, Typography ID 110038)
**Note:** Always spell with accent: **AtkinsRéalis** — never "AtkinsRealis"

### The Spectrum of Brilliance
The brand's core visual motif is a 4-colour gradient called the **Spectrum of Brilliance**:

```
Blue #3F32F1 → Purple #BE02F8 → Green #05E560 → Yellow #B9FF00
```

This gradient must appear as a **4px horizontal strip at the very top of every screen/page**. It is non-negotiable and represents the brand's engineering-meets-creativity DNA.

---

## 3. COLOUR PALETTE

### 3.1 Primary Brand Colours

| Name | HEX | RGB | PANTONE | Usage |
|------|-----|-----|---------|-------|
| Dark Grey | `#192d38` | 25, 45, 56 | PANTONE 2188 C | Primary dark background, sidebar |
| Light Grey | `#BEDAE5` | 190, 218, 229 | PANTONE 537 C | Light surfaces, muted text, borders |
| Blue | `#3F32F1` | 63, 50, 241 | PANTONE 2728 C | Primary CTA, active nav, links, buttons |
| Green | `#05E560` | 5, 229, 96 | PANTONE 2270 C | Success states, active status, positive data |
| Yellow | `#B9FF00` | 185, 255, 0 | PANTONE 388 C | Energy accent, warning-adjacent highlight |
| Purple | `#BE02F8` | 190, 2, 248 | PANTONE Purple C | Spectrum/decorative, archived status |
| White | `#ffffff` | 255, 255, 255 | — | Light mode backgrounds, text on dark |
| Black | `#000000` | 0, 0, 0 | — | Use sparingly — prefer Dark Grey |

### 3.2 Dark Mode Surfaces (derived from Dark Grey `#192d38`)

| Token | HEX | Use |
|-------|-----|-----|
| `--ar-bg` | `#192d38` | Page background |
| `--ar-surface-1` | `#1f3644` | Sidebar, topbar |
| `--ar-surface-2` | `#243f50` | Cards, modals, panels |
| `--ar-surface-3` | `#2a4a5e` | Input fields, hover states |
| `--ar-surface-4` | `#305468` | Active/pressed states |
| `--ar-border` | `#2a4a5e` | Dividers, card borders |

### 3.3 Light Mode Surfaces

| Token | HEX | Use |
|-------|-----|-----|
| `--ar-bg` | `#ffffff` | Page background |
| `--ar-surface-1` | `#f4f8fa` | Sidebar, topbar |
| `--ar-surface-2` | `#BEDAE5` | Secondary panels |
| `--ar-surface-3` | `#daedf4` | Input fields, hover states |
| `--ar-surface-4` | `#c8e3ed` | Active/pressed states |
| `--ar-border` | `#daedf4` | Dividers, card borders |

### 3.4 Semantic Colour Mapping

| Semantic Role | Dark Mode | Light Mode | Token |
|---------------|-----------|------------|-------|
| Primary CTA / Active | `#3F32F1` | `#3F32F1` | `--ar-primary` |
| Success / Active status | `#05E560` | `#059669` | `--ar-success` |
| Warning / Review status | `#B9FF00` | `#ca8a04` | `--ar-warning` |
| Accent / Archived | `#BE02F8` | `#9333ea` | `--ar-accent` |
| Text — Primary | `#ffffff` | `#192d38` | `--ar-text-primary` |
| Text — Secondary | `#BEDAE5` | `#3d5f70` | `--ar-text-secondary` |
| Text — Muted | `#BEDAE5` at 45% | `#3d5f70` at 55% | `--ar-text-muted` |
| Text — Disabled | `#BEDAE5` at 30% | `#3d5f70` at 35% | `--ar-text-disabled` |

### 3.5 ❌ Colours That Must Be Removed

The following colours **must never appear** in any AtkinsRéalis-branded product. Replace immediately:

| Remove | Replace With | Reason |
|--------|-------------|--------|
| `#84cc16` | `#3F32F1` (CTAs) or `#05E560` (success) | Old neon lime — not brand |
| `#a3e635` | Same as above | Lime green variant |
| `#000000` as bg | `#192d38` | Pure black — not brand |
| `#111827` as bg | `#192d38` | Tailwind gray-900 — not brand |
| `#1f2937` as surface | `#1f3644` | Tailwind gray-800 — not brand |
| Any Tailwind `lime-*` | Brand tokens | Lime is not in palette |

---

## 4. TYPOGRAPHY

### 4.1 Font Families

AtkinsRéalis uses two proprietary typefaces. Since these are not publicly available, use the approved Google Fonts substitutes:

| Brand Font | Role | Web Substitute | Google Fonts Import |
|------------|------|----------------|---------------------|
| **Gamechanger** | Headlines, display text, hero sections | **Barlow** | `family=Barlow:wght@400;500;600;700;800` |
| **Bienvenue** | Body text, UI labels, data | **Inter** | `family=Inter:wght@300;400;500;600;700` |
| **Arial** | System fallback | Arial | Built-in |

### 4.2 Google Fonts Import (add to every HTML/CSS file)

```html



```

### 4.3 CSS Font Stacks

```css
--ar-font-headline: 'Barlow', 'Arial', sans-serif;
--ar-font-body:     'Inter',  'Arial', sans-serif;
```

### 4.4 Type Scale

| Level | Font | Size | Weight | Letter Spacing | Usage |
|-------|------|------|--------|----------------|-------|
| Display | Barlow | 72px | 800 ExtraBold | -1px | Hero sections only |
| H1 | Barlow | 48px | 800 ExtraBold | -0.5px | Page titles |
| H2 | Barlow | 36px | 700 Bold | -0.5px | Section headers |
| H3 | Barlow | 24px | 700 Bold | -0.25px | Card headers |
| H4 | Barlow | 20px | 600 SemiBold | 0px | Sub-section titles |
| Body Large | Inter | 16px | 400 Regular | 0px | Main content |
| Body | Inter | 14px | 400 Regular | 0px | Standard UI text |
| Body Small | Inter | 13px | 400 Regular | 0px | Secondary info |
| Label | Inter | 11px | 600 SemiBold | +1.5px UPPERCASE | Form labels, badges |
| Caption | Inter | 10px | 500 Medium | +1px | Timestamps, metadata |

### 4.5 Tailwind Config (tailwind.config.js)

```javascript
theme: {
  extend: {
    fontFamily: {
      headline: ['Barlow', 'Arial', 'sans-serif'],
      body:     ['Inter',  'Arial', 'sans-serif'],
    },
    fontSize: {
      'display': ['72px', { lineHeight: '1.05', letterSpacing: '-0.02em', fontWeight: '800' }],
      'h1':      ['48px', { lineHeight: '1.1',  letterSpacing: '-0.01em', fontWeight: '800' }],
      'h2':      ['36px', { lineHeight: '1.15', letterSpacing: '-0.01em', fontWeight: '700' }],
      'h3':      ['24px', { lineHeight: '1.25', letterSpacing: '-0.005em',fontWeight: '700' }],
      'h4':      ['20px', { lineHeight: '1.3',  letterSpacing: '0',       fontWeight: '600' }],
    },
  }
}
```

---

## 5. FULL CSS TOKEN SYSTEM

Paste this into `src/index.css` or `src/styles/tokens.css`, replacing the existing `:root` block:

```css
/* ── AtkinsRéalis Design Tokens ─────────────────────────────────────── */
@import url('https://fonts.googleapis.com/css2?family=Barlow:wght@400;500;600;700;800&family=Inter:wght@300;400;500;600;700&display=swap');

:root {
  /* Fonts */
  --ar-font-headline: 'Barlow', 'Arial', sans-serif;
  --ar-font-body:     'Inter',  'Arial', sans-serif;

  /* Brand palette (invariant) */
  --ar-blue:    #3F32F1;
  --ar-green:   #05E560;
  --ar-yellow:  #B9FF00;
  --ar-purple:  #BE02F8;
  --ar-dgrey:   #192d38;
  --ar-lgrey:   #BEDAE5;
  --ar-white:   #ffffff;
  --ar-black:   #000000;

  /* Spectrum of Brilliance gradient */
  --ar-spectrum: linear-gradient(90deg, #3F32F1 0%, #BE02F8 33%, #05E560 67%, #B9FF00 100%);
}

/* ── DARK MODE (default) ─────────────────────────────────────────────── */
:root,
[data-theme="dark"] {
  --ar-bg:           #192d38;
  --ar-surface-1:    #1f3644;
  --ar-surface-2:    #243f50;
  --ar-surface-3:    #2a4a5e;
  --ar-surface-4:    #305468;
  --ar-border:       rgba(42, 74, 94, 0.6);
  --ar-border-hover: rgba(63, 50, 241, 0.4);

  --ar-text-primary:   #ffffff;
  --ar-text-secondary: #BEDAE5;
  --ar-text-muted:     rgba(190, 218, 229, 0.45);
  --ar-text-disabled:  rgba(190, 218, 229, 0.30);

  --ar-primary:  #3F32F1;
  --ar-success:  #05E560;
  --ar-warning:  #B9FF00;
  --ar-accent:   #BE02F8;
  --ar-danger:   #f87171;

  --ar-primary-bg:  rgba(63, 50, 241, 0.12);
  --ar-success-bg:  rgba(5, 229, 96, 0.10);
  --ar-warning-bg:  rgba(185, 255, 0, 0.10);
  --ar-accent-bg:   rgba(190, 2, 248, 0.10);
  --ar-danger-bg:   rgba(248, 113, 113, 0.10);

  --ar-shadow-sm: 0 2px 8px rgba(0,0,0,0.4);
  --ar-shadow-md: 0 8px 24px rgba(0,0,0,0.5);
  --ar-shadow-lg: 0 16px 48px rgba(0,0,0,0.6);
}

/* ── LIGHT MODE ──────────────────────────────────────────────────────── */
[data-theme="light"],
body.light {
  --ar-bg:           #ffffff;
  --ar-surface-1:    #f4f8fa;
  --ar-surface-2:    #BEDAE5;
  --ar-surface-3:    #daedf4;
  --ar-surface-4:    #c8e3ed;
  --ar-border:       rgba(190, 218, 229, 0.7);
  --ar-border-hover: rgba(63, 50, 241, 0.4);

  --ar-text-primary:   #192d38;
  --ar-text-secondary: #3d5f70;
  --ar-text-muted:     rgba(61, 95, 112, 0.55);
  --ar-text-disabled:  rgba(61, 95, 112, 0.35);

  --ar-primary:  #3F32F1;
  --ar-success:  #059669;
  --ar-warning:  #ca8a04;
  --ar-accent:   #9333ea;
  --ar-danger:   #dc2626;

  --ar-primary-bg:  rgba(63, 50, 241, 0.08);
  --ar-success-bg:  rgba(5, 150, 105, 0.08);
  --ar-warning-bg:  rgba(202, 138, 4, 0.08);
  --ar-accent-bg:   rgba(147, 51, 234, 0.08);
  --ar-danger-bg:   rgba(220, 38, 38, 0.08);

  --ar-shadow-sm: 0 2px 8px rgba(0,0,0,0.06);
  --ar-shadow-md: 0 8px 24px rgba(0,0,0,0.10);
  --ar-shadow-lg: 0 16px 48px rgba(0,0,0,0.12);
}

/* ── OS-LEVEL DARK MODE FALLBACK ─────────────────────────────────────── */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]):not(body.light) {
    /* same as [data-theme="dark"] above — already set as :root default */
  }
}
```

---

## 6. COMPONENT PATTERNS

### 6.1 Spectrum Strip (required on every page)

```html
 or the root layout -->

```

```css
.ar-spectrum-strip {
  height: 4px;
  width: 100%;
  background: var(--ar-spectrum);
  flex-shrink: 0;
  position: sticky;
  top: 0;
  z-index: 100;
}
```

In React (Tailwind):
```jsx

```

---

### 6.2 Logo Lockup

```html

  
  
    
    
    
    
  
  
  AtkinsRéalis

```

```css
.ar-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--ar-text-primary);
}
.ar-wordmark {
  font-family: var(--ar-font-headline);
  font-weight: 700;
  font-size: 18px;
  letter-spacing: -0.3px;
  color: var(--ar-text-primary);
}
```

Logo colour rules:
- On dark backgrounds → white `#ffffff`
- On light backgrounds → Dark Grey `#192d38`
- Never use the Blue `#3F32F1` for the logo mark itself
- Never stretch, rotate, or change proportions

---

### 6.3 Primary Button

```html
LOGIN WITH AUTODESK
```

```css
.ar-btn-primary {
  background: var(--ar-primary);          /* #3F32F1 */
  color: #ffffff;
  font-family: var(--ar-font-body);
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 1px;
  text-transform: uppercase;
  padding: 12px 24px;
  border: none;
  border-radius: 2px;
  cursor: pointer;
  transition: opacity 0.15s ease, transform 0.1s ease;
}
.ar-btn-primary:hover  { opacity: 0.9; transform: translateY(-1px); }
.ar-btn-primary:active { opacity: 1;   transform: translateY(0); }
.ar-btn-primary:disabled { opacity: 0.4; cursor: not-allowed; }
```

### 6.4 Secondary / Ghost Button

```css
.ar-btn-secondary {
  background: transparent;
  color: var(--ar-primary);
  font-family: var(--ar-font-body);
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.5px;
  padding: 11px 23px;
  border: 1px solid var(--ar-primary);
  border-radius: 2px;
  cursor: pointer;
  transition: background 0.15s ease;
}
.ar-btn-secondary:hover { background: var(--ar-primary-bg); }
```

---

### 6.5 Card

```css
.ar-card {
  background: var(--ar-surface-2);
  border: 1px solid var(--ar-border);
  border-radius: 6px;
  padding: 20px;
  box-shadow: var(--ar-shadow-sm);
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}
.ar-card:hover {
  border-color: var(--ar-border-hover);
  box-shadow: var(--ar-shadow-md);
}
```

---

### 6.6 Input Field

```css
.ar-input {
  background: var(--ar-surface-3);
  color: var(--ar-text-primary);
  border: 1px solid var(--ar-border);
  border-radius: 2px;
  font-family: var(--ar-font-body);
  font-size: 14px;
  padding: 10px 12px;
  width: 100%;
  outline: none;
  transition: border-color 0.15s ease;
}
.ar-input::placeholder { color: var(--ar-text-muted); }
.ar-input:focus { border-color: var(--ar-primary); }
```

---

### 6.7 Navigation Sidebar

```css
.ar-sidebar {
  background: var(--ar-surface-1);
  border-right: 1px solid var(--ar-border);
  width: 220px;
  height: 100vh;
  display: flex;
  flex-direction: column;
  padding: 24px 0;
}

.ar-nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 20px;
  font-family: var(--ar-font-body);
  font-size: 13px;
  font-weight: 400;
  color: var(--ar-text-secondary);
  cursor: pointer;
  position: relative;
  transition: background 0.15s ease;
}
.ar-nav-item:hover { background: var(--ar-primary-bg); }

.ar-nav-item.active {
  color: var(--ar-primary);
  font-weight: 600;
  background: var(--ar-primary-bg);
}
.ar-nav-item.active::before {
  content: '';
  position: absolute;
  left: 0; top: 6px; bottom: 6px;
  width: 3px;
  background: var(--ar-primary);
  border-radius: 0 2px 2px 0;
}
```

---

### 6.8 Status / Badge

```css
.ar-badge {
  display: inline-flex;
  align-items: center;
  font-family: var(--ar-font-body);
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.5px;
  padding: 3px 8px;
  border-radius: 3px;
  border: 1px solid transparent;
}
.ar-badge-active   { color: var(--ar-success); background: var(--ar-success-bg); border-color: rgba(5,229,96,0.25); }
.ar-badge-review   { color: var(--ar-warning); background: var(--ar-warning-bg); border-color: rgba(185,255,0,0.25); }
.ar-badge-archived { color: var(--ar-accent);  background: var(--ar-accent-bg);  border-color: rgba(190,2,248,0.25); }
.ar-badge-info     { color: var(--ar-primary); background: var(--ar-primary-bg); border-color: rgba(63,50,241,0.25); }
```

---

### 6.9 Topbar

```css
.ar-topbar {
  background: var(--ar-surface-1);
  border-bottom: 1px solid var(--ar-border);
  height: 56px;
  display: flex;
  align-items: center;
  padding: 0 24px;
  gap: 16px;
}
.ar-topbar-title {
  font-family: var(--ar-font-headline);
  font-size: 22px;
  font-weight: 700;
  color: var(--ar-text-primary);
  letter-spacing: -0.3px;
}
```

---

### 6.10 Stat Card

```css
.ar-stat-card {
  background: var(--ar-surface-2);
  border: 1px solid var(--ar-border);
  border-radius: 6px;
  padding: 16px 16px 16px 20px;
  position: relative;
}
.ar-stat-card::before {
  content: '';
  position: absolute;
  left: 0; top: 16px; bottom: 16px;
  width: 3px;
  border-radius: 0 2px 2px 0;
}
.ar-stat-card.blue::before   { background: var(--ar-primary); }
.ar-stat-card.green::before  { background: var(--ar-success); }
.ar-stat-card.yellow::before { background: var(--ar-warning); }
.ar-stat-card.purple::before { background: var(--ar-accent); }

.ar-stat-value {
  font-family: var(--ar-font-headline);
  font-size: 28px;
  font-weight: 800;
  letter-spacing: -0.5px;
}
.ar-stat-label {
  font-family: var(--ar-font-body);
  font-size: 11px;
  font-weight: 500;
  color: var(--ar-text-muted);
  text-transform: uppercase;
  letter-spacing: 1px;
}
```

---

### 6.11 Filter Chips

```css
.ar-chip {
  display: inline-flex;
  align-items: center;
  font-family: var(--ar-font-body);
  font-size: 12px;
  font-weight: 400;
  padding: 6px 14px;
  border-radius: 999px;
  border: 1px solid var(--ar-border);
  background: var(--ar-surface-2);
  color: var(--ar-text-secondary);
  cursor: pointer;
  transition: all 0.15s ease;
}
.ar-chip:hover { border-color: var(--ar-primary); color: var(--ar-primary); }
.ar-chip.active {
  background: var(--ar-primary-bg);
  border-color: rgba(63,50,241,0.4);
  color: var(--ar-primary);
  font-weight: 600;
}
```

---

### 6.12 Dark / Light Toggle

```jsx
// React component
export function ThemeToggle() {
  const [dark, setDark] = React.useState(true);
  const toggle = () => {
    const next = !dark;
    setDark(next);
    document.documentElement.setAttribute('data-theme', next ? 'dark' : 'light');
  };
  return (
    
      {dark ? '☽ Dark' : '☀ Light'}
    
  );
}
```

---

## 7. TAILWIND CSS INTEGRATION

### 7.1 tailwind.config.js — Full Brand Config

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  darkMode: ['class', '[data-theme="dark"]'],
  theme: {
    extend: {
      colors: {
        'ar-bg':        'var(--ar-bg)',
        'ar-surface-1': 'var(--ar-surface-1)',
        'ar-surface-2': 'var(--ar-surface-2)',
        'ar-surface-3': 'var(--ar-surface-3)',
        'ar-surface-4': 'var(--ar-surface-4)',
        'ar-border':    'var(--ar-border)',
        'ar-primary':   'var(--ar-primary)',
        'ar-success':   'var(--ar-success)',
        'ar-warning':   'var(--ar-warning)',
        'ar-accent':    'var(--ar-accent)',
        'ar-text':      'var(--ar-text-primary)',
        'ar-text-sec':  'var(--ar-text-secondary)',
        'ar-text-muted':'var(--ar-text-muted)',
        // Direct hex values for use with opacity modifiers
        'brand-blue':   '#3F32F1',
        'brand-green':  '#05E560',
        'brand-yellow': '#B9FF00',
        'brand-purple': '#BE02F8',
        'brand-dark':   '#192d38',
        'brand-light':  '#BEDAE5',
      },
      fontFamily: {
        headline: ['Barlow', 'Arial', 'sans-serif'],
        body:     ['Inter',  'Arial', 'sans-serif'],
      },
      backgroundImage: {
        'ar-spectrum': 'linear-gradient(90deg, #3F32F1 0%, #BE02F8 33%, #05E560 67%, #B9FF00 100%)',
      },
      boxShadow: {
        'ar-sm': 'var(--ar-shadow-sm)',
        'ar-md': 'var(--ar-shadow-md)',
        'ar-lg': 'var(--ar-shadow-lg)',
      },
    },
  },
  plugins: [],
};
```

---

## 8. CHART.JS BRAND THEME

For all Chart.js charts in the Design Insights Hub, apply this theme config:

```javascript
// src/utils/chartTheme.js
export const arChartDefaults = {
  color: '#BEDAE5',                    // default text color
  borderColor: 'rgba(42, 74, 94, 0.6)', // grid lines

  plugins: {
    legend: {
      labels: {
        color: '#BEDAE5',
        font: { family: 'Inter', size: 12, weight: '500' },
      },
    },
    tooltip: {
      backgroundColor: '#243f50',
      borderColor: 'rgba(42,74,94,0.6)',
      borderWidth: 1,
      titleColor: '#ffffff',
      bodyColor: '#BEDAE5',
      padding: 12,
      titleFont: { family: 'Barlow', size: 13, weight: '700' },
      bodyFont:  { family: 'Inter',  size: 12 },
    },
  },

  scales: {
    x: {
      grid:  { color: 'rgba(42,74,94,0.4)', drawBorder: false },
      ticks: { color: '#BEDAE5', font: { family: 'Inter', size: 11 } },
    },
    y: {
      grid:  { color: 'rgba(42,74,94,0.4)', drawBorder: false },
      ticks: { color: '#BEDAE5', font: { family: 'Inter', size: 11 } },
    },
  },
};

// Brand colour dataset palette (use in order)
export const arDatasetColors = [
  '#3F32F1', // Blue
  '#05E560', // Green
  '#BE02F8', // Purple
  '#B9FF00', // Yellow
  '#BEDAE5', // Light Grey
];

// Apply globally in main.jsx / App.jsx
import { Chart, defaults } from 'chart.js';
import { arChartDefaults } from './utils/chartTheme';
Object.assign(defaults, arChartDefaults);
```

---

## 9. SCREEN-BY-SCREEN MIGRATION GUIDE

### 9.1 Login Page

| Element | Old | New |
|---------|-----|-----|
| Background | `#000` / `#111827` | `#192d38` |
| Primary button | `bg-lime-500` / `#84cc16` | `bg-[#3F32F1]` |
| Logo | Missing / placeholder | Cr mark + AtkinsRéalis wordmark |
| Top accent | None | 4px spectrum gradient strip |
| Font | system-ui | Barlow (headings) + Inter (body) |
| Left panel | None | `#1f3644` with decorative spectrum ellipse |

### 9.2 Projects Screen

| Element | Old | New |
|---------|-----|-----|
| Sidebar bg | `#111827` | `#1f3644` |
| Active nav | `#84cc16` | `#3F32F1` with 3px left border |
| Card bg | `#1f2937` | `#243f50` |
| Status "Active" | lime text | `#05E560` with `rgba(5,229,96,0.1)` bg |
| Status "Review" | amber | `#B9FF00` with `rgba(185,255,0,0.1)` bg |
| Status "Archived" | grey | `#BE02F8` with `rgba(190,2,248,0.1)` bg |
| Stat numbers | lime | colour-matched: blue/green/yellow/purple |

### 9.3 Dashboard Editor (APS Viewer)

| Element | Old | New |
|---------|-----|-----|
| Panel bg | `#000` | `#1f3644` |
| Toolbar | `#111827` | `#243f50` |
| Active tool highlight | `#84cc16` | `#3F32F1` |
| Data labels | lime | `#BEDAE5` |
| Selection highlight | lime | `rgba(63,50,241,0.5)` |
| Loading indicator | — | Spectrum gradient bar animation |

### 9.4 Project Overview / Analytics

| Element | Old | New |
|---------|-----|-----|
| Chart colours | Random / lime | `arDatasetColors` array |
| KPI cards | Flat dark | `ar-stat-card` with colour accent bar |
| Section titles | Bold white | Barlow 700 + `--ar-text-primary` |
| Metric values | Lime highlight | Colour-matched to stat type |

---

## 10. REACT COMPONENT TEMPLATES

### 10.1 Root Layout (App.jsx)

```jsx
// src/App.jsx
import { useState, useEffect } from 'react';
import './styles/tokens.css';

export default function App() {
  const [theme, setTheme] = useState('dark');

  useEffect(() => {
    document.documentElement.setAttribute('data-theme', theme);
  }, [theme]);

  return (
    
      {/* Spectrum strip — always first */}
      
      {/* App content */}
      {/* ... */}
    
  );
}
```

### 10.2 Page-level Wrapper

```jsx
export function PageLayout({ title, children, onToggleTheme, isDark }) {
  return (
    
      
      
        
        
          {children}
        
      
    
  );
}
```

---

## 11. QUALITY CHECKLIST

Before marking any screen as complete, Claude must verify:

### Colours
- [ ] Zero instances of `#84cc16`, `#a3e635`, or any Tailwind `lime-*` class
- [ ] Page background is `#192d38` (dark) or `#ffffff` (light) — never pure `#000000`
- [ ] All interactive surfaces use `--ar-surface-1/2/3/4` tokens
- [ ] Primary buttons are `#3F32F1` — not green, not lime
- [ ] Active/success states use `#05E560` (dark) or `#059669` (light)
- [ ] WCAG AA minimum contrast met: 4.5:1 for text, 3:1 for UI elements

### Typography
- [ ] Headlines: Barlow font loaded and applied
- [ ] Body text: Inter font loaded and applied
- [ ] No `font-family: system-ui` or `font-family: sans-serif` without Barlow/Inter fallback
- [ ] Form labels are UPPERCASE, Inter SemiBold, +1.5px letter-spacing

### Layout
- [ ] Spectrum strip present at top of every page (4px, full width, gradient)
- [ ] AtkinsRéalis Cr mark + wordmark present in sidebar/header
- [ ] Both dark and light mode tested and functional
- [ ] `data-theme="dark"` and `data-theme="light"` toggle works correctly

### Components
- [ ] Status badges use brand-correct colours (green/yellow/purple)
- [ ] Sidebar nav has 3px Blue left-border on active item
- [ ] Cards have `--ar-surface-2` background with `--ar-border` stroke
- [ ] Input fields have Blue border on focus state
- [ ] Chart.js datasets use `arDatasetColors` palette

### Brand
- [ ] Wordmark spelled: **AtkinsRéalis** (with accent, capital R, capital A)
- [ ] No stretched, rotated, or recoloured logo
- [ ] No third-party or stock UI kits that conflict with brand voice

---

## 12. KNOWN ISSUES IN CURRENT CODEBASE

These specific issues exist in the Design Insights Hub repo and must be fixed during any rebrand pass:

| File | Issue | Fix |
|------|-------|-----|
| `src/index.css` | `--color-primary: #84cc16` | Replace with `--ar-primary: #3F32F1` |
| `src/index.css` | `--color-secondary: #65a30d` | Replace with `--ar-success: #05E560` |
| `tailwind.config.js` | Missing brand font families | Add Barlow + Inter (see §7.1) |
| `src/App.jsx` | No spectrum strip in layout | Add 4px gradient div as first child |
| Various components | `className="... text-lime-400 ..."` | Replace with `text-[var(--ar-primary)]` or appropriate token |
| Chart components | Default Chart.js blue palette | Apply `arChartDefaults` (see §8) |

---

## 13. EXAMPLE PROMPT FOR CLAUDE

When using this skill in Antigravity, you can invoke it with prompts like:

> "Apply the AtkinsRéalis brand to `src/components/ProjectCard.jsx`. Update colours, fonts, and spacing using the brand skill. Ensure both dark and light mode work and the quality checklist passes."

> "Rebrand the login page using the AtkinsRéalis brand guidelines. Add the Cr mark logo, spectrum strip, correct fonts, and replace all lime-green with brand blue."

> "Update `src/styles/index.css` to use the full AtkinsRéalis token system. Remove all `#84cc16` references and replace with correct brand tokens."

---

*Last updated: February 2026 — based on brand.atkinsrealis.com (Color ID 110037, Typography ID 110038)*