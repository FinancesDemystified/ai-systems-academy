# Lesson 3.3: Rules vs LLMs

**[ENHANCER]**

**🎯 30-DAY CHALLENGE CHECKPOINT**
You're on track if by Day 11-20 you have: Submitted your PRD for live review, including decision framework for when to use deterministic rules versus LLMs in your system.

**LEARNING OBJECTIVE**
By the end, you will be able to:

* Identify when deterministic rules outperform LLMs for specific tasks
* Design decision frameworks for choosing rules versus LLMs
* Specify hybrid architectures that combine rules and LLMs appropriately
* Recognize precision-dependent tasks that require deterministic execution

**⏱ TIME BOX**
Read: 20 min | Apply: 25 min | Total: ≤45 min

**🎯 OUTPUT**
By the end, you will have:

* Rules vs LLMs Decision Framework — criteria-based framework for choosing deterministic rules versus LLMs for each component of your system

**A TOPIC VALUE**
* **Acceleration**: "Make rules vs LLMs decisions in 25 minutes using proven criteria"
* **Transformation**: "From guessing which approach to use to making evidence-based architectural decisions"
* **Organization**: "Complete decision framework organized into executable criteria, not scattered guidance"

---

## PREREQUISITES

Before starting this lesson, ensure you have completed:

- [ ] **System-First PRD** (Module 2.1) — You'll identify which components of your system require deterministic rules versus LLMs based on your PRD's specifications

**Why this is needed:** This lesson teaches you to make architectural decisions about when to use rules versus LLMs. Your PRD defines your system's components, precision requirements, and use cases—essential for applying the decision framework to determine which components need deterministic rules versus probabilistic LLMs.

**If you haven't completed this:** Return to Module 2 and complete Lesson 2.1 before proceeding. This lesson applies rules vs LLMs decision criteria to your specific system components, so you need your PRD as a reference point.

---

## THE CONTEXT

In December 2025, insurance carriers process hundreds of thousands of rate, rule, and form transactions through state insurance departments. These filings require exact math and exact linkage across tables, factors, relativities, and formulas. LLMs are probabilistic—they predict likely answers rather than performing exact calculations. If you ask an LLM to calculate a 3.5% rate increase over three years using a specific table, it may give a confident answer that is still wrong. In insurance, even a 0.01% mistake can mean millions in lost premium.

Insurance filing work is not "writing assistance"—it's a precision workflow where small mistakes lead to incorrect conclusions. General-purpose LLMs are built to generate plausible text from input, not to reliably preserve filing structure, track versions, run exact calculations, and produce audit-ready citations. Every year, carriers submit hundreds of thousands of transactions (517,571 in 2023 alone through SERFF), and each filing represents the definitive record of how competitors set rates, where they plan to expand, and where they get approval for new ideas.

**The result:** Insurance carriers use deterministic rules engines for filing calculations, document structure preservation, and audit trail generation—not LLMs. LLMs may assist with document summarization or initial drafting, but precision-dependent calculations, exact table lookups, and version tracking require deterministic rules that execute identically every time. This case demonstrates that not every task benefits from LLM capabilities—some require deterministic execution that rules engines provide.

This case demonstrates what separates appropriate LLM use from inappropriate LLM use: precision-dependent tasks requiring exact calculations, consistent execution, and audit trails need deterministic rules, not probabilistic LLMs.

---

## THE CORE CONCEPT

**Rules vs LLMs = Decision Framework Based on Task Characteristics**

The choice between deterministic rules and probabilistic LLMs isn't arbitrary—it's based on task characteristics that determine which approach delivers required precision, consistency, and explainability. Production systems require:

**1. Precision-Dependent Tasks Require Rules**
Tasks requiring exact calculations, fixed criteria, or consistent execution benefit from deterministic rules engines. Insurance rate calculations, financial modeling, actuarial analysis, and inventory optimization remain problematic for LLMs because numerical reasoning is an acknowledged weakness. Rules engines don't hallucinate, don't produce variable outputs for identical inputs, and don't require governance overhead of managing probabilistic behavior.

**2. Classification with Fixed Criteria Benefits from Rules**
Customer support ticket routing, document categorization, and approval workflows achieve faster and more accurate results with straightforward rules engines. These systems execute identically thousands or millions of times daily—probabilistic variation creates operational chaos. Forrester research validates that rules and RPA "remain the primary orchestrators of mission-critical flow" for high-volume processes requiring consistent execution.

**3. LLMs Excel at Language Tasks Requiring Nuance**
Tasks requiring language understanding, context interpretation, or creative generation benefit from LLMs. Document summarization, email drafting, content generation, and conversational interfaces leverage LLM capabilities. However, even these tasks may require hybrid architectures where LLMs handle language tasks and rules handle precision-dependent components.

**4. Hybrid Architectures Combine Strengths**
Production systems often combine rules and LLMs: rules handle precision-dependent calculations and fixed criteria, LLMs handle language understanding and generation, and orchestration layers coordinate between components. This hybrid approach leverages each technology's strengths while mitigating weaknesses.

**Vibe vs Systems Contrast:**
Vibe approach: "Use LLMs for everything—they're powerful and flexible"
Systems approach: "Use rules for precision-dependent tasks and fixed criteria, LLMs for language tasks requiring nuance—architectural decisions based on task characteristics"

---

## THE APPLICATION

**Step 1: Identify Task Characteristics (10 min)**

Analyze each component of your system:

1. **Precision Requirements**: Does the task require exact calculations or fixed criteria? (Rules)
2. **Consistency Requirements**: Must outputs be identical for identical inputs? (Rules)
3. **Language Requirements**: Does the task require language understanding or generation? (LLMs)
4. **Volume Requirements**: Will the task execute thousands or millions of times daily? (Rules for consistency)
5. **Explainability Requirements**: Must decisions be auditable and explainable? (Rules)

**Step 2: Apply Decision Criteria (10 min)**

For each component, apply decision criteria:

**Use Rules When:**
- Task requires exact calculations (financial, actuarial, mathematical)
- Fixed criteria apply (classification, routing, approval workflows)
- Consistent execution is required (high-volume processes)
- Audit trails are necessary (compliance, regulatory requirements)
- Explainability is critical (regulated industries, legal requirements)

**Use LLMs When:**
- Task requires language understanding or generation
- Context interpretation is needed (document analysis, summarization)
- Creative or variable outputs are acceptable
- Nuance and judgment are required (conversational interfaces, content generation)

**Step 3: Design Hybrid Architecture (5 min)**

Specify how rules and LLMs work together:

1. **Orchestration Layer**: Coordinates between rules and LLMs
2. **Rules Components**: Handle precision-dependent tasks
3. **LLM Components**: Handle language tasks requiring nuance
4. **Integration Points**: Define how components exchange data

**Common Pitfalls:**
- Using LLMs for precision-dependent calculations (insurance rate calculations, financial modeling)
- Using rules for language tasks requiring nuance (document summarization, conversational interfaces)
- Assuming one approach fits all components (hybrid architectures often required)
- Ignoring consistency requirements for high-volume processes (rules provide deterministic execution)

**What "Good" Looks Like:**
- Decision framework identifies precision-dependent tasks requiring rules
- Classification tasks with fixed criteria use rules engines
- Language tasks requiring nuance use LLMs
- Hybrid architecture coordinates rules and LLMs appropriately

---

## ARTIFACT TEMPLATE

**Rules vs LLMs Decision Framework**

**System Components:**

**Component 1: [Name]**
- Task Description: [What this component does]
- Precision Requirements: [Exact calculations? Fixed criteria?]
- Consistency Requirements: [Must outputs be identical?]
- Language Requirements: [Language understanding/generation needed?]
- Volume Requirements: [How many times executed daily?]
- Explainability Requirements: [Audit trails needed?]
- **Decision: [Rules / LLMs / Hybrid]**
- **Rationale: [Why this decision based on task characteristics]**

**Component 2: [Name]**
- [Repeat structure]

**Decision Criteria Summary:**

**Use Rules When:**
- [ ] Exact calculations required (financial, actuarial, mathematical)
- [ ] Fixed criteria apply (classification, routing, approval)
- [ ] Consistent execution required (high-volume processes)
- [ ] Audit trails necessary (compliance, regulatory)
- [ ] Explainability critical (regulated industries)

**Use LLMs When:**
- [ ] Language understanding/generation required
- [ ] Context interpretation needed (document analysis)
- [ ] Creative/variable outputs acceptable
- [ ] Nuance and judgment required (conversational interfaces)

**Hybrid Architecture Design:**

**Orchestration Layer:**
- [How rules and LLMs are coordinated]

**Rules Components:**
- [Which components use rules and why]

**LLM Components:**
- [Which components use LLMs and why]

**Integration Points:**
- [How components exchange data]

---

## ⚡ FAST PATH (10 MIN)

1. Read: THE CONTEXT section (insurance filings case study)
2. Do: Complete Component 1 analysis from Artifact Template
3. Skip: Detailed hybrid architecture design—focus on rules vs LLMs decision

---

## 🧠 DEPTH PATH (OPTIONAL)

**Advanced Hybrid Patterns:**
- Research orchestration frameworks that coordinate rules and LLMs
- Explore rules engines that generate executable IF-THEN logic from LLM outputs
- Study hybrid architectures in regulated industries (insurance, finance, healthcare)

**Domain-Specific Adaptations:**
- Insurance: Rate calculations (rules) + document summarization (LLMs)
- Finance: Risk scoring (rules) + market analysis (LLMs)
- Healthcare: Diagnostic coding (rules) + clinical note generation (LLMs)

---

## KEY TAKEAWAYS

↳ **Precision-dependent tasks require deterministic rules**—exact calculations, fixed criteria, and consistent execution benefit from rules engines, not probabilistic LLMs

↳ **Classification with fixed criteria benefits from rules**—ticket routing, document categorization, and approval workflows achieve faster and more accurate results with rules engines

↳ **LLMs excel at language tasks requiring nuance**—document summarization, content generation, and conversational interfaces leverage LLM capabilities

↳ **Hybrid architectures combine strengths**—production systems often combine rules for precision-dependent tasks and LLMs for language tasks, with orchestration coordinating between components

⚡ **Critical Warning:** Don't assume LLMs are appropriate for all tasks—precision-dependent calculations, fixed criteria classification, and high-volume consistent execution require deterministic rules. Using LLMs for these tasks creates operational chaos and compliance risks.

---

## NEXT STEPS

* **Immediate action**: Complete your Rules vs LLMs Decision Framework using the insurance filings case study criteria
* **Short reflection**: Identify which component of your system most clearly requires rules versus LLMs
* **Pointer to next lesson**: Lesson 3.4 (Hiring & Managing Technical Builders) will help you evaluate technical contractors who can implement rules engines and LLM systems
* **30-Day Challenge progress**: Include rules vs LLMs decision framework in your PRD submission (Day 11-20)

---

## DISCUSSION PROMPT

**Which component of your system most clearly requires deterministic rules versus LLMs—and why?** Share your decision framework and get feedback from other members.

---

## 🏆 COMPLETION PROGRESS

This lesson contributes to architectural foundation completion by:
* Demonstrating architectural decision-making for rules versus LLMs
* Preparing decision frameworks for PRD submission (required for foundation)
* Building toward optional showcase (if creating one) (rules vs LLMs architecture documentation)

---

## RUNNING CONTEXT LOG (DO NOT REPEAT IN FUTURE LESSONS)

**Primary Anchor Example:**
**Insurance Filings Precision Requirements (December 2025)**
- Full context: Insurance carriers process hundreds of thousands of rate, rule, and form transactions through state insurance departments (517,571 in 2023 alone through SERFF). Filings require exact math and exact linkage across tables, factors, relativities, and formulas. LLMs are probabilistic and predict likely answers rather than performing exact calculations. Even a 0.01% mistake can mean millions in lost premium. Insurance filing work requires precision workflows where small mistakes lead to incorrect conclusions—not "writing assistance" where LLMs excel.
- Used as: Primary anchor example for precision-dependent tasks requiring deterministic rules versus probabilistic LLMs in insurance/compliance domain
- Key takeaway: Precision-dependent tasks requiring exact calculations, consistent execution, and audit trails need deterministic rules, not probabilistic LLMs
- Context domain: Insurance, compliance, deterministic workflows, precision calculations
- Do not reuse: This specific case study, insurance domain for rules vs LLMs examples

**Supporting Research:**
**Traditional AI Returns as LLMs Cause Concern (December 2025)**
- Claim: Classification tasks with fixed criteria (customer support ticket routing, document categorization, approval workflows) benefit from speed, cost efficiency, and consistency that rules engines or traditional machine learning provide. These systems don't hallucinate, don't produce variable outputs for identical inputs, and don't require governance overhead of managing probabilistic behavior. For high-volume processes requiring consistent execution, Forrester research validates that rules and RPA "remain the primary orchestrators of mission-critical flow."
- Used as: Framing for when deterministic automation outperforms LLMs
- Context domain: Rules engines, deterministic automation, classification tasks
- Do not reuse: This specific framing or Forrester research reference

**Supporting Statistics:**
**SERFF Insurance Filings Volume (2023, reported 2025)**
- Claim: SERFF processed 517,571 transactions in 2023 alone. These filings are the definitive record of how competitors set rates, where they plan to expand, and where they get approval for new ideas.
- Used as: Quantification of scale requiring deterministic execution
- Context domain: Insurance filings, high-volume precision workflows
- Do not reuse: This specific statistic or SERFF reference

**Central Concept:**
**"Rules vs LLMs = Decision Framework Based on Task Characteristics"**
- Used as: Framework for choosing deterministic rules versus probabilistic LLMs
- Represents: The gap between appropriate LLM use (language tasks requiring nuance) and inappropriate LLM use (precision-dependent tasks requiring exact calculations)
- Key insight: Task characteristics (precision requirements, consistency requirements, language requirements, volume requirements, explainability requirements) determine which approach delivers required outcomes
- Do not reuse: This specific framing for rules vs LLMs decision-making

**Frameworks Introduced:**
- **Precision-Dependent Tasks Require Rules**: Exact calculations, fixed criteria, consistent execution
- **Classification with Fixed Criteria Benefits from Rules**: Ticket routing, document categorization, approval workflows
- **LLMs Excel at Language Tasks Requiring Nuance**: Document summarization, content generation, conversational interfaces
- **Hybrid Architectures Combine Strengths**: Rules for precision-dependent tasks, LLMs for language tasks, orchestration coordinating between components

