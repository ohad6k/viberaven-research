# VibeRaven Research

Part of [VibeRaven](https://github.com/ohad6k/VibeRaven) · [viberaven.dev](https://viberaven.dev) · Run the checks behind these studies on your own app: `npx viberaven check`

Studies of repair history, access policy verification, copied source code, provider incidents, and schema loading. Each study describes its sample, counting rules, and limits. Use the [data dictionary](data/README.md) to work with the accompanying CSVs.

## Findings

| Study | Headline finding | Method and scope |
| --- | --- | --- |
| [Fix commits](studies/fix-commits/README.md) | **3,011 fix-labeled commits** | Mined pinned public Git histories from 402 repositories across nine domains. Counts describe identifiable repairs in the selected histories. |
| [Policy shapes and executed verification](studies/policy-shapes/README.md) | **About 4.5% estimated** | Extrapolated strict runtime confirmations to the fully loaded cohort of 749 repositories. The interval is wide and applies to one policy shape. |
| [Most-copied sources](studies/agent-sources/README.md) | **229 repositories with verbatim matches** | The leading source was the Supabase User Management example family. Public search, forks, and saved Git snapshots give a lower bound. |
| [Provider incidents](studies/incidents/README.md) | **150 incident records** | Classified public first-party reports and updates from six products. Coverage varies by provider and source. |
| [Why auth and deployment fixes recur](studies/auth-refixes/README.md) | **98 of 117 candidate pairs had an identifiable cause** | Read paired changes from the fix-commit ledger. Labels reflect evidence in Git history. |
| [Provider-neutral schema loading pilot](studies/neutral-loading-pilot/README.md) | **39 of 40 repositories loaded fully** | Loaded migrations for a selected PostgreSQL cohort in fresh PGlite instances. The outcome measures schema loading. |
| [Expanded provider-neutral loading](studies/neutral-loading-expanded/README.md) | **169 of 200 repositories loaded fully** | Aggregated the pinned, stratified benchmark run. Identity mapping was measured separately. |
| [Upstream fixes](studies/upstream-fixes/README.md) | **14 fixes sent, 0 merged** | Counted recorded submissions and merge outcomes in the frozen upstream ledger. |

## Method

The studies use different units of analysis. A commit describes a change in Git, a match describes observed text, an incident describes a public report, and a benchmark result describes the pinned code and conditions tested. Where an estimate uses a subsample, the study states both the subsample and the population to which it was extrapolated. The fix-commit aggregate uses the original cohort and the public row export uses the disclosure-reviewed subset.

## How to cite

VibeRaven. (2026). *VibeRaven Research* [Research collection]. For a specific result, include the study title, the file path, and a GitHub permalink to the exact revision. Machine-readable metadata is in [CITATION.cff](CITATION.cff).

VibeRaven's original reports and data annotations are available under [CC BY 4.0](LICENSE). Linked source material retains its own terms.

Tool: npx viberaven · https://viberaven.dev
