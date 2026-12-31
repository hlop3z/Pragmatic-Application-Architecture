# Pragmatic Observability Guide (draft)

> **Status: draft, started 2026-12-31. Nothing here is a rule yet.** IDs and levels are
> provisional and can change until the guide is published. The
> [open questions](#open-questions) come first.

> **Collect a signal because someone will use it to answer a question.**

Practices for seeing what a running application is doing: metrics, logs, traces, health
checks and alerts, in any language. [ARCHITECTURE.md](../../ARCHITECTURE.md) covers where
the code goes. This guide covers what that code reports once it runs. Deploys, backups and
incident response are out of scope.

**Must** and **Should** mean the same as in ARCHITECTURE.md.

## Cheat sheet

### Which signal?

| You want to know | Use | Example |
| --- | --- | --- |
| how much, how often, how fast | a metric | payments declined per minute |
| what happened in one case | a log | why order 1042 was declined |
| where the time went | a trace | checkout waited two seconds on the provider |
| whether to send traffic here | a readiness check | the app has finished starting |
| who changed what, as a required record | an audit trail, which isn't observability ([PAA-09](../../ARCHITECTURE.md#paa-09-side-effects-are-visible-in-the-operation-that-causes-them)) | who refunded an order |

### Where to measure

| Place | Measure |
| --- | --- |
| Entry point | requests, errors by kind, duration |
| Operation | business results: orders placed, payments declined |
| Adapter | calls to each provider, failures, timeouts, duration |
| Queue | jobs waiting, age of the oldest job, failures |
| Database | connections in use, slow queries |

### Proposed rules

| ID | Rule | Level |
| --- | --- | --- |
| **Metrics** | | |
| OBS-01 | Measure what users notice first | Should |
| OBS-02 | Metric labels have a small, known set of values | Must |
| OBS-03 | Business results have metrics too | Should |
| **Logs and traces** | | |
| OBS-04 | Logs are structured and carry a request ID | Must |
| OBS-05 | Secrets and personal data stay out of every signal | Must |
| **Health and alerts** | | |
| OBS-06 | A health check answers one question | Must |
| OBS-07 | Every alert needs a person to act | Must |
| **Code** | | |
| OBS-08 | A failure to report never fails the operation | Must |

## Rulebook

### Metrics

#### OBS-01: Measure what users notice first

**Should.** For each entry point, record how many requests arrive, how many fail and how
long they take. Add CPU, memory and other causes after that.

- **Why:** a busy CPU may harm nobody, while a slow checkout always matters.
- **Exception:** limits that fail suddenly, such as a full disk. Watch those directly.
- **Check:** would these numbers show a problem before a customer reports it?

Look at percentiles for duration, not only the average. An average can look fine while one
request in twenty is very slow.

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

A request ID from outside is untrusted input. Limit its length and characters, or replace
it.

#### OBS-05: Secrets and personal data stay out of every signal

**Must.** Log IDs rather than names, emails, tokens or whole request bodies. The same
applies to metric labels and traces.

- **Why:** logs are copied widely, kept for a long time and read by more people than the
  database is.
- **Exception:** personal data you have a documented reason to keep, with restricted
  access and a deletion date. Secrets have no exception.
- **Check:** search a day of logs for a test customer's email and token. Is either there?

### Health and alerts

#### OBS-06: A health check answers one question

**Must.** Keep "should this process be restarted?" apart from "should it receive traffic?"

| Check | Question | Looks at |
| --- | --- | --- |
| Liveness | Is the process stuck? | the process only |
| Readiness | Can it serve requests now? | startup finished, and what it can't work without |

- **Why:** if liveness checks the database, a database outage restarts every healthy
  process and makes the outage worse.
- **Exception:** a platform that offers only one check. Decide which question it answers.
- **Check:** what happens to each process when the database is down for a minute?

#### OBS-07: Every alert needs a person to act

**Must.** An alert says what is wrong, who is affected and what to do first. Anything that
can wait belongs on a dashboard or in a ticket.

- **Why:** people learn to ignore alerts that need nothing from them, then miss the one
  that matters.
- **Exception:** none.
- **Check:** what did someone do the last time this alert fired?

### Code

#### OBS-08: A failure to report never fails the operation

**Must.** If the metrics or log service is down, the application keeps working. Send
signals in the background, with a limit on how many can wait.

- **Why:** a tool for watching outages shouldn't cause one.
- **Exception:** required audit records. They are business data, saved in the operation's
  transaction (PAA-09).
- **Check:** does checkout still work with the reporting service unreachable?

## Open questions

- [ ] **OBS-01:** should the guide cover reliability targets (SLOs), or leave them out for
      small teams?
- [ ] **Traces:** do they need their own rule, or are request IDs enough until there are
      several services?
- [ ] **Small apps:** what is the least a single-module app should have?
- [ ] **Overlap:** does OBS-05 belong here or in the security guide?

## Before publishing

- [ ] Settle the open questions and fix the levels and IDs.
- [ ] Add a toolbox. Check each tool's documentation first; OpenTelemetry and Prometheus
      are candidates, not yet reviewed.
- [ ] Add a review checklist and sources. This draft cites none.
- [ ] Move the file to the repo root, fix its links and add it to the README.
