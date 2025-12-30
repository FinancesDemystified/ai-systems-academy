# Module 2: Running Context Log (RCL)
## Anti-Redundancy Reference for Future Lesson Generation

**Purpose:** This log tracks all external examples, statistics, case studies, anchor metaphors, and factual claims used in Module 2 lessons. Do not repeat any items from this log in future Module 2 lessons. Each lesson's context must introduce net-new external signal. Also avoid duplicating Module 1 RCL items.

**Last Updated:** December 26, 2025

---

## Lesson 2.1: System-First PRDs

### Primary Anchor Example
**Omega Healthcare Management Services Success (2025)**
- Full context: Automated 100 million transactions, saved 15,000+ employee hours monthly, achieved 99.5% accuracy in medical billing and claims processing using AI tools (UiPath). Success attributed to proper PRD methodology that specified behavior, failure modes, and verification protocols before deployment.
- Used as: Primary anchor example for System-First PRD success in healthcare/operations domain
- Key takeaway: PRD methodology that specifies behavior and failure modes prevents production breakdowns
- Context domain: Healthcare operations, administrative automation, AI system deployment
- Do not reuse: This specific case study, healthcare automation examples for PRD success

### Supporting Research
**Product Engineering Lifecycle Guide (2026 Edition)**
- Claim: Most products fail because architecture cannot survive scale, change, or real-world constraints. Blueprinting stage requires PRD-lite, opportunity statement, and risk view before writing code.
- Used as: Framing for the importance of architectural thinking in PRD creation
- Context domain: Product engineering, architectural planning, risk management
- Do not reuse: This specific framing or source

**AI Product Manager Guide (2025)**
- Claim: AI tools compress PRD creation from 3 hours to 30 minutes, but structure and completeness still require human strategic decisions. AI handles structure while humans focus on strategic decisions.
- Used as: Supporting context for PRD creation efficiency with AI assistance
- Context domain: Product management, AI-assisted documentation, workflow efficiency
- Do not reuse: This specific time compression statistic

### Frameworks Introduced
- **The System-First PRD Framework**: Three layers—Behavior Specification (normal, degraded, failure), Failure Mode Specification (for every success case), System Boundary Specification (what system does and doesn't do)
- **Behavior vs Output Specification**: PRDs must specify how systems behave under all conditions, not just what they produce
- **Verification Protocol**: Test cases that non-technical builders can execute without code literacy

---

## Lesson 2.2: Mapping Agentic Workflows

### Primary Anchor Example
**Cisco 2025 Global Survey on Agentic AI in Customer Support**
- Full context: Projects that 56% of customer support interactions will use agentic AI by mid-2026, rising to 68% by 2028. Over 8,000 business and technology leaders surveyed. Contact centers shifting from AI-assisted to AI-orchestrated operations.
- Used as: Primary anchor example for agentic AI adoption scale and workflow orchestration importance
- Key takeaway: Agentic AI adoption is accelerating, but systems need formal orchestration frameworks to prevent failures
- Context domain: Customer support, agentic AI adoption, workflow orchestration
- Do not reuse: This specific survey, customer support domain for agentic workflows

### Supporting Research
**Multi-Agent AI Systems Failure Prevention Research (2025)**
- Claim: Systems lacking formal orchestration frameworks experience significantly higher failure rates. When agents experience three consecutive failures, orchestrator should validate and isolate that agent from the multi-agent workflow.
- Used as: Framing for the importance of workflow mapping and failure containment
- Context domain: Multi-agent systems, orchestration patterns, failure prevention
- Do not reuse: This specific research or framing

### Central Concept
**Orchestration vs Choreography Pattern Distinction**
- Orchestration: Central coordinator agents for task delegation and workflow management (clear coordination, potential bottlenecks)
- Choreography: Event-driven autonomous agents in publish-subscribe architectures (better scalability, increased coordination complexity)
- Production deployments typically use hybrid approaches
- Used as: Framework for specifying coordination patterns in workflow maps
- Context domain: System architecture, coordination patterns, workflow design
- Do not reuse: This specific pattern distinction

### Frameworks Introduced
- **The Workflow Mapping Framework**: Four components—Agent Roles and Responsibilities, Decision Points and Handoffs, Failure Containment Boundaries, Orchestration vs Choreography
- **Failure Containment**: How failures are detected, contained, and logged to prevent cascading errors
- **Coordination Pattern Specification**: Choosing orchestration, choreography, or hybrid based on system requirements

---

## Lesson 2.3: Observability

### Primary Anchor Example
**DoorDash-Deductive Case Study (December 2025)**
- Full context: DoorDash used Deductive's AI reasoning engine to shrink incident resolution time by identifying root causes that traditional observability tools missed. Modern systems generate complexity at a rate that outpaces tools designed for deterministic software.
- Used as: Primary anchor example for AI observability success in operations/e-commerce domain
- Key takeaway: AI-specific observability tools that explain "why" failures occur are essential for production AI systems
- Context domain: E-commerce operations, incident resolution, AI reasoning engines
- Do not reuse: This specific case study, e-commerce domain for observability

### Supporting Research
**$500K Data Observability Stack Failure (December 2025)**
- Full context: Organizations spending $500K on data observability stacks (Monte Carlo, Datadog, and 8 other tools) report catching 0% of their actual problems. Traditional observability captures what broke but rarely explains why.
- Used as: Framing for the limitations of traditional observability tools for AI systems
- Context domain: Data observability, monitoring tools, production failures
- Do not reuse: This specific statistic or framing

**AI Observability Maturity Pattern (2025)**
- Claim: The new reliability metric became "recovery," not "perfection." Logging prompts alone wasn't enough. Mature stacks instrument agent decisions: tool calls, retrieved documents, intermediate steps, approvals, overrides, and post-hoc traceability.
- Used as: Framework for what mature AI observability looks like
- Context domain: AI system monitoring, observability best practices, production reliability
- Do not reuse: This specific framing or pattern

### Frameworks Introduced
- **The Observability Requirements Framework**: Three layers—Decision Instrumentation (what agents decide and why), Behavioral Drift Detection (metrics that indicate health degradation), End-to-End Traceability (how to reconstruct failure scenarios)
- **AI-Specific Observability**: Beyond traditional metrics—instrument agent decisions, detect behavioral drift, enable full traceability
- **Recovery Metrics**: Time to detect, diagnose, and resolve incidents as reliability indicators

---

## Lesson 2.4: Guardrails & Determinism

### Primary Anchor Example
**NSA and CISA 2025 Guidance on Secure AI Design**
- Full context: Mandates secure-by-design approach for AI in safety-critical systems. Requires "Engineer fail-safe behavior: Implement robust guardrails and manual override mechanisms that limit the potential consequences of AI failures." Mandates human oversight for critical decisions affecting physical environment.
- Used as: Primary anchor example for guardrail requirements in safety-critical and compliance domains
- Key takeaway: Guardrails are foundational infrastructure, not optional extras—especially for safety-critical systems
- Context domain: Security, compliance, safety-critical systems, regulatory guidance
- Do not reuse: This specific guidance, security/compliance domain for guardrails

### Supporting Research
**Enterprise Guardrail Adoption (2025)**
- Claim: By the end of 2025, more than half of enterprises were expected to use third-party guardrail services rather than building in-house. Commercial platforms provided immediate compliance frameworks and 3-6 month deployment timelines, making them rational choices when regulatory deadlines loomed.
- Used as: Framing for guardrail implementation approaches and market maturity
- Context domain: Enterprise AI adoption, guardrail platforms, compliance frameworks
- Do not reuse: This specific statistic or framing

**Steer SDK v0.2 Assert-Style Guardrails (December 2025)**
- Full context: Apache-2.0 Python library brings assert-style guardrails to AI agents by wrapping functions with verifiers (e.g., RegexVerifier, JsonVerifier) and blocking unsafe or malformed outputs before code runs. Pairs deterministic checks with local dashboard and "Teach" loop for corrective rules without redeploys.
- Used as: Example of deterministic guardrail implementation pattern
- Context domain: AI agent development, deterministic validation, guardrail tooling
- Do not reuse: This specific tool or implementation pattern

### Central Concept
**Deterministic vs Probabilistic Guardrails Distinction**
- Deterministic guardrails: Provide predictable behavior (regex for email detection always produces same result)
- Probabilistic models: Variable outputs even with identical inputs
- Critical distinction: Use deterministic checks for critical guardrails, not LLM-based validation
- Used as: Framework for choosing guardrail implementation approach
- Context domain: System design, validation patterns, reliability engineering
- Do not reuse: This specific distinction

### Frameworks Introduced
- **The Guardrails & Determinism Framework**: Four layers—Input Guardrails (validate inputs), Output Guardrails (check outputs), Deterministic Validation (code-backed checks), Fail-Safe Behavior (what happens when guardrails trigger)
- **Layered Guardrail Architecture**: Defense-in-depth with multiple safety checks
- **Manual Override Mechanisms**: Human-in-the-loop for critical decisions with auditability

---

## Lesson 2.5: The Non-Technical Audit

### Primary Anchor Example
**Anthropic Bloom Framework (2025)**
- Full context: Open source tool for automated behavioral evaluations of frontier AI models. Demonstrates that behavioral evaluations can reliably distinguish models with different behavioral tendencies when you systematically test behavior, not code.
- Used as: Primary anchor example for behavioral testing methodology in AI systems
- Key takeaway: Systematic behavioral verification is more reliable than code inspection for AI systems
- Context domain: AI evaluation, behavioral testing, model assessment
- Do not reuse: This specific tool or framework

### Supporting Research
**Vibe Testing Failure Pattern (2025)**
- Claim: Organizations report that "vibe testing" (testing by feel) catches 0% of production failures. The difference between success and failure is systematic behavioral verification versus trusting that "it looks right."
- Used as: Framing for the importance of systematic verification protocols
- Context domain: Software testing, quality assurance, production reliability
- Do not reuse: This specific statistic or framing

**Cisco MCP Scanner Behavioral Code Analysis (2025)**
- Full context: Introduces behavioral code threat analysis that connects semantic and behavioral mismatch between what a tool claims to do and what it actually does. Uses interprocedural dataflow analysis to track how data moves across functions.
- Used as: Supporting context for behavioral verification approaches
- Context domain: Security analysis, code verification, behavioral testing
- Do not reuse: This specific tool or approach

### Frameworks Introduced
- **The Non-Technical Verification Protocol**: Step-by-step audit process with systematic test cases—Specification Alignment, Happy Path Testing, Edge Case Testing, Failure Mode Testing, Scale Simulation, Integration Verification, Architecture Interview (10 questions), Red Flag Assessment
- **The 3-Layer Verification**: Does it work? Does it fail gracefully? Does it scale?
- **The Stranger Test**: Can someone unfamiliar reproduce expected results using only PRD and test cases?
- **The Boundary Probe**: Test at 0 (empty), 1 (minimum), many (normal), and broken (invalid) inputs

---

## Lesson 2.6: Scalability

### Primary Anchor Example
**AI Agent Adoption Market Data (Q1 2025)**
- Claim: 62% of organizations are experimenting with AI agents to drive enterprise-level value. As adoption accelerates, the challenge is no longer whether agents work in isolation, but whether the underlying architecture is strong enough to move from experimentation to production.
- Used as: Primary anchor example for scalability challenges in AI agent adoption
- Key takeaway: Architecture decisions become risk decisions as agentic systems move from experimentation to production
- Context domain: Enterprise AI adoption, agentic systems, scalability challenges
- Do not reuse: This specific statistic or framing

### Supporting Research
**Legacy Architecture Breaking Under AI Workloads (2025)**
- Full context: Legacy platforms follow monolithic or tightly layered architectures that break under modern AI workloads. AI systems scale differently from traditional applications—workloads spike suddenly due to inference demand, retraining cycles, or downstream dependencies. These unpredictable scaling patterns represent the most visible AI implementation challenges once systems move beyond pilot stages.
- Used as: Framing for why scalability requirements are essential for AI systems
- Context domain: System architecture, legacy modernization, AI workload patterns
- Do not reuse: This specific framing or pattern

**Age of Inference Transition (2025)**
- Claim: AI companies are transitioning from the "Age of Scaling" (bigger models, more parameters) to the "Age of Inference" (faster execution, better tooling). Owning the runtime layer matters as much as owning the model layer.
- Used as: Supporting context for scalability architecture patterns
- Context domain: AI infrastructure, runtime optimization, scaling strategies
- Do not reuse: This specific framing or transition concept

### Frameworks Introduced
- **The Scalability Requirements Framework**: Four components—Capacity Limits Specification (current, target, peak/off-peak), Workload Pattern Analysis (inference spikes, retraining cycles, dependencies), Scaling Triggers and Mechanisms (auto-scale conditions, manual override), Failure Modes at Scale (what breaks when limits exceeded)
- **Modular Architecture for Scale**: Component isolation, stateless design, caching layers, queue-based processing
- **Scale Testing Protocol**: Load test, spike test, failure test with pass/fail criteria

---

## Lesson 2.7: When to Vibe vs When to System

### Primary Anchor Example
**December 12, 2025 AI Agent Inflection Point**
- Full context: Marked critical inflection point where AI agents moved decisively from experimental prototypes to production-ready platforms. GitHub trending list showcased transformation through production-ready agent frameworks. The production stack became ready, shifting question from "if AI agents will transform software development" to "whether you're prepared for how quickly that transformation is happening."
- Used as: Primary anchor example for prototype-to-production transition in AI agent development
- Key takeaway: The transition from prototype to production requires architectural rigor, not just functional completion
- Context domain: AI agent development, production deployment, prototype-to-production transition
- Do not reuse: This specific date or inflection point framing

### Supporting Research
**Contextual Debt Concept (2025)**
- Full context: "Vibe Coding" creates a new form of technical debt—contextual debt. Traditional tech debt: "We wrote this quickly, we understand it, and we know we need to fix it later." Contextual debt (AI debt): "The AI wrote this. We don't fully understand how it works, so we are afraid to touch it."
- Used as: Framing for why prototype-to-production transition is critical for AI systems
- Context domain: Technical debt, AI development practices, code maintainability
- Do not reuse: This specific framing or debt concept

**Vibe Coding Productivity Impact (2025)**
- Claim: Vibe coding was one of the clearest productivity inflection points of 2025, shifting software creation from an engineer-only activity to rapid, language-driven prototyping accessible to managers and founders. While not production-ready by default, its impact is measurable in faster time to market, six-figure cost savings per prototype, and enterprise-scale ROI.
- Used as: Supporting context for appropriate vibe coding contexts (validation, experimentation)
- Context domain: Software development productivity, rapid prototyping, AI-assisted coding
- Do not reuse: This specific statistic or framing

### Frameworks Introduced
- **The Vibe-to-System Decision Framework**: Four key tests—The Throwaway Test ("Would I be okay deleting this tomorrow?"), The Dependency Check ("Is anything critical relying on this?"), The 10-User Rule (Vibe until 10 users, then architect), The Revenue Line (Any revenue dependency = mandatory architecture)
- **Appropriate Vibe Contexts**: Validation, throwaway experiments, internal tools, proof-of-concept demos
- **Transition Signals**: User count exceeds 10, revenue dependency emerges, critical systems depend on it, technical debt accumulates

---

## Lesson 2.8: First-Principles Logic

### Primary Anchor Example
**AI Architecture Shift from Model Size to System Design (2026)**
- Claim: In 2026, the most advanced AI products will be defined by their architecture rather than the number of parameters. The key to success is intelligently and efficiently orchestrating specialized models to address specific business outcomes. Generative AI was designed for NLP, but the shift is from AI model size to system design.
- Used as: Primary anchor example for first-principles thinking in AI architecture
- Key takeaway: Architecture decisions matter more than model parameters—question assumptions, rebuild from fundamentals
- Context domain: AI architecture, system design, product development
- Do not reuse: This specific framing or shift concept

### Supporting Research
**Intellect Design Arena First Principles Application (2025)**
- Full context: Enterprise-grade financial technology leader known for its AI-First approach and application of First Principles Thinking, Open Finance Architecture, and Design Thinking to reimagine banking and insurance institutions.
- Used as: Example of first-principles thinking applied to industry transformation
- Context domain: Financial technology, enterprise AI, architectural innovation
- Do not reuse: This specific company or application

**Cognitive Data Architecture Concept (2025)**
- Claim: If your AI feels slow, expensive or risky, the problem isn't the models—it's the data, and cognitive data architecture is the fix. This represents first-principles thinking applied to data architecture.
- Used as: Supporting context for first-principles problem identification
- Context domain: Data architecture, AI system optimization, problem diagnosis
- Do not reuse: This specific framing or concept

### Frameworks Introduced
- **The First-Principles Decision Framework**: Four steps—Identify the Fundamental Problem (break down to core truth), Question Every Assumption (challenge conventions), Rebuild from Fundamental Truths (design from scratch), Test and Iterate (validate first-principles solution)
- **Assumption Questioning Protocol**: Why do conventions exist? Are they necessary? What if we didn't follow them?
- **Fundamental Problem Identification**: Surface problem vs. fundamental problem, core requirements analysis

---

**End of Running Context Log**

