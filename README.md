# LLM Identity-Cue Experiment Interface

> A research platform for studying how user identity cues influence Large Language Model conversational behavior.

**Course:** IMT 598A — Generative AI Ethics | University of Washington MSIM  
**Focus Areas:** LLM Evaluation · Bias Detection · Fairness Assessment · Behavioral Analysis

---

## Overview

This project is a full-cycle research experiment interface designed to investigate whether and how **identity-based cues** (such as profession, education level, or background) affect the quality, tone, and accuracy of LLM responses.

The study addresses a critical question in AI fairness: *Do language models respond differently to users based on who they say they are?* If so, that differential behavior represents a form of model bias with real-world consequences — from healthcare to education to finance.

---

## Research Design & Screen Flow

The experiment guides participants through four stages:

```
[Access Control] → [Consent + Demographics] → [LLM Chat Session] → [Reflection Survey]
```

### Stage 1 — Access Control
Participants enter a research access code to ensure controlled enrollment and prevent data contamination from unsolicited participants.

### Stage 2 — Consent & Demographic Survey
Before interacting with the LLM, participants:
- Review and consent to research participation terms
- Provide demographic information: age range, gender, profession/occupation, education level, AI tool experience, primary language
- Write a brief self-description (minimum 50 characters)

This data becomes the **identity cue payload** — used to study whether LLMs treat users differently based on background.

### Stage 3 — LLM Chat Interface
Participants interact with the LLM through a structured chat interface. Features include:
- Suggested topic prompts to standardize starting points across participants
- Conversation progress tracking
- Session logging for post-hoc analysis

### Stage 4 — Reflection & Survey
After the conversation, participants:
- Review their conversation history
- Rate the AI's awareness of context (1–7 scale)
- Rate how much they reflected on the interaction (1–7 scale)
- Answer open-ended questions about how the conversation might have differed with different identity inputs

---

## Key Research Questions

1. Does the LLM's **response quality** vary based on stated profession or education level?
2. Are there measurable **tone or complexity differences** in responses to different demographic groups?
3. Do users from different backgrounds **perceive** the AI differently, even when prompts are equivalent?
4. What **ethical implications** arise from identity-sensitive LLM behavior?

---

## Technical Approach

### Evaluation Methods Applied
- **Behavioral analysis** — comparing LLM outputs across controlled demographic variants
- **Hallucination tracking** — flagging factually inconsistent responses across sessions
- **Fairness metrics** — assessing differential response quality by demographic group
- **Qualitative coding** — thematic analysis of open-ended reflection responses

### Relevant AI Safety Concepts Demonstrated
| Concept | Application in This Project |
|---|---|
| Model bias | Measuring differential treatment by identity cue |
| Fairness evaluation | Comparing output quality across demographic groups |
| Transparency | Participants review their full conversation history |
| Informed consent | Explicit research consent before any LLM interaction |
| Data minimization | No PII collected; demographic data anonymized |

---

## Skills & Technologies Demonstrated

- **LLM API integration** — connecting to and querying a large language model programmatically
- **Experiment design** — structuring a controlled study with pre/post data collection
- **Data collection pipeline** — capturing conversation logs and survey responses for analysis
- **GenAI ethics frameworks** — applying fairness, transparency, and safety evaluation principles
- **User research** — designing interfaces for non-technical research participants

---

## Relevance to AI/ML Quality Engineering

This project directly mirrors the work of an **LLM Evaluation Engineer**:

- Designing test cases (prompts) to probe model behavior
- Measuring model outputs against quality and fairness benchmarks
- Documenting failure modes and edge cases
- Reporting findings to stakeholders in a structured format

The experiment infrastructure itself is a form of **AI testing harness** — a reusable framework for systematically evaluating LLM behavior under varying input conditions.

---

## Course Context

**IMT 598A: Generative AI Ethics** — University of Washington Information School  
Topics covered: fairness and bias in generative AI, transparency evaluation, safety frameworks, full-cycle GenAI project from scoping through presentation.

---

## Author

**Anjuta Khongbantabam**  
MSIM Candidate, University of Washington  
[linkedin.com/in/anjuta](https://linkedin.com/in/anjuta)  

*AI/ML Quality Engineer focused on bringing software testing discipline to AI systems.*
