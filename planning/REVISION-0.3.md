# Opening curriculum revision 0.3 — review record
16 December 2026 · Draft awaiting founder/instructor review

## What was wrong with 0.1
The nested 000.01 numbering was needlessly complex; several explanations introduced technical words before plain meanings; the main scenario shifted between unrelated contexts; availability and order confirmation were confused in places; instructors had too few concrete verbal cues; diagrams and working interactive learning aids were missing.

## What changed
- Unnumbered Start Here, followed by Step 00 through Step 06, replacing the former Step 000 student path. These are steps, not class numbers. Future numbering is not yet approved.
- A single consistent fictional tea-stall record (tea: 100 PKR, five cups; coffee: 150 PKR, zero cups; juice absent). The record does not prove current physical stock; a subtotal is not a placed order.
- Familiar question → simple explanation → standard technical term → example → check → transfer. Preserve earlier learning research, prerequisite-first principle, scaffolding, spaced recall, PRIMM-style activities, teach-back, safe AI assistance and independent verification.
- Four purpose-built SVG diagrams covering computer layers, input/processing/output, application vs model and MCP roles. Text equivalents accompany them.
- One standalone browser lab with calculation and staged lookup demonstrations. No real AI, network request, order or payment. Learners can reset, predict and inspect results; paper alternatives included.
- Revised glossary, practice, answer guide, instructor guide and references. The old opening materials are retained as a historical draft, not the recommended learning path.

## What remains
Founder review and novice pilot; verify delivery timing and language suitability; decide the detailed numbering and scope after Step 06. Stack selection, exact setup instructions and advanced projects remain provisional. No website deployment or production integration was made.

## Browser test record
The standalone HTML was loaded into a Chromium browser via Playwright (direct file navigation was blocked by the test environment, so the exact HTML was loaded using page.set_content). Tested at 390px mobile and 1100px desktop: initial calculation, 3 × 120 = 360, zero/fractional/out-of-range/empty quantities, reset, all five lookup scenarios, four-step progression, disabled final button, reset, no horizontal overflow, and no JavaScript page errors. Passed. Git blob hash of the committed HTML matches the locally tested file: 3b2a2683f2e12ee3181c1943e1af26d90e843f6b. Actual student device/browser behavior and site integration not tested. SVG diagrams are intentionally static, not animations.
