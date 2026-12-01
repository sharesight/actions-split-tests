# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.0] - 2026-12-01
Merges upstream [scruplelesswizard/split-tests](https://github.com/scruplelesswizard/split-tests) `main` at `d665f4e`, which upstream hasn't tagged:
 - [#5](https://github.com/scruplelesswizard/split-tests/pull/5) - Add `working-directory` input
 - [#6](https://github.com/scruplelesswizard/split-tests/pull/6) - Fix JUnit test
 - [#9](https://github.com/scruplelesswizard/split-tests/pull/9) - Fix `exclude-glob` not excluding
 - [#11](https://github.com/scruplelesswizard/split-tests/pull/11) - Harden `action.yml`: env-var quoting, `set -euo pipefail`, `line-count: false` no longer treated as true
 - [#12](https://github.com/scruplelesswizard/split-tests/pull/12) - Pin `split_tests` to v0.5.0 with a SHA256 check, plus a weekly bump workflow
 - [#13](https://github.com/scruplelesswizard/split-tests/pull/13) - Bump `actions/checkout` to v4 in repo workflows
 - [#14](https://github.com/scruplelesswizard/split-tests/pull/14) - Docs pass
 - [#15](https://github.com/scruplelesswizard/split-tests/pull/15) - Output-correctness assertions in smoke tests
 - [#17](https://github.com/scruplelesswizard/split-tests/pull/17) - Fix smoke test JUnit Ruby version
 - [#18](https://github.com/scruplelesswizard/split-tests/pull/18) - `gunzip -f` so the action can run more than once in a job
 - [#19](https://github.com/scruplelesswizard/split-tests/pull/19) - Dependabot for GitHub Actions
 - [#20](https://github.com/scruplelesswizard/split-tests/pull/20) - Polish README and fix example workflow
 - [#21](https://github.com/scruplelesswizard/split-tests/pull/21) - Bump `actions/checkout` to v7
 - [#22](https://github.com/scruplelesswizard/split-tests/pull/22) - Codecov coverage workflow (not kept in this fork: no Codecov token)

Fork changes:
 - Download `split_tests` with `gh` using a new optional `token` input (default `github.token`), retrying download and checksum up to 4 times with backoff, so throttled anonymous downloads no longer fail jobs

## [1.2.0] - 2024-07-25
 - [#1](https://github.com/scruplelesswizard/split-tests/pull/1) - Fix typo in readme 
 - [#2](https://github.com/scruplelesswizard/split-tests/pull/2) - Support complex Glob pattern
 - [#3](https://github.com/scruplelesswizard/split-tests/commit/63e45cd9bb156011de830768b7601104b6e05025) - Replace deprecated set-output command