# Informe de tests de ClassGPT

- **Fecha:** 2026-12-15 15:47 UTC
- **Rama y commit:** lucas @ 0e22fe0
- **Ejecución:** https://github.com/lucassm11/ClassGPT-Code/actions/runs/49580157248
- **Resultado:** TODOS LOS TESTS PASAN: 214 de 214 correctos en 3.2 s

Los tests son herméticos: no se conectan a MongoDB Atlas ni a las APIs de los modelos.

| Componente | Qué valida | Tests | Fallan | Estado |
| --- | --- | ---: | ---: | --- |
| abstencion | Abstención: no responder cuando la pregunta está fuera del material (Core 22). | 7 | 0 | OK |
| auditoria | Auditoría: qué se guarda de cada respuesta valorada, motivos y análisis de las valoraciones. | 9 | 0 | OK |
| benchmark | Generación de casos del benchmark y métricas de recuperación (Core 30 y 32). | 15 | 0 | OK |
| calibrar_umbral | El informe separa significado e híbrido sin cargar el modelo ni el almacén. | 5 | 0 | OK |
| chunk_store_v2 | Colección de chunks v2: filtros de versión y visibilidad, búsqueda híbrida y find_by_mir_element. | 13 | 0 | OK |
| chunking | Motor de fragmentación: de un documento MIR a chunks válidos y reproducibles (Core 14). | 5 | 0 | OK |
| chunking_politicas | Fragmentación del MIR con una política por formato: texto, código, notebook y API (Core 14). | 25 | 0 | OK |
| contracts | Tests de los contratos de datos (tarea L1 del Sprint 3). | 14 | 0 | OK |
| detalle_api | Traduce RateLimitError y APIStatusError sin guardar la clave ni el cuerpo. | 6 | 0 | OK |
| enriquecimiento | Pruebas del catálogo y del enriquecimiento semántico del MIR. | 28 | 0 | OK |
| formato | Paso de la respuesta en Markdown a HTML seguro para la web. | 2 | 0 | OK |
| fragmentos_sin_nota | Fragmentos sin similitud (los que solo encuentra BM25 o un símbolo técnico). | 2 | 0 | OK |
| grafo_construccion | Tests de la construcción y los almacenes del grafo (tarea L2 del Sprint 4). | 8 | 0 | OK |
| grafo_contratos | Tests de los contratos del grafo de conocimiento (tarea L1 del Sprint 4). | 9 | 0 | OK |
| graph_retriever | Graph Retriever sobre el grafo de prueba de $group (tarea A1 del Sprint 4). | 10 | 0 | OK |
| idl_crawler_y_almacen_v1 | IDL de los comandos, crawler de GitHub, parser de código Python y almacén vectorial v1 (Sprint 2). | 9 | 0 | OK |
| ingesta_mir | Tests de la tarea L2: conectores, adaptadores y pipeline hasta el MIR. | 9 | 0 | OK |
| ingestion_and_idl | Pruebas unitarias para el parseador IDL y la ingesta unificada. | 3 | 0 | OK |
| metricas | Métricas del benchmark: citas, redundancia, latencias y nota semántica (Core 30). | 19 | 0 | OK |
| registro_y_versiones | Tests de las tareas L3 (registro de fuentes y versiones) y L4 (IDL trazable). | 8 | 0 | OK |
| rerank | Recuperación con y sin reranking (Cohere, modelo local o directo). | 8 | 0 | OK |
