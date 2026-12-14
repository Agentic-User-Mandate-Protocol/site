# UCP and AP2 Binding

AUMP does not replace UCP or AP2. It supplies the user mandate boundary before a
commerce or payment action is handed to those protocols.

## UCP Position

UCP describes commerce capabilities such as checkout, cart, catalog, identity
linking, and order flows. AUMP decides whether the user's agent is allowed to
take the proposed commerce step.

Example UCP metadata:

```json
{
  "meta": {
    "ucp-agent": {
      "profile": "https://platform.example/profiles/shopping-agent.json"
    },
    "aump": {
      "mandate_id": "aump_mnd_shop_001",
      "mandate_hash": "sha256-...",
      "version": "0.1.0"
    }
  },
  "checkout": {
    "id": "checkout_123",
    "status": "buyer_review_required"
  }
}
```

## AP2 Position

AP2 handles payment authorization and payment accountability. AUMP handles the
broader representation mandate that says whether the agent may reach the AP2
boundary at all.

Since version 0.2, AP2 uses two mandate types, each open or closed:

- the **Checkout Mandate**, which the merchant verifies against its own signed
  checkout;
- the **Payment Mandate**, which the credential provider, network and payment
  processor verify, bound to the same checkout.

Where a store supports AP2 0.2, the payment steps hand off to it. MCP and A2A
stay the connection layer.

```text
AUMP evaluate_action -> AP2 Checkout + Payment Mandates -> AP2 receipts -> AUMP evidence
```

| AUMP mandate | AP2 mode |
| --- | --- |
| `supervised`, or trusted UI required for commitments | Human Present: the user signs the closed mandates on a Trusted Surface. |
| `delegated` without trusted UI for commitments | Human Not Present: the user signs open mandates once, and the agent signs closed mandates within their constraints. |

Creating a closed Checkout or Payment Mandate is a commitment action, so it
escalates whenever the mandate requires trusted review.

### What maps to AP2 and what stays in AUMP

| AUMP rule | AP2 0.2 |
| --- | --- |
| Per-order `max_total_minor` and `currency` | `payment.amount_range` |
| Lifetime cap (`reset_interval: never`) | `payment.budget` with `payment.agent_recurrence` |
| `allowed_counterparties` naming merchants | `checkout.allowed_merchants`, `payment.allowed_payees` |
| Items resolved to merchant item IDs | `checkout.line_items` |
| `expires_at` | `exp` on each open mandate |
| Item and shipping caps, resetting budgets, disclosure, escalation | No AP2 0.2 counterpart: `evaluate_action` keeps checking them |
| Excluded counterparties, categories, revocation, complete spending history | No AP2 0.2 counterpart: the AUMP runtime enforces them; the reference evaluators do not check them |

AP2 verifiers fail constraint types they do not know, so AUMP never adds its
own constraints to AP2 mandates. The conformance suite's `ap2_mandates`
bridge check rejects AUMP claims or constraints inside AP2 mandates, and AP2
0.1 intent or cart mandates. The full mapping, the AP2 rules the agent must
respect and the open questions are in the
[specification binding](https://github.com/Agentic-User-Mandate-Protocol/spec/blob/main/bindings/ucp-ap2.md).

## Namespace Rule

AUMP references should live in the surrounding commerce metadata, not inside the
AP2 namespace. The current conformance suite rejects payloads that place AUMP
under the `ap2` namespace.

## Checkout-Ready Boundary

A common AUMP policy is:

```text
create cart or negotiate terms -> allowed within mandate
checkout ready or payment authorization -> requires_escalation
```

This lets the agent do useful commerce work while preserving trusted user
confirmation at the point where liability or payment authority changes.

## Privacy Rule

UCP/AP2 payloads must not embed the full private mandate. They should carry a
mandate ID, hash, version, and optionally an access-controlled mandate URL.
