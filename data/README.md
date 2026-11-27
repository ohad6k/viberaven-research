# Data dictionary

These files are UTF-8 CSVs with headers. A blank value means the measurement is unavailable, inapplicable, or withheld as specified below. A zero is a recorded count. Schema and provider incident data describe pinned study samples.

## Fix commits

[fixcommits.csv](fixcommits.csv) contains one retained public fix candidate per Git commit. The full-cohort tables include the original benchmark labels. Use the [fix-commit study](../studies/fix-commits/README.md) for selection, audit precision, and cohort differences.

| Field | Meaning |
| --- | --- |
| `commit` | GitHub identifier in `owner/repo@sha` form. The SHA is full length. |
| `date` | ISO 8601 timestamp from the Git history, with its recorded offset. |
| `domain`, `subclass` | Primary repair classification selected by the study. |
| `days_to_fix` | Fractional days between the attributed earlier change and the fix. Blank if attribution was unavailable. |
| `test_added` | `true` if the diff adds an assertion-bearing test file or case, `false` if no such addition was detected. Blank if indeterminate. |
| `refixed` | `true` if the recurrence heuristic matched a later repair or reversal in observed history, `false` if it did not. Blank if indeterminate. Follow-up length varies. |

[fixcommits-summary.csv](fixcommits-summary.csv) has one row per domain and an `all` row. `label` is the human-readable domain. `fix_commits` counts labels and `repos` counts distinct repositories within that group. `median_days_to_fix` uses `days_to_fix_known` observations. `test_added` and `test_known` are the numerator and denominator for test addition. `refixed` and `refix_eligible` are the numerator and denominator for known outcomes with at least 30 days of follow-up. The row export lacks follow-up length and covers a different set, so use these published aggregate fields for that rate. Repository counts can overlap across domains.

[fixcommits-subclasses.csv](fixcommits-subclasses.csv) counts `fix_commits` per `domain` and `subclass` in the full cohort.

## Policy shapes and runtime verification

[policy-shape-clusters.csv](policy-shape-clusters.csv) records a named `measure`, qualifying `repositories`, the eligible `denominator`, and `percent` on a percentage scale. A repository can match multiple static shapes. [policy-verification-aggregate.csv](policy-verification-aggregate.csv) records a `measure` and its overall count (`all_20`) plus the counts in the builder-marker sampling strata (`lovable_10`, `not_lovable_10`). The server-writer criterion defines strict confirmations. See the [policy study](../studies/policy-shapes/README.md).

## Most-copied sources

[agent-sources.csv](agent-sources.csv) records one named source family per row. `rank` is the position in the study, so omitted entries can leave gaps. `source` and `type` describe the source. `maintainer` is its public account or organization and `url` points to the example, starter, or template. `last_update_utc` is the source update time observed during research. It is recorded in UTC.

`verbatim_repos_lower_bound` counts distinct destination repositories with observed matches. `verbatim_nonfork_repos` counts those classified as non-forks by the study. `full_rls_policy_repos` and `full_webhook_handler_repos` count destination repositories with complete matches in those categories. Counts can overlap across columns and source families. See the [source study](../studies/agent-sources/README.md).

## Incidents

[incidents.csv](incidents.csv) has one record per source incident.

| Field | Meaning |
| --- | --- |
| `date` | Incident date assigned from the linked source timeline or account. |
| `product` | Product named by the source. |
| `source_url`, `source_type` | Public company or status link and type of account. The first-person customer report has its link withheld. |
| `domain`, `impact_types` | Primary study domain and pipe-delimited impact tags. Multiple tags can apply. |
| `severity` | Severity as recorded in the study, which preserves provider or author terminology. |
| `time_to_fix_minutes_from_first_status_update` | Elapsed minutes from first status update to resolution where available. |
| `predeploy_check_verdict` | Study judgment about application-side checks. `partly` indicates a check could inform part of the risk and `no` indicates the documented event is outside check scope. |

See the [incident study](../studies/incidents/README.md) for coverage and timing limits.

## Authentication and deployment repeat repairs

[authstudy-causes.csv](authstudy-causes.csv) counts `pairs` by `cause_id` and readable `cause`. The unit is an original fix paired with a later candidate change. Each pair has one label. `different` indicates no same-fault recurrence was identified and `unresolved` indicates insufficient cause evidence. See the [repeat-repair study](../studies/auth-refixes/README.md).

## Provider-neutral loading

[orm-loads-summary.csv](orm-loads-summary.csv) aggregates the pilot by ORM or `all`. `repos` counts candidates in the `group`, `full_loads` counts successful loads, and `partial_or_failed` combines other outcomes. `tables` and `foreign_keys` count discovered application catalog objects. `identity_mappings` counts repositories with a discovered mapping. `median_load_seconds` uses timed attempts in the group.

[orm-loads-expanded.csv](orm-loads-expanded.csv) aggregates the expanded benchmark by `group` using the stated star bands. `repos`, `full_loads`, `partial_loads`, and `failed_loads` count repositories. `median_load_seconds` is supplied for the pooled sample.

[orm-identity-expanded.csv](orm-identity-expanded.csv) has one row per `library`. `repos_with_library` is the library-specific denominator and `repos_with_mapping` is its numerator. One repository can be observed with more than one library. See the [pilot](../studies/neutral-loading-pilot/README.md) and [expanded study](../studies/neutral-loading-expanded/README.md).

## Upstream fixes

[upstream-fixes-summary.csv](upstream-fixes-summary.csv) has the recorded totals for `fixes_sent` and `fixes_merged`. See the [upstream ledger study](../studies/upstream-fixes/README.md).
