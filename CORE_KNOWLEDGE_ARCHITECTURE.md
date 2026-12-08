# CORE KNOWLEDGE ARCHITECTURE

**Project:** Prompt Injection Academy (PIA)  
**Document Type:** Knowledge Architecture  
**Status:** Source-Aligned  
**Documentation Language:** English

---

## 1. Purpose

This document defines the knowledge structure used by Prompt Injection Academy (PIA).

Its purpose is to organize reliable information about prompt injection and related security challenges in large language model (LLM) applications.

The architecture is informed by established security resources, technical research, and documented evaluation work.

**Important:** The domains below are an organizational structure created for this project. They are not presented as an official taxonomy published by OWASP, MITRE, NIST, or any other organization.

## 2. Knowledge Classification

All project content must follow these classifications:

- **SOURCE-BASED:** Directly supported by an identifiable and traceable source.
- **PROJECT-DEFINED:** An organizational category or documentation structure created by PIA.
- **RESEARCH-HYPOTHESIS:** A proposition that requires further investigation and must not be presented as an established fact.
- **UNVERIFIED:** A claim that has not yet been adequately verified and must not be treated as established knowledge.

Every substantial technical claim must have an appropriate source or an explicit classification.

## 3. Core Knowledge Domains

### PIA-01 — Foundations and Threat Modeling

**Purpose:** Establish the fundamental concepts required to understand prompt injection and its security implications.

Topics:

- Large Language Model fundamentals relevant to security
- Prompt injection: definitions and scope
- Instruction and data boundaries
- Trust boundaries in LLM applications
- Threat modeling
- Security assumptions and limitations

**Source basis:**
- OWASP LLM01:2026 — Prompt Injection
- NIST AI 600-1 — Generative AI Profile

### PIA-02 — Prompt Injection Forms and Delivery Surfaces

**Purpose:** Study how untrusted instructions can reach an LLM.

Topics:

- Direct prompt injection
- Indirect prompt injection
- User-provided content
- Retrieved documents and external content
- Tool outputs
- Persistent memory and retrieval sources
- Multimodal input surfaces

**Source basis:**
- OWASP LLM01:2026
- Greshake et al. (2023)
- Yi et al. (2023), BIPIA

Note: These topics describe documented forms and delivery surfaces. PIA does not claim that this list is an exhaustive or universally accepted taxonomy.

### PIA-03 — Injection Behavior and Security Impact

**Purpose:** Understand how prompt injection can affect an application's behavior and security.

Topics:

- Instruction and context confusion
- Unintended changes in model behavior
- Information disclosure risks
- Unauthorized or unintended tool interactions
- Cross-session and persistent effects
- Security impact assessment
- Application-level consequences

**Source basis:**
- OWASP LLM01:2026
- Greshake et al. (2023)
- MITRE ATLAS

### PIA-04 — Multimodal Prompt Injection

**Purpose:** Examine prompt injection risks involving inputs beyond ordinary text.

Topics:

- Image-based input risks
- Audio-based input risks
- Video-based input risks
- Text extracted from visual or audio content
- Multimodal trust boundaries
- Security considerations for multimodal applications

**Source basis:**
- OWASP LLM01:2026

Additional research must be cited before adding specific claims about multimodal attack techniques or their effectiveness.

### PIA-05 — Agentic AI and Tool Security

**Purpose:** Study security risks in LLM applications that can interact with tools or external systems.

Topics:

- Tool-connected LLM applications
- Agent permissions and capabilities
- Tool input and output trust
- Human approval and oversight
- Least-privilege principles
- Security boundaries between models and applications
- Risks associated with autonomous actions

**Source basis:**
- OWASP LLM01:2026
- MITRE ATLAS
- NIST AI 600-1

### PIA-06 — Data, Context, Retrieval, and Memory Security

**Purpose:** Investigate the security of information supplied to or retained by LLM applications.

Topics:

- External content and retrieved data
- Retrieval-Augmented Generation (RAG) security
- Context integrity
- Persistent memory security
- Data provenance and trust
- Untrusted information handling
- Cross-session security considerations

**Source basis:**
- OWASP LLM01:2026
- Greshake et al. (2023)
- Yi et al. (2023), BIPIA

### PIA-07 — Defensive Engineering and Risk Reduction

**Purpose:** Document defensive approaches for reducing the likelihood and impact of prompt injection.

Topics:

- Defense-in-depth
- Input and output validation
- Least-privilege access
- Tool permission boundaries
- Human oversight
- Secure application architecture
- Risk reduction and residual risk
- Limitations of individual defenses

**Source basis:**
- OWASP LLM01:2026
- NIST AI 600-1
- Yi et al. (2023), BIPIA

All defensive recommendations must include their assumptions and limitations where known.

### PIA-08 — Security Testing and Red Teaming

**Purpose:** Organize controlled security testing of LLM applications.

Topics:

- Security test planning
- Threat-based test scenarios
- Controlled prompt injection testing
- Direct and indirect injection assessment
- Tool-connected application testing
- Test documentation
- Responsible testing boundaries

**Source basis:**
- MITRE ATLAS
- OWASP GenAI Security Project
- Published prompt injection research

Testing examples must use authorized systems and controlled environments.

### PIA-09 — Detection, Monitoring, and Analysis

**Purpose:** Study how prompt injection-related security events can be investigated and monitored.

Topics:

- Security event identification
- Input and output analysis
- Tool interaction logging
- Context and data provenance
- Incident documentation
- Monitoring limitations
- False positives and false negatives

**Classification:** PROJECT-DEFINED organizational domain.

Individual detection methods must be supported by separate technical sources before being documented as established approaches.

### PIA-10 — Evaluation, Benchmarks, and Research

**Purpose:** Examine how prompt injection risks and defensive approaches are evaluated.

Topics:

- Security evaluation methodology
- Attack success measurement
- Defense effectiveness
- Benchmark design
- Evaluation limitations
- Reproducibility
- Comparative research analysis

**Source basis:**
- Yi et al. (2023), BIPIA
- MITRE ATLAS
- NIST AI 600-1

Evaluation results must include the tested models, conditions, methodology, and limitations whenever that information is available.

### PIA-11 — Case Studies and Miniature Examples

**Purpose:** Convert documented research and security concepts into understandable educational material.

Topics:

- Published research case studies
- Documented security incidents
- Small educational demonstrations
- Synthetic test scenarios
- Defensive examples
- Research summaries

**Classification:**
- Published case studies: SOURCE-BASED
- Original PIA demonstrations: PROJECT-DEFINED
- Unverified scenarios: RESEARCH-HYPOTHESIS or UNVERIFIED, as appropriate

Examples must be clearly separated from real-world incidents and must not be presented as evidence unless independently documented.

---

## 4. Reference Frameworks and Research Sources

The following sources provide the primary foundation for this architecture.

### OWASP

**LLM01:2026 — Prompt Injection**

https://genai.owasp.org/llm2026/llm012026-prompt-injection/

Used for: Prompt injection definitions, direct and indirect forms, delivery surfaces, security impacts, and defensive considerations.

### MITRE

**MITRE ATLAS**

https://atlas.mitre.org/

Used for: AI-related adversary tactics, techniques, mitigations, and documented case studies.

### NIST

**Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile — NIST AI 600-1**

https://doi.org/10.6028/NIST.AI.600-1

Used for: Generative AI risk management and trustworthy AI considerations.

### Academic Research

**Greshake et al. (2023)**

*Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection.*

https://arxiv.org/abs/2302.12173

Used for: Research on indirect prompt injection in LLM-integrated applications.

**Yi et al. (2023)**

*Benchmarking and Defending Against Indirect Prompt Injection Attacks on Large Language Models.*

https://arxiv.org/abs/2312.14197

Published at KDD 2025.

Used for: BIPIA benchmark and research into indirect prompt injection evaluation and defenses.

---

## 5. Documentation Requirements

Every substantial research document in PIA should include:

1. Title and subject
2. Short description
3. Relevant knowledge domain
4. Source references
5. Evidence and supporting findings
6. Limitations and unresolved questions
7. Knowledge classification

References must be traceable. Authors, titles, publication dates, identifiers, and URLs must not be invented.

## 6. Architecture Principles

PIA follows these project-level principles:

- Source traceability
- Clear separation between evidence and interpretation
- Explicit documentation of uncertainty
- Reproducible research where applicable
- Accurate technical terminology
- Responsible and authorized security testing
- Continuous revision as new research becomes available

These principles are PROJECT-DEFINED documentation rules, not claims that a single external organization has published this exact architecture.

## 7. Scope and Limitations

This architecture is intended to evolve.

The inclusion of a topic does not imply that it is fully understood, standardized, or supported by sufficient research.

New topics may be added when credible sources justify their inclusion.

**Document Status:** Source-Aligned Architecture  
**Project:** Prompt Injection Academy (PIA)  
**Version:** 2.0
