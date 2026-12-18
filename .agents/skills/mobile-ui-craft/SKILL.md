---
name: mobile-ui-craft
description: Design, implement and review mobile UI with precise spacing, typography, gesture physics, interruptible transitions, haptics, icons and illustrated states. Use for mobile web or iOS polish and Playwright motion regression checks.
metadata:
  version: "2.0.0"
---

# Mobile UI craft

Start with the task someone repeats. Walk through it once with data and once without. Identify where the user needs to see which surface moved, what a control became or whether an input registered. Preserve existing visual language and platform conventions unless the brief asks to change them.

Use [the demonstration notes](references/demonstrations.md) for source timestamps, timing evidence and spacing checks. Treat measurements from edited footage as observations. Any implementation values you choose are project decisions.

## Choose the smallest useful change

1. Read the existing design tokens and inspect a representative screen. Record the primary action, density, platform, repeated gesture and success condition. Capture a before view for an existing UI.
2. Read [layout and motion](references/craft.md) for decisions about spacing, type, easing, choreography and gestures. Fix hierarchy in a still first. If motion adds no information or delays a frequent task, remove it.
3. For an implementation or review of a runnable web UI, follow [Playwright verification](references/verification.md) before declaring success. Use the included test template where applicable. For a native-only target use platform instrumentation and hardware. For a design-only brief specify acceptance criteria and clearly identify untested behavior.

## Design the change one part at a time

Write down the trigger, old and new states, stationary anchors, moving layers, completion condition and reversal. Build and inspect each layer separately before playing them together. When prompting a coding assistant, specify each transformation and its origin explicitly.

- **Peer tabs.** Keep the navigation surface fixed. Slide adjacent content horizontally as a connected pair. Index order determines direction. Reverse it on the return trip. Use the same progress for both pages so their edges meet throughout. Preserve scroll positions. Update the selection promptly even if the page is still moving.
- **Starting dictation.** Treat the microphone as the origin of the listening surface. Expand a clipped background from its center. Rotate the send affordance into a confirmation mark in the same trailing slot. Fade the previous copy out and bring the listening status in with a small spring displacement. Overlap the changes so they read as one response. Keep the field footprint stable. Announce listening only when capture starts. Keep cancel on the leading edge, a waveform and status in the middle, and confirmation on the trailing edge. After confirmation, contract the dark surface toward the mic, show processing in the light field and insert the transcript for review before sending. On cancellation or permission failure, restore the draft and controls. Allow retry after a failed transcription without duplicating text.
- **Tuning.** Watch at normal speed for responsiveness, then scrub to catch drifting anchors, blank seams and two legible labels fighting for the same space. Retarget interrupted motion from its visible position. With reduced motion, show the destination directly or use a brief dissolve. Preserve status and selection.

## Give each empty state a purpose

Separate a first visit, a search without matches and work in progress. Pair concise copy and the next useful action with a pose specific to that state. For example, a character looking through a lens suggests search while a character writing suggests live notes. Keep the search field usable with the keyboard open.

Prefer an original base drawing commissioned from an illustrator when feasible. For generated variants, use the approved base and hold silhouette, proportions, palette and line quality constant. Change gesture and props. When developing a new character, combine varied references and iterate toward a distinctive design. Compare variants side by side at display size. Consider a short Rive animation only after the still communicates the state. Supply a static fallback.

## Match physical feedback to frequency

Try a very light tick for repeated keypad entry and a more pronounced pulse for a tab change. Trigger once when the input is accepted. Avoid stacking feedback from both the control and its parent. Test a rapid sequence on a phone, then switch tabs and compare. Reduce or omit feedback if repetition tires the hand. Respect device preferences and retain visible confirmation when haptics are unavailable.

## Choose icons in context

Render the same navigation row in thin outline, solid and detailed line variants. Hold labels, spacing and color constant. Compare visual density against the surrounding type. SF Symbols can fit a native surface. Luna demonstrates the lighter Heroicons look. Choose for the product.

Keep peers in the same family, weight and detail level. Use a consistent exception for selection. Compare tint alone with tint plus a heavier filled counterpart. Match optical centers and apparent size in fixed slots. Cycle through every destination in grayscale and check that the selected item remains identifiable. Expose selection to assistive technology.

## Build judgment through comparison

Browse strong product work briefly each day or week. Bookmark designers on X or collect examples from a pattern library such as Mobbin. Record what works and what feels wrong about palette, layout, density and icon treatment. For a specific decision, search for the component, compare several real examples and isolate one variable in the product. Keep the version that improves the task.

For a review, report the observed issue, proposed change and how to verify it. For implementation, exercise rapid reversal, long labels, a narrow viewport, keyboard visibility and reduced motion. Identify any checks that still require hardware.
