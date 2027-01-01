# What Claude and Fable did

The game's code is private, so this is an outline and not a code release.

## How the work was shared

**Jodie** sets the direction, finds the references, plays each build and decides what is good enough. Nothing counts as approved until she says so.

**Claude** writes game code, builds models through Blender scripts, assembles levels in Unreal Engine, tests, and traces faults to their cause.

**Fable** keyed custom animation, and worked on a survivor's hair and skin.

Other tools and collaborators also work on the game. These notes cover Claude's and Fable's part only.

## What was worked on

- **A housing estate.** Four earlier maps were scrapped. The fifth has 29 rows of homes, 128 garages, 13 roads and 160 paths.
- **Two versions of each building.** One clean, and one abandoned for four years, made from the same construction so that they line up.
- **Roads.** Corners were redrawn as true curves, and plans are now checked for faults by a script.
- **Zombie behaviour.** Path finding at fences, crowd pressure, grabs, shoves and hit reactions.
- **Custom animation.** Catching a ledge, hanging, slipping, landing face down and getting up, plus zombie movement and grabs.
- **Packaged builds.** Speed is judged in the finished game, because the editor gave misleading figures.

## What went wrong most often

1. **Patching instead of starting again.** A bad road layout stayed bad however many corners were fixed.
2. **Trusting the editor.** Files missing from a packaged game still work in the editor, so the fault stays hidden.
3. **Even wear everywhere.** One film of dust over a whole room made it look like clay.
4. **Checking from one distance.** Some faults only show from across the street, and others only from 40 cm.

## What helped

- Write down each fault as wrong, cause, cure.
- Say plainly whether a picture is a drawing, a Blender render or the game itself.
- Compare versions from exactly the same camera.
- Ask a person. Most of the important faults were found by Jodie walking around.
