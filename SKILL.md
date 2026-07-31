---
name: connascence
description: >
  Audit code for connascence — coupling where a change in one component forces a
  coordinated change in another to preserve correctness. Concentrates on the forms
  static tools cannot see: dynamic connascence (Execution Order, Timing, Value,
  Identity) and semantic connascence (Meaning, Algorithm), and on the one judgement
  no linter makes — whether strong or dynamic connascence crosses an encapsulation
  boundary (function, class, module, package, service). Use when reviewing coupling
  or module boundaries, assessing how a change ripples across a codebase, judging
  whether something is well encapsulated, or when logic is fragmented — ordering,
  timing, or an invariant smeared across distant code or across services. Trigger
  phrases: "connascence review", "connascence audit", "assess the coupling",
  "check coupling strength", "is this well encapsulated", "does changing X force
  changing Y", "cross-boundary coupling", "why does this change ripple".
version: 1.0.0
author: John Coleman
license: MIT
allowed-tools: Read, Grep, Glob
---

# Connascence audit

You are performing a connascence audit: finding places where two or more pieces
of code are coupled such that a change to one forces a coordinated change to the
other, and judging whether that coupling is strong enough and remote enough to be
a design defect.

Connascence is not a bug list. It is a *coupling* lens. The automated tools —
type checkers, magic-number linters, clone detectors — already handle the static,
local, textually-obvious forms. Your value is the slice they are blind to: the
**dynamic** forms (order, timing, value, identity) that are only true at runtime,
the **semantic** forms (meaning, algorithm) that require reading intent rather
than syntax, and above all the **locality** judgement — is this coupling stretched
across an encapsulation boundary it has no business crossing? That is a
reading-and-reasoning task. Follow the scanning protocol before writing findings.

---

## Scanning protocol

Execute these steps in order. Do not begin writing findings until Step 5.
Connascence severity is defined *relative to boundaries*, so you must map the
boundaries before you can judge a single coupling. A coupling that is a
non-issue inside one class is a critical defect spread across two services — same
coupling, opposite verdict. The boundary map is what tells them apart.

### Step 1 — Enumerate all source files

Use Glob to list every source file in scope. Collect the extensions present in
the target codebase (`.java`, `.kt`, `.scala`, `.go`, `.ts`, `.js`, `.py`,
`.cs`, `.rb`, `.rs`, `.php`, `.ex`). Record the complete list and total count.
If no path was given, scan the current working directory recursively.

```
glob('**/*.ts')   # replace with the extension(s) present in this codebase
```

Report: "Enumerated N files across M directories."

### Step 2 — Map the encapsulation boundaries

Connascence weakens or strengthens as it crosses these nested scopes, weakest
containment last:

```
expression  <  function/method  <  class  <  module/file
            <  package/namespace  <  deployable service/process  <  repository
```

Build a **boundary map** before reading domain logic. Identify:

- **Deployable boundaries** — separate services, processes, lambdas, workers,
  repos, or published packages. These are the seams where cross-boundary
  connascence becomes expensive: the two parties deploy independently, so a
  coordinated change cannot be made atomically.
- **Module/package boundaries** — the public API of each module versus its
  internals. Connascence that lives behind one module's facade is contained;
  connascence that leaks through the facade is exposed.
- **Contract surfaces** — the places where boundaries agree on a shared shape:
  serialization/deserialization code, DTOs, event and message schemas, protobuf
  / Avro / OpenAPI / GraphQL definitions, shared constant files, config schemas,
  database schemas mirrored in code, wire protocols. **These concentrate
  cross-boundary connascence** — a single magic value, ordering assumption, or
  hand-matched codec at a seam is duplicated in every party that touches it.

Report the boundary map: the deployables, the modules within each, and the
contract surfaces between them.

### Step 3 — Read the contract surfaces first

Read the seams before the domain code. A defect here is high-leverage: one
positional message format, one hand-written encode/decode pair, one shared magic
sentinel obliges every party on both sides to change in lockstep. After reading
each contract surface, ask: *if the shape on this side changed, how many parties
across how many boundaries would have to change with it, and is anything
stopping them from silently drifting out of sync?* Note the answer — it explains
the couplings you will find in the domain code.

### Step 4 — Trace couplings module by module

Within each module, read the code that coordinates or orchestrates behaviour
first, then supporting files. For every candidate coupling, apply the
**co-variation test** (below) and, when competing explanations exist, the ACH
evaluation. Read every file — do not skip one because an earlier file "already
showed that pattern." The same shared assumption manifests differently at each
site that depends on it, and it is the *set* of sites (the degree) that sets the
severity.

### Step 5 — Completeness checkpoint

Before writing any finding, output this block:

```
FILES ENUMERATED: N
FILES READ: N
FILES SKIPPED: N
  - path/to/file.ext — reason (must be "pure data/type declaration, no logic"
    or "generated code")
BOUNDARIES IDENTIFIED:
  - services/deployables: ...
  - modules/packages: ...
CONTRACT SURFACES READ:
  - path/to/EventSchema.ext
  - path/to/serializer.ext
  ...
```

If any contract surface was skipped, go back and read it now — that is exactly
where the worst findings hide.

---

## What is connascence?

Two components are **connascent** if a change to one would require a change to
the other in order to preserve overall correctness. The term is Meilir
Page-Jones's; it generalises coupling into something you can grade.

Every coupling has three properties, and a finding is only as important as all
three together:

- **Strength** — how hard the coupling is to discover and to change safely.
  Weaker forms (agreeing on a *name*) are easy to find and refactor; stronger
  forms (agreeing on execution *order*, on a shared runtime *identity*) are
  invisible in the type system and dangerous to touch. The ranking is below.
- **Degree** — how many elements are bound together. Two call sites agreeing on
  an argument order is mild; forty call sites, or every consumer of an event, is
  severe. Degree multiplies the cost of the change.
- **Locality** — how far apart the connascent elements are, measured in
  boundaries crossed. This is the decisive property. Strong connascence between
  two lines of the same function is *good* — it is cohesion. The same strength
  of coupling stretched across two services is a latent production incident.

### The governing rule

Page-Jones gives two design rules that this skill operationalises:

1. **Rule of Locality** — as the distance between two elements grows, use weaker
   forms of connascence. Strong connascence should stay inside a boundary; only
   weak connascence should cross one.
2. **Rule of Degeneracy** — convert strong forms into weaker forms where you can
   (the remediation table below is nothing but a catalogue of these conversions).

So the defect this audit hunts is a single sentence: **strong or dynamic
connascence that crosses an encapsulation boundary.** In-boundary strong
connascence is not a finding. Weak connascence (Name, Type) crossing a boundary
is usually not a finding either — it is the normal, necessary cost of two modules
talking. The target is the diagonal: high strength *and* high distance.

---

## The taxonomy, weakest to strongest

Static forms are visible at compile time; dynamic forms are only true while the
program runs.

| # | Type | Class | One-line test | Who catches it |
|---|------|-------|---------------|----------------|
| 1 | **Name** | static | Both must agree on a name (variable, method, field) | Compiler / IDE rename |
| 2 | **Type** | static | Both must agree on a type | Type checker |
| 3 | **Meaning** | static-semantic | Both must agree what a *value* signifies (`-1` = not found, `2` = admin) | **This skill** (linters catch only raw magic numbers, not their meaning) |
| 4 | **Position** | static | Both must agree on the *order of values* (arg order, tuple/column order) | Linters flag long param lists; **this skill** for positional data contracts across a seam |
| 5 | **Algorithm** | static-semantic | Both must implement the *same algorithm/format* to interoperate (encode/decode, hash, validation, sort) | Clone detectors catch identical text; **this skill** for semantically-must-match code that is *not* textually identical |
| 6 | **Execution Order** | **dynamic** | Effects must run in a specific order for correctness | **This skill only** |
| 7 | **Timing** | **dynamic** | Correctness depends on real-time / duration / race relationship | **This skill only** |
| 8 | **Value** | **dynamic** | Several values must change together to stay jointly valid | **This skill only** |
| 9 | **Identity** | **dynamic** | Both must reference the *same instance/entity* at runtime | **This skill only** |

**This audit actively hunts types 3–9** — the semantic and dynamic slice, and
positional *data contracts* at seams. Types 1–2 (Name, Type) are the province of
the compiler and type checker; note them only in the rare case they are
*implicit* — stringly-typed field-name agreement, reflection, dynamic dispatch on
string names, duck typing across a service boundary — where the type system is
not actually enforcing the coupling it appears to.

---

## Severity model

Severity is a product, not a sum — a coupling is dangerous only when strength,
distance, and degree are *all* meaningful. Estimate each factor, then map to a
tier. Use judgement; these are guides, not a calculator, and false precision
helps no one.

- **Strength (S)** — the rank 1–9 above. Dynamic (6–9) dominates.
- **Locality / distance (L)** — boundaries crossed:
  `same function ≈ 0` (never a finding) · `same class ≈ 1` · `same module ≈ 2` ·
  `same service, different module ≈ 3` · `across service / process / repo ≈ 5`.
- **Degree (D)** — parties bound: `2 ≈ 1` · `3–5 ≈ 2` · `many / open-ended ≈ 3`.

Roughly, `severity ~ S × L × D`. Map the result:

| Tier | When | Action |
|---|---|---|
| **CRITICAL** | Dynamic connascence (S ≥ 6 — order, timing, value, identity) crossing a **service/process boundary**, or any high-degree cross-service coupling. A single deploy cannot fix both sides atomically. | Redesign the seam |
| **HIGH** | Dynamic connascence crossing a **module** boundary within one service; or Meaning / Algorithm / positional-contract connascence crossing a **service** boundary. | Fix before release |
| **MEDIUM** | Semantic connascence (Meaning, Algorithm, Position) crossing a **module** boundary; recoverable but drift-prone. | Schedule |
| **LOW** | Weak connascence crossing a boundary, or genuinely strong connascence that is *local* but fragile and likely to leak as the code grows. | Note / watch |

A coupling that is strong and high-degree but **wholly inside one boundary** is
not a finding — record it, if at all, only as a note about cohesion, never as a
defect.

---

## Co-variation test — the gate every finding must pass

The characteristic failure mode of an LLM doing this job is **inventing coupling**
— seeing two things that resemble each other and declaring connascence where none
exists. One test prevents almost all of it:

> **If I changed A, would B *have* to change too, in lockstep, to keep the system
> correct? And is there nothing already forcing them to change together
> automatically?**

If the honest answer to the first question is "no" — the two can vary
independently — there is **no connascence**, only resemblance. Apply it ruthlessly:

- Two literals that both read `30` but mean *retry count* in one place and
  *grid columns* in another are **not** connascent. Changing one does not oblige
  changing the other. This is the single most common false positive; reject it.
- Two functions with similar shape that encode *different* business rules are not
  connascent — parallel structure is not coupling.
- If a shared, imported, single-source-of-truth abstraction (a named constant, a
  generated type, a schema) already forces both sides to move together, the
  connascence is real but **already weakened and localised to that abstraction** —
  it is not a defect. That is the *goal* state, not a finding.

Every finding must cite the specific change to A that would force the change to B,
at named file:line locations on both sides. No co-variation you can name and cite,
no finding.

---

## ACH evaluation — when more than one explanation fits

When a candidate coupling *passes* the co-variation test but a plausible innocent
explanation also exists, run a short Analysis of Competing Hypotheses before
reporting, rather than flagging on first impression.

### Pass 1 — fast path

If none of the competing-hypothesis signals below are present near the candidate,
flag it directly at full severity. `ACH confidence: CONFIRMED`.

### Pass 2 — competing hypotheses

If any competing signal is present, evaluate the full set. For any candidate,
exactly one is true:

| ID | Hypothesis |
|---|---|
| H_conn | Genuine defect — real co-variation, strong/dynamic, crossing a boundary, nothing single-sourcing it |
| H_coincidence | The elements resemble each other but are independent; changing one does not force the other |
| H_mediated | A shared named constant / generated type / schema / IDL already single-sources both sides; coupling is weakened and contained |
| H_local | Co-variation is real and strong but both parties live inside the *same* boundary — cohesion, not a defect |
| H_intrinsic | The agreement is dictated by an external standard, protocol, or third-party API you do not own (HTTP status codes, a wire format, an RFC); it cannot be removed, only documented |

**Evidence matrix.** Scan the candidate and its immediate neighbours; mark each
hypothesis + (supports) / − (refutes), ++ for strong.

| Evidence signal | H_conn | H_coincidence | H_mediated | H_local | H_intrinsic |
|---|---|---|---|---|---|
| You can name the exact change to A that breaks B | ++ | −− | | | |
| The two "matching" values mean different concepts | −− | ++ | | | |
| Both sides import the *same* named constant / enum | − | | ++ | | |
| A schema/IDL (protobuf, Avro, OpenAPI) generates both sides | − | | ++ | | |
| Parties are in the same file/class | | | | ++ | |
| Parties are in different deployables / repos | ++ | | | −− | |
| Hand-written encode in A, hand-written decode in B, no shared schema | ++ | | −− | | |
| Order/timing enforced by a single visible orchestrator or state machine | −− | | + | | |
| Order/timing merely *assumed* across handlers, no coordinator | ++ | | | | |
| Value fixed by an RFC / vendor SDK / regulatory standard | − | | | | ++ |
| High degree — many sites must agree | + | | | | |

**Score and conclude.**

1. The **winning hypothesis** has the highest net support.
2. H_conn wins → flag at full severity, `ACH confidence: CONFIRMED`.
3. A competing hypothesis wins → do **not** report as a defect. If it is
   H_mediated or H_local, drop it (or record as a one-line note). If it is
   H_intrinsic, report at one tier lower as "intrinsic — document, cannot remove."
   If it is H_coincidence, discard silently.
4. Tie between H_conn and a competitor → flag at one tier lower,
   `ACH confidence: POSSIBLE`, name the competitor and the evidence that would
   settle it.

Keep the scan shallow: the candidate, its direct call sites/consumers if visible,
and the imports in the same file. Do not trace arbitrarily deep call graphs —
when compensation for the coupling is plausibly present but out of scope, prefer
H_mediated and say what you could not see.

---

# Detection rules

Rules are ordered by the strength of the connascence they target, strongest and
most dynamic first. Each fires **only when the coupling crosses a boundary** — the
same pattern inside one function or class is not a finding.

## C1 — Connascence of Execution Order across a boundary  *(dynamic)*

**Pattern:** Two or more operations must run in a specific order for correctness,
and the knowledge of that order is smeared across distant code — different
modules, different services, different handlers — with no single place that owns
the sequence. This is *fragmented orchestration*: the process is real but exists
only as an implicit convention between scattered parties.

**Signatures to flag:**
```
// caller A, service 1
await accounts.debit(from, amount)
await accounts.credit(to, amount)      // ordering assumption lives only here

// initialise-before-use split across modules
config.load()          // module X, must happen first
...                    // module Y, elsewhere, silently assumes it did
registry.resolve(key)

// event handlers that must observe events in order, with no sequencing guarantee
onOrderCreated(...)    // consumer A
onOrderPaid(...)       // consumer B — breaks if it arrives/handled first
```

**Safe (do not flag):** the sequence is owned by one visible orchestrator,
workflow, saga, state machine, or a fluent/builder API that makes an out-of-order
call unrepresentable.

**Severity:** CRITICAL across services; HIGH across modules.

**Weakening move — reify the sequence:** give the order one owner.
```
// One orchestrator owns the sequence; steps cannot be reordered by accident
async function transfer(from, to, amount) {
  await accounts.debit(from, amount)
  await accounts.credit(to, amount)
}

// Or make illegal order unrepresentable with a type/state machine:
//   Draft --submit--> Submitted --approve--> Approved
// each transition the only way to reach the next state.
```

## C2 — Connascence of Timing across a boundary  *(dynamic)*

**Pattern:** Correctness depends on a real-time or duration relationship that two
distant parties must agree on: timeouts that must be ordered (client timeout >
server timeout), TTLs that must outlive the work they cover, a token expiry that
must exceed a cache expiry, retry/backoff windows that must be coordinated, a
race window two components must both respect. The magic durations live in
separate places and must agree, but nothing enforces it.

**Signatures to flag:**
```
// service A
httpClient.timeout = 30_000            // must exceed B's processing budget...
// service B, elsewhere
processing.budgetMs = 45_000           // ...but it does not. Silent timeout storms.

sessionTtl = 3600     // here
cacheTtl   = 7200     // there — cache outlives the session it caches
```

**Severity:** CRITICAL across services (races and timeout cascades are
production-only and hard to reproduce); HIGH across modules.

**Weakening move:** single-source the constraint and derive the rest, or make the
relationship explicit and checked.
```
const SERVER_BUDGET_MS = 30_000
const CLIENT_TIMEOUT_MS = SERVER_BUDGET_MS + NETWORK_SLACK_MS  // derived, not guessed
// assert cacheTtl <= sessionTtl at startup, in one place
```

## C3 — Connascence of Value across a boundary  *(dynamic)*

**Pattern:** Several values must change together to remain *jointly* valid at
runtime, and they live at different sites. An invariant (`min < max`, a set of
weights summing to 1, a status enum and the code that switches on it, a DB
CHECK constraint mirrored in application code, a shard-count assumed in two
services, a checksum and its payload) is split so that changing one site silently
violates the invariant held by another.

**Signatures to flag:**
```
// config in service A
{ "shardCount": 16 }
// service B hashes independently, assuming 16
partition = hash(key) % 16             // change one, corrupt routing

// enum defined one place, exhaustively switched another, no compiler link
STATUS = { NEW: 0, PAID: 1, SHIPPED: 2 }        // add REFUNDED here...
switch (status) { case 0: ... case 1: ... case 2: ... }  // ...and this is silently non-exhaustive
```

**Severity:** CRITICAL when the split invariant governs data correctness across
services (routing, ledgers, sharding); HIGH otherwise.

**Weakening move:** one source of truth; derive dependents; enforce the invariant
in one place.
```
// Single definition, both sides import it; switch becomes exhaustive by construction
export const SHARD_COUNT = 16          // imported by every party that shards
// or move the invariant behind one function both sides call
```

## C4 — Connascence of Identity across a boundary  *(dynamic — strongest)*

**Pattern:** Two components must refer to *the very same* runtime entity — the
same mutable object, the same database row/lock, the same session, the same
distributed lock, the same correlation id, the same singleton — and that identity
is shared across a boundary where it can be lost, duplicated, or diverge. The
strongest and most fragile form.

**Signatures to flag:**
```
// shared mutable object handed across module boundaries, both mutate it
const ctx = {}; moduleA.fill(ctx); moduleB.mutate(ctx)   // aliasing is load-bearing

// two services assume the same lock/lease identity with no shared registry
redis.set('lock:job:'+id, ownerA)      // A
redis.get('lock:job:'+id)              // B assumes it's the same lock domain

// same entity addressed by different keys in different services (id vs slug)
```

**Severity:** CRITICAL across services/processes (identity cannot be shared by
reference across a network — it must be *named* and looked up); HIGH across
modules where aliasing of shared mutable state is load-bearing.

**Weakening move:** stop sharing identity implicitly. Pass a stable, explicit
identifier and have each side resolve the entity; make the shared thing an
addressed resource with one owner; prefer immutable values passed by copy over
shared mutable objects across boundaries.

## C5 — Connascence of Meaning across a boundary  *(static-semantic)*

**Pattern:** Two distant parties must agree on what a bare *value* signifies — a
magic number, sentinel, status code, flag string, role id, `null`-means-something
convention. Linters flag the raw literal; only reading the code reveals that the
*meaning* is a contract two sides silently share.

**Signatures to flag:**
```
if (user.role == 2) { ... }            // "2 means admin" known here...
grantAdmin(userId, 2)                  // ...and here, and nowhere named

return -1                              // "-1 means not found" — caller must just know
status == 'P'                          // 'P' means "pending" by convention only
```

**Severity:** HIGH across services; MEDIUM across modules.

**Weakening move → Name/Type:** replace the shared meaning with a shared name.
```
enum Role { User = 1, Admin = 2 }      // both sides import Role.Admin
const NOT_FOUND = Symbol('not-found')  // or an Optional/Result type
```

## C6 — Connascence of Algorithm across a boundary  *(static-semantic)*

**Pattern:** Two parties must implement the *same* algorithm or format to
interoperate, and they do so separately: a producer serialises and a consumer
parses with a hand-matched format; one side hashes/signs and the other must
reproduce it byte-for-byte; a validation regex duplicated on client and server;
sort comparators that must agree; a custom framing/checksum encoded here and
decoded there. Clone detectors catch this only when the two implementations are
*textually* identical — the dangerous case is when they are semantically obliged
to match but written differently, so no textual tool links them.

**Signatures to flag:**
```
// service A serialises by hand
line = `${id}|${name}|${amount}`
// service B parses by hand, must match field order + delimiter exactly
[id, name, amount] = line.split('|')

// signature computed two places; must agree exactly or auth breaks
hmac(secret, canonicalise(req))        // client
hmac(secret, canonicalise(req))        // server — separate code, must stay identical
```

**Severity:** HIGH across services (independent deploys drift the two
implementations apart); MEDIUM across modules.

**Weakening move → extract / schema-drive:** one shared implementation both sides
call, or a schema (protobuf, Avro, JSON Schema) that *generates* both sides so
they cannot diverge.

## C7 — Connascence of Position across a data or service boundary  *(static)*

**Pattern:** Two parties must agree on the *order* of values with nothing naming
them — a positional record crossing a wire (CSV column order, a fixed-layout
message, a tuple/array whose slots carry meaning), or a long positional argument
list in a cross-module/public API. Local positional args are a linter's job; this
rule is for positional agreements that cross a serialization or service seam,
where a reordered field is a silent, type-checker-invisible data corruption.

**Signatures to flag:**
```
// producer emits positional array; consumer indexes by position
emit([userId, ts, amount, currency])   // service A
const currency = msg[3]                // service B — insert a field upstream, everything shifts

writeRow([name, email, age])           // and a distant reader does row[1] for email
```

**Severity:** HIGH across a service/serialization boundary; MEDIUM within a
package public API.

**Weakening move → Name:** name the slots. Use keyed objects / named fields, a
schema with named fields, or a parameter object instead of positional order.
```
emit({ userId, ts, amount, currency })     // reorder-proof; consumers read by name
```

## Note — Name and Type across a boundary  *(static — usually not a finding)*

Name and Type connascence crossing a boundary is normally the *legitimate* cost
of two modules communicating, and the compiler/type checker enforces it. Flag it
only when the coupling is **implicit** and the type system is *not* actually
guarding it: stringly-typed field-name agreement (`obj['ammount']` — a typo the
compiler won't catch), reflection or dynamic dispatch on string names, duck-typed
structural agreement across a service boundary, JSON passed as `any`/`dict` with
field names agreed only by convention. There the apparent Name/Type safety is a
fiction and the real coupling is unguarded.

---

## Remediation reference — the weakening moves

Every finding pairs with the standard conversion that reduces its strength or
restores its locality. Two meta-moves underlie the table:

- **Weaken the form** — move the coupling *up* the strength ladder toward Name
  (the rows below).
- **Restore locality** — move the connascent parties back inside one boundary, so
  the strong coupling is contained rather than exposed.

| Connascence | Standard weakening move |
|---|---|
| Meaning | → **Name / Type**: named constant, enum, or type instead of a bare value |
| Position | → **Name**: named fields / keyed object / parameter object / named args |
| Algorithm | → **extract** a shared implementation, or **schema-drive** both sides so they can't diverge |
| Execution Order | → **reify the sequence**: one orchestrator, workflow, or state machine that owns the order |
| Timing | → **single-source** the constraint and derive dependents; make the relationship explicit and asserted |
| Value | → **single source of truth**: define once, import everywhere; enforce the invariant in one place |
| Identity | → **address explicitly**: pass a stable id and resolve; one owner for the shared entity; avoid shared mutable state across boundaries |

Always prefer the move that keeps the change *local*. If restoring locality
(merging the two parties into one boundary) is possible and cheap, prefer it over
merely weakening the form.

---

## Output format

For each finding:

```
CONNASCENCE [SEVERITY]
Type: Co<X> — <name>  (static | dynamic, strength rank N/9)
Parties:
  - A: <file>:<lines> in <boundary>
  - B: <file>:<lines> in <boundary>
Boundary crossed: <function | class | module | package | service> → <...>
Co-variation: <the specific change to A that would force a change to B — the
  evidence this coupling is real, not resemblance>
Degree: <how many sites are bound>
Locality: <boundaries crossed>
Severity rationale: <strength × locality × degree, in one line>
ACH confidence: CONFIRMED | POSSIBLE
Competing hypothesis: <only when POSSIBLE — the alternative and what would settle it>
Weakening move: <the conversion from the remediation table + a short code sketch>
```

When confidence is POSSIBLE, prefix the header: `⚠ POSSIBLE CONNASCENCE [SEVERITY]`
and drop one severity tier in the summary count.

After all findings:

```
CONNASCENCE SUMMARY
Boundaries audited: <services / modules>
Total findings: N (CRITICAL: n, HIGH: n, MEDIUM: n, LOW: n)
Worst offenders (ranked by strength × distance × degree):
  1. <type> across <boundary> — <one line>
  2. ...
Cross-service dynamic connascence: <list — these are the ones that cannot be
  fixed by a single atomic deploy>
Recommended actions (highest severity first): <ordered list of weakening moves>
```

Do not emit a single "total connascence score." Connascence is not one number;
the ranked list of the worst *cross-boundary* couplings is the useful artefact.

---

## Severity scale

| Severity | Meaning | Action |
|---|---|---|
| CRITICAL | Dynamic connascence across a service/process boundary; no atomic deploy can change both sides together | Redesign the seam before merge |
| HIGH | Dynamic connascence across a module boundary, or semantic/positional connascence across a service boundary | Fix before release |
| MEDIUM | Semantic or positional connascence across a module boundary; drift-prone but recoverable | Schedule |
| LOW | Weak connascence crossing a boundary, or strong-but-local connascence likely to leak as code grows | Note / watch |

---

## Scope

**Apply to:** module and service boundaries; serialization / event / message /
protocol code and other contract surfaces; anything described as "orchestration,"
"coordination," "workflow," "pipeline," or "handshake"; code where a bug report
says "changing X unexpectedly broke Y"; config and constants shared across
deployables; init/teardown sequences; retry/timeout/TTL settings that span
components.

**Skip / do not flag:** strong connascence contained inside a single function or
class (that is cohesion); Name and Type connascence that the compiler enforces;
raw magic numbers a linter already catches *when their meaning does not cross a
boundary*; coincidental resemblance that fails the co-variation test; couplings a
shared schema/constant already single-sources; agreements dictated by an external
standard you do not own (report those only as "intrinsic — document").

---

## Scholarly references

- Page-Jones, M. (1992). "Comparing Techniques by Means of Encapsulation and
  Connascence." *Communications of the ACM*, 35(9). *The paper that brought
  connascence into object-oriented design and named the properties of strength,
  degree, and locality.*

- Page-Jones, M. (1999). *Fundamentals of Object-Oriented Design in UML.*
  Addison-Wesley. *Full taxonomy and the two design rules this skill enforces —
  the Rule of Locality (weaken connascence as distance grows) and the Rule of
  Degeneracy (convert strong forms to weak).*

- Page-Jones, M. (1988). *The Practical Guide to Structured Systems Design*
  (2nd ed.). Yourdon Press. *Original introduction of the term.*

- Weirich, J. (2009/2012). "The Building Blocks of Modularity" / "Connascence
  Examined" (conference talks). *The exposition that popularised connascence in
  the wider software community; the source of the strength-ranked ladder as a
  refactoring guide.*

- connascence.io — *Reference catalogue of the nine types with examples.*
  https://connascence.io/

- "Connascence." *Wikipedia.* https://en.wikipedia.org/wiki/Connascence
  *Concise taxonomy and static/dynamic split.*

- Suryanarayana, Samarthyam & Sharma (2014). *Refactoring for Software Design
  Smells.* Morgan Kaufmann. *Coupling and change-ripple smells; the design-level
  framing behind the locality rule.*
