# Technical Interview Checklist

Ask the candidate to explain their submitted implementation while showing the relevant code. Record evidence, not just confidence.

## Understanding questions

1. State the route invariant. What information must be true before a flag is accepted?
2. How do you distinguish a wrong flag from the correct flag placed on the wrong region? Why does the selected state differ afterward?
3. How is route progress derived, and why can an invalid attempt never increment it?
4. What changes in the scene and learning content at the lungs?
5. How did you map the route-step state to a segment of `circulation.json`? How did you identify segment boundaries without editing the JSON?
6. How does the continuous loop interact with the guided flow animation during full playback?
7. If Restart is pressed while a Lottie segment is moving, how do you prevent the old completion callback from advancing the new activity?
8. How does Pause resume from the same position? What should happen to both animations?
9. How do you handle JSON loading from a local HTTP server, and why might `file://` fail?
10. Which touch and keyboard paths did you implement? How is feedback announced to assistive technology?
11. What did an AI tool contribute? Identify one suggestion you validated or rejected and the evidence you used.
12. Which Android WebView/device did you test? Separate physical-device evidence from emulation.

## Live modification or debugging exercise (10–15 minutes)

Ask the candidate to add a **Skip current animation** control that appears only while a validated route transition is in progress. It must stop the current segment at its destination, update the same pin/track/fact state as natural completion, and enable the next input exactly once. Then ask them to press Restart immediately after using Skip and verify that no old callback changes the new round.

Observe whether they:

- Locate the shared completion path instead of duplicating state updates.
- Preserve the route invariant and next-flag order.
- Prevent duplicate completion from both the control and animation event.
- Clear/disable the control on reset and on a later animation.
- Test a fast repeated click and explain what happens.

If the candidate’s implementation already has an equivalent control, substitute debugging a stale animation callback or wrong hotspot mapping. Score evidence under the existing 100-point categories; do not add extra points.
