# Server verification for the iOS and watchOS apps

Status: draft for review. No application code changes in this change; this is design only.

## Summary

When someone sets up the iPhone app, they type or scan a server address and the app starts sending that server sign-in details, then recipes, lists and a session token. Today the only check is that `GET /api/auth/config` decodes as `AuthConfig`, which any server can fake with one line of JSON. Several other paths set the server without even that check.

This document recommends two layers, both checked before any credential or authenticated request is sent:

- **(a) A signed release manifest.** The server reports which release it claims to be, and the app compares that claim with a list of releases signed by the maintainer.
- **(b) A per-instance Ed25519 key with challenge-response.** The app pins the key on first use, so a server that is later swapped behind the same address is noticed.

All server-selection paths, including the watch, go through one verifier.

Neither layer proves which code a server is running. They do not make the operator of a genuine server trustworthy, and a phisher who runs an unmodified Impressipes build at a lookalike address passes layer (a) on first contact. So the app will not say that privacy is guaranteed. It will say which release the server claims to be, at which address, and that whoever runs that server can read the data.

## Problem and current behaviour

### What `Session.connect(to:)` does today

`ServerSetupView` passes either a scanned QR URL or `ServerCode.origin(typed:)` to `Session.connect(to:)`:

1. It builds a candidate client with `Self.makeAPI(server: url, box: tokenBox)`. This client shares the same `TokenBox` and `SessionMiddleware` as the real one.
2. It calls `GET <server>/api/auth/config` through the generated client (`getAuthConfig`).
3. If the request fails with a `URLError`, it reports the network error. If the response fails to decode as `AuthConfig`, it throws "That doesn't look like an Impressipes server".
4. Otherwise it calls `setServer(url)`. That writes the URL to `UserDefaults` key `server`, rebuilds `api`, and calls `shareWithWatch()`.

`AuthConfig` requires only `passkeys: boolean`. A server that answers `{"passkeys":false}` with `Content-Type: application/json` passes. So today's check catches a typo that lands on an unrelated site. It does nothing against a server that is trying to look like Impressipes.

### What is sent before any verdict

During onboarding, the request to `/api/auth/config` carries:

- The client's IP address and the TLS SNI and `Host` for the chosen address.
- `X-Impressipies-Client: ios`, added by `SessionMiddleware`.
- The default `User-Agent` from `URLSession`.
- The `impressipies_session` cookie, but only if `tokenBox.value` is non-nil.

On a fresh install the token is nil. Because the candidate client shares `tokenBox`, though, any future path that calls `connect(to:)` while signed in would send the current session token to the candidate server. The verifier must not reuse `SessionMiddleware`.

No recipe or list data is sent before sign-in. After `connect` succeeds, the sign-in screens send whatever the person types: email, password, invite token, name, colour, six-digit code, passkey assertion, or Apple identity token and nonce.

### Entry points that bypass `connect(to:)`

Each of these calls `setServer(_:)` directly or sets a server some other way. Each one must go through the verifier (see "Client check flow").

| Entry point | Where | What happens now | What is sent to the new server unverified |
| --- | --- | --- | --- |
| Invite link join | `JoinView.check()` in `SignInView.swift` (about line 205) | Takes scheme, host and port from the pasted link and calls `session.setServer(origin)`. Rewrites `localhost:4200` to `:8080`. Then calls `session.api.invite(token:)`. | The invite token. After that, `acceptInvite` sends name, colour, email and password. |
| Emailed sign-in link | `Session.open(_:)` with `AuthLink` | Accepts the link if `link.server == server` or `link.server == APIConfig.defaultServer`. If the server differs, it calls `setServer(link.server)` and then `api.verify(linkToken:)`. | The link token. If the phone is signed in to another server, `tokenBox` still holds that server's token, and `SessionMiddleware` attaches it as a cookie to the request to `impressipes.bancroft.io` (verify by reading the request in a test). |
| Settings QR switch | `SettingsView`, "Change server with QR code" | A confirmation dialog, then `session.signOut(); session.setServer(url)`. | Nothing credential-bearing, because sign-out runs first. The next step is the invite flow above. |
| Watch apply | `WatchSession.apply(server:token:)` via `PhoneLink.deliver` | Adopts any `WatchContext.server` string the phone sends, with no check. | The token the phone sent, on every watch API call. |
| Legacy default | `Session.init` | If `server` is nil but a token exists, it assumes `APIConfig.defaultServer` (`https://impressipes.bancroft.io`). | The token, on `restore()` → `api.me()`. |
| Debug launch arguments | `WatchSession.init`, `#if DEBUG` only | `-debugServer` / `-debugToken`. | Debug builds only. Out of scope. |

`Session.imageData(_:)` and `startEvents()` use `URLSession.shared` directly and add the cookie themselves. They only run after a server is chosen and a session exists, so they are covered as long as nothing reaches the signed-in state without a verdict.

### Related observations

These are outside the verifier, but the same threat model applies to them. They are listed again in "Security considerations and residual risks".

- **Passkey relay.** The app's associated domains are `webcredentials:impressipes.bancroft.io` only. A malicious server could return passkey options with `rpId: impressipes.bancroft.io`, using a challenge it obtained from the real server. iOS would then produce an assertion the attacker can replay there. The app should refuse passkey options whose `rpId` is not the connected server's host or a registrable parent of it (new).
- **Apple identity token replay.** The app signs in with its bundle ID as the audience, and every Impressipes server shares that bundle ID. An identity token and nonce handed to a malicious server could be replayed to the person's real server while the token is still valid (check Apple's documented lifetime). One fix is to bind the nonce to the server origin (new; needs a server change).

## Threat model

### Actors

- **Household member.** Uses the iPhone and watch apps. Not a security expert. Will tap "Proceed anyway" if the warning is in the way of dinner.
- **Server operator.** Whoever runs the Impressipes instance: often the same family, sometimes a relative.
- **Network attacker.** Controls DNS, Wi-Fi or a relay between the phone and the server.
- **Phisher.** Sends a QR code, invite link or email pointing at a server they control.
- **Maintainer.** Brian. Holds the release signing key.

### Assets

- Session token (`impressipies_session`), invite tokens, emailed link tokens and codes.
- Passwords, passkey assertions, Apple identity tokens.
- Recipes, photos, shopping lists, meal plans, member names and emails.
- The household's trust in the "verified" label itself.

### Scope

| Threat | In scope? | Which layer helps | Notes |
| --- | --- | --- | --- |
| Typo or wrong URL lands on an unrelated site | Yes | Endpoint presence, (a) | Today's check catches most of these. The new check catches more of them and names the result. A typo that lands on another genuine Impressipes server still passes (a), so the host display matters here too. |
| Lookalike or phished server running non-Impressipes software, or a modified build that does not implement the endpoint | Yes | (a), (b) | Lands in `unverified`. |
| Lookalike server running an unmodified Impressipes release | Partly | Origin display only | Passes (a) on first contact, because it is a genuine build run by a hostile operator. The defence is showing the host prominently and the person noticing it. Stated plainly in the copy guidance. |
| Server swapped or compromised behind the same URL later (new box, restored without its key, taken over) | Yes | (b) | Lands in `changed`. A takeover that keeps the database, and so the instance key, is not detected. |
| Relay or MITM at a different hostname forwarding to a genuine server | Yes | (b) origin binding | The genuine server signs its configured origin. A relay at another host fails origin binding and lands in `unverified`, where the person can still tap "Proceed anyway". |
| MITM at the same hostname (misissued certificate, compromised proxy) forwarding to the genuine server | No | TLS | The relay forwards the nonce and gets a valid signature. TLS is the defence; this design adds nothing here. |
| Old, withdrawn or vulnerable release | Yes | (a) | The manifest marks releases as withdrawn. The release is still only claimed, not proven. |
| Fork or main-branch build | Yes, as "not a known release" | (a) | Lands in `unrecognisedBuild`, with calm copy. |
| Malicious or curious operator of a genuine server | **No** | None | They can read Postgres and `/data/images` directly. No client-side check can change that. |
| Attacker who controls both a server and the release signing key | **No** | None | They can sign any manifest. Rotation limits the damage after the fact. |
| Compromised phone (jailbreak, malicious profile, debugger) | **No** | None | It can edit the pin store and the app binary. |
| User who builds a fork of the app with their own pinned keys | **No** | n/a | Supported, but their trust decisions are their own. |
| Proving which code runs (reproducible builds, remote attestation) | **No** | None | See "Options considered" (e). |

## What a fingerprint can and cannot prove

Any value a server reports about itself is a **claim**. A server that wants to look like release v0.2.0 can return the bytes a v0.2.0 server would return:

- **Static values.** A version string, commit hash, binary hash or "fingerprint" in a JSON body can be copied from a genuine server, or from the public repository, and served from anywhere. A checksum of a binary the server says it runs is just a string the server typed.
- **Replay.** A recorded response from a genuine server can be played back. A fresh client nonce, included in a signature, defeats plain replay: the recording carries the old nonce.
- **Relay.** A live attacker can forward the client's request, nonce included, to a genuine server and pass back its signed answer. The nonce does not help here. Binding the signature to the origin the genuine server believes it serves (its `APP_URL`) helps when the relay sits at a different hostname. It does not help when the attacker sits on the same hostname, or runs their own genuine server.

That gives a clear line between two statements:

- "This server **claims to be** release v0.2.0, a release the maintainer has published." Checkable with a signed manifest.
- "This server **is running** release v0.2.0." Not checkable by a phone. It would need hardware attestation, which self-hosters on ordinary VPSs do not have, plus reproducible builds so the measurement could be matched to source.

What a challenge-response with a per-instance key does prove is narrower, but real: **the party answering at this origin now holds the same private key as the party that answered before.** That is continuity, not honesty. It detects a swap. It says nothing about whether the first contact was the right server, or whether the code behind the key has changed.

Two consequences shape everything below:

1. An attacker who simply does not answer the new endpoint must never get a better outcome than one who answers it badly. Missing means `unverified`, or `changed` if the origin was pinned before.
2. The green state describes a claim and an address. It cannot describe a property of the operator.

## Options considered

| Option | What it proves | What it detects | Cost to a solo maintainer | Who it hurts | Verdict |
| --- | --- | --- | --- | --- | --- |
| (a) Signed release manifest, public key pinned in the app | That the claimed version and commit are ones the maintainer published, and whether they are withdrawn | Non-Impressipes servers, forks, dev builds, withdrawn releases | Medium: a signing key, a release step, a manifest file, an app-side verifier | Fork users and main-branch users, who see "not a known release" | **Adopt** |
| (b) Per-instance Ed25519 key, challenge-response, pin on first use | That the same key holder answers this origin as before, and that the genuine server believes it serves this origin | Later swaps, plain replay, relays at another hostname | Low to medium: one table, one endpoint, a Keychain pin | Operators who lose their database: their members see `changed` | **Adopt** |
| (c) TLS certificate or SPKI pinning per instance | That the TLS key is the same as before | Swaps, and some MITM | Low to build, high to support | Everyone behind Let's Encrypt, Coolify/Traefik or Cloudflare | Reject |
| (d) Bare self-reported hash at `/healthz` or similar | Nothing | Typos only | Very low | Everyone, through false assurance | Reject |
| (e) Remote attestation (TPM, AMD SEV-SNP, AWS Nitro) | Which code runs, if builds are reproducible | Modified builds | Very high | Self-hosters, who mostly cannot use it | Out of scope |
| (f) Do nothing to the check; fix the copy only | Nothing new | Nothing new | Very low | Nobody, but no swap detection | Do as well, not instead |

**(a) Signed release manifest.** The server reports `version`, `commit` and, if one exists, an image digest. The app checks that claim against a list of releases, each entry signed with a maintainer key whose public half is compiled into the app. This is cheap to verify, and it gives the person a meaningful name ("release v0.2.0"). It also lets the maintainer withdraw a release with a known vulnerability. It proves only that the claim matches a published release.

**(b) Per-instance key with pinning.** On first boot the server generates an Ed25519 key pair and keeps it in Postgres. For each verification the app sends a random nonce, and the server signs the nonce, the `Host` it received, its configured origin and its build claims. The app pins the public key per origin the first time the person accepts the server. A later mismatch becomes `changed`. This is the only option here that detects "same URL, different server". The usual false positive is an operator who rebuilds the database. The copy has to explain how to confirm and re-pin.

**(c) TLS pinning.** Let's Encrypt certificates are short-lived (currently 90 days, with shorter lifetimes announced; verify), and whether the leaf key changes on renewal depends on the ACME client (verify for Coolify's Traefik). Coolify's proxy and Cloudflare tunnels terminate TLS with keys the operator does not manage directly, and Cloudflare may rotate edge certificates whenever it likes (verify for the specific product). Pinning the leaf would produce regular false `changed` warnings. Pinning a CA protects almost nothing. Pinning on iOS also needs a custom `URLSessionDelegate` on every session the app uses, including `URLSession.shared` in `imageData` and `startEvents`. Option (b) gives the same "did it change?" signal at the application layer, without depending on the TLS stack.

**(d) Bare hash.** See the previous section. It would show a green state to anyone who copies one string. Rejected because it is worse than nothing: it creates false assurance.

**(e) Remote attestation.** This needs confidential-computing hardware or a cloud enclave, a measured boot chain, reproducible builds of the Go binary and the embedded SPA, and an attestation verifier in the app. Typical Coolify hosts (a VPS, a home server) do not offer it. Even where they do, the operator still controls the database at rest unless the whole system is redesigned. Out of scope for this project.

**(f) Copy only.** Correct wording is needed whichever option is chosen, so the "UX copy" and "Privacy-copy guidance" sections apply regardless. On its own it leaves swaps and lookalikes undetected.

## Recommendation

Adopt (a) and (b) together, checked by one verifier before any credential or authenticated request leaves the phone. Fix the copy at the same time.

### What each layer proves, and the label it earns

| Layer | Check | Proves | Does not prove | Label it contributes |
| --- | --- | --- | --- | --- |
| Endpoint and signature | `GET /api/instance` returns schema-valid JSON whose signature verifies under the included key, over this request's nonce and host | Something at this origin speaks the Impressipes instance protocol and holds a private key | That it is the right server, or which code it runs | Without this, `unverified` |
| Origin binding | The signed `appOrigin` (from `APP_URL`) or one of the signed `origins` equals the origin the app connected to | The key holder believes it serves this address | Anything about a same-host MITM, or a hostile genuine server | Without this, `unverified` |
| Release manifest (a) | `version` and `commit` match a non-withdrawn entry in a manifest signed by a pinned maintainer key | The server claims a published release | That it runs that release | "Verified Impressipes release vX" or `unrecognisedBuild` |
| Instance pin (b) | The key matches the pin for this origin, if a pin exists | Continuity with earlier contacts | That the first contact was right | `changed` on mismatch |

### The release-signing constraint in this repo

Self-hosters build the image in Coolify from a git checkout. There is no published image, and `.dockerignore` excludes `.git`, so the build has no git metadata unless something passes it in. Two consequences follow:

1. **The server cannot know its own commit unless it is told.** Version and commit have to come from the source tree and from build arguments. See "Endpoint spec".
2. **A signature over a commit cannot live inside that commit.** Adding the signature changes the commit. So the manifest that says "release v0.2.0 is commit `abc…`" is created after the tag, and lives outside the tagged tree.

The manifest is published in three places:

- **Release asset.** Each GitHub release gets two assets: `releases.json`, the full cumulative list of every release with its status, and `releases.json.sig`. Whenever the manifest changes, including a status change for an older release, the new files must also be uploaded to the release GitHub marks as latest, because the optional refresh fetches only `releases/latest/download/`.
- **Bundled in the app.** A copy of `releases.json` and `releases.json.sig` is committed to `apps/ios/Shared/Verification/` (new) on `main` after each release, so every app build made after that point carries it. Committing a manifest that names earlier commits is fine. It only cannot name its own commit.
- **Optional refresh.** The app may fetch the newest manifest from `https://github.com/brianbancroft/impressipes/releases/latest/download/releases.json` and `.sig`. GitHub redirects that path to its asset host; verify the exact behaviour. Redirects are acceptable here because the content is signature-checked. The refresh is **off by default**, for the reasons in "Security considerations and residual risks".

The app keeps whichever valid manifest has the highest `sequence`, and never goes back to a lower one.

### How the app classifies a server

| Server reports | App knows | Result |
| --- | --- | --- |
| Version and commit matching an entry with status `ok` | Bundled or refreshed manifest | `verified` |
| Version matching an `ok` entry, commit empty (no build argument passed) | Same | `verified`. Settings shows "commit not reported". The commit was never stronger than a claim. |
| Version and commit matching an entry with status `withdrawn` | Same | `unrecognisedBuild` (reason `withdrawn`) |
| A non-`-dev` version newer than the newest entry the app knows (`-dev` versions are always `notARelease`) | Same | `unrecognisedBuild` (reason `newerThanApp`): "This server is newer than this app knows about." |
| A `-dev` version, or a commit not in the manifest (main branch, fork) | Same | `unrecognisedBuild` (reason `notARelease`) |
| A release version with a different commit | Same | `unrecognisedBuild` (reason `commitMismatch`) |
| `ephemeral: true` (in-memory dev mode) | n/a | `unrecognisedBuild` (reason `devServer`). Never pinned. |

To keep main-branch builds from claiming a release version, the release process sets the version constant to `0.2.0` in the tagged commit, and the next commit on `main` sets it to `0.3.0-dev`.

An app built from the tagged commit itself does not yet carry that release's manifest entry. With refresh off, it will show its own release as `unrecognisedBuild` (`newerThanApp`). App Store builds should be cut from a commit after the manifest is committed. Self-builders should build from `main` after a release, or turn on refresh.

### Signature scheme

Use **Ed25519** for both the release manifest and instance keys.

- **Go.** The standard library's `crypto/ed25519` signs and verifies, so no new dependency is needed.
- **iOS and watchOS.** CryptoKit's `Curve25519.Signing.PublicKey(rawRepresentation:)` and `isValidSignature(_:for:)` are available far below this project's deployment targets (iOS 18, watchOS 11). CryptoKit's own signatures are randomised, but it verifies standard Ed25519 signatures. Add a test vector from Go to the iOS test target to confirm interoperability rather than assuming it.

For the release signature, produce a **plain detached Ed25519 signature over the exact bytes of `releases.json`**, using a small Go command `apps/api/cmd/releasesign` (new) that wraps `crypto/ed25519`. Reasons:

- **Not Sigstore/cosign.** Keyless cosign verification means checking a Fulcio certificate chain, OIDC identity claims and a Rekor inclusion proof. There is no Swift library in this repo for that, and writing one is out of proportion. Key-based cosign signatures default to ECDSA P-256 inside a cosign-specific envelope (verify current cosign key types and format). That is verifiable with CryptoKit, but it brings envelope handling for little gain over raw Ed25519.
- **Not minisign itself (yet).** minisign also uses Ed25519. Recent versions sign a BLAKE2b-512 prehash by default, CryptoKit has no BLAKE2b, and the file format adds a second "global" signature over a trusted comment. If Brian prefers a well-known tool (open question 1), the Swift verifier would need to handle minisign's legacy non-prehashed mode or include a BLAKE2b implementation. Verify the current minisign defaults before choosing it.

### Key custody and rotation

- **Two keys from the start.** `release-2025a` signs releases. `release-2025b` stays sealed offline. Both public keys are compiled into the app (`apps/ios/Shared/Verification/ReleaseKeys.swift`, new). The manifest names the key that signed it.
- **Custody.** The private keys stay off GitHub and out of CI. There is no release workflow today, and adding signing to CI would put the key where a compromised workflow can reach it. Brian signs locally: one key in his password manager, the second on separate offline media.
- **Routine rotation.** An app release adds a new "next" key and keeps the current one. The next manifest is signed by the former "next" key.
- **Compromise.** Sign a manifest with the sealed key, ship an app update that removes the compromised public key, and say so in the release notes. Until people update, an attacker holding the old key can sign manifests that older apps accept. The `sequence` rule only stops stale manifests, not forged new ones. A forged manifest with a very high `sequence` would also make older apps reject every later genuine manifest. On rotation, the app must discard stored manifests signed by removed keys and reset its sequence watermark. This limit is stated in "Security considerations and residual risks".

### Forks and self-built apps

The README says there is no App Store build and that people build the apps in Xcode. A self-built app from this repo carries the maintainer's public keys and bundled manifest. Pointed at a server built from the same fork, it shows `unrecognisedBuild` (`notARelease`), which is accurate and calm.

A fork that publishes its own releases replaces `ReleaseKeys.swift` and the bundled manifest with its own. That is supported and out of scope: the fork's users then trust the fork's maintainer.

### First-party default server

`APIConfig.defaultServer` (`https://impressipes.bancroft.io`) gets no special trust from this design. It is verified and pinned like any other origin. `AuthLink`'s exception for the default server (`link.server == APIConfig.defaultServer`) should go through the verifier and the switch confirmation, or be removed (open question 5).

## Endpoint spec

### Path

**`GET /api/instance`**, defined in `libs/api-spec/openapi.yaml` as `/instance` with `operationId: getInstance` (new).

Why this path:

- `main.go` mounts the API with `mux.Handle("/api/", http.StripPrefix("/api", api))`, and `openapi.yaml` declares `servers: - url: /api`. A path under `/api` goes through the same strict handlers as `/auth/config`. It is in the contract, so `mise run codegen` produces the Go handler interface, the TypeScript types and the Swift client. The CI jobs "Generated code matches openapi.yaml" and the macOS Swift codegen check then catch drift. The Go signer and the Swift verifier both depend on the field list, so the drift check matters.
- `/.well-known/` is also routed to the API's inner mux, but `apple-app-site-association` is registered there by hand with `mux.HandleFunc`, outside the OpenAPI document (as `/events` and `/images/...` are). A `/.well-known/impressipes` path would need the same hand-registration and would miss the codegen and drift check. Nothing outside the app needs to discover this endpoint, so a well-known name has no benefit (open question 7).
- `/healthz` stays as it is. External monitors poll it, and it should not change shape or become expensive.

### Auth and request

Unauthenticated (`security: []`), like `getAuthConfig`. The app sends no cookie and no session token to this endpoint (see "Client check flow").

| Parameter | In | Required | Rules |
| --- | --- | --- | --- |
| `nonce` | query | No | 32 random bytes, base64url without padding (43 characters). The app always sends one. Without it, the signature covers an empty nonce, which is useful for `curl` but proves nothing about freshness. Malformed values get `400`. |
| `schema` | query | No | Integer, default `1`. The response schema the client understands. |

The nonce is a query parameter rather than a header because the generated Swift and TypeScript clients handle query parameters directly, and some proxies drop or rewrite unfamiliar headers. Nonces are single-use random values, not secrets, so appearing in proxy access logs is harmless.

### Response schema (design sketch, OpenAPI 3.1 in the style of `openapi.yaml`)

```yaml
  /instance:
    get:
      operationId: getInstance
      description: >
        Who this server claims to be, signed with its instance key over the
        caller's nonce. Claims only: see docs/security/server-verification.md.
      security: []
      parameters:
        - name: nonce
          in: query
          required: false
          schema: { type: string, pattern: "^[A-Za-z0-9_-]{43}$" }
        - name: schema
          in: query
          required: false
          schema: { type: integer, minimum: 1, default: 1 }
      responses:
        "200":
          description: Signed instance claims
          content:
            application/json:
              schema: { $ref: "#/components/schemas/InstanceInfo" }
        "400":
          description: Bad nonce, or a schema this server no longer speaks
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Error" }
        "429":
          description: Too many requests
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Error" }

    InstanceInfo:
      type: object
      required: [schema, publicKey, keyId, signature, nonce, host, appOrigin, origins, version, ephemeral, issuedAt]
      properties:
        schema: { type: integer, enum: [1], description: Response schema. Matches the requested one. }
        publicKey: { type: string, description: Ed25519 instance public key, 32 bytes, base64url. }
        keyId: { type: string, description: Lowercase hex SHA-256 of the raw public key. }
        signature: { type: string, description: Ed25519 signature, 64 bytes, base64url. }
        nonce: { type: string, description: The request nonce echoed back, or empty. }
        host: { type: string, description: The Host header this server received. }
        appOrigin: { type: string, description: Origin from APP_URL, without a trailing slash. }
        origins:
          type: array
          items: { type: string }
          description: appOrigin followed by each WEBAUTHN_ORIGINS entry.
        version: { type: string, description: Release version from the source tree, e.g. 0.2.0 or 0.3.0-dev. }
        commit: { type: string, description: 40-character git commit, if the build was given one. }
        imageDigest: { type: string, description: Only if a published image exists. Absent today. }
        ephemeral: { type: boolean, description: True when running without a database. The key is per process. }
        issuedAt: { type: integer, format: int64, description: Unix seconds. Informational. }
```

`issuedAt` is an integer, not a `date-time`, because the signed bytes must match what the client reconstructs. The Swift client decodes dates through `FlexibleDateTranscoder` into a `Date`, which would lose the exact string.

`origins` reuses `WEBAUTHN_ORIGINS` because those are already "other places people sign in to this server". An operator who serves one instance at two hostnames already lists the second one there for passkeys.

### Example

```bash
curl -sS -D - 'https://recipes.example.com/api/instance?nonce=q8Jm1J3tTq0V0n6u8oO7lJcF4m9sX2bYc1dE5fG7hIk'
```

```
HTTP/2 200
content-type: application/json
cache-control: no-store
```

```json
{
  "schema": 1,
  "publicKey": "Zq3mG4l8…",
  "keyId": "4e1a7c0f…",
  "signature": "Jt9c…",
  "nonce": "q8Jm1J3tTq0V0n6u8oO7lJcF4m9sX2bYc1dE5fG7hIk",
  "host": "recipes.example.com",
  "appOrigin": "https://recipes.example.com",
  "origins": ["https://recipes.example.com"],
  "version": "0.2.0",
  "commit": "",
  "ephemeral": false,
  "issuedAt": 1767225600
}
```

Values are shortened for illustration.

### Headers, caching, CORS, rate limiting

- `Content-Type: application/json`.
- `Cache-Control: no-store`. Each response is bound to a nonce, so a cached copy is useless and confusing. Set this in the spec as a response header, or in the wrapper described below if the generated response type makes that awkward.
- **No CORS headers.** The native apps do not need them, and the SPA is same-origin. Adding `Access-Control-Allow-Origin: *` would let any website use a visitor's browser to probe internal Impressipes servers.
- **Rate limit** per client IP with the server's existing limiter (`limits: newLimiter()` in `server.go`; verify that its interface fits a per-IP bucket for a new operation). Suggested: 30 per minute per IP, answering `429` with an `Error` body. Signing is cheap (one Ed25519 signature), so the limit is about noise, not cost.

### Versioning

- `schema` is the shape of the signed field list. It is also part of the domain-separation string (`impressipes-instance-v1`), so a v1 signature cannot be reinterpreted as v2.
- **Additive, unsigned fields** may appear without a schema bump. Clients ignore unknown fields, and **unknown fields never affect the verdict**, because they are not signed.
- **Any change to the signed fields** means a new schema number and a new domain string. The server keeps answering `schema=1` for as long as any supported app might ask for it, and answers `400` once it stops.
- A response whose `schema` differs from the one requested is treated as `unverified`.

### What the server knows about itself

**Version** comes from the source tree, so it is present in every build, with or without build arguments. It is a constant in `apps/api/internal/buildinfo` (new), set by the release process as described in "Recommendation" (`0.2.0` on the tagged commit, `0.3.0-dev` on the next one). `openapi.yaml`'s `info.version` should be bumped in the same commit. A test can check that the two match (new).

**Commit** can only come from outside, because `.dockerignore` excludes `.git`. Design sketch of the Dockerfile change in the `api` stage:

```dockerfile
# design sketch, not final
ARG IMPRESSIPES_COMMIT=""
RUN CGO_ENABLED=0 go build -trimpath \
    -ldflags="-s -w -X github.com/brianbancroft/impressipies/apps/api/internal/buildinfo.Commit=${IMPRESSIPES_COMMIT}" \
    -o /out/api ./cmd/api
```

- The server reports `commit` only if it matches `^[0-9a-f]{40}$`. Otherwise it reports an empty string.
- Coolify may offer the source commit to builds as a variable (`SOURCE_COMMIT` is the commonly cited name). **Verify** the name, whether it is passed as a Docker build argument, and whether it must be switched on per application, before documenting it in `docs/deploy.md`.
- Whatever the source, the commit remains a claim. A self-builder can pass any 40 hex characters.

**Image digest** is absent today. A locally built image cannot know its own digest from the inside. It only becomes meaningful if a published image exists (open question 2), and even then the server would be repeating a value from the manifest.

### Instance key

- **Generation.** On boot, with a database, the server reads the single row of an `instance_key` table (new migration, `apps/api/internal/db/migrations/00009_instance_key.sql`). If there is none, it generates a key with `crypto/ed25519`, inserts it with `ON CONFLICT DO NOTHING` (the table needs a constant primary key, such as `id boolean PRIMARY KEY DEFAULT true CHECK (id)`, or the conflict never fires and two rows can appear), and reads the row back, so two processes starting together agree on one key. The query goes through sqlc, like the others.
- **Stored.** The 32-byte seed, the public key and a creation time. The seed is not encrypted at rest. Anyone with the database or a backup can impersonate the instance. That cannot be avoided without a secrets store, which self-hosters on Coolify do not reliably have. The upside is that restoring a backup restores the key, so members do not see `changed` after a routine restore.
- **Logged.** On boot the server logs `instance key <first 16 hex of keyId>` (new), next to `database migrated`, so an operator can read the fingerprint from the Coolify log when a member asks.
- **In-memory mode** (no `DATABASE_URL`) generates a fresh key per process and reports `ephemeral: true`. The app treats this as `unrecognisedBuild` (`devServer`) and never pins it. The key changes on every restart, so pinning would only teach people to dismiss `changed`.

### Canonical signed bytes

The signature is **not** over JSON as serialised. Key order, escaping and number formatting differ between Go's `encoding/json` and Swift's `JSONEncoder`. Both sides build the same byte string from decoded field values:

```
design sketch

msg = "impressipes-instance-v1" || 0x00
    || lp(nonce)            // the 32 decoded bytes; zero-length if none was sent
    || lp(host)             // UTF-8, exactly as reported
    || lp(appOrigin)
    || u32(len(origins)) || lp(origins[0]) || lp(origins[1]) ...
    || lp(version)
    || lp(commit)           // empty if not reported
    || lp(imageDigest)      // empty if absent
    || lp(ephemeral ? "1" : "0")
    || lp(decimal ASCII of issuedAt)
    || lp(publicKey)        // 32 raw bytes

lp(x) = u32 big-endian byte length of x || x
signature = Ed25519.Sign(instanceKey, msg)
```

The client recomputes `msg` from the response fields and checks the signature with the response's `publicKey`. It then checks that `keyId` equals SHA-256 of `publicKey`, so a server cannot show one fingerprint and sign with another key. A Go-produced test vector (key, fields, expected `msg` hex, signature) goes into both the Go tests and `ImpressipiesTests` (new).

### Getting the Host into the handler

The strict handlers receive a request object, not `*http.Request`. A small wrapper (new) puts `r.Host` into the context, the same way `sessionMiddleware` in `server.go` passes the session cookie. The handler signs the value as received.

### Binding to nonce, host and origin, and its limits

The client accepts the response only if all of these hold:

1. The signature verifies over its own fresh nonce.
2. The signed `host` equals the host (and non-default port) it connected to, compared case-insensitively.
3. Its normalised origin equals `appOrigin` or one of `origins`, after those signed strings are normalised the same way (lowercase scheme and host, drop default port and any path). The server signs them as configured: main.go only trims trailing slashes from `APP_URL`, and `WEBAUTHN_ORIGINS` entries are raw.

Limits, stated plainly:

- The nonce defeats replay of a recorded response. It does nothing against a live relay.
- The `host` check catches naive relays and misconfigured proxies. A deliberate relay can set any `Host` header it likes, so on its own it proves little.
- The origin check is the meaningful one. A genuine server signs only the origins its operator configured, so a relay at `recipes-example.com` forwarding to `recipes.example.com` gets a signature naming the wrong origin. It does not help against a relay at the same hostname (that is TLS's job), or against a phisher who runs a genuine release with their own `APP_URL`.
- If a reverse proxy rewrites `Host`, every client sees `unverified` (reason `hostMismatch`). Traefik under Coolify normally passes `Host` through, and Cloudflare Tunnel can be configured to do so; **verify** both and add a note to `docs/deploy.md` (new).

### Servers without the endpoint

Every server running v0.1.0 lacks this endpoint. On those servers, `/api/instance` reaches the API's inner mux and falls through to the generated router, which most likely answers `404` in plain text (verify against a v0.1.0 build). Other software at the same address may answer anything, and a lookalike that copies the SPA's behaviour answers `200` with `index.html`, as `web.Handler()` does for any unknown extensionless path.

So the client **never decides on status alone**. It requires:

- status `200`,
- a `Content-Type` of `application/json` (parameters ignored),
- a body that decodes as `InstanceInfo` within a size cap (16 KiB),
- a signature that verifies.

Anything else is `unverified`, or `changed` if the origin has a pin. A v0.1.0 server is therefore `unverified`. This is correct, and the copy for that case (see "UX copy") says the server may simply be out of date.

### Failure modes

| Server behaviour | Client result | Reason code |
| --- | --- | --- |
| Network error, DNS failure, timeout, TLS failure | `unreachable` | `network` / `tls` |
| `404`, `5xx`, HTML, non-JSON, oversized body | `unverified` (or `changed` if pinned) | `noEndpoint` |
| JSON that does not decode as `InstanceInfo` | `unverified` / `changed` | `malformed` |
| `schema` not as requested, or `400` for the schema | `unverified` / `changed` | `schema` |
| Bad signature, nonce mismatch, `keyId` mismatch | `unverified` / `changed` | `badSignature` |
| Host or origin mismatch | `unverified` / `changed` | `hostMismatch` / `originMismatch` |
| `429` | `unreachable`, retry later | `rateLimited` |
| Valid, with a key different from the pin | `changed` | `keyChanged` |
| Valid, `ephemeral: true` | `unrecognisedBuild` | `devServer` |
| Valid, claims checked against the manifest | See "How the app classifies a server" | |

### Release manifest format

Not part of the endpoint, but the verifier depends on it. Design sketch of `releases.json`:

```json
{
  "type": "impressipes-releases",
  "schema": 1,
  "sequence": 3,
  "signedBy": "release-2025a",
  "releases": [
    { "version": "0.1.0", "commit": "<40 hex>", "status": "withdrawn", "note": "No instance endpoint." },
    { "version": "0.2.0", "commit": "<40 hex>", "status": "ok" }
  ]
}
```

`releases.json.sig` is the raw 64-byte Ed25519 signature over the exact file bytes, produced by `apps/api/cmd/releasesign` (new). The app verifies against the key named by `signedBy` in `ReleaseKeys.swift`, and rejects a manifest whose `type` is wrong or whose `signedBy` names no compiled-in key. Because the signature covers raw bytes, the file is never re-serialised. Whether to mark v0.1.0 `withdrawn` is a release-time choice. It changes nothing in practice, because v0.1.0 servers lack the endpoint and are `unverified` anyway.

## Client check flow

### One verifier

All server selection goes through `ServerVerifier` (new, in `apps/ios/Shared/Verification/`, compiled into both apps). It owns its own `URLSession`:

- built from `URLSessionConfiguration.ephemeral`, with `httpCookieStorage = nil` and `httpShouldSetCookies = false`,
- with a delegate that refuses redirects,
- with **no `SessionMiddleware`**, so it never sees `TokenBox`.

It may use the generated `getInstance` operation through a separate `Client` with this session and no middleware, or decode `Components.Schemas.InstanceInfo` itself. Either way, nothing that can carry a token is involved.

`Session.setServer(_:)` becomes private. The only way to change the server is `Session.adopt(origin:verdict:)` (new), which requires a verdict object that only the verifier can produce and that the person has accepted where acceptance is needed.

### Onboarding

```mermaid
sequenceDiagram
    participant P as Person
    participant A as iPhone app
    participant V as ServerVerifier
    participant S as Candidate server
    P->>A: Scan QR / type address / paste invite / tap emailed link
    A->>A: Normalise origin, sign out of any other server if switching
    A->>V: verify(origin)
    V->>S: GET /api/instance?nonce=N (no cookie, no redirects)
    S-->>V: InstanceInfo + signature
    V->>V: Check JSON, signature, nonce, host, origin
    V->>V: Check claim against manifest, compare pin
    V-->>A: Verdict (state, reason, version, keyId)
    A->>P: Show state screen with host prominent
    alt verified or unrecognisedBuild, person continues
        A->>A: Pin keyId for origin, save server
    else unverified, person taps "Proceed anyway"
        A->>A: Record acceptance for origin (and keyId if any)
    else Go back
        A->>P: Return to address entry, nothing saved
    end
    A->>S: GET /api/auth/config (still no token)
    P->>A: Credentials
    A->>S: Sign-in request
```

### Order of checks

1. Normalise the origin: lowercase scheme and host, keep the port only if it is not the default, drop path, query and fragment.
2. If a session exists for a *different* origin, require the switch confirmation and sign out first. The token is cleared before any request to the new origin.
3. Run the verifier. No other request to the candidate origin happens before this.
4. Show the verdict. Only after the person continues are the server saved, the pin written, and the watch told.
5. Only then fetch `/api/auth/config`, send an invite token or link token, or show sign-in fields.

### Bypass paths

| Entry point | New behaviour |
| --- | --- |
| `ServerSetupView` → `connect(to:)` | `connect(to:)` calls the verifier. It no longer builds a candidate client that shares `TokenBox`. |
| `JoinView.check()` | Derives the origin as now, keeping the `localhost:4200` → `:8080` rewrite in `DEBUG` builds only (new restriction). Runs the verifier and shows the verdict before calling `session.api.invite(token:)`. If the link names a different server from the current one, the switch confirmation comes first. |
| `Session.open(_:)` with `AuthLink` | If `link.server == server` and the stored verdict is current, proceed. Otherwise show the switch confirmation, sign out, verify, then send the link token. The `APIConfig.defaultServer` exception goes away (open question 5). |
| Settings QR switch | Confirmation dialog, sign out, verify, show verdict, then adopt. |
| `Session.init` legacy default | If the token exists but `server` is nil, the app does not send the token. It runs the verifier against `APIConfig.defaultServer` first, as a later-launch check (open question 6). |
| `WatchSession.apply` | See "Watch". |

### Later launches

```mermaid
sequenceDiagram
    participant A as iPhone app
    participant V as ServerVerifier
    participant S as Saved server
    A->>V: verify(saved origin) before restore()
    V->>S: GET /api/instance?nonce=N
    alt matches pin and accepted state
        V-->>A: ok
        A->>S: GET /api/me with token
    else unreachable
        V-->>A: unreachable
        A->>A: Show cached content (OfflineStore), retry before first network call
    else changed
        V-->>A: changed
        A->>A: Stop authenticated requests, keep token unsent, show warning
    end
```

**The check runs before `restore()` calls `api.me()`.** Otherwise a swapped server receives the token on the first launch after the swap. This costs one extra request per launch.

**Offline never blocks a signed-in person.** If the check is unreachable, the app stays signed in and shows cached content, as `restore()` does today. Check-offs queue in `OfflineStore`. No authenticated request is sent until a check succeeds, but offline those requests would fail anyway. When connectivity returns, the verifier runs first and then the queue flushes.

**Cadence.** Check on every launch, and on return to foreground if the last successful check is older than 30 minutes. Do not re-check on every event-stream reconnect. `imageData(_:)` and `startEvents()` are gated by the same "verified this launch" flag.

### Timeouts and retries

| Situation | Rule |
| --- | --- |
| Onboarding request | 10 s timeout. No automatic retry; show `unreachable` with a Try again button. |
| Launch check | 5 s timeout. One retry after 2 s on `URLError` only. Then treat as `unreachable` and continue offline. |
| Answer received but wrong | Never retried automatically. An HTTP answer is an answer. |
| `429` | Treat as `unreachable` and wait at least 60 s before rechecking. |

### Redirects

The verifier's delegate refuses all redirects (it calls the completion handler with nil in `urlSession(_:task:willPerformHTTPRedirection:newRequest:completionHandler:)`, or returns nil from the async variant; verify on watchOS too).

- **301 or 308 from `http://host` to `https://host`, same host and default ports.** The app offers "This server prefers a secure address: https://host" and, if the person agrees, verifies the https origin as a new candidate.
- **Any other redirect.** The result is `unverified` (`noEndpoint`), with "The server sent the app to a different address" in the details. A server behind the address someone typed is not verified by its redirect target.

### http and https

ATS (`NSAllowsLocalNetworking: YES` only) already blocks cleartext to non-local hosts, so `http://` works only for local addresses such as `localhost`, `.local` names and LAN IPs (verify exactly what Apple counts as local networking).

- **A local http server running in-memory mode** is `unrecognisedBuild` (`devServer`), which covers the `DEBUG` "Use local dev (localhost:8080)" button only if origin binding passes. `APP_URL` defaults to `http://localhost:4200` in main.go, so a server reached on `:8080` (including via the JoinView `4200` → `8080` rewrite) signs the wrong origin and lands in `unverified` (`originMismatch`). Either local dev sets `APP_URL=http://localhost:8080`, or ephemeral servers are classified before origin binding (decide).
- **A local http server backed by Postgres** can be verified and pinned. Every state screen, and the Settings row, then adds "This connection is not encrypted. Others on your network may be able to see your data."

### Watch

The watch has no onboarding. It may only use what the phone has decided.

- The phone adds keys to the application context (new, in `WatchContext`): `verdict` (`verified`, `unrecognisedBuild`, `acceptedUnverified`), `instanceKeyId` (empty if the server had no key), and `checkedAt`.
- `PhoneLink.deliver` passes them to `WatchSession.apply`, which **refuses a server without a verdict**. The watch shows "Open Impressipes on your iPhone" and sends nothing. Old phone builds that do not send a verdict therefore stop working with new watch builds until updated, which is the right failure.
- If `instanceKeyId` is set, the watch may call `GET /api/instance` on wake, at most every 30 minutes, with its own nonce. A matching key means continue. A different key means stop sending the token, keep it unsent, and show "Open Impressipes on your iPhone". Unreachable means carry on offline, as the watch already does.
- `WatchSession.init` falls back to `APIConfig.defaultServer` when no server is saved. With the new rule, a token without a stored verdict is not used until the phone sends one.

### Storage

| Item | Where | Key | Why |
| --- | --- | --- | --- |
| Instance pin: `keyId`, `publicKey`, first seen | Keychain (`Keychain`, service `ca.brianbancroft.impressipies`) | Account `pin:<origin>` (new) | Integrity-sensitive, sits with the token, not written to `UserDefaults` plists |
| Acceptance of an unverified or unrecognised server, with `keyId` if any, and date | Keychain | Account `accept:<origin>` (new) | Same reason. Tied to the origin, so it does not carry over to another server. |
| Last verdict for display (state, reason, version, checked at) | `UserDefaults` | `verdict:<origin>` (new) | Display only. Tampering changes a label, not a trust decision. |
| Newest valid manifest, if refreshed | App container file | `Verification/releases.json` (new) | Re-verified on load. Falls back to the bundled copy. |
| Watch copies | Watch Keychain and `UserDefaults`, same keys | Same | The watch has its own Keychain. It receives the values from the phone. |

The `Keychain` helper stores strings, so the pin is stored as a small JSON string. Whether Keychain items survive deleting and reinstalling the app has changed across iOS versions; verify. Either way, losing the pin store means the next contact is first contact again. It never produces a false "verified".

## State machine

### States

- **`verified`**: valid signed response, origin bound, claim matches an `ok` manifest entry, and the key matches the pin or no pin exists.
- **`unrecognisedBuild`**: valid signed response and origin bound, but the claim is not an `ok` entry (`notARelease`, `commitMismatch`, `newerThanApp`, `withdrawn`, `devServer`). Calm. Forks and main-branch builds are normal for a self-hosted open-source app.
- **`unverified`**: no endpoint, not Impressipes, malformed, bad signature, host or origin mismatch, with no pin for this origin.
- **`changed`**: this origin has a pin, and the response carries a different key, or no valid signed response at all. Stripping the endpoint from a pinned server lands here, not in `unverified`.
- **`unreachable`**: no answer.

`checking` is a transient state shown as a spinner.

```mermaid
stateDiagram-v2
    [*] --> checking
    checking --> verified: valid, ok release, pin matches or none
    checking --> unrecognisedBuild: valid, not an ok release
    checking --> unverified: invalid or missing, no pin
    checking --> changed: pin exists, key differs or response invalid
    checking --> unreachable: no answer
    unreachable --> checking: retry / back online
    verified --> checking: launch, foreground after 30 min
    unrecognisedBuild --> checking: launch, foreground after 30 min
    unverified --> checking: launch, Try again
    changed --> checking: Try again
    changed --> verified: re-pin after confirming, ok release
    changed --> unrecognisedBuild: re-pin after confirming, not ok release
    changed --> [*]: Sign out / Go back
    unverified --> [*]: Go back and fix the URL
```

### Transitions and actions

| State | Person may | Effect | Saved |
| --- | --- | --- | --- |
| `verified` | Continue | Pin written on first contact. Sign-in proceeds. | Pin, verdict |
| `verified` | Go back | Nothing saved | Nothing |
| `unrecognisedBuild` | Continue (one tap; open question 4) | Pin written, unless `devServer` | Pin, acceptance, verdict |
| `unrecognisedBuild` | Go back | Nothing saved | Nothing |
| `unverified` | Proceed anyway | Acceptance recorded for origin. If a valid key was present but the origin did not match, it is **not** pinned. | Acceptance, verdict |
| `unverified` | Go back and fix the URL | Nothing saved | Nothing |
| `changed` | Sign out / Go back | Token deleted, server cleared | Pin kept, so the warning repeats if they return |
| `changed` | Trust the new key | Only after a screen showing old and new fingerprints and asking them to confirm the new one with the person who runs the server. Requires a deliberate second tap. | Pin replaced |
| `unreachable` | Try again / Go back (onboarding) | | Nothing |
| `unreachable` (signed in) | Keep using cached content | No authenticated requests until a check succeeds | Previous verdict kept |

Further rules:

- **Previously accepted unverified origin, still unverified.** Launch checks stay quiet, and the Settings row keeps saying "Not verified". If the server later starts answering with a valid key (it was upgraded), the app shows the verified state once and pins the key. That move is an improvement, so it needs no warning.
- **Verified becomes `unrecognisedBuild` on the same key** (the server moved to `main`, or its release was withdrawn). Signed-in people see a non-blocking banner and the Settings row updates. No re-acceptance is needed: the key matched, so the change is in what the operator chose to run, not in who answers.
- **Withdrawn.** As above, but the banner names the release and says that the person who runs the server should update it.
- **`changed` while signed in.** The token stays in the Keychain but is not sent. The app shows the `changed` screen over the main interface until the person chooses.

## UX copy

Every state screen shows the **host in large type** above the title, for example `recipes.example.com`. This is the only defence against a genuine release run at a lookalike address, so it must not be truncated or hidden.

### State screens

| State | Title | Body | Buttons | Accessibility label |
| --- | --- | --- | --- | --- |
| `verified` | Verified Impressipes server | Verified Impressipes release v0.2.0. Your data goes only to this server, and to whoever runs it. Check that the address above is the one your family uses. | Continue · Go back | "Verified Impressipes release 0.2.0 at recipes.example.com. Your data goes only to this server and to whoever runs it." |
| `unrecognisedBuild` (`notARelease`, `commitMismatch`) | Impressipes, not a published release | This server runs Impressipes, but not a release this app knows. That is normal for a home-built or modified server. Your data goes only to this server, and to whoever runs it. | Continue · Go back | "Impressipes server, not a published release, at recipes.example.com." |
| `unrecognisedBuild` (`newerThanApp`) | Newer than this app | This server is newer than this app knows about. Updating the app will let it check the release. | Continue · Go back | "Server is newer than this app knows about." |
| `unrecognisedBuild` (`withdrawn`) | Out-of-date release | This server runs Impressipes v0.1.0, which has been withdrawn. Ask whoever runs it to update. | Continue · Go back | "Server runs a withdrawn release, 0.1.0." |
| `unrecognisedBuild` (`devServer`) | Development server | This server is running without a database. Anything you add may disappear when it restarts. | Continue · Go back | "Development server without a database." |
| `unverified` | Not verified | This server could not be verified as a genuine Impressipes instance. Your data may not be private. If it is your family's server, it may be running an older version. | Go back and fix the URL (primary) · Proceed anyway | "Warning. This server could not be verified as a genuine Impressipes instance. Your data may not be private." |
| `changed` | This server has changed | This address was verified before, but its identity key is different now. It may have been rebuilt, or it may not be the same server. Check with whoever runs it before signing in. | Sign out (primary) · Compare keys | "Warning. This server's identity key has changed since you last used it." |
| `changed` → Compare keys | Confirm the new key | Before: 4e1a 7c0f 9b2d 11e8. Now: c03f 5a71 e2d9 0b44. Ask whoever runs the server to read the "instance key" line from its log. Only trust the new key if it matches. | Trust new key · Cancel | "Previous key 4e1a 7c0f 9b2d 11e8. New key c03f 5a71 e2d9 0b44." |
| `unreachable` | Can't reach the server | Check the address and your connection. | Try again · Go back | "Can't reach recipes.example.com." |

The `unverified` screen makes "Go back and fix the URL" the default button and places "Proceed anyway" below it as a plain text button. The details line under the body names the reason in plain words, for example "No Impressipes check found at this address" or "The signature did not match".

If the origin is local http, every screen adds "This connection is not encrypted. Others on your network may be able to see your data."

### Settings status row (in the existing "Sync" section, under "Server")

| State | Row | Detail (tap) |
| --- | --- | --- |
| `verified` | Verified release v0.2.0 | Claimed release v0.2.0, commit not reported. Key 4e1a 7c0f 9b2d 11e8. Checked 10:42. Verification shows which release this server says it runs. It cannot show what the person who runs it does with your data. |
| `unrecognisedBuild` | Impressipes, not a published release | The reason text from the table above, plus the key and the check time. |
| accepted `unverified` | Not verified | You chose to use this server without verification. |
| `changed` | Identity key changed | Opens the `changed` screen. |
| `unreachable` | Not checked: offline | Last result and time. |

The existing footer stays as it is.

### Switch confirmation dialog

Replaces the current "Switch to \<host\>?" dialog in `SettingsView`, and is also used for invite and emailed links that name another server.

- Title: "Switch to recipes.example.com?"
- Message: "You'll be signed out of \<current host\>. The app will check the new server before you sign in."
- Buttons: "Switch and sign out" (destructive) · "Cancel".

### Watch

- No verdict yet: "Open Impressipes on your iPhone".
- Key changed: "Open Impressipes on your iPhone. The server has changed."

## Privacy-copy guidance

### What we can say

- The developer collects nothing through the app, unless you use a server the developer runs (such as `impressipes.bancroft.io`). The app sends your data to the server you choose; Sign in with Apple and passkeys also involve Apple (if manifest refresh is on, also see the GitHub point below).
- Whoever runs that server can read everything on it: recipes, photos, lists, names and emails.
- The app checks which Impressipes release a server says it runs, and warns if a server it knew has changed.
- Impressipes is open source under the MIT licence. Anyone can read the code, but nobody can see from outside which code a particular server runs.

### Phrases to avoid

| Avoid | Why | Use instead |
| --- | --- | --- |
| "Privacy guaranteed", "guaranteed private" | No client check can bind an operator. | "Your data goes to the server you choose, and to whoever runs it." |
| "Secure" (unqualified) | Undefined, and it invites the reader's own meaning. | Name the actual property: "uses HTTPS", "warns if the server changes". |
| "Private by design" (unqualified) | Implies a property of every deployment. | "The developer collects nothing." |
| "Verified safe", "trusted server" | Verification is a claim check, not a safety rating. | "Verified Impressipes release vX". |
| "End-to-end encrypted" | Not true. The server reads the data. | Do not mention it. |
| "We never see your data" | True for self-hosters, not for households using `impressipes.bancroft.io`, which Brian runs. | "The developer collects nothing through the app. If you use a server the developer runs, the developer runs that server." |

**On Brian's "privacy guaranteed" wording:** the verified state should not say it. The reason is not caution for its own sake. The check cannot distinguish an honest operator from a curious one running the same release, and a phisher running a genuine release passes it on first contact. If the green screen said "guaranteed", it would be making a promise in exactly the case where the person most needs to look at the address instead.

### App Store listing and App Privacy

- `PrivacyInfo.xcprivacy` declares no collected data types and no tracking. That fits a design in which the developer receives nothing.
- In App Privacy answers, "Data Not Collected" depends on Apple's definition of collection by the developer and its partners. Data sent to a server the person chooses and someone else operates is reasonably outside that. **But** if the App Store build ever directs people to `impressipes.bancroft.io`, which the developer runs, the answer for those users may change. Verify against Apple's current definitions before submission, and keep `APIConfig.defaultServer` out of any onboarding default (open question 5).
- If manifest refresh is turned on, requests to GitHub reveal the device's IP address and that the app is in use. That is likely not "collection" by the developer, but say so in the privacy policy.
- Listing copy: "Impressipes connects to your family's own server. The developer collects nothing; your recipes and lists go to the server you choose, and whoever runs that server can see them."

### In-app text, README, landing page

- `ServerSetupView` currently says "Impressipes runs on your family's own server." Keep it, and add under the address field: "Your recipes and lists go to this server. Whoever runs it can see them."
- README: add a short "Privacy" section after "Platforms" that uses the "What we can say" list above and links to this document.
- Landing page "Free, open source, and yours": "yours" is accurate for self-hosters only if it means "on your server". Pair it with "You run the server, or someone you trust does. The developer never receives your data." Do not attach "guaranteed" or "secure" to it.

### Draft FAQ

**Who can see my recipes and lists?**
Everyone in your household who signs in, and whoever runs your Impressipes server. The developer of the app does not receive them, unless the developer is also the one running your server.

**What does "Verified Impressipes release" mean?**
The server answered the app's check and said which release it is, and that release is on the list the maintainer publishes and signs. It is a claim the app can check, not proof of what the server runs. It says nothing about the person who runs the server.

**Why does the app say a server "could not be verified"?**
The address did not answer the check the way an Impressipes server does. It may be the wrong address, an older Impressipes version without the check, or a server pretending to be Impressipes. If you are not sure, ask whoever runs your family's server before signing in.

**The app says the server's identity key has changed. What should I do?**
Do not sign in yet. Ask whoever runs the server whether they rebuilt it recently, and compare the key the app shows with the "instance key" line in the server's log. Only trust the new key if they match.

**Is Impressipes end-to-end encrypted?**
No. Connections use HTTPS (except local `http://` servers on a home network), but the server stores your data in a form its operator can read.

**Does the app contact anyone besides my server?**
Apart from Apple's own services (for example Sign in with Apple and passkeys), only if you turn on release-list updates in Settings. Those download a signed file from GitHub, which tells GitHub that someone at your address uses the app.

## Security considerations and residual risks

**Downgrade by stripping the endpoint.** An attacker who answers `404`, HTML or nothing must never do better than one who answers badly. With no pin, the result is `unverified`, and the warning says the data may not be private. With a pin, it is `changed`. Tests (new) should cover each row of the failure-mode table, including `200` with `index.html`.

**First contact is trust on first use.** A phisher who sends a QR code or invite link to their own server running an unmodified release gets the green state at their own address. The only defence is the prominent host. This is accepted and stated in the copy.

**User fatigue.** Every v0.1.0 server is `unverified` until upgraded. If most early users see the warning on their own server, they learn to tap "Proceed anyway". Mitigations:

- Ship the server change and wait for a release before shipping the app check. Announce it in the release notes.
- Mention older versions in the `unverified` body text.
- Make "Go back" the default button.
- Remember acceptance per origin, so the warning is not repeated on every launch.

**False assurance.** A green state can be read as "safe". The copy names a release and an address and mentions the operator. The Settings detail repeats the limit. No wording anywhere says "secure" or "guaranteed".

**Release signing key compromise.** An attacker with the key can sign a manifest listing their fork's commit as `ok`. They still need people to connect to their server, and the claim was never proof of the code. Rotation (sealed second key, app update removing the old one) limits the damage only for updated apps. Self-built apps update only when their builders rebuild.

**Instance key theft.** The seed is in Postgres and in backups. Anyone with either can impersonate the instance without triggering `changed`. Operators should treat database backups as they treat the data itself, which they already must.

**Host and relay limits.** A same-host man-in-the-middle and a genuine server at a lookalike origin both pass. TLS and the person's attention are the defences.

**Selective blocking.** An attacker who can make only the check fail gets `unreachable`. Because authenticated requests wait for a successful check, the token is not sent. The cost is that a flaky network delays sync; cached content still works.

**Privacy of the check.** The verification request goes only to the chosen server, which already sees the client IP and host. The bundled manifest needs no network. **Manifest refresh from GitHub reveals the device IP and app usage to GitHub**, so it is off by default and exposed as a Settings toggle, "Check for release list updates" (new), with that sentence beside it. Without refresh, an app learns about new releases only when it is updated, which is why `newerThanApp` exists and is calm.

**Clock.** `issuedAt` is informational. Freshness comes from the nonce, so a wrong phone clock cannot cause false results.

**Related sign-in issues outside the verifier.** Passkey `rpId` checking and binding the Sign in with Apple nonce to the origin (both listed in "Problem and current behaviour") are needed whatever this design does. Verification of the server does not stop a hostile genuine-release server from relaying sign-in material for another server.

**Pin store loss.** Reinstalling, restoring to a new phone without a Keychain backup, or a Keychain reset returns the app to first contact. This is never a false "verified", only a repeated first-use decision.

## Open questions

1. **minisign or the plain Ed25519 tool?** Decision: keep `releasesign` (raw Ed25519 over the file bytes), or adopt minisign for a familiar tool at the cost of handling its legacy mode or BLAKE2b in Swift. Sigstore/cosign is not recommended, for the reasons in "Recommendation". **Default: `releasesign`**, revisiting if someone outside the project needs to verify releases with standard tools.
2. **Publish a GHCR image?** Decision: stay source-build only, or publish images so `imageDigest` means something and self-hosters can deploy a known artifact. A published image adds a CI workflow, registry upkeep and a second artifact to sign. **Default: stay source-build only for now.** The digest would still be a claim from the server.
3. **Refresh the manifest from GitHub?** Decision: never, opt-in, or opt-out. **Default: opt-in toggle, off.** Bundled manifests cover App Store users, who update anyway.
4. **Speed bump for `unrecognisedBuild`?** Decision: a single Continue, or an extra confirmation. **Default: single Continue, with calm copy.** Forks and main-branch servers are legitimate. A speed bump would add fatigue without stopping anything the `unverified` and `changed` paths do not already stop.
5. **What is `impressipes.bancroft.io` to the app?** Decision: keep `APIConfig.defaultServer` as a fallback for legacy sessions and as an `AuthLink` exception, or remove both. **Default: no special trust.** Keep it only for the legacy-session upgrade path (question 6), remove the `AuthLink` exception, and never offer it as an onboarding default. If it stays reachable from onboarding in an App Store build, revisit the App Privacy answers.
6. **One-time check for existing signed-in installs at upgrade?** Decision: run the verifier once in the background on first launch after the update, or treat everyone as first contact on next sign-in. **Default: run it before `restore()` like any later launch.** A valid key is pinned silently, because the person already chose this server. `unverified` shows a non-blocking banner rather than signing them out, since every v0.1.0 server lands there.
7. **Endpoint path.** Decision: `/api/instance` or `/.well-known/impressipes`. **Default: `/api/instance`**, so it stays in `openapi.yaml`, codegen and the CI drift check.
8. **"Privacy guaranteed" wording.** Decision: drop it everywhere, including the App Store listing, landing page and README. **Default: drop it entirely** and use "Your data goes only to this server, and to whoever runs it."
9. **Local http servers.** Decision: allow pinning and the verified state over cleartext on the LAN with a warning line, or cap them at `unrecognisedBuild`. **Default: allow, with the "not encrypted" line.** Families do run home servers.
10. **Show the instance key in the web app?** Decision: add the fingerprint to the web App setup page (and the QR code), or rely on the boot log line. **Default: add it to App setup.** Most people who run a server will not read Coolify logs, and a QR code that carries the expected `keyId` would also make first contact by QR stronger than typing an address.
