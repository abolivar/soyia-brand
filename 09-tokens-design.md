# 09 · Design tokens (formato consumible por código)

> **Cargar cuando:** se construye el design system en Figma, Tailwind, CSS, o cualquier sistema de componentes.

---

## Formato JSON (W3C Design Tokens compatible)

```json
{
  "color": {
    "accent": {
      "primary":      { "value": "#FFC400", "type": "color" },
      "primary-hover":{ "value": "#E6B000", "type": "color" },
      "primary-soft": { "value": "#FFF4CC", "type": "color" }
    },
    "neutral": {
      "black":          { "value": "#000000", "type": "color" },
      "white":          { "value": "#FFFFFF", "type": "color" },
      "graphite-medium":{ "value": "#666666", "type": "color" },
      "graphite-deep":  { "value": "#232323", "type": "color" },
      "gray-50":        { "value": "#FAFAFA", "type": "color" },
      "gray-100":       { "value": "#F5F5F5", "type": "color" },
      "gray-200":       { "value": "#E5E5E5", "type": "color" },
      "gray-400":       { "value": "#999999", "type": "color" },
      "gray-700":       { "value": "#3A3A3A", "type": "color" }
    },
    "semantic": {
      "success": { "value": "#1F9D55", "type": "color" },
      "warning": { "value": "#D97706", "type": "color" },
      "error":   { "value": "#B91C1C", "type": "color" },
      "info":    { "value": "#1F5FB8", "type": "color" }
    },
    "surface": {
      "default":  { "value": "{color.neutral.white}",         "type": "color" },
      "inverse":  { "value": "{color.neutral.black}",         "type": "color" },
      "muted":    { "value": "{color.neutral.gray-100}",      "type": "color" },
      "elevated": { "value": "{color.neutral.white}",         "type": "color" },
      "dark":     { "value": "{color.neutral.graphite-deep}", "type": "color" }
    },
    "text": {
      "primary":    { "value": "{color.neutral.black}",         "type": "color" },
      "secondary":  { "value": "{color.neutral.graphite-medium}", "type": "color" },
      "tertiary":   { "value": "{color.neutral.gray-400}",      "type": "color" },
      "inverse":    { "value": "{color.neutral.white}",         "type": "color" },
      "accent":     { "value": "{color.accent.primary}",        "type": "color" }
    },
    "border": {
      "subtle":  { "value": "{color.neutral.gray-200}", "type": "color" },
      "default": { "value": "{color.neutral.gray-400}", "type": "color" },
      "strong":  { "value": "{color.neutral.black}",    "type": "color" }
    }
  },

  "font": {
    "family": {
      "primary":   { "value": "'DM Sans', system-ui, -apple-system, 'Segoe UI', Arial, sans-serif", "type": "fontFamily" },
      "secondary": { "value": "'Open Sans', Arial, Helvetica, sans-serif", "type": "fontFamily" },
      "mono":      { "value": "ui-monospace, 'SF Mono', Consolas, monospace", "type": "fontFamily" }
    },
    "weight": {
      "regular":   { "value": 400, "type": "fontWeight" },
      "medium":    { "value": 500, "type": "fontWeight" },
      "semibold":  { "value": 600, "type": "fontWeight" },
      "bold":      { "value": 700, "type": "fontWeight" },
      "extrabold": { "value": 800, "type": "fontWeight" }
    },
    "size": {
      "xs":  { "value": "12px", "type": "dimension" },
      "sm":  { "value": "14px", "type": "dimension" },
      "base":{ "value": "16px", "type": "dimension" },
      "md":  { "value": "18px", "type": "dimension" },
      "lg":  { "value": "20px", "type": "dimension" },
      "xl":  { "value": "24px", "type": "dimension" },
      "2xl": { "value": "32px", "type": "dimension" },
      "3xl": { "value": "40px", "type": "dimension" },
      "4xl": { "value": "56px", "type": "dimension" },
      "5xl": { "value": "72px", "type": "dimension" },
      "6xl": { "value": "96px", "type": "dimension" }
    },
    "lineHeight": {
      "tight":   { "value": 1.05, "type": "number" },
      "snug":    { "value": 1.2,  "type": "number" },
      "normal":  { "value": 1.4,  "type": "number" },
      "relaxed": { "value": 1.55, "type": "number" },
      "loose":   { "value": 1.7,  "type": "number" }
    },
    "tracking": {
      "tighter": { "value": "-0.03em", "type": "dimension" },
      "tight":   { "value": "-0.01em", "type": "dimension" },
      "normal":  { "value": "0",       "type": "dimension" },
      "wide":    { "value": "0.01em",  "type": "dimension" },
      "wider":   { "value": "0.05em",  "type": "dimension" },
      "widest":  { "value": "0.08em",  "type": "dimension" }
    }
  },

  "space": {
    "0":  { "value": "0",     "type": "dimension" },
    "1":  { "value": "4px",   "type": "dimension" },
    "2":  { "value": "8px",   "type": "dimension" },
    "3":  { "value": "12px",  "type": "dimension" },
    "4":  { "value": "16px",  "type": "dimension" },
    "5":  { "value": "20px",  "type": "dimension" },
    "6":  { "value": "24px",  "type": "dimension" },
    "8":  { "value": "32px",  "type": "dimension" },
    "10": { "value": "40px",  "type": "dimension" },
    "12": { "value": "48px",  "type": "dimension" },
    "16": { "value": "64px",  "type": "dimension" },
    "20": { "value": "80px",  "type": "dimension" },
    "24": { "value": "96px",  "type": "dimension" },
    "32": { "value": "128px", "type": "dimension" }
  },

  "radius": {
    "none": { "value": "0",     "type": "dimension" },
    "sm":   { "value": "4px",   "type": "dimension" },
    "md":   { "value": "8px",   "type": "dimension" },
    "lg":   { "value": "16px",  "type": "dimension" },
    "xl":   { "value": "24px",  "type": "dimension" },
    "full": { "value": "9999px","type": "dimension" }
  },

  "shadow": {
    "none": { "value": "none", "type": "shadow" },
    "sm":   { "value": "0 1px 2px rgba(0,0,0,0.04)", "type": "shadow" },
    "md":   { "value": "0 4px 16px rgba(0,0,0,0.06)", "type": "shadow" },
    "lg":   { "value": "0 8px 32px rgba(0,0,0,0.10)", "type": "shadow" },
    "xl":   { "value": "0 16px 48px rgba(0,0,0,0.14)", "type": "shadow" }
  },

  "breakpoint": {
    "sm":  { "value": "640px",  "type": "dimension" },
    "md":  { "value": "768px",  "type": "dimension" },
    "lg":  { "value": "1024px", "type": "dimension" },
    "xl":  { "value": "1280px", "type": "dimension" },
    "2xl": { "value": "1536px", "type": "dimension" }
  },

  "duration": {
    "instant": { "value": "0ms",   "type": "duration" },
    "fast":    { "value": "120ms", "type": "duration" },
    "normal":  { "value": "200ms", "type": "duration" },
    "slow":    { "value": "320ms", "type": "duration" }
  },

  "easing": {
    "standard": { "value": "cubic-bezier(0.2, 0, 0.2, 1)",  "type": "cubicBezier" },
    "entrance": { "value": "cubic-bezier(0, 0, 0.2, 1)",    "type": "cubicBezier" },
    "exit":     { "value": "cubic-bezier(0.4, 0, 1, 1)",    "type": "cubicBezier" }
  }
}
```

---

## CSS Custom Properties (drop-in)

```css
:root {
  /* Color · accent */
  --color-accent-primary: #FFC400;
  --color-accent-primary-hover: #E6B000;
  --color-accent-primary-soft: #FFF4CC;

  /* Color · neutral */
  --color-black: #000000;
  --color-white: #FFFFFF;
  --color-graphite-medium: #666666;
  --color-graphite-deep: #232323;
  --color-gray-50: #FAFAFA;
  --color-gray-100: #F5F5F5;
  --color-gray-200: #E5E5E5;
  --color-gray-400: #999999;
  --color-gray-700: #3A3A3A;

  /* Color · semantic */
  --color-success: #1F9D55;
  --color-warning: #D97706;
  --color-error: #B91C1C;
  --color-info: #1F5FB8;

  /* Color · surface */
  --surface-default: var(--color-white);
  --surface-inverse: var(--color-black);
  --surface-muted: var(--color-gray-100);
  --surface-dark: var(--color-graphite-deep);

  /* Color · text */
  --text-primary: var(--color-black);
  --text-secondary: var(--color-graphite-medium);
  --text-tertiary: var(--color-gray-400);
  --text-inverse: var(--color-white);
  --text-accent: var(--color-accent-primary);

  /* Color · border */
  --border-subtle: var(--color-gray-200);
  --border-default: var(--color-gray-400);
  --border-strong: var(--color-black);

  /* Font · families */
  --font-primary: 'DM Sans', system-ui, -apple-system, 'Segoe UI', Arial, sans-serif;
  --font-secondary: 'Open Sans', Arial, Helvetica, sans-serif;
  --font-mono: ui-monospace, 'SF Mono', Consolas, monospace;

  /* Font · weights */
  --fw-regular: 400;
  --fw-medium: 500;
  --fw-semibold: 600;
  --fw-bold: 700;
  --fw-extrabold: 800;

  /* Font · sizes */
  --fs-xs: 12px;
  --fs-sm: 14px;
  --fs-base: 16px;
  --fs-md: 18px;
  --fs-lg: 20px;
  --fs-xl: 24px;
  --fs-2xl: 32px;
  --fs-3xl: 40px;
  --fs-4xl: 56px;
  --fs-5xl: 72px;
  --fs-6xl: 96px;

  /* Line heights */
  --lh-tight: 1.05;
  --lh-snug: 1.2;
  --lh-normal: 1.4;
  --lh-relaxed: 1.55;
  --lh-loose: 1.7;

  /* Tracking */
  --tr-tighter: -0.03em;
  --tr-tight: -0.01em;
  --tr-normal: 0;
  --tr-wide: 0.01em;
  --tr-wider: 0.05em;
  --tr-widest: 0.08em;

  /* Spacing (base 4) */
  --space-0: 0;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;
  --space-24: 96px;
  --space-32: 128px;

  /* Radius */
  --radius-none: 0;
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 16px;
  --radius-xl: 24px;
  --radius-full: 9999px;

  /* Shadow */
  --shadow-sm: 0 1px 2px rgba(0,0,0,0.04);
  --shadow-md: 0 4px 16px rgba(0,0,0,0.06);
  --shadow-lg: 0 8px 32px rgba(0,0,0,0.10);
  --shadow-xl: 0 16px 48px rgba(0,0,0,0.14);

  /* Motion */
  --dur-fast: 120ms;
  --dur-normal: 200ms;
  --dur-slow: 320ms;
  --ease-standard: cubic-bezier(0.2, 0, 0.2, 1);
  --ease-entrance: cubic-bezier(0, 0, 0.2, 1);
  --ease-exit: cubic-bezier(0.4, 0, 1, 1);
}
```

---

## Tailwind config (extracto)

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        accent: {
          DEFAULT: '#FFC400',
          hover: '#E6B000',
          soft: '#FFF4CC',
        },
        graphite: {
          medium: '#666666',
          deep: '#232323',
        },
        // negros y blancos ya vienen
        success: '#1F9D55',
        warning: '#D97706',
        error: '#B91C1C',
        info: '#1F5FB8',
      },
      fontFamily: {
        primary: ['"DM Sans"', 'system-ui', '-apple-system', '"Segoe UI"', 'Arial', 'sans-serif'],
        secondary: ['"Open Sans"', 'Arial', 'Helvetica', 'sans-serif'],
      },
      fontSize: {
        // mantener default + agregar 4xl/5xl/6xl según tabla
        '4xl': ['56px', { lineHeight: '1.05' }],
        '5xl': ['72px', { lineHeight: '1.05' }],
        '6xl': ['96px', { lineHeight: '1' }],
      },
      borderRadius: {
        sm: '4px',
        md: '8px',
        lg: '16px',
        xl: '24px',
      },
      boxShadow: {
        sm: '0 1px 2px rgba(0,0,0,0.04)',
        md: '0 4px 16px rgba(0,0,0,0.06)',
        lg: '0 8px 32px rgba(0,0,0,0.10)',
        xl: '0 16px 48px rgba(0,0,0,0.14)',
      },
    },
  },
};
```

---

## Componentes UI base (referencia rápida para Claude Design)

### Botón primario
```css
.btn-primary {
  background: var(--color-accent-primary);
  color: var(--color-black);
  font-family: var(--font-primary);
  font-weight: var(--fw-bold);
  font-size: var(--fs-base);
  padding: var(--space-3) var(--space-6);
  border-radius: var(--radius-sm);
  letter-spacing: var(--tr-wide);
  transition: background var(--dur-fast) var(--ease-standard);
}
.btn-primary:hover { background: var(--color-accent-primary-hover); }
```

### Botón secundario
```css
.btn-secondary {
  background: transparent;
  color: var(--color-black);
  border: 2px solid var(--color-black);
  font-family: var(--font-primary);
  font-weight: var(--fw-bold);
  font-size: var(--fs-base);
  padding: var(--space-3) var(--space-6);
  border-radius: var(--radius-sm);
}
.btn-secondary:hover { background: var(--color-black); color: var(--color-white); }
```

### Card
```css
.card {
  background: var(--surface-default);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-md);
  padding: var(--space-6);
  border: 1px solid var(--border-subtle);
}
```

### Input
```css
.input {
  background: var(--surface-default);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-sm);
  padding: var(--space-3) var(--space-4);
  font-family: var(--font-secondary);
  font-size: var(--fs-base);
  color: var(--text-primary);
  transition: border-color var(--dur-fast) var(--ease-standard);
}
.input:focus { border-color: var(--color-black); outline: none; }
```
