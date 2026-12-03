# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Added `diff_coverage` package that measures coverage of changed lines by joining unified diffs with Cobertura XML or coverage.py JSON, with safe XML parsing, threshold enforcement, and CLI.
- Add `skill/diff-coverage/`, an Agent Skill that measures the coverage of changed lines through a bundled single-file Python script, with the method in `references/how-it-works.md`.
- Initial project structure from the factory utility template.
