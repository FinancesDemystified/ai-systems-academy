# PRD → Architecture

**[ENHANCER]**

**🎯 30-DAY CHALLENGE CHECKPOINT**

This lesson helps you complete Milestone 4: Translate your PRD into implementation-ready architecture (Days 25-28)

**LEARNING OBJECTIVE**

By the end, you will be able to:

* Translate PRD behavior specifications into architectural decisions
* Map PRD requirements to system layers (data, processing, orchestration, interface)
* Create implementation-ready architecture that technical builders can execute

**⏱ TIME BOX**

Read: 20 min | Apply: 20 min | Total: 40 min

**🎯 OUTPUT**

By the end, you will have:

* Your PRD-to-Architecture Translation Map — a document that maps every PRD requirement to architectural decisions

**A TOPIC VALUE**

* **Acceleration**: Translate PRD to architecture in 40 minutes using systematic mapping
* **Transformation**: From PRD specifications to implementation-ready architecture — enable technical builders to execute without ambiguity

---

## THE CONTEXT

Perforce's December 2025 PRD guide emphasizes that a PRD is a blueprint for development teams—it articulates what they're building, who it's for, and what purpose it will serve. But there's a critical translation step: PRDs specify behavior and requirements, while architecture specifies how systems are structured to deliver that behavior.

Developex's December 2025 research on PRDs reveals that PRDs must capture critical considerations early—power consumption limits, memory constraints, connectivity requirements, environmental factors. For AI systems, this means PRDs specify behavior (what the system does), while architecture specifies structure (how the system is organized to do it).

Without PRD-to-architecture translation, technical builders receive PRDs that specify what to build but not how to structure it—leading to implementation ambiguity, architectural inconsistencies, and expensive rebuilds. With systematic translation, you create implementation-ready architecture that technical builders can execute without guessing.

---

## THE CORE CONCEPT

**PRD → Architecture Translation** is the systematic process of mapping PRD behavior specifications to architectural decisions. Your PRD specifies what the system does; your architecture specifies how the system is structured to do it.

### The Translation Framework

Map PRD requirements to architectural decisions across four system layers:

1. **Data Layer Translation**: PRD data requirements → Data storage, access patterns, data flow
   - PRD specifies: "System processes customer transaction data"
   - Architecture specifies: "Transaction data stored in PostgreSQL, accessed via API, flows through validation pipeline before processing"

2. **Processing Layer Translation**: PRD behavior specifications → AI models, agents, decision logic
   - PRD specifies: "System analyzes transaction patterns to detect fraud"
   - Architecture specifies: "Fraud detection agent uses GPT-4 for pattern analysis, calls deterministic rule engine for validation, escalates to human reviewer when confidence < 80%"

3. **Orchestration Layer Translation**: PRD workflow requirements → Agent coordination, failure handling, handoffs
   - PRD specifies: "System coordinates data collection, analysis, and reporting"
   - Architecture specifies: "Orchestrator agent delegates to data collection agent, analysis agent, and reporting agent; implements retry logic with 3 attempts, escalates to human after failures"

4. **Interface Layer Translation**: PRD user interactions → User interfaces, error communication, success indicators
   - PRD specifies: "Users receive fraud alerts with explanation"
   - Architecture specifies: "Web interface displays alerts with confidence scores, source citations, and human review options; email notifications sent for high-priority alerts"

### The Decision-Making Process

For each PRD requirement, make architectural decisions:
- **What system layer handles this requirement?** (Data, Processing, Orchestration, Interface)
- **How does this requirement connect to other requirements?** (Integration points, dependencies)
- **What happens when this requirement fails?** (Failure modes, error handling, escalation)
- **How is this requirement verified?** (Test cases, monitoring, observability)

**Vibe approach**: "The PRD says what to build, the developer figures out how"
**Systems approach**: "The PRD specifies behavior, the architecture specifies structure—both are needed for implementation"

### The Translation Map

Your PRD-to-Architecture Translation Map documents:
- Every PRD requirement mapped to architectural decisions
- System layer assignments (which layer handles which requirement)
- Integration points (how requirements connect across layers)
- Failure mode translations (how PRD failure modes become architectural error handling)
- Verification translations (how PRD test cases become architectural observability)

---

## THE APPLICATION

**Step 1: Extract PRD Requirements** (5 min)
List every requirement from your PRD:
- Behavior specifications (what system does)
- Failure modes (what happens when things fail)
- System boundaries (what system does and doesn't do)
- Data requirements (what data flows through system)
- User interactions (how users interact with system)

**Step 2: Map to System Layers** (10 min)
For each requirement, assign to system layer:
- **Data Layer**: Requirements about data storage, access, flow
- **Processing Layer**: Requirements about AI models, agents, decision logic
- **Orchestration Layer**: Requirements about workflow coordination, failure handling
- **Interface Layer**: Requirements about user interactions, error communication

**Step 3: Make Architectural Decisions** (10 min)
For each requirement, specify architectural decisions:
- How is this requirement implemented? (Specific technologies, patterns, approaches)
- How does this requirement connect to others? (Integration points, dependencies)
- What happens when this requirement fails? (Error handling, escalation, recovery)
- How is this requirement verified? (Test cases, monitoring, observability)

**Step 4: Document Translation Map** (5 min)
Create your PRD-to-Architecture Translation Map documenting:
- PRD requirement → Architectural decision mappings
- System layer assignments
- Integration points
- Failure mode translations
- Verification translations

**Common Pitfalls:**
- Translating PRD requirements in isolation without considering integration points
- Making architectural decisions without referencing PRD failure modes
- Skipping verification translations (assuming technical builders will figure out testing)
- Not documenting integration points between requirements

**What "Good" Looks Like:**
A PRD-to-Architecture Translation Map that enables technical builders to:
- Understand how every PRD requirement becomes an architectural decision
- See integration points between requirements across system layers
- Implement failure handling based on PRD failure modes
- Create verification tests based on PRD test cases

---

## ARTIFACT TEMPLATE

**PRD-TO-ARCHITECTURE TRANSLATION MAP**

**Project:** [Your project name]
**Date:** [Today's date]
**Architect:** [Your name]

**1. PRD Requirements List**
[List every requirement from your PRD: behavior specifications, failure modes, system boundaries, data requirements, user interactions]

**2. System Layer Mappings**

**Data Layer Requirements:**
- [PRD Requirement]: [Architectural Decision]
  - Storage: [How data is stored]
  - Access: [How data is accessed]
  - Flow: [How data flows through system]

**Processing Layer Requirements:**
- [PRD Requirement]: [Architectural Decision]
  - Models/Agents: [What AI models/agents process this]
  - Decision Logic: [How decisions are made]
  - Tools: [What tools agents use]

**Orchestration Layer Requirements:**
- [PRD Requirement]: [Architectural Decision]
  - Coordination: [How workflows coordinate]
  - Failure Handling: [What happens when things fail]
  - Handoffs: [How work transfers between agents]

**Interface Layer Requirements:**
- [PRD Requirement]: [Architectural Decision]
  - User Interactions: [How users interact]
  - Error Communication: [How errors are shown]
  - Success Indicators: [How success is communicated]

**3. Integration Points**
[Document how requirements connect across layers, e.g., "Data Layer transaction data → Processing Layer fraud detection agent → Orchestration Layer escalation workflow → Interface Layer alert display"]

**4. Failure Mode Translations**
[Map PRD failure modes to architectural error handling, e.g., "PRD: 'System fails when data is incomplete' → Architecture: 'Data validation pipeline rejects incomplete data, returns error to user with specific missing fields, logs failure for monitoring'"]

**5. Verification Translations**
[Map PRD test cases to architectural observability, e.g., "PRD: 'Test fraud detection with known fraud patterns' → Architecture: 'Monitoring dashboard tracks fraud detection accuracy, alert triggers when accuracy drops below threshold'"]

---

**⚡ FAST PATH (10 MIN)**

1. Read: The Translation Framework section
2. Do: Map your top 5 PRD requirements to system layers
3. Skip: Detailed integration points (add later if needed)

**🧠 DEPTH PATH (OPTIONAL)**

* Advanced: Create detailed sequence diagrams showing how PRD requirements flow through system layers
* Advanced: Specify exact technologies and patterns for each architectural decision
* Advanced: Create detailed failure mode translation matrix mapping every PRD failure mode to architectural error handling

---

## KEY TAKEAWAYS

↳ PRD-to-architecture translation maps PRD behavior specifications to architectural decisions across four system layers (Data, Processing, Orchestration, Interface)
↳ Translation framework enables systematic mapping: PRD requirement → System layer assignment → Architectural decision → Integration points → Failure mode translation → Verification translation
↳ Translation map creates implementation-ready architecture that technical builders can execute without ambiguity
⚡ **Critical warning**: Translating PRD requirements in isolation without considering integration points leads to architectural inconsistencies and expensive rebuilds

---

## NEXT STEPS

* **Immediate action**: Complete your PRD-to-Architecture Translation Map using the template above
* **Short reflection**: Review your translation map—which PRD requirements were most challenging to translate to architecture? Why?
* **Pointer to next lesson**: Lesson 4.5 (Scaling Plans) will help you extend your architecture to handle growth
* **30-Day Challenge progress**: You're on track if by Day 28 you have completed your PRD-to-Architecture Translation Map

---

## DISCUSSION PROMPT

What was the most challenging PRD requirement to translate to architecture? How did you decide which system layer should handle it?

---

## 🏆 COMPLETION PROGRESS

This lesson contributes to architectural foundation completion by:
* **Requirement 2**: Complete architectural documentation (your PRD-to-Architecture Translation Map is part of your complete architecture)

Your PRD-to-Architecture Translation Map demonstrates your ability to translate requirements into implementation-ready architecture.

---

## RUNNING CONTEXT LOG (DO NOT REPEAT IN FUTURE LESSONS)

**Perforce PRD Guide (December 2025)** – Emphasizes PRD as blueprint for development teams articulating what they're building, who it's for, and what purpose it serves. Critical translation step: PRDs specify behavior and requirements, while architecture specifies how systems are structured to deliver that behavior. Used as framing for PRD-to-architecture translation necessity.

**Developex PRD Research (December 2025)** – Reveals PRDs must capture critical considerations early (power consumption limits, memory constraints, connectivity requirements, environmental factors). For AI systems, PRDs specify behavior (what system does), while architecture specifies structure (how system is organized to do it). Used as primary anchor example for PRD-to-architecture translation in requirements engineering domain.

**"PRD → Architecture Translation = Mapping Behavior Specifications to Architectural Decisions"** – Framework for understanding PRD-to-architecture translation as systematic process mapping PRD behavior specifications to architectural decisions across four system layers (Data, Processing, Orchestration, Interface).

