# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Community health files: CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, issue/PR
  templates, CODEOWNERS, and a .gitignore.

## [0.1.0] - 2026-06-21

### Added
- FastAPI public coordination hub for duecare-ai.com (CPU-only; does not load
  Gemma 4): accepts anonymized safety signals, rejects raw PII, lists knowledge
  pack metadata, and accepts public-source update proposals for curator review.
- Dockerfile + Render deploy config; CI (compile + pytest).
