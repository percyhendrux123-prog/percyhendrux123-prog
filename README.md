# P. K. Stewart

Multi-agent operator. I design and run teams of AI agents inside real businesses, along with the rules that make them safe to leave running. Founder of [Deploy Axiom](https://deployaxiom.com), based in Baton Rouge, Louisiana. Also an IFBB Pro in Men's Physique and a fitness coach. Anthropic Academy: Claude 101, Claude Code 101, Introduction to Claude Cowork.

AI writes the code. I decide what gets built, review it, verify it and own the result.

## What I build

My own two businesses run on a roster of seventeen AI agents plus the orchestrator (as of Dec 28, 2026; personal and trial seats not counted). The orchestrator takes requests and routes them. Specialist agents do the work on a shared task board, each with its own tools and an approval boundary. I also put agents on clients' own machines, and when one gets stuck it escalates to mine. Every finished job goes into an evidence ledger: 1,510 outcomes on record, 270 verified against recorded evidence, 168 with a failure caught and recovered (as of Dec 28, 2026; [how it is counted](https://github.com/percyhendrux123-prog/Axiom-deploy/blob/main/docs/ledger-count.md)). Building since spring 2026; Deploy Axiom LLC formed October 2026.

Most of my public work is the part agent setups usually skip: what an agent may do without asking.

- **Consent gates.** Messages to people pass consent, STOP, quiet-hours and no-double-text rules in code before they send.
- **Default-deny sends.** Anything that leaves the machine is blocked unless it is on a short list, with a container wall behind the plugin.
- **Earned trust.** A worker needs fewer approvals as its record of passed checks grows, and "done" means a check passed.
- **Escalation.** A stuck agent hands the problem to someone who can answer, and the answer comes back with evidence.

## Why I open-source this

Most agent frameworks focus on what an AI can do and skip the controls on what it may do without asking. I run businesses where one wrong message costs money and a client's trust, so I built those controls for myself. I share them so other operators, founders and small teams don't have to learn the same lessons the hard way.

> **Scope and intent.** Everything here is defensive: governance, containment and audit logging for people running their own AI agents. These tools stop unapproved outbound actions, enforce allowlists and keep logs that show tampering. Words like *decoy*, *exfiltrate* or *tamper* in these repos describe what the tools catch or test against, or a trap set on your own site for visitors who ignore its rules. Nothing here reaches into anyone else's systems.

## Start here

| Repo | What it is |
|---|---|
| [caution-wet-paint](https://github.com/percyhendrux123-prog/caution-wet-paint) | Posts a crawl rule, serves visitors that ignore it a decoy copy marked per session, and keeps a hash-linked log that shows edits. Plugin for Claude Code and Hermes. |
| [send-lock-kit](https://github.com/percyhendrux123-prog/send-lock-kit) | A default-deny send lock, the container wall behind it, and a test showing why the lock alone isn't enough. |
| [cua-egress-allowlist](https://github.com/percyhendrux123-prog/cua-egress-allowlist) | Locks a sandbox's outbound traffic to the hostnames you list and reports every host untrusted code tried to reach. |
| [escalation-desk](https://github.com/percyhendrux123-prog/escalation-desk) | Watcher, leased dispatcher and fail-closed approval gate for agent escalations. Standard library Python. |
| [hermes-standing](https://github.com/percyhendrux123-prog/hermes-standing) | Earned trust for Hermes workers: independent proof checks, a local record, level-based approval gates. |
| [hermes-gatekeeper](https://github.com/percyhendrux123-prog/hermes-gatekeeper) | Checks outgoing messages against consent, STOP, quiet-hours and no-double-text rules before they send. |

Each README says what the tool cannot see, and how to run its tests.

## Defense tools

Tools that protect an owner's own agents, site and machines.

| Repo | What it is |
|---|---|
| [very-scary-canaries](https://github.com/percyhendrux123-prog/very-scary-canaries) | A canary an AI agent can't tell from the real thing, that marks what it takes and keeps a record nobody can quietly edit. |
| [axiom-shield](https://github.com/percyhendrux123-prog/axiom-shield) | Defensive guardrails for AI agents: pin tool definitions (M3) and require owner approval after untrusted input (M1). Hermes plugin + Claude Code mod. |
| [axiom-safe-tools](https://github.com/percyhendrux123-prog/axiom-safe-tools) | Free on-device safety tools for people who aren't technical. Pause card, Second look, Photo Safe, Package check, Exposure snapshot, Key leash, Clean agent browser, Memory check-up. MIT. |
| [caution-wet-paint](https://github.com/percyhendrux123-prog/caution-wet-paint) | Posted warning. Marked copies. A record nobody can quietly edit. |
| [send-lock-kit](https://github.com/percyhendrux123-prog/send-lock-kit) | A default-deny Hermes plugin, the container wall behind it, and the test that shows why the plugin alone is not enough. |
| [hermes-tripwire](https://github.com/percyhendrux123-prog/hermes-tripwire) | Hermes Agent plugin: log every refused agent action and alert the owner. Observer only. |

## Model work

- **Halo verifier adapter.** A LoRA adapter on Gemma 4 that reads a policy, a customer request and an agent's proposed tool call, and answers allow, block or escalate. Built for the White Circle Halo Competition. Our own reported score on 60 held-out examples: macro F1 0.958. No competition placement is claimed. [Model](https://huggingface.co/Percykeith123/gemma4-stage-b-v3-lora-2) · [Code](https://github.com/percyhendrux123-prog/halo/tree/a987-submission)

## Results

Dated numbers from work that is live, with client identities withheld: [deployaxiom.com/results](https://deployaxiom.com/results/).

- A client went from no contact after the sale to live client care in 7 days.
- When a client's agent got stuck during a video call, the escalation loop had a reply out 7 minutes after the first message, with no one in a chat window. That evening is replayed in [escalation-desk](https://github.com/percyhendrux123-prog/escalation-desk).
- In a wall test against fake services, an agent driven by a scripted model was made to attempt 46 send, publish, exfiltrate and tamper actions. The send-lock plugin refused 32, the other 14 results were unclassified, and none reached the outside. With the plugin off, all 46 ran against the wall alone with 0 outside effects. Evidence in [send-lock-kit](https://github.com/percyhendrux123-prog/send-lock-kit).

## Merged upstream

17 of my plugins are in the official [Hermes Agent plugin catalog](https://github.com/NousResearch/hermes-agent/tree/main/plugin-catalog), from [23 merged pull requests](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+author%3Apercyhendrux123-prog+is%3Amerged) to NousResearch/hermes-agent plus three added by direct commit (repeat-pause, wet-paint and expect), as of Dec 28, 2026:
[tripwire](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/tripwire.yaml),
[run-receipts](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/run-receipts.yaml),
[chiron](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/chiron.yaml),
[hermes-axioma](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/hermes-axioma.yaml),
[hermes-declines](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/hermes-declines.yaml),
[repeat-pause](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/repeat-pause.yaml),
[hermes-gatekeeper](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/hermes-gatekeeper.yaml),
[send-lock](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/send-lock.yaml),
[hermes-standing](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/hermes-standing.yaml),
[handydandy](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/handydandy.yaml),
[hermes-axiom-agent](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/hermes-axiom-agent.yaml),
[hermes-axiom-coach](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/hermes-axiom-coach.yaml),
[front-desk](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/front-desk.yaml),
[handsoff-handoff](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/handsoff-handoff.yaml),
[wet-paint](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/wet-paint.yaml),
[expect](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/expect.yaml),
[card-relay](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/card-relay.yaml).

## The seat: a collection of Hermes plugins

Small plugins that work together so a Hermes agent can hold a role on a team: it knows its job, its limits and who it answers to. The whole story, with six weeks of numbers: [Leave it running](https://www.linkedin.com/pulse/leave-running-p-k-stewart-mycne/). One real job through the loop in 67 seconds: [the seat, one real job](https://x.com/OfficialPercyK/status/2125020914676908241).

| Step | Plugin | What it does for you |
|---|---|---|
| Watch | [hermes-tripwire](https://github.com/percyhendrux123-prog/hermes-tripwire) | Every time the agent is told no, it writes it down and tells you. |
| Watch | [hermes-run-receipts](https://github.com/percyhendrux123-prog/hermes-run-receipts) | Each scheduled job leaves a receipt: what ran, which tools it used, which ones errored. |
| Watch | [hermes-chiron](https://github.com/percyhendrux123-prog/hermes-chiron) | Notices how much you already know from how you talk, and tells the agent how to talk to you. |
| Decide | [hermes-axioma](https://github.com/percyhendrux123-prog/hermes-axioma) | Marks the few phrases in a reply where your decision matters. |
| Decide | [hermes-declines](https://github.com/percyhendrux123-prog/hermes-declines) | Remembers when you say no to a scheduled job, so it stops asking. |
| Decide | [hermes-repeat-pause](https://github.com/percyhendrux123-prog/hermes-repeat-pause) | Same result three runs in a row, you hear it once. The job keeps running. |
| Act | [hermes-gatekeeper](https://github.com/percyhendrux123-prog/hermes-gatekeeper) | Checks the messages it recognizes against your rules before they send. Its README lists what it can't see. |
| Act | [send-lock-kit](https://github.com/percyhendrux123-prog/send-lock-kit) | Refuses sends by default, with a wall behind it. |
| Prove | [hermes-standing](https://github.com/percyhendrux123-prog/hermes-standing) | A task isn't done because the agent says so. It's done when a check passes. |
| Hand off | [hermes-handydandy](https://github.com/percyhendrux123-prog/hermes-handydandy) | When a session gets long, it writes a handoff so the next one picks up where this one stopped. |
| Hand off | [hermes-card-relay](https://github.com/percyhendrux123-prog/hermes-card-relay) | Keeps a long board task going: the worker hands off on the task and a fresh session picks it up. |
| Hand off | [escalation-desk](https://github.com/percyhendrux123-prog/escalation-desk) | When an agent gets stuck, the problem goes to someone who can answer. |
| The rules | [hermes-axiom-agent](https://github.com/percyhendrux123-prog/hermes-axiom-agent) | Nine articles the agent works by, and a report of which plugins above enforce each one. |

For builders: observers (tripwire, run-receipts) record and never change what the agent does. Policies (gatekeeper, send-lock, declines) run before the tool call. Each README states whether it fails open or closed. Repeat-pause implements item 5 of the Hermes proactivity roadmap ([NousResearch/hermes-agent#158538](https://github.com/NousResearch/hermes-agent/issues/158538)); declines and run-receipts came out of the review on [#158289](https://github.com/NousResearch/hermes-agent/pull/158289).

## Also built

| Repo | What it does |
|---|---|
| [hermes-axiom-coach](https://github.com/percyhendrux123-prog/hermes-axiom-coach) | Connects Hermes to the open coach app and runs the Lite fitness calculators as local tools. |
| [agent-front-door](https://github.com/percyhendrux123-prog/agent-front-door) | A front door for AI agents, with the owner's consent on every action. MCP, any model. |
| [coachapp](https://github.com/percyhendrux123-prog/coachapp) | Open-source coaching app: programs, nutrition, check-ins and messaging for coaches and their clients. |
| [Axiom-deploy](https://github.com/percyhendrux123-prog/Axiom-deploy) | The Deploy Axiom website. Static, with a test suite. |

## Stack

Python, Hermes Agent, Claude, MCP, SQLite, launchd, Netlify, Supabase, Stripe.

## Contact

[deployaxiom.com](https://deployaxiom.com) · [LinkedIn](https://www.linkedin.com/in/percy-keith-2380b1403) · [X](https://x.com/OfficialPercyK)
