# Blake Sims

**Senior-year college student · Dean’s List · Independent software developer · Open-source contributor**

I build tools that make software easier to understand, test, and maintain. My focus is on reproducible bug reports, regression testing, accessible software, Windows/Linux compatibility, and local-first developer tooling.

I enjoy working with maintainers, investigating real problems, and turning proposed fixes into changes that can be independently verified.

## External pull request activity

[![External PRs](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Apublic%20author%3ATRYINGTHINGSYO%20-user%3ATRYINGTHINGSYO&label=External%20PRs&color=0969da&style=flat-square&logo=github)](https://github.com/search?q=is%3Apr%20is%3Apublic%20author%3ATRYINGTHINGSYO%20-user%3ATRYINGTHINGSYO&type=pullrequests)
[![Merged](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Apublic%20author%3ATRYINGTHINGSYO%20-user%3ATRYINGTHINGSYO%20is%3Amerged&label=Merged&color=8250df&style=flat-square&logo=github)](https://github.com/search?q=is%3Apr%20is%3Apublic%20author%3ATRYINGTHINGSYO%20-user%3ATRYINGTHINGSYO%20is%3Amerged&type=pullrequests)
[![Closed without merge](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Apublic%20author%3ATRYINGTHINGSYO%20-user%3ATRYINGTHINGSYO%20is%3Aclosed%20is%3Aunmerged&label=Closed%20without%20merge&color=cf222e&style=flat-square&logo=github)](https://github.com/search?q=is%3Apr%20is%3Apublic%20author%3ATRYINGTHINGSYO%20-user%3ATRYINGTHINGSYO%20is%3Aclosed%20is%3Aunmerged&type=pullrequests)
[![Open](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Apublic%20author%3ATRYINGTHINGSYO%20-user%3ATRYINGTHINGSYO%20is%3Aopen&label=Open&color=1a7f37&style=flat-square&logo=github)](https://github.com/search?q=is%3Apr%20is%3Apublic%20author%3ATRYINGTHINGSYO%20-user%3ATRYINGTHINGSYO%20is%3Aopen&type=pullrequests)

*Live counts of public pull requests I authored against other owners’ repositories, excluding my own projects. Closed without merge is separate from merged; separately integrated or credited contributions are documented below.*

## Contributions shipped upstream

Three contributions to independent open-source projects have been credited in official releases.

| Project | Contribution | Evidence |
| --- | --- | --- |
| **pytest-fixture-classes** | Reproduced a Python packaging regression, migrated the build backend to Hatchling, restored missing source-distribution files, and added a packaging CI check. | [Merged PR #13](https://github.com/zmievsa/pytest-fixture-classes/pull/13) · [2.0.1 release credit](https://github.com/zmievsa/pytest-fixture-classes/releases/tag/2.0.1) |
| **Skate 3 Recomp** | Co-authored a Windows compatibility change that removes executable icon rewriting while retaining runtime window and taskbar icons. | [PR #209](https://github.com/mchughalex/skate3recomp/pull/209) · [v2.1.0 release credit](https://github.com/mchughalex/skate3recomp/releases/tag/v2.1.0#stability-and-bug-fixes) · [Co-authored commit](https://github.com/mchughalex/skate3recomp/commit/6a0736504463d36c36ad2b468f98cf155b723a24) |
| **Kerosene** | Contributed a No Vehicle Ejection feature for motorcycle and bicycle riders and passengers, with simulator coverage and restoration behavior. | [PR #161](https://github.com/ACDevkit/Kerosene/pull/161) · [Upstream release credit](https://github.com/ACDevkit/Kerosene/releases) |

**Downstream adoption:** pytest-fixture-classes 2.0.1, which includes my upstream packaging fix, was adopted as a test dependency by two SAP open-source repositories: [flake8-tergeo #602](https://github.com/SAP/flake8-tergeo/pull/602) and [pylint-per-file-ignores #390](https://github.com/SAP/pylint-per-file-ignores/pull/390). Both merged automated dependency updates credit my upstream contribution.

## Current upstream work & QA

- **[SightPress — issue #57](https://github.com/sightpress/skeleton/issues/57):** Manually reproduced a Windows Docker installation failure, documented the line-ending workaround, and completed keyboard-only sign-in, publication and upload checks. **Open bug report; independent QA.**
- **[NVIDIA NOCA — issue #86](https://github.com/NVIDIA/NOCA/issues/86):** Investigated and reproduced a Windows/WSL2 deployment failure involving a global service mutex. Published sanitized logs, source-level findings, and proposed QA acceptance criteria. **Open bug report; a fix has not been verified.**
- **[Sotto — PR #1235](https://github.com/getsotto/sotto/pull/1235):** Proposed a Rust CLI improvement that displays whether a task produces a test summary, with targeted regression tests. **Open PR.**
- **[AsTeRICS AAC — PR #947](https://github.com/asterics/Asterics-AAC/pull/947):** Independently checked an upstream settings-import fix on desktop and a physical iPhone, including keyboard navigation and persistence. **Independent QA, not the PR author.**
- **[WWE ’13 Recomp — PR #98](https://github.com/PromethenDev/wwe13-recomp/pull/98):** Proposed opt-in mouse interaction for in-game menus while preserving existing keyboard and controller navigation. **Open PR.**

## Featured independent projects

| Project | What it does |
| --- | --- |
| [**Pytest Regression Replay**](https://github.com/TRYINGTHINGSYO/pytest-regression-replay) | Python CLI and GitHub Action that run changed regression tests against the base and head revisions to measure reproducible red-to-green outcomes. Results distinguish proven, unchanged, and inconclusive observations. |
| [**Egress Lab**](https://github.com/TRYINGTHINGSYO/egress-lab) | Accessibility QA workbench combining keyboard journeys, browser automation, screenshot comparisons, recordings, and graph-based repair planning for account cancellation, deletion, and export. |
| [**GithubArchive+**](https://github.com/TRYINGTHINGSYO/GithubArchiver) | Metadata-first repository discovery and history explorer built with SvelteKit and SQLite, with GH Archive and GitHub Search ingestion and optional artifact archiving. |
| [**ExSoftware**](https://github.com/TRYINGTHINGSYO/exsoftware) | Local static-analysis and version-comparison tool for archives and executables, with traceable findings. [Windows beta](https://github.com/TRYINGTHINGSYO/exsoftware/releases/tag/v0.6.0) · [Security and verification limits](https://github.com/TRYINGTHINGSYO/exsoftware/blob/preview/docs/SECURITY_LIMITATIONS.md) |
| [**Haxy Time Machine AI**](https://github.com/TRYINGTHINGSYO/haxy-time-machine-ai) | Offline-first Git history explorer with revision-specific code citations, deterministic retrieval, and optional local Ollama explanations. |
| [**DiscordTalk**](https://github.com/TRYINGTHINGSYO/DiscordTalk) | Modular local voice assistant and Discord voice framework with speech recognition, configurable local LLM providers, streaming speech, and opt-in controls. |

### More experiments and applications

[PhotoClip](https://github.com/TRYINGTHINGSYO/PhotoClip) — iPhone-to-Windows photo clipboard · [LiveQueue](https://github.com/TRYINGTHINGSYO/LiveQueue) — Twitch queue tooling · [ClosetMatch](https://github.com/TRYINGTHINGSYO/closetmatch) — wardrobe planning · [Group Theater](https://github.com/TRYINGTHINGSYO/MovieSite) — synchronized watch parties · [ViceLink Optimized](https://github.com/TRYINGTHINGSYO/ViceLink-Optimized) — networking and timing experiments

## How I work

| Area | Tools & practices |
| --- | --- |
| Software testing | pytest, Playwright, regression reproduction, test matrices, packaging validation, CI |
| Development | Python, TypeScript, JavaScript, Rust and C++ contributions, SQLite, SvelteKit |
| Platforms | Windows, Linux, WSL2, PowerShell, Docker |
| Local AI | OpenAI-compatible endpoints, Ollama, NVIDIA developer tools, bounded and privacy-aware workflows |
| Collaboration | GitHub issues, pull requests, maintainer feedback, reproducible steps, and transparent verification limits |

I use AI-assisted development alongside hands-on testing, source review, and maintainer feedback. I aim to distinguish measured results from hypotheses and to credit upstream authors and collaborators.

## Let’s collaborate

I'm interested in scoped software QA, bug reproduction, regression tests, compatibility improvements, and practical open-source development opportunities, including paid tasks and volunteer contributions.

Have a bug that is difficult to reproduce or a small project that needs an extra set of eyes? Start an issue or discussion in the relevant repository.

[Browse my public repositories](https://github.com/TRYINGTHINGSYO?tab=repositories) · [GitHub Sponsors](https://github.com/sponsors/TRYINGTHINGSYO)
