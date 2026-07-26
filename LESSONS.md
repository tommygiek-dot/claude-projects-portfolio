# Lessons

Things I'd actually pass on to someone else trying to build with an AI
coding assistant, based on the projects in this portfolio. No hype, just
what held up in practice.

## Plan files as handoff artifacts between sessions

Long-running work runs into context limits. The pattern that worked: when a
session is ending or getting unwieldy, have the assistant write a
self-contained plan to a markdown file — problem, approach, steps, current
state. Start the next session with "read this file and implement it." This
survives context limits far better than trying to re-explain the situation
from memory at the top of a new session, and it forces the plan itself to be
clear enough to hand off, which is a good discipline on its own.

## Delegate mechanical execution, keep planning with the stronger model

For work that's well-specified and mechanical — running a check across many
files, applying a known fix, executing a defined script — handing it to a
subagent or a cheaper/faster model kept the main planning conversation from
getting buried in tool output and let the higher-effort reasoning stay
focused on decisions that actually needed it.

## Suggest-only by default; earn autonomy incrementally

Every agent-like project here (the inbox triage agent, in particular)
started with the assumption that it should propose rather than act, and
that autonomy for anything irreversible or other-people-affecting has to be
earned deliberately rather than granted by default. It's slower. It's also
the difference between a bad suggestion costing nothing and a bad action
costing something real.

## Verify claims rather than trust them

This applies to the assistant's own reports, not just external data. Putting
together the private archive that sits alongside this portfolio, a reported
file count was wrong — and it only got caught because it was independently
checked rather than taken at face value. The general habit that came out of
that: treat a summary of what was done as a claim to verify, not a fact to
file away, especially before anything gets committed or published.

## Negative results are results

The trading and betting experiments didn't find an edge. That's not a
failure to bury — being able to build the model, test it honestly on money
that doesn't matter, and correctly conclude it doesn't work is a real
result, and arguably a harder one to reach honestly than a positive result
would have been, because the temptation to keep tweaking until something
looks good is strong.

## Secret hygiene: assume logs contain credentials until proven otherwise

Session transcripts and application logs accumulate real data over time —
tokens, addresses, account fragments, other people's information — often
without it being obvious at a glance. The safe default is to assume any log
or transcript is sensitive until it's been checked, not the other way
around, which is part of why this public portfolio was written fresh rather
than filtered down from the private archive it accompanies.
