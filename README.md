# Wazuh SOC Home Lab
### Endpoint Detection · Threat Hunting · Incident Response

**Security Operations Portfolio Project | Leah Tarbert**

A hands-on blue team lab designed to develop practical experience with **SIEM monitoring, endpoint telemetry, file integrity monitoring (FIM), alert triage, detection engineering, forensic validation, and incident recovery** across macOS and Windows endpoints.

> **Lab scope:** All testing took place on personally controlled systems and virtual machines. Events were simulated using controlled activity and harmless test files. This project documents an educational lab, not a production deployment or an actual intrusion.

## Project Highlights

| Component | Implementation / Investigation |
| --- | --- |
| **SIEM platform** | Wazuh 4.14.11 on an Ubuntu ARM64 virtual machine |
| **Endpoints** | macOS agent **001** and Windows ARM64 agent **002** |
| **Virtualization** | Apple silicon Mac, Parallels, Ubuntu Server, Windows VM |
| **Agent communication** | Enrollment and encrypted agent communication over TCP **1514** |
| **Privilege activity** | Sudo-related alerts, Wazuh rules **5401** and **5404** |
| **File integrity monitoring** | Controlled file changes, renames and deletion; rules **550**, **553**, **554** |
| **Antivirus telemetry** | Windows Defender test-file detection and quarantine; alerts **62123**, **62124** |
| **Process auditing** | Windows event **4688** and lab-specific custom rule **100100** |
| **Forensic validation** | SHA-256 baselines, evidence review and verification of **three restored files** |

**Evidence boundary:** Alert detection, investigation, and file restoration were exercised. An Active Response workflow was explored and its logging checked, but **automated process termination and full attacker eradication were not independently demonstrated**.

## 1. Goals

1. Deploy an endpoint monitoring and alerting platform in a controlled home lab.
2. Enroll and troubleshoot agents across multiple operating systems.
3. Generate safe, reproducible telemetry and analyze corresponding alerts.
4. Investigate file integrity events using logs and cryptographic hashes.
5. Practice and document evidence preservation and file recovery.

## 2. Lab Architecture

![Wazuh SOC home lab architecture showing macOS and Windows agents reporting to the Ubuntu Wazuh server](assets/lab-architecture.svg)

*Architecture illustration based on the documented lab configuration. Original system screenshots will be displayed in the evidence gallery after extraction and upload.*


```text
Apple Silicon Mac
│
├── macOS host
│   └── Wazuh Agent 001
│
└── Parallels virtual machines
    ├── Ubuntu Server ARM64
    │   ├── Wazuh Manager
    │   ├── Wazuh Indexer
    │   └── Wazuh Dashboard
    │
    └── Windows ARM64
        ├── Wazuh Agent 002
        └── Windows Defender

macOS + Windows endpoint telemetry
               │
               ▼
         Wazuh Manager
               │
               ▼
        Rules and Indexing
               │
               ▼
       Dashboard and Triage
               │
               ▼
       Analyst Investigation
```

The lab used private internal networking between the Wazuh manager and monitored endpoints. Specific addresses have been intentionally omitted from this public portfolio for security and privacy.

## 3. Build Process and Investigations

### Phase 1 — Environment Setup and Wazuh Deployment

- Configured Ubuntu ARM64 in Parallels on an Apple silicon Mac.
- Deployed the Wazuh components and accessed the dashboard.
- Troubleshot configuration issues while bringing up the manager and endpoints.

**Evidence to add:** Ubuntu installation and Wazuh dashboard screenshots.

### Phase 2 — macOS Agent Enrollment

- Installed and enrolled the macOS endpoint as **Agent 001**.
- Validated agent connectivity and communication over TCP **1514**.
- Reviewed Wazuh rules and XML configuration while troubleshooting endpoint telemetry.

**Evidence to add:** Active agent view and connection verification.

### Phase 3 — Privileged Activity and Process Investigation

- Generated controlled privileged-command events and reviewed alerts associated with rules **5401** and **5404**.
- Investigated running processes and listening ports on the endpoint.
- Compared observed sudo-related behavior with **MITRE ATT&CK T1548.003: Sudo and Sudo Caching**, where supported by the event evidence.

**Evidence to add:** Sudo alerts and process investigation.

### Phase 4 — File Integrity Monitoring and Forensics

- Established SHA-256 baseline hashes for test files.
- Performed controlled modifications to `finance.txt`, renaming of `employees.txt`, and deletion of `inventory.txt`.
- Investigated FIM events associated with Wazuh rules **550**, **553**, and **554**.
- Filtered relevant alerts using the Wazuh search expression:

```text
agent.id:001 AND rule.groups:syscheck
```

- Compared evidence against baselines and verified restoration of **three test files** from backups.

**Evidence to add:** FIM dashboard, initial hashes, and restoration verification.

### Phase 5 — Windows Enrollment and Defender Detection

- Enrolled a Windows ARM64 virtual machine as **Agent 002**.
- Used the industry-standard harmless **EICAR** antivirus test string to exercise Windows Defender alerting and quarantine.
- Observed alerts **62123** and **62124** in Wazuh and recorded an approximately **11-second** detection-to-quarantine interval during the test.

**Evidence to add:** Windows agent status and Defender/Wazuh alerts.

### Phase 6 — Windows Process Auditing and Active Response Exploration

- Enabled Windows process creation auditing for event **4688**.
- Tested lab-specific rule **100100** using Notepad process activity.
- Explored an Active Response workflow and verified associated logging after configuring its trigger.

**Limitation:** A logged response trigger does not itself establish that automated process termination, containment, or eradication succeeded.

**Evidence to add:** Event 4688, custom rule, and response logs.

## 4. Detection and Investigation Results

| Scenario | Evidence | Observed outcome |
| --- | --- | --- |
| Privileged command | Sudo-related Wazuh events | Detected and investigated |
| File modification | `finance.txt`, rule **550** | Detected and hash-checked |
| File rename | `employees.txt`, rules **553 / 554** | Detected and reviewed |
| File deletion | `inventory.txt`, rule **553** | Detected and reviewed |
| Antivirus test | Defender events, Wazuh **62123 / 62124** | Detected and quarantined |
| Process creation | Windows **4688**, custom rule **100100** | Logged and investigated |
| Recovery verification | SHA-256 baselines and backup comparison | **3 of 3** files verified |

> **MITRE ATT&CK context:** ATT&CK mapping describes a technique associated with observed behavior. It does not imply the activity was malicious or that a real adversary was present.

## 5. Visual Evidence and Screenshot Gallery

The lab was documented across six investigative phases. The image below is an **architecture illustration**, not a terminal or Wazuh dashboard screenshot. The original screenshot files are **not yet present as individual images in this GitHub repository**; they are still to be extracted and uploaded from the saved lab materials.

![Architecture overview of macOS and Windows agents communicating with Wazuh](assets/lab-architecture.svg)

### Original Evidence Checklist

| Phase | Original screenshots to upload | What they should demonstrate |
| --- | --- | --- |
| **1 · Platform deployment** | `01-ubuntu-wazuh-install.png`, `02-wazuh-dashboard.png` | Ubuntu server installation and working Wazuh dashboard |
| **2 · Agent enrollment** | `03-agent-001-active.png`, `04-agent-connection.png` | macOS agent status and successful telemetry connection |
| **3 · Privilege monitoring** | `05-sudo-alert.png`, `06-process-investigation.png` | Sudo events and process investigation |
| **4 · File integrity monitoring** | `07-fim-dashboard.png`, `08-sha256-baseline.png`, `09-file-restore-verification.png` | FIM alerts, baseline hashes, and recovery verification |
| **5 · Windows monitoring** | `10-agent-002-active.png`, `11-defender-test-alerts.png` | Windows agent enrollment and safe antivirus test alerts |
| **6 · Detection engineering** | `12-process-auditing-4688.png`, `13-custom-rule.png`, `14-active-response-log.png` | Process auditing, custom rule, and response logs |

[**Screenshot capture, upload, and redaction guide**](docs/SCREENSHOT_GUIDE.md)

> **Evidence integrity:** Do not substitute illustrative graphics for original screenshots. The existing ZIP archives are not embedded by GitHub's README renderer. To show original evidence inline, upload the image files to a `screenshots/` folder and link to them from this page.

## 6. Skills Demonstrated

**Security operations:** SIEM monitoring, alert triage, log investigation, endpoint detection, incident response concepts

**Detection and forensics:** FIM, SHA-256 verification, Windows Defender, Windows Event 4688, rule analysis, MITRE ATT&CK

**Systems and networking:** Ubuntu Linux, macOS, Windows ARM64, Parallels virtualization, agent enrollment, TCP connectivity troubleshooting

**Documentation:** Repeatable lab steps, evidence interpretation, findings, limitations, and remediation planning

## 7. Lessons Learned

- Reliable detections depend on correct agent enrollment, event collection, and rule matching.
- File integrity alerts become more useful when correlated with preserved SHA-256 baselines.
- A triggered alert should not automatically be treated as evidence of malicious intent.
- Response logging is not proof that a response action successfully contained a threat.
- Recovery should be verified with evidence rather than assumed from a successful copy operation.

### Next Improvements

- Upload original sanitized screenshots with context and captions.
- Verify Active Response actions end-to-end in a controlled test.
- Add repeatable test cases and a structured incident report.
- Improve evidence organization and document the limitations of each simulation.

## About Me

I'm **Leah Tarbert**, a telecommunications and cybersecurity professional interested in security operations, detection engineering, and secure systems. I build hands-on labs to connect my networking experience with practical investigation, automation, and incident response skills.

[**View my GitHub profile**](https://github.com/dabomturtle8902-lang)

---

*Educational home lab. Wazuh and other referenced product names are owned by their respective organizations.*
