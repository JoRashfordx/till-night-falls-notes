# Hair from Blender to Unreal

Notes from Blender 5.3.1 and Unreal Engine 5.9. **Tested** means Claude ran it in Blender. **Epic** means it comes from Epic's documentation. **Start value** means a suggestion to adjust by eye.

## Which system

Use Hair Curves, not the older particle hair. In 5.3.1, "Empty Hair" and "Quick Fur" both create Hair Curves (tested). Settle the head mesh and its UVs first, because hair is attached to the finished surface.

## Node defaults that don't suit a human head

| Setting | Default (tested) | Start value |
|---|---|---|
| Set Hair Curve Profile, Radius | 0.01 m, a hair 2 cm thick | 0.000035 m |
| Interpolate, Density | 10 per square metre | up to 2,260,000 per square metre |
| Interpolate, Viewport Amount | 1.0 | 0.02 to 0.05 while working |
| Clump, Guide Distance | 0.1 m | 0.015 m large, 0.004 m small |
| Noise and Frizz, Distance | 0.01 m | 0.001 to 0.003 m |

Radius is half the thickness. Raise density slowly.

## Node order

1. Interpolate Hair Curves
2. Clump, for large locks
3. Clump again, for small locks, with Existing Guide Map off
4. Curl or Braid, if needed
5. Noise, then Frizz, both light
6. Trim, with a random offset
7. Set Hair Curve Profile, last

## What Blender's Alembic export writes (tested)

- Hair is exported after the nodes, so nothing needs applying first.
- Custom attributes on the curves are written. We tried `groom_group_id`, `groom_guide` and `groom_root_uv`.
- Thickness is written at every point as full width, in metres.
- `groom_version_major` and `groom_version_minor` are **not** written. Epic lists both as required, and says files outside its layout import without their custom attributes.
- The export Scale setting does not change the stored thickness.

If no width arrives, Unreal uses 1 cm and the hair looks like rope (Epic). Set Hair Width to about 0.007 cm.

## First import

Test a small patch with an off-centre parting before making a hairstyle. Check that the parting is on the correct side, that a 10 cm hair measures 10 cm, and that groups and guides have arrived.

## What makes it look real

- A soft hairline of short, sparse hairs. A hard edge looks like a wig.
- Clumps inside clumps, with a few strays.
- Scalp showing at the parting, crown and temples.
- Uneven density, length and colour.
- Brows made from real strands. Laying a reference faintly over the face and tracing the direction of the hairs worked better for us than placing them by eye.
