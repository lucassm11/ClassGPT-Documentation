# CHULETA DE ARCHIVOS Y FUNCIONES — SPRINT 2 (CLASSGPT)

> **Documento de referencia para la reunión de Sprint 2.**  
> Detalle exacto de cada archivo implementado: qué hace el archivo, por qué se ha hecho y qué hace cada una de sus funciones.

---

## 1. `src/ingestion/github_crawler.py`

* **¿Qué hace el archivo?**  
  Descarga especificaciones y clona repositorios de GitHub de forma ligera, recorre sus carpetas y extrae archivos de diversos formatos (`.py`, `.js`, `.md`, `.json`) para convertirlos en fragmentos de información utilizables por el asistente.
* **¿Por qué se ha hecho?**  
  Para que el asistente no dependa exclusivamente de diapositivas PDF locales y pueda alimentarse de repositorios de código de prácticas y de la documentación técnica oficial de MongoDB alojada en GitHub.
* **Funciones y qué hace cada una:**
  * `download_raw_file(url, dest_path)`: Descarga un archivo individual desde una URL cruda de GitHub mediante peticiones HTTP estándar y lo guarda en disco.
  * `sync_mongodb_idl_catalog(output_dir)`: Descarga los 7 archivos de comandos IDL oficiales de MongoDB desde GitHub y los almacena en la carpeta local `data/idl/`.
  * `clone_or_update_repo(repo_url, local_dest)`: Clona un repositorio con `--depth 1` (solo el último commit para ahorrar espacio). Si la carpeta ya existe con un `.git`, ejecuta un `git pull` incremental para descargar únicamente los cambios nuevos.
  * `extract_repository_materials(repo_path)`: Recorre los directorios del repositorio descargado, filtra archivos útiles por extensión (`.py`, `.js`, `.md`, `.json`) y delega cada uno en su parser correspondiente.
  * `clone_and_extract(repo_url, local_dest)`: Función atómica que combina los dos pasos: clona o actualiza el repositorio y devuelve directamente la lista de `DocumentChunk` extraídos.

---

## 2. `src/parsers/code_parser.py`

* **¿Qué hace el archivo?**  
  Analiza archivos de código fuente Python (`.py`) utilizando el árbol de sintaxis abstracta nativo del lenguaje (`ast`).
* **¿Por qué se ha hecho?**  
  Porque cortar el código fuente en bloques fijos de palabras parte funciones y clases por la mitad. Con este parser, cada función o clase se extrae completa, asociando sus docstrings y anotando su rango exacto de líneas.
* **Funciones y qué hace cada una:**
  * `PythonCodeParser.__init__(min_code_lines=1)`: Inicializa el parser y define el umbral mínimo de líneas para descartar fragmentos vacíos o triviales.
  * `PythonCodeParser.parse(file_path)`: Abre el archivo Python, genera el árbol sintáctico (`ast.parse`) y extrae los fragmentos estructurados.
  * `_extract_nodes(tree, lines, file_path)`: Recorre los nodos del árbol sintáctico reconociendo definiciones de funciones (`ast.FunctionDef`), métodos y clases (`ast.ClassDef`), calcula sus líneas de inicio y fin (`line_start`, `line_end`) y crea los fragmentos con su metadata.

---

## 3. `src/parsers/idl_parser.py`

* **¿Qué hace el archivo?**  
  Analiza sintácticamente archivos IDL (Interface Definition Language) de MongoDB (`.idl`).
* **¿Por qué se ha hecho?**  
  Para procesar las especificaciones formales de los comandos del motor de MongoDB (`aggregate`, `find`, `createIndexes`, etc.) y extraer parámetros técnicos de bajo nivel que no aparecen en las diapositivas de clase.
* **Funciones y qué hace cada una:**
  * `MongoIDLParser.__init__(enrich_with_llm=False)`: Configura el parser y define si se enriquecen o no las descripciones técnicas mediante el LLM.
  * `MongoIDLParser.parse(file_path)`: Lee el archivo `.idl` e identifica los bloques de comandos del motor y sus estructuras asociadas.
  * `_extract_commands(text, file_name)`: Localiza la definición del comando principal, extrayendo su nombre, descripción técnica, campos obligatorios y opciones de ejecución (`allowDiskUse`, `bypassDocumentValidation`, etc.).
  * `_extract_structs(text, file_name)`: Identifica tipos de datos y estructuras auxiliares que componen las opciones complejas del comando.
  * `to_citation()`: Genera la cita oficial en el formato `[archivo.idl - Comando nombre]`.

---

## 4. `src/retrieval/atlas_store.py`

* **¿Qué hace el archivo?**  
  Gestiona el almacenamiento y la búsqueda vectorial en la nube mediante MongoDB Atlas Vector Search, manteniendo a la vez una caché local en disco para arranque rápido y tolerancia a fallos.
* **¿Por qué se ha hecho?**  
  Para sustituir el almacenamiento en memoria volátil del Sprint 1 por una base de datos vectorial real en la nube, asegurando persistencia, escalabilidad y la capacidad de funcionar sin conexión gracias a la persistencia híbrida.
* **Funciones y qué hace cada una:**
  * `AtlasVectorStore.__init__(connection_uri, db_name, collection_name, auto_connect=True)`: Inicializa la configuración de conexión con el clúster de Atlas y define la colección de vectores.
  * `connect()`: Establece la conexión con Atlas; si falla la red o no hay credenciales, activa el modo desconectado para usar los datos locales sin romper la aplicación.
  * `add(chunks, embeddings)`: Inserta fragmentos y vectores en Atlas asociando un `chunk_id` único a cada uno, lo que evita registros duplicados si el proceso se ejecuta varias veces.
  * `search(query_vector, top_k=5)`: Realiza la búsqueda de los fragmentos más similares utilizando la métrica de similitud por coseno (en Atlas si hay conexión, o en local si está desconectado).
  * `create_vector_search_index_spec(num_dimensions=384, similarity="cosine")`: Devuelve la especificación técnica en JSON necesaria para dar de alta el índice de búsqueda vectorial en la interfaz de MongoDB Atlas.
  * `save_local_cache(cache_path)`: Guarda todos los fragmentos y vectores en un archivo binario (`.pkl`) para permitir arranques inmediatos (<0,1 s).
  * `load_local_cache(cache_path, connection_uri)`: Carga el almacén vectorial directamente desde el archivo local `.pkl`.

---

## 5. `src/ingestion/mongo_corpus.py`

* **¿Qué hace el archivo?**  
  Es el orquestador del pipeline unificado de ingesta de todo el material docente de la asignatura.
* **¿Por qué se ha hecho?**  
  Para unificar en una sola interfaz la lectura de todas las fuentes heterogéneas (PDFs de teoría, Notebooks de prácticas, IDLs de GitHub y archivos `.py`), la vectorización y la carga tanto en Atlas como en disco.
* **Funciones y qué hace cada una:**
  * `cargar_documentos_mongodb(raiz, enrich_with_llm=False)`: Recorre las carpetas del material docente y aplica a cada archivo su parser correspondiente (`PDFSlideParser`, `NotebookParser`, `MongoIDLParser` y `PythonCodeParser`), devolviendo una lista homogénea de fragmentos.
  * `construir_vector_store(raiz)`: Ejecuta el pipeline completo: recopila los documentos, calcula sus vectores con `paraphrase-multilingual-MiniLM-L12-v2`, los inserta en MongoDB Atlas y guarda la caché `vector_store_mongodb.pkl`.
  * `cargar_vector_store(raiz)`: Función que ejecuta la aplicación web al arrancar: conecta con MongoDB Atlas si hay conexión y, si no, carga la caché local de respaldo.

---

## 6. `src/retrieval/rerank.py`

* **¿Qué hace el archivo?**  
  Implementa la reordenación semántica de fragmentos mediante el modelo Cross-Encoder de Cohere Rerank.
* **¿Por qué se ha hecho?**  
  Porque la búsqueda vectorial por embeddings densos a veces recupera textos que comparten palabras pero no responden con exactitud a la pregunta. Este módulo reordena los 20 mejores candidatos para colocar los más relevantes arriba.
* **Funciones y qué hace cada una:**
  * `CohereReranker.__init__(api_key=None, model="rerank-multilingual-v3.0")`: Inicializa el cliente oficial de Cohere con el modelo multilingüe de reordenación.
  * `CohereReranker.rerank(query, documents, top_k=5)`: Envía la pregunta y los textos candidatos a la API de Cohere y devuelve los `top_k` documentos reordenados con su nueva puntuación de relevancia.

---

## 7. `src/assistant.py` (Actualizaciones de Sprint 2)

* **¿Qué hace el archivo?**  
  Es el controlador principal del asistente RAG: recibe la pregunta del usuario, coordina la búsqueda vectorial, aplica el rerank con Cohere y llama al LLM para generar la respuesta con citas.
* **¿Por qué se ha modificado en Sprint 2?**  
  Para sustituir el vector store antiguo por el nuevo `AtlasVectorStore`, integrar la reordenación con Cohere y formatear las citas de código e IDLs.
* **Funciones y qué hace cada una:**
  * `iniciar(raiz)`: Carga el modelo de embeddings, inicializa el almacén de Atlas o la caché local y configura los clientes del LLM y de Cohere.
  * `tipo_de_fuente(chunk)`: Clasifica el fragmento devuelto para pintar la etiqueta visual en la web (`"comando"`, `"codigo"`, `"celda"` o `"diapositiva"`).
  * `responder(pregunta)`: Ejecuta la consulta completa: codifica la pregunta, recupera candidatos, aplica rerank con Cohere si hay clave (o usa orden denso con aviso si no la hay), pide la respuesta al LLM y mide las latencias de cada etapa.

---

## 8. `.github/workflows/benchmark_release.yml`

* **¿Qué hace el archivo?**  
  Define el flujo de trabajo de integración continua (CI/CD) en los servidores de GitHub Actions.
* **¿Por qué se ha hecho?**  
  Para automatizar la validación de calidad: cada vez que se suben cambios a la rama `release`, se lanza el benchmark de evaluación, se comprueban los umbrales de fidelidad y se compila el informe técnico sin intervención manual.
* **Etapas que ejecuta el workflow:**
  1. Configura una máquina virtual Linux con Python.
  2. Instala dependencias y prepara variables de entorno.
  3. Ejecuta `scripts/automatizar_release.py`.
  4. Publica el PDF generado como artefacto en GitHub Actions y lo sube al repositorio de documentación.

---

## 9. `scripts/automatizar_release.py`

* **¿Qué hace el archivo?**  
  Es el script de entrada que orquesta la ejecución del benchmark de calidad y la llamada a la generación del informe.
* **¿Por qué se ha hecho?**  
  Para actuar de puente entre el runner de CI/CD de GitHub Actions y los módulos internos de evaluación y ReportLab.
* **Funciones y qué hace cada una:**
  * `evaluar_calidad()`: Lanza las consultas del benchmark contra el asistente y recopila las métricas de respuesta.
  * `verificar_calidad(metricas)`: Comprueba que los resultados cumplan los umbrales mínimos establecidos de fidelidad, precisión y tasa de alucinación.
  * `main()`: Punto de entrada principal que ejecuta la evaluación, comprueba los gates de calidad y lanza la creación del PDF ejecutivo.

---

## 10. `scripts/generar_informe_pdf.py`

* **¿Qué hace el archivo?**  
  Genera un documento PDF ejecutivo de 4 páginas utilizando la librería ReportLab.
* **¿Por qué se ha hecho?**  
  Para entregar un informe formal, maquetado y con gráficas visuales que resuma el rendimiento del sistema RAG tras cada release.
* **Funciones y qué hace cada una:**
  * `crear_grafico_modelos()`: Construye una gráfica de barras en formato ReportLab Drawing comparando fidelidad y precisión entre GPT-4o mini, Gemini 2.5 Flash y Llama 3.
  * `generar_informe_pdf(ruta_salida, datos_benchmark)`: Maqueta las 4 páginas del informe: portada corporativa, tablas de métricas detalladas, gráficas comparativas, tasa de alucinación de citas y análisis de costes por cada 1.000 consultas.

---

## 11. `tests/test_lucas_sprint2.py`

* **¿Qué hace el archivo?**  
  Agrupa la suite de pruebas unitarias automatizadas que validan todos los componentes desarrollados en el Sprint 2.
* **¿Por qué se ha hecho?**  
  Para garantizar que el crawler, los parsers, el Vector Store de Atlas y el pipeline unificado funcionan al 100% de forma reproducible, sin depender de red externa ni dejar residuos en disco.
* **Tests y qué valida cada uno:**
  * `test_python_code_parser_ast`: Verifica que el parser de código extrae funciones, clases y líneas exactas (`line_start`, `line_end`).
  * `test_github_crawler_urls_mapeadas`: Comprueba que las URLs de los 7 comandos IDL oficiales de MongoDB están correctamente definidas.
  * `test_github_crawler_extract_multiformato`: Verifica que el crawler procesa archivos heterogéneos (`.py`, `.js`, `.md`, `.json`) y les asigna sus metadatos correspondientes.
  * `test_clone_or_update_y_clone_and_extract`: Crea un repositorio Git falso en un directorio temporal (`tempfile`), comprueba que `clone_and_extract` lo clona y extrae sus fragmentos, y comprueba que una segunda llamada con `clone_or_update_repo` hace `git pull` sin errores.
  * `test_atlas_vector_store_operaciones_locales_e_idempotencia`: Verifica que `AtlasVectorStore.add()` inserta sin duplicar, que `search()` ordena por similitud coseno y que la especificación del índice vectorial tiene 384 dimensiones.
  * `test_persistencia_cache_local_carga_rapida`: Comprueba que la caché `.pkl` se serializa y se vuelve a cargar en memoria en menos de 0,2 segundos.
  * `test_pipeline_unificado_ingesta_total`: Valida la orquestación conjunta de todas las fuentes en una única llamada.

---

## 12. Pruebas Rápidas de Demostración

### En Consola:
```bash
# Ejecutar los tests de los componentes nuevos:
python -m unittest tests/test_lucas_sprint2.py -v

# Arrancar la aplicación web en local:
python app.py
```

### En la Web (http://127.0.0.1:5000):
1. **Para probar IDL de GitHub:**  
   *Pregunta:* *"¿Qué parámetros técnicos o campos componen la especificación formal del comando aggregate en MongoDB?"*  
   *Ver:* Cita `[aggregate_command.idl - Comando aggregate]`, etiqueta `[Comando]` y desplegable `▶ Texto del fragmento`.
2. **Para probar código Python (AST):**  
   *Pregunta:* *"¿Qué hace la función cleanup_graph_files en el archivo visualization.py y cómo gestiona los ficheros temporales?"*  
   *Ver:* Cita `[visualization.py - Función cleanup_graph_files() (L95-L101)]` y etiqueta `[Código]`.
