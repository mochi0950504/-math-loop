  # math-loop

  An autonomous mathematical research system that generates conjectures, attempts
  proofs in Lean 4, and drafts research papers — built as an independent research
  project exploring AI-assisted formal mathematics.

  ## What it does

  A closed-loop pipeline runs on a daily tick:

  1. **Candidate generation** — an agenda generator (arXiv / OEIS / Mathlib-gap
     sources) plus an evolutionary mutation loop (FunSearch / AlphaEvolve style)
     produces new mathematical conjectures, currently focused on number theory
     and combinatorics.
  2. **Formalization** — a Lean 4 prover portfolio (OMP-Codex + DeepSeek-Prover-V2)
     attempts to prove or refute each candidate, with subgoal decomposition and
     lemma proposal on failed attempts.
  3. **Boundary mining** — refuted conjectures are automatically classified into
     obstruction theorems, counterexample families, or classification tables,
     rather than being discarded.
  4. **Multi-axis review** — a 4-reviewer consensus (formal soundness / mathematical
     value / expository quality / adversarial critique) gates publication, with a
     contribution-delta hard-gate blocking low-value results.
  5. **Novelty oracle** — candidates are checked against Mathlib and the published
     literature before any paper is finalized, to filter out duplicates and
     corollaries of already-known results.
  6. **Self-improvement** — prompt and threshold parameters auto-tune from
     rejection patterns inside a sandboxed gate (with rollback on regression).

  ## Why Semantic Scholar API

  The system uses Semantic Scholar as the Novelty Oracle backbone: before any
  paper is finalized, we query Semantic Scholar to verify that the generated
  theorem is not already published, is not merely a corollary of a known result,
  and genuinely fills a gap in the literature. Planned endpoints: `paper/search`,
  `paper/{paper_id}`, and `paper/batch`. Expected volume is 50-200 requests per
  day, throttled at ≤1 req/sec, with local response caching to avoid re-querying.

  ## Stack

  - Lean 4 + Mathlib for machine-checked formal proofs
  - SQLite for state and audit trails (single-writer discipline)
  - Python orchestrator (master_loop) running on a daily cron tick
  - LLM portfolio for proof search (OMP/Codex baseline + DeepSeek-Prover-V2 fallback)

  ## Status

  Independent research project; **not commercial**. Generated papers are reviewed
  internally and inspected by a human author before any external submission.
  Current research directions include counterexample-boundary mining for
  gcd-of-consecutive-polynomial families and cross-domain synthesis between
  number theory and additive combinatorics.

  ## Related work

  - DeepSeek-Prover-V2 (arXiv:2504.21801)
  - AlphaProof / AlphaGeometry 2 (Google DeepMind, IMO 2024)
  - The AI Scientist (Sakana AI)
  - FunSearch / AlphaEvolve (Google DeepMind)

  ## License

  Code: MIT. Generated mathematical content: CC-BY 4.0 when externally published.

  ---

  Maintained by an independent researcher. Contact via GitHub issues on this repo.
