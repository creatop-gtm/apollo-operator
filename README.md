# Apollo Operator

**An opinionated go-to-market operator for Apollo.io: open-source skills for Claude Code, ChatGPT, Codex, Antigravity, and any AI chat.**

Apollo's MCP puts your whole Apollo account inside your AI assistant: search, enrichment, sequences, and sending, all in plain language. Apollo's own plugin adds a strategy skill on top, and it is good. What no tool can hand you is the judgment an operator brings to every step: whether a list is worth sending, when a domain is ready, whether the copy reads like a person, and what the results actually mean.

Apollo Operator is that judgment, written down. It is 20 skills that sit beside Apollo's own tools and run outbound on the Apollo MCP in order: understanding the business, who to target, how to build and grade a list, how to write sequences that get replies, how to build the sending infrastructure and take campaigns live without torching your domain, and how to tell whether any of it is actually working.

## What it runs

One router skill (`operator-context`) loads first and hands off by phase. A phase is a kind of work, not a step you finish once.

**Foundations** (always on)
- `operator-context`: the tool map, the rules that protect your sending reputation, and the routing.
- `apollo-operator`: the four ways to run Apollo headless and when to reach for each.

**Context** (`business-brief`): one readable `brief.md` any agent can read once and understand the business. Optionally projected into Apollo's own Context Center.

**Targeting** (`apollo-icp-builder`): turn an ICP into a real Apollo search, size several angles for free, and pick one on numbers instead of instinct.

**Infrastructure** (`sending-infrastructure`, `apollo-deliverability`): dedicated domains, mailboxes, DNS, warmup, the volume math, and the bounce rules. **This phase sits early on purpose.** Warmup is a 14 to 21 day wall-clock wait, so the clock has to start while you are still building the list. Teams that leave it until the copy is approved discover a finished campaign they cannot send for three weeks.

**List** (`apollo-list-builder`, `list-quality-scorecard`): search, grade composition, suppress, enrich, verify, and grade. Nothing reaches a sequence until it passes.

**Message** (`apollo-sequence-builder`, `sequence-reviewer`, and optionally `apollo-multichannel`): short sequences matched to the persona, reviewed for spam risk, plus LinkedIn, call, and one-off email steps.

**Launch** (`apollo-go-live`): enroll, a human approves, contacts pull on reply, and there is a kill switch for when something goes wrong.

**Iterate** (`positive-reply-scoring`, `experiment-design`, `weekly-rhythm`, `re-engagement`): measure intent, run clean experiments, keep a cadence (including which checks are safe to run on a schedule), and go back to the 90% who never replied.

**Signals** (cross-cutting, `apollo-signals`): find the reason to reach out now.

## The four lanes

Most people know Apollo has an MCP and an API. There are four routes to the same data, and picking the right one decides how much context you burn and whether a job is possible at all.

| Lane | Auth | Results go | Best for |
|---|---|---|---|
| **MCP** | OAuth, or a master API key | Through context | Guardrailed, human-gated steps |
| **CLI binary** | `apollo auth login` | To disk | Bulk work with common filters |
| **REST + the CLI's own token** | Reuses the CLI's token, **no API key** | To disk | **Bulk work needing advanced filters** |
| **REST + API key** | API key | Anywhere | Building a separate service |

The third is the one most people miss. `apollo auth login` stores an OAuth token, and that token authenticates against the same REST endpoint the MCP uses. So you get the **complete MCP filter surface** (NAICS, tenure, headcount growth, department headcounts) while writing results straight to disk. Measured against MCP on an identical query: same total, 3 MB to disk, nothing in the context window.

Neither surface contains the other, which is worth knowing before you commit to one. Mailbox purchasing and the Context Center are MCP-only. Rate-limit stats are REST-only. The MCP loads its full tool catalog into context (100 tools on 2026-12-03, and growing), which is why bulk work belongs on another lane.

The rule it collapses to: **search wide off-context, act narrow on MCP.**

## Built by operators, tested live

We build this on our own Apollo account, and running it is what finds the problems. Nothing here comes from reading the docs: every item below cost us something to learn. Some of what testing caught, now encoded:

- A title filter for `founder` also returns **Founding Engineer, Founding Designer, and Founding GTM**: 9 to 14% of a raw list, and none of them buyers.
- **"Recently funded" includes acquisitions.** Apollo's latest funding event can be the company being bought: 34% of one funded universe was Merger / Acquisition. Always pair the date filter with the funding stage code.
- A data provider's **catch-all flag is not a verification**. On one list it reported clean on all 846 addresses while an independent verifier found 39% catch-all.
- **MCP can stop a live sequence, and can wipe it doing so.** `apollo_sequences_update` with `active: false` works, but the update is declarative, so any step you do not echo back is deleted. Use the CLI's `abort` in an incident.
- Running several angles against one ICP **overlaps silently**: 85 people in a second list had already been enriched for the first.
- A title filter quietly inflated a search from 679 real matches to over 91,000.
- **A provider's own `verified` status is not deliverability.** 997 addresses graded `verified` came back from an independent verifier as 564 safe to send, 413 catch-all, and 3 that would have bounced. Verification is a separate control, and it belongs before you write copy, not after.
- **Bulk contact creation over REST adds a new record every time** unless you send `run_dedupe: true`, and it never updates the contacts that already exist. Never retry a timeout without it.
- **Enrollment can fail silently.** In zsh, an unquoted variable holding several contact ids reaches the CLI as one string, so Apollo finds nothing and returns exit 0 with an empty campaign. Assert on the response body, never the exit code.
- **The first page of a contact's activity history is not the history.** One contact's first page held only their reply; the email it answered came on the next call. Page until it comes back empty.
- **You pay per record attempted at enrichment, not per email found**, and re-enriching a record you already paid for charges again.
- **Credits are eleven separate pools**, not one balance, and the AI pool is 200 times the size of the contact-data pool. Data is the scarce resource, not generation.

## It explains itself

Outbound has a lot of jargon and a lot of ways to quietly waste money, so the operator is built to work with someone who has never done this before. It names what an artifact is missing and why, glosses jargon on first use, gives every number a baseline, and states what a step costs **before** running it.

If a step would spend more than 85% of your remaining credits, it stops and offers you the choice rather than just quoting the number.

## Requirements

- Claude Code, the ChatGPT desktop app, Codex, or Antigravity (or any AI chat, through the prompts at creatop.net/apollo-operator)
- The Apollo MCP connected (in ChatGPT and Codex, the Apollo app connection; in Antigravity, the plugin brings it)
- The Apollo CLI (`brew install apolloio/apollo-io-cli/apollo-io-cli`) for bulk work and the kill switch
- An email verification service. Pick your own; this library does not choose one for you.

## Install

Pick the way in that matches your tool. For Claude Code, the plugin is the one most people want.

**In Claude Code, as a plugin** (available in every session, from any directory, and updatable):

```
/plugin marketplace add creatop-gtm/apollo-operator
/plugin install apollo-operator@creatop
```

**In the ChatGPT desktop app and Codex** (one install covers both: the same 20 skills, adapted, plus a version of each for a chat without a terminal):

```
codex plugin marketplace add creatop-gtm/apollo-operator
codex plugin add apollo-operator@creatop
```

If the `codex` command is not found on a Mac, the ChatGPT app carries its own copy: use `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex` in its place. Start a new chat after installing so the skills load, and finish Apollo's sign-in in the app connection screen if it asks. The Codex plugin lives in `plugins/apollo-operator/` and is rendered from the same source as the Claude skills.

**In Antigravity** (the desktop app, with Apollo's MCP included):

```
git clone https://github.com/creatop-gtm/apollo-operator ~/.gemini/config/plugins/apollo-operator
```

Then open Plugins, Installed, Apollo Operator, Accounts, press Sign in, and paste the code the browser shows. The skills appear without a restart. To update later, run `git -C ~/.gemini/config/plugins/apollo-operator pull`. If Apollo asks for a sign-in after an update, repeat the Sign in step. Antigravity asks before each Apollo action. It leaves out tools whose full name is too long, so a few long-named Apollo tools may not be listed; the skills say what to use instead. The manifest is in `.antigravity-plugin/` and the connection in `mcp_config.json`.

**In ChatGPT on the web or any other chat:** copy the start-here prompt from https://creatop.net/apollo-operator. It works out where you are and reads each step's method from this repo.

**As your own skills** (no plugin machinery, same result):

```
git clone https://github.com/creatop-gtm/apollo-operator
cp -R apollo-operator/skills/* ~/.claude/skills/
```

**By opening the repo** (to read the source, or to try it without installing anything): clone it and open the folder in Claude Code. The skills in `.claude/skills/` load for that project only.

`skills/` and `.claude/skills/` hold the same twenty skills in the two layouts Claude Code reads, both generated from one source. Never hand-edit either.

## Use

Describe what you want ("help me define my ICP and build a list on Apollo") and `operator-context` routes you to the right phase.

## Philosophy

Read `.claude/skills/operator-context/references/outbound-principles.md`. The short version: outbound is a system, relevance beats volume, deliverability is sacred, humans approve the copy, and these skills surface risks but never block. You decide.

## Who it is for

Founders and go-to-market teams running outbound on Apollo who want a system, not a black box. Use it free to run your own motion. If you would rather have it built and run for you, that is what we do at Creatop.

https://creatop.net
