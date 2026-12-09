<!--
SPDX-FileCopyrightText: 2026 Vericto S.A.S.
SPDX-License-Identifier: Apache-2.0
-->

# Changelog

Notable changes to the benchmark harness are documented here. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

The harness is not released on a version number: a release here is a campaign,
tagged and published with its own manifests, cell results, reports and archive
checksums under [results/](results/README.md). This file records changes to the
harness and its documentation between those campaigns. Changes to the
methodology of a campaign that has started are not merged until that campaign's
report is out — the plan is pre-registered, see
[CONTRIBUTING.md](CONTRIBUTING.md).

## [Unreleased]

**A pull request can no longer sit forever on a CLA check that never reported,
and the README no longer opens on what the harness is instead of what it
answers.** No change to the harness, the suites or any published number.

### CI

- **`recheck` could not clear a CLA check that never started.** On 2026-12-04
  GitHub began blocking `pull_request_target` by default in public repositories.
  The CLA run ended in `startup_failure` — no jobs, no logs, no reason exposed
  by the API — and a required check that never reports leaves a pull request
  waiting rather than failing it, so every public repository sat blocked. The
  `recheck` path was supposed to be the way out, but it only re-ran runs whose
  conclusion was `failure`; `startup_failure` is a different conclusion, so it
  re-ran nothing and then reported success while publishing no state at all.
  `recheck` now publishes the verdict itself with `createCommitStatus`
  (`statuses: write`), whatever stopped the other trigger, and the re-run it
  attempts covers `cancelled` and `timed_out` too and is allowed to fail.
- **Nothing noticed that a workflow had stopped starting.** A
  `startup_failure` is invisible from inside Actions: the symptom cost three
  days of looking in the wrong places. `startup-failure-guard.yml` now runs
  daily on `actions: read`, fails when any run in this repository failed to
  start in the last 25 hours, and names the organisation's Actions event policy
  as the first place to look.

### Documentation

- **The README opened by describing itself.** A reader deciding whether to put a
  proxy in front of their database wants to know the benchmark answers "what
  does it cost?" and hands over the raw data; that is now the first thing the
  page says, matching how `vericto-engine` and `vericto-proxy` open.
- **Two links still named the proxy's old repository.** `vericto/vericto-proxy`
  has been `vericto/proxy` since the move to the organisation; the paths only
  worked through GitHub's rename redirect, which is not something documentation
  should depend on. Fixed in `README.md` and `SECURITY.md`. Every relative link
  and `#anchor` in `README.md`, `CONTRIBUTING.md` and `SECURITY.md` resolves.
- This file. The harness had no changelog, so a change between campaigns was
  only visible in the git log.
