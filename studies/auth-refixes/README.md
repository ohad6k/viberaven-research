# Why authentication and deployment fixes recur

## Question

What explains repeat repairs in authentication and deployment, and how often could a narrow source checker have flagged the same problem?

## Data

The study examined 1,087 original commits in the authentication and environment or deployment domains of the fix-commit ledger. The ledger identified 117 candidate repair or revert pairs in 62 repositories.

## Method

Reviewers read both commit messages and the relevant diffs, then labeled the primary behavior changed by the later commit. A pair could have an identifiable recurrence, remain unresolved, or concern a different fault. The retrospective prototype checked callback contracts and build or dependency wiring on the parent of the later fix and the fixed revision. A match required the same condition in the same component before the fix and disappearance of the warning after it.

## Results

A cause was identified in 98 of 117 candidate pairs (83.8%). Callback-to-session handoff was the largest named cause with 22 pairs, followed by build, dependency, and deployment output wiring with 17. Twelve pairs were unresolved, and seven had no identifiable recurrence of the same fault. [Cause counts](../../data/authstudy-causes.csv).

The prototype matched 5 of 117 candidate pairs (4.3%), including 5 of the 39 pairs in the two cause categories it covered.

## Limits

The input was a history-based set of candidates, and a later edit in the same file can respond to another problem. Some historical input files were unavailable or outside size limits. Historical hosted settings and actual session behavior were outside the evidence. The prototype was evaluated retrospectively, so the result gives no prospective detection rate.

## What it means for builders and agents

Exercise the complete sign-in and return flow under the configuration used in the deployment. Verify session continuity across redirects and refreshes. Use source checks for specific contract breaks, and use executed checks for the behavior that spans browser, app, and provider.
