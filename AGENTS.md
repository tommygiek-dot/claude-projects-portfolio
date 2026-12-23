# Instructions for AI coding assistants

This file is read at the start of every session by Codex (`AGENTS.md`) and by
Claude Code (through `CLAUDE.md`, which imports it). Keep it short and current.

## What this repo is

A public portfolio of small projects, written as markdown: `README.md` (the
index), `LESSONS.md` (takeaways), and one write-up per project in `projects/`.
There is no application code here.

## Rules

- **This repo is public.** Never add credentials, account details, real names
  of coworkers or clients, the employer's name, or anything copied from
  private session transcripts. `PLAN.md` is gitignored on purpose; keep it
  that way.
- **Keep status claims honest.** Each project states plainly whether it is in
  use, a prototype, or an abandoned experiment. Do not upgrade a status or
  add performance claims without the owner saying so.
- **Match the existing voice.** Plain, first person, no hype.

## How sessions work here

These apply to every assistant (Claude Code, Codex, or any other).

1. **One task per session.** If the owner changes topic, suggest a new
   session rather than carrying on in this one.
2. **Name the session `project: task`**, for example
   `portfolio: add openinsider write-up`. If you cannot set the title
   yourself, suggest one in your first reply.
3. **Start:** read `LOG.md` to see where the last session left off.
4. **End:** add an entry at the top of `LOG.md` (date, what was done, what was
   decided, what is next), then commit and push. Unpushed work is invisible
   to other devices and to cloud sessions. Remind the owner to archive the
   session once the task is done.
5. **Revisiting an old idea:** work from `LOG.md` and the project write-up,
   not from an old chat transcript.
6. `LOG.md` is public too, so the first rule above applies to it.

## Adding a project

Create `projects/<short-name>.md` with a status line at the top, then add a
row to the table in `README.md`.
