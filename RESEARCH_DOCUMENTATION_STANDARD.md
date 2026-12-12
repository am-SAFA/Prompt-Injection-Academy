# RESEARCH DOCUMENTATION STANDARD

**Project:** Prompt Injection Academy (PIA)  
 
---

## 1. Purpose

This document establishes the documentation requirements for research and educational materials published by Prompt Injection Academy (PIA).

Its purpose is to ensure that project documents are:

- Technically accurate
- Clearly structured
- Supported by traceable references
- Transparent about uncertainty
- Consistent across research domains
- Suitable for independent review

This is an internal documentation standard developed specifically for PIA. It is not an official standard published by an external organization.

## 2. Scope

This standard applies to documentation published within the PIA repository, including:

- Research documents
- Technical explanations
- Security analyses
- Educational materials
- Research summaries
- Case studies
- Experimental reports
- Miniature examples

The requirements may be adapted according to the purpose and complexity of each document.

## 3. Document Classification

PIA uses the following internal document categories.

### 3.1 Research Documents

Documents presenting a research question, methodology, evidence, analysis, and conclusions.

### 3.2 Technical Documents

Documents explaining technical concepts, architectures, mechanisms, or security considerations.

### 3.3 Educational Documents

Documents designed to explain concepts and help readers develop an understanding of a subject.

### 3.4 Experimental Reports

Documents describing controlled experiments, evaluation conditions, observations, and limitations.

### 3.5 Reference Documents

Documents containing definitions, bibliographic information, terminology, or structured research resources.

## 4. Standard Document Structure

Research and technical documents should use the following structure when applicable:

1. Title
2. Document Identification
3. Abstract or Introduction
4. Purpose and Scope
5. Background and Technical Context
6. Main Content
7. Evidence and Analysis
8. Limitations
9. Conclusion
10. References

Not every document must contain all sections. The structure should reflect the document's purpose.

## 5. Document Identification

Each substantial document should include relevant metadata.

Recommended fields:

| Field | Description |
|---|---|
| Title | Document title |
| Document ID | Unique project identifier |
| Version | Document version |
| Status | Current publication status |
| Classification | Document or knowledge classification |
| Date | Publication or revision date |
| Domain | Related PIA knowledge domain |

Metadata must describe the actual document and must not imply external approval or certification.

## 6. Source and Citation Requirements

All substantial factual and technical claims must be supported by traceable evidence.

### 6.1 Source Information

Where available, references should include:

- Author or responsible organization
- Exact title
- Publication date
- Publication type
- DOI or permanent identifier
- Original URL

### 6.2 Citation Accuracy

A reference must directly support the claim associated with it.

Researchers must not:

- Invent references
- Alter publication titles
- Attribute claims to sources that do not support them
- Present an interpretation as a direct source finding
- Describe a preprint as peer-reviewed without verification

### 6.3 Primary Sources

When available, prefer:

- Official technical documentation
- Original research publications
- Standards and framework publications
- Official security advisories
- Original incident reports

Secondary sources may be used for additional context.

## 7. Evidence and Knowledge Labels

PIA uses four project-defined labels:

**SOURCE-BASED**

Information directly supported by an identifiable source.

**PROJECT-DEFINED**

A structure, convention, or concept introduced internally by PIA.

**RESEARCH-HYPOTHESIS**

A proposition that requires additional investigation.

**UNVERIFIED**

Information that has not been adequately confirmed.

These labels are documentation conventions created by PIA. They are not official scientific classifications.

## 8. Technical Accuracy

Technical documents should:

- Use terminology consistently.
- Distinguish established concepts from proposed interpretations.
- Explain relevant assumptions.
- Avoid unsupported generalizations.
- Identify important system dependencies.
- Include limitations when evidence is incomplete.

Claims about model behavior must specify relevant conditions whenever those conditions are known.

## 9. Research Transparency

Research documents should provide enough methodological information for readers to understand how conclusions were reached.

Where applicable, include:

- Research objectives
- Research questions
- Test environment
- Model or application configuration
- Data sources
- Evaluation criteria
- Observed results
- Limitations

Missing information must not be silently replaced with assumptions.

## 10. Version Control

PIA documents should use a consistent versioning convention.

The initial published version begins at `1.0`.

A new version should be created when substantive changes affect the document's meaning, structure, evidence, or conclusions.

Minor editorial corrections may be documented without changing the major version.

The project should preserve meaningful revision history through Git commits.

## 11. Language and Formatting

The primary publication language of PIA is English.

Documentation should follow these conventions:

- Use clear and precise technical English.
- Define specialized terminology when first introduced.
- Use headings to organize long documents.
- Use tables when they improve clarity.
- Use code formatting for technical identifiers.
- Keep references separate from general explanatory text.
- Avoid unnecessary repetition.

Persian explanations may be prepared separately for educational purposes, but English remains the repository's primary documentation language.

## 12. Review and Publication

Before publication, each substantial document should undergo a review.

The review should check:

1. Technical accuracy
2. Source validity
3. Citation correctness
4. Terminology consistency
5. Document structure
6. Evidence and limitations
7. Compliance with PIA research principles

Publication in the repository does not automatically establish scientific validity.

## 13. Responsible Documentation

PIA documentation must respect privacy, authorization, and responsible security research practices.

Documents must not expose private information, credentials, or confidential data.

Security demonstrations should use controlled environments and authorized systems.

Sensitive findings should be handled responsibly and should not be published in a way that unnecessarily facilitates harm.

## 14. Continuous Improvement

This standard may be revised as the project develops.

Changes should be based on documented project needs, credible research practices, and lessons learned from reviewing PIA publications.

Any substantial revision should be reflected in the document's version history.
