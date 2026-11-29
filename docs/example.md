# Example: Atomic account transfer

A developer asks for a transfer feature that debits one account and credits another. The agent proposes steps: establish the domain invariants, implement atomic persistence, then expose the application interface and integration tests.

## Step 2: Atomic persistence

After completing the agreed domain step, the agent implements the persistence step. In this hypothetical example, both balance updates run in one database transaction and a failed update rolls back the transaction. No external notification is sent by this step.

**Explanation:** The transaction prevents a partial transfer if the credit fails after the debit. It does not automatically establish adequate concurrency control; the chosen locking or isolation strategy must be understood separately. In a real session the agent would cite actual files, tests, and results.

**Quiz:**
1. The debit succeeds but the credit fails before commit. What should happen?
   A. Debit remains committed.
   B. Both changes roll back.
   C. Credit is retried indefinitely while the debit stays committed.
   D. The transaction always commits.
2. Two concurrent transfers attempt to spend the same account balance. What do we need to establish?
   A. Atomicity alone guarantees the balance rule.
   B. No concurrency consideration is necessary.
   C. The isolation/locking strategy or atomic conditional update enforces the balance invariant.
   D. A UI validation is sufficient.

The developer answers B and A. The agent confirms the first answer and diagnoses the second: atomic commit is distinct from preventing conflicting concurrent updates. After explaining the actual implementation's concurrency guarantee, the agent asks a fresh scenario about two transactions reading the same starting balance. It checks the new answer, clarifies further if needed, and waits for approval before implementing the application interface.

If the developer points out that the actual implementation lacks concurrency protection, the agent revises the step, retests, and reassesses affected concepts. The example shows OSAAT's bidirectional nature: the developer learns, and the implementation can improve.
