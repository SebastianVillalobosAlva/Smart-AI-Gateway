# Smart AI Gateway

Self-healing LLM gateway for banking support. It routes each message to Qwen3-1.7B or Qwen3-4B on vLLM, monitors answer quality, and disables, reroutes or rolls back failing models. FastAPI, Prometheus, Grafana, Postgres, Jetstream2.

Team project for DSAN 6700 (App Deployment), Georgetown, Fall 2026. This is Sebastian Villalobos's fork of the team repository, [sv642-hub/app-assignment-1](https://github.com/sv642-hub/app-assignment-1).

![Request flow and self-healing loop](docs/workflow.svg)

## What it does

A customer sends a banking-support message. The gateway decides which model should answer it, the model picks one of 77 Banking77 intents, and the gateway builds the reply from a fixed policy card. Model text is never shown to the customer, and message text is never stored.

## Routing

Routing is the core of the gateway. Each message gets one route, `standard` or `complex`, and the route picks the model: standard goes to Qwen3-1.7B, complex to Qwen3-4B. The aim is to keep easy messages on the cheap model and spend the large one only where it helps.

1. **Jev decides the route.** One call to Jev (TypeSafe) answers two questions: the route, and the intent. The gateway uses only the route. Jev's intent is kept as a second opinion for the semantic monitor and never replaces the model's own intent.
2. **Every Jev answer is checked.** An invalid route answer falls back to the rule router for that message. An invalid intent answer keeps Jev's route.
3. **If Jev fails, a rule router takes over.** On a timeout (2 s by default) or an error, messages of 20 words or more go to the large model and shorter ones to the small model. After 5 failed Jev calls in a row, a circuit breaker skips Jev for 30 seconds, so customers don't wait on a dead service. The reply trace records which router chose and why.
4. **If the chosen model is down, the other one answers.** A disabled model, a failed call or a malformed reply sends the message to the other model, within a per-request deadline. A hung model costs a customer at most 6 seconds before the other model is tried.
5. **Low-confidence answers can escalate.** With escalation on, the gateway scores the small model's intent from its token probabilities and retries on the large model below a threshold. It is off by default.
6. **The controller changes the routes.** When the monitor sees a model failing, the controller disables it and its traffic moves to the other model. It never disables the last usable one. See below.

Jev's route order was tested for position bias, and the oracle router over the two models gives the ceiling for any routing rule. Both results are in the next section.

## Self-healing

Every reply is checked, and the monitor tracks each model's recent failures:

- **Disable and reroute.** A model whose failure rate crosses a threshold, or that times out several times in a row, is taken out for a cooldown.
- **Roll back and canary.** Each model serves a release version. A bad release is rolled back, and a new release can run on a share of traffic first. A failing canary rolls itself back without touching the stable version.
- **Semantic monitor.** Compares each model's intent with Jev's, to catch a model that answers in the right format but with the wrong label.

## Results

All numbers below were measured on the real models unless marked as mock. Full tables and caveats are in [docs/REFERENCE.md](docs/REFERENCE.md#offline-evaluation).

| Banking77 test set (3,080 messages) | Qwen3-1.7B | Qwen3-4B |
| --- | --- | --- |
| Accuracy | 54.4% | 65.8% |
| Macro F1 | 55.1% | 66.7% |

- **Routing.** On the dev split (1,989 messages), the full gateway with Jev routing scored 54.9%, with 27% of messages going to the large model. The small model alone scored 51.8% and the large model alone 64.4%, though those two runs predate a later reply-schema change. Median latency through the gateway was 578 ms, and 1,633 ms at the 95th percentile. The best any router between these two models could do on the test set is 69.7%, with 16% of messages on the large model.
- **Position bias in Jev.** Swapping the order of the two route options changed the route on 1.76% of 1,989 messages (95% CI 1.28 to 2.26), against 1.03% for two calls in the same order. That is 7,956 real calls with none failed. A repeat on December 3 gave a 1.26% difference.
- **Escalation.** On the dev split, escalating the 22% lowest-confidence small-model answers raised accuracy from 51.8% to 56.2%. Random escalation of the same share would reach about 54.6%.
- **Self-healing (mock models).** With a fault injected on the small model, the controller disabled it after 6 requests and about 3 seconds for an outage and a malformed-reply fault, and after 4 requests for a wrong-intent fault. No customer got a 503, and there were no false interventions in 72 normal requests. These runs used mock models, so they show how the loop behaves and say nothing about real models.

## Stack

Python 3.13, FastAPI, Pydantic, loguru. Postgres 18 for request history and controller actions. Prometheus and Grafana for metrics and alerts. React (Vite) front end behind Caddy with HTTPS. vLLM serving Qwen3 on a GPU host, deployed on Jetstream2 with Docker Compose and one-command deploy and rollback. CI runs ruff, mypy, pytest, the frontend tests and gitleaks, then publishes images to GHCR.

## My part

I owned the semantic monitor and controller (reroute, fall back, roll back), Prometheus and Postgres, integration across the team's areas, and documentation. That includes the alert rules and runbooks, the recovery-time measurements, and the deploy, backup and restore scripts.

Teammates: Verness Chin (gateway, Jev client, routing), Pavlos Baffes (GPU host, vLLM, Compose), Yanzhen Gao (Qwen backends, accuracy baselines), Jackson Howes (linear probe, canary, Chaos screen), Eric Kim (Banking77 dev split, Jev route-order experiment). See [docs/TEAM_PLAN.md](docs/TEAM_PLAN.md).

## Run it

```bash
docker compose up -d --build --wait
```

Open http://localhost:8080. By default Jev and both Qwen models are mocks, so no GPU or API key is needed. Real Jev and real Qwen are switched on with settings described in [docs/REFERENCE.md](docs/REFERENCE.md#configuration-and-env-files).

## More

- [docs/REFERENCE.md](docs/REFERENCE.md): the full original README (API, configuration, deployment, evaluation)
- [docs/MONITORING.md](docs/MONITORING.md): monitoring and recovery runbook
- [docs/architecture.svg](docs/architecture.svg): the component diagram
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/POSTMORTEM.md](docs/POSTMORTEM.md), [discussion.pdf](discussion.pdf)
- [AGENTS.md](AGENTS.md): module-by-module layout

Banking77 is by PolyAI, CC BY 4.0. See [LICENSE](LICENSE) for this repository.
