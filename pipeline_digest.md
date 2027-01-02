# Pipeline-Integrity Digest — week ending 2027-01-02

_Window: 2026-12-27 .. 2027-01-02 · §15.5 weekly summary_

## Data quality
- **Runs logged:** 2
- **Fundamental coverage:** last 97.8% (min 97.8%, max 98.8%)
- **Data-quality score:** avg 100.0 (min 100)
- **Status mix:** {'OK': 2}

## Run health
- **Health rows:** 0
- **Status mix:** —
- **Abort/Fail rate:** —

## ✅ No degraded/aborted data-quality days this window

## 🚨 Weekly rebalance (2026-W53): NONE recorded (last: 2026-W45 on 2026-11-04) — the heartbeat's Friday check should have alerted

## Cash drag vs SPY (over-band cash)
- **Cumulative: $+9.66** (cost) · avg excess cash 26.6% above the 10% band · 33 periods

## Stage C readiness
- **ACCUMULATING — not enough evidence to decide yet**
  - ⏳ `quant.composite_score@21d` — ic=-0.133 ci=±0.209 n_eff=88
  - ✅ `persist_mean.composite_7d_mean@21d` — ic=-0.023 ci=±0.05 n_eff=1510
  - ✅ `event_present.flag@21d` — ic=-0.047 ci=±0.05 n_eff=1510

## Scale-rule evidence
- **Gate 1a** (`3.0-beta-neutral`, full universe): 5 non-overlapping period(s), mean IC -0.0313, 95% CI [-0.0917, 0.029], n_obs 490 → **NOT_YET** · sector-neutral mean IC -0.0105
- **Gate 1b** `pm_selected@21d`: demeaned gap -0.02855, q_bh 0.4707 (family of 18) → NOT_SIGNIFICANT
- **Gate 1b** `da_reject@21d`: demeaned gap 0.0066, q_bh 0.9335 (family of 18) → NOT_SIGNIFICANT

_Generated 2027-01-02T02:45:54_
