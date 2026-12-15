# Ahora: corpus de MongoDB

Plazo de la revisión del 22 de septiembre: enseñar este incremento hacia el 6 de octubre de 2026.
El prototipo de diapositivas (`PDFSlideParser`, embeddings, top-k, Gemini) ya está. Esto es lo que falta para la siguiente reunión.

## 1. Procedencia

- [ ] Ampliar `DocumentChunk` con tipo de fuente y ubicación (diapositiva, página o celda).
- [ ] Hacer que `to_citation()` use esa ubicación. Hoy siempre escribe «Diapositiva».
- [ ] Actualizar el notebook de la fase 1 para que las citas existentes sigan siendo válidas.

## 2. PDF de la asignatura

- [ ] Reunir los PDF de MongoDB en `data/` (sin soluciones de prácticas).
- [ ] Indexarlos con el parseador de PDF, una unidad por página.
- [ ] Comprobar con una pregunta real que el fragmento recuperado y la cita corresponden a la página correcta.

## 3. Notebooks

- [ ] Añadir un `BaseParser` que parta cada notebook por celdas con contenido.
- [ ] Guardar en el fragmento el índice de celda y el tipo (markdown o código).
- [ ] Indexar los notebooks en el mismo almacén que los PDF.

## 4. Abstención

- [ ] Si la mejor similitud queda por debajo de un umbral, responder que el tema no está en el material, sin llamar al LLM para inventar.
- [ ] Calibrar el umbral con una batería corta en `data/preguntas.md`:
  - 2 preguntas cuya respuesta está en un fragmento
  - 2 que mezclan varios fragmentos
  - 2 fuera de temario, que deben abstenerse
- [ ] Anotar en esa batería qué falló: el recuperador o el modelo.

## Fuera de este incremento

Portal Flask, MongoDB como almacén, extracción OpenAPI, código de GitHub, comparación de embeddings de pago, RAG con y sin agentes, grafo de conocimiento.
