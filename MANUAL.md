# Manual — Session Continuity for Vibe Coding

A practical guide to the `/handover` and `/resume` skills. For anyone working with an AI agent (Claude Code, Craft Agents) on code over a longer stretch who wants to keep the assistant from stalling, guessing, or contradicting itself.

## The problem

An AI coding assistant works inside a context window: everything you've discussed and built together rides along as one long transcript. That window is finite, and long sessions break down in two ways.

First, the window fills up. As the conversation grows, the oldest context gets pushed out or summarized, and the model's attention shifts. Details that were crystal clear at the start begin to blur.

Second — and this is the sneakier failure — the model starts trusting its own summary more than the actual files. It builds a mental model of "what the code looks like," and that model slowly drifts away from the reality on disk. The result is hallucination: the assistant confidently claims something works, references a function that no longer exists, or reopens a decision you settled long ago. The longer the session, the higher the risk.

The heart of the fix is a shift in mindset. Treat a session boundary as **state transfer, not conversation summary**. The truth should not live in the transcript but in explicit artifacts: the code itself, tests, and a structured status file. A fresh session then reconstructs state from those files instead of leaning on a tired, noisy transcript.

## The three strategies

There are three ways to deal with a filling or drifting context window. They are not mutually exclusive; together they form a layered approach.

**Compacting (summarizing within the same session).** The agent summarizes older context and keeps the active window focused. This is built in and often happens automatically. Compacting is made for *continuity within one bounded thread*: you're still in the same feature, with the same assumptions, and you just want to keep going without interruption. It's the lightest intervention, but it does not solve the drift problem — a summary of a summary eventually becomes unreliable in its own right.

**Starting a new, clean session with a structured handover.** Here you deliberately close out the current session with a handover document, and open a fresh session that re-grounds itself on the files. This is the strongest remedy against drift and hallucination, because the fresh window carries no stale assumptions. It forces the next session to read the current reality instead of believing an old summary. This is exactly what `/handover` and `/resume` automate.

**Persistent project memory.** Stable, lasting rules — the stack, the conventions, what "done" means — don't belong in a session but in a fixed file like `CLAUDE.md` or a project README. That's evergreen knowledge every session picks up automatically, independent of any single session. This doesn't replace the other two; it's the foundation they rest on.

The practical rule of thumb: **compact for continuity within one thread; hand over at phase changes and after major decision points.** And record lasting rules in project memory, not in a session.

## When to use which

Are you staying in the same bounded thread and want to keep going with minimal interruption, while the window simply gets fuller? Then compacting is enough. You don't have to do anything; let the agent summarize and carry on.

Are you crossing a boundary? Then it's time for a handover. You recognize such a boundary by a few clear signals. You've finished a milestone and a layer is stable. You're switching phase — from planning to building, or from building to polishing. You're moving to a different feature area. Or you notice drift: the assistant starts asserting things that aren't true, references code that no longer exists, or wants to reopen a closed decision. At that moment, continuing in the same session is the worst thing you can do. Write a handover, open a fresh session, and resume.

An important nuance: you make a handover at a natural boundary, not mid-thought and not only when the window is nearly full. Waiting until the last moment means letting the handover be written by exactly the tired, drifted session you were trying to escape.

## How the skills enforce this

The two skills form a loop that only works across a session boundary.

You invoke `/handover` at a boundary. The skill first establishes the *real* state — not from memory, but by running `git status`, actually executing tests or the app, and re-reading the key files. Anything not verified lands explicitly in a separate `unknowns_and_do_not_assume` section, and not in the verified status. The skill then writes three artifacts into your project folder: an ongoing `PROGRESS.md` log, a self-contained `HANDOVER.md` with XML sections, and a visible archived copy in the `handover/` folder. The skill closes by telling you to open a new session — because the fresh window *is* the whole point.

You invoke `/resume` in that new, clean session. The skill reads the handover document, but does not trust it blindly. It verifies every claim against the live files and against git, resolves the open `unknowns` by inspecting them, and explicitly flags any "drift" between what the document claims and what the code actually does. Only then does it restate the plan, and only then may it edit. Two design choices make this watertight: a fixed source-of-truth ranking in which *running code beats the document*, and the fact that `/resume` is not granted write access up front — look carefully first, act second.

## Decision flowchart

```mermaid
graph TD
    A[Session fills up or drifts] --> B{Still in the<br/>same thread?}
    B -->|Yes, just keep working| C[Compacting<br/>let the agent summarize]
    C --> A
    B -->|No, you're crossing a boundary| D{What kind of boundary?}
    D -->|Milestone done / phase change /<br/>new feature area / drift| E[/handover<br/>write the artifacts/]
    E --> F[Open a NEW clean session]
    F --> G[/resume<br/>read, verify, fix drift/]
    G --> H[Restate the plan,<br/>then edit]
    H --> A
    A -.stable rules.-> I[Persistent project memory<br/>CLAUDE.md / README]
    I -.every session automatically.-> A
```

The short version: stay in one thread, you compact. Cross a boundary, you hand over to a fresh session. And the lasting project rules sit apart from all this in a fixed memory file.

## Quick reference

| Situation | Strategy |
|---|---|
| Same feature, window getting fuller | Compacting |
| Milestone done, layer stable | `/handover` → new session → `/resume` |
| Planning to building, or building to polishing | `/handover` → new session → `/resume` |
| Switching feature area | `/handover` → new session → `/resume` |
| Assistant starts hallucinating or drifting | `/handover` → new session → `/resume` |
| Stable rules: stack, conventions, "done" definition | Persistent memory (`CLAUDE.md` / README) |

## What not to do

Don't run `/resume` in the same session right after a handover — that context is already polluted, and you'd miss the whole benefit. Don't write a handover for a trivial mid-thread save; just keep working. And never let the assistant take a claim from the handover document as fact when the code says otherwise: running code always wins.
