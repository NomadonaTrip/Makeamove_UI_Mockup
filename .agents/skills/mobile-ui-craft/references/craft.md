# Layout and motion decisions

Start from the existing system. The numbers here are adjustable prototype values. The [source observations](demonstrations.md) have separate evidence.

## Establish hierarchy in a still

- Identify the first readable item, the primary action and the nearest supporting detail. Squint or desaturate the screen. If two unrelated elements shout equally, reduce weight, contrast or surrounding decoration on the secondary one.
- Measure from visible edges. Use a common content rail for titles, rows and empty-state copy. Align icon ink optically against the text's cap height while keeping hit boxes fixed. A triangular play icon can need a small horizontal nudge inside a circle.
- Without established tokens, try a 4-unit grid. Start with 4 for label to helper, 8 for icon to text, 12 for row padding, 16 for screen gutter, 24 for groups and 32 for sections. Name tokens by relationship. Keep the gap within a group smaller than the gap between groups. Change density by role. A roomy empty state and a dense list can share alignment.
- Try a 24/30 title, 16/24 body and 14/20 metadata in scalable units. Give financial or time columns tabular digits. Let translated titles wrap before shrinking type. Reserve space for late media, changing counts and loading states. Retest with fallback fonts and enlarged text.
- Model the available width as viewport minus safe insets and gutters. Apply safe insets once. Use dynamic viewport height for full-screen mobile panels. Constrain long strings with wrapping and flexible children with min-width: 0. Keep the focused input and submit control reachable above the keyboard. Test in portrait and landscape.
- Aim for comfortable touch regions around 44–48 logical units where the platform permits. Keep visual glyphs smaller. Check adjacent hit regions for overlap, retain focus indicators and provide a button alternative to swipe-only actions. Apply hover effects only on hover-capable pointers.

## Select a motion budget

| Interaction | Starting duration | Why |
|---|---|---|
| Rapid repeated input | Immediate state, optional 80–120 ms release | Prevent a queue of stale responses |
| Nearby tab | 170–200 ms | Preserve spatial direction with a short tail |
| Popover | 150–220 ms in, 100–160 ms out | Originate at its trigger and relinquish space quickly |
| Large sheet | 240–340 ms or spring | Give a moving edge time to be tracked |
| Direct drag | No tween under the finger | Apply settling physics after release |

For a responsive entrance try cubic-bezier(.2,.8,.2,1). Use a balanced curve such as cubic-bezier(.45,0,.55,1) for deliberate movement between two visible positions. Linear progress suits an actual clock. Skip decorative reveals on repeated shortcuts. Avoid a global transition on every property.

Write a timeline against one trigger. For a 200 ms dictation prototype, begin the mask and glyph rotation at 0 ms, fade the old label over 0–60 ms, introduce the new status over 70–180 ms once its background has contrast and settle the glyph by 200 ms. Adjust the reveal if localization puts text outside the mask. Tie recording state to the actual device event. Never delay input to wait for decoration.

## Keep gestures continuous

1. Track a single pointer and capture it. Wait for direction intent before claiming the gesture. Preserve native vertical scrolling during horizontal drags. Cancel cleanly on pointer loss.
2. For travel D, compute progress from (starting offset + signed displacement) / D. Clamp to [0,1] or apply resistance outside bounds. Write transforms once per frame. Avoid a layout read after each write.
3. Estimate velocity from recent samples in logical units per second. Project position about 0.15 seconds forward and choose the closest allowed stop. Check both a slow partial drag and a short fast flick. Recompute endpoints after resize.
4. Carry velocity into a spring if supported. For a damped spring with mass m, stiffness k and damping c, damping ratio ζ = c / (2√(km)). For example m=1, k=400, c=40 gives critical damping. Reduce c cautiously for playful overshoot. Keep text and precision controls steady. Platform spring parameters may use different conventions.
5. On a new press, capture the current presentation position before canceling motion. Rebase the drag there. Invalidate stale completion callbacks. Test a reversal near the start, middle and end. Restore focus and accessibility state to the final destination only.

## Check rendering cost

Prefer transform and opacity when they express the intended change. Profile masks, blur, shadows and layout separately. A 60 Hz display has about 16.7 ms per frame and 120 Hz about 8.3 ms, including browser work. Inspect a real-time trace for long scripting, repeated layout and paint spikes. Compare traces with the suspect effect disabled. Remove temporary layer hints after settling.

## Design influences

- [Emil Kowalski on animation details](https://emilkowal.ski/ui/good-vs-great-animations) and [design engineering skills](https://github.com/emilkowalski/skill) inform origin, choreography, interruption and gesture checks.
- [Impeccable](https://github.com/pbakaus/impeccable) informs spatial relationships, type hierarchy and motion budgets.
- [Chris Raroque's demonstrations](demonstrations.md) inform state, illustration, icon and haptic decisions.
