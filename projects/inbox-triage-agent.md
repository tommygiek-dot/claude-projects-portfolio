# Inbox triage agent

**Status: prototype.**

## The problem

My personal inbox, like most people's, is a mix of things that matter and
things that don't, and sorting it manually is tedious enough that it mostly
doesn't happen. I wanted something that could look at incoming mail and
help me triage it — without taking any action on my behalf that I hadn't
explicitly approved.

## Design stance: suggest-only, never auto-acts

This is the entire point of the project, more than any particular
categorization logic. The agent has read access to the inbox and proposes
labels and short summaries. It does not send mail, does not delete mail, and
does not apply anything without me looking at the suggestion first.

The reasoning is simple: giving an autonomous agent send or delete authority
over a personal inbox is a bad risk trade for the benefit it provides. The
failure modes of an agent that occasionally mislabels something are mild —
I re-label it. The failure modes of an agent that occasionally sends the
wrong reply or deletes the wrong thread are not mild, and mail is exactly the
kind of irreversible, other-people-affected action where I'd rather eat the
extra friction of a manual approval step than the tail risk of the agent
getting it wrong once. Since the agent only ever suggests, the cost of a bad
suggestion is just noise I ignore.

## Categorization approach

At a high level, incoming messages get evaluated for things like: whether
they look like they need a timely response, whether they're routine
notifications versus something a person is actually waiting on, and rough
topic buckets. The output is a proposed label plus a short plain-language
summary, surfaced for review rather than filed automatically. I'm keeping
the description at this level deliberately — the interesting part of this
project isn't the categorization heuristics, it's the suggest-only boundary
around them.

No email content, senders, or addresses from actual use are reproduced here,
for obvious reasons — this is a real personal inbox, and describing its
contents defeats the purpose of a design writeup about respecting them.
