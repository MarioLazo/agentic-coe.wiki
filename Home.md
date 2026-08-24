# Agentic CoE

*The operating model, governance, and quality gates that move agents from
pilots to production.*

> **Last reviewed 2026-08. Confidence: high.** Every claim here is either a
> link to a shipped artifact or a statement about this repository, both of
> which you can check.

<br>

---

<br>

## Most enterprise AI programs do not fail on the technology

They fail because nothing around it is built to fund it, govern it, or scale
it.

<br>

Agents get deployed by whoever had budget.

Nobody can say how many are running.

The first real incident arrives before anyone has designed what happens
next.

<br>

That is not a model problem, an infrastructure problem, or a talent problem.

It is an **operating model** problem, and it is the one nobody assigns an
owner.

<br>
<br>

## The question that finds it early

> *"If this agent gives the right answer to the wrong question, how would
> you know?"*

<br>

Not rhetorical.

It needs a specific operational answer **before** architecture work begins.

The most dangerous response is a confident, fast one from a team that has
never considered it.

<br>
<br>

## Where the material comes from

**623+** case studies and production implementations reviewed.

**65+** practitioner interviews. CTOs, CIOs, VPs, data scientists, and the
people running these systems.

Direct enterprise delivery across healthcare, financial services, telecom
and complex operations.

<br>

The bias throughout is toward *how things fail and how you would know*,
rather than how to build them.

**Failure modes transfer. Success stories mostly do not.**

<br>
<br>

## The spine

![Seven stages listed in order with the question each answers: Select, Diagnose, Classify, Build, Ship, Operate, Scale. A dashed red line returns from Operate back to Diagnose, labelled as the loop most programmes never build](images/concept-spine-aria.svg)

<sub>One question per stage. One framework per question, and each has one job.
The dashed return is where the <a href="The-Three-Drifts">three drifts</a> live,
and it is the loop most programmes never build.</sub>

<br>

[**The full spine, with every framework's definition →**](Framework-Spine)

<br>
<br>

## The map

Seven groups. Each answers a different question, and they are meant to be
read in the order a programme actually meets them.

<br>

**Linked pages are live. Unlinked names are planned and honest about it**
rather than linked to nothing.

<br>

### Operating model
*What does this function do on a Tuesday?*

[The Agent Factory](The-Agent-Factory) · [The talent
stack](The-Talent-Stack) · [Why programs stall](Why-Programs-Stall)

<br>

### Frameworks
*What are the instruments, and what does each one decide?*

[The framework spine](Framework-Spine) · [Agent patterns](Agent-Patterns) ·
[The Seven-Layer Stack](The-Seven-Layer-Stack) · [Choosing what to
build](Choosing-What-To-Build)

<br>

### Governance and assurance
*What stops it, and what notices when it stops working?*

[The agent registry](The-Agent-Registry) · [The three
drifts](The-Three-Drifts) · [Governance as code](Governance-As-Code) ·
[Adaptation is change control](Adaptation-Is-Change-Control)

<br>

### Playbooks by phase
*What do we actually do, in what order?*

[The three proof gates](Three-Proof-Gates) · [The deployment
ladder](Deployment-Ladder) · [The first 90 days](First-90-Days) · [Migrating
an RPA estate](Migrating-An-RPA-Estate)

<br>

### Value and the CFO
*How is this funded, and how do we know it worked?*

[Value realisation](Value-And-The-CFO) · [Finding the
work](Finding-The-Work)

<br>

### People and trust
*Who runs it, and why will anyone use it?*

[NORTH and the trust ladder](NORTH-And-The-Trust-Ladder) · [The seniority
ladder](Seniority-Ladder) · [People, power and
politics](People-Power-And-Politics)

<br>

### Reference
*What do the words mean, and why should you believe any of it?*

[Reading list](Reading-List) · [Glossary](Glossary) · [The evidence
standard](The-Evidence-Standard)

<br>
<br>

## What is published and usable today

**Seven tools**, each one standing alone. You need none of the others to use
any of them.

<br>

Agent Card · Pre-Flight Checklist · BXT Scorecard · RAG Smell Test · Danger
Zones Checklist · MCP Catalog · Skills Catalog

<br>

[**What each one is for, and when to reach for it →**](Published-Tools)

<br>

Tools are published when they are finished and field-tested.

**Never as placeholders.**

<br>
<br>

## Unevenly deep, deliberately

**Grounding is the developed layer**: failure modes, chunking, hybrid
search, evaluation, cost engineering, platform guides. Six years of applied
work.

The other six layers of [the stack](The-Seven-Layer-Stack) are mapped but
thinner, and the pages say which.

<br>

Pages carry a last-reviewed date and a confidence score.

*Trust them accordingly.*

<br>
<br>

## The practitioner side

This answers *how does an organisation industrialise this.*

Two companion courses answer *how does a practitioner build one that
survives.*

<br>

[**From Vibe Coding to Agent
Engineering**](https://github.com/MarioLazo/vibe-coding-to-agent-engineering)
· *Part 1 · beta*

[**Agent Reliability
Engineering**](https://github.com/MarioLazo/agent-reliability) · *Part 2 ·
The 3pm Test*

<br>
<br>

<sub>By <a href="https://github.com/MarioLazo">Mario Lazo</a>. Co-author of
<i>AI Data Privacy and Protection</i>, Technics Publications, 2024.</sub>
