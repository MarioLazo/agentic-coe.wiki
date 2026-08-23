# Agentic CoE

*The operating model, governance, and quality gates that move agents from pilots to production.*

<br>

---

<br>

## Most enterprise AI programs do not fail on the technology

They fail because nothing around it is built to fund it, govern it, or scale
it.

<br>

Agents get deployed by whoever had budget.

Nobody can say how many are running.

The first real incident arrives before anyone has designed what happens next.

<br>

That is not a model problem, an infrastructure problem, or a talent problem.

It is an **operating model** problem, and it is the one nobody assigns an
owner.

<br>

---

<br>

## The question that finds it early

> *"If this agent gives the right answer to the wrong question, how would you know?"*

<br>

Not rhetorical.

It needs a specific operational answer **before** architecture work begins.

The most dangerous response is a confident, fast one from a team that has never
considered it.

<br>

---

<br>

## Where the material comes from

**623+** case studies and production implementations reviewed.

**65+** practitioner interviews. CTOs, CIOs, VPs, data scientists, and the
people running these systems.

Direct enterprise delivery across healthcare, financial services, telecom and
complex operations.

<br>

The bias throughout is toward *how things fail and how you would know*, rather
than how to build them.

**Failure modes transfer. Success stories mostly do not.**

<br>

---

<br>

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

<br>

Nine frameworks. Each has one job.

The dotted line back from **Operate** to **Diagnose** is the one most programs
never build. It is where the Three Drifts live.

<br>

[**The full spine →**](Framework-Spine)

<br>

---

<br>

## What is published and usable today

**1 · [Agent Card](https://github.com/MarioLazo/agentic-coe/blob/main/tools/agent-card.md)**
One page every production agent needs: owner, risk tier, autonomy, escalation,
kill switch.

**2 · [Pre-Flight Checklist](https://github.com/MarioLazo/agentic-coe/blob/main/tools/pre-flight-checklist.md)**
Ten gates between "it works on my machine" and "it is live."

**3 · [BXT Scorecard](https://github.com/MarioLazo/agentic-coe/blob/main/tools/bxt-scorecard.md)**
Scores use cases on Business value, eXecutability and Trust.

**4 · [MCP Catalog](https://github.com/MarioLazo/agentic-coe/blob/main/tools/mcp-catalog.md)**
MCP servers organised by blast radius, with the governance each tier requires.

**5 · [Skills Catalog](https://github.com/MarioLazo/agentic-coe/blob/main/tools/skills-catalog.md)**
Agent skills across four harnesses: portability, context cost, and how to
evaluate whether one helped.

<br>

Tools are published when they are finished and field-tested.

**Never as placeholders.**

<br>

---

<br>

## Unevenly deep, deliberately

Grounding is the developed layer: failure modes, chunking, hybrid search,
evaluation, cost engineering, platform guides. Six years of applied work.

The other six layers are mapped but thinner.

<br>

Pages carry a last-reviewed date and a confidence score.

*Trust them accordingly.*

<br>

---

<br>

## The practitioner side

This answers *how does an organisation industrialise this.*

Two companion courses answer *how does a practitioner build one that survives.*

<br>

[**From Vibe Coding to Agent Engineering**](https://github.com/MarioLazo/vibe-coding-to-agent-engineering) · *Part 1, free*

[**Agent Reliability Engineering**](https://github.com/MarioLazo/agent-reliability) · *Part 2, The 3pm Test*

<br>

---

<br>

<sub>By <a href="https://github.com/MarioLazo">Mario Lazo</a>. Co-author of
<i>AI Data Privacy and Protection</i>, Technics Publications, 2024.</sub>
