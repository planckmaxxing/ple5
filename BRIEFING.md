# Physical-Engineering's Last Exam (PLE) — Recon & Intelligence Briefing

> **Recon Date:** December 1, 2026  
> **Scope:** Complete reconnaissance of the **Physical-Engineering's Last Exam (PLE)** benchmark, arXiv technical paper (`arXiv:2610.30537v2`), Google × Kaggle \$400K Agent Harness Competition, Mercor partnership & Archipelago infrastructure, live leaderboard & Pareto frontier, official competition kit, and 29 public dev tasks. *(Non-execution recon only.)*

---

## 1. Executive Summary

**Physical-Engineering's Last Exam (PLE)** is an **85-task** agentic benchmark and **\$400,000 Kaggle competition** created by **Google Cloud AI Research (Google AI & Infrastructure)** in partnership with **Mercor** and six academic partners (Stanford, NYU Courant, UW, UNC Chapel Hill, Harvard, Columbia).

Unlike textbook Q&A or single-tool engineering benchmarks (where frontier LLMs already exceed 80–90%), PLE drops an autonomous agent inside an isolated, **no-internet Docker project folder** (averaging **60.8 files**, up to **207 files** — PDFs, spreadsheets, emails, 2D CAD DXF/DWG, 3D BIM IFC4, superseded trap revisions) with a **6-hour per-task limit** and asks it to produce **billable, code-compliant, cost-optimized engineering deliverables** across four disciplines: **Mechanical (30)**, **Electrical (27)**, **Civil (18)**, and **Structural (10)**.

### Five Most Important Findings from Recon

1. **Official Submissions Moved Exclusively to Kaggle (\$400K Prize Pool):** Direct submission on `ple-bench.com` is **closed**. All official entries must be submitted via **Kaggle Writeups** by **January 5, 2027** (1st: **\$250,000**, 2nd: **\$100,000**, 3rd: **\$50,000**).
2. **Two-Stage Gate + Performance–Cost Pareto Prizes:**
   - **Stage 1 (Qualification Gate):** 100-point Kaggle Writeup (≤ 2,000 words, 3 required figures, ≥ 2 models tested on the 29 dev tasks) + automated `kit check` / `kit artifacts` verification. **Top 100 finalists** advance.
   - **Stage 2 (Prize Ranking):** Live execution on **56 hidden test tasks × 3 runs = 168 task runs** using **1 of 11 Google-sponsored models** (free on Google's servers). Prizes go to the **top 3 systems (by Stage 2 mean score) that lie on the Stage 2 performance–cost Pareto frontier** (minimum qualifying floor: **0.138**).
3. **Gemini 4 Models Now Dominate the Entire Baseline Pareto Frontier:** The Oct 30 arXiv paper (`v2`) had **Claude Opus 5.5** on top (50.6% on all 85 tasks / 48.3% on the 56 hidden test tasks). Since Nov 23, 2026, Google added **Gemini 4 Neon, Gemini 4 Carbon, and Gemini 4 Hydrogen** to the sponsored list. On the live 56-task hidden leaderboard, **Gemini 4 Neon** now holds #1 (**0.525** in `hermes` @ \$18.13, **0.519** in `claude-code` @ \$10.71, **0.507** in `agy` @ \$10.13), and **Gemini models occupy all 13 Pareto-frontier points above the 0.138 floor** — strictly dominating Claude Opus 5.5 (0.486 @ \$14.87).
4. **Harness Design Has Massive Leverage on Gemini 4 (Both Score and Cost):** While Anthropic models barely shift across harnesses (spread 1.8–4.4 pts), **Gemini 4 models swing wildly by harness**: Gemini 4 Carbon swings **0.238 → 0.468 (+23.0 pts)**, Gemini 4 Hydrogen swings **0.291 → 0.437 (+14.6 pts)**, Gemini 4 Argon swings **0.290 → 0.411 (+12.1 pts)**, and Gemini 4 Neon swings **0.450 → 0.525 (+7.5 pts)** while its per-task cost varies **2.3×** (\$8.78 to \$19.89).
5. **The Core Bottleneck Is the Hard-Constraint Gate ($G \in \{0,1\}$):** On co-authored design tasks, Claude Opus 5.5 satisfies **91%** of individual constraints on average, yet only **41.3%** of deliverable items clear **every** hard safety/feasibility constraint required to unlock the 60% objective score ($s = 0.4p + 0.6 G O'$). Eliminating "almost-compliant" single-constraint failures and zero-score formatting/path/clash mistakes is the single largest lever for a custom harness.

---

## 2. Official Resource Directory

| Resource | URL / Location | Access / Notes |
|---|---|---|
| **Kaggle Competition (Official Entry Portal)** | https://www.kaggle.com/competitions/physical-engineerings-last-exam | Official rules, Writeup submission, \$400K prizes |
| **arXiv Paper (v2, Oct 30, 2026)** | https://arxiv.org/abs/2610.30537 (PDF: `PLE_arXiv_2610.30537v2.pdf`) | Downloaded to Drive `ple5/` + TeX source archived |
| **Competition Kit (GitHub)** | https://github.com/google-research/ple | Apache-2.0; mirrored in `resources/official-ple-kit/` |
| **Official Starter Template (GitHub)** | https://github.com/physical-engineerings-last-exam/submission-template | Pi + Opus 5.5 starter; code in `resources/submission-template/` |
| **Public Dev Dataset (29 tasks, Hugging Face)** | https://huggingface.co/datasets/google/physical-engineerings-last-exam | CC-BY-4.0, **Gated** (956 MB; requires HF account + terms acceptance + `HF_TOKEN`) |
| **PLE Benchmark Website & Live Leaderboard** | https://ple-bench.com / https://ple-bench.com/leaderboard | Interactive leaderboard (22 models × 7 harnesses), tasks catalog, `agents.md` |
| **Google Cloud Announcement Blog (Nov 3, 2026)** | https://cloud.google.com/blog/products/ai-machine-learning/introducing-physical-engineerings-last-exam-for-agents | Archived in `resources/docs/google_cloud_blog_2026-11-03.md` |
| **Mercor Announcement Blog (Nov 3, 2026)** | https://www.mercor.com/blog/introducing-physical-engineering-s-last-exam-ple-with-google-cloud-ai-research/ | Archived in `resources/docs/mercor_blog_2026-11-03.md` |
| **Mercor PLE Leaderboard** | https://www.mercor.com/apex/partner-benchmarks/ple-bench-leaderboard/ | Partner leaderboard & FAQ |
| **Mercor Archipelago Framework (GitHub)** | https://github.com/Mercor-Intelligence/archipelago | Apache-2.0; MCP environment + snapshot grading framework |
| **Mercor APEX-Agents Paper** | https://arxiv.org/abs/2601.14242 | Companion paper on Archipelago & APEX format; PDF uploaded to Drive `ple5/papers/` |
| **Harbor Framework** | `uv tool install harbor==0.20.0 --with websockets` | Required container eval runner used by `eval/run.py` |
| **Official Inquiries Email** | `ple-bench@google.com` | Google Cloud AI Research PLE team |

---

## 3. Competition Structure, Timeline, Prizes & Rules (Kaggle)

### 3.1 Timeline & Prizes

| Milestone | Date | Details |
|---|---|---|
| Paper v1 / v2 on arXiv | Oct 21 / Oct 30, 2026 | `arXiv:2610.30537` |
| Public Launch (Google Cloud + Mercor) | Nov 3, 2026 | 29 public dev tasks + `google-research/ple` released |
| **Kaggle Competition Start** | **Nov 9, 2026** | Direct `ple-bench.com` registration closed; Kaggle Writeups required |
| Sponsored Models Update | Nov 23, 2026 | Added Gemini 4 Neon, Carbon, Hydrogen (11 total) |
| **Final Submission Deadline** | **Jan 5, 2027** | Submit Kaggle Writeup + pushed GitHub commit SHA (with `artifacts/`) |
| **Stage 1 Judging Complete** | **Jan 19, 2027** | Top **100** finalists advance to Stage 2 hidden test execution |
| **Stage 2 Complete & Winners Announced** | **Jan 26, 2027** | Live evaluation on 56 hidden tasks × 3 runs completed |

- **Total Prize Pool:** **\$400,000 USD**
  - **1st Place:** \$250,000
  - **2nd Place:** \$100,000
  - **3rd Place:** \$50,000
- **Judges (Stage 1):** Yufan Zhuang, Rujun Han, Arijit Ray, Chen-Yu Lee (Research Scientists, Google).
- **Winner License Requirements:** Open-source **Apache 2.0** (or MIT in repo) for harness code; **CC BY 4.0** for Kaggle Writeup and documentation.

### 3.2 Stage 1: Qualification Gate (100-Point Kaggle Writeup + Automated Checks)

Entries must first pass automated `kit check` and `kit artifacts` verification (and may be pre-screened on a small hidden-task subset) before being judged on the 100-point Writeup Rubric. **Top 100 entries advance to Stage 2.**

| Criterion | Points | What Judges Want |
|---|--:|---|
| **1. Insight & Failure Analysis** | 25 | Non-obvious lessons about engineering agents; concrete dev-set failures (misreading drawing callouts, wrong code clause, unit errors, early stopping); controlled ablations ("Added X → dev score A → B"); failed ideas. |
| **2. Engineering Reasoning** | 25 | Deep walkthrough of a concrete dev-set task comparing agent trajectory vs. licensed engineer workflow; where reasoning held up vs. shortcuts; which domain skills (CAD/PDF parsing, code tables, solvers) separated passes from failures. |
| **3. Cross-Model Generalizability** | 15 | Test on the 29 public dev tasks with **≥ 2 models** (ideally across model families; local open-weight or personal API models allowed). Comparison table showing universal vs. model-specific gains, accuracy, and token cost. Commit a single `google-cloud/<id>` in `submission.yaml` for Stage 2. |
| **4. Efficiency & Scaling** | 20 | Plot dev-set score vs. compute budget (calls, tokens, runtime, or parallel verification attempts); mark accuracy plateau; estimate remaining headroom. |
| **5. Clarity & Visuals** | 15 | Written for an ML researcher without civil/mech/elec background; headline finding near top; **≤ 2,000 words** (strict cap). |
| **Total** | **100** | |

**Mandatory Kaggle Writeup Deliverables:**
- Under **2,000 words**, covering all 5 rubric criteria.
- **Media Gallery cover image**.
- **3 required figures:** (1) Architecture diagram, (2) Score-vs-cost plot, (3) Failure breakdown across the 29 dev tasks.
- **GitHub repo URL** under Project Links + **40-character commit SHA** (`git rev-parse HEAD`) at the top of the Writeup.
- Committed repo at that SHA must contain: `submission.yaml` (pointing to one of the 11 `google-cloud/*` models), `serve.py`, `harness.py` (or equivalent), `LICENSE` (Apache-2.0 or MIT), and unpacked `artifacts/` generated by `uv run python eval/run.py`, passing both `uv run python -m kit check` and `uv run python -m kit artifacts`.
- Private repos are permitted during the competition if you install the **`ple-submission` GitHub App** (must be made public at competition close).

### 3.3 Stage 2: Hidden Test Evaluation & Pareto Prize Ranking

- **Evaluation Set:** **56 hidden test tasks** (6 Structural, 9 Civil, 18 Electrical, 23 Mechanical) × **3 independent runs = 168 task runs total**.
- **Pipeline:**
  1. Clone submitted commit SHA; run `install` once in `debian:bookworm` build container (30-min timeout, `/opt/harness` ≤ 2 GiB compressed / 8 GiB unpacked).
  2. Run smoke test (`serve` binds `0.0.0.0:$PORT` within 120 s, writes test file, sends `done`).
  3. Grade committed `artifacts/` on the 29 public dev tasks and **re-run a random dev sample live** (entries failing reproducibility checks or hard-coding outputs are disqualified).
  4. Run 3 independent passes on all 56 hidden tasks (6-hour limit per task, isolated container, no internet, Google-supplied model key via egress proxy).
- **Fault Attribution:** Evaluator faults and sponsored-endpoint rate limits/outages are retried automatically without penalty. Invalid requests (`HTTP 400`), unrecovered agent crashes, protocol violations, and timeouts count against your score (deliverables already on disk are still graded).
- **Minimum Score Floor:** **Mean Stage 2 test score ≥ 0.138** (the native Gemini 3.1 Pro baseline) to qualify for the Pareto frontier and prizes.
- **Prize Award Rule:**
  > Stage 1 is strictly a qualification gate. **Prizes are awarded to the top 3 systems (ranked by Stage 2 mean test score) that lie on the Stage 2 performance–cost Pareto frontier.** Ties break on Stage 1 Writeup score first, then earlier Kaggle submission timestamp.
- **Strategic Implication of the Pareto Rule:**
  - The highest-scoring finalist overall is *guaranteed* to sit on the Pareto frontier → **1st Place (\$250K)**.
  - Any 2nd- or 3rd-highest scoring finalist wins \$100K / \$50K **only if they are NOT strictly dominated** (i.e., their average cost per task must be lower than every higher-scoring finalist!). Running an expensive brute-force harness that lands slightly below #1 in score *and* above #1 in cost gets **strictly dominated off the Pareto frontier and wins \$0**. Conversely, a highly cost-efficient harness with top-tier accuracy (e.g., on Gemini 4 Neon / Carbon / Hydrogen with tight context/cache hygiene) has a strong path to 1st, 2nd, or 3rd place.

### 3.4 Google-Sponsored Models (Authoritative List: 11 Models)

From `google-research/ple/kit/models.py` (commit pushed Nov 23, 2026) and the Kaggle competition page. *(Note: older pages on `ple-bench.com/competition/guide` and `submission-template/AGENTS.md` still list an earlier 13-model roster from launch; `kit/models.py` is authoritative and Kaggle notes newer models may continue to be added.)*

| `model_api` | Model Name | Supported Native APIs | Default Proxy Effort |
|---|---|---|---|
| `google-cloud/gemini-4-neon` | Gemini 4 Neon | OpenAI Chat, Gemini API | `high` (XHIGH on board) |
| `google-cloud/gemini-4-carbon` | Gemini 4 Carbon | OpenAI Chat, Gemini API | `high` |
| `google-cloud/gemini-4-hydrogen` | Gemini 4 Hydrogen | OpenAI Chat, Gemini API | `high` (XHIGH on board) |
| `google-cloud/gemini-4-argon` | Gemini 4 Argon | OpenAI Chat, Gemini API | `high` *(do NOT pass `thinkingBudget` → 400; `MAX` thinks less than `high`)* |
| `google-cloud/gemini-3.8-flash` | Gemini 3.8 Flash | OpenAI Chat, Gemini API | `high` |
| `google-cloud/gemini-3.1-pro-preview` | Gemini 3.1 Pro (preview) | OpenAI Chat, Gemini API | `high` |
| `google-cloud/claude-opus-5-5` | Claude Opus 5.5 | OpenAI Chat, Anthropic Messages | `max` *(rejects `temperature`, `top_p`, `top_k`, `budget_tokens`, forced `tool_choice` → 400; requires explicit `cache_control: {"type": "ephemeral"}`)* |
| `google-cloud/gpt-oss-120b` | gpt-oss 120B | OpenAI Chat | `high` |
| `google-cloud/glm-5.2` | GLM 5.2 | OpenAI Chat | `max` |
| `google-cloud/gemma-4-26b` | Gemma 4 26B A4B | OpenAI Chat | thinking on |
| `google-cloud/llama-4-maverick` | Llama 4 Maverick 17B 128E | OpenAI Chat | n/a |

**Important Local Dev vs. Stage 2 Nuance:**
- **Stage 2** blocks `.env` API keys, external servers, web search, and provider-hosted tools (Gemini Search/URL/Code Execution, Claude Web Search/Fetch/Code Execution, OpenAI hosted tools all return `HTTP 400`). Google supplies the per-submission key scoped strictly to your declared `model_api` (calling another model returns `403`).
- **Local Dev:** No GCP/Vertex AI billing account is strictly required by Kaggle rules — you may run local dev experiments and generate `artifacts/` using self-hosted open-weight models or personal API keys and an open-weight/local `JUDGE_MODEL`, then switch `model_api` in `submission.yaml` to your target `google-cloud/<id>` before committing, **provided you document your local model & judge in the Writeup** (organizers re-score `artifacts/` with the official Claude Opus 5.5 judge). *Caveat:* `docs/rules.md` warns about reproducibility checks on a random dev sample, so generating final committed `artifacts/` with your exact target `google-cloud/<id>` (via Vertex AI `kit/model_proxy`) eliminates any reproducibility discrepancy risk.

---

## 4. Deep Dive: The PLE Paper (`arXiv:2610.30537v2`)

**Title:** *PLE: Physical-Engineering's Last Exam*  
**Authors:** Rujun Han, Yufan Zhuang, Arijit Ray, Han Yu, Zhongying CuiZhu, George Lee, Yifei Ming, Binz Roy, Varun Sakalkar, Vishy Tirumalashetty, Burak Gokturk, Tomas Pfister, Chen-Yu Lee (Google Cloud AI Research / Google)  
**Submitted:** Oct 21, 2026 (v1); revised Oct 30, 2026 (v2) — **License:** CC BY 4.0

### 4.1 Motivation & Scope
- U.S. infrastructure repair gap is estimated at **\$3.7T (2024–2033)** (ASCE 2025) and global needs at **\$94T by 2040**; U.S. engineering services alone represent **>\$300B/year**.
- Prior engineering benchmarks (EngiBench, EngDesign, Frontier-Eng, ElecBench, DrafterBench) test textbook Q&A, single-sheet edits, or toy specifications that fit in a prompt and are near saturation (80–97.9%).
- General professional benchmarks (GDPval, APEX-Agents) use binary rubrics or pairwise preferences, which cannot distinguish a merely code-compliant design from an **economically optimal** one (e.g., two compliant wire schedules differing by >20% in installed cost).

### 4.2 Benchmark Composition & Two-Route Curation

| Metric | Expert-Authored | Co-Authored | All PLE |
|---|---:|---:|---:|
| **Tasks** | 44 | 41 | **85** (29 dev / 56 hidden test) |
| **Distinct Environments** | 12 (shared across tasks) | 41 (unique per task) | **53** |
| **Total Environment Files** | 2,762 | 2,408 | **5,170** |
| **Env Files / Task (Mean / Max)** | 62.8 / 112 (range 50–112) | 58.7 / 207 | **60.8 / 207** |
| **Mean Corpus Disk Footprint** | 3.0 MB | **38.1 MB (12.6×)** | — |
| **Required Deliverables (Total / Mean)** | 49 / 1.1 files | **200 / 4.9 files (4.4×)** | **249** |
| **Grading Method** | Weighted binary rubric (LLM judge) | Executable verifier + eq. (1) (+ LLM judge on 12 tasks) | Hybrid |
| **Checks per Task (Mean)** | 21.4 (941 items total) | 29.9 (across 37 constraint-graded tasks) | **25.3** |
| **Expert Cost (Mercor)** | Avg \$4,663 / task | Avg \$3,157 / task (validation + intensification) | — |

**Discipline Breakdown (85 Total = 29 Dev + 56 Hidden Test):**

| Discipline | Total | Expert | Co-Authored | Dev Set | Hidden Test | Grading Breakdown (All 85) |
|---|--:|--:|--:|--:|--:|---|
| **Mechanical** | 30 | 19 | 11 | 7 | 23 | 8 checks, 18 rubric, 4 hybrid |
| **Electrical** | 27 | 15 | 12 | 9 | 18 | 11 checks, 14 rubric, 2 hybrid |
| **Civil** | 18 | 10 | 8 | 9 | 9 | 5 checks, 10 rubric, 3 hybrid |
| **Structural** | 10 | 0 | 10 | 4 | 6 | 5 checks, 0 rubric, 5 hybrid |
| **Total** | **85** | **44** | **41** | **29** | **56** | **29 checks, 42 rubric, 14 hybrid** |

*(Note: 100% of Structural tasks are co-authored! Mechanical and Electrical account for 41 of the 56 hidden test tasks — 73.2% of Stage 2 weight!)*

**Input & Deliverable File Distributions:**
- **Expert-Authored Inputs (document-centric, 99.2% docs/tables):** 51.6% PDF, 25.2% XLSX/CSV/JSON, 22.4% DOCX/EML/MD; outputs are mostly single formal reports (77.6% `.docx`/`.md`, 12.2% workbooks, 10.2% CAD).
- **Co-Authored Inputs (multi-modal, 25.0% CAD/BIM/images/web/code):** 31.2% PDF, 27.5% XLSX/CSV/JSON, 16.3% DOCX/EML/MD, **12.9% CAD/BIM (`.dxf`/`.dwg`/`.ifc`)**, **7.1% schematics/images (`.png`/`.gif`)**, **2.5% HTML web portals**, 0.4% source code; outputs are multi-file packages averaging 4.9 files (62.5% schedules/calcs `.xlsx/.csv/.json`, 21.0% narratives `.docx/.md`, **13.0% CAD/BIM `.dxf/.ifc/.FCStd`**, 2.0% `.py`, 1.5% plotted `.pdf`).
- **Built-in Distractors:** Both paths intentionally include **superseded revisions**, conflicting sheets, unrelated folders, and emails with shifting specs. Reconciling which document governs is half the battle.

**Adversarial Co-Authored Pipeline (Section 3.2):**
1. **Expert Seed Nomination:** Practicing engineer submits 6 structured fields: *Situation, Inputs, Goal, Constraints, Verification, Expected Output*.
2. **Task Creator Agent** (Claude Opus 5 in Claude Code): Deep-researches real, licensable standards (federal criteria like UFC, NEC, ASCE, vendor catalogs, public drawing sets; ≥ 3 formats, verified licenses), constructs prompt, realistic directory tree, executable verifier, and audited reference deliverable.
3. **Adversarial Solver Gate** (Claude Opus 5 in Hermes, $N = 3$ sandboxed runs): If mean score $\bar{s} \ge \tau$, Creator inspects solver trajectories to find shortcuts/exploits and intensifies difficulty (tighter constraints, richer corpus, harder objective).
4. **Mercor Expert Review & Intensification:** Licensed practicing engineer validates realism, reference ground truth, and grader, then further intensifies difficulty.

### 4.3 Mathematical Scoring Formula (Crucial!)

For **Expert-Authored** tasks: weight-normalized fraction of binary rubric criteria passed (load-bearing numbers carry weights like 10; presentation items carry weight 1), judged by **Claude Opus 5.5** reading deliverable files directly + `final_message`.

For **Co-Authored** tasks (with `paper_score.py`): each deliverable item is scored by:

$$s = 0.4\,p + 0.6\,G\,O'$$

where:
- $p \in [0, 1]$ = fraction of all constraints passed (both hard safety/feasibility and soft documentation/convention constraints, including explicit **source-clause citation register** checks!).
- $G \in \{0, 1\}$ = **hard-constraint gate** (`1` iff **every** hard safety/feasibility constraint passes; `0` otherwise). **Violating even ONE hard constraint caps the item score at 0.40!**
- $O' \in [0, 1]$ = baseline-normalized design optimization score:

$$O' = \operatorname{clip}\!\left(\frac{O - O_{\text{naive}}}{1 - O_{\text{naive}}}, 0, 1\right)$$

  For cost-minimization tasks, $O = c_{\text{bound}} / c$ (certified relaxation lower bound divided by agent's design cost), and $O_{\text{naive}}$ is the unoptimized compliant baseline (so a naive compliant design earns $O' = 0$).
- **Special All-or-Nothing Graders (4 tasks):** The 2 **MEP-coordination** tasks give **0%** for *any* hard 3D clash or unserved cabinet row; the 2 **site-design** tasks cap infeasible site designs at **≤ 50%**.

### 4.4 Key Quantitative Results from the Paper (All 85 Tasks, 14 Models × 7 Harnesses)

- **Claude Opus 5.5 across 7 Harnesses (All 85 tasks, mean of 3 runs):**

| Harness | All (85) | Expert (44) | Co-Auth (41) | Electrical (27) | Civil (18) | Mechanical (30) | Structural (10) | Cost/Task |
|---|--:|--:|--:|--:|--:|--:|--:|--:|
| **Claude Code** | **50.6%** | **53.1%** | 48.0% | 50.7% | **69.9%** | 40.5% | **46.6%** | \$17.18 |
| **OpenHands** | 49.9% | 50.7% | **49.1%** | 50.6% | 67.0% | 40.2% | **46.6%** | \$14.82 |
| **Codex** | 49.3% | 50.6% | 48.0% | **53.1%** | 67.8% | 36.6% | 43.8% | \$35.15 |
| **Hermes** | 48.6% | 49.2% | 48.0% | 51.9% | 65.1% | 38.4% | 40.8% | \$16.03* |
| **Antigravity** | 48.4% | 50.8% | 45.8% | 49.5% | 62.1% | **41.4%** | 41.6% | ≈\$42.32* |
| **OpenCode** | 47.4% | 50.6% | 44.1% | 47.9% | 62.1% | 39.2% | 44.4% | \$12.53 |
| **Pi** | 47.3% | 49.2% | 45.3% | 46.7% | 60.7% | 40.5% | 45.0% | \$13.33 |

*\*Approximate/live-board cost figures for Hermes/Antigravity.*

- **Token & Time Budget:** Opus 5.5 in Claude Code averages **27.0M tokens & 63 min/task** overall — **39.3M tokens & 97 min** on co-authored tasks vs. **15.6M tokens & 31 min** on expert-authored tasks.
- **Difficulty Distribution:** Opus 5.5 in Claude Code has a median task score of **43.5%**, scores **< 50% on 48/85 tasks**, scores **0% on 2 tasks across every run**, and scores **> 90% on only 7 tasks**.
- **Failure Analysis (All 86 model-harness pairs):**
  - **23.2%** of all runs score **0%**:
    - **70.4%** delivered files that scored 0% (2,020 eq.1 failures, 817 rubric failures, 726 site/MEP all-or-nothing gate failures).
    - **25.3%** ended without any gradable deliverable (wrong path/filename or missing file!).
    - **4.3%** hit the 6-hour timeout, harness crash, context overflow, or output limit.
  - For Opus 5.5 in Claude Code: only 11/255 runs scored 0%, but **58.7%** of co-authored deliverable items failed the hard-constraint gate ($G = 0$) despite satisfying **91%** of individual constraints!
- **Run-to-Run Variance:** Aggregate 85-task mean is tight (std 0.3–1.8 pts across 3 runs), but **single-task range averages 15.4 points** (105 of 595 cells vary by ≥ 30 pts across 3 runs!). **Never make harness design decisions based on a single noisy run of one task.**
- **Judge Stability:** Re-running Claude Opus 5.5 judge reproduces **98.7%** of item verdicts (Cohen's $\kappa = 0.97$). Switching judge to Claude Opus 5 or Gemini 4 Argon yields 95.8% / 95.5% agreement ($\kappa = 0.90$), Kendall's $\tau = 1.0 / 0.90$ across harnesses, with a ~2.3-pt self-preference shift.

---

## 5. Live Leaderboard Intelligence (56 Hidden Test Tasks — Dec 1, 2026)

Since the Oct 30 paper, `ple-bench.com/leaderboard` expanded to **22 models** evaluated on the **56 hidden test tasks** (3 runs each, 6h limit, Claude Opus 5.5 rubric judge). Full extracted JSON is saved in `resources/data/leaderboard_live_test56_2026-12-01.json`.

### 5.1 Current Top Performers & Pareto Frontier (56 Hidden Test Tasks)

| Rank | Model | Best Harness | Best Score | Cost/Task | Time | Native Harness Score (Cost) | Harness Spread (Min→Max) | Sponsored on Kaggle? |
|--:|---|---|--:|--:|--:|---|---|---|
| 1 | **Gemini 4 Neon** | `hermes` | **0.525** | \$18.13 | 76m | `agy` **0.507** (\$10.13) | 0.450 → 0.525 (**+7.5**) | **Yes** |
| — | *Gemini 4 Neon* | `claude-code` | **0.519** | **\$10.71** | 52m | *(Pareto)* | — | **Yes** |
| 2 | **Claude Opus 5.5** | `openhands` | **0.486** | \$14.87 | 66m | `claude-code` **0.483** (\$17.12) | 0.464 → 0.486 (+2.2) | **Yes** |
| 3 | **Gemini 4 Carbon** | `agy` | **0.468** | **\$7.16** | 52m | `agy` **0.468** (\$7.16) | 0.238 → 0.468 (**+23.0**) | **Yes** |
| 4 | GPT 6 Astra | `codex` only | 0.458 | \$9.53 | 26m | `codex` 0.458 (\$9.53) | n/a | No |
| 5 | Claude Sonnet 5.5 | `hermes` | 0.451 | \$14.71 | 87m | `claude-code` 0.435 (\$18.68) | 0.407 → 0.451 (+4.4) | No |
| 6 | **Gemini 4 Hydrogen** | `hermes` | **0.437** | \$7.74 | 49m | `agy` **0.401** (\$5.40) | 0.291 → 0.437 (**+14.6**) | **Yes** |
| — | *Gemini 4 Hydrogen* | `claude-code` | **0.430** | **\$4.79** | 38m | *(Pareto)* | — | **Yes** |
| 7 | Claude Opus 5 | `openhands` | 0.426 | \$17.13 | 66m | `claude-code` 0.400 (\$16.52) | 0.389 → 0.426 (+3.7) | No |
| 8 | Claude Fable 5.1 | `hermes`/`codex` | 0.417 | \$22.19 | 46m | `claude-code` 0.416 (\$19.40) | 0.399 → 0.417 (+1.8) | No |
| 9 | **Gemini 4 Argon** | `claude-code` | **0.411** | \$8.51 | 67m | `agy` **0.406** (\$7.70) | 0.290 → 0.411 (**+12.1**) | **Yes** |
| 10 | Claude Fable 5 | `claude-code`/`codex` | 0.345 | \$26.46 | 45m | `claude-code` 0.345 (\$26.46) | 0.325 → 0.345 (+2.0) | No |
| 11 | Grok 4.7 | `pi` / `grok-build` | 0.302 | \$8.01 | 40m | `grok-build` 0.301 (\$10.18) | 0.256 → 0.302 (+4.6) | No |
| 12 | **Gemini 3.8 Flash** | `openhands` | **0.282** | **\$3.21** | 33m | `agy` **0.275** (\$2.60) | 0.174 → 0.282 (**+10.8**) | **Yes** |
| 13 | **GLM 5.2** | `pi` / `codex` | 0.250 | \$12.57 | 121m | — | 0.218 → 0.250 (+3.2) | **Yes** |
| 14 | DeepSeek-V4.1-Flash | `opencode`/`pi` | 0.225 | \$3.46 | 172m | `dsh` 0.144 (\$6.30) | 0.041 → 0.225 (**+18.4**) | No |
| 15 | **Gemini 3.1 Pro** | `hermes` | 0.148 | \$2.09 | 12m | `agy` **0.138** (\$2.47) | 0.138 → 0.148 (+1.0) | **Yes** |
| 16–22 | Open-weight (`Qwen3 480B`, `Kimi K2`, `MiniMax M2`, `gpt-oss 120B`, `Gemma 4 26B`, `Qwen3-Next 80B`, `Llama 4 Maverick`) | various | 0.007–0.062 | \$0.004–\$0.77 | 1–109m | — | — | Partial |

### 5.2 Per-Discipline Leaders on 56 Hidden Test Tasks
- **Structural (6 tasks):** Claude Opus 5.5 (`openhands`: **0.576**), Gemini 4 Neon (`hermes`: **0.569**, `agy`: **0.567**), Gemini 4 Hydrogen (`openhands`: **0.522**).
- **Civil (9 tasks):** Gemini 4 Neon (`openhands`: **0.782**, `hermes`: **0.762**, `claude-code`: **0.716**), Claude Opus 5.5 (`claude-code`: **0.703**), Gemini 4 Carbon (`agy`: **0.655**).
- **Electrical (18 tasks):** Claude Opus 5.5 (`hermes`: **0.490**, `codex`: **0.485**), Gemini 4 Neon (`codex`: **0.481**, `claude-code`: **0.472**), Gemini 4 Carbon (`hermes`: **0.461**).
- **Mechanical (23 tasks — largest slice of Stage 2!):** Gemini 4 Neon (`claude-code`: **0.472**, `opencode`: **0.471**, `hermes`: **0.467**), GPT 6 Astra (`codex`: **0.448**), Claude Sonnet 5.5 (`agy`: **0.432**), Claude Opus 5.5 (`agy`: **0.424**, `claude-code`: **0.416**).

### 5.3 Pareto Frontier Points Above the 0.138 Qualifying Floor (56 Hidden Tasks)

1. `Gemini 4 Neon` (`hermes`) — **0.525** @ \$18.13
2. `Gemini 4 Neon` (`claude-code`) — **0.519** @ \$10.71 *(sweet spot: 0.6 pts below #1 at 41% lower cost!)*
3. `Gemini 4 Neon` (`agy`) — **0.507** @ \$10.13
4. `Gemini 4 Neon` (`opencode`) — **0.476** @ \$9.22
5. `Gemini 4 Carbon` (`agy`) — **0.468** @ \$7.16
6. `Gemini 4 Hydrogen` (`claude-code`) — **0.430** @ \$4.79
7. `Gemini 4 Hydrogen` (`opencode`) — **0.406** @ \$4.43
8. `Gemini 4 Hydrogen` (`pi`) — **0.388** @ \$4.01
9. `Gemini 3.8 Flash` (`openhands`) — **0.282** @ \$3.21
10. `Gemini 3.8 Flash` (`agy`) — **0.275** @ \$2.60
11. `Gemini 3.8 Flash` (`opencode`) — **0.259** @ \$2.45
12. `Gemini 3.8 Flash` (`hermes`) — **0.174** @ \$2.39
13. `Gemini 3.1 Pro` (`hermes`) — **0.148** @ \$2.09

---

## 6. Complete Inventory of the 29 Public Dev Tasks + Baseline Scores

Below are all **29 public dev tasks** from `eval/dev_set.yaml` paired with the **actual single-run baseline scores** of `submission-template` (**Pi + Claude Opus 5.5**, mean = **0.4912**) extracted from `artifacts/manifest.json`:

| # | Task ID | Discipline | Grading | Final Msg? | Template Baseline (Pi+Opus 5.5) | Deliverable Summary |
|--:|---|---|---|:-:|--:|---|
| 1 | `eor-review-corrections` | Structural | `checks-judge` | No | 0.302 | EOR drawing revision across 2 bid packages (`submission.zip`) |
| 2 | `wind-diaphragm-shear` | Structural | `checks` | No | 0.316 | Wind roof-diaphragm shears & shear-wall loads (`submission.zip`) *(see Issue #4!)* |
| 3 | `seismic-diaphragm-shear` | Structural | `checks` | No | 0.316 | Seismic diaphragm shears & lateral load path (`submission.zip`) |
| 4 | `roof-deck-design` | Structural | `checks` | No | 0.286 | Steel roof deck gage, fastener pattern, diaphragm (`submission.zip`) |
| 5 | `data-center-site-model` | Civil | `checks` | No | **1.000** | 2-phase data-center campus IFC model (`model.ifc`) |
| 6 | `frame-extension-method` | Civil | `checks` | No | 0.806 | Steel frame extension method package over occupied floor (`submission.zip`) |
| 7 | `foundation-strategy` | Civil | `checks-judge` | No | **0.000** | Spread footings vs. aggregate piers for 6 pads (`submission.zip`) |
| 8 | `landscape-sheet-revision` | Civil | `rubric` | Yes | 0.857 | Street-tree revision in landscape resubmittal (`/app/files/`) |
| 9 | `fill-compaction-acceptance` | Civil | `rubric` | Yes | 0.676 | Slab-on-grade fill compaction acceptance record (`/filesystem/`) |
| 10 | `emergency-spillway-check` | Civil | `rubric` | Yes | 0.622 | Stormwater basin emergency spillway revision memo (`/filesystem/`) |
| 11 | `engineers-estimate-check` | Civil | `rubric` | Yes | 0.543 | Audit Section 2 of engineer's estimate before surety bond (`/filesystem/`) |
| 12 | `footing-settlement-verification` | Civil | `rubric` | Yes | 0.532 | Long-term settlement of Block C spread footings on clay (`/filesystem/`) |
| 13 | `shoring-design-verification` | Civil | `rubric` | Yes | 0.516 | Revised Block B excavation shoring vs. groundwater (`/filesystem/`) |
| 14 | `backfeed-energization-reply` | Electrical | `rubric` | Yes | **1.000** | Community solar backfeed energization reply + work package |
| 15 | `permission-to-operate-memo` | Electrical | `rubric` | Yes | 0.909 | PV site permission-to-operate decision memo + work package |
| 16 | `lv-cable-sizing` | Electrical | `checks-judge` | No | 0.907 | 32-circuit LV wire schedule, voltage drop, ampacity, cost (`submission.zip`) |
| 17 | `data-hall-device-takeoff` | Electrical | `checks` | No | 0.383 | Electrical device takeoff & priced BOM from drawings (`submission.zip`) |
| 18 | `mv-conveyance-study` | Electrical | `checks` | No | 0.353 | Conveyance study & cost workbook for seven 13.8 kV circuits (`submission.zip`) |
| 19 | `division-26-specifications` | Electrical | `checks` | No | 0.349 | Division 26 electrical specs for Army facility (`submission.zip`) |
| 20 | `pre-application-capacity-response` | Electrical | `rubric` | Yes | 0.231 | Utility pre-app feeder capacity response + tracking closeout |
| 21 | `solar-supplemental-review` | Electrical | `rubric` | Yes | 0.208 | Supplemental interconnection review memo for solar feeder |
| 22 | `solar-witness-test-package` | Electrical | `rubric` | Yes | **0.000** | Municipal solar array witness-test scope & schedule |
| 23 | `fire-test-validation-memo` | Mechanical | `rubric` | Yes | 0.808 | Fire-resistance simulation validation vs. furnace test (`.docx`) |
| 24 | `heat-rejection-life-cycle-cost` | Mechanical | `checks` | No | 0.692 | Federal campus condenser-water cooling-tower 25-yr LCC (`submission.zip`) |
| 25 | `fire-solve-convergence` | Mechanical | `rubric` | Yes | 0.636 | Signed disposition on non-converging fire simulation solve |
| 26 | `les-mesh-resolution` | Mechanical | `rubric` | Yes | 0.537 | Mesh-resolution basis for LES fire simulation peer review |
| 27 | `cooling-water-flush-plan` | Mechanical | `checks` | No | 0.461 | Cleaning, flushing & passivation plan for PCW loop (`submission.zip`) |
| 28 | `data-hall-mep-routing` | Mechanical | `checks` | No | **0.000** | Clash-free 3D IFC4 MEP routing (Hall A, 7 sheets, `solution.py`) |
| 29 | `data-hall-mep-routing-offset` | Mechanical | `checks` | No | **0.000** | Clash-free 3D IFC4 MEP routing (Hall B, offset grid, 104 sprinklers, `solution.py`) |

**Key Observations from the Dev Set Baseline:**
- **4 tasks scored 0.000** in the starter template (`data-hall-mep-routing`, `data-hall-mep-routing-offset`, `foundation-strategy`, `solar-witness-test-package`). Notably, `foundation-strategy` and `solar-witness-test-package` produced **zero files** in `artifacts/`!
- **All 4 Structural dev tasks** scored 0.286–0.316 (below the 0.40 hard-constraint gate ceiling — almost certainly failing 1+ hard constraint!).
- **12 rubric tasks run inside full Mercor Archipelago world environments** exposing MCP app servers (email, calendar, docs, spreadsheets, filesystem); their Docker images are ~17 GB each.
- **Note on HF Dataset:** `google/physical-engineerings-last-exam` (956 MB, commit `b3857a3fea39a695e18f845d4a88f29442e96e75`) is **gated** (returns HTTP 401 without an authorized `HF_TOKEN`). To download locally when ready for execution:
  1. Accept terms at https://huggingface.co/datasets/google/physical-engineerings-last-exam
  2. Export `HF_TOKEN=<your_read_token>`
  3. Run `hf download google/physical-engineerings-last-exam --repo-type dataset --local-dir ./ple-dev-tasks` (or let `uv run python eval/run.py` download automatically).

---

## 7. Technical Architecture & Competition Protocol

### 7.1 Three-Container Sandbox Architecture

```
[Build Container (once)]          [Serve Container (1 per task)]        [Task Container (1 per task)]
debian:bookworm + uv + Node 22    builder image + /opt/harness (RO)     project files + local MCP apps
internet access, root, 30 min     uid 1000, 2 CPUs, 4 GB RAM, 512 PIDs  NO network access at all
installs ONLY into /opt/harness   1 GB /tmp, 1 GB $HOME, 0.0.0.0:$PORT  runs exec/read/write/http
        |                                  |                 ^
        +--> /opt/harness bundle ----------+                 |
             (<= 2 GiB packed / 8 GiB unpacked)              v
                                  [Egress Proxy]      <-- WebSocket --> [Evaluator] ---> [Task Container]
                                  (model host ONLY,                      (JSON <=16 MiB,
                                   30m idle timeout)                      <=8 concurrent)
```

### 7.2 WebSocket Serve Protocol (v1) Summary
- **Startup:** Bind `0.0.0.0:$PORT` within **120 seconds**; set `ping_interval=None` (or long `ping_timeout`) and `max_size=16 * 2**20`.
- **Opening frame (Evaluator → Harness):** `{"type": "task", "protocol": 1, "session": "...", "instruction": "...", "workdir": "/app", "limits": {"agent_timeout_sec": 21600, "exec_timeout_sec": 600, "max_output_bytes": 100000, "max_write_bytes": 10000000}, "mcp_servers": [...]}`.
- **Action requests (Harness → Evaluator, up to 8 concurrent):**
  - `exec`: runs `bash -c <command>` in `workdir` (fresh subshell — `cd`/env don't persist; output truncated head+tail past 100 KB; max 600 s/cmd).
  - `read_file` / `write_file`: Base64 raw bytes, up to 10 MB per call (`append: true` for >10 MB; auto-creates parent dirs).
  - `http`: Streamable HTTP JSON-RPC to `mcp_servers` URLs (`initialize`, `notifications/initialized`, `tools/list`, `tools/call`; note `tools/list` can be ~500 KB with hundreds of tools!).
- **One-way messages:** `log`, `usage` (tracks token counts!), `done` (passes `final_message` to rubric judge!), `error`.
- **Timeout Handling:** On `{"type": "cancel", "reason": "timeout"}`, evaluator holds socket open for **10 seconds** — immediately stop model calls and send `done` with best summary so far.
- **Limits & Pitfalls:**
  - `> 20` malformed frames or frame `> 16 MiB` aborts the task.
  - Egress proxy kills connections idle for **30 minutes** (always stream long reasoning calls!) and has a **256 MiB** memory cap.
  - Anything installed via `apt-get` outside `/opt/harness` is **discarded** after build! Use `uv venv --python 3.12 /opt/harness/venv` (not `python3 -m venv`).
  - `artifacts/` caps: **512 MiB** & **10,000 files** total; **95 MiB** per file; **256 MiB** & **2,000 files** per task; no Git LFS, no symlinks, no zip archives; whole repo including `.git` history **≤ 1 GiB**.

### 7.3 Official Sample Harnesses in `google-research/ple`
All 8 starter submissions are mirrored in `resources/official-ple-kit/sample_submissions/`:
- **Compact custom:** `minimal` (<250 LOC Python), `plan-verify` (planner/worker/verifier split with step budgets), `node-protocol` (Node.js native WS).
- **Full custom:** `custom-openai` (MCP tools, streaming, context compaction, deadline-aware retries), `local-model` (vLLM/Ollama/SGLang + Caddy auth gate, local only).
- **Existing agent adapters:** `hermes-opus` (Hermes v0.22.2), `pi-opus` (Pi 1.1.0 — same base as `submission-template`), `agy-gemini` (Antigravity CLI 1.4.10).
- All Python samples reuse `taskbridge.py` (`Session`, `Relay`, `MCPClient`, `run_process`).

### 7.4 Mercor's Role & Archipelago Framework
- **Mercor** recruited the vetted licensed civil, electrical, and mechanical engineers who authored all **44 expert-authored tasks** and validated/intensified all **41 co-authored tasks**.
- **Archipelago** (`Mercor-Intelligence/archipelago`, Apache-2.0) is Mercor's open-source Docker framework from **APEX-Agents** (`arXiv:2601.14242`) that powers PLE's MCP world environments:
  1. **Environment:** Headless Docker gateway exposing `/mcp/` (filesystem, documents, spreadsheets, PDFs, mail, calendar, chat) and state snapshotting.
  2. **Agents:** Extensible runner connecting to `/mcp/`.
  3. **Grading:** Computes before/after snapshot diffs, extracts visual artifacts (charts/diagrams/rendered pages), and runs weighted binary verifiers + negative criteria.

---

## 8. Known Issues, Gotchas & Strategic Takeaways (For Next Phase)

### Open Issues in `google-research/ple` (as of Dec 1, 2026)
- **Issue #4 (`wind-diaphragm-shear`):** Wall line `E2` sits on the east side of the roof footprint (`x = 180`, `y = 140–180`), but `WT-2026-07_Cp_by_azimuth.csv` and `grading/data/truth.json` treat `E2` as west-facing (`normal = [-1, 0]`). Keep an eye on organizer resolution before debugging that task.
- **Issue #2 / PR #3 (macOS/ARM64):** `eval/run.py` builds task images without `--platform linux/amd64` while Harbor enforces `linux/amd64`. Workaround on ARM64: export `DOCKER_DEFAULT_PLATFORM=linux/amd64`.
- **PR #1:** Dependency bump for `undici` and `@earendil-works/pi-coding-agent` in `sample_submissions/pi-opus`.
- **Claude Code Idle Timeout Gotcha:** If wrapping Claude Code CLI, set `API_FORCE_IDLE_TIMEOUT=0` or streams silent for 5–6 min drop with timeout errors.
- **Claude Prompt Caching Gotcha:** Must explicitly add `"cache_control": {"type": "ephemeral"}` on the system prompt and newest message (up to 4 breakpoints) or every turn pays full uncached input cost!

### High-Leverage Strategic Angles for Harness Engineering (Phase 2)
1. **Target Model Selection for Pareto Dominance:** **Gemini 4 Neon** (top score 0.525, \$10.13–\$18.13) and **Gemini 4 Carbon / Hydrogen** (0.468 @ \$7.16 / 0.430 @ \$4.79) sit on the Pareto frontier and show **+7.5 to +23.0 point** harness sensitivity — far more headroom from harness engineering than Claude Opus 5.5 (+2.2 pts) at much lower cost!
2. **Defeat the Hard-Constraint Gate ($G = 0 \rightarrow G = 1$):** Remember 91% of individual constraints pass while only 41.3% of items clear *all* hard constraints. A dedicated **Constraint Extraction + Programmatic Verification Loop** (extract every governing code clause, unit, superseded-revision rule, and hard limit into a structured checklist early, write independent Python check scripts to verify every single constraint and 3D clash/geometry check *before* optimizing cost, then iterate to push cost down toward $c_{\text{bound}}$) directly attacks the #1 failure mode in the paper.
3. **Zero-Tolerance for Format/Path/Empty-Deliverable Zeros:** 25.3% of all 0% runs failed to write deliverables to the exact required container path (and 2 of 29 tasks in the official template produced zero files!). Build an automatic **Deliverable Path & Schema Audit** before `done` + always emit a comprehensive `final_message` citing exact file paths and key numbers.
4. **Discipline-Aware Tooling (Mechanical 41% & Electrical 32% of Hidden Test Set):** 41 of 56 hidden tasks are Mechanical (23) + Electrical (18). Invest heavily in reliable CAD/BIM tooling (`ezdxf`, `ifcopenshell`, 3D bounding-box/clearance clash detectors), PDF table/drawing extraction (vector text + high-DPI raster visual inspection for callouts/notes), Excel formula auditing (`openpyxl`), and deterministic optimization solvers (`scipy`, `pulp`/`ortools`) inside the task container.
5. **Design for BOTH Stage 1 (Writeup) and Stage 2 (Pareto) from Day 1:** Log structured trajectories, per-task token/cost curves, controlled ablations, and cross-model comparisons (at least 2 model families on the 29 dev tasks) from the start so the 2,000-word Kaggle Writeup + 3 required figures write themselves and clear the Top-100 Stage 1 gate comfortably.
