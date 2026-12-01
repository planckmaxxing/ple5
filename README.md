# PLE5 — Physical-Engineering's Last Exam (PLE) Recon Repository

Reconnaissance repository for the **Google × Mercor × Kaggle Physical-Engineering's Last Exam (PLE)** benchmark and **\$400,000 Agent Harness Competition** (Nov 9, 2026 – Jan 5, 2027).

## Start Here

- **[`BRIEFING.md`](BRIEFING.md)** — Complete intelligence briefing: competition rules, \$400K prize & Pareto-frontier mechanics, 2-stage Kaggle evaluation rubric, 11 Google-sponsored models, full `arXiv:2610.30537v2` paper breakdown, live Dec 1, 2026 leaderboard analysis, 29 public dev tasks + baseline scores, WebSocket protocol architecture, Mercor/Archipelago context, open issues, and strategic takeaways.

## Repository Contents

| Path | Description |
|---|---|
| [`BRIEFING.md`](BRIEFING.md) | Master recon briefing and paper synthesis |
| [`resources/official-ple-kit/`](resources/official-ple-kit/) | Full mirror of [`google-research/ple`](https://github.com/google-research/ple) (competition kit, `eval/run.py`, `eval/dev_set.yaml`, docs, and 8 sample submissions) |
| [`resources/submission-template/`](resources/submission-template/) | Code mirror of [`physical-engineerings-last-exam/submission-template`](https://github.com/physical-engineerings-last-exam/submission-template) (Pi + Claude Opus 5.5 starter; large binary `artifacts/` omitted) |
| [`resources/data/leaderboard_live_test56_2026-12-01.json`](resources/data/leaderboard_live_test56_2026-12-01.json) | Extracted live `ple-bench.com/leaderboard` snapshot (22 models × 7 harnesses on 56 hidden test tasks, with Pareto flags) |
| [`resources/data/leaderboard_paper_85tasks.json`](resources/data/leaderboard_paper_85tasks.json) | Raw 85-task score/cost JSON from `arXiv:2610.30537v2` LaTeX source |
| [`resources/data/template_dev29_manifest.json`](resources/data/template_dev29_manifest.json) | Baseline Pi + Claude Opus 5.5 per-task rewards across all 29 public dev tasks |
| [`resources/docs/ple_bench_AGENTS.md`](resources/docs/ple_bench_AGENTS.md) | Official coding-agent guide from `https://ple-bench.com/agents.md` |
| [`resources/docs/archipelago_README.md`](resources/docs/archipelago_README.md) | Mercor Archipelago framework documentation (`Mercor-Intelligence/archipelago`) |
| [`resources/docs/google_cloud_blog_2026-11-03.md`](resources/docs/google_cloud_blog_2026-11-03.md) | Archived Google Cloud launch blog post (Nov 3, 2026) |
| [`resources/docs/mercor_blog_2026-11-03.md`](resources/docs/mercor_blog_2026-11-03.md) | Archived Mercor launch blog post (Nov 3, 2026) |

## Companion Google Drive Folder (`ple5/`)

Large binary files and papers are stored in the project's Google Drive folder (`ple5/`):
- `BRIEFING.md`
- `PLE_arXiv_2610.30537v2.pdf` (6.0 MB — official paper)
- `papers/PLE_arXiv_2610.30537v2_src.tar.gz` (5.5 MB — full LaTeX source, figures, and data)
- `papers/APEX_Agents_Mercor_arXiv_2601.14242.pdf` (1.6 MB — Mercor APEX-Agents / Archipelago paper)
- `official_docs_and_web/` — HTML snapshots of `ple-bench.com` (leaderboard, guide, rules, tasks), JSON datasets, `dev_set.yaml`, official docs, and blog archives.

## Gated Dataset Note

The 29 public dev task environments (956 MB) live in the gated Hugging Face dataset [`google/physical-engineerings-last-exam`](https://huggingface.co/datasets/google/physical-engineerings-last-exam) and require accepting the dataset terms and exporting `HF_TOKEN` before downloading.
