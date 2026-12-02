# Verified development status

Checkpoint: 2026-12-02. This is development evidence, not a production release announcement. Client changes still under test are identified separately from pushed revisions.

| Repository | Verified pushed revision | Evidence |
| --- | --- | --- |
| [Engine](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine) | `d7561931f0736651cb4838764574afa2b66a23c7` | 59 unit tests, one recorded-response test, strict Clippy; opt-in native search passed against eleven APIs in 6.90 seconds. New revision CI pending; predecessor `4f19411` passed Windows, Linux and secret scanning. |
| [Desktop Rust](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust) | `38fe64cd13493868620ce45b4fa0099a454209af` | Windows/Linux CI passed. Real Openverse search, thumbnail/viewer, favorite, collection, permitted download, backup/merge and history workflow passed. Software and FemtoVG native renderer checks passed. |
| [Installer](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer) | `8a1e0d2edf6d9dca8561940e2f4d07ae426ba818` | 18 Rust and 15 Python tests, strict Clippy, release build, real process lifecycle and owned shortcut tests. New CI pending. Signed update verification and unsigned ZIP/MSIX packaging implemented. |
| [Desktop Dart](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart) | `90793532f6b4e07fd0d62f924cfbcbf8cd97b8c7` | Analyzer and 14 tests passed; real Windows native integration passed and release bundle rebuilt. Initial CI pending. |
| [Mobile Dart](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart) | `78b498d73a128aaf793bcfbaccd543ecc03c5469` | Analyzer and 14 tests passed; real Android API 35 emulator integration passed. Universal release APK and AAB builds active; initial CI pending. |

The Slint desktop's additional result grouping, ordering, source switching, cache controls and signed update integration are under further native verification. Flutter includes generated Rust bindings, local libraries, secure read-only accounts and bounded GIF/WebP codec tests; passing widget tests alone does not establish platform execution.

## Providers and accounts

The eleven implemented search adapters are Openverse, NASA, Art Institute of Chicago, Wikimedia Commons, Safebooru, Wallhaven, Internet Archive, the Met, Yande.re, Konachan and image posts on lemmy.world. The Lemmy integration explicitly uses that instance and discloses its 18+ terms. Safe-only is the default, and unknown ratings are excluded. Archival services without ratings require the explicit unrated setting.

All 30 provider decisions have [official references and restrictions](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/blob/main/docs/PROVIDER_TERMS.md). Provider cards do not imply native integration. Key-backed APIs remain disabled without authorized credentials and implemented policy compliance. Pexels and Unsplash remain browser-only because their current API rules restrict this use case. Tenor's API is discontinued. GIPHY and KLIPY are disabled; their ordering, delivery, attribution, caching and advertising restrictions must be met before enabling them.

Pinterest has deterministic OAuth exchange/refresh, state/expiry/replay and account-isolation tests. No approved app or deployed HTTPS confidential exchange service is configured, so no successful live Pinterest login or write action is claimed. Secrets belong in the service environment or platform secure storage, never exported preferences.

## Reproduce checks

Clone the six repositories as independent siblings under one development directory. Each client pins its engine Git revision. Use the README in each repository for native prerequisites and exact platform build commands.

Engine checks executed on Windows:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
```

The separate opt-in live test consumes provider quota:

```sh
cargo test --test provider_fixtures live_provider_searches -- --ignored --nocapture
```

Installer checks executed on Windows:

```sh
cargo fmt --all --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
python -m unittest discover -s scripts -p 'test_*.py'
cargo build --locked --release
```

Local mock HTTP tests need permission to connect to their loopback test servers. A sandbox denial is not an API regression; rerun with the required local network permission and record the actual result.

## Artifacts and measurements

Final distribution belongs in the Installer repository. No production release has been published, and no production signing certificate or signed-update trust anchor is provisioned. Locally generated archives and MSIX files are explicitly unsigned. Test manifest signatures use temporary test keys and do not establish publisher trust.

The initial Slint Windows executable at `38fe64c` is 25,545,728 bytes, SHA-256 `edf77a470c0ebac67a95defa2c367322630ee3b1ad9f302aefcd5f3926d7527e`. Its verified [benchmark records](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/tree/main/docs/benchmarks) include one observed run: window creation 163 ms, first provider response 108 ms, first decoded thumbnail 152 ms, sampled peak working set 52,146,176 bytes and CPU 578.125 ms. These are distinct measurements, not first-paint or GPU timings. Network/cache variability and sample count limit comparisons; no equivalent Flutter comparison is claimed yet.

The unsigned Installer tools archive at `8a1e0d2` is 13,506,722 bytes, SHA-256 `6ed86015947fe16af7e6f5db1ad685362a5dae8afb4d066ab227c69eb64cab90`. It contains tools, corresponding source, SBOM, audit and license inventory. Missing target-specific license records still require review before distribution.

## Remaining release work

- Finish and push client integration, platform builds and native workflow checks.
- Reconcile all six CI results and inspect generated graphical snapshots.
- Execute available Linux package and Wayland checks; distinguish recipes from built packages.
- Measure equivalent Rust/Flutter workloads and extended browsing memory; record unavailable GPU measurements explicitly.
- Complete accessibility, settings/filter and offline/failure coverage, preserving honest unsupported-capability labels.
- Review dependency maintenance warnings and missing license records; configure authorized provider apps and production signing separately.
- Verify centralized artifact provenance, checksums and signed metadata before any production publication.

The engine audit reports zero known vulnerabilities and three upstream maintenance warnings; the Installer reports zero vulnerabilities and seven maintenance warnings at this checkpoint. Audit success does not replace threat-model, FFI, decoding-budget or platform review. See each repository's security and verification documents for practical limitations.
