# Resource 4.C: Retrospective Template

**⏱ SETUP TIME:** 10 minutes
**🎯 WHEN TO USE:** After completing your first system implementation, when conducting retrospective analysis (Lesson 4.6), or when preparing retrospective for optional showcase (Lesson 4.7, if creating one)
**🚫 DON'T USE IF:** You haven't completed system implementation yet (retrospective requires implementation experience)

**A TOPIC VALUE:**
* **Acceleration**: "Complete retrospective analysis in 30 minutes using this template"
* **Organization**: "Systematic retrospective structure ensuring all lessons learned are captured"
* **Transformation**: "From repeating mistakes to learning systematically—improve each system architecture based on previous experience"

## WHAT THIS IS

A complete retrospective template that operationalizes Lesson 4.6's Retrospectives framework. This template ensures you systematically analyze what worked, what didn't work, and what you'd change for future systems, creating a learning loop that improves each subsequent system architecture.

**Why it matters:** Without systematic retrospectives, you'll repeat the same mistakes in future systems. This template ensures you capture lessons learned that improve each subsequent system architecture.

**What capability it unlocks:** You can now conduct systematic retrospective analysis that creates a learning loop: Implement → Review → Learn → Improve → Repeat, compounding improvement across systems.

## HOW TO USE IT

1. **Complete system implementation** (or have implementation experience to reflect on)
2. **Gather implementation data** (PRD, architecture documents, issues encountered, performance metrics)
3. **Fill in retrospective template** section by section
4. **Identify actionable improvements** for future systems
5. **Use retrospective in optional showcase** (Lesson 4.7, if creating one) or for next system architecture

**Pre-filled example:** See example entries in brackets [like this] throughout the template.

**Common mistakes:**
- Focusing only on what didn't work (missing what worked well)
- Being too general ("PRD was good" vs. "PRD failure mode specifications prevented 3 production issues")
- Not creating actionable improvements (identifying problems without solutions)
- Skipping retrospectives because "the system works"

## SYSTEM IMPLEMENTATION RETROSPECTIVE TEMPLATE

**Project:** [Your project name]
**Retrospective Date:** [Today's date]
**Implementation Completion Date:** [When system was completed]
**Architect:** [Your name]

---

### 1. WHAT WORKED

**PRD Methodology:**
- [Specific PRD section or process that worked well]
  - **Example:** "PRD failure mode specifications prevented 3 production issues"
  - **Impact:** [What value did this deliver?]
  - **Example Impact:** "Prevented production failures that would have required emergency fixes and user communication"

**Architecture Decisions:**
- [Specific architectural decision that worked well]
  - **Example:** "Modular agent design enabled independent scaling"
  - **Impact:** [What value did this deliver?]
  - **Example Impact:** "Scaling processing layer didn't require changes to data layer, reducing scaling complexity"

**Verification Protocols:**
- [Specific verification process that worked well]
  - **Example:** "Non-technical test cases caught 2 bugs before production"
  - **Impact:** [What value did this deliver?]
  - **Example Impact:** "Prevented production bugs that would have required hotfixes and user impact"

**Scaling Plans:**
- [Specific scaling mechanism that worked well]
  - **Example:** "Auto-scaling processing layer handled traffic spikes without manual intervention"
  - **Impact:** [What value did this deliver?]
  - **Example Impact:** "System maintained performance during 3x traffic spike without downtime"

**Other Successes:**
[List any other frameworks, processes, or decisions that delivered value]

---

### 2. WHAT DIDN'T WORK

**PRD Gaps:**
- [Specific PRD gap that caused problems]
  - **Example:** "PRD didn't specify data volume growth assumptions, required emergency scaling"
  - **Impact:** [What problems did this cause?]
  - **Example Impact:** "System capacity exceeded during unexpected growth, required emergency scaling and temporary performance degradation"

**Architecture Issues:**
- [Specific architectural decision that caused problems]
  - **Example:** "Workflow handoff between agents failed under load, required redesign"
  - **Impact:** [What problems did this cause?]
  - **Example Impact:** "Workflow failures during peak load required manual intervention and user communication"

**Verification Gaps:**
- [Specific verification gap that missed issues]
  - **Example:** "Verification protocol didn't include load testing, missed performance issue"
  - **Impact:** [What problems did this cause?]
  - **Example Impact:** "Performance degradation discovered in production, required optimization and user communication"

**Scaling Problems:**
- [Specific scaling issue]
  - **Example:** "Scaling plan didn't account for AI inference spikes, caused capacity crisis"
  - **Impact:** [What problems did this cause?]
  - **Example Impact:** "Inference queue backed up during spike, delayed responses and required emergency capacity increase"

**Other Issues:**
[List any other frameworks, processes, or decisions that caused problems]

---

### 3. WHAT YOU'D CHANGE

**PRD Improvements:**
- [Specific PRD change]
  - **Example:** "Add data volume growth assumptions to PRD scalability requirements"
  - **Rationale:** [Why would this help?]
  - **Example Rationale:** "Would have enabled proactive scaling planning instead of reactive emergency scaling"

**Architecture Improvements:**
- [Specific architectural change]
  - **Example:** "Design workflow handoffs with retry logic and circuit breakers"
  - **Rationale:** [Why would this help?]
  - **Example Rationale:** "Would prevent workflow failures during peak load, enabling graceful degradation instead of manual intervention"

**Verification Improvements:**
- [Specific verification change]
  - **Example:** "Add load testing to verification protocol for high-traffic scenarios"
  - **Rationale:** [Why would this help?]
  - **Example Rationale:** "Would catch performance issues before production, preventing user impact"

**Scaling Improvements:**
- [Specific scaling change]
  - **Example:** "Include AI inference spike patterns in scaling plan capacity models"
  - **Rationale:** [Why would this help?]
  - **Example Rationale:** "Would enable proactive capacity planning for inference spikes, preventing queue backups"

**Other Improvements:**
[List any other changes you'd make for future systems]

---

### 4. KEY LEARNINGS

[Insights that apply to all future systems]

**Example:**
"PRD failure mode specifications are essential—they prevent production issues that are expensive to fix. Every success case needs a corresponding failure mode, and every failure mode needs error handling and user experience specifications."

[List 3-5 key learnings that apply to all future systems]

---

### 5. ACTION ITEMS FOR NEXT SYSTEM

- [ ] [Specific action item]
  - **Example:** "Add data volume growth assumptions to PRD"
- [ ] [Specific action item]
  - **Example:** "Design workflow handoffs with retry logic"
- [ ] [Specific action item]
  - **Example:** "Add load testing to verification protocol"
- [ ] [Specific action item]
  - **Example:** "Include AI inference spike patterns in scaling plan"

[List all actionable improvements for your next system architecture]

---

### 6. METRICS (OPTIONAL)

**Expected vs. Actual Performance:**
- Response time: Expected [X], Actual [Y]
- Capacity: Expected [X], Actual [Y]
- Cost: Expected [X], Actual [Y]
- Accuracy: Expected [X], Actual [Y]

**Implementation Timeline:**
- Planned: [X weeks/months]
- Actual: [Y weeks/months]
- Variance: [Difference and reason]

---

## IMPLEMENTATION CHECKLIST

**Pre-Retrospective:**
- [ ] System implementation completed (or have implementation experience)
- [ ] Implementation data gathered (PRD, architecture documents, issues, metrics)
- [ ] Time allocated for retrospective (30-60 minutes)

**Retrospective:**
- [ ] What Worked section completed
- [ ] What Didn't Work section completed
- [ ] What You'd Change section completed
- [ ] Key Learnings identified
- [ ] Action items for next system documented

**Post-Retrospective:**
- [ ] Retrospective reviewed for completeness
- [ ] Action items prioritized for next system
- [ ] Retrospective included in optional showcase (if creating one)
- [ ] Lessons learned applied to next system architecture

---

## 🏆 COMPLETION CONNECTION

Using this resource supports architectural foundation completion by:
* **Requirement 6**: Submit retrospective analysis (your System Implementation Retrospective)

Your System Implementation Retrospective is a component of your architectural foundation and optional showcase (if creating one).

---

## PROXIMITY VALUE

This resource emphasizes proximity value through:
- **Learning from Experience**: Systematic retrospective analysis creates learning loop that improves each system
- **Community Sharing**: Share retrospective learnings in community discussions
- **Graduate Network**: Connect with other certified architects to share retrospective insights

