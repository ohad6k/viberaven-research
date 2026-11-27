# Fix commits in public app histories

## Question

Which app failures leave an identifiable repair in Git, and how often do those repairs add tests or get revised?

## Data

The benchmark labeled 3,011 commits in 402 repositories across nine domains. A pinned corpus contributed 986 commits from 163 repositories. GitHub code and commit search contributed another 2,025 commits from 239 repositories. Inclusion required app and stack signals and an AI builder or agent signal. A signal at repository level establishes tool presence and leaves authorship of individual changes uncertain.

## Method

The study compared each candidate's message and parent diff, chose the strongest domain and subclass evidence, and deduplicated by full SHA. Fix age uses the time between the commit attributed by Git history and the fix. Changed lines were attributed with blame. For certain SQL additions, a matching prior definition supplied a line to attribute. Test detection required an assertion in a newly added test file or a newly added case.

The recurrence heuristic looked for a revert, restoration of the parent file, or a later same-domain repair of a line attributed to the original fix. The headline recurrence measure uses rows with a known recurrence outcome and at least 30 days of observation through the history pin.

## Results

| Metric | Result | Denominator |
| --- | --- | --- |
| Median time to fix | 2.3 days | 1,866 commits with an attributable starting point |
| Test added in the same commit | 18.3% | 547 of 2,997 commits with a known test flag |
| Later repair or reversal | 6.5% | 134 of 2,047 commits with a known outcome and adequate follow-up |
| Labels judged correct | 85% | 17 of 20 randomly sampled corpus labels were judged correct after reading the message and diff |

The [domain summary](../../data/fixcommits-summary.csv) and [subclass counts](../../data/fixcommits-subclasses.csv) cover the original cohort. The [row export](../../data/fixcommits.csv) contains 2,960 commits from 398 repositories after disclosure and label review.

## Limits

Search ranking, capped history review, and repository eligibility influence what gets observed. The small manual audit leaves substantial uncertainty around label precision. A line's Git history can date earlier edits instead of the first failure. The recurrence rule can miss changes across files and can count improvements to a previously valid fix. The history alone cannot establish deployed behavior or a passing regression test.

## What it means for builders and agents

Record a repair in terms of the behavior that changed, keep a regression assertion alongside it, and preserve a reproducible observation from before and after the fix. Use the domain breakdown to choose checks relevant to the app's actual stack.
