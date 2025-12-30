# Lesson 3.5: PRD Reviews

**[ENHANCER]**

**🎯 30-DAY CHALLENGE CHECKPOINT**
You're on track if by Day 11-20 you have: Submitted your PRD for live review and prepared to incorporate feedback into your system architecture.

**LEARNING OBJECTIVE**
By the end, you will be able to:

* Prepare your PRD for effective review by technical and non-technical stakeholders
* Conduct PRD reviews that identify gaps, conflicts, and architectural risks before development
* Incorporate review feedback into improved PRD specifications
* Use PRD reviews to prevent scope creep and technical debt accumulation

**⏱ TIME BOX**
Read: 20 min | Apply: 25 min | Total: ≤45 min

**🎯 OUTPUT**
By the end, you will have:

* PRD Review Preparation Checklist — a checklist for preparing your PRD for review and incorporating feedback

**A TOPIC VALUE**
* **Acceleration**: "Prepare your PRD for review and incorporate feedback in 25 minutes using proven methodology"
* **Transformation**: "From isolated PRD creation to collaborative review process—prevent gaps and conflicts before development"
* **Proximity**: "Submit your PRD for live review in monthly build sessions—get direct feedback from practicing architects"

---

## PREREQUISITES

Before starting this lesson, ensure you have completed:

- [ ] **System-First PRD** (Module 2.1) — You'll prepare your PRD for structured review, identify gaps and conflicts, and incorporate feedback into improved specifications

**Why this is needed:** This lesson teaches you to conduct effective PRD reviews. Your System-First PRD from Module 2.1 is the document you'll review—essential for applying review methodology (stakeholder review, gap identification, conflict resolution, architectural risk assessment) to your specific system specifications.

**If you haven't completed this:** Return to Module 2 and complete Lesson 2.1 before proceeding. This lesson applies review methodology to your PRD, so you need your completed PRD as the subject of review.

---

## THE CONTEXT

In December 2025, software requirements documentation best practices emphasize stakeholder review and feedback before development begins. PRD review processes help identify gaps, conflicts, and architectural risks before costly development work starts. However, many non-technical builders create PRDs in isolation, missing critical feedback that could prevent expensive rebuilds and technical debt.

Effective PRD reviews require structured methodology: sharing PRDs with all stakeholders, collecting feedback systematically, identifying gaps and conflicts, using traceability matrices to ensure completeness, and establishing change processes that prevent scope creep. When treated as a strategic asset rather than bureaucratic hurdle, PRDs become the cornerstone of effective communication, risk mitigation, and successful product delivery.

**The result:** Non-technical builders who conduct structured PRD reviews before development prevent misunderstandings, delays, and costly rework. They identify architectural risks, scope gaps, and specification conflicts early—when changes are cheap. This enables confident development decisions and prevents expensive rebuilds caused by incomplete or conflicting requirements.

This case demonstrates what separates effective PRD creation from strategic PRD development: collaborative review processes that identify gaps, conflicts, and risks before development—not after failures occur.

---

## THE CORE CONCEPT

**PRD Reviews = Risk Prevention Through Collaborative Validation**

PRD reviews aren't bureaucratic checkpoints—they're risk prevention mechanisms that validate specifications before development. Effective reviews require:

**1. Stakeholder Review & Approval**
Share PRDs with all key stakeholders and document their review and sign-off before development starts. Stakeholders include: end users (who validate user needs), technical builders (who validate feasibility), business owners (who validate business objectives), compliance/legal (who validate regulatory requirements), and operations (who validate operational feasibility). Each stakeholder brings different perspectives that reveal gaps and conflicts.

**2. Gap Identification Through Traceability**
Use traceability matrices to ensure completeness: each stakeholder need traces to unique requirements, and each requirement traces to stated needs. This systematic approach identifies missing requirements, orphaned features (requirements without stakeholder needs), and incomplete specifications. Gaps identified in review cost nothing to fix; gaps identified in production cost 10-100x more.

**3. Conflict Resolution Before Development**
PRD reviews reveal conflicts between stakeholder needs, technical constraints, and business objectives. Resolve conflicts before development through: prioritization frameworks (what to build first), trade-off analysis (what to sacrifice for what), and scope negotiation (what's in vs out). Conflicts resolved in review prevent expensive rework; conflicts resolved in production create technical debt.

**4. Architectural Risk Assessment**
Technical stakeholders review PRDs for architectural risks: scalability concerns, integration challenges, performance constraints, security vulnerabilities, and maintainability issues. Non-technical builders can't identify these risks alone—technical review reveals them. Architectural risks identified in review enable architectural decisions before development; risks identified in production require expensive rebuilds.

**5. Change Process That Prevents Scope Creep**
Establish change processes that prevent scope creep: require PRD updates before making changes, document rationale for changes, assess impact of changes on timeline and budget, and get stakeholder approval for changes. Without change processes, PRDs become outdated documents that don't reflect actual development—creating drift and technical debt.

**Vibe vs Systems Contrast:**
Vibe approach: "Create PRD, start development, fix issues as they arise"
Systems approach: "Create PRD, conduct structured review, identify gaps and conflicts, resolve before development—prevent expensive rework"

---

## THE APPLICATION

**Step 1: Prepare PRD for Review (10 min)**

Ensure your PRD is review-ready:

1. **Complete PRD**: All sections filled (problem statement, user needs, feature requirements, system boundaries, failure modes, verification protocols)
2. **Stakeholder List**: Identify all stakeholders who need to review
3. **Review Questions**: Prepare specific questions for each stakeholder type
4. **Traceability Matrix**: Map stakeholder needs to requirements (identifies gaps)

**Step 2: Conduct Structured Review (10 min)**

Follow review methodology:

1. **Share PRD**: Distribute to all stakeholders with review deadline
2. **Collect Feedback**: Use structured feedback forms (not free-form comments)
3. **Identify Gaps**: Use traceability matrix to find missing requirements
4. **Identify Conflicts**: Document conflicts between stakeholder needs
5. **Assess Risks**: Technical stakeholders assess architectural risks

**Step 3: Incorporate Feedback (5 min)**

Update PRD based on review:

1. **Address Gaps**: Add missing requirements identified in review
2. **Resolve Conflicts**: Use prioritization framework to resolve conflicts
3. **Mitigate Risks**: Address architectural risks through specification changes
4. **Update Traceability**: Update traceability matrix with new requirements
5. **Get Approval**: Get stakeholder sign-off on updated PRD

**Common Pitfalls:**
- Skipping stakeholder review (missing gaps and conflicts)
- Not using traceability matrices (missing completeness issues)
- Not resolving conflicts before development (creating scope creep)
- Not assessing architectural risks (creating expensive rebuilds)
- Not establishing change processes (PRD becomes outdated)

**What "Good" Looks Like:**
- All stakeholders review PRD before development
- Traceability matrix ensures completeness
- Conflicts resolved through prioritization
- Architectural risks identified and mitigated
- Change process prevents scope creep

---

## ARTIFACT TEMPLATE

**PRD Review Preparation Checklist**

**PRD Information:**
- **PRD Title:** [Title]
- **Version:** [Version number]
- **Date:** [Date]
- **Author:** [Your name]

**Stakeholder List:**

**Stakeholder 1: [Name/Role]**
- **Review Focus:** [What they're reviewing]
- **Review Questions:**
  - [Question 1]
  - [Question 2]
  - [Question 3]
- **Feedback Received:** [Notes]
- **Gaps Identified:** [Missing requirements]
- **Conflicts Identified:** [Conflicts with other stakeholders]
- **Status:** [Pending / Reviewed / Approved]

**Stakeholder 2: [Name/Role]**
- [Repeat structure]

**Traceability Matrix:**

**Stakeholder Need 1:** [Need description]
- **Traces to Requirements:** [Requirement IDs]
- **Completeness:** [Complete / Incomplete / Gap identified]

**Stakeholder Need 2:** [Need description]
- [Repeat structure]

**Gap Analysis:**

**Missing Requirements:**
- [Gap 1]: [Description, identified by which stakeholder]
- [Gap 2]: [Description, identified by which stakeholder]

**Orphaned Features:**
- [Feature 1]: [Requirement without stakeholder need]
- [Feature 2]: [Requirement without stakeholder need]

**Conflict Resolution:**

**Conflict 1:** [Description]
- **Stakeholders Involved:** [Who has conflicting needs]
- **Resolution:** [How conflict was resolved]
- **Trade-offs:** [What was sacrificed for what]

**Conflict 2:** [Description]
- [Repeat structure]

**Architectural Risk Assessment:**

**Risk 1:** [Description]
- **Identified by:** [Technical stakeholder]
- **Impact:** [High / Medium / Low]
- **Mitigation:** [How risk is addressed in PRD]

**Risk 2:** [Description]
- [Repeat structure]

**Change Process:**

**Change Request 1:** [Description]
- **Rationale:** [Why change is needed]
- **Impact Assessment:** [Timeline, budget, scope impact]
- **Stakeholder Approval:** [Who approved]
- **PRD Update:** [How PRD was updated]

**Change Request 2:** [Description]
- [Repeat structure]

**Review Completion:**

**Review Date:** [Date]
**All Stakeholders Reviewed:** [Yes / No]
**All Gaps Addressed:** [Yes / No]
**All Conflicts Resolved:** [Yes / No]
**All Risks Mitigated:** [Yes / No]
**PRD Approved for Development:** [Yes / No]
**Next Review Date:** [Date for next review]

---

## ⚡ FAST PATH (10 MIN)

1. Read: THE CORE CONCEPT section (stakeholder review, gap identification, conflict resolution)
2. Do: Complete Stakeholder List section from Artifact Template
3. Skip: Detailed traceability matrix—focus on stakeholder review

---

## 🧠 DEPTH PATH (OPTIONAL)

**Advanced Review Techniques:**
- Research traceability matrix methodologies for complex systems
- Study conflict resolution frameworks for multi-stakeholder projects
- Explore architectural risk assessment methodologies

**Domain-Specific Adaptations:**
- Regulated industries: Compliance stakeholder review, regulatory requirement traceability
- Enterprise systems: Multi-department stakeholder review, integration risk assessment
- Consumer products: User research integration, usability requirement traceability

---

## KEY TAKEAWAYS

↳ **PRD reviews prevent expensive rework**—gaps and conflicts identified in review cost nothing to fix; gaps and conflicts identified in production cost 10-100x more

↳ **Stakeholder review reveals gaps**—each stakeholder brings different perspectives that identify missing requirements and incomplete specifications

↳ **Traceability matrices ensure completeness**—systematic mapping of stakeholder needs to requirements identifies gaps and orphaned features

↳ **Conflict resolution prevents scope creep**—resolving conflicts before development through prioritization frameworks prevents expensive rework

↳ **Architectural risk assessment enables decisions**—technical review identifies scalability, integration, and performance risks before development

⚡ **Critical Warning:** Don't skip PRD reviews to save time—gaps and conflicts identified in review prevent expensive rebuilds. Without structured review, PRDs become outdated documents that don't reflect actual development, creating drift and technical debt.

---

## NEXT STEPS

* **Immediate action**: Complete your PRD Review Preparation Checklist for your current PRD
* **Short reflection**: Identify which stakeholder perspective is most critical for your system (end users, technical builders, business owners)
* **Pointer to next lesson**: Lesson 3.6 (The Foundation Audit) will help you assess architectural health before scaling
* **30-Day Challenge progress**: Submit your PRD for live review (Day 11-20) using this review methodology

---

## DISCUSSION PROMPT

**Which stakeholder perspective is most critical for your PRD review—and why?** Share your review preparation and get feedback from other members preparing for PRD submission.

---

## 🏆 COMPLETION PROGRESS

This lesson contributes to architectural foundation completion by:
* Demonstrating PRD review methodology
* Preparing PRD for submission (required for foundation)
* Building toward optional showcase (if creating one) (PRD review documentation)

---

## RUNNING CONTEXT LOG (DO NOT REPEAT IN FUTURE LESSONS)

**Primary Anchor Example:**
**Software Requirements Documentation Best Practices (December 2025)**
- Full context: Software requirements documentation best practices emphasize stakeholder review and feedback before development begins. PRD review processes help identify gaps, conflicts, and architectural risks before costly development work starts. Effective PRD reviews require sharing PRDs with all stakeholders, collecting feedback systematically, identifying gaps and conflicts, using traceability matrices to ensure completeness, and establishing change processes that prevent scope creep.
- Used as: Primary anchor example for PRD review methodology in product management/quality assurance domain
- Key takeaway: PRD reviews prevent expensive rework by identifying gaps, conflicts, and risks before development—not after failures occur
- Context domain: Product management, quality assurance, review processes, requirements engineering
- Do not reuse: This specific framing or requirements documentation domain

**Supporting Research:**
**Traceability Matrices for Completeness (December 2025)**
- Claim: Traceability matrices ensure that each stakeholder need traces to unique requirements and each requirement traces to stated needs. This systematic approach identifies missing requirements, orphaned features (requirements without stakeholder needs), and incomplete specifications.
- Used as: Framing for gap identification in PRD reviews
- Context domain: Requirements engineering, traceability, completeness verification
- Do not reuse: This specific traceability matrix methodology

**Central Concept:**
**"PRD Reviews = Risk Prevention Through Collaborative Validation"**
- Used as: Framework for understanding why PRD reviews matter
- Represents: The gap between isolated PRD creation (missing gaps and conflicts) and collaborative PRD review (identifying gaps and conflicts before development)
- Key insight: PRD reviews prevent expensive rework by validating specifications before development—gaps and conflicts identified in review cost nothing to fix; gaps and conflicts identified in production cost 10-100x more
- Do not reuse: This specific framing for PRD review value

**Frameworks Introduced:**
- **Stakeholder Review & Approval**: Share PRDs with all stakeholders, document review and sign-off
- **Gap Identification Through Traceability**: Use traceability matrices to ensure completeness
- **Conflict Resolution Before Development**: Resolve conflicts through prioritization frameworks
- **Architectural Risk Assessment**: Technical stakeholders assess scalability, integration, performance risks
- **Change Process That Prevents Scope Creep**: Require PRD updates, document rationale, assess impact, get approval

