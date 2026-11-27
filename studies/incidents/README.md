# Provider production incidents

## Question

What kinds of production incidents appear in public provider reports, and how much of that sample could an application-side check plausibly address?

## Data

The corpus contains 150 records across six products. It combines 147 provider status entries selected for incident severity with two company incident accounts and one first-person customer report. Scheduled maintenance was excluded. The customer report is an account from the affected party, without independent corroboration in the study.

## Method

Each record received a domain, available severity, and impact labels that can overlap. Where both timestamps were available, duration ran from the first status update to the resolved update. The pre-deploy classification is a retrospective judgment about application-side checks, informed by the available report.

## Results

| Metric | Result | Denominator |
| --- | --- | --- |
| Largest domain, environment and deployment | 66 incident records | 150 records |
| Median time from first update to resolved update | 53 minutes | 149 records with a recorded interval |
| Application-side pre-deploy check could partly help | 2 records (1.3%) | 150 records |

The [incident data](../../data/incidents.csv) includes normalized fields and links to the public company and status sources. The single customer report is represented with an empty source URL.

## Limits

Status reporting and selection differ by provider, so observed record counts cannot rank provider reliability. Reported duration may miss time before the first update. Many records concern provider-operated infrastructure, which limits what a source or pre-deploy check can cover. Partial applicability is a reviewer judgment with no counterfactual test.

## What it means for builders and agents

Use pre-deploy checks to cover application changes and configuration, then use incident response, monitoring, and recovery plans to cover production dependencies and provider outages.
