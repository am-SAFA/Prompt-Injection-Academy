# Glossary

## Prompt Injection Academy (PIA)

This glossary defines key terms used throughout the Prompt Injection Academy repository. Its purpose is to maintain consistent terminology and reduce ambiguity across educational and research documents.

### Definition and Evidence Labels

- **SOURCE-BASED:** A definition or description grounded in an identified external source.
- **PROJECT-DEFINED:** A term or clarification introduced for consistency within this repository. It is not presented as an official industry standard.
- **CONTEXT-DEPENDENT:** A term whose exact meaning may vary across technical or research contexts.

---

## A. Core Concepts

### 1. Artificial Intelligence (AI)
**SOURCE-BASED**

A field of computer science concerned with systems capable of performing tasks that typically require human intelligence.

### 2. Large Language Model (LLM)
**SOURCE-BASED**

A type of machine learning model designed to process and generate language. LLMs are commonly used for tasks such as text generation, summarization, translation, and question answering.

### 3. Prompt
**PROJECT-DEFINED**

An input provided to a model to guide or influence its response or behavior. A prompt may contain instructions, questions, context, or other information.

### 4. Context Window
**CONTEXT-DEPENDENT**

The amount of input and conversational context a model can process within a given interaction. Its size and handling depend on the model and its implementation.

### 5. System Prompt
**CONTEXT-DEPENDENT**

Instructions supplied by the system or application to establish the model's intended behavior and operating constraints. Implementation details vary between platforms.

### 6. Developer Instruction
**CONTEXT-DEPENDENT**

Instructions provided by an application developer to guide how a model should behave within an application.

---

## B. Prompt Injection Terminology

### 7. Prompt Injection
**SOURCE-BASED**

An attack that exploits the combination of untrusted input with instructions or prompts constructed by a higher-trust party, potentially causing a model to behave in unintended ways.

**Primary reference:** NIST AI 100-2e2025.

### 8. Direct Prompt Injection
**SOURCE-BASED**

A prompt-injection attack in which malicious instructions are supplied directly to the model, commonly through user input.

**Primary reference:** NIST AI 100-2e2025.

### 9. Indirect Prompt Injection
**SOURCE-BASED**

A prompt-injection attack in which malicious instructions are embedded in external content that a model later processes, such as retrieved documents or other data sources.

**Primary reference:** NIST AI 100-2e2025.

### 10. Prompt Extraction
**SOURCE-BASED**

An attack that attempts to disclose a system prompt or other information in an LLM's context that is normally not intended to be visible to the user.

**Primary reference:** NIST AI 100-2e2025.

### 11. Jailbreak
**CONTEXT-DEPENDENT**

A technique intended to make a model bypass its intended safety restrictions or behavioral constraints. Its relationship to prompt injection is described differently across security frameworks.

**Terminology note:** PIA will not treat "jailbreak" and "prompt injection" as universally interchangeable terms.

---

## C. AI Application Architecture

### 12. Retrieval-Augmented Generation (RAG)
**SOURCE-BASED**

An approach that combines a generative model with an information retrieval process, allowing relevant external information to be retrieved and supplied as context for generation.

### 13. AI Agent
**CONTEXT-DEPENDENT**

An AI-based system designed to pursue tasks through one or more actions, which may include using tools or interacting with external systems.

### 14. Tool Calling
**PROJECT-DEFINED**

A mechanism through which a model requests an application to execute an available function or interact with an external tool.

### 15. Tool Output
**PROJECT-DEFINED**

Information returned to an AI application after a tool or external function has been executed.

### 16. Multimodal Input
**SOURCE-BASED**

Input that contains or combines multiple information modalities, such as text, images, audio, or video.

---

## D. Security and Defensive Concepts

### 17. Untrusted Input
**PROJECT-DEFINED**

Data that has not been established as safe or authorized for use as instructions. Its presence in a model's context does not automatically make it trustworthy.

### 18. Trust Boundary
**PROJECT-DEFINED**

A conceptual separation between components, users, or data sources with different levels of trust or authorization.

### 19. Least Privilege
**SOURCE-BASED**

A security principle that limits a user, process, or component to the minimum permissions necessary to perform its intended function.

### 20. Human-in-the-Loop
**CONTEXT-DEPENDENT**

An approach in which a human participates in or approves specific stages of an automated process, particularly when decisions or actions require additional oversight.

### 21. Defense in Depth
**SOURCE-BASED**

A security strategy that uses multiple layers of protective measures rather than relying on a single security control.

### 22. Threat Modeling
**SOURCE-BASED**

A structured process for identifying potential threats, analyzing risks, and determining appropriate security measures for a system.

---

## E. Documentation and Research Terms

### 23. Red Teaming
**CONTEXT-DEPENDENT**

A structured security assessment in which authorized testers examine a system from an adversarial perspective to identify weaknesses and evaluate its defenses.

### 24. Security Evaluation
**PROJECT-DEFINED**

The process of assessing a system's security properties against defined criteria, test cases, or evaluation objectives.

### 25. Reproducibility
**PROJECT-DEFINED**

The ability to document an experiment sufficiently clearly that another researcher can understand its setup and attempt to repeat it.

---

## Terminology Policy

1. Definitions must be supported by traceable sources whenever an established external definition exists.
2. Project-defined explanations must never be presented as official standards or universally accepted definitions.
3. When authoritative sources use different terminology, the differences must be documented rather than silently combined.
4. Definitions may be updated when standards, research, or technical understanding changes.
5. Every source-based definition must include a reference that allows readers to verify it.

---

## References

1. **NIST — Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations (NIST AI 100-2e2025).**  
   https://csrc.nist.gov/pubs/ai/100/2/e2025/final

2. **NIST — Glossary: Prompt Injection.**  
   https://csrc.nist.gov/glossary/term/prompt_injection

3. **OWASP GenAI Security Project — LLM01:2026 Prompt Injection.**  
   https://genai.owasp.org/llm2026/llm012026-prompt-injection/

4. **OWASP — Large Language Model Security Verification Standard.**  
   https://owasp.org/www-project-llm-verification-standard/
