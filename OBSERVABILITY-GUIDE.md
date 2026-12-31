# Pragmatic Observability Guide

> **Collect a signal because someone will use it to answer a question.**

Practices for seeing what a running application is doing: metrics, logs, traces, health
checks and alerts, in any language. [ARCHITECTURE.md](ARCHITECTURE.md) covers where
the code goes. This guide covers what that code reports once it runs. Deploys, backups and
incident response are out of scope.

- **Starting out?** Follow the [order of work](#order-of-work).
- **Adding a signal?** Use the [cheat sheet](#cheat-sheet).
- **Picking a tool?** Use the [toolbox](#toolbox).
- **Reviewing code?** Use the [review checklist](#review-checklist).

**Must** and **Should** mean the same as in ARCHITECTURE.md: breaking a Must needs a
written reason, and a Should is the default.

## Cheat sheet

### Which signal?

| You want to know | Use | Example |
| --- | --- | --- |
| how much, how often, how fast | a metric | payments declined per minute |
| what happened in one case | a log | why order 1042 was declined |
| where the time went | a trace | checkout waited two seconds on the provider |
| whether to send traffic here | a readiness check | the app has finished starting |
| who changed what, as a required record | an audit trail, which isn't observability ([PAA-09](ARCHITECTURE.md#paa-09-side-effects-are-visible-in-the-operation-that-causes-them)) | who refunded an order |

### Where to measure

| Place | Measure |
| --- | --- |
| Entry point | requests, errors by kind, duration |
| Operation | business results: orders placed, payments declined |
| Adapter | calls to each provider, failures, timeouts, duration |
| Queue | jobs waiting, age of the oldest job, failures |
| Database | connections in use, slow queries |

### The rules

| ID | Rule | Level |
| --- | --- | --- |
| **Metrics** | | |
| [OBS-01](#obs-01-measure-what-users-notice-first) | Measure what users notice first | Should |
| [OBS-02](#obs-02-metric-labels-have-a-small-known-set-of-values) | Metric labels have a small, known set of values | Must |
| [OBS-03](#obs-03-business-results-have-metrics-too) | Business results have metrics too | Should |
| **Logs and traces** | | |
| [OBS-04](#obs-04-logs-are-structured-and-carry-a-request-id) | Logs are structured and carry a request ID | Must |
| [OBS-05](#obs-05-secrets-and-personal-data-stay-out-of-every-signal) | Secrets and personal data stay out of every signal | Must |
| [OBS-06](#obs-06-trace-requests-that-cross-processes) | Trace requests that cross processes | Should |
| **Health and alerts** | | |
| [OBS-07](#obs-07-a-health-check-answers-one-question) | A health check answers one question | Must |
| [OBS-08](#obs-08-every-alert-needs-a-person-to-act) | Every alert needs a person to act | Must |
| **Code** | | |
| [OBS-09](#obs-09-a-failure-to-report-never-fails-the-operation) | A failure to report never fails the operation | Must |

## Order of work

Stop at the step that fits your application. A small app with one module usually needs
only the first two.

1. **Know when it's down.** Add a health check, and have something outside the app call
   it. *Done when* stopping the app alerts a person.
2. **Write useful logs.** Use named fields and a request ID, and keep secrets out.
   *Done when* you can find everything one failed request did.
3. **Measure the entry points.** Count requests and errors, and record duration. Add one
   or two business results. *Done when* you can tell whether the last release made things
   worse.
4. **Alert on what users notice.** *Done when* each alert names a first step.
5. **Trace across processes.** Only when a request passes through several. *Done when* a
   slow request shows which part was slow.

## Rulebook

IDs are never renumbered or reused.

### Metrics

#### OBS-01: Measure what users notice first

**Should.** For each entry point, record how many requests arrive, how many fail and how
long they take. Add CPU, memory and other causes after that.

- **Why:** a busy CPU may harm nobody, while a slow checkout always matters.
- **Exception:** limits that fail suddenly, such as a full disk. Watch those directly.
- **Check:** would these numbers show a problem before a customer reports it?

Look at percentiles for duration, not only the average. An average can look fine while one
request in twenty is very slow.

**Reliability targets.** A target such as "99.5% of checkouts succeed within two seconds,
measured over 30 days" is often called a service level objective (SLO). Set one when people
disagree about whether to fix reliability or build features. Choose a number below 100%:
the gap is how much failure you accept. A small team can start without one.

#### OBS-02: Metric labels have a small, known set of values

**Must.** Label by route, status or provider. Never label by user, order or full URL.

```python
# Avoid: one new series for every order
declined.add(1, order_id=order.id)

# Prefer: put the order ID in a log
declined.add(1, provider="acme", reason="card_expired")
```

- **Why:** many metric systems store each combination of labels separately, so an
  unlimited label makes them slow and expensive.
- **Exception:** a store built for labels with many values. Know what it costs first.
- **Check:** can you list every value this label can have?

Labels multiply: 5 routes, 4 statuses and 10 providers can make 200 series. Some log
stores index labels in the same way, so keep IDs in the log's fields there too.

#### OBS-03: Business results have metrics too

**Should.** Count the results the business cares about, such as orders placed and
payments declined.

- **Why:** every request can succeed technically while nobody manages to buy anything.
- **Exception:** an internal tool with too little traffic for a trend to mean anything.
- **Check:** if checkout quietly stopped working, which number would change?

### Logs and traces

#### OBS-04: Logs are structured and carry a request ID

**Must.** Write named fields rather than sentences. The entry point accepts or creates a
request ID, and jobs and outgoing calls pass it on.

```python
log.info("payment_declined", order_id=order.id, reason=payment.reason)
# the logging context adds request_id
```

- **Why:** you can search by field, and follow one request through its jobs and providers.
- **Exception:** a command-line tool whose output is read by a person.
- **Check:** starting from one failed request, can you find the logs of the jobs it
  started?

If you use tracing, the trace ID can be the request ID. An ID from outside is untrusted
input: limit its length and characters, or replace it. Remove line breaks from any
untrusted value you log, or an attacker can forge log lines.

#### OBS-05: Secrets and personal data stay out of every signal

**Must.** Log IDs rather than names, emails, tokens or whole request bodies. The same
applies to metric labels and traces, including what automatic instrumentation collects,
such as full URLs and database queries.

- **Why:** logs are copied widely, kept for a long time and read by more people than the
  database is.
- **Exception:** personal data you have a documented reason to keep, with restricted
  access and a deletion date. Secrets have no exception.
- **Check:** search a day of logs for a test customer's email and token. Is either there?

If a secret does reach a log, replace it
([SEC-11](SECURITY-GUIDE.md#sec-11-replace-a-leaked-secret-dont-just-delete-it)).

#### OBS-06: Trace requests that cross processes

**Should.** When a request passes through several services or jobs, pass the trace context
along with each call and message, and record a span for each step.

- **Why:** each process sees only its own part, so none of them can show where the time
  went.
- **Exception:** one process and a database. Logs with a request ID and durations are
  usually enough.
- **Check:** pick a slow request. Can you see which call was slow?

Use the standard [`traceparent` header](https://www.w3.org/TR/trace-context/) rather than
your own. If you keep only some traces, a choice made when the request starts can't know
whether it will fail. To keep every failed trace, choose after the trace is complete.

### Health and alerts

#### OBS-07: A health check answers one question

**Must.** Keep "should this process be restarted?" apart from "should it receive traffic?"

| Check | Question | Looks at |
| --- | --- | --- |
| Liveness | Is the process stuck? | the process only |
| Readiness | Can it serve requests now? | startup finished, and what it can't work without |

- **Why:** if liveness checks the database, a database outage restarts every healthy
  process and makes the outage worse.
- **Exception:** a platform that offers only one check. Decide which question it answers.
- **Check:** what happens to each process when the database is down for a minute?

#### OBS-08: Every alert needs a person to act

**Must.** An alert says what is wrong, who is affected and what to do first. Anything that
can wait belongs on a dashboard or in a ticket.

- **Why:** people learn to ignore alerts that need nothing from them, then miss the one
  that matters.
- **Exception:** none.
- **Check:** what did someone do the last time this alert fired?

### Code

#### OBS-09: A failure to report never fails the operation

**Must.** If the metrics or log service is down, the application keeps working. Send
signals in the background, with a limit on how many can wait.

- **Why:** a tool for watching outages shouldn't cause one.
- **Exception:** required audit records. They are business data, saved in the operation's
  transaction (PAA-09).
- **Check:** does checkout still work with the reporting service unreachable?

## Toolbox

Start with what your hosting platform already gives you. Add a tool when you can name the
question you can't answer without it. **Bold** marks the suggested first choice.

Licenses, releases and published advisories were checked on 2026-12-31. The tools weren't
run for this guide.

| Job | Tools | Good to know |
| --- | --- | --- |
| Produce signals from code | **[OpenTelemetry](https://opentelemetry.io/docs/languages/)** | Works with many backends, so changing one needn't change your code. Support for each signal [varies by language](https://opentelemetry.io/status/) |
| Receive, filter and forward signals | **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** | Optional at first. 0.167.0 or later |
| Store and query metrics | **[Prometheus](https://github.com/prometheus/prometheus)**, [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) | Prometheus 3.12.0 or later |
| Store and search logs | **[Loki](https://github.com/grafana/loki)**, [VictoriaLogs](https://github.com/VictoriaMetrics/VictoriaLogs) | Loki needs few labels with few values (OBS-02). AGPL license |
| Store and search traces | **[Jaeger](https://github.com/jaegertracing/jaeger)**, [Tempo](https://github.com/grafana/tempo) | Tempo has an AGPL license |
| Draw dashboards | **[Grafana](https://github.com/grafana/grafana)** | AGPL license. Several high-severity advisories in June 2026, so use a current release |
| Send alerts | **[Alertmanager](https://github.com/prometheus/alertmanager)** | Works with Prometheus. 0.34.2 or later |
| Check from outside that the app is up | **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** | Run it somewhere that doesn't fail with the app. 2.5.9 or later |
| Group errors from code | [Sentry](https://github.com/getsentry/sentry) | The Functional Source License isn't a standard open-source license |

These tools hold sensitive data and often have an admin page. Require a login, keep them
off the public internet, and update them like the application itself.

## Review checklist

**Metrics**
- [ ] A new entry point records requests, errors and duration. (OBS-01)
- [ ] Every metric label has a short list of possible values. (OBS-02)
- [ ] A new business operation has a count of its results, where the trend matters. (OBS-03)

**Logs and traces**
- [ ] Logs use named fields, and jobs and outgoing calls carry the request ID. (OBS-04)
- [ ] No secret, personal data or whole request body is recorded. (OBS-05)
- [ ] Calls and messages to other processes pass the trace context, if you use tracing. (OBS-06)

**Health and alerts**
- [ ] The liveness check doesn't call the database or another service. (OBS-07)
- [ ] A new alert says who is affected and what to do first. (OBS-08)

**Code**
- [ ] The operation still works when reporting fails. (OBS-09)
- [ ] Required audit records are saved with the change, not sent as logs. (PAA-09)

## Sources

The rules are this guide's own judgment, informed by:

- Google's *Site Reliability Engineering*:
  [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
  for symptoms before causes and alerts that need a person (OBS-01, OBS-08), and
  [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) for
  percentiles and targets below 100%
- Prometheus: [naming](https://prometheus.io/docs/practices/naming/) for labels (OBS-02),
  [instrumentation](https://prometheus.io/docs/practices/instrumentation/) and
  [alerting](https://prometheus.io/docs/practices/alerting/)
- Grafana Loki, [Cardinality](https://grafana.com/docs/loki/latest/get-started/labels/cardinality/):
  labels in a log store (OBS-02)
- OWASP, [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html):
  what to keep out of logs, forged log lines, and testing what happens when logging fails
  (OBS-04, OBS-05, OBS-09)
- OpenTelemetry: [handling sensitive data](https://opentelemetry.io/docs/security/handling-sensitive-data/)
  (OBS-05) and [sampling](https://opentelemetry.io/docs/concepts/sampling/) (OBS-06)
- W3C, [Trace Context](https://www.w3.org/TR/trace-context/): the `traceparent` header (OBS-06)
- Kubernetes, [liveness, readiness and startup probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/):
  the difference between the checks, and how a bad liveness check spreads a failure (OBS-07)
