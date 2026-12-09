# Documento de Prompts (Bitácora de uso de IA)

Declaro el uso de Inteligencia Artificial (Gemini, versión gratuita) en esta prueba técnica como asistente puntual durante el desarrollo del proyecto **Valhalla**, manteniendo el criterio propio y la autoría de las decisiones finales.

---

## Prompt 1

- **Objetivo:** Entender cómo integrar y aplicar en un proyecto web los tokens obligatorios del sistema de diseño (colores, tipografía Inter y radios de borde).
- **Prompt exacto:**
  > Tengo el siguiente sistema de tokens ¿Como debo usarlo en mi proyecto?
- **Técnica aplicada:** Tarea directa sin rol ni restricciones previas (en el primer envío faltó adjuntar la imagen y luego se adjuntó `image_fc6194.png`).
- **Resumen de lo que respondió la IA:** Explicó cómo cargar la fuente Inter (pesos 400, 500, 600 y 700) desde Google Fonts, cómo definir las variables en `:root`, una tabla de asignación por rol (`--color-bg`, `--color-surface`, `--color-accent`, `--color-error`, radios de píldora y tarjeta) y un ejemplo de clases CSS.
- **Qué conservé o cambié y por qué:** Conservé la idea de centralizar los tokens en `:root` con `var(--...)` para evitar valores fijos repetidos, pero adapté los nombres de clases y el enfoque para ajustarme a las reglas del enunciado (CSS vanilla propio, nombres en inglés y sin dependencias innecesarias).

---

## Prompt 2

- **Objetivo:** Definir cómo iniciar el maquetado CSS con enfoque *mobile-first* a partir de la estructura HTML ya armada y las reglas del documento de la prueba técnica.
- **Prompt exacto:**
  > Eres un desarrollador frontend senior. Ya tengo la estructura html ¿Como empiezo a darle estilo movile first? *(con `Prueba Tecnica.pdf` adjunto)*
- **Técnica aplicada:** Rol (desarrollador frontend senior), contexto (estructura HTML existente y PDF de la prueba técnica) y tarea (cómo iniciar el estilo *mobile-first*).
- **Resumen de lo que respondió la IA:** Propuso empezar por los tokens y un reset accesible con `:focus-visible`, definir `.container` y ritmo vertical para pantallas pequeñas (`320px`–`375px`), resolver componentes clave sin JavaScript (`<details>`/`<summary>`, formularios apilados, `scroll-snap` horizontal en testimonios) y luego escalar con media queries `min-width`.
- **Qué conservé o cambié y por qué:** Conservé la estrategia de construir primero el flujo en una columna para móvil y dejar los `min-width` para después; decidí ir paso a paso y revisar primero la corrección semántica del HTML antes de aplicar todo el CSS.

---

## Prompt 3

- **Objetivo:** Obtener una versión corregida y válida de `index.html` alineada con HTML5 semántico, accesibilidad, textos oficiales y la restricción de cero JavaScript.
- **Prompt exacto:**
  > dame la versión corregida de mi html
- **Técnica aplicada:** Tarea directa apoyada en el contexto previo de la conversación, el HTML inicial y los requisitos del PDF.
- **Resumen de lo que respondió la IA:** Entregó un `index.html` en español (`lang="es"`) con secciones identificadas (`#home`, `#about`, `#services`, `#faq`, `#testimonials`), etiquetas `for`/`id` en los formularios, `<details>`/`<summary>` para menú móvil y preguntas frecuentes, indicadores `#testimonial-1` a `#testimonial-3` y sin enlaces anidados dentro de botones.
- **Qué conservé o cambié y por qué:** Conservé la estructura semántica, los IDs internos y la eliminación de `<button><a>`, pero revisé de forma crítica los detalles pendientes del enunciado (como incluir el enlace a `#pricing` si se aborda el Plus A y verificar cómo se presentan visualmente las preguntas y testimonios frente al diseño de referencia).

---

## Prompt 4

- **Objetivo:** Verificar si un fragmento de `css/styles.css` con secciones comentadas tenía errores antes de probarlo en vista móvil.
- **Prompt exacto:**
  > ¿Hay algún error /* ========================================================================== TOKENS (Design system variables & layout metrics) ... */
- **Técnica aplicada:** Tarea de revisión/auditoría sobre un bloque de código concreto.
- **Resumen de lo que respondió la IA:** Indicó que la sintaxis de las reglas presentes era válida, pero señaló que el bloque estaba cortado al final con un signo `?` sobrante y sin las reglas de cierre/media queries que faltaban en ese pegado.
- **Qué conservé o cambié y por qué:** Eliminé el `?` final y mantuve el CSS enfocado primero en la capa móvil sin media queries hasta validar bien el comportamiento en `320px` y `375px`.

---

## Reflexión final: ¿en qué momento la IA dio algo incorrecto o incompleto y cómo lo detecté?

- **Situación:** .
