# Verified development status

## Current checkpoint, 2026-12-12

Yasomi remains in active development. This is an evidence report, not a production release announcement. Builds, formatters, tests, native GUI execution, packaging and measurements run on GitHub-hosted runners. The owner's PC is used only for source/document edits and lightweight Git/Actions coordination.

Only the exact revisions and gates below are verified. Default branches and feature checkpoints are distinguished deliberately; a later commit or an older artifact does not inherit these results. The [full requirement ledger](REQUIREMENTS.md) retains the original scope and open work.

| Component | Verified main | Other verified or active work |
| --- | --- | --- |
| [Engine](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine) | [2969162](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/commit/2969162203cc2038af24d9dcfe6b61a07ede3d07), full [48962324217](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/48962324217) | Documentation-only follow-up: program/lock are identical to the tested client pin906. Exact75 Windows/77 Linux units, recorded-response and real vaults, strict lint/release/audit/secrets are recorded. README distinguishes declared minimum Rust1.95 from hosted toolchain evidence. No client repin is needed for documentation. |
| [Desktop Rust](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust) | [bcd77ac](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/commit/bcd77acc81cbe64fbb06267816a7549aceee8460), full [48961294698](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/actions/runs/48961294698) | Existing Windows/Linux, renderer/live/benchmark and bounded restore/offline/corrupt-store/memory fixtures passed. Actual offline PNG independently inspected after fixing page0/raw JSON. A source audit found remaining account presentation/Home status, report links, grid animation, loading/transitions/custom scrollbars, splash/tray assets and stronger failure/scroll evidence. The separate Native UX batch is unqualified until its own hosted pass. |
| [Desktop Dart](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart) | Older `97954b6`; feature integration remains unmerged | Curated Engine906/Serde230 [84283bb](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/commit/84283bbf31028df7d3bdd7118d65a07e7cb73613) passed full48961431641, including full attribution and truthful enqueue feedback. [64ccb73](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/commit/64ccb7398d5bb6d24bb250405a87a71f6e975f0a) then passed full48963083105 with independent provider stars, persistence/reset/restore, near-budget preflight and pending-reset privacy/cache rollback. Further folders, network/settings and account/UI work is separately under qualification. |
| [Mobile Dart](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart) | Older `9d32142`; feature checkpoints are separate | [1254836](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart/commit/1254836f872f22b9f0e22e3fa0d75e923561669a) passed full [48632522352](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart/actions/runs/48632522352): universal/split APK/App Bundle and all three ABI checks, API35 emulator native catalog/Keystore/gallery/share and real permitted-download/duplicate/cancellation/persistence workflow. The curated230 batch is separate. ARM binary checks do not claim physical ARM runtime testing. |
| [Installer](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer) | [9fbcdab](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/commit/9fbcdabb70c9e5ef95d650672ae52798bccfb18f), full [48962968680](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/48962968680) | Full Windows/Linux/audit/secrets and existing installer protections passed. Target+actual-host Cargo inventory fixes selected host-build coverage; all four diagnostic Native/Flutter Windows/Linux source-only notice reviews passed48962225161 at e4/842. Bounded Android archive/POM inspection tests passed, while complete Maven text bindings/SBOM await actual producer output. This is separate from historical release-copy lifecycle48638393938 and final packages. |

Flutter desktop [PR1](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/pull/1) remains open at exact `fc54636620d383dfebdcfbb9171ddb50796c95a3`, pending its explicit merge decision. That decision is not bypassed by pushing the same changes to main. Further tested features remain available on their source branches while integration is prepared.

Earlier Desktop8dbbe1a/Mobilecc9ebc3 candidates failed analysis and remain recorded failures. The shared correction qualified Desktop842 and later64 as described above. Mobile63 passed formatting, analysis and Flutter tests, but its first release attempt received Maven HTTP429; the same-source failed-job retry remains distinct from success. Complete Android runtime inventory has not yet been emitted. Final app features and packages do not inherit checkpoint results.

## Providers and accounts

The eleven implemented native search adapters are Openverse, NASA, Art Institute of Chicago, Wikimedia Commons, Safebooru, Wallhaven, Internet Archive, the Met, Yande.re, Konachan and image posts on lemmy.world. At exact source `a9917b8`, all eleven passed the opt-in hosted public API check [48559336781](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/48559336781) on 2026-12-10 in 26.28 seconds. That duration is a provider-liveness test, not a client benchmark. Safe-only is the default; unknown ratings are excluded and unrated archival services need the explicit unrated setting.

All thirty provider decisions, official references and access limitations are in the [provider matrix](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/blob/main/PROVIDERS.md). Cards and credential labels do not imply an implemented native adapter. Restricted integrations remain disabled or explicitly external-browser-only until their access and policy requirements are satisfied.

Pinterest's optional confidential OAuth service and read-only account/lifecycle code have deterministic protocol/security tests, with real Windows/Linux vault and Android Keystore proofs. Approved-app live login, deployed production service, write-scope actions and production credentials are not claimed. Basic public searches require neither a Yasomi account nor that service.

## Packaging, measurements and remaining work

Final distribution belongs only in the Installer repository. Current artifacts are development candidates with exact source/checksum/signing evidence, not a production release. Production OS certificates and signed-update trust are not provisioned. The Android release-copy lifecycle is distinct from Debug integration tests and from the final curated230 package gate. ARM/AAB inventory checks are distinct from x86_64 runtime evidence.

The matched Rust/Flutter comparison is pending final current-source producers. Both clients are aligning schema2 normalized-response and preview-byte measurements; legacy thumbnail fields measured different boundaries and must not be used for ratios. Native event-loop startup begins inside `app::run`, excludes OS loader time and does not measure first paint. Sampled CPU/working set, renderer, network/cache variability, screenshot waits and unavailable GPU measurements must remain explicit.

Remaining available work includes full Mobile provider-favorite qualification, required account/presentation/branding work, full settings and atomic settings-growth preflight, truthful queue acknowledgement and provider-folder organization, extended browsing/offline/corrupt-data/low-memory coverage, final exact-source package/license/SBOM qualification and the eleven-category completion report. Android Java/Kotlin runtime inventory and full notices are being added; Cargo/native inventory and Flutter NOTICES.Z alone are not presented as complete APK dependency coverage.

See each repository README for tested platform prerequisites and build/check commands. Public cross-repository artifacts are collected with scoped job access; no broad personal OAuth credential is copied into CI. No production release or unsupported provider success is promised.

<details>
<summary>Historical checkpoints before 2026-12-11</summary>

## Historical hosted checkpoint, 2026-12-08

This section supersedes the older checkpoint below. Builds, formatters, tests, native GUI execution, packaging and measurements run on GitHub-hosted runners. The owner's PC is used only for source/document edits and lightweight Git/Actions coordination; it is not a self-hosted runner.

The December 6 RustSec JSON advisories require `serde_json` 1.0.157 or later. Engine, native desktop, Installer and both Flutter Rust-wrapper lockfiles use Actions-generated source patches. Withdrawn `pin-project-lite` versions must also be replaced with 0.2.19 or later. The Engine's complete current-source checks passed; client and packaging gates remain independent. Historical audit passes do not cover newer advisories. Do not distribute or merge pending clients until their current-source platform, audit and secret-scan gates pass; no advisory is being ignored.

| Component | Current main checkpoint | Current hosted work |
| --- | --- | --- |
| Engine | `043ebab2b261a5cf013ddc20ca7e6a894359b3d0` | Program source pin `2fd98de` passed full Windows/Linux/release/audit/secret and temporary Windows vault gates in [run 48063696471](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/48063696471): 71 unit tests and one recorded-response test. CI/docs-only follow-up passed run 48067761779. All eleven public adapters passed opt-in hosted run 48067083769 in 20.48 seconds; that is test duration, not a client benchmark. Patched dependencies, NAT64 classification, filter-qualified sources, download cancellation and storage preservation are covered. Three Secret Service maintenance warnings remain disclosed. |
| Desktop Rust | `50e56e751e072d79385e2cf87d114d1120d58d8f` | Full hosted Windows/Linux run 48063506036 passed startup/privacy, actual UI Automation, live workflow, X11/Wayland, renderer/font, audit and secret gates. The startup database-lock issue is fixed. Parent inspected its real screenshots and identified crowded small-window controls; tested feature branch 47aa487 includes compact controls and fair Hybrid page windows, with a strengthened queued-preview regression still pending before merge. |
| Desktop Dart | `97954b6c9c805c58a8defa671f388e0efef1b9c4` | Feature checkpoint `fc54636` passed full hosted Windows/Linux run 48066037713 with final-engine pin, patched dependencies and source/Unicode filter corrections. PR 1 integration remains owned by the client work stream; download/search pre-registration, failed-page retry and subsequent features are separate pending work. |
| Mobile Dart | `9d321421e8fa73ce44dfd0d1d7e5971e596ce538` | Feature checkpoint `febae5d` passed hosted audit, builds/ABI checks and real emulator native/live assertions in run 47866689321. Its screenshot collector could accept an adb error as a file; those files are not valid graphical evidence. Strict PNG/workflow validation and final-engine integration require a new hosted pass. |
| Installer | `7fe5dd72c8da6b863319ce487c011b197f69798d` | Hosted Windows native install/upgrade/self-uninstall and all five Linux formats have real lifecycle evidence for identified historical clients. Current client artifacts require renewed security gates and exact-source packaging; matched-runner Rust/Flutter measurements are being prepared. |

Public cross-repository Actions artifacts were retrieved successfully using the job's scoped token. No broad personal OAuth credential was copied into CI. No production release has been published. Production signing/update trust and approved Pinterest credentials remain unavailable. Continue the [full completion ledger](REQUIREMENTS.md), including unrelated features that can be implemented without those credentials.

## Historical checkpoint, 2026-12-04

Checkpoint: 2026-12-04. This is development evidence, not a production release announcement. Client changes still under test or awaiting push approval are identified separately from pushed revisions.

Execution update, 2026-12-05: the owner requested hosted GitHub Actions for all subsequent builds, tests, graphical runs, packaging and benchmarks. Local work is limited to edits and lightweight Git/Actions coordination; the local emulator and idle Docker helper were stopped. The [completion ledger](REQUIREMENTS.md) preserves the remaining full scope and the evidence needed for the final audit.

| Repository | Verified pushed revision | Evidence |
| --- | --- | --- |
| [Engine](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine) | `44cb54efb1a538d59bf00958c57534959c8e6e85` | Local 67 unit tests, one recorded-response test and strict Clippy passed; eleven live providers passed in 12.42 seconds. Predecessor `3a09aec` passed Windows/Linux/secret-scan CI and real Windows Credential Manager regression. New filters CI exposed a Rust 1.100 lint difference; correction under verification. |
| [Desktop Rust](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust) | `407c9b81da9138f1792911847dd61793d420ea35` | Windows/Linux native, X11, headless Weston Wayland, presentation, audit and secret-scan CI all passed. Source grouping, ordering and cache controls included. |
| [Installer](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer) | `a9e3bb814f6f0dfe8a60847f2436c2f33c0253b2` | Signed update core, verified offline installation and actual desktop install/launch/upgrade/tamper/uninstall tests. New package/font/path fixes remain local pending approval. |
| [Desktop Dart](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart) | `b5b713c498fe446ae52e94d2baf2429830328be3` | Analyzer, 18 Dart and five Rust-wrapper tests passed; real Windows integration verified eleven native providers, reserved-address rejection and a temporary OS-vault round trip. Predecessor `54add99` passed Windows/Linux/secret-scan CI. |
| [Mobile Dart](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart) | `40f8ad53f1ebb9da72fc05bbcba94139876eed91` | Actual Android 35 emulator integration and temporary Keystore round trip passed. Universal APK/AAB contain all three required native ABIs; CI artifact builds passed before the emulator-path correction, whose rerun is active. |

The Slint desktop's local `99a4138` adds tested signed updates, account lifecycle guards, an older Linux build baseline, bundled OFL font and accessibility fixes. It passed 24 local tests plus actual Windows UI Automation activation and font-free software/FemtoVG checks, but its push approval remains pending. Installer local `85e51da` passed 18 standard Rust tests, both opt-in native/registry checks, 17 Python tests, strict Clippy and release rendering; its push approval remains pending too. Flutter local preference/history/grid/collection-cover changes and the shared filter controls are still being verified. Passing widget tests alone does not establish platform execution.

Shared metadata filters preserve all duplicate sources and distinguish missing metadata, creation dates and publication dates. They do not advertise unsupported provider query parameters; client wiring must pass its own workflow tests before release.

Earlier Desktop8dbbe1a/Mobilecc9ebc3 candidates failed analysis and remain recorded failures. The shared correction qualified Desktop842 and later64 as described above. Mobile63 passed formatting, analysis and Flutter tests, but its first release attempt received Maven HTTP429; the same-source failed-job retry remains distinct from success. Complete Android runtime inventory has not yet been emitted. Final app features and packages do not inherit checkpoint results.

## Providers and accounts

The eleven implemented search adapters are Openverse, NASA, Art Institute of Chicago, Wikimedia Commons, Safebooru, Wallhaven, Internet Archive, the Met, Yande.re, Konachan and image posts on lemmy.world. The Lemmy integration explicitly uses that instance and discloses its 18+ terms. Safe-only is the default, and unknown ratings are excluded. Archival services without ratings require the explicit unrated setting.

All 30 provider decisions have [official references and restrictions](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/blob/main/docs/PROVIDER_TERMS.md). Provider cards do not imply native integration. Key-backed APIs remain disabled without authorized credentials and implemented policy compliance. Pexels and Unsplash remain browser-only because their current API rules restrict this use case. Tenor's API is discontinued. GIPHY and KLIPY are disabled; their ordering, delivery, attribution, caching and advertising restrictions must be met before enabling them.

Pinterest has deterministic OAuth exchange/refresh, state/expiry/replay and account-isolation tests. No approved app or deployed HTTPS confidential exchange service is configured, so no successful live Pinterest login or write action is claimed. Secrets belong in the service environment or platform secure storage, never exported preferences.

Private vulnerability reporting is enabled and was verified for all six repositories on 2026-12-04. Native refresh/disconnect coordination, separate incompatible client vault namespaces, decoded media budgets and cancellation are covered by implementation and regression tests; these do not constitute a complete independent security audit.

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

</details>
