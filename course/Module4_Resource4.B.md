# Resource 4.B: Review Checklist

**⏱ SETUP TIME:** 5 minutes
**🎯 WHEN TO USE:** Before submitting your PRD for review (Resource 4.A), or when reviewing PRD feedback to ensure all recommendations are addressed
**🚫 DON'T USE IF:** Your PRD is still in early draft stage and hasn't been self-reviewed

**A TOPIC VALUE:**
* **Acceleration**: "Complete PRD review checklist in 5 minutes, ensure submission readiness"
* **Organization**: "Systematic review criteria ensuring PRD completeness before expert review"
* **Transformation**: "From incomplete PRDs to review-ready submissions—catch gaps before expert review"

## WHAT THIS IS

A systematic review checklist that operationalizes Lesson 4.2's PRD Review Process. This checklist ensures your PRD meets the three critical dimensions expert reviewers evaluate: Specification Completeness, Architectural Consistency, and Implementation Risk.

**Why it matters:** Submitting PRDs that don't meet review criteria wastes review time and delays feedback. This checklist ensures your PRD is review-ready before submission.

**What capability it unlocks:** You can now systematically review your PRD against expert evaluation criteria, identify gaps before submission, and ensure your PRD enables reviewers to provide specific, actionable feedback.

## HOW TO USE IT

1. **Complete your PRD** (using Resource 2.A template)
2. **Review against this checklist** section by section
3. **Address any gaps** before submitting
4. **Use checklist results** in your PRD Submission Package (Resource 4.A)
5. **Re-review after incorporating feedback** to ensure all recommendations are addressed

**Pre-filled example:** See example criteria throughout the checklist.

**Common mistakes:**
- Skipping checklist review because "PRD looks complete"
- Not addressing gaps before submitting (wastes review time)
- Assuming reviewers will catch all gaps (checklist helps you catch them first)

## PRD REVIEW CHECKLIST

**Project:** [Your project name]
**Review Date:** [Today's date]
**Reviewer:** [Your name - self-review]

---

### 1. SPECIFICATION COMPLETENESS

**Behavior Specification:**
- [ ] Every feature has normal behavior specification (what system does when everything works)
- [ ] Every feature has degraded behavior specification (what happens when confidence/quality drops)
- [ ] Every feature has failure behavior specification (what happens when system cannot proceed)
- [ ] Behavior specifications include accuracy/performance thresholds
- [ ] Behavior specifications include expected output formats

**Failure Mode Specification:**
- [ ] Every success case has corresponding failure mode
- [ ] Failure conditions are clearly defined (when system fails)
- [ ] Error handling is specified (how system handles errors)
- [ ] User experience during failures is documented
- [ ] Recovery procedures are specified (how system recovers from failures)

**System Boundary Specification:**
- [ ] System boundaries are clearly defined (what system does)
- [ ] System exclusions are clearly defined (what system doesn't do)
- [ ] Integration points are specified (how system connects to other systems)
- [ ] Dependencies are documented (what system requires to function)

**Gaps Identified:**
[List any gaps in specification completeness, e.g., "Missing failure mode for data validation step"]

---

### 2. ARCHITECTURAL CONSISTENCY

**PRD-Workflow Map Alignment:**
- [ ] PRD behavior specifications align with workflow map agent roles
- [ ] PRD decision points align with workflow map decision points
- [ ] PRD failure modes align with workflow map failure containment
- [ ] PRD system boundaries align with workflow map orchestration patterns

**PRD-Observability Alignment:**
- [ ] PRD failure modes have corresponding observability requirements
- [ ] PRD behavior specifications have corresponding monitoring requirements
- [ ] PRD decision points have corresponding instrumentation requirements

**PRD-Guardrails Alignment:**
- [ ] PRD failure conditions have corresponding guardrail specifications
- [ ] PRD input requirements have corresponding input guardrails
- [ ] PRD output requirements have corresponding output guardrails

**Contradictions Identified:**
[List any contradictions between PRD and other documents, e.g., "PRD specifies auto-scaling but workflow map doesn't include scaling triggers"]

---

### 3. IMPLEMENTATION RISK

**Technical Feasibility:**
- [ ] All specifications are technically feasible (no impossible requirements)
- [ ] Performance requirements are realistic (response time, accuracy thresholds)
- [ ] Scalability requirements are achievable (capacity limits, growth triggers)

**Architectural Risk:**
- [ ] No specifications require architecture rebuilds (all requirements fit current architecture)
- [ ] Integration points are clearly defined (no ambiguous connections)
- [ ] Dependencies are manageable (no impossible dependencies)

**Testability:**
- [ ] All behavior specifications are testable (can create test cases)
- [ ] All failure modes are verifiable (can verify failure handling)
- [ ] All system boundaries are measurable (can verify what system does/doesn't do)

**Risks Identified:**
[List any implementation risks, e.g., "Scalability requirement for 10x growth may require architecture changes"]

---

### 4. REVIEW READINESS

**Documentation Completeness:**
- [ ] PRD is complete with all required sections
- [ ] Workflow map is included and aligns with PRD
- [ ] Architecture document is included (if completed)
- [ ] Verification protocol is included (if developed)

**Clarity and Presentation:**
- [ ] PRD is clearly written and easy to understand
- [ ] Technical terminology is explained (for non-technical reviewers)
- [ ] Examples are provided for complex specifications
- [ ] Context is provided (what you're building and why)

**Submission Readiness:**
- [ ] All files are clearly labeled with version numbers and dates
- [ ] PRD Submission Package (Resource 4.A) is prepared
- [ ] Self-review checklist results are documented
- [ ] Specific review requests are identified (if any)

**Readiness Status:**
- [ ] Ready for submission (all criteria met)
- [ ] Needs revision (gaps identified, address before submitting)
- [ ] Not ready (major gaps, complete PRD first)

---

## IMPLEMENTATION CHECKLIST

**Pre-Review:**
- [ ] PRD is complete (all sections filled)
- [ ] Workflow map is complete and aligns with PRD
- [ ] Architecture document is complete (if applicable)

**Review:**
- [ ] Specification Completeness section reviewed
- [ ] Architectural Consistency section reviewed
- [ ] Implementation Risk section reviewed
- [ ] Review Readiness section reviewed
- [ ] All gaps and risks documented

**Post-Review:**
- [ ] Gaps addressed (PRD updated)
- [ ] Contradictions resolved (documents aligned)
- [ ] Risks mitigated (specifications updated)
- [ ] Ready for submission (Resource 4.A)

---

## 🏆 COMPLETION CONNECTION

Using this resource supports architectural foundation completion by:
* **Requirement 3**: Receive PRD review and incorporate feedback (your review checklist ensures PRD is review-ready)

Your review checklist results demonstrate your ability to systematically evaluate PRD completeness before expert review.

---

## PROXIMITY VALUE

This resource emphasizes proximity value through:
- **Self-Review Before Expert Review**: Catch gaps yourself before expert review, enabling more focused feedback
- **Review Readiness**: Ensure your PRD enables reviewers to provide specific, actionable feedback quickly
- **Community Engagement**: Share your review checklist results in community discussions

