# Human-Directed AI Reasoning Systems | Deterministic Guardrails for Consequential Judgment

*How I use AI to make executive and GTM reasoning more actionable and harder to fool, using evidence to establish what warrants the next move.*

**For GTM executives and commercial partners**

[Start with the GTM Executive Overview](docs/gtm-executive-overview.md).

## In 60 Seconds

I am an enterprise GTM executive who uses AI as a reasoning and decision-support tool, not as a substitute for my judgment.

The problem that started this work was simple.

**AI is very good at producing answers quickly. It is not automatically good at knowing when an answer should be trusted.**

In consequential work, the larger risk is not bad writing. It is bad diagnosis and, sometimes, a strategically bad intervention built on a correct diagnosis.

AI can accept the premise too easily, overweight a vivid observation, collapse inference into fact, settle on the first plausible causal explanation, or make a weak intervention sound more convincing than the evidence deserves.

I started building systems to slow the wrong jump, not the whole reasoning process. The goal is to add friction when the evidence does not yet support the conclusion and move faster once it does.

**I am not trying to make AI produce any answer, let alone a different one. I am trying to make it earn the answer before I trust it.**

When I publish or deliver an artifact, I remain accountable for the diagnosis, recommendations, conclusions, and judgment I stand behind. AI participates in the reasoning and helps me process more evidence, challenge assumptions, test alternative explanations, and turn the work into a usable artifact. I do not ask AI what is wrong, accept its answer, and put my name on it.

In GTM work, the GTM Diagnostic Framework governs the commercial diagnosis. Full Stack pressure-tests the reasoning, challenges assumptions, and tries to break the conclusion before I rely on it. I decide what matters, what I believe is supported, what remains uncertain, and what action I am willing to stand behind.

Full Stack and the GTM Diagnostic Framework provide deterministic guardrails for probabilistic AI reasoning. They define what the model must examine before I trust its conclusions, without predetermining the answer.

The governing idea remains simple.

> **Better decisions come from better diagnosis.**

The current body of work includes **Full Stack v5.1**, the **GTM Diagnostic Framework v9**, structured evaluation work, reconstructed test cases, and research and calibration threads that remain deliberately unfinished. The Full Stack v5.1 Evaluation Plan now defines the specific evaluation path for Compressed Diagnosis and current execution-regression checks, while the existing v5 plan remains scoped to v5 capabilities.

This is not a software codebase or a prompt library.

It is a public record of how reasoning systems are built, challenged, revised, tested, and sometimes left unchanged when the evidence does not justify a modification.

## The Core Reasoning System

**Full Stack v5.1 is a reasoning system designed to make the path from evidence to judgment more disciplined.**

It is one implementation of a broader concept I call a **logic lens**.

A prompt is an instruction surface. A logic lens is a reusable reasoning discipline that can be invoked through that surface.

A prompt can contain or invoke a logic lens. Detailed instructions alone do not make it one.

**A logic lens can be specialized without being industry-specific.**

Full Stack v5.1 provides broad reasoning discipline. The GTM Diagnostic Framework v9 is a separate system specialized around a **horizontal operating domain**. Go-to-market exists across industries, so the framework is organized around commercial decisions rather than one industry vertical.

GTM's specialization is in the reasoning, not just the subject matter. It makes the dependencies inside a revenue system explicit and requires the diagnosis to change when those dependencies change. Industry requirements and company-specific evidence still shape how that reasoning is applied without automatically requiring a separate lens.

These are related systems, not a mandatory stack of layers. [How a Logic Lens Can Be Specialized](docs/what-is-a-logic-lens.md#how-a-logic-lens-can-be-specialized) explains the distinction.

When I use Full Stack with AI, it functions as a **human-directed reasoning harness applied at inference time**. It guides how an existing model's available capability is used on the task without retraining the model or changing its weights.

The objective is more defensible judgment, not lower inference cost. The harness changes what must be inspected, challenged, distinguished, and pressure-tested before I trust the conclusion or act on it.

The human retains responsibility for the judgment.

Full Stack v5 crossed the version threshold by adding Strategic Adjudication to the architecture developed through v4.

> **A correct diagnosis is necessary for a good decision. It does not make every diagnosed problem worth solving.**

Full Stack v5.1 preserves that reasoning spine and adds Compressed Diagnosis.

> **Experience can compress diagnosis without bypassing it.**

v5 exists because diagnosis and strategic action needed to be separated. v5.1 exists because repeated prior evidence can sometimes justify reducing additional diagnostic expansion without skipping diagnosis.

Current v5.1 also treats Full Stack invocation itself as the escalation. Ordinary invocation uses Deep Path and maximum Full Stack execution. Fast Path and Standard Path remain defined but dormant unless future canonical guidance reactivates them.

Maximum execution means the complete architecture is considered at the deepest available reasoning level. It does not mean endless evidence collection. The system continues while another increment of reasoning or evidence can materially improve the judgment and stops when that marginal value is no longer material.

## What the Harness Does

At the public level, the reasoning architecture can be understood as connected functions rather than a rigid checklist.

```mermaid
flowchart LR
    A[Evidence] --> B[Challenge]
    B --> C[Diagnosis]
    C --> D[Prognosis]
    D --> E[Strategic Adjudication]
    E --> F[Action or Non-Action]
    F --> G[Pressure Test and Confidence]
    G --> H[Output or Decision]
    H -. material new evidence .-> A
```

**Evidence** establishes what is actually known and keeps evidence separate from interpretation.

**Challenge** keeps credible competing explanations open before accepting the first plausible story.

**Diagnosis** looks beyond the visible symptom toward the condition materially governing the outcome.

**Prognosis** plays the condition forward and distinguishes the likely consequences of doing nothing, changing the wrong thing, or changing the governing condition.

**Strategic Adjudication** asks whether action is strategically warranted even when the diagnosis is correct. This includes credible irreversible downside and whether solving the problem is worth the scarce resources required.

**Pressure Test and Confidence** asks whether the reasoning survives missing evidence, competing explanations, operating reality, likely failure, and material uncertainty.

### Self-Audit as a Reasoning Control

A model can be asked to reconsider an answer. That capability is useful, but it is not the same thing as a governed review process.

Inside this work, self-audit has a defined role. In Full Stack, it operates as a pre-release control after the substantive reasoning and draft pressure testing are settled. When invoked on its own, it reviews the artifact that already exists and revises it when a material weakness is found.

> **Same audit kernel, different upstream state.**

Here, *audit kernel* is conceptual shorthand for the shared core audit discipline. It is not a claim about hidden model internals.

The distinction matters. Embedded self-audit inherits the reasoning state produced by Full Stack. Standalone self-audit inherits whatever reasoning produced the current artifact. It can improve an ordinary answer without retroactively making that answer a Full Stack execution.

Self-audit is also separate from the Confidence Self Audit. Self-audit challenges the artifact and can change it. Confidence Self Audit exposes how much trust the reasoning deserves and where material uncertainty remains.

[Self-Audit as a Reasoning Control](architecture/self-audit-as-a-reasoning-control.md) explains the control model and its known execution and review-independence limits.

v5.1 retains the current v5 refinements inside these functions rather than turning them into additional peer stages. Compressed Diagnosis is the additive v5.1 capability.

Context Intake Discipline separates the primary source from supplied comments, related artifacts, operating experience, and user-preferred interpretations before reasoning begins. Agreement with a user angle does not make that angle mandatory in the final output.

Current v5 evidence and operating refinements also make temporal relevance, source independence, reconsideration boundaries, measurement burden, and transition effects more explicit inside the existing reasoning functions. These remain nested refinements rather than new peer capabilities.

Behavioral Inference Discipline operates primarily through Human Pattern 1. It makes one recurring problem more explicit. Behavior can matter to a diagnosis even when motive cannot be directly observed. The framework now separates observed behavior, stated accounts, inferred drivers, and structural or systemic explanations, then spends additional behavioral reasoning only when the ambiguity could materially change the decision.

> **Behavioral uncertainty does not automatically require decision uncertainty.**

The detailed implementation remains private.

## Reality Closes the Loop

Full Stack is not intended to produce an answer and then protect it.

When a recommendation, hypothesis, intervention, or deliberate non-intervention encounters the real world, a material response or outcome can become new evidence.

The system then has to reconsider what it previously believed.

A positive outcome can strengthen confidence without automatically proving causality.

A negative outcome can weaken confidence without automatically proving the original diagnosis was wrong.

> **Reality must retain the right to change the model.**

Decision Trace Integrity adds a complementary discipline.

> **Reality should be able to change the model without rewriting what the model believed before reality arrived.**

## GTM Diagnostic Framework v9

GTM Diagnostic Framework v9 is a separate applied system for diagnosing governing commercial constraints and installing operating discipline.

v8 established the governing constraint as the intellectual center of the GTM framework.

v9 keeps that center and adds one explicit operating reality.

> **The governing constraint can move.**

Removing one dependency can expose another. A technical proof can remove product risk while making procurement or commercial duration the next binding constraint. A change in timing can alter negotiating leverage. A commercial concession can change buyer behavior. A leadership decision can change manager behavior, which changes seller behavior and ultimately the customer experience.

v9 therefore reasons more explicitly about

- connected variables around the governing constraint
- reinforcing loops that recreate the condition
- constraint migration when another dependency becomes binding
- evidence re-entry when material facts change
- a conditional Strategic Action Gate when a correct diagnosis does not automatically justify intervention
- commercial system coherence across messaging, discovery, qualification, CRM, forecasting, inspection, coaching, and enablement
- field enablement translation so seller-facing guidance is inspected as a connected field experience rather than a collection of isolated assets
- management activity versus management discipline so intervention volume is not mistaken for a coherent management system
- operating continuity across commercial records, field guidance, handoffs, and changes in buying state
- opportunity availability relative to commercial capacity when scarcity or overload changes decision thresholds
- diagnostic evidence sufficiency when the expected value of more evidence no longer justifies commercial delay
- early momentum intervention when a bounded and reversible action has standalone value and may create operating runway without compromising the broader diagnosis
- executive commitment and mandate alignment so material growth commitments are tested against supportable capability and the authority and evaluation conditions required to execute the plan
- transfer learning across contexts so reusable reasoning can move forward without forcing a prior implementation onto the next diagnosis
- operating design derivation integrity so reusable guidance is selectively adapted to a company's operating reality instead of being mistaken for an installed system
- anchoring resistance when a strong preferred explanation exists before evidence review
- evidence dependency when apparent agreement may trace back to the same underlying source
- more disciplined behavioral attribution when human explanations materially affect causal diagnosis
- reconsideration boundaries that make explicit when a prior diagnosis or action decision should be reopened

These are bounded v9 reasoning refinements rather than new peer lenses.

The six-lens GTM architecture remains intact.

The framework is still diagnostic rather than a generic sales methodology.

The private implementation is substantially deeper than the public architecture.

## A GTM Example of Connected Reasoning

Experienced sellers and leaders often know many of the individual commercial truths already.

They may know that buyer evidence matters more than seller activity, that procurement and economic buyers can have different incentives, that timing changes negotiating leverage, that multi-year commitments protect seller economics, that buyers may value optionality, and that technical validation does not guarantee commercial progression.

The framework's value does not depend on claiming each observation is novel.

Its value is in preserving the dependencies among them.

A change in one variable can change the meaning of another.

**Price affects timing. Timing affects procurement leverage. Procurement incentives affect the credibility of a compelling event. Duration affects seller economics. Duration can also affect buyer risk. Buyer risk can change the commercial structure that is likely to work. All of those variables can affect forecast confidence.**

That produces one of the central v9 ideas.

> **The individual truths may be familiar. The advantage comes from preserving the dependencies between them so the diagnosis changes when the evidence changes.**

The framework does not replace experienced judgment.

It makes experienced judgment easier to retrieve, connect, inspect, challenge, and update.

## Career Reasoning System

The Career Reasoning System is another applied reasoning environment in this body of work. Career Apply governs role-specific application reasoning. Career Interview governs interview reasoning and live preparation.

A [separate Career & Role Success master](architecture/career-reasoning-system.md#a-related-career-and-role-success-master) supports employer, candidate and employee work as a private operating reference, not as another Logic Lens.

Career Apply and Career Interview share a representation of the role while remaining independently governed. Application reasoning can carry forward, but new employer evidence can change the opportunity interpretation. Reaching an interview does not prove the original model was correct, and truthful candidate claims must remain coherent as positioning changes.

The application lens has undergone structured scenario testing. The interview lens has passed design and desk-based navigation tests, with live usability and measured retrieval evaluation still open. The overall system is not formally validated.

## Current Status of the Body of Work

| System or layer | Role | Current status |
| --- | --- | --- |
| **Logic Lens** | Concept for designing reasoning discipline around a decision environment, which need not follow industry boundaries | Concept used across the current body of work |
| **Full Stack v5.1** | Core reasoning harness for diagnosis and strategic decision support | Current canonical framework. Compressed Diagnosis requires v5.1-specific evaluation |
| **Full Stack v5** | Prior Full Stack version that introduced Strategic Adjudication and accumulated the current v5 refinements | Historical architecture preserved with its own evidence boundary |
| **Full Stack v4** | Prior major version that made the diagnostic architecture and recursive evidence loop explicit | Historical canonical version preserved for evidence and version history |
| **GTM Diagnostic Framework v9** | Horizontal operating-domain reasoning system for diagnosing commercial constraints and designing operating interventions | Current canonical GTM architecture. Field-test, not formally validated |
| **GTM Diagnostic Framework v8** | Prior GTM version that established the governing constraint as the intellectual center | Historical prior version preserved in the public evidence trail |
| **Career Reasoning System** | Two specialized candidate-side reasoning lenses with shared role-representation infrastructure | Current architecture. Application scenario testing and interview design and desk tests. Live interview usability and measured retrieval validation remain open. Not formally validated |
| **Full Stack v5.1 Evaluation Plan** | Public plan for testing Compressed Diagnosis and current v5.1 execution behavior without relabeling earlier evidence | Work in progress |
| **Full Stack v5 Evaluation Plan** | Public plan for testing Strategic Adjudication and v5 refinements | Preserved v5-specific evaluation work. Not validation of Compressed Diagnosis |
| **Behavioral Inference Engine** | Research direction for how behavioral hypotheses should persist and revise across time. Several bounded disciplines now inform Full Stack v5.1 | Work in progress |

These are related pieces of the same body of work, but they do not all have the same maturity, evidence base, or purpose.

## Why GitHub

GitHub is not the work.

The work is the reasoning systems and the discipline around how they are applied, tested, and revised.

I use GitHub because the development history matters.

A finished framework can hide the failures, contradictions, rejected ideas, and evidence that produced it. GitHub makes it possible to inspect how the work changes over time, what failure modes caused revisions, what evidence supports a change, what remains unresolved, and when an observation is deliberately held as a hypothesis rather than promoted into the framework.

> **The work is the reasoning systems and the discipline around them. GitHub is the evidence trail.**

## If You Have Five Minutes

Start with two short stops.

1. Read [The Core Reasoning System](#the-core-reasoning-system) for the governing idea and why a correct diagnosis does not automatically justify action.
2. Open [Reconstructed Evaluation Case 01](examples/reconstructed-example-01.md#decision-question). Read the decision question, then [What Materially Changed](examples/reconstructed-example-01.md#what-materially-changed) to see how the reasoning changes a pipeline decision. This is an illustrative v4 comparison, not formal validation.

For a related applied operating project, see [Related Applied Project](#related-applied-project).

**Optional deeper inspection**

The current public architectures are [Full Stack v5.1](architecture/full-stack-v5.1-public-architecture.md) and [GTM Diagnostic Framework v9](architecture/gtm-diagnostic-framework-v9-public-architecture.md). [Human Pattern 1](architecture/human-pattern-1.md) shows how the current Full Stack architecture handles human behavior, structural pressure, and motive uncertainty. [Full Stack Evolution](architecture/evolution.md) and [GTM Framework Evolution](architecture/gtm-evolution.md) explain why the systems changed.

The [Full Stack v5.1 Evaluation Plan](evaluation/full-stack-v5.1-evaluation-plan.md) defines the current evaluation work for Compressed Diagnosis. The historical [Full Stack v5 Evaluation Plan](evaluation/full-stack-v5-evaluation-plan.md) remains scoped to v5 capabilities. The [GTM Calibration Log](architecture/gtm-calibration-log.md) records working observations alongside approved refinements. The repository map below retains the historical architectures.

## How the Work Is Developed

This body of work did not begin as an attempt to design a complete AI reasoning architecture.

It developed through repeated use of AI on real GTM, leadership, communication, executive, and operating problems.

Most of that work starts with a practical objective. I may use AI, one of the reasoning systems, or both. The purpose is to solve the problem in front of me, not to create another framework experiment.

The work usually stays inside its original context because that context matters. Sometimes, though, the work produces an observation worth preserving. It may expose a reasoning failure, a distinction that appears reusable, an assumption that does not survive evidence, or a case where an existing system materially changes the result.

When that happens, I preserve the observation and move it into a separate development environment.

That separation matters.

The original work remains accountable to its original purpose. The observation can then be challenged independently without turning every live problem into framework development.

```mermaid
flowchart TD
    A[Real Work] --> B[Human-Directed AI Use]
    B --> C[Observation or New Evidence]
    C --> D[Preserve Context]
    D --> E[Separate Challenge and Classification]
    E --> F[No Carry-Forward]
    E --> G[Preserve or Test Further]
    E --> H[Proposed Framework Change]
    F --> I[Future Work]
    G --> I
    H --> I
    I --> A
```

I remain responsible for what crosses that boundary.

AI can challenge an observation. A framework can expose a weakness in the reasoning. Neither decides on its own what becomes durable knowledge.

Most observations should not change a framework.

They may remain local, become useful evidence, or disappear under pressure testing. Framework evolution is an occasional downstream consequence of the process, not its purpose.

One operating principle has become increasingly important.

> **Context stays local. Learning moves upstream. Canonical knowledge is earned.**

The repository is not intended as a collection of AI use cases.

The cases and evidence trail show how human-directed reasoning systems encounter real work, how observations are challenged, and why the systems sometimes change and sometimes deliberately remain unchanged.

## What Makes the Work Inspectable

The repository is designed to show more than finished artifacts.

It preserves

- the architecture behind the reasoning systems
- the evolution history behind material changes
- reconstructed examples where the reasoning improves and where it does not
- evaluation methods
- current limits
- negative evidence
- calibration observations that have not earned framework status

A framework should not become more credible merely because every example appears to prove it works.

The same discipline applies to framework development.

A useful observation can be recorded without becoming architecture.

A proposed change can remain separate until there is enough evidence to justify promotion.

Version history is intended to show meaningful intellectual evolution rather than cosmetic editing.

## Evaluation and Limits

The current work can show observed failure modes, framework revisions, later retesting, structured reconstructed comparisons, live calibration, and changes in how the systems approach diagnosis and decision support.

That is meaningful evidence.

It is not yet a formal benchmark demonstrating that the architectures consistently improve reasoning quality across domains.

The [Independent Review Protocol v1](evaluation/independent-review-protocol.md) defines the external review process for the frozen v4 reconstructed cases.

The [Full Stack v5.1 Evaluation Plan](evaluation/full-stack-v5.1-evaluation-plan.md) defines the current evaluation plan for Compressed Diagnosis. The historical [Full Stack v5 Evaluation Plan](evaluation/full-stack-v5-evaluation-plan.md) defines prospective tests of the preserved v5 architecture. Earlier results retain their original source attribution and do not silently validate Compressed Diagnosis.

The [GTM Diagnostic Reasoning](applications/gtm-diagnostic-reasoning.md), [GTM Diagnostic Framework v9 Public Architecture](architecture/gtm-diagnostic-framework-v9-public-architecture.md), and [GTM Framework Evolution](architecture/gtm-evolution.md) are derived from the private GTM Diagnostic Framework v9.

GTM v9 is canonical in the sense that it is the current operating architecture. It remains a field-test framework rather than a formally validated methodology.

Several commercial observations inside the private framework remain explicitly classified as field hypotheses rather than universal truths.

The [Behavioral Inference Engine](research/behavioral-inference-engine.md) remains a separate work-in-progress research direction.

## Related Applied Project

[From Poor-Quality Images to a Governed Data System](https://github.com/sschoenfeld-scotty/poorquality-image-data-case-study) is a related applied AI operating project. It demonstrates the broader operating philosophy through human-directed orchestration and evidence discipline in a persistent workflow. It also shows how execution failures shaped control design and moved human judgment into the operating system around the workflow.

The case remains in its own repository. It is not direct validation of Full Stack v5.1 or GTM Diagnostic Framework v9, and it does not establish that a particular framework version was used.

## Repository Map

### Core reasoning system

- [Building Friction Into AI](docs/building-friction-into-ai.md) explains why the work started and how the reasoning system evolved.
- [What I Mean by a Logic Lens](docs/what-is-a-logic-lens.md) gives a plain-English explanation of the core concept.
- [Full Stack v5.1 Public Architecture](architecture/full-stack-v5.1-public-architecture.md) documents the high-level architecture behind the current reasoning harness.
- [Instruction Architecture](architecture/instruction-architecture.md) explains operating responsibilities around the reasoning systems and the limits of source authority and portability.
- [Self-Audit as a Reasoning Control](architecture/self-audit-as-a-reasoning-control.md) explains how model self-critique becomes a defined control, why embedded and standalone self-audit are not equivalent executions, and where execution fidelity and review independence create limits.
- [Full Stack v5 Public Architecture](architecture/full-stack-v5-public-architecture.md) preserves the prior Full Stack version and its evidence boundary.
- [Human Pattern 1](architecture/human-pattern-1.md) documents the public behavioral-reasoning architecture inside Full Stack v5.1 without exposing the complete operating implementation.
- [Full Stack v4 Public Architecture](architecture/full-stack-v4-public-architecture.md) preserves the prior major version.
- [Evolution of the Reasoning System](architecture/evolution.md) records the design decisions that materially changed Full Stack.

### GTM application

- [GTM Diagnostic Framework v9 Public Architecture](architecture/gtm-diagnostic-framework-v9-public-architecture.md) is the compressed public architecture of the current private GTM v9 framework.
- [GTM Diagnostic Framework v8 Public Architecture](architecture/gtm-diagnostic-framework-v8-public-architecture.md) preserves the prior GTM architecture as historical evidence.
- [GTM Diagnostic Reasoning](applications/gtm-diagnostic-reasoning.md) shows how commercial diagnosis guides practical decisions, including [the role of private operating references](applications/gtm-diagnostic-reasoning.md#reusable-operating-references).
- [From AI Reasoning Architecture to Frontline GTM Execution](applications/ai-assisted-opportunity-planning.md) shows how I built a guided opportunity review so reps could use AI without writing their own prompts.
- [GTM Framework Evolution](architecture/gtm-evolution.md) documents the material changes from v7 through v9.
- [GTM Calibration Log](architecture/gtm-calibration-log.md) preserves working observations without silently changing the framework.

### Career application and interview

- [Career Reasoning System](architecture/career-reasoning-system.md) explains the connected application and interview architecture, its shared role representation, and current evidence limits.

### Evaluation

- [Full Stack v5.1 Evaluation Plan](evaluation/full-stack-v5.1-evaluation-plan.md)
- [Full Stack v5 Evaluation Plan](evaluation/full-stack-v5-evaluation-plan.md)
- [External Evidence Fixtures 01](evaluation/external-evidence-fixtures-01.md)
- [Evaluation Approach](evaluation/evaluation-approach.md)
- [Independent Review Protocol v1](evaluation/independent-review-protocol.md)
- [Reconstructed Evaluation Case 01](examples/reconstructed-example-01.md)
- [Reconstructed Evaluation Case 02](examples/reconstructed-example-02.md)
- [Reconstructed Evaluation Case 03](examples/reconstructed-example-03.md)
- [Reconstructed Evaluation Case 04](examples/reconstructed-example-04.md)
- [Reconstructed Evaluation Case 05](examples/reconstructed-example-05.md)

### Evidence and live observations

These entries preserve live observations and bounded external evidence. They do not establish formal validation.

- [When the Evidence Doesn't Justify a Larger Intervention](evidence/2026-12-10-when-the-evidence-doesnt-justify-a-larger-intervention.md) records why the owner approved limited corrections after the added guidance left the recommended action unchanged in every constructed case.
- [When a Drafting Task Became an Evidence Question](evidence/2026-10-06-whole-thread-evidence-reconstruction.md) reconstructs a supplied AI response that prioritized factual support before final drafting. It distinguishes reported history from observable recommendations and does not establish a completed outcome or framework validation.
- [Full Stack v5 Routing Evaluation Case 01](examples/full-stack-v5-routing-evaluation-case-01.md) records sequential observations under changing information. The runs are consistent with intended routing behavior without isolating its causal effect.
- [Full Stack v5 Evaluation Case 02](examples/full-stack-v5-audience-translation-evaluation-case-02.md) records a retrospective anonymized audience-translation case where factual accuracy remained intact but communication function and operating meaning changed across a stakeholder boundary.
- [Full Stack v5 Evaluation Case 03](examples/full-stack-v5-behavioral-context-evaluation-case-03.md) records a retrospective anonymized high-context behavioral case that separates reasoning value from output value and preserves the possibility that the experienced human produced the stronger public expression.
- [Full Stack v5 Evaluation Case 04](examples/full-stack-v5-causal-sufficiency-evaluation-case-04.md) records a retrospective observational comparison where a fluent champion-demo conclusion crossed unresolved buyer dependencies and initially influenced the evaluator before domain judgment exposed the causal gap.
- [Applied Evaluation Case 05](examples/applied-evaluation-case-05-executive-investment-decision-readiness.md) records an anonymized retrospective executive investment case where a human-directed Full Stack v5 and GTM v9 process materially improved decision readiness around an already strong thesis while preserving the framework failure and human correction that occurred during the work.
- [Applied Evaluation Case 06](examples/applied-evaluation-case-06-missing-decision-baseline.md) shows what happened when the author caught a skipped review. Applying both frameworks exposed a missing decision baseline in a weekly GTM task before its first run.
- [LinkedIn Judgment Field Case](evidence/2026-09-20-full-stack-v5-linkedin-judgment-field-case.md) preserves a naturalistic LinkedIn execution that produced a strong subjective quality signal after substantial same-day framework revision. It does not attribute the result to any specific refinement.
- [Model-Tier Confidence Effect N-of-1 Pilot](evidence/2026-09-20-model-tier-confidence-n1-pilot.md) records an indeterminate randomized-label pilot, the critique-validity lesson it exposed, and a bounded BIE evidence-environment research implication.
- [Choice Architecture Framework Sufficiency Test](evidence/2026-09-26-choice-architecture-framework-sufficiency-test.md) records a controlled fresh-context comparison of current Human Pattern 1 against an explicit choice-architecture candidate. One material confidence-separation improvement and one smaller attribution-discipline improvement were observed, but repeated decision-level improvement was not established. The candidate remains a working hypothesis and no canonical Full Stack change was made.
- [Full Stack-Assisted Instruction Architecture Fresh-Context Audit](evidence/2026-09-27-full-stack-assisted-instruction-architecture-audit.md) records a current instruction architecture developed through Full Stack-assisted reasoning and then challenged in two separate fresh-context Work Cloud audits. Both concluded that no material wording change was warranted. The case is evidence of practical use and downstream artifact robustness, not causal attribution or framework validation.
- [Open-ended Collaboration](evidence/2026-09-14-open-ended-collaboration.md) is a contemporaneous observation and working hypothesis captured before the outcome was known. It records no canonical framework change.
- [Open-ended Collaboration Post-outcome Review](evidence/2026-09-24-open-ended-collaboration-post-outcome-review.md) compares PR #29 with the frozen pre-outcome state, records modest support for the earlier working hypothesis, preserves Spark Tsai's independent authorship, and leaves Full Stack and BIE unchanged.
- [Independent Execution Variance](evidence/2026-09-19-full-stack-v5-independent-execution-variance.md) preserves an observational comparison between independent Full Stack v5 executions without claiming an environment advantage.
- [Fresh-Context Review After Self-Audit](evidence/2026-09-20-fresh-context-review-after-self-audit.md) records a second observational case in which a fresh review exposed a valid miss after same-context self-audit, supporting review independence as an evaluation variable without claiming that fresh context is always superior.
- [CognitiveLens External Evidence Review](evidence/2026-09-20-cognitivelens-external-evidence-review.md) records a source-grounded external review that produced an upstream contribution while leaving the canonical frameworks unchanged.
- [External Repository Review Batch 01](evidence/2026-09-20-external-repository-review-batch-01.md) records four separately adjudicated external reviews. It also records the upstream actions and the evaluation fixtures earned from the batch. The canonical frameworks remain unchanged.

### Research

- [Behavioral Inference Engine](research/behavioral-inference-engine.md) is a work-in-progress research direction for longitudinal behavioral inference. Several bounded behavioral disciplines now inform Full Stack v5.1, while persistence, accumulation, contradiction, context change, and model revision remain research problems.

## Public Architecture and Private Implementation

This repository is intended to prove that a real reasoning architecture, development process, and evidence discipline exist without publishing the complete implementation.

The public material exposes the problem, architecture, design principles, evolution, applications, evidence, failures, and limits.

The private material retains detailed operating instructions, execution logic, internal tests, decision rules, operating prompts, complete question libraries, commercial implementation methods, and other implementation-level material used to run the systems.

The public architecture explains the purpose and design of the deterministic guardrails. Their detailed specification and execution procedures remain private.

That boundary is deliberate.

Credibility should come from showing that a real system exists, how it evolved, what failure modes it addresses, and where its limits remain.

It does not require publishing every instruction needed to replicate it.

See [Rights and Reuse](RIGHTS.md) for the repository's reuse terms.

## What Is Next

For Full Stack v5.1, the next major work is evidence about Compressed Diagnosis and continued evaluation of the retained v5 capabilities rather than another version number.

For GTM v9, the next work is field calibration.

The highest-value questions include whether dynamic dependency reasoning improves diagnosis across unrelated cases, whether constraint migration can be observed reliably enough to improve decisions, whether explicit commercial-system coherence inspection reveals execution failures that component-by-component inspection misses, whether Operating Continuity exposes failures that coherence inspection alone does not surface, and whether the current reasoning refinements improve diagnosis without adding false skepticism or unnecessary analytical friction.

That calibration now includes Anchoring resistance, Evidence dependency, the expanded Behavioral inference guardrail, and Reconsideration boundaries.

Future material changes should accumulate until they justify another numbered version.

No dot releases are planned for the GTM framework.

## About Scott Schoenfeld

I am an enterprise GTM executive who has spent my career operating in complex technology markets.

I use AI systematically to improve diagnosis, reasoning, and decision support in work where human judgment still owns the outcome.

This repository makes that approach inspectable. The work is practical, versioned, evidence-disciplined, and still evolving.
