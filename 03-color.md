# 03 · Sistema de color

> **Cargar cuando:** se elige, aplica o audita cualquier color de marca.

---

## Paleta principal

| Token | Nombre | HEX | RGB | HSL | Rol |
|---|---|---|---|---|---|
| `color.accent.primary` | Amarillo SoyIA | `#FFC400` | `255, 196, 0` | `46°, 100%, 50%` | Acento único, llamadas visuales, foco |
| `color.neutral.black` | Negro absoluto | `#000000` | `0, 0, 0` | `0°, 0%, 0%` | Texto principal, mono, alto contraste |
| `color.neutral.white` | Blanco | `#FFFFFF` | `255, 255, 255` | `0°, 0%, 100%` | Fondo base, respiración, versión invertida |
| `color.neutral.graphite-medium` | Grafito medio | `#666666` | `102, 102, 102` | `0°, 0%, 40%` | "SOY" del logo, texto secundario |
| `color.neutral.graphite-deep` | Grafito profundo | `#232323` | `35, 35, 35` | `0°, 0%, 14%` | Fondos sobrios, overlays, piezas editoriales |

---

## Paleta de soporte (derivada — usar con criterio)

Tonalidades intermedias para UI, hover states, divisores, etc. No usar como protagonistas.

| Token | HEX | Uso |
|---|---|---|
| `color.neutral.gray-50` | `#FAFAFA` | Fondos muy sutiles, alternancia de filas |
| `color.neutral.gray-100` | `#F5F5F5` | Cards, bloques secundarios, divisores claros |
| `color.neutral.gray-200` | `#E5E5E5` | Bordes sutiles, separadores |
| `color.neutral.gray-400` | `#999999` | Texto deshabilitado, placeholders |
| `color.neutral.gray-700` | `#3A3A3A` | Texto inverso sobre claro, sobreposición media |
| `color.accent.primary-hover` | `#E6B000` | Estado hover del amarillo en UI |
| `color.accent.primary-soft` | `#FFF4CC` | Highlights muy suaves, fondos de chips |

---

## Estados semánticos (UI)

| Token | HEX | Uso |
|---|---|---|
| `color.semantic.success` | `#1F9D55` | OK, validado, en orden |
| `color.semantic.warning` | `#D97706` | Atención, pendiente |
| `color.semantic.error` | `#B91C1C` | Error, bloqueado |
| `color.semantic.info` | `#1F5FB8` | Información neutra |

> Estos colores **solo** existen para UI funcional (dashboards, formularios, estados de sistema). **Nunca** en piezas editoriales o de marketing — ahí solo viven los 5 colores principales.

---

## Proporciones recomendadas

Receta base por pieza editorial:

| Color | % visual aproximado |
|---|---|
| Blanco / claro | **60%** |
| Negro / grafito | **25%** |
| Amarillo `#FFC400` | **15%** |

**El amarillo nunca domina.** Es foco, no fondo. Si una pieza es 50% amarilla, está rota.

---

## Significado del color

| Color | Significado |
|---|---|
| Amarillo `#FFC400` | Claridad, energía, atención, decisión. Premium, visible, con carácter. **Nunca infantil.** |
| Negro `#000000` | Seriedad, criterio, estructura, peso visual. |
| Blanco `#FFFFFF` | Aire, orden, lectura, sofisticación. |
| Grafito `#666666` / `#232323` | Sobriedad operativa, contención, soporte. |

---

## Usos del amarillo (precisos)

✅ **Sí usar amarillo en:**
- Una palabra clave por pieza (no toda la frase)
- Botón principal (CTA único por vista)
- Línea o subrayado bajo dato relevante
- Highlight detrás de cifra o métrica
- Acento gráfico (punto, barra, separador)
- Isotipo del logo

❌ **No usar amarillo en:**
- Fondo de pieza completa
- Bloques de texto largo (ilegible)
- Más de un elemento prominente por pieza
- Decoración sin función
- Sobre amarillo (sin contraste)

---

## Reglas de contraste

| Combinación | Contraste | Uso |
|---|---|---|
| Negro `#000` sobre Blanco `#FFF` | AAA (21:1) | Default texto/fondo |
| Blanco `#FFF` sobre Negro `#000` | AAA (21:1) | Inverso, hero oscuro |
| Grafito `#232323` sobre Blanco | AAA (15.9:1) | Texto sobre fondo claro, alternativa al negro puro |
| Grafito medio `#666` sobre Blanco | AA (5.7:1) | Texto secundario únicamente |
| Negro `#000` sobre Amarillo `#FFC400` | AAA (13.6:1) | Texto sobre acento amarillo |
| Blanco sobre Amarillo `#FFC400` | ❌ NO (1.5:1) | **Nunca** — falla contraste |
| Amarillo `#FFC400` sobre Blanco | ❌ NO (1.5:1) | **Nunca** texto · solo elementos gráficos grandes |
| Amarillo `#FFC400` sobre Negro `#000` | AAA (13.6:1) | "IA" del logo, acentos sobre fondo oscuro |

**Regla operativa:** todo texto debe pasar **mínimo AA**. Para piezas de marca, apuntar a **AAA**.

---

## Combinaciones aprobadas por pieza

### Pieza clara (default)
- Fondo: `#FFFFFF`
- Texto principal: `#000000` o `#232323`
- Texto secundario: `#666666`
- Acento: `#FFC400`

### Pieza oscura (editorial / hero)
- Fondo: `#000000` o `#232323`
- Texto principal: `#FFFFFF`
- Texto secundario: `#E5E5E5` o blanco con opacidad 70%
- Acento: `#FFC400`

### Pieza de acento (uso muy puntual)
- Bloque amarillo `#FFC400` ocupando porción acotada
- Texto sobre amarillo: `#000000` siempre

---

## Antipatrones de color

| Antipatrón | Por qué |
|---|---|
| Amarillo sobre amarillo | Sin contraste, ilegible |
| Mezclar otros amarillos "parecidos" | Rompe consistencia, se vuelve genérico |
| Degradados arbitrarios con amarillo | Se siente startup/cyberpunk |
| Más de un color de acento por pieza | Rompe la regla de "un foco" |
| Fondos amarillos completos | El amarillo deja de dirigir y empieza a gritar |
| Grises medios sin contraste suficiente | Texto se pierde, baja accesibilidad |
| Negro al 100% en bloques enormes | Puede sentirse pesado · alternar con grafito profundo `#232323` |
