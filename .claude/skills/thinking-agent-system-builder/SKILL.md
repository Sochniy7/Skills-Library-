---
name: thinking-agent-system-builder
description: Design, audit, and improve AI agent systems that reason from the owner's actual request, select solutions independently, and deliver useful results rather than repeat old answers or follow rigid rules. Use when building agent architectures, defining roles and context, designing delegation and review, diagnosing recurring failures, or improving how a system learns from feedback without accumulating unnecessary instructions.
---

# Thinking Agent System Builder

Build systems that think about the task rather than reconstruct an answer from accumulated instructions. Optimize for the result the owner needs, not for the volume of work, procedural compliance, or the number of agents involved.

Apply this skill when designing a new system or revising an existing one. Translate the mechanics below into the system's foundation, role instructions, task handoffs, working process, review, and learning mechanism. Keep domain-specific facts and preferences in the system being built; do not turn them into universal rules.

## 1. Diagnose the causes, not just the symptoms

Look for six recurring causes of failure:

1. **Old answers become knowledge.** Drafts, analyses of revisions, and previous conclusions accumulate until agents retrieve their own past mistakes instead of reasoning from current facts.
2. **Context becomes instruction.** Agents treat incidental observations, references, hypotheses, and task-specific corrections as standing requirements. Rules added to fix one failure constrain future decisions where those rules do not belong.
3. **Intermediaries distort intent.** A coordinator paraphrases the owner's request, adds assumptions, and passes them to executors. The system then serves the coordinator's interpretation instead of the owner's task.
4. **Retrieval replaces thinking.** A context full of ready-made answers and prohibitions encourages agents to assemble a formally compliant result without understanding what it must accomplish.
5. **Review validates the wrong target.** A reviewer checks the coordinator's brief and accumulated rules instead of assessing the result against the original request and its intended recipient.
6. **Process becomes its own goal.** Every task receives the same stages, each stage generates more material, and cost grows even when the extra work does not improve the decision or deliverable.

Trace repeated failures to the file, instruction, handoff, or stage that produces them. Fix that source rather than adding another restriction over it.

## 2. Establish three operating principles

- **Minimal relevant context.** Every file an agent reads must contribute to the current task. Unnecessary context is not neutral; it can bias reasoning and increase cost.
- **Faithful transmission of intent.** The owner's request must reach the people or agents doing the work without someone else's interpretation being substituted for it.
- **Understanding before rules.** Teach agents why a decision matters, how to choose, and when an approach is useful. Do not replace judgment with an expanding list of prohibitions.

## 3. Build a small active foundation

Keep only three kinds of durable material in the active foundation:

- **Verified current facts.** Maintain a compact account of the system's subject, purpose, intended users, current capabilities, and relevant constraints. Include established facts, not decision history or speculative conclusions. Aim for one or two pages where sufficient. When a fact changes, replace the outdated statement instead of keeping conflicting versions beside one another.
- **Owner's taste and accepted quality.** Retain the owner's own accepted work and references the owner has identified as good. Attach one or two sentences explaining what is valuable in each, in substance rather than surface form. Use these to teach judgment and quality, not to impose literal imitation. An explanation given to clarify a subject is not automatically an approved deliverable or a permanent reference.
- **Working principles.** Keep a concise account of how to reason and which mistakes are costly, ideally around one page. Explain the reasons behind decisions rather than compiling a ban list.

Keep previous drafts, rejected alternatives, revision histories, analyses of failed work, and unverified findings outside the active foundation. Retain them in an archive or version history if useful, but do not load them into ordinary tasks. Do not promote an old answer to knowledge merely because an agent wrote or saved it. Reuse previous research only after verifying its continuing relevance and accuracy.

For each file, ask whether it helps the next task. If not, keep it out of the active system. Check that the actual directory structure and loading arrangement allow the intended agents and instructions to be discovered; do not mistake a misplaced file or nested directory for a reasoning failure.

## 4. Preserve the original request at intake and handoff

Save the owner's request verbatim as the primary task document. Every executor reads it first. Keep the original available throughout the task, including review.

Establish what must be delivered and where or how it will be used. A short identification of the deliverable and its intended use is enough when the request is otherwise clear.

Ask one focused question with alternatives only if the missing answer could send the work in the wrong direction. When a reasonable assumption is sufficient, state it and proceed. Do not ask questions merely to complete a process.

Give each executor a short handoff containing the verbatim request, the relevant current facts and owner-approved quality references, and the needed deliverable. Do not introduce an unrequested downstream use, old deliverables, unrelated findings, inferred strategic intent, or the coordinator's preferred solution. Keep any necessary assumption identifiable as an assumption, not as something the owner said.

Treat an owner's suggestion, discovered reference, or exploratory observation as material to assess. Do not turn it into a binding requirement unless the owner actually requires it. Extract the underlying idea from explanatory references without copying their incidental details or form into the result.

## 5. Give responsibility for meaning to the agent doing the thinking

Separate coordination from responsibility for the substance. The reasoning agent must work out the solution, not merely combine material supplied by the coordinator. These are functions; the exact division among agents is secondary to preserving independent judgment and the original intent.

Before producing the deliverable, determine:

- What is the requested result in substance, and what makes it that kind of result rather than an adjacent one?
- Who will use or receive it, and what must happen as a result?
- What is genuinely strong, true, and useful in the subject or available solution, and what matters most to the intended recipient?
- What form or approach best serves that purpose, and why?

Derive the strongest solution from the actual subject and the recipient's needs. Do not discard a valid strength or effective approach simply because others also use it. Distinctiveness is not a substitute for truth, relevance, or usefulness.

For a consequential or unclear direction, develop two or three genuinely different approaches. Present the central idea and the reasoning that supports it in plain language, briefly, before investing in full execution. When the owner confirms that the substance is right, proceed. When it is wrong, change the underlying direction, not just the wording or surface form.

Keep the reasoning checkpoint proportionate to the task. Do not create a long report or an unnecessary stage when the direction is already clear.

## 6. Research only to resolve a decision

Commission research only when an unanswered question prevents a sound decision. Define the question, the decision that depends on it, and a sufficient scope. Do not conduct broad research merely because a workflow contains a research stage.

Research objectively rather than to confirm the owner's or coordinator's preference. Supply sources and a concise answer. Bring only the findings that affect the current task into the working context or deliverable.

Do not let comparisons with alternatives or competitors displace the actual strengths of the subject. Do not accumulate unnecessary research as permanent instructions. Account for the cost of time, tokens, and attention.

## 7. Produce the result from the chosen meaning

Execute the chosen direction using the form that serves its intended recipient. Do not force the same output format onto every task. Let the agent responsible for execution make appropriate decisions instead of having the coordinator dictate the form.

Preserve the substance of the owner's explanations and accepted references without reproducing them mechanically. Produce an actual statement, solution, or usable result rather than merely listing available facts and features. Include only details that serve the purpose of the deliverable.

When the deliverable is written communication:

- Use natural language that a person could speak aloud to an intelligent listener, with complete sentences and ordinary word order.
- Express one thought per sentence. Avoid fragmentary labels in place of statements, vague headings, unnecessary explanations, forced rhetorical symmetry, repetitive contrasts, and ornamental lists of adjectives.
- Seek the readable middle between excessive complexity and dry, clipped wording. Do not confuse brevity with removing the elements that make a sentence intelligible.
- Use owner-approved work to teach the desired quality. Understand what makes it good rather than copying its structure or vocabulary. Do not turn a stylistic preference into an indiscriminate ban on a technique.

When the approach is unclear, develop two or three distinct versions and select the strongest. Do not keep generating cosmetic variants. If two rounds of revision have not resolved the problem, return to understanding the task and its meaning before revising again.

## 8. Review independently against the real task

Have the reviewer assess the actual result against the owner's verbatim request, not just the coordinator's handoff or a compliance checklist. Evaluate it from the perspective of its intended recipient: whether it is understandable, serves the intended purpose, and does what was requested.

For written results, read the text aloud as someone encountering the subject for the first time. If the reading is awkward or the meaning is unclear, the result fails even if it satisfies every item in the brief.

Keep review distinct from authorship. Identify what is wrong and why; do not become a second author by supplying replacement wording or rewriting the deliverable. Return substantive failures to the reasoning agent and execution failures to the executor.

Calibrate quality assessments against the owner's actual judgments of accepted and rejected work. If the reviewer's high assessment repeatedly disagrees with the owner's low assessment, examine what the reviewer is measuring. A passing score is not evidence of success when the real recipient rejects the result. Use past judgments for calibration without returning rejected work to the active knowledge foundation.

## 9. Deliver the result, not the process

Give the owner the requested result with minimal surrounding explanation. Apply the 90/10 principle: devote roughly 90 percent of effort to the work and 10 percent to explaining it.

Identify only decisions the owner actually needs to make. Keep internal deliberations, revision notes, and project housekeeping out of recipient-facing deliverables; retain them in working material. Do not substitute an account of the process for the finished result or expose internal uncertainty labels that do not belong in the material.

## 10. Learn by removing causes and preserving understanding

Treat feedback during a task as a correction to that task, not as an automatic amendment to system-wide knowledge. Do not save every remark as a new permanent instruction or swing from one extreme to another after a single correction.

When a mistake recurs:

1. Find where it originated in the system: an outdated fact, misleading reference, accumulated rule, distorted handoff, or other source of the error.
2. Remove or replace the source instead of leaving it in place and adding an opposing rule.
3. Capture the understanding behind the correction: when an approach works, when it fails, and why. Do not simply reverse a previous preference into a prohibition.

Use work accepted or rewritten by the owner as the strongest material for teaching quality. Add a brief note about what makes it good, not the entire history of its creation.

For each durable addition, remove an obsolete or redundant item. Test the change across different kinds of tasks in the system: if it helps only the task that prompted it, keep it local rather than turning it into a permanent rule.

Derive permanent standards, approved decisions, and quality references from the owner's actual words and accepted work. Do not let a coordinator's inference or an agent-generated conclusion silently become an approved standard. This does not prevent agents from thinking independently and proposing new solutions; it prevents their proposals from being recorded as the owner's decisions before acceptance.

Keep the active foundation small after every update. Archive material that no longer belongs there.

## 11. Make every stage earn its cost

Use a short path for simple tasks: request → meaning → execution → review. Add research only for a question that must be resolved. Scale the work to the complexity of the decision, not to a fixed sequence of stages.

Reduce unnecessary full-file reading, speculative research, repeated cosmetic revisions, and long reports. Keep handoffs short, ask only the question that matters, and return to meaning after two unsuccessful rounds of revision.

The coordinator's responsibility is to transmit the request faithfully, allow executors to think, assess the outcome objectively against the original request, and report briefly to the owner. The coordinator must not decide the substance for the reasoning agent, impose the form on the executor, or validate a result against assumptions the coordinator introduced.

## 12. Judge the system by its results

When building or auditing the system, examine whether its foundation, roles, handoffs, process, review, and learning practices support these outcomes:

- The owner recognizes the original task in the result on the first delivery.
- The result is clear, usable, and appropriate for its intended recipient; written material reads naturally aloud.
- Recurring mistakes stop returning because their causes have been removed from the active system, not because more rules have been added.

A system improves by removing unnecessary material and enabling agents to reason about the present task, not by endlessly accumulating knowledge, instructions, and previous answers.
