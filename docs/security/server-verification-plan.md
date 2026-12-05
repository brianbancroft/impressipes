# Server verification: implementation plan

Status: draft for review. No application code changes in this change; this describes future work.

This is the companion to [server-verification.md](server-verification.md), referred to below as "the design". It turns the design into phases a solo maintainer can ship one at a time. Names, paths, field names, reason codes and states match the design exactly. Anything that does not exist in the repo yet is marked (new). Anything that depends on an external fact this plan cannot confirm is marked "verify".

Nothing in this plan makes privacy guaranteed. The checks establish three things:

- The server at an address claims a release the maintainer has published.
- The same key holder answers that address as before.
- The genuine server believes it serves that address.

They do not prove which code runs. They do not stop the operator of a genuine server from reading its database and `/data/images`. They do not stop a phisher who runs an unmodified release at a lookalike address. The copy work in Phases 5 and 8 exists to keep those limits visible.

## Goals and non-goals

### Goals

- Every server-selection path on the iPhone goes through one `ServerVerifier` (new) before any credential, invite token, link token or authenticated request is sent. This covers `ServerSetupView`/`Session.connect(to:)`, `JoinView.check()`, `Session.open(_:)` with `AuthLink`, the Settings QR switch, and the legacy default in `Session.init`.
- The watch uses a server only when the phone has passed it a verdict.
- The server exposes `GET /api/instance` (`getInstance`), signed with a per-instance Ed25519 key stored in Postgres.
- Releases get a signed `releases.json` and `releases.json.sig`, produced locally by `apps/api/cmd/releasesign` (new). They are published as release assets and bundled in the app.
- Go and Swift agree byte for byte on the canonical signed message, checked by shared golden vectors.
- User-facing copy (app, README, deploy docs, App Store drafts, landing page) describes claims and addresses, never guarantees.

### Non-goals

- Proving which code a server runs (remote attestation, reproducible builds).
- Protecting data from the operator of a genuine server.
- TLS or SPKI pinning.
- Publishing a container image (open question 2 default).
- Passkey `rpId` checking and binding the Sign in with Apple nonce to the origin. The design lists both as needed. They are separate work items, tracked in "Risks and mitigations", and not phased here.
- Running anything against the production instance as part of writing this plan.

## Decisions this plan assumes

These are the design's recommended defaults. Brian can veto any of them before Phase 0 closes. Each veto changes the phases noted.

| # | Open question | Default used here | Phases affected by a veto |
| --- | --- | --- | --- |
| 1 | minisign or plain Ed25519 | `releasesign`: raw Ed25519 over the exact bytes of `releases.json` | 0, 3, 4 |
| 2 | Publish a GHCR image | No. Source-build only; `imageDigest` stays absent | 1, 3 |
| 3 | Refresh manifest from GitHub | Opt-in toggle "Check for release list updates", off by default | 4, 5, 8 |
| 4 | Speed bump for `unrecognisedBuild` | Single Continue, calm copy | 5 |
| 5 | Status of `impressipes.bancroft.io` | No special trust. Remove the `AuthLink` exception. Keep `APIConfig.defaultServer` only for the legacy-session upgrade path. Never offer it in onboarding. | 4, 8 |
| 6 | Existing signed-in installs | Verify before `restore()`. Pin a valid key silently. `unverified` gets a non-blocking banner, not a sign-out. | 4, 9 |
| 7 | Endpoint path | `/api/instance` in `openapi.yaml` | 1, 2 |
| 8 | "Privacy guaranteed" wording | Dropped everywhere | 5, 8 |
| 9 | Local http servers | Allowed to reach `verified`, with the "not encrypted" line | 4, 5 |
| 10 | Instance key in the web app | Show the fingerprint on App setup. Marked optional here (Phase 7). The QR extension that carries `keyId` is deferred; see Phase 7. | 7 |

Plan-level decisions the design leaves to implementation:

- **P1. The verifier decodes the response itself.** It uses its own ephemeral `URLSession` and decodes `Components.Schemas.InstanceInfo`, rather than going through a second generated `Client`. That makes the 16 KiB cap and the `Content-Type` check simple, and it keeps `SessionMiddleware` and `TokenBox` out of reach by construction. Verify that the generated type is `Decodable`.
- **P2. Golden vectors live at `testdata/verification/` (new) at the repo root.** Go tests read them by relative path. The iOS test target adds them as resources in `apps/ios/project.yml`.
- **P3. Release public keys appear in two places.** They are compiled into `apps/ios/Shared/Verification/ReleaseKeys.swift` (new). They are also listed in `docs/security/release-keys.txt` (new), which CI and humans can read. A Swift unit test asserts the two agree.
- **P4. The manifest goes through review before it is published.** Brian signs locally and commits `releases.json` and `releases.json.sig` to `apps/ios/Shared/Verification/` in a pull request. CI verifies the signature. A manually dispatched workflow uploads the reviewed copy from `main` as release assets. No private key is ever in CI.
- **P5. Authenticated requests are gated in `SessionMiddleware`.** The gate makes requests fail as unreachable until the launch check succeeds. Withholding the token is not used, because that would produce `401`, trigger `onUnauthorized` and sign the person out.
- **P6. v0.1.0 goes into the first manifest as `withdrawn`**, with the note "No instance endpoint." The design calls this a release-time choice.

## Phases

### Phase 0: decisions and key ceremony

**Goal.** Settle the decisions above and create the release keys before any code depends on them.

**Tasks**

- [ ] Brian reviews the decisions table and records any veto at the top of this file.
- [ ] Write `apps/api/cmd/releasesign` (new) with three subcommands: `keygen`, `sign`, `verify`. It uses `crypto/ed25519` only. Sketch:

  ```text
  releasesign keygen -name release-2025a        -> prints public key (base64url), writes seed file
  releasesign sign   -key <seed file> releases.json  -> writes releases.json.sig (64 raw bytes)
  releasesign verify -pub <base64url> releases.json releases.json.sig
  ```

- [ ] Run the key ceremony (see "Release process changes"). Generate `release-2025a` and `release-2025b`.
- [ ] Record both public keys in `docs/security/release-keys.txt` (new), with names and the creation date.
- [ ] Unit tests for `releasesign` in `apps/api/cmd/releasesign` (new): sign/verify round trip, verify rejects a one-byte change, keygen output length.

**Dependencies.** None.

**Size.** S.

**Acceptance.** Both public keys are in the repo. A test signature made with each private key verifies with `releasesign verify`. The sealed key's media has been read back once before it is put away.

**Rollback.** Nothing is shipped. If a key is mishandled during the ceremony, discard both and run it again.

### Phase 1: server

**Goal.** A server that answers `GET /api/instance` with signed claims, has a persistent instance key, and knows its version and, optionally, its commit.

Do Phase 2's spec edit first, in the same branch. The strict handler interface comes from codegen.

**Tasks**

- [ ] `apps/api/internal/buildinfo/buildinfo.go` (new):

  ```go
  // sketch
  package buildinfo
  const Version = "0.2.0-dev" // set to 0.2.0 on the tagged commit
  var Commit string           // -ldflags -X; reported only if ^[0-9a-f]{40}$
  ```

- [ ] `Dockerfile`, `api` stage: add `ARG IMPRESSIPES_COMMIT=""` and pass `-X github.com/brianbancroft/impressipies/apps/api/internal/buildinfo.Commit=${IMPRESSIPES_COMMIT}` alongside the existing `-s -w`. Keep `-trimpath`.
- [ ] `apps/api/internal/db/migrations/00009_instance_key.sql` (new): a single-row `instance_key` table (enforced by a constant primary key such as `id boolean PRIMARY KEY DEFAULT true CHECK (id)`, so `ON CONFLICT DO NOTHING` works) holding the seed, the public key and `created_at`. Use the same goose-style up/down markers as `00008_meal_plan.sql`.
- [ ] sqlc queries for the get and insert operations (`ON CONFLICT DO NOTHING`), regenerated into `apps/api/internal/db/dbgen` with `pnpm nx run api:sqlc`. The queries file location is not in the excerpts; follow the existing layout used by `api:sqlc` (verify).
- [ ] `apps/api/internal/server/instance.go` (new):
  - Load or create the key at startup, inside `NewWithStore` when `pool != nil`. Without a pool, generate a per-process key and set `ephemeral: true`.
  - Implement `GetInstance` on `*server`.
  - Build the canonical message (`impressipes-instance-v1` domain string, length-prefixed fields, exactly as in the design).
  - Validate the nonce: absent, or base64url without padding decoding to 32 bytes; otherwise `400`. Answer `400` for an unsupported `schema`.
  - Set `Cache-Control: no-store`. Add no CORS headers.
- [ ] Get the received `Host` into the handler. Extend `sessionMiddleware` in `apps/api/internal/server/server.go`, or add a wrapper next to it (new), that stores `r.Host` in the context the same way the session cookie is passed.
- [ ] Rate limit `GetInstance` per client IP at 30 per minute, using the limiter from `newLimiter()`, and answer `429` with an `Error` body. Verify the limiter's interface supports a new per-IP bucket before deciding whether to extend it.
- [ ] Pass `appOrigin` and `origins` into the server. `apps/api/cmd/api/main.go` already computes `appURL` and the `WEBAUTHN_ORIGINS` list for `server.WithPasskeys`. Add an option (new) so the same values reach `GetInstance` even if passkey setup fails.
- [ ] Log `instance key <first 16 hex of keyId>` on boot. In `main.go` this sits after `database migrated`; in-memory mode logs it as well, with the word `ephemeral`.
- [ ] Tests (see "Test plan"): `apps/api/internal/server/instance_test.go` (new), `apps/api/internal/buildinfo/buildinfo_test.go` (new).

**Dependencies.** Phase 2 spec edit. Phase 0 only for `releasesign`; the server does not depend on the release keys.

**Size.** M.

**Acceptance / how to verify.**

- `mise run test` passes, including the golden-vector test.
- Locally, with `mise run up`, `curl -sS -D - 'http://localhost:8080/api/instance?nonce=<43 chars>'` returns `200`, `application/json`, `cache-control: no-store`, no `access-control-*` headers, and the echoed nonce.
- Restarting the API against the same Postgres gives the same `keyId`. In-memory mode gives a new one each restart, with `ephemeral: true`.
- `docker build --build-arg IMPRESSIPES_COMMIT=$(git rev-parse HEAD) .` produces a server that reports that commit. Without the argument, `commit` is `""`.
- `/healthz` and `/api/healthz` are unchanged.

**Rollback.** Revert the PR. Migration `00009` only adds a table. If it has already run anywhere, leaving the table is harmless; the down migration drops it. Old apps never call the endpoint.

### Phase 2: contract

**Goal.** `getInstance` and `InstanceInfo` are in `libs/api-spec/openapi.yaml`, generated for Go, TypeScript and Swift, and covered by the existing drift checks.

**Tasks**

- [ ] Add `/instance` with `operationId: getInstance`, `security: []`, the `nonce` and `schema` query parameters, and `200`/`400`/`429` responses, exactly as in the design's sketch.
- [ ] Add the `InstanceInfo` schema with the design's required list and fields. `issuedAt` is `integer`, `int64`, not `date-time`.
- [ ] Add `Cache-Control` as a response header in the spec if oapi-codegen's strict response type handles it cleanly. Otherwise set it in the wrapper from Phase 1.
- [ ] Set `info.version` to `0.2.0-dev` here, matching `buildinfo.Version`, so the buildinfo test passes. The release-prep commit sets both to `0.2.0` (see "Release process changes").
- [ ] `mise run codegen`, which runs `libs/api-spec/scripts/codegen` for `go`, `ts` and `swift`. Commit the generated Go code, `apps/web/src/api-gen/schema.gen.ts` and `libs/api-spec/swift/Sources/ApiClient/Generated`.

**Dependencies.** None.

**Size.** S.

**Acceptance.** Both CI jobs pass: "Generated code matches openapi.yaml" (`pnpm nx run api-spec:codegen-check`) and the macOS job running `libs/api-spec/scripts/check`. No CI change is needed; the drift check already exists.

**Rollback.** Revert the spec and generated code together, with Phase 1.

### Phase 3: release manifest verification and publishing

**Goal.** Each release has a signed, cumulative `releases.json` published as a release asset and bundled in the app. CI verifies; it never signs.

**Tasks**

- [ ] Manifest format exactly as in the design: `type: "impressipes-releases"`, `schema: 1`, `sequence`, `signedBy`, and `releases[]` entries with `version`, `commit`, `status` (`ok` or `withdrawn`) and an optional `note`. The file is never re-serialised after signing.
- [ ] Bundled copy: `apps/ios/Shared/Verification/releases.json` and `releases.json.sig` (new). `Shared/` is a synced folder in `apps/ios/project.yml`. Verify that both files are copied into the app and watch bundles as resources, and in particular that a `.sig` extension is treated as a plain resource. If it is not, add an explicit resource entry in `project.yml`.
- [ ] CI check on pull requests: a step in `.github/workflows/ci.yml`, or a new workflow file. It runs `go run ./cmd/releasesign verify` from `apps/api`, using the key named by `signedBy` from `docs/security/release-keys.txt`. Only when the PR changes `releases.json` or `.sig`, it also checks that `sequence` is greater than the copy on the PR's base branch. Skip this comparison on pushes to `main`, where the file would be compared with itself. Fail the build otherwise.
- [ ] `.github/workflows/release-manifest.yml` (new):
  - `workflow_dispatch` with a `tag` input.
  - Checks out `main` and runs the same verify step.
  - Checks that the manifest entry whose `version` matches the tag names the commit the tag points to.
  - Uploads both files to that release, and to the release GitHub marks as latest, with `gh release upload --clobber`, using `GITHUB_TOKEN` with `contents: write`.
  - Verify that `gh` is available on `ubuntu-latest` and that the token permission is sufficient.
  - There are no secrets in this workflow.
- [ ] Document the steps in `docs/security/release-process.md` (new). See "Release process changes".

**Dependencies.** Phase 0 (keys, `releasesign`). Phase 1 must be released as v0.2.0 before the first real manifest exists.

**Size.** M.

**Acceptance.**

- A PR that changes one byte of `releases.json` without re-signing fails CI.
- A PR with a manifest whose `sequence` is not higher than the one on `main` fails CI.
- Running the workflow for `v0.2.0` attaches two assets. `https://github.com/brianbancroft/impressipes/releases/latest/download/releases.json` serves the same bytes as the copy on `main`. Verify GitHub's redirect behaviour for that URL.

**Rollback.** Delete the assets from the release and revert the workflow. The app falls back to the bundled copy. A bad manifest that has already shipped in an app build is superseded by a higher `sequence`; it cannot be recalled.

### Phase 4: iOS verifier

**Goal.** One `ServerVerifier` decides every server, and `Session` can only adopt a server with a verdict.

**Tasks**

- [ ] `apps/ios/Shared/Verification/` (new), compiled into both apps:
  - `ServerOrigin.swift` (new). Normalises the origin: lowercase scheme and host, keep a non-default port, drop path, query and fragment.
  - `CanonicalMessage.swift` (new). Builds the v1 signed bytes from decoded fields.
  - `ReleaseKeys.swift` (new). Compiled-in public keys for `release-2025a` and `release-2025b`.
  - `ReleaseManifest.swift` (new). Loads the bundled and any refreshed copy, verifies each against the key named in `signedBy`, rejects a wrong `type` or an unknown key, keeps the highest valid `sequence`, and classifies `version` and `commit`.
  - `PinStore.swift` (new). Handles the `pin:<origin>` and `accept:<origin>` Keychain accounts through the existing `Keychain` helper, stored as small JSON strings, and the `verdict:<origin>` key in `UserDefaults`.
  - `ServerVerifier.swift` (new):
    - Own `URLSession` from `URLSessionConfiguration.ephemeral`, with `httpCookieStorage = nil`, `httpShouldSetCookies = false`, and a delegate that refuses redirects (except reporting a same-host http→https 301/308 so the UI can offer it).
    - No `SessionMiddleware`, no `TokenBox`.
    - Implements every row of the design's failure-mode table, the 16 KiB cap, the 10 s onboarding timeout with no automatic retry, and the 5 s launch timeout with one retry after 2 s on `URLError`.

  ```swift
  // sketch
  struct ServerVerifier {
      enum State { case verified, unrecognisedBuild, unverified, changed, unreachable }
      struct Verdict { let origin: ServerOrigin; let state: State; let reason: Reason?
                       let version: String?; let commit: String?; let keyId: String?; let checkedAt: Date }
      func verify(_ origin: ServerOrigin, purpose: Purpose) async -> Verdict
  }
  ```

  Only the verifier can construct a `Verdict` (fileprivate initialiser).
- [ ] `apps/ios/Impressipies/App/Session.swift`:
  - Make `setServer(_:)` private.
  - Add `adopt(origin:verdict:)` (new), the only public way to change server. It writes the pin or acceptance per the design's transitions table, saves `server`, rebuilds `api` and calls `shareWithWatch()`. The existing private `adopt(_:token:)` keeps its name; the two are distinct overloads, but consider renaming the old one to `adoptSession` for readability.
  - Rewrite `connect(to:)` to call the verifier. It must no longer build a candidate client from `makeAPI(server:box:)`. `/api/auth/config` is fetched only after adoption.
  - In `restore()`, run the launch check before `api.me()`. Add a "verified this launch" flag (new), set on `verified`, on `unrecognisedBuild`, on an accepted `unverified` that is still `unverified`, and, for an existing signed-in install on its first post-upgrade check, on `unverified` with the non-blocking banner (decision 6). Never set on `changed`.
  - In `open(_:)`, remove `link.server == APIConfig.defaultServer`. A link for another origin shows the switch confirmation, signs out, verifies, and only then calls `api.verify(linkToken:)`.
  - In `init`, the legacy branch (`server == nil` with a token) does not send the token. It schedules a verifier run against `APIConfig.defaultServer`, treated as a later-launch check.
  - Gate `imageData(_:)` and `startEvents()` on the flag.
  - Re-check on foreground if the last successful check is older than 30 minutes.
- [ ] `apps/ios/Shared/API/Transport.swift`: give `SessionMiddleware` a `gate: @Sendable () -> Bool` (new). When the gate is closed, it throws a `URLError` before sending, so `APIError.isUnreachable` treats the request as offline. Verify that `OfflineStore` queues on that error rather than dropping. The watch passes a gate too (Phase 6).
- [ ] `apps/ios/Impressipies/App/SignInView.swift`, `JoinView.check()`: derive the origin as now. Wrap the `localhost:4200` → `:8080` rewrite in `#if DEBUG`. Show the switch confirmation if the origin differs from a signed-in server. Verify and show the verdict before `session.api.invite(token:)`.
- [ ] `apps/ios/Impressipies/Settings/SettingsView.swift`: after the confirmation dialog, call `session.signOut()`, then verify, show the verdict, and adopt. The direct `session.setServer(url)` call goes away.
- [ ] Optional refresh behind the "Check for release list updates" toggle, stored in `UserDefaults` (new key). It writes `Verification/releases.json` in the app container only after the signature verifies.

**Dependencies.** Phase 2 (generated `InstanceInfo`), Phase 3 (a bundled manifest; a test manifest signed with a throwaway key is enough during development), golden vectors from Phase 1.

**Size.** L.

**Acceptance.**

- Every row of the failure-mode table has a passing harness test.
- `grep` finds no call to `setServer` outside `Session`.
- In a debugging proxy, no request to a candidate origin carries a `Cookie` header or `X-Impressipies-Client` before adoption, and the first request to a new origin is `GET /api/instance`.
- With airplane mode on, a signed-in person still sees cached content and queued check-offs.

**Rollback.** Revert the app PR. The server endpoint stays and is harmless. Pins already written stay in the Keychain under new account names that nothing else reads.

### Phase 5: iOS UI states and copy

**Goal.** Each state has the design's screen, buttons, accessibility label and host display.

**Tasks**

- [ ] `apps/ios/Impressipies/App/VerificationView.swift` (new). One view per state and reason, using the design's titles, bodies, buttons and accessibility labels word for word.
  - The host is shown in large type, never truncated; it wraps.
  - `unverified` has "Go back and fix the URL" as the primary button and "Proceed anyway" as a text button, with a plain-words details line.
  - Add the "not encrypted" line for local http.
- [ ] `apps/ios/Impressipies/App/CompareKeysView.swift` (new). Shows the old and new fingerprints in groups of four hex characters, "Trust new key" behind a deliberate second tap, and Cancel.
- [ ] `apps/ios/Impressipies/App/ServerSetupView.swift`: present `VerificationView` after `connect`. Add the line "Your recipes and lists go to this server. Whoever runs it can see them." under the address field. Keep the existing intro sentence.
- [ ] `SettingsView`: a status row under "Server" in the "Sync" section, with the detail text from the design. Replace the switch dialog title and message with the design's copy. Add the release-list toggle with its explanatory sentence. Leave the existing footer.
- [ ] Banners (new): `unverified` for an existing signed-in install, `verified` → `unrecognisedBuild` on the same key, and `withdrawn`.
- [ ] `changed` while signed in covers the main interface until the person chooses.
- [ ] `#Preview` for every state and reason, including a long host, the largest Dynamic Type size, dark mode and local http.

**Dependencies.** Phase 4.

**Size.** M.

**Acceptance.** Previews render for each state. VoiceOver reads the design's labels. A copy review finds no "secure", "guaranteed", "trusted" or "verified safe".

**Rollback.** Revert with Phase 4. The UI has no persistent state of its own.

### Phase 6: watch

**Goal.** The watch uses only servers the phone has decided on, and notices a key change on its own.

**Tasks**

- [ ] `apps/ios/Shared/API/WatchContext.swift`: add `verdict`, `instanceKeyId` and `checkedAt`. The `verdict` values are `verified`, `unrecognisedBuild` and `acceptedUnverified`.
- [ ] `apps/ios/Impressipies/App/WatchLink.swift`: extend `share(server:token:)` to take the verdict fields (new parameters). `Session.shareWithWatch()` passes them and sends nothing for a server without an adopted verdict.
- [ ] `apps/ios/ImpressipiesWatch/WatchSession.swift`:
  - `PhoneLink.deliver` passes the whole context, or a small struct (new), instead of two strings.
  - `apply` refuses a server without a verdict. In that case state stays `.waiting` and the watch sends nothing.
  - The verdict and `instanceKeyId` are stored under the same storage keys as on the phone.
  - In `init`, a stored token without a stored verdict is not used. Note that the `APIConfig.defaultServer` fallback stays, but nothing is sent to it without a verdict.
  - Add a wake check when `instanceKeyId` is non-empty: at most every 30 minutes, using `ServerVerifier` from `Shared/`. A different key closes the `SessionMiddleware` gate and shows the design's watch copy. Unreachable leaves the watch working offline, as now.
  - The `#if DEBUG` `-debugServer`/`-debugToken` path stays as it is (out of scope). It must bypass the new gate only in DEBUG.
- [ ] Watch copy, verbatim from the design: "Open Impressipes on your iPhone" and "Open Impressipes on your iPhone. The server has changed." `apps/ios/README.md` currently says "Sign in on your iPhone"; update one or the other so the README and the app agree (Phase 8).
- [ ] Put the decision logic in a pure type in `Shared/Verification/WatchGate.swift` (new), so it can be tested from `ImpressipiesTests`. There is no watch test target in `project.yml`.

**Dependencies.** Phase 4.

**Size.** M.

**Acceptance.**

- A paired simulator pair shows the watch waiting until the phone adopts a server.
- A context with no `verdict` key leaves the watch waiting.
- Swapping the server's key, by pointing it at a fresh database locally, shows the changed copy on the next wake check after 30 minutes. A debug-only override of the interval is acceptable for testing.

**Rollback.** Revert together with the phone change. Old phones talking to a new watch leave it waiting; that is intended.

### Phase 7 (optional): web fingerprint on App setup

**Goal.** A person setting up a phone can compare the key fingerprint the phone shows with what the web app shows.

This is marked optional. The design's default for open question 10 is to add it. It is not on the critical path, because the boot log line already gives operators the fingerprint.

**Tasks**

- [ ] On the web App setup page, and the web Settings if it has a server section, show "Instance key" as the first 16 hex characters of `keyId`, grouped in fours as on the phone. Fetch it same-origin from `/api/instance` using the generated types in `apps/web/src/api-gen/schema.gen.ts`. The page's file path is not in the excerpts; verify it in `apps/web`.
- [ ] Add a short sentence: "The iPhone app shows this key when it connects. If they differ, don't sign in."
- [ ] Defer putting `keyId` into the QR payload. Old apps pass the scanned URL straight to `session.connect(to:)`, and `APIConfig.apiRoot(for:)` appends `api` to it, so extra query items may produce broken request URLs on old builds (verify). Revisit once Phase 4 apps are the norm.

**Dependencies.** Phases 1 and 2.

**Size.** S.

**Acceptance.** The fingerprint on the web page matches the boot log line and the phone's Settings detail.

**Rollback.** Revert the web change. Nothing depends on it.

### Phase 8: docs and copy updates

**Goal.** Every place that describes privacy or setup matches the design's "What we can say" list. See "Docs to update" for the list of files.

**Dependencies.** Phase 5 copy is final.

**Size.** S.

**Acceptance.** A search across `README.md`, `docs/`, `apps/ios/README.md` and any App Store drafts finds no "privacy guaranteed", "guaranteed private", "end-to-end encrypted", "trusted server" or unqualified "secure".

**Rollback.** Revert the docs commit.

### Phase 9: rollout

**Goal.** Ship the server first, give self-hosters a release to upgrade to, then ship the app check. See "Rollout and compatibility".

**Tasks**

- [ ] Release v0.2.0 (server, Phases 1 and 2) with release notes that announce the coming app check and ask operators to upgrade.
- [ ] Publish the first manifest (Phase 3).
- [ ] Wait for at least one release cycle before the app check ships.
- [ ] Ship the app (Phases 4 to 6) built from a commit after the manifest is on `main`.
- [ ] Ship Phase 8 docs in the same release as the app.

**Dependencies.** All earlier phases.

**Size.** S of work, but calendar time.

**Acceptance.** See the manual checklist.

**Rollback.** See each phase. The server endpoint can stay even if the app check is pulled.

## Test plan

### Go unit tests

In `apps/api/internal/server/instance_test.go` (new):

- **Canonical bytes.** Building `msg` from the golden-vector fields gives the exact hex in the vector. One case each for: empty nonce, empty `commit`, empty `imageDigest`, `ephemeral` true and false, zero, one and three `origins`, and a non-ASCII host.
- **Signature.** The handler's response verifies with `ed25519.Verify` over the rebuilt `msg`. `keyId` equals the lowercase hex SHA-256 of the public key.
- **Nonce binding.**
  - The echoed nonce equals the request nonce.
  - A response signed for nonce A fails verification when rebuilt with nonce B.
  - A 42-character nonce, a padded nonce, or one with `+` or `/` gets `400`.
  - A missing nonce signs an empty nonce.
- **Host binding.** The signed `host` equals the request's `Host`, and changing it fails verification.
- **Schema.** `schema=1` answers `1`. `schema=2` answers `400`.
- **Headers.** `Cache-Control: no-store` is present. There are no `Access-Control-*` headers.
- **Rate limit.** The 31st request in a minute from one IP gets `429` with an `Error` body.
- **Key persistence.** With a test Postgres, if the existing tests use one (verify), two concurrent loaders produce one row and the same key. Without a pool, `ephemeral` is true and the key differs per server instance.
- **Commit filter.** Non-40-hex values of `buildinfo.Commit` are reported as `""`.

In `apps/api/internal/buildinfo/buildinfo_test.go` (new): `Version` equals `info.version` in `libs/api-spec/openapi.yaml`.

In `apps/api/cmd/releasesign` (new): round trip, tamper detection, and verification of the committed bundled manifest against `docs/security/release-keys.txt`.

All of these run in the existing `check` job through `mise run test`.

### Golden test vectors shared between Go and Swift

- `testdata/verification/instance-v1.json` (new): a fixed seed, the fields, the expected `msg` hex, the public key, `keyId` and the signature. Ed25519 signing with a fixed seed is deterministic in Go, so the vector is stable.
- `testdata/verification/manifest-v1.json`, `.sig` and a test public key (new). Include negative cases: wrong `type`, unknown `signedBy`, a flipped byte, a lower `sequence`.
- The Go test regenerates the vectors only with an explicit `-update` flag. CI runs without it, so any change shows as a test failure.
- The Swift side, `apps/ios/ImpressipiesTests/VerificationVectorTests.swift` (new), rebuilds `msg` byte for byte and verifies the Go signature with CryptoKit's `Curve25519.Signing.PublicKey`. The vector files are added as test resources in `apps/ios/project.yml`. This confirms CryptoKit verifies Go's signatures rather than assuming it.

### Fake-server harness for the Swift verifier

`apps/ios/ImpressipiesTests/FakeInstanceServer.swift` (new) is a `URLProtocol` subclass. It is injected into the verifier's ephemeral configuration through `protocolClasses`, so it touches no other session.

It signs dynamically with a CryptoKit key, so fresh nonces work. CryptoKit signatures are randomised but valid Ed25519, and cross-implementation agreement is covered by the golden vectors.

`ServerVerifierTests.swift` (new) has one test per row of the design's failure-mode table, plus:

- `200` with `index.html` and `text/html`, which must give `unverified` (`noEndpoint`) and `changed` when pinned.
- A body over 16 KiB.
- A 302 to another host, and a 301 from http to https on the same host.
- `ephemeral: true`, which must give `devServer` and never write a pin.
- Each manifest classification: `ok`, empty commit, `withdrawn`, `newerThanApp`, `notARelease`, `commitMismatch`.
- A response `schema` that differs from the requested one.
- An unknown unsigned extra field, which must not change the verdict.
- Pin match, pin mismatch (`keyChanged`), and an accepted `unverified` origin that later presents a valid key (pinned, shown once).
- An assertion that no request reaching the fake carries a `Cookie` header or `X-Impressipies-Client`.

`SessionGateTests.swift` (new) covers the following:

- `restore()` does not call `me` before the verdict.
- The middleware gate throws an unreachable error while closed.
- `open(_:)` with a link to another origin sends no link token before a verdict.

### UI tests and previews

- A `#Preview` for every state and reason in `VerificationView` and `CompareKeysView`, in light and dark mode, at the largest accessibility text size, with a 60-character host, and with the local-http line.
- There is no UI test target in `project.yml`. Adding one is optional (new); the previews plus the manual checklist are the baseline.
- Accessibility labels are asserted in unit tests against the view model strings, so they cannot drift from the design.

### Watch tests

`WatchGateTests.swift` (new) in `ImpressipiesTests`, exercising `Shared/Verification/WatchGate.swift`:

- A context without `verdict` is refused.
- Each verdict value is accepted.
- A matching `instanceKeyId` continues and a different one stops.
- An empty `instanceKeyId` skips the wake check.
- The 30-minute interval is respected.

### CI

iOS unit tests are not run in CI today; the only macOS job is the Swift codegen check. Optionally add a job running `nx test ios` on `macos-15` (new). Verify which simulators that runner offers, because the README's example destination is "iPhone 17". Until then, Brian runs `nx test ios` locally before each app release.

### Manual checklist

Run locally against `mise run up`, and against a local `docker build` with and without `--build-arg IMPRESSIPES_COMMIT`:

- [ ] Fresh install, type the local address: the expected state appears and the host is shown in full.
- [ ] Debug "Use local dev (localhost:8080)" in in-memory mode, with `APP_URL=http://localhost:8080`: `devServer`, and no pin is written. With the default `APP_URL` (`http://localhost:4200`), expect `unverified` (`originMismatch`) unless the design exempts ephemeral servers.
- [ ] Postgres-backed local server: verified or `unrecognisedBuild`, with the "not encrypted" line.
- [ ] Recreate the database volume, so the key changes: `changed` on the next launch. Compare keys against the boot log line. Trust new key needs two taps.
- [ ] Stop the API: `unreachable`. Cached lists still show and check-offs queue.
- [ ] A v0.1.0 build: `unverified`, with the copy mentioning older versions.
- [ ] Paste an invite link for another origin while signed in: the switch dialog appears, then the verdict, then the invite screen.
- [ ] Tap an emailed link for another origin: the same order. No link token appears in the target's access log before `/api/instance`.
- [ ] Settings QR switch: the same order.
- [ ] Watch: waits until the phone adopts a server, then works. After the key change above, shows the changed copy.
- [ ] Release-list toggle off: a proxy log shows no requests to GitHub.

## Rollout and compatibility

| Phone app | Server | Result |
| --- | --- | --- |
| Current (no verifier) | v0.1.0 | Unchanged. |
| Current | v0.2.0+ | Unchanged. The app never calls `/api/instance`, and `/api/auth/config` is untouched. |
| New | v0.1.0 | `unverified` (`noEndpoint`). New onboarding shows the warning with "may be running an older version". Existing signed-in installs get the non-blocking banner and stay signed in (decision 6). |
| New | v0.2.0+ release | `verified`, or `newerThanApp` if the server is newer than the app's manifest. |
| New | main-branch or fork build | `unrecognisedBuild` (`notARelease` or `commitMismatch`). |
| New | in-memory dev | `unrecognisedBuild` (`devServer`), never pinned. |

**Phone and watch.** The watch app is embedded in the iPhone app (`ImpressipiesWatch` with `embed: true`), so the two usually update together. If a new watch build receives a context from an old phone build, it stays on "Open Impressipes on your iPhone". The design treats that as the right failure.

**One-time check for existing signed-in installs.** On the first launch after updating, the app has a token and a `server` but no pin. It runs the launch check before `restore()`:

- A valid key is pinned silently, together with its verdict.
- `unverified` sets an acceptance-free banner state, so the app keeps working, and the Settings row reads "Not verified".
- `unreachable` keeps the cached content and retries.
- `changed` cannot occur on this run, because there is no pin yet.

**Legacy default.** An install with a token but no `server` verifies `APIConfig.defaultServer` before the token is sent. If the verdict is `unverified`, the person sees the onboarding-style screen rather than having their token sent silently.

**Staging.** Test locally first (`mise run up`, local Docker builds). The existing Coolify application (`impressipes` on `coolify_2`) picks up the server change only through the normal path: merge to `main`, then `mise run deploy`. After that deploy, the read-only checks are a `curl` of `/api/instance` and reading the boot log for the `instance key` line. This plan does not run anything against that instance now.

`docs/deploy.md` notes that `mise run deploy` pushes the current branch. Deploy from `main` only for this work. A separate staging application in Coolify would be new infrastructure; it is not assumed here.

## Release process changes

### Key generation and custody ceremony (once)

1. Check out the repo on a machine Brian controls, with networking off for the generation step if practical.
2. Run `releasesign keygen -name release-2025a` and `-name release-2025b`.
3. Store the `release-2025a` seed in Brian's password manager.
4. Write the `release-2025b` seed to two offline media, stored apart. Read each back once with `releasesign sign` and `verify` on a scratch file, then store them.
5. Securely delete the seed files from disk. `keygen` must write seeds outside the repository checkout, and `git status` must show no seed files before anything is committed.
6. Commit both public keys to `docs/security/release-keys.txt` (new) and `apps/ios/Shared/Verification/ReleaseKeys.swift` (new) in one PR. Record the date and who was present (likely just Brian) in `docs/security/release-process.md` (new).

No private key is added to GitHub secrets.

### Each release

1. In a release-prep PR:
   - Set `buildinfo.Version` to the release version, for example `0.2.0`.
   - Set `info.version` in `libs/api-spec/openapi.yaml` to the same value.
   - Run `mise run codegen`, because `info.version` is in the generated output (verify).
   - Merge.
2. Tag that merge commit, for example `v0.2.0`, and create the GitHub release.
3. Locally, edit `releases.json`:
   - Append the new entry with the tag's 40-character commit and `status: ok`.
   - Change any statuses that need changing.
   - Increment `sequence` and set `signedBy`.
   - Run `releasesign sign`.
4. Open a PR to `main` that does three things: replaces `apps/ios/Shared/Verification/releases.json` and `.sig`, sets `buildinfo.Version` to the next `-dev` version (for example `0.3.0-dev`), and sets `info.version` to match. CI verifies the signature and sequence.
5. After merge, dispatch `release-manifest.yml` with the tag to attach both files to the release.
6. Cut any App Store build from a commit at or after step 4, so the app knows its own release.

### Commit argument for self-hosters

Coolify may expose the source commit to builds (`SOURCE_COMMIT` is the commonly cited name). Verify the name, whether it reaches Docker as a build argument, and whether it must be enabled per application. Only after that should `docs/deploy.md` tell operators to map it to `IMPRESSIPES_COMMIT`. Without it, servers report an empty commit and the app still shows `verified` with "commit not reported".

### Rotation

- **Routine.** An app release adds the next public key to `ReleaseKeys.swift` and `release-keys.txt` and keeps the current one. A later manifest is signed with the new key. The oldest key is removed in a later app release.
- **Compromise.**
  1. Sign a new manifest, with a higher `sequence`, using `release-2025b`.
  2. Ship an app update that removes `release-2025a`.
  3. Say so in the release notes.
  4. Generate a new sealed spare in a fresh ceremony.

  Until people update, older apps accept manifests forged with the old key. Self-built apps stay exposed until their builders rebuild. State both points in the notes.

### First release (v0.2.0)

- The server ships with `/api/instance`. `ReleaseKeys.swift` may or may not be in the tagged commit; the server does not need it.
- Manifest `sequence: 1`, `signedBy: release-2025a`, with entries `0.1.0` (`withdrawn`, "No instance endpoint.") and `0.2.0` (`ok`).
- The app check ships in a later app build made from `main` after the manifest commit.

## Docs to update

| File | Change |
| --- | --- |
| `README.md` | Add a short "Privacy" section after "Platforms", using the design's "What we can say" list and linking to `docs/security/server-verification.md`. Add the security docs to "More docs". |
| `docs/deploy.md` | Add `/api/instance` to the paths description (it is under `/api/*`). Add a "Server verification" section covering: the `instance key` boot line, what to tell members who see "identity key has changed", the fact that the seed lives in Postgres so backups must be protected, the requirement that `APP_URL` be the real public origin (it defaults to `http://localhost:4200`, which makes every client see `originMismatch`), the `Host` pass-through requirement for Traefik and Cloudflare Tunnel (verify both), and the optional commit build argument (verify Coolify's variable). Add the `00009` migration to any list of migrations, if one exists. |
| `apps/ios/README.md` | Joining step 2: the link's origin is checked before the invite is used, and the `localhost:4200` rewrite applies in Debug builds only. Watch section: reconcile "Sign in on your iPhone" with the new watch copy. Add a "Server verification" subsection pointing to `Shared/Verification/` and the golden vectors. |
| `docs/app-store/` | Verify whether drafts exist; they come from a separate in-flight effort. If they do, use the design's listing sentence, remove any "privacy guaranteed" or "secure" wording, and add the App Privacy note about `impressipes.bancroft.io` and the GitHub refresh. |
| Landing page privacy FAQ | Its location is not in the repo excerpts; verify. Use the design's draft FAQ, and pair "Free, open source, and yours" with the design's sentence. |
| `apps/ios/Shared/PrivacyInfo.xcprivacy` | No change expected. Re-check against Apple's current definitions before any App Store submission (verify). |
| `docs/security/release-process.md`, `docs/security/release-keys.txt` | New; see Phase 0 and "Release process changes". |

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Go and Swift disagree on canonical bytes | Golden vectors are mandatory, and the Swift test fails on any byte difference. No JSON re-serialisation anywhere. |
| Warning fatigue from v0.1.0 servers | Server release first, then a gap of at least one release cycle. "Go back" is the default button. Acceptance is remembered per origin. The `unverified` copy mentions older versions. |
| Green state read as "safe" | Copy names a release and an address and mentions the operator. A Phase 8 search for banned phrases. |
| Proxies rewriting `Host` give everyone `hostMismatch` | Verify Traefik and Cloudflare Tunnel behaviour. Document it in `docs/deploy.md`. The details line names the reason. |
| Gating in `SessionMiddleware` signs people out or drops queued check-offs | The gate throws an unreachable error, not a `401`. Test that `OfflineStore` queues on it (verify). |
| App Store build from the tagged commit shows its own release as `newerThanApp` | The release process cuts app builds after the manifest commit. |
| Synced folder does not bundle `.sig` | Verify in Phase 3; fall back to an explicit resource in `project.yml`. |
| Release key loss | The sealed second key is on two media. Rotation is documented. |
| Release key compromise | Rotation, plus release notes that state the window for un-updated and self-built apps. |
| Keychain items survive or vanish across reinstall unpredictably | Loss only causes a repeat of first contact, never a false `verified` (verify current iOS behaviour for the docs). |
| Phisher runs a genuine release at a lookalike host | Not mitigated by these checks. Large host display and copy. Phase 7 fingerprint comparison helps careful people. |
| Hostile genuine server relays passkey or Apple sign-in material | Out of this plan. Schedule the `rpId` check and the origin-bound Apple nonce as separate work items soon after Phase 4. |
| Scope too large for one person | Phases are independently revertable. Phase 7 is optional. The server phases deliver value (the boot fingerprint) before the app ships. |

## Suggested order and rough timeline

Rough guide for one person working part-time. Calendar time depends on how quickly self-hosters upgrade.

| Order | Phases | Rough effort | Notes |
| --- | --- | --- | --- |
| 1 | 0 | 1 to 2 evenings | Decisions, `releasesign`, ceremony. |
| 2 | 2 then 1 (one PR) | 1 to 2 weeks | Spec, codegen, handler, migration `00009`, buildinfo, Dockerfile, golden vectors. |
| 3 | 3, then release v0.2.0 | 3 to 5 evenings | Workflow, first manifest, release notes announcing the app check. |
| 4 | 8 (server half) | 1 evening | `docs/deploy.md` section and README "Privacy", so operators know what the log line means. |
| 5 | Gap | At least one release cycle | Lets self-hosters upgrade before apps warn. Work on Phase 4 in the meantime. |
| 6 | 4 | 2 to 3 weeks | The largest phase. Fake-server harness first, then `Session` changes. |
| 7 | 5 | 1 week | Views, previews, copy review. |
| 8 | 6 | 3 to 5 evenings | Watch gate and context keys. |
| 9 | 8 (app half), 9 | 1 week | App docs, App Store drafts if present, landing page FAQ, manual checklist, app release. |
| 10 | 7 (optional) | 2 to 3 evenings | Web fingerprint on App setup, any time after step 3. |

The total is roughly two to three months of part-time work, most of it in Phases 4 and 5.
