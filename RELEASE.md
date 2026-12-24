# openadr-interop Releases

## How a release is made

1. `make ci` on the commit to release.
2. Update `interop_version` in `versions.yaml`, the `version` constant of the conformance suite, the status line and release link of README.md, the heading in PLAN.md, and the notes below under a heading `## vX.Y.Z` with a `**Date:**` line. `make validate` (`scripts/check-versions.sh`, `scripts/release-notes.sh`) fails when any of these names another version, when RELEASE.md has no notes for `interop_version`, or when the contract version of `versions.yaml` and docs/CONTAINER_CONTRACT.md differ.
3. Run the `Release` workflow on `main` from the Actions tab and pick the bump (`patch` by default, `minor` or `major`) that gives `vX.Y.Z`, or push the tag `vX.Y.Z` yourself. The release workflow runs one job on an amd64 runner and one on an arm64 runner: each validates (including the notes of the tag), builds every image natively with `ADAPTER_VERSION` set to the tag, runs the smoke test, the cross-stack self-test and the conformance suite on those images and pushes exactly them to GHCR as `<image>:vX.Y.Z-amd64` and `-arm64`. A last job joins the two into the multi-arch `<image>:vX.Y.Z` and creates the GitHub release with `manifest.json` (upstream pins and the digests of the multi-arch images) and `checksums.txt`.
4. Consumers pin the digests from `manifest.json`.

The notes are the body of the GitHub release, followed by the image digests:
everything after the heading `## vX.Y.Z` up to the next line that is exactly
`---` (`scripts/release-notes.sh vX.Y.Z` prints it). This is the format of
every otfabric repository and the rule of the shared release workflow, so:
one section per version, newest first, each ending with a `---` line, and no
`---` line inside a section.

Tags are immutable. A fix is a new version.

The `openadr-interop-otfabric` image is not part of these releases. It has its own
manual workflow and no releases (`own/go-openadr/README.md`).

| What changed | Version |
|--------------|---------|
| Contract or fixture format changed incompatibly | major |
| New operation, behaviour, fixture, adapter, scenario or document field | minor |
| Upstream pin, base image or bug fix with unchanged contract | patch |

## Upstream releases

The `Upstream` workflow (`.github/workflows/upstream.yml`) runs daily and on demand. For each adapter it looks up the latest stable upstream release (`scripts/latest-upstream.py`: the git tags of OpenLEADR, of v0.1.x only for `openleadr301`, PyPI for the ElaadNL client). Where the pin is behind, it builds a candidate image on that release and runs the smoke test, the cross-stack self-test against the other stacks at their pins and, for a server, the conformance suite (once per pin and release; later runs reuse that result). It also checks the digest of every pinned base image. The result is a pin-versus-latest table in the job summary and the tracking issue "Upstream releases: pins behind the latest", which is closed once every pin is the latest release again. The pins themselves are never changed by a workflow: [CONTRIBUTING.md](CONTRIBUTING.md#moving-an-upstream-pin) says how to move one.

---

## v0.8.9

**Date:** 2026-12-24
**Previous release:** v0.8.8

### Changed

- **`openleadr`**: OpenLEADR v0.2.9, commit `fa4edac6` (was v0.2.8). Conformance is unchanged: 21 of 24 scenarios pass, with the same 3 known findings, and `conformance/known/openleadr.tsv` is of v0.2.9 with its permalinks at the commit of that release. The adapter does not use the reports over MQTT that the release adds.
- **Base image:** `debian:trixie-slim` at `sha256:faa19aad47c2` (`cbsigma`, `own/go-openadr`).
- `own/go-openadr` requires go-openadr v0.17.0 (was v0.16.1). From go-openadr's RELEASE.md: each client has a share of the store calls and webhook requests that were given up on and still run. The own adapter's store and HTTP client end with their context, so its answers do not change.
- The `openadr-interop-otfabric` image is published by its own manual workflow from the latest go-openadr release, outside this release.
- `scripts/smoke.sh`, `scripts/interop.sh`: three searches of container output no longer depend on when `grep -q` closes the pipe.

The container contract (1.5), the fixtures and the other upstream pins (OpenLEADR v0.1.4, ElaadNL openadr3-client 2.4.2, cB-Sigma openadr v0.2.1) do not change.

---

## v0.8.8

**Date:** 2026-12-14
**Previous release:** v0.8.7

### Changed

- `own/go-openadr` requires go-openadr v0.16.1 (was v0.14.0). What changes underneath, from go-openadr's RELEASE.md:
  - v0.15.0 adds a token source for the MQTT broker's login (`mqtt.Broker.Tokens`) and `Token` on the VEN and Business Logic clients. The own adapter uses neither.
  - v0.16.0 (engineering policy 1.11, OBS-R03) gives security reports a goroutine and a queue of their own, apart from the log entries, and reports `server.Config.OnAuthorization` decisions about notifications after the decision. The own adapter sets no `Metrics` and no `OnAuthorization`, so its VTN, client and webhook listener answer as before.
  - v0.16.1 changes only go-openadr's interop suite.
- The `openadr-interop-otfabric` image is published by its own manual workflow from the latest go-openadr release, outside this release.

### Verification

- `go test -race` of `own/go-openadr` passes on go-openadr v0.16.1.
- `make -f own/go-openadr/Makefile image smoke interop` with go-openadr v0.16.1 against the v0.8.7 references (linux/arm64 containers on macOS): smoke 60 passed, 0 failed; interop 291 passed, 0 failed, 47 skipped (capability not declared).

The images are those of v0.8.7 under the new version: the adapters, the upstream pins (OpenLEADR v0.2.8 and v0.1.4, ElaadNL openadr3-client 2.4.2, cB-Sigma openadr v0.2.1), the base images, the container contract (1.5) and the fixtures do not change.

---

## v0.8.7

**Date:** 2026-12-06
**Previous release:** v0.8.6

### Changed

- `own/go-openadr` requires go-openadr v0.14.0 (was v0.13.0). What the own adapter's VTN does differently, from go-openadr's RELEASE.md (v0.14.0):
  - The token validation of a request is decided within 10 seconds, or the request is answered 503. The adapter's in-process issuer decides long before.
  - The callbacks of a subscription with webhooks are checked within 10 seconds together. A subscription whose callbacks have not all answered by then is answered 503 and not stored.
- The `openadr-interop-otfabric` image is published by its own manual workflow from the latest go-openadr release, outside this release.

The images are those of v0.8.6 under the new version: the adapters, the upstream pins (OpenLEADR v0.2.8 and v0.1.4, ElaadNL openadr3-client 2.4.2, cB-Sigma openadr v0.2.1), the base images, the container contract (1.5) and the fixtures do not change.

---

## v0.8.6

**Date:** 2026-12-05
**Previous release:** v0.8.5

### Security

- `own/go-openadr` requires go-openadr v0.13.0 (was v0.10.0). go-openadr v0.12.0 fixes three advisories in the VTN that the own adapter runs:
  - [GHSA-2p4m-p7q3-4g39](https://github.com/otfabric/go-openadr/security/advisories/GHSA-2p4m-p7q3-4g39) (medium): one client can stop or delay notifications to every other subscriber.
  - [GHSA-6m3c-jfhw-4c76](https://github.com/otfabric/go-openadr/security/advisories/GHSA-6m3c-jfhw-4c76) (medium): a store write that takes time holds other clients' writes.
  - [GHSA-mpr2-823x-gh7w](https://github.com/otfabric/go-openadr/security/advisories/GHSA-mpr2-823x-gh7w) (low): notifications of two writes to one object can reach subscribers in reverse order.

### Changed

- What the own adapter's VTN does differently, from go-openadr's RELEASE.md:
  - v0.11.0: a write reserves only what it reads and writes, instead of one server-wide lock.
  - v0.12.0: a write waits for another write of the same object for at most 5 seconds, then is answered 503; at most 16 wait for one object. A write whose store has not answered within 10 seconds is answered 504 and may still take effect. A write is answered before its notifications are sent; they follow in the order of the writes of each object. `Close` is bounded.
  - v0.13.0: the webhook sender runs 8 workers by default, where it ran 4. The own adapter does not set `Workers`, so it has 8.
- The `openadr-interop-otfabric` image is published by its own manual workflow from the latest go-openadr release, outside this release.

The images are those of v0.8.5 under the new version: the adapters, the upstream pins (OpenLEADR v0.2.8 and v0.1.4, ElaadNL openadr3-client 2.4.2, cB-Sigma openadr v0.2.1), the base images, the container contract (1.5) and the fixtures do not change.

---

## v0.8.5

**Date:** 2026-12-04
**Previous release:** v0.8.4

### Changed

- **The conformance suite on Go 1.26:** `conformance/go.mod` declares `go 1.26.0` (was `go 1.25.0`), the organisation's minimum since otfabric/engineering policy 1.9. Consumers that build or run the suite of this release with `go-version-file` get Go 1.26. A build no longer carries the Go 1.25 compatibility defaults of `GODEBUG`, so its HTTP client runs with the Go 1.26 defaults: TLS also offers the hybrid key exchanges SecP256r1MLKEM768 and SecP384r1MLKEM1024 (`tlssecpmlkem`). The suite's own tests pass; its scenarios and verdicts do not change.
- The engineering policy pin moves to otfabric/engineering policy 1.9.

The images are those of v0.8.4 under the new version: the adapters, the upstream pins (OpenLEADR v0.2.8 and v0.1.4, ElaadNL openadr3-client 2.4.2, cB-Sigma openadr v0.2.1), the base images, the container contract (1.5) and the fixtures do not change.

---

## v0.8.4

**Date:** 2026-11-30
**Previous release:** v0.8.3

### Changed

- `own/go-openadr` requires go-openadr v0.10.0 (was v0.9.0). v0.9.1 makes `Duration.TimeDuration` exact past 2^53 ns. v0.10.0 (engineering policy 1.7) adds an `Authorizer`, decision facts and request reports to the VTN, `Authorize` to the webhook handler and `OnToken` to the token issuer; the own adapter sets none of them, so its VTN, client and webhook listener allow and answer as before. A token its `Validator` accepts after the client went away is now answered 503 with no effect. The `openadr-interop-otfabric` image is published by its own manual workflow from the latest go-openadr release, outside this release.

The images are those of v0.8.3 under the new version: the adapters, the upstream pins (OpenLEADR v0.2.8 and v0.1.4, ElaadNL openadr3-client 2.4.2, cB-Sigma openadr v0.2.1), the base images, the container contract (1.5) and the fixtures do not change.

---

## v0.8.3

**Date:** 2026-11-15
**Previous release:** v0.8.2

### Fixed

- `versions.yaml` says `status: published` for `cbsigma`, whose image `ghcr.io/otfabric/openadr-interop-cbsigma` every release since v0.8.0 publishes, as it does for the other three adapters. SECURITY.md names cB-Sigma openadr among the bundled implementations whose security reports go upstream.

### Changed

- `scripts/check-versions.sh` (`make validate`, CI and the release workflow) also checks:
  - the base-image digests of the own-stack Dockerfile (`own/*/Dockerfile`) against the entry of `own_implementations` in `versions.yaml` that is built from that directory, and that its `FROM` lines are pinned by digest;
  - that the adapters in `ADAPTERS` of the Makefile, whose images a release publishes, are exactly the implementations with `status: published` in `versions.yaml`;
  - that the `elaadnl` Dockerfile and `adapters/elaadnl/requirements.txt` pin the same openadr3-client version, and that the `wheel_sha256` of `versions.yaml` is one of the hashes requirements.txt allows for it.
- `scripts/test_check_versions.py` (`make unittests`) runs the check on a copy of the repository, as it is and with each of these pins changed in one place.
- CONTRIBUTING.md says what the release workflow runs.
- The workflows and the Makefile's container fallback install `jsonschema==4.26.0` instead of the newest jsonschema.

The images are those of v0.8.2 under the new version: the adapters, the upstream pins (OpenLEADR v0.2.8 and v0.1.4, ElaadNL openadr3-client 2.4.2, cB-Sigma openadr v0.2.1), the base images, the container contract (1.5) and the fixtures do not change.

---

## v0.8.2

**Date:** 2026-11-13
**Previous release:** v0.8.1

### Changed

- **`cbsigma`** moves to cB-Sigma openadr v0.2.1 (tag commit `cc2be893`), the latest release. It fixes the bug this repository reported, [cB-Sigma/openadr#1](https://github.com/cB-Sigma/openadr/issues/1) ([#19](https://github.com/otfabric/openadr-interop/issues/19)): a VEN now reads a program or event targeted at it by ID (`GET /programs/{id}`, `GET /events/{id}`) without a `targets` parameter, and one targeted elsewhere is still not found. The case `get-program.ven-1.id-program-group-a-flex` now runs against every server, and its `.unlock` counterpart, which expected the 404, is removed. The adapter's own test checks both answers. `cbsigma` still declares `serverTargetsUnlock`: v0.2.1 does not change how its searches read targets.
- `serverTargetsUnlock` in docs/CAPABILITIES.md no longer includes the 404 on a read by ID. That was the v0.2.0 bug, not part of the reading of targets. No adapter other than `cbsigma` declares the feature, and the contract version stays 1.5.
- Base images: `alpine:3.22` (`openleadr`, `openleadr301`) moves to `sha256:49340b346798…` and `python:3.14.8-slim-trixie` (`elaadnl`) to `sha256:fbecd461fc72…`, the digests the tags point at now.

Verified with `make ci` on linux/arm64 (macOS): the cross-stack self-test passes 279 checks, 0 fail, 59 skipped on declared capabilities (one fewer per pairing than v0.8.1, for the removed `.unlock` case); the conformance suite passes 24 of 24 on `cbsigma` and 21 of 24 with the 3 known findings on `openleadr`, as before.

The other upstream pins (OpenLEADR v0.2.8 and v0.1.4, ElaadNL openadr3-client 2.4.2), the contract version (1.5) and the fixtures do not change.

---

## v0.8.1

**Date:** 2026-11-07
**Previous release:** v0.8.0

### Fixed

- **Contract 1.5, `listen-webhook`:** docs/CONTAINER_CONTRACT.md now says that `status` is the VTN's answer to `POST /subscriptions`. `own/go-openadr` reported the 200 of the `DELETE` that removes the subscription at the end; it now reports the 201 of the creation, as `cbsigma` does, and the tests of both adapters check it ([#24](https://github.com/otfabric/openadr-interop/pull/24)). The `openadr-interop-otfabric` image, outside the releases, is rebuilt with the fix.

### Changed

- README.md describes the `cbsigma` VTN and client and the webhook scenario (`listen-webhook`) ([#23](https://github.com/otfabric/openadr-interop/pull/23)).

The reference adapters, the contract version (1.5) and the fixtures do not change.

---

## v0.8.0

**Date:** 2026-11-06
**Previous release:** v0.7.0

### Added

- **`cbsigma`**: [cB-Sigma openadr](https://github.com/cB-Sigma/openadr) v0.2.0 (Go, Apache-2.0), an independent OpenADR 3.1.0 stack in both roles, published as `ghcr.io/otfabric/openadr-interop-cbsigma`. The server is its VTN (`oadr3/vtn`) with its own token endpoint and webhooks; the clients are its REST client (`oadr3.APIClient`), which checks a request body with the library's `oadr3.CheckRequest` before it is sent. It is a second client for `openleadr` and a second server for `elaadnl`, and its VTN passes the 24 conformance scenarios. A bug of its VTN found on the way, a VEN that cannot read a targeted object by ID, is [cB-Sigma/openadr#1](https://github.com/cB-Sigma/openadr/issues/1), tracked in [#19](https://github.com/otfabric/openadr-interop/issues/19). `go.mod` and `go.sum` of `adapters/cbsigma` hold the pin; `scripts/check-versions.sh` checks that they and the Dockerfile agree, and the Upstream workflow follows the tags of cB-Sigma/openadr.
- **Contract 1.5, webhooks:** the client operation `listen-webhook` (feature `clientWebhook`) serves a receiver, subscribes with the library's client and waits for notifications. `scripts/interop.sh` has a webhook scenario: a VEN subscribes, Business Logic creates an event, and the VTN notifies the VEN's webhook with the subscription's bearer token. `cbsigma` has it, and so does `own/go-openadr` (with go-openadr's `webhook.Handler`) from its next build.
- **Contract 1.5, `serverTargetsUnlock`:** the reading of targets of the `cbsigma` VTN. For a VEN, the targets a request names unlock the targeted objects it was granted and narrow nothing: a search naming targets returns the untargeted objects too, and a targeted object is not found by ID, as `GET /programs/{programID}` has no parameter to name its target. Cases of either reading run against the servers that have it.
- A case for `GET /notifiers` of a VTN without MQTT.

### Changed

- The workflow check of the event's start time accepts `+00:00` as well as `Z`: OpenLEADR writes the former, and a client that hands over the VTN's JSON as it is (`cbsigma`) passes it on.
- **`elaadnl`** moves to ElaadNL openadr3-client 2.4.2 (tag `134ff74e`), the latest release. Between 2.4.0 and 2.4.2 the package `openadr3_client` is unchanged. Its dependencies moved: oauthlib 3.3.1 to 4.0.1 (the library now requires 4), paho-mqtt 2.2.0, pydantic 2.14.3, certifi 2026.10.23, and the transitive security updates of 2.4.1. `requirements.txt` was regenerated with its hashes. The set of packages is the same, and the cross-stack results are those of 2.4.0.
- `needs` in `tests/cases.tsv` takes `server:!<feature>` and `client:!<feature>`: the case runs only where the feature is not declared.
- The Own stack workflow runs the cross-stack self-test against the adapters of the harness release's Makefile, so a release that adds an adapter adds it there too.

The fixtures do not change.

---

## v0.7.0

**Date:** 2026-11-06
**Previous release:** v0.6.3

### Added

- **`own/go-openadr/`** and the manual workflow **Own stack (go-openadr)**: go-openadr, OT Fabric's own stack, behind the container contract as a VTN and as its Business Logic and VEN clients, published as `ghcr.io/otfabric/openadr-interop-otfabric:<go-openadr version>` and `:latest` for others to test against. It is not an independent implementation (`upstream.independentEngine: false`) and not part of this or any release: `manifest.json` does not list it.
- **`ADAPTER_IMAGE_<adapter>`**: `scripts/smoke.sh`, `scripts/interop.sh` and `scripts/conformance.sh` take an image from outside the release set.

### Changed

- `results.json` takes `independent`, and for an image outside `versions.yaml` its revision, licence and upstream name, from what the image says of itself.
- The R1 check of CI also names `openadrctl`.

### Fixed

- `scripts/interop.sh` with more than one client adapter: a case that starts its own server read the object IDs of the previous server of the same name, so every client after the first was sent IDs that its server did not have (404, 409). The release set has one client and did not show it.

The reference adapters, the container contract and the fixtures do not change.

---

## v0.6.3

**Date:** 2026-11-01
**Previous release:** v0.6.2

### Changed

- The `Release` workflow can be run by hand from the Actions tab with a patch, minor or major bump, and checks that `versions.yaml` and RELEASE.md name that version before anything is built. The adapters, the container contract and the fixtures do not change.

---

## v0.6.2

**Date:** 2026-10-31
**Previous release:** v0.6.1

### Changed

- Policy 1.2: build output in `bin/` and `release/`, and shared CI at v3.3.0.

---

## v0.6.1

**Date:** 2026-10-30

**Previous release:** v0.5.0 (v0.6.0 was never tagged; its notes are below and ship in this release)

## Summary

The `openleadr` adapter moves from OpenLEADR v0.2.7 to v0.2.8. The container contract, the fixtures and `openleadr301` do not change.

## Changes

### Changed

- **`openleadr`**: OpenLEADR v0.2.8, commit `d1523514`.
- **`serverInvalidTokenIs401`** of `openleadr` is now true: a bearer token the VTN did not issue is answered 401 ([openleadr-rs#498](https://github.com/OpenLEADR/openleadr-rs/pull/498)). Conformance AUTH-003 passes and is no longer a known finding: 21 of 24 scenarios pass, with 3 known findings.
- **`conformance/known/openleadr.tsv`** is of v0.2.8, its permalinks at the commit of that release.

---

## v0.6.0

**Date:** 2026-10-30

**Previous release:** v0.5.0

## Summary

Self-test results as the organisation's interop-result-v1.

## Changes

### Added

- **`reports/results.json`** ([interop-result-v1](schemas/interop-result-v1.schema.json)): `scripts/interop.sh` writes it when `REPORT_DIR` is set, with stable scenario IDs (a new column of `tests/cases.tsv`) and the digests of the images. Only `pass` counts as passing; a run with no pass, or with a waiver that no longer reproduces, fails. Existing reports keep their shape.
- **`tests/known-bugs.tsv`** has a fifth column, the evidence URL of the waiver.

---

## v0.5.0

**Date:** 2026-10-29

## Summary

A reference server of OpenADR 3.0.1: `openleadr301`, OpenLEADR openleadr-rs
v0.1.4, the last release of OpenADR 3.0. Fixtures can be of either
revision, a new fixture `baseline-301` is the baseline in 3.0.1, and a
client and a server are paired only when they share a revision. Contract
1.4 and fixture schema 1.1: additions, nothing a consumer of 1.3 has to
change.

## Changes

### Added

- **The `openleadr301` image**, `ghcr.io/otfabric/openadr-interop-openleadr301`, for linux/amd64 and linux/arm64: OpenLEADR v0.1.4 (commit `92f4ba12d34cee0458af5846f170996d0b31978f`) with a private PostgreSQL, server role only, `openadrVersions` `["3.0.1"]`. No MQTT, no Multicast DNS, no notifiers. The VTN listens on port 3000 whatever it is told; the adapter forwards `--port` (default 8080) to it and refuses `--port 3000`.
- **The `baseline-301` fixture**: the clients of `baseline` with the same IDs and secrets, its ven, resource, programs and events, with targets as valuesMap objects. The targeted program and event name `VEN_NAME` `site-1`.
- **`"3.0.1"`** in `openadrVersions` of the capability schema, and in `openadrVersion` of the fixture schema, whose targets are strings in 3.1.0 and valuesMap objects in 3.0.1.
- `make smoke` checks of a 3.0.1 server (a token from `/auth/token`, valuesMap targets, a targeted program seen only by its VEN), and of every adapter refusing a fixture of a revision it does not serve or speak.

### Changed

- Every adapter refuses a fixture of a revision it does not serve: exit 4 for `server`, a usage error (exit 2) for `client`. The `openleadr` and `elaadnl` images serve and speak 3.1.0 only, as before.
- `make interop` pairs a client with a server only when they share an OpenADR version, and logs each pairing and each pair it leaves out. `elaadnl` → `openleadr301` is left out: 3.1.0 against 3.0.1.
- The conformance suite stays of 3.1.0 and runs against `openleadr` only: it asserts the 3.1.0 OpenAPI document, which 3.0.1 differs from in the shape of every targeted object.
- The weekly candidate probe covers `openleadr301`, following v0.1.x tags only.

### Fixed

- docs/COMPATIBILITY.md and the `elaadnl` adapter said that ElaadNL openadr3-client 2.4.0 names the operations of a subscription "as OpenADR 3.0.1 did". It does not: 3.0.1 names them `READ`, `CREATE`, `UPDATE` and `DELETE`, as 3.1.0 does. The library names them with HTTP methods, which 3.0.1 uses only for the `operation` of a notification. The v0.4.0 notes below say the same wrong thing.

### Upstream notes

Observed by running v0.1.4 with `baseline-301`; details in [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md).

- No `/subscriptions` (404), which 3.0.1 defines.
- A VEN cannot delete its own report (403); only Business Logic can. While a report exists, its event and program cannot be deleted (409).
- `GET /programs?targetType=VEN_NAME&targetValues=…` finds nothing: program targets of that type are kept apart, as the list of VENs that may see the program. A VEN is shown such a program without its targets.
- A VEN client without a ven sees no programs, not even untargeted ones.
- A bearer token the VTN did not issue is answered 403, which the 3.0.1 OpenAPI document allows.

### Verification

On arm64: `make validate lint images smoke interop conformance-test documents conformance`. Smoke 33 (`openleadr`), 44 (`elaadnl`) and 32 (`openleadr301`) checks; self-test 73 checks passed and 5 skipped on declared capabilities, `elaadnl` → `openleadr301` not paired; conformance of `openleadr` 20 of 24 scenarios, 4 known findings; 3 capability documents and 65 client results valid against their schemas.

---

## v0.4.0

**Date:** 2026-10-13

## Summary

The ElaadNL reference client does more than read and write the five object
types: it manages subscriptions and resource groups, asks a VTN for its
notifiers and MQTT topics, listens on the broker the VTN names, and can run
without a token. Contract 1.3: additions, nothing a consumer of 1.2 has to
change.

## Changes

### Added

- **Subscriptions**: `list-subscriptions` and `get-subscription` for both roles, `create-`, `update-` and `delete-subscription` for a VEN, which is what the library offers.
- **Resource groups**, the extension to OpenADR 3.1.0 that OpenLEADR serves: the five operations for Business Logic, the two reads for a VEN, through the library's own resource group client.
- **`get-notifiers`** and **`get-topics --scope SCOPE [--id ID]`**: what the VTN says about its notifiers, and the MQTT topics it names for each of the twelve scopes of the specification.
- **`listen-mqtt`**: connects the library's MQTT client to the broker the VTN names, subscribes to a topic the VTN names, and reports the notifications it received.
- **`--anonymous ROLE`** in place of `--as`: the library's client without a token, for a VTN that asks for none.
- Features `clientAnonymous`, `clientResourceGroups`, `clientMqtt`, `clientSubscriptionOperations310`, `clientNotifiersWithoutMqtt`, `clientTopicsOfOneObject` of `elaadnl`; `serverResourceGroups` and `serverNotifiersWebhook` of `openleadr`. All optional: an image that does not name one is an older image.
- 17 cases in the cross-stack self-test for the above.

### Changed

- The lock of the `elaadnl` image is made from `openadr3-client[mqtt]`: it gains `paho-mqtt` 2.1.0 (EPL-2.0 OR BSD-3-Clause), and no other pin moved.

### Upstream notes

Details in [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md).

- ElaadNL openadr3-client 2.4.0 names the operations of a subscription as OpenADR 3.0.1 did (`GET`, `POST`, `PUT`, `DELETE`). Against a 3.1.0 VTN only a subscription to `DELETE` can be made and read.
- It requires `MQTT` in `GET /notifiers` and `CREATE` and `ALL` in every topics answer, none of which the specification requires.
- It cannot read `GET /notifiers` of OpenLEADR v0.2.7, which leaves out `WEBHOOK`, and has no way to log in to an MQTT broker with a user name and a password: `listen-mqtt` of `elaadnl` does not work against the `openleadr` image.

### Verification

`make validate lint smoke interop` on arm64: smoke 31 and 42 checks, self-test 73 checks passed and 5 skipped on declared capabilities.

---

## v0.3.0

**Date:** 2026-10-13

## Summary

DNS-SD over Multicast DNS in the OpenLEADR reference image: its VTN
announces itself, and the image can look for VTNs with OpenLEADR's client
library. Contract 1.2: an addition, nothing a consumer of 1.1 has to change.

## Changes

### Added

- **The OpenLEADR VTN announces itself** as `_openadr3._tcp` (the feature `serverMdns`): OpenLEADR is now built with its `mdns` feature, and the adapter gives it the host name and the address of its container. `--mdns-name` sets the instance name, and the `ready` event carries it as `mdnsName`.
- **`discover`** (the feature `mdnsDiscover`): looks for VTNs on the local network with `discover_local_vtns` of `openleadr-client`, built as its own example program, and prints what it found as JSON.

### Upstream notes

Details in [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md).

- OpenLEADR v0.2.7 announces `version=3.1` and a `local_url` with the trailing dot of the host name, and neither `requires_auth` nor `program_names`.
- Its mDNS responder answers by multicast only, also where RFC 6762 asks for a direct answer.

---

## v0.2.0

**Date:** 2026-10-13

## Summary

MQTT in the OpenLEADR reference server, and authorization scenarios in the
conformance suite. Contract 1.1: an addition, nothing a consumer of 1.0 has
to change.

## Changes

### Added

- **An MQTT broker in the `openleadr` image** (Mosquitto 2.0), to which the OpenLEADR VTN publishes its notifications: `--mqtt-port`, `--mqtt-public-url`, `mqttUrl` in the `ready` event, the feature `serverMqtt`. The broker knows the fixture's clients by client ID and secret.
- **Conformance scenarios AUTHZ-001 to AUTHZ-003**: every core operation without a token, a VEN on another VEN's vens and resources, and a VEN trying to grant itself targets. 24 scenarios in all.

### Upstream notes

Details in [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md).

- OpenLEADR v0.2.7 names per-VEN MQTT topics in its topic operations that differ from the ones it publishes on, and its `GET /notifiers` does not follow the schema.
- OpenLEADR v0.2.7 creates a VEN's resource on the VEN's own ven whatever `venID` the request names.

---

## v0.1.0

**Date:** 2026-10-12

## Summary

The first version: two reference implementations of OpenADR 3.1.0 behind one container contract, fixtures, self-tests, and a conformance suite that asserts the specification.

## Changes

### Added

- Container contract 1.0 ([docs/CONTAINER_CONTRACT.md](docs/CONTAINER_CONTRACT.md)) with JSON Schemas for the capability and client result documents.
- Adapter `openleadr`: the OpenLEADR VTN v0.2.7 as a reference server, in one image with its PostgreSQL.
- Adapter `elaadnl`: the ElaadNL openadr3-client 2.4.0 as a reference VEN and Business Logic client.
- Fixture schema 1.0 and the fixtures `baseline` and `descriptors` ([docs/FIXTURES.md](docs/FIXTURES.md)).
- Self-tests: `make smoke`, `make interop` (48 cases and the workflow), `make conformance`.
- The conformance suite ([conformance/](conformance/README.md)): 21 scenarios against the pinned OpenAPI document, with JSON, JUnit and Markdown reports.
- CI on linux/amd64 and linux/arm64, the weekly upstream-candidate probe and the release workflow.

### Upstream notes

Details in [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md).

- OpenLEADR v0.2.7 answers a forged bearer token with 403, returns ven objects without `objectType`, shows a VEN targeted objects without the target being named, and allows one ven object per client.
- ElaadNL openadr3-client 2.4.0 cannot read a program that has a report payload descriptor.
- The OpenADR 3.1.0 OpenAPI document has two faults the conformance suite works around and declares: the `ven` and `resource` schemas are unsatisfiable, and `createVen` defines no 409.

### Not in this release

- A client role for `openleadr`; a second server.
- Subscriptions, webhooks, MQTT; OpenADR 3.0.x.

---
