# Lesson 2.2: Mapping Agentic Workflows

**[CORE]**

**🎯 30-DAY CHALLENGE CHECKPOINT**
You're on track if by Day 5-6 you have: Mapped the agentic workflow for your System-First PRD using the framework from this lesson

**LEARNING OBJECTIVE**
By the end, you will be able to:

* Visualize how AI agents interact, make decisions, and hand off tasks in your system
* Identify failure points and decision boundaries in agentic workflows
* Create workflow maps that prevent cascading errors and coordination failures

**⏱ TIME BOX**
Read: 20 min | Apply: 25 min | Total: 45 min

**🎯 OUTPUT**
By the end, you will have:

* Agentic Workflow Map — a visual representation of agent interactions, decision points, and failure handling in your AI system

**A TOPIC VALUE**
* **Acceleration**: "Map your agentic workflow in 30 minutes and identify failure points before building"
* **Transformation**: "From invisible agent interactions to visible workflow architecture you can verify and debug"

---

## THE CONTEXT

Cisco's 2025 global survey projects that 56% of customer support interactions will use agentic AI by mid-2026, rising to 68% by 2028. But here's what the survey doesn't mention: systems lacking formal orchestration frameworks experience significantly higher failure rates. When agents make autonomous decisions without mapped workflows, failures cascade. One agent's error becomes another agent's input, and the system collapses.

Without workflow mapping, you have invisible agent interactions. You don't know which agent decides what, when agents hand off tasks, or how failures propagate. The result: systems that work in isolation but fail when agents coordinate.

This lesson unlocks the capability to visualize agent interactions, identify decision boundaries, and prevent cascading errors through workflow orchestration—all without writing code.

---

## THE CORE CONCEPT

An Agentic Workflow Map visualizes how AI agents interact, make decisions, and handle failures in your system. It's not a technical diagram—it's a behavioral specification that shows: which agent does what, when agents hand off tasks, what decisions agents make autonomously, and how failures are contained.

The Workflow Mapping Framework has four components:

**Component 1: Agent Roles and Responsibilities**
Define what each agent does: "The Customer Inquiry Agent receives customer messages, classifies intent, and routes to appropriate specialist agents. It does not make resolution decisions—only routing decisions."

**Component 2: Decision Points and Handoffs**
Map where agents make decisions and where they hand off: "When confidence in classification is above 90%, the Customer Inquiry Agent routes directly to the Billing Agent. When confidence is below 90%, it routes to the Human Triage Agent for review."

**Component 3: Failure Containment Boundaries**
Define how failures are isolated: "If the Billing Agent fails three consecutive times, the orchestrator isolates that agent and routes all billing inquiries to the Human Triage Agent. This prevents error propagation to dependent agents."

**Component 4: Orchestration vs Choreography**
Specify coordination pattern: "Orchestration uses a central coordinator for task delegation (clear coordination, potential bottleneck). Choreography uses event-driven autonomous agents (better scalability, increased complexity). This system uses hybrid: orchestration for critical paths, choreography for parallel processing."

**Contrast: Vibe vs Systems**

Vibe approach: "Build agents that handle customer inquiries. They'll figure out how to coordinate."
Systems approach: "Map the workflow: which agent routes, which agent resolves, how failures are contained, and what coordination pattern prevents cascading errors."

The Workflow Map transforms invisible agent interactions into visible architecture. It gives you verification points you can test without code. It prevents the "works for one agent, fails when agents coordinate" pattern.

---

## THE APPLICATION

**Step 0: Gather Your PRD from Lesson 2.1** (2 min)
Before mapping workflows, gather your System-First PRD from Lesson 2.1:
- [ ] Review your PRD's behavior specifications
- [ ] Identify which agents/components are needed based on your PRD
- [ ] Note failure modes specified in your PRD (these inform workflow failure handling)
- [ ] Your workflow map will operationalize your PRD's behavior specifications

**Step 1: List All Agents in Your System**
Identify every AI agent: Customer Inquiry Agent, Billing Agent, Technical Support Agent, Human Triage Agent.

**Step 2: Define Agent Responsibilities**
For each agent, specify:
- What it does: "Receives customer messages and classifies intent"
- What it doesn't do: "Does not make resolution decisions"
- Decision boundaries: "Routes when confidence > 90%, escalates when < 90%"

**Step 3: Map Decision Points and Handoffs**
Draw the flow:
- Start: Customer message arrives
- Decision Point 1: Customer Inquiry Agent classifies intent (confidence check)
- Handoff 1: If billing intent + high confidence → Billing Agent
- Handoff 2: If billing intent + low confidence → Human Triage Agent
- Decision Point 2: Billing Agent processes inquiry (success/failure check)
- Handoff 3: If success → Response to customer
- Handoff 4: If failure (3x) → Isolate agent, route to Human Triage Agent

**Step 4: Define Failure Containment**
For each failure point, specify:
- How failure is detected: "Three consecutive failures in Billing Agent"
- How failure is contained: "Orchestrator isolates agent, routes to Human Triage"
- How failure is logged: "Error logged with context, agent status updated"

**Step 5: Specify Coordination Pattern**
Choose orchestration, choreography, or hybrid:
- Orchestration: Central coordinator manages all handoffs (use for critical paths)
- Choreography: Agents communicate via events (use for parallel processing)
- Hybrid: Orchestration for critical paths, choreography for non-critical

**Common Pitfalls:**
- Mapping agents without decision boundaries
- Assuming agents coordinate "intelligently" without specification
- Missing failure containment boundaries
- Not specifying coordination pattern (orchestration vs choreography)

**What "Good" Looks Like:**
A Workflow Map shows: agent roles, decision points with thresholds, handoff conditions, failure containment boundaries, and coordination pattern. Each component is testable without code.

**How This Contributes to Technical Independence:**
You can now verify agent interactions match your workflow map without reading code. You can identify failure points before they cascade. You can communicate workflow architecture to technical builders without ambiguity.

---

## ARTIFACT TEMPLATE

**Agentic Workflow Map**

**Agent Inventory:**
- [Agent Name]: [What it does] | [What it doesn't do] | [Decision boundaries]

**Workflow Flow:**

```
[Start Point]
    ↓
[Decision Point 1: Agent X makes decision]
    ├─ [Condition A] → [Handoff to Agent Y]
    ├─ [Condition B] → [Handoff to Agent Z]
    └─ [Condition C] → [Failure handling]
        ↓
[Decision Point 2: Agent Y processes]
    ├─ [Success] → [Next step]
    └─ [Failure (threshold)] → [Failure containment]
        ↓
[End Point or Loop]
```

**Failure Containment:**
- [Failure Type]: Detected by [method], Contained by [action], Logged as [format]

**Coordination Pattern:**
- [Critical Path]: [Orchestration/Choreography/Hybrid] - [Reason]
- [Non-Critical Path]: [Orchestration/Choreography/Hybrid] - [Reason]

**Verification Points:**
- [Test Case 1]: [Input] → [Expected workflow path] → [Verification method]
- [Test Case 2]: [Failure scenario] → [Expected containment] → [Verification method]

---

## ⚡ FAST PATH (10 MIN)

1. Read: Agent Roles and Responsibilities section
2. Do: List all agents in your system and define one decision point with handoff conditions
3. Skip: Failure Containment and Coordination Pattern (do this in depth path)

## 🧠 DEPTH PATH (OPTIONAL)

**Advanced: Multi-Agent Orchestration Patterns**

Production systems use hybrid orchestration:
- **Critical paths** (customer-facing, revenue-impacting): Central orchestration for reliability
- **Parallel processing** (data enrichment, background tasks): Event-driven choreography for scale
- **Failure isolation**: Orchestrator monitors agent health, isolates failing agents, routes to backups

This pattern prevents the "one agent failure brings down the system" problem while maintaining scalability.

---

## KEY TAKEAWAYS

↳ Workflow maps visualize agent interactions, decision points, and handoffs—making invisible coordination visible
↳ Every decision point needs a threshold and handoff condition
↳ Failure containment boundaries prevent cascading errors across agents
↳ Coordination pattern (orchestration vs choreography) must be specified, not assumed
⚡ **Critical warning**: Unmapped agent workflows create systems that work in isolation but fail when agents coordinate

---

## NEXT STEPS

* **Immediate action**: Map the agentic workflow for your current AI project—start with agent inventory and one decision point
* **Short reflection**: How do agents in your system currently coordinate? Is it specified or assumed?
* **Pointer to next lesson**: Lesson 2.3 (Observability) shows how to monitor the workflows you've mapped
* **30-Day Challenge progress**: By Day 6, you should have a workflow map for your System-First PRD

---

## DISCUSSION PROMPT

**What's the most complex decision point in your agentic workflow?** Share one agent handoff you've mapped, or describe a failure containment boundary you've identified.

---

## 🏆 COMPLETION PROGRESS

This lesson contributes to architectural foundation completion by:
* Teaching workflow mapping methodology required for architectural documentation
* Providing the framework for visualizing agent interactions in your PRD submission

---

## RUNNING CONTEXT LOG (DO NOT REPEAT IN FUTURE LESSONS)

**Cisco 2025 Global Survey on Agentic AI in Customer Support**
- Full context: Projects that 56% of customer support interactions will use agentic AI by mid-2026, rising to 68% by 2028. Over 8,000 business and technology leaders surveyed. Contact centers shifting from AI-assisted to AI-orchestrated operations.
- Used as: Primary anchor example for agentic AI adoption scale and workflow orchestration importance
- Key takeaway: Agentic AI adoption is accelerating, but systems need formal orchestration frameworks to prevent failures
- Context domain: Customer support, agentic AI adoption, workflow orchestration
- Do not reuse: This specific survey, customer support domain for agentic workflows

**Multi-Agent AI Systems Failure Prevention Research (2025)**
- Claim: Systems lacking formal orchestration frameworks experience significantly higher failure rates. When agents experience three consecutive failures, orchestrator should validate and isolate that agent from the multi-agent workflow.
- Used as: Framing for the importance of workflow mapping and failure containment
- Context domain: Multi-agent systems, orchestration patterns, failure prevention
- Do not reuse: This specific research or framing

**Orchestration vs Choreography Pattern Distinction**
- Orchestration: Central coordinator agents for task delegation and workflow management (clear coordination, potential bottlenecks)
- Choreography: Event-driven autonomous agents in publish-subscribe architectures (better scalability, increased coordination complexity)
- Production deployments typically use hybrid approaches
- Used as: Framework for specifying coordination patterns in workflow maps
- Context domain: System architecture, coordination patterns, workflow design
- Do not reuse: This specific pattern distinction

