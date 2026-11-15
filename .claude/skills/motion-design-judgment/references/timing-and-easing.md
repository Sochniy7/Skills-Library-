# Timing and Easing

Timing is where motion becomes meaning. The same move at the wrong speed or with the wrong hold reads as nervous, sluggish or careless. Most "amateur" motion is not badly drawn. It is badly timed.

## Easing is a statement about mass and intent

- **Ease-out (fast start, slow finish)** reads as arrival: something decisive that comes to rest. It is the default for things entering, settling or being placed, and for camera moves.
- **Ease-in (slow start, fast finish)** reads as departure or effort. Use it for things leaving, falling or being pulled away. It is rarely right for an entrance.
- **Ease-in-out** reads as a deliberate, self-contained gesture from A to B. It suits UI-like moves, such as a toggle sliding or a panel opening. Chaining it for narrative motion makes the motion stop and start.
- **Linear** reads as mechanical. It is right for machines, tickers and progress fills that are meant to feel mechanical. Elsewhere it feels unfinished.
- **Springs and overshoot** read as physical and alive. A small overshoot gives energy and friendliness. A large or repeated bounce gives playfulness. Damping is a style choice. Pick one damping character for the piece and keep it consistent. Reserve conspicuous jump or overshoot accents for key events that need them; in a short piece one or two may be enough. Repeated accents flatten the hierarchy.
- **The curve's tail matters more than its head.** A long, soft deceleration is what makes motion feel expensive. Cutting the tail short so the motion "snaps" to rest makes it feel cheap, unless the snap is deliberate, for example to signal a click or a lock.

## Weight and physicality

Objects should behave as if they have mass, even in abstract work.

- **Squash and stretch** along the direction of motion sells speed and impact. Keep the volume constant.
- **Anticipation**, a small move against the main direction, tells the viewer something is about to happen. That way the main move is seen from its first frame.
- **Follow-through and overlap.** Parts of an object, or members of a group, should not all stop on the same frame. Trailing elements settle slightly later.
- **Arcs.** Natural motion travels on curves. Straight-line paths look like UI tweens. Arcs look like objects.
- **Secondary reaction.** When something lands, the world can respond with a ripple, a nudge to its neighbours or a light pulse. It makes the impact physical. Keep the response smaller than the cause.

## Stagger: the rhythm inside a group

When several elements enter, offset them in time. Do not move them in unison.

- Small offsets (roughly 30–80 ms between elements) read as one gesture with texture.
- Large offsets read as a sequence, a list being built item by item. That is useful when order matters.
- Stagger should follow reading order or spatial logic: top to bottom, centre outward, or along a connection. Random order looks like noise.
- Stagger the *settle*, not only the start. Things that start together but land in a ripple feel organic.
- Anchor group movement to one leading element; offsets and easing should follow its action. Connected elements and lines can carry the action themselves. Independent timing and bounce on every layer can destroy the perceived group.

## Holds and reading time

A hold is designed time for the viewer to take something in.

- **Text.** As a starting point, allow about 0.3 s per short word plus about 0.5–1 s to notice the text and finish, and more for numbers or unfamiliar terms. Test it by reading the text aloud at a relaxed pace while the piece plays. If you cannot finish, neither can the viewer.
- **State changes** need the viewer's eyes on the right spot *before* the change and a beat *after* it, to register the result. A checkmark that appears while the camera is still travelling is not seen.
- **Payoff moments**, such as a number reaching its target or a goal completing, deserve a longer, calmer hold than set-up moments.
- **Holds should live** (see Camera → Living holds). A hold is calm motion, not frozen motion.

## Rhythm across the piece

- **Alternate densities.** Fast–fast–slow, statement–proof, energy–rest. Uniform pacing becomes wallpaper. Contrast is what makes the important beats feel important.
- **Declare a rhythm before animating.** Mark which beats are quick hits, which are holds, where energy peaks and where it rests.
- **Beat length depends on content, not on the music grid.** A fast abstract piece can turn over every 0.6–1.2 s. A product beat that needs reading typically needs 2.5–5 s. Fit the music to the beats that need time, not the other way round.
- **Sync selectively.** Land key events, such as a transition, an impact or a reveal, on strong musical accents. Syncing every move to every beat feels mechanical and draws attention to the editing.
- **Count-ups and progress.** Numbers counting to a value create anticipation. Use a fast start with a decelerating finish, so the final digits are readable as they land, then hold.

## Kinetic typography timing

- Words can arrive one at a time, typed or revealed, but the *idea* of the sentence must survive. Reveal in units of meaning, not in arbitrary letter chunks, unless the typing itself is the point.
- One accent word per line, in colour, weight or style, gives the line a focal point. Accent everything and nothing is accented.
- For small interface text, prefer a mask reveal that preserves sharp edges. A short rise and settle or blur-to-sharp may suit larger display type when motivated and readable; do not apply blur to every text entrance. Avoid long, floaty fades that leave text half-legible for long.
- When a line changes into the next line, keep the anchor stable, for example the same baseline, the same position, or a word that stays. Then the eye does not have to re-acquire the text.

## Common timing faults

- Everything at the same speed and the same curve, so nothing feels more important than anything else.
- Holds cut too short to read, compensated for by repeating information.
- Holds so long they feel stuck, usually because the hold is a hard freeze rather than a living hold.
- Moves without a settle tail, so they feel like collisions.
- A stagger so long that the first item is forgotten before the last arrives.
