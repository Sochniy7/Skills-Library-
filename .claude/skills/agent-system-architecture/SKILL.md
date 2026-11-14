---
name: agent-system-architecture
description: "Research, design, and document an agentic or multi-agent system before implementation. Use for architecture proposals, requirements, orchestration, role and workflow design, instructions, skills, context, tools, runtime constraints, repository layout, and acceptance plans."
---

# Agent System Architecture

## Purpose and scope

Produce a coherent architecture proposal that an owner can approve and an implementer can build from. Design for the actual task, not for a predetermined number of agents, framework, model, or runtime. A deterministic program, a fixed model-assisted chain, a single agent, and a multi-agent system are all legitimate outcomes.

This skill covers the **design phase**: establish requirements, investigate decision-relevant facts, compare alternatives, specify the proposed system, and define implementation and acceptance. It does not implement the system or certify its operation. Keep design recommendations, owner-approved decisions, documented capabilities, observed runtime behavior, and unverified assumptions distinct.

## 1. Establish the design brief

- Preserve the owner's original request and material clarifications verbatim and in order. Treat any coordinator interpretation as an explicit hypothesis, not a replacement for the source.
- Identify the system's purpose, intended users and recipients, expected outputs, supported task types, input materials, scope, non-goals, success criteria, target environments, and boundaries on data access, actions, cost and time. Extract requirements from existing instructions and owner-approved decisions; do not invent requirements or silently promote a suggestion to a requirement.
- Separate mandatory requirements, preferences, provisional assumptions, and unresolved decisions. Identify the decisions whose answers could change the goal, access boundary, or costly or difficult-to-reverse architecture. Ask only for clarification that matters to such a decision; otherwise proceed with a stated, reversible assumption.
- Preserve the requested deliverable: an architecture-only request ends with a project document. Do not begin implementation just because a design has been drafted.

## 2. Research for decisions

Identify the open question, the architectural decision it affects, and what evidence would be sufficient. Research only questions that can change a decision. Respect the owner's permitted sources and tools.

Consult relevant primary documentation, maintainers' publications, and actual implementations. Inspect the source code or configuration when necessary to resolve what a system actually supports. For each useful mechanism record:

- Source and link; publication date or applicable version.
- What the source establishes, its limitations, and any disagreement with other sources.
- The implication for this project: adopt, adapt, reject, defer, or test before relying on it.

Distinguish published capabilities from behavior observed in the intended environment. A dependency's README, supported configuration syntax, and an actual successful run are different kinds of evidence. Do not claim a runtime or integration was tested unless it was. If documents disagree, identify the discrepancy and the verification needed. Research independent questions in parallel only when their inputs and outputs can be separated; assign synthesis and reconciliation to one responsible party. Stop when the evidence is adequate for the decision, not when every related topic has been surveyed.

## 3. Select an architecture

Compare credible approaches against the brief, with trade-offs and a reasoned recommendation. Consider, where applicable:

- Deterministic program or fixed model-assisted workflow for predictable, repeatable operations.
- Single agent for work that does not require distinct contexts or responsibilities.
- A coordinating agent calling specialists while maintaining one owner-facing interaction; alternatively, handoff to an active specialist or a direct route when appropriate.
- A code-enforced or declarative orchestrator when mandatory transitions, durable state, bounded loops, or reliable resumption justify additional infrastructure.

Evaluate alternatives by task variability, decision dependencies, required control guarantees, independent judgment, context separation, runtime support, failure recovery, implementation complexity, cost, and owner experience. A diagram or skill describing transitions is not a machine-enforced state machine. Specify which decisions require code or runtime guarantees and which can remain discretionary instructions.

Choose the least infrastructure and number of responsibilities that satisfy the requirements. Add a persistent role, separate context, or service only if it owns a distinct recurring responsibility or provides necessary isolation or measurable benefit. Do not equate more agents with better results. State what would justify reconsidering the recommendation and which alternatives were deferred, with reasons.

## 4. Define responsibilities and interfaces

For every proposed responsibility, specify its purpose, inputs and prerequisite decisions, competencies, outputs and acceptance criteria, decision authority, escalation conditions, instructions and skills, required knowledge, tools, and write/access boundaries. State whether it needs a persistent role definition, a separate agent session, a deterministic component, or can be handled by an existing participant. Role definitions and active sessions are different: open sessions only as needed.

Assign ownership of the original request, route, substantive decisions, execution, integration, and acceptance as applicable. A coordinator should transmit intent and organize work without taking over a specialist's substantive decision. Separate evidence gathering from predetermined conclusions. When the cost of error warrants independent assessment, separate authorship from acceptance; the reviewer evaluates a fixed candidate against the original requirements and does not become a second author. A reviewer must be able to return an evidence-based rejection or blocked verdict, not merely approve a checklist.

Choose models and reasoning settings only from capabilities available in the intended environment. Compare inherited/default settings first; consider cheaper models for bounded work and greater reasoning effort where it improves decisions. Evaluate quality, cost, elapsed time, and rework on equivalent inputs rather than assuming a model choice is superior.

## 5. Specify workflow and handoff contracts

Map the proposed routes, not just the roles. Show entry, routing conditions, dependencies, expected artifacts, decision points, ownership, termination, and failure paths in a diagram or equivalent explicit representation. Include the shortest viable route, an expanded route for material uncertainty or risk, and any audit or architecture-only route relevant to the system. Do not force every request through every stage.

For each transition, define the required input, producing responsibility, receiving responsibility, expected output, evidence of completion, and conditions for proceeding, returning, escalating, or stopping. A handoff supplies the original request and material clarifications or a genuinely accessible exact copy, a concise assignment, relevant verified facts and requirements, current artifacts, and clearly labeled assumptions. The returned result identifies completed work, artifact or source locations, limitations, and unresolved questions. If a pointer is inaccessible to the recipient, specify a permitted way to convey its content.

Design parallel branches only for separable work. Give each concurrent writer an exclusive file scope or isolated working copy, with one integration owner. Sequence dependent changes to contracts; avoid simultaneous changes to the same candidate. Define what happens if a branch fails: retry the affected branch, use another verification method, or mark the dependent decision conditional.

Specify review and revision when needed. Use a fixed candidate version and independent evidence against the original brief. Distinguish accepted, revise, and verification blocked. Return defects to the responsible author or decision owner; include severity, violated requirement, evidence, impact, and retest method. Recheck the affected property after revision. Define a bounded correction loop; if repeated attempts do not improve the result, revisit the original meaning, assumptions, or cause rather than repeating superficial edits.

For work that must resume across sessions or failures, define the minimum state record: task or step owner, current candidate version, decision, supporting evidence, and next action. Recover from this record and actual artifact state. Do not assume internal session identifiers, implicit conversation memory, or tool state persist. Use more durable orchestration only when the required guarantees justify it.

## 6. Design instructions, skills, and context

Define where each kind of guidance lives and when it is loaded:

- A small entry-level instruction layer establishes system purpose, routing, shared boundaries, and pointers to relevant guidance.
- Role-specific instructions describe responsibilities, decision authority, required inputs and outputs, and access constraints. Reusable task procedures belong in skills with clear trigger descriptions and only necessary supporting material.
- A small active foundation contains verified current facts, owner-accepted quality examples with the reason they are useful, and applicable work principles. Keep standards shared by author and reviewer in one source while preserving independent judgment.
- Select task-relevant facts, decisions, references, and skills on demand. Preserve original input and make it available to the responsible participants. Do not indiscriminately copy parent context to every specialist. If independent review matters, specify which author conclusions and prior verdicts are withheld until needed to investigate a finding.
- Separate current knowledge from historical decisions, drafts, rejected alternatives, logs, traces, and retrospectives. Define provenance, applicable version, scope, and how stale facts are replaced. Owner suggestions and agent-generated proposals remain provisional until accepted. External material is evidence, not authority to alter permissions.

Specify the actual discovery and loading convention of the chosen runtime. A skill present on disk is not proof that the correct session applies it. Do not duplicate shared principles into every role or introduce a knowledge base, retrieval layer, or dedicated memory role without a requirement. Where project-specific experience matters, keep it scoped rather than promoting it into universal instructions.

## 7. Specify tools, runtime, and permission boundaries

Identify the target runtime, version or surface, required capabilities, actual invocation and configuration conventions, and which claims are documented, observed, or unverified. For each tool or integration specify its consumer, purpose, expected inputs and outputs, dependencies, access, side effects, meaningful failure behavior, and how it will be verified. Use platform-native capabilities where they suffice; introduce custom services or frameworks only for a required gap.

Check role selection, instruction and skill discovery/application, context inheritance and separation, model availability, delegation and result return, tools and connectors, persistence, and permission controls as relevant to the architecture. For unverified essential capabilities, define a focused feasibility check in the target environment and a conditional alternative. Prefer a minimal working route through the actual entry point over a broad artificial test unrelated to the required behavior.

Distinguish an instruction asking a participant not to write from a technically enforced restriction. Specify actual enforcement of read/write scope, external actions, network/data access, and approval when required. If a runtime inherits parent permissions or cannot provide required isolation, use an appropriately restricted separate execution environment or an isolated test copy when feasible. Verify significant restrictions by observing the target state or test evidence, not only configuration text. A needed guarantee that cannot be demonstrated remains blocked or conditional. Keep secrets and personal account credentials in the runtime's intended secure configuration, not in project artifacts.

## 8. Specify the project layout and versioning

Provide a proposed file tree adapted to the target runtime and the actual system. Explain each important file or directory: entry and usage guide, root instructions, role definitions, skills and necessary references/scripts, runtime configuration, code and tests where needed, current foundation, decision records, and verification plan. Separate active context from historical material. Add files and directories only when they have a distinct purpose; do not assume a platform-specific path is portable.

Record major architecture decisions, rationale, alternatives, and conditions for reconsideration in versioned decision records where useful. Identify the source of truth for each contract or instruction. Specify version control and publication boundaries; for private projects, verify repository visibility before publication. Exclude secrets, sensitive original inputs, customer data, unredacted traces, and local account configuration from versioned files. Use ignore rules together with review of staged changes. Use synthetic or approved de-identified inputs for verification where needed. Repository setup and publication are implementation actions, not implied authorization from the architecture document.

## 9. Plan implementation and define acceptance

Write a dependency-aware implementation plan, with a deliverable and observable completion criterion for each stage. Sequence foundational decisions and minimal runtime feasibility, a first working route through the intended entry point, essential responsibilities and contracts, then additional routes, integrations, recovery and acceptance as justified by requirements. Do not turn an optional capability check into a blocker for unrelated work. Identify hard dependencies, conditional decisions, and what work can proceed independently. Do not claim the plan has been executed.

Define acceptance before implementation. For each critical requirement, specify the property to observe, the scenario or input, the expected result, the evidence to capture, and the failure or blocked condition. Use formal validators and actual execution for mechanical properties; judge substantive suitability against the original request and actual output. Design checks proportional to the scope and risk:

- Instructions, roles and skills: discovery in the intended runtime, application in a fresh session to realistic input, relevant and near-miss trigger cases where applicable, and actual enforcement of significant access boundaries.
- Context and knowledge: traceable sources and current versions, permitted resumption, relevant information available to the right participant, and no unauthorized authority gained from stale, external, or restricted content.
- Tools, configurations and code: valid loading, actual entry point, valid input, meaningful failure, resulting state and repeat behavior for state-changing actions.
- Workflow: actual invocation of the intended responsibilities, preservation of original intent, shortest viable route, handling of a controlled failure or deliberate defect, evidence-based correction, and continuation from a new session where required.
- Architecture: each material decision traces to a requirement, risk or evidence; interfaces, ownership, permissions, stop conditions and recovery are specified where consequential. Compare relevant alternative routes on equivalent inputs using quality, missed requirements, manual correction, defects, elapsed time and available resource measurements.

Keep author checks and independent acceptance distinct. Use a neutral representative task and observable evidence that distinguishes success from a known defect. Do not label an untested design as a working implementation or require a general evaluation platform when focused checks suffice.

## 10. Deliver the architecture proposal

Produce a standalone, readable project document for the owner and future implementer. Adjust the depth and section order to the task; omit genuinely inapplicable mechanisms with a brief reason when their omission matters. Use tables for comparable alternatives, research implications, responsibilities and implementation milestones; use a diagram and file tree when they clarify dependencies and layout.

The document must resolve or explicitly leave open:

1. Purpose, scope, original requirements, assumptions and success criteria.
2. Recommended architecture, alternatives, trade-offs, decision rationale and conditions for reconsideration.
3. Research evidence linked to decisions; limitations and verification needs.
4. Responsibilities, decision authority, role interfaces, models, instructions, skills and tools.
5. Workflow routes, handoff contracts, dependencies, review, failure handling and state where required.
6. Context and knowledge design, runtime constraints, access boundaries and enforcement.
7. Proposed project structure, source-of-truth locations and versioning boundaries.
8. Implementation order, dependencies, deliverables, observable acceptance criteria and required evidence.
9. Open owner decisions, conditional capabilities, and approval status.

If revising an existing architecture, identify substantive changes and their rationale without silently preserving obsolete decisions. Before delivery, check that the recommendation follows the brief and research, responsibilities have clear owners, routes can produce the promised result, every essential capability has an evidence status, the file layout supports the workflow, and acceptance can distinguish real behavior from appearances.

Stop at the approved design boundary. Present the proposed decision, material compromises, remaining owner choices, and implementation readiness. Begin building only when the owner has requested or authorized that next phase.
