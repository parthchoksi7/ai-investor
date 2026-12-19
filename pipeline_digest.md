# Pipeline-Integrity Digest — week ending 2026-12-19

_Window: 2026-12-13 .. 2026-12-19 · §15.5 weekly summary_

## Data quality
- **Runs logged:** 4
- **Fundamental coverage:** last 97.2% (min 97.2%, max 97.8%)
- **Data-quality score:** avg 92.5 (min 85)
- **Status mix:** {'OK': 2, 'DEGRADED': 2}

## Run health
- **Health rows:** 0
- **Status mix:** —
- **Abort/Fail rate:** —

## ⚠ Degraded / aborted data-quality days
- 2026-12-16: **DEGRADED** (coverage 97.8%)
- 2026-12-16: **DEGRADED** (coverage 97.6%)

## 🚨 Weekly rebalance (2026-W51): NONE recorded (last: 2026-W45 on 2026-11-04) — the heartbeat's Friday check should have alerted

## Cash drag vs SPY (over-band cash)
- **Cumulative: $+9.66** (cost) · avg excess cash 26.6% above the 10% band · 33 periods

## Stage C readiness
- **ACCUMULATING — not enough evidence to decide yet**
  - ⏳ `quant.composite_score@21d` — ic=-0.133 ci=±0.209 n_eff=88
  - ✅ `persist_mean.composite_7d_mean@21d` — ic=-0.023 ci=±0.05 n_eff=1510
  - ✅ `event_present.flag@21d` — ic=-0.047 ci=±0.05 n_eff=1510

## Scale-rule evidence
- **Gate 1a** (`3.0-beta-neutral`, full universe): 4 non-overlapping period(s), mean IC -0.0284, 95% CI [-0.117, 0.0601], n_obs 392 → **NOT_YET** · sector-neutral mean IC -0.0203
- **Gate 1b** `pm_selected@21d`: demeaned gap -0.02855, q_bh 0.5579 (family of 16) → NOT_SIGNIFICANT
- **Gate 1b** `da_reject@21d`: demeaned gap 0.0066, q_bh 0.9483 (family of 16) → NOT_SIGNIFICANT

_Generated 2026-12-19T01:26:36_
