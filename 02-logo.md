# 02 · Sistema de logo

> **Cargar cuando:** se aplica, posiciona, escala o adapta el logo en cualquier pieza.

---

## Anatomía

El logotipo de SoyIA tiene 3 componentes:

```
[ SOY ] [ isotipo circular ] [ IA ]
  texto      cerebro+circuito    texto
```

- **SOY** → identidad, presencia, postura
- **Isotipo** → núcleo visual; cerebro humano + circuito
- **IA** → territorio de la marca; protagonismo visual

---

## Versiones aprobadas

| Versión | Composición | Uso | Archivo SVG | Archivo PNG (fallback) |
|---|---|---|---|---|
| **Principal** | SOY grafito `#666666` · isotipo amarillo `#FFC400` · IA amarillo `#FFC400` · fondo claro | Fondos blancos / muy claros (default) | `assets/logo-fondo-claro.svg` | `assets/logo-fondo-claro.png` |
| **Invertida** | SOY blanco · isotipo amarillo · IA amarillo · fondo oscuro | Fondos negros, grafito profundo, foto oscura con contraste | `assets/logo-fondo-oscuro.svg` | `assets/logo-fondo-oscuro.png` |
| **Monocromática negra** | Logo completo en `#000000` | Una tinta, documentos legales, impresión sobria | `assets/logo-mono-negro.svg` | derivar |
| **Monocromática blanca** | Logo completo en `#FFFFFF` | Sobre fotografía oscura, troqueles, una tinta | derivar | derivar |
| **Isotipo solo** | Solo el círculo amarillo con cerebro/circuito | Favicon, avatar, sello, marca de agua, espacios pequeños | derivar | derivar |

> **Default operativo:** SVG. PNG solo como fallback en canales que no aceptan vectorial (algunas redes sociales, email signatures en clientes legacy, exports raster forzados).

---

## Jerarquía de uso

| Prioridad | Versión | Cuándo |
|---|---|---|
| Alta | Logotipo completo | Default. Construye reconocimiento. |
| Media | Isotipo solo | Espacios donde no cabe el completo o ya hay reconocimiento. |
| Controlada | Monocromática | Cuando el contexto exige una tinta o sobriedad extrema. |

**Regla:** primero se construye reconocimiento con el logo completo. La simplificación a isotipo se gana, no se asume.

---

## Área de seguridad

Margen libre alrededor del logo equivalente al **ancho del trazo vertical de la "I"** (en "IA").

```
        ┌─ X ─┐
   X   ┌───────────┐   X
       │           │
       │   LOGO    │
       │           │
   X   └───────────┘   X
        └─ X ─┘

X = ancho del trazo vertical de la "I"
```

**Dentro del área de seguridad NO puede haber:**
- otros textos
- bordes
- botones
- otras marcas
- fotos complejas
- íconos

---

## Tamaño mínimo

### Digital
| Elemento | Ancho mínimo |
|---|---|
| Logo completo | **140 px** |
| Isotipo solo | **32 px** |

### Impreso
| Elemento | Ancho mínimo |
|---|---|
| Logo completo | **30 mm** |
| Isotipo solo | **10 mm** |

Por debajo, el detalle del cerebro/circuito se pierde y el símbolo se vuelve un adorno raro.

---

## Fondos permitidos

### ✅ Sí
- Blanco (`#FFFFFF`)
- Negro (`#000000`)
- Gris muy claro (`#F5F5F5` aprox.)
- Grafito profundo (`#232323`)
- Fotografía con overlay y contraste controlado

### ❌ No
- Fondos amarillos detrás de logo amarillo
- Fotografías saturadas sin bloque de contención
- Texturas ruidosas detrás del isotipo
- Fondos con contraste medio donde el gris se pierda
- Degradados arbitrarios
- Fondos con elementos competiendo por atención

---

## Reglas duras (no negociables)

| ❌ Nunca | ✅ Siempre |
|---|---|
| Deformar el logo | Mantener proporciones originales |
| Rotarlo o inclinarlo | Orientación horizontal estándar |
| Agregar sombras, glow, contornos | Logo plano, sin efectos |
| Cambiar el grosor de líneas del isotipo | Trazo original conservado |
| Usar otros amarillos "parecidos" | Solo `#FFC400` |
| Mezclarlo con degradados | Color sólido |
| Encerrarlo en cajas innecesarias | Aire alrededor |
| Recolorear partes individuales | Versiones oficiales únicamente |
| Usarlo sobre fondo de bajo contraste | Verificar contraste antes de aplicar |

---

## Aplicaciones rápidas

| Aplicación | Versión a usar |
|---|---|
| Favicon | Isotipo solo |
| Avatar redes (perfil) | Isotipo solo (sobre fondo de marca) |
| Header sitio web | Logo completo (fondo claro u oscuro según diseño) |
| Slide de portada deck | Logo completo |
| Slide de cierre deck | Isotipo solo o logo completo |
| Firma de correo | Logo completo, mínimo 140 px |
| Marca de agua sutil | Isotipo en opacidad 8-15% |
| Watermark video | Isotipo en esquina, opacidad controlada |
| Merch (camisa, taza) | Isotipo solo o logo completo según superficie |

---

## Trabajo con SVG (formato vectorial preferido)

### Por qué SVG primero

- **Escalado infinito** sin pérdida — el logo se ve nítido en favicon 32px o en valla 3m
- **Peso optimizado** (~65 KB por archivo, incluye isotipo embebido)
- **Manipulación CSS** del texto SOY/IA: cambio de color sin re-exportar
- **Animable**: paths se pueden animar con CSS o JS si se requiere
- **Accesible**: el SVG puede embeber `<title>` y `<desc>` para lectores de pantalla

### Estructura interna (referencia)

Los SVG entregados se componen de:
- **Texto vectorial puro** (`<path>`) para "SOY" e "IA" → recoloreable vía CSS
- **Bitmap embebido** (`<image>` en base64) para el isotipo cerebro/circuito → **no** recoloreable vía CSS

> **Consecuencia operativa:** si Claude Design necesita una variante con isotipo en otro color (ej. azul corporativo de un cliente, gris para una versión hover), debe partir de los SVG fuente, no derivarla con CSS.

### Recoloreo del texto SOY/IA en código

Cuando se inline el SVG en HTML o React, los paths se pueden ajustar vía `fill`:

```html
<!-- Cargado inline, los path heredan currentColor si están sin fill explícito -->
<svg class="logo" viewBox="0 0 ...">
  <path d="..." />  <!-- SOY -->
  <image href="data:image/png..." />  <!-- isotipo -->
  <path d="..." />  <!-- IA -->
</svg>

<style>
  .logo path { fill: var(--color-text-primary); }
  /* o usar currentColor si el SVG está preparado */
  .logo { color: #232323; }
</style>
```

> **Nota:** los SVG fuente entregados tienen `fill` explícito en los paths (grafito `#666666` o blanco `#FFFFFF` o negro `#000000` según versión). Para usar `currentColor`, Claude Design debe procesar el SVG y reemplazar los `fill` por `currentColor` o sobreescribir vía CSS más específica.

### Cuándo usar SVG vs PNG

| Contexto | Formato |
|---|---|
| Sitio web (`soy-ia.com`) | **SVG** inline o `<img>` |
| Deck PPTX | PNG (pptxgenjs es más confiable con raster) |
| PDF de propuesta | **SVG** o PNG alta resolución |
| Instagram carrusel (export final) | PNG renderizado |
| Email signature | PNG (mejor compatibilidad cross-cliente) |
| Favicon | **SVG** (con fallback `.ico`) |
| Documento Word / DOCX | PNG |
| Animación / motion | **SVG** (Lottie si es necesario) |

### Reglas duras adicionales con SVG

| ❌ Nunca | ✅ Siempre |
|---|---|
| Editar los paths del SVG fuente para deformar letras | Usar el SVG como llega; si requiere cambio, derivar variante oficial |
| Aplicar `filter: hue-rotate()` para cambiar el amarillo del isotipo | Usar la versión oficial correspondiente |
| Aplicar `filter: invert()` como atajo de versión oscura | Usar `logo-fondo-oscuro.svg` directamente |
| Comprimir el SVG con herramientas agresivas que eliminen `viewBox` | Mantener `viewBox` intacto |
| Convertir el bitmap interno a un SVG trazado de baja calidad | Si se requiere isotipo vectorial puro, encargar versión oficial |

---

## Construcción del isotipo (referencia para Claude Design)

- Círculo perfecto de fondo amarillo `#FFC400`
- Dentro: ilustración de cerebro (lado izq) + circuito electrónico (lado der)
- Trazo del cerebro y circuito en grafito oscuro (`#232323` o `#000000`) sobre fondo claro
- En versión sobre fondo oscuro: el trazo interior puede ser blanco (`#FFFFFF`) para preservar contraste — ver `assets/logo-fondo-oscuro.png`
- Las dos mitades (cerebro y circuito) deben sentirse **del mismo peso visual** — no domina ninguna
