# Valhalla — Auditoría de calidad y seguridad de software

* **Autor:** Juan Esteban Osorio Aristizabal
* **Clan:** van Rossum
* **Cohorte:** cohorte 8

---

## Enlaces del proyecto

* **Repositorio:** `https://github.com/JuanOsorioa/valhalla-landing-Juan-Osorio`
* **Sitio publicado:** `https://juanosorioa.github.io/valhalla-landing-Juan-Osorio/`

---

## Decisiones técnicas

1. **Menú y preguntas frecuentes sin JavaScript con `<details>` y `<summary>`:** Elegí `<details>` y `<summary>` para el menú desplegable móvil y las preguntas frecuentes porque permiten abrir y cerrar contenido de forma nativa, accesible por teclado y sin una sola línea de JavaScript. En pantallas desde `768px`, ajusté el CSS para que la lista de navegación se muestre en fila sin obligar a abrir el acordeón.
2. **Flexbox para el flujo móvil y carrusel con `scroll-snap`, y CSS Grid en escritorio:** Estructuré la base móvil en una columna con Flexbox (`flex-direction: column`), formularios apilados y un carrusel horizontal con `overflow-x: auto` y `scroll-snap-type: x mandatory` para los testimonios enlazados a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`. A partir de `1024px`, apliqué CSS Grid (`grid-template-columns: repeat(2, minmax(0, 1fr))`) en las secciones de dos columnas para aprovechar el ancho de pantalla con orden limpio.
3. **Tokens semánticos en `:root` y enfoque *mobile-first*:** Centralicé los colores (`#0D121C`, `#1C2333`, `#1E293B`, `#D6F98A`, `#FF6B6B`), la tipografía `Inter`, los radios (`999px` para píldoras y `24px` para tarjetas) y el espaciado en variables CSS dentro de `:root`. Partí siempre de estilos base sin media queries para móvil y luego escalé progresivamente.

---

## Plus realizados

Plus B (Bitácora de uso de IA):** Sí, documentado en `PROMPTS.md`.

---

## Declaración de uso de IA

* **¿Se usó IA?** Sí, se utilizó Gemini (versión gratuita) como apoyo puntual durante el desarrollo.
* **¿En qué partes se usó?** Para consultar cómo aplicar los tokens del sistema de diseño, plantear la base *mobile-first*, revisar la estructura semántica del HTML y validar el CSS. Todas las decisiones finales y la revisión del código se realizaron con criterio propio.
* **¿Dónde está documentado?** En el archivo `PROMPTS.md` dentro del repositorio.

---

## Retos encontrados y cómo los resolviste

* **Visibilidad de la navegación entre móvil y escritorio con `<details>`:** Al usar `<details>` para el menú sin JavaScript, los enlaces quedaban ocultos si el elemento estaba cerrado o si faltaba el ajuste responsive en anchos mayores. Lo resolví definiendo estilos claros en móvil y forzando la visualización horizontal de la lista de enlaces a partir de `768px`.
* **Validación visual de correos inválidos y anclas internas:** Aseguré que los campos `type="email"` usaran `:not(:placeholder-shown):invalid` con `--color-error` (`#FF6B6B`) y etiquetas asociadas, y que los enlaces internos (`#home`, `#about`, `#services`, `#faq`, `#testimonials` y `#testimonial-1` a `#testimonial-3`) apuntaran a IDs existentes dentro de la misma página.
* **Limpieza y completitud de estilos:** Revisé que las hojas de estilo y los documentos de apoyo no tuvieran cortes al final ni marcas residuales antes de probar el diseño en distintos anchos de pantalla.
