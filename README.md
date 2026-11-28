# Hritam Dutta

**Cybersecurity Professional | Computer Science Graduate | Security Operations & Defensive Security Engineering**

Computer Science graduate with a **9.14/10 CGPA** and more than three years of professional experience across security operations, incident response, threat hunting and technology risk. My experience includes SIEM/EDR-based investigations, security monitoring, enterprise application security and access-control risk assessment.

Alongside my professional work, I develop independent Python cybersecurity tools addressing security-event analysis and digital evidence integrity. I am interested in advancing my understanding of network and systems security, dependable detection methods, investigation traceability and the integrity of digital evidence.

[Portfolio](https://hritam06.github.io/hritam-portfolio/) · [LinkedIn](https://www.linkedin.com/in/hritam-dutta06/) · [GitHub](https://github.com/Hritam06) · [Email](mailto:hritam.dutta.official@gmail.com)

---

## Education

**Bachelor of Technology - Computer Science and Engineering**  
B. P. Poddar Institute of Management and Technology  
Affiliated to Maulana Abul Kalam Azad University of Technology, West Bengal  
*August 2019 - July 2023*

**CGPA:** 9.14 / 10

Relevant coursework: Computer Networks, Operating Systems, Computer Architecture, Distributed Systems, Cyber Security, Cryptography and Network Security, Data Structures and Algorithms, and Cloud Computing.

---

## Academic & Research Interests

My interests centre on the reliability and investigation of security events across networked and computer systems. I am particularly interested in:

- **Network and systems security:** understanding system and network behaviour, attack surfaces and defensive controls.
- **Detection engineering:** developing and evaluating methods for identifying suspicious authentication, network and DNS activity, including their limitations.
- **Digital forensics and evidence integrity:** preserving event provenance, verifying evidence integrity and supporting traceable investigations.

These interests connect my academic foundation in computer science with my professional experience in security operations and my independent project work.

---

## Featured Projects

Independent Python cybersecurity projects focused on defensive security engineering, security analysis and digital evidence integrity.

### 01. [SOC Sentinel](https://github.com/Hritam06/soc-sentinel)

**Python Security Monitoring, Detection & Investigation Toolkit** · **v3.0.0**  
<sub>Security Operations · Detection Engineering · Event Correlation · Investigation Reporting</sub>

SOC Sentinel addresses the practical problem of turning heterogeneous security-event records into structured, traceable findings for investigation. The V3.0.0 pipeline validates and normalizes JSON/JSONL events, applies heuristic authentication, network and DNS detections, correlates supported activity and generates investigation reports.

**Key Capabilities**

- Eight heuristic detection rules covering brute-force-like login attempts, password spraying, failure-then-success sequences, multi-source account targeting, authentication bursts, port scanning, connection fan-out and suspicious DNS queries.
- Event-level provenance for supported alerts, retaining event identifiers, source and target context, triggering conditions and evidence details.
- Cross-event correlation for supported authentication and network-activity relationships.
- Validated JSON/YAML configuration, environment-variable overrides, configurable thresholds and investigation windows, allowlists, severity overrides and process-local duplicate suppression.
- Explainable heuristic risk scoring with explicit asset-criticality and attack-progression inputs; these are not automatically inferred by the CLI.
- Structured JSON and self-contained HTML reporting, with relevant MITRE ATT&CK technique mappings.
- A reproducible evaluation runner that matches predictions to labels by event ID across six rules. The supplied dataset contains 46 labelled synthetic events; its perfect precision, recall and F1 results apply only to those controlled scenarios and do not establish production detection effectiveness.

**Technology Stack:** Python 3.11+, Pydantic, PyYAML, JSON, YAML, pytest, GitHub Actions.

**Validation:** 161 local tests passed on Python 3.14.8; GitHub Actions passed on Python 3.11 and 3.12. Dependency consistency and byte-compilation checks passed. Wheel and source distribution built successfully.

**Project Resources:** [Repository](https://github.com/Hritam06/soc-sentinel) · [Documentation](https://github.com/Hritam06/soc-sentinel/blob/main/README.md) · [Evaluation Methodology](https://github.com/Hritam06/soc-sentinel/blob/main/docs/EVALUATION.md) · [v3.0.0 Release](https://github.com/Hritam06/soc-sentinel/releases/tag/v3.0.0)

---

### 02. [KASEVRA - Digital Evidence & Integrity Toolkit](https://github.com/Hritam06/kasevra)

**Offline-First Digital Evidence Acquisition, Verification & Forensic Analysis Toolkit** · **v3.0.0**  
<sub>Digital Forensics · Evidence Integrity · Chain of Custody · Forensic Analysis</sub>

KASEVRA addresses the challenges of preserving, verifying and investigating digital evidence through an offline-first Python toolkit. The V3.0.0 framework extends its existing V1 command-line and V2 programmatic workflows with versioned evidence manifests, independent offline verification, forensic baseline comparison, timeline reconstruction, Merkle-tree verification, secure evidence storage, deterministic packaging and structured case management.

**Key Capabilities**

- Advanced evidence acquisition supporting selected-file and expanded recursive or multi-source workflows, with streamed SHA-256 hashing and structured acquisition outcomes.
- Versioned V2 and V3 evidence manifests, canonical serialization, digest validation and collection provenance.
- Independent integrity verification of manifests, collections and evidence records, with structured verification outcomes.
- Forensic baseline creation and comparison, including V3 provenance binding and evidence-state reporting.
- Hash-linked chain-of-custody records with sequence, event, case and manifest consistency validation.
- Independent offline verification and deterministic timeline reconstruction using supported manifest and validated custody records.
- Merkle-tree verification with domain-separated evidence leaves, tree construction and inclusion proofs.
- Secure evidence storage, protected output handling and deterministic ZIP evidence packaging with offline verification.
- Cryptographic key management supporting protected local key handling, HMAC-SHA256 operations and key rotation, alongside retained V2 Ed25519 detached-signature functionality.
- Structured case management through versioned case records, an append-only JSONL event ledger, hash-chain validation and checkpoint support.
- Structured JSON and HTML forensic reporting with deterministic integrity digests.

V3 manifests explicitly retain an unsigned signature state. HMAC-SHA256 uses a shared secret and does not provide asymmetric digital signatures or non-repudiation. Hash verification, custody records and Merkle proofs do not independently establish evidence authenticity, provenance or legal admissibility.

**Technology Stack:** Python 3.11+, SHA-256, HMAC-SHA256, Ed25519, cryptography, Typer, Rich, JSON, JSONL, YAML, pytest, pytest-cov, Ruff, GitHub Actions.

**Validation:** Latest maintained `main` branch validation: 336 tests passed, 1 platform-specific test skipped on macOS. Ruff linting, formatting and Python compilation checks passed. GitHub Actions passed all 12 jobs across Ubuntu, macOS and Windows using Python 3.11–3.14. Wheel and source distributions built successfully, with distribution metadata, V2/V3 module imports, isolated installation and CLI startup verified. These results refer to the subsequently maintained `main` branch, not exclusively to the immutable V3.0.0 release-tag commit.

**Project Resources:** [Repository](https://github.com/Hritam06/kasevra) · [Documentation](https://github.com/Hritam06/kasevra/blob/main/README.md) · [V3.0.0 Technical Documentation](https://github.com/Hritam06/kasevra/blob/main/docs/KASEVRA_V3.0.0.md) · [v3.0.0 Release](https://github.com/Hritam06/kasevra/releases/tag/v3.0.0)

---

## Professional Experience

### Deloitte USI | Hyderabad, India

**Cyber Security Analyst / SOC Analyst**  
*August 2026 - Present*

- Monitor, triage and investigate security alerts across enterprise environments.
- Analyse endpoint, server and network telemetry to investigate suspicious activity.
- Perform threat hunting and indicator-of-compromise analysis.
- Document findings and escalate incidents in accordance with SOC procedures and service-level expectations.

**Confidentiality & Privacy Risk Analyst**  
*May 2025 - August 2026*

- Conducted enterprise application security and privacy risk assessments.
- Reviewed application permissions, Microsoft Graph API access and third-party integrations.
- Identified potential data exposure, access-control weaknesses and privacy risks.
- Documented findings and recommended remediation measures.

### PwC India | Kolkata, India

**Associate - Cyber Security / SOC Analyst**  
*July 2023 - April 2025*

- Monitored and investigated security alerts across client environments.
- Performed alert triage, log analysis, IOC analysis and incident investigation.
- Supported threat hunting, incident escalation and closure within agreed SLAs.
- Contributed to client communications, junior analyst support and SOC process improvements.

**SOC Analyst Intern**  
*January 2023 - July 2023*

- Supported security monitoring, alert triage and initial investigation activities within the SOC.

---

## Technical Skills

**Security Monitoring & SIEM**  
Google SecOps, Splunk, Microsoft Sentinel, ArcSight, Securonix

**Endpoint Security & EDR**  
Microsoft Defender, CrowdStrike, SentinelOne, Cortex XDR

**Security Operations**  
Incident response, alert triage, threat hunting, IOC analysis, log analysis, detection and investigation

**Programming & Development**  
Python, JSON, Git, GitHub, pytest, GitHub Actions

**Digital Forensics & Integrity**  
SHA-256, evidence collection, hash verification, baseline comparison, structured reporting

**Computer Science Foundations**  
Computer networks, operating systems, distributed systems, computer architecture, cryptography and cloud computing

---

## Certifications

- [Microsoft Certified: Cybersecurity Architect Expert (SC-100)](https://learn.microsoft.com/api/credentials/share/en-us/HritamDutta06/4694B4ED07E2C6C7?sharingId=8B815602754225CD) · November 2026
- [Microsoft Certified: Security Operations Analyst Associate (SC-200)](https://learn.microsoft.com/api/credentials/share/en-us/HritamDutta06/AD228EF2176A5E0E?sharingId=8B815602754225CD) · October 2026
- [Microsoft Certified: Azure AI Fundamentals (AI-901)](https://learn.microsoft.com/api/credentials/share/en-us/HritamDutta06/9B0992F3CB5BFD5?sharingId=8B815602754225CD) · October 2026

---

I welcome conversations about cybersecurity, network and systems security, digital forensics, security engineering and defensive security research.
