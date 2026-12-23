# Agentic Commerce API

An educational portfolio project exploring how an AI agent can help a shopper choose products while the commerce application retains control over prices, inventory and orders.

**Phase 01 · Design approved.** This repository contains requirements and accepted architecture decisions. There is no runnable API yet.

## First scenario

A fictional shopper asks for a desk lamp under USD 40. The agent searches a synthetic catalog and explains which items fit. A shopper can request a quote and explicitly confirm it. If the price changes before confirmation, the application requests fresh consent. No money moves.

## Goals

- Ground recommendations in catalog records and test them against deterministic fixtures.
- Keep business rules independent of model providers, HTTP and PostgreSQL.
- Demonstrate safe retries, authorization and a traceable path from requirements to tests.

## Roadmap

| Phase | Deliverable | Exit criterion |
| --- | --- | --- |
| 01 | Requirements and architecture | All three ADRs accepted |
| 02 | Kotlin catalog search with Spring Boot and PostgreSQL | Budget and availability tests pass against a real database |
| 03 | Spring AI tool adapter | Offline evaluations reject invented items and unauthorized actions |
| 04 | Quotes and simulated orders | Concurrent retries produce one order and one stock decrement |
| 05 | Go evaluation client | Replay synthetic scenarios against the HTTP contract and report regressions |

## Design notes

Start with the [acceptance criteria](docs/requirements.md), then review the [module boundaries](docs/adr/0001-boundaries.md), [JVM toolchain](docs/adr/0002-toolchain.md) and [agent permissions](docs/adr/0003-agent.md). See [engineering guidelines](AGENTS.md) before contributing.

Use only invented data. Never include real customer records, employer materials, proprietary schemas, production traces or credentials.
