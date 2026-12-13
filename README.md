# Smart AI Gateway

Self-healing LLM gateway for banking support. It routes each message to Qwen3-1.7B or Qwen3-4B on vLLM, monitors answer quality, and disables, reroutes or rolls back failing models. FastAPI, Prometheus, Grafana, Postgres, Jetstream2.

Team project for DSAN 6700 (App Deployment), Georgetown, Fall 2026. This is Sebastian Villalobos's fork of the team repository, [sv642-hub/app-assignment-1](https://github.com/sv642-hub/app-assignment-1).

![Architecture](docs/architecture.svg)

## What it does

A customer sends a banking-support message. Jev, a routing service, labels it `standard` or `complex` and gives an intent. The gateway sends standard messages to the small model and complex ones to the large model. The model picks one of 77 Banking77 intents, and the gateway builds the reply from a fixed policy card, so model text is never shown to the customer and message text is never stored.

Every reply is checked. If a model starts failing, the controller acts on its own:

- **Disable and reroute.** A model whose failure rate crosses a threshold, or that times out several times in a row, is taken out for a cooldown. Its traffic goes to the other model. The controller never disables the last usable model.
- **Roll back and canary.** Each model serves a release version. A bad release is rolled back, and a new release can run on a share of traffic first. A failing canary rolls itself back without touching the stable version.
- **Semantic monitor.** Compares each model's intent with Jev's, to catch a model that answers in the right format but with the wrong label.
- **Escalation.** A low-confidence small-model answer can be retried on the large model, using token confidence. It is off by default.
- **Fallbacks.** If Jev fails, a circuit breaker and a rule router take over.

## Results

All numbers below were measured on the real models unless marked as mock. Full tables and caveats are in [docs/REFERENCE.md](docs/REFERENCE.md#offline-evaluation).

| Banking77 test set (3,080 messages) | Qwen3-1.7B | Qwen3-4B |
| --- | --- | --- |
| Accuracy | 54.4% | 65.8% |
| Macro F1 | 55.1% | 66.7% |

- **Routing.** On the dev split (1,989 messages), the full gateway with Jev routing scored 54.9%, with 27% of messages going to the large model. The small model alone scored 51.8% and the large model alone 64.4%, though those two runs predate a later reply-schema change. The best any router between these two models could do on the test set is 69.7%.
- **Escalation.** On the dev split, escalating the 22% lowest-confidence small-model answers raised accuracy from 51.8% to 56.2%. Random escalation of the same share would reach about 54.6%.
- **Position bias in Jev.** Swapping the order of the two route options changed the route on 1.76% of 1,989 messages (95% CI 1.28 to 2.26), against 1.03% for two calls in the same order. That is 7,956 real calls with none failed. A repeat on December 3 gave a 1.26% difference.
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
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/POSTMORTEM.md](docs/POSTMORTEM.md), [discussion.pdf](discussion.pdf)
- [AGENTS.md](AGENTS.md): module-by-module layout

Banking77 is by PolyAI, CC BY 4.0. See [LICENSE](LICENSE) for this repository.
