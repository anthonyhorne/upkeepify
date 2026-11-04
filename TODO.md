# Upkeepify TODO

## Release Planning

- [x] Adopt semantic versioning rules for `major`, `minor`, and `patch` releases.
- [x] Add a repo script to auto-bump plugin metadata files together.
- [ ] Automate changelog/release note scaffolding as part of the release workflow.
- [x] Automate production zip creation from a release-oriented file list that stays lightweight and WordPress.org-ready.

## End-to-End Lifecycle Gaps

- [x] Add a trustee lifecycle panel on maintenance task edit screens.
- [x] Require trustee estimate approval before a contractor can submit a formal quote.
- [x] Require trustee quote approval before a contractor can mark work complete.
- [x] Notify contractors when trustee approval unlocks their next step.
- [x] Add a trustee action to resolve a resident-reported issue after contractor follow-up.
- [x] Add a trustee action to re-request resident confirmation after contractor follow-up.
- [x] Add lifecycle status columns/filters for pending estimate approval, pending quote approval, awaiting completion, awaiting resident confirmation, and needs review.
- [x] Sync visible task status terms with lifecycle state, especially quote approved, completed, resident confirmed, and resident issue reported.
- [x] Add token revoke/regenerate controls for contractor response links.
- [x] Add a manual resident-confirmation or manual-close path for tasks submitted without resident email.
- [x] Add end-to-end tests covering two contractors, trustee approval selection, quote approval, completion, resident dissatisfaction, contractor follow-up, and trustee resolution.

## WordPress-Free Distribution (Idea — explore next)

Goal: let HOAs without WordPress run the basics + capture cost-of-work and contractor performance, feeding a central API.

- [ ] **Spec Tier 0 (hostless trustee app):** single self-contained HTML/JS file, data in IndexedDB, runs on a trustee's phone offline (reuse existing vanilla JS + PWA service worker). Trustee keys in quotes/final cost/rating; app fires one tiny `POST /benchmark` per completed task.
- [ ] **Define the `/benchmark` payload** (the only data leaving the device): `region, category, type, final_cost, contractor_hash, rating, est_vs_actual_days` — lift field defs from `constants.php`/`meta-registry.php`.
- [ ] **Spec Tier 1 (structured contractor self-submission):** contractor token links must hit a reachable central endpoint (the same hub that stores final cost/perf). No per-HOA hosting either way.
- [ ] **Add a REST surface to the existing plugin** (`register_rest_route`) so Upkeepify-on-Docker can *be* the central hub with no rewrite — currently zero REST endpoints exist. Likely shortest path to working end-to-end.
- [ ] **Central tier hosting:** Docker `compose.yml` (api + db + MinIO/volume + Caddy for TLS). Must be always-on with a domain for the contractor-facing link; trustee/benchmark traffic tolerates downtime via retry.
- [ ] **Optimistic/offline sync model:** trustee writes are single-writer → optimistic local writes + `updated_at` last-write-wins; benchmark POST needs an idempotency key; contractor submissions stay server-authoritative (phone pulls, never pushes over them).
- [ ] **Decide central-vs-per-HOA:** cross-HOA price/perf benchmarking only works with a single central hub (and that ownership/ops cost); per-HOA self-host is truly free but loses benchmarking. Pick one.
- [ ] **Data durability for Tier 0:** single-device risk — add JSON export/import and optional backup to the central API.
- [ ] **Note:** contractor *performance* data is not captured today (only price/estimate/quote); needs a new rating field to make "price-perf" real.
