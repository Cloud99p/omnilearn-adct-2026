# ADTC 2026 — Laptop LLM Challenge Roadmap

**Repo**: Cloud99p/omnilearn-adct-2026 (fork of omnilearn-agent, isolated for hackathon — original untouched)
**Deadline**: Gate 1 — **August 25, 2026**
**Target laptop**: i5/Ryzen 5 · 8 GB RAM (≤7 GB usable) · iGPU · 256 GB SSD · Ubuntu 22.04 · NO external network during eval
**Runtime**: llama.cpp + GGUF only · judged on accuracy, speed, RAM efficiency, thermal

---

## Strategic Direction

The omnilearn brain (TF-IDF retrieval, knowledge graph, Hebbian learning, ontology, 7-tier mesh) is a **perfect offline-RAG / local-data foundation**. We keep that as the brain and swap the cloud LLM (FreeLLMAPI/Anthropic) for a **local GGUF model via llama.cpp**.

**One-liner**: *"OmniLearn Offline — an LLM assistant with a persistent evolving local knowledge base that runs 100% offline on an 8 GB laptop, with African-language support."*

- Cloud LLM → local GGUF (llama.cpp, e.g. Qwen2.5-1.5B / Phi-3.5-mini / Qwen-0.5B, quantized to fit RAM)
- Cloud DB (Supabase) → SQLite + local vector/TF-IDF index
- OAuth → local auth (none needed, single-user offline)
- Keep: TF-IDF retrieval, knowledge graph ingest, Hebbian-style memory weighting (lightweight), ontology

### Open decision points
- **Domain**: ✋ REVISED — do NOT lock to one domain. OmniLearn's architecture is UNIVERSAL by design (knowledge graph + RAG + Hebbian brain serve any domain). Submission will **demonstrate full multi-domain capability** (healthcare, agriculture, coding, education, creative, enterprise) to prove it's not limited.
  - The `metadata.json` `domain` enum still needs ONE value → pick the best single showcase (candidate: `autonomous_ai_agents` or the strongest demo domain) while REPORT.md + demo frame universality across all domains as the core thesis.
- **Model size** target: aim 1.5B Q4_K_M (~1 GB) so eval stays far under 7 GB with headroom; fallback 0.5-0.8B if thermal is tight
- **African-language support**: include a concrete multi-language set (e.g. Yoruba, Hausa, Igbo, Swahili) + a small local corpus → strong african_alpha_claim + language_scope breadth

---

## Week of Work (Aug 16 → Aug 25)

### D1-2 (Aug 16-17) — Foundation
- [x] Fork omnilearn-agent → omnilearn-adct-2026 (done Aug 16)
- [x] Clone fork to workspace, confirm builds
- [x] Decision: UNIVERSAL architecture — demo across all domains, not locked to one (Cloud call, Aug 16)
- [ ] Confirm open-language set + GGUF model candidates
- [ ] Choose candidate GGUF model(s); download weights; verify llama.cpp runs on this machine
- [ ] Establish RAM/thermal baseline with adtc-profiler (participant mode)

### D3-4 (Aug 18-19) — Offline Brain
- [ ] Strip cloud deps from fork (OAuth, Vercel/Railway/Supabase, FreeLLMAPI) → local-only
- [ ] SQLite + local TF-IDF/knowledge-graph persistence (reuse omnilearn brain logic)
- [ ] llama.cpp inference wrapper (node-llama-cpp or llama-cpp-python + FastAPI local server)
- [ ] Local RAG: ingest domain corpus → retrieve → augment prompt → 100% offline

### D5-6 (Aug 20-21) — Domain App + Accuracy
- [ ] Build the actual user-facing app for chosen domain (CLI, local web UI)
- [ ] African-language handling (tokenization, prompts, fallback)
- [ ] Tune quant level + context size + batch for speed/RAM/thermal tradeoff
- [ ] 2 test prompts + validate 2 hidden-prompt-style robustness

### D7-8 (Aug 22-23) — Submission Assembly
- [ ] metadata.json (team_id, domain, language_scope, test_prompts, model fields) — exactly 2 prompts
- [ ] download_model.sh (public weights, idempotent, no creds, downloads to model/*.gguf)
- [ ] REPORT.md (problem, design, constraints, benchmarks — factual 1-3 pages)
- [ ] .gitignore excludes *.gguf + model/
- [ ] adtc-profiler run passes → submission.json valid (measured_on: participant_laptop)

### D9 (Aug 24) — Buffer / Demo
- [ ] Re-run profiler after any changes; thermal check
- [ ] Demo recording (per Gate-1)
- [ ] Final review vs submission checklist; make repo public

### D10 (Aug 25) — Submit 🚀
- [ ] Push final, verify public, submit via devpost + ADTF portal

---

## Domain — UNIVERSAL (not locked)

OmniLearn is domain-agnostic by design: the same knowledge-graph + offline-RAG + Hebbian brain powers healthcare, agriculture, coding, education, creative, enterprise.

- **Submission framing**: prove universality — one brain, many domains. Show the SAME local model + knowledge base answering accurate, useful queries across categories (medical, farming, code, study help, creative, business).
- `metadata.json` `domain` enum gets ONE value (required by template) → pick the strongest standalone showcase (candidate `autonomous_ai_agents`, fallback the domain with best demo); REPORT + demo emphasize it applies to ALL domains.
- `african_alpha_claim: true` + broad `language_scope` (Yoruba, Hausa, Igbo, Swahili, ...) = bonus eligibility.

### Demo domains to cover (pick 3-5 for the demo video)
1. Healthcare (offline clinic QA, symptom triage, drug info)
2. Agriculture (crop/soil/pest guidance for farmers, local language)
3. Education (study help, explanation)
4. Coding assistant (offline code Q&A / generation)
5. Creative writing (stories, business copy)

### Effort note
Because the architecture is shared, adding a domain = adding a curated local corpus + test prompts. Cost per extra domain is low once the offline-RAG pipeline exists — this breadth is a differentiator, not busywork.

---

## External refs
- Rules/template: github.com/Africa-Deep-Tech-Foundation/adtc-2026-submission-template
- Profiler: pip install "git+https://github.com/Africa-Deep-Tech-Foundation/adtc-profiler.git"
- Register: https://adtc-2026.devpost.com
