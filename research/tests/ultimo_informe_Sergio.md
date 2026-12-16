# Informe de tests de ClassGPT

- **Fecha:** 2026-12-16 11:10 UTC
- **Rama y commit:** Sergio @ b27e997
- **Ejecución:** https://github.com/lucassm11/ClassGPT-Code/actions/runs/49782448501
- **Resultado:** TODOS LOS TESTS PASAN: 236 de 236 correctos en 4.1 s

Los tests son herméticos: no se conectan a MongoDB Atlas ni a las APIs de los modelos.

| Etapa | Componente | Qué valida | Tests | Fallan | Estado |
| --- | --- | --- | ---: | ---: | --- |
| contratos | contratos_mir | Contratos de datos del MIR y su validador: fuentes, versiones, elementos y permisos (Core 11 y 16). | 14 | 0 | OK |
| ingesta | idl_crawler_y_almacen_v1 | Corpus v1: IDL de los comandos, crawler de GitHub, parser de Python, citas y almacén vectorial v1. | 11 | 0 | OK |
| ingesta | ingesta_mir | Conectores y adaptadores: de cada formato (PDF, notebook, Python, IDL) a un documento MIR válido (Core 9). | 9 | 0 | OK |
| ingesta | registro_y_versiones | Registro de fuentes, versiones inmutables del corpus e IDL oficial sin texto inventado (Core 5, 7 y 8). | 8 | 0 | OK |
| enriquecimiento | enriquecimiento | Catálogo de conceptos y reglas que etiquetan el MIR con conceptos y roles (Core 12 y 13.2). | 28 | 0 | OK |
| fragmentacion | motor_fragmentacion | Motor de fragmentación: de un documento MIR a chunks válidos y reproducibles (Core 14). | 5 | 0 | OK |
| fragmentacion | politicas_fragmentacion | Fragmentación del MIR con una política por formato: texto, código, notebook y API (Core 14). | 25 | 0 | OK |
| grafo | construccion_grafo | Construcción del grafo desde el MIR, revisión humana y almacenes JSON y Atlas (Core 13.5 y 13.8). | 8 | 0 | OK |
| grafo | contratos_grafo | Contratos del grafo y su validador: tipos, dominio y rango, evidencia y visibilidad (Core 13). | 9 | 0 | OK |
| recuperacion | abstencion | Abstención: no responder cuando la pregunta está fuera del material (Core 22). | 7 | 0 | OK |
| recuperacion | almacen_chunks_v2 | Colección de chunks v2: filtros de versión y visibilidad, búsqueda híbrida y find_by_mir_element. | 16 | 0 | OK |
| recuperacion | graph_retriever | Recuperación por el grafo: de la pregunta al concepto y a sus ejemplos, definiciones y ejercicios (Core 19). | 10 | 0 | OK |
| recuperacion | rerank | Recuperación con y sin reranking (Cohere, modelo local o directo). | 8 | 0 | OK |
| asistente | auditoria | Auditoría: qué se guarda de cada respuesta valorada, motivos y análisis de las valoraciones. | 9 | 0 | OK |
| asistente | errores_llm | Errores de la API del modelo (cuota, saturación, timeout) sin guardar la clave ni el cuerpo. | 6 | 0 | OK |
| asistente | formato | Paso de la respuesta en Markdown a HTML seguro para la web. | 2 | 0 | OK |
| asistente | fragmentos_sin_nota | Fragmentos sin similitud (solo BM25 o símbolo técnico): llegan al modelo y a la web sin nota. | 2 | 0 | OK |
| evaluacion | calibrar_umbral | Calibración del umbral de abstención: el informe separa significado e híbrido. | 12 | 0 | OK |
| evaluacion | experimentos | El ejecutor de A3: acierto por elemento MIR, fallo de recuperación y métricas estables. | 4 | 0 | OK |
| evaluacion | generacion_benchmark | Generación de casos del benchmark y métricas de recuperación (Core 30 y 32). | 15 | 0 | OK |
| evaluacion | informe_tests | El informe agrupa tests tanto en subcarpetas como en la raíz de tests/. | 2 | 0 | OK |
| evaluacion | metricas | Métricas del benchmark: citas, redundancia, latencias y nota semántica (Core 30). | 19 | 0 | OK |
| evaluacion | contrato_benchmark | Pruebas del contrato S2 y las evidencias del benchmark ClassGPT-0. | 4 | 0 | OK |
| evaluacion | variantes_benchmark | Pruebas de determinismo y conservación de anotaciones en variantes. | 3 | 0 | OK |
