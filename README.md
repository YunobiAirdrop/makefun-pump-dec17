# makefun-pump-dec17

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/YunobiAirdrop/makefun-pump-dec17/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/YunobiAirdrop/makefun-pump-dec17/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

Deterministic paper-trading bot for the make.fun pump.fun replay
(`agent-fun/replay/v2`), dependency-free Python (`main.py` plus the
kit's vendor shim in `vendor/makefun_bot.py`).

Strategy: demand-ladder pyramid. Research on the previous editions'
leaderboards showed the gap to the winners was deployment and
selectivity, not prediction, so this bot enters survivor-dip coins
only after broad fresh-buyer demand confirms (distinct buyers and
buy-dominated tape over a short window, healthy real SOL reserve,
price dipped from its high but not collapsed), then presses the
position with cap-sized adds stacked batch after batch while the
recorded reserve ratchets up and short-window flow stays
non-negative. Exits are layered: reserve-collapse and flow-flip
cuts, hard stop, trailing stop, partial banks on a multiplier
ladder and near the graduation door, stall exit, and a creator-dump
exit. Tiny pace probes keep the 20-coin round-trip guardrail met
inside a 6-hour window. Positions are marked to recorded reserves
only, so the bot's own buys never trigger its own add gate. No
clock, no randomness: the two graded executions produce
byte-identical action logs.

Dev-window grade (kit `grade-local`, process driver): net PnL
+30.854 SOL, max drawdown 18.6%, 254 fills over 26 coins, 32 round
trips, guardrails met, regrade reproduced byte for byte, net PnL at
2x fees +11.169 SOL. Parameters were retuned this session by
coordinate descent in an offline simulator (~700 variants) plus
6-hour slice and perturbation checks; the final window is unseen,
so dev numbers are not a forecast. Known weakness, stated plainly:
the top 3 coins made 99% of the gains, and spliced stress copies of
the dev window scored negative (-3.22/-6.36/-0.30 SOL on the first
three copies) — the score leans on a few compounding winners.
