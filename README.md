# MarkerShuttle

Public support and feedback tracker for **MarkerShuttle**, a panel for Adobe® Premiere® (formerly Premiere Pro) that moves recording markers into an edit timeline.

> This repository is for support, bug reports, feature requests, and public release information. The application source code is maintained privately and is not published in this repository.

## Current release

- MarkerShuttle **1.3.1**
- Premiere **25.6 or newer**
- Windows and macOS

## Get MarkerShuttle

MarkerShuttle is sold directly at a price you choose: US$9.99 suggested, US$4.99 minimum. You get the `.ccx` installer by email after purchase. Payments are handled by Dodo Payments.

[See price and terms](https://store.flyz.dev/pricing/)

- [Install guide](INSTALL.md) — install, verify, update, uninstall
- [Privacy](PRIVACY.md) — runs locally, no network, no account
- [Changelog](CHANGELOG.md)

## What MarkerShuttle does

MarkerShuttle is built around recording-to-edit workflows. It can:

- import markers from XMEML/XML, MarkerShuttle CSV, timestamp text, SRT, CSV, and TSV sources
- open the Premiere XML files that the StreamUP Chapter Marker Manager plugin for OBS writes (recordings at whole frame rates, such as 30 or 60 fps)
- open Premiere's own marker lists (**File > Export > Markers**)
- use the open sequence's markers as a source, to export them or import them into another sequence
- map the columns of other CSV and TSV files before import
- place each source with its own **Start** time on the sequence
- show and accept drop-frame timecode, and sequences that start at another timecode, such as 01:00:00:00
- queue multiple sources for one active sequence
- preview new, duplicate, replacement, and excluded markers before changing the sequence
- preserve marker names, comments, durations, types, and colors when supported
- override marker metadata globally, per marker, or with batch edits
- create manual marker sources before import
- export sequence markers as YouTube chapters, with a check of the chapter rules, or as CSV that can be imported again
- reposition or conservatively remove recent imports without guessing at edited markers
- copy non-sensitive diagnostics for support

MarkerShuttle runs locally. It does not require an account and does not include analytics or network access.

## Support and feedback

Use GitHub Issues for public support:

- **Found a bug?** [Report a bug](https://github.com/Flyziken/markershuttle/issues/new?template=bug_report.yml)
- **Have an idea?** [Request a feature](https://github.com/Flyziken/markershuttle/issues/new?template=feature_request.yml)
- **Browse existing reports:** [Issues](https://github.com/Flyziken/markershuttle/issues)

Before opening a bug report, please check whether the issue already exists and include enough information to reproduce it.

For the most useful report, include:

- MarkerShuttle version
- Premiere version
- Windows or macOS version
- source type used (`XML`, MarkerShuttle CSV, timestamp text, `SRT`, `CSV`, or `TSV`)
- exact steps to reproduce
- what you expected and what actually happened
- a screenshot or short screen recording when useful
- **Copy diagnostics** output from MarkerShuttle when available

Diagnostics are designed not to include source filenames, target sequence names, marker/rule text, raw error messages, or local filesystem paths, but you should still review anything you paste into a public issue.

## Source code

MarkerShuttle is currently distributed as closed-source software. This public repository intentionally contains support material only; it is not a source mirror.

Please do not open pull requests expecting application source files to be present here. Product feedback and reproducible bug reports are welcome through Issues.

## Documentation index

A concise [machine-readable documentation index](llms.txt) links to the actual features, usage and limitations of this project.

Adobe and Adobe Premiere are either registered trademarks or trademarks of Adobe in the United States and/or other countries.
