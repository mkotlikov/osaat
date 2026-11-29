# OSAAT methodology v0.1

## Objective

Preserve developer ownership of AI-generated code by making comprehension a requirement for progression. OSAAT is not merely a quiz after a feature: knowledge is built incrementally while the implementation is still small enough to reason about.

## State model

| State | Exit condition |
| --- | --- |
| Design | Scope and next step are agreed |
| Implementation | Bounded step has been implemented |
| Verification | Relevant evidence is collected and limitations disclosed |
| Explanation | Developer receives actual changes, rationale and consequences |
| Assessment | Required concepts are evaluated |
| Remediation | Misconceptions are corrected and reassessed with fresh questions |
| Approval | Developer demonstrates comprehension and explicitly approves |
| Next step | Previous step approved; dependencies understood |

Failed code verification returns to implementation. An incorrect answer returns to remediation, then assessment. A valid objection may return to design or implementation. Material changes invalidate affected previous assessment evidence. A developer may stop at any checkpoint. A paused session resumes at its recorded state, not by skipping the gate.

## Step boundary

A step should implement a cohesive behavior or decision that can be tested and explained independently. Balance cognitive load against needless interruption. Significant dependencies and interactions warrant their own steps. Cosmetic or mechanical edits may be grouped in a coherent step; they should not obscure substantive changes.

## Adaptive assessment

Build a checklist of concepts from the diff: behavior, rationale, architecture, invariants, error handling, edge cases, integration and relevant operational effects. Ask enough questions to test all material concepts, with depth proportionate to complexity and impact. Use questions that require predicting outcomes, diagnosing failures, or comparing trade-offs. Options should be plausible and unambiguous given the code. Avoid rote details, answer-position patterns, leaked answers, and trick questions.

For an incorrect answer:
1. Identify likely misconception and verify it through a diagnostic question if necessary.
2. Explain the underlying concept in relation to the specific code.
3. Test the concept from another angle rather than repeating the same question.
4. Reassess until understanding is evident, or pause without advancing.

A developer may ask questions at any time or challenge an answer. The agent must be prepared to be wrong. Code and quiz quality are separate from developer comprehension. An assessment pass does not certify correctness.

## Evidence and continuity

Maintain a lightweight checkpoint record: step identifier, acceptance criteria, relevant diff or revision, verification evidence, explanation, topics tested, assessment outcomes, open misconceptions, objections, and approval. Keep records proportional to the task and do not use them as a substitute for review. If the code changes, assess any newly affected concept before proceeding.

## Evaluation

Compare OSAAT against ordinary agent-assisted development using matched tasks. Measure completion time, independently reviewed code quality, immediate comprehension, and delayed scenario-based debugging or transfer. Track the time spent on explanation and remediation. A successful quiz alone is not proof of durable comprehension. These are proposed evaluation criteria, not established results.
