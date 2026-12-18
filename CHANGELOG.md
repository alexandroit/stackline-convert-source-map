# Changelog

## [1.0.5] - 2026-12-18

- Development and build dependencies moved to fixed releases: `brace-expansion` 5.1.6 (CVE-2026-102277), `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-118764, CVE-2026-140006).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 9).

## [1.0.2] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


All notable changes to `@stackline/convert-source-map` are documented here.

## 1.0.1 - 2026-08-25

### Added

- Public interactive documentation running the production browser bundle.
- Machine-readable `llms.txt` and `llms-full.txt` references.
- Gold-standard repository metadata, issue templates, CI, CodeQL, and release
  automation with immutable checksum and SBOM gates.

### Changed

- Pointed package metadata to the canonical Alexandro.Net documentation.

The JavaScript implementation and public API are unchanged from `1.0.0`.

## 1.0.0 - 2026-08-24

### Added

- CommonJS, ESM, TypeScript 3.9+, and browser package support.
- One-pass source-map comment discovery and removal.
- Regression coverage for large malformed inputs, URI commas, same-line CSS,
  map readers, browser UTF-8, and object meta-property names.
- Package, packed-install, dependency-audit, and compatibility checks.

### Changed

- Replaced internal regex-based source scanning with a linear source scanner.
- Hardened the public regex getters without removing them.
- Property writes now create own data properties, preventing `__proto__` from
  changing the backing map's prototype.
- Browser base64 conversion no longer uses deprecated `escape` or `unescape`.

### Compatibility

- Preserves the `convert-source-map@2.0.0` CommonJS API and reader callback
  signature.
- Keeps zero runtime dependencies.
- Raises the documented runtime floor to Node.js 12.
