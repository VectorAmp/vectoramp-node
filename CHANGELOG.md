# Changelog

All notable changes to this project will be documented in this file.

This project follows semantic versioning.

## [Unreleased]

## [0.7.1] - 2026-12-04

### Fixed

- Reject explicit RBAC/security-scope inputs in embedded mode before any local mutation.
  Embedded metadata filters remain available, but are not authorization controls.

### Changed

- Pin Embedded SABLE runtime 0.1.6, including snapshot accelerator preservation and
  refreshed native compatibility coverage. The runtime remains development/test-only.

## [0.7.0] - 2026-11-26

### Added

- Add optional dataset security-scope support to vector inserts, `addTexts`, file ingestion,
  and ingestion schedule create/update requests.

### Changed

- **Breaking:** Intelligence queries now scope with `datasetIds` (an array) instead of the retired
  `datasetId`/`dataset_id`. `client.ask(...)`, `client.askStream(...)` and `dataset.ask(...)` send
  `dataset_ids`; a request still carrying `datasetId` is rejected locally with an error naming the
  replacement, because `POST /intelligence/query` answers it with a 400.
- The `datasetId: 'all'` sentinel is retired. Omit `datasetIds` (or pass an empty array) to search
  every dataset the API key can see.

## [0.4.0] - 2026-08-20

### Added

- Add `githubSource` and `gitlabSource` typed source builders.
- Add `client.sources.createGitHub(...)` and `client.sources.createGitLab(...)`.

## [0.3.0] - 2026-07-20

### Added

- Add typed metadata-schema fields when creating datasets.
- Add metadata-schema merge/patch and full replacement operations.
- Document create, merge, and replace schema workflows.

## [0.2.0] - 2026-07-14

### Added

- Add dataset vector deletion helpers (`deleteVectors`) for client and dataset resources.
- Add organization secret helpers for storing/checking OpenAI embedding API keys.
- Add `openaiApiKey` dataset creation convenience for OpenAI-backed datasets.

## [0.1.0] - 2026-07-02

### Added

- Initial public-ready package baseline for VectorAmp SDK/CLI migration to GitHub.
- GitHub Actions CI workflow.
