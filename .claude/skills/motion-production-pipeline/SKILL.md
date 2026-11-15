---
name: motion-production-pipeline
description: Produce motion-design videos through whole-piece animatics, isolated object animation, a separate camera pass, technical quality checks, approved visual keyframes, and final delivery. Use when planning, building, revising, or reviewing the production workflow of a motion piece, especially when iterations mix motion, camera, and look development. Adapt the workflow to the medium; use motion-design-judgment for visual decisions.
---

# Motion Production Pipeline

## Purpose

Make the whole piece work in motion before investing in finish. Review one class of decisions at a time, preserve approved layers, and build subsequent layers over them. A beautiful scene is not evidence that the sequence works. This is a production method, not a mandatory style or engine.

## Establish the production approach

- Identify the deliverable, audience, story, duration, source material, delivery requirements, and what the owner has already approved. Choose a renderer or production tool suited to the piece; prefer a working tool over writing a custom renderer unless a real requirement justifies the infrastructure.
- Use the staged method below when object animation, camera and look can be separated. Adapt the order where the medium requires it, but preserve the ability to isolate causes and protect accepted work. Do not impose a locked-camera look on the final film.
- Apply visual judgment to choices about attention, continuity, hierarchy, timing, camera and style. If available, load motion-design-judgment for those decisions. This skill governs the production sequence and verification, not the aesthetic choice itself.

## 1. Whole-piece rough animatic

Build a low-cost moving draft covering the entire film, including cuts, transitions, the story and overall rhythm. Static boards can plan images but cannot establish that motion or transitions work. Do not treat approval of stills as approval of motion.

- Review at playback speed: does the story read, do the shots connect, is the pace useful, and is the viewer's attention directed correctly? Use only enough visual finish to evaluate those questions.
- Include temporary or available voice and music early. Check timing, dialogue intelligibility and the balance between voice and music at this stage; use measurements as well as listening. Do not defer all audio checks to delivery.
- Avoid polishing one scene while the rest of the sequence is unresolved. If the story or transitions fail, revise the whole rough sequence before investing in detail.

**Pass condition:** The complete moving sequence is available and the owner can judge its story, timing and relationships between shots. Record accepted decisions separately from open issues.

## 2. Object animation without competing camera motion

Work on the objects at stable framing where feasible; change framing through cuts for this pass. Isolate movement so a problem can be attributed to the objects rather than to the camera.

- Establish a leading element for each group. Let stagger, follow-through and connections express relationships rather than giving every layer independent timing and bounce.
- Show meaningful actions and outcomes, not every repeated interaction. Preserve cause and effect while compressing repetition. Make text and key states readable.
- Evaluate the entire object-animation pass in motion. Fix object timing, grouping and transitions before adding camera choreography.

**Pass condition:** Object action, timing and sequence are approved in motion. Record or preserve the approved version and its timing; do not change them in the camera pass without explicitly reopening the affected decision.

## 3. Camera as a separate pass

Build the camera around the approved action, not against it. Preserve object animation. For each move, identify its purpose in the frame; a cut or match cut may be stronger than continuous travel. Keep continuity through the motion, scale and relationships of shots, not an obligatory unbroken take.

- Prefer a clear intended direction, decisive acceleration, a single speed peak and a long settle for straightforward moves. Check the speed profile with measurements where available. Avoid purposeless drift, repeated direction changes and moves added merely to make the camera look active. Use more complex moves only when their purpose warrants them.
- Evaluate the camera pass across the whole film; distinguish a camera defect from an object defect. If a required camera move exposes an object issue, reopen only that affected decision rather than silently modifying the approved layer.

**Pass condition:** The camera and cuts support the approved action and are accepted in motion. Preserve the resulting camera, object timing and sequence as the baseline for look development.

## 4. Technical cleanup

Review actual rendered motion, not only the editor preview or individual stills. Identify banding, flicker, jitter, instability and other rendering artifacts before judging final design. Inspect suspect frames at raised brightness where useful; use repeatable measurements of motion or image change to investigate defects rather than relying solely on impressions.

Record what was measured, which file/version was checked and which problems remain. Fix the technical cause without redesigning approved motion. When browser rendering or design-tool capture is involved, read [references/browser-rendering-qa.md](references/browser-rendering-qa.md).

**Pass condition:** Known technical defects have been addressed or explicitly disclosed with their impact; the rendered baseline is suitable for visual review.

## 5. Visual keyframes from the actual animation

Extract the necessary keyframes from the current, approved moving sequence at exact times. Use an editable design representation when the workflow supports it. Preserve framing, geometry, layer order and visibility; compare transferred frames against the rendered originals before presenting them. Complete the requested set of frames, not a partial selection presented as complete.

Use the keyframes to resolve materials, colour, light, background and other look decisions. Do not rebuild independent concept frames that no longer correspond to the approved motion. Get the look accepted at these exact frames. A design change that affects an approved action, camera or timing needs an explicit change of scope.

**Pass condition:** The owner has accepted the look on frames that correspond to the actual animation, and the transfer is faithful enough for that decision.

## 6. Apply the look, repeat QA, deliver

Transfer the approved visual changes to the entire composition without changing locked timing, object animation or camera. Recheck actual motion after each visual revision: a material, grid or background can introduce new flicker, banding or other artifacts. Technical cleanup, visual approval and transfer may form a loop; repeat the affected checks until the candidate is ready.

- Watch the complete encoded output at delivery quality and size. Check transitions, motion, typography, layer order, banding, flicker and jitter, and inspect suspicious frames. Verify that compression has not reintroduced defects.
- Recheck voice timing, intelligibility, music balance and sound sync; measure the mix and listen to the actual delivery file. Produce final compression only after the intended changes are in place, then verify that file.
- Compare the final against the approved motion and look, including unchanged material. If a transfer or render is blocked, resolve the blocker or report the missing portion honestly; do not pass partial work off as complete.

**Pass condition:** Deliver the full requested video and agreed supporting artifacts. State what was inspected in motion, measured or compared, and what remains unverified. Do not claim a check that was not performed.

## Revision discipline across all passes

- Treat feedback as a description of a problem or desired effect, not automatically as a literal animation instruction. Identify the cause, choose a response and check it in the relevant pass.
- Change only the named scope. Keep approved layers and unrelated decisions intact. If the necessary correction changes them, explain the dependency and reopen the affected decision explicitly.
- Review a local fix in its sequence context and recheck the downstream layers it can affect. Preserve the accepted baseline so a regression is distinguishable from a deliberate revision.

The production test is whether each pass makes a specific decision observable, whether the next pass preserves what was accepted, and whether the delivered whole piece works in motion. Use the shortest route that provides those properties.
