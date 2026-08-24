# The three proof gates

*Programmes die in one of two places: before they start, or after the
pilot.*

> **Last reviewed 2026-08. Confidence: high.** The gate structure has been
> run repeatedly. Every duration and threshold is a calibratable range
> rather than a finding.

<br>

---

<br>

## Death by committee, death by scale

**Before they start:** the business case circulates for five months,
acquires seven reviewers, and quietly stops moving. Nobody killed it. It
just never got a decision.

<br>

**After the pilot:** the demo worked, everyone applauded, and then it met
real volume, real data, real users, and a cost line nobody modelled.

<br>

**The gates exist to make both of those into decisions rather than
outcomes.** Each one is a deliberate checkpoint with an entry cost, an exit
criterion, and a named person who can say no.

<br>

**[The framework spine](Framework-Spine#bxt-and-the-three-proofs) names the
three proofs as dimensions. This page is the gates.** Same framework, two
altitudes: the spine says what evidence you need, this says how you actually
get it and in what order.

<br>
<br>

## Gate 1 · Proof of Value

> **Does this matter?**

**Roughly two to four weeks. Minimal investment.** No code.

<br>

The goal is to establish that the business problem is real, measurable, and
worth solving this way. Most of what kills a programme at month nine was
knowable in this fortnight.

<br>

**The checklist:**

- A **named executive sponsor who owns the KPI** this affects. Not informed. Accountable
- A **baseline measured**, not remembered. Current handling time, error rate, cycle time
- An [opportunity score](Finding-The-Work) above the threshold
- **Regulatory and security review initiated**, not deferred
- **Data access confirmed** in the environment the pilot will actually use
- A **failure mode defined**: what does "this failed" look like, and who decides to stop
- A **conservative** value model. Assume well under the projected saving in year one
- A **[dignity clause](Value-And-The-CFO) review**: what happens to the people whose work this affects, with the reskilling path defined before kickoff

<br>

**Exit:** proceed if the case is approved at director level or above, data
access is confirmed, and the failure mode is agreed. Otherwise park it or
kill it. **Do not proceed to build with an open item on this list.**

<br>

**The item everyone skips is data access**, and it is the one that ends
programmes. If you hit a wall there, **that wall is your real first
project**, not the agent.

<br>
<br>

## Gate 2 · Proof of Competence

> **Can we build it?**

**Roughly four to eight weeks.** One or two developers, a product owner, a
domain expert.

<br>

**A working prototype against real data in a sandbox. Not a demo.** The
distinction is that a demo is chosen and a prototype is sampled.

<br>

**The checklist:**

- Processes **real, de-identified data**, not synthetic inputs
- A **golden dataset built by the domain expert, not the developer.** Around a hundred cases
- **Accuracy and hallucination rate measured** against that dataset
- Integration tested against the **actual target system**, not a mock
- Sensitive-data handling reviewed by the compliance function
- The business metric moved in a controlled test, not just the technical one
- **At least one failure mode triggered deliberately** and handled gracefully
- User acceptance with an **actual operator**, not the project team

<br>

**Exit:** proceed if accuracy clears the threshold you set in advance,
integration is stable, users accept it, and compliance has signed.
**Redesign** if accuracy is short or integration is unstable. **Kill** if
the problem turns out not to be solvable with the data that exists.

<br>

**The golden-dataset rule is the load-bearing line in this gate.** A test
set written by the people who built the system tests whether the system does
what it does. Written by the domain expert, it tests whether the system does
what the work needs.

<br>
<br>

## Gate 3 · Proof of Technology

> **Can we run it safely, at scale?**

**Roughly six to twelve weeks.** Full team: engineering, operations, change
management, security.

<br>

**The checklist:**

- **Shadow mode deployed**: runs in parallel, outputs compared, nothing acted on
- **Observability live**: latency, error rate, hallucination rate, cost per transaction
- **[Circuit breaker](Governance-As-Code) defined**: automatic suspension on a threshold breach
- **Change communication sent.** The affected teams know what is changing and why, before it changes
- **Escalation path documented**: when it fails, who is alerted, how fast
- Shadow results reviewed **before any production traffic**
- **Canary release to a small share of volume** before full rollout
- **Rollback plan tested**, not just written

<br>

### The experiment template

Every gate-3 submission states a hypothesis you could be wrong about.

<br>

> **Hypothesis.** If we run this agent in shadow mode, it will match human
> accuracy within a stated tolerance, on a stated input type, within a
> stated window.
>
> **Test.** Run it in parallel with named human operators, on a defined
> volume.
>
> **Metric.** The acceptance rate, the handling time, the downstream
> rejection rate.
>
> **Learning.** Within tolerance, proceed to canary. Outside it, identify
> the specific failure pattern and redesign. **Not "try harder."**

<br>

**The tolerance and the window are set before the run.** A tolerance chosen
after seeing the result is not a test, it is a description.

<br>
<br>

## The pre-mortem: four ways this fails

Run with the full team **before** the gate-3 submission, not after the
incident.

<br>

### 1 · The data problem

The sandbox data was clean. Production data is not. Extraction failure rates
on real documents run far above the estimate, and accuracy collapses on
inputs nobody sampled.

**Mitigation:** shadow mode before any production volume, and
source-specific validation rules built before go-live.

<br>

### 2 · The people problem

The team sees the agent as a threat. They stop supplying complete inputs.
**Accuracy drops, not because the agent broke, but because humans are
withholding context.**

**Mitigation:** the dignity clause, in effect and communicated **before**
shadow mode. Bring the domain leads into building the golden dataset so the
agent is visibly theirs.

<br>

**This is the failure that looks exactly like a model problem in the logs**,
and the one a technical post-mortem will never find.

<br>

### 3 · The silent-failure problem

An upstream system changes its interface. **The agent breaks with no error**
and simply starts being wrong. Nobody notices for weeks. The downstream
metric moves, then the exposure follows.

**Mitigation:** continuous observability on the **business** outcome, not
just the technical one, plus a circuit breaker on the downstream rejection
rate.

<br>

### 4 · The cost problem

It works. It scales. Inference cost was underestimated by a large multiple,
and the programme is cancelled six months after go-live by someone who never
saw a unit-economics number.

**Mitigation:** a token budget from day one, cost per transaction reported
**alongside** productivity in every update, and unit economics approved by
finance before this gate closes.

<br>

**All four are organisational failures wearing technical clothes**, and all
four are cheaper to prevent than to diagnose.

<br>
<br>

## What is not verified

**The durations are the source's ranges and they are calibratable.**
Two-to-four, four-to-eight, six-to-twelve weeks are starting shapes. A gate
that always takes the maximum is telling you something about scope, not
about the gate.

<br>

**The hundred-case golden dataset is a convention, not a statistical
claim.** The right number depends on how varied the work is. The rule that
survives is who builds it.

<br>

**The four failure modes are drawn from practice and are stated as recurring
patterns**, not as a ranked or measured list. No claim is made about their
relative frequency.

<br>

**Every threshold on this page is deliberately unstated.** Accuracy bars,
tolerance bands and canary percentages depend on volume and risk tier. Set
them locally, before the run.

<br>
<br>

<sub>Adapted from the AI CoE and Agent Factory Playbook, based on The
Augmented Enterprise framework. The gate structure and the pre-mortem are
the author's own; vertical specifics have been generalised.</sub>

<sub><a href="Home">Back to Home</a> · <a href="Deployment-Ladder">The
deployment ladder</a> · <a href="Framework-Spine">The framework
spine</a></sub>
