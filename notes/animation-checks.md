# Animation checks

Fable keyed these clips by hand in Blender: a one-handed ledge catch, hang, slip, fall, faceplant and get-up. The clips themselves are not included. These are the checks that made them usable.

## Measure, don't only watch

- **Joins.** The last pose of one clip should equal the first pose of the next. Ours measured 0.000 cm and 0.000 degrees apart.
- **Shared starts.** The catch and the miss begin on the same pose, so the game can choose either one at the jump.
- **Contact.** Check every frame for hands or feet passing through walls and floors.
- **Sliding.** Record how far a planted foot or hand moves. Write down what is left, even if it is small.
- **Export.** Read the exported file back. Compare the bone count, frame range, scale and worst position error.
- **Old clips.** After adding a new one, compare the existing clips with a saved reference to prove they haven't changed.

## Weight

The first bat swing looked wrong because the feet never moved and one shoulder pulled back alone. Starting again from the ground fixed it: step, weight, hips, chest, arms, then the bat.

## Reading a pose

A feeding animation looked like praying at first. Look at single frames and ask what someone would think it was without being told.

## Be fair to the player

Comedy animations take control away. Plan an early exit, so that a player in danger can get up and run.

## Say what it is

Label a preview on a plain figure as a preview. A clip that works in Blender still has to be tested in the game.
