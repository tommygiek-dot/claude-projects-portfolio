# Trading and betting experiments

**Status: experiment, concluded.**

This covers two separate projects together — a sports value-betting engine
and a prediction-market trading bot — because they ended up teaching the same
lesson and it's more honest to present them as one story than to write them
up as two separate successes.

## What was built

**The sports betting engine** ingested odds from a sportsbook, built an
expected-value model to compare the implied probability in the odds against
a modeled estimate of the true probability, and surfaced bets where the model
thought there was a positive edge.

**The prediction-market bot** did something structurally similar for a
prediction-market exchange: watch market prices, estimate a fair value, and
flag or act on discrepancies. It ran against a paper-trading account, not a
live one, from the start.

Both required the same basic pieces: a data ingestion layer, a probability
or fair-value model, and a harness for tracking hypothetical performance
over time without touching real capital.

## The discipline: never promoted past paper money

Both stayed on demo or paper accounts throughout. I set that as a hard rule
going in, specifically because the entire value of the exercise was testing
whether the model actually had an edge, and the only way to test that
honestly is to let it run long enough to see real results before letting it
touch anything that matters. Promoting to live money before establishing that
would have meant risking actual funds on an unproven hypothesis, which
defeats the point of testing it first.

## The actual result: no durable edge

Having run both for a period on paper, the honest conclusion is that neither
model found a durable edge. The sports betting model's expected-value
estimates didn't hold up well enough against live odds movement to be
trustworthy, and the prediction-market bot's fair-value estimates weren't
consistently better than the market's own pricing.

I think this is worth stating plainly rather than dressing up: building a
believable-looking model is the easy part. Testing it properly, on money
that doesn't matter, for long enough to get a real answer, and then
correctly concluding "this doesn't work" instead of either quietly shelving
it or talking yourself into believing a lucky streak — that part is the
actual skill, and it's the part I'd want future me to remember when the next
tempting idea comes along. No account details, balances, or positions are
included here, and none are relevant to the conclusion anyway: the finding
is about the absence of a statistical edge, not about how much money was or
wasn't made on paper.
