# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.0] - 2026-12-02

First public release.

### Added
- **Visual mode**: screens built as HTML with design system tokens as CSS
  variables, then captured into Figma.
- **Native mode**: screens built in Figma with the Plugin API, using real
  instances of your published library components.
- Design system from a Figma file or any documentation URL.
- Target file picker (team files via the Figma REST API), or a new file.
- 1 to 3 layout variants per screen.
- Optional functional specs (`specifications.md` and `.pdf`) with download
  links.
- Live progress bar, elapsed time, color-coded logs and Figma link detection.
- README banner, MIT license, contributing guide, security policy, issue and
  pull request templates, build check on pull requests.

### Fixed
- `npm run build` failed on two TypeScript errors (child process environment
  type, layout variants in the screen list).

### Removed
- Test files `test.md` and `test.pdf`.

[Unreleased]: https://github.com/Piheros/Claufig/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/Piheros/Claufig/releases/tag/v1.0.0
