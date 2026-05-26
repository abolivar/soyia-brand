# 06 · Imaginería · fotografía y recursos gráficos

> **Cargar cuando:** se elige, busca o genera cualquier imagen, ilustración o recurso gráfico.

---

## Lo que la imagen debe transmitir

| Atributo | Cómo se ve |
|---|---|
| Criterio | Personas pensando, decisiones, evaluación |
| Operación | Equipos trabajando con intención, procesos reales |
| Tecnología útil | Interfaces limpias, pantallas en uso real (no flotantes) |
| Negocio real | Reuniones, oficinas, productos tangibles |
| Modernidad sobria | Estética actual sin "futurismo" forzado |
| Humanidad aplicada | Personas con rostro, contexto, escala humana |

---

## Estilo fotográfico

### ✅ Sí — imágenes que sí
- Personas trabajando con intención (no posando)
- Escenas de negocio reales (oficinas, mesas, ambientes profesionales)
- Interfaces limpias (capturas, mockups con jerarquía clara)
- Retratos con carácter (mirada presente, no de stock)
- Texturas suaves (papel, concreto fino, madera mate)
- Fondos editoriales (oscuros, neutros, con profundidad controlada)
- Composiciones con luz natural o controlada (sombras suaves, no duras)
- Recortes amplios (espacio para respirar texto encima)
- Color desaturado o tratamiento sobrio (no pop)

### ❌ No — imágenes que no
- Robots, humanoides, brazos mecánicos
- Hologramas, cerebros azules 3D
- Manos tocando pantallas flotantes
- Exceso de neón, cyber, "Matrix"
- Stock corporativo falso (sonrisas exageradas, pulgares arriba)
- "Futuro" de banco de imágenes 2017 (líneas azules conectadas, globo terráqueo)
- Imágenes con marca de agua de Getty / Shutterstock visible
- Personas mirando directo a cámara con sonrisa falsa
- Saturación excesiva, filtros HDR
- Composiciones cliché ("hombre de traje con bombilla")

---

## Tratamiento de imágenes

Todas las imágenes en piezas de SoyIA deben pasar por al menos uno de estos tratamientos para integrarse al sistema visual:

### Tratamiento 1 · Overlay editorial
- Imagen + overlay oscuro (`#000000` con opacidad 40-70%)
- Texto blanco encima con jerarquía clara
- Permite tipografía contundente sobre cualquier foto

### Tratamiento 2 · Recorte arquitectónico
- Imagen contenida en un rectángulo / cuadrado claro
- Sin esquinas redondeadas pronunciadas (radio 0-8 px)
- Sin sombra dramática

### Tratamiento 3 · Desaturación parcial
- Reducir saturación general 20-40%
- Mantener tono natural, eliminar excesos cromáticos
- Cuidado especial: que la imagen no compita con el amarillo de marca

### Tratamiento 4 · Negro & blanco editorial
- Conversión a B&N para retratos o piezas serias
- Contraste medio-alto, sin "drama"
- Acento amarillo de la composición destaca aún más

**Evitar:** filtros estéticos extremos, viñeteados pronunciados, grano excesivo (salvo intención editorial muy puntual).

---

## Recursos gráficos válidos

Elementos que extienden el sistema visual sin romperlo:

| Recurso | Uso |
|---|---|
| **Círculo del isotipo como módulo** | Como bullet, sello, contenedor circular para cifras |
| **Líneas limpias** | Divisores, subrayados, conectores entre pasos (1-2 px grafito) |
| **Línea amarilla** | Acento bajo cifra o palabra clave (2-4 px) |
| **Bloques de color sólidos** | Contenedores de claim, secciones de slide |
| **Recortes amplios** | Imágenes a sangre con respiración tipográfica |
| **Patrones discretos derivados del circuito** | Marca de agua sutil, fondo editorial (opacidad 4-8%) |
| **Símbolo cerebro/circuito aislado** | Como sello editorial en cierre de pieza |
| **Numeración ordinal grande** (01, 02, 03) | DM Sans 700-800, tamaño hero, como ancla visual de procesos |

---

## Iconografía

### Estilo
- **Trazo (outline)** preferido sobre relleno
- Grosor de trazo: **1.5-2 px** (escala 24×24)
- Esquinas: **redondeadas suaves** (radius 1-2 px en stroke linecap)
- Color: grafito profundo `#232323` o blanco según fondo
- Acento amarillo: **solo en uno o dos íconos clave por pieza**

### Familias recomendadas (open source, coherentes con DM Sans)
1. **Lucide Icons** (`lucide.dev`) — primera opción, set completo, estilo limpio
2. **Phosphor Icons** (`phosphoricons.com`) — alternativa, versiones weight `regular` o `light`
3. **Tabler Icons** (`tabler.io/icons`) — backup, muy técnico

### ❌ Evitar
- Íconos rellenos coloridos tipo Material Design
- Emoji como íconos en piezas de marca (sí permitido en captions casuales de redes)
- Sets que mezclan estilos (outline + filled + colored)
- Íconos hiperdetallados o "skeumórficos"

### Tamaños operativos
| Contexto | Tamaño px |
|---|---|
| Inline con texto | 16-18 |
| Botón | 18-20 |
| Card / bullet | 24-32 |
| Hero icon | 48-72 |

---

## Mockups e interfaces

Cuando se muestren productos digitales o capturas (SoyCRM, dashboards, conversaciones de agentes):

- Marco de dispositivo **simplificado** (sin "device frame" hiperrealista)
- Sombras suaves (`box-shadow: 0 8px 32px rgba(0,0,0,0.12)`), nunca dramáticas
- Capturas reales o **mockups limpios**, jamás "lorem ipsum" visible
- Interfaces alineadas al sistema cromático de SoyIA siempre que sea posible

---

## Antipatrones de imaginería

| Antipatrón | Por qué |
|---|---|
| Stock de "AI" con redes neuronales azules | Cliché tech, contradice el ADN |
| Personas con sonrisas exageradas mirando cámara | Estética stock corporativo |
| Imágenes saturadas sin tratamiento | Rompe paleta, compite con amarillo |
| Múltiples íconos coloridos por pieza | Caos visual |
| Fotos con marca de agua visible | Falta de criterio profesional |
| Render 3D de cerebros / chips / robots | Contradice "humano + tecnología sobria" |
| Collage estilo Canva con 5 imágenes en una | Recargado, sin jerarquía |

---

## Checklist rápida antes de usar una imagen

- [ ] ¿Aporta significado o solo decora? Si decora → fuera.
- [ ] ¿Se siente real (operación, criterio, humanidad) o stock?
- [ ] ¿El tratamiento la integra a la paleta de SoyIA?
- [ ] ¿Compite con el amarillo de la pieza? Si sí → tratar o cambiar.
- [ ] ¿Hay espacio respirado para que el texto se sostenga?
- [ ] ¿Pasaría el "test de la cucarita"? (¿esto se ve como SoyIA, o como cualquier marca?)
