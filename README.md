# engine-vectors

The SIROS wallet engine's test vectors: engine-level HTTP and host
transcripts, owned by neither engine, loaded by every runner.

This repository is language-neutral and engine-neutral. It holds the
`vector-schema.json` contract, the runner rules below, and one JSON file per
scenario. WMP wire vectors stay in the
[wmp](https://github.com/sirosfoundation/wmp) repository; what lives here is
one level up — the HTTP the engine sends, the world's answers, the sub-flows
it asks the wallet host for, and what must come of it — except the
responder-level refusals the engine itself must produce, which this bundle
carries as JSON-RPC vectors (below).

Runners live with their engines. The only one today is `engine-conformance`
in [siros-wallet-core](https://github.com/sirosfoundation/siros-wallet-core),
the vector runner of the Rust engine core. A Go runner (`test/vectorrun` in
go-wallet-backend) was planned but does not exist.

A vector that needs a capability not every engine has (an algorithm, a
curve) lists it in `requires`; a runner that lacks it reports the vector as
not run instead of failing it. See
[docs/runner-contract.md](docs/runner-contract.md).

## Loading

A runner loads a sibling checkout of this repository when it can, a
configured path when the environment says one
(`ENGINE_VECTORS_DIR`), and a pinned revision in CI otherwise. A runner must
validate every vector against `vector-schema.json` before running it and
refuse the file on schema violations — an unvalidated vector is a typo away
from testing nothing.

## The JSON-RPC vectors

The engine is not only an HTTP client and a sub-flow requester — it is also
a WMP responder for its host: the orchestrator that answers the flows the
host starts and the messages it routes. The refusals a responder must
produce are wired in the
[wmp](https://github.com/sirosfoundation/wmp) repository and tested there
harness-level; this bundle carries the engine-level counterparts as
JSON-RPC vectors: a vector with `input` (the JSON-RPC request, exactly as
the wallet host sends it) and `expected_error` (the refusal — the code, the
message and the selected `data` members) instead of a `script`. Every error
code is one of the codes of WMP Core Section 3.8, and every expected value
is copied faithfully from the `wmp` repository's own vectors at a pinned
revision recorded in [`vectors/PROVENANCE.txt`](vectors/PROVENANCE.txt) —
see [docs/runner-contract.md](docs/runner-contract.md) for how a runner
executes the kind.

## The provenance rules

Every vector carries a `provenance`, and the tag decides how much weight the
vector has:

- **spec** — required by a published specification clause, cited in
  `spec_refs`. Normative.
- **oidf** — confirmed by an OpenID Foundation conformance-suite run, with
  the suite version, plan and test recorded in `spec_refs`. Normative.
- **policy** — a SIROS decision recorded in a review or issue, cited in
  `spec_refs`. Normative until the decision is revisited.
- **go-observed** — the Go engine does it, and nothing independent says it is
  right. **A characterization, not a specification.**

The go-observed rules that keep a copied bug from becoming a requirement:

1. A go-observed vector never overrules a `spec`, `oidf` or `policy` vector.
   A disagreement between them is reviewed; the outcomes are fix the engine,
   fix Go and regenerate, or record a `known_divergence` with a link to the
   issue and the intended behaviour. It is never silently resolved by
   copying Go.
2. **No vector asserts a behaviour that is slated for change.** A known
   bug in either engine is recorded as the `known_divergence` on the vector
   that asserts the behaviour we *want* — the expected behaviour in a vector
   is always the intended one, never the incumbent's.
3. Every go-observed vector carries `review_by`, at most sixty days after
   generation. The runner **fails** once that date passes; extending it
   requires a written `review_reason` in the vector.
4. Hard sunset: when Phase B's first milestone is reached — the agreed OIDF
   plans green against the Rust core — no go-observed vector may remain as
   a gate. Each has been promoted (backed by spec, oidf or policy), replaced
   or deleted.
5. Most of the value is in what the engine must *refuse*. A refusal vector
   cites the clause or policy that demands the refusal; a refusal with no
   citation is flagged `go-observed` even when generated from a passing run.

## Determinism

Vectors assert **relations, not bytes**. A PKCE challenge is asserted to be
S256 of the verifier; a DPoP proof to verify under the presented key with the
right `htm`, `htu`, `ath` and nonce; a JWE to decrypt under the test key.
Values the engine generates are matched by pattern and bound by name for
later steps. Where a vector needs exact bytes — a signature input — the
vector supplies the key and records the to-be-signed input. Time and
randomness come from `setup` so a run is reproducible.

## The generator

Phase A vectors are generated by the test-only harness documented in
[docs/phase-a-generator-design.md](docs/phase-a-generator-design.md), at a
pinned go-wallet-backend commit recorded in each vector's `generator`.
Regeneration is a deliberate, reviewed act, never a side effect.

## The recorded decisions

Where a specification allowed the engines a choice, or where the two
engines disagree and the disagreement has been decided rather than
copied, the decision is recorded in
[docs/decisions.md](docs/decisions.md) and cited by its `d.*` identifier
in the testing vector's `spec_refs`. A decision is normative for both
engines; the Go engine's current behaviour where it differs is a
`known_divergence` on the vector, not a second valid answer.

## Licence

BSD-2-Clause, like the rest of the SIROS repositories.
