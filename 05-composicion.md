# 05 · Composición y layout

> **Cargar cuando:** se diagrama cualquier pieza (slide, carrusel, banner, PDF, web).

---

## Filosofía compositiva

**Mucho aire + un mensaje fuerte + contraste limpio + un solo foco.**

Toda pieza de SoyIA debe poder describirse en una sola frase:
> *"Lo que esta pieza dice es __________."*

Si la frase necesita "y" o "además", la pieza tiene dos ideas → dividir.

---

## Sistema de espaciado (base 4 px)

| Token | px | Uso típico |
|---|---|---|
| `space.0` | 0 | Sin espacio |
| `space.1` | 4 | Espaciados internos mínimos, iconos |
| `space.2` | 8 | Padding compacto en chips, badges |
| `space.3` | 12 | Padding en botones pequeños |
| `space.4` | 16 | Padding default, separación entre elementos cercanos |
| `space.5` | 20 | Separación media |
| `space.6` | 24 | Padding en cards, separación entre bloques |
| `space.8` | 32 | Separación de secciones cortas |
| `space.10` | 40 | Padding en contenedores grandes |
| `space.12` | 48 | Separación de secciones |
| `space.16` | 64 | Márgenes de sección amplios |
| `space.20` | 80 | Hero, separación generosa |
| `space.24` | 96 | Padding hero, márgenes editoriales |
| `space.32` | 128 | Separación entre bloques de página completa |

**Regla operativa:** preferir múltiplos de 8 para layout principal; 4 para ajustes finos.

---

## Radios (border-radius)

| Token | px | Uso |
|---|---|---|
| `radius.none` | 0 | Bloques arquitectónicos, secciones editoriales (default SoyIA) |
| `radius.sm` | 4 | Inputs, chips |
| `radius.md` | 8 | Cards, botones |
| `radius.lg` | 16 | Modales, contenedores destacados |
| `radius.xl` | 24 | Heros con cards flotantes |
| `radius.full` | 9999 | Avatares, pills, isotipo |

**Default SoyIA:** `radius.none` o `radius.sm`. La marca es **arquitectónica**, no juguetona. Esquinas suavemente redondeadas (4-8 px) están bien; bordes muy redondeados se sienten "startupera".

---

## Grilla

### Web / responsive
- **Desktop:** 12 columnas, gutter 24 px, max-width contenedor 1280-1440 px
- **Tablet:** 8 columnas, gutter 16 px
- **Mobile:** 4 columnas, gutter 12-16 px
- Márgenes externos: **24-48 px** (mobile-desktop)

### Slide deck (1920×1080)
- Márgenes externos: **80 px** (top/bottom) · **96-120 px** (left/right)
- Zona segura de contenido: **1680-1728 px** ancho
- Grilla interna: **12 columnas**, gutter 24 px

### Instagram Carrusel (1080×1440)
- **Lienzo total:** 1080 × 1440 px
- **Zona segura general:** X 0-1080, Y 45-1395
- **Zona crítica** (texto, logo, CTA): **X 72-1008, Y 120-1320**
- Bordes (Y 0-120 y Y 1320-1440): **solo** atmósfera, color, blur — sin contenido crítico
- Padding interno mínimo entre elementos: 32 px

### Documento PDF (A4 — 210×297 mm)
- Márgenes: **24 mm** (top/left/right) · **28 mm** (bottom)
- Ancho útil: **162 mm**
- Espacio para folio/footer: **16 mm**

---

## Reglas de composición

### Una idea por pieza
- **Una** idea principal
- **Un** foco visual (atrae la mirada primero)
- **Una** decisión de color de acento
- **Un** call-to-action si aplica

### Aire generoso
- Márgenes externos amplios
- Padding interno respirado
- Sin elementos pegados a los bordes
- Si la pieza se siente apretada → quitar elementos, no encoger

### Jerarquía visual (orden de lectura)
1. **Foco principal** (claim, cifra, imagen-ancla)
2. **Apoyo** (subtítulo, contexto)
3. **Cuerpo / detalle**
4. **CTA / referencia**
5. **Logo / footer**

La mirada debe poder seguir esta secuencia **sin instrucción**.

### Contraste limpio
- Texto sobre fondo: contraste mínimo AA (idealmente AAA)
- Si una zona compite con otra → reducir una
- Amarillo `#FFC400` actúa como **señalizador**, no como decoración

### Alineación
- Default: **alineación a la izquierda** (mayor parte de piezas)
- Centrada: solo en heros muy específicos (portadas, claims simétricos)
- Justificada: **nunca** en piezas digitales (genera ríos)
- Alineación derecha: solo footers, metadata, fechas

---

## Estructura recomendada por tipo de pieza

### Carrusel IG (10 slides · narrativa SoyIA)
| # | Slide | Función |
|---|---|---|
| 1 | Golpe | Claim provocador, hook |
| 2 | Síntoma | Lo que el lector reconoce en su realidad |
| 3 | Costo | Lo que esto le está costando |
| 4 | Reencuadre | Cambio de perspectiva |
| 5 | Mapa | Visualización del nuevo enfoque |
| 6 | Principio 1 | Primer principio aplicable |
| 7 | Principio 2 | Segundo principio aplicable |
| 8 | Principio 3 | Tercer principio aplicable |
| 9 | Aplicación | Cómo se ve esto operando |
| 10 | CTA | Llamado a la acción / siguiente paso |

### Slide deck (estructura modular)
- Portada (claim + isotipo)
- Contexto / síntoma
- Tesis / propuesta
- Cómo funciona (proceso)
- Casos / evidencia
- Cierre (CTA)

### Documento / Propuesta PDF
- Portada con claim + logo + cliente + fecha
- Resumen ejecutivo (1 página)
- Diagnóstico
- Propuesta detallada
- Inversión / alcance
- Cierre / siguiente paso

---

## Patrones visuales recurrentes

### Bloque de cita / claim
```
┌──────────────────────────────────┐
│                                  │
│   CLAIM EN DM SANS 700/800       │
│   alineado a la izquierda        │
│   con MUCHO aire                 │
│                                  │
│   — atribución opcional          │
│                                  │
└──────────────────────────────────┘
fondo: #FFFFFF o #000000
acento: una palabra en #FFC400
```

### Bloque de cifra-dato
```
┌──────────────────────────────────┐
│                                  │
│   78%                            │
│   ▬▬▬▬ (línea amarilla)          │
│   etiqueta descriptiva           │
│   fuente: NAR 2024               │
│                                  │
└──────────────────────────────────┘
```

### Bloque de proceso (3 pasos)
```
01 ─────────  02 ─────────  03
Criterio     Proceso       Herramienta
descripción  descripción   descripción
```

### Bloque de cierre / CTA
```
┌──────────────────────────────────┐
│                                  │
│   Pregunta o claim de cierre     │
│                                  │
│   [ Botón CTA #FFC400 ]          │
│                                  │
│              logo / web          │
└──────────────────────────────────┘
```

---

## Ritmo visual (cadencia entre slides/secciones)

Una secuencia que solo usa fondo blanco se vuelve plana. Una que alterna sin criterio se vuelve ansiosa. **Ritmo correcto:**

- Mayoría de slides: fondo claro (blanco / gris muy claro)
- 1-2 slides clave en fondo oscuro (`#000` o `#232323`) para **subrayar** un momento
- 0-1 slide en fondo amarillo `#FFC400` (opcional, máximo uno en toda la secuencia, para CTA o claim potente)

---

## Antipatrones compositivos

| Antipatrón | Por qué |
|---|---|
| Texto pegado al borde | Falta aire, se siente atropellado |
| Múltiples focos compitiendo | Rompe jerarquía, lector no sabe qué mirar |
| Más de un color de acento | Diluye el amarillo |
| Decoración sin función | Rompe la regla "menos adorno, más criterio" |
| Bloques de texto largos sin pausa | Lector se pierde |
| Mezclar 4+ alineaciones distintas | Caos visual |
| Cajas / contornos innecesarios | Recarga la pieza, no aporta jerarquía |
| Sombras y glow | Estética startup, rompe sobriedad |
