# GridPulse — Progress

**Current sprint:** S4 (Phases 6 + 7) — S0, S1, S2, S3 APPROVED by PO (27-Nov-2026, relayed by Sagar Kalthiya).
Accepted **96/111 pts** (18 stories Done); **US-18…US-22 (15 pts) in review**, awaiting PO acceptance.
**PO:** Mahendra Umath · **Builder:** Claude Code sessions (S0 on Raja Rao Reddy's Ubuntu host; S1–S4 on Sagar Kalthiya's Windows 11 host)
**Last update:** 03-Dec-2026 · `main` = `e4d0221` · GitHub Actions `ci` and `ci-cd` green on `main`.

## Phase status
| Phase | Sprint | Status |
|---|---|---|
| 0 Requirements | S0 | Done — approved |
| 1 Environment | S0 | Done — full Docker stack healthy, smoke test 9/9 |
| 2 Architecture | S1 | Done — approved; ADR-001…006 accepted |
| 3 Detailed design | S1 | Done — approved; LLD updated as built (all 9 components ✅) |
| 4 Development | S1–S4 | Done — generator → bronze → dbt (staging, intervals, marts, anomalies) → GX gates → Postgres publish → Superset; Airflow daily + backfill DAGs; ops metrics, alerts, retention; voltage view |
| 5 Testing | S3–S4 | Done except the 10× performance test — 72 tests, 95% coverage (full suite; unit-only 73%), 84 dbt checks, 11 GX expectations, manifest reconciliation, 14 defects logged and closed |
| 6 Deployment | S4 | Done for CI — `ci` / `ci-cd` workflows green on `main`; one-command demo 658 s. CD deploy step fails (no target VM / secrets configured) |
| 7 Monitoring & handover | S4 | Mostly done — runbook with backfill, rollback and failure-alert drills; completion report; artifact checklist; demo + explainer videos. Retro (US-22) and PO acceptance pending |

## What exists and is verified
| Step | Command | Result |
|---|---|---|
| Generate | `python -m ingestion.generator --days 7` | 3,392,136 events, ~15 s, `_manifest.json` ground truth, deterministic (seed 42, DEF-012 fixed) |
| Bronze | `python -m ingestion.extractors.landing_to_bronze --all` | 48 partitions, 1 file each, idempotent, 1:1 with landing |
| dbt | `dbt build --project-dir dbt_project --profiles-dir dbt_project` | PASS=84 (also inside Docker) |
| Reconciliation | dbt singular tests | 3,392,136 = 3,347,177 kept + 43,439 dups + 1,520 quarantined; Σ hourly = Σ register deltas; feeder = zone = billing = meter totals |
| Anomalies vs manifest | `docs/evidence/sprint_2/anomalies_vs_manifest.txt` | 5/5 spike, 3/3 tamper, 1/1 outage, 0 false positives, 20% control silent |
| GX gates | `data_quality/gx/run_checkpoint.py --suite silver --suite gold` (task `gx_gates`) | silver 6/6, gold 5/5; failure blocks publish |
| Publish | `python -m ingestion.publish.to_postgres` | 8 marts, atomic swap, rows + kWh reconciled (445,848.1140 kWh) |
| Airflow | `gridpulse_daily` (01:30 IST, 3-day lookback), `gridpulse_backfill` (start/end) | backfill 2026-11-20..26 success in 174–225 s; daily scheduled + manual runs success |
| Alerts | `on_failure_callback` on every DAG + `ops.alerts` | failure drill → CRITICAL `task_failed` row; late-data alert fired for 5,971 readings > 3 days late |
| Drills | runbook §§ backfill / rollback | rollback: billing 5,000 → 0 → 5,000 rows, same kWh |
| Dashboard | `python scripts/superset_dashboard.py` | 4 tabs, 9 charts at `/superset/dashboard/gridpulse/` |
| Tests | `make test` | 72 passed, 95% coverage (`docs/evidence/sprint_3/pytest_full_coverage.txt`) |
| One command | `bash scripts/demo.sh` / `make demo` | success in 658 s (in the working copy, not a fresh clone) |
| CI | GitHub Actions `ci`, `ci-cd` on push to `main` | success on `e4d0221` (03-Dec-2026) |

## Merged to `main`
PR #1 release (S0–S3 stories) · #2 handover docs + failure alert · #3 coverage 95% + PO sign-off S2/S3 · #4 SMTP alert test + artifact checklist · #5 e-mail decision (kept disabled) · #6 5-min demo video · #7 6-min explainer video v2 · then direct uploads of `.github/workflows/ci.yml`, `cd.yml`, `main.yml` (03-Dec).

## Decisions (ADR log)
| ADR | Decision |
|---|---|
| ADR-001 | Airflow 3.3.2 LocalExecutor; project venv `/opt/gridpulse-venv` in image; runtime Py 3.13, local tooling Py 3.14 |
| ADR-002 | No Kafka, no Spark — files + DuckDB/Parquet (LITE profile) |
| ADR-003 | Bronze partitioned by **arrival** `dt` + `zone`; 1 file per partition; retention raw 30 d, hourly 13 mo |
| ADR-004 | Daily run for D reloads landing `[D−3, D+1]`, rebuilds intervals `[D−3, D]`; older → backfill DAG + alert |
| ADR-005 | Schema-on-read: raw payload in bronze, one CTE per version in staging, unknown → quarantine |
| ADR-006 | Spike = z > 3 **and** kWh ≥ 8 × trailing mean (z alone flags 4,998 of 5,000 meters) |

Other recorded decisions: alert e-mail stays disabled until an SMTP server is chosen (PR #5); release PR used a merge commit (not squash) to keep per-story history; PO approvals relayed by Sagar Kalthiya on Mahendra Umath's behalf.

## How to run — see README.md and docs/setup.md §2b (Windows)
```bash
make demo                 # Linux/macOS
bash scripts/demo.sh      # Windows Git Bash (Docker Desktop on PATH, MSYS_NO_PATHCONV=1)
```
Dashboard http://localhost:8088/superset/dashboard/gridpulse/ · Airflow http://localhost:8080 · credentials in `.env`.

## Open items
| # | Item | Owner | Status |
|---|---|---|---|
| 1 | PO acceptance of US-18…US-22 (15 pts) | Mahendra Umath | Open |
| 2 | Personal e-mail committed in `.env.example`, `docs/runbook.md`, `docs/completion_report.md` and two tests — replace with a placeholder (`oncall@example.com`); real address only in `.env` | Ishika Sadhwani | Open |
| 3 | CD: deploy job fails at "Deploy over SSH" — needs a target VM + `DEPLOY_*` secrets, or mark CD as out of scope | Ishika Sadhwani | Open |
| 4 | Three workflows overlap (`ci`, `ci-cd`, `cd`); CI runs twice per push — keep `main.yml` (ci-cd) and remove the duplicates | Ishika Sadhwani | Open |
| 5 | 10× (70-day) performance test (US-17 exit criterion) | Raja Rao Reddy | Not run |
| 6 | UI wireframes (final screens exist in `docs/demo/frames/`) | Rituja Kekatpure | Open |
| 7 | Failure + anomaly report e-mails (requested 27-Nov) — blocked on SMTP choice | Sagar Kalthiya | Open |
| 8 | Superset displays timestamps in UTC; data is IST | Rituja Kekatpure | Open |
| 9 | Presentation deck v2 lives outside the repo (Downloads) — add to `docs/presentation/` | Mahendra Umath | Open |
| 10 | `docs/artifacts_checklist.md` row 2 still says CI is local-only — now on GitHub and green | Ishika Sadhwani | Open |
| 11 | Retrospective + roadmap (US-22) | Mahendra Umath | In review |

## Next steps
1. PO review of S4 (US-18…22) → APPROVED or change requests; update `velocity.md` S4 row.
2. Fix open items 2–4 (PII placeholder, CD scope, single workflow) in one PR.
3. Run the 10× performance test and record it in `docs/test_results.md`.
4. Add the deck to `docs/presentation/`, refresh `docs/artifacts_checklist.md`, re-export the backlog.
