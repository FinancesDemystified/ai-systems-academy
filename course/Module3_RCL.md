# Module 3: Running Context Log (RCL)
## Anti-Redundancy Reference for Future Lesson Generation

**Purpose:** This log tracks all external examples, statistics, case studies, anchor metaphors, and factual claims used in Module 3 lessons. Do not repeat any items from this log in future Module 3 lessons. Each lesson's context must introduce net-new external signal. Also avoid duplicating Module 1 RCL items and Module 2 RCL items.

**Last Updated:** December 26, 2025

---

## Lesson 3.1: Monthly Systems Preview

### Primary Anchor Example
**Techstack Video-Based Quality Control System (December 2025)**
- Full context: Large US manufacturer deployed computer vision pipeline for real-time product inspection across multiple production lines. System integrates custom IoT hardware, edge-deployed ML models, cloud-native orchestration, and operator-centric interfaces. One year post-deployment: six-figure annual savings, live across multiple lines, foundation for broader AI initiatives.
- Used as: Primary anchor example for production-grade AI system architecture in manufacturing domain
- Key takeaway: Production-grade systems require multi-layer architecture (data acquisition, processing, orchestration, interface) that enables measurable ROI, not just functional completion
- Context domain: Manufacturing, computer vision, edge computing, production systems
- Do not reuse: This specific case study, manufacturing domain for production architecture examples

### Supporting Statistics
**Production-Grade Agentic AI Systems Research (December 2025)**
- Claim: Production-grade agentic AI systems require orchestration across seven distinct layers: foundation models, memory architectures, protocol standards, governance frameworks, cost constraints, latency SLAs, and security compliance
- Used as: Framing for multi-layer architecture requirements in production deployments
- Context domain: Agentic AI systems, production architecture, system design
- Do not reuse: This specific seven-layer framework or production architecture research

### Central Concept
**"Production-Grade Architecture = Measurable ROI Through System Design"**
- Used as: Framework for understanding why architectural decisions matter for production systems
- Represents: The gap between "it works in demo" and "it works in production" is architectural thinking across multiple system layers
- Key insight: ROI comes from architectural decisions that enable real-time processing, scalability, reliability, and usability—not just functional completion
- Do not reuse: This specific framing for production architecture value

### Frameworks Introduced
- **Multi-Layer Architecture Pattern**: Data acquisition, processing, orchestration, interface layers working in concert
- **ROI Through Architecture**: Architectural decisions map directly to measurable outcomes (cost savings, quality improvement, efficiency)
- **Pattern Recognition**: Learning from production deployments to make architectural decisions before building

---

## Lesson 3.2: RAG That Doesn't Hallucinate

### Primary Anchor Example
**vLex Vincent AI Legal Research System (December 2025)**
- Full context: vLex deployed Vincent AI, a RAG-based legal research system that grounds answers in retrieved documents from curated legal database. System enforces source grounding through prompt engineering, provides inline citations with source links, and sources exclusively from authoritative primary sources (courts, legislatures, reputable publishers). Users can hover over citations to see exact source quotes and click links to review full documents.
- Used as: Primary anchor example for hallucination-resistant RAG architecture in legal document processing domain
- Key takeaway: RAG prevents hallucinations when architecture enforces source grounding, provides transparency through attribution, and validates outputs against retrieved sources—not through model behavior alone
- Context domain: Legal services, document processing, RAG systems, knowledge management
- Do not reuse: This specific case study, legal document processing domain for RAG examples

### Supporting Statistics
**RAG 3.0 Hallucination Rate Reductions (December 2025)**
- Claim: RAG 3.0 systems consistently achieve hallucination rates below 8%, with many implementations reaching 2-5% ranges. Baseline hallucination rates with traditional LLM implementations ranged from 25-40%. In high-stakes domains like healthcare and financial compliance, hallucination rates below 4% enabled production deployment in applications previously considered too risky for AI automation.
- Used as: Quantification of hallucination prevention through RAG 3.0 architecture
- Context domain: RAG systems, AI accuracy, production deployment
- Do not reuse: These specific percentages or RAG 3.0 framing

### Supporting Research
**Hybrid Retrieval Precision Improvement (Anthropic, January 2025)**
- Claim: Hybrid retrieval combining vector search, keyword search, and metadata filtering improved relevant document retrieval by 67% compared to pure vector search, with particularly strong gains on queries requiring precise terminology or temporal specificity.
- Used as: Framing for why hybrid retrieval is essential for production RAG systems
- Context domain: RAG architecture, retrieval mechanisms, search precision
- Do not reuse: This specific statistic or source

### Central Concept
**"Hallucination-Resistant RAG = Architecture That Enforces Source Grounding"**
- Used as: Framework for understanding how RAG architecture prevents hallucinations
- Represents: The gap between naive RAG (retrieval + generation) and production RAG (source grounding + attribution + validation)
- Key insight: Hallucination prevention comes from architectural decisions that enforce source grounding, provide transparency, and validate outputs—not from model behavior alone
- Do not reuse: This specific framing for RAG hallucination prevention

### Frameworks Introduced
- **Source Grounding Architecture**: Retrieval-first design with prompt constraints enforcing source-only generation
- **Transparency Through Attribution**: Inline citations, source links, confidence scores, synthesis indicators
- **Validation Mechanisms**: Contradiction detection, source support checking, uncertainty acknowledgment, follow-up retrieval triggers
- **Hybrid Retrieval**: Combining vector search, keyword search, metadata filtering, and knowledge graph traversal

---

## Lesson 3.3: Rules vs LLMs

### Primary Anchor Example
**Insurance Filings Precision Requirements (December 2025)**
- Full context: Insurance carriers process hundreds of thousands of rate, rule, and form transactions through state insurance departments (517,571 in 2023 alone through SERFF). Filings require exact math and exact linkage across tables, factors, relativities, and formulas. LLMs are probabilistic and predict likely answers rather than performing exact calculations. Even a 0.01% mistake can mean millions in lost premium. Insurance filing work requires precision workflows where small mistakes lead to incorrect conclusions—not "writing assistance" where LLMs excel.
- Used as: Primary anchor example for precision-dependent tasks requiring deterministic rules versus probabilistic LLMs in insurance/compliance domain
- Key takeaway: Precision-dependent tasks requiring exact calculations, consistent execution, and audit trails need deterministic rules, not probabilistic LLMs
- Context domain: Insurance, compliance, deterministic workflows, precision calculations
- Do not reuse: This specific case study, insurance domain for rules vs LLMs examples

### Supporting Research
**Traditional AI Returns as LLMs Cause Concern (December 2025)**
- Claim: Classification tasks with fixed criteria (customer support ticket routing, document categorization, approval workflows) benefit from speed, cost efficiency, and consistency that rules engines or traditional machine learning provide. These systems don't hallucinate, don't produce variable outputs for identical inputs, and don't require governance overhead of managing probabilistic behavior. For high-volume processes requiring consistent execution, Forrester research validates that rules and RPA "remain the primary orchestrators of mission-critical flow."
- Used as: Framing for when deterministic automation outperforms LLMs
- Context domain: Rules engines, deterministic automation, classification tasks
- Do not reuse: This specific framing or Forrester research reference

### Supporting Statistics
**SERFF Insurance Filings Volume (2023, reported 2025)**
- Claim: SERFF processed 517,571 transactions in 2023 alone. These filings are the definitive record of how competitors set rates, where they plan to expand, and where they get approval for new ideas.
- Used as: Quantification of scale requiring deterministic execution
- Context domain: Insurance filings, high-volume precision workflows
- Do not reuse: This specific statistic or SERFF reference

### Central Concept
**"Rules vs LLMs = Decision Framework Based on Task Characteristics"**
- Used as: Framework for choosing deterministic rules versus probabilistic LLMs
- Represents: The gap between appropriate LLM use (language tasks requiring nuance) and inappropriate LLM use (precision-dependent tasks requiring exact calculations)
- Key insight: Task characteristics (precision requirements, consistency requirements, language requirements, volume requirements, explainability requirements) determine which approach delivers required outcomes
- Do not reuse: This specific framing for rules vs LLMs decision-making

### Frameworks Introduced
- **Precision-Dependent Tasks Require Rules**: Exact calculations, fixed criteria, consistent execution
- **Classification with Fixed Criteria Benefits from Rules**: Ticket routing, document categorization, approval workflows
- **LLMs Excel at Language Tasks Requiring Nuance**: Document summarization, content generation, conversational interfaces
- **Hybrid Architectures Combine Strengths**: Rules for precision-dependent tasks, LLMs for language tasks, orchestration coordinating between components

---

## Lesson 3.4: Hiring & Managing Technical Builders

### Primary Anchor Example
**AI Engineering Job Market (December 2025)**
- Full context: The AI engineering job market has detached from normal seasonal patterns—companies are hiring year-round, and the pressure to show momentum is intense. Non-technical founders face the challenge of hiring AI system builders who can deliver production-grade systems, not just functional prototypes. Traditional developer evaluation focuses on coding skills, but AI system builders require different capabilities: architectural thinking, systems design, production deployment experience.
- Used as: Primary anchor example for hiring challenges facing non-technical founders in AI system development
- Key takeaway: Non-technical founders need evaluation criteria that reveal architectural thinking and production experience, not coding skills
- Context domain: Hiring, technical contractors, AI system builders, startup hiring
- Do not reuse: This specific framing or job market context

### Supporting Research
**AI Developer Evaluation Criteria (December 2025)**
- Claim: AI system builders differ from traditional developers. They require architectural thinking, production experience, systems knowledge (RAG, guardrails, observability), prevention mindset, and verification capability. Evaluation should focus on these capabilities, not coding skills.
- Used as: Framing for what to look for in AI system builders
- Context domain: Hiring, technical evaluation, AI system builders
- Do not reuse: This specific list of capabilities

### Central Concept
**"You Don't Need to Code to Evaluate Coders"**
- Used as: Framework for non-technical builder evaluation of technical contractors
- Represents: The gap between traditional developer evaluation (coding skills) and AI system builder evaluation (architectural thinking, production experience, verification capability)
- Key insight: Non-technical builders can evaluate technical contractors by focusing on systems knowledge, architectural thinking, and verification methodology—not code inspection
- Do not reuse: This specific framing for technical builder evaluation

### Frameworks Introduced
- **Evaluation Criteria**: Architectural thinking, production experience, systems knowledge, prevention mindset, verification capability
- **Interview Questions**: Questions that reveal architectural thinking, failure mode thinking, verification methodology
- **Red Flags**: Vibe coding only, no verification methods, no failure mode thinking, no scalability awareness, no architectural knowledge
- **Accountability Structures**: Weekly PRD alignment, verification requirements, architecture documentation, decision documentation
- **Communication Protocols**: Change request processes, escalation triggers, second opinion protocols

---

**End of Running Context Log**

