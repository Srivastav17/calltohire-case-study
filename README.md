# CallToHire: voice-AI phone-screening recruiter

> **Product case study.** The code is private; this page covers the problem, the product decisions and the architecture. Built solo by [Gaurav Srivastava](https://gauravsrivastava.in).

## The problem

Phone screens are the slowest step in hiring and the easiest to standardise. Recruiter phone time is at a record 286 minutes a week (ASA, 2026). Vendor-reported pilots show AI-led interviews cutting the time from applicant review to a completed recruiter screen from 8 days to 2.75 days (Zapier, about 250 interviews) and screening effort per candidate by about 67% (Pivotel case study). Both are self-reported, so treat them as directional. End-to-end time-to-hire improves much less than the screening step.

## The product

An AI recruiter that **calls the candidate** (Twilio + OpenAI Realtime), checks fit against the job description, asks STAR-style questions and scores each competency, ending with a hire or reject recommendation. Multi-tenant from the start.

## Product decisions

- **Explainable scoring.** Scoring is algorithmic with RAG-grounded evidence, so a recruiter can see why a candidate scored as they did. That is where hiring AI earns or loses trust.
- **Separate, auditable services.** The algorithmic scoring engine is separate from the LLM scoring path, so results can be compared and audited.
- **Phase-gated delivery** with written verification reports, manual testing guides and an implementation checkpoint for each phase.

## Architecture

Nine Python services behind one multi-tenant layer: JD parser · signal extractor · LLM scoring · algorithmic scoring · prediction · interview agent · orchestrator · telephony adapter · RAG service · reporting.

An orchestrator drives the call, the interview agent asks the questions, and the signal extractor turns the transcript into structured evidence.

**Stack:** Python · microservices · Twilio · OpenAI Realtime · RAG (pgvector)

## Sources

[Zapier: AI recruiting pilot results](https://zapier.com/blog/ai-recruiting-ama-workshop) · [Employment Hero: Pivotel case study](https://employmenthero.com/uk/case-studies/pivotel-satellite/)

More projects: [gauravsrivastava.in/projects](https://gauravsrivastava.in/projects)
