# HorizonQuant Red-Team Pass (2026-11-29)

Scope: `contracts/src/HorizonGuardVault.sol`, the Q18 oracle and NAV math, `packages/agent` signal and intent builder, the web signing path, and the README/submission claims. This was a single bounded pass by one reviewer, not a formal audit.

Result: **1 P1 fixed** (with 3 regression tests), **0 P0**, plus 4 lower-severity notes left open on purpose.

Verification after the fix:
- `forge test`: **43/43 PASS** (35 unit/red-team, 7 fuzz, plus 1 invariant suite that runs 8 invariants over 256 runs and 8,192 calls with 0 reverts)
- `npm test` (Vitest): **44/44 PASS** across 8 files
- `npm run typecheck`: clean for both the agent and web workspaces
- Counterfactual: with the fix disabled, 2 of the 3 new tests fail. The third (the "never raise the mark" test) guards the fix's own design choice, so it passes either way.

---

## P1-1 (FIXED): The drawdown breaker read stale marks while trades used the live TWAP

**Where:** `executeGuardedSwap` → `_enforceOracleAndRiskCaps` step 6, `_computeTotalNavE18`, `_rollDayIfNeeded`.

**Problem:** Trades are priced with `_getFreshPriceE18`, which returns the live pinned-pool TWAP. That TWAP only has to sit within `maxDeviationBps` of the stored mark, and the owner can set that band as wide as 50%. But every NAV read (the pre-trade drawdown check, the post-trade breaker latch, the day-roll baseline and `checkAndTripCircuitBreaker`) values holdings at the stored `referencePriceE18`, which only moves when the owner or a keeper calls `syncPriceFromV3Pool`.

So if the market drops by less than the deviation band and no keeper syncs, the vault's real loss is invisible to the breaker, and the agent keeps trading.

**Concrete case (now a regression test):** 10% deviation band, 2% daily cap, $50k USDT plus 200k WHSK at a $0.10 mark ($70k NAV). WHSK TWAP and spot fall to $0.0910 (-9%). The stored-mark NAV shows 0 bps drawdown, while the real drawdown is about 257 bps, above the cap. Before the fix, `executeGuardedSwap` went through.

**Fix:** a new `_markHoldingsConservatively(tokenIn, tokenOut)` runs first in `executeGuardedSwap`, before `_rollDayIfNeeded` and before any NAV read. For every tracked non-quote token the vault holds, or that the trade touches, it:
1. requires a fresh mark and a healthy live TWAP inside the deviation band (via the existing `_getFreshPriceE18`). Otherwise the trade reverts, which fails closed.
2. lowers the stored mark to the live TWAP whenever the TWAP is below it.

Design choices:
- **Marks only go down.** Unrealized gains are still recognized only through the keeper sync. An agent therefore can't raise the high-water mark from an un-synced TWAP uptick and then spend that headroom.
- **`lastPriceUpdatedAt` is not refreshed**, so keeper liveness is still enforced by the staleness TTL.
- A reverted trade rolls the mark change back (tested).
- The post-trade NAV and breaker latch now use the same marked-down prices as the pre-trade check.

**Tests:** `test_P1_UnsyncedTwapCrashCannotHideDrawdownFromBreaker`, `test_P1_LowerOfMarkRatchetsDownWhenTradeIsWithinCap`, `test_P1_LowerOfMarkNeverRaisesStoredPrice`.

**Cost:** one extra pool read set per held non-quote token, with at most 16 tokens (`MAX_TRACKED_TOKENS`). In the real deployment only WHSK is held.

---

## Open notes (not fixed; judged below P1 for a Dec 1 submission)

**N-1: `checkAndTripCircuitBreaker()` still uses stored marks.** The watchdog doesn't read the pool, because during a real crash spot moves away from TWAP and the pool read would revert, which would break the watchdog when it matters most. Trading itself is now protected by P1-1. Recommendation: the keeper should call `syncPriceFromV3Pool` before the watchdog.

**N-2: A crash larger than `maxDeviationBps` halts the vault until the owner steps in.** Both `syncPriceFromV3Pool` (step check) and the trade path (mark vs TWAP check) revert. This fails closed and is the intended behavior, but the owner then has to call `setReferencePrice` by hand. Worth one sentence in the README's operator notes.

**N-3: The off-chain `minAmountOut` can land a few wei below the on-chain oracle floor.** `evaluatePairSignal` builds `expectedAmountOut` from float TWAP math × 0.9995 and then truncates it to 8 significant decimals. If the off-chain TWAP is even slightly above the vault's live TWAP, the intent reverts with `MinAmountOutBelowOracleFloor`. This affects whether trades go through, not safety. A better approach is to build intents from `quoteOracleMinAmountOut()` on the live vault.

**N-4: The web signing path doesn't check that the connected wallet is the session agent.** `signAndBroadcastGuardedSwap` signs with whatever wallet is connected. The contract requires `signer == session.agent`, and the agent can never be the owner, so an owner wallet gets a simulation revert (`InvalidSignature`) and a confusing error. The fix is a UI pre-check against `session().agent` with a clear message.

## Checked and found sound

- EIP-712 domain and typehash match between Solidity and viem. Low-s, `v` normalization, 65-byte length check, nonce, and the deadline window of 15 minutes or less are all correct.
- `_mulDiv` (FullMath port), TickMath constants, the TWAP tick rounding toward negative infinity, and `_computeSpotPriceE18` decimals scaling for both token orderings. Checked by hand for 18/6-decimal WHSK/USDT. Large-price overflow reverts (checked arithmetic) instead of wrapping.
- CEI ordering, `nonReentrant` on every state-changing entry, read-only reentrancy guards on the NAV views, and approval resets to zero both before and after the swap.
- The session volume `uint128` cast is safe, because the projected volume is checked against a `uint128` cap first.
- Pro-rata baseline scaling rounds up, so drawdown never dilutes (covered by an existing fuzz test).

## Docs updated

README, SUBMISSION_READY and the web UI badges now say 43/43 Forge. The prebuilt GitHub Pages bundle (`docs/assets/*.js`) and the recorded demo subtitles still say 40/40. Rebuild the Pages bundle if the live demo badge needs to match. The README notes that the video predates the last 3 regressions.
