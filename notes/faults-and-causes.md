# Faults and causes

Problems met in Unreal Engine 5.9. Each entry gives what was seen, why it happened and what cured it.

## Pictures and models

**Slanted wall across the windows of distant houses.** Nanite simplified the wall and joined the corners of the window opening. We set the max edge length factor to 16 on every wall with an opening.

**Characters could freeze in a T-pose.** 232 skeletal trees had filled the skinning buffer that characters also use. We turned the trees into static, instanced meshes.

**Flickering at a doorway.** Two surfaces sat 0.00 mm apart. We lowered one by 15 mm. In the homes, we now keep parallel faces at least 2 mm apart.

**A turned part looked see-through.** The script that made it had laid its faces inwards. We flipped them.

## Speed

**33 to 39 frames a second in the editor.** The sun's source angle was set to 22 degrees, which made shadows costly, and tree shadows were redrawn every frame. We set the angle to 2.5 degrees and cached the tree shadows.

**The editor looked much slower than the game.** One area showed 24 frames a second in the editor, while the packaged game ran at 140 on low settings. These are different settings and not a fair benchmark, but they show why we measure in the packaged game.

## Packaging

**An item became a grey box, and some actions did nothing.** Models, animations and sounds loaded by name had not been packed, because nothing referred to them directly. We listed their folders under `DirectoriesToAlwaysCook` and added a check that runs in the packaged game.

**A build failed with "missing type specifier" at `GENERATED_BODY`.** A header had been edited while the compiler was running. We now leave the source alone until a build ends.

**The build refused to start.** A build tool process was left over from a cancelled build. Stop only the process you started.

**Builds crawled for minutes.** Forgotten file searches were still reading the whole content folder from an external hard drive. Check for your own leftover jobs first.

## Zombies

**They marched on the spot at fences.** Far goals were followed in a straight line without a full path, and the legs moved at the wished speed instead of the real one. We accept only complete paths, try five directions, and drive the legs from measured ground speed. In the fence test afterwards, 0 of 285 got stuck.

**Hits on a crowd did nothing.** The aim came from the camera but the swing came from the character's eyes. Both now use what the player is pointing at.

**There was no way out of a crowd.** We added a shove, and limited how many can reach the player at once.

## Towns

**Street lamps faced the houses.** Their direction had been guessed. They now face the road and stay 12 m clear of junctions.

**Zebra stripes ran the wrong way.** The script's "direction" meant the way the cars travel, not the way people cross. Write down what a direction means.

**House numbers ran backwards in turned rows.** They were counted from the wrong end. Test a generator on a rotated row as well as a straight one.
