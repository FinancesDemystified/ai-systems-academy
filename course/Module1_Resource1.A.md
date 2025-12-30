# Problem Diagnostic Checklist

**⏱ SETUP TIME:** 10 minutes
**🎯 WHEN TO USE:** At the start of any AI project, before major feature additions, or when diagnosing existing AI systems for architectural debt
**🚫 DON'T USE IF:** You're still in early ideation/validation phase and haven't built anything yet

**A TOPIC VALUE:**
* **Acceleration**: Complete comprehensive problem diagnosis in under 1 hour
* **Organization**: All Module 1 diagnostic tools unified into one actionable checklist

## WHAT THIS IS

A unified diagnostic checklist that synthesizes all Module 1 problem awareness assessments into one actionable tool. This resource operationalizes the six diagnostic frameworks from Lessons 1.1-1.6, allowing you to quickly identify architectural debt, specification gaps, context risks, non-determinism issues, incremental collapse signals, and prompt engineering limits.

**Why it matters:** Instead of completing six separate assessments, this checklist gives you a single pass-through that identifies all problem patterns. Use it to diagnose your current AI project comprehensively before moving to Module 2's framework solutions.

**What capability it unlocks:** You can now diagnose your entire AI system's health in one session, identifying interconnected problems that compound into system failure.

## HOW TO USE IT

1. **Complete the checklist** for your current AI project (or planned project if diagnosing before building)
2. **Mark each item** as: ✅ No Issue | ⚠️ At Risk | ❌ Problem Detected
3. **Prioritize fixes** based on criticality (financial, legal, safety implications)
4. **Document findings** in the summary section
5. **Use findings** as input for Module 2's System-First PRD and architectural solutions

**Pre-filled example:** See the example entries in each section below.

**Common mistakes:**
- Rushing through without testing actual system behavior
- Marking items as "No Issue" without verification
- Skipping sections that seem irrelevant (they might reveal hidden problems)
- Not documenting the "why" for each problem detected

## PROBLEM DIAGNOSTIC CHECKLIST

**Project Name:** [Your AI project]

**Date:** [Today's date]

**Instructions:** For each section, evaluate your system and mark: ✅ No Issue | ⚠️ At Risk | ❌ Problem Detected

---

### SECTION 1: VIBE CODING DEBT (From Lesson 1.1)

**Foundation & Architecture**
- [ ] I can explain how all major components connect without looking at code
- [ ] I have documentation that describes the system architecture
- [ ] I know what happens if any single component fails
- [ ] I understand the dependencies between features

**Testing & Verification**
- [ ] I test how features work together, not just in isolation
- [ ] I have test cases for edge cases and failure modes
- [ ] I can reproduce and explain any bug that appears
- [ ] I verify behavior matches specifications, not just "it looks right"

**Scaling & Growth**
- [ ] I know the current limits of my system (users, data volume, requests)
- [ ] I have a plan for what happens at 10x current usage
- [ ] I understand which parts will break first under load
- [ ] I've considered how new features will impact existing ones

**Maintenance & Understanding**
- [ ] I can modify one feature without breaking others
- [ ] I can explain why the system works the way it does
- [ ] I know which parts are most fragile or risky
- [ ] I have a way to roll back changes if something breaks

**Development Process**
- [ ] I plan architecture before building features
- [ ] I review how new features connect to existing ones
- [ ] I document decisions about why things are built a certain way
- [ ] I can onboard someone new without just showing them prompts

**Vibe Coding Risk Score:** Count ⚠️ and ❌ responses: _____
- 0-5: Low risk
- 6-12: Medium risk
- 13-20: High risk

---

### SECTION 2: PRD SPECIFICATION GAPS (From Lesson 1.2)

**Output Specification**
- [ ] PRD specifies what the AI system should produce
- [ ] PRD defines format and structure of outputs
- [ ] PRD includes quality thresholds (accuracy, confidence scores)
- [ ] PRD provides examples of good vs. bad outputs

**Behavior Specification**
- [ ] PRD specifies what happens when AI confidence is low
- [ ] PRD specifies what happens when AI encounters unknown inputs
- [ ] PRD specifies what happens when AI produces errors or hallucinations
- [ ] PRD specifies how system handles uncertainty or ambiguity
- [ ] PRD specifies fallback behaviors when AI fails

**Failure Mode Specification**
- [ ] PRD specifies known failure scenarios and system responses
- [ ] PRD specifies error detection and prevention mechanisms
- [ ] PRD specifies what happens when inputs are outside training distribution
- [ ] PRD specifies what happens when system performance degrades
- [ ] PRD specifies recovery protocols when failures occur

**Boundary Specification**
- [ ] PRD specifies what inputs/data types are in scope
- [ ] PRD specifies what inputs/data types are out of scope
- [ ] PRD specifies limits on system capabilities
- [ ] PRD specifies when system should refuse to process (guardrails)
- [ ] PRD specifies edge cases that are explicitly not supported

**Verification Specification**
- [ ] PRD specifies how to test if system works correctly (without reading code)
- [ ] PRD includes input/output test cases
- [ ] PRD includes edge case test scenarios
- [ ] PRD specifies performance benchmarks and thresholds
- [ ] PRD specifies how to verify system handles failure modes correctly

**PRD Gap Score:** Count ⚠️ and ❌ responses: _____
- 0-5: Low risk
- 6-12: Medium risk
- 13-20: High risk

---

### SECTION 3: CONTEXT ROT RISKS (From Lesson 1.3)

**Context Window Usage**
- [ ] I know my system's effective context window (not just advertised limit)
- [ ] I monitor context length and performance correlation
- [ ] I have thresholds for when context quality degrades
- [ ] I track where critical information appears in context (beginning/middle/end)

**Lost in the Middle Protection**
- [ ] I structure context to place critical information at beginning or end
- [ ] I avoid burying important facts in the middle of long contexts
- [ ] I test accuracy when information position changes
- [ ] I have strategies to surface middle-context information when needed

**Context Pollution Management**
- [ ] I filter irrelevant information before adding to context
- [ ] I remove redundant or conflicting information
- [ ] I prioritize high-signal content over low-signal content
- [ ] I limit noise from tool outputs, intermediate steps, or verbose logs

**Conversation History Management**
- [ ] I limit conversation history length (not just token count)
- [ ] I summarize or compress old messages when history grows
- [ ] I preserve recent, high-value messages in full detail
- [ ] I remove stale or irrelevant conversation segments

**RAG Context Management**
- [ ] I limit the number of retrieved chunks added to context
- [ ] I rank and prioritize retrieved chunks by relevance
- [ ] I avoid adding redundant information from multiple retrievals
- [ ] I structure retrieved content to maximize attention (beginning/end placement)

**Context Rot Risk Score:** Count ⚠️ and ❌ responses: _____
- 0-5: Low risk
- 6-12: Medium risk
- 13-20: High risk

---

### SECTION 4: NON-DETERMINISM RISKS (From Lesson 1.4)

**Evaluation vs Production Gap**
- [ ] I test for non-deterministic behavior, not just benchmark scores
- [ ] I run the same inputs multiple times to check for variability
- [ ] I measure production reliability, not just test accuracy
- [ ] I have metrics that capture real-world performance, not just evaluation performance

**Confidence Thresholds**
- [ ] I define minimum confidence scores for AI outputs
- [ ] I route low-confidence outputs to human review or fallback systems
- [ ] I monitor confidence distributions over time
- [ ] I have alerts when confidence drops below thresholds

**Retry and Fallback Logic**
- [ ] I have retry logic for non-deterministic failures
- [ ] I define fallback behaviors when AI outputs are unreliable
- [ ] I test fallback paths, not just happy paths
- [ ] I have human-in-the-loop protocols for critical decisions

**Reputation and Trust Protection**
- [ ] I detect and prevent inconsistent user experiences
- [ ] I have quality gates that prevent low-quality outputs from reaching users
- [ ] I monitor user feedback for unpredictability complaints
- [ ] I have protocols for handling reputation-damaging failures

**Critical System Protection**
- [ ] I identify which AI decision points are critical (financial, legal, healthcare, safety)
- [ ] I have extra guardrails for critical decision points
- [ ] I have audit trails for non-deterministic outputs in critical systems
- [ ] I have escalation protocols when critical systems behave unpredictably

**Non-Determinism Risk Score:** Count ⚠️ and ❌ responses: _____
- 0-5: Low risk
- 6-12: Medium risk
- 13-20: High risk

---

### SECTION 5: INCREMENTAL COLLAPSE RISKS (From Lesson 1.5)

**Foundation Stability Check**
- [ ] I've completed an architecture review in the last 5 feature additions
- [ ] I understand how existing features connect to each other
- [ ] I can explain what happens if any single feature fails
- [ ] I have documentation of current system dependencies

**The 5-Feature Rule**
- [ ] Number of features added since last architecture review: _____
- [ ] If 5 or more: I've scheduled an architecture review before adding more features
- [ ] If fewer than 5: I'm tracking toward the 5-feature checkpoint

**The Coupling Question: "What else might this break?"**
- [ ] For new features, I identify all existing features that might be affected
- [ ] I test interactions with potentially affected features
- [ ] I understand the dependencies new features will create
- [ ] I can trace how changes to features would impact others

**The Rollback Test: "Can we remove this cleanly?"**
- [ ] I can remove features without breaking other features
- [ ] I have rollback plans that don't create cascading failures
- [ ] I've tested removing features in safe environments
- [ ] Other features don't depend on feature side effects

**Foundation Stress Symptoms**
- [ ] No cascade effects: New features don't require fixing old features
- [ ] No explanation gaps: I can explain how features work and connect
- [ ] No fear factor: I'm not afraid to modify features later
- [ ] No debugging spiral: Adding features doesn't create new bugs in old features

**Incremental Collapse Risk Score:** Count ⚠️ and ❌ responses: _____
- 0-5: Low risk
- 6-12: Medium risk
- 13-20: High risk

---

### SECTION 6: PROMPT ENGINEERING LIMITS (From Lesson 1.6)

**Knowledge Requirements**
- [ ] All information needed is in the model's training data
- [ ] I don't need information the model wasn't trained on
- [ ] I can solve knowledge gaps with better prompts
- [ ] I don't need RAG, tool use, or external data sources

**Behavior Consistency**
- [ ] I need reliable, consistent output in specific formats
- [ ] Prompts alone produce variable results even with many examples
- [ ] I can achieve consistency through prompt engineering
- [ ] I don't need post-processing, validation layers, or structured outputs

**Scale and Production**
- [ ] This is a one-time or low-volume use case
- [ ] This needs to scale to production with many users
- [ ] Small prompt changes cause large behavior changes
- [ ] I need architecture that reduces prompt dependency

**Behavior Pattern Changes**
- [ ] I need to change how the model reasons or behaves fundamentally
- [ ] Prompts can guide behavior sufficiently
- [ ] I can achieve behavior changes through better prompting
- [ ] I don't need fine-tuning, orchestration, or architectural constraints

**Transition Signals Detected**
- [ ] Knowledge Gap: Need untrained information
- [ ] Consistency Problem: Can't achieve reliable formatting/behavior
- [ ] Scale Fragility: Prompt changes cause production instability

**Prompt Engineering Limit Score:** Count transition signals: _____
- 0: Prompt engineering appropriate
- 1-2: Hybrid approach needed
- 3: Systems thinking required

---

### SECTION 7: PROBLEM INTERCONNECTION ANALYSIS (From Lesson 1.7)

**How Problems Compound**
- [ ] I've identified how problems interconnect (e.g., vibe coding enables incremental collapse)
- [ ] I understand root causes that enable multiple problems
- [ ] I can explain how fixing one problem prevents others

**Unified Problem Statement**
- [ ] I've identified my top 3 interconnected problems
- [ ] I can explain how they compound into system failure
- [ ] I know what systems thinking solution I need (even if I don't know how to build it yet)

**Root Cause Identification**
- [ ] I've identified the root cause that enables most problems
- [ ] I understand why this root cause creates multiple symptoms
- [ ] I know what Module 2 framework will address this root cause

---

## DIAGNOSTIC SUMMARY

**Overall Risk Assessment:**

**Critical Problems (Must Fix Immediately):**
1. [Problem category and specific issue]
2. [Problem category and specific issue]
3. [Problem category and specific issue]

**Important Problems (Should Fix Soon):**
1. [Problem category and specific issue]
2. [Problem category and specific issue]

**Nice-to-Have Fixes (Can Address Later):**
1. [Problem category and specific issue]

**Problem Interconnection:**
[Write 2-3 sentences explaining how your top problems interconnect and amplify each other]

**Root Cause:**
[Identify the root cause that enables most problems]

**Systems Solution Direction:**
[State what Module 2 framework solution you need: System-First PRD, Agentic Workflows, Observability, Guardrails, etc.]

**Why This Solution Addresses Root Causes:**
[Explain how the systems solution prevents your interconnected problems at the source]

---

## IMPLEMENTATION CHECKLIST

**Pre-Use:**
- [ ] You have access to your AI system (or clear vision if planning new project)
- [ ] You can test system behavior (or have documentation if system isn't built yet)
- [ ] You have 1 hour of focused time to complete the diagnostic

**Steps:**
1. [ ] Complete Section 1: Vibe Coding Debt
2. [ ] Complete Section 2: PRD Specification Gaps
3. [ ] Complete Section 3: Context Rot Risks
4. [ ] Complete Section 4: Non-Determinism Risks
5. [ ] Complete Section 5: Incremental Collapse Risks
6. [ ] Complete Section 6: Prompt Engineering Limits
7. [ ] Complete Section 7: Problem Interconnection Analysis
8. [ ] Complete Diagnostic Summary
9. [ ] Prioritize fixes based on criticality
10. [ ] Document findings for Module 2 input

**Validation:**
- [ ] You've identified at least 3 critical problems
- [ ] You understand how problems interconnect
- [ ] You have a clear problem statement for Module 2
- [ ] You know which Module 2 frameworks will address your problems

---

## 🏆 COMPLETION CONNECTION

This diagnostic checklist directly supports architectural foundation completion by establishing **Problem Awareness**—the foundation requirement for all architectural thinking. Your completed diagnostic becomes part of your architectural foundation and optional showcase (if creating one), demonstrating that you can:

- Identify architectural debt systematically
- Recognize problem interconnections
- Translate problems into systems thinking solutions
- Prepare problem statements for architectural design

Use this diagnostic's findings as input for your System-First PRD (Module 2, Lesson 2.1) and architectural documentation (Module 4), both required for Systems Architect certification.

