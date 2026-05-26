# Assets · logos SoyIA

Archivos disponibles para uso directo por agentes / Claude Design.

---

## Archivos

| Archivo | Formato | Uso | Notas |
|---|---|---|---|
| `logo-fondo-claro.svg` | SVG | Logo principal sobre fondos claros (blanco, gris muy claro, foto clara con contraste alto) | SOY grafito `#666666` + isotipo amarillo + IA amarillo |
| `logo-fondo-oscuro.svg` | SVG | Logo sobre fondos oscuros (negro, grafito profundo, foto oscura con contraste alto) | SOY blanco · usar sobre fondo `#000000` o `#232323` |
| `logo-mono-negro.svg` | SVG | Versión monocromática negra una tinta (papelería, fax, impresión B&N, sello) | SOY + isotipo + IA en `#000000` puro |
| `logo-fondo-claro.png` | PNG (1568×392) | Fallback raster para entornos que no aceptan SVG | Generado desde el SVG correspondiente |
| `logo-fondo-oscuro.png` | PNG (1568×392) | Fallback raster para entornos que no aceptan SVG | Generado desde el SVG correspondiente |

> **Default:** usar SVG siempre que el canal lo permita (web, PDF vectorial, deck, Figma). PNG solo cuando el canal exige raster (Instagram, WhatsApp, email signature en clientes legacy).

---

## Especificaciones

### SVG (recomendado)
- **viewBox:** preservado del origen, escala sin pérdida a cualquier tamaño
- **Peso:** ~65–66 KB cada uno (incluye isotipo del cerebro como `<image>` embebido en base64; texto SOY/IA es vectorial puro vía `<path>`)
- **Capacidades:** escalado infinito, manipulación CSS de los paths (SOY, IA) con `fill` y `currentColor`
- **Limitación:** el isotipo del cerebro/circuito es un bitmap embebido en el SVG, por lo que su color **no** se altera vía CSS `fill`. Para recolorearlo se debe editar el SVG fuente o aplicar `filter` CSS (no recomendado para producción).

### PNG (fallback)
- **Resolución:** 1568 × 392 px
- **Aspecto:** ~4:1 (horizontal)
- **Fondo:** transparente

---

## Uso operativo

### En código (HTML / React)

**Inline SVG** (permite manipulación CSS completa del texto SOY/IA):
```html
<!-- Cargar el SVG inline desde el archivo y manipular fills -->
<svg class="logo-soyia" viewBox="...">
  <!-- contenido del archivo -->
</svg>

<style>
  /* Recolorear "SOY" e "IA" via CSS (los <path> heredan currentColor si se ajusta el fill en el fuente) */
  .logo-soyia { color: var(--color-text-primary); }
</style>
```

**Como imagen** (más simple, sin recoloreo dinámico):
```html
<img src="/assets/logo-fondo-claro.svg" alt="SoyIA" width="180" />
<img src="/assets/logo-fondo-oscuro.svg" alt="SoyIA" width="180" />
```

### En generación de piezas (Playwright, pptxgenjs)

- **Web / Playwright:** SVG inline preferido para control total
- **pptxgenjs:** PNG por compatibilidad (algunas versiones no rasterizan SVG embebido correctamente)
- **PDF (vectorial):** SVG
- **Tamaño mínimo:** 140 px de ancho (logo completo) · 32 px (isotipo solo)
- **Tamaño máximo recomendado:** el logo no debe superar el 25–30% del ancho de la pieza, salvo portada hero

### Cuándo usar cada variante

| Contexto | Variante |
|---|---|
| Web sobre fondo claro, deck sobre slide blanca, PDF de propuesta | `logo-fondo-claro.svg` |
| Web hero oscuro, deck sobre slide negra, footer dark mode | `logo-fondo-oscuro.svg` |
| Papelería B&N, fax, sello, contrato impreso a una tinta | `logo-mono-negro.svg` |
| WhatsApp, IG carrusel, signature email simple | PNG correspondiente |

---

## Reglas de uso

Ver `../02-logo.md` para reglas completas:
- Área de seguridad
- Tamaño mínimo digital / impreso
- Fondos permitidos / prohibidos
- Aplicaciones por canal
- Antipatrones
