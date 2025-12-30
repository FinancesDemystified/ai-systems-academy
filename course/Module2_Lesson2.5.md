# Lesson 2.5: The Non-Technical Audit

**[CORE]**

**🎯 30-DAY CHALLENGE CHECKPOINT**
You're on track if by Day 8-9 you have: Completed a non-technical audit of your AI system implementation using the verification protocol from this lesson

**LEARNING OBJECTIVE**
By the end, you will be able to:

* Verify AI implementations match specifications without reading code
* Design and execute systematic test cases that catch failures
* Ask architectural questions that reveal system health
* Identify red flags that indicate shaky foundations

**⏱ TIME BOX**
Read: 20 min | Apply: 25 min | Total: 45 min

**🎯 OUTPUT**
By the end, you will have:

* Non-Technical Verification Protocol — step-by-step audit process with specific test templates you can execute immediately

**A TOPIC VALUE**
* **Acceleration**: "Audit any implementation in under 1 hour using this protocol"
* **Transformation**: "From trusting developers to verifying independently"
* **Organization**: "Complete testing protocol, not scattered verification methods"

---

## THE CONTEXT

Anthropic's Bloom framework demonstrates that behavioral evaluations can reliably distinguish models with different behavioral tendencies—but only when you systematically test behavior, not code. Meanwhile, organizations report that "vibe testing" (testing by feel) catches 0% of production failures. The difference? Systematic behavioral verification versus trusting that "it looks right."

Without non-technical verification protocols, you have implementations that match specifications in demos but fail in production. You have systems that "work" until edge cases expose hidden failures. You have technical builders who say "it's done" without evidence you can verify.

This lesson unlocks the capability to verify implementations match specifications, test edge cases systematically, and identify architectural red flags—all without reading a single line of code.

---

## THE CORE CONCEPT

You cannot inspect code, but you can inspect behavior. The Non-Technical Verification Protocol provides systematic verification using inputs, outputs, edge cases, and architectural questions—all executable by someone who never sees the codebase.

The protocol has three verification layers:

**Layer 1: Does It Work?**
Test the happy path: "Given normal inputs, does the system produce expected outputs? Can someone unfamiliar with the system reproduce your expected results?"

**Layer 2: Does It Fail Gracefully?**
Test failure modes: "When given invalid inputs, does the system reject them cleanly? When errors occur, are they logged and reported? Does the system fail safely, not catastrophically?"

**Layer 3: Does It Scale?**
Test capacity: "Can the system handle expected volume? What happens when you simulate 10x load? Are there performance degradation patterns?"

**The Three Key Frameworks:**

**The 3-Layer Verification**: Does it work? Does it fail gracefully? Does it scale? Each layer has specific test cases you design and execute.

**The Stranger Test**: Can someone unfamiliar with your system reproduce your expected results using only your PRD and test cases? If not, your specification is ambiguous or your implementation is wrong.

**The Boundary Probe**: Test at 0 (empty input), 1 (minimum input), many (normal volume), and broken (invalid input). Boundaries reveal where systems fail.

**Contrast: Vibe vs Systems**

Vibe approach: "The developer said it works. I tried it once and it looked right."
Systems approach: "I verified it works against my specification using systematic test cases. I tested edge cases, failure modes, and scale. I asked architectural questions and got specific answers."

The Verification Protocol transforms blind trust into systematic verification. It gives you test cases you can execute without code. It prevents the "works in demo, breaks in production" pattern by testing behavior, not appearances.

---

## THE APPLICATION

**Step 0: Gather Your Previous Artifacts** (2 min)
Before creating verification protocol, gather your previous artifacts:
- [ ] Your System-First PRD from Lesson 2.1 (behavior specifications define what to verify)
- [ ] Your Agent Workflow Map from Lesson 2.2 (workflow paths define test scenarios)
- [ ] Your Observability Requirements from Lesson 2.3 (monitoring confirms verification)
- [ ] Your Guardrails Specification from Lesson 2.4 (guardrails define failure test cases)
- [ ] Review these artifacts to identify what needs verification

## THE APPLICATION

**Step 1: Specification Alignment Check**
Compare implementation to PRD:
- Review your PRD behavior specifications
- Test each behavior: "Does the system behave as specified in normal, degraded, and failure modes?"
- Document mismatches: "PRD says X, system does Y"

**Step 2: Input/Output Testing Protocol**
Design systematic test cases:
- Happy path: "Input: [normal case], Expected Output: [specified behavior], Actual Output: [what happened]"
- Edge cases: "Input: [edge case], Expected Behavior: [how system should handle], Actual Behavior: [what happened]"
- Failure modes: "Input: [invalid case], Expected Behavior: [rejection/error], Actual Behavior: [what happened]"

**Step 3: Edge Case Discovery**
Find boundaries where systems fail:
- Test at 0: Empty input, no data, null values
- Test at 1: Minimum input, single item, first case
- Test at many: Normal volume, expected load
- Test broken: Invalid format, malicious input, corrupted data

**Step 4: The Architecture Interview**
Ask 10 questions to your technical builder:
1. "How does the system handle [specific failure mode from PRD]?"
2. "What happens when [edge case] occurs?"
3. "How do you verify the system is working correctly in production?"
4. "What metrics indicate the system is healthy?"
5. "How does the system scale to [expected volume]?"
6. "What dependencies does this system have?"
7. "How do you detect and respond to failures?"
8. "What happens if [critical dependency] fails?"
9. "How do you test this system before deploying?"
10. "What would break if we [specific change scenario]?"

**Step 5: Red Flags Checklist**
Identify warning signs of shaky foundations:
- Builder can't answer architectural questions specifically
- No test cases or verification evidence provided
- "It works" without behavioral evidence
- Edge cases "shouldn't happen" or "we'll handle later"
- No observability or monitoring specified
- Dependencies unclear or undocumented
- Failure modes not tested or specified

**Step 6: Using AI to Audit AI**
Prompt Claude/GPT to explain and critique:
- "Here's my PRD specification: [paste PRD section]. Here's what the system actually does: [describe behavior]. Does this match? What's missing?"
- "Here's a test case result: [input/output]. Does this indicate the system is working correctly? What should I test next?"
- "Here's an architectural answer from my builder: [response]. Is this a red flag? What follow-up questions should I ask?"

**Common Pitfalls:**
- Testing only happy path (misses edge cases and failures)
- Accepting "it works" without behavioral evidence
- Not asking architectural questions (misses hidden dependencies)
- Skipping the Stranger Test (specification ambiguity goes undetected)
- Not testing boundaries (failures appear at scale)

**What "Good" Looks Like:**
A complete verification includes: specification alignment (PRD vs behavior), systematic test cases (happy path, edge cases, failures), boundary testing (0, 1, many, broken), architectural interview (10 questions answered), red flag assessment (no warning signs), and AI-assisted critique (second opinion on findings). All executable without code.

**How This Contributes to Technical Independence:**
You can now verify implementations match specifications without reading code. You can catch failures before they reach production. You can identify architectural red flags that indicate shaky foundations.

---

## ARTIFACT TEMPLATE

**Non-Technical Verification Protocol**

**1. Specification Alignment Check**

PRD Behavior: [What PRD specifies]
System Behavior: [What system actually does]
Match? [Yes/No]
Mismatch Details: [If no, describe difference]

**2. Happy Path Testing**

Test Case 1:
- Input: [Normal case]
- Expected Output: [From PRD]
- Actual Output: [What happened]
- Pass/Fail: [Result]

Test Case 2:
- Input: [Another normal case]
- Expected Output: [From PRD]
- Actual Output: [What happened]
- Pass/Fail: [Result]

**3. Edge Case Testing**

Edge Case 1 (0 - Empty):
- Input: [Empty/null case]
- Expected Behavior: [How system should handle]
- Actual Behavior: [What happened]
- Pass/Fail: [Result]

Edge Case 2 (1 - Minimum):
- Input: [Minimum valid input]
- Expected Behavior: [How system should handle]
- Actual Behavior: [What happened]
- Pass/Fail: [Result]

Edge Case 3 (Many - Volume):
- Input: [Normal volume/load]
- Expected Behavior: [How system should handle]
- Actual Behavior: [What happened]
- Pass/Fail: [Result]

Edge Case 4 (Broken - Invalid):
- Input: [Invalid/malicious input]
- Expected Behavior: [Rejection/error handling]
- Actual Behavior: [What happened]
- Pass/Fail: [Result]

**4. Failure Mode Testing**

Failure Mode 1:
- Trigger: [How to cause failure]
- Expected Behavior: [How system should fail gracefully]
- Actual Behavior: [What happened]
- Pass/Fail: [Result]

Failure Mode 2:
- Trigger: [Another failure scenario]
- Expected Behavior: [How system should fail gracefully]
- Actual Behavior: [What happened]
- Pass/Fail: [Result]

**5. Scale Simulation**

Load Test:
- Volume: [10x normal load]
- Expected Behavior: [Performance/behavior under load]
- Actual Behavior: [What happened]
- Degradation: [Any performance issues?]
- Pass/Fail: [Result]

**6. Integration Verification**

Integration Test:
- Connected Systems: [What systems connect]
- Expected Behavior: [How they should interact]
- Actual Behavior: [What happened]
- Pass/Fail: [Result]

**7. Architecture Interview**

Question 1: [Your question]
Answer: [Builder's response]
Red Flag? [Yes/No - Why?]

Question 2: [Your question]
Answer: [Builder's response]
Red Flag? [Yes/No - Why?]

[... Continue for all 10 questions ...]

**8. Red Flag Assessment**

Red Flag Checklist:
- [ ] Builder can answer architectural questions specifically
- [ ] Test cases and verification evidence provided
- [ ] Behavioral evidence, not just "it works"
- [ ] Edge cases tested and specified
- [ ] Observability/monitoring specified
- [ ] Dependencies clear and documented
- [ ] Failure modes tested

**Overall Assessment:**
- Pass/Fail: [Result]
- Critical Issues: [List any red flags]
- Next Steps: [What to address]

---

## ⚡ FAST PATH (10 MIN)

1. Read: The 3-Layer Verification section
2. Do: Execute one happy path test case and one edge case test
3. Skip: Architecture Interview and Red Flags (do this in depth path)

## 🧠 DEPTH PATH (OPTIONAL)

**Advanced: The Stranger Test Protocol**

Have someone unfamiliar with your system:
1. Read only your PRD (no implementation details)
2. Execute your test cases
3. Compare their results to your expected results

If they can't reproduce your results, either your specification is ambiguous or your implementation is wrong. This test reveals specification gaps that systematic testing misses.

---

## KEY TAKEAWAYS

↳ You can verify implementations without reading code by testing behavior systematically
↳ The 3-Layer Verification tests: Does it work? Does it fail gracefully? Does it scale?
↳ The Boundary Probe tests at 0, 1, many, and broken inputs to find failure points
↳ The Architecture Interview (10 questions) reveals system health and hidden dependencies
↳ Red flags indicate shaky foundations—address them before accepting implementations
⚡ **Critical warning**: "It works" without behavioral evidence is not verification—systematic testing is required

---

## NEXT STEPS

* **Immediate action**: Execute the Non-Technical Verification Protocol on your current AI implementation—start with specification alignment and happy path testing
* **Short reflection**: What would you discover if you tested your system at boundaries (0, 1, many, broken)?
* **Pointer to next lesson**: Lesson 2.6 (Scalability) shows how to test scale requirements systematically
* **30-Day Challenge progress**: By Day 9, you should have completed a verification audit of your implementation

---

## DISCUSSION PROMPT

**What's the most surprising thing you discovered when testing edge cases?** Share one boundary test result, or describe a red flag you identified during your architecture interview.

---

## 🏆 COMPLETION PROGRESS

This lesson contributes to architectural foundation completion by:
* Teaching verification methodology required for architectural foundation
* Providing the protocol for creating verification evidence needed for optional showcase (if creating one)

---

## RUNNING CONTEXT LOG (DO NOT REPEAT IN FUTURE LESSONS)

**Anthropic Bloom Framework (2025)**
- Full context: Open source tool for automated behavioral evaluations of frontier AI models. Demonstrates that behavioral evaluations can reliably distinguish models with different behavioral tendencies when you systematically test behavior, not code.
- Used as: Primary anchor example for behavioral testing methodology in AI systems
- Key takeaway: Systematic behavioral verification is more reliable than code inspection for AI systems
- Context domain: AI evaluation, behavioral testing, model assessment
- Do not reuse: This specific tool or framework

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

