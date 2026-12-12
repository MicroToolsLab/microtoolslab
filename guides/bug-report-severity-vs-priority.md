# Bug report severity vs priority: a practical QA guide

Severity describes the impact of a defect. Priority describes how soon the team should address it. They are separate decisions: a typo on a launch page can be urgent without being technically severe.

## Example severity scale

| Level | Impact |
| --- | --- |
| Critical | Core workflow unavailable, data loss or serious security impact |
| High | Major workflow broken with no reasonable workaround |
| Medium | Workflow impaired but a reasonable workaround exists |
| Low | Minor visual or usability defect |

Adapt this scale to your team's risk policy. Report suspected security vulnerabilities privately through the appropriate disclosure channel.

## Four fictional triage examples

| Defect | Severity | Suggested priority | Reason |
| --- | --- | --- | --- |
| Checkout fails for every customer | Critical | Immediate | Core revenue workflow blocked |
| Wrong campaign headline on launch day | Low | High | Time-sensitive public communication |
| Export fails for an unsupported legacy configuration | High for affected users | Assess | Determine exposure and workaround before scheduling |
| Misaligned icon on settings page | Low | Low | No meaningful workflow impact |

Priority depends on exposure, deadlines, contractual obligations, available workarounds and business risk. These examples are not universal rules.

## Copyable triage template

```markdown
### Impact
Affected users / workflows:
Frequency and scope:
Workaround:
Data or security risk:

### Triage
Suggested severity:
Suggested priority:
Reason:
Evidence:
Owner / next review:
```

Record observed facts separately from assumptions. Revisit priority when new evidence arrives.

## Free QA resources

- [Bug report checklist](../templates/bug-report-checklist.md)
- [Reusable Markdown bug report template](../templates/bug-report.md)
- [Practical bug report examples](bug-report-examples.md)
- [Free browser-based bug report builder](https://microtoolslab-delivery.microtoolslab.workers.dev/tools/bug-report-builder)

For offline screenshot annotation and structured exports, [request free beta access to Bug Report Generator](https://github.com/MicroToolsLab/microtoolslab/issues/new?template=beta.yml). No payment required during beta.

Free for personal and commercial use.
