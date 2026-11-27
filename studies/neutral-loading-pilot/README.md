# Provider-neutral schema loading pilot

## Question

Can a PostgreSQL schema from a Next.js project using Prisma or Drizzle load into an isolated environment, and can static analysis identify its request identity mapping?

## Data

The selected sample contained 40 public repositories at pinned commits, with Next.js application code and PostgreSQL evidence for Prisma or Drizzle.

## Method

A fresh PGlite instance loaded each project's checked-in migrations or SQL generated from its ORM schema. Complete meant the chosen migrations finished and the catalog contained an application table. Timing included discovery, startup, any needed SQL generation, and migration application. Source collection, tool installation, catalog reading, and identity scanning were outside the timed interval. Identity discovery used application source.

## Results

| Metric | Result | Denominator |
| --- | --- | --- |
| Complete schema loads | 39 (97.5%) | 40 repositories |
| Median load time | 1.821 seconds | 40 timed attempts, including the failure |
| Request identity mapping found | 17 (42.5%) | 40 repositories scanned |

The [aggregate data](../../data/orm-loads-summary.csv) includes ORM breakdowns and counts of application tables and foreign keys.

## Limits

This was a selected ORM and app cohort. One migration history depended on a provider-specific schema and failed in the neutral environment. Load completion covers the selected schema and compatibility adaptations. Identity mapping observed in code needs separate execution to establish request behavior, cookie handling, or token validity.

## What it means for builders and agents

Use a fresh database to check that migrations build the intended catalog. Validate identity plumbing and provider-specific dependencies separately before drawing conclusions about application behavior.
