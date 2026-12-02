# SeatScout: Event Recommendation System — Assessment Result

**Source**: [Event Recommendation System (LeetCode Project)](https://leetcode.com/project/?detail=event-campaigns)  
**Report**: [Assessment Report (LeetCode)](https://leetcode.com/project/event-campaigns/report/ooiv87/)  
**Runtime**: Python 3.11  
**Submitted**: Dec 01, 2026 19:20  
**Time Spent**: 55m 57s (5 agent exchanges)  
**Overall Score**: **97 / 100 pts**

---

## Score Breakdown

| Category | Score | Notes |
| --- | ---: | --- |
| Code behavior | **50 / 50** | 11 / 11 hidden tests passed |
| Code quality | **19.6 / 20** | Clean, stateless rules and clear recommender pipeline |
| Judgment & direction | **9.2 / 10** | Exact behavior specifications and regression test direction |
| First-hand verification | **9.6 / 10** | Repeated full-suite and targeted `unittest` runs |
| Design reasoning | **8.7 / 10** | Q1: 100/100, Q2: 78/100, Q3: 80/100 |

### Hidden Test Results (11 / 11 Passed)

- Location rules: `3 / 3`
- Time rules: `2 / 2`
- Price rule: `2 / 2`
- Composing and reusing rules: `2 / 2`
- Tiers, limits and the last resort: `2 / 2`

---

## Feedback & Updates Applied

### Code (`campaigns.py` & `test_client.py`)
- All 11 hidden tests and all 16 local tests in `test_client.py` pass without changes needed to `campaigns.py` or `test_client.py`:
  - Stateless `WithinMiles`, `_origin` precedence (`location` > known `home_city` > `None`), and `InMetroArea` (home city + direct bidirectional adjacency).
  - Exact UTC weekend window `[Saturday 00:00, Monday 00:00)` in `ThisWeekend` and closed `[now, now + days * 24h]` in `WithinDays`.
  - In-stock strict `< cents` filtering (`quantity > 0 and price_cents < cents`) in `PriceUnder`.
  - Short-circuiting, order-independent `AllOf`/`AnyOf` combinators supporting arbitrary nesting and custom `Rule` objects.
  - `Recommender.recommend` pipeline: eligibility filtering, `(starts_at, id)` sorting, `limit` applied via `islice` **after** tier matching, and unconditional fallback for every customer.

### Essay (`REFLECTION.essay`) — Updated to Address Feedback
- **Q1 (100 / 100)**: Kept intact — covers the `Rule.matches(event, context)` protocol, data-only `Campaign` tiers, combinators, experimental rule insertion, and stateless reuse guarantees.
- **Q2 (78 / 100 -> Updated)**: Added the missing pieces from feedback:
  - **Deterministic assignment** via consistent hash-based bucketing (`hash(customer.id + experiment_id)`).
  - **Structured attribution logging** of `campaign`, `variant`, and `serving_tier` on every impression/click/conversion.
  - **Pre-set decision rules** defined prior to launch (sample size, runtime window, primary lift threshold, and automated guardrail rollback triggers).
- **Q3 (80 / 100 -> Updated)**: Added the missing pieces from feedback:
  - Removed the conflicting popularity re-ranking of the final fallback so the last resort strictly preserves the `(starts_at, id)` ordering contract.
  - Added **narrow-to-broad tier ordering** so campaigns gracefully step down from strict rules to broad signal-independent tiers before reaching the raw `(starts_at, id)` last resort.
  - Preserved structured fallback telemetry (`campaign.name`, `matched_tier_index`, `customer_signal_state`, `eligible_count`).
