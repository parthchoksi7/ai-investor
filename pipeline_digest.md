# Pipeline-Integrity Digest — week ending 2026-12-05

_Window: 2026-11-29 .. 2026-12-05 · §15.5 weekly summary_

## Data quality
- **Runs logged:** 4
- **Fundamental coverage:** last 98.8% (min 97.2%, max 98.8%)
- **Data-quality score:** avg 96.2 (min 85)
- **Status mix:** {'DEGRADED': 1, 'OK': 3}

## Run health
- **Health rows:** 0
- **Status mix:** —
- **Abort/Fail rate:** —

## ⚠ Degraded / aborted data-quality days
- 2026-12-01: **DEGRADED** (coverage 97.2%)

## 🚨 Weekly rebalance (2026-W49): NONE recorded (last: 2026-W45 on 2026-11-04) — the heartbeat's Friday check should have alerted

## Cash drag vs SPY (over-band cash)
- **Cumulative: $+10.17** (cost) · avg excess cash 26.6% above the 10% band · 33 periods

## Stage C readiness
- **ACCUMULATING — not enough evidence to decide yet**
  - ⏳ `quant.composite_score@21d` — ic=-0.133 ci=±0.209 n_eff=88
  - ✅ `persist_mean.composite_7d_mean@21d` — ic=-0.023 ci=±0.05 n_eff=1510
  - ✅ `event_present.flag@21d` — ic=-0.047 ci=±0.05 n_eff=1510

## Scale-rule evidence
- **Gate 1a** (`3.0-beta-neutral`, full universe): 3 non-overlapping period(s), mean IC -0.042, 95% CI [-0.1898, 0.1058], n_obs 294 → **NOT_YET** · sector-neutral mean IC -0.0572
- **Gate 1b** `pm_selected@21d`: demeaned gap -0.02855, q_bh 0.523 (family of 15) → NOT_SIGNIFICANT
- **Gate 1b** `da_reject@21d`: demeaned gap 0.0066, q_bh 0.9743 (family of 15) → NOT_SIGNIFICANT

_Generated 2026-12-05T03:41:44_
