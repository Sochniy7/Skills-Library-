---
name: motion-design-judgment
description: Visual judgment for motion design — how to decide camera moves, transitions, timing, easing, composition, hierarchy and material so that motion serves the viewer's attention. Use when planning, storyboarding, animating, critiquing or revising any motion piece (product and UI videos, explainers, brand films, kinetic type, abstract loops, social clips), in any tool or engine. Covers why techniques work, when they fit and when they become noise. Pairs with whatever production or rendering skill builds the video; it does not replace one.
---

# Motion Design Judgment

This skill is about taste you can reason with. It does not prescribe a look. It explains what motion does to a viewer's attention, so you can choose a technique for a reason, recognise when a choice is wrong, and explain why.

Use it in three moments:

1. **Before building**: to choose the throughline, the transition logic and the camera behaviour for the whole piece.
2. **While building**: to make individual decisions (this ease, this hold, this reframe).
3. **When reviewing**: to diagnose what feels wrong and trace it to a cause instead of tweaking symptoms.

## The core model: motion spends attention

A viewer has one focus of attention and a limited reading speed. Everything that moves competes for it. Good motion design is the management of that budget:

- **Movement says "look here."** Each moving element makes a claim on the eye. If several move without a hierarchy, none of them is seen.
- **Change says "something happened."** A state change, such as a value, a checkmark or a colour, only counts if the viewer is already looking at it when it happens.
- **Stillness says "read this."** Text and detail need time when the frame is calm enough for them to be read.
- **Continuity says "this is the same thing."** When an object carries over from one scene into the next, the viewer does not have to re-orient, so their attention stays on meaning.

Almost every judgment in this skill derives from those four sentences. When a rule here seems not to apply, go back to them.

## Three kinds of knowledge — keep them apart

Mixing these up is the most common way taste goes wrong. Someone's preference gets treated as a law, or a law gets treated as a matter of taste.

| Kind | What it is | How to treat it | Examples |
|---|---|---|---|
| **Fundamentals** | Follow from perception and attention; true across styles | Violate only knowingly, for a stated effect | One focal point at a time; motion needs a cause; readable text needs a calm frame; easing implies mass; continuity across cuts reduces cognitive load |
| **Style** | A coherent set of aesthetic choices for a piece or brand | Choose deliberately, apply consistently within the piece, never port blindly | Glass vs. flat material; cool vs. warm palette; bouncy vs. damped springs; serif accents; grain; light vs. dark |
| **Context decisions** | Depend on duration, platform, audience, content | Re-decide for every project | How complex the camera may be; how many transition types; pace; whether to show abstract interludes; where sound syncs |

When you receive feedback, sort it into these bins first. "The camera is too jerky" is usually a fundamental: the motion has no settle, or it starts and stops abruptly. "Make the blue less cheap" is style. "Don't do complex camera moves, the video is short" is a context decision: complexity has to fit the time available. Each bin needs a different kind of change. See [references/critique-and-revision.md](references/critique-and-revision.md).

## Default stance (starting points, not rules)

- **Decide the throughline before the shots.** A piece feels "lost" when every transition is a separate idea. Pick what carries the viewer through the piece: a recurring object, a spatial logic, a colour, a camera direction. Let most transitions be expressions of it. → [references/sequence-and-throughline.md](references/sequence-and-throughline.md)
- **The camera is the viewer's attention, made visible.** Move it when attention should move. Start moves decisively, settle them slowly, and avoid both dead stops and aimless drifting. → [references/camera.md](references/camera.md)
- **Every transition states a relationship between two scenes.** It might be "this becomes that", "inside this is that", "this leads to that" or "meanwhile". Choose the transition from that relationship, not from a catalogue. → [references/transitions.md](references/transitions.md)
- **Timing is mostly about holds.** Most motion that feels amateur is not badly animated. It doesn't stop long enough to be read, or stops too long to stay alive. → [references/timing-and-easing.md](references/timing-and-easing.md)
- **One thing is the hero of each moment.** The background supports it, and secondary elements are quieter, smaller or softer. → [references/composition-and-hierarchy.md](references/composition-and-hierarchy.md)
- **Real interfaces, elevated materials.** When presenting a product, keep its structure truthful and make it more attractive through material, light and isolation, not by inventing UI. → [references/product-and-ui-motion.md](references/product-and-ui-motion.md)
- **Material and light are seasoning.** Glow, gloss and gradients flatter a hero only when restrained; overdone, they read as cheap and fight legibility. → [references/material-light-colour.md](references/material-light-colour.md)

## Working method

1. **Name the job of the piece in one line**: who watches it, for how long, and what they should understand or feel at the end. A 20-second piece and a 90-second piece need different camera grammar, transition density and ambition.
2. **Choose the throughline and a small transition vocabulary**: usually two to four transition types that share a logic, plus at most one "signature" moment. Write down why each fits.
3. **Map attention, not just content.** For each beat, write what the viewer must look at, for how long, and what moves their eye there. If you cannot name the focal point, the frame isn't designed yet.
4. **Show motion before polish.** Use a rough moving draft or animatic of the *whole* piece. Storyboard frames with transition phases, arrows and camera framing rectangles help plan it, but cannot establish approval of motion. Static key frames hide the problems that matter most: rhythm, direction changes, readability in motion, and how scenes join.
5. **Review in motion, at speed, then frame by frame at transitions.** Run the diagnostics in [references/critique-and-revision.md](references/critique-and-revision.md). Fix causes, not symptoms.
6. **Report honestly.** Say what you actually watched in motion and what you only inferred from stills.

## Quick diagnostics

| Symptom | Usual cause | Look at |
|---|---|---|
| "Feels lost / no single line" | Each transition is a separate idea; there's no throughline | Sequence & throughline |
| "Jerky", "jumps around" | Abrupt starts/stops, direction reversals, unrelated moves back to back | Camera; Timing |
| "Static / dead" | Hard holds with zero motion, or a flat zoom of a flat layout | Camera (living holds); Composition (depth) |
| "Couldn't read it" | Text or change happened during motion, or the hold was too short | Timing (reading time) |
| "Too busy" | Several elements claim attention at once; decoration moves as much as content | Composition & hierarchy |
| "Gimmicky / show-off" | Technique chosen for wow, not for a relationship between scenes | Transitions (motivation test) |
| "Cheap" | Saturated glow, generic shapes, default blue, uniform easing | Material, light & colour |
| "Generic" | Stock shapes and stock moves; nothing specific to the subject | Product & UI motion; Sequence |
| Viewer lost after a cut | No spatial or object continuity, scale jump, or a strong push-in followed at once by a strong pull-out | Transitions; Camera |

## What this skill is not

- Not a style guide. It will not tell you to use glass, dark mode or a particular ease. It tells you how to decide.
- Not a production pipeline. Use motion-production-pipeline, when available, for the staged production and approval process, and the appropriate rendering or engine skill to build. Apply this one to visual decisions.
- Not a list of the user's past preferences. If a person states a preference, record it as **style** or a **context decision** for that project. Do not promote it to a fundamental.
