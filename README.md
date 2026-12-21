# App Provenance

**Status:** draft 0.1, 21 December 2026.

A small, open way for the host of a web app or API to say, in a form anyone can check: **this exact code is what runs at this address, and this is where its source is.**

AI agents increasingly pick the tools they call. App Provenance gives them evidence instead of claims. It adds almost nothing new, because it builds on standards that already exist:

| Part | Built on |
|---|---|
| Finding the statement | the HTTP `Link` header ([RFC 8288](https://www.rfc-editor.org/rfc/rfc8288)) |
| The statement | an [in-toto Statement v1](https://github.com/in-toto/attestation/blob/main/spec/v1/statement.md) |
| The signature | a [DSSE](https://github.com/secure-systems-lab/dsse) envelope, Ed25519 |
| The host's keys | a JSON Web Key Set ([RFC 7517](https://www.rfc-editor.org/rfc/rfc7517)) |

The only new part is one in-toto predicate type: **deployment**.

## Who is who

- **App:** the code that answers at one or more addresses (hosts).
- **Operator:** the party that runs the app's code and serves it, such as a hosting platform. The operator signs the statements. The app's own code never sees the key.
- **Verifier:** anyone who checks, such as an agent, a comparison site or a person.

A statement is worth what the operator is worth: it says "we, the operator, serve exactly these files at these hosts". It is not hardware attestation.

## 1. Discovery

Every response of an app that opts in carries:

```http
Link: <https://operator.example/provenance/shop.example.com.json>; rel="provenance"
```

The target is the DSSE envelope (section 3) of the version that answered, served by the operator itself (its host is `predicate.operator`). Pointing at one version (for example `…/shop.example.com@v42.json`) is better than "whatever is live now", because caches can't then serve the previous one.

The operator owns this header: it removes any `Link` part with a provenance rel that the app sets itself. A response with more than one provenance link fails verification.

Optionally, the app host also answers `GET /.well-known/app-provenance` with a `302` to the same URL. That way a verifier can find the statement without making a normal request first. The operator owns that path too: with no statement it answers `404`, never the app.

`provenance` is not yet a registered link relation; registration with IANA is intended. Until then, verifiers also accept `rel="https://github.com/janwilmake/app-provenance#provenance"`.

## 2. The statement

An in-toto Statement v1 with predicate type `https://github.com/janwilmake/app-provenance/deployment/v1`:

```json
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [
    { "name": "index.js", "digest": { "sha256": "9f2c…" }, "annotations": { "inSource": true } },
    { "name": "_npm/hono@4.6.3.js", "digest": { "sha256": "41aa…" }, "annotations": { "inSource": false } }
  ],
  "predicateType": "https://github.com/janwilmake/app-provenance/deployment/v1",
  "predicate": {
    "operator": "firmkit.ai",
    "hosts": ["shop.example.com"],
    "app": "shop",
    "publisher": "acme",
    "version": "v_8f3a1c",
    "liveSince": "2026-12-21T14:03:11Z",
    "runtime": "cloudflare-workers",
    "source": {
      "repository": "https://firmkit.ai/repo/acme/shop",
      "commit": "3e1f0b7c…",
      "clone": "https://firmkit.ai/git/acme/shop.git"
    },
    "notCovered": ["secrets", "data", "outside services the app calls", "changes the operator makes while serving (for example canonical links)", "the operator's runtime around the code (named in runtime) and its own routes"]
  }
}
```

**`subject`:** every file the operator serves or runs for this version, with its sha256.
- Files built or fetched at deploy time and not in the repository (packages, compiled output) carry `"inSource": false`.

**`predicate` fields:**
- `operator` (required): the domain whose keys signed this.
- `hosts` (required): the addresses this version answers at.
- `version` (required): the operator's id for this deployment.
- `liveSince` (required): when the version went live (RFC 3339).
- `source` (optional): where to read the files.
  - `commit` must contain exactly the files in `subject` that have `inSource: true`.
- `publisher`, `app`, `runtime` (optional): names for people.
- `notCovered` (required): plain words on what the statement does not promise. The first four values above are the minimum, written exactly so. An operator whose own code runs around the app (a wrapper, limits, its own routes such as robots.txt) adds a line that says so, like the fifth.

## 3. The signature

A DSSE envelope:

```json
{
  "payloadType": "application/vnd.in-toto+json",
  "payload": "<base64 of the statement>",
  "signatures": [{ "keyid": "2026-12", "sig": "<base64 Ed25519 signature>" }]
}
```

- The signature covers DSSE's pre-authentication encoding:
  `"DSSEv1" SP len(payloadType) SP payloadType SP len(payload) SP payload`
  where `payload` is the raw statement bytes.
- `keyid` names a key in the operator's key set.

## 4. The operator's keys

A JWK Set at `https://<operator>/.well-known/provenance-keys.json`:

```json
{ "keys": [
  { "kty": "OKP", "crv": "Ed25519", "x": "11qYAYKxCrfVS_7TyWQHOg7hcvPapiMlrwIaaPcHURo", "kid": "2026-12", "use": "sig" },
  { "kty": "OKP", "crv": "Ed25519", "x": "…", "kid": "2026-06", "use": "sig", "exp": 1798761600 }
] }
```

- Retired keys stay listed. `exp` marks when a key stopped signing new statements; older statements stay checkable.
- These keys are separate from any other keys the operator has (OAuth, TLS).

## 5. Verifying

1. Fetch the `Link` target of a response from the host you care about. Refuse more than one provenance link, and a target that isn't on the operator's host.
2. Decode the statement. Check `predicateType`, and that the host is in `predicate.hosts`.
3. Decide whether you trust `predicate.operator`. Fetch its keys from `https://<operator>/.well-known/provenance-keys.json`.
   - Only from that address: never from a URL inside the envelope.
4. Find the key by `keyid` and verify the Ed25519 signature over the DSSE encoding. A key with `exp` only counts for statements whose `liveSince` is before it.
5. Optionally:
   - clone `source.repository` at `source.commit` and compare each `inSource` file's sha256;
   - fetch a served file and compare its hash.

[`verify.js`](verify.js) does steps 1–4 in about 60 lines, with no dependencies (Node 20+, Deno, browsers, Workers).

## What this is not

- **Not a promise about behaviour.** Code can still call outside services, use secrets and store data. `notCovered` says so.
- **Not hardware attestation.** You trust the operator.
- **Not a review or a score.** Comparison sites can build those on top of this.

## Next (drafts, not part of 0.1)

Same pattern, more `rel` values, all optional:

- `rel="usage"`: signed usage numbers per operation (calls, success rate, speed, which kinds of client), including MCP tools and A2A skills.
- `rel="revenue"`: a signed monthly revenue statement, taken from the operator's view of payments. It shows ranges when there are few customers.
- **Pricing:** `402 Payment Required` bodies compatible with [x402](https://www.x402.org) where the fields overlap.

## Implementations

- **[Firmkit](https://firmkit.ai)** (also [OpenPolsia](https://openpolsia.com)): an app opts in with `"source": "public"` in its `firmkit.json`. Rolling out from December 2026.

Pull requests and issues welcome. License: CC0 for the spec, MIT for `verify.js`.
