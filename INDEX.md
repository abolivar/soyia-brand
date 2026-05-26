# SoyIA Brand System · INDEX

Sistema modular de identidad visual de **SoyIA**, optimizado para consumo por agentes Claude.
Cada archivo es autocontenible. Cargar **solo** los módulos necesarios para la tarea actual.

---

## Cómo usar este sistema

1. **Siempre cargar primero:** `01-esencia.md` (define el "norte" de la marca).
2. **Después cargar según tarea** los archivos relevantes (ver tabla de ruteo abajo).
3. **No cargar todo en bulk.** Cada módulo es ~independiente.

---

## Tabla de ruteo · qué cargar según tarea

| Tarea | Módulos requeridos |
|---|---|
| Diseñar logo / aplicar logo | `01-esencia.md` + `02-logo.md` + `assets/` |
| Definir paleta o aplicar color | `01-esencia.md` + `03-color.md` |
| Trabajar tipografía / jerarquía de texto | `01-esencia.md` + `04-tipografia.md` |
| Diagramar pieza (carrusel, slide, banner) | `01-esencia.md` + `03-color.md` + `04-tipografia.md` + `05-composicion.md` |
| Elegir o crear imagen / fotografía | `01-esencia.md` + `06-imagineria.md` |
| Redactar copy, claims, captions | `01-esencia.md` + `07-voz.md` |
| Producir pieza específica (IG carrusel, deck, PDF) | `01-esencia.md` + `08-aplicaciones.md` + módulos relacionados |
| Revisar / auditar pieza terminada | `10-do-dont.md` |
| Build completo de design system (Figma, Tailwind, etc.) | Todos los módulos |

---

## Mapa de módulos

| Archivo | Contenido | Tokens aprox. |
|---|---|---|
| `01-esencia.md` | ADN visual, personalidad, qué sí / qué no es la marca | ~600 |
| `02-logo.md` | Versiones, área de seguridad, tamaños mínimos, usos | ~900 |
| `03-color.md` | Paleta, tokens HEX/RGB/HSL, proporciones, significado, usos | ~1100 |
| `04-tipografia.md` | Fuentes, pesos, escala modular, jerarquía, espaciados | ~1100 |
| `05-composicion.md` | Grilla, márgenes, ritmo, jerarquía visual, formatos clave | ~1000 |
| `06-imagineria.md` | Estilo fotográfico, recursos gráficos, iconografía | ~700 |
| `07-voz.md` | Tono de marca, vocabulario, claims, do/don't lingüísticos | ~900 |
| `08-aplicaciones.md` | Specs por canal: IG carrusel, decks, PDFs, redes, web | ~1100 |
| `09-tokens-design.md` | Design tokens en formato JSON-like (color, tipo, espacio, radio) | ~800 |
| `10-do-dont.md` | Reglas consolidadas de auditoría visual y verbal | ~600 |
| `assets/logo-fondo-claro.png` | Logo para fondos blancos / claros | binario |
| `assets/logo-fondo-oscuro.png` | Logo para fondos negros / oscuros | binario |

---

## Principios maestros (no negociables)

1. **Criterio primero. Automatización después.** La marca representa juicio aplicado, no efectos.
2. **Menos adorno, más criterio.** Una idea por pieza. Una decisión visual por escena.
3. **Alto contraste, mucho aire, amarillo quirúrgico.** El amarillo dirige la vista, nunca grita.
4. **Más editorial que publicitaria.** Más precisa que decorativa. Más clara que llamativa.
5. **Humano + tecnología, con sobriedad.** Nunca cyberpunk, nunca robotizada, nunca tech-cliché.

---

## Convención de nomenclatura para tokens

- Colores: `color.{rol}.{variante}` → `color.accent.primary`
- Espacios: `space.{escala}` → `space.4` (= 16px en base 4px)
- Tipos: `text.{rol}.{peso}` → `text.heading.bold`
- Radios: `radius.{escala}` → `radius.md`

Ver `09-tokens-design.md` para set completo.

---

## Versión

Brand System v1.0 · base derivada del Manual de Marca SoyIA v1.
