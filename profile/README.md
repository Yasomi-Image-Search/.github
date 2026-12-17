# Yasomi Image Search

![Yasomi mark](yasomi-mark.svg)

**One native workspace for image discovery. Black by default. Purple by design.**

Yasomi is an open-source, privacy-oriented image discovery ecosystem. Basic searches run locally through a shared Rust engine, without a Yasomi account or a mandatory Yasomi server. Provider services still receive requests and enforce their own terms.

Development is active. There is no verified production release yet. Do not treat planned integrations as available features.

See the [verified development status](../DEVELOPMENT.md) for tested revisions, build evidence and remaining release work.
The [release qualification record](../RELEASE-QUALIFICATION.md) links current GitHub Actions candidates, lifecycle evidence and measured results.

| Repository | Purpose |
| --- | --- |
| [Engine](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine) | Native provider registry, search, storage and security contracts |
| [Desktop Rust](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust) | Lightweight flagship desktop client, exclusively Rust + Slint |
| [Desktop Dart](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart) | Flutter desktop alternative using the Rust engine |
| [Mobile Dart](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart) | Android client using Flutter and the Rust engine |
| [Installer](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer) | Central packaging, integrity verification and distribution |
| [Community](https://github.com/Yasomi-Image-Search/.github) | Development status, contribution guidelines and security reporting |

```mermaid
flowchart TD
  S[Slint desktop] --> E[Rust engine]
  D[Flutter desktop] --> F[Flutter Rust Bridge]
  M[Flutter Android] --> F
  F --> E
  E --> P[Authorized provider APIs]
  S --> L[Local libraries and platform secure stores]
  D --> L
  M --> L
  S -. Optional Pinterest .-> A[Confidential OAuth service]
  D -. Optional Pinterest .-> A
  M -. Optional Pinterest .-> A
  A --> O[Approved Pinterest OAuth and account API]
  I[Central installer] --> S
  I --> D
  I --> M
```

Windows and Linux are primary desktop targets; Android is the mobile target. macOS compatibility is a future validation target; no iOS implementation is planned.

The engine registry includes all 30 requested providers and distinguishes native adapters, external-browser access, credentials and developer approval. Read the engine's [provider matrix](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/blob/main/PROVIDERS.md) for precise implementation and live-test status. Artwork remains the property of its creators; original source links, licenses and attribution must be preserved.

## Install and build

Verified release assets will be published only in the [Installer repository](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/releases). No production download is promised until the release passes platform and integrity checks.

Clone each repository as siblings under a `Yasomi-Image-Search` development directory. Read each repository README for tested commands and toolchain requirements. The Rust desktop and installer never use a WebView, JavaScript frontend or embedded browser. Flutter clients use generated native Rust bindings.

## Contribute and report issues

Read [CONTRIBUTING.md](../CONTRIBUTING.md), respect the [Code of Conduct](../CODE_OF_CONDUCT.md), and use the issue templates. Report vulnerabilities privately through GitHub's private vulnerability reporting feature; see [SECURITY.md](../SECURITY.md).

## Roadmap

1. Finish remaining settings/download controls and their atomic persistence checks.
2. Complete current-source accessibility, extended browsing and failure coverage.
3. Qualify final centralized packages, complete dependency notices and matched performance measurements.
4. Provision approved account integrations and production signing/update trust separately.
5. Publish verified artifacts and the full completion evidence report.

Project code is GPL-3.0-or-later. Slint is used under its GPLv3 option. Rust, Slint, Flutter, their dependencies, provider operators and original media creators make this project possible. Distribution must include applicable third-party license notices.
