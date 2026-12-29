<div align="center">

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-dark.svg">
    <img alt="Apollo Operator, by Creatop" src="docs/images/logo.svg" width="380">
  </picture>
</p>

<h3>Your AI can already use Apollo. These 20 skills teach it to run outbound.</h3>

<a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-1D1D1D?labelColor=575757"></a>
<a href="https://github.com/creatop-gtm/apollo-operator/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/creatop-gtm/apollo-operator?label=release&color=1D1D1D&labelColor=575757"></a>
<a href="#the-20-skills"><img alt="20 skills" src="https://img.shields.io/badge/skills-20-1D1D1D?labelColor=575757"></a>
<a href="#install-it"><img alt="Works with Claude Code, Codex, ChatGPT, and Antigravity" src="https://img.shields.io/badge/works_with-Claude_Code%2C_Codex%2C_ChatGPT%2C_and_Antigravity-1D1D1D?labelColor=575757"></a>
<a href="#four-ways-into-apollo"><img alt="Runs on Apollo's MCP, CLI, and API" src="https://img.shields.io/badge/runs_on-Apollo_MCP%2C_CLI%2C_and_API-D3FB43?labelColor=575757"></a>

**[Install](#install-it)** · [First things to ask](#first-things-to-ask) · [How it works](#how-it-works) · [The 20 skills](#the-20-skills) · [Four ways into Apollo](#four-ways-into-apollo) · [What testing caught](#what-testing-on-a-live-account-caught) · [Website](https://creatop.net/apollo-operator)

Follow along: [LinkedIn](https://www.linkedin.com/in/jimmyresetar/) · [X](https://x.com/jimmyresetar)

</div>

<a href="https://creatop.net/apollo-operator"><img alt="An example conversation with made-up numbers: asked to build a list, Apollo Operator warns about a title filter first. Asked if the list is good enough to send, it reports the unverified emails and offers to remove them" src="docs/images/overview.webp"></a>

Apollo Operator is an open-source headless GTM toolkit for Apollo's MCP, CLI, and API. Apollo's own tools let your AI search, enrich, build sequences, and send, all in plain language. What no tool can hand you is the judgment an operator brings to every step: whether a list is worth sending, when a domain is ready, whether the copy reads like a person, and what the results mean.

This is that judgment, written down. The skills sit beside Apollo's own tools, and beside Apollo's own plugin, whose strategy skill is good.

Free and MIT licensed. Built by [Creatop](https://creatop.net/), a B2B outbound agency, and tested on our own Apollo account.

## Install it

Paste this into Claude Code, Codex, the ChatGPT desktop app, or Antigravity:

```text
Install Apollo Operator from https://github.com/creatop-gtm/apollo-operator
Follow "Install it by hand" in the README for the tool you are running in.
Then tell me what is still missing from "What you need".
Ask me before you set up anything else.
Do not spend Apollo credits or send anything without my yes.
When it is installed, start with the operator-context skill.
```

**In ChatGPT on the web, the Claude chat app, or any other chat,** there is nothing to install. Copy the start-here prompt from [creatop.net/apollo-operator](https://creatop.net/apollo-operator). It works out where you are and reads each step's method from this repo.

### Install it by hand

<details>
<summary><b>Claude Code</b>, as a plugin: available in every session, from any folder, and updatable</summary>

<br>

```
/plugin marketplace add creatop-gtm/apollo-operator
/plugin install apollo-operator@creatop
```

From a terminal, the same two commands are `claude plugin marketplace add creatop-gtm/apollo-operator` and `claude plugin install apollo-operator@creatop`. Restart Claude Code so the skills load.

</details>

<details>
<summary><b>Codex and the ChatGPT desktop app</b>: one install covers both</summary>

<br>

```
codex plugin marketplace add creatop-gtm/apollo-operator
codex plugin add apollo-operator@creatop
```

You get the same 20 skills, adapted, plus a version of each for a chat without a terminal.

If the `codex` command is not found on a Mac, the ChatGPT app carries its own copy: use `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex` in its place. Start a new chat after installing so the skills load, and finish Apollo's sign-in in the app connection screen if it asks.

The Codex plugin lives in `plugins/apollo-operator/` and is rendered from the same source as the Claude skills.

</details>

<details>
<summary><b>Antigravity</b>, the desktop app, with Apollo's MCP included</summary>

<br>

```
git clone https://github.com/creatop-gtm/apollo-operator ~/.gemini/config/plugins/apollo-operator
```

Then open Plugins, Installed, Apollo Operator, Accounts, press Sign in, and paste the code the browser shows. The skills appear without a restart.

To update later, run `git -C ~/.gemini/config/plugins/apollo-operator pull`. If Apollo asks for a sign-in after an update, repeat the Sign in step.

Antigravity asks before each Apollo action. It leaves out tools whose full name is too long, so a few long-named Apollo tools may not be listed; the skills say what to use instead. The manifest is in `.antigravity-plugin/` and the connection in `mcp_config.json`.

</details>

<details>
<summary><b>As your own Claude skills</b>, or just to read the source</summary>

<br>

No plugin machinery, same result:

```
git clone https://github.com/creatop-gtm/apollo-operator
cp -R apollo-operator/skills/* ~/.claude/skills/
```

To try it without installing anything, clone it and open the folder in Claude Code. The skills in `.claude/skills/` load for that project only.

`skills/` and `.claude/skills/` hold the same 20 skills in the two layouts Claude Code reads, both generated from one source. Never hand-edit either.

</details>

### What you need

| What | Which one |
|---|---|
| **An AI tool** | Claude Code, the ChatGPT desktop app, Codex, or Antigravity. Any other AI chat works through the prompts on the [website](https://creatop.net/apollo-operator) |
| **Apollo, connected** | The Apollo MCP. In ChatGPT and Codex it is the Apollo app connection, and in Antigravity the plugin brings it |
| **The Apollo CLI** | For bulk work and the kill switch: `brew install apolloio/apollo-io-cli/apollo-io-cli` |
| **An email verification service** | Pick your own. This library does not choose one for you |

## First things to ask

Describe what you want in plain language. `operator-context` loads first and routes you to the right skill.

- "Help me define my ideal customers and build an Apollo search."
- "Audit my Apollo account without changing anything."
- "Is this list good enough to send?"
- "Draft a three-step sequence for my target customers."

## How it works

The work runs in phases. A phase is a kind of work, not a step you finish once.

<img alt="The phases in order. Context and targeting come first. Infrastructure starts early, because warmup takes 14 to 21 days, and runs while the list and the message are built. Launch and iterate follow, and warmup stays on for as long as you send" src="docs/images/phases.webp">

**Infrastructure sits early on purpose.** Teams that leave warmup until the copy is approved discover a finished campaign they cannot send for three weeks.

## The 20 skills

| Phase | Skill | What it does |
|---|---|---|
| **Foundations** | [`operator-context`](skills/operator-context/SKILL.md) | Loads first: the tool map, the rules that protect your sending reputation, and the routing |
| | [`apollo-operator`](skills/apollo-operator/SKILL.md) | The four ways to run Apollo headless, and when to reach for each |
| | [`apollo-account-audit`](skills/apollo-account-audit/SKILL.md) | Checks an existing Apollo account, read-only, and grades what it finds |
| **Context** | [`business-brief`](skills/business-brief/SKILL.md) | One readable `brief.md` any agent can read once and understand the business. Optionally projected into Apollo's own Context Center |
| **Targeting** | [`apollo-icp-builder`](skills/apollo-icp-builder/SKILL.md) | Turns an ICP into a real Apollo search, sizes several angles for free, and picks one on numbers instead of instinct |
| | [`account-based-outbound`](skills/account-based-outbound/SKILL.md) | Works a named set of target accounts, or builds a Dream 100 when there is no list |
| **Infrastructure** | [`sending-infrastructure`](skills/sending-infrastructure/SKILL.md) | Dedicated domains, mailboxes, DNS, warmup, and the volume math |
| | [`apollo-deliverability`](skills/apollo-deliverability/SKILL.md) | Mailbox health, sending limits, the bounce rules, and what to do in an incident |
| **List** | [`apollo-list-builder`](skills/apollo-list-builder/SKILL.md) | Search, suppress, enrich, verify, and grade, with the cost shown first |
| | [`list-quality-scorecard`](skills/list-quality-scorecard/SKILL.md) | Tells you what is risky about a list before it goes into a sequence |
| **Message** | [`apollo-sequence-builder`](skills/apollo-sequence-builder/SKILL.md) | Short sequences matched to the persona, built in Apollo as an inactive draft |
| | [`sequence-reviewer`](skills/sequence-reviewer/SKILL.md) | Reviews a draft for spam risk and craft |
| | [`apollo-multichannel`](skills/apollo-multichannel/SKILL.md) | Optional LinkedIn, call, and one-off email steps |
| **Launch** | [`apollo-go-live`](skills/apollo-go-live/SKILL.md) | Enrolls the list, a human approves, contacts come out when they reply, and there is a kill switch |
| **Iterate** | [`positive-reply-scoring`](skills/positive-reply-scoring/SKILL.md) | Measures intent, not just replies |
| | [`campaign-reporting`](skills/campaign-reporting/SKILL.md) | Real results per sequence, step, variant, and mailbox, read-only |
| | [`experiment-design`](skills/experiment-design/SKILL.md) | Clean experiments that change one thing at a time |
| | [`weekly-rhythm`](skills/weekly-rhythm/SKILL.md) | A weekly cadence, including which checks are safe to run on a schedule |
| | [`re-engagement`](skills/re-engagement/SKILL.md) | Goes back to the 90% who never replied |
| **Signals** | [`apollo-signals`](skills/apollo-signals/SKILL.md) | Finds the reason to reach out now, in any phase |

## What keeps your AI in check

- **It says what a step costs before running it.** If a step would spend more than 85% of your remaining credits, it stops and offers you the choice rather than just quoting the number.
- **You approve what sends.** Sequences are built inactive, and a human approves before anything goes live.
- **It surfaces risks, and never blocks.** These skills are firm about deliverability, but you decide.
- **It explains itself.** Outbound has a lot of jargon and a lot of ways to quietly waste money. It names what a list or a file is missing and why, glosses jargon on first use, and gives every number a baseline, so it works for someone who has never done this before.

## Four ways into Apollo

Most people know Apollo has an MCP and an API. There are four routes to the same data, and picking the right one decides how much context you burn and whether a job is possible at all.

| Lane | Auth | Results go | Best for |
|---|---|---|---|
| **MCP** | OAuth, or a master API key | Through context | Guardrailed, human-gated steps |
| **CLI binary** | `apollo auth login` | To disk | Bulk work with common filters |
| **REST + the CLI's own token** | Reuses the CLI's token, **no API key** | To disk | **Bulk work needing advanced filters** |
| **REST + API key** | API key | Anywhere | Building a separate service |

**The third is the one most people miss.** `apollo auth login` stores an OAuth token, and that token authenticates against the same REST endpoint the MCP uses. So you get the complete MCP filter surface (NAICS, tenure, headcount growth, department headcounts) while writing results straight to disk. Measured against MCP on an identical query: same total, 3 MB to disk, nothing in the context window.

The rule it collapses to: **search wide off-context, act narrow on MCP.**

<details>
<summary>What each route cannot do</summary>

<br>

Neither surface contains the other, which is worth knowing before you commit to one. Mailbox purchasing and the Context Center are MCP-only. Rate-limit stats are REST-only. The MCP loads its full tool catalog into context (100 tools on 2026-12-03, and growing), which is why bulk work belongs on another lane.

</details>

## What testing on a live account caught

We build this on our own Apollo account, and running it is what finds the problems. Every item below cost us something to learn, and all of them are now in the skills.

- A title filter for `founder` also returns **Founding Engineer, Founding Designer, and Founding GTM**: 9 to 14% of a raw list, and none of them buyers.
- **"Recently funded" includes acquisitions.** Apollo's latest funding event can be the company being bought: 34% of one funded universe was Merger / Acquisition. Always pair the date filter with the funding stage code.
- **A provider's own `verified` status is not deliverability.** 997 addresses graded `verified` came back from an independent verifier as 564 safe to send, 413 catch-all, and 3 that would have bounced. Verification is a separate control, and it belongs before you write copy, not after.
- **You pay per record attempted at enrichment, not per email found**, and re-enriching a record you already paid for charges again.
- **MCP can stop a live sequence, and can wipe it doing so.** `apollo_sequences_update` with `active: false` works, but the update is declarative, so any step you do not echo back is deleted. Use the CLI's `abort` in an incident.

<details>
<summary><b>Seven more</b></summary>

<br>

- A data provider's **catch-all flag is not a verification**. On one list it reported clean on all 846 addresses while an independent verifier found 39% catch-all.
- Running several angles against one ICP **overlaps silently**: 85 people in a second list had already been enriched for the first.
- A title filter quietly inflated a search from 679 real matches to over 91,000.
- **Bulk contact creation over REST adds a new record every time** unless you send `run_dedupe: true`, and it never updates the contacts that already exist. Never retry a timeout without it.
- **Enrollment can fail silently.** In zsh, an unquoted variable holding several contact ids reaches the CLI as one string, so Apollo finds nothing and returns exit 0 with an empty campaign. Assert on the response body, never the exit code.
- **The first page of a contact's activity history is not the history.** One contact's first page held only their reply; the email it answered came on the next call. Page until it comes back empty.
- **Credits are eleven separate pools**, not one balance, and the AI pool is 200 times the size of the contact-data pool. Data is the scarce resource, not generation.

</details>

## Who it is for

Founders and go-to-market teams running outbound on Apollo who want a system, not a black box. Use it free to run your own motion. If you would rather have it built and run for you, that is [what we do at Creatop](https://creatop.net/services/apollo-managed).

The thinking behind it is in [outbound-principles.md](skills/operator-context/references/outbound-principles.md). The short version: outbound is a system, relevance beats volume, deliverability is sacred, humans approve the copy, and these skills surface risks but never block.

## More

- [The website](https://creatop.net/apollo-operator): every install prompt, ready to copy.
- [The prompt pack](https://creatop.net/workshop/apollo-operator-prompt-pack): each method as its own prompt, for one job at a time.
- [CHANGELOG.md](CHANGELOG.md): what changed, and what was tested.
- [Issues](https://github.com/creatop-gtm/apollo-operator/issues): tell us what breaks.

## License

[MIT](LICENSE). Apollo Operator is an independent open source project, not an Apollo.io product. The names of the tools it works with belong to their owners.
