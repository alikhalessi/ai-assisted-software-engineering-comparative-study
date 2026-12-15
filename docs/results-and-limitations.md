# Results and limitations

## Shared browser checks (historical recorded outcomes)

| Scenario | Vibe | God Mode | SDD |
| --- | --- | --- | --- |
| Four level-specific missions with visible examples | Pass | Pass | Pass |
| Independent selection of two meanings sharing a spelling | Fail | Pass | Pass |
| Correct completion of two exercise groups and guest reload persistence | Pass | Pass | Pass |

These are the three shared guest-browser checks recorded on 14 October 2026. They did not demonstrate wrong-answer feedback, authenticated cloud persistence, comprehensive mobile usability or security.

## Observed failures and recoveries

- Vibe's original source suite retained an incorrect assumption that each record had a unique written spelling; four assertions failed. Its build and typecheck passed in the separate audit.
- God Mode initially made the same assumption but corrected it during development.
- SDD clarified the distinction before implementation, yet initially had login-discoverability and authentication-redirect defects. These were subsequently corrected; some confirmation was human-reported rather than independent end-to-end testing.

## Threats to validity

| Threat | Consequence |
| --- | --- |
| Sequential execution | Later conditions benefited from earlier discoveries |
| Scope expansion | Conditions did not begin with identical fully specified requirements |
| Non-equivalent source suites | Pass fractions cannot rank overall quality |
| Narrow common suite | Findings apply only to the tested behavior |
| Single developer and task | No population-level inference |
| Incomplete prompt/model records | Exact replication of agent behavior is not established |
| No reliable effort instrumentation | No time or productivity ranking |
| Incomplete security and usability testing | No comprehensive assurance claim |

The findings are descriptive. A future study should distinguish the method's effects from developer learning, prompt differences, model variation and evolving requirements.

## Visual summary of the common browser checks

```mermaid
flowchart LR
  A["Vibe Coding: 2 of 3"]
  B["God Mode: 3 of 3"]
  C["SDD: 3 of 3"]
  D["Common historical suite: three guest-browser checks"] --> A
  D --> B
  D --> C
  A --> N["Descriptive observations only"]
  B --> N
  C --> N
```

All three methods passed their independent TypeScript and build checks. The diagram shows the same three browser scenarios, not a score for overall quality or productivity. No new test run was performed.
