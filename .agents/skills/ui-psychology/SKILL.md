---
name: ui-psychology
description: Prioritize UI content and actions using decision psychology. Use when designing, implementing or auditing screen hierarchy, competing calls to action, onboarding, forms, signup, upgrade or checkout flows. Determines what to keep, highlight, defer or remove before visual polish.
---

# UI psychology

## Ask on every screen

**What is the designer's preferred action?**

Ask and answer that exact question separately for every screen in scope, including each modal, sheet, step and state that changes the decision. Revisit it after a transition. In a multi-screen plan or review, use the question as a column heading and give each screen or state its own answer. Keep this question in the design work, outside the product UI.

- Use the brief, flow and actual capabilities to answer. Write one observable verb, its object and the result the person should reach. “Choose a time to see available seats” is actionable. “Increase engagement” needs a concrete next step.
- Identify the person's goal, what they already know or have done, and the main reason they might hesitate. Separate the eventual business goal from the immediate action that earns it. On an information screen, recognizing an outcome can be enough. On a comparison screen, the action can be to choose among equally valid options.
- Label inferred goals. When plausible answers would change the layout or commitment and the brief cannot resolve them, ask the designer the question with the screen name and competing options. Group unresolved screens into one message. Continue with independent screens. Avoid repeatedly asking for decisions already supplied.

## Diagnose the obstacle

Choose the most relevant principle. Use [the timestamped comparisons](references/video.md) for the reasoning, limitations and counterexamples. Avoid stacking persuasion techniques by default.

| What stalls the decision? | Principle | Layout response |
|---|---|---|
| Too many blank choices | Smart defaults | Make likely, low-risk choices editable. Expose exceptions. Put the actual result or next step in the action label. |
| Unclear effort remaining | Goal gradient | Show verified completed work, the current task and the finish together. Focus inputs on the current step. |
| A request arrives before the product proves useful | Reciprocity | Put a usable result before the request. Explain the extra benefit of saving or signing up beside the action. |
| Nothing feels personal yet | IKEA and endowment effects | Pair a meaningful edit with a preview. Preserve the result across steps and describe where it will go. |
| The consequence of waiting is unclear | Loss aversion and status quo bias | Show the specific affected work, verified consequence and available remedies. Keep dismissal neutral. |
| A number lacks context | Contrast and anchoring | Show a relevant baseline first. Align comparable quantities and periods. Show total cost and commitments before acceptance. |

Defaults imply a recommendation. Require an explicit choice for consent, paid extras, sensitive sharing and irreversible actions. Never invent demand, results, progress, urgency or loss. If a preferred action conflicts with an informed choice, surface the trade-off and preserve a clear way to decline, correct or leave.

## Turn the answer into layout

Before editing, predict what a newcomer would do first from the current heading, first visible control, defaults and reading order. Name the strongest competing action. If that prediction differs from the goal, explain why. For new screens, do the same on a plain text outline. Classify each element by its contribution to the decision.

| Role | Test | Placement |
|---|---|---|
| Highlight | What single fact resolves the main hesitation? | Lead with that result, question or consequence. |
| Emphasize | What can the person do about it now? | Give the action a concrete verb and object. Put it immediately after its prerequisites, close to the evidence. |
| Keep visible | What could change someone's mind or prevent an error? | Group terms, cost, scope, selected values, alternatives and correction controls with the choice they affect. |
| Defer | What is useful only for exceptions or a later task? | Offer a clearly named disclosure or move it to the relevant step. |
| Remove | What repeats a claim, distracts or serves no current or later task? | Cut it from this view while preserving required paths and functionality. |

Write the intended reading order in plain language before styling. A result may deserve first attention even when saving it is the desired action. For a short, familiar task, lead with the control itself. Use one dominant action per decision. Equal alternatives can share a single selection group. Keep meaningful exits discoverable. If two actions compete, prefer the one that unblocks the person's stated task. Relocate the other to the point where it becomes useful.

For implementation, change the actual content, order, labels, handlers and state transitions within scope. Make reading and keyboard order follow the decision. Keep decisive terms above or beside the commitment on narrow screens. A sticky button must not cover them. Show what succeeded, keep prior input on failure and offer the next useful recovery. Re-evaluate the action when a prerequisite is missing, an operation is pending, or the task has failed or succeeded. If a submission may have succeeded despite a lost response, prioritize checking its status before offering a duplicate attempt. Describe exactly where a draft is retained.

## Verify the decision

For each screen, record its answer, biggest obstacle, first thing to notice, supporting facts, action label or expected understanding, and what changes afterward. A compact table is enough. See [a worked flow](references/example.md) for how the answer changes across states.

- Inspect the first view and the full flow at relevant sizes. With styling stripped away, can a reader identify the benefit, next step, consequence and exit from the content order alone?
- For a runnable interface, try the preferred path, a changed default, a refusal or back action, and failure or retry where applicable. Verify displayed claims against data, then confirm the intended outcome actually occurs.
- Distinguish interface checks from behavioral evidence. Suggest one completion measure and one check for harm such as the rate of immediate undo, corrections or misunderstood outcomes. Report what was tested. Do not claim a conversion improvement without observed results.
