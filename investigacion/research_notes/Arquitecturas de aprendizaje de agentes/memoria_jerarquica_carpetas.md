# Memoria jerárquica por carpetas en agentes de código (instrucciones y memoria atadas a directorios)

Notas de investigación en inglés para el redactor. Fecha de referencia del corpus: finales de 2026. Leyenda de fiabilidad: **[verificado]** = leído en la página oficial en esta sesión; **[snippet]** = solo visto en resultados de búsqueda (las páginas oficiales de Cursor, Gemini CLI web, OpenAI, GitHub Docs y Windsurf no se pudieron abrir o no se leyeron completas); **[sin fuente]** = afirmación de contexto no comprobada aquí.

Nota de método: `code.claude.com` fue la fuente más completa (verificada). `cursor.com`, `geminicli.com`, `developers.openai.com` y `docs.github.com` devolvieron error de resolución DNS en esta sesión, así que sus datos son snippets de búsqueda. `gh api` no tenía acceso a los repos comunitarios, por lo que las estrellas de algunos repos quedan como gap.

---

## Key Question 1: Cómo funcionan CLAUDE.md, AGENTS.md, .cursor/rules, Copilot, Gemini, Codex, Windsurf, Cline/Roo, Aider, Continue y Kiro

### Takeaway
Casi todos los agentes usan un archivo markdown de instrucciones por proyecto más un mecanismo de "reglas" con frontmatter para ámbitos por ruta. Claude Code es el que tiene la carga por subdirectorio más documentada (en lanzamiento para ancestros, bajo demanda para subcarpetas). AGENTS.md es el formato común de facto, pero cada herramienta define su propia precedencia.

### Cited Findings

**Claude Code (CLAUDE.md, rules, AGENTS.md, auto memory) [verificado]**
- Niveles de memoria: managed policy (Linux: `/etc/claude-code/CLAUDE.md`), proyecto (`./CLAUDE.md` o `./.claude/CLAUDE.md`), local (`./CLAUDE.local.md`, para .gitignore), usuario (`~/.claude/CLAUDE.md`, `~/.claude/rules/`). — [Claude memory docs](https://code.claude.com/docs/en/memory)
- Archivos de cwd y de sus ancestros (sin la raíz del filesystem) se cargan al arrancar. Se **concatenan, no se sobrescriben**. Orden: del directorio más alto hacia cwd, así que lo más cercano a cwd se lee al final. Dentro de cada directorio, `CLAUDE.local.md` va después de `CLAUDE.md`. — [Claude memory docs](https://code.claude.com/docs/en/memory)
- Subdirectorios bajo cwd: `CLAUDE.md` y `CLAUDE.local.md` se cargan **bajo demanda**, la primera vez que Claude lee, escribe o edita un archivo de esa subcarpeta (también cuenta leerlo con Bash). — [Claude memory docs](https://code.claude.com/docs/en/memory)
- `.claude/rules/*.md` se descubre recursivamente. Con frontmatter `paths:` (globs) se carga solo al usar Read/Write/Edit sobre un archivo que coincida. Si el cambio se hace con `sed -i` por Bash, la regla **no** se carga; para eso hay que ponerla en una regla de carga al inicio. — [Claude memory docs](https://code.claude.com/docs/en/memory)
- `@path` importa archivos. Rutas relativas al archivo que importa, profundidad máxima de cuatro saltos. Los imports externos al proyecto piden aprobación en un diálogo la primera vez; los de `~/.claude` no. Envolver en backticks evita el import. Los imports no reducen el coste de contexto. — [Claude memory docs](https://code.claude.com/docs/en/memory)
- Límite recomendado: menos de 200 líneas por CLAUDE.md. — [Claude memory docs](https://code.claude.com/docs/en/memory)
- `claudeMdExcludes` (glob de rutas absolutas) permite excluir CLAUDE.md o reglas de ancestros en monorepos. Las instrucciones de managed policy no se pueden excluir. — [Claude memory docs](https://code.claude.com/docs/en/memory)
- AGENTS.md: Claude lo lee solo si no hay CLAUDE.md en cwd o encima (por defecto, selector "Project instructions" = `claude-md-or-agents-md`). Opción `claude-md-and-agents-md` las carga ambas. Al arrancar lee `AGENTS.md` de cwd y ancestros; en subdirectorios, bajo demanda si esa carpeta no tiene CLAUDE.md. **No lee** `AGENTS.override.md` ni `AGENTS.local.md`. Requiere Claude Code v2.1.277 o posterior. — [Claude memory docs](https://code.claude.com/docs/en/memory)
- Un CLAUDE.md puede contener `@AGENTS.md` para compartir el archivo con otras herramientas. Una symlink CLAUDE.md→AGENTS.md funciona, pero las herramientas de edición se niegan a escribir a través de symlink. — [Claude memory docs](https://code.claude.com/docs/en/memory)
- Auto memory: `~/.claude/projects/<proyecto>/memory/` con un `MEMORY.md` índice; se cargan las primeras 200 líneas o 25 KB al inicio. Proyecto derivado del repo git, así que worktrees y subcarpetas comparten memoria. Cuatro tipos (`user`, `feedback`, `project`, `reference`) en el frontmatter. Claude omite lo derivable del código o de git y lo que ya diga CLAUDE.md. Se desactiva con `/memory`, `autoMemoryEnabled`, o `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`; la ubicación se cambia con `autoMemoryDirectory`. — [Claude memory docs](https://code.claude.com/docs/en/memory)
- La documentación dice explícitamente que CLAUDE.md y auto memory son contexto, no configuración obligatoria; para bloquear acciones hay que usar hooks PreToolUse. — [Claude memory docs](https://code.claude.com/docs/en/memory)

**Gemini CLI (GEMINI.md) [verificado en repo raw; save_memory en snippet]**
- Orden: global `~/.gemini/GEMINI.md`; cargados al inicio los de los directorios de trabajo y sus padres; **just-in-time**: cuando una herramienta accede a un archivo o directorio, se buscan GEMINI.md en ese directorio y ancestros hasta una raíz de confianza. — [gemini-md.md (raw, google-gemini/gemini-cli)](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/docs/cli/gemini-md.md)
- El nombre es configurable con `context.fileName` (una lista, p. ej. `["AGENTS.md","CONTEXT.md","GEMINI.md"]`). Imports `@file.md` relativos o absolutos. — [gemini-md.md (raw)](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/docs/cli/gemini-md.md)
- `/memory show` muestra la memoria jerárquica concatenada; `/memory reload` re-escanea. — [gemini-md.md (raw)](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/docs/cli/gemini-md.md)
- `save_memory` añade hechos a `~/.gemini/GEMINI.md` bajo `## Gemini Added Memories`. — [snippet de búsqueda, geminicli.com](https://geminicli.com/docs/tools/memory)

**OpenAI Codex (AGENTS.md) [snippet]**
- Global: `~/.codex/AGENTS.override.md` si existe; si no, `AGENTS.md`. Solo se usa el primero no vacío de ese nivel. — [snippet, developers.openai.com/codex/guides/agents-md](https://developers.openai.com/codex/guides/agents-md)
- Proyecto: desde la raíz del repo (normalmente git root) hasta cwd. En cada directorio se mira `AGENTS.override.md`, `AGENTS.md`, `TEAM_GUIDE.md`, `.agents.md`; como máximo un archivo por directorio. Los más cercanos a cwd van después y tienen precedencia. Nombres alternativos vía `project_doc_fallback_filenames`. — [snippet, developers.openai.com](https://developers.openai.com/codex/guides/agents-md)
- Límite total: `project_doc_max_bytes`, 32 KiB por defecto; la docs sugieren subir el límite o dividir en subdirectorios. — [snippet, developers.openai.com](https://developers.openai.com/codex/guides/agents-md)

**GitHub Copilot [parcial: raw awesome-copilot + snippet]**
- Repo-wide: `.github/copilot-instructions.md`. Path-specific: `.github/instructions/**/*.instructions.md` con frontmatter `applyTo` (globs; varios separados por coma o array YAML) y `description` opcional. — [snippet, docs.github.com add-custom-instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions); [awesome-copilot README (raw)](https://raw.githubusercontent.com/github/awesome-copilot/main/docs/README.instructions.md)
- Copilot **fusiona** las instrucciones de ruta que coinciden con las de repo-wide (no reemplaza). El CLI solo carga las de ruta cuyo patrón coincide con un archivo que está tocando; las desactivadas con `/instructions` se omiten. Copilot code review también lee `applyTo`. — [snippet, GitHub changelog 2025-09-03 y docs](https://github.blog/changelog/2025-09-03-copilot-code-review-path-scoped-custom-instruction-file-support)

**Cursor (.cursor/rules) [snippet]**
- Reglas en `.cursor/rules/*.mdc` con frontmatter `description`, `globs`, `alwaysApply`. Un `.md` sin frontmatter se ignora por el sistema de reglas. `.cursorrules` heredado, deprecado pero soportado. Tipos: Always, Apply to specific files (globs), Apply intelligently (por description), Apply manually. — [snippet, cursor.com/docs/rules](https://cursor.com/docs/rules) (no cargado: DNS fallido). Existe una página de Memories en cursor.com/docs/context/memories, no leída.

**Windsurf (rules y Memories) [snippet]**
- Reglas de workspace en `.windsurf/rules/*.md`, una por archivo, con modo de activación en frontmatter: `always_on`, `glob`, `model_decision`, `manual` (`@nombre-regla`). Límite de 12.000 caracteres por archivo según la doc. — [snippet, docs.windsurf.com/windsurf/cascade/memories](https://docs.windsurf.com/windsurf/cascade/memories.md)
- Regla global: `~/.codeium/windsurf/memories/global_rules.md`, siempre activa, límite 6.000 caracteres (fuentes divergentes sobre el límite). `AGENTS.md` de raíz y el global no llevan frontmatter y siempre están activos. Enterprise: `/etc/windsurf/rules/*.md` en Linux. — [snippet, Windsurf docs](https://docs.windsurf.com/windsurf/cascade/memories.md); el límite 6.000 viene de una fuente de búsqueda secundaria (mer.vin), no oficial.

**Cline / Roo Code "Memory Bank" [snippet]**
- Convención de carpeta `memory-bank/` con archivos markdown de contexto (proyecto, arquitectura, progreso) que el agente lee al iniciar y actualiza cuando se le pide ("initialize memory bank"). Es una convención por prompt, no una característica del motor. — [snippet, docs.cline.bot/features/memory-bank.md](https://docs.cline.bot/features/memory-bank.md); [snippet, docs.roocode.com/community/memory-bank](https://docs.roocode.com/community/memory-bank)

**Aider (CONVENTIONS.md) [snippet]**
- No se carga solo. Se usa `aider --read CONVENTIONS.md` o `/read` (lectura, marcado como solo lectura, cacheable), o `read:` en `.aider.conf.yml` (un nombre o una lista). — [snippet, aider.chat/docs/usage/conventions.html](https://aider.chat/docs/usage/conventions.html); [snippet, aider.chat/docs/config/aider_conf.html](https://aider.chat/docs/config/aider_conf.html)
- Un resultado afirma que `.aider.conventions.md` se carga solo; no se encontró soporte en la doc oficial. Tratar como no fiable.

**Continue (.continue/rules) [snippet]**
- Reglas en `.continue/rules/` como markdown con frontmatter `globs` (string o lista) y `alwaysApply`. Semántica de `alwaysApply` según guías de terceros: `true` siempre; `false` solo si coinciden globs o el agente la elige por description; omitido = incluida si no hay globs o si coinciden. Sin verificar en la doc oficial. — [snippet, docs.continue.dev/customize/deep-dives/rules](https://docs.continue.dev/customize/deep-dives/rules)
- Afirmación de terceros, no verificada: AGENTS.md y `.continue/rules/` se concatenan en el mensaje de sistema.

**Kiro (steering) [snippet]**
- Archivos de steering con frontmatter `inclusion:`: `always` (en cada interacción), `fileMatch` (con `fileMatchPattern`, p. ej. `**/*.ts`), y otros modos. Sin inclusion = siempre. Con agentes personalizados, el steering no se incluye automáticamente. — [snippet, kiro.dev/docs/steering](https://kiro.dev/docs/steering/)
- Issues de GitHub (kirodotdev/Kiro #6171, #9176, #8121) reportan que `fileMatch` no se dispara para archivos globales en `~/.kiro/steering/`; funciona a nivel de workspace. Sin confirmar en la versión actual.

### Inferences
- Patrón común: (a) un archivo de proyecto siempre cargado; (b) reglas por glob con frontmatter; (c) un formato compartido AGENTS.md. Claude Code y Gemini CLI son los únicos con carga por directorio bajo demanda documentada oficialmente. Codex carga por ancestros al inicio (no bajo demanda según el snippet).
- Precedencia: Claude y Copilot tienden a concatenar; Codex y AGENTS.md "más cercano gana" en la práctica implica que lo último leído (más cercano) manda por ser lo último en el prompt, no por reemplazo explícito.

### Gaps
- Los límites de Cursor, la semántica exacta de `globs` en Cursor, y si Cursor carga reglas por subcarpeta no se pudieron verificar (cursor.com bloqueado).
- Copilot: límites de tamaño y precedencia exacta con `copilot-instructions.md` no leídos (docs.github.com bloqueado).
- Gemini: la doc oficial en geminicli.com no se pudo abrir; el comportamiento exacto de `save_memory` viene de snippet. Discrepancia menor: `/memory reload` (raw doc) frente a `/memory refresh` (snippet).
- Codex: página oficial bloqueada; detalles desde snippets.
- Cline/Roo: no se encontró la doc de Cline sobre el flujo exacto de escritura.

---

## Key Question 2: Herencia (raíz → subcarpeta), globs de ruta, carga bajo demanda vs siempre

### Takeaway
La herencia real en el sentido raíz→subcarpeta existe en Claude Code (ancestros al inicio, subcarpetas bajo demanda), Gemini CLI (JIT hasta raíz de confianza), Codex (ancestros hasta git root), Copilot (applyTo por glob fusionado). Los globs por ruta se usan en Claude (`paths:`), Cursor (`globs`), Copilot (`applyTo`), Windsurf (`glob`), Continue (`globs`) y Kiro (`fileMatch`).

### Cited Findings
- Claude: ancestros de cwd al inicio, subcarpetas al primer acceso; reglas con `paths:` solo con Read/Write/Edit o lectura de archivo único por Bash; no con `sed -i`. — [Claude memory docs](https://code.claude.com/docs/en/memory) [verificado]
- Gemini: carga al inicio para directorios de trabajo y padres; JIT para directorios de herramientas hasta raíz de confianza. — [gemini-md.md (raw)](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/docs/cli/gemini-md.md) [verificado]
- Codex: git root → cwd, un archivo por directorio, más cercano después. — [snippet, developers.openai.com](https://developers.openai.com/codex/guides/agents-md)
- Copilot: `applyTo` por glob; el CLI solo carga cuando coincide con un archivo activo. — [snippet, docs.github.com / changelog](https://github.blog/changelog/2025-09-03-copilot-code-review-path-scoped-custom-instruction-file-support)
- Windsurf: modos `always_on`, `glob`, `model_decision`, `manual`. — [snippet, docs.windsurf.com](https://docs.windsurf.com/windsurf/cascade/memories.md)
- Kiro: `always`, `fileMatch`; sin inclusion = always. — [snippet, kiro.dev](https://kiro.dev/docs/steering/)
- Continue y Cursor: globs + alwaysApply / description (semántica de terceros). — [snippet]

### Inferences
- Lo más cercano gana en Codex y AGENTS.md; Claude concatena, así que un conflicto puede resolverse de forma arbitraria (la doc avisa: "if two instructions contradict each other, Claude may pick one arbitrarily") [verificado].
- Ningún mecanismo fusiona un archivo de subcarpeta por "herencia de valores" real; se añade texto. La "sobrescritura" se consigue solo por orden de lectura o por instrucción textual.

### Gaps
- No se verificó si Cursor o Windsurf cargan reglas de subcarpeta automáticamente (solo globs del archivo activo).
- Límite de caracteres de Copilot y Kiro no verificados.

---

## Key Question 3: Qué agentes pueden escribir su propia memoria y con qué salvaguardas

### Takeaway
Claude Code (auto memory) y Gemini CLI (`save_memory`) escriben de forma autónoma en archivos de memoria; Windsurf tiene memorias autogeneradas que el agente crea. Los demás (Codex, Copilot, Aider, Continue, Kiro) según las fuentes consultadas no escriben solos sus archivos de instrucciones; sus archivos los escribe una persona. Las salvaguardas más documentadas son: filtro de lo que merece recordar, aprobación de imports externos, desactivación por variable de entorno, y reglas de managed policy no sobrescribibles.

### Cited Findings
- Claude auto memory: Claude escribe `MEMORY.md` y archivos por tema; cuatro tipos; omite lo derivable; decide según utilidad futura, no cada sesión. Se puede desactivar por `/memory`, settings o env. — [Claude memory docs](https://code.claude.com/docs/en/memory) [verificado]
- Claude CLAUDE.md: "Who writes it: You." — [Claude memory docs](https://code.claude.com/docs/en/memory) [verificado]
- Claude: imports externos piden aprobación en diálogo; imports de `~/.claude` no; las instrucciones de managed policy no se pueden excluir con `claudeMdExcludes`. — [Claude memory docs](https://code.claude.com/docs/en/memory) [verificado]
- Claude `/import` copia AGENTS.md a CLAUDE.md una sola vez (acción del usuario). — [Claude memory docs](https://code.claude.com/docs/en/memory) [verificado]
- Gemini `save_memory`: escribe al archivo global `~/.gemini/GEMINI.md`, no al proyecto (según el snippet). `/memory add` puede escribir al del proyecto según un DeepWiki secundario no verificado. — [snippet, geminicli.com/docs/tools/memory](https://geminicli.com/docs/tools/memory)
- Windsurf: memorias autogeneradas en `~/.codeium/windsurf/memories/`, ligadas al workspace, no se commitean. Para conocimiento de equipo, la doc recomienda pedirle a Cascade que lo escriba en una regla o AGENTS.md. — [snippet, docs.windsurf.com](https://docs.windsurf.com/windsurf/cascade/memories.md)
- Cline/Roo Memory Bank: el agente actualiza archivos en `memory-bank/` cuando se le pide. — [snippet, docs.cline.bot](https://docs.cline.bot/features/memory-bank.md)

### Inferences
- Los archivos de memoria automática viven fuera del repo (Claude en `~/.claude/projects`, Windsurf en `~/.codeium`), lo que limita que un cambio del agente llegue a un PR sin revisión.
- Claude trata las notas de auto memory como contexto y no como reglas: el riesgo de "memoria envenenada" se mitiga por el tipo de nota y el filtro, no por validación formal. No hay fuente consultada que documente protección específica contra inyección en memoria.

### Gaps
- Cursor Memories (cursor.com/docs/context/memories) no se leyó.
- Copilot agent memory y Codex: no se encontró documentación de escritura automática de archivos en esta sesión.
- Se desconoce si Aider, Continue o Kiro escriben sus archivos; no hay fuente consultada.

---

## Key Question 4: Repos, plantillas y colecciones comunitarias (estrellas)

### Takeaway
Las colecciones de reglas más visibles son awesome-copilot (oficial de GitHub) y awesome-cursorrules; el formato AGENTS.md tiene repo oficial con muchas estrellas. Las cifras son de la API de GitHub en el momento de consulta, salvo donde se indica.

### Cited Findings
- github/awesome-copilot: 42.434 estrellas, último push 2026-12-25 — [GitHub API (WebFetch)](https://api.github.com/repos/github/awesome-copilot) [verificado en esta sesión]
- agentsmd/agents.md (especificación AGENTS.md): 26.228 estrellas, último push 2026-09-10 — [GitHub API (WebFetch)](https://api.github.com/repos/agentsmd/agents.md) [verificado en esta sesión]
- alioshr/memory-bank-mcp: 924 estrellas, último push 2025-08-20 — [GitHub API (WebFetch)](https://api.github.com/repos/alioshr/memory-bank-mcp) [verificado en esta sesión]; resultados previos de búsqueda daban 913 y 690, cifras de snapshots distintos.
- Otros repos mencionados en búsquedas, sin cifras verificadas: PatrickJS/awesome-cursorrules, GreatScottyMac/roo-code-memory-bank, Hackiri/roo-code-memory-bank-mcp-server, alarno/RooFlow, anthropics/claude-code, google-gemini/gemini-cli, openai/codex (sin acceso a la API de GitHub para ellos: 403 "GitHub access to this repository is not enabled for this session").

### Inferences
- Las colecciones comunitarias de reglas (awesome-cursorrules, awesome-copilot) son el canal de distribución real de instrucciones por carpeta; awesome-copilot tiene un directorio de `.instructions.md` con applyTo.

### Gaps
- Estrellas de PatrickJS/awesome-cursorrules, anthropics/claude-code, google-gemini/gemini-cli, openai/codex, cline/cline y GreatScottyMac/roo-code-memory-bank: no verificadas (API 403 o no consultadas). Requieren `add_repo` o acceso directo para cerrar.
- Plantillas de "memory bank" de terceros: sin lista verificada.

---

## Fuentes consultadas (resumen)
- [Claude Code: How Claude remembers your project](https://code.claude.com/docs/en/memory) — verificada
- [Gemini CLI: gemini-md.md](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/docs/cli/gemini-md.md) — verificada
- [GitHub awesome-copilot README instructions](https://raw.githubusercontent.com/github/awesome-copilot/main/docs/README.instructions.md) — verificada (parcial)
- Snippets: developers.openai.com (Codex AGENTS.md), cursor.com/docs/rules, geminicli.com (memory tool), docs.github.com (custom instructions), docs.windsurf.com (memories), docs.cline.bot, docs.roocode.com, aider.chat, docs.continue.dev, kiro.dev/docs/steering
- Bloqueados por DNS en esta sesión: developers.openai.com (fetch), cursor.com (fetch), geminicli.com (fetch), docs.github.com (fetch)
