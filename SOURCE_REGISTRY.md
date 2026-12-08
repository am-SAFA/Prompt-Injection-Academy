# SOURCE REGISTRY

**Project:** Prompt Injection Academy (PIA)  
**Document Type:** Research Source Registry    
**Last Reviewed:** 2026-12-08

---

## 1. Purpose

This registry provides a centralized record of the sources used by Prompt Injection Academy (PIA).

Its purpose is to:

- Maintain traceable references.
- Support evidence-based documentation.
- Distinguish official security resources from academic research.
- Prevent unsupported technical claims.
- Track the relevance and limitations of each source.

This registry is not an exhaustive bibliography. New sources may be added after verification.

## 2. Source Classification

PIA uses the following source classifications:

**OFFICIAL SECURITY RESOURCE**

Publications and knowledge bases maintained by recognized security organizations.

**ACADEMIC PUBLICATION**

Research papers published in identifiable academic venues.

**PREPRINT**

Research manuscripts available through repositories such as arXiv that must not automatically be described as peer-reviewed publications.

**TECHNICAL REFERENCE**

Technical documentation or other materials used to support specific implementation or research details.

## 3. Registered Sources

### SRC-001 — OWASP LLM01:2026 Prompt Injection

**Organization:** OWASP GenAI Security Project  
**Source Type:** Official Security Resource  
**Publication:** OWASP Top 10 for LLM Applications 2026  
**Topic:** Prompt Injection

**Official URL:**

https://genai.owasp.org/llm2026/llm012026-prompt-injection/

**Primary Research Use:**

- Prompt injection definitions
- Direct and indirect prompt injection
- Input and delivery surfaces
- Multimodal prompt injection considerations
- Security impacts
- Defensive considerations

**Source Limitations:**

OWASP provides security guidance and documented examples. Its descriptions should not automatically be treated as universal experimental findings.

**Registry Status:** VERIFIED

---

### SRC-002 — MITRE ATLAS

**Organization:** MITRE  
**Source Type:** Official Security Resource  
**Topic:** Adversarial Threats to AI Systems

**Official URL:**

https://atlas.mitre.org/

**Primary Research Use:**

- AI-related adversary tactics and techniques
- Documented AI security threats
- Mitigation references
- Security case studies

**Source Limitations:**

ATLAS is a continuously maintained knowledge base. Its entries and classifications may change over time.

When documenting a specific technique, PIA must reference the individual ATLAS entry rather than relying only on the homepage.

**Registry Status:** VERIFIED

---

### SRC-003 — NIST AI 600-1

**Organization:** National Institute of Standards and Technology (NIST)  
**Source Type:** Official Government Publication  
**Publication Date:** July 26, 2024

**Title:**

Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile

**Report Number:** NIST AI 600-1

**DOI:**

https://doi.org/10.6028/NIST.AI.600-1

**Official Publication Page:**

https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence

**Primary Research Use:**

- Generative AI risk management
- Trustworthiness considerations
- AI lifecycle risk management
- Evaluation and governance context

**Source Limitations:**

This publication is a general Generative AI risk-management profile. It should not be cited as if it were exclusively a prompt injection standard.

**Registry Status:** VERIFIED

---

### SRC-004 — Not What You've Signed Up For

**Authors:**

Kai Greshake, Sahar Abdelnabi, Shailesh Mishra, Christoph Endres, Thorsten Holz, Mario Fritz

**Year:** 2023  
**Source Type:** Academic Research Preprint

**Title:**

Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection

**Research Repository:**

https://arxiv.org/abs/2302.12173

**DOI:**

https://doi.org/10.48550/arXiv.2302.12173

**Primary Research Use:**

- Indirect prompt injection
- LLM-integrated application security
- Trust boundaries between data and instructions
- Security implications of external content

**Source Limitations:**

This registry identifies the cited version as an arXiv research manuscript. Do not describe it as peer-reviewed unless a verified publication record supports that claim.

**Registry Status:** VERIFIED

---

### SRC-005 — Benchmarking and Defending Against Indirect Prompt Injection Attacks on Large Language Models

**Authors:**

Jingwei Yi, Yueqi Xie, Bin Zhu, Emre Kiciman, Guangzhong Sun, Xing Xie, Fangzhao Wu

**Year:** 2025  
**Source Type:** Peer-Reviewed Conference Publication

**Conference:**

Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD 2025)

**Pages:** 1809–1820

**DOI:**

https://doi.org/10.1145/3690624.3709179

**Research Repository:**

https://arxiv.org/abs/2312.14197

**Primary Research Use:**

- Indirect prompt injection evaluation
- BIPIA benchmark
- Experimental analysis
- Defense evaluation

**Source Limitations:**

Experimental results must be interpreted within the paper's specific models, datasets, evaluation conditions, and methodology. They must not be generalized to every LLM application without further evidence.

**Registry Status:** VERIFIED

---

## 4. Source Usage Requirements

All PIA research documents must follow these requirements:

1. Every substantial factual claim must have a traceable source.
2. References must identify the original publication or official resource.
3. Academic preprints must be distinguished from peer-reviewed publications.
4. Experimental findings must retain their original context.
5. Sources must not be cited for claims they do not support.
6. A source's presence in this registry does not mean it supports every topic in the project.
7. Unverified information must be explicitly labeled.

## 5. Citation Format

PIA uses a consistent reference format.

**For academic publications:**

Author(s). (Year). Title. Publication or repository. DOI or URL.

**For official resources:**

Organization. (Year or version, when available). Title. Official URL.

When a publication date or version cannot be verified, it must not be invented.

## 6. Source Verification Policy

Before adding a new source, verify:

- Exact title
- Author or responsible organization
- Publication date or version
- Original publication URL
- Source type
- Relevance to the intended claim
- Publication status, when applicable

If any important bibliographic detail remains uncertain, mark it as UNVERIFIED until resolved.

## 7. Maintenance

This registry must be reviewed when:

- A referenced publication is updated.
- A security framework releases a new version.
- A new research paper is added.
- A source is found to be incorrect or unavailable.
- A claim needs stronger supporting evidence.

**Document Status:** Active  
**Project:** Prompt Injection Academy (PIA)  
**Version:** 1.0
