# Demonstration notes

Chris Raroque, [How I Make Apps FEEL 10x Better (5 Design Secrets)](https://www.youtube.com/watch?v=8mMH6Pq8qnE). [Transcript for cross-checking narration](https://www.usetranscribe.io/yt/8mMH6Pq8qnE/app-design-secrets). Links below seek to the relevant examples.

## What to look for

| Time | Design decision | Comparison to run |
|---|---|---|
| [0:00](https://youtu.be/8mMH6Pq8qnE?t=0) | Polish an existing workflow after basic layout and wireframing. | Pick a frequent task and record its current behavior. |
| [0:32](https://youtu.be/8mMH6Pq8qnE?t=32) | Compare instant system tab changes with Luna's directional travel. | Watch the content edge relative to the stationary tab row. |
| [1:06](https://youtu.be/8mMH6Pq8qnE?t=66) | A slowed replay exposes how pages exchange positions. Ellie then demonstrates dictation. | Inspect the page, then the smaller scale of a single input surface. |
| [1:58](https://youtu.be/8mMH6Pq8qnE?t=118) | Specify the glyph rotation, microphone-centered reveal and copy transition independently. | Test each primitive in isolation with native animation tools before combining them. |
| [2:47](https://youtu.be/8mMH6Pq8qnE?t=167) | Lily gives an otherwise sparse search screen a character and a relevant action. | Hide the copy and ask what the pose suggests. Restore the copy for clarity. |
| [3:35](https://youtu.be/8mMH6Pq8qnE?t=215) | Reuse one recognizable character for note taking, rest and playful scenes. | Distinguish functional cues from personality. Avoid suggesting inactivity during live work. |
| [4:10](https://youtu.be/8mMH6Pq8qnE?t=250) | Vary references and art direction. Rive is shown as an experiment the creator planned to integrate. | Check the static composition before adding motion. |
| [4:52](https://youtu.be/8mMH6Pq8qnE?t=292) | Luna uses physical feedback widely with different strengths. | Compare a run of number taps at [5:38](https://youtu.be/8mMH6Pq8qnE?t=338) with occasional navigation. The video cannot transmit vibration strength. |
| [6:06](https://youtu.be/8mMH6Pq8qnE?t=366) | Choose a family deliberately. Compare outline and heavy variants at [7:00](https://youtu.be/8mMH6Pq8qnE?t=420). | Hold the whole screen constant while swapping the row. |
| [7:23](https://youtu.be/8mMH6Pq8qnE?t=443) | Detail and weight affect tone. Two mismatched peers disrupt the group. | Look for false emphasis before selecting anything. |
| [8:00](https://youtu.be/8mMH6Pq8qnE?t=480) | A systematic weight change has meaning when it follows selection. | Compare the selected silhouette with the color-only treatment in the Phone example. |
| [8:56](https://youtu.be/8mMH6Pq8qnE?t=536) | Develop taste through repeated exposure and targeted pattern searches. | Use a saved example to explain one concrete choice. Mobbin is the sponsor and one possible source. |
| [10:53](https://youtu.be/8mMH6Pq8qnE?t=653) | Small choices accumulate. The close points to separate material on foundational process. | Replay the complete workflow and remove effects that compete for attention. |

## Reading the frames

Playwright MCP sampled the YouTube player by media time. The footage includes cuts, zooms and slow motion. Treat the following as visible landmarks. The presenter supplies no exact millisecond, spring, easing or point specifications.

- **Luna, 1:05–1:15.** The budget list gives way to a chart, then account balances. Returning to the first tab reverses motion. At 65.333 s the list is still aligned. Motion is visible at 65.367 s. By 65.400 s the chart covers roughly half the width, by 65.433 s about four fifths, and by 65.500–65.533 s it appears settled. Try about 170–200 ms for a first prototype of this short slide, then tune on device. These frames are about 33 ms apart. In the replay near 1:13, list rows are clipped at the left edge as the chart enters from the right. The incoming surface occupies most of the viewport before the last small displacement settles.
- **Ellie, 1:28–1:32.** At 88.33 s the listening strip is dark. At 88.43 s its left portion has cleared. At 88.67 s the light field shows processing. The transcript is present by 89.67 s. At 91.767 s the field is light and at 91.800 s it is fully dark. There are no intermediate frames in that cut. A 33 ms app transition cannot be inferred from it. Processing time depends on the work being done.
- **Ellie replay, 1:33–1:47.** Follow the small dark circle at the microphone. It quickly reaches the nearby trailing edge while the opposite boundary continues left. The purple control stays visible above the expanding fill. The status becomes legible before the reveal finishes. The leading cancel mark appears as the fill reaches its slot. On exit the copy fades as the mask contracts. Do not time the app from the replay.

## Spacing and timing checks for implementation

These are implementation recommendations derived from the demonstrations.

1. For adjacent tabs of viewport width W and forward progress p, place the outgoing page at −pW and the incoming page at (1−p)W. Mirror for reverse travel. At 25%, 50% and 75%, both page edges should coincide. Clip at the viewport. Give each page its own content inset. Keep navigation outside the moving container.
2. For dictation, measure the microphone center **before** swapping controls. Grow the reveal radius to the distance to the farthest field corner and clip it to the field shape. Preserve the suggestion row above and safe-area clearance below. In the ordinary view around 1:30 the field spans roughly nine tenths of the visible phone width. This is a visual estimate. Use the host screen's gutters.
3. Center status in the space between reserved end controls. Keep a consistent baseline for placeholder and draft. Let long drafts grow vertically after insertion. Compare idle and listening screenshots overlaid at half opacity. End-control centers and outer gutters should line up.
4. Use one clock for related changes. Try a fast initial displacement and a smaller settling tail. Let the mark turn as the fill spreads. Fade the new status in once it has contrast. Spring only the small status movement. Remove overshoot if the text becomes harder to read. Recheck rapid taps at real speed.
