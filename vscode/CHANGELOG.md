# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.0] - 2026-11-29

### Changed
- On @slopdam/core 0.7.0 (slopdam 0.11.0): removing a dash no longer runs the words around it together (`Status: — pending` becomes `Status: pending`), a short identifier range becomes `H1~H5`, and a dash used as an empty table cell stays as an ASCII `-`.

## [0.1.0] - 2026-11-28

### Added
- First release. Diagnostics for AI-style traces in the string literals of log and print calls, quick fixes for one finding or the whole file, and a command to clean selected text, on @slopdam/core 0.6.0. Settings for profile, level, inline dash, scope and languages.
