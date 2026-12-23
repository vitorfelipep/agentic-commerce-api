# ADR 0001 — Start with a modular monolith

**Status** Accepted

## Context

A small learning project needs testable boundaries and consistent stock updates. Separate deployments would introduce network failures before the workflow is understood.

## Decision

Use one Kotlin application and PostgreSQL. Catalog owns product descriptions and prices. Ordering owns quotes, sellable stock and orders. Shopping Assistance coordinates read-only search. Each module exposes use cases through inbound ports and accesses infrastructure through outbound ports.

During confirmation, read and lock the current price through a Catalog port inside the same database transaction as the Ordering stock check and order insert. Enforce uniqueness for each shopper and idempotency key. Keep model calls outside transactions.

## Consequences

Local transactions simplify concurrency tests. Modules share a deployment and transaction manager. Use Go first for an external scenario runner. Revisit service extraction only with evidence of independent scaling or deployment needs.
