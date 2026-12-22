# StateTree & AI Inspector Pro (v1.0.0)

**Commercial-grade Editor-only static auditor, atomic undoable auto-fixer, dependency topology exporter, headless CI SARIF 2.1.0 commandlet, and zero-intrusion live PIE transition & thrash timeline for Unreal Engine StateTree & AI workflows.**

- **Documentation:** https://richdaddycruise.github.io/statetree-inspector-pro-docs/
- **Support & Issue Tracker:** https://github.com/richdaddycruise/statetree-inspector-pro-docs/issues
- **Supported Unreal Engine Versions:** UE 5.4, 5.5, 5.6, 5.7, 5.8, 5.9
- **Architecture:** 100% Editor-Only (`Type: Editor`, `LoadingPhase: Default` — Zero Runtime Footprint)
- **Pricing (Epic Fab):** `$39.99` Personal | `$149.99` Professional

## Key Capabilities

- **18 Static Audit Rules (`STA-001` – `STA-018`):** Detects unreachable/dead states, zero-delay infinite transition loops, broken property bindings, schema/context drift, cyclic `LinkedAsset` graphs (iterative 3-color DFS), broken `LinkedSubtree` references, invalid GameplayTags, Blueprint AI component issues, heavy global tick risks, sync asset loads, and naming convention drift.
- **4 Atomic Undoable Auto-Fixes:** Single outer `FScopedTransaction` for batch operations (one Ctrl+Z reverts the entire batch) with Source Control checkout and read-only asset protection.
- **Project-Wide Topology & Dependency Exporter:** Self-contained offline interactive HTML SVG Linked-Asset DAG, cycle highlights, searchable state hierarchy, and JSON export.
- **Zero-Intrusion Live PIE Transition & Thrash Timeline:** Monitors active `UStateTreeComponent` instances during PIE via `TWeakObjectPtr`, highlights rapid ping-pong state thrashing, and exports JSON/HTML snapshots.
- **Headless CI Commandlet (`-run=StateTreeAudit`):** Produces HTML, JSON, GitHub Code Scanning **SARIF 2.1.0**, and Topology reports with deterministic exit codes (`0` pass, `1` threshold breached, `2` invalid arguments).

## Need Help or Found a Bug?

Please open an issue using our [Bug Report template](https://github.com/richdaddycruise/statetree-inspector-pro-docs/issues/new?template=bug_report.md) and include your Unreal Engine version, OS, reproduction steps, and relevant Output Log excerpts.

> Note: This repository hosts public documentation and the issue tracker only. Plugin source code is distributed exclusively through the Epic Fab Marketplace.