# Playwright verification

For a runnable web target use Playwright to exercise the changed flow. Choose an isolated local fixture or test account. Avoid irreversible actions and outgoing messages. Use Playwright MCP for interactive inspection or the project's test runner for repeatable checks.

## Required pass

1. Reproduce the original state. Pin browser, fonts, viewport and fixture data. Record before and after views at 320, 390 and 768 CSS px or the project's supported range. Check the first paint and settled position under a cold load. Inspect any movement caused by fonts or late data.
2. Test the real input path at normal speed. Check focus, selection, hit targets and final state. Interrupt while moving, reverse, then repeat rapidly. Check for stale content, duplicate actions, skipped selections and unexpected scroll resets.
3. Inspect the first, quarter, middle, three-quarter and final frames. Measure a stationary anchor and page edges in CSS pixels. Flag unintended drift over 1 px or a visible seam. Inspect actual intermediate frames for clipping and contrast. Pause the animation clock for inspection only. Profile uninterrupted playback separately.
4. Try empty, populated, long localized and error states. Check reduced motion, keyboard navigation, enlarged type and orientation changes. Confirm the same task completes with animations disabled. Verify keyboard occlusion, tactile strength and real frame pacing on hardware when relevant.
5. Report the target, browser, widths, states, measured differences and anything untested. For failures, fix within the requested scope and repeat the failing sequence. Explain any remaining blocker. Avoid inferring device performance from headless screenshots.

## Repeatable transition test

Copy [the template](../scripts/transition.spec.cjs.template) to a dedicated test directory as transition.spec.cjs. Use the project's Playwright runner and browser configuration. The template imports playwright/test. For projects exposing only @playwright/test, change the import accordingly. Use a local page with deterministic data and a synchronous click that starts a finite CSS transition. Supply unique CSS selectors. Example for a pair of tabs in a persistent main element:

```sh
export CRAFT_URL=http://localhost:5173/demo
export CRAFT_SCOPE=main CRAFT_ANCHOR=nav
export CRAFT_TRIGGER='#tab-b' CRAFT_BACK='#tab-a'
export CRAFT_OPEN='#tab-b[aria-selected=true]' CRAFT_CLOSED='#tab-a[aria-selected=true]'
npx playwright test transition.spec.cjs --workers=1 --update-snapshots=missing
npx playwright test transition.spec.cjs --workers=1
```

Use an isolated output directory for a new baseline. Review the generated screenshots visually before accepting them. Compare the same case against the approved baseline after changes. Examine the expected, actual and diff images before updating any existing baseline.

The scope must stay mounted. The anchor should remain stationary. Open and closed selectors must be mutually exclusive and visible as soon as selection changes. Keep unrelated animations outside the scope. The frame test seeks newly created finite animations on a shared timeline. The tap tests check real reversal and a reduced-motion policy allowing only brief opacity changes. Adapt the thresholds to documented product requirements.

For asynchronous rendering, spring libraries, canvas or gestures, replace the synthetic click and seek logic with a deterministic application clock or a recorded sequence of real pointer events. If the interruption window is too short for automation, instrument the input event and repeat under controlled slower playback. A missed window provides no evidence about reversal. Check final state again at normal speed.
