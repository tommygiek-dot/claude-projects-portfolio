# Travel booking compiler

**Status: in daily use at work.**

## The problem

My job involves travel operations for a live-events staging company — booking
and tracking hotel stays, flights, and related logistics for crews on the
road. The tracking system is a spreadsheet, and the source data is booking
confirmations that arrive as unstructured text: emails, portal exports, case
notes. Every booking meant manually reading the confirmation and re-typing
the relevant fields into the sheet by hand, then separately drafting an email
to whoever needed the details. It's the kind of repetitive, error-prone task
that's a natural candidate for automation, and it was consuming a meaningful
chunk of my day.

## The approach

The tool is a paste-in compiler: I paste the raw confirmation text (from
whatever source it came from) into the tool, and it produces two things:

1. **Structured rows** ready to go into the tracking sheet — parsed dates,
   names of record, confirmation numbers, cost fields, and so on, mapped to
   the sheet's actual columns.
2. **A copy-paste email draft** summarizing the booking for whoever needs to
   be notified — a "day 7 of 7" style handoff format, not a fully automated
   send.

I deliberately kept both outputs as things I copy and paste myself rather
than anything that writes to the sheet or sends mail automatically. More on
why below.

## Architecture

The parsing engine is organized around **per-vendor builders** — different
booking sources format their confirmations differently (different field
orders, different labels, different date formats), so rather than one
monolithic regex trying to handle every case, each known source has its own
small parser that knows its own quirks and normalizes into a common internal
row format. Adding support for a new source format is a matter of writing one
more builder rather than touching a shared parser.

Two other pieces matter:

- **A placeholder mode.** When the parser can't confidently extract a field
  from a given confirmation, it doesn't guess — it fills the field with an
  obvious placeholder so it's visually impossible to miss when reviewing the
  output before pasting it into the real sheet.
- **A warnings system.** Alongside the parsed rows, the tool surfaces
  warnings for anything that looks off — a date that doesn't parse cleanly,
  a field that came back empty, a value that doesn't match the expected
  shape for that vendor. The warnings are meant to be read before anything
  is pasted anywhere, not logged and ignored.

The tool has gone through several iterations (it's currently on its eighth
version) as I ran into new vendor formats and edge cases in real use and fed
them back into the parser.

## The judgment call: no auto-send, no live inbox access

This is the design decision I'd point to as the actual engineering content
of the project, more than the parsing logic itself. It would be
straightforward to wire this up to read confirmations directly out of an
inbox and write rows directly into the sheet, or even send the summary email
automatically. I chose not to do either.

The tool touches real booking and travel data for other people through my
employer, and a parsing bug that silently writes a wrong row into a shared
operational sheet, or sends an email with a wrong date to the wrong person,
is a much worse failure mode than a bug that produces a bad draft I catch
before I paste it. So the tool's output is always something a human — me —
reviews and places by hand. It costs a few seconds of extra clicking per
booking; it buys a review step for every single booking without exception.
That trade seemed obviously correct once I thought about what the actual
failure modes looked like.
