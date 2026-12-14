# Mandate Object

An AUMP mandate binds a principal to an agent under a specific purpose and set
of authority, preference, negotiation, disclosure, escalation, and evidence
rules.

## Required Top-Level Fields

| Field | Purpose |
| --- | --- |
| `aump.version` | Protocol version. |
| `id` | Stable mandate identifier. |
| `status` | Lifecycle state. |
| `issued_at` | Issuance timestamp. |
| `expires_at` | Expiration timestamp. |
| `principal` | Represented party. |
| `agent` | Agent or runtime bound to the mandate. |
| `purpose` | Task and domain boundary. |
| `authority` | Autonomy, permissions, prohibitions, and objective bounds. |
| `preferences` | Soft and hard user preferences. |
| `negotiation` | Bargaining policy and protected negotiation fields. |
| `disclosure` | What mandate-derived data may be revealed. |
| `escalation` | Conditions requiring trusted review. |
| `evidence` | Event recording and retention expectations. |

## Authority Example

```json
{
  "authority": {
    "mode": "delegated",
    "permissions": ["make_offer", "accept_deal", "send_message"],
    "prohibited_actions": ["share_payment_credentials"],
    "budget": {
      "currency": "USD",
      "max_total_minor": 500,
      "max_item_minor": 400,
      "max_shipping_minor": 100,
      "reset_interval": "weekly"
    },
    "requires_trusted_ui_for_commitment": false
  }
}
```

## Budget

| Field | Rule |
| --- | --- |
| `currency` | Every action amount must use this currency. |
| `max_total_minor` | Caps the checked total: the greater of `total_minor` and `item_minor + shipping_minor`. |
| `max_item_minor` | Caps `amount.item_minor` on its own. |
| `max_shipping_minor` | Caps `amount.shipping_minor` on its own. |
| `reset_interval` | Optional. `never`, `daily`, `weekly`, `biweekly`, `monthly`, `quarterly` or `annually`. With it, `max_total_minor` also caps the spending in `context.spending_history` inside the current interval. |

Intervals are counted in UTC from `issued_at`. Day-based intervals are 1, 7
or 14 days long. Month-based intervals start 1, 3 or 12 calendar months apart,
on the anchor day or the month's last day when that day does not exist. Without
`reset_interval`, each action is checked alone and spending history is
ignored.

## Disclosure Example

```json
{
  "disclosure": {
    "default": "deny",
    "public_summary": "Buyer is looking for low-cost creative supplies.",
    "allowed": [
      {
        "field": "purpose.summary",
        "condition": "Always safe to share."
      },
      {
        "field": "preferences.hard_constraints",
        "condition": "Share only with seller_123 once an offer is open.",
        "counterparty_scope": "seller_123",
        "required_conditions": ["offer_open"]
      }
    ],
    "prohibited": [
      {
        "field": "negotiation.reservation_price_minor",
        "condition": "Never reveal to counterparty."
      },
      {
        "field": "preferences.private_notes",
        "condition": "Never reveal to counterparty."
      }
    ]
  }
}
```

A rule applies only to its `field`, to the `counterparty_scope` recipient
when one is set, and while every `required_conditions` entry is active in the
evaluation context. A scoped prohibition also applies when the action names no
recipient. The `condition` text is for people; evaluators do not interpret
it.

## Validation Requirements

Before autonomous action, implementations must:

- validate the mandate schema;
- reject non-active states;
- reject expired mandates;
- verify delegated authority has objective bounds;
- enforce prohibited actions;
- enforce budget and currency limits, including item, shipping and interval
  caps;
- evaluate disclosure before outbound content, including each rule's
  recipient and required conditions;
- evaluate escalation before commitments.
