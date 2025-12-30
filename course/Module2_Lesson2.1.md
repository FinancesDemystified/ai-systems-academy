# Lesson 2.1: System-First PRDs

**[CORE]**

**🎯 30-DAY CHALLENGE CHECKPOINT**
You're on track if by Day 4-5 you have: Started drafting your System-First PRD using the framework from this lesson

**LEARNING OBJECTIVE**
By the end, you will be able to:

* Select the appropriate AI architectural pattern for your problem before specifying behavior
* Write PRDs that specify system behavior, not just outputs
* Define failure modes and verification protocols before building
* Create PRDs that prevent production breakdowns through architectural thinking

**⏱ TIME BOX**
Read: 20 min | Apply: 25 min | Total: 45 min

**🎯 OUTPUT**
By the end, you will have:

* System-First PRD Framework — a structured approach to writing PRDs that prevent failures

**A TOPIC VALUE**
* **Acceleration**: "Ship your first System-First PRD in 2 hours using this framework"
* **Transformation**: "From output-focused PRDs to behavior-specifying architectural documents"

---

## THE CONTEXT

Omega Healthcare Management Services automated 100 million transactions, saved 15,000+ employee hours monthly, and achieved 99.5% accuracy in medical billing and claims processing using AI tools. What made this different from the CNET failure? Their PRD specified system behavior, failure modes, and verification protocols before deployment—not just "generate accurate bills." They defined what "accurate" meant, what happens when accuracy drops, and how to detect failures in production. This system-first approach prevented the credibility crises that plague AI deployments.

Without system-first PRDs, you get output specifications without behavior specifications. You get success cases without failure modes. You get features without system boundaries. The result: systems that work in demos but collapse in production.

This lesson unlocks the capability to write PRDs that technical builders can execute without constant clarification, that prevent expensive rebuilds, and that give you verification protocols you can run without reading code.

---

## THE CORE CONCEPT

A System-First PRD doesn't just describe what the system should produce—it specifies how the system should behave under all conditions, including failure. Traditional PRDs assume deterministic behavior: "Input X produces Output Y." AI systems are probabilistic: "Input X usually produces Output Y, but sometimes produces Z, and occasionally fails entirely."

The System-First PRD Framework has four layers:

**Layer 1: Architectural Pattern Selection**
Before specifying behavior, select the architectural pattern that fits your problem: Simple LLM Application, RAG System, Agentic Workflow, Rules-Based System, Multi-Modal System, or Hybrid Architecture. This decision shapes all subsequent specifications. Example: "RAG System required because system must answer questions using internal knowledge base of 10,000+ documents. Simple LLM cannot access this proprietary information."

**Layer 2: Behavior Specification**
Instead of "The system generates accurate invoices," specify: "The system generates invoices with 99%+ accuracy. When confidence drops below 95%, the system flags the invoice for human review. When confidence drops below 80%, the system rejects the invoice and logs the reason."

**Layer 3: Failure Mode Specification**
For every success case, define the failure case: "If the AI cannot extract a required field (patient ID, procedure code, date), the system does not generate a partial invoice. Instead, it routes to manual processing queue with a structured error report."

**Layer 4: System Boundary Specification**
Define what the system is responsible for and what it is not: "The system processes claims from verified healthcare providers only. Claims from unverified sources are rejected before AI processing. The system does not make medical coding decisions—it only extracts and validates codes against the provider's historical patterns."

**Contrast: Vibe vs Systems**

Vibe approach: "Build an AI that generates invoices from medical bills. Make it accurate."
Systems approach: "Build an AI system that generates invoices with defined accuracy thresholds, routes failures to human review, and rejects inputs that violate system boundaries—all specified before the first line of code."

The System-First PRD transforms guesswork into architectural decisions. It gives you verification protocols you can execute without code literacy. It prevents the "works in demo, breaks in production" pattern by specifying behavior, not just outputs.

---

## THE APPLICATION

**Step 0: Use Your Complete Problem Diagnostic from Module 1.7** (5 min)
Before starting your PRD, review your Complete Problem Diagnostic from Module 1.7:
- [ ] Review your unified problem statement
- [ ] Identify which problem patterns (vibe coding, broken PRDs, context rot, non-determinism, incremental collapse, prompt limits) apply to your system
- [ ] Note which architectural patterns will address these problems
- [ ] Use this diagnostic as the foundation for your System-First PRD

**Step 1: Start with the Problem Statement**
Use your unified problem statement from Module 1.7, or define the problem in system terms: "Healthcare providers spend 20+ hours weekly manually processing claims. The bottleneck is data extraction accuracy and validation speed."

**Step 2: Select Architectural Pattern**
Choose the pattern that fits your problem before specifying behavior:
- **Simple LLM Application**: Direct Q&A, no document retrieval, no multi-agent coordination
- **RAG System**: Need to answer questions using internal documents/knowledge base
- **Agentic Workflow**: Need multiple AI agents coordinating multi-step processes
- **Rules-Based System**: Need exact calculations or deterministic classifications
- **Multi-Modal System**: Need to process images, audio, video alongside text
- **Hybrid Architecture**: Combination of patterns (specify which components use which)

Example: "RAG System required because system must answer customer support questions using internal knowledge base of product documentation. Simple LLM cannot access this proprietary information."

**Step 3: Specify Behavior, Not Just Outputs**
For each output, define the behavior:
- Normal behavior: "Extracts patient data with 99%+ accuracy"
- Degraded behavior: "When confidence < 95%, flags for review"
- Failure behavior: "When confidence < 80%, rejects and logs error"

**Step 4: Define Failure Modes for Every Success Case**
For "successfully processes claim," define:
- What happens if patient ID is missing?
- What happens if procedure code is invalid?
- What happens if date format is unrecognized?

**Step 5: Set System Boundaries**
Define what the system does and doesn't do:
- Does: Extracts and validates data from verified provider claims
- Doesn't: Make medical coding decisions or process unverified sources

**Step 6: Specify Verification Protocols**
Define how you'll verify without reading code:
- Test case: Submit 100 sample claims, measure accuracy
- Edge case: Submit claim with missing required field, verify rejection
- Failure case: Submit claim with invalid format, verify error logging

**Common Pitfalls:**
- Selecting architectural pattern after writing behavior specification (pattern should come first)
- Choosing wrong pattern (e.g., Simple LLM when RAG is needed, or Agentic when single agent suffices)
- Specifying outputs without behaviors
- Defining success without failure modes
- Assuming the system handles edge cases "intelligently"
- Skipping verification protocol specification

**What "Good" Looks Like:**
A System-First PRD has four sections: Architectural Pattern Selection (which pattern fits the problem and why), Behavior Specification (normal, degraded, failure), Failure Mode Analysis (what breaks and how), and Verification Protocol (how to test without code). Each section is executable by a non-technical builder.

**How This Contributes to Technical Independence:**
You can now write PRDs that technical builders execute without constant back-and-forth. You can verify implementations match specifications without reading code. You can catch architectural gaps before they become production failures.

---

## ARTIFACT TEMPLATE

**System-First PRD Framework**

**Problem Statement:**
[Define the problem in system terms—what breaks, who feels it, what happens if unsolved]

**Architectural Pattern Selection:**

*Selected Pattern:* [Simple LLM Application / RAG System / Agentic Workflow / Rules-Based System / Multi-Modal System / Hybrid Architecture]

*Rationale:* [Why this pattern fits your problem]

*Pattern-Specific Requirements:*
- [If RAG: Document sources, retrieval requirements, attribution needs]
- [If Agentic: Agent roles, coordination needs, failure handling]
- [If Rules: Precision requirements, deterministic criteria]
- [If Multi-Modal: Media types, processing requirements]
- [If Hybrid: Which components use which patterns and why]

**Behavior Specification:**

*Normal Behavior:*
- [What the system does when everything works]
- [Accuracy/performance thresholds]
- [Expected output format]

*Degraded Behavior:*
- [What happens when confidence/quality drops]
- [Thresholds that trigger degraded mode]
- [How the system signals degradation]

*Failure Behavior:*
- [What happens when the system cannot proceed]
- [Error handling and logging]
- [Fallback mechanisms]

**Failure Mode Analysis:**

For each success case, define:
- [What input conditions cause failure]
- [How the system detects failure]
- [What the system does when failure is detected]
- [How failures are logged and reported]

**System Boundaries:**

*System Does:*
- [Responsibilities and capabilities]

*System Doesn't:*
- [Limitations and exclusions]
- [What requires human intervention]

**Verification Protocol:**

*Happy Path Test:*
- [Input: X, Expected Output: Y, Verification Method: Z]

*Edge Case Test:*
- [Input: X (edge case), Expected Behavior: Y, Verification Method: Z]

*Failure Mode Test:*
- [Input: X (invalid), Expected Behavior: Y (rejection/error), Verification Method: Z]

---

## ⚡ FAST PATH (10 MIN)

1. Read: Behavior Specification section
2. Do: Write one behavior specification (normal, degraded, failure) for your current AI project
3. Skip: Failure Mode Analysis (do this in depth path)

## 🧠 DEPTH PATH (OPTIONAL)

**Advanced: The Non-Functional Requirements Layer**

System-First PRDs also specify non-functional requirements that traditional PRDs miss:
- **Observability**: How will you know the system is working? What metrics indicate health?
- **Scalability**: What happens when volume increases 10x? What are the capacity limits?
- **Security**: How does the system handle sensitive data? What access controls are required?

These requirements prevent the "works for 10 users, breaks for 1000" pattern.

---

## KEY TAKEAWAYS

↳ **Architectural pattern selection comes first**—choosing the right pattern (RAG, Agentic, Rules, etc.) shapes all subsequent behavior specifications and prevents expensive rebuilds
↳ System-First PRDs specify behavior (how systems act) not just outputs (what systems produce)
↳ Every success case needs a corresponding failure mode specification
↳ System boundaries prevent scope creep and clarify responsibilities
↳ Verification protocols let you test implementations without code literacy
⚡ **Critical warning**: Selecting the wrong architectural pattern or skipping pattern selection leads to systems that work in demos but fail in production—pattern selection is foundational, not optional

---

## NEXT STEPS

* **Immediate action**: Apply the System-First PRD Framework to your current AI project—start with Architectural Pattern Selection, then Behavior Specification
* **Short reflection**: Which architectural pattern fits your problem? Why? What would happen if you chose the wrong pattern?
* **Pointer to next lesson**: Lesson 2.2 (Mapping Agentic Workflows) shows how to visualize agentic workflows—if you selected Agentic Workflow pattern, this lesson is essential. If you selected other patterns, this lesson helps you understand when agentic workflows are needed.
* **30-Day Challenge progress**: By Day 5, you should have a draft System-First PRD with architectural pattern selected using this framework

---

## DISCUSSION PROMPT

**Which architectural pattern fits your problem—and why?** Share your pattern selection and rationale, or describe how selecting the wrong pattern could lead to expensive rebuilds.

---

## 🏆 COMPLETION PROGRESS

This lesson contributes to architectural foundation completion by:
* Teaching the PRD methodology required for architectural foundation
* Providing the framework for creating the PRD artifact needed for optional showcase (if creating one)

---

## RUNNING CONTEXT LOG (DO NOT REPEAT IN FUTURE LESSONS)

**Omega Healthcare Management Services Success (2025)**
- Full context: Automated 100 million transactions, saved 15,000+ employee hours monthly, achieved 99.5% accuracy in medical billing and claims processing using AI tools (UiPath). Success attributed to proper PRD methodology that specified behavior, failure modes, and verification protocols before deployment.
- Used as: Primary anchor example for System-First PRD success in healthcare/operations domain
- Key takeaway: PRD methodology that specifies behavior and failure modes prevents production breakdowns
- Context domain: Healthcare operations, administrative automation, AI system deployment
- Do not reuse: This specific case study, healthcare automation examples for PRD success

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

