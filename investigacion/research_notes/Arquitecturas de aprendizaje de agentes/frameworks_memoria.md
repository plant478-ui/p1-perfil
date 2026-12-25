# Frameworks de memoria a largo plazo para agentes LLM

Notas en inglés para el redactor del informe final (en castellano). Fecha de referencia del corpus: finales de 2026, pero la mayoría de fuentes recuperadas son de 2024-2025; lo posterior se indica como tal.

**Limitaciones de esta investigación (leer antes de usar las cifras):**
- La API de GitHub no estaba habilitada para los repositorios de terceros (mem0, letta, graphiti, zep, langmem, A-mem, cognee, MemOS, memobase, MIRIX, HippoRAG, basic-memory, modelcontextprotocol/servers). Por tanto **no hay cifras de estrellas, licencia ni actividad verificadas vía API**. Solo se dan licencias cuando aparecen en una fuente recuperada (basic-memory: AGPL-3.0, según PyPI/buscador).
- `letta.com` no resolvió desde la sesión (DNS bloqueado), así que el blog de sleep-time compute solo se conoce por fragmentos de búsqueda.
- No se abrieron los PDF completos de la mayoría de papers; las cifras son de abstracts o resúmenes secundarios y se marcan como tales.

---

## 1. Sistemas y arquitecturas (mapa general)

### Letta / MemGPT (memory blocks, sleep-time agents)

### Takeaway
MemGPT introdujo la memoria autoeditable (bloques de memoria en contexto); Letta lo convierte en un servicio con bloques persistentes compartibles y, desde abril de 2025, agentes "sleep-time" que editan la memoria en segundo plano.

### Cited Findings
- MemGPT usaba bloques de memoria en contexto autoeditables en una configuración de chat simple; Letta los persiste y se accede a ellos por ID vía API — [Letta memory blocks](https://letta.com/blog/memory-blocks) (fragmento de búsqueda, página no abierta)
- Letta (abril 2025) crea por cada agente con sleep-time dos agentes: uno primario y uno sleep-time que gestiona la edición de memoria en background, para que la gestión no bloquee la respuesta, frente al MemGPT original donde un único agente hacía todo — [Letta sleep-time compute](https://letta.com/blog/sleep-time-compute) (fragmento)
- Varios agentes pueden compartir el mismo bloque; uno de los casos de uso citados es que agentes en background actualicen la memoria de los primarios — [Letta memory blocks](https://letta.com/blog/memory-blocks) (fragmento)
- Según un resumen secundario del paper de sleep-time compute, se reporta ~5x menos cómputo en test-time a precisión igualada, y hasta +13% y +18% de precisión al escalar sleep-time compute en benchmarks modificados — fuente secundaria: [Latent Space wiki de Letta](https://latent.space/wiki/letta-ai-558a42a5/); verificar en el paper original (no abierto)
- En el SDK, la flag `enable_sleeptime=true` activa el modo — [PyPI letta-nightly](https://pypi.org/project/letta-nightly/0.16.1.dev20251218104354/) (fragmento de documentación del paquete)

### Inferences
- Letta es el ejemplo más claro de memoria "en el contexto + persistida": la memoria es texto editable que entra en el prompt, no un índice externo consultado por similitud.
- El patrón sleep-time separa escritura (background) de lectura (hot path), igual que LangMem (ver sección 3).

### Gaps
- No se pudo abrir el blog ni la documentación de Letta; las cifras de benchmark de sleep-time no están verificadas contra el paper.
- Storage concreto (Postgres vs otros) y política de olvido no confirmados en las fuentes recuperadas.

---

### mem0

### Takeaway
Mem0 es una capa de memoria de hechos extraídos (no transcripciones) con variante de grafo (Mem0g); su paper reporta mejoras frente a RAG y a sistemas de memoria en LOCOMO con menor latencia y coste de tokens.

### Cited Findings
- Paper: "Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory", arXiv 2504.19413 (abril 2025) — [arXiv](https://arxiv.org/abs/2504.19413)
- Según el resumen del paper, Mem0 supera a los sistemas de memoria existentes en single-hop, temporal, multi-hop y open-domain; reporta 91% menos latencia p95 y más de 90% de ahorro de tokens — [arXiv](https://arxiv.org/abs/2504.19413) (resumen secundario recuperado por búsqueda, no PDF completo)
- Variante Mem0g con memoria basada en grafo; el paper reporta ~26% de mejora relativa en LLM-as-a-Judge frente a OpenAI, y Mem0g ~2% por encima de la configuración base en puntuación global — [arXiv](https://arxiv.org/abs/2504.19413) (resumen secundario)
- Terceros: MemReader reporta Mem0 en LOCOMO con 64.20% global (single-hop 68.97, multi-hop 61.70, temporal 58.26, open-domain 50.00) — [MemReader](https://arxiv.org/pdf/2604.07877); MemOS reporta Mem0 en 64.57 en su métrica LLM-judge, frente a 73.31 de MemOS — [MemOS](https://arxiv.org/pdf/2507.03724). Las cifras no son comparables entre sí: setups distintos.

### Inferences
- Las cifras del paper de Mem0 y las de terceros difieren notablemente (p. ej. ~64% en re-evaluaciones frente a números más altos del paper original), lo que sugiere que el resultado depende mucho del protocolo de evaluación (modelo juez, modelo de respuesta, prompts de extracción).
- Mem0 escribe por extracción de hechos (write-time) y recupera por similitud; el grafo es un añadido opcional.

### Gaps
- Política de olvido/consolidación detallada y scopes (user/agent/session) no verificadas en el paper o en el README (no accesible vía API).
- Estrellas y actividad no verificadas.

---

### Zep / Graphiti (knowledge graph temporal)

### Takeaway
Zep usa un grafo de conocimiento temporal (Graphiti como motor) con modelo bi-temporal; reporta resultados en DMR y LongMemEval, aunque son autorreportados.

### Cited Findings
- Paper: "Zep: A Temporal Knowledge Graph Architecture for Agent Memory", arXiv 2501.13956 (enero 2025), de Zep AI — [arXiv](https://arxiv.org/abs/2501.13956)
- Graphiti es el motor de grafo temporal bajo la capa de memoria de Zep; es una librería open source que construye grafos de conocimiento dinámicos con dimensión temporal — [Zep paper](https://arxiv.org/abs/2501.13956) y [blog de Zep](https://blog.getzep.com/zep-a-temporal-knowledge-graph-architecture-for-agent-memory) (fragmento)
- Modelo bi-temporal: una línea temporal para cuándo ocurrieron los eventos (T) y otra para el orden de ingestión (T') — [Zep paper](https://arxiv.org/abs/2501.13956) (fragmento)
- En DMR (Deep Memory Retrieval, de MemGPT), Zep reporta 94.8% frente a 93.4% de MemGPT; la cifra de MemGPT se toma del paper de MemGPT, no de una ejecución nueva — [Zep paper](https://arxiv.org/abs/2501.13956) (fragmento)
- LongMemEval se presenta como prueba más dura, centrada en razonamiento temporal complejo; el blog de Zep tiene una tabla propia con GPT-4o y GPT-4o-mini usando una metodología simplificada respecto al protocolo original — [Zep blog](https://blog.getzep.com/state-of-the-art-agent-memory/) (fragmento)

### Inferences
- Zep es el enfoque de grafo más "temporal": hechos con validez en el tiempo, útiles para actualizaciones de conocimiento (knowledge updates) y consultas de "qué era cierto cuándo".
- Los benchmarks reportados son del propio autor; sin replicación independiente encontrada.

### Gaps
- Licencia y estrellas de Graphiti/Zep no verificadas vía API.
- Coste de ingestión (llamadas LLM por episodio) no verificado.

---

### A-MEM (Zettelkasten agentic memory)

### Takeaway
A-MEM crea notas con contexto, keywords y tags para cada memoria nueva, las enlaza con memorias históricas y actualiza las existentes ("memory evolution"), sin estructuras de almacenamiento predefinidas por el desarrollador.

### Cited Findings
- "A-MEM: Agentic Memory for LLM Agents", arXiv 2502.12110 (feb 2025), Rutgers University y AIOS Foundation; aceptado en NeurIPS 2025 — [arXiv](https://arxiv.org/abs/2502.12110), [NeurIPS](https://neurips.cc/virtual/2025/poster/119020)
- Una nueva memoria genera una nota con descripciones contextuales, keywords y tags; el sistema analiza memorias históricas y crea enlaces donde hay similitud significativa; las memorias nuevas pueden actualizar atributos de las antiguas — [arXiv abstract](https://arxiv.org/abs/2502.12110)
- Motivación: los sistemas existentes obligan a predefinir estructuras de almacenamiento, puntos de escritura y momentos de recuperación — [arXiv abstract](https://arxiv.org/abs/2502.12110)
- Código: repositorio de evaluación WujiangXu/AgenticMemory y sistema en agiresearch/A-mem; versión de producción incluida en AIOS — [arXiv](https://arxiv.org/abs/2502.12110) (enlaces según resultados de búsqueda)

### Inferences
- A-MEM es un grafo de notas escrito por el propio LLM, muy cercano a un vault de Obsidian pero en memoria/base de datos. Es el puente entre "markdown" y "grafo".

### Gaps
- Resultados numéricos concretos no extraídos del paper.
- Actividad y estrellas no verificadas (API bloqueada).

---

### HippoRAG (grafo + Personalized PageRank)

### Takeaway
HippoRAG indexa pasajes como grafo de tripletas extraídas por LLM (OpenIE) y recupera con Personalized PageRank sembrado en los conceptos de la consulta; mejora en QA multi-salto y es más barato que recuperación iterativa.

### Cited Findings
- "HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models", arXiv 2405.14831, NeurIPS 2024 (OSU y Stanford) — [arXiv](https://arxiv.org/abs/2405.14831), [NeurIPS](https://nips.cc/virtual/2024/poster/94043)
- Indexación: un LLM instruido extrae tripletas de un grafo sin esquema (OpenIE); recuperación: Personalized PageRank desde conceptos de la consulta — [arXiv](https://arxiv.org/abs/2405.14831)
- Según el abstract, mejora hasta 20% en QA multi-salto, y su recuperación online es 10-30x más barata y 6-13x más rápida que IRCoT con rendimiento comparable — [arXiv](https://arxiv.org/abs/2405.14831)
- Limitación señalada en discusión pública: el número de nodos de entidad es ~8x el de pasajes en los experimentos; escalar es un problema reconocido por los autores — [HF papers](https://huggingface.co/papers/2405.14831) (comentario, no revisado en detalle)

### Inferences
- Buen candidato para memoria sobre corpus documentales estáticos; más discutible para memoria conversacional que crece sin parar (coste de indexación y crecimiento del grafo).

### Gaps
- Fuera del abstract no se revisaron resultados por dataset.

---

### MIRIX (memoria multiagente tipada)

### Takeaway
MIRIX separa la memoria en seis tipos (Core, Episodic, Semantic, Procedural, Resource, Knowledge Vault) con un agente gestor por tipo y un meta-gestor que enruta; reporta 85.4% en LOCOMO (cifra de los autores).

### Cited Findings
- "MIRIX: Multi-Agent Memory System for LLM-Based Agents", arXiv 2507.07957 (julio 2025), Yu Wang y Xi Chen — [arXiv](https://arxiv.org/abs/2507.07957)
- Seis componentes de memoria; un Memory Manager por componente y un Meta Memory Manager para enrutar; un Chat Agent responde usando solo memorias recuperadas — [arXiv HTML](https://arxiv.org/html/2507.07957v1) (fragmento)
- Reporta 35% más precisión que un baseline RAG con 99.9% menos almacenamiento en ScreenshotVQA, y 85.4% en LOCOMO — [arXiv](https://arxiv.org/abs/2507.07957) (cifras de los autores)
- Sucesor MIRIX-2.0 (arXiv 2611.12068): índice de hipergrafo de procedencia y hechos en grafo que citan sus registros fuente — [arXiv](https://arxiv.org/pdf/2611.12068) (solo título/resumen)

### Inferences
- MIRIX es el ejemplo más explícito de taxonomía cognitiva (episódica/semántica/procedural) implementada como agentes separados; el coste es más llamadas LLM por escritura.

### Gaps
- Benchmarks solo de los autores; no revisado el detalle de MIRIX-2.0.

---

### MemOS

### Takeaway
MemOS se presenta como un sistema operativo de memoria que unifica memoria textual, de activación y de parámetros; reporta superar a Mem0 en LOCOMO según su propia evaluación.

### Cited Findings
- "MemOS: A Memory OS for AI System", arXiv 2507.03724 — [arXiv](https://arxiv.org/pdf/2507.03724)
- En la tabla de MemOS, Mem0 aparece en 64.57 en LLM-judge y MemOS en 73.31 — [arXiv](https://arxiv.org/pdf/2507.03724) (cifra vista vía resumen de terceros; ver MemReader arriba)

### Inferences
- Cifras de auto-evaluación frente a un competidor; tratar con cautela.

### Gaps
- Arquitectura interna (MemCube, etc.) no revisada en detalle; estrellas y licencia no verificadas.

---

### Generative Agents (memory stream + reflection)

### Takeaway
Es el patrón fundacional: un flujo de memoria en lenguaje natural, recuperación ponderada por recencia, importancia y relevancia, y reflexión que vuelve a escribir inferencias de alto nivel en el mismo flujo.

### Cited Findings
- Park et al., "Generative Agents: Interactive Simulacra of Human Behavior", arXiv 2304.03442 (UIST '23), con 25 agentes en un entorno tipo sandbox — [arXiv](https://arxiv.org/abs/2304.03442)
- Recuperación: puntuación ponderada de recencia, importancia y relevancia, normalizadas min-max; recencia con decaimiento exponencial (factor 0.995 por hora de juego desde la última recuperación); relevancia = similitud coseno de embeddings — [arXiv](https://arxiv.org/abs/2304.03442) (fragmentos; detalles de pesos y umbral de reflexión vienen de un resumen secundario, no verificados en el PDF)
- La reflexión genera inferencias de alto nivel que se almacenan de nuevo en el flujo de memoria — [arXiv](https://arxiv.org/abs/2304.03442)

### Inferences
- Casi todos los sistemas posteriores (mem0, A-MEM, MIRIX) heredan la idea de recuperar por combinación de señales y de consolidar en background.

### Gaps
- Pesos exactos (alpha=1) y umbral de reflexión no verificados contra el paper.

---

### Claude memory tool (file-based)

### Takeaway
Anthropic ofrece una herramienta de memoria del lado cliente: Claude emite operaciones sobre un directorio `/memories` y la aplicación las ejecuta; es explícitamente file-based y de recuperación "just-in-time".

### Cited Findings
- Documentación oficial: el tool se ejecuta en el cliente; la aplicación decide dónde y cómo se almacenan los datos — [Claude memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- Claude consulta el directorio de memoria antes de empezar una tarea y guarda aprendizajes en ficheros bajo `/memories` — [Claude memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- Comandos: view, create, str_replace, insert, delete, rename; restringir todas las operaciones a `/memories`, y rechazar el borrado de la raíz — [Claude memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- Disponible en modelos Claude 4 y posteriores; versiones antiguas de la doc lo marcaban como beta con cabecera específica — [docs.claude.com](https://docs.claude.com/en/docs/agents-and-tools/tool-use/memory-tool) (versión anterior)
- Claude Code tiene su propia memoria (CLAUDE.md y auto memory); según documentación de Claude Code, el auto memory guarda notas escritas por Claude — [Claude Code memory](https://code.claude.com/docs/en/memory.md). Detalles de ruta (~/.claude/projects/, MEMORY.md) provienen de un doc comunitario, no verificado.

### Inferences
- El diseño es explícitamente file-based: transparencia y edición humana, pero sin índice semántico: la recuperación depende de que el modelo sepa qué fichero abrir.

### Gaps
- Sin benchmark público de esta herramienta en las fuentes consultadas.

---

### basic-memory (markdown vía MCP)

### Takeaway
basic-memory es una base de conocimiento local en Markdown, escrita por el LLM a través de MCP, compatible con Obsidian (wikilinks, frontmatter, grafo visual).

### Cited Findings
- Notas en Markdown plano; servidor MCP para leer y escribir; carpeta por defecto ~/basic-memory; licencia AGPL-3.0 — [PyPI basic-memory](https://pypi.org/project/basic-memory/) y [README en GitHub](https://raw.githubusercontent.com/basicmachines-co/basic-memory/main/README.md) (fragmentos de búsqueda)
- Herramientas centrales: read_note, search_notes, write_note; instalación típica con `uvx basic-memory mcp` — [mcpservers.org](https://mcpservers.org/servers/basicmachines-co/basic-memory) (fragmento)
- Obsidian es compañero de primera clase: se apunta Obsidian a la carpeta y los cambios se sincronizan en ambos sentidos; genera ficheros canvas — [PyPI basic-memory](https://pypi.org/project/basic-memory/) (fragmento)
- No confundir con obsidian-memory-mcp (YuNaga224), que es una adaptación distinta del servidor de memoria de referencia — [GitHub YuNaga224](https://github.com/YuNaga224/obsidian-memory-mcp) (fragmento)

### Inferences
- Es el caso más cercano a "carpeta de markdown como memoria": portable, legible, versionable con git; la búsqueda es textual o por índice local, no semántica por defecto (no verificado).

### Gaps
- Estrellas y actividad no verificadas; mecanismo de búsqueda exacto no confirmado.

---

### MCP reference "memory" server

### Takeaway
El servidor de referencia `@modelcontextprotocol/server-memory` guarda un grafo de entidades, relaciones y observaciones en un fichero JSONL; es simple, sin consolidación ni olvido automático.

### Cited Findings
- Almacenamiento en JSONL; ruta configurable con `MEMORY_FILE_PATH` (por defecto `memory.jsonl` en el directorio del servidor; con npx puede borrarse al actualizar — la doc recomienda ruta absoluta) — [README oficial](https://raw.githubusercontent.com/modelcontextprotocol/servers/main/src/memory/README.md)
- Relaciones dirigidas en voz activa (from / to / relationType); entidades con nombre único, tipo y lista de observaciones — [README oficial](https://raw.githubusercontent.com/modelcontextprotocol/servers/main/src/memory/README.md)
- Herramientas: crear, añadir observación y borrar entidades/relaciones/observaciones; leer (`read_graph`), buscar (`search_nodes`), abrir (`open_nodes`); recurso `memory://knowledge-graph` — [README oficial](https://raw.githubusercontent.com/modelcontextprotocol/servers/main/src/memory/README.md) (la página de unpkg también aparece en búsqueda: [unpkg](https://unpkg.com/@modelcontextprotocol/server-memory@2.1.1/README.md))
- Hay varios proyectos de terceros con nombres parecidos y herramientas distintas: verificar cuál se usa — fuente: resultados de búsqueda [docs.rs mcp-memory](https://docs.rs/crate/mcp-memory/1.1.0/source/tools.json)

### Inferences
- Es la referencia mínima de "memoria como grafo en un JSON": útil como baseline, pero sin scoping por usuario/proyecto ni embeddings de serie.

### Gaps
- Búsqueda: si es textual o semántica no quedó verificada en el README recuperado.

---

### LangMem (LangChain)

### Takeaway
LangMem separa memoria "en caliente" (herramientas que el agente llama durante la conversación) de memoria "en background" (gestor que extrae y consolida), y añade optimización de prompts como forma de memoria procedimental.

### Cited Findings
- Hot path: herramientas `create_manage_memory_tool` y `create_search_memory_tool`; background: `ReflectionExecutor` y `create_memory_store_manager` — [DeepWiki LangMem](https://deepwiki.com/langchain-ai/langmem) (resumen secundario)
- Trade-off: las escrituras en caliente añaden latencia visible; el background es diferido — [DeepWiki LangMem](https://deepwiki.com/langchain-ai/langmem) (inferencia del resumen)
- `create_memory_manager` devuelve instrucciones que el desarrollador aplica a su almacén; `create_memory_store_manager` gestiona búsqueda, upserts y borrados sobre un store de LangGraph — [DeepWiki LangMem](https://deepwiki.com/langchain-ai/langmem) (fragmento)
- Memoria procedimental: reglas, habilidades y comportamientos generalizados, distinta de la episódica; `create_prompt_optimizer` y `create_multi_prompt_optimizer` actualizan prompts a partir de feedback — [LangChain launch](https://www.langchain.com/blog/langmem-sdk-launch) (fragmento)

### Inferences
- LangMem es el mejor ejemplo de procedural memory como "prompt que se reescribe", frente a la memoria de hechos de mem0.

### Gaps
- Sin acceso a la referencia oficial de API; versión del paquete y firmas no verificadas (PyPI mostró 0.0.30 en un resultado, API puede haber cambiado).

---

### Cognee, Memobase, Obsidian-vault agents, MemGPT original (ampliación)

### Takeaway
No se consiguió información verificada suficiente sobre Cognee ni Memobase en esta sesión.

### Cited Findings
- Ninguna fuente de Cognee o Memobase fue recuperada con contenido útil en esta sesión (solo los repositorios bloqueados por API).

### Inferences
- —

### Gaps
- Cognee (grafo + vector, pipelines de ingestión) y Memobase (perfiles de usuario) requieren búsqueda específica en una segunda pasada.
- Los vaults de Obsidian con agentes se cubrieron solo vía basic-memory.

---

## 2. Comparativa de ejes (síntesis)

| Sistema | Almacenamiento | Escritura | Consolidación / olvido | Recuperación | Scopes típicos |
|---|---|---|---|---|---|
| Letta | Bloques persistidos en servicio | Agente edita bloques; sleep-time en background | Sleep-time agent reorganiza | Bloques en contexto | Agente, bloques compartidos |
| mem0 | Hechos extraídos (vector; grafo opcional Mem0g) | Extracción de hechos del diálogo | No verificado | Similitud / grafo | user/agent/session (no verificado) |
| Zep/Graphiti | Grafo temporal bi-temporal | Ingestión de episodios a grafo | Invalidación temporal de hechos (según paper) | Búsqueda en grafo | Usuario/grupo |
| A-MEM | Notas enlazadas (Zettelkasten) | LLM crea nota + enlaces | Evolución de memorias antiguas | Similitud sobre notas | Agente |
| HippoRAG | Grafo de tripletas + pasajes | OpenIE por LLM | Reindexado (no verificado) | Personalized PageRank | Corpus |
| MIRIX | 6 tipos tipados (BD) | Agentes gestores por tipo | No verificado | Chat Agent sobre memorias recuperadas | Usuario |
| Generative Agents | Flujo en lenguaje natural | Observación; reflexión | Reflexión periódica | Recencia + importancia + relevancia | Agente |
| Claude memory tool | Ficheros en /memories (cliente) | El modelo escribe ficheros | Manual / por el modelo | El modelo abre ficheros | Por directorio |
| basic-memory | Markdown + índice local | write_note vía MCP | Manual | search_notes | Carpeta / proyecto |
| MCP memory (ref.) | JSONL con grafo | create_entities / relations | Manual (delete) | read_graph, search_nodes | Por fichero |
| LangMem | Store de LangGraph | Hot path (tool) o background | Consolidación background | Search tool / store | Namespace |

## 3. Trade-offs fichero/carpeta vs base de datos (inferencias)

- **Ficheros/markdown (Claude memory tool, basic-memory, MCP-JSONL):** legibles, editables por humanos, versionables con git, portables, sin infraestructura. Desventajas: recuperación depende de que el modelo sepa qué abrir; sin índice semántico salvo que se añada; concurrencia y escalado limitados.
- **Bases de datos con vector/grafo (mem0, Zep, MIRIX, HippoRAG):** búsqueda semántica, consultas temporales, scoping por campos, escalado. Desventajas: opacas para el usuario, coste de ingestión (muchas llamadas LLM por escritura), riesgo de contaminación de memoria difícil de auditar.
- **Híbrido (A-MEM, MIRIX-2.0 con procedencia):** notas o hechos con enlaces a su fuente; permite auditar y recuperar a la vez.

## 4. Benchmarks

### LongMemEval
- 500 preguntas sobre cinco habilidades: extracción de información, razonamiento multi-sesión, actualizaciones de conocimiento, razonamiento temporal y abstención; dos configuraciones: S (~115k tokens, ~50 sesiones) y M (~1.5M tokens, ~500 sesiones) — [arXiv 2410.10813](https://arxiv.org/abs/2410.10813), [ICLR 2025](https://iclr.cc/virtual/2025/poster/28290)
- Los autores reportan una caída de ~30% de precisión de asistentes comerciales y LLM de contexto largo al memorizar a lo largo de interacciones sostenidas — [arXiv](https://arxiv.org/abs/2410.10813) (resumen)
- Código y datos en GitHub (xiaowu0162/LongMemEval); versión limpia de dataset en septiembre 2025; un sucesor LongMemEval-V2 aparece citado con fecha mayo 2026 — [repositorio](https://raw.githubusercontent.com/xiaowu0162/LongMemEval/main/README.md) (fragmento)

### LoCoMo
- Usado por mem0, MIRIX, MemOS y MemReader. Las cifras varían entre papers: mem0 (paper) frente a re-evaluaciones de terceros (MemReader: 64.20%), MIRIX reporta 85.4% (autores). Mismos nombres de benchmark, protocolos distintos.

### DMR
- Usado por Zep (94.8%) frente a MemGPT (93.4%), cifra tomada del paper de MemGPT — [arXiv 2501.13956](https://arxiv.org/abs/2501.13956).

### Caveats generales
- Casi todas las cifras son autorreportadas; las comparaciones entre frameworks cruzan modelos de respuesta y modelos jueces distintos.
- LoCoMo se critica (según el paper de LongMemEval) por no evaluar recuerdo de información que aportó el asistente ni razonamiento sobre información actualizada.
- Sin replicación independiente encontrada para Zep ni para MIRIX.

## 5. Madurez (estrellas, licencia, actividad)

- **Estado:** no verificado. La API de GitHub no permitió consultar ninguno de los repositorios de terceros en esta sesión (403: acceso no habilitado). No se inventan cifras.
- Licencia confirmada en fuente: basic-memory = AGPL-3.0 (PyPI).
- Pendiente para el redactor o una segunda pasada: añadir los repos con `add_repo` o consultar estrellas desde una sesión con acceso, y verificar licencias de mem0, letta, graphiti, A-mem, cognee, MemOS, memobase, MIRIX, HippoRAG, langmem.

## 6. Gaps consolidados

1. Sin estrellas, licencias ni actividad verificadas para la mayoría de repos (acceso GitHub bloqueado).
2. Letta: blog no accesible (DNS); cifras de sleep-time sin verificar contra el paper.
3. Cognee y Memobase: sin fuentes útiles.
4. Mem0: política de olvido y scopes no verificados.
5. Generative Agents: pesos de recuperación y umbral de reflexión vienen de resumen secundario.
6. Ningún benchmark verificado de forma independiente para los frameworks de grafo.
