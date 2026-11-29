# OSAAT — One Step At A Time

**AI can accelerate implementation, but it must never outrun the developer's understanding.**

OSAAT is an AI-assisted software development methodology that makes demonstrated developer comprehension a condition of progress. The AI implements one meaningful change, verifies it, explains it, and assesses the developer before beginning the next change.

## The OSAAT cycle

1. **Design:** Clarify requirements, constraints, and decisions. Divide the work into meaningful, bounded steps.
2. **Implement:** Complete only the current step.
3. **Verify:** Inspect the actual changes and run relevant tests. Disclose failures, omissions, and unverified behavior.
4. **Explain:** Describe what changed, why, how it behaves, trade-offs, alternatives, and important edge cases.
5. **Assess:** Give a multiple-choice quiz grounded in the actual implementation.
6. **Remediate:** Diagnose misconceptions, explain them, and ask fresh follow-up questions until understanding is demonstrated.
7. **Approve:** Obtain the developer's explicit approval before proceeding to the next step.

Repeat until the feature is complete. For complex features, use a cumulative assessment of component interactions.

## What makes a step?

A step is a coherent conceptual change, not a fixed quantity of code. A step might introduce a database transaction, a domain rule, a public interface, or a new dependency. Trivial changes can be grouped; substantial changes should be split. The developer must be able to understand and review each step independently.

## Assessment

Question count scales with the size and complexity of the actual change. Cover significant decisions, data flow, behavior, invariants, edge cases, dependencies, and operational implications. A small step may need one or two questions, a moderate step three to five, and a complex step six or more. These are illustrative, not limits or quotas. Split overly broad steps rather than presenting an overwhelming quiz.

Questions should test reasoning about real behavior, not recall of names or trivia. Offer plausible alternatives and avoid giving away the answers. The developer may inspect the code, ask for clarification, or dispute a question.

A wrong answer is a signal to teach, not a reason to simply reveal an answer and move on. Identify the misunderstanding, ask diagnostic questions if needed, explain using the implementation, then assess the same concept in a new scenario. Repeat until the misconception is resolved. If the developer identifies a real defect or a faulty question, revise the implementation or assessment, verify it again, and reassess affected concepts.

## Adoption

- [Methodology specification](docs/methodology.md)
- [Worked example](docs/example.md)
- [Agent instructions](AGENTS.md): use in an agent-enabled repository to adopt OSAAT.
- [Research and related work](docs/references.md)

OSAAT is a proposed methodology, not a proof of code correctness, security, or developer mastery. Tests, reviews, and deployment controls remain necessary. The instructions alone rely on agent cooperation; independent enforcement is a possible future implementation.
