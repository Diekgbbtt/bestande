# Site Reliability Engineering archive

The deployed instance serves the application from a k3s cluster across two VMs, with a monitoring and incident management stack featuring Prometheus, Alertmanager, Grafana, and PagerDuty. The architecture evolved from single instance, to two instances fronted by a reverse proxy, finally to the architecture described below. 
For simplicity, since the objective of the lab is to get hands-on experience on system reliability procedures, the two database instances were not synchronised.

The repository provides also the app source, everything outside them documents how monitoring and incident management work.


## Final system architecture

[![system architecture](https://i.postimg.cc/8CX0XkLn/Screenshot-2026-12-06-at-12-00-40.png)](https://postimg.cc/1g6BfQCp)

`VM1` runs k3s `API Server`, `Kubelet (server)`, [`kube-state-metrics.yaml`](k3s/kube-state-metrics.yaml)
`VM2` runs the `Kubelet (agent)` connected to `VM1`'s `API Server`. 
Each VM serves the `Bestande Service` pods and runs a local MongoDB `Database`.
Nginx acts as the TLS termination gate and forwards traffic to the cluster ingress controller, a NodePort service. 

The observability and paging stack lives on `VM1` and scrapes both hosts.
`Prometheus` (`localhost:9090`) stores time series in its local `TSDB`, feeds `Grafana` on `VM1` for dashboards, queries the k3s `API Server` to discover `bestande-web` pods dynamically, and scrapes their `prom-client` `/metrics` endpoint.
On `VM1`, `Mtail Service` tails `Nginx` access logs and exposes request duration histograms, the `Prometheus` pulls.
Four exporters collect and expose metrics pulled from Prometheus, then projected in Grafana panels documented in [`week_03_04.md.md`](sre-weekly-reports/week_03_04.md.md).
The app's in-process `prom-client` whitebox exporter provides `http_request_total`, `http_requests_latency_bucket`, and `process_cpu_seconds_total`, covering application availability, route latency percentiles, and per-process CPU utilization.
Both `VM1` and `VM2` run 3 external metrics exporters. Percona's `mongodb_exporter` exposing database disk usage and `dbStats` success rate, connecting with a dedicated `exporter` user.  <underspecified semantics of dbstats configuration options>
`Node Exporter` exposing / HTTPS request round trip time, and host resources usage(RAM, CPU).
`BlackBox Exporter` probes `/health` over HTTPS. It exposes tls certificate metadata(for expiry).
When an alert rule fires, `Prometheus` sends it to `Alertmanager` on `VM1`, which pages the on-call engineer through `PagerDuty`.


## The SLOs and SLIs

The formal service level objectives live in [`week_05.md`](sre-weekly-reports/week_05.md), and the measurement machinery behind each SLI lives in [`week_03_04.md.md`](sre-weekly-reports/week_03_04.md.md).

| Metric | SLA target | Internal target | SLI |
| --- | --- | --- | --- |
| Availability | 99.0% | 99.5% | Non-500 responses to endpoints that deliver necessary functional frontend code (max 0.5% of requests returning 500) |
| HTTP latency under standard load (0.5 rps) | 95th percentile (30 days) under 800 ms (then decreased to 200 ms) | 95th percentile (30 days) under 500 ms (then decreased to 100 ms) | Sum of all request durations to fetch all necessary frontend code artifacts (HTTP 200 responses) |
| HTTP errors count (success share) | 97% | 99% | Non-500 responses to endpoints that deliver any frontend code artifacts (looser than availability, because broken corollary assets do not block the critical user path) |
| TLS availability risk (certificate expiry) | expiry > 20 days | expiry > 15 days | Days until certificate expiration (`certificate expiry date - now`) |

Internal targets sit stricter than the SLA values, so the team gets warned before a customer-visible breach.
Every objective is measured over a 30 day window.
The original SLO design narrows the scope to the endpoints involved in the critical user stories.
Algolia search traffic and single document downloads stay out of scope.

## Alerting Rules

Alerting follows a multi-time-window, multi-burn-rate design, tuned over several rounds.
[`week_05.md`](sre-weekly-reports/week_05.md) describes the alerting strategy quite in depth, [`prometheus/rules/rules.yml`](prometheus/rules/rules.yml) the final authoritative rules.

Each alert class carries one short and one long time window, with two distinct burn rates that rise with alert severity. An alert is fired when both the short and long windows exceed their burn-rate threshold: the short window detects, the long window confirms the burn is sustained.
The two severities map to different PagerDuty notifications: a critical alert fires a call to the on-call operator, a warning arrives as a message.
With quite generous long-window sizes, this strategy trades off slow resets for higher precision, recall and detection time; which nevertheless are not perfect. However, there are 3 independent single-window rules, specifically designed to catch its blind spots:
A 1 minute 5xx spike over 20% fires critical: a catastrophic minute needs no confirmation.
A 15 day average over 0.5% and a 6 hour rate over 1% both fire warning.
The first is half the budget spent by mid-month; the second is a burn the 1.5% warning line never catches, yet twice the pace the 0.5% budget can absorb.

An alert threshold is the error budget multiplied by a burn rate; the formulation pattern can be distinguished for all SLIs. For example, the Availability SLI has a 0.5% internal budget and a 14.4x burn rate, yielding the 7.2% alert line that triggers a critical alert when both windows are violated; similarly a 3x burn yields the 1.5% warning line.
The burn rate sets the pace: at 14.4x the month's budget is gone in about two days, at 3x in ten.

The latency alerts watch two lines designed jointly to cover as much as possible of the failure-mode space: a 200 ms external objective, following the stricter new SLO requirement, and a 100 ms internal line.
Against the 5% latency budget that yields 50% of requests over the line for a critical and 10% for a warning, generous enough that ordinary traffic never trips them.
The two overlap, and when both are firing simultaneously, Pagerduty aggregates them and suppresses the 100 ms ones, until a response is triggered.
Two alert classes on the latencies are sourced from the in-app whitebox exporter, covering both lines; whereas another alert class is on the latency at the proxy level, watching only the external 200 ms line.

Most latency alerts carry a minimum traffic floor, 5 rps for the in-app histogram, since a slow-request share is deceiving on low throughput traffic.
The 200 ms warning runs floorless: over a day, even low throughput traffic adds up.


| Objective | Severity | Budget | Burn rate | Windows | Threshold | Guard | PagerDuty |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Availability | critical | 0.5% | 14.4x | 5m + 1h | 7.2% 5xx | none | call |
| Availability | warning | 0.5% | 3x | 2h + 1d | 1.5% 5xx | none | message |
| Latency, in-app, 100 ms line | critical | 5% | 10x | 5m + 1h | 50% over the line | 5 rps floor | call |
| Latency, in-app, 100 ms line | warning | 5% | 2x | 2h + 1d | 10% over the line | 5 rps floor | message |
| Latency, in-app, 200 ms line | critical | 5% | 10x | 5m + 1h | 50% over the line | 5 rps floor | call |
| Latency, in-app, 200 ms line | warning | 5% | 2x | 2h + 1d | 10% over the line | none | message |
| Latency at the proxy, 200 ms line | critical | 5% | 10x | 5m + 1h | 50% over the line | 2m hold | call |
| Latency at the proxy, 200 ms line | warning | 5% | 2x | 2h + 1d | 10% over the line | none | message |
| HTTP errors | critical | 1% | 10x | 5m + 1h | 10% 5xx | none | call |
| HTTP errors | warning | 1% | 2x | 6h + 3d | 2% 5xx | none | message |

## Platform configuration

### The k3s layer

The k3s cluster definition can be found under the [`k3s/`](k3s/) directory.
[`namespace.yaml`](k3s/namespace.yaml) creates the `bestande` namespace.
[`deployment.yaml`](k3s/deployment.yaml) runs two replicas of `docker.io/library/bestande:latest`, with images built and stored locally `imagePullPolicy: Never`.
[`service.yaml`](k3s/service.yaml) declares the k3s service that wraps all pods, `bestande-web`, exposed inside the cluster on port `3002` and externally on `NodePort` `30002`.

#### Pods annotation based discovery
Pods configuration are annotated with the discovery and scraping details, `prometheus.io/scrape: "true"`, the port `prometheus.io/port: "3002"`, and the endpoint `prometheus.io/path: "/metrics"`. Prometheus is configured with its native Kubernetes service discovery feature, which polls for active services and pods within them to the API server, both pods automatically.
#### Equal pods distribution
Pods equal distribution across the two working nodes(VMs) is guaranteed by specifying a max skew of 1 and the scheduler fails-closed by not deploying when unfeasible. `topologySpreadConstraints` block sets `maxSkew: 1`, with `whenUnsatisfiable: DoNotSchedule`.

#### Liveness and readiness
Both liveness and readiness probes issue `HTTP GET /health` with `failureThreshold: 3`.
Readiness waits `initialDelaySeconds: 60` (`periodSeconds: 10`), while liveness waits `initialDelaySeconds: 120` (`periodSeconds: 15`).
The 120 second delay exists because `ts-node-dev` transpiles typescript to javascript on first boot.

#### Resources sizing
Each container requests `64Mi` RAM and `500m` CPU with a `2` CPU limit and no memory limit. No memory limit keeps the container burstable, so a sudden spike cannot trigger a cgroup OOM kill.

#### Cluster-level telemetry
The configuration of the component that provide primitives for cluster-level telemetry lives in [`kube-state-metrics.yaml`](k3s/kube-state-metrics.yaml) and [`prometheus-rbac.yaml`](k3s/prometheus-rbac.yaml).
[`kube-state-metrics.yaml`](k3s/kube-state-metrics.yaml) deploys one replica of `kube-state-metrics` in its own `kube-system` namespace. The pod gets streamed from the API server metrics deltas, progressively generates in-memory objects for time-series metrics, and exposes cluster-state metrics on `8080` and its state metrics `8081`, its resource usage is minimised to reduce interference with app pods(`64Mi`/`10m` requests under `256Mi`/`200m` limits), and is exposed externally on `NodePort` `30808`.
#### RBAC cluster-level telemetry policies
With an RBAC policy, both kube-state-metrics and Prometheus read capability are restricted to explicit API domains. Specifically kube-state-metrics has `list` and `watch` capabilities across the core (`""`), `apps`, `autoscaling`, `batch`, `coordination.k8s.io`, `networking.k8s.io`, `policy`, and `storage.k8s.io` groups. Whereas in  [`prometheus-rbac.yaml`](k3s/prometheus-rbac.yaml) Prometheus is bound `get`, `list`, and `watch` on `nodes`, `pods`, `endpoints`, and `services`. It is issued at bootstrap a `kubernetes.io/service-account-token` secret for authentication to the k3s API.

### Prometheus

[`prometheus/prometheus.yml`](prometheus/prometheus.yml) sets `scrape_interval: 15s` and `evaluation_interval: 15s` globally, with `scrape_timeout: 10s`, so Grafana panels and alert windows trail reality by at most 15 seconds.
The file loads rule files matching `rules/*.yml` and forwards firing alerts to Alertmanager at `localhost:9093`.

Seven scrape jobs run against the fleet:

| Job name | Targets and discovery | Purpose and relabeling |
| --- | --- | --- |
| `prometheus` | `localhost:9090` (static) | Prometheus's own engine health and TSDB metrics on VM1. |
| `nodejs_app` | `kubernetes_sd_configs` (`role: pod`, namespace `bestande`, `/etc/prometheus/kubeconfig`) | Annotation-driven pod discovery: keeps pods with `prometheus.io/scrape="true"`, reads the path from `prometheus.io/path`, rewrites `__address__` to `<pod_ip>:<prometheus.io/port>` (`3002`) over HTTP, and copies `pod`, `namespace`, and `node` labels. |
| `kube_state_metrics` | `localhost:30808` (static) | Kubernetes object state via the `kube-state-metrics` NodePort. |
| `mongodb` | `localhost:9216`, `172.23.205.204:9216` (static) | Percona `mongodb_exporter` on both VMs. |
| `node` | `localhost:9100`, `172.23.205.204:9100` (static) | `node_exporter` `meminfo` metrics on both VMs. |
| `nginx_mtail` | `localhost:3903` (static) | The `mtail` exporter parsing NGINX request durations on VM1. |
| `blackbox_ssl` | `https://staging.bestande.ch/health`, `https://172.23.205.204/health` via `localhost:9115/probe` | Each URL becomes `__param_target` for the `https_cert` module (`insecure_skip_verify: true`) on VM1's `blackbox_exporter`. |


### Grafana

Sample latency plot, displaying route-level 95th percentile latency with warning and critical threshold of respective SLO
[![95thlatencyroute](https://i.postimg.cc/pTq17D4c/Whats-App-Image-2026-12-06-at-14-01-29-(1).jpg)](https://postimg.cc/Vr0R0bYX)

### Alertmanager

[`alertmanager/alertmanager.yml.tmpl`](alertmanager/alertmanager.yml.tmpl) groups incoming alerts by `['alertname']`.
Each group waits `group_wait: 30s` before its first send, gets updates every `group_interval: 5m`, and repeats every `repeat_interval: 1h` until someone resolves it.
The root route sends everything to `pagerduty-receiver`, which authenticates to PagerDuty with `service_key: ${PAGERDUTY_SERVICE_KEY}` injected from the environment.
A child route matches `severity: critical`, and an `inhibit_rules` block silences any `severity="warning"` alert whenever a `severity="critical"` alert with the same `alertname` is already firing.
[`week_05.md`](sre-weekly-reports/week_05.md) states that only critical alerts reach PagerDuty, but the template sets `pagerduty-receiver` as the root default receiver, so uninhibited warnings page PagerDuty too.
[`alertmanager/data/`](alertmanager/data/) holds Alertmanager's runtime state, a silences file and the notification log `nflog`.


## Incidents, Capacity Planning, Scaling and Lessons Learned

### The availability accident, 13 April 2026

[`availability-13_04.pdf`](post-mortems/availability-13_04.pdf)  documents the first production outage on 13 April 2026.
At 15:25:00, global HTTP 500 responses spiked to 89.9% on the `/api/institution/uzh/module/<courseid>/(ratings|documents)/mine` endpoints, and PagerDuty stayed completely quiet.
The post-mortem's impact section cites a breach of a 99.0% uptime SLA target.
Diego, on call as first responder, spotted the 5xx wall by hand in Grafana at 15:55:00, 30 minutes after the outage began.
Georgios isolated the alerting blind spot at 16:00:00.
One bug in the application and another in the alerting scope chained, to lead the application in a failed state for specific requests to a principal documents and reviews, without alerting.
The backend `/mine` handlers for course ratings and documents did not guard against anonymous sessions, threw unhandled exceptions, and returned HTTP 500 instead of 401 Unauthorized.
Meanwhile the availability alert rules filtered `http_request_total` to a regex of frontend paths (`route=~"/|/uzh/search|/login|..."`), and the `/api` rules watched only latency, so no query ever counted those 500s.
Earlier smoke tests had hit `/ratings`, which returned 200 OK without authentication, so the broken `/mine` sub-path never ran before real traffic arrived.
Testing `/ratings` only proved the happy path.
The failure path on `/mine` was neither tested in code nor watched in Prometheus.

### The new latency SLO and the first feasibility assessment

[`latency_eval.pdf`](latency-slo-feasibility-assessments/latency_eval.pdf) evaluates a new management objective: more than 95% of HTTP requests must respond in under 200 ms.
On Monday 20 April 2026, two traffic spikes hit the single VM, from 13:10 to 13:15 and from 13:59 to 14:13.
Both pushed the 95th percentile response time above the 200 ms line.
The report records full-day 95th percentile peaks of `243 ms` on `/`, `98.3 ms` on `/static/app.js`, and `48.8 ms` on `/uzh/search`.
No alert fired during either spike, for four stacked reasons.
`prom-client` exposed only buckets `[0.0001, 0.0025, 0.005, 0.0075, 0.01, 0.025, 0.05, 0.075, 0.1, 0.25, 0.5, 1]` with no `0.2` bucket, forcing a fallback to `le="0.25"` that was too coarse for the first spike.
Route filtering excluded the static assets (`app.js`, `manifest.json`, `main.css`) where the latency mass sat.
The `1h` window of the dual-window alert averaged below 250 ms and suppressed the `5m` trigger.
Concurrent mock traffic, the 40-curl loop in [`traffic_script/mock_traffic.sh`](prometheus/traffic_script/mock_traffic.sh), diluted the slow-request ratio over the hour.
During both spikes, application CPU utilization climbed toward saturation, where a slightly heavier burst risked kernel OOM or process teardown.
The verdict: the single-VM stack could not meet the 200 ms 95th percentile SLO under load.
The remediations are visible in [`prometheus/rules/rules.yml`](prometheus/rules/rules.yml): the `0.2` histogram bucket exists, and all routes stayed in scope.

### The scale-up and the second assessment

[`latency_eval_nginx.pdf`](latency-slo-feasibility-assessments/latency_eval_nginx.pdf) documents the horizontal scale-up.
This scale-up cycle added nginx as reverse proxy and another backend host. Nginx terminated the TLS tunnel, load balanced traffic with round robin algorithm, and throttles requests when both backend hosts are saturated.
The second VM replicates the stack on the first VM.

With nginx fronting the in-app latency measurements were inaccurate,  missed TLS handshakes and proxy throttling entirely.
We installed Google's `mtail` (`v3.0.8`) on `VM1` port `3903` to tail `/var/log/nginx/timed.log` (which logs `$remote_addr $request_time $upstream_response_time $request $status`) into the `nginx_request_duration_seconds` histogram across 16 buckets from `0.001` to `90` seconds.
From then on the latency is measured as round trip at the proxy layer.

In ApacheBench (`ab -n 900000 -c 1000 -k`), mean throughput rose from `4719.38` rps (`4719` rps) against before the load balancer to `5927.89` rps (`5928` rps) with it.
The 95th percentile latency dropped from `216 ms` to `34 ms` in `ab` and `46 ms` through the nginx exporter, an `84%` improvement.

The verdict: the scaled two-VM stack meets the SLO with margin.

## Pointers

- [`sre-weekly-reports/`](sre-weekly-reports/): Weekly lab logs and final presentation; open [`sre-final-presentation.pdf`](sre-weekly-reports/sre-final-presentation.pdf) first for the architecture diagrams, then [`week_05.md`](sre-weekly-reports/week_05.md) for the SLO and burn-rate design tables, [`week_03_04.md.md`](sre-weekly-reports/week_03_04.md.md) for exporter flags and Grafana queries, and [`week_02.md`](sre-weekly-reports/week_02.md) for the initial VM shell history.
- [`prometheus/`](prometheus/): Prometheus server config, alert rules, blackbox config, and curl load generator; open [`prometheus/prometheus.yml`](prometheus/prometheus.yml) and [`prometheus/rules/rules.yml`](prometheus/rules/rules.yml) first.
- [`alertmanager/`](alertmanager/): PagerDuty routing template and runtime state (`data/nflog`, `data/silences`); open [`alertmanager/alertmanager.yml.tmpl`](alertmanager/alertmanager.yml.tmpl) first.
- [`k3s/`](k3s/): Kubernetes namespace, two-replica deployment, NodePort service, `kube-state-metrics`, and Prometheus RBAC manifests; open [`k3s/deployment.yaml`](k3s/deployment.yaml) first.
- [`post-mortems/`](post-mortems/): Post-incident analysis; open [`availability-13_04.pdf`](post-mortems/availability-13_04.pdf) for the 13 April 2026 `/mine` outage and the route-regex blind spot that hid it from alerting.
- [`latency-slo-feasibility-assessments/`](latency-slo-feasibility-assessments/): Latency SLO capacity reports; open [`latency_eval.pdf`](latency-slo-feasibility-assessments/latency_eval.pdf) for the single-VM saturation study and [`latency_eval_nginx.pdf`](latency-slo-feasibility-assessments/latency_eval_nginx.pdf) for the NGINX, sysctl, and `mtail` configurations.
- [`docs/running-the-app.md`](docs/running-the-app.md): The old README, carried over nearly verbatim, with local setup, SSL keys, environment variables, database imports, Algolia indexing, UZH catalog scraping, and production deploy steps.