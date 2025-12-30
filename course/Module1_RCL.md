# Module 1: Running Context Log (RCL)
## Anti-Redundancy Reference for Future Lesson Generation

**Purpose:** This log tracks all external examples, statistics, case studies, anchor metaphors, and factual claims used in Module 1 lessons. Do not repeat any items from this log in future Module 1 lessons. Each lesson's context must introduce net-new external signal.

**Last Updated:** December 26, 2025

---

## Lesson 1.1: The "Vibe Coding" Trap

### Primary Anchor Example
**Cursor CEO Dmytro Truell Quote (December 2024)**
- Full quote: "If you close your eyes and you don't look at the code and you have AIs build things with shaky foundations as you add another floor, and another floor, and another floor, things start to crumble."
- Used as: Primary warning about incremental collapse in AI-assisted development
- Key takeaway: Feature addition without architectural inspection leads to systemic instability
- Context domain: AI coding tools, developer warnings
- Do not reuse: This specific quote, the "another floor" construction metaphor

### Supporting Statistics
**2024 AI Startup Survey**
- Claim: 73% of teams report having to rebuild core features within 12 months of launch
- Claim: Average rebuild cost is 3-5x the original development time
- Used as: Quantification of the cost of building without systems thinking
- Context domain: Startup operational costs, technical debt economics
- Do not reuse: These specific percentages or cost multiples

### Central Metaphor
**"Another Floor" / Building Foundation Metaphor**
- Used as: Visual representation of incremental collapse
- Represents: Adding features (floors) to unstable foundations
- Key insight: Each addition appears stable in isolation but destabilizes the whole
- Do not reuse: Construction/building metaphors for this specific concept

### Frameworks Introduced
- **The Three Symptoms Framework**: Demo Deception, Feature Cascade, Explanation Gap
- **The Compounding Cost Curve**: Exponential complexity growth with each feature addition
- **Vibe vs Systems Contrast**: "It works, ship it" vs "What did we just connect to what?"


---

## Lesson 1.2: Why 90% of AI PRDs are Broken

### Primary Anchor Example
**CNET AI Articles Failure (Late 2024)**
- Full context: CNET quietly deployed AI-generated finance articles at scale without accuracy thresholds, verification protocols, or failure mode specifications. Within weeks, errors, hallucinations, and credibility scandals forced public retraction.
- Used as: Primary anchor example for PRD specification failures in media/publishing industry
- Key takeaway: PRD gaps in failure modes and verification protocols lead to production breakdowns
- Context domain: Media/publishing, content generation, AI deployment at scale
- Do not reuse: This specific case study, media/publishing industry examples for PRD failures

### Supporting Statistics
**Carnegie Mellon HCI Institute (2025)**
- Claim: Nearly 90% of AI projects ultimately fail
- Used as: Quantification of the scale of AI project failure
- Context domain: AI project failure rates, academic research
- Do not reuse: This specific percentage or source

**SmartDev Research (2025)**
- Claim: 60-70% of AI project failures stem from misaligned or incomplete requirements
- Used as: Quantification of the role of PRD specification gaps in project failures
- Context domain: AI project failure root causes, requirements engineering
- Do not reuse: These specific percentages or source

### Frameworks Introduced
- **The Three PRD Failure Patterns**: Output Specification Without Behavior Specification, Success Cases Without Failure Modes, Feature Specification Without System Boundaries
- **The Non-Determinism Problem**: Traditional PRDs assume deterministic behavior; AI PRDs must specify variable outputs and uncertainty handling
- **The Specification-to-Behavior Gap**: Traditional PRDs specify logic; AI PRDs must specify behavior when AI is uncertain or fails

---

## Lesson 1.3: Context Rot

### Primary Anchor Example
**Stanford/University of Washington "Lost in the Middle" Research (2025)**
- Full context: LLMs exhibit U-shaped performance curve—highest when relevant information is at beginning or end of context window, degrades by more than 20% when key information falls in the middle. Persists even in models designed for long-context processing.
- Used as: Primary anchor example for context rot problem and positional attention bias
- Key takeaway: Context position affects model accuracy, not just context length
- Context domain: LLM performance research, attention mechanisms, long-context processing
- Do not reuse: This specific research, U-shaped performance curve metaphor

### Supporting Statistics
**Context Window Reliability (2025)**
- Claim: A 128K token window typically remains reliable to approximately 100K tokens in practice. Performance degrades before hitting technical limits.
- Used as: Quantification of the gap between advertised and effective context windows
- Context domain: Context window performance, LLM reliability thresholds
- Do not reuse: These specific token counts or reliability percentages

### Central Concept
**Context Engineering Shift**
- Industry transition from "Context Stuffing" (naive RAG, full-repo loading) to "Context Compaction" (disciplined curation). Used to frame the architectural response to context rot.
- Represents: Shift from treating context as unlimited storage to managing it as finite attention budget
- Key insight: Better to have 50K well-curated tokens than 200K polluted tokens
- Do not reuse: Context stuffing vs compaction framing for this specific concept

### Frameworks Introduced
- **The Three Context Rot Failure Modes**: Lost in the Middle Problem, Effective Window Shrinkage, Context Pollution Problem
- **Context as Finite Attention Budget**: Context is not unlimited storage; position, structure, and noise level matter
- **Context Compaction Strategy**: Reduce, offload, and isolate context to maintain quality

---

## Lesson 1.4: Cost of Non-Determinism

### Primary Anchor Example
**RAG System Evaluation Crisis (December 2025)**
- Full context: "My RAG System Scored 0.89 on Every Metric. Then ???" System looked perfect on benchmarks (0.89 across all metrics) but failed in production. Used as primary anchor example for evaluation crisis where high scores don't predict production reliability.
- Used as: Primary anchor example for evaluation crisis and non-determinism cost
- Key takeaway: High benchmark scores don't predict production behavior; non-deterministic failures are expensive
- Context domain: AI evaluation, production reliability, RAG systems
- Do not reuse: This specific case study, RAG evaluation crisis examples

### Supporting Research
**ApertureData Research (2025)**
- Claim: People think about AI as a deterministic system, but the probabilistic nature of decision-making is much closer to how humans decide. There's a margin of error that gets missed when thinking about products and pipelines.
- Used as: Framing for the determinism assumption trap
- Context domain: AI system design, probabilistic vs deterministic thinking
- Do not reuse: This specific framing or source

### Frameworks Introduced
- **The Three Non-Determinism Cost Categories**: Evaluation Crisis, Reputation Tarnish, Cascading Failure Risk
- **The Evaluation Crisis**: High scores on benchmarks don't predict production behavior; systems that look perfect in testing can fail when deployed
- **The Determinism Assumption Trap**: Designing systems as if AI is deterministic when it's probabilistic, missing the margin of error in planning and testing

---

## Lesson 1.5: The Incremental Collapse

### Primary Anchor Example
**MIT Professor Armando Solar-Lezama Quote (2025)**
- Full quote: AI is like a "brand new credit card here that is going to allow us to accumulate technical debt in ways we were never able to do before."
- Used as: Primary anchor example for AI-induced technical debt and incremental collapse
- Key takeaway: AI accelerates technical debt accumulation through hidden coupling and contextual debt
- Context domain: Technical debt, AI development practices, academic research
- Do not reuse: This specific quote, credit card metaphor for technical debt

### Supporting Statistics
**Consortium for Information & Software Quality (2025)**
- Claim: Technical debt costs U.S. organizations $2.08 trillion annually
- Used as: Quantification of the scale of technical debt problem that AI compounds
- Context domain: Technical debt economics, software quality costs
- Do not reuse: This specific dollar amount or source

### Supporting Quote
**PagerDuty CIO Eric Johnson (March 2025)**
- Full quote: "Companies rushing to build custom AI solutions today risk creating new forms of technical debt that could prove more costly and complex to unwind than the architectural challenges we've faced in the past."
- Used as: Framing for the urgency of incremental collapse prevention
- Context domain: Enterprise AI adoption, technical leadership warnings
- Do not reuse: This specific quote or source

### Central Concept
**"Contextual Technical Debt"**
- Traditional technical debt: "We wrote this quickly, we understand it, and we know we need to fix it later."
- Contextual debt (AI debt): "The AI wrote this. We don't fully understand how it works, so we are afraid to touch it."
- Used to explain hidden coupling risk in AI-generated code
- Represents: The fear factor that prevents maintenance of AI-generated features
- Key insight: AI-generated code creates debt that's harder to unwind because you don't understand it
- Do not reuse: This specific framing for AI technical debt

### Frameworks Introduced
- **The Three Key Frameworks**: The 5-Feature Rule (mandatory architecture review after 5 additions), The Coupling Question ("What else might this break?"), The Rollback Test ("Can we remove this cleanly?")
- **The Compounding Risk Curve**: Feature #10 is exponentially riskier than Feature #1 because each addition multiplies complexity
- **Hidden Coupling**: AI-generated code creates dependencies you can't see, leading to contextual technical debt

---

## Lesson 1.6: Systems Thinking vs Prompting

### Primary Anchor Example
**"Prompt-First vs AI-First" Distinction (December 2025)**
- Full context: Most companies describe themselves as AI-first but operate prompt-first: wrapping models with interfaces rather than redesigning systems around intelligence. This difference shapes scale, defensibility, and long-term value.
- Used as: Primary anchor example for prompt-vs-systems distinction
- Key takeaway: Prompt-first wraps models; AI-first redesigns systems. The difference is architectural, not technical.
- Context domain: AI system design, enterprise AI adoption, architectural patterns
- Do not reuse: This specific framing or distinction

### Supporting Concepts
**Prompt Engineering Limitations (2025)**
- Claim: No matter how much you practice writing prompts, you can't access information models weren't trained on, change behavior patterns reliably, or get consistent output in very specific formats.
- Used as: Definition of the prompt engineering ceiling
- Context domain: Prompt engineering boundaries, AI customization limits
- Do not reuse: This specific list of limitations

**KDnuggets "Context Engineering is the New Prompt Engineering" (December 2025)**
- Claim: Prompts rely on linguistic precision, not logic. They're fragile. Change one word or token, and behavior changes. In production, this creates chaos. The frontier lies in memory, continuity, and adaptive structure—not clever wording.
- Used as: Framing for the shift from prompt engineering to systems thinking
- Context domain: AI development evolution, context engineering
- Do not reuse: This specific framing or quote

### Frameworks Introduced
- **The Three Transition Signals**: Knowledge Gap (need untrained information), Consistency Problem (can't achieve reliable formatting/behavior), Scale Fragility (prompt changes cause production instability)
- **Prompt-First vs AI-First Design**: Prompt-first wraps models with interfaces; AI-first redesigns systems around intelligence
- **The Prompt Engineering Ceiling**: Hard limits where prompt optimization stops working and systems thinking is required

---

**End of Running Context Log**

