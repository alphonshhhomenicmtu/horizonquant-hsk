# HorizonQuant Agent — DoraHacks Track 1 Submission Ready (Dec 1)

> Ready for submission on **Dec 1, 2026** (when the 7-day DoraHacks BUIDL cap lifts) before **Dec 3, 2026 12:00 UTC+8 (04:00 UTC / 13:00 KST)**.

---

## DoraHacks Portal Fields (Hackathon 2485 · Track 4810: AI Agent Trading)

- **BUIDL Name**: `HorizonQuant Agent`
- **Hackathon**: `HSK Chain Horizon Hackathon · Seoul` (`https://dorahacks.io/hackathon/hskchainseoul/detail`, ID `2485`)
- **Track**: `4810 — AI Agent Trading` (`$6,000 USDT` track pool / `$12,000 USDT` total pool; single-track form)
- **Tagline**: `The owner keeps the HashKey vault. A separate session key can swap only inside a 5-minute TWAP floor and a daily loss cap.`
- **GitHub Repository**: `https://github.com/alphonshhhomenicmtu/horizonquant-hsk`
- **Live Demo / Web Terminal**: `https://alphonshhhomenicmtu.github.io/horizonquant-hsk/`
- **Architecture & Security Audit Deck (PDF)**: `https://alphonshhhomenicmtu.github.io/horizonquant-hsk/horizonquant-deck.pdf` (`docs/horizonquant-deck.pdf`)
- **Demo Video (YouTube)**: `https://www.youtube.com/watch?v=LRU8ifuRyeM` (`https://youtu.be/LRU8ifuRyeM`)
- **Tech Stack**: `Solidity 0.8.29, Foundry, TypeScript, Vitest, React, Vite, Viem, EIP-712, HashKey Chain, HSKSwap V3`
- **Public EVM Payout Wallet (USDT Prize Recipient)**: `0xFDD8F1ed6F01b23f105Cf71fad44462E48C2fA09`
- **Target Chains**:
  - **Pre-Deadline Submission (Paper Mode per Q18)**: no vault broadcast on any chain yet; HashKey Chain Testnet (`chainId 133`, `https://testnet.hsk.xyz`) dry-run via `npm run deploy:testnet` + live read-only telemetry from HashKey Chain Mainnet (`chainId 177`, `https://mainnet.hsk.xyz`)
  - **Post-Selection / Winner Migration**: HashKey Chain Mainnet (`chainId 177`)
- **Deployment Posture (Important — Do Not Overclaim)**:
  - No `HorizonGuardVault` address is published yet (`HASHKEY_MAINNET.deployedVaultAddress` and `HASHKEY_TESTNET.deployedVaultAddress` are `null`).
  - The GitHub Pages terminal marks local pre-deploy actions `PAPER FILL` and isolates dry-run EIP-712 digests under domain `HorizonGuardPaper` (`verifyingContract = 0x0000000000000000000000000000000000007171`).
- **Verified Mainnet Contracts Probed Live (`chainId 177`)**:
  - `HSKSwap V3 SwapRouter`: `0x1f3858C46F8F6fE76260b8208995D228C5cddc64`
  - `HSKSwap V3 Factory`: `0xD136e36610f35E0Cc3cAd40de858c151f2AA65D4`
  - `WHSK/USDT 0.05% Pool (TWAP Oracle)`: `0xEB33d6666dd2359cB1BF6Ea6D72286Cc1b4a778A`
  - `WHSK/USDT 0.30% Pool`: `0x0767F7b1af495D245EA00219cFB8B2Ed6EafAe62`
- **Dedicated Deployer EOA (Requires ~3–5 HSK Gas for Mainnet Broadcast)**: `0x57A46E4E5F538452E4D672EF9D48e3e90E10A81C`
  - Chain 177 fork dry-run (`DeployHorizonGuard.s.sol`): `5,876,290` gas (`~2.94 HSK` @ `500.001 gwei` full 12-tx including one-time pool cardinality expansion, or `~2.73 HSK` excluding cardinality; `init = 21,717 B`, `runtime = 20,454 B`).
  - Turnkey Command (after funding): `DEPLOYER_PRIVATE_KEY=0x... AGENT_ADDRESS=0x<DISTINCT_SESSION_KEY> npm run deploy:mainnet`

## Description (Portal Copy)

HorizonQuant Agent is a non-custodial AI trading and risk-enforcement desk for HashKey Chain (`chainId 177` / testnet `133`), built for Track 1 (AI Agent Trading):

1. **Live HSKSwap V3 Telemetry & Fee-Aware Decision Ledger**: Off chain, a TypeScript signal engine polls the public HashKey Chain RPC, compares the two live HSKSwap V3 `WHSK/USDT` pools (`0.05%` and `0.30%`), and writes an auditable `Act` or `Hold` decision line with gross spread, the `35 bps` combined fee hurdle, and a `2%` active depth cap. When the two prints sit about `18 bps` apart, the policy explicitly holds rather than bleeding fees.
2. **Conversational Risk Compiler**: Plain-English directives compile deterministically (zero LLM in the signing path) into ABI risk parameters covering position size, trade frequency/cooldown, daily loss appetite, slippage limits, and target assets.
3. **Non-Custodial Scoped Session Keys (`HorizonGuardVault.sol`, Solidity 0.8.29)**: The cold owner keeps custody of quote capital; the trading agent holds only a separate EIP-712 session key (`agent != owner`) that cannot withdraw funds, enforces monotonic nonces, `<= 15`-minute intent deadlines, `>= 10`-second cooldowns, read-only reentrancy guards on NAV/drawdown views, and zero-residual router approvals.
4. **Pinned 5-Minute V3 TWAP Floor & Pro-Rata Drawdown Breaker**: Every swap must clear an owner-pinned 5-minute V3 TWAP oracle (`observe([300, 0])`), a non-zero directional `sqrtPriceLimitX96`, and a pro-rata high-water daily drawdown circuit breaker. Pre-deploy local actions on the web terminal are explicitly labeled `PAPER FILL` (using dry-run domain `HorizonGuardPaper` at `0x...7171`); mainnet deployment follows hackathon Q18 after demo selection or win.
5. **Verified Test & Audit Suite**: Foundry `forge test --offline` **43/43 PASS** (`35` unit/red-team + `7` fuzz + `1` stateful invariant suite checking `8` invariants across `256` runs / `8,192` multi-actor calls with `0` reverts), Vitest **44/44 PASS** across `8` files (including `21` adversarial risk-engine tests and `HorizonGuardPaper` domain isolation), Slither v0.11.6 **0 High / 0 Medium**, Aderyn v0.6.8 **0 exploitable High/Medium**, and Gitleaks **0 secrets**.
