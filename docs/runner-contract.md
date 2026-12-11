# The runner contract

What every runner of these vectors must do, so a vector means the same thing
to every engine. The only runner today is `engine-conformance` in
siros-wallet-core. The Go runner planned for go-wallet-backend
(`test/vectorrun`) was never written.

## Loading and validation

1. Locate the vectors: the `ENGINE_VECTORS_DIR` override first, then a
   sibling checkout of this repository, then the CI-pinned revision.
2. Validate every file against `vector-schema.json`. A schema violation
   fails the run; no vector runs unvalidated.
3. Reject a go-observed vector whose `review_by` has passed, unless it
   carries a `review_reason` — and fail the run entirely once the hard
   sunset date passes with go-observed vectors still gating.

## Capabilities

A vector may list in `requires` the capabilities a runner needs to run it.
The vocabulary is open, one `<namespace>:<name>` string per capability. The
names are those of the algorithm registry of the wmp core specification
(section 5.4a): every algorithm is data — named by an identifier, carried
with its key parameters — so a capability names an algorithm, a curve or a
key type, and never a byte size.

- `alg:<algorithm>`: the engine signs, verifies or negotiates this
  algorithm. The names are the identifiers of go-zk-circuits
  `pkg/sigalg/algorithms.json`: the fully-specified `id` (`ESP384`,
  RFC 9864) or its JOSE name (`ES384`, RFC 7518 section 3.4). Write the
  form the vector exercises: a JOSE scenario uses the JOSE name. For
  Ed448 that is the fully-specified `Ed448` of RFC 9864 section 2.2 (the
  polymorphic `EdDSA` is deprecated); for ML-DSA it is `ML-DSA-44`,
  `ML-DSA-65` or `ML-DSA-87` (RFC 9964 section 5).
- `crv:<curve>`: the engine generates or uses keys on this curve; the
  name is the JWK `crv` value (`P-256`, `P-384`, `Ed448`; RFC 8037
  section 2).
- `kty:<key type>`: the engine generates or uses keys of this JWK key
  type; the name is the JWK `kty` value. This is the key-form capability
  for the types whose parameters name no curve: AKP (RFC 9964 section 3)
  carries the REQUIRED `alg` and the public key in `pub`, so it has no
  `crv` to require. An ML-DSA vector requires `kty:AKP` beside the
  `alg:` of its parameter set — `alg:ML-DSA-65` with `kty:AKP` is the
  complete key form (the RFC 7638 thumbprint of an AKP key runs over
  `alg`, `kty`, `pub`, RFC 9964 section 6). The curve-named types (`EC`,
  `OKP`) are required by their `crv:` alone.

Each runner declares the capabilities it supports. It runs a vector only
when the declared set covers every entry of `requires`; otherwise it does
not run the vector and reports it as not run, naming the missing
capabilities. A vector without `requires` always runs. A runner must not
count a vector it did not run as passed, and must not declare a
capability before every vector requiring it passes.

## Execution

A vector is a script of steps, executed in order against one engine
instance built from `config`, with the world built from `setup` — unless it
is a JSON-RPC vector (the next section), which carries `input` and
`expected_error` instead of a `script`.

- **`wmp_in`** — deliver the message to the engine, exactly as the wallet
  host would. On the Rust engine this is `handle_request_sync` with the
  principal from `setup`; on the Go engine, the in-process bridge.
- **`http_out`** — the engine's next HTTP request must match `expect`:
  method, exact URL (with `*` wildcards, or a `re:` regular expression),
  the selected headers, form and JSON members, the **purpose**, and the size
  and redirect limits the engine declared. The world answers with `reply`.
  With `must_refuse: true`, the engine must make no further request at all.
  `json_absent` lists JSON Pointers (RFC 6901) that must resolve to nothing
  in the request's JSON body, opened under `jwe_key` when given: the members
  the request must leave out. A pointer that resolves fails the step, and so
  does a body that is no JSON. `json` alone cannot say this, because an
  object may carry more members than the expectation names.
  With `jwe_key`, the request body is a compact JWE the engine encrypted to
  the issuer's `credential_request_encryption` key (OpenID4VCI 1.0 §8.2).
  The runner opens it with `jwe_key`, the issuer's private JWK, and `json`
  matches the plaintext. A body that does not open fails the step.
  The reply's `body` has three forms: a string is raw bytes, a plain JSON
  value is its serialization, and `{"encrypt_to_offer": true, "plaintext": …}`
  builds a JWE at run time from the very `credential_response_encryption`
  JWK the engine's request offered, read from the opened plaintext under
  `jwe_key` (the declared alg and enc) — an encrypted
  answer cannot be pre-baked, and this form asserts the engine can decrypt
  what it asked for.
- **`host_ask`** — the engine's next sub-flow request must match `expect`:
  the kind and the selected inputs (the to-be-signed bytes, the claim paths,
  the transaction entries). Answer with `answer`. With `no_ask: true`, the
  engine must not ask.
- **`wmp_out`** — the engine's next message out: the method and the selected
  members, with `*` wildcards for engine-generated values. With
  `must_refuse: true`, the engine answers the `error_code` instead.

The step kinds interleave: an `http_out` or `host_ask` step may be satisfied
between two `wmp_in`/`wmp_out` steps, in arrival order. A step that expects
an event and does not see it before the next `wmp_in` fails the vector; a
step whose expectations are met is consumed and removed from the set the
next matching step may satisfy.

## The JSON-RPC vectors

A vector that carries `input` and `expected_error` instead of a `script` is
a JSON-RPC vector — the responder-level shape this bundle shares with the
`wmp` repository's `rpc` kind: one request in, one refusal out. The wallet
host is the initiator; the engine is the responder.

- `setup` builds the world the engine answers from: the session record —
  its negotiated capabilities, its participants, the principal it is bound
  to (WMP Core 8.7.1) —, the invitation store (a nonce and its state), and
  the flows the session already ran. A runner that cannot build a state a
  vector names does not run the vector and reports it as not run, naming
  what it lacks.
- `input` is delivered whole — the JSON-RPC envelope exactly as the wallet
  host sends it — the way a `wmp_in` step is delivered: on the Rust engine
  `handle_request_sync`, with the principal from `setup`.
- The engine answers `input` with the JSON-RPC error response
  `expected_error`: the same correlation `id` (the engine answers the very
  request), the same `code`, the `message` of the code, and the `data`
  members compared like every JSON member below — by presence and value,
  extra members allowed. The refusal is the whole of the asserted
  behaviour: the side effects a clause demands around it — a terminal
  `wmp.flow.error` notification, a report to the verifier — are named in the
  vector's `notes`, not asserted here.
- Every `code` an `expected_error` names is one of the codes of WMP Core
  Section 3.8: the WMP range -31000 to -31099 (base and `wmp` profile
  alike) or a JSON-RPC 2.0 code its table lists. -31021 is reserved —
  assigned to no meaning — and MUST NOT be expected.
- Structural checks are part of the run: `input` and `expected_error` are
  each a structurally valid WMP message (the envelope of Core 3.1, the
  error object of Core 3.8). An implementation MAY also run the vector
  against a peer — the same `input`, the same `expected_error`.

## Comparison

- JSON members compare by presence and value, not by order or by set
  equality: an object may carry more members than the expectation names,
  unless the expectation carries `"*"` in a member whose absence is then an
  error. A member value of the object `{"$jwe_header": {…}}` matches a
  JWE compact-serialization string by decoding its first part and matching
  the protected header — the only window into what an engine encrypted,
  since the ciphertext cannot be predicted and only the recipient can read
  the payload.
- A `*` wildcard matches any single value of the named type; `ses-*`
  matches any string with that prefix. A `re:` URL expectation is a
  regular expression over the whole URL.
- Numbers compare by value; `1` and `1.0` are equal.
- Engine-generated values a wildcard matched are **bound by name** for
  later steps: a later step's expectation may name the binding to assert
  the same value recurred (a session id, a nonce the engine must reuse).
  A binding's name is its JSON path within the expectation that captured
  it (`.state`, `.payload.code_verifier`), and a `wmp_in` step's params
  may substitute a binding by that reference — `"state": "$.payload.state"`
  delivers the very value the engine generated, so a two-call transcript
  (the authorization-code grant's redirect answer) checks the CSRF state
  without the vector predicting the seeded entropy.
- Secrets never appear in a vector in the clear; keys live in `setup` and
  answers assert decryptions, not ciphertext bytes.

## Reporting

A run reports, per vector: pass, fail (with the step that failed and the
difference), skipped (with the reason), or not run for missing
capabilities (with the capabilities missing, see Capabilities). The summary
counts each. A run reports counts by provenance, so a
suite that is drifting back toward go-observed scaffolding is visible in the
summary line. A failing vector is triaged, never retried into green.

## What a runner must not do

- **Must not** regenerate vectors, or write to this repository.
- **Must not** special-case an engine: a vector passes for one engine and
  fails for the other only through a `known_divergence`.
- **Must not** log tokens, nonce text, openings or credential data from a
  vector run; the vector's own `notes` are the only text carried forward.
