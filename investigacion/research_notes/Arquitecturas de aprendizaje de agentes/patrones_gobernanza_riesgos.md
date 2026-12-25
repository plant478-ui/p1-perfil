# Patrones de diseño, gobernanza y riesgos para sistemas de aprendizaje de agentes basados en carpetas

Scope: arquitecturas en las que cada carpeta o subcarpeta contiene contexto, reglas y memoria aprendida de un agente. Notes in English; final report in Spanish. Sources were gathered with WebSearch, WebFetch and GitHub search in about 14 tool calls. Coverage is uneven: GitHub repo search returned only low-star repos, and CrewAI, AutoGen, PARA, MCP memory servers and LangChain/Manus blog details were not researched in depth. See Gaps in each section.

## Patrones de arquitectura: herencia de contexto, memoria por ámbito y contexto como archivos

### Takeaway
The dominant pattern in 2025-2026 is to treat the file system as the agent's external memory: context is loaded hierarchically (parent directories up front, subdirectories on demand), and the agent reads and writes notes outside the context window. Context is treated as a scarce resource, so the design goal is the smallest set of high-signal tokens.

### Cited Findings
- Context is "a finite resource with diminishing marginal returns"; LLMs have an "attention budget", and the goal is "the smallest possible set of high-signal tokens". Recall degrades as the window fills (a gradient, not a hard cliff) — [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (quotes taken from a summarizing WebFetch; verify wording against the original)
- Anthropic recommends just-in-time retrieval: agents keep lightweight identifiers (file paths, stored queries, links) and load data at runtime with tools. Metadata such as folder structure, naming and timestamps signals relevance — [Anthropic, same essay](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- The same essay describes a hybrid model: some data is loaded up front, the rest is fetched on demand. It names CLAUDE.md as an example of files "naively dropped into context up front", while glob and grep fetch other files just-in-time — [Anthropic, same essay](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Structured note-taking: the agent writes notes (to-do lists, NOTES.md) persisted outside the context window and reads them back later. Sub-agents return condensed summaries (about 1,000–2,000 tokens according to the essay) to the lead agent — [Anthropic, same essay](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Manus treats the file system as unbounded external memory. Its argument is that irreversible compression is risky, so it offloads to files and keeps compression reversible (for example, dropping page content while keeping the URL) — [Manus, Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/en/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus). A secondary summary adds that Manus keeps a todo.md updated across about 50 tool calls — [readthedocs Manus summary](https://agentic-ai.readthedocs.io/en/latest/ContextEngineering/manus/) (third-party; the todo.md detail is less authoritative)
- Claude Code memory has two systems, CLAUDE.md files and auto memory. Both load at session start as context, not as enforced configuration. CLAUDE.md files in ancestor directories above the working directory load at launch; files in subdirectories load on demand; `.claude/rules/` offers a more structured option — [Claude Code memory docs](https://code.claude.com/docs/en/memory) (via search excerpt)
- Subagents are Markdown files with YAML frontmatter. Project subagents live in `.claude/agents/` (checked into version control); user subagents live in `~/.claude/agents/`. Claude Code walks up from the working directory and scans every `.claude/agents/` on the way to the repo root. On name collisions, the higher-priority location wins (project over user) — [Claude Code subagents docs](https://code.claude.com/docs/en/sub-agents) (via search excerpt)
- A community reference says subagents can have per-scope memory (`memory` frontmatter with user/project/local scopes; user memory in `~/.claude/agent-memory/<name>/`, project memory in `.claude/agent-memory/<name>/`), and that the first 200 lines of MEMORY.md are injected at startup — [Mintlify community mirror of Claude Code memory](https://www.mintlify.com/shanraisshan/claude-code-best-practice/concepts/memory) (third-party; not confirmed in official docs, verify before relying on it)
- Cline Memory Bank: a documented pattern that stores memory in a `memory-bank/` folder, activated through rules (for example `.clinerules/memory-bank.md`) or global custom instructions; conditional rules can activate only when working on `memory-bank/` files — [Cline Memory Bank docs](https://docs.cline.bot/prompting/cline-memory-bank)
- Cline reads AGENTS.md at the workspace root. Per the enterprise rules page, it searches for nested AGENTS.md files only if a top-level one exists, and combines them under their relative paths. Multi-root workspaces apply `.clinerules/` only from the primary folder (a third-party blog reports this limit) — [Cline rules docs](https://docs.cline.bot/enterprise-solutions/configuration/infrastructure-configuration/rules)
- Cursor project rules live in `.cursor/rules` as `.mdc` files with path-pattern scoping. Plain `.md` files without frontmatter are ignored, per Cursor docs; Cursor presents AGENTS.md as a simpler alternative — [Cursor rules docs](https://cursor.com/docs/rules) (via search excerpt)
- OpenAI Agents SDK: sessions provide conversation history with pluggable backends (default SQLite, SQLAlchemy, OpenAI Conversations API, branching SQLite, and an encryption wrapper). Third-party guidance notes that session history is short-term and lacks durable or semantic memory by default; a cookbook shows a custom session backend adding long-term memory — [OpenAI Agents SDK sessions docs](https://openai.github.io/openai-agents-python/sessions/). Handoffs (agent-to-agent transfer) were not retrieved in full.

### Inferences
- Folder-scoped agent systems are converging on a common shape: a root instruction file (CLAUDE.md or AGENTS.md), path-scoped rules that load on demand, and a per-folder or per-agent notes store. The main differences are in load timing (always-loaded vs on-demand) and in whether scoping is enforced by the tool or only conventional.
- "Retrieval vs always-loaded" is a real design choice: always-loaded files (CLAUDE.md) keep rules reliable but cost tokens on every turn and can rot; on-demand retrieval saves tokens but depends on the agent deciding to read the file.

### Gaps
- CrewAI, AutoGen and LangChain memory patterns were not researched.
- MCP-based memory servers and PARA-style vault conventions were not researched.
- Official documentation for the `memory` subagent frontmatter field was not confirmed; it rests on a community mirror.
- Exact official wording of the Anthropic essay was not verified (summary only).

## Ejemplos de proyectos GitHub: espacios de trabajo por cliente, marca o empresa

### Takeaway
Public GitHub examples of "client/brand/company workspace" folders for agents exist, but they are small and young (0–1 stars at the time of search). They show the convention (root CLAUDE.md, rules, notes folders) rather than evidence of a proven pattern.

### Cited Findings
- Alexry375's minimal baseline: CLAUDE.md plus `inputs/` and `outputs/` folders, "nothing else by design" — [Alexry375/agentic-workspace](https://github.com/Alexry375/agentic-workspace) (0 stars)
- GTM operations template: CLAUDE.md rules, slash commands, Keychain secrets and scheduled runs — [akhilgin/claude-code-gtm-workspace](https://github.com/akhilgin/claude-code-gtm-workspace) (0 stars)
- Workspace starter: CLAUDE.md, LOGBOOK.md, docs/ and a secret-blocking pre-commit hook — [mariafffernanda/digitalfirst-workspace-init-claude-md-template](https://github.com/mariafffernanda/digitalfirst-workspace-init-claude-md-template) (0 stars)
- Private workspace config for client and demo work: CLAUDE.md, agents, skills, project notes and templates — [ruroronin/main-workspace](https://github.com/ruroronin/main-workspace) (0 stars)
- Master template library shared across workspaces via symlink (skills, subagents, hooks, CLAUDE.md patterns) — [Gaya56/claude-code-architect-kit](https://github.com/Gaya56/claude-code-architect-kit) (1 star)
- Workspace-level CLAUDE.md for managing multiple projects — [xingyue1111-ux/superorient](https://github.com/xingyue1111-ux/superorient) (0 stars)

### Inferences
- The repeated convention is: one root CLAUDE.md, a log or notes file, input/output folders, and secret-blocking hooks. Only a few examples put secret blocking in a pre-commit hook, which suggests security is not yet a standard part of these templates.
- The symlink-shared template library (Gaya56) is the only example of reuse across workspaces, which is the main mechanism for avoiding drift between per-client folders.

### Gaps
- Search quality was poor: `gh api` repo search returned only very low-star repos. No PARA-for-agents project or established starter kit with real adoption was found. Likely search terms to try next: "PARA agent vault", "second brain claude code", "obsidian agent memory".
- No evidence on how these workspaces actually perform or whether their memory files stay accurate over time.

## Gobernanza: quién aprueba aprendizajes, revisión, versionado, conflictos, deduplicación y caducidad

### Takeaway
Governance of agent memory is an emerging research area with no standard. The most concrete proposals combine provenance, versioned beliefs, policy-based write control, conflict detection, deduplication thresholds and time-based decay. All recent results are preprints with self-reported numbers.

### Cited Findings
- Governance gap: enterprises running many agents have no shared store, no versioning and no single source of truth. Governed Memory proposes schema enforcement, policy routing and feedback-driven quality checks — [Governed Memory, arXiv 2603.17787](https://arxiv.org/html/2603.17787)
- MemArchitect: rule-based governance covering decay, conflict resolution and privacy. Decay uses FSRS v4 instead of exponential decay, with entropy-triggered consolidation — [MemArchitect, arXiv 2603.18330](https://www.alphaxiv.org/abs/2603.18330)
- SSGM: a conceptual architecture that checks consistency, models temporal decay and applies access control before consolidation. It names three failure points: poisoning at ingestion, semantic drift during consolidation, and conflict or hallucination at retrieval — [SSGM, arXiv 2603.11768](https://arxiv.org/pdf/2603.11768)
- Kumiho: memory as versioned beliefs. Each belief gets a URI, revision history and provenance links, with tag pointers marking the current revision — [Kumiho, arXiv 2603.17244](https://arxiv.org/pdf/2603.17244v1)
- MemGuard: deduplication keyed on memory type, task pattern and action scope; reported merge threshold 0.86 cosine similarity and conflict threshold 0.72; governance runs after each task; summarization or archival is triggered by budget overruns or stale records — [MemGuard, arXiv 2608.21867](https://arxiv.org/pdf/2608.21867) (thresholds self-reported)
- RegimeCouncil: frames conflict resolution as an online decision. A key question is whether suppressing a conflicting fact should stay local to that fact or apply store-wide — [RegimeCouncil, arXiv 2611.22113](https://arxiv.org/pdf/2611.22113)
- Anecdotal: one practitioner reports a store of 330 memories, all marked active, with 7 hidden contradictions and 104 duplicates. This is a single anecdote, not a benchmark — [DEV Community post](https://dev.to/michael_onyekwere/my-ai-remembered-the-wrong-thing-and-broke-my-build-so-i-built-memory-governance-50b2)
- Team workflow in Claude Code: project subagents and CLAUDE.md are meant to be checked into version control so the team can review and improve them together — [Claude Code subagents docs](https://code.claude.com/docs/en/sub-agents) (via search excerpt). This makes git PR review the natural approval flow for shared folder-level rules.
- Cline reads nested AGENTS.md files only when a top-level one exists, and merges them by relative path — [Cline rules docs](https://docs.cline.bot/enterprise-solutions/configuration/infrastructure-configuration/rules). This is a precedence and merge rule that a folder-based system must define explicitly.

### Inferences
- A workable governance model for folder-based learning: (1) agents propose memory writes as diffs or PRs rather than writing to trusted rule files directly; (2) humans approve writes to shared levels (org, client) and agents may write freely only to their own private scope; (3) each entry carries source, date and owner so it can be versioned and rolled back; (4) conflicts are resolved by a stated precedence (more specific folder wins, or the newer approved entry wins) and flagged when unresolved; (5) entries expire or are re-verified after a set period.
- Deduplication via embedding similarity is plausible, but the thresholds in MemGuard are not validated by independent sources and should not be copied without local tuning.
- Git gives versioning, diff review and rollback for free. Most folder-based systems can get governance from git, provided agents write through a branch and merges are human-reviewed.

### Gaps
- No authoritative standard for "who approves learnings" was found. The proposals above are research sketches, not adopted practice.
- Decay parameters, conflict-resolution accuracy and deduplication thresholds were not confirmed by independent evaluation.
- Vendor or enterprise practice (for example, how companies run agent-memory PR flows) was not researched.

## Riesgos: envenenamiento de memoria, inyección de prompts, context rot, reglas obsoletas, coste y privacidad

### Takeaway
Memory files are a persistent injection surface. OWASP lists memory and context poisoning as ASI06 in its 2026 agentic Top 10, and academic work shows that an attacker can poison a memory store through normal queries without privileged access. Context rot and stale rules are operational risks that compound over time.

### Cited Findings
- OWASP ASI06 (Memory and Context Poisoning): adversaries seed an agent's memory or context with misleading data so that later reasoning and tool use go wrong; it is persistent and propagates across sessions — [OWASP ASI06](https://genai.owasp.org/agentic-applications-2026/asi06-memory-context-poisoning/)
- ASI06 is listed in the OWASP Top 10 for Agentic Applications, released December 2025 — [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)
- Poisoning often leads to goal hijacking (ASI01), since corrupted memory can change how an agent reads its goals or selects tools — [Picus summary of OWASP ASI06](https://www.picussecurity.com/resource/blog/owasp-top-10-for-agentic-applications-2026-what-every-security-team-should-know) (secondary)
- Example scenario from OWASP-related material: an attacker repeatedly reinforces a false flight price, the assistant saves it as fact, and later bookings proceed at that price — [OWASP ASI06 secondary summaries](https://genai.owasp.org/agentic-applications-2026/asi06-memory-context-poisoning/) (scenario as reported in secondary search results; verify on the official page)
- Mitigations reported by secondary sources: stop an agent's own outputs from being written back automatically into trusted memory (prevents self-reinforcing contamination); per-tenant separation for shared stores; trust scoring; expiring unverified entries; rollback or quarantine of suspected entries — [OWASP ASI06 secondary summaries](https://genai.owasp.org/agentic-applications-2026/asi06-memory-context-poisoning/) (the official page's full mitigation list was not retrieved)
- MINJA (Memory INJection Attack): the attacker does not edit the memory bank. It injects malicious records through queries alone, using an indication prompt and progressive shortening so the record is retrieved for later victim queries. Reported 98.2% success in injecting records and 76.8% in eliciting the malicious reasoning steps, across three agents — [MINJA, arXiv 2503.03704](https://arxiv.org/abs/2503.03704) (self-reported; published at NeurIPS 2025)
- Context rot: recall accuracy declines as the context grows — [Anthropic, Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Stale and contradictory memory: see the governance practitioner anecdote (330 memories, 7 contradictions, 104 duplicates) — [DEV Community post](https://dev.to/michael_onyekwere/my-ai-remembered-the-wrong-thing-and-broke-my-build-so-i-built-memory-governance-50b2) (anecdote)
- Token cost: always-loaded files are included on every turn (CLAUDE.md is "naively dropped into context up front") — [Anthropic, Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Privacy and secrets: several workspace templates add secret-blocking pre-commit hooks (for example, [digitalfirst-workspace-init-claude-md-template](https://github.com/mariafffernanda/digitalfirst-workspace-init-claude-md-template)); SSGM includes access control as a pre-consolidation step ([SSGM, arXiv 2603.11768](https://arxiv.org/pdf/2603.11768)); per-tenant separation is recommended for shared stores ([OWASP ASI06 secondary summaries](https://genai.owasp.org/agentic-applications-2026/asi06-memory-context-poisoning/))

### Inferences
- The highest-risk write path is automatic write-back: any memory the agent writes from its own tool output or from untrusted content can become trusted context later. Gating writes (review, source tagging, no auto-promotion of agent output into shared levels) addresses the root cause.
- Folder inheritance widens the blast radius: a poisoned parent-level rule affects every child agent. Shared levels should have the strictest review.
- Stale rules are a governance problem, not just a token problem: a rule that was true at write time and no longer applies is a silent failure. Timestamps and owners per rule help triage.

### Gaps
- OWASP's full nine-point ASI06 mitigation list was not retrieved. Fetch https://genai.owasp.org/agentic-applications-2026/asi06-memory-context-poisoning/ directly before quoting mitigations.
- A DEV post names an "OWASP Agent Memory Guard" as an official reference implementation; this was not verified and should not be cited as OWASP's.
- Prompt-injection specifics for CLAUDE.md-style files (for example, a malicious repo CLAUDE.md) were not researched.
- Token cost figures were not quantified with sources.

## Cómo evaluar si un agente aprende de verdad: métricas y evaluaciones

### Takeaway
There is an emerging benchmark family for agent memory (MemoryAgentBench, MemGUI-Bench), with competencies such as accurate retrieval, test-time learning, long-range understanding and selective forgetting. But reviewers have challenged whether "test-time learning" measures real learning or only retrieval from long histories, so a local evaluation is needed.

### Cited Findings
- MemoryAgentBench evaluates four competencies: accurate retrieval, test-time learning, long-range understanding and selective forgetting. Accepted at ICLR 2026 — [MemoryAgentBench, arXiv 2507.05257](https://arxiv.org/abs/2507.05257)
- MemoryAgentBench feeds long-context datasets to agents incrementally in multi-turn chunks; code and datasets are open-source — [arXiv 2507.05257](https://arxiv.org/abs/2507.05257)
- OpenReview critique: reviewers questioned whether MemoryAgentBench's test-time learning tasks reflect online learning or mostly retrieval, and flagged possible architectural bias. Authors' zero-shot baselines performed significantly worse — [OpenReview discussion of 2507.05257](https://openreview.net/pdf/ea2b7a90e40507191ac122fb5aabc382faa44318.pdf) (as reported in search results)
- MemGUI-Bench (mobile GUI agents) uses seven hierarchical metrics in three dimensions: short-term memory fidelity (for example, information retention rate), cross-session learning (for example, failure recovery rate, rewarding faster recovery), and execution efficiency (step ratio, time and cost per step) — [MemGUI-Bench, arXiv 2602.06075](https://arxiv.org/pdf/2602.06075)
- Governance-level metrics proposed in MemGuard include post-task governance triggers and stale-record rates ([MemGuard, arXiv 2608.21867](https://arxiv.org/pdf/2608.21867)); thresholds are self-reported

### Inferences
- A practical "is it learning" test for a folder-based system: (1) hold out a set of tasks per folder; (2) measure first-attempt success before and after an approved memory update; (3) measure failure recovery across sessions (the MemGUI cross-session idea); (4) measure contradiction and duplicate counts in the memory store over time; (5) measure token cost per task as memory grows (context rot signal); (6) include a selective-forgetting test, so that deleted or superseded rules stop affecting output.
- A learning claim should be checked against a no-memory baseline and a retrieval-only baseline, since the OpenReview critique suggests that improvements may come from retrieval alone.

### Gaps
- No standard metric for "agent learned a rule" was found. The metrics above are inferred from benchmark design, not validated.
- LoCoMo and LongMemEval (mentioned as related work in MemoryAgentBench) were not checked.
- No public evaluation of CLAUDE.md-style learning loops was found.

## Fuentes principales (resumen)

- Anthropic, Effective context engineering for AI agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Manus, Context Engineering for AI Agents: Lessons from Building Manus — https://manus.im/en/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
- Claude Code memory docs — https://code.claude.com/docs/en/memory
- Claude Code subagents docs — https://code.claude.com/docs/en/sub-agents
- OWASP ASI06 — https://genai.owasp.org/agentic-applications-2026/asi06-memory-context-poisoning/
- MINJA, arXiv 2503.03704 — https://arxiv.org/abs/2503.03704
- MemoryAgentBench, arXiv 2507.05257 — https://arxiv.org/abs/2507.05257
- MemGUI-Bench, arXiv 2602.06075 — https://arxiv.org/pdf/2602.06075
- Governed Memory, arXiv 2603.17787 — https://arxiv.org/html/2603.17787
- MemArchitect, arXiv 2603.18330 — https://www.alphaxiv.org/abs/2603.18330
- SSGM, arXiv 2603.11768 — https://arxiv.org/pdf/2603.11768
- Kumiho, arXiv 2603.17244 — https://arxiv.org/pdf/2603.17244v1
- MemGuard, arXiv 2608.21867 — https://arxiv.org/pdf/2608.21867
- RegimeCouncil, arXiv 2611.22113 — https://arxiv.org/pdf/2611.22113
- Cline Memory Bank — https://docs.cline.bot/prompting/cline-memory-bank
- Cline rules (AGENTS.md) — https://docs.cline.bot/enterprise-solutions/configuration/infrastructure-configuration/rules
- Cursor rules — https://cursor.com/docs/rules
- OpenAI Agents SDK sessions — https://openai.github.io/openai-agents-python/sessions/
