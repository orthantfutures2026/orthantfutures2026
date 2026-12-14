# Dec 14, 2026: why our engines hold through pullbacks

Same morning, same rules, two outcomes on our live automated futures engines.

## Aperture (Micro Nasdaq, MNQ): gave most of it back
Aperture went long MNQ at 26566 at 9:36 ET. Within minutes it was up almost $275 per contract. Then the market pulled back hard, and at 10:00 the engine closed the trade for +$39 per contract. It had moved its stop to breakeven after the run, and it caps how much open profit it hands back from the high. The pullback crossed that cap on a bar close, so it sold.

## Coil (Micro Gold, MGC): held through the bounce and got paid
Coil went short Micro Gold at 10:00 ET near 3705. Gold dropped and the trade was up about $118 per contract, then bounced against us. We posted it live, mid-trade, before we knew the ending. Coil held, and the trade closed at its planned exit, 3693.0, for +$120 per contract.

## Why we don't take profit early
We tested it. Taking profit early, or moving to breakeven too soon, made results worse on every engine we tested, because it cuts off the big runners that pay for all the losers. Overriding the rules on emotion made results worse in both our backtests and our forward test. Breakeven and small wins after a big open profit are the tuition we pay to catch the big runs.

Full write-up: https://orthantfutures.substack.com/p/up-almost-275-closed-39-why-we-didnt
Live posts: https://x.com/orthantfutures
Every forward trade we publish: https://orthantfutures.com/monitor

Published results are hypothetical backtests and a simulated forward test; nothing here is a promise of future results.
