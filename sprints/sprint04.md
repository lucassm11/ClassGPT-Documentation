# ClassGPT: Plan de Trabajo y Reparto de Tareas (Sprint 4)

**Periodo: 2 al 17 de Diciembre de 2026 (2 semanas) · Grafo de Conocimiento, Benchmark ClassGPT-0 y Comparación de Configuraciones RAG**

- **Proyecto:** ClassGPT — Asistente Docente RAG Inteligente (TFG Grado en Ingeniería del Software, UCM)
- **Director:** Dr. Pablo Cerro Cañizares
- **Fecha de Planificación:** 2 de diciembre de 2026
- **Revisión intermedia:** Miércoles 9 de diciembre de 2026 (interna del equipo)
- **Cierre del sprint y reunión:** Jueves 17 de diciembre de 2026
- **Documentos base:** Acta de la reunión del 24 de noviembre de 2026 · *ClassGPT Core – Entregable 1*
- **Integrantes:** Lucas Sánchez Martín, Alberto Zurita Aguado, Sergio Barbas Vázquez
- **Documento PDF oficial compilado:** [ClassGPT_Plan_Trabajo_Sprint4.pdf](./ClassGPT_Plan_Trabajo_Sprint4.pdf)

---

## 1. Contexto y Decisiones de Dirección (Acta 24 de Noviembre)

El tutor revisó el Sprint 3 completo y orienta la **siguiente fase hacia el grafo de conocimiento y el enriquecimiento del benchmark**. La seguridad se aborda después del grafo; la gestión compartida de versiones y la reutilización de respuestas quedan como líneas abiertas no prioritarias.

| Acuerdo / acción del acta | Qué significa para el Sprint 4 |
| :--- | :--- |
| **Grafo de conocimiento** (Sec. 03, 10 y 12 · Decisión) | Revisar el documento del grafo (Core Sec. 13 y 19) y construir una primera versión con conceptos, evidencias y procedencia, para recuperar una definición junto con sus ejemplos. |
| **Mismo benchmark para todas las configuraciones** (Sec. 10 · Decisión) | Un único conjunto de preguntas, congelado y versionado, para comparar denso, BM25, híbrida, reranking, símbolos y grafo. |
| **Revisión manual de las referencias** (Sec. 10 · Decisión) | Toda respuesta y evidencia de referencia la revisa una persona. |
| **Benchmark enriquecido** (Sec. 05 y 12 · Acción) | Reformulaciones, errores deliberados, caracteres intercalados y cambios de signos de interrogación. |
| **Conservar las valoraciones negativas** (Sec. 07 y 08 · Decisión) | Guardar y analizar las negativas igual que las positivas; la recogida al final de clase solo se explora. |
| **Stemming y lematización** (Sec. 10 · Cuestión abierta) | Documentar el tratamiento de texto de cada índice y probar las variantes. |
| **Memoria y variantes de RAG** (Sec. 13 · Acción) | Estructura de la memoria antes de Navidad y estudio de variantes de RAG. |
| **Sugerencias** | Separar calibración y evaluación; ficha por experimento; distinguir fallos de recuperación y de generación. |

## 2. Objetivos Principales del Sprint 4

- **O1 (Grafo v1):** contratos, construcción y almacén del grafo con sus capas semántica, de evidencias y de procedencia (roadmap 0.8–0.9, versión reducida).
- **O2 (Recuperación por grafo):** `GraphRetriever` con patrones limitados integrado como cuarta lista de la búsqueda híbrida (roadmap 0.10).
- **O3 (Benchmark ClassGPT-0 v1):** al menos 100 preguntas con evidencias ancladas al MIR, revisadas a mano, con splits y variantes de robustez.
- **O4 (Comparación experimental):** configuraciones R1–R8 (Core Sec. 31.3) sobre las mismas preguntas, con ficha experimental.
- **O5 (Feedback y memoria):** valoraciones negativas analizables; estructura de la memoria y estudio de variantes de RAG.

> **Principio de trabajo:** el grafo es un recuperador adicional y desactivable (`GRAPH_RETRIEVAL=on/off`). La web no cambia su comportamiento por defecto hasta que el benchmark demuestre que mejora.

---

## 3. Punto de Partida: Estado del Código tras el Sprint 3 (2-Dic)

| Elemento | Situación actual | Se aborda en |
| :--- | :--- | :---: |
| Corpus y versiones | 1.641 chunks en `knowledge_chunks_v2` (corpus 2026.11), ninguno > 128 tokens; MIR válido de 5 PDF, 13 notebooks y 5 IDL; 150 tests en la CI. | Base |
| Relaciones entre materiales | Solo padre-hijo y solución–ejercicio (`solves`); sin conceptos; `semantic.concept_ids` vacío. | L1, L2, S1 |
| Índice MIR–chunk | No existe `find_by_mir_element`; `parent_chunk_id` sin usar. | A2 |
| Benchmark | 3 casos automáticos sin revisar; las 40 de calibración ajustan y miden a la vez. | S2, S4, E1 |
| Robustez | Mutaciones con LLM, no deterministas; sin erratas, caracteres intercalados ni puntuación. | S3 |
| BM25 | Minúsculas + expresión regular; sin stemming, lematización ni tildes; se reconstruye en cada consulta. | A3 |
| Comparación de configuraciones | Sin Recall@k sobre evidencias, sin ficha experimental, sin componentes separables. | A3 |
| Valoraciones | Positivas y negativas guardadas en `auditoria`; ningún análisis de las negativas. | L3 |
| Orden del repositorio | Tests nombrados por persona y sprint, `Test_metricas.py` en `src/`, `probar_atlas.py` en la raíz. | L4 |

## 4. Calendario y Dependencias

**L1 (contratos del grafo, Lucas)** y **S2 (contrato de pregunta, Sergio)** deben estar fusionados el **viernes 4**. El martes 8 es festivo.

| Fechas | Lucas | Alberto | Sergio |
| :--- | :--- | :--- | :--- |
| **2–4 dic** · Arranque | L1 diseño y contratos del grafo | A2 índice MIR–chunk; A3 ficha y ejecutor R1–R4 | S2 contrato y guía de anotación; S1 catálogo de conceptos |
| **5–9 dic** · Semana 1 | L2 construcción y almacén del grafo; E1 anotación | A1 Graph Retriever sobre grafo de prueba; E1 anotación | S1 enriquecimiento por reglas; S2 migración de las 40; E1 anotación |
| **9 dic** · Revisión interna | Demo: grafo de `$group` | Demo: R1–R4 por clase | Demo: anotaciones de conceptos y 50+ preguntas |
| **10–14 dic** · Semana 2 | L3 valoraciones; L4 orden de tests | A1 integración; A2 `concept_ids`, reindexación e inspector | S2 revisión cruzada y congelación; S3 variantes |
| **15–16 dic** · Cierre | Grafo final y demo | R1–R8 en TEST e informe | S4 umbrales DEV/TEST; benchmark v1.0 congelado |
| **17 dic** · Reunión | Grafo | Comparativa | Benchmark |

---

## 5. Reparto Detallado de Tareas (Sprint 4)

El reparto busca que **los tres tengan la misma carga**, no la continuidad con sprints anteriores. Se estima en puntos de esfuerzo (1 punto ≈ una jornada de unas 4 horas): **9 puntos individuales + 2,5 conjuntos = 11,5 por persona**.

### 5.1. Lucas Sánchez Martín — Grafo, Feedback y Calidad del Código (9 pt)
- **L1 (MÁXIMA · 2,5 pt · bloqueante): Diseño y contratos del grafo.** `docs/diseno_grafo.md`; `GraphNode`, `GraphEdge`, tipos de nodo y relaciones con dominio y rango, `KnowledgeGraphStore` y `GraphValidator`.
- **L2 (MÁXIMA · 3,5 pt): Construcción y almacén del grafo v1.** Capa de procedencia (VERIFIED), API desde los IDL (`ACCEPTS`), evidencias desde el MIR (`SOLUTION_OF`, `EXAMPLE_OF`); Atlas `kg_nodes`/`kg_edges` y copia JSON local.
- **L3 (MEDIA · 1,5 pt): Valoraciones analizables.** Motivos cerrados, botones que desaparecen tras valorar, `analizar_valoraciones.py` y nota sobre recogida y reutilización.
- **L4 (MEDIA · 1,5 pt): Orden de tests e informes.** Tests por componente, qué valida cada uno y raíz del repositorio limpia.

### 5.2. Alberto Zurita Aguado — Recuperación por Grafo y Experimentos (9 pt)
- **A1 (MÁXIMA · 3,5 pt): Graph Retriever.** Intención por reglas, entidades del catálogo, patrones de definición, ejemplo, parámetros y ejercicio, máximo 2 saltos, filtros durante el recorrido y cuarta lista RRF con `GRAPH_RETRIEVAL=on/off`.
- **A2 (ALTA · 2 pt): Grafo–chunks e inspector.** `find_by_mir_element`, `concept_ids` en los chunks, reindexación e inspector con Mermaid.
- **A3 (MÁXIMA · 3,5 pt): Ejecutor y ficha experimental.** R1–R8 y BM25 con stemming sobre el mismo split; Recall@5, MRR y nDCG@5 por clase y variante; fallos de recuperación frente a generación.

### 5.3. Sergio Barbas Vázquez — Enriquecimiento, Benchmark y Umbrales (9 pt)
- **S1 (MÁXIMA · 3,5 pt): Enriquecimiento por reglas.** `data/conceptos_mongodb.yaml` (40–60 conceptos con alias y namespace), `EnrichmentPipeline` con símbolos, vinculación de conceptos y clasificación sencilla; precisión ≥ 0,8 sobre 30 elementos.
- **S2 (MÁXIMA · 3 pt · bloqueante): Benchmark ClassGPT-0 v1.** Contrato Core 32.3, evidencias en `mir_element_id`, guía, validador, migración de las 40, coordinación de la anotación, splits y versión 1.0.
- **S3 (ALTA · 1,5 pt): Variantes de robustez.** Generador determinista de reformulaciones, erratas, caracteres intercalados, puntuación, tildes y operadores mal escritos.
- **S4 (ALTA · 1 pt): Umbrales en desarrollo, validación en prueba.** Cifras reales por modo con preguntas no usadas para ajustar.

### 5.4. Tareas Conjuntas (2,5 pt por persona)
- **E1 (MÁXIMA · 1 pt c/u): Anotación del benchmark.** Cada uno anota unas 20 preguntas nuevas (Lucas: IDL y API; Alberto: agregaciones e índices; Sergio: CRUD y notebooks) y revisa un 20 % de las de otro.
- **E2 (ALTA · 0,5 pt c/u): Estructura de la memoria.** Índice de capítulos repartido a partes iguales, enviado al tutor antes de la reunión.
- **E3 (MEDIA · 1 pt c/u): Variantes de RAG.** Una ficha por persona (GraphRAG; híbrida y reranking; chunking jerárquico y robustez) con una configuración medible.

| Persona | Individuales | Conjuntas | Total |
| :--- | :--- | :--- | :---: |
| Lucas | L1 2,5 · L2 3,5 · L3 1,5 · L4 1,5 = 9 | 2,5 | **11,5** |
| Alberto | A1 3,5 · A2 2 · A3 3,5 = 9 | 2,5 | **11,5** |
| Sergio | S1 3,5 · S2 3 · S3 1,5 · S4 1 = 9 | 2,5 | **11,5** |

---

## 6. Fuera de Alcance (Decisiones del Acta)

| Tema | Motivo |
| :--- | :--- |
| Seguridad, inyección de prompts y revisión de salidas | Acta Sec. 09: después de terminar el grafo. |
| Multiagente y enrutado por intención con agentes | Acta Sec. 09: alcance sin decidir. |
| Reutilización de respuestas y preguntas frecuentes | Acta Sec. 08: línea abierta, no prioritaria (solo la nota de L3). |
| Gestión compartida de versiones | Acta Sec. 02: no prioritaria en la v1. |
| Extracción de conceptos y relaciones con LLM | Core Sec. 12.8: después de las reglas. |
| Segunda asignatura | Acta Sec. 12: sin alcance definido. |
| Proyecto de innovación docente | Acta Sec. 14: lo solicita el tutor. |

## 7. Criterios de Aceptación (17 de Diciembre de 2026)

1. **Grafo v1:** construido para el corpus 2026.11 con sus tres capas, validado, en Atlas y en local, e inspeccionable.
2. **Recuperación por grafo:** integrada y desactivable; ejemplos de `$group` y `aggregate` recuperados por relación; ninguna solución llega a un alumno.
3. **Benchmark ClassGPT-0 v1.0:** ≥ 100 preguntas revisadas, evidencias en el MIR, splits congelados y variantes deterministas.
4. **Comparativa reproducible:** tabla R1–R8 con ficha, por clase y variante, separando fallos de recuperación y generación.
5. **Umbral validado:** ajustado en desarrollo y medido en prueba.
6. **Feedback y memoria:** negativas conservadas y resumidas; estructura de la memoria acordada; CI en verde.

## 8. Riesgos y Medidas

| Riesgo | Medida |
| :--- | :--- |
| Grafo demasiado ambicioso | v1 con relaciones deterministas y reglas, sin LLM, cuatro patrones. |
| L1 o el contrato de S2 se retrasan | Sesión conjunta el 3 y fusión el 4; A1 y A3 arrancan con datos de prueba. |
| Benchmark sesgado hacia una configuración | Preguntas desde el material, evidencias en MIR y TEST congelado antes de R1–R8. |
| Anotar 100 preguntas lleva tiempo | Anotación repartida a partes iguales (E1) y coordinada por S2. |
| El grafo añade latencia sin mejorar | A3 la mide; si no mejora, queda desactivado por defecto. |
| Festivo del 8 y fechas navideñas | Cierre técnico el 16; el 17 solo la reunión. |

---

### Firmas y Responsables

- **Lucas Sánchez Martín** — Grafo, Feedback y Calidad del Código
- **Alberto Zurita Aguado** — Recuperación por Grafo y Experimentos
- **Sergio Barbas Vázquez** — Enriquecimiento, Benchmark y Umbrales
