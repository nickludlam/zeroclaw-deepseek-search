# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and published plugin
versions are immutable.

## [0.1.1] - 2026-12-06

### Changed

- `wit-bindgen` 0.51 -> 0.64 for the component glue, plus a lockfile refresh
  (23 transitive packages at newer patch/minor releases, including `http` 1.6,
  `zerocopy` 0.8.66, and the `wasmparser` 0.264 chain). No tool surface, config
  schema, or WIT contract change.
- Build: declare `rust-version = "1.88"` and resolve with resolver 3, so
  dependency resolution respects the compiler floor.
- CI and release: pin the toolchain to 1.96.1 (`rust-toolchain.toml`) and pin
  every GitHub Action by commit SHA, so published bytes stay reproducible.
- CI: add an MSRV job, a `cargo deny` advisories/licenses/bans gate, PR
  dependency review, `--locked` on the clippy runs, and dependency caching.
- Dependabot: weekly checks with grouped patch/minor updates.

## [0.1.0] - 2026-10-28

### Added

- `deepseek_search` tool plugin for the DeepSeek Search API
  (`POST https://api.deepseek.com/v1/tools/search`).
- Model-readable Markdown output with summary, site, publication date,
  relevance, authority, and optional capped page text.
- Query-operator passthrough: `site:`, `-site:`, exact phrases, exclusions,
  `lang:`, `after:`, and `before:`.
- Typed operator config: required secret `api_key`, plus `count` (1–50) and
  `need_content` defaults.
- 18 host-run tests over request validation, response parsing, rendering, and
  HTTP status mapping.
- Manifest declares `http_client` and `api.deepseek.com`; egress remains the
  operator's grant.

[0.1.1]: https://github.com/nickludlam/zeroclaw-deepseek-search/releases/tag/v0.1.1
[0.1.0]: https://github.com/nickludlam/zeroclaw-deepseek-search/releases/tag/v0.1.0
