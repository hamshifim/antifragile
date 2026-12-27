---
name: clarity-and-concision
description: Write or revise explanations, reports, skills and operator decisions so readers can follow the reasoning and act.
---

# Clarity and Concision

**Keep the reasoning visible. Cut the effort of reconstructing it.**

1. Answer the reader’s question first. For an experiment, connect the problem,
   what changed, what you counted and what you found. For an instruction,
   say when it applies, who acts and how to verify the result.
2. Restore missing relationships. Name what acts on what, which alternatives
   you compared and what stayed the same. Give the unit and baseline for a change.
3. Put the technical term beside a short, ordinary explanation. “We matched
   the two reads together to the human genome (paired-end alignment).”
   Expanding an acronym alone can still leave the operation obscure.
4. Remove tangents, repetition and background the reader already knows.
   Keep qualifications beside the claims they change. Preserve uncertainty,
   exceptions and any distinction that would change a decision.

## When revising

Read the opening without the rest of the document. Could the reader explain
what happened and why it matters? Then hide the specialist terms. If the
meaning disappears, explain the operation. If the meaning survives, keep
the terms that let a specialist identify it precisely.

For example, “Recovery improved by 10%” hides both the unit and the baseline.
“We assigned 110 read pairs to genes, up from 100 with the original method
(+10%).” If the extra matches need validation, write “We found 10 candidate
assignments in addition to the original 100.”

For a skill, keep each rule in one place. Link to it from the tasks that
need it. Test the shorter version against an ordinary case and an exception.

## Operator decisions

- **Recommendation.** Name the resource, the proposed change, who gains
  access and the tradeoff that affects the decision. Ask one concrete
  question only if approval or missing information blocks the action.
- **Plan review.** Say whether the plan works and give the smallest
  correction needed. Stop there.
- **Handoff.** Give each action as a single command with absolute paths
  that works from any directory.

### Explain access in practical terms

Name who can do what to which resource. For example, “The background
process uses its own identity (service account) to read this bucket.”
Specify the exact permissions required (least privilege), how credentials
are stored or temporary trust is established, and what remains exposed.
