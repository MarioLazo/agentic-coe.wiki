# The framework spine

*One question per stage. One framework per question. Each has one job.*

They exist because something went wrong in a way the existing vocabulary
could not name.

<br>

---

<br>

## Sequenced by where they apply

![Seven stages listed in order with the question each answers: Select, Diagnose, Classify, Build, Ship, Operate, Scale. A dashed red line returns from Operate back to Diagnose, labelled as the loop most programmes never build](images/concept-spine-aria.svg)

<sub>The stages are the questions. The frameworks below exist to answer them, not the
other way round.</sub>

| Stage | The question | Framework | Defined |
|---|---|---|---|
| **Select** | Which use cases deserve funding? | **Opportunity Score** finds them → **BXT** ranks them | [Finding the work](Finding-The-Work) · [below](#bxt-and-the-three-proofs) |
| **Diagnose** | Are we solving the right problem? | **The Meaning Gap**: Run × Reason | [below](#the-meaning-gap) |
| **Classify** | What are we actually building? | **Application Modes** → **Agent Patterns** → **Risk Tiers** | [below](#two-frameworks-that-share-a-rung-ladder) · [Agent Patterns](Agent-Patterns) · [below](#risk-tiers), recorded in [the agent registry](The-Agent-Registry) |
| **Build** | How does it get assembled? | **The Seven-Layer Stack** | [The Seven-Layer Stack](The-Seven-Layer-Stack) |
| **Ship** | Is it ready? | **Three Proof Gates** → **Production Gate Question** → Pre-Flight Checklist → Agent Card, released by the **Deployment Ladder** | [Three proof gates](Three-Proof-Gates) · [below](#the-production-gate-question) · [Published tools](Published-Tools) · [Deployment ladder](Deployment-Ladder) |
| **Operate** | Is it still working? | **The Three Drifts** | [The Three Drifts](The-Three-Drifts) |
| **Scale** | Where are we as an organisation? | **Agent Factory Maturity Model** | [The Agent Factory](The-Agent-Factory) |
| *(throughout)* | What stops it going wrong? | **Guardrail Stack** · **Four Pillars** | [Governance as code](Governance-As-Code) |

<br>

**The page used to open by claiming nine frameworks.** It now names more
than nine, because five of them finally have definitions and two more were
always being used without being listed. **The count is retired rather than
corrected**: a number in a subtitle goes stale every time the work grows,
and this one already had.

<br>

**Every name in that table resolves.** That is a deliberate rule for this
page: a spine that names a framework and does not define it is an index of
things you are expected to already know, which is the opposite of the job.

<br>
<br>

## The companions

These sit beside the spine rather than on it. They answer questions that
recur at more than one stage.

<br>

| Framework | The question it answers | Defined |
|---|---|---|
| **Three Proofs** | What evidence do we bring? | [below](#bxt-and-the-three-proofs) |
| **Five Modes** | What is the human's job while it runs? | [below](#two-frameworks-that-share-a-rung-ladder) |
| **Seniority Ladder** | What kind of agent is this, and what governance does it need? | [The seniority ladder](Seniority-Ladder) |
| **Trust Ladder** | How far has this particular agent earned its way? | [NORTH and the trust ladder](NORTH-And-The-Trust-Ladder) |
| **The Dignity Clause** | What do the people whose work this touches keep? | [Value and the CFO](Value-And-The-CFO) |

<br>
<br>

## The Meaning Gap

The distance between what a system optimises and what the organisation
actually needs. Two axes:

- **Run**: can it execute reliably?
- **Reason**: is it reasoning about the right problem?

**Most organisations measure only Run.** The dangerous quadrant is **Precise
but Wrong**: high operational confidence in a system solving the wrong
problem.

*Presented at the Toronto Machine Learning Summit.*

> **Last reviewed 2026-08. Confidence: high for the definitions**, which are
> in current use and shipped in the tools. The relationships drawn between
> frameworks are the author's own reading.

<br>
<br>

## The Production Gate Question

> *"If this agent gives the right answer to the wrong question, how would
> you know?"*

It needs a specific operational answer before architecture work begins.

<br>
<br>

## Risk tiers

Four tiers, and they are already shipped: the [Agent
Card](https://github.com/MarioLazo/agentic-coe/blob/main/tools/agent-card.md)
records one per agent and the [MCP
Catalog](https://github.com/MarioLazo/agentic-coe/blob/main/tools/mcp-catalog.md)
organises servers by the same scale.

<br>

| Tier | What the agent or tool can reach | The governance question it forces |
|---|---|---|
| **1** | Read-only, public or non-sensitive | Can it be wrong in a way anyone would notice? |
| **2** | Internal write | Who reverses it, and how long does that take? |
| **3** | External or regulated | Which regulation applies, and who signed off that it does? |
| **4** | Irreversible or financial | What is the cap, and what happens when it is hit? |

<br>

**The tier is a property of the blast radius, not of the model.** A small
model with a payments tool is tier 4. A frontier model summarising a public
document is tier 1.

<br>

**Socially irreversible counts as irreversible.** A message that can
technically be deleted has still been read.

<br>
<br>

## BXT and the Three Proofs

**BXT** scores a candidate use case on three dimensions so funding goes to
what can actually ship: **B**usiness value, e**X**ecutability, **T**rust.
The [BXT
Scorecard](https://github.com/MarioLazo/agentic-coe/blob/main/tools/bxt-scorecard.md)
is the shipped instrument, and it is the artifact of record for what the
letters mean.

<br>

**Three Proofs** is what you bring to that scoring. Every initiative must
demonstrate three things:

<br>

| Proof | Answers | Failure mode when missing |
|---|---|---|
| **Technology** | Does it work? | Succeeds in POC, fails at scale or in integration |
| **Value** | Does it matter? | Works, but nobody uses it and no metric moves |
| **Competence** | Can *we* run it, and fix it when it breaks? | Delivers value until the first incident, then has no owner and no path back |

**Competence is the harder question and the one that predicts whether a
pilot survives.** A deployment can be entirely compliant and still fail it,
because nobody on the client side can operate or remediate it at 2am.

> **These are not the same as BXT, and were once described as if they
> were.** **BXT names the dimension. Three Proofs names the evidence you
> bring to it.** Trust is the outcome; Competence is what earns it. They are
> companions, not synonyms.

<br>
<br>

## Two frameworks that share a rung ladder

Until 2026-08-20 both were called "Four Modes," and the collision produced a
long-running fork.

**Application Modes** classifies what the *AI* does: **DOING** (task
automation), **DECIDING** (decision augmentation), **DESIGNING** (artifact
generation), **DIRECTING** (agent orchestration). Each carries a distinct
risk profile and governance requirement. This is what an Agent Card records.

**Five Modes** classifies what the *human* does as capability increases:
**Doing** → **Directing** → **Delegating** → **Designing** → **Defining**.
The human moves from doing the work, to specifying the steps, to specifying
the outcome, to setting the environment, to setting standards for work they
will never see.

**Use both.** One tells you what you are building. The other tells you what
your job is while it runs, and the asymmetry is the point: **autonomy
transfers down that ladder and responsibility does not.**

<br>

**A third ladder is not this one.** The [Seniority Ladder](Seniority-Ladder)
also has five levels and it is a different question again: not what the AI
does and not what the human does, but what *kind of system* this is and what
governance that kind requires. The levels are numbered and the modes are
not, which is deliberate.

<br>
<br>

## What is not verified

**The definitions are in current use. The relationships between them are
this page's own reading.** Which framework belongs at which stage, and how
the companions relate to the spine, is an argument rather than a finding.

<br>

**The four risk tiers are read off two shipped tools**, so they are
checkable. The governance question attached to each tier is a
recommendation.

<br>

**The framework count was retired rather than corrected.** If a later page
adds a framework and this table is not updated, that is a drift, and this
page is where it will show.

<br>
<br>

<sub><a href="Home">Back to Home</a> · <a href="Published-Tools">What is
published</a></sub>
