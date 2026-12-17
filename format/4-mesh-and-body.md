# 4. The mesh and the body together

The display mesh ([page 2](2-display-mesh.md)) and the Parasolid body ([page 3](3-parasolid-body.md))
were decoded by two readers written separately. Neither was built to make them agree, and yet three
things hold on all 1,414 modern faces ([EXP-074][exp074]):

1. **Identity.** The face ID in the display surface record is the body's `FACE.node_id`, on 1,414
   of 1,414 faces. The edge table, and the face's nonzero Block1 IDs, are exactly the `node_id`s of
   the body edges around that face. The edge-table check covers 1,408 faces. The other 6 are C23's
   empty tables, where Block1 still matches. The ID is unique within a body, not within a part, so
   on parts with several bodies a join by ID alone can pick the wrong face
   ([page 2](2-display-mesh.md#face-ids-repeat-across-bodies)).
2. **Type.** Each display tag maps to exactly one Parasolid surface type, including 4007 →
   BLENDED_EDGE and 4009 → SWEPT_SURF. That's how those two tags got their names.
3. **Geometry.** On analytic faces, the display mesh lies on the body's surface. The display
   normals agree with the outward surface normal: 88,257 agree and 0 point the other way. That
   count includes the 2011 models. The 240 normals that aren't defined sit at cone apexes.

## Files without face IDs

SolidWorks 2011 meshes and older ones have no surface record, so no face ID. Their Block1 edge IDs
are still the body's EDGE `node_id`s, and the set of edge IDs on a display face matches exactly one
body face ([EXP-078][exp078]):

| file | edge IDs that are body edges | display faces matched to one body face |
|---|---|---|
| SW2011 C04 | 28 of 28 | 7 of 7 |
| SW2011 C16 | 24 of 24 | 6 of 6 |
| SW2011 C20 | 16 of 16 | 8 of 8 |
| chainwheel (pre-2011) | 1,092 of 1,092 | 189 of 189 |

So any mesh with edge IDs can be joined to its body. Over the 72 parts with a solid, that joins
1,762 faces with none left over: 1,414 by face ID, 328 by edge set and 20 by geometry. The 20 are
plate4's 14 faces, whose mesh has no edge IDs at all, and the edgeless whole spheres and tori in
the 2011 models.

The two fallbacks were tested on files where the answer is known. Strip the face IDs from the
modern parts and the edge-set join gets 1,410 of 1,410 faces right. Strip the edge tables too, on
modern parts up to 150 faces, and the geometry join gets 625 of 625 right.

## How close the mesh sits to the surface

| surface (modern, joined by ID) | faces | every vertex within 1e-6 m |
|---|---|---|
| plane | 645 | 645 (worst 2.5e-8 m) |
| cylinder | 292 | 120 |
| cone | 48 | 28 |
| sphere | 1 | 1 |
| torus | 38 | 2 |

The faces that aren't fully on their surface come down to where the mesh puts its boundary points.
An edge's polyline is shared by the two faces on either side, and it's drawn as straight segments,
so on a curved surface it sits slightly inside. Declared tolerances don't explain it. On the 2022
controlled models, all 158 off-surface vertices are chord points like this ([EXP-074][exp074]).

EXP-078 counted this on the real parts with a looser and fairer test: a boundary vertex counts as
a chord point if it lies on the straight line between its two neighbours along the edge, within
float32 resolution ([EXP-078][exp078]).

| | 8 modern parts | chainwheel | plate4 | total |
|---|---|---|---|---|
| vertices | 69,344 | 4,658 | 82 | 74,084 |
| on the surface (1e-6 m) | 62,927 | 3,768 | 82 | 66,777 |
| boundary chord points | 6,241 | 824 | 0 | 7,065 |
| boundary, not a chord point | 2 (USB TOP) | 9 | 0 | 11 |
| inside the face, off the surface | 174 | 57 | 0 | 231 |

That leaves **231 interior vertices and 11 boundary vertices unexplained**: Dekor 59 (up to 25 µm),
chainwheel 57, Helical Bevel Gear 47, USB TOP 38, Pocket Wheel 27, distributor 3. One Pocket Wheel
blend vertex is 1.5e-5 m off the exact rolling-ball surface.

### Reproducing coarse anchors

In two code-7000 faces, a curve parameter step calibrated on one edge reproduces all 1,761 checked float32 positions on the other edge, including one native endpoint that is not on the grid. This is bit-exact for those coarse anchors only. The calibration reads saved mesh positions, not an identified native setting. See [EXP-419](https://github.com/blussyya/sldprt-research-dump/blob/94ebca0b6a85127bdbe3aac75c396e8ef1b168e9/knowledge/evidence/2026-12-17_v0.5-EXP419.md).

The stored surface parameters give a point that can be projected onto the coarse chord. That projection reproduces all 3,248 checked subdivisions within 1 µm, but only 14 round to all the original f32 values. These tests do not regenerate triangle topology or establish a no-display reconstruction. See [EXP-420](https://github.com/blussyya/sldprt-research-dump/blob/94ebca0b6a85127bdbe3aac75c396e8ef1b168e9/knowledge/evidence/2026-12-17_v0.5-EXP420.md).

Predicting every grid point from the native trim ends and the calibrated
step gives 3,193 exact points out of 3,200 on the two held-back edges.
All seven remaining predictions are within 1 µm. Every stored position
not identical to a predicted point is within 6.8 nm of the predicted
chord chain. See [EXP-421](https://github.com/blussyya/sldprt-research-dump/blob/9ff5bc9311ea6adf02998401f08439e75ab20a4a/knowledge/evidence/2026-12-17_v0.5-EXP421.md).

[EXP-423](https://github.com/blussyya/sldprt-research-dump/blob/9ff5bc9311ea6adf02998401f08439e75ab20a4a/knowledge/evidence/2026-12-17_v0.5-EXP423.md) found no direct float32 or float64 copy of
either calibrated step or its reciprocal outside the second optional
display parameter arrays in the sampled file. That does not exclude
another encoding or a value derived during tessellation.

The same calibrated step also predicts the entire interior row on each
of these two native surfaces. Sample at the midpoint of the U domain
from the native V minimum to the native planar trim. All 3,197 stored
parameter pairs on the row match bit for bit; 3,191 coordinate triples
are exact and the other six differ by at most 0.24 nm. This is not a
general sampling rule or a triangle result. See [EXP-427](https://github.com/blussyya/sldprt-research-dump/blob/0443573266c39bedbc36a78a09374a74ff56d209/knowledge/evidence/2026-12-17_v0.5-EXP427.md).

The saved positions are shared exactly across the joined boundary labels.
Where the adjacent face is a cylinder, the subdivisions also lie
19.48 to 34.15 µm off that cylinder. A phase-zero grid of 24 directions
in the native cylinder frame, projected onto the coarse chords in the
radial plane, predicts all 5,713 inserted positions within 7.7 nm;
153 are exact in float32. This count of directions is established for
the two cylinders in the checked part, not for other parts. See
[EXP-428](https://github.com/blussyya/sldprt-research-dump/blob/49c52715420910cd4bfa43ca8c38828cc87d0bc3/knowledge/evidence/2026-12-17_v0.5-EXP428.md) and [EXP-433](https://github.com/blussyya/sldprt-research-dump/blob/132114bb3812032b4bb773986b2078e96bf10d29/knowledge/evidence/2026-12-17_v0.5-EXP433.md).

The count of angular directions is not universal. In separate
code-18000 parts, complete cylinders of the same 3 mm radius
use 24, 26 or 44 directions. Code-7000 parts also have different
counts at a common 3.175 mm radius. See [EXP-441](https://github.com/blussyya/sldprt-research-dump/blob/0379bfaaed8c56a77bf4e8d3d1dc98ef96c026b4/knowledge/evidence/2026-12-17_v0.5-EXP441.md).

The cylinder subdivision also interpolates height linearly in
unwrapped angle before the three-dimensional chord projection. With
double-precision native anchors this gives all 5,713 positions, 5,698
bit-exact and the other 15 within 5.7 × 10^−14 m. The coarse step is
still calibrated from saved anchors. See [EXP-435](https://github.com/blussyya/sldprt-research-dump/blob/731299875f532858ef23a73304a20748cd250c08/knowledge/evidence/2026-12-17_v0.5-EXP435.md).

A single post-hoc step in each coarse calibration interval reproduces
the three regular position sets together. Evaluating the trim endpoints
on the native B-spline surface gives all 6,400 long anchors exactly,
as well as 5,713 subdivisions and 3,197 interior positions. The
transverse end rows are not included. This is a coherence check on
the two faces, not evidence that the exact step can be read from a
meshless part. See [EXP-437](https://github.com/blussyya/sldprt-research-dump/blob/4c3453552e71d6bc191e51c6a92d896029e45ded/knowledge/evidence/2026-12-17_v0.5-EXP437.md).

At the two far planar trims, 14 of 15 native chart vertices are
stored exactly. All 20 grid subdivisions are within 0.37 nm of a
chord between neighbouring non-grid positions. Their full
generation rule is separate from the cylindrical side rule.
See [EXP-438](https://github.com/blussyya/sldprt-research-dump/blob/e880a366aaee7fb710647a8ca97acc72f4be6f3b/knowledge/evidence/2026-12-17_v0.5-EXP438.md).

Two successive grid indices usually bound a cell between one side rail
and the interior row. The saved triangles match exactly one local
pattern in all 6,380 complete cells checked, accounting for 18,464 of
18,558 triangles. That test classifies the saved connectivity rather
than predicting the switch in each cell or its strip order.
See [EXP-429](https://github.com/blussyya/sldprt-research-dump/blob/49c52715420910cd4bfa43ca8c38828cc87d0bc3/knowledge/evidence/2026-12-17_v0.5-EXP429.md).

### Curved faces in the online sample

On cylinder and cone faces, the display vertices that sit off the surface are boundary vertices.
They lie on the straight chord between their neighbours on the face's boundary, and they're shared
with the neighbouring face ([EXP-105][exp105]). Two blind checks hold this at 1e-7 m: 23,700 off
vertices in 44 parts, all on the boundary, none interior. 23,659 are on the chord and 23,609 are
shared exactly (90 more within 1e-8 m).

The chord points aren't on the edge curve: on circle and ellipse edges, 0 of 2,186 off vertices lie
on it ([EXP-113][exp113]). The few off the chord (86 of 26,219 positions in a blind sweep) sit on
the neighbouring face's own copy of the edge, its fin curve, or on a tolerant vertex. In
`2f121983` the edge's 3D curve is a circle, and these vertices are 1.2e-7 to 2.9e-7 m off it but within
9e-10 m of the plane face's fin curve. In `d0d61cde` they are within 1.7e-9 m of a tolerant SP_CURVE.
A tolerant edge doesn't have to lie on both its faces, and the mesh follows the neighbour's copy. Still unexplained: 27 vertices with no vertex of another face within 1e-5 m, 26 in the
BME280 part (`03764871`) and 1 in `3c4752f1`.

In six B-spline faces, all 4,711 off-surface vertex entries have a stored
normal within 0.00001 of the normalized surface cross product at their
saved parameter pair, up to sign. Interpolating normals between the two
coarse chord ends reaches that tolerance at only 56 of 3,248 distinct
off-surface positions after normalization. The face orientation and
exact rounding are separate questions. See [EXP-422](https://github.com/blussyya/sldprt-research-dump/blob/9ff5bc9311ea6adf02998401f08439e75ab20a4a/knowledge/evidence/2026-12-17_v0.5-EXP422.md).

**A shared torus rim.** On a spindle torus and its neighboring ring torus, the faces each save 144 distinct positions along the same native edge. There are 142 exact pairs after ignoring signed zero. The other two pairs differ by less than `4.5e-16 m`. This identifies the source of the inserted rim points, but not their meshless sample count ([EXP-463](https://github.com/blussyya/sldprt-research-dump/blob/532564140d1ca2dc2ffc3461e774c7017cf4f8be/knowledge/evidence/2026-12-17_v0.5-EXP463.md)).

**Ring counts.** A clean native circle may have 12 to 84 uniform directions in the independent parts. A single document-wide threshold for the minimum count, with a floor of 24, fails on 80 of 541 applicable files. Even within one file, circles of the same radius can have different counts. Do not infer a saved sample count from the document diagonal and radius alone ([EXP-462](https://github.com/blussyya/sldprt-research-dump/blob/532564140d1ca2dc2ffc3461e774c7017cf4f8be/knowledge/evidence/2026-12-17_v0.5-EXP462.md)).

**Cone apexes.** A cone face meshed to its apex stores the apex once per triangle, each copy with the
normal of its own generator. On a 118 degree drill point those normals differ by up to 62 degrees,
180 − 2 × 59. A normal check has to skip apex vertices ([EXP-114][exp114]).

In `8cd79ff5` face 1462 (a cylinder, radius 3.24 mm), 10 of 14 vertices are at 1e-11 m and 4 sit
1.10e-5 m inward, in pairs, one per rim, at one angle. A lone cone (C13) has none off; the crossed
cylinders (C20) and the cylinder fillet (C21) show the effect.

**Mind float32.** Display positions are float32. A point exactly on a cylinder misses it after
rounding by 6e-10 m at 0.01 m from the origin, 5e-9 m at 0.1 m and 8e-8 m at 1 m. So a fixed 1e-9 m
bar fails on rounding alone for any part over a few centimetres. This page first said every
non-shared vertex was within 1e-9 m; that held only on the three small parts it was measured on
(corrected 2026-11-23). A display-to-surface check needs a per-vertex float32 bound, and it has to
leave out boundary vertices or test them against the boundary edge.

So for exact geometry, the body is the source and the mesh isn't. The face and edge IDs connect the
two exactly.

### Choosing a diagonal

The controlled full sphere and torus saved in SolidWorks 2011 and 2022 give identical sets of display positions after ignoring the sign of zero. The parsed native geometry and topology match after ID renumbering. Yet the sphere changes 2,176 quad diagonals and the torus changes 2,960. The torus shares none of its 5,920 triangle triples between the two versions. Exact positions alone cannot recover the saved connectivity. [EXP-442](https://github.com/blussyya/sldprt-research-dump/blob/bb77fa567f412691db4eda8ce7ca26decb480dfe/knowledge/evidence/2026-12-17_v0.5-EXP442.md) gives the comparison with all winding and triangle order removed from the match.

The full-grid check [EXP-443](https://github.com/blussyya/sldprt-research-dump/blob/3e49e17f2114c6ebeca362318db9d1d106c858a4/knowledge/evidence/2026-12-17_v0.5-EXP443.md) recovers all 20,816 triples and their winding when the grid sizes are given: the 2011 diagonal rises in the native chart, and the 2022 diagonal falls. [EXP-446](https://github.com/blussyya/sldprt-research-dump/blob/1a6ae0b1627a29134143230108d88f87a87904ae/knowledge/evidence/2026-12-17_v0.5-EXP446.md) follows both torus strip walks in serialized order. The grid sizes and strip starting rows still come from the saved meshes. Exact grid-index sequences do not imply exact position or normal bits.

A 6 mm-radius sphere saved at code 9000 also uses the rising diagonal. [EXP-452](https://github.com/blussyya/sldprt-research-dump/blob/652c81ab03741e1486f11e3423ae9e73a30b7da9/knowledge/evidence/2026-12-17_v0.5-EXP452.md) matches all 4,488 of its triangles by chart index and winding. The sample still does not date the switch to the falling rule.

### A spindle torus pole

A single-vertex native trim can collapse at `R + r cos(V) = 0`. In [EXP-457](https://github.com/blussyya/sldprt-research-dump/blob/4997ada39c6787ce753e3619165a4d8bd48ad992/knowledge/evidence/2026-12-17_v0.5-EXP457.md), evaluating that latitude rounds to the displayed pole; rounding the topological vertex does not. The mesh uses 72 copies of the pole with limiting normals taken from the lower local azimuth of each pole triangle. The rim combines 74 positions on the native circle with perpendicular projections from a 72-direction chart onto the 74-direction chords. With the grid sizes measured from display data, the checker matches all 720 triangle triples by chart index and 416 of 433 positions by f32 bits, ignoring signed zero.

[exp074]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-29_v0.4.9-EXP074.md
[exp078]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-04_v0.5-EXP078.md
[exp105]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-09_v0.5-EXP105.md
[exp113]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-24_v0.5-EXP113.md
[exp114]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-24_v0.5-EXP114.md
