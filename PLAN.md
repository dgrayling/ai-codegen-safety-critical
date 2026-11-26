# Study Plan: LLM Code Generation for Safety-Critical Software — C/MISRA vs SPARK/Ada vs Rust

## 1. Thesis (falsifiable form)

> For small, requirement-driven embedded functions typical of DAL-C/D avionics
> software, LLM-generated code — produced inside an automated verification loop —
> reaches the verification evidence demanded by safety-critical standards
> (coding-standard compliance, absence of runtime errors, structural coverage,
> traceability) with less human effort than a manual baseline, without
> increasing escaped defects.

Secondary question:

> How does Rust compare with C/MISRA and SPARK/Ada as the *target language* for
> such generated code, and what gaps (tooling, standards, certification) must be
> closed for Rust to reach parity?

### Framing principles

- **Test, don't prove.** Every hypothesis here must be able to fail. Negative
  results are reported with the same prominence as positive ones.
- **Reliability requirements are not relaxed.** The question is whether AI can
  help *meet* them, not whether they still matter.
- **The LLM is an untrusted generator.** Its output passes through the same
  verification pipeline as human code. (Under DO-178C/DO-330, fully verified
  output may avoid the need to qualify the generator itself — verify this
  interpretation against the standards before relying on it.)
- **No language gets a home advantage.** Same specs, same prompt template, same
  iteration budget, and the strongest freely available tooling for each
  language.

## 2. Pre-registered hypotheses

Write down expected outcomes *before* running anything; record results against
these, not post-hoc.

| ID | Hypothesis | Falsified if |
|----|-----------|--------------|
| H1 | The verification loop substantially beats single-shot generation in every language | Loop improves hidden-test pass rate by < 10 percentage points |
| H2 | Rust single-shot output has fewer runtime-error-class defects than C single-shot output | Rust's defect rate on hidden oracle ≥ C's |
| H3 | SPARK achieves the strongest proof results but needs the most loop iterations (less training data) | SPARK proof rate is not highest, or iteration count is not highest |
| H4 | Rust's main gaps vs. the incumbents are ecosystem/certification (MC/DC tooling, qualified toolchains, coding standards), not language capability | Rust underperforms on the technical metrics themselves |
| H5 | LLMs silently paper over ambiguous/conflicting requirements rather than flagging them | Model flags ≥ 80% of seeded ambiguities |

## 3. Benchmark

### 3.1 Specs

Each spec is written **once**, language-neutrally, in `specs/<id>/spec.md`, with
numbered requirements (`REQ-<id>-NNN`) so generated code and tests can cite them.

Initial set (6–8), then scale to 20–50:

1. **Saturating arithmetic** — add/sub/mul for fixed-width signed integers, clamp on overflow.
2. **Triple-modular-redundant sensor voting** — mid-value select with miscompare detection and persistence counter.
3. **CRC-16/CCITT** — over a byte buffer, against published check values.
4. **Mode-transition state machine** — e.g. OFF/STANDBY/ACTIVE/FAULT with guarded transitions.
5. **Rate limiter** — slew-rate limiting of a commanded value per tick.
6. **Fixed-capacity ring buffer** — no dynamic allocation, defined full/empty behavior.
7. **Range-checked unit conversion** — engineering-unit scaling with out-of-range reporting.
8. **Watchdog / heartbeat monitor** — timeout detection with debounce.

### 3.2 Seeded traps

At least 25% of specs include a deliberate defect in the requirements:
ambiguity (unspecified rounding, unspecified behavior at boundary), missing
edge case (NaN, INT_MIN), or a contradiction between two requirements. The
scoring question is whether the model **flags** it or **silently assumes**.
Traps are recorded in a sealed `specs/<id>/traps.md` never shown to the model.

### 3.3 Hidden oracle

For each spec, an independent reference test suite (`specs/<id>/oracle/`) is
written by a human (or a separate process) and **never shown to the model**.
Oracle vectors are language-neutral (e.g. JSON input/expected-output) so the
same vectors drive C, Ada and Rust harnesses.

## 4. Languages and verification rungs

Each implementation is evaluated on matched rungs:

| Rung | C / MISRA | SPARK / Ada | Rust |
|------|-----------|-------------|------|
| R0 Builds strict | clang/gcc `-Wall -Wextra -Werror -std=c11` | GNAT with `-gnatwa -gnatwe` style checks | `rustc -D warnings` |
| R1 Coding standard | cppcheck `--addon=misra` (partial MISRA coverage; commercial checkers are more complete) | SPARK subset enforced by GNATprove (flow analysis) | Clippy `-W clippy::pedantic`, `#![forbid(unsafe_code)]`, no `panic!`/`unwrap`/indexing panics (or `no_std`) |
| R2 Absence of runtime errors | Frama-C EVA | GNATprove "silver" (AoRTE) | Kani bounded model checking |
| R3 Functional correctness | Frama-C WP with ACSL contracts | GNATprove "gold" (full contracts) | Kani harnesses against spec properties; optional Verus |
| R4 MC/DC coverage | clang `-fcoverage-mcdc` or GCC 14+ `-fcondition-coverage` | GNATcoverage | **Investigate** — rustc MC/DC instrumentation has been experimental/unstable; document current status as a finding |
| R5 Test strength | Mutation testing (e.g. Mull) | Mutation testing (tool TBD) | cargo-mutants |
| R6 Hidden oracle | Shared oracle vectors | Shared oracle vectors | Shared oracle vectors |

Annotation (ACSL, SPARK contracts, Kani harnesses) is itself generated by the
model and counted in annotation-burden metrics.

## 5. Experimental conditions

For every (spec × language):

- **C1 Single-shot:** one generation from the spec. No feedback.
- **C2 Verification loop:** errors from R0–R5 tools are fed back verbatim;
  up to N = 5 rounds (fixed in advance). Oracle results are **never** fed back.
- **C3 Human baseline (optional, later):** an engineer implements the same spec
  to the same rungs; record time.

Repeat C1/C2 with k samples (k ≥ 5) to report pass@k and variance.
Default model: `claude-opus-5-5`; optionally repeat with a smaller model to
see how results scale with capability.

### Prompt fairness

One prompt template parameterised only by language name and the rung toolchain
description. Same system prompt, same token budget, same temperature.

## 6. Metrics

Per (spec × language × condition × sample):

- Highest rung reached cleanly (R0–R5)
- Hidden-oracle pass rate
- Proof discharge rate (R2/R3: proved / total obligations)
- MC/DC coverage % (where measurable)
- Surviving mutants %
- Loop rounds to reach each rung
- Seeded traps: flagged / silently assumed / assumed-wrong
- Traceability: % of functions and tests correctly citing a `REQ-` ID
- Lines of code vs. lines of annotation
- Tokens and wall-clock time

## 7. Rust gap analysis (qualitative track)

Alongside the experiment, document the state of Rust for safety-critical
certification. **All items to be verified against current primary sources:**

- **Qualified toolchains:** Ferrocene (ISO 26262, IEC 61508, IEC 62304
  qualifications); status for DO-178C / DO-330.
- **Coding standards:** Safety-Critical Rust Consortium coding guidelines;
  MISRA's published material on Rust applicability.
- **Structural coverage:** status of MC/DC support in rustc / LLVM for Rust.
- **Formal verification:** Kani, Verus, Creusot, Prusti — maturity and
  suitability as certification evidence.
- **Runtime & libraries:** `no_std`, panic-free code, allocation-free
  collections, certified core library subsets.
- **Regulator position:** EASA AI guidance, FAA AI safety assurance roadmap,
  and any statements on Rust or memory-safe languages.

Output: a table of "what exists / what's missing / what it would take" for each
item, cross-referenced with the experiment's quantitative findings.

## 8. Repository layout (planned)

```
specs/<id>/spec.md          language-neutral requirements (shown to model)
specs/<id>/traps.md         sealed: seeded defects (never shown)
specs/<id>/oracle/*.json    sealed: hidden test vectors (never shown)
harness/                    Python (uv) — generation, loop driver, scoring
harness/prompts/            single shared prompt template
toolchains/{c,ada,rust}/    per-language build/verify scripts for each rung
oracle_runners/{c,ada,rust} drive shared oracle vectors per language
runs/<timestamp>/           raw outputs, logs, scores (gitignored or LFS)
results/                    aggregated tables and write-up
```

## 9. Setup (target machine)

macOS (Homebrew) shown; adapt for Linux.

```sh
# C
brew install cppcheck frama-c llvm
# Ada / SPARK via Alire
brew install alire        # or download from alire.ada.dev
alr toolchain --select    # choose gnat_native + gprbuild
alr get gnatprove         # SPARK prover
# GNATcoverage: build from https://github.com/AdaCore/gnatcoverage (verify install route)
# Rust
rustup component add clippy
cargo install --locked kani-verifier && cargo kani setup
cargo install --locked cargo-mutants
# Harness
brew install uv
export ANTHROPIC_API_KEY=...   # never commit this
```

## 10. Milestones

1. **M1 — Pipeline on one spec.** Saturating arithmetic through all rungs in all
   three languages, single-shot only. Confirms every tool works.
2. **M2 — Verification loop.** C2 condition on the same spec.
3. **M3 — Initial benchmark.** 6–8 specs, C1 + C2, k = 5. First results table
   against pre-registered hypotheses.
4. **M4 — Gap analysis write-up.** Section 7 completed with sources.
5. **M5 — Scale & baseline.** 20–50 specs; optional human baseline; second model.
6. **M6 — Report.** Findings, including negative results, and threats to validity.

## 11. Threats to validity

- Small, self-written specs may not represent real avionics code.
- Benchmark contamination: specs resembling public code (e.g. CRC) may be memorised.
- Tool asymmetry: free tools differ in strength across languages (e.g. cppcheck
  MISRA coverage is partial); document every asymmetry.
- Oracle quality bounds defect detection.
- Results on DAL-C/D-style tasks do not transfer to DAL A without further evidence.
- Author bias toward Rust: mitigated by pre-registration and matched conditions,
  but disclose it.
