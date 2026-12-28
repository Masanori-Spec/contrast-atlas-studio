# ContrastAtlas Studio — v0.1.0 development preview

[Download the development ZIP](ContrastAtlasStudio-v0.1.0-dev.zip) · [SHA-256 sidecar](ContrastAtlasStudio-v0.1.0-dev.zip.sha256)

[日本語](README.md) · [MIT](LICENSE)

**Explain the downstream impact of a color edit across modes, declared usages and protected roles.** A local design-system workbench for independent UI creators maintaining a small named color system. Primitive edits propagate through semantic aliases into multiple foreground/background usages. The product connects mode assignments, declared thresholds, protected colors, finite candidate repair, checkpoint impact, review and verifiable CSS/JSON handoff.

**Development preview; actual browser acceptance gate OPEN.** Node core/virtual DOM, independent Python exact arithmetic, local HTTP and 4096-candidate finite search passed. Dot cloud has no executable Chromium; actual script exited 77. Official free standard GitHub Actions workflow includes real-browser and independent CSS consumption tests. Actual browser rendering/computed CSS/IndexedDB, manual screenshots, physical phones, other browsers and manual screen readers unverified. Not a formal release.

## Run

Python 3.10+ and browser, Node 20+ for tests. No runtime packages, accounts, API keys, remote assets or services.

    python3 tools/serve.py

Open http://127.0.0.1:8767/. Local HTTP, not file://. Japanese default, English switch. Persistence is browser-profile/origin-specific; export backups separately.

## Synthetic Prism UI demo

Entirely original abstract UI colors: two modes, twelve tokens, 24 explicit assignments, ten declared checks. Initially six numerical passes and four fails. No real app or person/private material.

1. **Overview:** confirm replacement and load demo.
2. **Modes & tokens:** inspect primitive muted / accent and semantic caption-text / border / button-bg alias paths. A new mode requires every assignment. Missing paths and cycles hold.
3. **Usage pairs & locks:** explicit foreground/background and target in chosen modes. Light caption, border, button, dark caption below minimum. Resolved focus colors protected in both modes. Opaque SVG examples with codes/ratios outside the visual.
4. **Finite repair plan:** 72 combinations, eight feasible. Minimum changed assignments then sum of absolute RGB code deviation then lexical vector: three edits, distance406 (dark muted #9BA5B8, light accent #575AC6, light muted #707070), both focus roles preserved. Explicitly confirm and apply after full recompile.
5. **Checkpoint impact:** three direct color edits, five indirect alias changes, five changed usage witnesses, four resolved failures.
6. **Review & export:** approve ten current certified numerical pairs with reason. All declared checks reviewed, tokens resolved and locks preserved for reviewed packet/CSS; otherwise diagnostic packet only. Filters do not narrow all-ready review or export.
7. **Backup & recovery:** full audit/backup and previous snapshot. Verify received packet and historical applied repair proof by reconstruction.

## Engineering

- Opaque RGB8 #RRGGBB and same-mode @token aliases, every mode explicit. Missing/cycle paths held, even unused invalid token blocks reviewed CSS. Narrow custom schema, not DTCG-compatible or arbitrary CSS parser.
- Certified relative luminance interval: rational transfer or BigInt exact fifth-power comparison for nonlinear 12/5 exponent; S=10^18. Ratio bounds compared through integer cross multiplication against threshold milli. PASS only when lower ≥ target, FAIL when upper < target, otherwise UNCERTAIN/HOLD. Outward six-digit display. #777777 on white fails 4.5, #767676 passes. Independent Python Newton integer root certificates and high-precision Decimal sanity.
- Finite planner edits only selected literal slots using user-enumerated candidate colors plus original. Precompute alias terminal endpoints; exhaustive checks of all declared thresholds, protected roles; Python independently re-resolves each full graph. Minimize changed slots, then absolute RGB-code distance, then lexical candidate vector. Not perceptual distance or unrestricted optimum. Unknown graph, budget or infeasibility ⇒ HOLD with no partial plan.
- Recompile exact world-bound receipt before explicitly applying. Retain complete before-world, plan, resulting-world SHA and reason of every applied repair. Packet rederives every historical optimum and current plan; a coherently edited hash does not bypass reconstruction.
- Review bindings cover pair declaration, both alias paths/resolved colors and numerical proof; changed evidence stales previous review. Checkpoint evaluation separates direct assignments vs indirect resolution and newly held/resolved checks.
- Complete packet contains world, checkpoint, roles, usages, locks, reviews, audit, current and historical plan and manifest. Reviewed CSS only after all current gates; resolved --ca-<token> variables under explicit data-contrast-mode selector. No arbitrary CSS or full screen conformance.
- Atomic IndexedDB current/previous snapshots with optimistic prior hash. No silent overwrite if another tab saved; unsaved backup and reload. Explicit recovery clears reviews where applicable; audit and applied-plan history remain. Seven bilingual responsive views, labelled controls and keyboard table scroll, strict CSP, native SVG color attributes and safe text DOM.

## Verified development evidence

- Node 22 tests pass: all 256 channel certificates, exact black/white/borderline cases, alias cycles/missing paths, finite optimum/locks/budget, stale, historical proof tamper, export gate, seven routes × two languages × three virtual-DOM states including labels and SVG, backup integrity.
- Independent Python: 26 synthetic packets / 260 usage records (19 diagnostic, 7 reviewed), 256 channel intervals, 1000 pair certificates plus high-precision Decimal sanity, complete independent graph re-resolution of 4096 candidate benchmark. Coherent rewritten CSS and manifest digest refused.
- Synthetic 4096-candidate Node experiment (not browser): six slots × four choices, 64 feasible, six edits, RGB code distance 1044, six reviewed. Observed search47ms, revalidate/apply/review59ms, packet46ms, 21,536B. Device/graph dependent.
- HTTP15 exact files, CSP/referrer/DNS/content-type pass. Actual local Chromium absent, exit77. Ten-check browser gate prepared: explicit color editing, actual SVG computed fill, protected HOLD, 72-candidate plan/apply/review, actual downloaded CSS independently consumed by local HTML (6 elements/10 computed CSS properties), Python complete recompile, real isolated-context restore/checkpoint/previous/two-tab conflict, 56 responsive (4 widths ×2 languages ×7 routes), 14 accessible-name views and local table keyboard scroll, 4096 browser oracle, no outside requests/page errors. Actual results pending. Gate details (ZIP: ContrastAtlasStudio/docs/CI-BROWSER-GATE.md).

Reproduce:

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/demo-diagnostic.json
    python3 tools/verify_packet.py examples/demo-reviewed.json
    python3 tools/check_http.py
    node --input-type=module -e 'import {performanceExperiment} from "./tests/browser-perf.js";console.log(JSON.stringify(await performanceExperiment()))'

With already installed official Chromium:

    CONTRASTATLAS_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/contrastatlas-browser

[Prepared CI workflow](.github/workflows/browser-ci.yml): public repository only, standard Ubuntu 24.04 hosted runner, contents:read, 20-minute timeout, no paid/cache/artifact upload, official pinned Playwright 1.62.0 Chromium. Exact named ZIP sidecar, source manifest, root/embedded workflow and package version verified before tests.

## Scope and limits

Only declared opaque 8-bit sRGB colors and pairs. No image pixels/gradients/alpha/compositing/color management/HDR/other spaces/shadows/anti-aliasing/fonts/color perception/dynamic or real pages/arbitrary CSS. No whole-product WCAG or legal conformance claim. Author determines applicable thresholds/adjacency and tests actual interfaces with appropriate assistive technology. Visual is a color sample, not deployed app. No validated customer demand/WTP or external design-tool interoperability.

6 modes, 96 tokens, 240 pair definitions, 576 locks, 8 editable slots with up to 8 listed colors plus original, 5000 combinations and declared work 2,000,000; 10 applied receipts, cumulative declared work 4,000,000; 10000 events, 20 MiB backup, 40 MiB packet. Refuse unsupported/over-budget, not silently truncate or call partial pass. Preview first24 and ledger table first100 retain full evidence through packet/selectors. Not a hostile-file scanner. Synthetic nonconfidential UI colors only. Complete backups/packets contain original color information and reasons; not redaction/encryption. SHA integrity is not authenticity or proof of design quality.

Exact math and architecture (ZIP: ContrastAtlasStudio/docs/ARCHITECTURE.md) · Primary sources and prior work (ZIP: ContrastAtlasStudio/docs/PRIMARY-SOURCES.md) · Diagnostic example (ZIP: ContrastAtlasStudio/examples/demo-diagnostic.json) · Reviewed example (ZIP: ContrastAtlasStudio/examples/demo-reviewed.json)
