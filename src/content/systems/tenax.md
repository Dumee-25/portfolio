---
title: 'Tenax: An AI Model Routing Gateway'
order: 5
status: prototype
summary: 'An app calls one OpenAI-style endpoint and Tenax picks the model. It drops models that break a hard rule, scores the rest on cost, speed and reliability, falls back before the first token if one fails, and stores why it chose.'
stack: ['FastAPI', 'PostgreSQL', 'Redis', 'SQLAlchemy', 'Alembic', 'Next.js', 'Docker Compose', 'Prometheus', 'Ollama']
hardware: 'Developed on RTX 4050 (6GB) / Ryzen 7; the whole stack runs in Docker on one laptop, against a deterministic mock model and, optionally, a local model in Ollama. Every figure on this page was measured there.'
cost_profile: '$0 so far: no paid API is called anywhere in the repository. Prices used in routing are declared by an admin, and each explanation labels them "admin_declared, not verified".'
privacy: 'A request stores its metadata, decision and cost, never its prompt or response. Provider credentials are sealed and opened only for the one call that needs them. The gateway runs on its own database role that cannot read people, sessions or the audit log.'
human_in_the_loop: 'Routing policies are versioned and published by an admin. A new policy can run in observe mode (decided alongside, never served) and be compared in the Lab before it takes traffic, and every decision is stored with its explanation and margin.'
limitations:
  - 'Measured on one laptop against a mock model. The overhead target (p95 under 75 ms) holds up to about 15 requests a second per gateway process, not 20; the written operating envelope supports 12.'
  - 'No real users or provider traffic yet. The cost, latency and reliability figures the router scores on are declared, and quality comes from local evaluation sets.'
  - 'Staging is one host with no high availability. A KMS-backed credential opener, e-mail flows and stored policy drafts are deliberately left out, each with a written decision record.'
  - 'A request caught by a database stall is answered within 2 s but left in progress, without its attempt records.'
failure_modes:
  - 'A model that breaks a hard rule (capability, region, budget, health or a quality gate) is dropped before scoring, so a cheaper model cannot win by ignoring a constraint.'
  - 'If the chosen model fails before its first byte, the next eligible model from the same policy version is tried. After the first streamed chunk it never switches models.'
  - 'If Redis or PostgreSQL is down, requests are refused with a retryable 503, never served without limits or unrecorded.'
  - 'Budgets are reserved atomically before each call, so concurrent requests cannot overspend a hard budget.'
  - 'A stalled database costs a request one 2-second timeout at most.'
reproduce:
  command: 'git clone https://github.com/Dumee-25/AdaptiveRouter-public && cd AdaptiveRouter-public && uv run scripts/tasks.py install && uv run scripts/tasks.py smoke'
  environment: 'Docker Desktop with Compose v2, uv, Node.js 24 and Python 3.13. Ollama only for the optional local-model check.'
  runtime: 'Not timed. The first run builds every image; a one-shot seed job registers a synthetic organization, a development key and the routing policies.'
  expected_output: 'smoke test passed after 95 checks, with the stack left running: the console at http://127.0.0.1:13000 and the gateway at http://127.0.0.1:18080.'
receipts:
  - { label: 'repository', url: 'https://github.com/Dumee-25/AdaptiveRouter-public' }
  - { label: 'load and failure test results', url: 'https://github.com/Dumee-25/AdaptiveRouter-public/blob/main/docs/operations/load-tests.md' }
  - { label: 'pilot operating envelope', url: 'https://github.com/Dumee-25/AdaptiveRouter-public/blob/main/docs/operations/pilot-envelope.md' }
  - { label: 'decision record: one database timeout at most', url: 'https://github.com/Dumee-25/AdaptiveRouter-public/blob/main/docs/adr/0044-a-request-waits-out-one-database-timeout.md' }
  - { label: 'CI runs', url: 'https://github.com/Dumee-25/AdaptiveRouter-public/actions' }
home:
  rank: 2
  line: 'Apps call one OpenAI-style endpoint. Tenax drops models that break a hard rule, scores the rest, falls back before the first token if one fails, and stores why it chose.'
  meta: 'Docker on one laptop, mock model, no paid APIs'
  limit: 'Measured on one machine: the latency target holds to about 15 requests a second per process.'
last_verified: 2026-12-19
---

Tenax is a gateway for AI models. An app sends every request to one
OpenAI-style endpoint, and the routing engine, AdaptiveRouter, picks the model
that serves it. The pick matters less than the record: every decision is stored
with its reasons, so you can check it afterwards.

## How a decision is made

1. **Hard rules first.** A model that lacks a capability, sits in the wrong
   region, breaks the budget, has an open circuit breaker or fails the task's
   quality gate is dropped.
2. **Then a strategy.** The models that remain are scored on cost, speed and
   reliability under a versioned policy.
3. **Then the record.** The choice, the policy version, every candidate with
   its reason code, the score and the margin to the runner-up are stored. The
   request's content is not.

In one stored decision, a classifying request had four candidates. The economy
model was out because its quality evaluation was stale, and the local model
because it scored 0.91 against a 0.95 gate. The fast model won on a weighted
score of 0.976, 0.044 ahead of the premium one.

## What it does now

- Retries and fallback before the first streamed token, circuit breakers, and
  per-key and per-deployment rate limits in Redis.
- Budgets reserved in PostgreSQL before each call and settled at the real cost.
- A console for providers, sealed credentials, models, keys and policies, with
  organizations, roles and an audit log.
- Insights read from the gateway's own records: traces, spend, latency and
  fallbacks.
- A Lab that compares policies on the same samples (simulated, replayed or
  live) before they take traffic.
- Backups with a tested restore, a local staging stack behind TLS, runbooks and
  a written operating envelope.

## Measured

On the development laptop, against the mock model: one gateway process serves
58 to 64 requests a second, a routing decision takes under half a millisecond at
p95, and at 12 requests a second the gateway adds under 75 ms at p95. There are
over 1,500 automated tests and a 95-check end-to-end smoke run.

## A bug worth writing down

Under a database stall, the load test showed requests stuck for about 7
seconds. It was two timeouts in a row, and inside each the database driver
could spend up to 10 more seconds trying to cancel the query. A request now
waits out one 2-second timeout at most. My first fix bounded it as well, but
it made every normal request about 2.6 ms slower in side-by-side runs, so it
was dropped in favour of changing how the connections handle a cancelled
query.

## Where it stands

Seven of the eight planned phases are done. The optional eighth, adaptive
quality optimisation, is not started. Nothing is deployed for real users.
