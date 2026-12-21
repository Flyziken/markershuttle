# MarkerShuttle

Public support and feedback tracker for **MarkerShuttle**, a Premiere Pro UXP panel for moving recording markers into an edit timeline.

> This repository is for support, bug reports, feature requests, and public release information. The application source code is maintained privately and is not published in this repository.

## Current release

- MarkerShuttle **1.2.0**
- Adobe Premiere Pro **25.6 or newer**
- Windows and macOS

## Get MarkerShuttle

MarkerShuttle is sold directly at a price you choose: US$9.99 suggested, US$4.99 minimum. You get the `.ccx` installer by email after purchase. Payments are handled by Dodo Payments.

[See price and terms](https://store.flyz.dev/pricing/)

- [Install guide](INSTALL.md) — install, verify, update, uninstall
- [Privacy](PRIVACY.md) — runs locally, no network, no account
- [Changelog](CHANGELOG.md)

## What MarkerShuttle does

MarkerShuttle is built around recording-to-edit workflows, including OBS/XMEML markers. It can:

- import sequence markers from XMEML/XML, MarkerShuttle CSV, timestamp text, SRT, CSV, and TSV sources
- map ordinary delimited files before import
- place each source relative to a configurable **Recording starts at** timeline position
- queue multiple sources for one active sequence
- preview new, duplicate, replacement, and excluded markers before changing the sequence
- preserve marker names, comments, durations, types, and colors when supported
- override marker metadata globally, per marker, or with batch edits
- create manual marker sources before import
- export Premiere sequence markers to a round-trip CSV format and creator-oriented local formats
- reposition or conservatively remove recent imports without guessing at edited markers
- copy non-sensitive diagnostics for support

MarkerShuttle runs locally. It does not require an account and does not include analytics or network access.

## Support and feedback

Use GitHub Issues for public support:

- **Found a bug?** [Report a bug](https://github.com/FlyzDev/markershuttle/issues/new?template=bug_report.yml)
- **Have an idea?** [Request a feature](https://github.com/FlyzDev/markershuttle/issues/new?template=feature_request.yml)
- **Browse existing reports:** [Issues](https://github.com/FlyzDev/markershuttle/issues)

Before opening a bug report, please check whether the issue already exists and include enough information to reproduce it.

For the most useful report, include:

- MarkerShuttle version
- Premiere Pro version
- Windows or macOS version
- source type used (`XML`, MarkerShuttle CSV, timestamp text, `SRT`, `CSV`, or `TSV`)
- exact steps to reproduce
- what you expected and what actually happened
- a screenshot or short screen recording when useful
- **Copy Diagnostics** output from MarkerShuttle when available

Diagnostics are designed not to include source filenames, target sequence names, marker/rule text, raw error messages, or local filesystem paths, but you should still review anything you paste into a public issue.

## Source code

MarkerShuttle is currently distributed as closed-source software. This public repository intentionally contains support material only; it is not a source mirror.

Please do not open pull requests expecting application source files to be present here. Product feedback and reproducible bug reports are welcome through Issues.

## Documentation index

A concise [machine-readable documentation index](llms.txt) links to the actual features, usage and limitations of this project.
