# 08 · Aplicaciones por canal

> **Cargar cuando:** se produce una pieza específica para un canal o formato concreto.

---

## Tabla maestra de specs

| Canal / Pieza | Lienzo (px) | Aspect ratio | Versión logo recomendada |
|---|---|---|---|
| IG Feed cuadrado | 1080 × 1080 | 1:1 | Completo o isotipo |
| IG Carrusel (preferido SoyIA) | 1080 × 1440 | 4:5 | Isotipo en footer |
| IG Story / Reel cover | 1080 × 1920 | 9:16 | Isotipo o completo |
| IG Reel video | 1080 × 1920 | 9:16 | Watermark isotipo |
| LinkedIn post imagen | 1200 × 1200 | 1:1 | Completo |
| LinkedIn carrusel (PDF) | 1080 × 1080 o 1080 × 1350 | 1:1 o 4:5 | Completo |
| LinkedIn artículo cover | 1920 × 1005 | ~1.91:1 | Completo |
| Twitter/X imagen | 1600 × 900 | 16:9 | Completo |
| YouTube thumbnail | 1280 × 720 | 16:9 | Isotipo en esquina |
| Slide deck estándar | 1920 × 1080 | 16:9 | Completo |
| Slide deck cuadrado | 1080 × 1080 | 1:1 | Completo |
| Documento PDF A4 | 210 × 297 mm | — | Completo |
| Web hero desktop | 1920 × 900-1080 | — | Completo |
| Web hero mobile | 390 × 700-900 | — | Completo (centrado) |
| Email header / firma | 600 × 200 (firma) | — | Completo, min 140 px ancho |
| Favicon | 32 × 32, 64 × 64 | 1:1 | Isotipo |
| Avatar redes | 400 × 400 | 1:1 | Isotipo sobre fondo de marca |

---

## Instagram Carrusel · SoyIA estándar

**Formato oficial SoyIA: 1080 × 1440 px (4:5)**

### Zonas
| Zona | Coordenadas | Uso |
|---|---|---|
| Lienzo total | X 0-1080, Y 0-1440 | — |
| Zona segura general | X 0-1080, Y 45-1395 | Cualquier contenido |
| **Zona crítica** | **X 72-1008, Y 120-1320** | Texto, logo, CTA, datos clave |
| Borde superior | Y 0-120 | Solo atmósfera / blur / color |
| Borde inferior | Y 1320-1440 | Solo atmósfera / blur / color |

### Narrativa estándar (10 slides)
| # | Slide | Función | Estructura visual sugerida |
|---|---|---|---|
| 1 | **Golpe** | Hook, claim provocador | Claim grande centro/izq + isotipo pequeño |
| 2 | **Síntoma** | Lo que el lector reconoce | Texto + imagen real / pictograma |
| 3 | **Costo** | Lo que esto le cuesta | Cifra hero + cita de fuente |
| 4 | **Reencuadre** | Cambio de perspectiva | Frase contundente sobre fondo oscuro |
| 5 | **Mapa** | Visualización del enfoque | Diagrama simple (3 pasos, círculos, flechas) |
| 6 | **Principio 1** | Primer principio aplicable | Número grande "01" + título + cuerpo corto |
| 7 | **Principio 2** | Segundo principio | "02" + título + cuerpo |
| 8 | **Principio 3** | Tercer principio | "03" + título + cuerpo |
| 9 | **Aplicación** | Cómo se ve operando | Mockup / ejemplo concreto |
| 10 | **CTA** | Llamado a la acción | Pregunta + botón amarillo + handle |

### Reglas específicas IG Carrusel
- **Una idea por slide.** No "comprimir" 2 mensajes en un slide.
- Logo / handle aparece solo en slide 1, slide 10, y como watermark sutil en intermedios (opcional).
- El amarillo aparece en **máximo 2-3 slides** de los 10 (no en todos).
- Ritmo cromático: alternar fondos claros con 1-2 slides oscuros para subrayar momentos clave (típicamente "Reencuadre" o "Costo").

---

## Reels / Video corto

### Formato
- 1080 × 1920 px, 9:16
- Duración recomendada: 20-60s
- Frame rate: 30 fps
- Codec: H.264 / MP4

### Zonas seguras IG/TikTok
- **Top:** primeros 220 px ocupados por UI de plataforma → no poner texto crítico
- **Bottom:** últimos 350 px ocupados por descripción / botones → no poner texto crítico
- **Zona segura central:** Y 220-1570 aprox.

### Pacing
- Cambio de escena cada 1.5-3s (no más de 3s sin cambio visual)
- Transiciones limpias (cortes secos preferidos sobre fades)
- Sin efectos cliché (zoom-shake, glitch dramático)

### Texto en pantalla
- DM Sans 700/800
- Tamaño: 56-88 px
- Color: blanco con sombra suave o fondo de color sólido detrás
- Una línea por momento (máximo dos)

---

## Slide deck · presentación comercial

### Estructura modular
Usar los **22 bloques reusables B01-B22** del `soyia_knowledge_base.md` cuando aplique. Esquema general:

1. **Portada** — Claim + cliente + fecha + isotipo
2. **Diagnóstico / contexto** — Por qué estamos aquí
3. **Tesis SoyIA** — Cómo lo vemos
4. **Cómo funciona** — Proceso (Criterio → Proceso → Herramienta)
5. **Casos / evidencia** — Resultados, métricas
6. **Propuesta concreta** — Alcance, plazos, inversión
7. **Cierre** — Siguiente paso

### Reglas
- **Un mensaje por slide.** Si el slide necesita 7 bullets, separar en 2 slides.
- Footer discreto: logo pequeño (40-60 px alto) + página actual / total
- Color de fondo: ~80% claros, ~15% oscuros para subrayar, ~5% amarillo (máximo)
- Animaciones: **mínimas**. Fades simples. Cero "glitch", cero "zoom dramático".

---

## Documento PDF · propuesta comercial

### Páginas tipo
1. **Portada** — Logo arriba, claim al centro, cliente + fecha al pie
2. **Resumen ejecutivo** — 1 página, lectura de 2 minutos
3. **Diagnóstico** — qué encontramos, evidencia
4. **Propuesta** — alcance detallado, fases, entregables
5. **Equipo y enfoque** — quién opera, cómo trabajamos
6. **Inversión** — claridad económica, sin trucos
7. **Casos / referencias** — opcional, según contexto
8. **Próximos pasos** — concreto, fechado

### Reglas
- Márgenes A4: 24mm top/lateral, 28mm inferior
- Cuerpo: Open Sans 11pt, interlineado 1.5
- Títulos: DM Sans 700
- Numeración de página discreta en pie
- Logo pequeño en cabecera de cada página (después de la portada)
- Sin fondos amarillos completos en ninguna página
- Tablas: bordes finos `#E5E5E5`, encabezado gris claro `#F5F5F5`

---

## Web · sitio soy-ia.com

### Hero
- Mensaje principal en DM Sans 800, 56-96 px
- Subtítulo en DM Sans 500, 20-24 px
- Un CTA principal en amarillo (`#FFC400` con texto negro)
- Fondo: blanco o foto editorial con overlay oscuro

### Componentes
- **Navegación:** sticky superior, fondo blanco u oscuro, altura ~72-80 px
- **Botones primarios:** fondo `#FFC400`, texto `#000000`, padding generoso, border-radius 4-8 px
- **Botones secundarios:** outline `#000000`, texto `#000000`, hover invierte
- **Cards:** fondo blanco, sombra suave (`0 4px 16px rgba(0,0,0,0.06)`), radius 8 px
- **Inputs:** border `#E5E5E5`, focus border `#000000`, padding `space.4`

### Responsive
- Breakpoints: 640px, 768px, 1024px, 1280px, 1536px
- Mobile-first
- Fonts fluidas con `clamp()` para hero/H1

---

## Firma de correo

```
[Logo SoyIA · 140-180 px ancho]

Nombre Apellido
Rol · SoyIA
Tel · WhatsApp
soy-ia.com  ·  @soyia
```

### Specs
- Logo: PNG transparente, 140-180 px ancho
- Texto: Arial / Helvetica 12-13 pt (compatibilidad correo)
- Color: grafito `#666666` para datos, negro `#000000` para nombre
- Sin gradientes ni imágenes pesadas

---

## Merch sobrio

Si se produce merch (camisas, tazas, libretas):

- **Solo isotipo** (no logo completo) en mayoría de casos
- Una sola tinta cuando sea posible (negro o blanco según base)
- Posición: pecho izquierdo (camisa), lateral discreto (taza), portada centrada (libreta)
- **Nunca** estampados gigantes en frente
- **Nunca** mezclar tipografía decorativa
- Materiales: tonos neutros (negro, blanco, grafito, hueso). El amarillo, si se usa, en pequeña proporción.

---

## Checklist por aplicación

Antes de exportar / publicar cualquier pieza:

- [ ] ¿Dimensiones correctas según canal?
- [ ] ¿Logo en versión adecuada al fondo?
- [ ] ¿Zona segura respetada (no hay texto crítico en bordes)?
- [ ] ¿Texto legible al tamaño mínimo en que se verá?
- [ ] ¿Contraste mínimo AA en toda la pieza?
- [ ] ¿Un solo foco visual?
- [ ] ¿Amarillo aparece como acento, no como protagonista?
- [ ] ¿Pasa el checklist de ADN (esencia.md)?
- [ ] ¿Pasa el checklist de voz (voz.md)?
