# Mini Datadog — Final Phase Plan (Phase II, Review 2 / Final Submission)

VIT Bhopal University, B.Tech CSE — Final Year Engineering Project

**Team:** Rahul Agarwal, Diya Garg, Dev Vyawahare, S. Darsan, Brajesh Mohanty

**This is the final phase.** There is no later phase to defer work into. This plan
therefore covers the complete remaining system — automatic anomaly detection, correlation
and incidents, topology persistence, the final dashboard, Docker and Kubernetes deployment,
controlled experiments, system-level evaluation, and the final report and viva. Anything
not delivered here is explicitly listed as future scope, not as "next phase".

**Baseline:** Phase 1 is frozen and working (`CONTRACT_VERSION 1.0.0`), with a live demo.

---

## 1. Phase 1 baseline (what the final phase builds on)

Phase 1 is a real, runnable observability stack, not a slide deck. Verified against the
running code and tests:

| Capability | Status | Evidence |
|---|---|---|
| 4-service call chain + loadgen | **Working** | `mini-datadog-dev-phase1/.../services/`, `make -C demo walkthrough` |
| Prometheus + Metrics API | **Working** | `rahul-metrics-phase1/`, exact PromQL from the contract |
| JSONL logs → Elasticsearch → Logs API | **Working** | `logs/`, idempotent shipper, search/around/stats |
| eBPF TCP collector + Topology API | **Working** | `linux/ebpf` (Go + CO-RE), `linux/topology` (ring buffer, ACTIVE/STALE edges) |
| Platform API single entry point | **Working** | `darsan/platform_api/main.py`, already proxies `:9004`/`:9005` |
| Dashboard: Overview/Metrics/Logs/Network/Controls | **Working** | `darsan/dashboard/index.html` (single static file) |
| Fault injection + refusal demo | **Working** | latency, error, real ECONNREFUSED |
| Anomaly detection (`:9004`) | **Not built** | This phase |
| Correlation / incidents (`:9005`) | **Not built** | This phase |
| Incidents view | **Placeholder** | Disabled tab in the dashboard |

**Tests that pass today:** all 5 Go packages in `linux/topology`, all 5 Go packages in
`linux/ebpf`. **Not in CI:** metrics API (contract + core), logs API. **No tests:** the four
services, Platform API, dashboard, eBPF agent wiring. Closing this is part of the final
phase, not optional polish.

---

## 2. Final objective and acceptance criteria

**Objective:** finish the system so that a single injected fault is automatically detected,
correlated across metrics, logs and network/topology data, and presented as one ranked
**Incident** with the correct root-cause service — and prove it with measured results.

```
metrics anomaly  ──▶  correlation  ──▶  Incident { anomaly, logs, network, topology,
                                                  suspected_services, summary }
```

**The system is complete for this project when all of the following are true:**

1. Anomaly detector runs continuously over 4 services × 5 metrics, with a documented and
   reproducible baseline/window/threshold method, and exposes `/api/v1/anomalies`.
2. Correlation turns an anomaly into an `Incident` with logs, network events and topology
   evidence, ranked by score, and names the **root-cause service**.
3. Dashboard has full navigation: Overview, Metrics, Logs, Network, **Incidents list**,
   **Incident detail**, and Controls. Every panel is driven by live APIs with loading,
   empty and error states.
4. Topology survives a restart; eBPF failed-connect classification uses the kernel errno
   where possible; agent/collector overhead is measured.
5. The whole stack starts with one command on a clean clone under Docker Compose, and
   Kubernetes manifests are verified on kind or minikube (or a documented walkthrough if
   the infrastructure cannot run them — decided and recorded, not left open).
6. A repeatable experiment harness measures detection latency, incident-construction
   latency, precision/recall, false positives on clean baseline, API p95 and resource
   overhead across controlled scenarios, with results in the report.
7. CI runs every test (Python, Go, contract-drift, Compose validation) on every PR.
8. The final report contains the algorithm, experiments, measured results, limitations,
   conclusion and future scope; the final viva demo runs one baseline scenario and at
   least one injected-failure scenario end to end.

**Explicitly out of scope for this project (future work, stated in the report):**
multi-node/cluster-scale deployment, authentication and TLS, alert notification channels
(email/Slack/PagerDuty), long-term storage/retention tiers, and ML-based detection. These
are named as future scope, not promised as deliverables.

---

## 3. Phase 1 findings and required fixes (workstream 0)

These are concrete gaps found while reviewing the code. Most block the final system or
weaken the evaluation. **All P0/P1 items below are in scope for this phase.**

### P0 — first week (blocks or directly feeds the detector)

| # | Finding | Why it matters | Fix | Owner |
|---|---|---|---|---|
| 1 | **No CI pipeline.** The plan promised contract tests in CI; there is no `.github/workflows/`. | The project's core rule — no contract drift — is enforced only by hand. | GitHub Actions: Python matrix (contracts, metrics, logs, services, anomaly, correlation), Go tests (topology, ebpf), `gen_contracts.sh --check`, `docker compose config`. Fail the PR on drift. | Darsan |
| 2 | **No tests for the four services or Platform API.** Smoke covers integration, not units. | The anomaly/correlation work sits on these; regressions would be invisible. | `pytest` per service (health, fault state machine, request-id propagation, `Down` → 502) and Platform API (proxy, 503 mapping, `/demo/fault`). | Dev + Darsan |
| 3 | **Duplicated DTOs.** `services/common/models.py` is a hand-written mirror; metrics has `_stub_contracts/`; logs has `_models.py` fallback. | This is exactly the contract drift the project was designed to prevent. | Import `minidd_contracts.models` everywhere; delete the mirrors/stubs; keep one test asserting the installed contract version. | Dev, Rahul, Diya |
| 4 | **Log search only covers `message`; trace-by-`request_id` is client-side.** `logs/logs_api/main.py` queries only `message`; `darsan/dashboard/index.html:108-111` filters the newest ≤1000 rows in the browser (~45 s at 5 rps). | Correlation must find logs by request id and by fields around an anomaly; the UI cannot reach back in time. | Add server-side `request_id` filter and `fields.*` search to `logs/search` (additive contract v1.1.0). Make the dashboard use it. | Diya |
| 5 | **Metric gaps are not explicit to the detector.** `MetricPoint.value` is nullable but there is no policy. | Prometheus gaps would be read as 0 and trigger false anomalies. | Detector skips windows with insufficient samples and records `reason=missing_data`; never zero-fill. | Rahul + Dev |
| 6 | **Incident fixture is missing.** `fixtures.json` has MetricSeries, NetworkEvent, TopologyGraph, Anomaly — no Incident. | Correlation and its tests have no golden object. | Add a full `Incident` fixture (anomaly + logs + network + topology + `suspected_services`). | Darsan + Diya |

### P1 — during the phase (quality of the final system)

| # | Finding | Fix | Owner |
|---|---|---|---|
| 7 | **Topology is in-memory only** (`linux/topology/internal/store/store.go`). A restart clears the graph and flakes the demo. | Persist the edge summary + recent events (bbolt/SQLite snapshot, or JSON on shutdown/load on boot). Keep the event ring buffer. | Brajesh |
| 8 | **eBPF refused-vs-timeout is a timing heuristic** (`linux/ebpf/internal/convert/convert.go` — `<1 s ⇒ ECONNREFUSED`); the tracepoint lacks `sk_err`. | Attach a kprobe/kretprobe to `tcp_connect` / `__inet_stream_connect` (or read `sk_err` from the sock) to report the real errno; keep the heuristic as a documented fallback. | Brajesh |
| 9 | **No measurement of agent/collector overhead.** | Export counters to CSV; measure host CPU/RSS with and without the agent during the experiments; report it. | Brajesh |
| 10 | **No experiment harness / ground truth.** | Build the scenario runner in §6. Without it, "it detects faults" is an anecdote. | Dev + Darsan |
| 11 | **Dashboard is one 144-line static HTML file** with hand-rolled DTOs and no build step. It works, but incident list/detail and navigation will make it unwieldy. | **Decision: do not rewrite the framework in the final phase.** Modularise the existing file into ES modules/partials, add the incident views, and generate contract types for the JS where practical. Update the report to describe the dashboard as it actually is. A React rewrite is high-risk this late and is explicitly not done. | Darsan |
| 12 | **No self-observability of the observability stack.** | Anomaly/correlation expose `/health` + `/metrics` (evaluations, detections, push failures, incident build time); add key numbers to Overview. | Rahul + Darsan |
| 13 | **Config is env-only but scattered; no `.env` defaults for new services.** | One `.env.example` per new service; thresholds/cooldowns/windows in config, not code; documented in `docs/`. | Everyone |
| 14 | **Prometheus retention is 6 h** and the baseline depends on it. | Make baseline/evaluation windows explicit config; document retention vs baseline; raise retention for experiments if needed. | Rahul |

---

## 4. Architecture delta (final)

```mermaid
flowchart LR
  PROM[Prometheus] --> MAPI[metrics-api :9001]
  MAPI --> DET[anomaly-detector :9004]
  DET -->|POST Anomaly| COR[correlation :9005]
  LOGS[logs-api :9002] --> COR
  TOPO[topology-api :9003] --> COR
  COR --> PLAT[platform-api :9000]
  DET --> PLAT
  PLAT --> UI[dashboard :3000]
  UI -->|Incidents list/detail| PLAT
```

No existing port or endpoint changes. `platform_api/main.py` already proxies
`/api/v1/anomalies/*` → `:9004` and `/api/v1/incidents/*` → `:9005`. New services and
dashboard views are additive.

**Contract changes (additive only, v1.1.0, all-5 approval per §10 of `02_CONTRACTS.md`):**

- `GET /api/v1/logs/search` gains optional `request_id`; free-text `q` extends to `fields`.
- `GET /api/v1/anomalies` gains optional `metric`, `severity`.
- New `Incident` fixture and `Anomaly` fixtures for each metric direction.
- No field removals; all new fields optional.

**Deployment:** Docker Compose is the source of truth for the demo. Kubernetes manifests
(Deployments, Services, ConfigMaps, and an eBPF DaemonSet with `hostPID` and the needed
capabilities) are verified on kind or minikube. If the available machine cannot run a
cluster, the deliverable is a verified `kubectl apply --dry-run=server` walkthrough plus a
documented decision — recorded, not left ambiguous.

---

## 5. Work packages (complete scope)

Each package has a **"done when"** the supervisor can see. Owners keep Phase 1 folder
boundaries; `contracts/` changes need all five approvals.

### 5.1 Dev — Anomaly detector (`anomaly/`, :9004) + tuning

**Algorithm (documented and reproducible):**

- Evaluate every `EVAL_INTERVAL=10 s`, per `(service, metric)`.
- Observation = mean of the last 30 s; **baseline** = last 15 min, excluding the most
  recent 60 s so the fault cannot poison its own baseline.
- Robust z-score `z = 0.6745·(x − median) / MAD`; fall back to mean/std if MAD ≈ 0.
- Require `≥ N` samples; **skip** windows with gaps and record `reason=missing_data`.
- Trigger only after **3 consecutive breaches** of `|z| > threshold` (default 3.0) and a
  per-`(service, metric)` **cooldown** (default 300 s) to stop alert storms.
- Direction: `above` for latency/error/cpu/memory; `both` for request_rate (traffic loss
  and surge are both meaningful).
- Severity from `|z|`: MEDIUM ≥ 3, HIGH ≥ 5, CRITICAL ≥ 8.
- Push `Anomaly` to `CORRELATION_URL` with retry/backoff; never block the evaluation loop.
- Expose `/api/v1/anomalies` (filterable in-memory ring) and `/health`, `/metrics`.

**Tuning (final phase):** tune thresholds/cooldowns on recorded baseline + fault data so the
false-positive rate on clean traffic is zero over the evaluation baseline, without missing
the three primary faults. Document the chosen values and why.

**Done when:** latency/error/refusal each produce an anomaly; a clean 10-minute baseline
produces none; anomaly JSON validates; `/anomalies` is paged and filterable; thresholds are
justified in the report.

### 5.2 Diya — Correlation engine (`correlation/`, :9005) + incident lifecycle

**Algorithm:**

1. Receive an `Anomaly` (`service`, `metric`, `detected_at`).
2. Window `[detected_at − 120 s, detected_at + 30 s]`, configurable.
3. **Logs:** `logs/around` for the service and its 1-hop neighbours (from the registry
   dependency graph); score by severity (ERROR 1.0, WARN 0.6), exact messages
   (`downstream call failed`, `injected fault triggered`, `slow request`), shared
   `request_id`, and temporal distance. Keep the top-N.
4. **Network:** `topology/network-events` for the window; score `CONNECT_FAILED` 1.0, CLOSE
   with abnormal duration 0.7, CONNECT 0.3; prefer edges touching the anomalous service.
5. **Topology:** include edges with `failed_count > 0` or status `STALE` touching the service.
6. **Root-cause ranking:** walk the registry dependency graph. The anomalous service is the
   primary suspect; an **upstream** service that only shows `downstream call failed` is a
   symptom, ranked lower; a downstream service with its own anomaly is promoted. Return
   `suspected_services` most-likely-first.
7. **Incident:** `severity = max(anomaly.severity, evidence severity)`; templated `title`
   and `summary`; `status=OPEN`.
8. **Dedupe:** same `(service, metric)` within 5 min updates the existing incident; resolve
   after the metric is normal for 5 consecutive evaluations (`status=RESOLVED`).
9. **Tuning:** tune the window and evidence weights using the experiment data; document
   dedupe and edge cases.

**Done when:** a payments latency fault yields an incident whose top evidence is payments
and whose `suspected_services` starts with `payments`; a payments refusal yields
`orders→payments` failed edges; duplicate anomalies collapse; incidents resolve; list/detail
endpoints work; ranking is evaluated in §6.

### 5.3 Darsan — Platform, dashboard, Docker, Kubernetes, report integration

- **Dashboard:** Incidents list (severity, service, age, status, evidence counts) and detail
  (anomaly value vs baseline, stacked evidence, suspected-service ranking, links to Logs
  filtered by request_id and Network filtered by the window); full navigation; keep
  `?mock=1` and all loading/empty/error states. Modularise, do not rewrite the framework.
- **Platform:** extend `smoke.py` to validate `Page[Anomaly]`, `Anomaly`, `Page[Incident]`,
  `Incident`; keep single-entry proxying; error mapping.
- **Docker Compose:** add `anomaly-detector` and `correlation` with healthchecks and
  `depends_on`; add them to `preflight`/`verify`/`smoke`.
- **Kubernetes:** manifests for all components + eBPF DaemonSet; verify on kind/minikube or
  execute the documented dry-run walkthrough.
- **CI:** pipeline from §3 #1.
- **Evaluation export + report:** a results exporter (JSON/CSV + charts) and the report
  sections that use it.

**Done when:** the supervisor can watch a fault appear as an incident without touching a
terminal; `make demo` + `make smoke` stay green; K8s deploy is verified or the walkthrough
is recorded; CI is green.

### 5.4 Rahul — Metrics reliability, benchmarks, resource measurement

- Gap/missing-data policy exposed to the detector (skip, never zero-fill).
- Baseline-friendly query: consistent step for `[now−15 min, now−60 s]`; document retention
  vs baseline.
- Retry/backoff around Prometheus errors; `/health` reflects readiness.
- **Benchmarks:** API latency under load for `/metrics/query` and `/metrics/latest`;
  retention/config documentation.
- **Resource measurement:** CPU/RSS of Prometheus and the metrics API during the experiments.

**Done when:** detector baseline queries return `null` for gaps; Prometheus down reports
`degraded`; latency and resource numbers are in the report.

### 5.5 Brajesh — Topology and eBPF (complete)

- **Persistence:** edge summary + recent events survive a restart.
- **Failure classification:** kprobe/kretprobe errno where possible; keep the timing
  heuristic as a documented fallback.
- **Registry hardening:** IP/port → service mapping rules documented; unresolved events are
  counted, never guessed.
- **Overhead:** agent counters to CSV; measure CPU/RSS of the agent under baseline and surge.
- **K8s DaemonSet** for the agent (with the Compose agent remaining the demo path).

**Done when:** restarting `topology-api` keeps the graph; refused connect reports
`ECONNREFUSED` from the kernel path and blackholed connect reports `ETIMEDOUT`; overhead is
in the report; the DaemonSet is verified or documented alongside the K8s walkthrough.

### 5.6 Everyone — Evaluation, report and viva

- Run the experiment harness (§6), produce the results table and plots.
- Each member writes their module's report section (design, implementation, results,
  limitations) and reviews the whole document.
- Rehearse the final viva demo at least three times with a backup recording.

---

## 6. Validation and evaluation (the final-phase evidence)

Build `scripts/experiments/run.py` (Darsan + Dev) driving `make -C demo`:

1. **Reset** the stack, set baseline load (5 rps), warm up **10 min**.
2. **Label** the fault window: start/end timestamps + expected service + expected metric.
3. **Inject** one scenario, wait for recovery, restore.
4. **Poll** `/api/v1/anomalies` and `/api/v1/incidents` every 1 s; record first detection.
5. **Repeat** each scenario 5× and aggregate (mean/median/p95).

**Scenarios:**

| Scenario | Injection | Ground truth | Expected result |
|---|---|---|---|
| Latency spike | payments +800 ms, 60 s | payments, latency | anomaly + incident, root=payments |
| Error burst | payments 50% 5xx, 60 s | payments, error_rate | anomaly + incident, root=payments |
| Connection refusal | close payments listener, 45 s | payments, error/request rate | anomaly + incident, network `CONNECT_FAILED` |
| Traffic surge | loadgen 5→20 rps | no fault | no anomaly (or documented behaviour) |
| Recovery | restore | — | incident RESOLVED |

**Reported metrics:**

- Anomaly detection latency: `t_detect − t_fault_start` (p50/p95).
- Incident construction latency: `t_incident − t_anomaly`.
- Precision / recall / F1 against labelled windows, per scenario.
- False positives per hour on a clean 30-minute baseline.
- Evidence quality: % incidents with ≥1 log and ≥1 network item; root-cause top-1 accuracy.
- API p95 for `/anomalies`, `/incidents`, `/logs/search`, `/metrics/query`.
- Resource overhead: CPU/RSS of detector, correlator, agent, Prometheus, Elasticsearch.

**Ablation (strengthens the report):** compare plain z-score vs robust median/MAD; compare
correlation with and without topology-based root-cause ranking. Report the difference.

**Done when:** one command produces a results file and a summary table that can go straight
into the final report.

---

## 7. Milestones to final submission (relative weeks; compress to the real deadline)

| Week | Checkpoint | Gate |
|---|---|---|
| **W1** | **C0: hardening sprint** — CI, duplicate DTOs removed, `request_id`/fields log search, Incident fixture, contract v1.1.0 approved, service/Platform tests | CI green on `main`; all tests run automatically |
| **W2** | **C1: anomaly detector v1** — robust baseline/z-score, breach/cooldown, `/anomalies`, push to correlation (mock) | Injected fault → anomaly JSON in `/anomalies` |
| **W3** | **C2: correlation v1** — logs/around + network + topology → Incident; dedupe; lifecycle; `/incidents` | Anomaly → incident with evidence, live |
| **W4** | **C3: dashboard + Compose** — Incidents list/detail, full navigation, new services deployed, smoke covers them, topology persistence | `make demo` + `make smoke` green; incidents visible in UI |
| **W5** | **C4: eBPF/topology hardening + Kubernetes** — errno classification, overhead, K8s manifests/DaemonSet verified or walkthrough recorded | Graph survives restart; K8s decision recorded |
| **W6** | **C5: experiments + tuning** — 5 scenarios × 5 runs, thresholds/windows tuned, false positives measured, ablation run | Results table produced; baseline clean |
| **W7** | **C6: report** — all sections written, results and screenshots in, limitations and future scope | Full draft reviewed by the team |
| **W8** | **C7: freeze + viva** — feature freeze, tag `final`, rehearsal ×3, backup recording | Final demo runs end to end |

**Critical path:** contracts/hardening (W1) → detector (W2) → correlation (W3) → dashboard
integration (W4) → experiments (W6) → report/viva (W7–W8). Kubernetes and eBPF hardening
run in parallel and must not sit on the critical path.

---

## 8. Final viva demo (10–12 minutes)

| # | Action | What the supervisor sees | Backed by |
|---|---|---|---|
| 1 | One slide: architecture, **delivered** vs **future scope** | Honest, closed scope | Everyone |
| 2 | **Baseline scenario**: Overview + Metrics + Logs + Network | Stable system, live data, no incidents | Darsan, Rahul, Diya, Brajesh |
| 3 | **Failure scenario**: inject latency on payments | Anomaly appears with z-score, baseline mean/std, severity | Dev |
| 4 | Open **Incidents** → new incident | Title, severity, root cause = payments | Diya, Darsan |
| 5 | Incident detail | Logs + network `orders→payments` + topology, ranked; suspected services | Diya, Brajesh |
| 6 | **Connection refusal**, then restore | `CONNECT_FAILED`, root cause, incident resolves | All |
| 7 | Traffic-surge sanity check | No false anomaly (or documented behaviour) | Dev |
| 8 | Show the experiment results table and plots | Detection latency, precision/recall, false positives, p95, overhead | Dev, Rahul |
| 9 | Show K8s deployment evidence (or recorded walkthrough) | Deployability beyond Compose | Darsan, Brajesh |
| 10 | `git log`, CI run, report | Contracts-first, tested, documented | Darsan |
| 11 | State the future scope explicitly | Multi-node, auth, alerting, long-term retention, ML | Everyone |

**Backup:** recorded run + pre-captured anomaly/incident JSON. If eBPF cannot run live,
switch to `netmon-sim` and say so (the Phase 1 rule still applies).

---

## 9. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| z-score false positives across 20 series | Alert storms, bad demo | Robust MAD, consecutive breaches, cooldown, per-metric thresholds; tune on baseline data |
| Correlation window too wide/narrow | Noise or missed evidence | Configurable window; measure evidence quality in the harness |
| Symptom mistaken for root cause | Wrong `suspected_services` | Dependency-graph ranking; demo explicitly shows payments root over orders symptom |
| New services exceed 8 GB RAM | Stack unstable | Keep services lean (FastAPI, no extra DB); measure overhead; raise VM if needed |
| Late dashboard rework destabilises a working demo | Regression at viva | Modularise, don't rewrite; port views first; feature-freeze tag |
| Kubernetes environment unavailable | Missing deployment evidence | Verify on kind/minikube; otherwise record a `--dry-run=server` walkthrough and state it |
| Prometheus 6 h retention vs 15 min baseline | Baseline gaps after long runs | Document; keep baseline short; raise retention for experiments |
| Contract change late | Integration breaks | v1.1.0 additive in W1, all-5 approval, CI + `make smoke` guard |
| Report left to the last week | Weak final submission | Writing starts in W5; C6 gates a full draft in W7 |
| Team member unavailable | Critical path slips | Freeze interfaces in W1; CI + docs make hand-off cheap |

---

## 10. Deliverables checklist (final submission)

**Code / system**
- [ ] `anomaly/` service on `:9004` with documented algorithm, config, tuned thresholds
- [ ] `correlation/` service on `:9005` with scoring, root-cause ranking, dedupe, lifecycle
- [ ] Incident list + detail and full navigation in the dashboard
- [ ] Topology persistence; kernel-accurate eBPF failure classification
- [ ] `docker-compose.yml` extended; `make demo`/`smoke`/`preflight` green on a clean clone
- [ ] Kubernetes manifests verified on kind/minikube, or recorded walkthrough + decision
- [ ] CI pipeline running all tests
- [ ] Contract v1.1.0 (additive) with Incident fixture and generated types
- [ ] All components import the single contract package (no duplicate DTOs)

**Evidence**
- [ ] Anomaly JSON samples (one per metric direction)
- [ ] Incident JSON samples (latency, error, refusal) with evidence and root cause
- [ ] Dashboard screenshots: baseline (no incidents), each fault, resolved
- [ ] Experiment results: detection latency, precision/recall, false positives, p95, overhead
- [ ] Ablation results (robust vs plain z-score; with/without topology ranking)
- [ ] K8s deploy evidence (cluster output or dry-run walkthrough)
- [ ] Updated `docs/` per module (`anomaly.md`, `correlation.md`, topology persistence,
      K8s deployment)
- [ ] Known limitations list, clearly separated from future scope

**Report / viva**
- [ ] Algorithm section: baseline, robust z-score, thresholds, cooldown, correlation scoring
- [ ] Evaluation section: scenarios, ground truth, measured results, ablation, discussion
- [ ] Comparison to the Phase 1 baseline and to related work
- [ ] Limitations, conclusion and future scope
- [ ] Final screenshots and measured results
- [ ] Rehearsed viva with backup recording

---

## 11. Definition of done (final phase)

The project is complete when **a fresh clone** can run `make demo`, inject any of the three
primary faults, and show a **correlated incident** with the correct root-cause service and
clickable log + network evidence; when the same run produces a **measured results table**
(detection latency, precision/recall, false positives, API p95, resource overhead); when the
system also deploys via the verified Kubernetes path; and when all of this is documented in
the final report with limitations and future scope stated honestly. At that point the system
is finished and the remaining ideas are future work, not unfinished deliverables.
