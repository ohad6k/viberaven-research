# Most-copied sources in public repositories

## Question

Which public examples, starters, and templates have the most observed verbatim matches?

## Data

The source inventory tracked 167 GitHub candidates, including 127 with public source paths read. The study used public code search, fork results, and saved Git code from 1,835 repositories. Those discovery channels overlap and reach different subsets.

## Method

The study compared distinctive fragments, complete policies, and webhook functions against the source inventory. Comparison normalized line endings and preserved spelling and indentation within the text. It counted distinct destination repositories per source family and reported a non-fork count separately. Related sources can share code and match the same destination.

## Results

The Supabase User Management example family led the study with verbatim matches in 229 distinct repositories, including 135 with a full policy match. Among the benchmark's top 25 sources, 18 had a full policy or webhook function match in another repository. The [ranked source data](../../data/agent-sources.csv) contains names, maintainer accounts, source URLs, and match counts for the entries cleared for disclosure. Rank follows the benchmark's ordering.

The Supabase User Management example is sound as shipped for the behavior examined in the [policy study](../policy-shapes/README.md). A copied policy can need a fresh review when the receiving app adds its own fields or changes who may write them.

## Limits

Counts are lower bounds from incomplete public indexes and saved snapshots. There is no common denominator for a population-wide copying rate. A verbatim match can arise through a shared upstream source. The method cannot identify who copied the code, whether an agent participated, or which route led to a match.

## What it means for builders and agents

Keep a source reference for borrowed code and reassess its assumptions when the app extends it. For reusable examples, state which parts of the behavior depend on the sample's schema or application lifecycle.
