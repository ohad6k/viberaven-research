# Static policy shapes and executed verification

## Question

How often does a common owner-update policy shape correspond to a confirmed write to application-controlled data?

## Data

The combined study started with 1,577 repositories. Static mapping produced results for 1,532, including 749 that loaded fully. The static rate uses those 749. Follow-up selected 20 repositories from the flagged cluster, with random selection within two builder-marker strata.

## Method

The static phase counted a row-level security policy shape on profile-style tables with columns flagged by name. The follow-up reviewed application write paths and classified which values the server controlled. In an isolated execution environment with the studied platform's default grants represented, it counted a strict confirmation only when the write succeeded and the source showed a server-side writer. The extrapolation multiplies the cluster's share of fully loaded repositories by the strict confirmation rate within the cluster.

## Results

| Measure | Result |
| --- | --- |
| Static shape among fully loaded repositories | 168 of 749 (22.4%) |
| Strict confirmations in the follow-up | 4 of 20 (20%) |
| Estimated share of fully loaded repositories | About 4.5% (95% Wilson interval propagated from the sample, about 1.8% to 9.3%) |

The static share is about five times the strict runtime estimate for this shape. Two additional cases allowed changes to authorization-relevant fields with no writer observed in the repository. They fall outside the strict definition. In the other 14 cases, the flagged data was classified as user-supplied. [Static counts](../../data/policy-shape-clusters.csv) and [follow-up outcomes](../../data/policy-verification-aggregate.csv).

## Limits

The follow-up sample is small, the interval is wide, and the estimate covers only the selected shape in repositories that loaded fully. Column-name heuristics can miss application-controlled values. Related templates can recur in the corpus, and repository markers can overlap. Execution covered pinned source in an isolated environment. Production policy and configuration may differ.

The Supabase User Management example is sound as shipped for the behavior studied. Its profile fields are intended for that example's ownership model. The risk appears when an application extends the example with fields governed by its server while retaining the original client-write permissions.

## What it means for builders and agents

Treat values that govern access, billing, or balances as part of the application's authorization contract. When extending a profile schema, review who may write the new fields and verify both that user-owned changes still work and that application-controlled fields stay protected.
