# Screenshot Evidence Guide

## Purpose

This directory will hold **original, sanitized screenshots** captured during the Wazuh SOC Home Lab. The current repository contains a ZIP archive with a project infographic, but not a complete collection of original terminal or Wazuh dashboard captures.

## Recommended Screenshot Sequence

| Filename | Evidence to capture |
| --- | --- |
| `01-ubuntu-wazuh-install.png` | Ubuntu / Wazuh deployment |
| `02-wazuh-dashboard.png` | Manager dashboard operational |
| `03-agent-001-active.png` | macOS endpoint enrolled |
| `04-agent-connection.png` | Agent connectivity |
| `05-sudo-alert.png` | Privileged-command event |
| `06-process-investigation.png` | Process and port investigation |
| `07-fim-dashboard.png` | File integrity monitoring alerts |
| `08-sha256-baseline.png` | Hash verification baseline |
| `09-file-restore-verification.png` | Restored files hash checks |
| `10-agent-002-active.png` | Windows endpoint enrolled |
| `11-defender-test-alerts.png` | Defender EICAR test alert |
| `12-process-auditing-4688.png` | Process creation audit |
| `13-custom-rule.png` | Custom Wazuh detection rule |
| `14-active-response-log.png` | Active Response log evidence |

## Privacy and Accuracy

- Remove real passwords, secrets, API tokens, and identifying customer information.
- Keep meaningful technical context such as event ID, rule ID, timestamp, and detection result.
- Label conceptual overview graphics as illustrations, not forensic evidence.
- Only add captions for screenshots you actually captured.
- Do not interpret logging of an Active Response trigger as proof of successful process termination.

## Displaying Evidence in README

After uploading a file into `screenshots/`, embed it using this Markdown:

```markdown
![Wazuh FIM alert for a controlled file modification](screenshots/07-fim-dashboard.png)
```

Images must exist at the exact path and filename shown for GitHub to display them.
