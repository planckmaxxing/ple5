# Introducing Physical-Engineering's Last Exam (PLE) with Google Cloud AI Research

- **Source:** https://www.mercor.com/blog/introducing-physical-engineering-s-last-exam-ple-with-google-cloud-ai-research/
- **Published:** November 3, 2026
- **Authors:** Michael Bennett, Ricardo Haegler Pilnik, and Vaibhav Mittal (Mercor)
- **Mercor Leaderboard:** https://www.mercor.com/apex/partner-benchmarks/ple-bench-leaderboard/

---

Humanity's Last Exam tested knowledge. Agents' Last Exam tested digital work. The next question is whether AI agents can do the work that builds the physical world.

That's why Mercor partnered with Google's AI & Infrastructure research team to release Physical-Engineering's Last Exam (PLE), a benchmark of 85 long-horizon tasks in mechanical, electrical, civil, and structural engineering. Licensed engineers from Mercor's network of experts wrote and validated each task end to end, and every task runs in an environment built on Archipelago, Mercor's open-source environment framework.

The best scoring agent configuration at launch, Claude Opus 5.5 in Claude Code, reaches 48.3% on the hidden test set, at an average of 27 million tokens and 63 minutes per task. *(Note: later leaderboard updates added Gemini 4 Neon, reaching 50.7% in native Antigravity and 52.5% in Hermes.)*

## Where Physical Engineering and AI meet

Most agentic benchmarks measure office work like building a financial model, reviewing a contract, drafting a deck, or working through an inbox. Mercor's APEX family of benchmarks, including APEX-Agents, APEX-Accounting, and APEX-SWE cover these kinds of professional tasks.

Physical engineering is harder to measure. Models that score well on knowledge-work evals don't necessarily know how to size a switchboard, check a roof deck against code, or lay out a campus. Academic benchmarks don't cover these kinds of engineering tasks well. Frontier models may score above 90% on benchmarks that test textbook questions or pose self-contained problems. However, real engineering jobs are more complex and require a different kind of benchmark.

## Engineering work has unique requirements

Engineers spend most of the day at a desk. They read PDFs, work in spreadsheets, answer email, and mark up drawings. On the surface it's the same office work that existing benchmarks like APEX-Agents already cover.

What's different is the output: a consultant's deck gets judged in a meeting whereas an engineer's design gets stamped, built, and carries load for decades. It has to obey physics and building codes, plus a licensed reviewer has to be willing to sign it. In software, a 90% solution can ship as a beta. In physical engineering, a 90% solution fails review, or worse.

PLE grades against this standard. An agent earns points for cost efficiency only after its design clears every hard safety and feasibility check. The top agent's designs met 91% of individual constraints on average, but only 41% cleared every hard check.

## Benchmarking across four disciplines

PLE covers four core engineering disciplines, so a model can't score well by being strong in just one specialty:

- **Mechanical (30 tasks):** design a cooling loop and a clash-free 3D equipment hall
- **Electrical (27 tasks):** size a switchboard and its cable schedule
- **Civil (18 tasks):** lay out a full campus, including grading and utilities
- **Structural (10 tasks):** design a roof deck

Each discipline has its own codes, conventions, and failure modes.

## Tasks written by real engineers

Licensed engineers from Mercor's expert network built tasks from their daily workflows:

- **44 expert-authored tasks:** Experts built everything themselves including the project folder, the prompt, and the grading rubric.
- **41 co-authored tasks:** Google built these with an adversarial loop (Creator agent drafts a task, Solver agent tries to break it, Creator hardens it in response), and Mercor engineers validated and intensified every task from both paths.

## Building worlds that look like a real project

When an engineer joins a project, nobody hands them a clean problem statement. They inherit a folder of earlier revisions, half-finished calculations, client emails with shifting requirements, and drawings that disagree with the spec.

Each PLE task runs in a containerized project folder with about 61 files, including PDFs, spreadsheets, emails, 2D CAD drawings, 3D BIM models, and outdated revisions planted as traps. The agent has no internet access and up to six hours to find the governing codes and physical limits, run the calculations, and deliver something a licensed reviewer would accept. Much of the difficulty is in figuring out what the actual problem is.

## What the results show (at Nov 3 launch)

Working with Google, 14 frontier models were run across seven agent harnesses. At launch, Claude Opus 5.5 led at 48.3%, followed by GPT 6 Astra at 45.8% and Gemini 4 Argon at 40.6% on the hidden test set. Choice of model matters far more than choice of harness across the full suite (up to 50 points across models vs. median ~3 points across harnesses for the same model).
