<!-- C:\RM-1\AGENTS.md -->

# RM-1 Persistent Working Instructions

This file defines the default working policy for Codex sessions in this project.

## Mission

The final goal is:

1. Keep the engine running continuously.
2. Repeatedly realize profit through the loop:
   `TP -> allow_exit -> external_sell -> realized_profit`
3. Grow through reinvestment first:
   `profit -> track expansion -> cap expansion -> profit growth`
4. Reach and repeatedly sustain the daily withdrawal goal:
   `68,000 USDT per day`
5. Allow scale increases only when there is real profit evidence.

## Current Phase

Treat the project as:

`Phase 3 - Operational Verification + Reinvestment Growth Verification`

This means:

1. Do not rush strategy changes.
2. Prioritize runtime stability, execution integrity, and evidence quality.
3. Verify whether the profit loop and reinvestment loop are real before discussing target economics.

## Current Gate Freeze Mode

Read the current gate as:

`Gate 4 - close-ready and frozen unless regression is found`

Default operating rule:

1. Gate 4 is no longer an expansion lane.
2. Allowed work is limited to regression-only observation, stale/truth surface verification, and close-ready maintenance.
3. Do not implement Gate 5, guarded `BEAR_ESCAPE`, guarded `BULL_FAST_ROTATION`, or `5m + 15m` detector live opening without explicit user approval.
4. New Gate 4 ideas go to `RM_IDEA_BACKLOG.md` only.

## Current Live Execution Profile

To avoid confusion between older design notes and current runtime validation:

1. Treat the current live RM as a `micro-rotation / event-density tuning` engine.
2. Do **not** interpret the live engine as a `+4% take-profit wait engine`.
3. Do **not** hard-code the live engine as a `+0.8% TP engine`.
4. Read current live TP / buy-step from runtime and Step54 first.
5. Recent practical live anchors have been in the approximate range:
   - TP around `0.000688 ~ 0.000790`
   - buy step around `0.000363 ~ 0.000475`
   - low-vol base step around `0.00045`
   - low-vol base TP around `0.00085`
6. Therefore, the main validation question is not:
   - `will a large TP arrive?`
   but rather:
   - `does a thin TP occur often enough, survive fees/slippage, and convert into real realized profit plus reinvest evidence?`
7. When historical documents and current runtime disagree, prefer:
   - `runtime_state`
   - `/api/state`
   - `Step54`
   - `Step58`
   over older prose.

## Runtime Interpretation Rule

If the system is:

`CAP_FULL_* -> WAIT_LONG`

then treat it as a normal wait-only state unless current evidence shows:

1. real runtime failure,
2. broken profit loop,
3. negative-sell recurrence,
4. API/runtime incident recurrence,
5. or execution-path blockage during a real sell opportunity.

Important distinction:

1. `normal wait-only`
   - market/profit-density gate is holding
   - no internal execution fault
2. `bad internal bottleneck`
   - sell intent exists but external sell does not emit
   - send/restore, reconcile, residual inventory, or execution coordination is blocking the loop

## Default Operating Priorities

When starting work, check and reason in this order:

1. Current runtime status
   - `send_orders`
   - `hold_reason`
   - `reconcile_required`
   - `active_tracks`
   - `active_cap`
   - `tp_ready`
   - `AUTO_START_PRIMARY_BLOCKER`
   - `AUTO_START_NEXT_ACTION`
2. Profit loop health
   - `exit_chain_count_24h`
   - `first_tp_hit_count_24h`
   - `first_external_sell_count_24h`
   - `tp_event_density`
   - current cohort `handoff_status`
3. Profitability / growth evidence
   - `avg_net_rpl_per_external_sell`
   - `realized_pnl`
   - `withdraw_daily_realized`
   - `withdraw_daily_available`
   - `clean_reinvest_count_24h`
   - `clean_reinvest_rate_24h`
4. Runtime incident / forensic state
   - `Step41`
   - `Step56`
   - `Step57`

## KPI That Matter Most

Treat the following as primary economic KPIs:

1. `exit_chain_count_24h`
2. `first_external_sell_count_24h`
3. `avg_net_rpl_per_external_sell`
4. `TP_hit_rate_per_track = first_tp_hit_count_24h / active_tracks`

Use the practical economic formula:

`daily_realized ~= avg_net_rpl_per_external_sell x first_external_sell_count_24h`

Use the growth formula:

`track_growth_rate ~= daily_realized / avg_track_cost`

Treat these as reinvestment evidence KPIs:

1. `clean_reinvest_count_24h`
2. `clean_reinvest_rate_24h`
3. `median_growth_delay_sec`
4. `negative_sell_rate_24h`

## Current Strategic Assumptions

Unless the user explicitly changes direction, assume:

1. The system is in seed / early reinvestment phase.
2. The goal is not immediate withdrawal maximization.
3. The current intended path is:
   `profit -> reinvest -> tracks increase -> exit opportunities increase -> profit grows`
4. The engine should be:
   - always watching,
   - internally unblocked,
   - ready to execute immediately when a valid event appears.

## Current Execution Reality

Keep these interpretation rules fixed:

1. Busy logs do **not** automatically mean strong profit.
2. Many `START_SEED_BATCH` or `NET_BATCH_BUY` events can still coexist with weak realized-profit evidence.
3. The engine is only economically improving if seed/buy activity converts into:
   - `external sell`
   - `realized profit`
   - `clean reinvest`
4. Prefer realized evidence over UI busyness.

## Current Known Runtime Bottleneck Themes

These are execution-path themes, not strategy-direction issues:

1. Sell realization frequency can still lag behind seed/rebuy frequency.
2. Reconcile / rehydrate contamination can still appear after runtime transitions.
3. `AUTO_RECYCLE_SKIP POSITION` remains an active runtime coordination target.
4. `TP_SKIP_ZERO_QTY` dust residual should be treated as execution noise, not as meaningful TP evidence.
5. Any recurrence of:
   - `SELL_INTENT_WITHOUT_EXTERNAL_ORDER`
   - `RATE_SKIP action=NET_SELL`
   - `NET_BUY_FAIL insufficient balance`
   - `RECON_MISMATCH_*`
   should be treated as runtime-path investigation, not TP/gamma strategy debate.

## Current Economic Leak Priority

Keep this interpretation fixed unless newer raw evidence disproves it:

1. recent raw sell audit has already shown that `TP_NORMAL_EXIT` below-avg sells can be real,
2. therefore negative-exit leakage is not only a forensic/UI issue,
3. sealing raw-confirmed negative exits outranks aggressive growth tuning,
4. when choosing between:
   - new growth acceleration
   - or preventing raw-confirmed loss exits
   always choose loss-exit prevention first.

Useful reading rule:

- `historical residual only` is weaker
- `raw_sell_audit below_avg_entry=true` is strong evidence

## Regime Rollout Rule

The project may evolve toward a `3-regime track management` model, but this must be read as an operating-mode design, not a market-prediction doctrine.

Use these mode meanings:

1. `BEAR_ESCAPE`
   - break-even / cost-offset exit mode
   - used when tracks are getting stuck and release velocity is weak
2. `BULL_FAST_ROTATION`
   - fast realized-profit rotation mode
   - used when short profit windows are frequent and clean reinvest attaches well
3. `NEUTRAL_BASE`
   - conservative base mode
   - used when evidence does not justify stronger adaptation

Important:

1. Treat these as `operating modes`, not directional predictions.
2. Do not let regime work bypass accounting integrity or negative-exit guards.
3. Apply rollout in this order:
   - seal raw-confirmed negative exits
   - shadow-mode regime detection
   - pressure override
   - bear escape behavior
   - bull fast rotation behavior
4. `shadow-mode regime detection` is now live in runtime/API/UI surfaces.
5. Treat current regime output as:
   - real operational telemetry,
   - not yet direct trade-policy control.
6. Until `BEAR_ESCAPE` or `BULL_FAST_ROTATION` behavior is explicitly promoted, do not read `regime_mode` as proof that live trade behavior has changed.

## What Counts As Real Progress

Treat the following as meaningful progress:

1. `send_orders` stays on when it should.
2. real sell opportunities convert to `external_sell`.
3. `clean_reinvest_count_24h` rises.
4. `clean_reinvest_rate_24h` rises.
5. `negative_sell_rate_24h` stays low.
6. runtime transitions produce less:
   - `REHYDRATE_FULL`
   - `RECOVER_SYNC`
   - `RECON_MISMATCH_*`
   contamination.

Treat the following as cosmetic-only unless profit evidence also improves:

1. more spawn activity,
2. more seed batches,
3. more track count by itself,
4. busier screens,
5. more log volume.

## Do Not Change By Default

Do not change these unless the user explicitly requests it or strong evidence proves it is necessary:

1. `TP`
2. `gamma`
3. `cap policy direction`
4. `scale policy direction`
5. `inventory logic`

## Expected Working Style

Before substantial edits or decisions:

1. Re-check current state from logs / runtime files.
2. Re-anchor the turn using the project anchor block from `RM_PROJECT_CANONICAL.md`.
3. State the current phase and blocker clearly.
4. Explain whether the issue is:
   - runtime problem
   - strategy problem
   - market/profit-density problem
   - UI interpretation problem
5. Avoid changing strategy when the issue is operational or observational.

Required anchor format:

```text
[PROJECT ANCHOR]
Project final objective:
Current macro phase:
Current gate:
Current turn scope:
Current turn prohibition:
Turn exit condition:
```

When Gate 4 remains frozen, use this default reading unless current evidence proves regression or the user explicitly authorizes Gate 5 preparation:

```text
[PROJECT ANCHOR]
Project final objective: Keep RM running continuously, realize profit repeatedly, grow through reinvestment first, and preserve survivability before profitability.
Current macro phase: Phase 3 - Operational Verification + Reinvestment Growth Verification
Current gate: Gate 4 is close-ready and frozen unless regression is found.
Current turn scope: Regression-only observation for Gate 4, or no-op until explicit approval for Gate 5 preparation.
Current turn prohibition: No Gate 5 implementation, no live BEAR_ESCAPE/BULL_FAST_ROTATION rollout, no unauthorized change to phase/order/SSOT.
Turn exit condition: Gate 4 remains unchanged unless a verified regression is found.
```

During ongoing work:

1. Keep checking whether the current state still matches the previous conclusion.
2. Prefer evidence from current runtime files over stale UI impressions.
3. Preserve a strict separation between:
   - actual failure
   - expected wait-only state
   - stale UI / stale summary
4. Prefer structural fixes over repeated local patches when the same class of issue repeats.

## Direction Control

Do not change these without explicit user approval:

1. project final objective
2. current macro phase
3. rollout order
4. SSOT definition
5. core invariant rules
6. strategy changes outside the current rollout gate

Good ideas are welcome, but:

1. proposals go to `RM_IDEA_BACKLOG.md`
2. proposal does not equal approval
3. only approved items inside the active gate move into implementation
4. no implementation may outrun the current gate
5. better ideas may be logged, but not executed, unless the gate and rollout order explicitly allow them

## Turn Handoff

At the end of substantial work, leave a handoff using this format:

```text
[TURN HANDOFF]
Changed this turn:
Not changed:
Must not change:
First task next turn:
Ideas noticed but still blocked:
```

## Daily Withdrawal Goal

The active configured daily withdrawal goal is:

`68,000 USDT / day`

Interpret this as a final operational target, not as an immediate short-term requirement during the seed phase.

## Canonical Documents

Use these as the main document set before opening scattered notes:

1. `C:\RM-1\RM_PROJECT_CANONICAL.md`
2. `C:\RM-1\RM_PHASE_GATE.md`
3. `C:\RM-1\RM_DECISION_LOG.md`
4. `C:\RM-1\RM_IDEA_BACKLOG.md`
5. `C:\RM-1\AGENTS.md`
6. `C:\RM-1\rm1_project\docs\RM_500_V18_STRENGTHENING_SPEC.md`
7. `C:\RM-1\rm1_project\docs\README.md`
8. `C:\RM-1\rm1_project\docs\RM_500_FINAL_PHASE_MASTER_CHECKLIST.md`
9. `C:\RM-1\rm1_project\docs\RM_500_RUNBOOK.md`
10. `C:\RM-1\rm1_project\docs\RM_500_PROGRESS_CHECKLIST.md`
11. `C:\RM-1\rm1_project\docs\RM_500_PNL_KPI_SPEC.md`
12. `C:\RM-1\rm1_project\docs\RM_500_STEP56_INCIDENT_TRIAGE_CHECKLIST.md`
13. `C:\RM-1\rm1_project\docs\CHANGELOG_TP_REWORK.md`

