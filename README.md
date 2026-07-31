# Connascence — a code-coupling audit skill

A skill for Claude Code / the Claude Agent SDK that audits a codebase for **connascence**: coupling where a change to one component forces a coordinated change to another to preserve correctness.

It deliberately covers the slice that static tools cannot reach — the **dynamic** forms (Execution Order, Timing, Value, Identity) that are only true at runtime, the **semantic** forms (Meaning, Algorithm) that need intent to be read rather than syntax matched, and the one judgement no linter makes: **is strong or dynamic connascence stretched across an encapsulation boundary it has no business crossing?**

---

## Why this exists

Connascence, as a vocabulary for grading coupling, comes from Meilir Page-Jones. It splits into **static** forms visible at compile time (Name, Type, Meaning, Position, Algorithm) and **dynamic** forms only true at runtime (Execution Order, Timing, Value, Identity), and it attaches three properties to every coupling — **strength**, **degree**, and **locality**.

The static, local, textually-obvious forms are already handled by tooling you have:

| Connascence | Existing tool |
|---|---|
| Name, Type | compiler, type checker, IDE rename |
| Position (long parameter lists) | most linters |
| Meaning (raw magic numbers) | SonarQube, PMD, ESLint, Pylint |
| Algorithm (identical duplicated code) | PMD-CPD, SonarQube, Simian |

What no off-the-shelf tool does well is judge the **dynamic** and **semantic** forms, or apply the framework's governing rule — *strong connascence should stay local; only weak connascence should cross a boundary.* That is a reading-and-reasoning task, which is where an LLM is strong and a linter is helpless. This skill packages that judgement into a repeatable audit with evidence requirements, so the model finds real coupling instead of inventing it.

---

## What it detects

The audit hunts the LLM-unique slice, strongest and most dynamic first. Every rule fires **only when the coupling crosses a boundary** — the same pattern inside one function or class is cohesion, not a defect.

| Rule | Connascence | Class | The smell |
|---|---|---|---|
| **C1** | Execution Order | dynamic | Operations that must run in a set order, with the order smeared across distant code and no single owner (*fragmented orchestration*) |
| **C2** | Timing | dynamic | Correctness depends on a real-time / duration relationship two distant parties must agree on (timeouts, TTLs, race windows) |
| **C3** | Value | dynamic | Several values must change together to stay jointly valid, split across sites (invariants, shard counts, mirrored constraints) |
| **C4** | Identity | dynamic | Two components must reference the *same* runtime entity (shared mutable object, same lock, same row) across a boundary |
| **C5** | Meaning | static-semantic | Distant parties must agree what a bare value signifies (magic status codes, sentinels, role ids) |
| **C6** | Algorithm | static-semantic | Two sides must implement the *same* algorithm/format to interoperate (hand-matched codecs, duplicated hashing/validation) |
| **C7** | Position | static | A positional data contract across a serialization or service seam (field order in a message, positional records) |

Name and Type connascence are deferred to your type checker; the skill notes them only when the coupling is **implicit** and the type system is not actually guarding it (stringly-typed field names, reflection, duck typing across a service boundary).

### The discipline: what it refuses to flag

Over-flagging is how a tool like this loses trust, so the skill is built to withhold as deliberately as it reports. Before any finding it applies a **co-variation test** — *if A changed, would B have to change in lockstep to stay correct?* — and, where an innocent explanation competes, a short **Analysis of Competing Hypotheses**. It will not flag:

- coincidental resemblance (two literals that both read `30` but mean different things);
- coupling a shared, imported constant or generated schema already single-sources;
- strong connascence that lives wholly inside one boundary (that is good cohesion);
- agreements dictated by an external standard you do not own (HTTP status codes, an RFC) — reported as *intrinsic*, not a defect.

---

## How it works

1. **Enumerate** every source file in scope.
2. **Map the encapsulation boundaries** — expression < function < class < module < package < deployable service < repo — and identify the *contract surfaces* (serialization, event/message schemas, shared constants) where cross-boundary connascence concentrates.
3. **Read the contract surfaces first** — a defect at a seam obliges every party on both sides to change together.
4. **Trace couplings module by module**, running each candidate through the co-variation test and ACH.
5. **Report** ranked findings. Severity ≈ **strength × locality × degree** — no bogus single "total connascence" number — each with file:line evidence on both sides and a **weakening move** (the standard conversion that reduces the coupling's strength or restores its locality).

See [`SKILL.md`](SKILL.md) for the full protocol, the detection rules, the severity model, and the remediation table.

---

## Installation

Skills live in `~/.claude/skills/<name>/`. Drop this one in:

```bash
git clone https://github.com/<your-username>/connascence-skill.git
mkdir -p ~/.claude/skills/connascence
cp connascence-skill/SKILL.md ~/.claude/skills/connascence/SKILL.md
```

It is read-only (`Read`, `Grep`, `Glob`) and has no runtime dependencies. Once installed, Claude will consult it automatically when a request matches its description, or you can ask for it by name.

---

## Usage

Point it at a diff, a module, a service, or a whole repo. It triggers on phrases like *"connascence review / audit"*, *"assess the coupling"*, *"is this well encapsulated"*, *"does changing X force changing Y"*, *"why does this change ripple"* — and, by design, on the symptom even when the caller does not know the term.

Example prompts:

- *"Do a connascence audit of the checkout services — which couplings are the dangerous ones, ranked?"*
- *"Why do I keep having to touch the payment service every time I change orders?"*
- *"If I add a field to this event, what breaks and why?"*

---

## Validation

**How it was evaluated.** A with-skill-versus-baseline harness: three prompts run over a fixture codebase that carried deliberately planted cross-boundary connascence alongside traps a disciplined audit must *not* flag (coincidental look-alikes, benign in-module coupling). Each prompt was run once with the skill and once without, and both were graded against the same fixed assertions.

**Results.**

| Metric | With skill | Baseline (no skill) |
|---|---|---|
| Pass rate | **100%** | 92% |
| Time | 490s | 388s |
| Tokens | 76.5k | 52.1k |

Both configurations score highly — a strong base model already handles prompts that *name* connascence — so the skill's edge is consistent taxonomic classification, structured evidence-backed output, and triggering when the caller only describes the symptom. It costs more time and tokens, and pays off most on large, noisy codebases and on smaller or faster models.

---

## Repository layout

```
connascence-skill/
├── SKILL.md      # the skill — the whole thing; this is what installs
├── README.md
└── LICENSE
```

---

## Design notes

The skill operationalises Page-Jones's two rules:

- **Rule of Locality** — as the distance between two elements grows, use weaker forms of connascence. Strong connascence should stay inside a boundary; only weak connascence should cross one.
- **Rule of Degeneracy** — convert strong forms into weaker forms where you can. The remediation table is a catalogue of exactly these conversions: Meaning → Name, Position → Name, Algorithm → shared/schema-driven, Execution Order → a reified sequence, and so on.

It is a deliberate sibling, in structure, of a companion saga-smell skill: a scanning protocol, a taxonomy, an anti-false-positive guardrail, numbered detection rules with signatures and corrections, and a fixed output format. Connascence is treated as a **review lens with ranked findings**, never as a single score — because a single "total connascence" number does not meaningfully exist.

---

## Credits & references

- Meilir Page-Jones — *Comparing Techniques by Means of Encapsulation and Connascence*, CACM 35(9), 1992; *Fundamentals of Object-Oriented Design in UML*, Addison-Wesley, 1999. The origin of the OO formulation, the taxonomy, and the two rules.
- Jim Weirich — *"The Building Blocks of Modularity" / "Connascence Examined"* talks, which popularised the strength-ranked ladder as a refactoring guide.
- [connascence.io](https://connascence.io/) — reference catalogue of the nine types.
- [Connascence — Wikipedia](https://en.wikipedia.org/wiki/Connascence).

Skill by John Coleman. Licensed under the [MIT License](LICENSE).
