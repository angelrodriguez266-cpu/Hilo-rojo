# AI Memory — El Hilo Rojo del Destino

Documento de memoria técnica y contextual del proyecto **El Hilo Rojo del Destino**, creado para conservar decisiones de diseño, arquitectura, física, personalización y despliegue para futuras sesiones.

---

## 1. Resumen del Proyecto
- **Tipo:** Aplicación web interactiva de una sola página (*single-file HTML* con CSS y JS integrados, sin dependencias externas pesadas).
- **Inspiración:** Leyenda del *"Hilo Rojo del Destino"*, diseñada como una dedicatoria interactiva manipulable tanto en móvil como en escritorio.
- **Archivo principal:** `index.html`
- **Repositorio GitHub:** `https://github.com/angelrodriguez266-cpu/Hilo-rojo.git` (rama `main`)
- **Despliegue objetivo:** Vercel (sitio estático puro, Framework Preset: `Other`, sin comando de build).

---

## 2. Estética y Tipografía
- **Fondo:** Degradado oscuro profundo (`#09050d` a `#160b1c`) con viñeta atmosférica y partículas flotantes tenues (polvo de estrellas / luciérnagas en carmesí y dorado cálido).
- **Tipografías (Google Fonts):**
  - *Cormorant Garamond*: títulos, frases narrativas durante la interacción y firma.
  - *Lora*: cuerpo de la carta extensa (lectura cómoda con `line-height: 1.8`).
  - *Plus Jakarta Sans*: micro-instrucciones y botones discretos.
- **El Hilo Rojo:** Renderizado en `<canvas>` a pantalla completa con curvas Bézier cuadráticas, resplandor dinámico (`shadowBlur`), núcleo interior sedoso y grosor/intensidad de color variables según la tensión real de cada segmento. El color se deriva dinámicamente de `CONFIG.colorHilo` (`#ff1e42`).

---

## 3. Física 2D y Reglas de Interacción
- **Regla estricta de control manual:** El hilo **no se mueve en piloto automático**. En reposo descansa bajo gravedad suave (`GRAVITY = 0.24`) y responde únicamente en tiempo real (60 Hz de paso fijo) a las coordenadas `(x, y)` del puntero o dedo.
- **Eventos unificados:** `pointerdown`, `pointermove`, `pointerup`, `pointercancel` con `setPointerCapture` y `touch-action: none` en CSS para evitar scroll o *pull-to-refresh* en móvil.
- **Simulación Verlet (`NODE_COUNT = 57`):**
  - Anclajes eternos en los nodos `0` y `56` (puntos luminosos en ambos extremos que jamás se sueltan).
  - 18 iteraciones bidireccionales de restricciones elásticas: permite estirar el hilo hasta los bordes (con micro-vibración perpendicular e intensificación de brillo) sin romperse nunca.
  - Baja resistencia a la compresión + suavizado ligero de curvatura para formar bucles y ondas orgánicas al mover el puntero en círculos.
  - Rebote elástico suave con amortiguación sedosa (`BASE_DAMPING = 0.968`) al soltar.
- **Compatibilidad HiDPI / Retina:** Escalado dinámico con `window.devicePixelRatio` (limitado a `2` para garantizar 60 FPS fluidos en pantallas móviles 3x) y helper `roundedRectPath` compatible con navegadores antiguos.

---

## 4. Progresión Narrativa (Fases)
1. **Fase 1 (Exploración — 0% a 100%):**
   - Muestra `CONFIG.tituloInicial` en la parte superior y la micro-indicación *"Toca y estira el hilo"* junto a un filamento minimalista de progreso en la parte inferior.
   - En el nodo central (`CENTER_INDEX = 28`) cuelga un pergamino enrollado con lazo rojo y sello de lacre que sigue la física y el ángulo local del hilo.
   - Al arrastrar y estirar el hilo se emiten chispas doradas/carmesí y aparecen progresivamente las 3 frases de `CONFIG.frasesDuranteInteraccion` al alcanzar **30%**, **60%** y **90%**.
2. **Fase 2 (El Nudo / Pergamino — 100%):**
   - El hilo converge suavemente hacia el centro formando un lazo infinito (curva lemniscata continua con entradas/salidas Bézier cúbicas tangentes) alrededor del pergamino.
   - Se habilita el botón en una sola línea *"Abrir pergamino"* y una zona táctil sobre el sello central.
3. **Fase 3 (Dedicatoria):**
   - Se despliega una tarjeta translúcida estilo *glassmorphism* oscuro (`max-height: 78vh`, `overflow-y: auto`, scrollbar minimalista, `scrollTop = 0` al abrir).
   - `CONFIG.cartaMensaje` se divide automáticamente por párrafos (`\n\n`) y cada uno se renderiza como un `<p>` independiente con aparición escalonada suave.
   - Al final se muestra `CONFIG.firma` destacada (con soporte `white-space: pre-line`) y dos botones discretos: **Jugar con el hilo** y **Reiniciar**.
4. **Fase 4 (Juego libre):**
   - Al pulsar **Jugar con el hilo**, la tarjeta se oculta, el lazo se desata con rebote suave y el usuario puede manipular libremente el hilo, con una barra discreta inferior para **Leer dedicatoria** o **Reiniciar**.

---

## 5. Personalización (`const CONFIG`)
Al inicio del `<script>` en `index.html` se encuentra `const CONFIG` con las siguientes claves:
- `colorHilo`: Hexadecimal principal del hilo (adapta automáticamente brillos, lacre y acentos CSS).
- `tituloInicial`: Texto flotante inicial en Fase 1.
- `frasesDuranteInteraccion`: Array de 3 frases que aparecen al 30%, 60% y 90%.
- `cartaTitulo`: Encabezado de la dedicatoria.
- `cartaMensaje`: Cuerpo de la carta en *template literal* (backticks) respetando saltos de línea y párrafos (`\n\n`).
- `firma`: Firma final en *template literal*.

---

## 6. Historial de Cambios y Verificación
1. **Creación inicial:** Implementación completa de `index.html` con motor Verlet, renderizado Bézier, partículas, pergamino central, lazo infinito en Fase 2 y tarjeta *glassmorphism* en Fase 3.
2. **Pulido visual tras QA en navegador:**
   - Se añadió `white-space: nowrap` al botón *"Abrir pergamino"* para evitar saltos de línea en pantallas angostas.
   - Se ajustó la tipografía y espaciado de la tarjeta para lectura cómoda.
3. **Actualización de textos literales y carta extensa:**
   - Se integró el objeto `CONFIG` definitivo con la dedicatoria personal completa.
   - Se incorporó la fuente *Lora*, el renderizado en múltiples bloques `<p>` (`41` párrafos verificados), `max-height: 78vh` con scrollbar minimalista y los umbrales exactos del 30%, 60% y 90%.
   - Verificado en navegador sin errores de consola ni de red (HTTP 200 en todos los recursos).
4. **Control de versiones y GitHub:**
   - Inicialización del repositorio local en rama `main` (`a421e30`).
   - Vinculación con `origin` (`https://github.com/angelrodriguez266-cpu/Hilo-rojo.git`) y `git push -u origin main` completado.
   - Creación y subida de este archivo `AI_MEMORY.md`.
