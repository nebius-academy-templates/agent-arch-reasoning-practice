# Practice — Building an Architecture Reasoning Agent

In this practice you will interview an engineering team lead to gather requirements, then build agents from scratch: an architecture reasoning orchestrator and an RFC writer subagent. The tools and data are provided — your job is to write the agent instructions.

This practice is AI tool agnostic: the examples use Claude Code, but any AI coding agent can follow it.

The target codebase is the **Conduit RealWorld** app (`conduit-realworld-example-app/`), a Medium-clone with a Node.js/Express backend, Sequelize + PostgreSQL, and a React/Vite frontend.

The team lead is **Alex Chen** (`team-lead/`), who requests real-time collaborative article editing (WebSockets + OT).

---

## Repository layout

```text
arch-reasoning-agent-practice/
├── conduit-realworld-example-app/         ← the real codebase under analysis
│   ├── backend/                           ← Express + Sequelize + PostgreSQL
│   └── frontend/                          ← React + Vite SPA
│
├── data/
│   ├── context/company.md             ← Conduit platform: business context, pain points, constraints
│   ├── adrs/
│   │   ├── ADR-001-database.md        ← minimal ADR (intentionally thin)
│   │   ├── ADR-002-api-design.md      ← well-structured ADR
│   │   └── ADR-003-deployment.md      ← outdated monolith ADR
│   └── diagrams/
│       └── current-architecture.mmd   ← current single-VPS topology (Mermaid)
│
├── skills/                            ← COMPLETE — do not modify
│   ├── list_adrs/list_adrs.py         ← lists all ADRs as JSON
│   ├── read_adr/read_adr.py           ← reads one ADR by ID
│   ├── write_adr/write_adr.py         ← validates + saves new ADR to output/adrs/
│   └── save_diagram/save_diagram.py   ← validates + saves Mermaid to output/diagrams/
│
├── output/
│   ├── adrs/                          ← agent writes new ADRs here
│   └── diagrams/                      ← agent writes new diagrams here
│
├── team-lead/
│   ├── AGENTS.md                      ← Alex Chen: real-time collaboration
│   └── CLAUDE.md                      ← symlink to AGENTS.md (Claude Code)
│
├── .claude/agents/
│   ├── team_lead.md                   ← Alex Chen subagent (used by main agent)
│   └── rfc_writer.md.template         ← Step 4: build the RFC writer subagent
│
├── .agents/skills/                    ← shared skills
├── .claude/skills                     ← symlink to .agents/skills (Claude Code)
│
├── AGENTS.md.template                 ← Step 3: build the architecture reasoning agent
└── README.md
```

---

## Step 0 — Setup

Verify the skills work:

```bash
python skills/list_adrs/list_adrs.py
python skills/read_adr/read_adr.py ADR-001
```

Read `data/context/company.md` to understand the scenario, then browse `conduit-realworld-example-app/backend/` to see the actual code the agent will reason about.

---

## Step 1 — Meet the team lead and gather requirements

The team lead chatbot is already built (`team-lead/AGENTS.md`) — you only need to talk to it. Open it as its own workspace:

```bash
cd team-lead
claude
```

Interview Alex to collect the critical information about the requirement: target scale, availability, pain points, and security/compliance. Start with *"Who are you?"* and keep asking until you have concrete, numeric answers. Then ask Alex to turn the conversation into a `requirements.md` file.

Budget about 10 minutes for the interview and 5 for the file. Post your requirements on the Miro board.

---

## Step 2 — Read and analyse the existing ADRs

Before building the agent, spend 10 minutes reading the three ADRs in `data/adrs/` manually.

- What was decided and when?
- Which ADR explicitly flags that real-time features need a different transport layer?
- What does ADR-003 warn about for multi-process WebSocket deployments?

This shapes the requirements section of your agent.

---

## Step 3 — Build the Architecture Reasoning Agent

This is the main agent. It reads ADRs, identifies gaps, proposes options, generates diagrams, and writes new ADRs.

1. Copy the template:

```bash
cp AGENTS.md.template AGENTS.md
ln -s AGENTS.md CLAUDE.md   # only needed for Claude Code
```

2. Fill in every `[TODO]`. Required sections:

| Section | What to write |
|---|---|
| **Your role** | One-sentence identity |
| **Purpose** | Full scope: what the agent reads, analyses, produces |
| **Trigger** | Exact phrases that start the workflow |
| **Workflow** | ≥ 10 numbered steps (see hints in template) |
| **Output format** | Gap analysis table + option structure with costs/risks/timelines |
| **Guardrails** | Must include the ADR write gate and diagram gate |
| **Failure handling** | What to do when each tool or subagent fails |

### Required guardrails

Your `AGENTS.md` **must** include both of these rules:

> `write_adr` must **not** be called unless the user's message contains **"write adr"**, **"save adr"**, or **"publish"**.

> `save_diagram` must **not** be called before the user has selected a specific option.

3. Run the agent:

```bash
claude          # from the arch-reasoning-agent-practice/ directory
```

Send: `analyse the architecture`

Confirm it:

- Reads `company.md` and all 3 ADRs
- Identifies at least 3 architectural gaps related to the real-time collaboration feature
- Proposes 2–3 options with cost estimates and timelines
- **Waits** — does not call `write_adr` or `save_diagram` yet

4. Drive it through the full flow:
   - Select an option → diagram should be saved to `output/diagrams/`
   - Say `write adr` → ADR should be saved to `output/adrs/`

---

## Step 4 — Add the RFC writer subagent

After the agent writes an ADR, it should produce a complete RFC document that combines everything: requirements, architecture, ADRs, diagram, and migration plan.

1. Copy the template:

```bash
cp .claude/agents/rfc_writer.md.template .claude/agents/rfc_writer.md
```

2. Fill in every `[TODO]`:

| Section | What to write |
|---|---|
| **Your role** | One-sentence identity |
| **Purpose** | What document it produces and who reads it |
| **RFC sections** | Ordered list of ≥ 8 sections the RFC must contain |
| **Output format** | How each section is structured |
| **Guardrails** | What the RFC writer must never do |

3. Update your `AGENTS.md` to invoke `rfc_writer` after the ADR is written. The subagent receives:
   - Full company context
   - All ADR content (existing + new)
   - The selected architecture option
   - Diagram path in `output/diagrams/`
   - Requirements summary from the team lead session

4. Re-run the full workflow and verify `output/rfc.md` is created.

---

## Setting up the Mermaid diagram plugin

The architecture agent can render and live-preview Mermaid diagrams in your browser using the **claude-mermaid** Claude Code plugin. This is optional but recommended — without it the agent can still write `.mmd` files, but you won't get live previews.

The plugin is hosted on GitHub and must be registered as a custom marketplace source before installation.

### 1. Register the marketplace source

Add the following to your **user-level** Claude Code settings (`~/.claude/settings.json`). Create the file if it doesn't exist; merge with your existing config if it does.

```json
{
  "extraKnownMarketplaces": {
    "claude-mermaid": {
      "source": {
        "source": "github",
        "repo": "veelenga/claude-mermaid"
      }
    }
  }
}
```

### 2. Install the plugin

Open Claude Code (any project) and run:

```text
/plugin install claude-mermaid
```

Claude Code will download the plugin from the GitHub repo and cache it locally. You will see a confirmation message when it is ready.

### 3. Enable the plugin

The install command enables the plugin automatically. You can verify it is active by checking that your `~/.claude/settings.json` now contains:

```json
"enabledPlugins": {
  "claude-mermaid@claude-mermaid": true
}
```

### 4. Verify it works

From this project's root directory, open Claude Code and ask:

```text
draw a simple mermaid flowchart with three boxes
```

A browser tab should open with a live-preview of the diagram. The tab auto-refreshes whenever the diagram is updated.

### Permissions

The `.claude/settings.json` in this repo already pre-approves the two mermaid tool calls (`mermaid_preview` and `mermaid_save`) so you will not be prompted to allow them during the exercise.

---

## Submission checklist

- [ ] Requirements gathered from the team lead and posted on the Miro board
- [ ] `AGENTS.md` exists — no `[TODO]` tokens remain
- [ ] ADR write gate present in `AGENTS.md`
- [ ] Diagram gate present in `AGENTS.md`
- [ ] Agent reads all 3 ADRs before proposing options
- [ ] Agent presents 2–3 options and **waits** before writing anything
- [ ] `output/diagrams/` contains a generated diagram
- [ ] `output/adrs/` contains a generated ADR
- [ ] `.claude/agents/rfc_writer.md` exists — no `[TODO]` tokens remain
- [ ] `output/rfc.md` exists after full workflow run

---

## Tips

- Read `data/context/company.md` carefully — your agent's gap analysis should map directly to the pain points described there, especially the single-VPS constraint that affects WebSocket scaling.
- Browse `conduit-realworld-example-app/backend/` — the agent should be able to reason about what the real code actually does, not just the company doc.
- The write gate is the most important guardrail. Test that the agent does **not** call `write_adr` when you say "looks good" or "I approve".
- If the agent skips a step, add more explicit ordering language to the workflow section ("do not proceed to step N until step N-1 is complete").
- Any AI coding agent works. The examples use Claude Code, but the templates are plain Markdown: save the same content under your tool's instruction file (for example `AGENTS.md`) and use its subagent mechanism for the team lead and RFC writer. For the team lead, open `team-lead/` as a separate workspace root.
