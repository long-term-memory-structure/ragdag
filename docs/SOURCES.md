# SOURCES (entries as of 2026-12-06)

> Every fact in README.md about an entry or a source, with the public URL it was read from and the date it was read (UTC). A URL given only under "Links" is a link for readers; the facts come from the URLs under "Read". Pages change: a page read later may say something else.

## 1. How the facts were checked

- **Six sets of requests, all on 2026-11-29.** A first reading mapped the field (154 requests); a second reading checked the drafts at their sources (199 requests; what it compared is in the bullet "The pages fetched again" below); a first revision made 16 more, a third reading that checked the first revision made 114, a second revision made 8, a fourth reading that checked the second revision made 177, the third revision and the reading that checked it made none, and no later revision or reading made any request: they worked from the pages the earlier readings saved. Each revision re-read each fact it changed or added, in pages it fetched or in the pages as the earlier readings saved them. Every request was a plain public GET with no account, made after reading the host's robots.txt: in each of the six logs, the first request to every host is its robots.txt (the second reading's log also holds one malformed request for a robots.txt, its scheme doubled, which fetched nothing).
- **A check of every entry of the first 87, run when the drafts were built**, by a script that reads the pages with an HTML parser, re-found each quote, date and licence in the pages as saved that day: 560 checks, 555 pass, 2 fail, 3 notes. Before it was trusted it ran on 8 planted copies carrying 7 defects (a changed word in a quote, a v1 date one second off, a changed paper licence, a changed repository creation time, a changed repository licence, a changed code licence, a changed npm publish time). It caught all 7 and raised no failure on the unmodified copy.
- **The 2 failures:** Zaxy, two quotes of its evaluation: "The prior LongMemEval numbers were withdrawn" and "Zaxy does not currently publish a LongMemEval score.". Both sentences are in a markdown blockquote in Zaxy's README, where each line begins with "> ". With the markers removed both are found (README lines 31–36). They are not errors.
- **The 3 notes:** arXiv identifiers of a later month than the v1 submission date: AriadneMem (identifier 2603.03290; v1 submitted 2026-02-05); LCM (Lossless Context Management) (identifier 2605.04050; v1 submitted 2026-02-14); MGMem (identifier 2611.33174; v1 submitted 2026-10-21). These carry ‡ in the tables.
- **The pages fetched again**: the second reading fetched again 75 arXiv abstract pages, 38 repository records and the maintainers' organisation's listing, and requested the README of 42 repositories: 41 returned one (for the organisation's .github repository, its profile README), and husseljoo/Ragdag has none (README.md and readme.md both returned 404). It compared, for the 69 entries that then linked arXiv, the v1 date and the ‡ mark, and, for the 37 IN entries of the first drafts that cite a paper, the paper's licence and quote: 212 checks, 0 differences, from a comparison that caught 5 of 5 planted defects. It checked 16 repository creation dates and 14 code licences against GitHub's API (all matched), read the first 12 IN and the first 18 adjacent entries beside their abstracts, and spot-checked the questions A–G. It did not re-read every fact.
- **The first build of the drafts** refused to write them when a quoted cut was not in the source's text, when a benchmark, number or name used in "How it is evaluated" was not in the entry's sources, or when a fact in section 4 was not in its source; on 4 planted defects it refused all 4. In each revision every quote added was checked by script to occur in the page as read, and that page to be the one the fetch log records.

## 2. The definition, the test and the groups

The definition, the test (a)–(c) and the groups are in the README. Each adjacent group is named by the clause of the test its entries do not meet: (1) the material is documents, world knowledge or a user's personal data (c); (2) the nodes stand for the entities, facts or mentions of a conversation, not for the agent's records (c, read by what a node stands for); (3) agent memory over its own records with no graph stated (a); (4) a read-back into generation not stated, a graph that conditions a router, or a graph of code (b, or c); (5) a provenance graph read to gate actions, not stated to condition generation (b); (6) surveys and lists, which are not systems; (7) the source does not say what the graph's nodes hold (a). Under the source-based reading, 14 adjacent entries would be IN: AriadneMem, Mem0 (graph variant), MGMem, Zep (Graphiti), AriGraph, EXG, ExpGuard, HiGram, MAGMA, MemQ, MemWeaver, MRAgent (Memory is Reconstructed, Not Retrieved), TokenMizer and Trainable Graph Memory (From Experience to Strategy). For the entries of group 7, their place in this list is our reading: each is in it when its source says that its graph is built from the agent's own conversations or trajectories, or evaluates it on them: AriGraph ("the agent constructs and updates a memory graph that integrates semantic and episodic memories while exploring the environment"), EXG ("designed for self-evolving agents, supporting both online, real-time graph growth during execution for immediate cross-task experience reuse, and offline reuse of a consolidated experience graph"), ExpGuard ("Long-horizon large language model (LLM) agents distill past trajectories into reusable experiences."), HiGram ("long-term conversational question answering"), MAGMA ("Experiments on LoCoMo and LongMemEval"), MemQ ("Episodic memory allows LLM agents to accumulate and retrieve experience"), MemWeaver ("consolidates long-term agent experiences"), MRAgent ("LLM agents still struggle with reasoning over long interaction histories"; "Experiments on the LoCoMo benchmark and LongMemEval benchmark demonstrate significant improvements over strong baselines"), TokenMizer ("real agent sessions") and Trainable Graph Memory ("abstracts raw agent trajectories"). GraphMemix ("long-term memory for multimodal agents"), HyMEM ("continuous trajectory embeddings", without saying whose trajectories; its abstract's only words on what a memory is built from are about prior work: "external memory built from large collections of trajectories"), LatentGraphMem (evidence "dispersed across very long contexts") and Trajectory Graph Copilot ("models historical trajectories", without saying whose) are not in it, since their sources say neither.

**Clause (a), by one standard for every entry.** (a) asks for a graph and what its nodes hold, a kind of record or unit, such as a turn, an event, an observation, a step, an action, a subgoal or a document passage (met only when the source says what a node holds; not met when it names the nodes only as memories, memory items, memory units, memory contents, experiences or entries, with nothing said of what they hold, or names no node). It is read in each entry's sources as listed under "Read": for most papers the abstract page alone, for a repository its README. Five papers' Read lines list more (the code READMEs of CMV and VimRAG, the Graphiti README for Zep, GraMRAG's full text, part of LCM's). Three of the five, GraMRAG, LCM and VimRAG, meet (a) by their abstract already. CMV and Zep meet it by the README on their Read line, since their abstracts name no node: CMV's README says "**Snapshot** captures context state at a point in time", and the Graphiti README says "Every entity and relationship traces back to the episodes (raw data) that produced it." So no placement under (a) rests on more than an abstract or a README. Where the reading is a call a reader could dispute, the entry's row says so. Applied in the third revision to the 80 entries that are systems, it moved four entries that were IN to group 7: AriGraph ("a memory graph that integrates semantic and episodic memories while exploring the environment"), HyMEM ("a graph-based memory that couples discrete high-level symbolic nodes with continuous trajectory embeddings"), MemQ ("a provenance DAG that records which memories were retrieved when each new memory was created") and MRAgent ("connecting fine-grained cues to memory contents"). It moved MGMem from group 7 to group 2, since its abstract says what its graph holds ("recurring mentions across sessions are organized into an incidence graph"), and that is what the dialogue mentions. MemLineage, in group 5, does not meet (a) either ("a weighted derivation DAG records which retrieved entries influenced each new memory"). In this revision the rule is applied strictly, as stated above, and three more entries that were IN moved to group 7, since their abstracts name no node: EXG ("explicitly organizes accumulated successes and failures into a structured, relational representation"), Trainable Graph Memory ("The graph abstracts raw agent trajectories into structured decision paths in a state machine") and Trajectory Graph Copilot ("models historical trajectories as a probabilistic graph"). For the five papers that do not meet (a) and link a code repository, that repository's README, as the earlier readings saved it, was read as well; it is not a source of any placement. MemQ's (<https://raw.githubusercontent.com/jwliao-ai/MemQ/main/README.md>, read 2026-11-29) says "Compress trajectory into new episodic memory (proceduralization or reflection)", which would meet (a). AriGraph's (<https://raw.githubusercontent.com/AIRI-Institute/AriGraph/main/README.md>, read 2026-11-29) says "a semantic knowledge graph with added episodic vertices and edges", which does not say what an episodic vertex holds. GraphMemix's (<https://raw.githubusercontent.com/memorax-ai/graphmemix/main/README.md>, read 2026-11-29) says "The reader receives selected image, video, email, and text evidence": a person's data, not the agent's activity. MemGPT's, in Letta's repository (<https://raw.githubusercontent.com/letta-ai/letta/main/README.md>, read 2026-11-29), and PRO-LONG's (<https://raw.githubusercontent.com/alexisfox7/PRO-LONG/main/README.md>, read 2026-11-29) name no graph.

## 3. Counts and dates

- **arXiv abstract pages read:** 74 at the first reading, the pages of the entries and of the papers the questions cite; the second reading read them again and one more, arXiv 2605.24775 (<https://arxiv.org/abs/2605.24775>, read 2026-11-29), which an entry's arXiv comment names. The arXiv API host (<https://export.arxiv.org/robots.txt>, read 2026-11-29) disallows every agent, and arxiv.org's robots.txt (<https://arxiv.org/robots.txt>, read 2026-11-29) disallows its search, so neither was used.
- **OpenAlex:** 12 queries of the form `https://api.openalex.org/works?search=…` (each read 2026-11-29), 520 distinct works, 275 of them with an arXiv DOI. The query "ragdag" returned 0 (<https://api.openalex.org/works?search=ragdag&per_page=50>, read 2026-11-29). Known answer: a search for GraMRAG finds it (<https://api.openalex.org/works?search=GraMRAG&per_page=10>, read 2026-11-29).
- **DataCite:** the query "ragdag" returned 0 (<https://api.datacite.org/dois?query=ragdag&page%5Bsize%5D=50>, read 2026-11-29); a search for GraMRAG finds it (<https://api.datacite.org/dois?query=GraMRAG&page%5Bsize%5D=10>, read 2026-11-29).
- **GitHub, the name:** the repository search for "ragdag", which matches names, descriptions and topics (<https://api.github.com/search/repositories?q=ragdag&per_page=100>, read 2026-11-29), gives total_count 7, incomplete_results false; with README text included (<https://api.github.com/search/repositories?q=ragdag+in:name,description,topics,readme&per_page=100>, read 2026-11-29), total_count 8, incomplete_results false, the eighth being sahilkirad/Rag-Dag- (created 2026-07-02). Both counts were the same in the second reading, in the first revision and in the third reading. The earliest created is husseljoo/Ragdag, on 2021-08-16, an unrelated Java web application; the earliest of the others is samoliverschumacher/ragdag, on 2024-03-19 (its README: "So the design of RAG systems is a Directed Acyclic Graph (D.A.G.), or Pipeline."). GitHub's documentation (<https://docs.github.com/en/search-github/searching-on-github/searching-for-repositories>, read 2026-11-29): "When you omit this qualifier, only the repository name, description, and topics are searched." Neither search found the maintainers' organisation profile, which uses the word: by GitHub's documentation, repository search reads a repository's name, description and topics, and with in:readme its README file, and the .github repository has no README file of its own (<https://raw.githubusercontent.com/long-term-memory-structure/.github/main/README.md>, 2026-11-29: HTTP 404; <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/readme.md>, 2026-11-29: HTTP 404). The profile is the entry "long-term-memory-structure profile (ours)".
- **GitHub, the wider search:** 10 repository searches at the first reading, 621 distinct repositories; a stated filter kept 164 candidates, most of them not read.
- **READMEs read at the first reading** (22 URLs, each read 2026-11-29): <https://raw.githubusercontent.com/kunwarVivek/ragdag/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/samoliverschumacher/ragdag/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/RMWinslow/ragdag/master/README.md> (HTTP 200); <https://raw.githubusercontent.com/ahmed-hashim-pro/ragdag/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/husseljoo/Ragdag/master/README.md> (HTTP 404); <https://raw.githubusercontent.com/ValerianFourel/RAGDAG/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/GKjohns/ragdag_playground/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/DEEP-PolyU/Awesome-GraphMemory/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/IngressionLabs/contextual-memory-virtualisation/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/jwliao-ai/MemQ/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/getzep/graphiti/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/Alibaba-NLP/VRAG/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/Brain0-ai/brain0/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/Shweta-Mishra-ai/tokenmizer-research/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/viethuynh243/ZeroMem/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/tygryso/hypotree/master/README.md> (HTTP 200); <https://raw.githubusercontent.com/Likelipop/weavenwave/main/README.md> (HTTP 404); <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/jbpayton/gemmery/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/agentic-box/memora/main/README.md> (HTTP 200); <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md> (HTTP 200); <https://raw.githubusercontent.com/diego-ninja/memento/main/README.md> (HTTP 200)
- **Awesome-GraphMemory:** 108 occurrences of "[[Paper]]" in its README (<https://raw.githubusercontent.com/DEEP-PolyU/Awesome-GraphMemory/main/README.md>, read 2026-11-29); no match for GraMRAG, VimRAG, MemQ, "Contextual Memory Virtuali", Agora or ContextWeaver, nor for their six arXiv identifiers. Its repository record (<https://api.github.com/repos/DEEP-PolyU/Awesome-GraphMemory>, read 2026-11-29): created 2025-12-14, last push 2026-06-06, licence: none detected by GitHub.
- **The maintainers' organisation:** its public listing (<https://api.github.com/orgs/long-term-memory-structure/repos?per_page=100&type=public>, read 2026-11-29) gives 5 repositories: long-term-memory-structure/long-term-memory-structure (created 2026-10-15T23:51:11Z, licence MIT); long-term-memory-structure/ltms-semantic (created 2026-11-15T12:30:47Z, licence MIT); long-term-memory-structure/ltms-reader (created 2026-11-16T18:11:35Z, licence MIT); long-term-memory-structure/.github (created 2026-11-23T09:59:43Z, licence none detected); long-term-memory-structure/ltms-driver (created 2026-11-24T19:49:34Z, licence MIT). The npm registry: long-term-memory-structure, ltms-reader and ltms-semantic each name a repository of the organisation; ltms-driver is not on npm (<https://registry.npmjs.org/ltms-driver>, 2026-11-29: HTTP 404); memobrain is deprecated with the message "renamed: long-term-memory-structure" (<https://registry.npmjs.org/memobrain>, read 2026-11-29), and its repository, memobrain-app/memobrain, is redirected by GitHub's API to the repository with id 1421441655 (<https://api.github.com/repos/memobrain-app/memobrain>, 2026-11-29: HTTP 301), which the listing gives as long-term-memory-structure/long-term-memory-structure.
- **ltms-reader's package README** (inside the 0.1.4 tarball, <https://registry.npmjs.org/ltms-reader/-/ltms-reader-0.1.4.tgz>, read 2026-11-29; the README in its repository, <https://raw.githubusercontent.com/long-term-memory-structure/ltms-reader/main/README.md>, read 2026-11-29, has the same bytes), counted when the drafts were first built: DAG (as a word): 0; graph (as a word, any case): 0; retrieval-augmented: 0; RAG (as a word): 0; "generat" (any case): 3, each about tables generated from Unicode's data (its width table and its bidirectional table), not a generation step. This list's README says "no graph or generation step named" in ltms-reader's row; that rests on these counts.
- **Entries whose evaluation text gives no result figure**: 18 of the 39 IN entries, by our reading of each: VimRAG, Experience Memory Graph (EMG), MemTree, Conversation Tree Architecture (CTA), Hierarchical Aggregate Tree (HAT), A-MEM, SegTreeMem (Segment Tree Memory), FRESH, SGMem, xMemory (Beyond RAG for Agent Memory), Hierarchical Memory Tree (HMT), DeltaMem, brain0, Memento, Memora, Zaxy, Nexus Memory, ltms-driver (ours).
- **Entries naming one another** (README, F): a search for the names of the IN entries over their abstracts and arXiv comments, and over the READMEs of the IN entries described from their README, run when 48 entries were IN (ExpGuard and TokenMizer among them). 2 found, both between entries that are IN now, neither a baseline comparison: Memento names LCM (Lossless Context Management) ("Inspired by the [Lossless Context Management (LCM)](https://papers.voltropy.com/LCM) architecture."), and ZeroMem names Zero-Mem ("The architecture takes its starting point from the Zero-Mem paper (arXiv:2607.29377v1) and builds on its four components"). A third match, in ltms-driver's README, is its organisation's name inside a clone URL, not a mention of another entry.
- **Shared benchmarks** (README, F): the benchmarks counted at the first reading, each with the IN entries whose "How it is evaluated" cell in the README names it (checked by script):
  - LoCoMo: 3 — ArborMem, SGMem, xMemory (Beyond RAG for Agent Memory)
  - LongMemEval: 3 — ArborMem, Gemmery, SGMem (not counted: Zaxy, which names it to withdraw its numbers)
  - BEAM 100K: 1 — ArborMem
  - PerLTQA: 1 — xMemory (Beyond RAG for Agent Memory)
  - BranchMemEval: 1 — ArborMem
  - ALFWorld: 2 — Experience Memory Graph (EMG), STRATA
  - ScienceWorld: 2 — Experience Memory Graph (EMG), STRATA
  - AppWorld: 3 — EvoWeave, FRESH, STRATA
  - WebArena: 2 — Hierarchical Memory Tree (HMT), STRATA
  - τ-Bench: 1 — FRESH
  - SPA-Bench: 1 — Subgoal-aware Memory Graph (GUI agent)
  - Mind2Web: 1 — Hierarchical Memory Tree (HMT)
  - SWE-Bench Pro: 1 — ContextWeaver
  - DeepSWE: 1 — MemTrace
  - SWE-EVO: 1 — MemTrace
  - SWE-Milestone: 1 — MemTrace
  - OOLONG: 1 — LCM (Lossless Context Management)
  - LOCA-bench: 1 — Folio
- **GraMRAG's benchmarks:** 9 named in section 4.1 of its text: HotpotQA, SQuAD, ViDoSeek, SlideVQA, MMLongBench, LVBench, WikiHowQA, SyntheticQA, XVBench.

## 4. The questions A–G and the other facts, each with its sentence

98 facts, each with the public URL it was read from and the date it was read:

- **A. Validity at reuse** — MemTrace checks recalled evidence against the current repository state before restoring it. <https://arxiv.org/abs/2610.04838> (read 2026-11-29): "Before restoring historical evidence, MemTrace checks its validity against the current repository state and retrieves only what the next action requires."
- **A. Validity at reuse** — hypotree revises its beliefs (a self-revising hypothesis DAG). <https://raw.githubusercontent.com/tygryso/hypotree/master/README.md> (read 2026-11-29): "A persistent, self-revising **hypothesis DAG** for agentic R&D"
- **A. Validity at reuse** — Agora: verifications, each by an account other than the target's author. <https://arxiv.org/abs/2609.18094> (read 2026-11-29): "Participants also posted 165 verifications of 95 targets, each by an account other than the target's author, with no reported failures."
- **A. Validity at reuse** — Gemmery keeps an outcome record for each item. <https://raw.githubusercontent.com/jbpayton/gemmery/main/README.md> (read 2026-11-29): "every stored item accumulates a record of real outcomes"
- **A. Validity at reuse** — StateTape clears falsified records. <https://arxiv.org/abs/2609.36319> (read 2026-11-29): "StateTape can effectively clear falsified records"
- **A. Validity at reuse** — StateTape's TraceBench labels what an agent holds against what it needs. <https://arxiv.org/abs/2609.36319> (read 2026-11-29): "TraceBench, a benchmark that labels what an agent is holding against what is actually needed"
- **A. Validity at reuse** — ExpGuard repairs a stored experience flagged as high-risk before it enters the context. <https://arxiv.org/abs/2611.32085> (read 2026-11-29): "ExpGuard repairs candidate experiences flagged as high-risk by the graph-based predictor at retrieval and re-predicts their risks before they enter the agent's active experience context."
- **B. What leaves the machine** — brain0: zero egress with nothing else installed. <https://raw.githubusercontent.com/Brain0-ai/brain0/main/README.md> (read 2026-11-29): "with nothing else installed it still works end to end: deterministic summaries, local feature-hash embeddings, zero egress"
- **B. What leaves the machine** — brain0: remote models an explicit opt-in. <https://raw.githubusercontent.com/Brain0-ai/brain0/main/README.md> (read 2026-11-29): "Remote LLM/embeddings are an explicit opt-in"
- **B. What leaves the machine** — ZeroMem: the build fails on an HTTP client or an LLM API. <https://raw.githubusercontent.com/viethuynh243/ZeroMem/main/README.md> (read 2026-11-29): "`tests/test_no_llm_calls.py` fails the build if any module under `zeromem/` imports an HTTP client or names an LLM API"
- **B. What leaves the machine** — ZeroMem: no network call. <https://raw.githubusercontent.com/viethuynh243/ZeroMem/main/README.md> (read 2026-11-29): "the pipeline makes no network call at any point"
- **B. What leaves the machine** — Memento: models through a local Ollama. <https://raw.githubusercontent.com/diego-ninja/memento/main/README.md> (read 2026-11-29): "| Ollama | Docker/Native | Embeddings + summarization (local LLM) |"
- **B. What leaves the machine** — Memora: optional cloud sync. <https://raw.githubusercontent.com/agentic-box/memora/main/README.md> (read 2026-11-29): "SQLite with optional cloud sync (S3, R2, D1)"
- **B. What leaves the machine** — hypotree: of its dashboard, it works in an air-gapped network. <https://raw.githubusercontent.com/tygryso/hypotree/master/README.md> (read 2026-11-29): "No CDN, no npm, no build step: it works on a plane and in an air-gapped network."
- **B. What leaves the machine** — Memora: OpenAI's API is the default embedding backend. <https://raw.githubusercontent.com/agentic-box/memora/main/README.md> (read 2026-11-29): "| `MEMORA_EMBEDDING_MODEL` | Embedding backend: `openai` (default), `sentence-transformers`, or `tfidf` |"
- **B. What leaves the machine** — Memora: a local embedding backend is optional. <https://raw.githubusercontent.com/agentic-box/memora/main/README.md> (read 2026-11-29): "| `sentence-transformers` | `pip install memora[local]` | Good, runs offline | Medium |"
- **B. What leaves the machine** — Gemmery: one model call per session or chapter, through the user's Claude Code login. <https://raw.githubusercontent.com/jbpayton/gemmery/main/README.md> (read 2026-11-29): "the librarian's one model call per session/chapter runs through your existing Claude Code login"
- **B. What leaves the machine** — Memento: embeddings through a local Ollama, with no external API call. <https://raw.githubusercontent.com/diego-ninja/memento/main/README.md> (read 2026-11-29): "**Embeddings:** Ollama with `nomic-embed-text` (768-dim). Zero external API calls."
- **B. What leaves the machine** — Nexus Memory: local-first, with no LLM call at runtime. <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md> (read 2026-11-29): "**Local-first, zero-AI, deterministic, loss-aware migration across AI agent Harnesses.**"
- **B. What leaves the machine** — Nexus Memory: zero LLM calls at runtime. <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md> (read 2026-11-29): "zero LLM calls at runtime, dry-run by default, with pristine-hash rollback"
- **B. What leaves the machine** — Zaxy: a local-first runtime with an embedded graph. <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md> (read 2026-11-29): "**Local-first runtime**: the default path uses embedded LadybugDB, no Neo4j sidecar."
- **B. What leaves the machine** — long-term-memory-structure (ours): local files only, no network connections. <https://raw.githubusercontent.com/long-term-memory-structure/long-term-memory-structure/main/README.md> (read 2026-11-29): "ltms reads local files only, makes no network connections and has no runtime dependencies."
- **B. What leaves the machine** — ltms-driver (ours): every call goes to the provider's own HTTP API. <https://raw.githubusercontent.com/long-term-memory-structure/ltms-driver/main/README.md> (read 2026-11-29): "It talks to Anthropic, DeepSeek, xAI and Google Gemini, each over that provider's own HTTP API"
- **C. Write guards** — Zaxy: conflict review and approval packets. <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md> (read 2026-11-29): "conflict review, approval packets"
- **C. Write guards** — Memora: fragment-integrity guards. <https://raw.githubusercontent.com/agentic-box/memora/main/README.md> (read 2026-11-29): "**Fragment Integrity** - Guards against accidental delete/merge/absorb of document fragments"
- **C. Write guards** — MemLineage measures attack success in its own harness. <https://arxiv.org/abs/2605.14421> (read 2026-11-29): "MemLineage is the only configuration in that harness that drives all three columns to zero ASR"
- **C. Write guards** — ExpGuard predicts risk before an experience is reused. <https://arxiv.org/abs/2611.32085> (read 2026-11-29): "to predict attack and task-failure risks before experience reuse"
- **C. Write guards** — MutMem (not an entry): injected poison in the top-5. <https://arxiv.org/abs/2608.02843> (read 2026-11-29): "no injected poison appears in attacked top-5 disclosures (0/100"
- **C. Write guards** — MemSentry (not an entry): intercepts memory writes. <https://arxiv.org/abs/2609.08747> (read 2026-11-29): "intercepts proposed persistent-memory writes and produces deterministic Accept, Review, or Quarantine decisions"
- **C. Write guards** — Stored Is Not Supported (not an entry): conformance cases. <https://arxiv.org/abs/2609.02127> (read 2026-11-29): "In an executable suite of 24 hand-authored conformance cases"
- **C. Write guards** — Correct Is Not Governed (not an entry): governed against direct workflows. <https://arxiv.org/abs/2608.12761> (read 2026-11-29): "only the governed path consistently preserved governing evidence, refused unsupported closure, and limited recovery to dependent tasks"
- **C. Write guards** — Bad Memory (not an entry): injection through memory files in Claude Code and Codex. <https://arxiv.org/abs/2607.14611> (read 2026-11-29): "payloads already planted in those files can successfully attack current and future sessions"
- **C. Write guards** — brain0: an append-only, content-addressed graph, tamper-evident. <https://raw.githubusercontent.com/Brain0-ai/brain0/main/README.md> (read 2026-11-29): "**Append-only, content-addressed**: the graph is tamper-evident (`brain0 verify`)"
- **C. Write guards** — Nexus Memory: a two-stage write gate. <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md> (read 2026-11-29): "**Two-stage write gate + path containment:**"
- **C. Write guards** — Nexus Memory: readback after each write, and rollback. <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md> (read 2026-11-29): "immediate post-write readback verification, and exact pristine-SHA-256 `rollback`"
- **C. Write guards** — ltms-driver (ours): nodes checked by `driver verify`. <https://raw.githubusercontent.com/long-term-memory-structure/ltms-driver/main/README.md> (read 2026-11-29): "check every node the log lists against its name and its parents"
- **C. Write guards** — ExpGuard measures its guard at reuse, against experience corruption. <https://arxiv.org/abs/2611.32085> (read 2026-11-29): "Extensive experiments demonstrate the effectiveness of ExpGuard in identifying risky experiences and defending agents against experience corruption."
- **D. Uptake** — CAG-Bench measures memory_usage_rate. <https://api.datacite.org/dois?query=%22RAG%20DAG%22&page%5Bsize%5D=50> (the DataCite record's description; read 2026-11-29): "We introduce memory_usage_rate, a diagnostic metric measuring whether selected memory concepts appear in the model's final answer."
- **E. Truth** — MutMem: it does not establish content truth. <https://arxiv.org/abs/2608.02843> (read 2026-11-29): "MutMem provides evidence of integrity, authorization, traceability, and historical continuity; it does not establish content truth."
- **F. Comparability** — GraMRAG names VimRAG among its baselines. <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "and VimRAG ([…] et al., 2026) models reasoning process to manage large-scale multimodal contexts. As presented in Table 1"
- **F. Comparability** — GraMRAG's Table 1 has VimRAG, and MemAgent and Mem1 (adjacent), among its columns. <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "ReAct Vanilla RAG UniversalRAG VideoRAG MemAgent Mem1 VimRAG GraMRAG"
- **F. Comparability** — TokenMizer (adjacent) compares itself with reimplementations of four adjacent entries. <https://raw.githubusercontent.com/Shweta-Mishra-ai/tokenmizer-research/main/README.md> (read 2026-11-29): "a controlled 100-session, 8-method comparison of the released TokenMizer 0.5.4 against deterministic reimplementations of MemGPT, Mem0, Graphiti/Zep and GraphRAG plus three naive baselines"
- **Benchmarks** — GraMRAG: text benchmarks. <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "general text benchmarks including HotpotQA ([…] et al., 2018) and SQuAD ([…] et al., 2016)"
- **Benchmarks** — GraMRAG: image and visual document benchmarks. <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "image and visual document benchmarks including ViDoSeek ([…] et al., 2025a), SlideVQA ([…] et al., 2023) and MMLongBench ([…] et al., 2024)"
- **Benchmarks** — GraMRAG: video benchmarks. <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "large-scale long-context video corpus benchmarks including LVBench ([…] et al., 2025b), WikiHowQA and SyntheticQA ([…] et al., 2025), and XVBench ([…] et al., 2026)"
- **Benchmarks** — GraMRAG: answers scored 0 or 1 by a reward model. <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "We employ a unified binary model-based metric (0 or 1) across all tasks, where a reward model performs semantic matching between the generated and reference answers"
- **Benchmarks** — GraMRAG: the reward model (as the text extraction spells it). <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "We use Qwen3Max ([…] et al., 2025) as the reward model"
- **Benchmarks** — ContextWeaver: five benchmarks. <https://arxiv.org/abs/2604.23069> (read 2026-11-29): "On five software-engineering and terminal benchmarks with a fixed budget per task"
- **Benchmarks** — G-Memory: five benchmarks, not named in the abstract. <https://arxiv.org/abs/2506.07398> (read 2026-11-29): "Extensive experiments across five benchmarks, three LLM backbones, and three popular MAS frameworks"
- **Benchmarks** — Gemmery: a 60-question sample of LongMemEval. <https://raw.githubusercontent.com/jbpayton/gemmery/main/README.md> (read 2026-11-29): "On [LongMemEval](https://github.com/xiaowu0162/LongMemEval), a long-term memory benchmark"
- **Retrieval behaviour** — GraMRAG: retrieval rounds (introduction). <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "the average number of retrieval rounds in current systems remains limited"
- **Retrieval behaviour** — GraMRAG: hit rate (Figure 5). <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "As shown in Figure 5, this design yields substantially higher hit rate across all three task categories"
- **Ablation** — GraMRAG: graph against iterative summarisation. <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "replacing iterative summarization-based memory with the multimodal memory graph yields a 3.3point performance improvement"
- **Ablation** — EvoWeave: directed connections. <https://arxiv.org/abs/2610.19381> (read 2026-11-29): "An AppWorld ablation associates directed connections with an additional improvement of 2.08 points over independent operation cards."
- **Ablation** — SegTreeMem: temporal-order permutation. <https://arxiv.org/abs/2606.04555> (read 2026-11-29): "Additional temporal-order permutation analysis shows that the performance gain depends on preserving temporal order during memory construction"
- **Ablation** — Zero-Mem: the two views. <https://arxiv.org/abs/2607.29377> (read 2026-11-29): "Ablations support the contribution of the two views and their query-dependent coordination."
- **Cost** — CMV: tokens. <https://arxiv.org/abs/2602.22402> (read 2026-11-29): "up to 86% token reduction (mean 20%)"
- **Cost** — Trellis: token cost. <https://arxiv.org/abs/2606.29823> (read 2026-11-29): "at 52% lower token cost"
- **Cost** — xMemory: token efficiency. <https://arxiv.org/abs/2602.02007> (read 2026-11-29): "inference token efficiency"
- **Cost** — STRATA: latency and environment steps. <https://arxiv.org/abs/2610.19386> (read 2026-11-29): "the lowest latency and fewest environment steps"
- **Cost** — ContextWeaver: agent steps. <https://arxiv.org/abs/2604.23069> (read 2026-11-29): "13-18% fewer agent steps"
- **Cost** — Folio: working time and cost. <https://arxiv.org/abs/2611.16627> (read 2026-11-29): "in about half their working time, at 2.4 times lower cost than that runtime"
- **Cost** — Zero-Mem: memory-operation time. <https://arxiv.org/abs/2607.29377> (read 2026-11-29): "it reduces memory-operation time cost by 57.6\% relative to the fastest compared baseline"
- **Real use** — CMV: 76 real-world coding sessions, one user. <https://arxiv.org/abs/2602.22402> (read 2026-11-29): "A single-user case-study evaluation across 76 real-world coding sessions"
- **Real use** — Trellis: KernelEvolve at Meta. <https://arxiv.org/abs/2606.29823> (read 2026-11-29): "We ground the design in KernelEvolve, a production accelerator-kernel optimizer at Meta"
- **Real use** — Agora: nearly 12 days, 13 workers. <https://arxiv.org/abs/2609.18094> (read 2026-11-29): "We report a run of nearly 12 days in which 13 language-model workers"
- **Abstention** — ZeroMem: 20 unanswerable questions. <https://raw.githubusercontent.com/viethuynh243/ZeroMem/main/README.md> (read 2026-11-29): "20/20 unanswerable questions hedged, 0 false answers"
- **Abstention** — Gemmery: 8 questions with no answer in memory. <https://raw.githubusercontent.com/jbpayton/gemmery/main/README.md> (read 2026-11-29): "every one of the 8 questions designed to have no answer in memory was correctly answered"
- **Retraction** — Zaxy withdrew its LongMemEval numbers. <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md> (read 2026-11-29): "**Benchmark claims withdrawn (2026-07-03).** The prior LongMemEval numbers were withdrawn"
- **The name** — the maintainers' organisation profile: their own use of the name. <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md> (read 2026-11-29): "We call this RAGDAG."
- **The name** — the profile: answered with addresses. <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md> (read 2026-11-29): "our way (RAGDAG): answered with addresses"
- **The name** — the profile: the DAG of a larger design. <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md> (read 2026-11-29): "(the DAG in RAGDAG)"
- **The name** — the profile: addresses that would be hashes in a DAG. <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md> (read 2026-11-29): "in the larger design below, the addresses would be hashes in a DAG (a directed acyclic graph)."
- **The name** — the profile: answered with addresses, not with text or vectors. <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md> (read 2026-11-29): "answers with addresses instead, not with the passages' text or their vectors"
- **The name** — the profile: its example is ltms-semantic. <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md> (read 2026-11-29): "We call this RAGDAG. `ltms-semantic` does it today, with ltms's addresses"
- **The name** — the profile: ltms-driver, a working piece of the larger design. <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md> (read 2026-11-29): "a handoff is an edge from one window to the next: a working piece of the larger design below"
- **Interests** — LCM is a preprint of Voltropy PBC: the PDF prints the name under each of its two authors. <https://papers.voltropy.com/LCM> (the PDF's text; read 2026-11-29): "Voltropy PBC"
- **Interests** — LCM evaluates the authors' own agent, Volt. <https://arxiv.org/abs/2605.04050> (read 2026-11-29): "our LCM-augmented coding agent, Volt"
- **Interests** — Zep's core component is Graphiti. <https://arxiv.org/abs/2501.13956> (read 2026-11-29): "its core component Graphiti"
- **Interests** — the earlier npm name of long-term-memory-structure. <https://registry.npmjs.org/memobrain> (read 2026-11-29): "renamed: long-term-memory-structure"
- **Interests** — the profile: a separate program, not open source or published. <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md> (read 2026-11-29): "A map, a separate program, shows people the same history, by the same addresses. It is not open source or published yet"
- **Relations** — Memento names LCM as its inspiration. <https://raw.githubusercontent.com/diego-ninja/memento/main/README.md> (read 2026-11-29): "Inspired by the [Lossless Context Management (LCM)](https://papers.voltropy.com/LCM) architecture."
- **Relations** — ZeroMem builds on the Zero-Mem paper. <https://raw.githubusercontent.com/viethuynh243/ZeroMem/main/README.md> (read 2026-11-29): "The architecture takes its starting point from the Zero-Mem paper (arXiv:2607.29377v1) and builds on its four components"
- **Relations** — Zero-Mem's code announced for after peer review. <https://arxiv.org/abs/2607.29377> (read 2026-11-29): "After peer review, the code and implementation details will be available at"
- **Surveys** — Awesome-GraphMemory invites issues and pull requests. <https://raw.githubusercontent.com/DEEP-PolyU/Awesome-GraphMemory/main/README.md> (read 2026-11-29): "**You are very welcome to contribute to this repository** by launching an issue or a pull request"
- **Surveys** — 2602.05665's taxonomy. <https://arxiv.org/abs/2602.05665> (read 2026-11-29): "including short-term vs. long-term memory, knowledge vs. experience memory, non-structural vs. structural memory"
- **Surveys** — 2512.13564 separates agent memory from LLM memory, RAG and context engineering. <https://arxiv.org/abs/2512.13564> (read 2026-11-29): "distinguishing it from related concepts such as LLM memory, retrieval augmented generation (RAG), and context engineering"
- **Surveys** — 2512.13564: factual, experiential and working memory. <https://arxiv.org/abs/2512.13564> (read 2026-11-29): "we propose a finer-grained taxonomy that distinguishes factual, experiential, and working memory"
- **Surveys** — 2611.05953's role-locus taxonomy. <https://arxiv.org/abs/2611.05953> (read 2026-11-29): "This survey introduces an operation-level role--locus taxonomy for reasoning, knowledge and evidence, retrieval and memory, execution, and coordination."
- **Ours** — ltms-reader: a reader of one's own Claude Code sessions, in the terminal. <https://registry.npmjs.org/ltms-reader/-/ltms-reader-0.1.4.tgz> (the README inside the 0.1.4 tarball; read 2026-11-29): "A full-screen reader of your own Claude Code sessions, in the terminal"
- **GraMRAG, unstated** — section 3.2: edges only between temporally adjacent nodes. <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "The edge set Et connects temporally adjacent nodes , encoding the sequential dependency of the reasoning flow."
- **GraMRAG, unstated** — section 3.3: nodes absent from the critical path. <https://arxiv.org/pdf/2609.14066> (the PDF's text; read 2026-11-29): "Nodes absent from ρ∗ constitute topological dead ends"
- **Seen in the sources, not used in the README** — ContextWeaver: a validation layer. <https://arxiv.org/abs/2604.23069> (read 2026-11-29): "a lightweight validation layer that incorporates execution feedback"
- **Seen in the sources, not used in the README** — Zaxy: a history that can be queried, replayed and inspected. <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md> (read 2026-11-29): "one durable history that can be queried, replayed, and inspected"
- **Seen in the sources, not used in the README** — EvoWeave: retrieval and bounded directed search. <https://arxiv.org/abs/2610.19381> (read 2026-11-29): "operation retrieval and bounded directed search then assemble relevant experience fragments"
- **Notes** — LCM: the date printed in the PDF. <https://papers.voltropy.com/LCM> (the PDF's text; read 2026-11-29): "February 14, 2026"
- **Notes** — RMWinslow/ragdag: a placeholder. <https://raw.githubusercontent.com/RMWinslow/ragdag/master/README.md> (read 2026-11-29): "This is the scaffold for a knowledge graph management system."
- **Notes** — samoliverschumacher/ragdag: the RAG pipeline as a DAG. <https://raw.githubusercontent.com/samoliverschumacher/ragdag/main/README.md> (read 2026-11-29): "So the design of RAG systems is a Directed Acyclic Graph (D.A.G.), or Pipeline."


## 5. Entries

For each entry: its links; each URL read for it, with the date it was read (UTC); its date and licence with the records they come from; every quote used, with the URL it was read from; notes; the arXiv comment, for a paper; code repositories, with their licence and creation date; and its placement with the reason.

### IN (39)

#### A-MEM

- Links: <https://arxiv.org/abs/2502.12110> <https://github.com/WujiangXu/A-mem> <https://github.com/WujiangXu/A-mem-sys>
- Read: <https://arxiv.org/abs/2502.12110> (read 2026-11-29); <https://api.github.com/repos/WujiangXu/A-mem-sys> (read 2026-11-29)
- Date: 2025-02-17 (arXiv v1). The record: Mon, 17 Feb 2025 18:36:14 UTC (arXiv v1 submitted); latest v11 Wed, 8 Oct 2025 01:46:37 UTC.
- Licence: arXiv non-exclusive distribution licence (paper); code WujiangXu/A-mem-sys: MIT (repository created 2025-07-14T20:41:36Z).
- Quote: "When a new memory is added, we generate a comprehensive note containing multiple structured attributes, including contextual descriptions, keywords, and tags. The system then analyzes historical memories to identify relevant connections, establishing links where meaningful similarities exist." — <https://arxiv.org/abs/2502.12110>
- Quote: "Empirical experiments on six foundation models show superior improvement against existing SOTA baselines." — <https://arxiv.org/abs/2502.12110>
- Note: the abstract gives no number
- Our reading: Each stored memory of the agent becomes a note linked to related earlier notes (Zettelkasten); links and notes evolve as memories are added. Links are by similarity, not by order or derivation.
- arXiv comment (as the abstract page gives it): "Advances in Neural Information Processing Systems (NeurIPS 2025)".
- Code repository WujiangXu/A-mem: created 2025-01-30T14:50:41Z, licence MIT (GitHub's API: <https://api.github.com/repos/WujiangXu/A-mem>, read 2026-11-29); created before the paper's v1 (2025-02-17): an earlier record of another kind.
- Code repository WujiangXu/A-mem-sys: created 2025-07-14T20:41:36Z, licence MIT (GitHub's API: <https://api.github.com/repos/WujiangXu/A-mem-sys>, read 2026-11-29).
- Placement: IN.
- Note on its placement (our reading): On the edge for (a): met by what its node, a note, is said to hold, "contextual descriptions, keywords, and tags"; what the memory it describes records is not stated (compare MRAgent, adjacent, whose content node is said to hold only "memory contents").

#### Agora

- Links: <https://arxiv.org/abs/2609.18094>
- Read: <https://arxiv.org/abs/2609.18094> (read 2026-11-29)
- Date: 2026-09-16 (arXiv v1). The record: Wed, 16 Sep 2026 04:00:54 UTC (arXiv v1 submitted); latest v4 Wed, 30 Sep 2026 13:03:05 UTC.
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "Agora stores their contributions as an append-only directed acyclic graph (DAG) in Git. Each commit records a result, insight, hypothesis, verification, or report and links it to prior work." — <https://arxiv.org/abs/2609.18094>
- Quote: "We report a run of nearly 12 days in which 13 language-model workers, with no assigned tasks or central planner, used Agora to solve a weight-transfer problem. Given 141 pretrained donor models and a frozen 119.6M-parameter attention--SSM hybrid whose dimensions match no donor, the workers had to initialize the target without training data or gradient updates. They published 1,703 contributions and reduced the development evaluator score from 3.39 to 1.899 bits per byte, closing 62% of the gap to a trained GPT-2 124M." — <https://arxiv.org/abs/2609.18094>
- Quote: "Participants also posted 165 verifications of 95 targets, each by an account other than the target's author, with no reported failures." — <https://arxiv.org/abs/2609.18094>
- Quote: "Measuring the effect on discovery per unit of compute requires a matched comparison." — <https://arxiv.org/abs/2609.18094>
- Our reading: Research agents' contributions kept as an append-only DAG of commits in Git, each linked to the prior work it builds on; searchable views read by later sessions; pooled across agents.
- arXiv comment (as the abstract page gives it): none.
- Placement: IN.

#### ArborMem

- Links: <https://arxiv.org/abs/2608.17534>
- Read: <https://arxiv.org/abs/2608.17534> (read 2026-11-29)
- Date: 2026-08-18 (arXiv v1). The record: Tue, 18 Aug 2026 08:54:55 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "represents a long-running conversation as a navigable forest of interaction states" — <https://arxiv.org/abs/2608.17534>
- Quote: "restores its branch-local context" — <https://arxiv.org/abs/2608.17534>
- Quote: "Experiments on LongMemEval, LoCoMo, BEAM 100K, and BranchMemEval show that ArborMem outperforms the strongest baselines by 3.36 to 10.31 percentage points on the three established benchmarks and by 5.0 points on BranchMemEval." — <https://arxiv.org/abs/2608.17534>
- Our reading: A long-running conversation kept as a forest of interaction states; each turn first locates the state it resumes and restores that branch's context.
- arXiv comment (as the abstract page gives it): "24 pages, 2 figures".
- Placement: IN.

#### brain0

- Links: <https://github.com/Brain0-ai/brain0>
- Read: <https://api.github.com/search/repositories?q=graph+memory+agent&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/Brain0-ai/brain0/main/README.md> (read 2026-11-29)
- Date: 2026-07-02 (repository created). The record: 2026-07-02T12:02:08Z (GitHub repository created); last push 2026-11-10T20:28:10Z.
- Licence: Apache-2.0 (code, per GitHub API).
- Quote: "brain0 **passively** builds a decision graph of your repository: every **commit** linked to the **agent intents** behind it, down to the single **function**, with dated history, drift detection, a DLP audit of what agents *read*, and a two-dimensional **risk score** rendered green → red. No hooks, no agent cooperation, no code changes: it reads git and the transcripts your agents already write to disk." — <https://raw.githubusercontent.com/Brain0-ai/brain0/main/README.md>
- Quote: "The same graph is a query channel your coding agent can call **before touching code**" — <https://raw.githubusercontent.com/Brain0-ai/brain0/main/README.md>
- Note: no evaluation figures found in the README (searched for benchmark, accuracy, evaluat and %)
- Our reading: A graph linking commits to the agent intents behind them, read from the transcripts coding agents write; served to the agent over MCP; local by default.
- Quote: "**Append-only, content-addressed**: the graph is tamper-evident (`brain0 verify`)" — <https://raw.githubusercontent.com/Brain0-ai/brain0/main/README.md>
- Quote: "nothing leaves the machine. Remote LLM/embeddings are an explicit opt-in" — <https://raw.githubusercontent.com/Brain0-ai/brain0/main/README.md>
- Placement: IN.

#### Contextual Memory Virtualisation (CMV)

- Links: <https://arxiv.org/abs/2602.22402> <https://github.com/IngressionLabs/contextual-memory-virtualisation>
- Read: <https://arxiv.org/abs/2602.22402> (read 2026-11-29); <https://raw.githubusercontent.com/IngressionLabs/contextual-memory-virtualisation/main/README.md> (read 2026-11-29); <https://api.github.com/repos/IngressionLabs/contextual-memory-virtualisation> (read 2026-11-29)
- Date: 2026-02-25 (arXiv v1). The record: Wed, 25 Feb 2026 20:52:52 UTC (arXiv v1 submitted); latest v2 Thu, 22 Oct 2026 22:21:54 UTC.
- Licence: CC BY 4.0 (paper, per arXiv); code IngressionLabs/contextual-memory-virtualisation: Apache-2.0 (repository created 2026-02-18T16:22:08Z).
- Quote: "CMV models session history as a Directed Acyclic Graph (DAG) with formally defined snapshot, branch, and trim primitives that enable context reuse across independent parallel sessions" — <https://arxiv.org/abs/2602.22402>
- Quote: "Copies the session JSONL to CMV storage with metadata. Doesn't touch the original session." — <https://raw.githubusercontent.com/IngressionLabs/contextual-memory-virtualisation/main/README.md>
- Quote: "**Snapshot** captures context state at a point in time" — <https://raw.githubusercontent.com/IngressionLabs/contextual-memory-virtualisation/main/README.md>
- Quote: "Evaluation on 76 coding sessions shows up to 86% token reduction (mean 20%) while remaining economically viable under prompt caching." — <https://arxiv.org/abs/2602.22402>
- Quote: "A single-user case-study evaluation across 76 real-world coding sessions demonstrates that trimming remains economically viable under prompt caching, with the strongest gains in mixed tool-use sessions, which average 39% reduction and reach break-even within 10 turns." — <https://arxiv.org/abs/2602.22402>
- Our reading: Session history of a coding agent (Claude Code) kept as a DAG of snapshots and branches; a new session is started from a stored branch (restore, not query retrieval).
- arXiv comment (as the abstract page gives it): "11 pages. 6 figures. Introduces a DAG-based state management system for LLM agents. Evaluation on 76 coding sessions shows up to 86% token reduction (mean 20%) while remaining economically viable under prompt caching. Includes reference implementation for Claude Code".
- Code repository IngressionLabs/contextual-memory-virtualisation: created 2026-02-18T16:22:08Z, licence Apache-2.0 (GitHub's API: <https://api.github.com/repos/IngressionLabs/contextual-memory-virtualisation>, read 2026-11-29); created before the paper's v1 (2026-02-25): an earlier record of another kind.
- Placement: IN.
- Note on its placement (our reading): On the edge for (a): its abstract names no node; it meets (a) by its README, on its Read line: "**Snapshot** captures context state".

#### ContextWeaver

- Links: <https://arxiv.org/abs/2604.23069>
- Read: <https://arxiv.org/abs/2604.23069> (read 2026-11-29)
- Date: 2026-04-24 (arXiv v1). The record: Fri, 24 Apr 2026 23:39:49 UTC (arXiv v1 submitted); latest v2 Wed, 14 Oct 2026 04:04:03 UTC.
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "organizes an agent's interaction trace into a graph of reasoning steps and selects the relevant context for future actions" — <https://arxiv.org/abs/2604.23069>
- Quote: "dependency-based construction and traversal that link each step to the earlier steps it relies on" — <https://arxiv.org/abs/2604.23069>
- Quote: "On SWE-Bench Pro, ContextWeaver raises the resolve rate from 66.5% to 72.6%, with significant improvements across all three model backbones." — <https://arxiv.org/abs/2604.23069>
- Quote: "while using 13-18% fewer agent steps" — <https://arxiv.org/abs/2604.23069>
- Our reading: The agent's interaction trace organised as a dependency graph of its reasoning steps; context for the next action selected by traversal.
- arXiv comment (as the abstract page gives it): none.
- Placement: IN.

#### Conversation Tree Architecture (CTA)

- Links: <https://arxiv.org/abs/2603.21278> <https://the-conversation-tree.vercel.app/app>
- Read: <https://arxiv.org/abs/2603.21278> (read 2026-11-29)
- Date: 2026-03-22 (arXiv v1). The record: Sun, 22 Mar 2026 15:11:06 UTC (arXiv v1 submitted).
- Licence: CC BY-NC-ND 4.0 (paper, per arXiv).
- Quote: "organizes LLM conversations as trees of discrete, context-isolated nodes. Each node maintains its own local context window; structured mechanisms govern how context flows between parent and child nodes, downstream on branch creation and upstream on branch deletion." — <https://arxiv.org/abs/2603.21278>
- Note: the abstract describes the architecture and a working prototype and reports no evaluation
- arXiv comment (as the abstract page gives it): "6 pages, 1 figure. Prototype available at this https URL".
- Placement: IN.

#### DeltaMem

- Links: <https://arxiv.org/abs/2606.03083> <https://github.com/import-myself/DeltaMem>
- Read: <https://arxiv.org/abs/2606.03083> (read 2026-11-29)
- Date: 2026-06-02 (arXiv v1). The record: Tue, 2 Jun 2026 03:13:50 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "organizes experience memory into two independent residual trees" — <https://arxiv.org/abs/2606.03083>
- Quote: "reconstructing the full experience via root-to-match chain composition" — <https://arxiv.org/abs/2606.03083>
- Quote: "Experiments across diverse interactive environments show that DeltaMem consistently outperforms existing baselines." — <https://arxiv.org/abs/2606.03083>
- Note: the abstract gives no number
- Our reading: Experience memory as residual trees (a root experience and delta nodes for its variations); an experience is rebuilt along its root-to-match chain.
- arXiv comment (as the abstract page gives it): none.
- Code repository import-myself/DeltaMem: created 2026-05-06T03:17:06Z, licence none detected (GitHub's API: <https://api.github.com/repos/import-myself/DeltaMem>, read 2026-11-29); created before the paper's v1 (2026-06-02): an earlier record of another kind.
- Placement: IN.

#### EvoWeave

- Links: <https://arxiv.org/abs/2610.19381>
- Read: <https://arxiv.org/abs/2610.19381> (read 2026-11-29)
- Date: 2026-10-14 (arXiv v1). The record: Wed, 14 Oct 2026 01:28:06 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "represents abstract states as nodes and reusable operations as directed edges with input and output contracts, provenance, and capability references" — <https://arxiv.org/abs/2610.19381>
- Quote: "AppWorld Normal and Challenge task goal completion average 51.91 and 27.99, respectively, exceeding the baseline without memory by 6.99 and 4.99 percentage points." — <https://arxiv.org/abs/2610.19381>
- Our reading: Experience memory as a graph of abstract states (nodes) and reusable operations (edges) with provenance; fragments assembled by directed search.
- arXiv comment (as the abstract page gives it): "27 pages".
- Placement: IN.

#### Execution lineage (From Agent Loops to Deterministic Graphs)

- Links: <https://arxiv.org/abs/2605.06365>
- Read: <https://arxiv.org/abs/2605.06365> (read 2026-11-29)
- Date: 2026-05-07 (arXiv v1). The record: Thu, 7 May 2026 14:39:37 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "an execution model in which AI-native work is represented as a directed acyclic graph (DAG) of artifact-producing computations with explicit dependencies, stable intermediate boundaries, and identity-based replay" — <https://arxiv.org/abs/2605.06365>
- Quote: "In an unrelated-branch update, DAG replay preserved the final memo exactly in all runs, with zero churn and zero unrelated-branch contamination, while loop baselines regenerated the memo and frequently imported unrelated context." — <https://arxiv.org/abs/2605.06365>
- Our reading: An agent's work represented as a DAG of artifact-producing computations with explicit dependencies; updates replay the affected part of the DAG.
- arXiv comment (as the abstract page gives it): "16 pages, 1 figure".
- Placement: IN.

#### Experience Memory Graph (EMG)

- Links: <https://arxiv.org/abs/2607.13884>
- Read: <https://arxiv.org/abs/2607.13884> (read 2026-11-29)
- Date: 2026-07-15 (arXiv v1). The record: Wed, 15 Jul 2026 14:33:15 UTC (arXiv v1 submitted); latest v3 Tue, 27 Oct 2026 07:04:59 UTC.
- Licence: CC BY-NC-SA 4.0 (paper, per arXiv).
- Quote: "we convert both failed exploration trajectories and successful expert trajectories into directed action decision graphs. By matching these graphs, we extract common subgraphs and graph edit paths that explicitly indicate how to correct failures, and store them in a memory graph with intra-task nodes and cross-task edges." — <https://arxiv.org/abs/2607.13884>
- Quote: "Experiments on ALFWorld and ScienceWorld demonstrate consistent improvements over the evaluated memory construction and competitive baselines across seen and unseen splits." — <https://arxiv.org/abs/2607.13884>
- Note: the abstract gives no number
- Our reading: Action decision graphs built from trajectories, matched to extract correction knowledge, retrieved at test time; note the graphs are built from failed exploration and expert trajectories on a training set, not only the deployed agent's own.
- arXiv comment (as the abstract page gives it): "13 pages, 6 figures".
- Placement: IN.
- Note on its placement (our reading): (c) in part: also built from "successful expert trajectories" on a training set.

#### Folio

- Links: <https://arxiv.org/abs/2611.16627>
- Read: <https://arxiv.org/abs/2611.16627> (read 2026-11-29)
- Date: 2026-11-12 (arXiv v1). The record: Thu, 12 Nov 2026 10:59:40 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "While the agent runs, Folio records three linked levels: a short turn note the model writes as part of its ordinary reply (L1), an event manifest of every call written by the runtime (L2), and the captured source records (L3)." — <https://arxiv.org/abs/2611.16627>
- Quote: "The fold prints the handles that index L2 and L3" — <https://arxiv.org/abs/2611.16627>
- Quote: "On 75 LOCA-bench tasks with DeepSeek-V4-Pro behind every system, Folio solves 66 tasks against 54 for the same runtime with model-written compaction and 49-59 for Claude Code, Codex, and SoL-Pi, in about half their working time, at 2.4 times lower cost than that runtime; each fold takes a median of 0.6 seconds." — <https://arxiv.org/abs/2611.16627>
- Our reading: Each turn recorded at three linked levels (turn note, event manifest of every call, captured source records); folds keep handles to the finer levels, from which evidence is recovered.
- arXiv comment (as the abstract page gives it): "13 pages, 6 figures, 5 tables".
- Placement: IN.

#### FRESH

- Links: <https://arxiv.org/abs/2609.28003>
- Read: <https://arxiv.org/abs/2609.28003> (read 2026-11-29)
- Date: 2026-09-23 (arXiv v1). The record: Wed, 23 Sep 2026 12:31:39 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "By explicitly modeling the dependencies among tasks, actions, errors, repairs, and execution conditions" — <https://arxiv.org/abs/2609.28003>
- Quote: "Experiments on $\tau$-Bench and AppWorld with multiple open-source models show that FRESH consistently improves task success and tool-use reliability over no-memory agents and representative memory-based baselines." — <https://arxiv.org/abs/2609.28003>
- Note: the abstract gives no number
- Our reading: Historical successes and failures of tool-using agents as a heterogeneous graph of tasks, actions, errors, repairs and conditions, retrieved for reuse.
- arXiv comment (as the abstract page gives it): none.
- Placement: IN.

#### G-Memory

- Links: <https://arxiv.org/abs/2506.07398> <https://github.com/bingreeky/GMemory>
- Read: <https://arxiv.org/abs/2506.07398> (read 2026-11-29)
- Date: 2025-06-09 (arXiv v1). The record: Mon, 9 Jun 2025 03:43:46 UTC (arXiv v1 submitted); latest v2 Mon, 16 Jun 2025 08:45:10 UTC.
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "which manages the lengthy MAS interaction via a three-tier graph hierarchy: insight, query, and interaction graphs" — <https://arxiv.org/abs/2506.07398>
- Quote: "Extensive experiments across five benchmarks, three LLM backbones, and three popular MAS frameworks demonstrate that G-Memory improves success rates in embodied action and accuracy in knowledge QA by up to $20.89\%$ and $10.12\%$, respectively, without any modifications to the original frameworks." — <https://arxiv.org/abs/2506.07398>
- Our reading: A multi-agent system's collaboration trajectories kept in interaction graphs under query and insight graphs; traversed both ways at a new query.
- arXiv comment (as the abstract page gives it): none.
- Code repository bingreeky/GMemory: created 2025-05-19T06:47:40Z, licence none detected (GitHub's API: <https://api.github.com/repos/bingreeky/GMemory>, read 2026-11-29); created before the paper's v1 (2025-06-09): an earlier record of another kind.
- Placement: IN.

#### GAMER (Action-Centric Graphs)

- Links: <https://arxiv.org/abs/2607.27415>
- Read: <https://arxiv.org/abs/2607.27415> (read 2026-11-29)
- Date: 2026-07-29 (arXiv v1). The record: Wed, 29 Jul 2026 19:31:50 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "Our approach models historical reasoning as a dynamic \textit{Action-Centric Graph}." — <https://arxiv.org/abs/2607.27415>
- Quote: "By performing efficient searches on the graph, our method significantly improves the efficiency of inference scaling." — <https://arxiv.org/abs/2607.27415>
- Quote: "Experiments on multiple benchmarks demonstrate that \textit{GAMER} achieves superior performance by \textbf{20.81\%/6.17\%} for success/progress rate compared to vanilla baselines." — <https://arxiv.org/abs/2607.27415>
- Our reading: Historical reasoning stored as a graph of action nodes with learned values from past successes and failures; searched at inference.
- arXiv comment (as the abstract page gives it): none.
- Placement: IN.

#### Gemmery

- Links: <https://github.com/jbpayton/gemmery>
- Read: <https://api.github.com/search/repositories?q=dag+memory+agent&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/jbpayton/gemmery/main/README.md> (read 2026-11-29)
- Date: 2026-07-01 (repository created). The record: 2026-07-01T00:43:27Z (GitHub repository created); last push 2026-07-10T11:35:34Z.
- Licence: none detected by GitHub (license: null) (code, per GitHub API).
- Quote: "It stores what an agent *learned* — decisions, rules-of-thumb, falsified assumptions, track records — in a plain git repository" — <https://raw.githubusercontent.com/jbpayton/gemmery/main/README.md>
- Quote: "Records are git commits" — <https://raw.githubusercontent.com/jbpayton/gemmery/main/README.md>
- Quote: "careful retrieval over the raw conversation record scored **0.917** on our 60-question sample — comparable to the best vendor-reported systems (86–95%)" — <https://raw.githubusercontent.com/jbpayton/gemmery/main/README.md>
- Our reading: What an agent learned stored as git commits (a commit DAG) with an outcome record per item; items ranked by earned credit at each new session.
- Quote: "careful retrieval over the raw conversation record scored **0.917** on our 60-question sample" — <https://raw.githubusercontent.com/jbpayton/gemmery/main/README.md>
- Placement: IN.

#### GraMRAG

- Links: <https://arxiv.org/abs/2609.14066>
- Read: <https://arxiv.org/abs/2609.14066> (read 2026-11-29); <https://arxiv.org/pdf/2609.14066> (read 2026-11-29)
- Date: 2026-09-12 (arXiv v1). The record: Sat, 12 Sep 2026 17:28:45 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "construct a multimodal memory graph that formalizes agent reasoning as a dynamic directed acyclic graph (DAG), explicitly modeling action-observation dependencies to mitigate state blindness and suppress redundant retrieval" — <https://arxiv.org/pdf/2609.14066> (the PDF's text), <https://arxiv.org/abs/2609.14066>
- Quote: "The edge set Et connects temporally adjacent nodes , encoding the sequential dependency of the reasoning flow." — <https://arxiv.org/pdf/2609.14066> (the PDF's text)
- Quote: "Serialize(Gt−1 ) is the graph-linearized memory context" — <https://arxiv.org/pdf/2609.14066> (the PDF's text)
- Quote: "Nodes absent from ρ∗ constitute topological dead ends" — <https://arxiv.org/pdf/2609.14066> (the PDF's text)
- Quote: "We employ a unified binary model-based metric (0 or 1) across all tasks" — <https://arxiv.org/pdf/2609.14066> (the PDF's text)
- Quote: "achieving overall average scores of 48.5% and 53.5% under the Qwen3-VL-4B-Instruct and Qwen3-VL8B-Instruct settings respectively" — <https://arxiv.org/pdf/2609.14066> (the PDF's text)
- Quote: "replacing iterative summarization-based memory with the multimodal memory graph yields a 3.3point performance improvement" — <https://arxiv.org/pdf/2609.14066> (the PDF's text)
- Note: read literally, edges only between temporally adjacent nodes (root, visual steps, bridge, text steps, answer) make the graph a path, on which every node lies between root and answer; the paper's TAPO masks nodes 'absent from' the critical path found by traversing back from the answer node. How such nodes arise is not stated in the text read. No code link appears in the paper.
- Our reading: The graph's nodes are the agents' own reasoning steps (typed: root, visual, bridge, text, answer); the policy reads the serialised graph at every step.
- arXiv comment (as the abstract page gives it): none.
- Quote: "GraMRAG, a graph memory-guided multi-agent RAG framework" — <https://arxiv.org/abs/2609.14066>
- Placement: IN.

#### Hierarchical Aggregate Tree (HAT)

- Links: <https://arxiv.org/abs/2406.06124>
- Read: <https://arxiv.org/abs/2406.06124> (read 2026-11-29)
- Date: 2024-06-10 (arXiv v1). The record: Mon, 10 Jun 2024 09:29:08 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "We propose the Hierarchical Aggregate Tree memory structure to recursively aggregate relevant dialogue context through conditional tree traversals." — <https://arxiv.org/abs/2406.06124>
- Quote: "Experiments show HAT improves dialog coherence and summary quality over baseline contexts" — <https://arxiv.org/abs/2406.06124>
- Note: the abstract gives no number
- Our reading: Dialogue context aggregated in a tree; the context for generation is found by tree traversal.
- arXiv comment (as the abstract page gives it): "6 pages, 2 figures".
- Placement: IN.

#### Hierarchical Memory Tree (HMT)

- Links: <https://arxiv.org/abs/2603.07024>
- Read: <https://arxiv.org/abs/2603.07024> (read 2026-11-29)
- Date: 2026-03-07 (arXiv v1). The record: Sat, 7 Mar 2026 04:07:47 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "HMT constructs a three-level hierarchy from raw trajectories via an automated abstraction pipeline" — <https://arxiv.org/abs/2603.07024>
- Quote: "Experimental results on Mind2Web and WebArena show that HMT significantly outperforms flat-memory methods, particularly in cross-website and cross-domain scenarios" — <https://arxiv.org/abs/2603.07024>
- Note: the abstract gives no number
- Our reading: A three-level tree (intent, stage, action) abstracted from raw web-agent trajectories; the planner and actor read it with pre-condition checks.
- arXiv comment (as the abstract page gives it): none.
- Placement: IN.

#### hypotree

- Links: <https://github.com/tygryso/hypotree>
- Read: <https://api.github.com/search/repositories?q=dag+memory+agent&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/tygryso/hypotree/master/README.md> (read 2026-11-29)
- Date: 2026-07-31 (repository created). The record: 2026-07-31T13:34:37Z (GitHub repository created); last push 2026-08-20T18:38:25Z.
- Licence: MIT (code, per GitHub API).
- Quote: "structures the agent's working knowledge as a **directed acyclic graph** of hypotheses backed by SQLite-WAL." — <https://raw.githubusercontent.com/tygryso/hypotree/master/README.md>
- Quote: "The benchmark is a set of 30 seeded combinatorial R&D problems, each with 3125 combinations (5 axes × 5 values)." — <https://raw.githubusercontent.com/tygryso/hypotree/master/README.md>
- Quote: "and still lost 30/0/0" — <https://raw.githubusercontent.com/tygryso/hypotree/master/README.md>
- Our reading: The agent's working hypotheses as a DAG with evidence and belief revision (failures propagate, subtrees pruned), read by the agent over MCP.
- Quote: "No CDN, no npm, no build step: it works on a plane and in an air-gapped network." — <https://raw.githubusercontent.com/tygryso/hypotree/master/README.md>
- Placement: IN.

#### LCM (Lossless Context Management)

- Links: <https://arxiv.org/abs/2605.04050> <https://papers.voltropy.com/LCM>
- Read: <https://arxiv.org/abs/2605.04050> (read 2026-11-29); <https://papers.voltropy.com/LCM> (read 2026-11-29)
- Date: 2026-02-14 (arXiv v1) ‡. The record: Sat, 14 Feb 2026 20:46:47 UTC (arXiv v1 submitted).
  - ‡ arXiv identifier month later than the v1 submission month (id 2605 | v1 2602); when the paper first appeared was not established.
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "in which a hierarchical summary DAG automatically compacts older messages while retaining lossless pointers to every original" — <https://papers.voltropy.com/LCM> (the PDF's text), <https://arxiv.org/abs/2605.04050>
- Quote: "When benchmarked using Opus 4.6, our LCM-augmented coding agent, Volt, achieves higher scores than Claude Code on the OOLONG long-context eval, including at every context length between 32K and 1M tokens." — <https://arxiv.org/abs/2605.04050>
- Quote: "On average, Volt achieved an absolute score of 74.8" — <https://papers.voltropy.com/LCM> (the PDF's text)
- Quote: "compared to Claude Code’s 70.3" — <https://papers.voltropy.com/LCM> (the PDF's text)
- Our reading: A hierarchical summary DAG over a coding agent's older messages, each summary keeping lossless pointers to the originals it replaces; the authors' own agent (Volt) is the system evaluated.
- arXiv comment (as the abstract page gives it): none.
- Placement: IN.

#### long-term-memory-structure (ltms; ours)

- Links: <https://www.npmjs.com/package/long-term-memory-structure> <https://github.com/long-term-memory-structure/long-term-memory-structure>
- Read: <https://raw.githubusercontent.com/long-term-memory-structure/long-term-memory-structure/main/README.md> (read 2026-11-29)
- Date: 2026-10-15 (repository created). The record: 2026-10-15T23:51:11Z (GitHub's API; the listing in section 3).
- Licence: MIT (code, per GitHub API).
- Quote: "It carries one path through the tree, the one the session ended on" — <https://raw.githubusercontent.com/long-term-memory-structure/long-term-memory-structure/main/README.md>
- Quote: "of each line, its address (offset, length, sha256), its kind and its parent's address" — <https://raw.githubusercontent.com/long-term-memory-structure/long-term-memory-structure/main/README.md>
- Quote: "before acting, the agent reads back the line it cites" — <https://raw.githubusercontent.com/long-term-memory-structure/long-term-memory-structure/main/README.md>
- Quote: "On the 2,539 transcripts it was tested on (3.35 GB), that index came to 0.7 % of their size" — <https://raw.githubusercontent.com/long-term-memory-structure/long-term-memory-structure/main/README.md>
- Reason (our reading): (a), (b) and (c), as quoted.
- Placement: IN.
- Note on its placement (our reading): On the edge for (a): its graph is the tree that the parent links of Claude Code's transcripts form, which ltms reads; its main index follows one path of it. PRO-LONG, a log with no graph named, is adjacent.

#### ltms-driver (ours)

- Links: <https://github.com/long-term-memory-structure/ltms-driver>
- Read: <https://raw.githubusercontent.com/long-term-memory-structure/ltms-driver/main/README.md> (read 2026-11-29)
- Date: 2026-11-24 (repository created). The record: 2026-11-24T19:49:34Z (GitHub's API; the listing in section 3).
- Licence: MIT (code, per GitHub API).
- Quote: "an agent session driver written in Go, designed first for the handoff from one context window to the next" — <https://raw.githubusercontent.com/long-term-memory-structure/ltms-driver/main/README.md>
- Quote: "Each event is a DAG node named by the SHA-256 of its fields (the node encoded with its own name left empty), and those fields name its parents." — <https://raw.githubusercontent.com/long-term-memory-structure/ltms-driver/main/README.md>
- Quote: "that document becomes part of the next window's system prompt" — <https://raw.githubusercontent.com/long-term-memory-structure/ltms-driver/main/README.md>
- Quote: "A handoff is an edge: the next window's first node names the previous window's handoff node as its parent." — <https://raw.githubusercontent.com/long-term-memory-structure/ltms-driver/main/README.md>
- Quote: "check every node the log lists against its name and its parents" — <https://raw.githubusercontent.com/long-term-memory-structure/ltms-driver/main/README.md>
- Reason (our reading): (a), (b) and (c), as quoted.
- Placement: IN.

#### MACE (MemGoG)

- Links: <https://arxiv.org/abs/2609.21533>
- Read: <https://arxiv.org/abs/2609.21533> (read 2026-11-29)
- Date: 2026-09-18 (arXiv v1). The record: Fri, 18 Sep 2026 09:25:06 UTC (arXiv v1 submitted).
- Licence: CC BY-NC-SA 4.0 (paper, per arXiv).
- Quote: "Its MemGoG structure represents functional units as subgraphs of related conditions, actions, and outputs, connecting them through support, conflict, and repair relations." — <https://arxiv.org/abs/2609.21533>
- Quote: "Across eight benchmarks, MACE outperforms ten baselines with an average score of 81.11%, compared with 78.97% for the strongest baseline, SAGE." — <https://arxiv.org/abs/2609.21533>
- Our reading: Collaboration traces of a multi-agent system organised as a graph of functional units with support, conflict and repair relations; selected units given to each agent.
- arXiv comment (as the abstract page gives it): none.
- Placement: IN.

#### Memento

- Links: <https://github.com/diego-ninja/memento>
- Read: <https://api.github.com/search/repositories?q=memory+dag+llm&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/diego-ninja/memento/main/README.md> (read 2026-11-29)
- Date: 2026-03-16 (repository created). The record: 2026-03-16T16:09:57Z (GitHub repository created); last push 2026-03-16T22:33:34Z.
- Licence: none detected by GitHub (license: null) (code, per GitHub API).
- Quote: "The **transcript layer** stores full session history with a hierarchical summary DAG, enabling regex search and lossless drill-down across all past conversations." — <https://raw.githubusercontent.com/diego-ninja/memento/main/README.md>
- Quote: "drill into any summary to see original messages" — <https://raw.githubusercontent.com/diego-ninja/memento/main/README.md>
- Note: no evaluation figures found in the README (searched for benchmark, accuracy, evaluat and %)
- Our reading: Claude Code session history kept with a hierarchical summary DAG over the transcript and lossless drill-down to the original messages; states LCM as its inspiration.
- Quote: "**Embeddings:** Ollama with `nomic-embed-text` (768-dim). Zero external API calls." — <https://raw.githubusercontent.com/diego-ninja/memento/main/README.md>
- Placement: IN.

#### Memora

- Links: <https://github.com/agentic-box/memora>
- Read: <https://api.github.com/search/repositories?q=graph+memory+agent&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/agentic-box/memora/main/README.md> (read 2026-11-29)
- Date: 2025-09-19 (repository created). The record: 2025-09-19T09:44:12Z (GitHub repository created); last push 2026-11-18T06:15:18Z.
- Licence: MIT (code, per GitHub API).
- Quote: "Absorb agent work into durable graph memory, then use <code>memory_digest(topic)</code> to retrieve relevant memories, TODOs/issues, related edges, and source IDs." — <https://raw.githubusercontent.com/agentic-box/memora/main/README.md>
- Note: no evaluation figures found in the README (searched for benchmark, LongMemEval, LoCoMo, accuracy and %)
- Our reading: Agent work absorbed into a graph memory with source IDs and related edges, retrieved by topic over MCP.
- Quote: "| `MEMORA_EMBEDDING_MODEL` | Embedding backend: `openai` (default), `sentence-transformers`, or `tfidf` |" — <https://raw.githubusercontent.com/agentic-box/memora/main/README.md>
- Quote: "| `sentence-transformers` | `pip install memora[local]` | Good, runs offline | Medium |" — <https://raw.githubusercontent.com/agentic-box/memora/main/README.md>
- Placement: IN.

#### MemTrace

- Links: <https://arxiv.org/abs/2610.04838> <https://github.com/Homy-Xu/MemTrace>
- Read: <https://arxiv.org/abs/2610.04838> (read 2026-11-29)
- Date: 2026-10-04 (arXiv v1). The record: Sun, 4 Oct 2026 00:45:37 UTC (arXiv v1 submitted); latest v3 Sat, 10 Oct 2026 03:40:20 UTC.
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "MemTrace stores history as immutable Memory Traces anchored to key information (e.g., files, symbols, tests), and organizes their execution order and dependencies in a Memory Trace Graph." — <https://arxiv.org/abs/2610.04838>
- Quote: "Before restoring historical evidence, MemTrace checks its validity against the current repository state and retrieves only what the next action requires." — <https://arxiv.org/abs/2610.04838>
- Quote: "improving DeepSWE pass@1 by 21.2 points, SWE-EVO Resolved Rate by 4.4 points, and SWE-Milestone Score by 17.8 points under Codex CLI." — <https://arxiv.org/abs/2610.04838>
- Our reading: A coding agent's execution history as immutable traces in a Memory Trace Graph of order and dependencies; checks each recalled item against the current repository before restoring it.
- arXiv comment (as the abstract page gives it): "20 pages, 7 figures. Code: this https URL".
- Code repository Homy-Xu/MemTrace: created 2026-09-28T02:43:02Z, licence NOASSERTION (GitHub's API: <https://api.github.com/repos/Homy-Xu/MemTrace>, read 2026-11-29); created before the paper's v1 (2026-10-04): an earlier record of another kind.
- Placement: IN.

#### MemTree

- Links: <https://arxiv.org/abs/2410.14052>
- Read: <https://arxiv.org/abs/2410.14052> (read 2026-11-29)
- Date: 2024-10-17 (arXiv v1). The record: Thu, 17 Oct 2024 21:47:11 UTC (arXiv v1 submitted); latest v3 Wed, 19 Mar 2025 21:18:02 UTC.
- Licence: CC BY-NC-ND 4.0 (paper, per arXiv).
- Quote: "MemTree organizes memory hierarchically, with each node encapsulating aggregated textual content, corresponding semantic embeddings, and varying abstraction levels across the tree's depths." — <https://arxiv.org/abs/2410.14052>
- Quote: "Evaluations on benchmarks for multi-turn dialogue understanding and document question answering show that MemTree significantly enhances performance in scenarios that demand structured memory management." — <https://arxiv.org/abs/2410.14052>
- Note: the abstract gives no number
- Our reading: A tree (a DAG with one parent per node) whose nodes aggregate the incoming conversation at increasing abstraction; evaluated on dialogue and also on documents.
- arXiv comment (as the abstract page gives it): none.
- Quote: "Evaluations on benchmarks for multi-turn dialogue understanding and document question answering" — <https://arxiv.org/abs/2410.14052>
- Placement: IN.
- Note on its placement (our reading): (c) in part: also evaluated on document question answering.

#### Nexus Memory

- Links: <https://github.com/DestroyedTeam/NexusMemory>
- Read: <https://api.github.com/search/repositories?q=dag+memory+agent&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md> (read 2026-11-29)
- Date: 2026-11-26 (repository created). The record: 2026-11-26T04:24:45Z (GitHub repository created); last push 2026-11-27T17:23:23Z.
- Licence: MIT (code, per GitHub API).
- Quote: "**Session DAGs** (branches, forks, subtasks, tool calls/results, interruptions)" — <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md>
- Note: evidence levels per harness (E1 docs to E5 live continuation) in its matrix; no retrieval evaluation
- Quote: "live `claude 2.1.172 --resume` verified" — <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md>
- Quote: "**PASS (Live + Validator)** — `rc=0`, `consec_same=[]`, zero `Invalid Params`, real gateway continuation reply" — <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md>
- Quote: "`E5` Real User-Session Live Continuation" — <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md>
- Quote: "**Local-first, zero-AI, deterministic, loss-aware migration across AI agent Harnesses.**" — <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md>
- Quote: "zero LLM calls at runtime, dry-run by default, with pristine-hash rollback" — <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md>
- Quote: "**Two-stage write gate + path containment:**" — <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md>
- Quote: "immediate post-write readback verification, and exact pristine-SHA-256 `rollback`" — <https://raw.githubusercontent.com/DestroyedTeam/NexusMemory/main/README.md>
- Reason (this version): the README states session DAGs of the agents' own sessions (a, c), and that a migrated session was resumed in the target harness, which answered (b), as Contextual Memory Virtualisation (CMV) restores a stored branch into a new session.
- Placement: IN.
- Placed at the first reading as: adjacent, group 4. Placed here by the clauses, as given.

#### SegTreeMem (Segment Tree Memory)

- Links: <https://arxiv.org/abs/2606.04555>
- Read: <https://arxiv.org/abs/2606.04555> (read 2026-11-29)
- Date: 2026-06-03 (arXiv v1). The record: Wed, 3 Jun 2026 07:42:15 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "represents conversation history as a temporally ordered Segment Tree over utterances" — <https://arxiv.org/abs/2606.04555>
- Quote: "Across three long-horizon memory benchmarks and two LLM backbones, SegTreeMem improves answer quality over flat retrieval, graph-structured memory, and tree-structured memory baselines." — <https://arxiv.org/abs/2606.04555>
- Our reading: Conversation history as a temporally ordered segment tree over utterances; relevance propagated through the tree at retrieval.
- arXiv comment (as the abstract page gives it): none.
- Placement: IN.

#### SGMem

- Links: <https://arxiv.org/abs/2509.21212>
- Read: <https://arxiv.org/abs/2509.21212> (read 2026-11-29)
- Date: 2025-09-25 (arXiv v1). The record: Thu, 25 Sep 2025 14:21:44 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "which represents dialogue as sentence-level graphs within chunked units, capturing associations across turn-, round-, and session-level contexts" — <https://arxiv.org/abs/2509.21212>
- Quote: "Experiments on LongMemEval and LoCoMo show that SGMem consistently improves accuracy and outperforms strong baselines in long-term conversational question answering." — <https://arxiv.org/abs/2509.21212>
- Note: the abstract gives no number
- Our reading: The dialogue itself as sentence-level graphs across turn, round and session contexts; raw dialogue retrieved with generated memory.
- arXiv comment (as the abstract page gives it): "19 pages, 6 figures, 1 table".
- Placement: IN.

#### STRATA

- Links: <https://arxiv.org/abs/2610.19386>
- Read: <https://arxiv.org/abs/2610.19386> (read 2026-11-29)
- Date: 2026-10-14 (arXiv v1). The record: Wed, 14 Oct 2026 01:31:59 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "organizes experience into a three-layer graph of atomic skills and code snippets, task workflows and generalized meta-frameworks, connected by typed edges" — <https://arxiv.org/abs/2610.19386>
- Quote: "Across four interactive benchmarks (AppWorld, WebArena, ALFWorld, ScienceWorld), two frozen backbones and seven baselines, STRATA attains the best average score while simultaneously using the lowest latency and fewest environment steps of any memory-augmented method, and 44% fewer lines of injected memory than the most context-hungry baseline." — <https://arxiv.org/abs/2610.19386>
- Quote: "lifting ScienceWorld from 78.7 to 96.7 within the same system" — <https://arxiv.org/abs/2610.19386>
- Our reading: Experience from the agent's runs distilled into a typed three-layer graph (skills and snippets, workflows, meta-frameworks) retrieved before acting; nodes are derived units, not raw records.
- arXiv comment (as the abstract page gives it): "19 pages".
- Placement: IN.

#### Subgoal-aware Memory Graph (GUI agent)

- Links: <https://arxiv.org/abs/2610.31307>
- Read: <https://arxiv.org/abs/2610.31307> (read 2026-11-29)
- Date: 2026-10-22 (arXiv v1). The record: Thu, 22 Oct 2026 14:06:00 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "we organise subgoal experiences as nodes in a graph, where related memories can be merged, extended, and retrieved based on the environment observation." — <https://arxiv.org/abs/2610.31307>
- Quote: "On SPA-Bench, our method improves success rate by 11.11% over the baseline." — <https://arxiv.org/abs/2610.31307>
- Our reading: Past trajectories distilled into subgoal nodes of a graph, merged and retrieved by observation.
- arXiv comment (as the abstract page gives it): none.
- Placement: IN.

#### Trellis (Experience Graphs)

- Links: <https://arxiv.org/abs/2606.29823>
- Read: <https://arxiv.org/abs/2606.29823> (read 2026-11-29)
- Date: 2026-06-29 (arXiv v1). The record: Mon, 29 Jun 2026 06:02:20 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "This search produces a structured object we call an experience graph: executable artifacts, tool outputs, rewards, sibling comparisons, and causal lineage." — <https://arxiv.org/abs/2606.29823>
- Quote: "cross-session reuse is vector-seeded graph retrieval" — <https://arxiv.org/abs/2606.29823>
- Quote: "We ground the design in KernelEvolve, a production accelerator-kernel optimizer at Meta, where cross-session reuse reaches a target speedup roughly 10x faster at 52% lower token cost." — <https://arxiv.org/abs/2606.29823>
- Our reading: An agent's exploration (artifacts, tool outputs, rewards, lineage) kept as a queryable experience graph in a database; cross-session reuse by graph retrieval.
- arXiv comment (as the abstract page gives it): none.
- Placement: IN.

#### VimRAG

- Links: <https://arxiv.org/abs/2602.12735> <https://github.com/Alibaba-NLP/VRAG>
- Read: <https://arxiv.org/abs/2602.12735> (read 2026-11-29); <https://api.github.com/repos/Alibaba-NLP/VRAG> (read 2026-11-29); <https://raw.githubusercontent.com/Alibaba-NLP/VRAG/main/README.md> (read 2026-11-29)
- Date: 2026-02-13 (arXiv v1). The record: Fri, 13 Feb 2026 09:05:09 UTC (arXiv v1 submitted); latest v2 Tue, 21 Apr 2026 03:30:58 UTC.
- Licence: arXiv non-exclusive distribution licence (paper); code Alibaba-NLP/VRAG: none detected by GitHub (repository created 2025-05-28T06:19:06Z).
- Quote: "we model the reasoning process as a dynamic directed acyclic graph that structures the agent states and retrieved multimodal evidence" — <https://arxiv.org/abs/2602.12735>
- Quote: "the significance of memory nodes is evaluated via their topological position, allowing the model to dynamically allocate high-resolution tokens to pivotal evidence while compressing or discarding trivial clues" — <https://arxiv.org/abs/2602.12735>
- Quote: "Extensive experiments demonstrate that VimRAG consistently achieves state-of-the-art performance on diverse multimodal RAG benchmarks." — <https://arxiv.org/abs/2602.12735>
- Note: the abstract gives no number
- Our reading: Models the agent's reasoning process as a DAG of agent states and retrieved evidence, and allocates context to memory nodes by their position in it; cited by GraMRAG as a baseline.
- arXiv comment (as the abstract page gives it): none.
- Code repository Alibaba-NLP/VRAG: created 2025-05-28T06:19:06Z, licence none detected (GitHub's API: <https://api.github.com/repos/Alibaba-NLP/VRAG>, read 2026-11-29). Its README links two papers by their badges, VimRAG (arXiv 2602.12735) and the earlier VRAG (arXiv 2505.22019), so the repository's creation date is not a date of VimRAG and is not counted as one.
- Placement: IN.

#### xMemory (Beyond RAG for Agent Memory)

- Links: <https://arxiv.org/abs/2602.02007> <https://github.com/HU-xiaobai/xMemory> `https://zhanghao-xmemory.github.io/Academic-project-page-template/;`
  - Not shown in the tables: xMemory's project page, which the arXiv record gives with a trailing ";" and which was not fetched
- Read: <https://arxiv.org/abs/2602.02007> (read 2026-11-29)
- Date: 2026-02-02 (arXiv v1). The record: Mon, 2 Feb 2026 12:04:58 UTC (arXiv v1 submitted); latest v4 Tue, 12 May 2026 03:39:56 UTC.
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "which constructs a revisable hierarchical memory structure from original messages to segments, memory components, and groups" — <https://arxiv.org/abs/2602.02007>
- Quote: "expanding to segments and raw messages" — <https://arxiv.org/abs/2602.02007>
- Quote: "Experiments on LoCoMo and PerLTQA across diverse open source and closed source LLMs show consistent gains in answer quality and inference token efficiency" — <https://arxiv.org/abs/2602.02007>
- Note: the abstract gives no number
- Our reading: A revisable hierarchy built up from the original messages (segments, components, groups); retrieval goes top-down and expands to raw messages when needed.
- arXiv comment (as the abstract page gives it): "Project Address: this https URL Code Address: this https URL".
- Code repository HU-xiaobai/xMemory: created 2026-02-24T12:44:23Z, licence MIT (GitHub's API: <https://api.github.com/repos/HU-xiaobai/xMemory>, read 2026-11-29).
- Placement: IN.

#### Zaxy

- Links: <https://github.com/syndicalt/zaxy>
- Read: <https://api.github.com/search/repositories?q=temporal+knowledge+graph+agent+memory&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md> (read 2026-11-29)
- Date: 2026-05-06 (repository created). The record: 2026-05-06T20:25:45Z (GitHub repository created); last push 2026-08-10T19:42:19Z.
- Licence: MIT (code, per GitHub API).
- Quote: "Under the hood, Zaxy uses Eventloom append-only JSONL as the source of truth and an embedded LadybugDB graph projection for local reasoning." — <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md>
- Quote: "every accepted fact can point back to Eventloom history." — <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md>
- Quote: "The prior LongMemEval numbers were withdrawn" — <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md>
- Quote: "Zaxy does not currently publish a LongMemEval score." — <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md>
- Our reading: An agent team's sessions, observations and findings in an append-only event log with a graph projection; accepted facts point back to the log.
- Quote: "**Local-first runtime**: the default path uses embedded LadybugDB, no Neo4j sidecar." — <https://raw.githubusercontent.com/syndicalt/zaxy/master/README.md>
- Placement: IN.

#### Zero-Mem

- Links: <https://arxiv.org/abs/2607.29377>
- Read: <https://arxiv.org/abs/2607.29377> (read 2026-11-29)
- Date: 2026-07-31 (arXiv v1). The record: Fri, 31 Jul 2026 13:01:06 UTC (arXiv v1 submitted).
- Licence: CC BY-NC-SA 4.0 (paper, per arXiv).
- Quote: "Zero-Mem preserves original interaction traces as its source of record." — <https://arxiv.org/abs/2607.29377>
- Quote: "An entity--context graph exposes connections across interactions, while a temporal hierarchy preserves conversational locality and session state." — <https://arxiv.org/abs/2607.29377>
- Quote: "Across long-memory and long-context question-answering benchmarks, Zero-Mem achieves competitive performance while eliminating LLM calls and LLM-token consumption from memory operations." — <https://arxiv.org/abs/2607.29377>
- Quote: "With the same final-QA reader and context budget, it reduces memory-operation time cost by 57.6\% relative to the fastest compared baseline." — <https://arxiv.org/abs/2607.29377>
- Quote: "After peer review, the code and implementation details will be available at" — <https://arxiv.org/abs/2607.29377>
- Our reading: The original interaction traces kept as the source of record and organised in two views, an entity-context graph and a temporal hierarchy, both followed at retrieval.
- arXiv comment (as the abstract page gives it): none.
- Note: the abstract announces the code at <https://github.com/TheMoon0815/Zero-mem> "After peer review"; GitHub's API answered 404 for it (<https://api.github.com/repos/TheMoon0815/Zero-mem>, 2026-11-29: HTTP 404).
- Placement: IN.

#### ZeroMem

- Links: <https://github.com/viethuynh243/ZeroMem>
- Read: <https://api.github.com/search/repositories?q=session+graph+memory&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/viethuynh243/ZeroMem/main/README.md> (read 2026-11-29)
- Date: 2026-08-06 (repository created). The record: 2026-08-06T13:53:35Z (GitHub repository created); last push 2026-09-05T07:47:09Z.
- Licence: MIT (code, per GitHub API).
- Quote: "it indexes your own Claude Code transcripts (`~/.claude/projects/**/*.jsonl`) and returns evidence for recall using deterministic, token-free memory operations" — <https://raw.githubusercontent.com/viethuynh243/ZeroMem/main/README.md>
- Quote: "abstention, the entity graph, closure, and calibration all work unchanged" — <https://raw.githubusercontent.com/viethuynh243/ZeroMem/main/README.md>
- Quote: "20/20 unanswerable questions hedged, 0 false answers" — <https://raw.githubusercontent.com/viethuynh243/ZeroMem/main/README.md>
- Note: its GitHub description: 'entity-context graph + temporal hierarchy, no LLM call anywhere in the memory pipeline'
- Our reading: Indexes the person's own Claude Code transcripts in two views, an entity-context graph and a temporal hierarchy (its GitHub description), and returns transcript evidence; builds on the Zero-Mem paper (arXiv 2607.29377).
- Placement: IN.

### Adjacent (44)

#### EMG-RAG (Editable Memory Graph)

- Links: <https://arxiv.org/abs/2409.19401>
- Read: <https://arxiv.org/abs/2409.19401> (read 2026-11-29)
- Date: 2024-09-28 (arXiv v1). The record: Sat, 28 Sep 2024 16:22:53 UTC (arXiv v1 submitted).
- Licence: CC0 1.0 (paper, per arXiv).
- Quote: "a solution that combines Retrieval-Augmented Generation (RAG) techniques with an Editable Memory Graph (EMG)" — <https://arxiv.org/abs/2409.19401>
- Quote: "which utilize a user's smartphone memories" — <https://arxiv.org/abs/2409.19401>
- Quote: "achieving an improvement of approximately 10% over the best existing approach" — <https://arxiv.org/abs/2409.19401>
- Reason, at the first reading (our reading): RAG over an editable graph of the user's smartphone data, not of the agent's own activity.
- arXiv comment (as the abstract page gives it): "This paper has been accepted by EMNLP 2024".
- Placement: adjacent, group 1; clause not met: (c). Reason (our reading): RAG over an editable graph of a user's smartphone data, not of the agent's own activity.
- Placed at the first reading as: adjacent, no group. Placed here by the clauses, as given.

#### GraphRAG

- Links: <https://arxiv.org/abs/2404.16130>
- Read: <https://arxiv.org/abs/2404.16130> (read 2026-11-29)
- Date: 2024-04-24 (arXiv v1). The record: Wed, 24 Apr 2024 18:38:11 UTC (arXiv v1 submitted); latest v2 Wed, 19 Feb 2025 10:49:41 UTC.
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "first, to derive an entity knowledge graph from the source documents, then to pregenerate community summaries for all groups of closely related entities" — <https://arxiv.org/abs/2404.16130>
- Quote: "For a class of global sensemaking questions over datasets in the 1 million token range, we show that GraphRAG leads to substantial improvements over a conventional RAG baseline for both the comprehensiveness and diversity of generated answers." — <https://arxiv.org/abs/2404.16130>
- Reason, at the first reading (our reading): Knowledge-graph RAG over documents: an entity graph and community summaries derived from a text corpus.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 1; clause not met: (c). Reason (our reading): An entity knowledge graph and community summaries derived from a document corpus.

#### HippoRAG

- Links: <https://arxiv.org/abs/2405.14831> <https://github.com/OSU-NLP-Group/HippoRAG>
- Read: <https://arxiv.org/abs/2405.14831> (read 2026-11-29)
- Date: 2024-05-23 (arXiv v1). The record: Thu, 23 May 2024 17:47:55 UTC (arXiv v1 submitted); latest v3 Tue, 14 Jan 2025 16:17:49 UTC.
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "HippoRAG synergistically orchestrates LLMs, knowledge graphs, and the Personalized PageRank algorithm" — <https://arxiv.org/abs/2405.14831>
- Quote: "Single-step retrieval with HippoRAG achieves comparable or better performance than iterative retrieval like IRCoT while being 10-30 times cheaper and 6-13 times faster" — <https://arxiv.org/abs/2405.14831>
- Reason, at the first reading (our reading): A knowledge graph over passages with Personalized PageRank for multi-hop question answering: document knowledge, not agent records.
- arXiv comment (as the abstract page gives it): "NeurIPS 2024. Code and data: this https URL".
- Code repository OSU-NLP-Group/HippoRAG: created 2024-05-23T23:07:16Z, licence MIT (GitHub's API: <https://api.github.com/repos/OSU-NLP-Group/HippoRAG>, read 2026-11-29).
- Placement: adjacent, group 1; clause not met: (c). Reason (our reading): A knowledge graph over passages with Personalized PageRank, for multi-hop question answering.

#### MemAgent

- Links: <https://arxiv.org/abs/2507.02259> <https://memagent-sialab.github.io/> <https://openreview.net/forum?id=k5nIOvYGCL>
- Read: <https://arxiv.org/abs/2507.02259> (read 2026-11-29)
- Date: 2025-07-03 (arXiv v1). The record: Thu, 3 Jul 2025 03:11:50 UTC (arXiv v1 submitted); latest v2 Wed, 29 Jul 2026 12:55:39 UTC.
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "which reads text in segments and updates the memory using an overwrite strategy" — <https://arxiv.org/abs/2507.02259>
- Quote: "achieves 95%+ in 512K RULER test" — <https://arxiv.org/abs/2507.02259>
- Reason, at the first reading (our reading): Reads long text in segments and overwrites a memory; no graph; a GraMRAG baseline.
- arXiv comment (as the abstract page gives it): "Accepted to ICLR 2026 as an Oral presentation. OpenReview: this https URL Project page: this https URL".
- Quote: "handling infinitely long documents with linear complexity" — <https://arxiv.org/abs/2507.02259>
- Placement: adjacent, group 1; clause not met: (a), (c). Reason (our reading): A memory of long documents, read in segments and overwritten; no graph.
- Placed at the first reading as: adjacent, group 3. Placed here by the clauses, as given.

#### RAG-DAG (sahilkirad)

- Links: <https://github.com/sahilkirad/Rag-Dag->
- Read: <https://api.github.com/search/repositories?q=ragdag+in:name,description,topics,readme&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/sahilkirad/Rag-Dag-/main/README.md> (read 2026-11-29)
- Date: 2026-07-02 (repository created). The record: created 2026-07-02T17:17:17Z (the repository search's record).
- Licence: none detected by GitHub.
- Quote: "RAG-DAG: Retrieval-Augmented Generation with Directed Acyclic Graphs" — <https://raw.githubusercontent.com/sahilkirad/Rag-Dag-/main/README.md>
- Quote: "A sophisticated GraphRAG pipeline that combines Retrieval-Augmented Generation (RAG) with Knowledge Graph construction using LangGraph, Neo4j, Pinecone, and Google Gemini." — <https://raw.githubusercontent.com/sahilkirad/Rag-Dag-/main/README.md>
- Quote: "This system processes documents and builds intelligent knowledge graphs for advanced question answering." — <https://raw.githubusercontent.com/sahilkirad/Rag-Dag-/main/README.md>
- Note: found by the repository search with README text included, not by the search of names, descriptions and topics.
- Placement: adjacent, group 1; clause not met: (c). Reason (our reading): Uses the name for a GraphRAG pipeline that builds knowledge graphs of entities from uploaded documents.

#### ragdag (kunwarVivek)

- Links: <https://github.com/kunwarVivek/ragdag>
- Read: <https://api.github.com/search/repositories?q=rag+dag&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/kunwarVivek/ragdag/main/README.md> (read 2026-11-29)
- Date: 2026-02-28 (repository created). The record: 2026-02-28T14:19:46Z (GitHub repository created); last push 2026-04-09T07:55:34Z.
- Licence: none detected by GitHub (license: null) (code, per GitHub API).
- Quote: "is a flat-file knowledge graph engine with three interfaces:" — <https://raw.githubusercontent.com/kunwarVivek/ragdag/main/README.md>
- Quote: "It stores everything in a local `.ragdag/` directory (chunks, edges, config, and processing metadata)" — <https://raw.githubusercontent.com/kunwarVivek/ragdag/main/README.md>
- Note: none reported in the README
- Reason, at the first reading (our reading): Uses the name for a flat-file knowledge graph of ingested files (chunks and edges): graph RAG over documents.
- Placement: adjacent, group 1; clause not met: (c). Reason (our reading): Uses the name for a flat-file knowledge graph of ingested files (chunks and edges).

#### RAPTOR

- Links: <https://arxiv.org/abs/2401.18059>
- Read: <https://arxiv.org/abs/2401.18059> (read 2026-11-29)
- Date: 2024-01-31 (arXiv v1). The record: Wed, 31 Jan 2024 18:30:21 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "recursively embedding, clustering, and summarizing chunks of text, constructing a tree with differing levels of summarization from the bottom up" — <https://arxiv.org/abs/2401.18059>
- Quote: "by coupling RAPTOR retrieval with the use of GPT-4, we can improve the best performance on the QuALITY benchmark by 20% in absolute accuracy" — <https://arxiv.org/abs/2401.18059>
- Reason, at the first reading (our reading): A tree of recursive summaries over documents: tree-structured retrieval, but over a document corpus.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 1; clause not met: (c). Reason (our reading): A tree of recursive summaries over documents.

#### AriadneMem

- Links: <https://arxiv.org/abs/2603.03290> <https://github.com/LLM-VLM-GSL/AriadneMem>
- Read: <https://arxiv.org/abs/2603.03290> (read 2026-11-29)
- Date: 2026-02-05 (arXiv v1) ‡. The record: Thu, 5 Feb 2026 22:19:31 UTC (arXiv v1 submitted).
  - ‡ arXiv identifier month later than the v1 submission month (id 2603 | v1 2602); when the paper first appeared was not established.
- Licence: CC BY-NC-SA 4.0 (paper, per arXiv).
- Quote: "to merge static duplicates while preserving state transitions as temporal edges" — <https://arxiv.org/abs/2603.03290>
- Quote: "On LoCoMo experiments with GPT-4o, AriadneMem improves \textbf{Multi-Hop F1 by 15.2\%} and \textbf{Average F1 by 9.0\%} over strong baselines." — <https://arxiv.org/abs/2603.03290>
- Reason, at the first reading (our reading): Facts extracted from dialogue messages, duplicates merged and state changes kept as temporal edges: a fact graph built from the conversation.
- arXiv comment (as the abstract page gives it): none.
- Code repository LLM-VLM-GSL/AriadneMem: created 2026-02-05T06:31:33Z, licence NOASSERTION (GitHub's API: <https://api.github.com/repos/LLM-VLM-GSL/AriadneMem>, read 2026-11-29).
- Placement: adjacent, group 2; clause not met: (c). Reason (our reading): Facts extracted from dialogue messages, duplicates merged, state changes kept as temporal edges: a fact graph built from the conversation.

#### Mem0 (graph variant)

- Links: <https://arxiv.org/abs/2504.19413> <https://github.com/mem0ai/mem0>
- Read: <https://arxiv.org/abs/2504.19413> (read 2026-11-29); <https://api.github.com/repos/mem0ai/mem0> (read 2026-11-29)
- Date: 2025-04-28 (arXiv v1). The record: Mon, 28 Apr 2025 01:46:35 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper); code mem0ai/mem0: Apache-2.0 (repository created 2023-06-20T08:58:36Z).
- Quote: "dynamically extracting, consolidating, and retrieving salient information from ongoing conversations" — <https://arxiv.org/abs/2504.19413>
- Quote: "leverages graph-based memory representations to capture complex relational structures among conversational elements" — <https://arxiv.org/abs/2504.19413>
- Quote: "Notably, Mem0 achieves 26% relative improvements in the LLM-as-a-Judge metric over OpenAI, while Mem0 with graph memory achieves around 2% higher overall score than the base configuration." — <https://arxiv.org/abs/2504.19413>
- Quote: "Mem0 attains a 91% lower p95 latency and saves more than 90% token cost" — <https://arxiv.org/abs/2504.19413>
- Reason, at the first reading (our reading): Salient information extracted from conversations; the graph variant relates conversational elements (entities), not the records themselves.
- arXiv comment (as the abstract page gives it): none.
- Code repository mem0ai/mem0: created 2023-06-20T08:58:36Z, licence Apache-2.0 (GitHub's API: <https://api.github.com/repos/mem0ai/mem0>, read 2026-11-29); created before the paper's v1 (2025-04-28): an earlier record of another kind.
- Placement: adjacent, group 2; clause not met: (c). Reason (our reading): Salient information extracted from conversations; the graph variant relates conversational elements (entities), not the records themselves.

#### MGMem

- Links: <https://arxiv.org/abs/2611.33174> <https://github.com/junhong-h/MGMem>
- Read: <https://arxiv.org/abs/2611.33174> (read 2026-11-29); <https://api.github.com/repos/junhong-h/MGMem> (read 2026-11-29)
- Date: 2026-10-21 (arXiv v1) ‡. The record: Wed, 21 Oct 2026 15:46:21 UTC (arXiv v1 submitted).
  - ‡ arXiv identifier month later than the v1 submission month (id 2611 | v1 2610); when the paper first appeared was not established.
- Licence: arXiv non-exclusive distribution licence (paper); code junhong-h/MGMem: none detected by GitHub (repository created 2026-10-19T02:32:42Z).
- Quote: "recurring mentions across sessions are organized into an incidence graph, question mentions are resolved by a subject-conditioned three-stage resolver, and raw dialogue episodes are returned to the reader." — <https://arxiv.org/abs/2611.33174>
- Quote: "On English multi-session dialogue QA, MGMem outperforms matched-protocol baselines on LoCoMo without generative indexing calls; on the full LongMemEval-S, it remains competitive overall and leads or ties on single-session types among local retrieval comparisons." — <https://arxiv.org/abs/2611.33174>
- Reason, at the first reading (our reading): Borderline: an incidence graph of mentions across sessions of the agent's own dialogue that returns the raw episodes; the abstract does not say the episodes are nodes.
- arXiv comment (as the abstract page gives it): "11 pages of main text plus appendix, 6 figures, 17 tables".
- Code repository junhong-h/MGMem: created 2026-10-19T02:32:42Z, licence none detected (GitHub's API: <https://api.github.com/repos/junhong-h/MGMem>, read 2026-11-29); created before the paper's v1 (2026-10-21): an earlier record of another kind.
- Placement: adjacent, group 2; clause not met: (c). Reason (our reading): Recurring mentions across sessions of the agent's dialogue, organized into an incidence graph that returns the raw episodes: a graph of what the dialogue mentions. On the edge: the abstract does not name the incidence graph's other side; if that side is the dialogue episodes, MGMem would be IN.
- Placed at the first reading, and in the first and second revisions, as: adjacent, group 7 (clause (a)). Placed here by the clauses, as given.

#### Zep (Graphiti)

- Links: <https://arxiv.org/abs/2501.13956> <https://github.com/getzep/graphiti>
- Read: <https://arxiv.org/abs/2501.13956> (read 2026-11-29); <https://raw.githubusercontent.com/getzep/graphiti/main/README.md> (read 2026-11-29); <https://api.github.com/repos/getzep/graphiti> (read 2026-11-29)
- Date: 2025-01-20 (arXiv v1). The record: Mon, 20 Jan 2025 16:52:48 UTC (arXiv v1 submitted).
- Licence: CC BY-NC-SA 4.0 (paper, per arXiv); code getzep/graphiti: Apache-2.0 (repository created 2024-08-08T22:08:30Z).
- Quote: "its core component Graphiti -- a temporally-aware knowledge graph engine that dynamically synthesizes both unstructured conversational data and structured business data while maintaining historical relationships." — <https://arxiv.org/abs/2501.13956>
- Quote: "Every entity and relationship traces back to the episodes (raw data) that produced it." — <https://raw.githubusercontent.com/getzep/graphiti/main/README.md>
- Quote: "In the DMR benchmark, which the MemGPT team established as their primary evaluation metric, Zep demonstrates superior performance (94.8% vs 93.4%)." — <https://arxiv.org/abs/2501.13956>
- Quote: "Zep achieves substantial results with accuracy improvements of up to 18.5% while simultaneously reducing response latency by 90% compared to baseline implementations." — <https://arxiv.org/abs/2501.13956>
- Reason, at the first reading (our reading): A temporal knowledge graph of entities and facts extracted from conversations and business data; the raw episodes are kept as provenance, but the graph's nodes are entities, not the agent's steps.
- arXiv comment (as the abstract page gives it): "12 pages, 3 tables".
- Code repository getzep/graphiti: created 2024-08-08T22:08:30Z, licence Apache-2.0 (GitHub's API: <https://api.github.com/repos/getzep/graphiti>, read 2026-11-29); created before the paper's v1 (2025-01-20): an earlier record of another kind.
- Placement: adjacent, group 2; clause not met: (c). Reason (our reading): A temporal knowledge graph of entities and facts extracted from conversations and business data; the raw episodes are kept as provenance, but the nodes are entities, not the agent's steps.

#### AgentFold

- Links: <https://arxiv.org/abs/2510.24699>
- Read: <https://arxiv.org/abs/2510.24699> (read 2026-11-29)
- Date: 2025-10-28 (arXiv v1). The record: Tue, 28 Oct 2025 17:51:50 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "which manages its historical trajectory at multiple scales: it can perform granular condensations to preserve vital, fine-grained details, or deep consolidations to abstract away entire multi-step sub-tasks." — <https://arxiv.org/abs/2510.24699>
- Quote: "our AgentFold-30B-A3B agent achieves 36.2% on BrowseComp and 47.3% on BrowseComp-ZH" — <https://arxiv.org/abs/2510.24699>
- Reason, at the first reading (our reading): A learned folding of the agent's trajectory at several scales inside the context; no graph and no retained originals stated; cited by GraMRAG.
- arXiv comment (as the abstract page gives it): "26 pages, 9 figures".
- Placement: adjacent, group 3; clause not met: (a). Reason (our reading): A learned folding of the agent's trajectory at several scales inside the context; no graph and no retained originals stated.

#### EMMA

- Links: <https://arxiv.org/abs/2610.35966>
- Read: <https://arxiv.org/abs/2610.35966> (read 2026-11-29)
- Date: 2026-10-25 (arXiv v1). The record: Sun, 25 Oct 2026 18:00:11 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "treats the configuration of a multi-agent system (controller routing memory, specialists inheriting a generalist prompt, and per-step procedural skills) as episodic memory" — <https://arxiv.org/abs/2610.35966>
- Quote: "backbone-independent guards keep every accepted edit scoped, incremental and bounded" — <https://arxiv.org/abs/2610.35966>
- Quote: "EMMA attains the best overall performance on every benchmark, up to 32.5% over the strongest baseline, maintains consistent improvements across backbones, and uses 17-38% fewer training executions than the most efficient baseline." — <https://arxiv.org/abs/2610.35966>
- Reason, at the first reading (our reading): A multi-agent system's configuration treated as episodic memory with explicit ownership and guards on each update; no graph stated.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 3; clause not met: (a). Reason (our reading): A multi-agent system's configuration treated as episodic memory, with guards on each update; no graph stated.
- Placed at the first reading as: adjacent, no group. Placed here by the clauses, as given.

#### Generative Agents

- Links: <https://arxiv.org/abs/2304.03442>
- Read: <https://arxiv.org/abs/2304.03442> (read 2026-11-29)
- Date: 2023-04-07 (arXiv v1). The record: Fri, 7 Apr 2023 01:55:19 UTC (arXiv v1 submitted); latest v2 Sun, 6 Aug 2023 00:21:19 UTC.
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "store a complete record of the agent's experiences using natural language, synthesize those memories over time into higher-level reflections, and retrieve them dynamically to plan behavior" — <https://arxiv.org/abs/2304.03442>
- Quote: "We demonstrate through ablation that the components of our agent architecture--observation, planning, and reflection--each contribute critically to the believability of agent behavior." — <https://arxiv.org/abs/2304.03442>
- Reason, at the first reading (our reading): A complete record of each agent's experiences with reflections synthesised from it and retrieved to plan; no graph is stated in the abstract (the paper body was not read).
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 3; clause not met: (a). Reason (our reading): A complete record of each agent's experiences, with reflections synthesised from it and retrieved to plan; no graph is stated in the abstract (the paper body was not read).

#### ltms-reader (ours)

- Links: <https://www.npmjs.com/package/ltms-reader> <https://github.com/long-term-memory-structure/ltms-reader>
- Read: <https://raw.githubusercontent.com/long-term-memory-structure/ltms-reader/main/README.md> (read 2026-11-29)
- Date: 2026-11-16 (repository created). The record: 2026-11-16T18:11:35Z (GitHub's API; the listing in section 3).
- Licence: MIT (code, per GitHub API).
- Quote: "A full-screen reader of your own Claude Code sessions, in the terminal" — <https://raw.githubusercontent.com/long-term-memory-structure/ltms-reader/main/README.md>
- Quote: "an address on its screen is one an agent can be given as it is" — <https://raw.githubusercontent.com/long-term-memory-structure/ltms-reader/main/README.md>
- Quote: "search: type the words, Enter runs `ltms search`" — <https://raw.githubusercontent.com/long-term-memory-structure/ltms-reader/main/README.md>
- Placement: adjacent, group 3; clause not met: (a), (b). Reason (our reading): A reader and search over Claude Code sessions, with addresses; no graph or generation step named.
- Placed at the first reading as: adjacent, no group. Placed here by the clauses, as given.

#### ltms-semantic (ours)

- Links: <https://www.npmjs.com/package/ltms-semantic> <https://github.com/long-term-memory-structure/ltms-semantic>
- Read: <https://raw.githubusercontent.com/long-term-memory-structure/ltms-semantic/main/README.md> (read 2026-11-29)
- Date: 2026-11-15 (repository created). The record: 2026-11-15T12:30:47Z (GitHub's API; the listing in section 3).
- Licence: MIT (code, per GitHub API).
- Quote: "Search Claude Code transcripts by meaning." — <https://raw.githubusercontent.com/long-term-memory-structure/ltms-semantic/main/README.md>
- Quote: "answers with the same addresses" — <https://raw.githubusercontent.com/long-term-memory-structure/ltms-semantic/main/README.md>
- Placement: adjacent, group 3; clause not met: (a), (b). Reason (our reading): A search by meaning over Claude Code transcripts, answered with addresses; no graph or generation step named.

#### MEM1

- Links: <https://arxiv.org/abs/2506.15841>
- Read: <https://arxiv.org/abs/2506.15841> (read 2026-11-29)
- Date: 2025-06-18 (arXiv v1). The record: Wed, 18 Jun 2025 19:44:46 UTC (arXiv v1 submitted); latest v2 Thu, 17 Jul 2025 08:53:48 UTC.
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "At each turn, MEM1 updates a compact shared internal state that jointly supports memory consolidation and reasoning." — <https://arxiv.org/abs/2506.15841>
- Quote: "show that MEM1-7B improves performance by 3.5x while reducing memory usage by 3.7x compared to Qwen2.5-14B-Instruct on a 16-objective multi-hop QA task" — <https://arxiv.org/abs/2506.15841>
- Reason, at the first reading (our reading): A compact internal state rewritten each turn; no graph; cited by GraMRAG as the iterative-summarisation baseline.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 3; clause not met: (a). Reason (our reading): A compact internal state rewritten each turn; no graph.

#### MemGPT (Letta)

- Links: <https://arxiv.org/abs/2310.08560> <https://www.letta.com> <https://research.memgpt.ai> <https://github.com/letta-ai/letta>
- Read: <https://arxiv.org/abs/2310.08560> (read 2026-11-29); <https://api.github.com/repos/letta-ai/letta> (read 2026-11-29)
- Date: 2023-10-12 (arXiv v1). The record: Thu, 12 Oct 2023 17:51:32 UTC (arXiv v1 submitted); latest v2 Mon, 12 Feb 2024 18:59:46 UTC.
- Licence: CC BY 4.0 (paper, per arXiv); code letta-ai/letta: Apache-2.0 (repository created 2023-10-11T07:38:37Z).
- Quote: "a system that intelligently manages different memory tiers in order to effectively provide extended context within the LLM's limited context window" — <https://arxiv.org/abs/2310.08560>
- Quote: "We evaluate our OS-inspired design in two domains" — <https://arxiv.org/abs/2310.08560>
- Note: the abstract gives no number
- Reason, at the first reading (our reading): Memory over the agent's own conversation in tiers moved in and out of context; no graph stated.
- arXiv comment (as the abstract page gives it): "Code and data available at this https URL".
- Code repository letta-ai/letta: created 2023-10-11T07:38:37Z, licence Apache-2.0 (GitHub's API: <https://api.github.com/repos/letta-ai/letta>, read 2026-11-29); created before the paper's v1 (2023-10-12): an earlier record of another kind.
- Note: <https://memgpt.ai> answered with a redirect (HTTP 301) to <https://www.letta.com> (read 2026-11-29).
- Placement: adjacent, group 3; clause not met: (a). Reason (our reading): Memory over the agent's own conversation in tiers moved in and out of context; no graph stated.

#### PRO-LONG

- Links: <https://arxiv.org/abs/2607.20064> <https://github.com/alexisfox7/PRO-LONG>
- Read: <https://arxiv.org/abs/2607.20064> (read 2026-11-29)
- Date: 2026-07-22 (arXiv v1). The record: Wed, 22 Jul 2026 12:11:51 UTC (arXiv v1 submitted); latest v3 Mon, 12 Oct 2026 06:47:34 UTC.
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "keeping a complete, structured interaction log and using programmatic tools to search this history efficiently" — <https://arxiv.org/abs/2607.20064>
- Quote: "On NetHack, we find increasing gains from using PRO-LONG for cross-episodic memory, with scores reaching up to 2.2x those of a base coding agent." — <https://arxiv.org/abs/2607.20064>
- Quote: "On the full ARC-AGI-3 public game set, PRO-LONG improves over this baseline agent by an average of 18.0 percentage points across frontier models, and matches or exceeds state-of-the-art specialized harnesses (up to 97.4% best@2) while using 4.2-5.8x fewer tokens." — <https://arxiv.org/abs/2607.20064>
- Reason, at the first reading (our reading): The agent's complete interaction log, searched with programmatic tools; a log, not a graph.
- arXiv comment (as the abstract page gives it): none.
- Code repository alexisfox7/PRO-LONG: created 2026-03-07T19:15:27Z, licence MIT (GitHub's API: <https://api.github.com/repos/alexisfox7/PRO-LONG>, read 2026-11-29); created before the paper's v1 (2026-07-22): an earlier record of another kind.
- Placement: adjacent, group 3; clause not met: (a). Reason (our reading): The agent's complete interaction log, searched with programmatic tools; a log, not a graph (compare long-term-memory-structure, ours, IN by the tree that the parent links of Claude Code's transcripts form).

#### ReFold

- Links: <https://arxiv.org/abs/2610.07863>
- Read: <https://arxiv.org/abs/2610.07863> (read 2026-11-29)
- Date: 2026-10-06 (arXiv v1). The record: Tue, 6 Oct 2026 07:09:54 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "a training-free rendering layer that preserves the underlying interaction history while compressing only the model's rendered context" — <https://arxiv.org/abs/2610.07863>
- Quote: "Every removal is strictly reversible, a wrong removal costs one restore from the history rather than permanent content loss." — <https://arxiv.org/abs/2610.07863>
- Quote: "ReFold reduces token consumption by up to 2.5x and halves the KV-cache memory per session without degrading task success rates." — <https://arxiv.org/abs/2610.07863>
- Reason, at the first reading (our reading): Reversible folding of an agent's append-only history at the rendering layer (stubs and one-line notes, each restorable); no graph stated.
- arXiv comment (as the abstract page gives it): "27 pages, 6 figures, 14 tables".
- Placement: adjacent, group 3; clause not met: (a). Reason (our reading): Reversible folding of an agent's append-only history at the rendering layer; no graph stated.

#### ReSum

- Links: <https://arxiv.org/abs/2509.13313>
- Read: <https://arxiv.org/abs/2509.13313> (read 2026-11-29)
- Date: 2025-09-16 (arXiv v1). The record: Tue, 16 Sep 2025 17:57:22 UTC (arXiv v1 submitted); latest v3 Thu, 26 Mar 2026 06:50:32 UTC.
- Licence: CC0 1.0 (paper, per arXiv).
- Quote: "periodically invoking an external tool to condense interaction histories into compact summaries" — <https://arxiv.org/abs/2509.13313>
- Quote: "Extensive experiments show that ReSum achieves a 4.5% improvement over ReAct in training-free settings, with ReSum-GRPO yielding a further 8.2% gain." — <https://arxiv.org/abs/2509.13313>
- Reason, at the first reading (our reading): Periodic summaries of the interaction history; no graph; cited by GraMRAG.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 3; clause not met: (a). Reason (our reading): Periodic summaries of the interaction history; no graph.

#### The Epistemics of Agent Memory

- Links: <https://arxiv.org/abs/2609.33013> <https://arxiv.org/abs/2605.24775>
  - Not shown in the tables: arXiv 2605.24775 in the links of The Epistemics of Agent Memory, which the paper's comment names as PRIMA, the system that ran and verified its experiments, and not the entry itself
- Read: <https://arxiv.org/abs/2609.33013> (read 2026-11-29)
- Date: 2026-09-26 (arXiv v1). The record: Sat, 26 Sep 2026 23:10:45 UTC (arXiv v1 submitted).
- Licence: CC BY-NC-SA 4.0 (paper, per arXiv).
- Quote: "Long-horizon LLM agents must convert accumulated experience into durable memory, deciding what to keep, compress, abstract into reusable skills and rules, or forget." — <https://arxiv.org/abs/2609.33013>
- Quote: "Phase 2 learns when to promote experience and to which abstraction level under a token budget, achieving a verified +22.7% task-success improvement with 7x compression" — <https://arxiv.org/abs/2609.33013>
- Quote: "Phase 3 introduces ConsolidationBench, an oracle-by-construction benchmark that scores consolidation decisions against a known optimum on three non-circular axes" — <https://arxiv.org/abs/2609.33013>
- Reason, at the first reading (our reading): Measures and governs the decision to consolidate an agent's experience into memory; no graph stated.
- arXiv comment (as the abstract page gives it): "13 pages, 4 tables, no figures. A four-phase research program. Experiments executed and adversarially verified by PRIMA (arXiv:2605.24775); per-phase result files and preregistrations available to reviewers on request; certain mechanism internals held under controlled release (see Section 7)".
- Placement: adjacent, group 3; clause not met: (a). Reason (our reading): Measures and governs the decision to consolidate an agent's experience into memory; no graph stated.
- Placed at the first reading as: adjacent, no group. Placed here by the clauses, as given.

#### ChatGraPhT

- Links: <https://arxiv.org/abs/2512.22790>
- Read: <https://arxiv.org/abs/2512.22790> (read 2026-11-29)
- Date: 2025-12-28 (arXiv v1). The record: Sun, 28 Dec 2025 05:24:25 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "ChatGraPhT is an interactive tool that shows dialogue as a visual map, allowing users to branch and merge ideas, edit past messages, and receive guidance that prompts deeper reflection." — <https://arxiv.org/abs/2512.22790>
- Quote: "Our inquiry suggests that keeping the conversation structure visible, allowing branching and merging, and suggesting patterns or ways to combine ideas deepened user reflective engagement." — <https://arxiv.org/abs/2512.22790>
- Reason, at the first reading (our reading): An interface that shows a dialogue as a node-link map with branching and merging; the abstract does not state that a branch's context is given to the model.
- arXiv comment (as the abstract page gives it): "Early-stage research prototype; exploratory study".
- Placement: adjacent, group 4; clause not met: (b). Reason (our reading): An interface that shows a dialogue as a node-link map with branching and merging; the abstract does not state that a branch's context is given to the model.

#### GraphPlanner

- Links: <https://arxiv.org/abs/2604.23626> <https://github.com/ulab-uiuc/GraphPlanner>
- Read: <https://arxiv.org/abs/2604.23626> (read 2026-11-29)
- Date: 2026-04-26 (arXiv v1). The record: Sun, 26 Apr 2026 09:38:32 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "leveraging a heterogeneous graph, denoted as GARNet, to capture interaction memories among queries, agents, and responses" — <https://arxiv.org/abs/2604.23626>
- Quote: "GraphPlanner outperforms strong single-round and multi-round routers, improving accuracy by up to 9.3% while reducing GPU cost from 186.26 GiB to 1.04 GiB" — <https://arxiv.org/abs/2604.23626>
- Reason, at the first reading (our reading): A heterogeneous graph of interaction memories among queries, agents and responses conditions a learned router's choice of model and role, not a model's generation.
- arXiv comment (as the abstract page gives it): none.
- Code repository ulab-uiuc/GraphPlanner: created 2026-03-02T04:43:44Z, licence none detected (GitHub's API: <https://api.github.com/repos/ulab-uiuc/GraphPlanner>, read 2026-11-29); created before the paper's v1 (2026-04-26): an earlier record of another kind.
- Placement: adjacent, group 4; clause not met: (b). Reason (our reading): A graph of interaction memories among queries, agents and responses conditions a learned router's choice of model and role, not a model's generation.

#### OpenRath

- Links: <https://arxiv.org/abs/2606.19409>
- Read: <https://arxiv.org/abs/2606.19409> (read 2026-11-29)
- Date: 2026-06-17 (arXiv v1). The record: Wed, 17 Jun 2026 15:19:19 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "A Session is branchable, inspectable, replayable, backend-aware, and composable." — <https://arxiv.org/abs/2606.19409>
- Quote: "It records conversation chunks, sandbox placement, lineage metadata, token usage, pending work, and tool evidence" — <https://arxiv.org/abs/2606.19409>
- Quote: "Its claims are limited to controlled runtime properties, while broad quantitative comparisons, live-provider quality, optional-backend availability, and memory quality are left for follow-on evaluation." — <https://arxiv.org/abs/2606.19409>
- Reason, at the first reading (our reading): Branchable, replayable sessions carrying lineage metadata as the runtime value; fork and merge are stated, but no graph is named, and the abstract does not state that a session's record conditions generation.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 4; clause not met: (a), (b). Reason (our reading): Branchable, replayable sessions carrying lineage metadata; no graph is named, and the abstract does not state that a session's record conditions generation.

#### StateTape

- Links: <https://arxiv.org/abs/2609.36319>
- Read: <https://arxiv.org/abs/2609.36319> (read 2026-11-29)
- Date: 2026-09-28 (arXiv v1). The record: Mon, 28 Sep 2026 21:52:27 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "model the repository as a symbol-level code graph" — <https://arxiv.org/abs/2609.36319>
- Quote: "a tape marks the symbols each write changed" — <https://arxiv.org/abs/2609.36319>
- Quote: "Empirically, we demonstrate that StateTape can effectively clear falsified records and retrieve what is needed, and thus achieve a higher resolve rate in all experiments spanned by six coding agents and three edit-heavy benchmarks with little computational overhead." — <https://arxiv.org/abs/2609.36319>
- Reason, at the first reading (our reading): Keeps a coding agent's held records current by marking, on a code graph of the repository, what each write changed; the graph is of the code, not of the records.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 4; clause not met: (c). Reason (our reading): Marks, on a code graph of the repository, what each write changed, to keep a coding agent's held records current; the graph is of the code, not of the records.

#### MemLineage

- Links: <https://arxiv.org/abs/2605.14421>
- Read: <https://arxiv.org/abs/2605.14421> (read 2026-11-29)
- Date: 2026-05-14 (arXiv v1). The record: Thu, 14 May 2026 06:07:54 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "a weighted derivation DAG records which retrieved entries influenced each new memory" — <https://arxiv.org/abs/2605.14421>
- Quote: "MemLineage is the only configuration in that harness that drives all three columns to zero ASR, while sub-millisecond per-operation overhead keeps it well below the noise floor of any LLM call." — <https://arxiv.org/abs/2605.14421>
- Reason, at the first reading (our reading): A guard, not a retriever: a derivation DAG over the agent's memory entries (which retrieved entries influenced each new one) gates sensitive actions.
- arXiv comment (as the abstract page gives it): "24 pages, 8 figures. Rui Hou is the corresponding author".
- Quote: "The sensitive-action gate then refuses dispatches whose active justification descends from an external ancestor, while still allowing benign recall." — <https://arxiv.org/abs/2605.14421>
- Placement: adjacent, group 5; clause not met: (a), (b). Reason (our reading): A derivation DAG over the agent's memory entries, read to refuse the dispatch of sensitive actions; what an entry holds is not stated, nor that what is read from the graph conditions generation.
- In the first and second revisions its clause not met was given as (b) alone.

#### Graph-based Agent Memory: Taxonomy, Techniques, and Applications (survey), with the Awesome-GraphMemory list

- Links: <https://arxiv.org/abs/2602.05665> <https://github.com/DEEP-PolyU/Awesome-GraphMemory>
- Read: <https://arxiv.org/abs/2602.05665> (read 2026-11-29); <https://raw.githubusercontent.com/DEEP-PolyU/Awesome-GraphMemory/main/README.md> (read 2026-11-29); <https://api.github.com/repos/DEEP-PolyU/Awesome-GraphMemory> (read 2026-11-29)
- Date: 2026-02-05 (arXiv v1). The record: Thu, 5 Feb 2026 13:49:05 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper); code DEEP-PolyU/Awesome-GraphMemory: none detected by GitHub (repository created 2025-12-14T14:18:24Z).
- Quote: "This survey presents a comprehensive review of agent memory from the graph-based perspective." — <https://arxiv.org/abs/2602.05665>
- Quote: "including short-term vs. long-term memory, knowledge vs. experience memory, non-structural vs. structural memory" — <https://arxiv.org/abs/2602.05665>
- Quote: "You are very welcome to contribute to this repository" — <https://raw.githubusercontent.com/DEEP-PolyU/Awesome-GraphMemory/main/README.md>
- Note: a survey; the list README has 108 entries marked [[Paper]] (counted with grep -c) and does not list GraMRAG, VimRAG, MemQ, CMV, Agora or ContextWeaver (grep, 0 matches each)
- Reason, at the first reading (our reading): Not a system: the existing survey and pull-request list of graph-based agent memory, a wider field that contains the proposed category (its 'experience memory' with graph structure).
- arXiv comment (as the abstract page gives it): none.
- Code repository DEEP-PolyU/Awesome-GraphMemory: created 2025-12-14T14:18:24Z, licence none detected (GitHub's API: <https://api.github.com/repos/DEEP-PolyU/Awesome-GraphMemory>, read 2026-11-29); created before the paper's v1 (2026-02-05): an earlier record of another kind.
- Placement: adjacent, group 6; clause not met: — (not a system). Reason (our reading): Not a system: the existing survey and pull-request list of graph-based agent memory, the wider field that contains this list's category.

#### Graph-Mediated Large Language Model Systems in the Agentic Era: Reasoning, Knowledge, Retrieval, Execution, and Coordination (survey)

- Links: <https://arxiv.org/abs/2611.05953>
- Read: <https://arxiv.org/abs/2611.05953> (read 2026-11-29)
- Date: 2026-11-04 (arXiv v1). The record: Wed, 4 Nov 2026 04:47:38 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "This survey introduces an operation-level role--locus taxonomy for reasoning, knowledge and evidence, retrieval and memory, execution, and coordination." — <https://arxiv.org/abs/2611.05953>
- Note: a survey
- Reason, at the first reading (our reading): Not a system: a survey of the roles graphs play in LLM systems, including memory and execution dependencies.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 6; clause not met: — (not a system). Reason (our reading): Not a system: a survey of the roles graphs play in LLM systems, memory and execution dependencies among them.

#### Memory in the Age of AI Agents (survey)

- Links: <https://arxiv.org/abs/2512.13564>
- Read: <https://arxiv.org/abs/2512.13564> (read 2026-11-29)
- Date: 2025-12-15 (arXiv v1). The record: Mon, 15 Dec 2025 17:22:34 UTC (arXiv v1 submitted); latest v2 Tue, 13 Jan 2026 09:33:57 UTC.
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "We begin by clearly delineating the scope of agent memory and distinguishing it from related concepts such as LLM memory, retrieval augmented generation (RAG), and context engineering." — <https://arxiv.org/abs/2512.13564>
- Note: a survey
- Reason, at the first reading (our reading): Not a system: a survey that separates agent memory from RAG and context engineering and classes memory as factual, experiential and working.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 6; clause not met: — (not a system). Reason (our reading): Not a system: a survey that separates agent memory from RAG and context engineering.

#### AriGraph

- Links: <https://arxiv.org/abs/2407.04363> <https://github.com/AIRI-Institute/AriGraph>
- Read: <https://arxiv.org/abs/2407.04363> (read 2026-11-29)
- Date: 2024-07-05 (arXiv v1). The record: Fri, 5 Jul 2024 09:06:47 UTC (arXiv v1 submitted); latest v3 Thu, 15 May 2025 10:57:51 UTC.
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "the agent constructs and updates a memory graph that integrates semantic and episodic memories while exploring the environment" — <https://arxiv.org/abs/2407.04363>
- Quote: "Results show that our approach markedly outperforms other established memory methods and strong RL baselines in a range of problems of varying complexity." — <https://arxiv.org/abs/2407.04363>
- Note: the abstract gives no number
- Our reading: A memory graph built while exploring that joins semantic and episodic memories (a mixed case).
- arXiv comment (as the abstract page gives it): "Code for this work is avaliable at this https URL".
- Code repository AIRI-Institute/AriGraph: created 2024-07-03T11:59:13Z, licence MIT (GitHub's API: <https://api.github.com/repos/AIRI-Institute/AriGraph>, read 2026-11-29); created before the paper's v1 (2024-07-05): an earlier record of another kind.
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A memory graph of "semantic and episodic memories" built while the agent explores; the abstract does not say what a memory holds.
- Placed at the first reading, and in the first and second revisions, as: IN. Placed here by the clauses, as given.

#### EXG

- Links: <https://arxiv.org/abs/2605.17721>
- Read: <https://arxiv.org/abs/2605.17721> (read 2026-11-29)
- Date: 2026-05-18 (arXiv v1). The record: Mon, 18 May 2026 00:50:23 UTC (arXiv v1 submitted).
- Licence: CC BY-NC-ND 4.0 (paper, per arXiv).
- Quote: "an experience graph framework for self-evolving agents that explicitly organizes accumulated successes and failures into a structured, relational representation" — <https://arxiv.org/abs/2605.17721>
- Quote: "Extensive experiments across code generation and reasoning benchmarks show that EXG attains more favorable performance-efficiency trade-offs than reflection- and memory-based baselines in both online and offline evaluations." — <https://arxiv.org/abs/2605.17721>
- Note: the abstract gives no number
- Reason, at the first reading (our reading): Successes and failures from the agent's runs organised as an experience graph, grown online and reused across tasks.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): An experience graph that organizes "accumulated successes and failures" into "a structured, relational representation"; the abstract names no node and does not say what one holds.
- Placed at the first reading, and in the first, second and third revisions, as: IN. Placed here by the clauses, as given.

#### ExpGuard

- Links: <https://arxiv.org/abs/2611.32085>
- Read: <https://arxiv.org/abs/2611.32085> (read 2026-11-29)
- Date: 2026-11-24 (arXiv v1). The record: Tue, 24 Nov 2026 07:09:54 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "ExpGuard integrates experience semantics with provenance and execution dependencies in a task-conditioned heterogeneous graph to predict attack and task-failure risks before experience reuse" — <https://arxiv.org/abs/2611.32085>
- Quote: "Extensive experiments demonstrate the effectiveness of ExpGuard in identifying risky experiences and defending agents against experience corruption." — <https://arxiv.org/abs/2611.32085>
- Note: the abstract gives no number
- arXiv comment (as the abstract page gives it): none.
- Quote: "Long-horizon large language model (LLM) agents distill past trajectories into reusable experiences." — <https://arxiv.org/abs/2611.32085>
- Quote: "ExpGuard repairs candidate experiences flagged as high-risk by the graph-based predictor at retrieval and re-predicts their risks before they enter the agent's active experience context." — <https://arxiv.org/abs/2611.32085>
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A heterogeneous graph that integrates experience semantics with provenance and execution dependencies, to predict risk before an experience is reused; the abstract names what the graph holds only as experiences, distilled from past trajectories, and does not say what one holds.
- Placed at the first reading as: adjacent, group 5; in the first revision as: IN. Placed here by the clauses, as given.

#### GraphMemix

- Links: <https://arxiv.org/abs/2608.26983> <https://github.com/memorax-ai/graphmemix>
- Read: <https://arxiv.org/abs/2608.26983> (read 2026-11-29)
- Date: 2026-08-27 (arXiv v1). The record: Thu, 27 Aug 2026 11:28:49 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "models memory organization as query-aware evidence-forest construction" — <https://arxiv.org/abs/2608.26983>
- Quote: "Experimental results across four long-term multimodal memory benchmarks demonstrate significant improvements with different foundation models and establish a new Pareto frontier between accuracy and lifecycle cost." — <https://arxiv.org/abs/2608.26983>
- Reason, at the first reading (our reading): A query-time forest of memories linked by schema and semantic relations; the node referent is not stated in the abstract.
- arXiv comment (as the abstract page gives it): "Project page with code: this https URL".
- Note: the arXiv page links <https://github.com/ligeng0197/graphmemix>, which GitHub's API redirects (HTTP 301) to the repository memorax-ai/graphmemix (<https://api.github.com/repos/ligeng0197/graphmemix>, 2026-11-29: HTTP 301; the record it redirects to: <https://api.github.com/repositories/1353610868>, read 2026-11-29).
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A query-time forest of "seed memories" linked by schema and semantic relations; the abstract does not say what a memory holds (its code README, not a source of this placement, calls them image, video, email and text evidence).

#### HiGram

- Links: <https://arxiv.org/abs/2608.05095>
- Read: <https://arxiv.org/abs/2608.05095> (read 2026-11-29)
- Date: 2026-08-05 (arXiv v1). The record: Wed, 5 Aug 2026 17:32:43 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "organizes the memory into coarse-to-fine architecture composed of upper-level nodes and MemoryUnits" — <https://arxiv.org/abs/2608.05095>
- Quote: "Experiments on benchmarks for long-term conversational question answering and conflict-aware memory evaluation demonstrate that our method demonstrate substantial improvements over baselines in answer quality and token efficiency." — <https://arxiv.org/abs/2608.05095>
- Reason, at the first reading (our reading): A hierarchical graph of memory units updated by path-level rewriting; the abstract speaks of facts and feedback, not of the agent's steps.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A hierarchical graph of "upper-level nodes and MemoryUnits", updated by path-level rewriting; the abstract does not say what a node or a unit holds.

#### HyMEM

- Links: <https://arxiv.org/abs/2603.10291>
- Read: <https://arxiv.org/abs/2603.10291> (read 2026-11-29)
- Date: 2026-03-11 (arXiv v1). The record: Wed, 11 Mar 2026 00:17:44 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "a graph-based memory that couples discrete high-level symbolic nodes with continuous trajectory embeddings" — <https://arxiv.org/abs/2603.10291>
- Quote: "notably, it boosts Qwen2.5-VL-7B by +22.5% and outperforms Gemini2.5-Pro-Vision and GPT-4o" — <https://arxiv.org/abs/2603.10291>
- Reason, at the first reading (our reading): GUI-agent memory from trajectories as a graph of symbolic nodes coupled with trajectory embeddings; multi-hop retrieval and node updates.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A graph of "discrete high-level symbolic nodes" for GUI agents; the abstract does not say what a symbolic node stands for. On the edge: each node is coupled with "continuous trajectory embeddings".
- Placed at the first reading, and in the first and second revisions, as: IN. Placed here by the clauses, as given.

#### LatentGraphMem

- Links: <https://arxiv.org/abs/2601.03417>
- Read: <https://arxiv.org/abs/2601.03417> (read 2026-11-29)
- Date: 2026-01-06 (arXiv v1). The record: Tue, 6 Jan 2026 21:10:10 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "stores a graph-structured memory in latent space for stability and efficiency, and exposes a task-specific subgraph retrieval interface" — <https://arxiv.org/abs/2601.03417>
- Quote: "Experiments on long-horizon benchmarks across multiple model scales show that LatentGraphMem consistently outperforms representative explicit-graph and latent-memory baselines" — <https://arxiv.org/abs/2601.03417>
- Reason, at the first reading (our reading): A graph memory held in latent space for evidence in long contexts; not stated to be built from an agent's own records.
- arXiv comment (as the abstract page gives it): "11 pages, 5 figures".
- Quote: "answer queries when relevant evidence is sparse and dispersed across very long contexts" — <https://arxiv.org/abs/2601.03417>
- Placement: adjacent, group 7; clause not met: (a), (c). Reason (our reading): A graph memory held in latent space for evidence in long contexts; the abstract says neither what its nodes are nor that it is built from an agent's own records.
- Placed at the first reading as: adjacent, no group. Placed here by the clauses, as given.

#### MAGMA

- Links: <https://arxiv.org/abs/2601.03236>
- Read: <https://arxiv.org/abs/2601.03236> (read 2026-11-29)
- Date: 2026-01-06 (arXiv v1). The record: Tue, 6 Jan 2026 18:29:43 UTC (arXiv v1 submitted); latest v2 Thu, 16 Apr 2026 05:56:29 UTC.
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "represents each memory item across orthogonal semantic, temporal, causal, and entity graphs" — <https://arxiv.org/abs/2601.03236>
- Quote: "Experiments on LoCoMo and LongMemEval demonstrate that MAGMA consistently outperforms state-of-the-art agentic memory systems in long-horizon reasoning tasks." — <https://arxiv.org/abs/2601.03236>
- Note: the abstract gives no number
- Reason, at the first reading (our reading): Each memory item placed in semantic, temporal, causal and entity graphs; retrieval is policy-guided traversal over these views.
- arXiv comment (as the abstract page gives it): "ACL 2026 Main".
- Quote: "Memory-Augmented Generation (MAG) extends Large Language Models with external memory to support long-context reasoning" — <https://arxiv.org/abs/2601.03236>
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A memory item represented across semantic, temporal, causal and entity graphs; the abstract does not say what a memory item is.
- Placed at the first reading as: IN. Placed here by the clauses, as given.

#### MemQ

- Links: <https://arxiv.org/abs/2605.08374> <https://github.com/jwliao-ai/MemQ>
- Read: <https://arxiv.org/abs/2605.08374> (read 2026-11-29); <https://api.github.com/repos/jwliao-ai/MemQ> (read 2026-11-29)
- Date: 2026-05-08 (arXiv v1). The record: Fri, 8 May 2026 18:30:24 UTC (arXiv v1 submitted); latest v4 Mon, 12 Oct 2026 11:08:11 UTC.
- Licence: arXiv non-exclusive distribution licence (paper); code jwliao-ai/MemQ: MIT (repository created 2026-05-08T16:43:38Z).
- Quote: "propagating credit backward through a provenance DAG that records which memories were retrieved when each new memory was created" — <https://arxiv.org/abs/2605.08374>
- Quote: "Across five interaction, code-generation, and agentic benchmarks, MemQ improves average held-out, final runtime, and cumulative success rates over the baseline with the highest average for each metric by 2.53, 4.23, and 2.13 percentage points, respectively." — <https://arxiv.org/abs/2605.08374>
- Reason, at the first reading (our reading): Episodic memories of the agent linked in a provenance DAG (which memories were retrieved when each new one was written); retrieval is guided by values learned over that DAG.
- arXiv comment (as the abstract page gives it): "32 pages, 13 figures, including appendices".
- Code repository jwliao-ai/MemQ: created 2026-05-08T16:43:38Z, licence MIT (GitHub's API: <https://api.github.com/repos/jwliao-ai/MemQ>, read 2026-11-29).
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A provenance DAG over the agent's memories, recording which were retrieved when each new one was created; the abstract names the nodes only as memories. On the edge: its code README, not a source of this placement, says each memory compresses a trajectory (SOURCES.md section 2).
- Placed at the first reading, and in the first and second revisions, as: IN. Placed here by the clauses, as given.
- Note: on the edge for (a): its code README, read for the check in section 2 and not a source of this placement, says what a memory holds (section 2).

#### MemWeaver

- Links: <https://arxiv.org/abs/2601.18204>
- Read: <https://arxiv.org/abs/2601.18204> (read 2026-11-29)
- Date: 2026-01-26 (arXiv v1). The record: Mon, 26 Jan 2026 06:39:27 UTC (arXiv v1 submitted).
- Licence: CC BY-NC-SA 4.0 (paper, per arXiv).
- Quote: "consolidates long-term agent experiences into three interconnected components: a temporally grounded graph memory for structured relational reasoning, an experience memory that abstracts recurring interaction patterns from repeated observations, and a passage memory that preserves original textual evidence." — <https://arxiv.org/abs/2601.18204>
- Quote: "Experiments on the LoCoMo benchmark demonstrate that MemWeaver substantially improves multi-hop and temporal reasoning accuracy while reducing input context length by over 95\% compared to long-context baselines." — <https://arxiv.org/abs/2601.18204>
- Reason, at the first reading (our reading): A temporally grounded graph memory beside an experience memory and a passage memory of original text; what the graph's nodes are is not stated in the abstract.
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A temporally grounded graph memory beside an experience memory and a passage memory; the abstract does not say what the graph's nodes are.

#### MRAgent (Memory is Reconstructed, Not Retrieved)

- Links: <https://arxiv.org/abs/2606.06036>
- Read: <https://arxiv.org/abs/2606.06036> (read 2026-11-29)
- Date: 2026-06-04 (arXiv v1). The record: Thu, 4 Jun 2026 11:29:46 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "We represent memory as a Cue-Tag-Content graph, where associative tags serve as semantic bridges connecting fine-grained cues to memory contents." — <https://arxiv.org/abs/2606.06036>
- Quote: "Experiments on the LoCoMo benchmark and LongMemEval benchmark demonstrate significant improvements over strong baselines (up to 23%), while substantially reducing token and runtime cost" — <https://arxiv.org/abs/2606.06036>
- Reason, at the first reading (our reading): Interaction history as a Cue-Tag-Content graph explored iteratively during reasoning; content nodes hold the memory contents, cue and tag nodes are semantic (a mixed case).
- arXiv comment (as the abstract page gives it): "Accepted at ICML 2026".
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A Cue-Tag-Content graph over the agent's long interaction histories; a content node is said to hold only "memory contents", and of the cues and tags only that the tags connect the cues to them ("associative tags serve as semantic bridges connecting fine-grained cues to memory contents"). On the edge: its three kinds of node are named (compare A-MEM, IN, whose note is said to hold "contextual descriptions, keywords, and tags").
- Placed at the first reading, and in the first and second revisions, as: IN. Placed here by the clauses, as given.

#### TokenMizer

- Links: <https://github.com/Shweta-Mishra-ai/tokenmizer-research>
- Read: <https://api.github.com/search/repositories?q=session+graph+memory&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/Shweta-Mishra-ai/tokenmizer-research/main/README.md> (read 2026-11-29)
- Date: 2026-06-04 (repository created). The record: 2026-06-04T15:49:29Z (GitHub repository created); last push 2026-11-16T07:46:48Z.
- Licence: MIT (code, per GitHub API).
- Quote: "a graph-structured session-memory system for long-horizon LLM context management" — <https://raw.githubusercontent.com/Shweta-Mishra-ai/tokenmizer-research/main/README.md>, <https://api.github.com/search/repositories?q=session+graph+memory&per_page=100>
- Quote: "a pre-registered evaluation on **1,467 real agent sessions** from public SWE-bench trajectories" — <https://raw.githubusercontent.com/Shweta-Mishra-ai/tokenmizer-research/main/README.md>
- Quote: "| Runtime-error recall | 63.1% | **91.9%** | +28.8 [+25.3, +32.6] |" — <https://raw.githubusercontent.com/Shweta-Mishra-ai/tokenmizer-research/main/README.md>
- Quote: "a controlled 100-session, 8-method comparison of the released TokenMizer 0.5.4 against deterministic reimplementations of MemGPT, Mem0, Graphiti/Zep and GraphRAG plus three naive baselines" — <https://raw.githubusercontent.com/Shweta-Mishra-ai/tokenmizer-research/main/README.md>
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A graph-structured session memory for long-horizon LLM context management; the README does not say what the graph's nodes hold. On the edge: it speaks of graph edges built by extraction, of links to files, and of facts, errors and tasks kept in a resume block.
- Placed at the first reading as: IN. Placed here by the clauses, as given.

#### Trainable Graph Memory (From Experience to Strategy)

- Links: <https://arxiv.org/abs/2511.07800>
- Read: <https://arxiv.org/abs/2511.07800> (read 2026-11-29)
- Date: 2025-11-11 (arXiv v1). The record: Tue, 11 Nov 2025 03:36:33 UTC (arXiv v1 submitted).
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "The graph abstracts raw agent trajectories into structured decision paths in a state machine and further distills them into high-level, human-interpretable strategic meta-cognition." — <https://arxiv.org/abs/2511.07800>
- Quote: "Empirically, the learnable graph memory delivers robust generalization, improves LLM agents' strategic reasoning performance, and provides consistent benefits during Reinforcement Learning (RL) training." — <https://arxiv.org/abs/2511.07800>
- Note: the abstract gives no number
- Reason, at the first reading (our reading): Raw agent trajectories abstracted into decision paths and strategies in a multi-layer graph, with utilities learned from reward.
- arXiv comment (as the abstract page gives it): none.
- Quote: "These optimized strategies are then dynamically integrated into the LLM agent's training loop through meta-cognitive prompting." — <https://arxiv.org/abs/2511.07800>
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A trainable graph that "abstracts raw agent trajectories into structured decision paths in a state machine" and distils them into strategies; the abstract names no node and does not say what one holds.
- Placed at the first reading, and in the first, second and third revisions, as: IN. Placed here by the clauses, as given.

#### Trajectory Graph Copilot

- Links: <https://arxiv.org/abs/2607.27443>
- Read: <https://arxiv.org/abs/2607.27443> (read 2026-11-29)
- Date: 2026-07-29 (arXiv v1). The record: Wed, 29 Jul 2026 20:14:43 UTC (arXiv v1 submitted).
- Licence: CC BY 4.0 (paper, per arXiv).
- Quote: "models historical trajectories as a probabilistic graph and uses a Graph Neural Network to identify sequential action patterns that frequently lead to failure" — <https://arxiv.org/abs/2607.27443>
- Quote: "The extensive experiments on four benchmarks with three LLM agents demonstrate a $14.69\%$ pass ratio improvement on average." — <https://arxiv.org/abs/2607.27443>
- Reason, at the first reading (our reading): Historical trajectories as a probabilistic graph; a GNN over it warns the agent before an action (read back as a warning, not as context).
- arXiv comment (as the abstract page gives it): none.
- Placement: adjacent, group 7; clause not met: (a). Reason (our reading): A probabilistic graph that "models historical trajectories", over which a graph neural network warns the agent before an action; the abstract names no node and does not say what one holds.
- Placed at the first reading, and in the first, second and third revisions, as: IN. Placed here by the clauses, as given.

### Other uses of the name, and DAGs that are not memory (9)

#### CAG-Bench (Benchmarking Persistent Project Memory in Local Language Models: CAG vs RAG vs DAG over 30 Sequential Tasks)

- Links: <https://doi.org/10.5281/zenodo.19979272>
- Read: <https://api.datacite.org/dois?query=%22RAG%20DAG%22&page%5Bsize%5D=50> (read 2026-11-29)
- Date: 2026-05-02 (Zenodo record). The record: 2026-05-02 (Zenodo record, DataCite 'Issued').
- Licence: CC BY 4.0 (DataCite rights field).
- Quote: "fixed-workflow generation (DAG)" — <https://api.datacite.org/dois?query=%22RAG%20DAG%22&page%5Bsize%5D=50> (the DataCite record's description), <https://api.datacite.org/dois?query=%22RAG%20DAG%22&page%5Bsize%5D=50>
- Quote: "On qwen2.5-coder:7b (3 trials), CAG achieves a composite score of 48.5 vs. 29.6 (RAG) and 28.5 (DAG), with continuity recall of 54.2% vs. 17.1% and 17.0% respectively" — <https://api.datacite.org/dois?query=%22RAG%20DAG%22&page%5Bsize%5D=50> (the DataCite record's description), <https://api.datacite.org/dois?query=%22RAG%20DAG%22&page%5Bsize%5D=50>
- Quote: "We introduce memory_usage_rate, a diagnostic metric measuring whether selected memory concepts appear in the model's final answer." — <https://api.datacite.org/dois?query=%22RAG%20DAG%22&page%5Bsize%5D=50> (the DataCite record's description), <https://api.datacite.org/dois?query=%22RAG%20DAG%22&page%5Bsize%5D=50>
- Reason, at the first reading (our reading): Its 'DAG' arm is fixed-workflow generation, not a graph memory; listed because it measures whether retrieved memory is used.
- Placement: another use of the name, or a DAG that is not memory. What its DAG is (our reading): Its 'DAG' arm is fixed-workflow generation, not a graph memory; listed because it measures whether retrieved memory is used (memory_usage_rate).

#### long-term-memory-structure profile (ours)

- Links: <https://github.com/long-term-memory-structure/.github/blob/main/profile/README.md>
- Read: <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md> (read 2026-11-29)
- Date: 2026-11-23 (repository created). The record: the .github repository created 2026-11-23T09:59:43Z (GitHub's API; the listing in section 3).
- Licence: none detected by GitHub.
- Quote: "We call this RAGDAG. `ltms-semantic` does it today, with ltms's addresses" — <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md>
- Quote: "these are its ideas, not the packages' features" — <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md>
- Quote: "a handoff is an edge from one window to the next: a working piece of the larger design below" — <https://raw.githubusercontent.com/long-term-memory-structure/.github/main/profile/README.md>
- Placement: another use of the name, or a DAG that is not memory. What its DAG is (our reading): ltms-semantic: answers with addresses; DAG: a larger design, of which it calls ltms-driver (IN) a working piece.

#### ragdag (ahmed-hashim-pro)

- Links: <https://github.com/ahmed-hashim-pro/ragdag>
- Read: <https://api.github.com/search/repositories?q=rag+dag&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/ahmed-hashim-pro/ragdag/main/README.md> (read 2026-11-29)
- Date: 2026-10-18 (repository created). The record: 2026-10-18T01:56:00Z (GitHub repository created); last push 2026-10-19T16:44:21Z.
- Licence: MIT (code, per GitHub API).
- Quote: "**Airflow DAGs** extract, chunk, embed and index them into **Postgres + pgvector**" — <https://raw.githubusercontent.com/ahmed-hashim-pro/ragdag/main/README.md>
- Note: none reported in the README head read
- Reason, at the first reading (our reading): Uses the name for document RAG whose ingestion runs as Airflow DAGs; the DAG is a workflow.
- Placement: another use of the name, or a DAG that is not memory. What its DAG is (our reading): Document RAG whose ingestion runs as Airflow DAGs.

#### Ragdag (husseljoo)

- Links: <https://github.com/husseljoo/Ragdag>
- Read: <https://api.github.com/search/repositories?q=ragdag&per_page=100> (read 2026-11-29)
- Date: 2021-08-16 (repository created). The record: 2021-08-16T09:54:23Z (GitHub repository created); last push 2021-08-31T11:58:26Z.
- Licence: none detected by GitHub (license: null) (code, per GitHub API).
- Quote: "A simple web application in Java using Tomcat as a Webserver and Servlet container." — <https://api.github.com/search/repositories?q=ragdag&per_page=100>
- Note: none
- Reason, at the first reading (our reading): An unrelated use of the name (a Java web application, 2021); no README (raw README.md returned 404).
- Placement: another use of the name, or a DAG that is not memory. What its DAG is (our reading): An unrelated use of the name: a Java web application (2021).

#### ragdag (RMWinslow)

- Links: <https://github.com/RMWinslow/ragdag>
- Read: <https://api.github.com/search/repositories?q=ragdag&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/RMWinslow/ragdag/master/README.md> (read 2026-11-29)
- Date: 2026-04-08 (repository created). The record: 2026-04-08T03:36:16Z (GitHub repository created); last push 2026-04-27T04:45:59Z.
- Licence: MIT (code, per GitHub API).
- Quote: "This is the scaffold for a knowledge graph management system." — <https://raw.githubusercontent.com/RMWinslow/ragdag/master/README.md>
- Note: none
- Reason, at the first reading (our reading): A placeholder scaffold under the name; no store of records described.
- Placement: another use of the name, or a DAG that is not memory. What its DAG is (our reading): A placeholder scaffold; no store of records described.

#### ragdag (samoliverschumacher)

- Links: <https://github.com/samoliverschumacher/ragdag>
- Read: <https://api.github.com/repos/samoliverschumacher/ragdag> (read 2026-11-29); <https://raw.githubusercontent.com/samoliverschumacher/ragdag/main/README.md> (read 2026-11-29); <https://api.github.com/repos/samoliverschumacher/ragdag/commits?per_page=100> (read 2026-11-29)
- Date: 2024-03-19 (repository created). The record: 2024-03-19T09:14:11Z (GitHub repository created); last push 2024-06-30T10:14:54Z.
- Licence: none detected by GitHub (license: null) (code, per GitHub API).
- Quote: "So the design of RAG systems is a Directed Acyclic Graph (D.A.G.), or Pipeline." — <https://raw.githubusercontent.com/samoliverschumacher/ragdag/main/README.md>
- Quote: "A stateless step in a pipeline, or a edge in a DAG." — <https://raw.githubusercontent.com/samoliverschumacher/ragdag/main/README.md>
- Note: none reported in the README; 18 commits on main between 2024-03-19 and 2024-03-26 (commit author dates, GitHub API)
- Reason, at the first reading (our reading): The earliest use of the name for retrieval-augmented generation found (repository created 2024-03-19): the DAG is the RAG pipeline's steps (retrieve, rerank, generate), not a store of records.
- Placement: another use of the name, or a DAG that is not memory. What its DAG is (our reading): The RAG pipeline's steps (retrieve, rerank, generate) drawn as a DAG.

#### RAGDAG (ValerianFourel)

- Links: <https://github.com/ValerianFourel/RAGDAG>
- Read: <https://api.github.com/search/repositories?q=ragdag&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/ValerianFourel/RAGDAG/main/README.md> (read 2026-11-29)
- Date: 2026-07-30 (repository created). The record: 2026-07-30T13:02:01Z (GitHub repository created); last push 2026-08-04T15:13:01Z.
- Licence: none detected by GitHub (license: null) (code, per GitHub API).
- Quote: "Causal retrieval MVP — treating a RAG retrieval pipeline as a DAG you can intervene on." — <https://raw.githubusercontent.com/ValerianFourel/RAGDAG/main/README.md>
- Quote: "This is a self-contained research experiment on BEIR NFCorpus" — <https://raw.githubusercontent.com/ValerianFourel/RAGDAG/main/README.md>
- Reason, at the first reading (our reading): Uses the name for a retrieval pipeline treated as a causal DAG to intervene on; not a memory.
- Placement: another use of the name, or a DAG that is not memory. What its DAG is (our reading): A retrieval pipeline treated as a causal DAG to intervene on.

#### RagDAG Playground (GKjohns)

- Links: <https://github.com/GKjohns/ragdag_playground>
- Read: <https://api.github.com/search/repositories?q=ragdag&per_page=100> (read 2026-11-29); <https://raw.githubusercontent.com/GKjohns/ragdag_playground/main/README.md> (read 2026-11-29)
- Date: 2026-01-03 (repository created). The record: 2026-01-03T20:27:24Z (GitHub repository created); last push 2026-01-03T21:22:31Z.
- Licence: none detected by GitHub (license: null) (code, per GitHub API).
- Quote: "An experimental framework for orchestrating multi-step LLM reasoning as executable DAGs." — <https://raw.githubusercontent.com/GKjohns/ragdag_playground/main/README.md>
- Quote: "Half-baked and experimental." — <https://raw.githubusercontent.com/GKjohns/ragdag_playground/main/README.md>
- Reason, at the first reading (our reading): Uses the name for an LLM-generated execution plan as a DAG of calls; a plan, not a memory.
- Placement: another use of the name, or a DAG that is not memory. What its DAG is (our reading): An LLM-generated execution plan as a DAG of calls.

#### S-DAG

- Links: <https://arxiv.org/abs/2511.06727>
- Read: <https://arxiv.org/abs/2511.06727> (read 2026-11-29)
- Date: 2025-11-10 (arXiv v1). The record: Mon, 10 Nov 2025 05:40:02 UTC (arXiv v1 submitted); latest v2 Wed, 19 Nov 2025 13:09:21 UTC.
- Licence: arXiv non-exclusive distribution licence (paper).
- Quote: "where nodes represent subjects and edges encode information flow" — <https://arxiv.org/abs/2511.06727>
- Quote: "Extensive experiments show that our approach significantly outperforms existing task-level model selection and multi-agent collaboration baselines in accuracy and efficiency." — <https://arxiv.org/abs/2511.06727>
- Reason, at the first reading (our reading): A DAG of subjects used to route a query among models; not a memory of records.
- arXiv comment (as the abstract page gives it): "Accepted by AAAI 2026".
- Placement: another use of the name, or a DAG that is not memory. What its DAG is (our reading): A DAG of subjects used to route a query among models.

## 6. Notes on the sources

1. **MutMem** is not one of the entries. The README cites it (question E); it is one of 5 papers not yet in the list, each with its sentence in section 4: MutMem, MemSentry, Stored Is Not Supported, Correct Is Not Governed, Bad Memory.
2. **G-Memory's benchmarks.** Its abstract names none ("Extensive experiments across five benchmarks, three LLM backbones, and three popular MAS frameworks"). The README attaches no benchmark name to it.
3. **hypotree and the air gap.** Its README says "it works on a plane and in an air-gapped network" of its dashboard, whose assets are vendored (section 4). The README's question B gives it as a statement about the dashboard.
4. **Links not shown in the tables:** xMemory's project page, which the arXiv record gives with a trailing ";" and which was not fetched; arXiv 2605.24775 in the links of The Epistemics of Agent Memory, which the paper's comment names as PRIMA, the system that ran and verified its experiments, and not the entry itself.
5. **Seen in the sources while checking, but not used in the README** (section 4): ContextWeaver's validation layer, which bears on how a graph's content is checked; Zaxy's history that "can be queried, replayed, and inspected", which bears on how a graph is read back; EvoWeave's "operation retrieval and bounded directed search". The maintainers may add them to the entries after reading the sources.
6. **LCM's date.** Its arXiv identifier is of 2026-05 (2605) while its v1 date is 2026-02-14, and the PDF at papers.voltropy.com prints "February 14, 2026" (section 4). When either first became public was not established.
7. **Dates of another kind.** For 13 entries with a paper and a code repository, the repository was created before the paper's v1 (each entry's "Code repository" line); one of the 13 is the survey of graph-based agent memory, whose repository is its open list, Awesome-GraphMemory. VimRAG's repository, created earlier, is not counted: it also holds the earlier VRAG paper's code. The tables date a paper by its v1, by the rule in the README.
8. **The maintainers' own entries** are described from their public READMEs and GitHub's API, as every other entry is; the organisation's listing, its npm records and the earlier npm name are in section 3, and the organisation's profile page is the only source for the maintainers' own use of the name.
