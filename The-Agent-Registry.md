# The agent registry

*Before you build a single agent, build the list of them.*

> **Last reviewed 2026-08. Confidence: high.** The field list and the
> API-key rule are concrete and checkable. The rule assumes a gateway
> exists, and the page says what happens when it does not.

<br>

---

<br>

## The failure it prevents

Six months into a programme, the question arrives from somewhere above:
**how many agents are running?**

<br>

Nobody knows. Not approximately, not within a factor of two. There is a
number in a slide from March, and a shared drive with some prototypes in it,
and a team that stood something up without telling anyone because nobody
said not to.

<br>

**This is [the second failure on the list of why programmes
stall](Why-Programs-Stall)**, and it is the cheapest one to have prevented.

<br>
<br>

## The rule

![A boundary drawn down the middle. On the left, agents with a registry entry receive an API key and are visible. On the right, agents without one are blocked by the gateway and are the shadow estate. The rule is no registry entry, no API key](images/concept-agent-registry-aria.svg)

<sub>The boundary is the gateway, not the spreadsheet. That is the whole difference between
a registry and an inventory.</sub>

> **No registry entry, no API key.**

<br>

That is the whole mechanism. The registry is not a spreadsheet somebody
maintains out of diligence. **It is enforced at the gateway**: an agent that
is not in it cannot make a request.

<br>

**A registry that is not enforced is an inventory, and an inventory decays
the day it is written.** The difference between the two is one integration.

<br>

**It costs almost nothing to create and it has to exist before the first
agent, not after the first audit.** Retrofitting a registry means going and
finding things, which is the expensive version of the same work.

<br>
<br>

## The minimum fields

Anything less than this and the registry cannot answer the questions it
exists for.

<br>

| Field | The question it answers |
|---|---|
| **Agent ID** | Unique and permanent, assigned at inception. Not the name, which changes |
| **Name and description** | What a human calls it |
| **Business owner** | **A person, contactable.** Not a team, not a distribution list |
| **Risk tier** | [1 to 4](Framework-Spine#risk-tiers), assigned by governance review rather than self-declared |
| **Date deployed** | How long it has been running unexamined |
| **Last risk review** | **The field with a date that goes stale.** A review date in the past is a finding a dashboard will never raise |
| **Data sources accessed** | What it reads |
| **External systems called** | What it can reach, which is the blast radius |
| **Sensitive-data classification** | Handles regulated data · handles masked data · handles neither |
| **Circuit breaker configuration** | The trigger conditions and who is contacted |
| **Golden dataset last updated** | Whether the thing testing it still resembles the work |
| **Next scheduled evaluation** | The second field that goes stale |
| **Status** | Active · shadow · suspended · retired |

<br>

**Three of these fields are dates, and they are the ones that make the
registry an instrument rather than a list.** A registry you can sort by
*last reviewed* tells you what to look at on Monday. One without dates tells
you what exists.

<br>
<br>

## Tools need one too, and for a sharper reason

An agent's registry entry says what it can reach. **The tool registry says
what those things do**, and it exists because of a gap most teams meet late.

<br>

**The API gap.** An agent given a raw API is given a surface designed for a
programmer who already knows the domain: dozens of endpoints, implicit
ordering, undocumented preconditions. Agents do not do well with that, and
the failure looks like reasoning failure when it is interface failure.

<br>

**The answer is task-centric wrappers.** Not *here are forty endpoints*, but
*here is "submit a claim", and it validates its own inputs*. The wrapper is
where validation lives, because validation in a prompt is a request and
validation in a wrapper is a rule.

<br>

**Which means every tool is a governed asset**, with an owner, a tier, and a
record of what it is allowed to do. A tool registry is not bureaucracy added
to a tool. It is the place the wrapper's contract is written down.

<br>
<br>

## What the registry gives you that nothing else does

<br>

**An answer to the shadow-AI question that is not a guess.** Run an amnesty
periodically: anything registered in the window is brought onto the paved
road with support, no consequences. After the window, the gateway is the
enforcement.

<br>

**A denominator.** Every programme metric that matters is a ratio, and
without a registry there is no bottom half. *How many agents have a golden
dataset* is unanswerable if you do not know how many agents there are.

<br>

**A list to sort by risk.** The first question in any incident is which
other agents look like this one. The registry answers it in seconds.

<br>

**A retirement path.** Agents that nobody uses keep costing money and
holding credentials. **Status: retired** is a field that only exists if
something made you look.

<br>
<br>

## What is not verified

**The field list is a minimum, not a standard.** It is drawn from working
practice and no claim is made that it is complete, or that organisations
using it have measurably fewer incidents.

<br>

**The API-key enforcement rule assumes a gateway exists.** In an environment
where teams can call model providers directly with their own credentials,
the registry is advisory and will decay. **Say so out loud rather than
pretending the rule holds.**

<br>

**The amnesty approach is a design, not a study.** It is reported to work
and it is the kind of claim that would need a before-and-after count to
establish.

<br>
<br>

<sub>The registry fields and the API-key rule are adapted from the AI CoE
and Agent Factory Playbook, based on The Augmented Enterprise
framework.</sub>

<sub><a href="Home">Back to Home</a> · <a
href="Governance-As-Code">Governance as code</a> · <a
href="Framework-Spine">The framework spine</a></sub>
