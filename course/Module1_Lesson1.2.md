# Why 90% of AI PRDs are Broken

**[CORE]**

**🎯 30-DAY CHALLENGE CHECKPOINT**

This lesson helps you complete Milestone 1: Diagnose your current AI project for PRD specification gaps (Days 1-3)

**LEARNING OBJECTIVE**

By the end, you will be able to:

* Identify the most common PRD specification failures that lead to AI project collapse
* Recognize when your PRD lacks the architectural clarity needed for production systems
* Create PRD specifications that prevent the 60-70% of failures caused by misaligned requirements

**⏱ TIME BOX**

Read: 15 min | Apply: 25 min | Total: 40 min

**🎯 OUTPUT**

By the end, you will have:

* Your PRD Gap Analysis — a diagnostic that reveals where your current specification will break in production

**A TOPIC VALUE**

* **Acceleration**: Identify PRD specification gaps in 20 minutes before building
* **Transformation**: From vague requirements to production-ready specifications that prevent expensive rebuilds

## THE CONTEXT

In late 2024, CNET quietly deployed AI-generated finance articles at scale. Within weeks, errors, hallucinations, and credibility scandals forced a public retraction. The root cause wasn't the AI model—it was the PRD. The specification focused on "generate articles" without defining accuracy thresholds, verification protocols, or failure modes. When the system scaled, it broke in ways the PRD never anticipated.

Carnegie Mellon's HCI Institute reports that nearly 90% of AI projects ultimately fail. According to research from SmartDev, 60-70% of these failures stem from misaligned or incomplete requirements—not technical limitations. The problem isn't that AI can't deliver. The problem is that most PRDs specify what AI should do, not how it should behave when it fails, scales, or encounters edge cases.

**But here's what the research doesn't capture:** Builders using no-code tools face broken PRDs even earlier. You build in Lovable or Bolt without a PRD, hit "database relationship errors" or "API integration failures" you can't solve, and spin for weeks. The tool isn't broken—your specification is. When you don't specify behaviors, the tool guesses. When the guess is wrong, you get errors. When you fix errors by guessing what the tool needs, you create more errors. This is the no-code spinning trap: broken PRDs cause tool errors, not tool bugs.

Without proper PRD specification, you'll discover critical gaps in Week 8 that should have been caught in Week 1—or you'll discover them in Week 2 when you're stuck in error loops. You'll build systems that work in demos but collapse under production load—or you'll build systems that don't even work in demos because you're spinning in tool errors. You'll spend 3-5x the original development time rebuilding because the foundation—the specification—was never complete.

## THE CORE CONCEPT

A **broken PRD** is one that specifies outputs but not behaviors, success cases but not failure modes, and features but not system boundaries. Traditional software PRDs can get away with "user clicks button, system processes payment." AI PRDs need more: "user clicks button, system processes payment, but if confidence score drops below 0.85, system routes to human review and logs uncertainty reason."

The gap between traditional and AI PRDs comes from three fundamental differences:

### 1. The Non-Determinism Problem

Traditional software: Same input = same output. Your PRD can specify "when user submits form, validate email format." The system either validates or rejects—predictable, testable, verifiable.

AI systems: Same input = variable output. Your PRD must specify not just what happens, but what happens when the AI is uncertain, when it hallucinates, when it produces a low-confidence result. Most PRDs skip this entirely, assuming AI will "just work."

### 2. The Specification-to-Behavior Gap

Traditional PRDs specify logic: "If account balance < $0, reject transaction." AI PRDs must specify behavior: "If account balance < $0, reject transaction, but if AI confidence in balance calculation < 0.9, flag for human review and explain uncertainty."

Most broken PRDs stop at the first part. They don't define what happens when the AI isn't sure, when it encounters data it hasn't seen, or when it needs to explain its reasoning.

### 3. The Scale Assumption

Traditional PRDs can assume linear scaling: "System handles 1000 users." AI PRDs must account for non-linear degradation: "System handles 1000 users, but if input patterns shift beyond training distribution, accuracy degrades by X% and system must trigger retraining protocol."

Most PRDs assume AI performance is static. They don't specify monitoring thresholds, drift detection, or retraining triggers. When the system degrades in production, there's no specification to guide the response.

### The Three PRD Failure Patterns

**Pattern 1: Output Specification Without Behavior Specification**
- PRD says: "Generate personalized recommendations" (or in no-code: "Build a recommendation feature")
- Missing: What happens when confidence is low? How does system handle new users with no history? What's the fallback when recommendations fail? (In no-code: Tool guesses these behaviors, guesses wrong, creates errors)

**Pattern 2: Success Cases Without Failure Modes**
- PRD says: "AI assistant answers customer questions" (or in no-code: "Build a chatbot")
- Missing: What happens when AI doesn't know? When it hallucinates? When it gives conflicting answers? How does system detect and prevent these failures? (In no-code: Tool doesn't know what to do when things fail, creates error loops)

**Pattern 3: Feature Specification Without System Boundaries**
- PRD says: "AI analyzes documents and extracts key information" (or in no-code: "Build a document upload feature")
- Missing: What document types are in scope? What's the accuracy threshold? How does system handle corrupted files, unsupported formats, or documents outside training distribution? (In no-code: Tool doesn't know boundaries, tries to handle everything, creates validation errors)

### Vibe vs Systems

The vibe approach says: "Write a PRD that describes what the AI should do, then build it and see what happens." The systems approach says: "Write a PRD that specifies behaviors, failure modes, boundaries, and verification protocols—then build to the specification."

The difference isn't documentation—it's architectural thinking. Systems PRDs make dependencies explicit. Vibe PRDs leave them hidden until production breaks.

## THE APPLICATION

Your first step is diagnosis. Use the PRD Gap Analysis below to evaluate your current or planned AI project specification.

**Step 1: Review Your PRD (or Project Plan)**

If you have a PRD, review it. If you don't, write down what you've specified about your AI system—even if it's just in your head or in conversations with developers.

**Step 2: Complete the Gap Analysis**

For each section, check whether your PRD specifies the required elements. Be honest—if it's not written down, it's not specified.

**Step 3: Identify Critical Gaps**

Focus on gaps in failure modes, boundaries, and verification. These are where production breaks happen.

**Step 4: Prioritize Fixes**

Not every gap needs immediate attention, but some do. If your system handles financial transactions, medical advice, or legal compliance, failure mode gaps are critical. If it's an internal tool, you might prioritize differently.

**Common Pitfalls:**

* **Assumption Creep**: "The developer will know what to do" isn't specification. If it's not in the PRD, it's not specified.
* **Success Bias**: PRDs that only describe happy paths miss 90% of production reality. Failure modes are where systems break.
* **AI/Tool Magic Thinking**: Assuming AI will "figure it out" or "handle edge cases" (or assuming no-code tools will "just work") is vibe coding at the specification level. Tools need explicit behavior specification—they're not mind readers.

**What "Good" Looks Like:**

After completing this analysis, you should be able to:
- Identify at least 3 critical specification gaps in your PRD
- Explain what happens when your AI system fails, not just when it succeeds
- Define the boundaries of what your system handles and what it doesn't
- Specify verification methods that don't require reading code

This isn't about perfect PRDs—it's about PRDs that prevent expensive rebuilds by specifying behaviors, not just outputs.

## ARTIFACT TEMPLATE

### PRD Gap Analysis

**Project Name:** [Your AI project]

**Date:** [Today's date]

**Instructions:** For each category, check whether your PRD (or project specification) includes the required elements. Mark: ✅ Specified | ❌ Missing | ⚠️ Vague

**1. Output Specification**

- [ ] What the AI system should produce (the "what")
- [ ] Format and structure of outputs
- [ ] Quality thresholds (accuracy, confidence scores, etc.)
- [ ] Examples of good vs. bad outputs

**2. Behavior Specification**

- [ ] What happens when AI confidence is low
- [ ] What happens when AI encounters unknown inputs
- [ ] What happens when AI produces errors or hallucinations
- [ ] How system handles uncertainty or ambiguity
- [ ] Fallback behaviors when AI fails

**3. Failure Mode Specification**

- [ ] Known failure scenarios and how system responds
- [ ] Error detection and prevention mechanisms
- [ ] What happens when inputs are outside training distribution
- [ ] What happens when system performance degrades
- [ ] Recovery protocols when failures occur

**4. Boundary Specification**

- [ ] What inputs/data types are in scope
- [ ] What inputs/data types are out of scope
- [ ] Limits on system capabilities
- [ ] When system should refuse to process (guardrails)
- [ ] Edge cases that are explicitly not supported

**5. Verification Specification**

- [ ] How to test if system works correctly (without reading code)
- [ ] Input/output test cases
- [ ] Edge case test scenarios
- [ ] Performance benchmarks and thresholds
- [ ] How to verify system handles failure modes correctly

**6. Scale and Degradation Specification**

- [ ] Expected performance at different load levels
- [ ] Monitoring thresholds for performance degradation
- [ ] Triggers for retraining or model updates
- [ ] How system handles data drift or distribution shift
- [ ] Capacity limits and scaling protocols

**7. Integration Specification**

- [ ] How system connects to other systems
- [ ] What happens when upstream systems fail
- [ ] What happens when downstream systems are unavailable
- [ ] Data flow and dependency mapping
- [ ] Error propagation and handling

**Gap Summary:**

**Critical Gaps (Must Fix):**
1. [Category and specific gap]
2. [Category and specific gap]
3. [Category and specific gap]

**Important Gaps (Should Fix):**
1. [Category and specific gap]
2. [Category and specific gap]

**Nice-to-Have Gaps (Can Fix Later):**
1. [Category and specific gap]

**Why This Matters:**

For each critical gap, write one sentence: "If this isn't specified, [what breaks in production]."

## ⚡ FAST PATH (10 MIN)

1. **Read**: THE CORE CONCEPT section (focus on the Three PRD Failure Patterns)
2. **Do**: Complete PRD Gap Analysis, focusing only on categories 2 (Behavior), 3 (Failure Modes), and 4 (Boundaries)
3. **Skip**: Detailed verification specs, scale specifications

**Minimum Viable Output:** Your top 3 critical gaps identified with "why this matters" statements.

## KEY TAKEAWAYS

↳ **90% of AI projects fail, and 60-70% of failures stem from misaligned or incomplete requirements—not technical limitations**

↳ **Broken PRDs specify outputs but not behaviors, success cases but not failure modes, and features but not system boundaries**

↳ **The Three PRD Failure Patterns: Output without behavior, success without failure modes, features without boundaries**

⚡ **Critical Warning**: If your PRD doesn't specify what happens when the AI fails, you're specifying a demo, not a production system. Production breaks happen in the gaps you didn't specify.

## NEXT STEPS

**Immediate Action:**

Complete your PRD Gap Analysis if you haven't already. Focus on identifying critical gaps in failure modes and boundaries.

**Short Reflection:**

Write down one example from your current or past project where a PRD gap led to a production issue. What wasn't specified that should have been?

**Pointer to Next Lesson:**

Lesson 1.3: "Context Rot" will show you how PRD specifications degrade over time—and how to prevent specification drift from breaking your system.

**30-Day Challenge Progress:**

You're on track for Milestone 1 (Days 1-3) if you have:
- ✅ Completed PRD Gap Analysis
- ✅ Identified top 3 critical specification gaps
- ✅ Documented why each gap matters for production

## DISCUSSION PROMPT

**Share in the community:** What's one PRD specification gap you discovered in your current or past AI project? What broke in production because it wasn't specified upfront?

This discussion helps everyone recognize common PRD failure patterns and learn from each other's specification mistakes. Bring your gap analysis to the next monthly live build for direct feedback on your PRD.

## 🏆 COMPLETION PROGRESS

This lesson contributes to architectural foundation completion by establishing **Problem Awareness** in specification design. While this lesson doesn't directly fulfill a foundation requirement, completing the PRD Gap Analysis and identifying specification gaps is foundational work that supports the System-First PRD you'll create in Module 2.

Your PRD Gap Analysis becomes part of your architectural foundation and optional showcase (if creating one), showing your journey from broken specifications to system-first thinking.

## RUNNING CONTEXT LOG (DO NOT REPEAT IN FUTURE LESSONS)

- **CNET AI articles failure (late 2024)** – AI-generated finance articles deployed at scale without accuracy thresholds, verification protocols, or failure mode specifications. Within weeks, errors and hallucinations forced public retraction. Used as primary anchor example for PRD specification failures in media/publishing industry.

- **Carnegie Mellon HCI Institute statistic (2025)** – Nearly 90% of AI projects ultimately fail. Used to quantify the scale of AI project failure.

- **SmartDev research statistic (2025)** – 60-70% of AI project failures stem from misaligned or incomplete requirements. Used to quantify the role of PRD specification gaps in project failures.

- **The Three PRD Failure Patterns**: Output Specification Without Behavior Specification, Success Cases Without Failure Modes, Feature Specification Without System Boundaries. Framework for identifying broken PRD patterns.

