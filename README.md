# PikaRoot — Educational Malware Analysis Lab

![Purpose](https://img.shields.io/badge/Purpose-Cybersecurity%20Education-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4)
![Runtime](https://img.shields.io/badge/Runtime-Python%20%7C%20PyInstaller-3776AB)
![Safety](https://img.shields.io/badge/Specimen-Inert%20Simulator-success)

PikaRoot is an intentionally non-destructive ransomware simulator designed for hands-on malware analysis and cybersecurity training. It is distributed as a PyInstaller-packaged Python application that resembles a suspicious Windows executable and challenges students to investigate it using a structured, evidence-driven approach.

The lab covers the complete analysis lifecycle, from preserving the original specimen to producing a professional malware analysis and indicators of compromise (IOC) report.

> **Core principle:** An embedded string, configuration value, or capability match is not proof of observed behavior. A conclusion must be supported by evidence.

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [Safety and Scope](#safety-and-scope)
- [Lab Requirements](#lab-requirements)
- [Analysis Workflow](#analysis-workflow)
- [Recommended Tools](#recommended-tools)
- [Student Deliverables](#student-deliverables)
- [Final Challenge](#final-challenge)

## Learning Objectives

By completing this lab, students will be able to:

- Preserve and fingerprint an unknown Windows executable.
- Perform static PE analysis and identify packaging and runtime characteristics.
- Understand the structure of PyInstaller archives and Python bytecode.
- Recover and interpret application configuration using reverse-engineering tools.
- Identify and classify potential host-based, network-based and file-based IOCs.
- Conduct controlled dynamic analysis using filesystem, registry, process and network monitoring.
- Distinguish packaging artifacts and simulated capabilities from actual runtime behavior.
- Correlate static and dynamic evidence and produce a professional analysis report.

## Safety and Scope

PikaRoot is intended for **defensive security education, malware analysis, and research in an authorized laboratory**.

According to the training guide, the specimen is intentionally inert: it simulates ransomware-like activity without encrypting files, installing persistence, terminating processes, inhibiting recovery, executing system commands, or communicating with a command-and-control server.

Nevertheless, treat the executable as an unknown specimen until your analysis confirms its behavior.

- Use a disposable Windows analysis VM and create a clean snapshot.
- Isolate the VM from production networks and sensitive host data.
- Avoid unnecessary shared folders and unrestricted Internet access.
- Prepare monitoring tools before controlled dynamic analysis.
- Revert to the clean snapshot when the exercise is complete.
- Do not upload confidential specimens or recovered code to public analysis services.

## Lab Requirements

| Requirement | Recommendation |
| --- | --- |
| Operating system | Windows 10 or Windows 11 analysis VM |
| Virtualization | VMware Workstation or an equivalent isolated lab environment |
| Specimen | `PikaRoot_Sample.exe` |
| Documentation | PikaRoot Educational Malware Analysis Guide |
| Tools | Static analysis, Python reverse engineering, and dynamic monitoring tools listed below |
| Knowledge | Basic Windows internals, files, processes, registry, and networking |

The sample's exact file hash depends on the executable build. Calculate and record the SHA-256 of the specimen you receive rather than relying on a predefined value.

## Analysis Workflow

```mermaid
flowchart TD
    A[Evidence Preservation] --> B[Static Analysis]
    B --> C[Package Identification]
    C --> D[Archive and Bytecode Analysis]
    D --> E[Configuration and IOC Review]
    E --> F[Controlled Dynamic Analysis]
    F --> G[Evidence Correlation]
    G --> H[Final Malware Analysis Report]
```

| Phase | Objective | Expected Output |
| --- | --- | --- |
| 1. Evidence preservation | Identify the specimen and document its integrity | SHA-256 and basic file metadata |
| 2. Static analysis | Inspect the PE structure, strings and capability indicators | Initial observations and candidate IOCs |
| 3. Package identification | Identify the packaging technology and runtime | Evidence-based packaging hypothesis |
| 4. Archive and bytecode analysis | Examine the packaged application and recovered logic | Source or bytecode analysis notes |
| 5. Configuration review | Identify relevant embedded artifacts | Categorized candidate IOCs |
| 6. Dynamic analysis | Observe runtime behavior in the isolated lab | Process, filesystem, registry and network observations |
| 7. Evidence correlation | Compare embedded indicators with observed activity | Static versus dynamic evidence matrix |
| 8. Reporting | Communicate findings and limitations | Final malware analysis report |

## Recommended Tools

The following tools are used or discussed in the accompanying training guide. Choose local tools when possible to keep specimens inside the analysis environment.

| Analysis Stage | Tools |
| --- | --- |
| File hashing and metadata | PowerShell `Get-FileHash`, [Sigcheck](https://learn.microsoft.com/sysinternals/downloads/sigcheck) |
| Static PE analysis | [Detect It Easy](https://github.com/horsicq/Detect-It-Easy), [PEStudio](https://www.winitor.com/) |
| String analysis | [Sysinternals Strings](https://learn.microsoft.com/sysinternals/downloads/strings), [FLOSS](https://github.com/mandiant/flare-floss) |
| Capability identification | [capa](https://github.com/mandiant/capa) |
| Python package analysis | [PyInstaller](https://pyinstaller.org/), [pyinstxtractor-ng](https://github.com/pyinstxtractor/pyinstxtractor-ng), [pydecipher](https://github.com/mitre/pydecipher) |
| Python bytecode analysis | [pycdc / pycdas](https://github.com/zrax/pycdc), [xdis](https://github.com/rocky/python-xdis) |
| Process and filesystem monitoring | [Process Monitor](https://learn.microsoft.com/sysinternals/downloads/procmon), [Process Explorer](https://learn.microsoft.com/sysinternals/downloads/process-explorer) |
| Registry and persistence review | [Regshot](https://github.com/Seabreg/Regshot), [Autoruns](https://learn.microsoft.com/sysinternals/downloads/autoruns) |
| Network monitoring | [FakeNet-NG](https://github.com/mandiant/flare-fakenet-ng), [Wireshark](https://www.wireshark.org/), [TCPView](https://learn.microsoft.com/sysinternals/downloads/tcpview) |
| Detection engineering (optional) | [YARA](https://github.com/VirusTotal/yara) |

The full training guide also discusses alternative analysis tools and troubleshooting paths.

## Student Deliverables

Students should submit an individual report containing:

- **Evidence preservation:** Sample filename, SHA-256, size, file type, architecture and signature status.
- **Static analysis:** PE characteristics, runtime and packaging identification, relevant strings, and capability observations.
- **Reverse engineering:** Recovered application logic or bytecode findings, including any tool limitations.
- **IOC summary:** Categorized file, host and network indicators with their evidence sources.
- **Dynamic analysis:** Observed filesystem, process, registry and network activity, supported by screenshots or logs.
- **Evidence correlation:** A comparison of possible or simulated behavior with behavior actually observed.
- **Conclusion:** A justified classification of the specimen and any limitations of the investigation.

### Evidence Matrix

Use a table like this to distinguish static indicators from verified behavior.

| Behavior or artifact | Static evidence | Dynamic evidence | Assessment |
| --- | --- | --- | --- |
| File modification | | | |
| Registry changes | | | |
| Process activity | | | |
| Network communication | | | |
| Temporary runtime files | | | |

Report each observation with its source and avoid labeling an embedded configuration value as an observed attack.

## Final Challenge

**Is PikaRoot functional ransomware or an inert simulator?**

Support your classification using both static and dynamic evidence. The objective is not merely to recover strings or identify a malware-like label, but to explain what the specimen actually does, what it does not do, and how you verified your findings.

---

**For educational and defensive security use only.**
