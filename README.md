# Claude Projects Portfolio

This is a collection of small software projects I built over roughly two
months (May–July 2026) using Claude Code, an AI coding assistant, as my main
development partner. I don't come from a software engineering background —
my day job is travel operations. Everything here started as "I have a
tedious manual task, can I automate this" and grew from there.

None of these are polished commercial products. Some are tools I actually use
every day at work; others are experiments that taught me something useful and
then stopped. I've tried to be honest below about which is which.

## Projects

| Project | What it does | Status |
|---|---|---|
| [Travel booking compiler](projects/travel-booking-compiler.md) | Parses pasted booking confirmations into tracking-sheet rows and drafts copy-paste emails | In daily use at work |
| [Inbox triage agent](projects/inbox-triage-agent.md) | Suggests labels and summaries for a personal Gmail inbox; never sends or deletes | Prototype |
| [Second brain](projects/second-brain.md) | A local markdown notes system organized by talking to Claude instead of typing manually | Prototype, in personal use |
| [Trading and betting experiments](projects/trading-and-betting-experiments.md) | A sports value-betting model and a prediction-market paper-trading bot | Experiment, concluded — no edge found |
| [Openinsider dashboard](projects/openinsider-dashboard.md) | A small dashboard over public insider-trading filings | Exploratory, unfinished |

See [LESSONS.md](LESSONS.md) for the takeaways I'd actually pass on to someone
else trying this.

## How the work got done

All of these were built in Claude Code sessions, usually in short bursts
rather than long unbroken stretches. Two habits made this workable given how
context windows and session length are limited:

- **Plan files as handoffs.** When a session was running long or I needed to
  stop, I'd have Claude write a self-contained plan to a markdown file. The
  next session would start with "read this file and implement it," which
  worked far better than trying to re-explain everything from memory.
- **Delegating execution, not planning.** For mechanical, well-specified
  work (running a script, checking a bunch of files against a rule, applying
  a known fix), I'd hand it off to a subagent so the main planning
  conversation stayed focused instead of getting buried in tool output.

What's real and in use: the travel booking compiler. Everything else in this
portfolio is a prototype, an experiment, or something I use only for myself —
none of it has other users, and I'm not claiming otherwise.
