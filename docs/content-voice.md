# TiltKiller content voice

Internal note for anyone writing the next article. Not a public page. Don’t link it from the site, and don’t add it to the sitemap.

## House opinion

TiltKiller is a hybrid. It is not a pitch to become a pure systematic trader, and it is not a pitch to trade by feel.

Written, testable rules cover the decisions that go wrong under pressure: position sizing, risk per trade, exposure, exits, and when to step back. Discretion stays for reading context: which qualifying setup to take, what the market is doing, and whether the group is actually leading. That judgment can skip a name, wait a day, or pass. It cannot add a trade the rules don’t allow, make the position bigger, or move the stop farther away.

Most traders will not follow a purely systematic plan on a bad day. A plan you abandon is not an improvement. The path to recommend is the hybrid they can actually stick to. TiltKiller’s job is to enforce the rule-based half — the list, the size, the stop, the daily cap, the market filter — so the discretionary half doesn’t turn into tilt.

Describe pure systematic fairly (testable, repeatable, easy to make too rigid, easy to overfit). Don’t end on “hand the whole decision to a bot.” Describe discretion fairly (flexibility, context, speed to start). Don’t end on “trust your gut.”

A second point belongs in the same argument, and it should be prominent, not a passing line. The best discretionary traders already run very strict rules they rarely break, covering what they buy, entries, risk, and exits. That is a systematic process even when it lives in their head. Most newer traders don’t have rules like that, so for them “discretionary” means improvising, which is tilt and bad decisions. The bridge to the product: write the rules down, starting with sizing, risk, and exits, and let TiltKiller hold the trader to them while they build judgment for the discretionary part (the setup, the group, the market). Don’t name traders or attribute quotes unless that article’s source list already cites them.

Revenge trading belongs in that same argument. After a loss, unruled discretion turns into bigger size, forced trades, and abandoned stops, trying to get back to even before the close. The market doesn’t know what was lost that morning. A written rule stops the spiral: a daily loss limit, stepping size down after losses, or being done for the day. That rule is part of the half TiltKiller holds. Don’t invent the limit’s size. The published High Growth Leaders version is a stop for the day after several losing trades, plus a cap of 3 new trades, not a dollar figure made up for the article.

## What the site already says

Match these. Don’t contradict them, and don’t “fix” older pages in passing.

- One app, named TiltKiller. Invite-only closed beta. Sign-in and “ask to be let in” live at https://backtest.tiltkiller.com. The button label on the site is “Open TiltKiller (in beta)”.
- Systematic rules find, filter, and size. The trader chooses from a short list of actionable setups. No setup, no trade. Judgment works inside the plan.
- Size comes from risk, not from how sure you feel. High Growth Leaders uses a risk per trade you choose, typically 0.1% to 0.5%, and at most 3 new trades a day. At 0.5%, that cap is 1.5% of new risk in a day.
- Market filters stop new buys when the environment is bad. Sitting out is part of the plan.
- The Discord room posts only the buy list and the alerts, and it is opening soon. Don’t bring back “stratBacktest” or “stratAlerts” as current product names. Those old URLs redirect to `/#how-it-works`.
- Backtests are hypothetical. Never promise profits. Never invent a return, a win rate, a quote, or a trader’s result. If a number isn’t in the draft or already on the site, leave it out. Label made-up examples as made up.
- One published risk fact, already on the site and in the discretionary-vs-systematic draft: in a cash-only backtest at 0.5% per trade, total open risk peaked at 2.5%. Stops are not guaranteed. A stock can gap through them.
- The published account simulation ($100,000 to $266,272, and the drawdown figures around it) belongs to the home page, the backtest page, and the backtesting guide. Quote it only from there, with the hypothetical label. Don’t drop it into an article that didn’t include it.
- Author byline, when an article names a person: [ioTrader](https://x.com/ioTrader). In new articles, don’t state a year count of experience. If a background line is needed, say “decades of building enterprise software.” The home page and the how-we-built page already say 28 years in software and more than 15 years of trading. Leave those sentences alone.

## Voice

Plain second person. Short sentences. A little funny is good. Viking asides are part of the site, and they should not bury the point.

Humor never carries a result, a statistic, or a promise. (“I had a feeling” is a terrible trading plan. It is not a performance claim.) Keep it dry and relatable. Less is more. Don’t stack sarcastic one-liners. A line like “Being mad the last candle didn’t go your way is not research” is the register. Punch the behavior, not the reader.

Educational only. Close with a disclaimer in the draft’s words, or the site’s: education and information, risk of loss, simulated results don’t predict future results.

## Calls to action

On a long article, put one CTA in the middle or near the end, and one at the end.

- Link: https://backtest.tiltkiller.com
- Label: “Open TiltKiller (in beta)”
- Say that it is invite-only. You can mention that signing in before an invite lets someone ask to be let in, because the privacy policy says that.
- Punchy is fine. No invented results.
- A second link to `/#how-it-works` (“How TiltKiller works”) is optional. Don’t send people to a retired product URL.

## Lines that sound more systematic than the hybrid

These are already published. Don’t rewrite them just to make an article match. Read them as the rule half (don’t override size, adds, or exits). The home page section “Systematic meets discretionary” is the controlling description: you still choose which qualifying setups to take.

- Home, Ragnar: “no gut calls, no FOMO.”
- Rules: alerts exist “so you don’t have to … make a gut call.”
- Backtest page: “Trade with NO emotions,” and “no gut calls, no revenge trades, no FOMO.”
- Backtesting guide, heading “No gut calls”: “You follow the rules mechanically, with no gut calls on whether to hold, add, or win it back.” That sentence is stricter than the home page, which still leaves the choice of names on the list to the trader.
