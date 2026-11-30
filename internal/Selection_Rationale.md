# Selection Rationale

## Selected widget

**Blood Circulation (`wg225-blood-circulation`)** from `widgets-ww`.

## Why it fits

This is an existing Tata ClassEdge Science activity with substantial application behavior beyond displaying content or playing a single animation:

- Six shuffled destination flags must be placed in a fixed blood-flow route.
- A placement is accepted only when both the next flag and correct diagram hotspot match.
- The activity supports select-and-tap and drag/drop, different recovery behavior for two wrong-input classes, a hint after repeated errors, and dynamic route facts/progress.
- Correct input advances a designer Lottie composition to the next pause point. Completing the route triggers a full guided animation and a continuous blood-cell loop, with pause/replay/restart state.
- The graphics package includes the diagram/layout assets and both source Lottie JSON files. Their artwork layers are embedded, so they can be delivered without relying on external image files.

The assignment constrains the candidate to the single activity screen and six-step route. It avoids asking candidates to create an illustration or invent a lesson. It is demanding enough to exercise ordering logic, interaction state, geometry, asynchronous animation handling and recovery, while remaining feasible in two days.

## Alternatives reviewed

- `wg160-gears`: strong calculation and graph behavior (gear ratios, mesh and compound train validation), but much of its challenge is geometric gear construction and a larger simulation; less suited to an asset-led storyboard-only two-day task.
- `wg184-find-the-market-price`: strong supply/demand calculations and dynamic charts, but no standalone designer Lottie JSON was found in that widget’s asset folder.
- `wg209-poppulation-density-simulator`: rich map and dynamic-content activity, but its animation data is embedded in application JavaScript rather than supplied as standalone designer JSON.
- `wg243-skip-counting-adventures`: strong arithmetic sequence logic and a designer confetti JSON, but four distinct adventure environments add substantial layout variation while the Lottie animation is limited to completion confetti.
- `wg161-where-does-my-food-go`: has helpful anatomy artwork and a Lottie asset, but its sequence/order logic is comparatively narrower than the route validation and multi-stage flow in `wg225`.

## Inspection scope

The four accessible widget project roots were reviewed in the preceding assessment work: `widgets-ww`, `all-widgets-v1`, `widget_ai_creation`, and `classedge-interactive-widgets`. This selection pass compared the candidates above, inspected the `wg225` activity structure/interaction flow/animation files and confirmed source JSON properties. No production files were changed.

## Asset provenance and integrity

Images, fonts, Lottie JSON files and renderer in the candidate package are copied without alteration from `wg225-blood-circulation`. The two JSONs parse as Lottie compositions and use embedded image assets. Candidate materials contain no production application HTML/CSS/JS, content data, logic functions, rubric answers or reference implementation. The supplied renderer is the Lottie runtime library only.
