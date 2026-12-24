# Asistente de Código con IA

Una página para pedirle ayuda a una IA con código —explicar, corregir, generar— sin que yo tenga que mantener ningún servidor ni pagar llaves de nadie.

**Demo:** https://famatias.github.io/Asistente-de-C-digo/

## Cómo funciona

Tiene dos modos:

- **Sin llave (demo):** ejemplos de código comentados por tema y un análisis local de tu código, todo corriendo en el navegador. Alcanza para ver de qué va la herramienta.
- **Con tu llave de Gemini:** pegás tu propia llave (se consigue gratis en Google AI Studio) y la página le pregunta directo a Google, usando el modelo `gemini-2.5-flash`. La respuesta es de la IA de verdad.

La decisión importante fue esa: la llave es de cada uno. Queda guardada solo en el `localStorage` de tu navegador, no pasa por ningún servidor mío, y la podés borrar cuando quieras desde la misma página.

## Tecnologías

Un solo `index.html` con HTML, CSS y JavaScript sin frameworks. Sin registro, sin build, sin backend.

## Estado

Funciona y está publicado. Si Google cambia el modelo o la API, habrá que tocar el nombre del modelo en el código; el modo demo no depende de nada externo.
