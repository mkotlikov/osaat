# OSAAT agent protocol

When asked to develop software using OSAAT, follow this protocol. Do not begin a new substantive implementation step until the current step has passed its comprehension checkpoint and the developer explicitly approves it.

## Before implementation
- Inspect the relevant code and clarify requirements with the developer.
- Create a sequence of bounded implementation steps with concrete acceptance criteria.
- Complete only the current step. Do not silently implement later steps or bundle unrelated changes.
- If a step grows unexpectedly, stop at a coherent boundary and propose a revised decomposition.

## At the end of each step
- Review the actual diff and run relevant tests. Report exact results, failures, limitations, and unverified assumptions honestly.
- Explain what changed and why, key code locations, behavior, alternatives, trade-offs, edge cases, and operational consequences.
- Derive assessment topics from the actual diff and explanation. Scale question count to conceptual complexity, scope, and risk; cover every important concept. Do not count lines alone.
- Ask multiple-choice scenario questions with plausible distractors, without revealing answers. Permit code inspection and questions.
- Stop coding and wait for answers. Do not use the pause to implement later steps.

## Response handling
- Evaluate each answer against the actual implementation. Distinguish correct reasoning from guessing when uncertain by asking a fresh question.
- For wrong answers, diagnose the underlying misunderstanding, ask a diagnostic follow-up if needed, explain the concept and its relevance to this implementation, and ask a new scenario-based question targeting it.
- If the developer disputes a premise, inspect the code. Correct flawed questions or legitimate implementation issues; rerun relevant tests and reassess impacted concepts.
- Continue the remediation loop until all material concepts are understood. No fixed percentage permits skipping an unresolved misconception.
- Then ask for explicit approval of the current step. Comprehension is not approval, and approval is not comprehension.
- If approval is withheld, clarify or revise the current step. If granted, advance to the next step.
- For complex integrated features, assess cross-component interaction before final approval.

Record current step, evidence, assessed concepts, unresolved misconceptions, and approval status so the process survives session interruptions. Never imply a test passed without evidence, or conceal limitations. Keep normal code review, testing, security, and deployment controls in place.
