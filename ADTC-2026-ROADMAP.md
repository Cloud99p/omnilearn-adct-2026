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

### Open decision points (need tag before heavy build)
- **Domain** (see below) — recommended: **healthcare / agriculture / coding assistant** with an African-context claim
- **Model size** target: aim 1.5B Q4_K_M (~1 GB) so eval stays far under 7 GB with headroom; fallback 0.5-0.8B if thermal is tight
- **African-language support**: choose a concrete set (e.g. Yoruba, Hausa, Igbo, Swahili) + a local data corpus

---

## Week of Work (Aug 16 → Aug 25)

### D1-2 (Aug 16-17) — Foundation
- [x] Fork omnilearn-agent → omnilearn-adct-2026 (done Aug 16)
- [x] Clone fork to workspace, confirm builds
- [ ] Pick domain + African-language scope (MUST decide today)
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

## Domain candidates (pick ONE)

| Domain | Fit w/ omnilearn brain | Real African need | Effort |
|--------|:---:|:---:|:---:|
| **Healthcare** | High (medical KB retrieval) | High (clinics w/o internet) | Med |
| **Agriculture** | High (crop/farm KB, local languages) | High (farmers offline) | Med |
| **Coding assistant** | Med (offline code KB) | Med | Low-Med |
| Creative writing | Med | Med | Low |
| Math/scientific | Low (needs strong base model) | Med | Med-High |
| Enterprise | Med | Med | Med |
| Autonomous agents | High (memory = our strength) | Med | High |

**Recommendation**: pick based on (a) having a good offline corpus we can bundle legitimately, (b) a model that handles the domain well at <2B params, (c) a strong African-context story. Healthcare + agriculture both excellent. Open to your call.

---

## External refs
- Rules/template: github.com/Africa-Deep-Tech-Foundation/adtc-2026-submission-template
- Profiler: pip install "git+https://github.com/Africa-Deep-Tech-Foundation/adtc-profiler.git"
- Register: https://adtc-2026.devpost.com
