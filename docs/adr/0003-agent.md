# ADR 0003 — Restrict the model to catalog reads

**Status** Accepted

## Context

A product description can contain hostile instructions. A generated recommendation cannot establish a shopper's intent to buy.

## Decision

Expose only a typed catalog search tool to Spring AI. Validate filters, cap results and check recommended IDs and amounts against returned records. Reject unsupported claims. Use a deterministic fake model for routine tests.

The shopper requests a quote through a separate application endpoint. Explicit confirmation binds the authenticated shopper, quote version and idempotency key. Revalidate price, expiration and stock before committing. Never interpret conversation text as authorization.

## Consequences

Checkout requires an extra interaction. Search remains available when the provider fails. Test these boundaries with AI-01, AI-02, ORD-01 through ORD-04 and OPS-01.
