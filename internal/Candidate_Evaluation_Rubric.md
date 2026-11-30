# Candidate Evaluation Rubric

Score observable behavior and submitted code. Award partial credit within each criterion. Do not reward fidelity that requires original art authoring; the graphics and Lottie files are supplied.

| Area | Points | Scoring evidence |
|---|---:|---|
| Programming logic and functionality | 30 | Route invariant and exact step progression (10); correct two-part validation of flag and target (8); progress, facts, oxygen color transition and completion logic (7); invalid-input, retry and asynchronous reset handling (5). |
| User interactions and state management | 20 | Select-then-tap and drag/drop (7); clear selected, in-flight, full-run, pause and modal states (6); reset/replay and focus recovery (4); keyboard/touch and accessible feedback (3). |
| Graphics and animation integration | 20 | Supplied SVG/layout assets used without drawing replacements (5); correct Lottie JSON loading and asset paths (5); segment triggers and stage/caption synchronization (6); pause/resume, loop, restart and reduced-motion handling (4). |
| Code quality and architecture | 15 | Clear separation of content/state/rendering (5); reusable data-driven route logic (4); cancellation/cleanup and readable error paths (4); maintainable documentation and local setup (2). |
| AI-assisted development | 10 | Clear tools/prompts record (2); evidence of verifying AI-generated code against requirements/assets (4); thoughtful corrections/rejections and explanation (4). |
| Performance and responsiveness | 5 | Responsive stage and usable controls (2); no redundant animation/timer work or event leaks (2); honest WebView/device test report (1). |
| **Total** | **100** | |

## Score bands

- **90–100:** strong independent implementation; state and animation transitions remain reliable under rapid input and reset.
- **75–89:** solid implementation with limited defects or omissions.
- **60–74:** partial implementation; one or more core interactions or recovery paths are weak.
- **Below 60:** route logic, animation integration or candidate understanding is substantially incomplete.

## Scoring notes

- A visually polished screen with incorrect route validation earns little logic credit.
- A correct route that works only with tap, but not the specified drag path, loses interaction points.
- Correct JSON loading alone is not full animation credit; the candidate must synchronize flow with validated route state and handle pause/restart safely.
- Evaluate whether AI was used transparently and reviewed, not how much code it generated.
- Treat physical Android/IFP claims separately from desktop browser or emulator checks.
