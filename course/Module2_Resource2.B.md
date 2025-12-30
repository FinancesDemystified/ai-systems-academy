# Resource 2.B: Verification Checklist (Non-Technical)

**⏱ SETUP TIME:** 15 minutes
**🎯 WHEN TO USE:** After any AI-built feature is delivered, before accepting as complete
**🚫 DON'T USE IF:** You're still in prototype/validation phase (use Vibe-to-System Decision Tree first)

**A TOPIC VALUE:**
* **Acceleration**: "Complete verification in under 1 hour"
* **Organization**: "Every test case organized and ready to execute"

## WHAT THIS IS

A systematic verification protocol for non-technical builders to confirm AI-built systems work as specified without reading code. This checklist operationalizes Lesson 2.5's Non-Technical Verification Protocol into an executable tool you can use immediately after any implementation is delivered.

**Why it matters:** "The developer said it works" is not verification. This checklist gives you systematic test cases, architectural questions, and red flag indicators that let you verify implementations match your PRD without code literacy.

**What capability it unlocks:** You can now verify any AI implementation independently, catch failures before they reach production, and identify architectural red flags that indicate shaky foundations.

## HOW TO USE IT

1. **Copy this checklist** for your implementation
2. **Complete each section** systematically—don't skip steps
3. **Execute test cases** and document results
4. **Ask architecture questions** to your technical builder
5. **Review red flags** and address critical issues before accepting
6. **Document findings** for your verification evidence (architectural foundation requirement)

**Pre-filled example:** See example entries in each section below.

**Common mistakes:**
- Testing only happy path (misses edge cases and failures)
- Accepting "it works" without behavioral evidence
- Not asking architectural questions (misses hidden dependencies)
- Skipping red flag assessment (accepts shaky foundations)

## VERIFICATION CHECKLIST

**Project:** [Your AI System Name]

**Feature/Implementation:** [What was built]

**Date:** [Today's date]

**PRD Reference:** [Link to your System-First PRD]

---

### SECTION 1: SPECIFICATION ALIGNMENT CHECK

**Does output match PRD?**

**Test 1: Behavior Specification Alignment**
- **PRD Behavior:** [What PRD specifies for normal behavior]
- **System Behavior:** [What system actually does]
- **Match?** [✅ Yes / ⚠️ Partial / ❌ No]
- **Mismatch Details:** [If no/partial, describe difference]

**Example:**
- PRD Behavior: System extracts patient data with 99%+ accuracy, flags for review when confidence < 95%
- System Behavior: Extracts patient data, but no flagging when confidence drops
- Match? ❌ No
- Mismatch Details: Missing confidence-based flagging mechanism

**Test 2: Failure Mode Alignment**
- **PRD Failure Mode:** [What PRD specifies for failure handling]
- **System Failure Behavior:** [What system actually does when failure occurs]
- **Match?** [✅ Yes / ⚠️ Partial / ❌ No]
- **Mismatch Details:** [If no/partial, describe difference]

**Example:**
- PRD Failure Mode: When confidence < 80%, system rejects and logs error
- System Failure Behavior: System processes anyway, no rejection
- Match? ❌ No
- Mismatch Details: Missing rejection mechanism for low confidence

**Pass/Fail Criteria:**
- ✅ Pass: All behaviors match PRD specification
- ⚠️ Partial: Some behaviors match, minor gaps acceptable
- ❌ Fail: Critical behaviors don't match, must fix before acceptance

**Escalation Trigger:** If critical behaviors don't match PRD, do not accept. Request fixes and re-verify.

---

### SECTION 2: HAPPY PATH TESTING

**Does it work with normal inputs?**

**Test Case 1:**
- **Input:** [Normal case input]
- **Expected Output:** [From PRD]
- **Actual Output:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Example:**
- Input: Submit claim with complete, valid patient data
- Expected Output: Claim processed successfully, data extracted with 99%+ accuracy
- Actual Output: Claim processed, data extracted, accuracy verified at 98.5%
- Pass/Fail: ✅ Pass (within acceptable range)

**Test Case 2:**
- **Input:** [Another normal case]
- **Expected Output:** [From PRD]
- **Actual Output:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Test Case 3:**
- **Input:** [Another normal case]
- **Expected Output:** [From PRD]
- **Actual Output:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Copy-Paste Test Case Template:**
```
Test Case: [Name]
Input: [Describe input]
Expected Output: [From PRD]
Actual Output: [What happened]
Pass/Fail: [Result]
Notes: [Any observations]
```

**Pass/Fail Criteria:**
- ✅ Pass: All normal inputs produce expected outputs
- ❌ Fail: Any normal input fails or produces unexpected output

**Escalation Trigger:** If >10% of normal inputs fail, do not accept. Request fixes and re-verify.

---

### SECTION 3: EDGE CASE TESTING

**Does it handle unusual inputs?**

**Edge Case 1: Empty/Null (0)**
- **Input:** [Empty/null case]
- **Expected Behavior:** [How system should handle]
- **Actual Behavior:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Example:**
- Input: Submit claim with no patient data (empty form)
- Expected Behavior: System rejects immediately, logs error "No data provided"
- Actual Behavior: System attempts processing, produces error
- Pass/Fail: ❌ Fail (should reject immediately)

**Edge Case 2: Minimum (1)**
- **Input:** [Minimum valid input]
- **Expected Behavior:** [How system should handle]
- **Actual Behavior:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Example:**
- Input: Submit claim with only patient ID (minimum required field)
- Expected Behavior: System processes with available data, flags missing fields for review
- Actual Behavior: System processes successfully
- Pass/Fail: ✅ Pass

**Edge Case 3: Maximum/Volume (Many)**
- **Input:** [Normal volume/load]
- **Expected Behavior:** [How system should handle]
- **Actual Behavior:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Example:**
- Input: Submit 100 claims simultaneously
- Expected Behavior: System processes all claims, maintains accuracy, completes within acceptable time
- Actual Behavior: System processes 95 claims, 5 timeout errors
- Pass/Fail: ❌ Fail (timeout errors indicate capacity issue)

**Edge Case 4: Invalid/Broken**
- **Input:** [Invalid/malicious input]
- **Expected Behavior:** [Rejection/error handling]
- **Actual Behavior:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Example:**
- Input: Submit claim with malicious script in patient name field
- Expected Behavior: System rejects immediately, logs security error, does not process
- Actual Behavior: System processes claim, script appears in output
- Pass/Fail: ❌ Fail (security vulnerability)

**Copy-Paste Edge Case Template:**
```
Edge Case: [Type - 0/1/Many/Broken]
Input: [Describe edge case]
Expected Behavior: [From PRD]
Actual Behavior: [What happened]
Pass/Fail: [Result]
Notes: [Any observations]
```

**Pass/Fail Criteria:**
- ✅ Pass: All edge cases handled as specified
- ❌ Fail: Any edge case causes system failure or unexpected behavior

**Escalation Trigger:** If edge cases cause system crashes or security vulnerabilities, do not accept. Critical fix required.

---

### SECTION 4: FAILURE MODE TESTING

**Does it fail gracefully?**

**Failure Mode 1:**
- **Trigger:** [How to cause failure]
- **Expected Behavior:** [How system should fail gracefully]
- **Actual Behavior:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Example:**
- Trigger: Submit claim with invalid date format (MM/DD/YYYY expected, received DD-MM-YYYY)
- Expected Behavior: System rejects claim, logs error "Invalid date format", provides clear error message
- Actual Behavior: System processes claim, uses default date, no error logged
- Pass/Fail: ❌ Fail (should reject, not use default)

**Failure Mode 2:**
- **Trigger:** [Another failure scenario]
- **Expected Behavior:** [How system should fail gracefully]
- **Actual Behavior:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Example:**
- Trigger: Simulate API dependency failure (external service unavailable)
- Expected Behavior: System detects failure, queues request for retry, notifies user of delay
- Actual Behavior: System crashes, no error handling
- Pass/Fail: ❌ Fail (no graceful degradation)

**Copy-Paste Failure Mode Template:**
```
Failure Mode: [Name]
Trigger: [How to cause failure]
Expected Behavior: [From PRD]
Actual Behavior: [What happened]
Pass/Fail: [Result]
Notes: [Any observations]
```

**Pass/Fail Criteria:**
- ✅ Pass: All failure modes handled gracefully (rejection, logging, user notification)
- ❌ Fail: Failures cause crashes, data loss, or poor user experience

**Escalation Trigger:** If failures cause system crashes or data loss, do not accept. Critical fix required.

---

### SECTION 5: SCALE SIMULATION

**Does it handle volume?**

**Load Test:**
- **Volume:** [10x normal load]
- **Expected Behavior:** [Performance/behavior under load]
- **Actual Behavior:** [What happened]
- **Degradation:** [Any performance issues?]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Example:**
- Volume: Submit 1,000 claims (10x normal daily volume of 100)
- Expected Behavior: System processes all claims within 2 hours, maintains 99%+ accuracy, no crashes
- Actual Behavior: System processes 800 claims, 200 timeout errors, accuracy drops to 85%
- Degradation: Significant performance degradation, accuracy drop
- Pass/Fail: ❌ Fail (does not meet scale requirements)

**Spike Test:**
- **Volume:** [5x sudden spike]
- **Expected Behavior:** [How system handles sudden spike]
- **Actual Behavior:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Example:**
- Volume: Sudden spike of 500 claims in 5 minutes (normal: 10 per minute)
- Expected Behavior: System queues requests, processes in order, maintains quality
- Actual Behavior: System crashes under load, loses 50 requests
- Pass/Fail: ❌ Fail (cannot handle spikes)

**Copy-Paste Scale Test Template:**
```
Scale Test: [Load/Spike]
Volume: [Describe volume]
Expected Behavior: [From PRD]
Actual Behavior: [What happened]
Degradation: [Any issues?]
Pass/Fail: [Result]
```

**Pass/Fail Criteria:**
- ✅ Pass: System handles 10x load with acceptable performance degradation
- ❌ Fail: System crashes, loses data, or degrades unacceptably under load

**Escalation Trigger:** If system cannot handle expected volume, do not accept. Scale requirements not met.

---

### SECTION 6: INTEGRATION VERIFICATION

**Does it connect properly?**

**Integration Test 1:**
- **Connected Systems:** [What systems connect]
- **Expected Behavior:** [How they should interact]
- **Actual Behavior:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Example:**
- Connected Systems: AI extraction system → Database → Notification system
- Expected Behavior: Extracted data saves to database, notification sent to user
- Actual Behavior: Data saves, but notification not sent
- Pass/Fail: ❌ Fail (integration incomplete)

**Integration Test 2:**
- **Connected Systems:** [Another integration]
- **Expected Behavior:** [How they should interact]
- **Actual Behavior:** [What happened]
- **Pass/Fail:** [✅ Pass / ❌ Fail]

**Copy-Paste Integration Test Template:**
```
Integration Test: [Name]
Connected Systems: [What connects]
Expected Behavior: [From PRD]
Actual Behavior: [What happened]
Pass/Fail: [Result]
```

**Pass/Fail Criteria:**
- ✅ Pass: All integrations work as specified
- ❌ Fail: Any integration fails or behaves unexpectedly

**Escalation Trigger:** If critical integrations fail, do not accept. System cannot function without proper connections.

---

### SECTION 7: ARCHITECTURE QUESTIONS (10 QUESTIONS)

**Ask these 10 questions to your technical builder:**

**Question 1:** How does the system handle [specific failure mode from PRD]?
- **Answer:** [Builder's response]
- **Red Flag?** [✅ No / ⚠️ Unclear / ❌ Yes - Why?]

**Example:**
- Question: How does the system handle claims with missing patient ID?
- Answer: "It should reject them, but we haven't tested that yet."
- Red Flag? ❌ Yes - Failure mode not tested

**Question 2:** What happens when [edge case] occurs?
- **Answer:** [Builder's response]
- **Red Flag?** [✅ No / ⚠️ Unclear / ❌ Yes - Why?]

**Question 3:** How do you verify the system is working correctly in production?
- **Answer:** [Builder's response]
- **Red Flag?** [✅ No / ⚠️ Unclear / ❌ Yes - Why?]

**Example:**
- Question: How do you verify the system is working correctly in production?
- Answer: "We check the logs if something breaks."
- Red Flag? ❌ Yes - No proactive monitoring, reactive only

**Question 4:** What metrics indicate the system is healthy?
- **Answer:** [Builder's response]
- **Red Flag?** [✅ No / ⚠️ Unclear / ❌ Yes - Why?]

**Question 5:** How does the system scale to [expected volume]?
- **Answer:** [Builder's response]
- **Red Flag?** [✅ No / ⚠️ Unclear / ❌ Yes - Why?]

**Question 6:** What dependencies does this system have?
- **Answer:** [Builder's response]
- **Red Flag?** [✅ No / ⚠️ Unclear / ❌ Yes - Why?]

**Question 7:** How do you detect and respond to failures?
- **Answer:** [Builder's response]
- **Red Flag?** [✅ No / ⚠️ Unclear / ❌ Yes - Why?]

**Question 8:** What happens if [critical dependency] fails?
- **Answer:** [Builder's response]
- **Red Flag?** [✅ No / ⚠️ Unclear / ❌ Yes - Why?]

**Question 9:** How do you test this system before deploying?
- **Answer:** [Builder's response]
- **Red Flag?** [✅ No / ⚠️ Unclear / ❌ Yes - Why?]

**Question 10:** What would break if we [specific change scenario]?
- **Answer:** [Builder's response]
- **Red Flag?** [✅ No / ⚠️ Unclear / ❌ Yes - Why?]

**Copy-Paste Architecture Question Template:**
```
Question: [Your question]
Answer: [Builder's response]
Red Flag? [✅/⚠️/❌]
Why? [If red flag, explain]
```

**Pass/Fail Criteria:**
- ✅ Pass: Builder can answer all questions specifically with evidence
- ⚠️ Partial: Some questions unclear, but no critical red flags
- ❌ Fail: Multiple red flags, builder cannot answer architectural questions

**Escalation Trigger:** If >3 red flags in architecture questions, do not accept. Request architectural documentation and re-verify.

---

### SECTION 8: RED FLAG INDICATORS

**Warning signs checklist:**

**Specification & Testing:**
- [ ] Builder can answer architectural questions specifically
- [ ] Test cases and verification evidence provided
- [ ] Behavioral evidence, not just "it works"
- [ ] Edge cases tested and specified

**Architecture & Dependencies:**
- [ ] Observability/monitoring specified
- [ ] Dependencies clear and documented
- [ ] Failure modes tested
- [ ] Integration points verified

**Quality & Reliability:**
- [ ] System handles failures gracefully
- [ ] Error messages are clear and actionable
- [ ] System can recover from errors
- [ ] No security vulnerabilities detected

**Red Flags Detected:**
[List any red flags found during verification]

**Example Red Flags:**
- Builder cannot explain how system handles failures
- No test cases provided, only "it works"
- Edge cases "shouldn't happen" or "we'll handle later"
- Dependencies unclear or undocumented
- No observability or monitoring specified

**Pass/Fail Criteria:**
- ✅ Pass: No red flags detected
- ⚠️ Partial: Minor red flags, acceptable for current phase
- ❌ Fail: Critical red flags indicate shaky foundations

**Escalation Trigger:** If critical red flags detected (security, data loss, system crashes), do not accept. Request fixes and architectural review.

---

## OVERALL ASSESSMENT

**Overall Pass/Fail:** [✅ Pass / ⚠️ Conditional Pass / ❌ Fail]

**Critical Issues:** [List any critical issues that must be fixed]

**Minor Issues:** [List minor issues that can be addressed later]

**Next Steps:**
- [ ] Accept implementation (if pass)
- [ ] Request fixes for critical issues (if fail)
- [ ] Schedule re-verification after fixes
- [ ] Document findings for architectural foundation evidence

**Verification Evidence:**
[Document your test results, architecture question answers, and red flag assessment. This evidence is part of your architectural foundation and optional showcase (if creating one).]

---

## IMPLEMENTATION CHECKLIST

**Pre-Use:**
- [ ] PRD is complete and specifies behaviors, failure modes, boundaries
- [ ] Implementation is delivered and ready for testing
- [ ] You have access to test the system (or can request test access)

**Steps:**
1. Complete Section 1: Specification Alignment Check
2. Execute Section 2: Happy Path Testing (at least 3 test cases)
3. Execute Section 3: Edge Case Testing (all 4 types: 0, 1, many, broken)
4. Execute Section 4: Failure Mode Testing (at least 2 failure scenarios)
5. Execute Section 5: Scale Simulation (if applicable)
6. Execute Section 6: Integration Verification (if applicable)
7. Complete Section 7: Architecture Questions (all 10 questions)
8. Complete Section 8: Red Flag Assessment

**Validation:**
- [ ] All sections completed
- [ ] Test results documented
- [ ] Architecture questions answered
- [ ] Red flags assessed
- [ ] Overall assessment completed
- [ ] Verification evidence documented

---

## 🏆 COMPLETION CONNECTION

This verification checklist is a foundational artifact for architectural foundation completion:
- Verification evidence: Non-technical testing that validates implementation matches PRD
- Used in optional showcase (if creating one): Demonstrates your ability to verify systems independently

Complete this checklist for your implementation and include results in your architectural foundation and optional showcase (if creating one).

