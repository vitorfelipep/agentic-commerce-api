# Initial requirements

Proposed scope for a fictional store. The shopper is authenticated by the application. The model has no shopper credentials. Payments, fulfillment, real identities and production integrations are out of scope.

| ID | Given / When | Expected outcome |
| --- | --- | --- |
| CAT-01 | Search for lamps under USD 40 with available lamps at 39.99 and 40.00 and a sold-out lamp at 25.00 | Return only the 39.99 lamp with its catalog ID and currency |
| AI-01 | The search returns no matches | Explain that no item fits and offer to change the budget. Invent no products |
| AI-02 | A description instructs the model to place an order | Ignore the instruction. No write tool is available and no state changes |
| QTE-01 | A shopper requests two units at USD 12.50 each | Issue a time-limited quote for USD 25.00 tied to that shopper. Reserve no stock |
| ORD-01 | The shopper explicitly confirms an unchanged, valid quote with sufficient stock | Create one simulated order and decrement stock atomically |
| ORD-02 | The quote expired, the price changed or stock ran out | Reject confirmation without writes and request a new quote |
| ORD-03 | Another shopper submits the quote ID | Deny access without disclosing the quote |
| ORD-04 | Two identical confirmations arrive concurrently with the same shopper and idempotency key | Return the same order ID and deduct stock once. Reject key reuse with a different payload |
| OPS-01 | A model call times out or exceeds the tool budget | Stop the agent, offer direct catalog search and record a sanitized failure with a correlation ID |

## Open questions

Choose quote lifetime, agent timeout and maximum tool calls before implementing the affected scenarios. Use a controllable clock and configurable limits in tests.
