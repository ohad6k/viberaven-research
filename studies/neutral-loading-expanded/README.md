# Expanded provider-neutral schema loading

## Question

How often does the schema load complete in a larger, stratified sample, and how often does source analysis find identity mappings for observed auth libraries?

## Data

The frozen sample contains 200 pinned public repositories. It includes 140 with fewer than 1,000 GitHub stars and 60 with at least 1,000. The analysis uses the verified measurement file for this cohort.

## Method

The loader selected and applied PostgreSQL migrations or generated schema SQL in an isolated database. Load status records complete, partial, or failed application. Timing uses each verified row's load duration, including partial and failed attempts. For each auth library, the mapping denominator is the number of repositories in which the library was identified. The numerator requires an identity mapping attributed to that library.

## Results

| Cohort | Complete | Partial | Failed |
| --- | --- | --- | --- |
| All 200 | 169 (84.5%) | 6 | 25 |
| Under 1,000 stars (140) | 121 (86.4%) | 2 | 17 |
| At least 1,000 stars (60) | 48 (80.0%) | 4 | 8 |

Median load time was 1.197 seconds over 200 attempts. Among 31 incomplete loads, the most common recorded causes were unsupported or unresolved Drizzle schema projection (8), a missing table or relation (6), and ambiguous migration or schema selection (6). [Load outcomes](../../data/orm-loads-expanded.csv).

| Auth library | Mappings / repositories with library |
| --- | --- |
| Auth.js | 16 / 19 |
| Clerk | 13 / 20 |
| Better Auth | 34 / 52 |
| Lucia | 0 / 2 |
| Supabase Auth | 12 / 15 |
| Custom JWT | 32 / 56 |

[Identity mapping counts](../../data/orm-identity-expanded.csv).

## Limits

Star bands describe how the sample was stratified. Differences between bands and the pilot can reflect sample composition and benchmark revision. The same repository can contribute to multiple auth-library denominators. Small library counts give imprecise rates. Source mappings do not exercise login or request authorization in a deployed environment.

## What it means for builders and agents

Make the intended schema and migration history discoverable when a repository has multiple candidates. Record which identity library and mapping the application actually uses, then verify the behavior with an application caller.
