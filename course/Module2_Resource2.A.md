# Resource 2.A: PRD Template

**⏱ SETUP TIME:** 10 minutes
**🎯 WHEN TO USE:** When creating your System-First PRD (Lesson 2.1), before starting any AI system build, or when updating existing PRDs to System-First format
**🚫 DON'T USE IF:** You're still in early ideation/validation phase and haven't defined the problem clearly

**A TOPIC VALUE:**
* **Acceleration**: "Ship your first System-First PRD in 2 hours using this template"
* **Organization**: "Complete PRD structure with all required sections—no missing pieces"

## WHAT THIS IS

A complete System-First PRD template that operationalizes Lesson 2.1's framework. This template ensures your PRD specifies behavior (not just outputs), failure modes (not just success cases), and system boundaries (not just features). It's designed for non-technical builders who need to create PRDs that technical builders can execute without constant clarification.

**Why it matters:** Traditional PRD templates assume deterministic systems. This template is built for AI systems—probabilistic, non-deterministic, and requiring behavior specification. It prevents the "works in demo, breaks in production" pattern by forcing you to specify how systems behave under all conditions.

**What capability it unlocks:** You can now create PRDs that prevent production failures, enable independent verification, and give you architectural control without code literacy.

## HOW TO USE IT

1. **Copy the template** below into your document
2. **Fill in each section** using the guidance provided
3. **Complete all sections**—don't skip behavior specification or failure modes
4. **Review against Lesson 2.1 framework** to ensure completeness
5. **Use for 30-Day Challenge Milestone 2** (Ship your first System-First PRD, Day 4-10)

**Pre-filled example:** See example entries in brackets [like this] throughout the template.

**Common mistakes:**
- Skipping behavior specification (only specifying outputs)
- Missing failure mode analysis (assuming systems always work)
- Not defining system boundaries (scope creep, unclear responsibilities)
- Assuming technical builders will "figure it out" (be explicit)

## SYSTEM-FIRST PRD TEMPLATE

**Project Name:** [Your AI System Name]

**Version:** [1.0]

**Date:** [Today's date]

**Author:** [Your name]

**Status:** [Draft / In Review / Approved]

---

### 1. PROBLEM STATEMENT

**What problem are we solving?**
[Define the problem in system terms—what breaks, who feels it, what happens if unsolved]

**Example:**
Healthcare providers spend 20+ hours weekly manually processing claims. The bottleneck is data extraction accuracy and validation speed. If unsolved, providers continue manual processing, increasing costs and error rates.

**Who is affected?**
[Who experiences this problem? Who benefits from solving it?]

**What happens if we don't solve this?**
[Consequences of inaction—cost, time, quality impact]

---

### 2. ARCHITECTURAL PATTERN SELECTION

**Which AI architectural pattern fits this problem?**

Select the primary pattern that matches your problem. If your system combines multiple patterns, select "Hybrid Architecture" and specify which components use which patterns.

[ ] **Simple LLM Application** - Direct prompt-to-response, no retrieval, no agents
[ ] **RAG System** - Document retrieval + LLM generation (knowledge base, document Q&A)
[ ] **Agentic Workflow** - Multiple agents coordinating tasks (multi-step processes)
[ ] **Rules-Based System** - Deterministic rules engine (calculations, classifications)
[ ] **Multi-Modal System** - Processes images, audio, video, or other media alongside text
[ ] **Hybrid Architecture** - Combination of patterns (specify which components use which)

**Pattern Selection Rationale:**
[Explain why this pattern fits your problem. Example: "RAG required because system must answer questions using internal knowledge base of 10,000+ documents. Simple LLM cannot access this information."]

**Pattern-Specific Requirements:**

**If RAG System:**
- Document Sources: [What documents/knowledge base will be retrieved from?]
- Retrieval Requirements: [How many documents retrieved per query? What determines relevance?]
- Attribution Needs: [Do users need to see source citations?]

**If Agentic Workflow:**
- Agent Roles: [What agents are needed? What does each agent do?]
- Coordination Needs: [How do agents hand off tasks? What triggers handoffs?]
- Failure Handling: [What happens when an agent fails?]

**If Rules-Based System:**
- Precision Requirements: [What calculations or classifications require exact results?]
- Deterministic Criteria: [What rules must execute identically every time?]

**If Multi-Modal System:**
- Media Types: [What media types are processed? Images, audio, video, text?]
- Processing Requirements: [How are different media types combined?]

**If Hybrid Architecture:**
- Component 1: [Which pattern] - [Why this component uses this pattern]
- Component 2: [Which pattern] - [Why this component uses this pattern]
- Integration Points: [How do different pattern components work together?]

**Example (RAG System):**
- Pattern: RAG System
- Rationale: System must answer customer support questions using internal knowledge base of product documentation, FAQs, and troubleshooting guides. Simple LLM cannot access this proprietary information.
- Document Sources: Product documentation (500+ pages), FAQ database (200+ entries), troubleshooting guides (100+ articles)
- Retrieval Requirements: Top 5 most relevant documents per query, ranked by semantic similarity
- Attribution Needs: Users see inline citations with links to source documents

**Example (Hybrid Architecture):**
- Pattern: Hybrid Architecture
- Rationale: System needs RAG for document retrieval, rules engine for exact calculations, and simple LLM for response generation
- Component 1: RAG System - Retrieves relevant policy documents for insurance claims
- Component 2: Rules-Based System - Calculates claim amounts using exact formulas from policy rules
- Component 3: Simple LLM - Generates customer-facing explanations combining retrieved documents and calculated amounts
- Integration Points: RAG retrieves policy documents → Rules engine extracts calculation formulas → Rules engine calculates claim amount → LLM generates explanation using retrieved context and calculated amount

---

### 3. BEHAVIOR SPECIFICATION

**Normal Behavior:**
[What the system does when everything works]

- **Output:** [What the system produces]
- **Accuracy/Performance Thresholds:** [e.g., 99%+ accuracy, <2 second response time]
- **Expected Output Format:** [Structure, format, data types]

**Example:**
- Output: Extracts patient data from medical claims
- Accuracy: 99%+ field extraction accuracy
- Format: Structured JSON with patient ID, procedure code, date, amount

**Degraded Behavior:**
[What happens when confidence/quality drops]

- **Threshold:** [When degraded mode triggers, e.g., confidence < 95%]
- **System Response:** [What the system does, e.g., flags for review, requests clarification]
- **User Experience:** [How users experience degraded mode]

**Example:**
- Threshold: When confidence < 95%
- System Response: Flags invoice for human review, logs confidence score and reason
- User Experience: User sees "Review Required" status, can approve/reject

**Failure Behavior:**
[What happens when the system cannot proceed]

- **Failure Conditions:** [When system fails, e.g., confidence < 80%, invalid input, missing data]
- **Error Handling:** [How system handles errors—rejection, logging, fallback]
- **User Experience:** [How users experience failures]

**Example:**
- Failure Conditions: Confidence < 80%, missing required field (patient ID), invalid format
- Error Handling: Rejects invoice, logs error with reason, routes to manual processing queue
- User Experience: User receives structured error message, can resubmit after correction

---

### 4. FAILURE MODE ANALYSIS

**For each success case, define the failure case:**

**Success Case 1:** [What the system does successfully]
- **Failure Scenario:** [What could cause this to fail?]
- **Failure Detection:** [How system detects this failure?]
- **Failure Response:** [What system does when failure detected?]
- **User Impact:** [How does failure affect users?]

**Example:**
- Success Case: System extracts patient ID from claim form
- Failure Scenario: Patient ID field is missing, illegible, or in unexpected format
- Failure Detection: Confidence score < 80%, field validation fails, format mismatch
- Failure Response: Rejects claim, logs error "Patient ID missing/invalid", routes to manual queue
- User Impact: User must correct claim and resubmit

**Success Case 2:** [Another success case]
- **Failure Scenario:** [What could cause this to fail?]
- **Failure Detection:** [How system detects this failure?]
- **Failure Response:** [What system does when failure detected?]
- **User Impact:** [How does failure affect users?]

[Continue for all major success cases...]

---

### 5. SYSTEM BOUNDARIES

**System Does:**
[List responsibilities and capabilities]

- [Responsibility 1]
- [Responsibility 2]
- [Responsibility 3]

**Example:**
- Extracts and validates data from verified provider claims
- Routes claims to appropriate processing workflows based on confidence scores
- Logs all decisions and errors for audit trail

**System Doesn't:**
[List limitations and exclusions]

- [Limitation 1]
- [Limitation 2]
- [What requires human intervention]

**Example:**
- Does not make medical coding decisions (only extracts and validates codes)
- Does not process claims from unverified sources (rejects before processing)
- Does not handle appeals or disputes (routes to human review)

---

### 6. VERIFICATION PROTOCOL

**Happy Path Test:**
- **Input:** [Normal case input]
- **Expected Output:** [What should happen]
- **Verification Method:** [How to verify without code, e.g., manual test, output inspection]

**Example:**
- Input: Submit 100 sample claims with complete, valid data
- Expected Output: 99+ claims processed successfully, accuracy > 99%
- Verification Method: Count successful vs. failed, spot-check 10 outputs for accuracy

**Edge Case Test:**
- **Input:** [Edge case input, e.g., missing field, invalid format]
- **Expected Behavior:** [How system should handle]
- **Verification Method:** [How to verify]

**Example:**
- Input: Submit claim with missing patient ID
- Expected Behavior: System rejects claim, logs error, routes to manual queue
- Verification Method: Verify rejection message, check error log, confirm manual queue routing

**Failure Mode Test:**
- **Input:** [Invalid/malicious input]
- **Expected Behavior:** [How system should fail gracefully]
- **Verification Method:** [How to verify]

**Example:**
- Input: Submit claim with corrupted/invalid format
- Expected Behavior: System rejects immediately, logs error, does not attempt processing
- Verification Method: Verify immediate rejection, check error log, confirm no partial processing

---

### 7. NON-FUNCTIONAL REQUIREMENTS

**Observability:**
[How will you know the system is working?]

- **Metrics:** [What metrics indicate health, e.g., accuracy rate, processing time, error rate]
- **Alerts:** [When to alert, e.g., accuracy drops below threshold, error rate increases]
- **Logging:** [What to log, e.g., all decisions, errors, confidence scores]

**Scalability:**
[What happens when volume increases?]

- **Current Capacity:** [Current limits, e.g., 100 concurrent users]
- **Target Capacity:** [Target within timeframe, e.g., 1,000 within 6 months]
- **Scaling Mechanism:** [How system scales, e.g., auto-scale, queue-based]

**Security:**
[How does system handle sensitive data?]

- **Data Handling:** [How sensitive data is processed, stored, accessed]
- **Access Controls:** [Who can access what, authentication requirements]
- **Compliance:** [Regulatory requirements, e.g., HIPAA, GDPR]

---

### 8. SUCCESS METRICS

**Primary Metrics:**
- [Metric 1]: [Target, e.g., 99%+ accuracy]
- [Metric 2]: [Target, e.g., <2 second processing time]
- [Metric 3]: [Target, e.g., <1% error rate]

**Secondary Metrics:**
- [Metric 4]: [Target]
- [Metric 5]: [Target]

**How to Measure:**
[How non-technical builders can verify these metrics without code]

---

### 9. RISKS AND MITIGATIONS

**Risk 1:** [What could go wrong?]
- **Likelihood:** [High/Medium/Low]
- **Impact:** [High/Medium/Low]
- **Mitigation:** [How to prevent or handle]

**Risk 2:** [Another risk]
- **Likelihood:** [High/Medium/Low]
- **Impact:** [High/Medium/Low]
- **Mitigation:** [How to prevent or handle]

---

### 10. DEPENDENCIES

**External Dependencies:**
- [Dependency 1]: [What it provides, what happens if it fails]
- [Dependency 2]: [What it provides, what happens if it fails]

**Internal Dependencies:**
- [Dependency 1]: [What it provides, what happens if it fails]
- [Dependency 2]: [What it provides, what happens if it fails]

---

### 11. TIMELINE AND MILESTONES

**Phase 1:** [Milestone 1] - [Target date]
**Phase 2:** [Milestone 2] - [Target date]
**Phase 3:** [Milestone 3] - [Target date]

---

## IMPLEMENTATION CHECKLIST

**Before Using This Template:**
- [ ] Problem is clearly defined
- [ ] Target users are identified
- [ ] Success criteria are measurable

**While Filling Out:**
- [ ] Architectural pattern selected with clear rationale
- [ ] Pattern-specific requirements completed (if applicable)
- [ ] All behavior specifications completed (normal, degraded, failure)
- [ ] Failure modes defined for every success case
- [ ] System boundaries clearly specified
- [ ] Verification protocol includes test cases you can execute

**After Completion:**
- [ ] Review against Lesson 2.1 framework
- [ ] Share with technical builder for feedback
- [ ] Submit for PRD review (Module 3, Lesson 3.5)
- [ ] Use for 30-Day Challenge Milestone 2

---

## 🏆 COMPLETION CONNECTION

This PRD template is a foundational artifact for architectural foundation completion:
- Complete System-First PRD (Requirement 2)
- PRD review and feedback incorporation (Requirement 3)
- Architectural documentation based on PRD (Requirement 4)

Use this template to create the PRD for your architectural foundation and optional showcase (if creating one).

