# Skill and instruction design gate

Apply this gate whenever creating or revising a skill, repository instruction, or workflow. It is a development reference, not context that every target task must load.

## Required design reference

The owner selected OpenAI's [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) as a design input. Its relevant guidance is to narrow descriptions to real triggers, disclose supporting material only when relevant, replace rigid recipes with useful guidance, and make repository reading conditional. Clear completion boundaries also matter. The article discusses Astra; validate the resulting instructions on our intended models instead of assuming the same effects for Luna, Terra, Sol, or Claude.

## Before creating or retaining a skill

A reusable method is not automatically a skill. Require a recurring need in the intended target projects and evidence that specialised guidance improves the agent's native behaviour enough to justify its discovery, context and maintenance cost. Apply this test to every existing and proposed APS/ACS skill, including previously planned candidates. Frequency must be grounded in actual recurring work or a concrete, plausible usage pattern to test; an occasional task across many projects is not sufficient reason to expose its instructions in every target.

Process discipline is a legitimate benefit even when the model already knows how to perform the underlying task. A skill may keep a recurring task focused, preserve consequential steps, prevent unnecessary detail or detours, and establish a reliable stopping point. Compare this benefit with a short workflow rule or on-demand guide; do not impose steps that do not contribute to the outcome.

Choose the smallest adequate form:

| Need | Form |
| --- | --- |
| Deterministic operation | Script or CLI with focused tests |
| Infrequent setup, migration or one-off procedure | On-demand guide or template, outside skill discovery |
| Binding routine across tasks | Short workflow rule |
| Recurring specialised task with a demonstrated gap | Skill candidate, subject to evaluation |

Start with native capabilities. Before writing a candidate, record representative recurring cases, the observed gap, and why a lighter form does not suffice. A workflow phase, a useful upstream technique, or manual invocation alone is not justification. If recurrence or incremental value is unproven, defer the package or retain the method as an on-demand reference. Reassess existing skills using the same gate; remove unnecessary discovery entries rather than keep them because they already exist.

## Invocation policy

Decide per candidate whether the agent must discover it automatically or the user can invoke it explicitly. Retain useful, infrequently needed skills as manual-only candidates when their reusable value justifies maintenance. Do not expose every installed skill to automatic discovery. A manual-only skill still needs to pass the design and acceptance gates.

| Host | Manual-only configuration |
| --- | --- |
| Claude Code | `disable-model-invocation: true` in `SKILL.md` frontmatter. |
| Codex | `policy.allow_implicit_invocation: false` in `agents/openai.yaml`. Explicit `$skill-name` invocation remains available. |

Use the host-specific metadata without duplicating the skill body. See the [Claude Code context guidance](https://code.claude.com/docs/en/how-claude-code-works) and [Codex skill metadata documentation](https://developers.openai.com/codex/skills/). Claude documents exclusion of manual-only descriptions from the initial context. Do not assume the same context savings for Codex or ChatGPT. Verify actual discovery, explicit invocation, absence of implicit activation and available context costs on each intended host. Mark unsupported or unverified behaviour explicitly.

Record the invocation choice and reason in each candidate's catalogue entry or linked acceptance issue. Prefer a concise human-facing summary for manual-only skills. Keep essential quality gates in shared workflow rules, independent of skill activation. Do not add automatic references that defeat manual-only invocation.

## Small contract

Describe the user problem, trigger and exclusions, necessary inputs, useful result, and completion boundary. Start with the smallest adequate form identified above.

Keep the description short enough to distinguish the trigger. Keep `SKILL.md` focused; link coding-specific or host-specific detail with explicit read conditions. Avoid duplicating core policy, instructions the agent already follows, or the same method across APS and ACS. Record the source, adopted ideas, changes, and required notices when deriving material.

## Required skill-creator checks

For every new or materially revised APS/ACS skill:

1. Use ChatGPT's `skill-creator` when designing, authoring and validating the package. Follow the relevant host packaging and validation rules.
2. Review the resulting skill in a fresh Claude session with Claude's `/skill-creator`. Verify that the installed command is available before invoking it. Review triggers, exclusions, instruction clarity, context cost, references, package structure and representative tests. Record the review findings and correct material defects.
3. Record both checks in the candidate issue or linked evidence: reviewed revision, actual host and skill-creator version when available, invocation, findings, corrections and checks that remain open.

Use the native tools in their respective hosts. If a host or its skill-creator is unavailable, record the blocker and leave that check open. A self-review, a read of the skill-creator instructions, or a static package check alone is not evidence of an actual second-host review. Complete both checks before candidate acceptance or release. These are development checks, not skills to install in every target project. Retain independent review, live activation/behaviour tests, cost comparison and explicit owner acceptance below.

## Acceptance evidence

| Question | Minimum useful evidence |
| --- | --- |
| Does it warrant a skill? | Recurring usage cases and a concrete gap versus native behaviour or a lighter form. |
| Is it discoverable? | Package/metadata validation in the intended host. |
| Is it selected appropriately? | Test explicit invocation and fresh-context natural prompts against the chosen invocation policy. Record host traces when available; otherwise mark selection uncertain. |
| Does it behave correctly? | A small set of realistic success, boundary, and failure scenarios with observable results. |
| Does it add value? | Compare equivalent tasks with the lean workflow alone and with the candidate. Record quality, required-step adherence, scope drift, premature or late completion, user interventions, and rework. |
| What does it cost? | Record available context/token/credit and elapsed-time observations, including delegates and retries; label unavailable data. |
| Is it accepted? | Independent review and explicit user acceptance for that candidate, with evidence links and remaining host limitations. |

Use the [small evaluation protocol and result template](evaluation/README.md), not an elaborate evaluation platform. Do not infer a general win from one successful example. A skill's own claim that it ran is weaker than a host activation trace; successful manual use does not establish natural activation.

States are candidate, prototype, pilot, and accepted. A merged source PR, a valid package, or a previous UI pilot is not acceptance of a changed package on another host. Retest the changed behaviour rather than every historical scenario by default.

## Context cost to account for

Where a host exposes skill names and descriptions for discovery, even an unused installed skill can add metadata context. Invoking it loads instructions; references and tool outputs add more when read. Independent agent sessions also consume their own brief and relevant context. Exact loading, caching, and billing depend on the host and must be measured or marked unknown.

For a skill catalogue or context-cost review in Claude Code, use [`/skill-doctor`](https://code.claude.com/docs/en/skills#find-unused-skills) when available (v2.1.252 or later). Record the host version, reported usage and context costs, and the observation scope. Prioritise high-cost unused skills for review. Consider narrower triggers, manual-only invocation or removal. Do not remove a skill solely because one report shows no invocation. Treat unavailable or incomplete reports as limitations. This is an on-demand diagnostic, not a check for every task.

Consequently, selective installation, specific triggers, conditional references, short outputs, and sufficient downstream artifacts are part of the design. Do not strip useful Luna reasoning or necessary review merely to make one prompt smaller. Keep an addition only when its observed contribution justifies its total task cost.
