Title: Loss-shifting in StakedTrUSD cancelCooldown leads to remaining holders absorbing amplified reported losses

## Summary
I found that any strUSD holder can park their full position in the cooldown silo before a reportLoss, then cancel with zero dwell and remint whole at the post-loss price. The holders who remained pay the amplified share, up to the full 5% daily cap, and this repeats every loss day. Pendle YT lock holders and CCIP L2 holders cannot park, so they absorb the amplified loss with no exit.

## Steps To Reproduce
1. Fork Ethereum mainnet at block 26620922. I used the deployed StakedTrUSD proxy 0x280839980a7eD0D7717F64125fE241012E5F5815, impl version 1.1.0, commit 570e646e.
2. Stake 20,000,000 trUSD as the dodger and 5,000,000 trUSD as the remainer. Warp past vesting and assert getUnvestedAmount() == 0.
3. As the dodger, call cooldownShares(all). The fixed amount books at the pre-loss price and moves to the silo (StakedTrUSD.sol:362-374).
4. Report a 2% loss as the operator. reportLoss burns vault balance only (StakedTrUSD.sol:133-170); the silo is never touched. No loss has been reported on mainnet yet, so I simulated this leg by pranking the REWARDER holder. That is the precondition, not attacker capability.
5. As the dodger, call cancelCooldown() at the same timestamp, about 7 days before cooldownEnd. It never reads cooldownEnd (StakedTrUSD.sol:317-346) and prices the remint before the silo assets return (StakedTrUSD.sol:333-340).
6. Run the full suite: RPC_MAINNET=<ethereum archive RPC> forge test -vv. I got 5/5 assert-based tests passing.

## Supporting Material
- Sub-cap case: dodger ends whole at 19,999,999 against 19,600,000 in the no-park control. Remainer falls -266 bps against -200 bps pro-rata, amplified by 1/(1-f) at f = 24.9%.
- Near-cap case: after parking, reportLoss at the intended cap reverts DailyLossCapExceeded(4017664..., 3017664...) with exact args. Only the reduced amount succeeds. Parking defers loss recognition.
- Repeat-day case: two 2% loss days on the public nextLossAllowedAt schedule. Dodger whole both days, remainer -527 bps against -396 pro-rata.
- Control test: early unstake reverts InvalidCooldown() while same-instant cancelCooldown succeeds. After 7 days, unstake pays exactly the fixed booked amount. The documented fixed-rate exit behaves as documented; the cancel leg deletes its illiquidity price. This is not by design.
- Structural remainer: the Pendle Feb-2027 SY holds 3,606,694 strUSD and falls -266 bps with no dodge path.
- Distinctness: acknowledged Sherlock titles do not include this shape. Nethermind 6.8 (timer reset) and 6.10 (zero-share mint on cancel) are different root causes. The daily cap arrived in strUSD 1.1.0, after both audits.

## Impact
I measured a holder paying 0% of a reported loss while remainers paid 266 bps instead of 200 bps, compounding to 527 bps over two days. At the fork block the vault holds 55,350,769 trUSD, so one max-cap day reallocates the incidence of about 2.77M trUSD of loss. Large parkers can also block loss recognition at the intended size. The benefit applies only above unvested rewards, which absorb first.

## Severity
CVSS 3.1 5.3 (AV:N/AC:H/PR:L/UI:N/S:U/C:N/I:H/A:N). CVSS has no term for loss-shifting between holders, so I propose High under your band: High $10,000-$50,000 USDC. Not Critical: the cap bounds the loss at 5%/day and no principal is extracted beyond the dodger's pro-rata share. Credit: 0xDexa. USDC payout address: [PASTE YOUR USDC ADDRESS HERE]

## Suggested Fix
Require a minimum dwell in cancelCooldown, ideally cancel only after cooldownEnd, so the fixed-rate protection cannot be kept without paying the illiquidity.
