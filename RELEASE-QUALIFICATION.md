# Yasomi release qualification record

The project is in final verification. The results here are tied to the listed sources and GitHub Actions runs. The combined Windows setup and Flutter desktop main-branch integration remain open.

## 1. Repositories and source revisions

| Repository | Source under qualification | Status |
| --- | --- | --- |
| [Organization documentation](https://github.com/Yasomi-Image-Search/.github) | `a8c6784271c3a7bb50a02bac9cefd95a591d694a` | On main. [Community resource checks](https://github.com/Yasomi-Image-Search/.github/actions/runs/49868925689) passed. |
| [Shared Rust engine](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine) | Program `a22a441418cd8b27371f9e2d1c976ee7eb963c04`, documentation main `c7240017974c526c2204cfd4d015f3a7e6055f09` | [Windows and Linux qualification](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/49542362814) and [documentation checks](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/50034651895) passed. |
| [Rust desktop](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust) | `b816a85aab4b32b88e4aa7bedc1a8adaead89fd1` | On main. [Windows and Linux qualification](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/actions/runs/49866311775) passed. |
| [Flutter desktop](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart) | `2677e96c39d7a37ec1ba75eeb5a708cd499c0a25` | Candidate branch. [Windows and Linux build qualification](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/50030986161) and [painted GIF and storage recovery proof](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/50030986004) passed. |
| [Flutter Android](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart) | `de2abdbfc2f39f4721de026a23eecc54c95cb6a3` | On main. [Android builds and API 35 integration](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart/actions/runs/49931303146) passed. |
| [Central installer](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer) | `5c684d0d9f85a493812e6d771db67b9794decfde` | On main after [Windows and Linux checks](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034982419). The per-edition desktop and Android package jobs use the independently qualified `ed2a4c4` and `0ffbf17` sources respectively. |

Flutter desktop's [metadata filters and hosted native workflow changes](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/pull/1) remain open at `fc54636620d383dfebdcfbb9171ddb50796c95a3`. The current qualification branch has its own checks and does not change that pull request.

## 2. Implemented functionality

The native Rust and Slint desktop app and both Flutter clients use the same Rust engine. They provide single-provider and progressive Hybrid Search, metadata filters, independent provider retry, source groups, a media viewer, permission-aware downloads, favorites and collections, settings, and local history with a private mode. Home remains the initial screen, with optional provider remembrance. The Windows setup GUI uses Rust and Slint.

The Flutter similarity control compares samples from already decoded eligible thumbnails. The Engine applies licensing and provider restrictions and keeps source credits in the grouped result. Recorded matching, different-color and excluded-provider cases passed on the [Flutter desktop matching source](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49930127782) and the Android qualification above. The new combined desktop source still requires its own checks.

## 3. Working providers

Openverse, NASA Image and Video Library, Art Institute of Chicago, Wikimedia Commons, Safebooru, Wallhaven, Internet Archive, The Metropolitan Museum of Art, Yande.re, Konachan, and image posts on lemmy.world all returned normalized results in the opt-in live test on the exact final Engine pin. The test completed in 8.29 seconds. Both engine platform jobs verified all 30 catalog entries against actual registry output. [Final Engine and live search run](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/50033241044)

## 4. Providers requiring access or approval

The provider matrix records all 30 decisions, browser fallbacks, documented restrictions and the distinction between ordinary key registration and developer approval. Pinterest account presentation and authorized OAuth handling have controlled transport and secure-store evidence. A live approved Pinterest application and service are still unavailable. Some upstream policy bodies could not be freshly read and retain their prior evidence dates. [Provider matrix](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/blob/main/PROVIDERS.md) · [Official-source review](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/blob/main/docs/PROVIDER_REVIEW_2026-12-15.md)

## 5. Tests and actual results

- Engine CI passed formatting, strict Clippy, dependency audit, 79 Windows and 81 Linux unit tests, recorded-response checks, release builds, secure credential storage round trips and registry export on both systems.
- Native desktop passed 63 Windows and 62 Linux unit tests, real GUI and long-scroll workflows, live provider, account fixture and Home resume checks. Earlier integration separately verified interrupted-download cleanup and recovery. [Interrupted download run](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/actions/runs/49542735767)
- Android passed formatting, analysis, Flutter tests, the Linux-hosted Rust matching fixture, release package and runtime license export, and actual API 35 emulator integration. The first opaque-fixture desktop run reached runtime but attempted to clone a disposed test image. The corrected isolated proof `3dc20b0264df22aa65c9eca4b119aa916beb7523` sampled actual painted pixels, observed both GIF frame colors, completed 360 actual scroll changes, and released all player and decoder leases. Acknowledged storage recovery also cleared the warning in the inspected screenshot. The combined desktop source is running the same checks. [First opaque-fixture run](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49928564621) · [Painted-pixel proof](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/50030427234)
- The installer’s normal Windows GUI displayed the new installed version immediately after install and upgrade, the previous version after rejected installs, and no version after uninstall. It tested bad signatures, corrupted payloads and blocked activation with runner-only trust and inert payloads. The separate final package jobs exercise real client payloads. [Version-label and lifecycle evidence](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/49928223273)

## 6. Platform builds

The Rust desktop producer emitted verified Windows x64 and Linux x64 binaries. The Flutter desktop matching source built Windows and Linux bundles before its merge with the hosted test changes. Android produced a universal APK, architecture-specific APKs, and an Android App Bundle. The installer built for Windows and Linux. Exact final archive inventories belong to the central package jobs.

## 7. Central installer locations

| Edition and platform | GitHub Actions candidate |
| --- | --- |
| Rust desktop for Windows | [Unsigned portable candidate](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030591867/artifacts/17105838086) and [unsigned MSIX](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030591867/artifacts/17105992778). Package and lifecycle checks passed. |
| Rust desktop for Linux | AppImage, DEB, RPM, Arch and Flatpak lifecycle checks passed. [Linux package artifacts and provenance](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030597260#artifacts). |
| Flutter Android | Package and OS lifecycle passed. [Unsigned APK and App Bundle artifacts](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50031997697#artifacts). Both [original attempts](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030803879) received upstream HTTP 429 before license verification. |
| Flutter desktop for Windows | [Unsigned portable candidate](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034739017/artifacts/17106299784) and [unsigned MSIX](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034739017/artifacts/17107684514). Package and lifecycle checks passed. |
| Flutter desktop for Linux | AppImage, DEB, RPM, Arch and Flatpak lifecycle checks passed. [Linux package artifacts and provenance](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034744334#artifacts). |
| Combined Windows setup with both real editions | Both input packages passed. The [first combined run](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50088762888) stopped before installation when the extracted package differed from its manifest. |

The Android release check bound 103 selected Gradle runtime components and all five package files with zero unresolved components. The exact universal APK and x86_64 split passed standard OS install, restart, upgrade with preferences preserved, and uninstall on an x86_64 emulator using temporary test-signed copies. Original APK bodies and hashes stayed unchanged. The Android App Bundle and both ARM APKs have archive and signing evidence. [Android package and lifecycle evidence](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50031997697#artifacts)

Each Linux package run carried its reviewed producer and the same Engine pin through each format. Artifact downloads include the package, per-format checksums, and corresponding lifecycle evidence.

| Linux format | Rust desktop | Flutter desktop |
| --- | --- | --- |
| AppImage | [AppImage and QA](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030597260/artifacts/17104901928) | [AppImage and QA](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034744334/artifacts/17107265841) |
| DEB | [DEB and upgrade QA](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030597260/artifacts/17103329770) | [DEB and upgrade QA](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034744334/artifacts/17106301970) |
| RPM | [RPM and QA](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030597260/artifacts/17103894554) | [RPM and QA](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034744334/artifacts/17107030870) |
| Arch and PKGBUILD | [Arch package and QA](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030597260/artifacts/17104742532) | [Arch package and QA](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034744334/artifacts/17107381655) |
| Flatpak | [Flatpak bundle and QA](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030597260/artifacts/17105096756) | [Flatpak bundle and QA](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034744334/artifacts/17106202314) |

The native Windows graphical setup confirmed that rejected signatures, altered payload bytes, and blocked activation preserve the existing real installation. It also checked preferences, uninstall and deletion of the runner-only signing key. The original and restored unsigned setup executables matched by SHA-256. The package check retained complete selected notices for 353 client dependencies and 322 Installer GUI dependencies. Windows also installed and removed a temporary test-signed copy of the MSIX. [Real Windows setup evidence](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030591867/artifacts/17106101803) · [Package hash and notice evidence](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50030591867/artifacts/17105917865)

The Flutter Windows real-payload setup repeated the same success, preservation and removal checks. Its separate selected records cover 165 client dependencies and 322 Installer GUI dependencies, with complete notices and zero unresolved records in each graph. [Real Flutter Windows setup evidence](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034739017/artifacts/17107897742) · [Flutter package hash and notice evidence](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034739017/artifacts/17108410537)

## 8. Performance measurements

Native release scrolling recorded 3,000 actual viewport changes per operating system. Windows recorded 1,478 samples over 303.4 seconds with 43,880,448 bytes peak working set. Linux recorded 1,507 samples over 302.2 seconds with 50,810,880 bytes peak process RSS. Software renderer callback timing was unavailable on both. A separate Linux Mesa OpenGL check recorded 290 completed callbacks. [Native release evidence](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/actions/runs/49866311775)

The combined Flutter desktop source completed 360 actual scroll changes in 198.9 seconds with a peak of 24 mounted media widgets and two playback leases. Every sampled scroll position had playback activity. Sampled process RSS was 420,622,336 to 449,032,192 bytes, in a 512 MiB scope shared with display helpers with swap disabled. Flutter frame total-span p50 was 56.5 ms and p95 was 72.2 ms across 4,620 timings. Native and Flutter used distinct workloads for these observations. [Final Flutter painted-frame evidence](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/50030986004)

Both release binaries completed the same controller workflow on one hosted Windows VM using the pinned Engine. The workload covered a safe Openverse search for “moon” and its first 20 results, followed by thumbnail and viewer, favorite, collection, permitted download, backup and restore, and history. Each edition ran once with isolated app storage. [Raw metrics, source identities and screenshots](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/50034749461/artifacts/17107380288)

| Observed measurement | Rust desktop | Flutter desktop |
| --- | ---: | ---: |
| First normalized search response | 130 ms | 101 ms |
| First encoded thumbnail bytes | 222 ms | 197 ms |
| Total measured workflow | 2,401 ms | 2,919 ms |
| Sampled peak working set | 70,262,784 B | 306,618,368 B |
| Sampled process CPU time | 359 ms | 7,453 ms |
| First observed OS window handle | 132 ms | Unavailable |

Rust requested the winit software renderer and Flutter used its default Windows renderer. Both workflows include network and controller waits. Flutter adds three 350 ms screenshot waits. Working set was sampled at approximately 20 ms intervals, and each CPU counter uses the boundary documented in its own report. The comparison supplies one observation per edition. It cannot establish a performance ranking, first-paint time, or GPU and energy usage.

## 9. Security review

The shared engine enforces public HTTPS address and redirect checks, provider-specific access gates, response and raster budgets, and safe download validation. Tests exercise authorized browser OAuth state, credential-store protection, cancellation and private data isolation. CI scans for secrets and audits selected dependencies. Distribution verification binds the client and installer sources, lockfiles, archives and checksums. GUI lifecycle tests use ephemeral runner trust and restore the original unsigned binary from its verified bytes.

## 10. Remaining limitations

The current gates are Flutter desktop branch integration and the Windows package that offers both editions together. A publisher-trusted release needs production signing and publisher trust. Approved live OAuth access, physical Android ARM verification, and physical GPU performance measurements remain unavailable in the recorded environment.

## 11. Build, launch and release

Use the checked-in commands from the platform README. This project’s builds, tests, GUI runs and packaging are carried out by GitHub Actions.

| Target | Build/test and launch instructions |
| --- | --- |
| Shared Rust engine and CLI | [Locked Rust and CLI commands](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine#build-and-test) |
| Native desktop | [Rust and Slint build and launch](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust#build-and-launch) |
| Flutter desktop | [Locked Flutter build and native tests](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/tree/feat/final-desktop-qualification#build) |
| Flutter Android | [APK, App Bundle and emulator checks](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart#build-and-verification) |
| Installer and release orchestration | [Installer build and launch](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer#build-and-launch) · [Hosted packaging commands and required evidence](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/blob/main/docs/FINAL-QUALIFICATION.md) |
