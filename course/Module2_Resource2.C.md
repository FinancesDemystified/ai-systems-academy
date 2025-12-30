# Resource 2.C: Scale Checklist

**⏱ SETUP TIME:** 10 minutes
**🎯 WHEN TO USE:** When defining scalability requirements (Lesson 2.6), before scaling to production, or when evaluating if your system can handle growth
**🚫 DON'T USE IF:** System is still in prototype phase with <10 users (use Vibe-to-System Decision Tree first)

**A TOPIC VALUE:**
* **Acceleration**: "Define scalability requirements in 30 minutes and prevent scale failures"
* **Organization**: "Complete scalability assessment organized into actionable checklist"

## WHAT THIS IS

A systematic checklist for defining and verifying scalability requirements for AI systems. This resource operationalizes Lesson 2.6's Scalability Requirements Framework into an executable tool you can use to specify capacity limits, workload patterns, scaling triggers, and failure modes at scale.

**Why it matters:** AI systems scale unpredictably. Without scalability specifications, you have systems that work for 10 users but collapse at 1000. This checklist forces you to define capacity limits, workload patterns, and failure modes before scale failures occur.

**What capability it unlocks:** You can now specify scalability requirements that prevent "works for 10, breaks for 1000" failures, design capacity planning that accounts for AI workload unpredictability, and verify scale limits without code.

## HOW TO USE IT

1. **Copy this checklist** for your AI system
2. **Complete each section** based on your system requirements
3. **Define capacity limits** (current, target, peak/off-peak)
4. **Analyze workload patterns** (inference spikes, retraining cycles, dependencies)
5. **Specify scaling triggers** (when and how to scale)
6. **Define failure modes at scale** (what breaks when limits exceeded)
7. **Design scale testing** (how to verify capacity)

**Pre-filled example:** See example entries in brackets [like this] throughout the checklist.

**Common mistakes:**
- Assuming predictable scaling (AI workloads spike unpredictably)
- Not specifying failure modes at scale (system breaks catastrophically)
- Missing workload pattern analysis (inference spikes, retraining cycles)
- No scale testing before production (failures appear at scale)

## SCALE CHECKLIST

**Project:** [Your AI System Name]

**Date:** [Today's date]

**Current Phase:** [Prototype / Production / Scaling]

---

### SECTION 1: CAPACITY LIMITS SPECIFICATION

**Current Capacity:**
- **Concurrent Users:** [X users]
- **Requests per Minute:** [Y requests]
- **Data Volume:** [Z records/items]
- **Processing Time:** [Average response time]

**Example:**
- Concurrent Users: 50 users
- Requests per Minute: 100 requests
- Data Volume: 1,000 records processed daily
- Processing Time: 2 seconds average

**Target Capacity:**
- **Concurrent Users:** [X users within Y timeframe]
- **Requests per Minute:** [Y requests within Y timeframe]
- **Data Volume:** [Z records within Y timeframe]
- **Processing Time:** [Target response time]

**Example:**
- Concurrent Users: 500 users within 6 months
- Requests per Minute: 1,000 requests within 6 months
- Data Volume: 10,000 records daily within 6 months
- Processing Time: <2 seconds (maintain current performance)

**Peak vs Off-Peak:**
- **Peak Load:** [X users during Y hours]
- **Off-Peak Load:** [X users during Y hours]

**Example:**
- Peak Load: 200 users during 9 AM - 5 PM business hours
- Off-Peak Load: 20 users during evenings/weekends

**Capacity Gap Analysis:**
- **Gap:** [Difference between current and target]
- **Timeline:** [When target must be reached]
- **Risk:** [What happens if gap not closed]

---

### SECTION 2: WORKLOAD PATTERN ANALYSIS

**Inference Demand Spikes:**
- **When:** [When spikes occur, e.g., specific events, times]
- **Resources Required:** [What resources needed during spikes]
- **Impact on System:** [How spikes affect system components]

**Example:**
- When: During monthly reporting cycle (first week of month), 5x normal volume
- Resources Required: 5x LLM API calls, 3x database queries, 2x processing capacity
- Impact on System: Processing time increases 3x, accuracy may drop 2-3%

**Retraining Cycles:**
- **Frequency:** [How often retraining occurs]
- **Resources Required:** [What resources needed for retraining]
- **Impact on System:** [How retraining affects live system]

**Example:**
- Frequency: Monthly retraining cycle, runs over weekend
- Resources Required: 10x compute capacity for 8 hours, database read-only access
- Impact on System: Live system continues operating, but new model deployment requires 1-hour downtime

**Downstream Dependencies:**
- **Dependency 1:** [What it is, what it provides]
- **Must Scale To:** [Capacity requirement]
- **Scaling Mechanism:** [How it scales]

**Example:**
- Dependency 1: External API for data validation
- Must Scale To: 1,000 requests/minute (matches our target)
- Scaling Mechanism: API provider auto-scales, but we must verify capacity

**Dependency 2:** [Another dependency]
- **Must Scale To:** [Capacity requirement]
- **Scaling Mechanism:** [How it scales]

---

### SECTION 3: SCALING TRIGGERS AND MECHANISMS

**Auto-Scale Up Conditions:**
- **Metric:** [What to monitor, e.g., CPU, requests, queue depth]
- **Threshold:** [When to scale up, e.g., CPU > 70%]
- **Duration:** [How long threshold must be exceeded, e.g., 5 minutes]
- **Action:** [What happens when triggered, e.g., add 2 servers]

**Example:**
- Metric: CPU utilization
- Threshold: CPU > 70%
- Duration: 5 minutes
- Action: Add 2 processing servers, notify team

**Auto-Scale Down Conditions:**
- **Metric:** [What to monitor]
- **Threshold:** [When to scale down, e.g., CPU < 30%]
- **Duration:** [How long threshold must be below, e.g., 10 minutes]
- **Action:** [What happens when triggered, e.g., remove 1 server]

**Example:**
- Metric: CPU utilization
- Threshold: CPU < 30%
- Duration: 10 minutes
- Action: Remove 1 processing server (but maintain minimum of 2)

**Manual Override:**
- **Available For:** [Scenarios where manual scaling needed]
- **Process:** [How to manually scale]

**Example:**
- Available For: Planned events (product launches, marketing campaigns), maintenance windows
- Process: Admin dashboard allows manual scale-up 2 hours before event, scale-down after event

---

### SECTION 4: FAILURE MODES AT SCALE

**Capacity Exceeded:**
- **What Happens:** [System behavior when capacity exceeded]
- **Queue Depth:** [Maximum queue size]
- **Rejection Behavior:** [What happens when queue full]

**Example:**
- What Happens: System queues requests, processes in order
- Queue Depth: Maximum 1,000 requests in queue
- Rejection Behavior: When queue full, system rejects new requests with structured error "System at capacity, please retry in 5 minutes"

**Dependency Failure:**
- **What Breaks:** [Which dependencies can fail]
- **Degradation Strategy:** [How system degrades gracefully]
- **Fallback:** [What fallback mechanisms exist]

**Example:**
- What Breaks: External API for data validation fails
- Degradation Strategy: System uses cached validation rules, processes with reduced accuracy, flags for later validation
- Fallback: Manual validation queue for failed API calls

**Resource Exhaustion:**
- **What Happens:** [System behavior when resources exhausted]
- **Throttling:** [How system throttles requests]
- **Prioritization:** [How system prioritizes critical requests]

**Example:**
- What Happens: System cannot process all requests immediately
- Throttling: Limits to 100 requests/minute per user, queues excess
- Prioritization: Premium users processed first, free users queued

---

### SECTION 5: SCALE TESTING

**Load Test:**
- **Volume:** [10x normal load]
- **Metrics to Measure:** [What to track, e.g., response time, accuracy, error rate]
- **Pass/Fail Criteria:** [What indicates success, e.g., <5% error rate, <3 second response time]

**Example:**
- Volume: 1,000 concurrent users (10x normal of 100)
- Metrics to Measure: Response time, accuracy, error rate, system stability
- Pass/Fail Criteria: Response time <3 seconds, accuracy >95%, error rate <5%, no crashes

**Spike Test:**
- **Volume:** [5x sudden spike]
- **Metrics to Measure:** [What to track]
- **Pass/Fail Criteria:** [What indicates success]

**Example:**
- Volume: Sudden spike of 500 requests in 1 minute (normal: 10 per minute)
- Metrics to Measure: Queue depth, processing time, system stability
- Pass/Fail Criteria: All requests queued successfully, processed within 10 minutes, no crashes

**Failure Test:**
- **Scenario:** [Dependency failure scenario]
- **Expected Behavior:** [How system should handle]
- **Pass/Fail Criteria:** [What indicates success]

**Example:**
- Scenario: External API fails during peak load
- Expected Behavior: System degrades gracefully, uses cached rules, queues for later validation
- Pass/Fail Criteria: System continues operating, no crashes, users notified of degraded mode

**Copy-Paste Scale Test Template:**
```
Scale Test: [Load/Spike/Failure]
Volume/Scenario: [Describe]
Metrics to Measure: [List]
Pass/Fail Criteria: [Define]
Results: [Document after testing]
Pass/Fail: [Result]
```

---

## IMPLEMENTATION CHECKLIST

**Pre-Use:**
- [ ] System is beyond prototype phase (>10 users or production-ready)
- [ ] You have defined target capacity requirements
- [ ] You understand current system capacity

**Steps:**
1. Complete Section 1: Capacity Limits (current, target, peak/off-peak)
2. Complete Section 2: Workload Pattern Analysis (inference spikes, retraining, dependencies)
3. Complete Section 3: Scaling Triggers (auto-scale conditions, manual override)
4. Complete Section 4: Failure Modes at Scale (what breaks when limits exceeded)
5. Complete Section 5: Scale Testing (how to verify capacity)

**Validation:**
- [ ] All sections completed
- [ ] Capacity limits defined (current and target)
- [ ] Workload patterns identified
- [ ] Scaling triggers specified
- [ ] Failure modes at scale defined
- [ ] Scale testing plan created

---

## 🏆 COMPLETION CONNECTION

This scale checklist supports architectural foundation completion by:
- Providing framework for scalability requirements in architectural documentation (Requirement 4)
- Enabling verification of scale capacity claims (Requirement 5)

Use this checklist to define scalability requirements in your PRD and verify scale capacity in your architectural foundation and optional showcase (if creating one).

