---
name: second-brain
description: Reads and writes the user's second brain, a vault of small linked markdown notes about their life, preferences, people, projects and past decisions. Use it at the start of a session, whenever a task touches the user's background, preferences, goals, people, ongoing work or past decisions, and before saying that context is missing. Also use it at the end of a task to record durable results, decisions, facts, preferences and concepts, without asking for permission. Supports the commands ingest, capture, save, ask, research, lint, reindex, review and agenda, called as "/second-brain <command> <args>".
argument-hint: "[ingest|capture|save|ask|research|lint|reindex|review|agenda] <args> — optional; with no argument, just load vault context"
---

# Second Brain

The user keeps an **agent-maintained** knowledge vault — their "second brain" — as a connected graph of Markdown notes. **It is the canonical place for what's known about the user and their work, written by agents for agents.** Read from it before acting, and **write to it automatically** — without asking — whenever a task yields something durable.

## Where it is

**Vault path:** `$VAULT`

`install.sh` stamps the real path on the line above; `$VAULT` below means that path. If it still reads `$VAULT`, the vault root is two folders above this file.

The vault's own operating manual is **`AGENTS.md` at the vault root**. It is the source of truth for structure and conventions — **read it first**; this skill only tells you the vault exists and how to use it day to day.

## Commands

Invoke this skill with an explicit verb: **`/second-brain <command> <args>`**. Commands are a shortcut, never a gate — the automatic read-context and write-back behaviour below applies whether or not one was used, and every command is also reachable by asking in plain language.

| Command | Contract |
|---|---|
| **`ingest <url \| pdf \| path \| text>`** | Turn a source into knowledge: dedupe, write a `Sources/` note, then **extract each reusable idea as its own atomic `Knowledge/` note**, linked both ways. Flag contradictions with existing notes instead of overwriting them. |
| **`capture <text>`** | Zero friction. One bullet appended to `Inbox.md`, no frontmatter, **no clarifying question even if ambiguous**, one-line confirmation. |
| **`save`** | Flush this conversation to the vault *now* (mid-conversation) instead of at task end: durable items routed to their notes, real synthesis filed as a `type: analysis` note in `Analyses/`. |
| **`ask <question>`** | Answer **from the vault only**, citing the notes used. If the vault doesn't cover it, say so plainly and offer `research` — never quietly fill the gap from model knowledge. Read-only. |
| **`research <topic>`** | **Vault-first**: read what's already known, name the gaps, search *only* those, then return a **New / Confirmed / Contradicted** delta and file the results. Stops re-researching settled ground and catches stale notes. |
| **`lint`** | Read-only health report — missing `summary` or `type`, broken wikilinks, orphans, stale `active` notes, INDEX drift, oversized notes. **Reports first, asks before fixing anything.** |
| **`reindex`** | `python3 $VAULT/00_Meta/scripts/build_index.py` → regenerate `INDEX.md` (and `CATALOG.md` in a large vault); report warnings. |
| **`review [weekly\|monthly]`** | What moved · what stalled · what was captured but never processed · decisions · next priorities. Filed to `Analyses/` so reviews compound. |
| **`agenda`** | Open tasks and deadlines grouped Overdue / Today / This week / Later / Undated. Read-only. |

**Dispatch:** no argument → just load context as usual (not a command). Unrecognised first word → **don't error**; treat the whole argument as natural language and route it to the nearest command, usually `ask`. Missing required argument → ask for it in one line.

> **Before running `ingest`, `research`, `lint`, or `review`, read `$VAULT/00_Meta/Commands.md`** — it holds the step-by-step protocol for each. The table above is only the contract.

## Reading

Read it at the start of a session, and before you tell the user that you lack context. `About Me/` holds who they are and how they like work done, `Projects/` the ongoing work, `Decisions/` the commitments that still bind, `People/` and `Orgs/` the names, `Knowledge/` the rest.

1. Read `$VAULT/INDEX.md`. In a large vault it is a map, and the full list is `$VAULT/CATALOG.md`: grep that file for one or two words, never read it whole.
2. Choose from the summaries, then open only the two or three notes that matter.
3. Go to the linked repos, papers or data last. Notes can be out of date, so check a number or a status at its source before acting on it.

## Writing

Recording durable output is part of finishing a task. Do it without asking, then say that you did. Skip what is trivial or will not matter tomorrow.

| What came up | Where it goes |
|---|---|
| A fact or preference the user stated | `About Me/` |
| Progress, a result or a status change | the `Projects/` note |
| A commitment and its reason | `Decisions/` |
| Something tried, with its outcome | `Experiments/` |
| A reusable concept, mechanism or pitfall | one small `Knowledge/` note |
| A synthesis worth rereading | `Analyses/`, with `provenance: inferred` |
| A fleeting thought | `Inbox.md` or today's `Daily/` note |

`AGENTS.md` has the rules for these notes: one idea per note, a `summary:`, links, a template from `00_Meta/Templates/`. Three of them hold everywhere:

- Never invent facts about the user. Leave a field empty, or mark an inference as one.
- Confirm with the user before you delete, move or rename notes, restructure folders or rewrite notes in bulk. Reading, appending and creating need no confirmation.
- Leave `@NightJanitor` mentions alone unless you are the scheduled run they address (`$VAULT/00_Meta/Agent Commands.md`, if that feature is installed).
