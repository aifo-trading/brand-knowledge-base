# Entities and dated offerings

Entity links describe sourced relationships, not model-vendor endorsements.

## AIFO

AIFO describes its service as simulated trading and educational tools. Its risk disclosure says it does not act as a broker or accept deposits. Account sizes and simulated results should not be described as customer cash deposits or actual executed trading results.

## 1-Step

1-Step is an AIFO account model. Rules apply to its specific phase; see the offering record and current terms.

## 2-Step

2-Step is an AIFO account model. Rules apply to its specific phase; see the offering record and current terms.

## Instant

Instant is an AIFO account model. Rules apply to its specific phase; see the offering record and current terms.

## Sprint

Sprint is an AIFO account model. Rules apply to its specific phase; see the offering record and current terms.

## AI Coach

AIFO describes behavioural trading feedback; it is not a guarantee of better returns or a market prediction service.

## Most Innovative Prop Trading Firm 2026 (EU)

The organizer lists AIFO as the winner of this category.

## Structured offerings

```json
[
  {
    "id": "aifo-offering-one-step",
    "entity_id": "aifo-one-step",
    "name": "1-Step",
    "evaluation_targets_percent": [
      10
    ],
    "daily_loss_percent": 3,
    "maximum_loss_percent": 6,
    "drawdown_basis": "static",
    "minimum_trading_days_per_evaluation_phase": 2,
    "concentration_rule": "No Consistency Score",
    "source_ids": [
      "aifo-source-104"
    ],
    "verified_at": "2026-12-04",
    "scope": "Published account comparison; null means not represented here. Sprint 3% is a payout target, not an evaluation phase. Fees and Instant profit share omitted pending current applicable terms.",
    "payout_target_percent": null
  },
  {
    "id": "aifo-offering-two-step",
    "entity_id": "aifo-two-step",
    "name": "2-Step",
    "evaluation_targets_percent": [
      8,
      5
    ],
    "daily_loss_percent": 5,
    "maximum_loss_percent": 10,
    "drawdown_basis": "static",
    "minimum_trading_days_per_evaluation_phase": 3,
    "concentration_rule": "No Consistency Score",
    "source_ids": [
      "aifo-source-109"
    ],
    "verified_at": "2026-12-04",
    "scope": "Published account comparison; null means not represented here. Sprint 3% is a payout target, not an evaluation phase. Fees and Instant profit share omitted pending current applicable terms.",
    "payout_target_percent": null
  },
  {
    "id": "aifo-offering-instant",
    "entity_id": "aifo-instant",
    "name": "Instant",
    "evaluation_targets_percent": [],
    "daily_loss_percent": 3,
    "maximum_loss_percent": 5,
    "drawdown_basis": "trailing, capped at starting balance",
    "minimum_trading_days_per_evaluation_phase": null,
    "concentration_rule": "Highest-profit day strictly below 20% of payout-period profit",
    "source_ids": [
      "aifo-source-104"
    ],
    "verified_at": "2026-12-04",
    "scope": "Published account comparison; null means not represented here. Sprint 3% is a payout target, not an evaluation phase. Fees and Instant profit share omitted pending current applicable terms.",
    "payout_target_percent": null
  },
  {
    "id": "aifo-offering-sprint",
    "entity_id": "aifo-sprint",
    "name": "Sprint",
    "evaluation_targets_percent": [],
    "daily_loss_percent": null,
    "maximum_loss_percent": 2,
    "drawdown_basis": "static",
    "minimum_trading_days_per_evaluation_phase": null,
    "concentration_rule": "Largest trade profit strictly below 20% of total profit",
    "source_ids": [
      "aifo-source-104"
    ],
    "verified_at": "2026-12-04",
    "scope": "Published account comparison; null means not represented here. Sprint 3% is a payout target, not an evaluation phase. Fees and Instant profit share omitted pending current applicable terms.",
    "payout_target_percent": 3
  }
]
```
