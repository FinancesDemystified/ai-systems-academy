# Resource 2.D: Vibe-to-System Decision Tree

**⏱ SETUP TIME:** 5 minutes
**🎯 WHEN TO USE:** Before starting any AI build project, and at each major milestone
**🚫 DON'T USE IF:** You've already committed to production architecture

**A TOPIC VALUE:**
* **Acceleration**: "Make the right build decision in 5 minutes"
* **Organization**: "Clear criteria, not guesswork"

## WHAT THIS IS

A decision framework that tells you whether to build fast (vibe) or build right (system) based on your current context. This resource operationalizes Lesson 2.7's Vibe-to-System Decision Framework into an executable decision tree you can use at any project milestone.

**Why it matters:** Vibe coding isn't always wrong—it's wrong at the wrong time. This decision tree gives you clear criteria and thresholds to determine when rapid prototyping is appropriate versus when full architectural rigor is required.

**What capability it unlocks:** You can now make evidence-based decisions about build mode without technical expertise, identify when to transition from vibe to system before technical debt accumulates, and prevent the prototype trap while preserving rapid validation value.

## HOW TO USE IT

1. **Start at the top** of the decision tree
2. **Answer each question** yes or no
3. **Follow the path** to your recommendation
4. **Review threshold definitions** if unclear
5. **Apply transition protocol** if recommendation is "Transition to system now"
6. **Re-evaluate at each milestone** (user count changes, revenue dependency emerges, etc.)

**Pre-filled example:** See example paths in the decision tree below.

**Common mistakes:**
- Using vibe for revenue-dependent systems (Revenue Line violation)
- Keeping prototypes past 10 users without architecture (10-User Rule violation)
- Allowing critical systems to depend on vibe code (Dependency Check violation)
- Not re-evaluating when context changes (missing transition signals)

## VIBE-TO-SYSTEM DECISION TREE

**START HERE:**

```
Is this a throwaway prototype?
│
├─ YES → VIBE IS APPROPRIATE
│   │
│   └─ Use for: Validation, experiments, learning
│   └─ Monitor for: Transition signals (user count, dependencies)
│
└─ NO → Continue to Dependency Check
    │
    ├─ Is anything critical relying on this?
    │   │
    │   ├─ YES → Continue to Revenue Check
    │   │   │
    │   │   ├─ Is there a revenue dependency?
    │   │   │   │
    │   │   │   ├─ YES → FULL ARCHITECTURE REQUIRED
    │   │   │   │   │
    │   │   │   │   └─ Revenue Line applies: Any revenue dependency = mandatory architecture
    │   │   │   │
    │   │   │   └─ NO → Continue to User Count
    │   │   │       │
    │   │   │       ├─ User count < 10?
    │   │   │       │   │
    │   │   │       │   ├─ YES → VIBE IS APPROPRIATE (with caution)
    │   │   │       │   │   │
    │   │   │       │   │   └─ Monitor closely: Critical dependency exists, but <10 users
    │   │   │       │   │   └─ Plan transition: Prepare architecture when approaching 10 users
    │   │   │       │   │
    │   │   │       │   └─ NO → FULL ARCHITECTURE REQUIRED
    │   │   │       │       │
    │   │   │       │       └─ 10-User Rule applies: Critical dependency + ≥10 users = architecture
    │   │   │       │
    │   │   │       └─ User count ≥ 10?
    │   │   │           │
    │   │   │           └─ FULL ARCHITECTURE REQUIRED
    │   │   │               │
    │   │   │               └─ 10-User Rule applies
    │   │   │
    │   │   └─ Is there a revenue dependency?
    │   │       │
    │   │       ├─ YES → FULL ARCHITECTURE REQUIRED
    │   │       │   │
    │   │       │   └─ Revenue Line applies
    │   │       │
    │   │       └─ NO → Continue to User Count
    │   │           │
    │   │           ├─ User count < 10?
    │   │           │   │
    │   │           │   ├─ YES → VIBE IS APPROPRIATE
    │   │           │   │   │
    │   │           │   │   └─ Monitor for: Transition signals (approaching 10 users, revenue dependency)
    │   │           │   │
    │   │           │   └─ NO → TRANSITION TO SYSTEM NOW
    │   │           │       │
    │   │           │       └─ 10-User Rule: Vibe until 10 users, then architect
    │   │           │
    │   │           └─ User count ≥ 10?
    │   │               │
    │   │               └─ TRANSITION TO SYSTEM NOW
    │   │                   │
    │   │                   └─ 10-User Rule applies
    │   │
    │   └─ NO → Continue to User Count
    │       │
    │       ├─ User count < 10?
    │       │   │
    │       │   ├─ YES → Continue to Revenue Check
    │       │   │   │
    │       │   │   ├─ Is there a revenue dependency?
    │       │   │   │   │
    │       │   │   │   ├─ YES → FULL ARCHITECTURE REQUIRED
    │       │   │   │   │   │
    │       │   │   │   │   └─ Revenue Line applies
    │       │   │   │   │
    │       │   │   │   └─ NO → VIBE IS APPROPRIATE
    │       │   │   │       │
    │       │   │   │       └─ No critical dependencies, <10 users, no revenue = vibe OK
    │       │   │   │
    │       │   │   └─ Is there a revenue dependency?
    │       │   │       │
    │       │   │       ├─ YES → FULL ARCHITECTURE REQUIRED
    │       │   │       │   │
    │       │   │       │   └─ Revenue Line applies
    │       │   │       │
    │       │   │       └─ NO → VIBE IS APPROPRIATE
    │       │   │
    │       │   └─ NO → Continue to Revenue Check
    │       │       │
    │       │       ├─ Is there a revenue dependency?
    │       │       │   │
    │       │       │   ├─ YES → FULL ARCHITECTURE REQUIRED
    │       │       │   │   │
    │       │       │   │   └─ Revenue Line applies
    │       │       │   │
    │       │       │   └─ NO → TRANSITION TO SYSTEM NOW
    │       │       │       │
    │       │       │       └─ 10-User Rule: ≥10 users = architecture required
    │       │       │
    │       │       └─ Is there a revenue dependency?
    │       │           │
    │       │           ├─ YES → FULL ARCHITECTURE REQUIRED
    │       │           │   │
    │       │           │   └─ Revenue Line applies
    │       │           │
    │       │           └─ NO → TRANSITION TO SYSTEM NOW
    │       │               │
    │       │               └─ 10-User Rule applies
```

## THRESHOLD DEFINITIONS

**Throwaway Prototype:**
A system you would delete tomorrow without impact. Used for validation, experimentation, or learning. No permanent value, no dependencies, no production use.

**Critical Dependency:**
A system that other critical systems rely on. If this system fails, other critical systems fail. Examples: Payment processing, authentication, data storage for production systems.

**Revenue Dependency:**
The system generates revenue, handles payments, or directly impacts customer experience that affects revenue. Examples: E-commerce checkout, subscription billing, customer-facing features that drive sales.

**10 Users:**
Threshold where architectural rigor becomes necessary. Before 10 users, rapid iteration and validation are appropriate. At or above 10 users, scale, reliability, and architectural rigor are required.

**Data Sensitivity:**
Handles sensitive data (PII, financial, health, etc.) that requires security and compliance. If yes, architecture is required regardless of user count.

## TRANSITION PROTOCOL

**When transition signals appear (approaching 10 users, revenue dependency emerges, critical systems start depending on it):**

**Step 1: Document What Prototype Validated**
- What did you learn? [Document learnings]
- What worked? [Document successes]
- What didn't work? [Document failures]
- What would you change? [Document improvements]

**Step 2: Design Production Architecture**
- Architecture requirements: [Based on prototype learnings]
- Scalability needs: [Based on user count and growth]
- Reliability requirements: [Based on dependencies and revenue]
- Security requirements: [Based on data sensitivity]

**Step 3: Plan Migration Path**
- **Gradual Migration:** Add architecture incrementally while prototype continues operating
  - Use when: Prototype is working, users depend on it, can't afford downtime
  - Process: Add architecture layer by layer, migrate features incrementally
- **Rebuild:** Start fresh with architecture, migrate users when ready
  - Use when: Prototype has significant technical debt, architecture is fundamentally different
  - Process: Build production system in parallel, migrate users when ready, sunset prototype

**Step 4: Set Transition Timeline**
- **Milestone 1:** [Architecture design complete] - [Target date]
- **Milestone 2:** [Migration/rebuild started] - [Target date]
- **Milestone 3:** [Production system live] - [Target date]
- **Milestone 4:** [Prototype retired] - [Target date]

## EXAMPLES FOR EACH OUTCOME PATH

**Example 1: Vibe is Appropriate**
- **Scenario:** Internal tool for testing AI capabilities, <5 users, no revenue, no critical dependencies
- **Path:** Throwaway? NO → Critical dependency? NO → User count <10? YES → Revenue? NO → **VIBE IS APPROPRIATE**
- **Action:** Build fast, iterate quickly, validate concepts
- **Monitor:** User count approaching 10, any revenue dependency emerging

**Example 2: Transition to System Now**
- **Scenario:** Customer support chatbot, 15 users, no revenue yet, but customer-facing
- **Path:** Throwaway? NO → Critical dependency? NO → User count <10? NO → **TRANSITION TO SYSTEM NOW**
- **Action:** Apply transition protocol immediately
- **Timeline:** Design architecture within 2 weeks, begin migration within 1 month

**Example 3: Full Architecture Required**
- **Scenario:** Payment processing system, handles customer payments, revenue-dependent
- **Path:** Throwaway? NO → Critical dependency? YES → Revenue? YES → **FULL ARCHITECTURE REQUIRED**
- **Action:** Do not use vibe. Design architecture first, then build.
- **Requirements:** Guardrails, observability, failure modes, scalability all required from start

**Example 4: Vibe with Caution**
- **Scenario:** Internal tool that other teams depend on, but only 3 users currently
- **Path:** Throwaway? NO → Critical dependency? YES → Revenue? NO → User count <10? YES → **VIBE IS APPROPRIATE (with caution)**
- **Action:** Build with vibe, but plan architecture transition immediately
- **Timeline:** Begin architecture design now, transition before reaching 10 users

## IMPLEMENTATION CHECKLIST

**Pre-Use:**
- [ ] You have a clear understanding of your project's context
- [ ] You can answer: Is it throwaway? Are there critical dependencies? User count? Revenue dependency?

**Steps:**
1. Start at top of decision tree
2. Answer each question (yes/no)
3. Follow path to recommendation
4. Review threshold definitions if unclear
5. Apply recommendation (vibe, transition, or architecture)
6. If transition needed, follow transition protocol
7. Re-evaluate at each major milestone

**Validation:**
- [ ] Decision made using decision tree
- [ ] Recommendation matches your context
- [ ] Threshold definitions reviewed
- [ ] Transition protocol applied (if needed)
- [ ] Re-evaluation scheduled (if in vibe mode)

---

## 🏆 COMPLETION CONNECTION

This decision tree supports architectural foundation completion by:
- Providing framework for determining when full architecture is required (Requirement 4)
- Enabling evidence-based build mode decisions in PRD submissions

Use this decision tree to justify your architectural approach in your architectural foundation and optional showcase (if creating one).

