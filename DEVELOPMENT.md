# Verified development status

## Current checkpoint, 2026-12-17

The shared Engine and all three client release builds have passed hosted qualification. The eleven public adapters passed a fresh live check on the Engine revision pinned by those clients. The centralized Windows candidates for both individual desktop editions, their five Linux formats each, and the Android candidates passed their corresponding hosted package and lifecycle checks.

The [release qualification record](RELEASE-QUALIFICATION.md) links the exact revisions, packages, test evidence, paired Windows measurements, and build instructions. The combined Windows setup passed real installation, launch, upgrade, rejection and removal with both editions. Flutter desktop's current release candidate is tested on its qualification branch. Its open pull request still needs the main-branch integration decision. Production signing and approved live Pinterest credentials remain unavailable.

## Earlier checkpoint, 2026-12-16

The goal remains active. All builds, SDKs, tests, graphical execution, packaging and measurements run on GitHub Actions. Final application packages, matched measurements and the completion report are still pending; earlier packages do not establish final-source qualification.

| Component | Latest source and evidence | Remaining gate |
| --- | --- | --- |
| Engine | Main `a22a441418cd8b27371f9e2d1c976ee7eb963c04`, full [49542362814](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/49542362814) passed: 79 Windows/81 Linux unit tests, recorded-response fixtures, real OS-vault lifecycles, release/lint/audit/secrets and both runtime provider-registry comparisons. Wallhaven search admissions now use 1,400 ms spacing against the documented 45/minute limit. | Final clients must independently qualify their exact a22 pin. Search admission pacing is not an IP-global quota covering unrelated applications or every HTTP attempt. |
| Native desktop | Main `30ac890d21e2ebd1a9dfdba521f7f0620b22986d`, full [49542735767](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/actions/runs/49542735767) passed actual interrupted-response cleanup and fresh retry on both OSes. Account error/cursor/avatar continuity was qualified at `0de48960f1263241d95b5308c672ec5766e1cec2` in [49343267139](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/actions/runs/49343267139). | Actual extended scrolling and Home resume/a22 source are running separately in [49865720197](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/actions/runs/49865720197) and [49866311775](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/actions/runs/49866311775). Pending checks are not passes. |
| Flutter desktop | Combined a22 candidate `91fab1e4fd09ba7ffc9a9e97ab532b387bfe9fe7`, [49866297237](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49866297237) is running. Earlier full C5 source `461d2d27c1fb01729acf5e4ff0eeae11726a48b9` passed [49540190492](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49540190492). | Final whole-source platform qualification, enabled-GIF constrained release proof, integration and central packaging. PR1 remains held as described below. |
| Flutter Android | Combined a22 candidate `79ca1cb8897f65d0849ab5e1cfe5fc45388db8d8`, [49866320174](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart/actions/runs/49866320174) is running. Earlier `7e65d734f0e4d095315dbccc866b437b8478f1a6` passed [49543407918](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart/actions/runs/49543407918), including real scrolling and API35 OS trim/reload. | Final exact-source APK/AAB, emulator qualification, central lifecycle and license bindings. ARM archive inspection is distinct from physical ARM execution. |
| Installer | Main `c1d086683b30a4560360716e12f3bae5c5132574`, full [49344827467](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/49344827467) and main [49540101716](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/49540101716) passed. Exact engine-source gates and the embedded installer GUI's separate selected notice graph are implemented. | Normal graphical Install automation at `a8758f37314093fa63c199c5d29fa5eff1207cee` is running in [49865875591](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/49865875591), initially with inert fixture payloads and runner-only ephemeral trust. Real final payload qualification remains separate. |

Both Flutter clients now contain the independently reproduced and repaired false/throw/overlapping preference-write handling, a bounded two-active/eight-waiting cancellable decoder queue, optional two-player visible GIF previews, reduced-motion/lifecycle handling, skeletons/transitions/desktop scrollbars and opt-in last-provider remembrance with Home still initial. The real scrolling test exposed a codec disposal race; its fix defers disposal only while the native frame callback is in flight and rejects stale frames. Full persistence qualifications passed at Desktop `72d42182f1589f2f61b801c7eb68c2ffcae76566` / [49342262094](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49342262094) and Android `13be32a02759898684311c2ecedfb3107c258a6d` / [49342267916](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart/actions/runs/49342267916), attempt2 after a recorded Maven429. Legacy multikey preferences are not claimed crash-atomic.

Actual Linux release account/offline screenshots and constrained browsing passed at `d1d6438862e6919c9ed7943f34b6410805e8925f` in [49341894608](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49341894608), plus full standard [49341894567](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49341894567). Production account widgets used explicitly injected vault/page/image fixtures, not approved live OAuth. The earlier grid proof used default static previews. New exact source `202fb0e5f7d216c27a1416660c02d4541959606c` enables the real GIF grid and asserts decoding/playback budgets throughout 360 scroll changes and complete lease disposal. Its [49868388394](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49868388394) is running; the preceding candidate failed formatting before execution. No animated endurance result is claimed yet.

All eleven native public adapters passed the opt-in live check at exact `bf6ae7d887e7beea44c539b640a3a5e20a756800` in [49343681300](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/49343681300), 17.03 seconds. This is a liveness-test duration, not a benchmark, and is not relabeled as an a22 live run. The [December15 official-source review](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/blob/main/docs/PROVIDER_REVIEW_2026-12-15.md) preserves all thirty access decisions and identifies policy bodies that could not be freshly read; no new permission or integration is inferred. Runtime registry-to-matrix comparison passed on both OSes. Approved Pinterest application/service, provider credentials and production signing/update trust remain external limitations.

## Historical checkpoint, 2026-12-14

Yasomi remains in active development. Builds, formatters, tests, native GUI execution, packaging and measurements run on GitHub-hosted runners. The owner's PC is used only for source/document edits and lightweight Git/Actions coordination.

Only the exact revisions and gates below are verified. Final client integration, release candidates and the completion audit remain open. The [full requirement ledger](REQUIREMENTS.md) preserves the original scope, historical failures and remaining work.

| Component | Verified source | Evidence and limits |
| --- | --- | --- |
| [Engine](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine) | Program `c5dc8e1caab4ac143f0fc38a6947b89539628049`; documentation main `bf6ae7d887e7beea44c539b640a3a5e20a756800` | Full program [49154245612](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/49154245612) and documentation [49155346121](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/49155346121) passed. 78 Windows/80 Linux units, recorded-response and real OS-vault checks, strict lint/release/audit/secrets. Account GETs now preserve authorization, delta/date Retry-After and cancellable provider cooldowns across client/account replacement. Clients must qualify the new exact C5 program pin. |
| [Desktop Rust](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust) | Main `aff21daa6108d1042bfc7aa1e82a1ce55bd4e640` | Full feature [49153290838](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Rust/actions/runs/49153290838) and main49154291829 passed. The earlier repeated9a Windows failure was external helper preparation consuming the app watchdog. Helper setup now precedes app launch; three independent PID/HWND-scoped menu/viewer runs passed with the original20-second watchdog. Account error/cursor/avatar continuity, interrupted-stream and longer browsing proof remain active work, including the C5 pin. |
| [Desktop Dart](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart) | Main remains older `97954b6`; combined feature `8f3b1c7df9cb312e61c1bd71171b01243000dc28` | Full [49101018917](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49101018917) passed private account presentation, native preferences/disk backup restore, Engine-backed IDNA URL normalization and retained favorites/network/provider folders. Separate report branch79 passed [49099429561](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49099429561); branding243 passed full [49151006204](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/actions/runs/49151006204) and hosted artwork reproduction49151005927. Integrate and requalify final source. |
| [Mobile Dart](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart) | Main remains older `9d32142`; combined feature `c041464c8f6f7de160f3c5a6a12dd9ad88f69f38` | Full [49101019672](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart/actions/runs/49101019672) passed Android packages/ABIs and actual emulator workflows with the combined account/URL/preferences features. Separate report branchcf passed [49099436587](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart/actions/runs/49099436587), attempt2 after recorded Maven429. Legacy splashdba passed full Android packaging and emulator qualification in [49150701703](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Mobile-Dart/actions/runs/49150701703). ARM binary inspection does not prove physical ARM execution. |
| [Installer](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer) | Qualified implementation `7140b898254bacde2b4f6f289a1ae3a5c8c1dc62`; documentation main `c4f1da3e83cb412cfbbc89269eb68354552d6b81` | Implementation full [49154938597](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/49154938597) and exact57-source bootstrap [49154956259](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Installer/actions/runs/49154956259) passed. Current unsigned Installer-only ZIP/MSIX, all four PE signature states, 322 selected notice records, extraction/hash checks, real GUI/CLI and ephemeral test-copy MSIX install/remove have evidence. No client payload or production trust is implied. The documentation-main recheck and explicit-engine final-source gates remain separate. |

Flutter desktop [PR1](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Desktop-Dart/pull/1) remains open at exact `fc54636620d383dfebdcfbb9171ddb50796c95a3`, pending its explicit merge decision. That decision is not bypassed by pushing the same changes to main. Further tested features remain available on their source branches while integration is prepared.

Report controls open the selected image's original source after confirmation; Yasomi does not submit a report. Provider-folder proof includes captured queue roots, completed-file identity, Android MediaStore `Pictures/Yasomi/provider`, legacy flat-export compatibility and wrong-provider/path-escape rejection. Branding previews are artwork, not application screenshots; a tray asset does not prove a running tray service. Earlier failed candidates and Maven retrieval failures remain recorded in the ledger rather than being relabeled as passes.

## Providers and accounts

The eleven implemented native search adapters are Openverse, NASA, Art Institute of Chicago, Wikimedia Commons, Safebooru, Wallhaven, Internet Archive, the Met, Yande.re, Konachan and image posts on lemmy.world. At exact source `a9917b8`, all eleven passed the opt-in hosted public API check [48559336781](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/actions/runs/48559336781) on 2026-12-10 in 26.28 seconds. That duration is a provider-liveness test, not a client benchmark. Safe-only is the default; unknown ratings are excluded and unrated archival services need the explicit unrated setting.

All thirty provider decisions, official references and access limitations are in the [provider matrix](https://github.com/Yasomi-Image-Search/Yasomi-Image-Search-Engine/blob/main/PROVIDERS.md). Cards and credential labels do not imply an implemented native adapter. Restricted integrations remain disabled or explicitly external-browser-only until their access and policy requirements are satisfied.

Pinterest's optional confidential OAuth service and read-only account/lifecycle code have deterministic protocol/security tests, with real Windows/Linux vault and Android Keystore proofs. Approved-app live login, deployed production service, write-scope actions and production credentials are not claimed. Basic public searches require neither a Yasomi account nor that service.

## Packaging, measurements and remaining work

Final distribution belongs only in the Installer repository. Current artifacts are development candidates with exact source/checksum/signing evidence, not a production release. Production OS certificates and signed-update trust are not provisioned. The Android release-copy lifecycle is distinct from Debug integration tests and from the final curated230 package gate. ARM/AAB inventory checks are distinct from x86_64 runtime evidence.

The matched Rust/Flutter comparison is pending final current-source producers. Both clients are aligning schema2 normalized-response and preview-byte measurements; legacy thumbnail fields measured different boundaries and must not be used for ratios. Native event-loop startup begins inside `app::run`, excludes OS loader time and does not measure first paint. Sampled CPU/working set, renderer, network/cache variability, screenshot waits and unavailable GPU measurements must remain explicit.

Remaining available work includes Flutter bounded/cancellable queued decoding, visible GIF lifecycle, skeletons/transitions/desktop scrollbars and delayed/failed persistence-write proof; Native account-error/interrupted-stream/longer browsing proof; final combined client integration; final exact-source packages, license graphs and lifecycle checks; matched same-host measurements; and the eleven-category completion report. Selected Android Gradle runtime notices are now qualified for Mobile63, separately from Cargo/Dart/OS coverage. They must be regenerated and bound to final candidate bytes before distribution.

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
