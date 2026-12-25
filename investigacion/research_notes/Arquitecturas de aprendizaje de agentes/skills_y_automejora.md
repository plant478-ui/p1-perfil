# Skills libraries and self-improvement architectures for LLM agents

Scope note: this run had WebSearch and WebFetch only. `gh` access to `anthropics/skills` returned 403 (not attached to this session), and WebFetch could not resolve arxiv.org (DNS failure from the cloud session). Most measured numbers below come from search-result snippets and abstracts, not full papers. Items marked "snippet" should be verified against the paper before quoting in a final document.

## Key question 1: How do Anthropic Agent Skills and similar skill systems store and load know-how?

### Takeaway
Anthropic's Agent Skills are folders with a SKILL.md file (YAML frontmatter plus instructions) and optional bundled scripts and reference files. They rely on progressive disclosure: the agent sees only name and description at startup, loads the SKILL.md body when a skill is relevant, and loads bundled resources only when needed. The format is also published as an open spec at agentskills.io.

### Cited Findings
- Anthropic's engineering post presents progressive disclosure as the core design principle, with three levels: metadata, SKILL.md body, and bundled resources — [Anthropic Engineering](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) (Oct 2025; read via search summary, not full text)
- At runtime only the name and description from YAML frontmatter are shown to the model; the body and files load on demand — [Claude blog: Building agents with Skills](https://claude.com/blog/building-agents-with-skills-equipping-agents-for-specialized-work) (search summary)
- The open format spec describes three loading stages, with only name and description read at startup — [agentskills.io](https://agentskills.io/) (search summary)
- Startup cost per skill is reported inconsistently by third parties (roughly 30–100 tokens); treat as unofficial — [LevelUp article](https://levelup.gitconnected.com/why-skill-md-beats-stuffing-everything-into-a-prompt-dce29eef6fbe) (third-party, low confidence)
- Voyager's skill library is the earliest well-known precedent for the same idea: executable code skills stored with embeddings of their descriptions, retrieved by similarity, and added only after a task is confirmed complete — [Voyager arXiv 2305.16291](https://arxiv.org/abs/2305.16291)

### Inferences
- Skill systems are essentially a file-based version of the Voyager library: name and description act as the retrieval index, and the body is the payload. The main difference is that retrieval is done by the model reading descriptions, not by embedding search.
- Because skills are files, pruning and versioning fall to ordinary repo workflows (git diff, review), which is the mechanism for human approval of learned content.

### Gaps
- The anthropics/skills repo contents (exact folder conventions, example skills, scripts/ and references/ usage) could not be read: `gh` returned 403 and no alternative fetch succeeded. Needs a session with the repo attached.
- No measured results found for Agent Skills themselves (no published benchmark on skill reuse found in this run).
- Other agents' skill systems (e.g. Cursor rules, Codex AGENTS.md conventions) were not researched in this run.

## Key question 2: What research systems accumulate reusable know-how, and how do they store, retrieve, update and prune it?

### Takeaway
Across the systems below, the common design is: an external store (code, natural-language insights, playbooks, workflows, or the full agent code), a reflection or induction step that writes to it after feedback, and a retrieval or injection step at the next task. They differ in what is stored (code vs text vs whole agent) and how the store is pruned.

### Cited Findings
- **Voyager** (NVIDIA/Caltech et al., NeurIPS 2023): stores executable JavaScript skills indexed by description embedding; skills added only after verified success; retrieved for similar situations. Reported 3.1x more unique items, up to 15.3x faster tech-tree milestones, 2.3x longer travel vs prior SOTA — [arXiv 2305.16291](https://arxiv.org/abs/2305.16291), [project](https://voyager.minedojo.org) (figures from NeurIPS listing; the arXiv abstract gives 3.3x for items, so the figure differs by version)
- **Reflexion** (Shinn et al., arXiv 2303.11366, NeurIPS 2023): after failed trials, the agent writes verbal self-reflection into an episodic memory buffer used as context in later trials; no weight updates. Reported 91% pass@1 on HumanEval vs 80% for GPT-4 baseline, and +22% absolute on AlfWorld over strong baselines — [arXiv](https://arxiv.org/abs/2303.11366), [code](https://github.com/noahshinn024/reflexion). Authors note the method depends on LLM self-evaluation and has no guarantee.
- **ExpeL** (Zhao et al., arXiv 2308.10144, AAAI 2024): stores successful and failed trajectories in an experience pool, retrieves successful trajectories by task similarity, and extracts natural-language insights that are edited and voted on (add/edit/vote operations). Matches Reflexion on HotpotQA, beats it on ALFWorld, is weaker on WebShop; insights from HotpotQA transfer to FEVER — [arXiv](https://arxiv.org/abs/2308.10144), [project](https://andrewzh112.github.io/expel) (snippet-level detail)
- **ACE, Agentic Context Engineering** (Stanford/SambaNova/Berkeley, arXiv 2510.04618, ICLR 2026): context is a living playbook evolved by generator, reflector and curator roles. Explicitly targets brevity bias and context collapse (full LLM rewrites that shrink the context over time). Reported average gains of 10.6% on agent benchmarks and 8.6% on domain benchmarks, lower rollouts and cost, 86.9% lower adaptation latency on average; on AppWorld it matches IBM-CUGA on average and surpasses it on the test-challenge split while using DeepSeek-V3.1 — [arXiv](https://arxiv.org/abs/2510.04618), [ICLR](https://iclr.cc/virtual/2026/poster/10008343) (snippet-level; delta-update mechanics not verified from full text)
- **Dynamic Cheatsheet** (Suzgun et al., arXiv 2504.07952, EACL 2026): black-box LLM with persistent, self-curated memory of concise strategies and code snippets, updated at inference time; variants DC-Cumulative and DC-Retrieval & Synthesis (top-k similar past Q&A by embedding). Reported largest gains on math; Claude 3.5 Sonnet's AIME accuracy reported to more than double; +9% GPQA-Diamond, +8% MMLU-Pro (snippet-level) — [arXiv](https://arxiv.org/abs/2504.07952), [code](https://github.com/suzgunmirac/dynamic-cheatsheet)
- **Agent Workflow Memory** (Wang et al., arXiv 2409.07429, ICML 2025): induces reusable workflows (routines) from past trajectories, offline or online, and stores them in memory; workflows can compose. Online AWM reported to beat baselines by 8.9 to 14.0 absolute points as train-test gaps widen — [arXiv](https://arxiv.org/abs/2409.07429), [PMLR](https://proceedings.mlr.press/v267/wang25bx.html), [code](https://github.com/zorazrw/agent-workflow-memory)
- **Self-Refine** (Madaan et al., arXiv 2303.17651, NeurIPS 2023): same model drafts, critiques, and revises in a loop; no training; roughly 20% absolute average improvement over one-shot across seven tasks. This is within-episode refinement, not persistent learning — [arXiv](https://arxiv.org/abs/2303.17651), [project](https://selfrefine.info)
- **SICA, A Self-Improving Coding Agent** (Robeyns et al., Bristol/iGent, arXiv 2504.15228, ICLR 2025 SSI-FM workshop; NeurIPS 2025 submission listed): agent edits its own code; keeps an archive of prior agents and benchmark results; the best-performing agent acts as meta-agent. A follow-up paper reports SICA at 50.0% on SWE-Verified-60 versus DGM at 53.3% on the same subset — [arXiv](https://arxiv.org/abs/2504.15228), [code](https://github.com/MaximeRobeyns/self_improving_coding_agent)
- **Darwin Gödel Machine** (Zhang, Hu, Lu, Lange, Clune; arXiv 2505.22954, ICLR 2026 poster): self-modifying coding agent that proposes code changes, validates them empirically on benchmarks, and keeps an archive of all variants (open-ended, stepping stones). Reported SWE-bench performance rising from 20.0% to 50.0% over 80 iterations; ablation with a frozen meta-agent reached 39.0% — [arXiv](https://arxiv.org/abs/2505.22954), [code](https://github.com/jennyzzt/dgm) (snippet-level). Authors recommend sandboxing and human oversight.
- **GEPA** (Agrawal, Khattab et al., arXiv 2507.19457, ICLR 2026 oral): reflective prompt evolution, merges natural-language reflection on traces with multi-objective evolutionary search and a Pareto front of candidate prompts. v2 abstract: beats GRPO by 6% on average (up to 20%) with up to 35x fewer rollouts; beats MIPROv2 by over 10 points. v1 reported a different average (about 10%), so numbers changed across versions. Available in DSPy as dspy.GEPA — [arXiv](https://arxiv.org/abs/2507.19457), [code](https://github.com/gepa-ai/gepa)

### Inferences
- Storage unit differs: code (Voyager, SICA, DGM), text insights (Reflexion, ExpeL, Dynamic Cheatsheet, ACE), workflows (AWM), prompts (GEPA). Text stores are cheapest to audit by humans; code stores are verifiable by execution.
- Retrieval is mostly embedding similarity over task descriptions (Voyager, ExpeL, DC-RS, AWM-style). Few systems in this set prune aggressively; ACE and DGM address growth through curation and archive selection rather than deletion.
- Accepting an update only after verification (Voyager's success gate, DGM's benchmark gate) is the main guard against learning wrong lessons. Reflexion and Self-Refine lack that gate and rely on self-evaluation.

### Gaps
- Full text of ACE (delta update operator, exact prune/merge rules) and ExpeL (voting rule) not read; WebFetch to arxiv.org failed. Verify before describing mechanics in detail.
- No GitHub stars, maintenance status, or license checks were done (gh access limited).
- No direct comparison of storage size or token cost across systems beyond ACE's self-reported figures.

## Key question 3: Which patterns recur (generate, reflect, curate loops; delta updates vs rewrite; context collapse; human approval)?

### Takeaway
The recurring loop is generate, then reflect on feedback, then curate into a store. The strongest reported design choice is incremental (delta) curation rather than full LLM rewrites, because rewrites tend to collapse the context into shorter and less informative text. Human approval appears in DGM's safety recommendations and in file-based skills (review through version control), but none of the measured systems here reports a human-in-the-loop approval gate for each learned item.

### Cited Findings
- ACE names two failure modes of prior optimizers: brevity bias (prompts drift to short generic text) and context collapse (repeated rewrites shrink the context) — [arXiv 2510.04618](https://arxiv.org/abs/2510.04618) (snippet)
- ACE's curator adds, edits and merges bullets instead of regenerating the whole context (delta-style updates) — [arXiv 2510.04618](https://arxiv.org/abs/2510.04618) (snippet; mechanics to verify)
- Voyager adds skills only after success is confirmed — [arXiv 2305.16291](https://arxiv.org/abs/2305.16291)
- ExpeL refines insights by add, edit and vote operations — [ExpeL](https://arxiv.org/abs/2308.10144) (snippet)
- DGM: "empirical validation over proof"; sandboxing and human oversight recommended — [arXiv 2505.22954](https://arxiv.org/abs/2505.22954) (snippet)
- Self-Refine needs no training data or RL — [arXiv 2303.17651](https://arxiv.org/abs/2303.17651)

### Inferences
- A practical pattern for a file-based skill library: append-only bullets with IDs, edits by delta, a verification gate before merge, and a review step through git. This combines ACE's delta idea with Voyager's success gate and file-level human review.
- Self-evaluation without an external check (Reflexion, Self-Refine) is the weakest link; the systems with the best long-run results (Voyager, DGM) gate on external signals.

### Gaps
- No source found in this run that measures human approval of learnings versus automatic acceptance.
- Context collapse is described by ACE; no independent replication found.

## Key question 4: What measured gains and failure modes are reported?

### Takeaway
Reported gains are large on the authors' benchmarks (Reflexion HumanEval, ACE +10.6% agent benchmarks, GEPA up to 35x fewer rollouts, DGM 20% to 50% on SWE-bench), but numbers vary across versions and evaluation subsets, and most come from the authors themselves. Failure modes are: dependence on self-evaluation, brittle transfer across task distributions, brevity bias and context collapse, and safety risk of self-modifying code.

### Cited Findings
- Reflexion: depends on LLM self-evaluation; no formal guarantee of success — [arXiv 2303.11366](https://arxiv.org/abs/2303.11366)
- ExpeL: WebShop results weaker than Reflexion — [ExpeL](https://andrewzh112.github.io/expel) (snippet)
- AWM: gains shrink when train and test task distributions are close; online induction generalizes better as the gap widens — [ICML 2025](https://proceedings.mlr.press/v267/wang25bx.html)
- DGM: an ablation with a frozen meta-agent gained less (39.0% vs 50.0%); removing the archive also hurt; the authors assume benchmark score tracks self-modification ability; gains are tied to the frozen base model — [arXiv 2505.22954](https://arxiv.org/abs/2505.22954) (snippet)
- SICA vs DGM comparison: 50.0% vs 53.3% on SWE-Verified-60 in one follow-up paper, showing that baselines reported across papers are not directly comparable — [arXiv 2608 follow-up](https://arxiv.org/pdf/2608.03392) (search listing, not verified). A separate 2609 paper title suggests benchmark poisoning risk for self-modifying agents ("Reflections on Trusting Trust, Revisited") — [arXiv 2609.17817](https://arxiv.org/pdf/2609.17817) (title only; not read)
- GEPA: numbers differ between v1 and v2 of the same paper — [arXiv 2507.19457](https://arxiv.org/abs/2507.19457)
- Dynamic Cheatsheet: effects concentrated in math; gains on other tasks smaller — [arXiv 2504.07952](https://arxiv.org/abs/2504.07952) (snippet)

### Inferences
- Benchmark-specific gains are the norm; no source here shows a skill library improving results on unseen domains without retrieval tuning.
- Self-modifying systems carry a security risk (benchmarks or evaluators can be gamed or poisoned). Sandboxing and independent evaluation are needed.

### Gaps
- No longitudinal study found of a deployed skill library over months (the "late 2026" state of practice is not covered by these sources).
- Cost and token-overhead comparisons across the systems are incomplete; only ACE gives self-reported figures.
- Failure modes of Anthropic Agent Skills in production (e.g. stale skills, description mis-triggering) were not found in this run.
