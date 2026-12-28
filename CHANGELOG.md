# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-29

- Updated dependencies to the latest versions.

## [0.1.0] - 2026-01-09

### Changed

- Project split from original source [ing-bank/vscode-psl](https://github.com/ing-bank/vscode-psl.git)
  to new dedicated source [ing-bank/psl-parser](https://github.com/ing-bank/psl-parser.git).
  This deprecates all previous released versions. Previous revisions from the
  original CHANGELOG are kept, even though the change log does not contain a
  lot of information.
- Update this changelog to follow the latest format from *Keep a Changelog*.
- Let functions return `null` instead of `undefined` for those functions where
  not all paths had a return value.
- Switched linter from `tslint` to `eslint`.
- Update all the dependencies to the latest version
- Change the module type to ES module.
- Moved from jest to node test framework.

## [0.0.3] - 2019-04-19

### Changed

- Minor changes.

## [0.0.2] - 2019-04-19

### Changed

- Minor changes.

## [0.0.1] - 2019-04-19

### Added

- Initial publication.

[Unreleased]: https://github.com/ing-bank/psl-parser/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/ing-bank/psl-parser/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/ing-bank/psl-parser/compare/4814107ce1840d92c2ab0de99e31887014453d4c...v0.1.0

<!--
The links to 0.0.3 and earlier go to the commit where the package.json
for the psl-parser was changed. The diffs are not usable as this project
contains a lot more than just the psl-parser.

The links for 0.0.1 and 0.0.2 point to the same commit, as the first occurrence
of the package.json already had the version set to 0.0.2
-->
[0.0.3]: https://github.com/ing-bank/vscode-psl/commit/4a89048f6c2c45218986284f00e8898d8500d9f3
[0.0.2]: https://github.com/ing-bank/vscode-psl/commit/4bed075d2087d7fa714370df71acc5d43a0ef9fe
[0.0.1]: https://github.com/ing-bank/vscode-psl/commit/4bed075d2087d7fa714370df71acc5d43a0ef9fe
