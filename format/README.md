# The format, start here

This is a map of the decoded parts of `.SLDPRT`. Read the pages from the container inwards.
For incomplete fields and native geometry limits, see [Open questions](../research/open-questions.md).

| page | what's in it |
|---|---|
| [1. Container](1-container.md) | How the file is packed: modern and 2011 containers, stream headers, names, CRC, versions |
| [2. Display mesh](2-display-mesh.md) | The triangles SolidWorks draws: face records, strips, edge IDs, bounding box, surface record |
| [3. Parasolid body](3-parasolid-body.md) | Partition sections, the native XT encoding, and checked geometry and topology records |
| [4. Mesh and body together](4-mesh-and-body.md) | How the mesh and the body point at each other by ID, and how closely they agree |
| [5. Files older than 2011](5-pre-2011.md) | PKWARE implode, Parasolid 13 and Parasolid 9 bodies, the older mesh layouts |
| [6. Which SolidWorks saved the file](6-version-history.md) | `_MO_VERSION_` stream name, release codes 1995–2026, the History stream and build dates |

## The file at a glance

```
.SLDPRT
├── container ─────────────────────────────── 1-container.md
│   ├── modern (2015+): ZIP-like stream headers, rotated names, raw DEFLATE, CRC-32
│   ├── 2011: OLE2 compound document, framed zlib streams
│   └── before 2011: OLE2, PKWARE DCL "implode" streams ─ 5-pre-2011.md
│
├── DisplayLists ──────────────────────────── 2-display-mesh.md
│   │   the mesh SolidWorks draws, one record per B-rep face
│   ├── strip lengths, positions, normals             float32, metres
│   ├── Block1: one ID per strip edge (0 inside the face, else the Parasolid edge node_id)
│   ├── Block2, Block3                                 lengths / always zero
│   ├── bounding record: analytic box and sphere       float64
│   └── surface record: face node_id, surface tag, parameters, edge table   (modern only)
│
├── Config-N-Partition ────────────────────── 3-parasolid-body.md
│   │   framed zlib sections: (partition) then (deltas); N = the configuration
│   │   (imported bodies: Config-N-FeatureBodies/LocalBodies)
│   └── Parasolid XT neutral binary, schema 13006
│       WORLD → BODY → REGION/SHELL → FACE → LOOP → FIN → EDGE / VERTEX
│       surfaces: plane, cylinder, cone, sphere, torus, B-spline, swept, blend
│       curves:   line, circle, ellipse, B-spline, intersection, trimmed, SP-curve
│
└── everything else: previews, feature tree, configurations, custom properties
    (stream names in 1-container.md; the feature tree is being worked on, see open questions)
```

## Two ways to get the geometry

A part may have both a saved DisplayList mesh and a native body. They serve different outputs.
Check the requested configuration and currency before using a saved mesh. Use the native path
separately when the saved mesh is stale, missing or unusable. Neither the saved mesh nor an STL
export establishes exact native geometry.

| | display mesh | Parasolid body |
|---|---|---|
| stream | DisplayLists | selected native Partition and applicable LocalBodies |
| what you get | triangles, normals, boundary edges, surface type | stored surfaces, curves, topology record links |
| curved faces | facets, with boundary points on chords | literal analytic or spline carriers and finite trims, where verified |
| good for | saved-mesh extraction, viewing | native geometry and optional tessellation where supported |
| SolidWorks 2011 | mesh and bounding boxes, no surface record | native body where present and read |
| before 2011 | mesh and bounding boxes | native body where present and read |
| link | face and edge IDs can join the two paths in a verified configuration | check owner, ID and saved scope |

The mesh got decoded first. It had no spec anywhere, and the partition looked like random bytes.
It turned out to be compressed, not encrypted. [History](../research/history.md) has the whole
story, including what we got wrong on the way.

## How to read these pages

- Offsets are in bytes. Integers and floats are little-endian in the container and DisplayLists,
  big-endian in Parasolid binary (except one Parasolid 9 file, see page 5).
- Every number comes from the test corpus and can be reproduced. Each one links to the experiment
  that produced it in the [research dump][dump], or is re-checked by the converter's test suite.
- The early corpus has 73 files: 25 SolidWorks 2011 and 24 SolidWorks 2022 control models with
  reference exports and face logs, plus 24 real parts. Later experiments state which separate
  Original, Net or public fixture sets they examined.
- The [current native-only inventory](3-parasolid-body.md) separates complete solid and sheet
  certificates from individual fields, curves and faces. Literal stored points and carriers can
  disagree. Do not treat the source checks as an exact converter-output test or a claim about
  every file SolidWorks has written.

[dump]: https://github.com/blussyya/sldprt-research-dump/tree/main/knowledge/evidence
