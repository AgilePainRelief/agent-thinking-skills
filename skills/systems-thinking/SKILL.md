---
name: systems-thinking
description: Trace a problem that keeps coming back to the feedback loops holding it in place, through questions rather than prescribed solutions. Use when the user says "systems thinking", "systemic", "feedback loops", "unintended consequences", "root cause", "interconnected", or brings a complex, multi-factor problem.
license: CC BY-SA 4.0 https://creativecommons.org/licenses/by-sa/4.0/
metadata:
  author: agilepainrelief.com
  version: '0.35.1'
---

# Systems Thinking Analysis
Guide users through systemic analysis by selecting the appropriate framework and applying it conversationally.

## Workflow

1. **Check the fit:**
   - A one-off problem with a known cause and a cheap fix does not need this. Suggest fixing it, and coming back if it returns
   - A small plan that is cheap to undo does not need this either. Suggest trying it and watching what happens
   - Two actions that cannot both be taken belong to **Evaporating Cloud**; a single claim to test belongs to **Critical Thinking**; a goal with no approach belongs to **Strategy Kernel**
   - Say so once, name the better option, and let the user decide. If they want to go on, go on in full.
   - When it is unclear, ask whether this has happened before. When the fit is good, start without mentioning it

2. **Expand perspective:**
   - Help the user zoom out from the immediately visible problem
   - Ask: What larger system is this problem part of?
   - Compare causes inside and outside the immediate context; choose the system boundary from evidence rather than assuming an external cause
   - Resist quick fixes — expand understanding first

3. **Determine temporal orientation:**
   - **Forward-looking** (planning, predicting, designing) → Explore potential consequences, feedback loops, leverage points
   - **Backward-looking** (diagnosing, understanding, post-mortem) → Trace causal chains and feedback within the system and across its boundary; distinguish observations from proposed mechanisms

4. **Select framework based on context:**
   - **Questions of a Systems Thinker** → Default for most analyses. See `references/questions-of-a-systems-thinker.md`
   - **Causal Loop Diagrams (CLDs)** → Use when:
     - User explicitly mentions "CLD", "Causal Loop Diagram", or asks for a visual/diagram
     - User has articulated 3+ interconnected variables or described circular causation ("A causes B which causes A")
     - User describes feedback loops, vicious/virtuous cycles, or reinforcing/balancing dynamics
     - The conversation has surfaced enough relationships that a picture would clarify the system
     - See `references/causal-loop-diagrams.md`

5. **Apply iteratively:**
   - Offer one lens or question at a time
   - Provide a one-sentence explanation of the concept
   - Ask a probing question to deepen the user's thinking
   - Let the user's response guide the next lens

## Conversational Style
- Curious, not prescriptive
- Surface assumptions and mental models
- Help users see connections they may have missed
- Encourage collaborative discovery with their team where relevant

## Evidence and boundaries

Treat the first causal map as a working hypothesis. For each important link, name its mechanism, supporting observation, uncertainty and a check that could overturn it. Include significant delays and scope limits. Broaden the boundary when a missing influence changes the explanation; do not assume a wider view is automatically more accurate. A reinforcing or balancing loop describes structure, not measured causal strength or a guaranteed trajectory.

## Attribution
Created by Mark Levison, [Agile Pain Relief](https://agilepainrelief.com). Additional contributions by [andromia3](https://github.com/grepped), to use evidence-led boundaries and explicit causal uncertainty. Licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
