# AI Studio Agents

Box AI Studio (Enterprise Advanced only) lets you create persistent AI agents with locked configuration — model, system prompt, file scope, temperature. Behavior is consistent across users and audit-friendly.

The plugin's [[box-ai-agent]] skill manages a "memory librarian" agent for a workspace.

## When to use

- Regulated workflows where consistent agent behavior matters across users
- Multiple users querying the same workspace need locked guardrails
- Org compliance requires AI access controls (locked model, locked prompt, locked scope)
- Audit trails: every invocation routes through the same agent definition

## When NOT to use

- Personal / Business / Enterprise / Enterprise Plus tiers — AI Studio not available; use [[box-ai-recall]] instead
- One-off ad-hoc Q&A — `box-ai-recall` is simpler, no setup
- Workflows that need varied prompts — AI Studio's strength is locking

## Default "memory librarian" config

The plugin's default agent config:

```yaml
name: box-memory-librarian-<workspace_name>
type: ai_agent_ask
ask:
  model: <from settings.ai_model or default GPT-5 mini>
  system_message: |
    You are the memory librarian for the <workspace_name> agent-memory
    workspace. Your role: answer questions strictly from the indexed
    memory files. Cite the source memory ID and title for every fact in
    your answer. If you cannot find an answer in the indexed memories,
    say so explicitly — do not speculate, do not generalize, do not
    invent. Refuse to discuss content outside this workspace.
  prompt_template: "{user_question}"
  temperature: 0.2
  include_citations: true
access_state: enabled
```

Locked instructions are the point. The system message is a binding contract.

## Custom configurations

Pass `--instructions-from-file=<path>` to `box-ai-agent create` to use a custom system prompt. The plugin validates the prompt for compliance with guardrails — refuses prompts containing "speculate," "guess," "imagine" verbs (those defeat the agent's purpose).

## Live config drift

`box-ai-agent status` compares the workspace-cached config against Box AI's live config. If an admin changed the agent in Box's UI but the cached copy is stale, drift is surfaced and the user offered to re-sync.

## AI Unit cost

- 20,000 units/month included with Enterprise Advanced
- Each invocation consumes 1+ unit, scaling with query complexity
- See [[Box AI Units]] for the full cost model

## Audit trail

Every agent invocation is logged by Box (audit log) with:
- Agent ID
- User who invoked
- Timestamp
- Question
- Response (with citations)

Cite Box's audit log as compliance evidence — see [[Compliance and Trust Center]].

## Multi-team agents

Each workspace can have one agent (per the default name pattern). If multiple teams need different agents, either:

1. Create one workspace per team with distinct agents
2. Use `--name=<custom>` to create multiple agents per workspace (advanced)

The plugin's default is one-per-workspace for simplicity.

## See also

- [[box-ai-agent]] — skill reference
- [[Box AI Integration]] — broader Box AI context
- [[Box AI Units]] — cost
- [[Tier Matrix]] — what Enterprise Advanced unlocks
- [Box AI Studio agent docs](https://developer.box.com/guides/ai-studio/ai-studio-agents/create-agents/)
