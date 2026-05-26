# 04 · Sistema tipográfico

> **Cargar cuando:** se define texto, jerarquía, tamaños, pesos o composición textual.

---

## Familias tipográficas oficiales

| Rol | Familia | Fallback | Fuente |
|---|---|---|---|
| **Principal** (display + UI) | **DM Sans** | `system-ui, -apple-system, "Segoe UI", Arial, sans-serif` | Google Fonts |
| **Secundaria** (cuerpo largo) | **Open Sans** | `Arial, Helvetica, sans-serif` | Google Fonts |
| **Respaldo** (ofimática, correo) | **Arial / Helvetica** | `sans-serif` | Sistema |

### Importación web
```html
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700;800&family=Open+Sans:wght@400;600;700&display=swap" rel="stylesheet">
```

### CSS stack
```css
--font-primary: 'DM Sans', system-ui, -apple-system, 'Segoe UI', Arial, sans-serif;
--font-secondary: 'Open Sans', Arial, Helvetica, sans-serif;
--font-mono: ui-monospace, 'SF Mono', 'Cascadia Mono', Consolas, monospace;
```

---

## Pesos aprobados

| Familia | Pesos disponibles | Uso |
|---|---|---|
| DM Sans | 400 (Regular) | UI plana, captions |
| DM Sans | 500 (Medium) | Subtítulos, etiquetas |
| DM Sans | 700 (Bold) | Titulares, énfasis |
| DM Sans | 800 (ExtraBold) | Hero claim, slide de portada |
| Open Sans | 400 (Regular) | Cuerpo de texto |
| Open Sans | 600 (SemiBold) | Énfasis dentro de cuerpo |
| Open Sans | 700 (Bold) | Subtítulos en documentos largos |

**No usar:** Light, Thin, Italic puro (a menos que sea cita textual).

---

## Escala tipográfica (modular · ratio 1.250 · Major Third)

Base: **16 px** (1 rem)

| Token | px | rem | DM Sans | Open Sans | Uso |
|---|---|---|---|---|---|
| `text.xs` | 12 | 0.75 | 500 | 400 | Captions, legales, metadata |
| `text.sm` | 14 | 0.875 | 500 | 400 | Texto secundario, labels |
| `text.base` | 16 | 1 | 400 | 400 | Cuerpo default |
| `text.md` | 18 | 1.125 | 500 | 600 | Lead, subtítulos pequeños |
| `text.lg` | 20 | 1.25 | 500 | — | Subtítulos UI |
| `text.xl` | 24 | 1.5 | 700 | — | Subtítulos de sección |
| `text.2xl` | 32 | 2 | 700 | — | H2 |
| `text.3xl` | 40 | 2.5 | 700 | — | H1 documentos |
| `text.4xl` | 56 | 3.5 | 800 | — | Hero secundario |
| `text.5xl` | 72 | 4.5 | 800 | — | Hero principal, claim de carrusel |
| `text.6xl` | 96 | 6 | 800 | — | Display extremo (cifras, portadas) |

---

## Jerarquía operativa

| Nivel | Familia / Peso | Tamaño orientativo | Interlineado | Tracking |
|---|---|---|---|---|
| **Hero claim** | DM Sans 800 | 72-96 px | 1.0 - 1.05 | -2% a -3% |
| **H1** | DM Sans 700 | 40-56 px | 1.1 | -1% |
| **H2** | DM Sans 700 | 32 px | 1.15 | -0.5% |
| **H3** | DM Sans 700 | 24 px | 1.2 | 0 |
| **Subtítulo / Lead** | DM Sans 500 | 18-20 px | 1.4 | 0 |
| **Cuerpo** | Open Sans 400 | 16 px | 1.55 - 1.65 | 0 |
| **Cuerpo enfatizado** | Open Sans 600 | 16 px | 1.55 | 0 |
| **Caption / Metadata** | DM Sans 500 | 12-14 px | 1.4 | +1% (uppercase: +5%) |
| **Botón / CTA** | DM Sans 700 | 14-16 px | 1.2 | +1% |
| **Eyebrow / Tag** | DM Sans 700 UPPERCASE | 12 px | 1.2 | +8% |

---

## Reglas de uso

### Titulares
- DM Sans **700 / 800**
- Cortos, contundentes, con aire generoso
- Máximo **2 líneas** en piezas editoriales
- **Evitar:** párrafos disfrazados de titular
- Sin punto final

### Subtítulos
- DM Sans **500 / 700**
- Apoyan al titular, no compiten
- Menos densos visualmente que el titular

### Cuerpo
- Open Sans **400** para lectura larga (PDFs, propuestas, blog)
- DM Sans **400** para bloques cortos (cards, UI, captions)
- Ancho de columna **óptimo: 60-75 caracteres** por línea
- Interlineado **1.55-1.65** en cuerpo
- Párrafos **respirados** — no muros de texto

### Énfasis
- Usar **bold**, **nunca subrayado** (el subrayado se reserva para enlaces)
- Usar amarillo `#FFC400` **solo en palabras clave puntuales** dentro del titular
- **Nunca** frases completas en amarillo (rompe legibilidad y la regla de "un foco")

---

## Escalas por canal

### Instagram Carrusel (1080×1440)
| Rol | Tamaño |
|---|---|
| Claim de portada | 88-112 px |
| Título de slide | 56-72 px |
| Subtítulo | 32-40 px |
| Cuerpo | 26-30 px |
| Caption / footer | 18-22 px |

### Slide deck (1920×1080 / 16:9)
| Rol | Tamaño |
|---|---|
| Slide hero | 80-120 px |
| Título de slide | 48-64 px |
| Subtítulo | 28-32 px |
| Bullet / cuerpo | 20-24 px |
| Pie / footer | 14-16 px |

### Documento PDF / Propuesta (A4)
| Rol | Tamaño |
|---|---|
| Portada hero | 56-72 pt |
| H1 sección | 28-32 pt |
| H2 | 20-22 pt |
| Cuerpo | 11-12 pt |
| Caption | 9-10 pt |

### Web responsive
- Mobile base: 16 px
- Desktop base: 16-18 px
- Escala fluida recomendada: `clamp()` para hero/H1
- Ejemplo: `clamp(2.5rem, 5vw + 1rem, 5.5rem)` para hero

---

## Reglas compositivas

| Hacer | No hacer |
|---|---|
| Mantener máximo **2 pesos** activos por pieza | Mezclar 4+ pesos |
| Establecer jerarquía clara por tamaño | Diferenciar solo por color |
| Usar mayúsculas en eyebrows / labels muy cortos | Mayúsculas en bloques largos |
| Respetar márgenes generosos alrededor del texto | Pegar texto a bordes |
| Tracking negativo en hero | Tracking positivo en cuerpo |
| Una sola palabra en amarillo por titular | Frases completas en amarillo |

---

## Cifras y datos (uso editorial)

Las cifras son protagonistas en SoyIA. Tratarlas como tales:

- DM Sans **800**
- Tamaño **mínimo 56 px** si la cifra es el foco de la pieza
- Color: **negro** o **grafito profundo** sobre fondo claro · **blanco** sobre fondo oscuro
- El **símbolo** o **unidad** (`%`, `x`, `min`, `s`) **30-40% más pequeño** que la cifra
- Etiqueta debajo en DM Sans 500, tamaño cuerpo, color secundario

Ejemplo de composición:
```
  78%
  ─── (línea amarilla #FFC400, 2-3 px)
  de leads no responden en la primera hora
```
