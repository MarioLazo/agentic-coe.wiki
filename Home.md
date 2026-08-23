# Agentic CoE

**The operating model, governance, and quality gates that move agents from pilots to production.**

---

## Most enterprise AI programs do not fail on the technology

They fail because nothing around the technology is built to fund it, govern
it, or scale it.

Agents get deployed by whoever had budget. Nobody can say how many are running.
And the first real incident arrives before anyone has designed what happens
next.

That is not a model problem, an infrastructure problem, or a talent problem. It
is an **operating model** problem, and it is the one nobody assigns an owner.

## The question that finds it early

> ### *"If this agent gives the right answer to the wrong question, how would you know?"*

Not rhetorical. It needs a specific operational answer **before** architecture
work begins.

The most dangerous response is a confident, fast one from a team that has never
considered it.

## Where the material comes from

- **623+ case studies and production implementations** reviewed
- **65+ practitioner interviews**: CTOs, CIOs, VPs, data scientists, and the people running these systems
- Direct enterprise delivery across healthcare, financial services, telecom and complex operations

The bias throughout is toward **how things fail and how you would know**, rather
than how to build them. Failure modes transfer better than success stories, and
far less gets written about them.

## The spine

```mermaid
flowchart TD
  S["<b>Select</b><br/>which use cases<br/>deserve funding?"] --> D["<b>Diagnose</b><br/>are we solving<br/>the right problem?"]
  D --> C["<b>Classify</b><br/>what are we<br/>actually building?"]
  C --> B["<b>Build</b><br/>how does it<br/>get assembled?"]
  B --> SH["<b>Ship</b><br/>is it ready?"]
  SH --> O["<b>Operate</b><br/>is it still<br/>working?"]
  O --> SC["<b>Scale</b><br/>where are we as<br/>an organisation?"]
  O -.->|"drift"| D
```

Nine frameworks, each with one job, sequenced by where they apply. The loop
back from **Operate** to **Diagnose** is the one most programs never build, and
it is where the Three Drifts live.

## What is published and usable today

| | |
|---|---|
| **[Agent Card](https://github.com/MarioLazo/agentic-coe/blob/main/tools/agent-card.md)** | One-page spec every production agent needs: owner, risk tier, autonomy, escalation, kill switch |
| **[Pre-Flight Checklist](https://github.com/MarioLazo/agentic-coe/blob/main/tools/pre-flight-checklist.md)** | Ten quality gates between "it works on my machine" and "it is live" |
| **[BXT Scorecard](https://github.com/MarioLazo/agentic-coe/blob/main/tools/bxt-scorecard.md)** | Scores use cases on Business value, eXecutability and Trust, so funding goes to what can actually ship |
| **[MCP Catalog](https://github.com/MarioLazo/agentic-coe/blob/main/tools/mcp-catalog.md)** | MCP servers organised by blast radius, with the governance each tier requires |
| **[Skills Catalog](https://github.com/MarioLazo/agentic-coe/blob/main/tools/skills-catalog.md)** | Agent skills across four harnesses: portability, context cost, and how to evaluate whether one helped |

Tools are published when they are finished and field-tested, **never as
placeholders.**

## Unevenly deep, deliberately

Grounding is the developed layer: failure modes, chunking, hybrid search,
evaluation, cost engineering, platform guides, built over six years of applied
work. The other six layers are mapped but thinner.

Pages carry a last-reviewed date and a confidence score. **Trust them
accordingly.**

---

<sub>The practitioner-side companion courses:
<a href="https://github.com/MarioLazo/vibe-coding-to-agent-engineering">From Vibe Coding to Agent Engineering</a> ·
<a href="https://github.com/MarioLazo/agent-reliability">Agent Reliability Engineering</a></sub>
