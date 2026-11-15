# Browser Rendering and Design Transfer QA

Use this reference only for browser-based motion, capture to a design tool, or a comparable rendering path. These are findings from an actual browser-rendered product film, not universal motion-design laws. Inspect the target renderer and output before applying a mitigation; the original retrospective does not specify a portable encoder command, gamma formula or numeric QA threshold.

## Camera and text stability

- In the observed browser pipeline, camera-plane transforms and text lines sharing the wrong layer caused roughly 0.5–1.5 px of visible jitter. Put the camera plane and text lines on separate render/compositing layers where the chosen engine permits it.
- Render a representative moving section and inspect frame-to-frame positions, particularly small type and camera movement. Verify the separation removed the unwanted movement without changing the approved animation.

## Dark gradients and final compression

- Use dithering for dark gradients in this pipeline. Inspect the moving render and suspect frames with brightness raised; banding may be easier to see there.
- Check the actual encoded delivery file. The built-in compression in the observed workflow reintroduced banding; use the project's verified compression chain rather than assuming an editor preview or built-in export is sufficient.
- Do not invent a codec, settings or command from this lesson. Choose and test an available chain for the current delivery requirements; compare the encoded result against the clean render.

## Fine points, grids and flicker

- In the observed renderer, points below 2 px needed gamma-aware drawing; otherwise the grid sparkled. Treat this as a specific risk in fine detail, not an absolute size limit across engines.
- After changing a grid, glass, colour or material, re-render the affected movement and measure frame-to-frame instability. Look for flicker and unintended brightness changes. A clean still does not establish that a moving texture is stable.
- Repeat the check after final compression. Report the method, affected frames and observed result; do not claim a universal numerical threshold.

## Editable keyframe transfer

- Capture frames from the actual animation at known times. Preserve editable layers when requested, but do not assume capture preserves stacking order: the observed Figma capture did not.
- Compare every transferred keyframe with its source render, including overlays, subtitles, occlusion, positions and the full requested set. Correct layer order before submission. If a capture window or another blocker prevents transfer, resolve it or explicitly identify the incomplete work.
- Apply only approved visual changes back to the composition. Recheck the resulting full-motion render, not just the design-tool frames, and preserve locked timing and camera.

## Final evidence

Keep a concise record of which rendered and encoded versions were examined, the frame ranges or measurements used, and unresolved defects. Include early and final audio balance checks in the production pipeline; a video export is not finished merely because the image is clean.
