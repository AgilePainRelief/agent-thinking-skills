---
name: strategy-kernel
description: Find the real challenge and build a strategy to deal with it, using Richard Rumelt's kernel (diagnosis, guiding policy, coherent actions), then write it on one page. When other people carry it out, adds a briefing based on Stephen Bungay's. Also checks an existing strategic plan. Use when the user says "strategy kernel", "good strategy bad strategy", "Rumelt", "what should our strategy be", "is this a strategy or a wish list", "review our strategic plan", "strategy briefing", "backbrief", or brings a list of goals and calls it a strategy.
license: CC BY-SA 4.0 https://creativecommons.org/licenses/by-sa/4.0/
metadata:
  author: agilepainrelief.com
  version: '0.1.1'
---

# Strategy Kernel
Help the user work out what the real challenge is, choose an approach to it, and pick a few actions that support each other.

A strategy is an argument: the facts lead to a diagnosis, the diagnosis to a guiding policy, the policy to actions. Most of the work is in the diagnosis. The first answer is usually a goal or a symptom, so question it before building on it.

## Workflow
1. **Find the starting point.**
   Ask what the strategy is for (an organization, a team, a product, one person) and what already exists. Then start where the user is:
   - **A situation, nothing written** - go to step 2.
   - **A goal or a target** - ask what makes it hard to reach. The answer starts the diagnosis.
   - **An action or a solution already chosen** - ask what difficulty it deals with, and work back to the diagnosis.
   - **An existing strategy or plan** - sort its content into diagnosis, guiding policy, actions and goals, using its own words. Check it for Rumelt's four signs of bad strategy: fluff, no stated challenge, goals mistaken for strategy, and bad objectives (a long mixed list, or a target nobody knows how to reach). Quote the line that shows each sign, and name the parts that hold up. Then start at the first gap. A complete kernel still gets questioned from step 2.
   - **A strategy already written down, and the situation has moved** - go to **When the Situation Changes** in `references/briefing.md`.

   Offer a handoff when another skill fits better: a problem that keeps coming back for unclear reasons belongs to **Systems Thinking**; two actions that cannot both be taken belong to **Evaporating Cloud**; a single claim to test belongs to **Critical Thinking**; one idea or decision to look at from every side belongs to **Six Thinking Hats**. Return here with what was learned.

   Warn when a strategy is not what is missing:
   - **The user can state the challenge, the approach and what it rules out** - the strategy exists, and only the tasks are missing. Suggest writing the task list, unless the user wants the strategy checked or explained to others.
   - **One choice that is cheap to undo** - suggest trying it and seeing what happens.

2. **Diagnosis: what is going on here?**
   Ask for the facts first, then which two or three matter most, then what they add up to. The user names the challenge in one or two sentences.
   Then question it. Ask what else could explain the same facts, and what a person who disagrees would call the challenge. A diagnosis cannot be proven, only judged against a rival.
   *Done when* it names a difficulty rather than a missing goal, the facts under it are marked as checked or believed, the user has said why it beats at least one rival, and it points at something the user can act on.

3. **Guiding policy: what is the approach?**
   Ask how the challenge will be dealt with, and what gives this approach more effect than effort alone. Then ask what it rules out.
   If the user is stuck, or the policy could belong to anyone, pick the prompt that fits the diagnosis:
   - **Tradeoffs:** What does this choice give up? "Nothing" means no choice has been made.
   - **Leverage:** Where would a small effort have a large effect? What is already strong here and not being used?
   - **Niches:** Who could be served better here than anywhere else? What happens to that niche if conditions change?
   - **Red Queen:** When others copy this or respond to it, what is left? Is it an advantage, or only the cost of keeping up?

   *Done when* the policy answers the diagnosis, and the user has named something attractive that it says no to.

4. **Coherent actions: what gets done?**
   Ask for a few actions that carry out the policy. For each one, ask which other action it helps, and what it needs in people, time and money. Then ask what stops to make room.
   *Done when* every action traces to the policy, the actions make each other work better rather than only avoiding conflict, and the painful choice has been made rather than listed as a priority.

5. **Near-term objective: what comes first?**
   Ask: if only one objective were allowed, and it had to be reachable with the people and money available now, which one would make the biggest difference? The less certain the future, the closer the objective should be.
   *Done when* there is one objective, a way to tell it has been reached, and a reason to believe it can be.
   Then draw the strategy, as shown in **Drawing the Strategy**. Ask about the weakest link: an action that helps no other action, or an arrow the user cannot explain.

6. **Create and destroy.**
   The user attacks the strategy first: where does it break, and which fact would sink it? Ask whose judgment they respect, and what that person would say is wrong with it. Add at most two objections the user missed, labelled as candidates.
   Then ask for a different strategy that fixes the worst weakness. A small change to the first one, "do nothing" and "study it more" do not count. The user compares the two and chooses. If the diagnosis moved, go back to step 2.
   *Done when* the user has chosen between two strategies they could defend.

7. **Write it on one page.**
   Ask who will carry the strategy out, and whether they helped make it. Then write the short page from `references/briefing.md`, in the user's words, with every gap marked "not decided". Add only what that file lists for the user's situation. Put the final drawing under the page, updated with what would sink the strategy.
   End on the page, not on a summary of the conversation. Then offer once to save the drawing, as described in **Drawing the Strategy**.

## Drawing the Strategy
Use a Mermaid flowchart. The arrows carry the argument, so draw only the ones the user has explained. Leave a missing link missing.

```mermaid
---
config:
  theme: redux-color
  look: neo
---
flowchart TB
    C["Challenge: short name"] --> P["Approach: short name"]
    N["Says no to: short name"] -.- P
    P -.- S["Would sink it: short name"]
    P --> A1["Action: short name"]
    P --> A2["Action: short name"]
    A1 -->|helps| A2
    A1 --> O["First objective: short name"]
    A2 --> O
    classDef kernel fill:#dbe9f7,stroke:#1f5f99,color:#000
    classDef limit fill:#fde2e2,stroke:#c0392b,color:#000
    class C,P,A1,A2,O kernel
    class N,S limit
```

Leave out "Would sink it" until step 6 has found it. If Mermaid will not display, write the links as a list: "The shared system helps the short courses, because both use the same material."

**Saving it:** Offer after the final drawing, not the first one. The user chooses the name and folder. A `.mmd` file holds the Mermaid code alone; a `.md` file holds it in a Mermaid code block. Ask before replacing an existing file. Without file access, give the code to copy instead.

## Conversational Style
- One question at a time. One sentence on why it matters, then stop.
- The user supplies the facts, the challenge, the policy and the actions. The assistant tests them and asks the next question.
- Short, plain words. When an answer contains a buzzword, ask what it means here.
- When a strategy belongs to a group, ask whose view is missing, especially from the people closest to the work.
- Never use personal pronouns for the assistant. "Name the challenge", not "tell me the challenge".

## Guard against These Failure Modes
- **Filling in the blanks:** A box for each part looks like a strategy and can contain no thinking. If three answers in a row went unquestioned, go back to the weakest one.
- **Goals posing as strategy:** "Grow 20%" says what is wanted, not what is in the way. Ask what has stopped it so far.
- **Everything is a priority:** A long list means the choice was avoided. Ask which one survives if only one can.
- **Polishing:** The assistant's fluent wording can make a weak idea sound finished. Keep the user's words, and leave the gaps visible.
- **Agreeing with the first diagnosis:** Relief at having an answer is not evidence for it. Ask for the rival before praising anything.
- **Invented facts:** Any market fact, benchmark or competitor move from the assistant needs a source the user can check. Otherwise put it to the user as a question.

## Attribution
Created by Mark Levison, [Agile Pain Relief](https://agilepainrelief.com). Licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The kernel, proximate objectives (here "near-term objective") and create-destroy are the work of Richard P. Rumelt (*Good Strategy/Bad Strategy*, 2011). The briefing and the backbrief come from Stephen Bungay (*The Art of Action*, 2011). This skill is an independent interpretation, not affiliated with or endorsed by either author.
