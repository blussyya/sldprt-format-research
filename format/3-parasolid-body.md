# 3. The Parasolid body

SolidWorks stores native geometry in Parasolid transmits. These carry analytic surfaces,
B-spline control points and knots, and face–loop–edge–vertex topology. For numbered
configurations, start with the ordinary `Config-N-Partition` and its checked history.
Older parts can store a transmit under another name, and some parts have no recognized
current native body. Reading the stored coordinates preserves the source bits; it does
not prove that every saved trim closes exactly on its carrier.

The transmit format itself is documented by its owner, in the *Parasolid XT Format Reference*
(UGS, October 2006). In its own words, it's written for people building translators to and from
the format. The SolidWorks packaging around it isn't documented anywhere, and that part was worked
out here.

The reference readers are [`partition.js`][partition.js] (streams, sections, picking the body),
[`xt.js`][xt.js] (the transmit format, which also reads standalone `.x_t` and `.x_b` files) and
[`topology.js`][topology.js] (graph checks).

## Partition streams

### Section frame

Every stream that carries a partition is a chain of sections:

```
u32le size                          bytes after this word
16-byte GUID 231dd571-da81-48a2-a858-98b21b89ef99
chunks, each:
  u32le inflated length
  u32le compressed length
  zlib member                       compressed bytes
8 zero bytes
```

The body is the chunks' output joined. Most sections have one chunk, so size = compressed + 32.
A body over 1 MiB comes as a 1 MiB chunk and then either 4 KiB chunks or one remainder: 1,142,601
bytes in 24 chunks, 1,863,177 bytes in 2 ([EXP-084][exp084]). In LocalBodies, 287 of the 289
sections are one chunk. The other two are `60f84235` (48 chunks) and `a4ecc6f5` (205). All 253
chunks in those two inflate to their declared length and meet the eight zero bytes, which makes
540 validated chunks in all ([EXP-091][exp091]).

| stream | sections | chains exactly to the end of the stream |
|---|---|---|
| `Config-N-Partition` | `TRANSMIT FILE (partition)`, then `TRANSMIT FILE (deltas)` | 70 of 70 |
| `Config-N-GhostPartition` | one `(partition)` | 65 of 65 |
| `Config-N-FeatureBodies/LocalBodies` | a count, then named entries of one or more plain `TRANSMIT FILE` sections ([below](#localbodies-entries)) | 41 of 41 end exactly after the last entry |
| `Config-N-ResolvedFeatures` | plain one-face PLANE bodies, 36 sections in 14 files ([below](#resolvedfeatures-one-face-bodies)) | |

All 242 sections end in eight zero bytes ([EXP-074][exp074]). The same GUID-and-lengths frame,
without the size word, wraps the 2011 `DisplayLists__ZLB` stream
([page 1](1-container.md#the-compressed-stream-frame)).

### Which body is the part

**First, which configuration.** A part keeps a `Config-N-Partition` for every configuration that
was rebuilt, and they can be quite different: one online part has configurations 0 to 3 with 378,
318, 777 and 13 faces, and its mesh shows 13. The one to read is the one active at save time.
`Header2` can exactly copy that configuration's `Contents/Config-N-ModelHeader`.
The feature-log prefix can also agree when the full streams differ.
Compare whole Header2 and ModelHeader bytes where both exist.
Similarity alone is not a tie-breaker. On two early online parts one header
match was exact and none of the others was (see [EXP-084][exp084]).

Earlier tests used the saved mesh to choose a configuration when ModelHeader
was absent. The counted active row in CMgrHdr2 can supply native evidence
without those streams. Check it with CMgr and the save stamp at ModelStamps
+4, and compare Header2 with ModelHeader when both exist. Keep conflicting
evidence unresolved. Do not substitute a CMgr atom
graph for active membership. [EXP-1564](https://github.com/blussyya/sldprt-research-dump/blob/51367ab734dfcdd977a41e01d45d446ca58c373f/knowledge/evidence/EXP1564.md)
finds ten all-short tables that match the same
configuration's current-plus-earlier native atom
set. None matches the current set alone, and five
also tie all readable siblings. A [checked Header2
extent](https://github.com/blussyya/sldprt-research-dump/blob/a26a5745e648721e4f32417cf1c9b2b36d7faf44/knowledge/evidence/EXP1580.md) can corroborate the config when
its boundary words agree with the same-numbered
native head and reject a different sibling. Nearly
equal sibling bounds can still tie, so the extent
does not replace the active row.

The [tied stamp census](https://github.com/blussyya/sldprt-research-dump/blob/48befaeef10eda4119c69afd3d31aceb9faba8c7/knowledge/evidence/scripts/EXP1916/EXP1916.md)
finds 21 same-file groups across 14 files. Only
four groups have more than one ordinary source.
Five of the nine tested source pairs differ in
saved native point or radius fingerprints despite
matching node counts. Two inactive code-6000 pairs
have byte-identical first transmits and differing
later delta bytes. [EXP-1918](https://github.com/blussyya/sldprt-research-dump/blob/48befaeef10eda4119c69afd3d31aceb9faba8c7/knowledge/evidence/scripts/EXP1918/EXP1918.md)
places all 13 changed bytes in the fourth stage
header word. All seven paired replay steps give identical
typed states within their own pairs, without making the raw history equal.

[EXP-1967](https://github.com/blussyya/sldprt-research-dump/blob/3181e5bf51ef3a9394cfe35e0ad3d0000ff53104/knowledge/evidence/scripts/EXP1967/EXP1967.md)
checks 556 unresolved LocalBodies BODY links.
Where the ordinary first Partition is readable
and unique, looking up the same numbers finds
no BODY. Keep transport indices local to
their transmit.
The valid reciprocal WORLD rosters in the separate
Net cohort do not resolve those missing targets.

[EXP-1942](https://github.com/blussyya/sldprt-research-dump/blob/75885c870bfbf72ded193bf4e5488f351d0889eb/knowledge/evidence/scripts/EXP1942/EXP1942.md)
applies the already verified short active header
to the narrow Net metadata screen. It passes
999 of 1,000 files, including the same ten
code-3800 cases documented earlier. One of those
heads is bodyless. The unique active flag in the
remaining file is not an independently unique
stamp; keep the different checks separate.

[EXP-1953](https://github.com/blussyya/sldprt-research-dump/blob/a459625997db18a354f23a8eb20997750540e459/knowledge/evidence/scripts/EXP1953/EXP1953.md)
corroborates Config 3 in that last file through the
40 typed feature logs in its `Config-3` archive.
The first 2,804 bytes of `Header2` match the
embedded header after accounting for its 84 local
class references. No separate ModelHeader exists.
Other files have identical log copies in multiple
embedded headers, so log equality does not select
the active number by itself. This Config 3 body
still has a strictly inconsistent literal LINE endpoint.

For the earlier mesh comparison, keep native configurations whose face counts
match DisplayLists. Then compare the box (vertices and edge extremes) with
the union of the display's [per-face boxes](2-display-mesh.md#bounding-record-132-bytes)
within 1e-8 m. This tests agreement with a saved mesh, which may be stale.

Blind-checked on the six multi-configuration online parts without ModelHeader
([EXP-094][exp094], [EXP-097][exp097]). It leaves one geometry in each. The nearest rejected
configuration is 5.0 mm off in `118a3cb0`, 0.10 mm in `289756ce`, 0.75 mm in `629adcec` and 10 mm
in `70477058`. `516a7dc5` and `afc71d14` have no rejected configuration, because every one ties:

| part | configurations | rule keeps | lowest N |
|---|---|---|---|
| `118a3cb0` | 25 | 268 | 0, box 56.0 mm off |
| `289756ce` | 2 | 21 | 1, box 0.10 mm off |
| `629adcec`, `70477058` | 6, 7 | 0, 1, 4 | 0, inside the set |
| `516a7dc5`, `afc71d14` | 2, 2 | 0, 1 | 0, inside the set |

Configurations tied in one part export identical STEP, so the shape is settled even where the
configuration number isn't. The two parts with a ModelHeader work as controls: the rule picks the
configuration their header names ([EXP-097][exp097]). In `03afebf4` the other configuration has the
same 7 faces and only the box rules it out, by 1.3 mm. In `c613782b` configuration 2 matches all 13
display boxes but has 777 faces, so the face count rules it out.

The ninth multi-configuration part is `300f9732`, an OLE2 container (SW2014) with no ModelHeader
and 2 configurations. Neither matches the display's 92 faces and box; see the limits below
([EXP-098][exp098]).

A second witness, from one blind check ([EXP-098][exp098]): the mesh volume against each
configuration's B-rep volume. In `118a3cb0`, configuration 268 is 0.04% off and the next best 1.1%.
In `289756ce`, configuration 21 is 0.09% off and configuration 1 is 1.5%. The configurations
outside the ties are 36% to 440% off.

Limits:

- It shows a fit, not that the configuration was the active one. None of the parts has ground
  truth ([EXP-098][exp098], blind-checked).
- The match for 268 depends on four single-vertex loops on cone faces. Without them the union is
  about 2 mm off ([EXP-097][exp097]).
- The box test misses right answers. On 183 single-configuration parts, 31 (17%) fail the 1e-8 m
  bar; three more parts hit the 180 s limit and aren't counted. The 31 overlap in these causes: 29
  have the B-rep box inside the display box (sphere, torus and loft faces bulge past their edges, and
  the box looks only at edges and vertices), 19 have tolerant vertices or edges, and 7 are under
  1 µm. Two have the B-rep outside the display: `636b653d` by 2.794 mm and `f0b9a118` by 0.26 mm.
  Why isn't known. A stale display mesh is a guess. `eefa906d` is the largest miss, with the B-rep
  0.325 m inside. In a multi-configuration part a miss falls back to the lowest N.
- The OLE2 part `300f9732` matches no configuration: the best one is 2.5e-8 m short of the display
  on +z. The display is off, not the B-rep. The B-rep has four tolerant vertices (tolerance
  1e-8 m) at y = 0.061 m and 0.215 m, and the display faces there are padded by 5e-8 m in x and y
  and 2.5e-8 m in z. Why the padding is 5e-8 m for a 1e-8 m tolerance is not checked. Configuration
  1 has 46 faces against the display's 92, so the rule falls back to configuration 0, the only one
  with the display's face count.
- Face count and box don't pin the shape. Six synthetic cubes (a fillet, a chamfer, 3, 4 and 5 mm
  holes, and a moved hole) all pass against the 5 mm cube's display with 7 faces and gaps under
  1.7e-18 m, yet their STEP differs. No corpus part has a tie like this.
- Ties are broken by the mesh: each display face is matched to a B-rep face of its own, and the
  configuration whose worst vertex distance, then worst normal angle, is smallest wins. A blind
  check ([EXP-102][exp102]) found it right in 296 of 306 ordered runs. It failed on a plain cube
  with a split line, whose display fits a filleted cube's planes exactly, until the one-to-one
  matching was added (`dev` 705b69b). A second blind check upheld that fix: no wrong pick
  between different shapes in the SW2011 set or the corpus ([EXP-106][exp106]).
  Uniform noise of 1e-8 m on the display flips a chamfer to a fillet on 1 of 5 seeds.

**Then, which bodies.** The bodies are the first section of that `Config-N-Partition` plus the
ones in `Config-N-FeatureBodies/LocalBodies`: imported bodies, one per section, with other data
between the sections. An online part with an empty partition has 8 LocalBodies of 70, 201, 219,
31, 22, 444, 117 and 13 faces, and its mesh has 1,117.

Not every body there is in the finished part. Each one carries an INT attribute
`BODY_IN_LIGHTWEIGHT_PERM`, and SolidWorks sets it to 0 on a body that isn't: an imported body a
later feature used up, or a surface body kept for reference. In one part, a LocalBody flagged 0
shares 128 of its 130 vertices with the partition's solid, which was built from it. Leaving out
the bodies flagged 0 gives the mesh's face count on 187 of 188 parts with a mesh
([EXP-084][exp084]). Bodies without the attribute count as in.

Each LocalBodies section was cut out of a bigger model, so its BODY `next`/`previous` and
ATTRIB_DEF `next` pointers lead nowhere (13 or 14 per section). That's expected. Each section
also numbers its node_ids from 1, so a reader that puts them together has to renumber.

The same goes for bodies inside one partition: node_ids are unique within a body, not within the
stream. One online part's solid and its four reference sheets each have an EDGE with node_id 7, and
keying edges by node_id gave the solid a sheet's line ([EXP-085][exp085]).

Do not use the first partition packet as an exact geometry fingerprint. In the five repeated-packet groups in the original corpus, the packet had no faces and the assembled bodies differed. Ten files with saved display faces agreed with the assembled native face counts and ID multisets. See [EXP-388](https://github.com/blussyya/sldprt-research-dump/blob/8e430a49d9294060cca1dfad538bd50459ee8a6b/knowledge/evidence/2026-12-17_v0.5-EXP388.md).

An exact comparison needs the active edge and vertex data, including trim controls. One code-9000 pair had identical built face and body descriptors, but 99 vertex coordinates and 132 trim control coordinates differed. Its different saved triangles do not establish different tessellation of an identical native body. See [EXP-389](https://github.com/blussyya/sldprt-research-dump/blob/8e430a49d9294060cca1dfad538bd50459ee8a6b/knowledge/evidence/2026-12-17_v0.5-EXP389.md).


#### Native-only membership controls

The [native-only comparison](https://github.com/blussyya/sldprt-research-dump/blob/5d3e27b0ba0698faa921351fd892289d742ef0b7/knowledge/evidence/2026-12-20_v0.5-EXP1448.md)
finds face-bearing graphs in 215 of 217 original parts and 999 of 1,000
independent parts. Thirty-four original parts have faces only in
LocalBodies. Requiring an explicit membership value of one would drop
2,775 faces in eight originals; ignoring a value of zero would add
2,442 faces in six. A missing field does not say that a body is excluded.

Using the lowest native configuration changes face counts in three
checked parts. Two more have the same face counts but disjoint vertex
sets at 1 nm. The tests select and compare native graphs, not their
exported triangles.

In [36 bodyless ordinary heads](https://github.com/blussyya/sldprt-research-dump/blob/fac1d6cc0b7ad9f4bdd692b1b379d190bec00a1a/knowledge/evidence/scripts/EXP2048/EXP2048.md),
the first native WORLD has a literal null BODY root.
All 311 checked stages of their ordinary histories
stay bodyless. Thirty-four scopes have a separate
same-numbered LocalBodies source. Check its stored
membership and archived source independently;
neither the empty head nor a complete local topology
certifies a selected finite solid.

#### Header2 copy differences

A second counted Unicode CString starts two bytes past the
file-definition string in the 40 checked original code-15000
pairs. Removing that counted string makes the two complete
header streams equal. This is a structural copy difference;
the string's role is unverified. A typed feature-log match also
corroborates single-copy selections, but ties competing headers
in three controls. Do not use the log to break those ties.
See [EXP-1464](https://github.com/blussyya/sldprt-research-dump/blob/391adbbf2f217f02fca1afd81b69fc9bd934872f/knowledge/evidence/2026-12-20_v0.5-EXP1464.md).

#### Portable header stamps

Two u32le words in the checked headers match ModelStamps +8
and +0, in that order and 12 bytes apart. Their position after
the counted file-definition string varies. One independent file
has the same pair in its active and sibling configurations.
The copies corroborate saved metadata, not the active choice.
See [EXP-1468](https://github.com/blussyya/sldprt-research-dump/blob/d1fedb41b6366cfe24ba02150f2a9bdf40436cad/knowledge/evidence/2026-12-20_v0.5-EXP1468.md)
and the [atlas binding](https://github.com/blussyya/sldprt-research-dump/blob/5d2f592f7e7ff9ce63358a9ce74c194e9d84562e/knowledge/evidence/2026-12-20_v0.5-EXP1469.md).


[EXP-1702](https://github.com/blussyya/sldprt-research-dump/blob/f37b14c115f26a90119967eb1e260c0d91155a78/knowledge/evidence/scripts/EXP1702/EXP1702.md) checks
the complete 12-byte stream. Its middle u32le word matches
the independently selected CMgrHdr2 row in 210 Original
and 990 Net files. Three of those stamps also match sibling
rows. Ten Net headers cannot supply the independent scope
under the checked parser. Preserve the middle word as
corroboration, not a selection rule.

Ten formerly withheld Net files use a shorter
[code-3800 header](https://github.com/blussyya/sldprt-research-dump/blob/b80b989c3de47d6b09c120b04d532ba2baa4a9e7/knowledge/evidence/scripts/EXP1813/EXP1813.md). Read the
single CMgrHdr2 row through its last counted
field; this layout stores neither the later
four-byte row tail nor the four-byte footer.
The literal active flag, separate CMgr roster
and sole ordinary native configuration agree on
ID 0 without consulting ModelStamps. Its middle
word separately agrees in all ten. This check
has no code-3800 configuration with siblings.
[EXP-1907](https://github.com/blussyya/sldprt-research-dump/blob/bf683bfa75b6f212ba86df838b932e72f96d8ad4/knowledge/evidence/scripts/EXP1907/EXP1907.md)
rereads their typed ordinary primary transmits:
nine hold one rooted BODY, and one has an empty
native head. The latter does not prove the part
has no other saved state.

[EXP-1912](https://github.com/blussyya/sldprt-research-dump/blob/bad69ac3a37101fa38e2752d39a90f05c8f5e525/knowledge/evidence/scripts/EXP1912/EXP1912.md)
checks part `fcc559b2` in its two individually
numbered configurations. They share a stamp
and the same typed native counts. A rim
radius changes at FACE 61 while its cylinder
radius stays the same. The exact finite-band
check passes in Config 0 and refuses Config 1.
Do not use a stamp or native count as a
geometry comparison or cache key.

One [early property-only scope check](https://github.com/blussyya/sldprt-research-dump/blob/466ef22deaea41b9db0c98c243f214a1dfa9946e/knowledge/evidence/scripts/EXP2062/EXP2062.md)
finds 56 extra numbered property streams, all exact
copies of Config 6's properties. Only Config 6 has an
ordinary numbered configuration and its own native
Partition. The presence of a Properties stream is not
evidence of a separately readable native body. The
independent Net controls have no such sibling scopes.

[EXP-2086](https://github.com/blussyya/sldprt-research-dump/blob/11c43bf4acb85eb1e40c7ec21573a603388d42dc/knowledge/evidence/scripts/EXP2086/EXP2086.md)
finds the shared Header2 inside 49 Original
numbered configuration archives and 606 Net
archives. Its parsed prefix agrees after adding
two only to the typed short class references.
Two Original files match both numbered siblings;
only Config 1 carries the independent active
flag in either. A parsed embedded copy alone
cannot choose the active configuration.

#### Early feature names and native ownership

[EXP-2044](https://github.com/blussyya/sldprt-research-dump/blob/9be4ee2166552db2966f16fec3f7cca956167e16/knowledge/evidence/scripts/EXP2044/EXP2044.md)
matches the old Config-N node name and ID to the
separate Header2 log. In one code-3400 Original and
ten independent Net parts, the named feature and its
created second also match typed owned FACE names.
Use the five-word shape only where the saved type and
fields agree. The code-1950 source uses a two-word
FACE name and does not supply this stamp join.
Provenance does not certify a closed boundary.

In `4df87793`, the [native result owner](https://github.com/blussyya/sldprt-research-dump/blob/11c43bf4acb85eb1e40c7ec21573a603388d42dc/knowledge/evidence/scripts/EXP2087/EXP2087.md)
matches the typed Config-0 base feature and
Header2 creation log in all four FACE names.
There is still no independent active flag or
stamp. [Its archived carrier check](https://github.com/blussyya/sldprt-research-dump/blob/11c43bf4acb85eb1e40c7ec21573a603388d42dc/knowledge/evidence/scripts/EXP2088/EXP2088.md)
finds a whole circle off its own cap plane and
no shared open sphere arc under either tested
frame interpretation. Do not promote that local
solid from the header and feature joins.

#### Authority for LocalBodies-only configurations

A LocalBodies graph can be complete even when evidence for the
selected configuration is weak. The strongest checked selection
joins the singleton active flag, exact Header2 copy, model stamp and
CMgr first configuration with its roster. Three checked files have
only a Header2 match; one has a single native configuration and an
agreeing CMgr first ID. Keep these fallback reasons separate. Two
wrong-configuration controls have the same atom, modifier, type and
face count as the active head, with no shared vertices at 1 nm.

The owner check uses the local section ordinal and body pointer to
match the archived import feature to the body's modifying feature.
It identified all 16 unmarked solids in the scoped LocalBodies-only
group. It does not select the active configuration.
See [EXP-1455](https://github.com/blussyya/sldprt-research-dump/blob/17a39981e85d388ceb457f5961bfe13f913b232e/knowledge/evidence/2026-12-20_v0.5-EXP1455.md).

[EXP-1842](https://github.com/blussyya/sldprt-research-dump/blob/71c08279a8d1e172e277698529bb5325a5b9843e/knowledge/evidence/scripts/EXP1842/EXP1842.md) binds five explicit member-one BODY atoms to
unique checked archive frames where the ordinary primary source
had no faces. None of the atoms recurs in the 46 checked ordinary
delta states. In [EXP-1843](https://github.com/blussyya/sldprt-research-dump/blob/5a94dc41351bb6d4d3ee73930c654b09fb0d4ece/knowledge/evidence/scripts/EXP1843/EXP1843.md), two solid BODYs pass closed
incidence and one sheet passes open incidence, including all
owned vertex links. The two solid rosters require both
`REGION.shell` heads, not just `BODY.shell`. The other two
sheets fail the vertex-link test.

None of the three topology passes supplies an unchanged exact
boundary. The two endpoints of one saved LINE already exclude
the sheet ([EXP-1846](https://github.com/blussyya/sldprt-research-dump/blob/0a479f84413aa95034d4d00a94238e4a44f79695/knowledge/evidence/scripts/EXP1846/EXP1846.md)).
All 50 owned endpoints of the 25 direct LINEs miss their carriers
in `a4ecc6f5` ([EXP-1847](https://github.com/blussyya/sldprt-research-dump/blob/0a479f84413aa95034d4d00a94238e4a44f79695/knowledge/evidence/scripts/EXP1847/EXP1847.md)). In `c292e7e2`, 458 of 529
owned faces have a stored endpoint off their checked carrier
([EXP-1848](https://github.com/blussyya/sldprt-research-dump/blob/0a479f84413aa95034d4d00a94238e4a44f79695/knowledge/evidence/scripts/EXP1848/EXP1848.md)). Keep archive membership, complete incidence
and an exact finite shape as separate checks.

The [Multi-CAD membership controls](https://github.com/blussyya/sldprt-research-dump/blob/c8c22dac8474a0c8f24f88ba8dfaeedf8c70e372/knowledge/evidence/scripts/EXP2056/EXP2056.md)
identify the result owner for all 16 unmarked local
solids. Two same-class results store member 1.
Separate member-0 solids share the same native
BODY state and type words. An import owner or a
known selected configuration does not supply
the absent membership value.

#### Counted feature logs

[EXP-1601](https://github.com/blussyya/sldprt-research-dump/blob/9ebad99919cb4c70ff7470fa645b1f6283627c7b/knowledge/evidence/EXP1601.md) checks a separate
metadata fallback. In independent `48e3b554`,
all four embedded configuration logs match
the standalone Header2 log, even though their
native heads include 98, 139 and 209 faces
and different exact vertex sets. A unique
match in `300f9732` only corroborates its
existing active flag. Do not choose a source
configuration by log equality.

#### Typed model and body membership

[EXP-1619](https://github.com/blussyya/sldprt-research-dump/blob/fe3df28d8c7d01661b5d47f6f1a4fb0dc537f3e2/knowledge/evidence/2026-12-20_v0.5-EXP1619.md)
follows the marked Features configuration to the same numeric
model and its owning PART file. The link independently agrees
with 1,146 checked choices, including all 20 multi-native parts.
It does not replace a missing or contradictory native selector.

In one code-17000 part, the declared model count includes the
local configuration model but excludes a separate PART model
reached by a MirrorStock feature. Both models carry local
number 0 in their own documents. [EXP-1654](https://github.com/blussyya/sldprt-research-dump/blob/b7a881a8deac16f5d3e267adfe8b5be36275c0fa/knowledge/evidence/scripts/EXP1654/EXP1654.md)
verifies the separate typed references and corroborates the
already selected local Config-0. A matching numeric value
alone cannot promote an external model.

Check the typed `BODY_IN_LIGHTWEIGHT_PERM` member
separately from the LocalBodies wrapper.
[EXP-1623](https://github.com/blussyya/sldprt-research-dump/blob/7b9543ea5ce87af1a74ee3e7305ca3cd17b7109f/knowledge/evidence/2026-12-20_v0.5-EXP1623.md)
matches one 84-face sheet across two configurations with the
same stored geometry. One admits it; the other explicitly
excludes it. Ignoring that configuration's excluded bodies
would raise the native face count from 544 to 632.
Unmarked bodies are distinct from explicit zero.

In the checked component property rows, read the native
body atom and `FACE.node_id` at eight and four bytes
before the next counted row. Match both in the same
numeric configuration, including the complete LocalBodies
sections. The face node ID is not a transmit pointer.
[EXP-1645](https://github.com/blussyya/sldprt-research-dump/blob/30d545934d7d22b1a8c9238a0650310787624285/knowledge/evidence/scripts/EXP1645/EXP1645.md) verifies
both fields and rejects shifted alternatives. The earlier
naming link can name a different FACE on the same BODY.
A matching sibling payload does not select it as current.

A four-row ResolvedFeatures release list stores a native
`ATOM_ID_2001` at +11 in each row. Match the body in the
same numeric configuration and check the saved history.
[EXP-1651](https://github.com/blussyya/sldprt-research-dump/blob/5d5aa660c9d91c32a719c60553a722d89575b45f/knowledge/evidence/scripts/EXP1651/EXP1651.md) finds the atom
in all 14 checked histories but in only four current
body sets. This field does not select the active body
or name one exact historical stage.

The shorter 112-byte and later 136/144-byte topology
backups also carry the atom at +11. [EXP-1655](https://github.com/blussyya/sldprt-research-dump/blob/8582a3b3ecec3515b8acdeaafe3f5fb376cb2fa5/knowledge/evidence/scripts/EXP1655/EXP1655.md)
requires a nearby name to join to the same body in checked
ordinary history. Sixteen Original backups only find their
atom in other configurations, which retain different face
counts. Leave those joins unresolved.

[EXP-1656](https://github.com/blussyya/sldprt-research-dump/blob/6e05bf14e920f1d0cf2048045bfd1aa85b224511/knowledge/evidence/scripts/EXP1656/EXP1656.md)
also checks the release list's changing u16 at 64 bytes
before each row end. Reverse the four rows to follow the
earlier wrappers. Each increment counts one wrapper and
two slots per short name. The checked literal name adds
its two slots and one class slot. This gives relative
object-table positions, not native edge IDs.

[EXP-1657](https://github.com/blussyya/sldprt-research-dump/blob/6e05bf14e920f1d0cf2048045bfd1aa85b224511/knowledge/evidence/scripts/EXP1657/EXP1657.md)
verifies another saved fillet radius form in ResolvedFeatures:
read the f64 ten bytes before the checked component's
inner tag and a zero u32 four bytes earlier. Compare the
containing feature's newly named face in the same ordinary
native history, with the same BODY atom before the edit.
The scalar agrees exactly in 221 Original and 31 independent
Net rows. The zero field and nearby short tag have no
assigned meaning, and the radius alone cannot select a face.

[EXP-1908](https://github.com/blussyya/sldprt-research-dump/blob/96e4f16ce9f2945e6829da9f15ec988f5d69d42e/knowledge/evidence/scripts/EXP1908/EXP1908.md)
reproduces paired centre and diagonal copies in three
code-13000 feature records. Both tuples equal a
separately typed literal box in the same stream.
None of the tested native states supplies that box.
The copy relation names 192 extracted bytes, not a
BODY owner or a current shape.

[EXP-1640](https://github.com/blussyya/sldprt-research-dump/blob/f7061567906186300e0d916f9de43e437e82c4bb/knowledge/evidence/scripts/EXP1640/EXP1640.md)
refuses interpreting the word immediately before the
checked ModelHeader bounds as a body count. It is 1
even in an empty head and a head with 114 retained bodies.

#### Empty native heads and missing sources

A verified empty head is distinct from a file with no recognized
native stream. Check the same configuration's LocalBodies before
returning an empty-face result. An empty face-bearing head can
coexist with embedded feature wires; those do not form a finished
solid. Save code alone does not establish that a legacy body can
or cannot be read.
[EXP-1894](https://github.com/blussyya/sldprt-research-dump/blob/45c79d283e1cf6e187949bbb1e82ff4b6f5a1e2c/knowledge/evidence/scripts/EXP1894/EXP1894.md)
shows that two legacy transmits can retain every direct
geometry link despite seven unresolved roster links.
[EXP-1898](https://github.com/blussyya/sldprt-research-dump/blob/81b10e8ff3f2161ef9e05ee5952bc261fc745329/knowledge/evidence/scripts/EXP1898/EXP1898.md)
proves one exact planar disk in the code-1950 archive.
Its only boundary is an owned full circle with two
literal null vertex slots. [EXP-1905](https://github.com/blussyya/sldprt-research-dump/blob/d6298c8670cb5b1ca19485d449ec1a6694ecc553/knowledge/evidence/scripts/EXP1905/EXP1905.md)
separately proves the neighboring cylinder band.
Both of its full rims are exactly coaxial and have
the saved cylinder radius. The opposite planar
face has a coplanar full rim and a 60-segment loop
strictly off its own literal plane
([EXP-1909](https://github.com/blussyya/sldprt-research-dump/blob/d34d21ccc2d2c944579f37c58b662148079ba2e9/knowledge/evidence/scripts/EXP1909/EXP1909.md)).
[EXP-1911](https://github.com/blussyya/sldprt-research-dump/blob/bf683bfa75b6f212ba86df838b932e72f96d8ad4/knowledge/evidence/scripts/EXP1911/EXP1911.md)
excludes coplanarity even with in-cell variation
of the tested point and plane words. Keep the
verified disk and band separate from the refused
planar face. The code-1500 envelope remains
unrecognized, not a verified empty shape.

See [EXP-1458](https://github.com/blussyya/sldprt-research-dump/blob/c428a5a5f6582983570945237e8b5582906dd4ab/knowledge/evidence/2026-12-20_v0.5-EXP1458.md).

The empty selected head in `06b5063b` still encloses two
separately framed archived wire curves in ResolvedFeatures.
[EXP-1664](https://github.com/blussyya/sldprt-research-dump/blob/ecd815eeb1c25999220a507dbdec4defc39bc873/knowledge/evidence/scripts/EXP1664/EXP1664.md)
verifies their full open Bézier domains and bit-exact
endpoint incidence. Their unresolved document links do
not enter those local curve checks. Keep the curve
records separate from current selected geometry.

[EXP-1665](https://github.com/blussyya/sldprt-research-dump/blob/9cd5c6f82e37bc7fd5243943e06c7606a9fa8c57/knowledge/evidence/scripts/EXP1665/EXP1665.md) and
[EXP-1666](https://github.com/blussyya/sldprt-research-dump/blob/9cd5c6f82e37bc7fd5243943e06c7606a9fa8c57/knowledge/evidence/scripts/EXP1666/EXP1666.md)
verify finite cuts in 17 archived wires: eleven clamped B-curves
and six LINEs. Two marked CIRCLE cuts establish a seam but no
turn count. A periodic B-curve agrees in position at its seam
while the saved tangent directions differ. A mixed chain has
nonzero saved endpoint distances despite reciprocal local
topology. Only three archive frames have a checked literal
helix owner, and those links do not select a current body
([EXP-1668](https://github.com/blussyya/sldprt-research-dump/blob/899779a6910c166720f91394e7dbd2d574ae8714/knowledge/evidence/scripts/EXP1668/EXP1668.md)).

#### Field ranges inside expanded frames

The archive map separates the logical stream envelope from the
fields in the decompressed native transmit. Inside a complete
transmit, apply its edited XT schema before interpreting field
offsets. Keep numeric words and null sentinels unchanged even
when a finite-geometry check fails.

[EXP-1669](https://github.com/blussyya/sldprt-research-dump/blob/dce6cb1e176d9bc0b81592bd8e64d22e4065e527/knowledge/evidence/scripts/EXP1669/EXP1669.md)
assigns 7,427,121 previously coarse expanded bytes to named
geometry, trim and precision fields in Original ResolvedFeatures.
The independent Net replay checks fields in 1,566 complete
frames. [EXP-1670](https://github.com/blussyya/sldprt-research-dump/blob/dce6cb1e176d9bc0b81592bd8e64d22e4065e527/knowledge/evidence/scripts/EXP1670/EXP1670.md)
can also generate a 6,030,638-byte typed geometry overlay for
289 ordinary LocalBodies frames. The latter is reproduced
on demand and is not counted in the static atlas. Neither
map changes the outside-byte count or verifies new active
closed bodies.

[EXP-1671](https://github.com/blussyya/sldprt-research-dump/blob/429e43dbeff05ab75f29f62d43cdbc44b7e4ce20/knowledge/evidence/scripts/EXP1671/EXP1671.md)
checks fields in ten other ordinary expanded native
frames, including the code-1950 implode and code-629 bare
transmits. [EXP-1674](https://github.com/blussyya/sldprt-research-dump/blob/e65d09b9bb114df4cf6fdf18a30d33a80bc0a56f/knowledge/evidence/scripts/EXP1674/EXP1674.md)
maps local reciprocal topology in the archived frames.
Check the complete list, ring or pair: an individual binary
pointer can repeat at a displaced read. Local reciprocity
does not identify the active body or certify trim closure.

[EXP-1681](https://github.com/blussyya/sldprt-research-dump/blob/e8c260767fe8c621b162b4ba6f27e5421b0322a7/knowledge/evidence/scripts/EXP1681/EXP1681.md)
also generates a reproducible 1,235,126-byte LocalBodies
topology index. Its 209 null direct SHELL owners coexist
with a verified indirect route through REGION to BODY.
Preserve the explicit null separately from that route.
The index is optional, like the LocalBodies geometry map.
[EXP-1683](https://github.com/blussyya/sldprt-research-dump/blob/e8c260767fe8c621b162b4ba6f27e5421b0322a7/knowledge/evidence/scripts/EXP1683/EXP1683.md) adds the matching archived
BODY member chains and front and back SHELL face links.

The binary syntax indexes in [EXP-1685](https://github.com/blussyya/sldprt-research-dump/blob/a110a9ec66733f6cb680f5448a671e0e1acb87c6/knowledge/evidence/scripts/EXP1685/EXP1685.md)
and [EXP-1686](https://github.com/blussyya/sldprt-research-dump/blob/78c42c89c40333def31ed9855d92e77876219ea7/knowledge/evidence/scripts/EXP1686/EXP1686.md)
derive each native record's end from its stored header,
schema edits and field widths. They also check each final
terminator. A width-checked payload can still have an
unknown meaning; the on-demand syntax maps preserve more
specific field labels from earlier checks.

For named attributes, resolve the literal definition and
owner before interpreting the stored array.
[EXP-1684](https://github.com/blussyya/sldprt-research-dump/blob/7cfebeeab4f15424b445aab20f9160902516e404/knowledge/evidence/scripts/EXP1684/EXP1684.md)
finds archived links with the same owner and name but
different payloads. Keep both links. The
[EXP-1687](https://github.com/blussyya/sldprt-research-dump/blob/6c32a8b394c26a89190edb2109e98edae08bd353/knowledge/evidence/scripts/EXP1687/EXP1687.md) LocalBodies index also
distinguishes a literal null value pointer, a missing
attribute and an actual zero scalar. None is a default
body-selection rule.

[EXP-1693](https://github.com/blussyya/sldprt-research-dump/blob/6759b2f02177d356c697697c40e23a035e13635c/knowledge/evidence/scripts/EXP1693/EXP1693.md)
checks that seven optional indexes are disjoint in
289 ordinary LocalBodies frames. They leave 5,702,877
coarse bytes, all within declared native payload
([EXP-1688](https://github.com/blussyya/sldprt-research-dump/blob/487e54583fff1172b12e1637449813a785785bde/knowledge/evidence/scripts/EXP1688/EXP1688.md)).
Complete byte positions do not settle the meanings of
those payloads. In [EXP-1691](https://github.com/blussyya/sldprt-research-dump/blob/a11dff6ece2d17ed6a80b2168cb802fc6067d4c6/knowledge/evidence/scripts/EXP1691/EXP1691.md),
a null primary EDGE carrier can have a nonnull member
FIN carrier. Keep it as a candidate; the pointer does
not verify a usable substitute trim.

In [EXP-1682](https://github.com/blussyya/sldprt-research-dump/blob/22be61c6f4f74da51b96eecca341280d91932a6e/knowledge/evidence/scripts/EXP1682/EXP1682.md), two counted
VisualStates ranges copy a cut-list atom sequence. Both
numbered configurations contain the same source sequence,
so the copied words cannot select either one.
[EXP-2110](https://github.com/blussyya/sldprt-research-dump/blob/c72c7ecbd4e89de7ac0f6301dee0f470271d9f64/knowledge/evidence/scripts/EXP2110/EXP2110.md)
matches three preceding words to the first three
BODY atoms in those same numbered histories. The
ten-item VisualStates list records a chronological
sequence, not ten simultaneously active bodies.

A bare named root does not establish numeric configuration
0. In code-629 `ab35db15`, the counted Definition
name binds the physical root stream that holds a complete
14-face transmit. No numbered native source is present.
The code-1950 control has both a numeric manager and
a physical `Config-0-Body`; the code-1500 control has the
manager without a recognized native body.

[EXP-1661](https://github.com/blussyya/sldprt-research-dump/blob/67e8e62f5126a8bd4e9d19a90b6ce7904edd8c29/knowledge/evidence/scripts/EXP1661/EXP1661.md) locates the
earlier typed density parameter at body +20 in code
629, 1500 and 1950, and +24 in the eleven checked
code-3400 records. The code-1500 `uoPart_c` payload
ends with ten zero bytes; the code-1950 payload
has 38 bytes and a separate native body. Neither
the material value nor the terminal shape selects
the native source.
[EXP-1635](https://github.com/blussyya/sldprt-research-dump/blob/ae1a5ca1773958589396a4d30c3a6c023f1c5ca0/knowledge/evidence/scripts/EXP1635/EXP1635.md).

[EXP-1697](https://github.com/blussyya/sldprt-research-dump/blob/aab71370c6eca3630b170807afa0bb27b51970ff/knowledge/evidence/scripts/EXP1697/EXP1697.md)
and [EXP-1700](https://github.com/blussyya/sldprt-research-dump/blob/ab745a7156085e9b4e42b1357722224e8c019067/knowledge/evidence/scripts/EXP1700/EXP1700.md) verify
shared primary carriers through exact reciprocal EDGE lists.
A null primary carrier can still coexist with a stored FIN
curve. [EXP-1704](https://github.com/blussyya/sldprt-research-dump/blob/e46d82a7fdef3a76d223b8e54d4e3d1acda355ee/knowledge/evidence/scripts/EXP1704/EXP1704.md)
reads the distinct FIN sense and attribute-head slots; three
unpaired question-mark senses stay outside that map. A ring
or sense byte does not give the finite curve interval.

Use the transport index for pointers. [EXP-1698](https://github.com/blussyya/sldprt-research-dump/blob/aab71370c6eca3630b170807afa0bb27b51970ff/knowledge/evidence/scripts/EXP1698/EXP1698.md) reads
the separate big-endian stored IDs. [EXP-1707](https://github.com/blussyya/sldprt-research-dump/blob/bbdc4836e8fb893d133d3e56addcfbd0e08a94f9/knowledge/evidence/scripts/EXP1707/EXP1707.md)
also finds literal zeros in B_CURVE and LIST slots. The same
positive ID can occur in other frames. [EXP-1703](https://github.com/blussyya/sldprt-research-dump/blob/e46d82a7fdef3a76d223b8e54d4e3d1acda355ee/knowledge/evidence/scripts/EXP1703/EXP1703.md)
checks the raw widths and types of four linked attribute
arrays. The declared character and Unicode kinds do not
prove an encoding on this sample.

The [combined offset audit](https://github.com/blussyya/sldprt-research-dump/blob/bbdc4836e8fb893d133d3e56addcfbd0e08a94f9/knowledge/evidence/scripts/EXP1705/EXP1705.md)
and the later ID index leave 2,040,128 bytes inside
declared fields without finer labels in those 289
ordinary frames. This count includes no new active
geometric proof.

The archive has two distinct LINE structures.
[EXP-1714](https://github.com/blussyya/sldprt-research-dump/blob/ec8f2268652ee3ee1c23e315deecd8fe882d5b1b/knowledge/evidence/scripts/EXP1714/EXP1714.md)
checks the linear mixed-curve list and the separate
circular GEOMETRIC_OWNER rings. A self-ring is not an
unterminated list. Stored owner hooks do not establish
a finite interval or authorize replacing an EDGE carrier.

The [combined LocalBodies offset audit](https://github.com/blussyya/sldprt-research-dump/blob/8e2bdca324e8df0b6e25b9c40e65832724284ba3/knowledge/evidence/scripts/EXP2029/EXP2029.md)
leaves 77,976 coarse bytes within declared native
fields in the same 289 frames. The [seven later
chart pairs](https://github.com/blussyya/sldprt-research-dump/blob/01e08416fb638bad0212c0a15c3565d6c7d641ee/knowledge/evidence/scripts/EXP2084/EXP2084.md)
assign 112 optional expanded bytes. [Four later
sweep U words](https://github.com/blussyya/sldprt-research-dump/blob/fc4c185b1b00c5a26a6e5a27762a7d48137ddcbe/knowledge/evidence/scripts/EXP2107/EXP2107.md)
assign 32 more, leaving 77,832 coarse bytes,
including 70,784 in INTERSECTION_DATA. Each removal
is an exact field interval. These counts are not a
percentage of the whole format.

An encoded null is not a missing declaration.
[EXP-1968](https://github.com/blussyya/sldprt-research-dump/blob/a817b747fb5048456ea5de45b92cddee263481c1/knowledge/evidence/scripts/EXP1968/EXP1968.md)
verifies nulls at 498 REGION attribute-group
pointers and 146 separate optional frame slots.
The frame slots do not identify a transform.
[EXP-1966](https://github.com/blussyya/sldprt-research-dump/blob/3181e5bf51ef3a9394cfe35e0ad3d0000ff53104/knowledge/evidence/scripts/EXP1966/EXP1966.md)
separates vertexless FIN successor nulls from
the nulls that actually terminate VERTEX chains.

[EXP-2027](https://github.com/blussyya/sldprt-research-dump/blob/13d02cb9bde54e751e0ce3d4c6e653f1586517ea/knowledge/evidence/scripts/EXP2027/EXP2027.md)
checks three standalone vertex loops in optional
frames. Their FIN has a literal `?` sense and null
edge, peer and curve pointers. The vertex and point
are present. This shape alone proves neither a
geometric apex nor a complete surface.

[EXP-1927](https://github.com/blussyya/sldprt-research-dump/blob/cf57e3831d09acb558f27d6f522e31ec243df23f/knowledge/evidence/scripts/EXP1927/EXP1927.md)
reads three angular words on an ordered nonorthogonal
cylinder frame. The projected reference fits all
three; the unprojected angle fails two. [EXP-1929](https://github.com/blussyya/sldprt-research-dump/blob/8602fcba4aa2f92437bf08577be87e5230231de2/knowledge/evidence/scripts/EXP1929/EXP1929.md)
reads one angular word in a two-word companion.
The saved sample is still off both tested carriers.
Neither set of observations selects a whole-frame
normalization or turns a sampled curve into an
exact shared trim.

[EXP-1956](https://github.com/blussyya/sldprt-research-dump/blob/02ae9563ac5091f50fd8f3d8f9607dc677ee8734/knowledge/evidence/scripts/EXP1956/EXP1956.md)
identifies six compact sweep travel words. Unit
axis projection agrees with the ordered word.
A separate exact evaluation of the literal B-curve
section at the saved parameters also falls inside
all three saved XYZ rounding cells. The held-out
Net source confirms the same rounded XYZ check
on 166 ordered rows. Keep projection-only
cases unassigned. A sample match does not choose
a continuous trim.

The [four-column check](https://github.com/blussyya/sldprt-research-dump/blob/03ca0719838d703a804b985729e5857483a39b8a/knowledge/evidence/scripts/EXP1878/EXP1878.md)
and [single-support pair check](https://github.com/blussyya/sldprt-research-dump/blob/03ca0719838d703a804b985729e5857483a39b8a/knowledge/evidence/scripts/EXP1882/EXP1882.md)
identify ordered component slots even when different
rows witness the two components. The new slot labels
do not assert numeric agreement, finite trims or a
receiver tolerance. The [owner ring audit](https://github.com/blussyya/sldprt-research-dump/blob/03ca0719838d703a804b985729e5857483a39b8a/knowledge/evidence/scripts/EXP1881/EXP1881.md)
checks reciprocal auxiliary links without choosing a
replacement geometric carrier. The [trim pointer audit](https://github.com/blussyya/sldprt-research-dump/blob/6839ba2f1291880079b773c067062c77ae78f3db/knowledge/evidence/scripts/EXP1884/EXP1884.md)
checks direct owners, anchored reciprocal lists with
literal end slots, and 22 typed SP_CURVE basis
references. It adds no finite trim certificate.

The [surface child-pointer check](https://github.com/blussyya/sldprt-research-dump/blob/b8851c1989672af252dc93d8fabae519fafca73b/knowledge/evidence/scripts/EXP1781/EXP1781.md)
binds B_SURFACE to its own NURBS_SURF and SURFACE_DATA.
The [alternate-form check](https://github.com/blussyya/sldprt-research-dump/blob/497d20f09a3188e1e5398da65baffd4b0ca11872/knowledge/evidence/scripts/EXP1782/EXP1782.md)
finds all four saved form pointers null in that scope.
These checks identify stored fields without adding an
alternate carrier or another certified native shape.

[EXP-1753](https://github.com/blussyya/sldprt-research-dump/blob/6c619e086e4768ff3163ce5d002644f1bf771dde/knowledge/evidence/scripts/EXP1753/EXP1753.md) checks the BODY-owned
attribute LIST and its single pointer block. The occupied
prefix gives all local definition-chain heads, and the
spare entries are literal nulls. The check does not assign
meanings or precedence to the attributes.

A [BODY roster audit](https://github.com/blussyya/sldprt-research-dump/blob/6a67fba2a7300d092b40505f08c89e0bbae65acb/knowledge/evidence/scripts/EXP1803/EXP1803.md) distinguishes
a literal null from a nonnull archived link
whose target is not in the frame. Do not attach
the unresolved next or previous links to a
neighboring LocalBodies section. In 999
independent ordinary partitions, the WORLD
head and reciprocal links reach the complete
same-frame BODY list. Direct BODY-owned POINT
lists differ from the POINTs owned by boundary
VERTEX records.

[EXP-1892](https://github.com/blussyya/sldprt-research-dump/blob/cdbaf56eea2c9d535af9a87fc6feaf1c409dc3ce/knowledge/evidence/scripts/EXP1892/EXP1892.md)
finds 50 literal pure translations in nine separate
WORLD transform lists. Every translation has one or
more exact opposites in its own list. No tested
BODY.ref_instance or REGION.frame selects one, and
no typed reference from outside its
WORLD list names one. Do not treat the first saved transform
as the selected BODY's placement.

The [independent REGION and SHELL check](https://github.com/blussyya/sldprt-research-dump/blob/a4b6d8d39780fb750b045ad687cc2a797f61ac16/knowledge/evidence/scripts/EXP1874/EXP1874.md)
finds 1,579 literal null REGION.owner slots and 548
omitted slots in the selected Net frames. All 2,132
SHELL.edge and SHELL.vertex slots are literal null,
including bodies with populated member rosters. A
null shell head does not establish an empty body.
The [typed BODY root audit](https://github.com/blussyya/sldprt-research-dump/blob/a4b6d8d39780fb750b045ad687cc2a797f61ac16/knowledge/evidence/scripts/EXP1871/EXP1871.md)
binds the separate saved attribute LIST roots
without assigning attribute meaning or precedence.

The [BODY type check](https://github.com/blussyya/sldprt-research-dump/blob/9ad21bff69cd79c57cf0dc1bd1260e2274f04e97/knowledge/evidence/scripts/EXP1800/EXP1800.md) matches code 1
to faces and a solid REGION and code 3 to faces
and only void regions in this archive. It does
not attest physical closure. The [highest ID
word](https://github.com/blussyya/sldprt-research-dump/blob/40262f59ee60a88580fe5055cde3b80feb4b30fe/knowledge/evidence/scripts/EXP1804/EXP1804.md) bounds the positive declared
node IDs, not transport indices. It can be
strictly above the maximum; neither stored
state byte distinguishes the two body types
here.

The [exact native body inventory](https://github.com/blussyya/sldprt-research-dump/blob/1037e18eb7fc2ef2d27f0457c7e449c669f9fef2/knowledge/evidence/scripts/EXP2082/EXP2082.md)
joins the selected certificates without opening model
files. It contains 133 solid BODYs in 131 files
across 19 save codes, plus 15 open sheet BODYs in
five other files. The inventory tests neither a
converter nor arbitrary files.

[EXP-2078](https://github.com/blussyya/sldprt-research-dump/blob/8f41c5019ce5a60b0e29acd529f39c2f9e4f44e7/knowledge/evidence/scripts/EXP2078/EXP2078.md)
certifies the literal quarter-rounded corner of
a selected code-4700 prism. The oriented cap
edges distinguish its quarter arcs from their
complements. The seven faces have complete
incidence from both stored REGION shell routes.
The direct BODY shell roster alone is incomplete.
[EXP-2081](https://github.com/blussyya/sldprt-research-dump/blob/1037e18eb7fc2ef2d27f0457c7e449c669f9fef2/knowledge/evidence/scripts/EXP2081/EXP2081.md)
checks the same dimensions and finite geometry in
two distinct code-15000 archives. The matching
signature does not prove shared save ancestry.

[EXP-1954](https://github.com/blussyya/sldprt-research-dump/blob/de03294624f3859ee8db65ff6e6a0c7dcdcd348f/knowledge/evidence/scripts/EXP1954/EXP1954.md)
certifies a rounded-end prism with a through-hole.
[EXP-1960](https://github.com/blussyya/sldprt-research-dump/blob/02ae9563ac5091f50fd8f3d8f9607dc677ee8734/knowledge/evidence/scripts/EXP1960/EXP1960.md)
certifies a stadium extrusion with a nested stadium
slot. Both use the actual finite cap and wall traces.

[EXP-1964](https://github.com/blussyya/sldprt-research-dump/blob/0a6cf5daff87db94ecec9acf2c718f5232093038/knowledge/evidence/scripts/EXP1964/EXP1964.md)
and [EXP-1970](https://github.com/blussyya/sldprt-research-dump/blob/3181e5bf51ef3a9394cfe35e0ad3d0000ff53104/knowledge/evidence/scripts/EXP1970/EXP1970.md)
check circular plates with four, six and seven
through-bores. The actual cap loops give the ring
count and the ordered owned surfaces give the
orientation and axial pairing. Check each bore disk
against the outer disk and every other bore disk.
The same axial translation preserves those exact
comparisons. Another saved plate fails both its
literal cylinder and cap-plane incidence at one
unchanged ring, so it stays out of the inventory.

[EXP-2515](https://github.com/blussyya/sldprt-research-dump/blob/d65b1d82c8f347d60d8cada7458a865e9506ef57/knowledge/evidence/scripts/EXP2515/EXP2515.md)
reopens all four ordinary selected circular plates and checks the whole
owned ring roster, two caps and outward/inward full-height wall bands.
All 21 strict bore containment and 48 hole-pair separation tests pass.
The exact cap-area, signed wall and boundary calculations give equal
dyadic coefficients of π for the complete solid volume. All 83 local
FACE and EDGE precision words are physically null. The unchanged
`495c9dda` comparison still fails both direct carrier tests. These
four sources were already in the native inventory. No converter
output is certified by the geometry proof.

[EXP-1992](https://github.com/blussyya/sldprt-research-dump/blob/3d70621bc43beca1e2b84050a36fc71fe1b086cf/knowledge/evidence/scripts/EXP1992/EXP1992.md)
checks an exact multilevel solid with three separated
cylindrical columns. At each of five plane levels the
oriented cap regions equal the change in occupied disks.
Seven positive-area joins connect the sections; reversed
cap signs fail the same test.

[EXP-1997](https://github.com/blussyya/sldprt-research-dump/blob/c42341fb20171cb35bf571a4d1614e83f23ea85e/knowledge/evidence/scripts/EXP1997/EXP1997.md)
checks a rectangular plate with four through-bores and
two disjoint rectangular projections at different saved
levels. The literal side walls connect the assigned cap
loops. Both swapped terminal-cap pairings fail the exact
vertex checks. These certificates use unchanged source
incidence and native topology, not mesh or export parity.

[EXP-2005](https://github.com/blussyya/sldprt-research-dump/blob/15692f2397b955a5dc1886db21e3727d96fe6e30/knowledge/evidence/scripts/EXP2005/EXP2005.md)
checks an exact rectangular plate with nine through
bores and four internal annular shoulders. The saved
shoulder pairs have different radii at the same level.
Their winding matches the literal change in section.
All nine maximal bore envelopes lie inside the outer
profile and their 36 pairwise separations are strict.

[EXP-2025](https://github.com/blussyya/sldprt-research-dump/blob/e287b8c7a89adae14a966851f0b9b96a298864d5/knowledge/evidence/scripts/EXP2025/EXP2025.md)
checks three saves of one capped cone at codes 4700 and
15000. The conical wall has a standalone apex FIN with
a real vertex and null EDGE, auxiliary carrier and peer
FIN. Its other loop and the disk share the full circular
rim with opposite uses. The stored sine-to-cosine ratio
gives exactly zero radius at the unchanged apex and
the saved rim radius at the cap. Do not normalize the
angle pair or turn the apex into a zero-length edge.
These are three source certificates for one geometry.

[EXP-1923](https://github.com/blussyya/sldprt-research-dump/blob/e5416712c2318c08b023b6057befe400454c7a1a/knowledge/evidence/scripts/EXP1923/EXP1923.md)
adds an exact half-cylinder from selected Config-0
in Original code-4700 part `9d2882cf`. Its four faces
are two half-disks, a meridian rectangle and the
half-cylinder wall. The saved FIN senses select
both proper semicircles. The opposite arcs fail.
The stored axes and normals are exactly unit vectors; four
unchanged vertices join the two caps by their
literal generators. No full-ring assumption,
tolerance, or mesh is needed.

The [fixed source screen](https://github.com/blussyya/sldprt-research-dump/blob/cf57e3831d09acb558f27d6f522e31ec243df23f/knowledge/evidence/scripts/EXP1926/EXP1926.md)
certifies the same literal placed boundary in
code-15000 part `6c850643`. It counts as another
source file, not an independent shape. The compared
Net scopes contain no half-cylinder that meets
this roster. [EXP-1931](https://github.com/blussyya/sldprt-research-dump/blob/8602fcba4aa2f92437bf08577be87e5230231de2/knowledge/evidence/scripts/EXP1931/EXP1931.md)
finds four matching FACE owners with different
native name tuples across these two saves.
Their feature words stay consistent with their
own BODY's last-feature attribute. Do not use a
name tuple from the other save as a geometry or
configuration key.

[EXP-1934](https://github.com/blussyya/sldprt-research-dump/blob/b6f4d102b349f2aee0ef7cf1f619334813e6dc41/knowledge/evidence/scripts/EXP1934/EXP1934.md)
places the literal declaration and null context
of 22 ResolvedFeatures face-name wrappers. Their
stamped suffix corroborates the wrapper form.
Eleven also match a sibling Partition; the wrapper
does not select a face, archive document or
saved configuration. The union adds 692 bytes
in the extracted stream atlas only.

[EXP-1941](https://github.com/blussyya/sldprt-research-dump/blob/769591d4d64d7ef427c40e898259b4d333fd763c/knowledge/evidence/scripts/EXP1941/EXP1941.md)
checks 118 two-byte short class tags from 32
Original streams. It uses the stream-local
allocation witness and a separate native name
check. The short word alone can collide with a
different class in another stream. No global
tag table or active-owner rule follows.

[EXP-1788](https://github.com/blussyya/sldprt-research-dump/blob/bff9760e312b04714bd74a80475527bdcaf60e6e/knowledge/evidence/scripts/EXP1788/EXP1788.md)
checks 58 FIN-owned trims on 32 selected edges with a
literal null EDGE.curve. Each trim references a p-curve
on the saved incident FACE surface. Keep the two FIN
paths separate; neither is a default EDGE carrier.

[EXP-1790](https://github.com/blussyya/sldprt-research-dump/blob/f8b9faf9f047ebd7c8bf9898f6ae4ca8c310948e/knowledge/evidence/scripts/EXP1790/EXP1790.md)
checks two finite curves on their own B_SURFACEs with
exact owned endpoints. [EXP-1791](https://github.com/blussyya/sldprt-research-dump/blob/51d2459ce5c9854be935a9a9e8d98d70cefa45e9/knowledge/evidence/scripts/EXP1791/EXP1791.md)
checks their reciprocal FINs. EDGE 705 is an exact open
boundary in the saved graph. EDGE 602 has an opposing
torus that excludes both saved endpoints. Neither
result certifies a new whole BODY.

[EXP-1924](https://github.com/blussyya/sldprt-research-dump/blob/50afa7dbbda368218366944ecec70f1017f057d3/knowledge/evidence/scripts/EXP1924/EXP1924.md)
checks all 29 adjacent joins of the two trims.
Exact position and first derivative agree at every
join. None of the 31 stored-parameter cell traces
is affine. The EDGE 602 spline trim crosses the
opposing torus locus in two cells; the literal
torus contains none of the full cells.

The open peer of EDGE 705 has one retained vertex-chain
link to a FIN on a different EDGE at the same VERTEX.
[EXP-1825](https://github.com/blussyya/sldprt-research-dump/blob/cc20cb92291265b4240e3fbb5731963703674fe7/knowledge/evidence/scripts/EXP1825/EXP1825.md) records the null loop, forward, backward and
curve slots and the fifth, nonnull slot. Do not require the
five-null historical dummy encoding to recognize this
checked open boundary.

[EXP-1797](https://github.com/blussyya/sldprt-research-dump/blob/14a33804a3a22fd7f75ac6c041e5ad20a6f43293/knowledge/evidence/scripts/EXP1797/EXP1797.md)
proves the four retained UV traces of FACE 646 join
to a simple loop in their chart. At two joins the
evaluated traces coincide with each other and disagree
with the stored VERTEX POINTs. The positive precision
words in [EXP-1799](https://github.com/blussyya/sldprt-research-dump/blob/6584c9573d901ffd0cab959c53c2fabe8a722aec/knowledge/evidence/scripts/EXP1799/EXP1799.md)
do not select a tolerance or precedence.

[EXP-1802](https://github.com/blussyya/sldprt-research-dump/blob/9ad21bff69cd79c57cf0dc1bd1260e2274f04e97/knowledge/evidence/scripts/EXP1802/EXP1802.md)
finds two code-3400 files with an exact finite FIN
trace on PLANE 1507. It meets the saved vertices but
lies strictly to one side of the opposing plane. The
other FIN's distinct trace lies in both planes
and misses both saved vertices. Do not replace the
two retained descriptions with one exact shared edge.

[EXP-1815](https://github.com/blussyya/sldprt-research-dump/blob/4466294cc72fbb028fb6fe2cf018f1ffd8381f58/knowledge/evidence/scripts/EXP1815/EXP1815.md) bounds the least
separation across both complete affine FIN traces
at about 7.5 nm. [EXP-1817](https://github.com/blussyya/sldprt-research-dump/blob/93b66a6d24da17f86d8b0f445759664f8bcfca73/knowledge/evidence/scripts/EXP1817/EXP1817.md)
allows every checked saved real to vary within its
binary64 rounding cell. The gap still exceeds
7.4999994 nm in both files under that planar model.
The [Siemens XT reference](https://ww3.cad.de/foren/ubb/uploads/Rainer%2BSchulze/XT_Format_April_2008_tcm73-62642.pdf#page=32)
gives a separate representation for a tolerant
EDGE: each FIN keeps its own trimmed SP-curve,
with no primary EDGE curve. Named edge and
vertex tolerance fields bound the stored
geometry. [EXP-1824](https://github.com/blussyya/sldprt-research-dump/blob/6a9973ed6e851678f6741687e0e4b4f465c654ef/knowledge/evidence/scripts/EXP1824/EXP1824.md) checks both complete
trace directions and the four endpoints in each
of these cases against those saved values. Both
cases pass the tested bounds without moving
either trim or any vertex. This preserves two
native curve descriptions of one topological
edge. It does not certify a single exact curve,
an export accuracy target, or a kernel result.

[EXP-1840](https://github.com/blussyya/sldprt-research-dump/blob/062f4f7bb85dbce1788a6d79c7be3f17abda2c55/knowledge/evidence/scripts/EXP1840/EXP1840.md) finds two more planar tolerant pairs, both EDGE 1233.
Their whole-trace separation is about 8.078 nm, below their stored
EDGE word of about 13.078 nm; all four endpoint checks per pair
also pass their own saved VERTEX bounds. Eight other planar pairs
fail the exact-frame guard on at least one side. Of ten withheld
frames, [EXP-1845](https://github.com/blussyya/sldprt-research-dump/blob/5a94dc41351bb6d4d3ee73930c654b09fb0d4ece/knowledge/evidence/scripts/EXP1845/EXP1845.md) excludes exact orthonormality within the
stored rounding cells for three and constructs in-cell witnesses
for seven. It does not pick an import frame.

[EXP-1844](https://github.com/blussyya/sldprt-research-dump/blob/5a94dc41351bb6d4d3ee73930c654b09fb0d4ece/knowledge/evidence/scripts/EXP1844/EXP1844.md) recovers four exact finite axial traces and five
proper circular arcs from owned CYLINDER FIN p-curves. All
18 saved trim-point uses on those nine traces differ from the
evaluated ends. The vertexless EDGE 11 is a one-edge loop on
each face, yet its cylinder arc is strictly short of a turn.
Its peer spline joins at its own endpoints but has exact
interior points off the cylinder ([EXP-1849](https://github.com/blussyya/sldprt-research-dump/blob/0a479f84413aa95034d4d00a94238e4a44f79695/knowledge/evidence/scripts/EXP1849/EXP1849.md)). Preserving
the loop graph does not authorize adding a full turn.

[EXP-1851](https://github.com/blussyya/sldprt-research-dump/blob/ed371843b7dc6da3adab9517d8c77d53f1a2e2e4/knowledge/evidence/scripts/EXP1851/EXP1851.md)
bounds both complete EDGE 11 trims within
2.475000000003 µm of each other, below the saved
positive EDGE word of about 2.5 µm. The literal
cylinder arc still does not close. Both traces must
remain distinct; no receiving tolerance follows.

[EXP-1861](https://github.com/blussyya/sldprt-research-dump/blob/e012b31fa6b4c7fc4a4d822e3cd3079571b1c875/knowledge/evidence/scripts/EXP1861/EXP1861.md)
constructs an exact shared orthonormal frame inside
the saved binary64 rounding cells for each of four
mixed-edge plane cases. All eight saved endpoints
still miss their literal plane. Existence of an
in-cell frame is not a choice of new geometry or a
claim about the writer.

Two [six-face Original bodies](https://github.com/blussyya/sldprt-research-dump/blob/ac4e35bacc13abe8a2de446d7d9cb3775daeb861/knowledge/evidence/scripts/EXP2074/EXP2074.md)
have closed incidence but 32 off-carrier FIN uses.
With line carriers fixed, seven of 16 point
rounding boxes miss the entire line; nine
have exact interior witnesses. Two of the 16
circle boxes miss the radius with the circle
fixed. Allowing all source carrier words their
own cells gives no exclusion in these tests.
Those overlaps do not prove a joint finite cut.

In the independent public crane hook,
[EXP-1886](https://github.com/blussyya/sldprt-research-dump/blob/6839ba2f1291880079b773c067062c77ae78f3db/knowledge/evidence/scripts/EXP1886/EXP1886.md)
proves the opposite result for three required native
incidences. All 68 one-use and 100 two-point interval
tests overlap. A shared-variable rational certificate
excludes the three incidences together over the full
closed rounding cells. More evaluation precision alone
cannot resolve that literal representation. This does
not select a repair or a receiver tolerance.

The [wedge control](https://github.com/blussyya/sldprt-research-dump/blob/972eb2d13891039fe57eb8620c2854594204c909/knowledge/evidence/scripts/EXP1935/EXP1935.md)
has a different result. One exact assignment
strictly inside the separate binary64 rounding
cells satisfies all 36 checked point/carrier
incidences at once. Six hypothetical words
change. This proves feasibility in the tested
incidence model, not where the saved values came
from. It does not normalize every frame, prove
a finite wedge or permit a geometry edit.

[EXP-1939](https://github.com/blussyya/sldprt-research-dump/blob/f71057e4e8e342c7381694b48d5b319320f571af/knowledge/evidence/scripts/EXP1939/EXP1939.md)
constructs two distinct local assignments
inside the same source cells. Both satisfy
all 36 checked incidences, 14 unit directions
and seven exact secondary frames. Those
conditions do not uniquely select the latent
values. The unchanged literal wedge still
fails the point/carrier test.

### Rounding cells for direct native incidences

A fixed binary64 endpoint can miss its stored carrier
even if evaluation is exact. To test whether independent
coordinate rounding could account for the miss,
enclose each unrounded component by the closed
midpoints to its adjacent binary64 values. Keep ties.
A strict sign in the resulting exact interval excludes
the incidence throughout those cells. An overlap leaves
the question open.

[EXP-1943](https://github.com/blussyya/sldprt-research-dump/blob/037e91aeaec574b368065eb1677c9c74b3d6a51c/knowledge/evidence/scripts/EXP1943/EXP1943.md)
excludes 24,044 direct LINE endpoint incidences.
Cancelling the shared origin in the two-endpoint
test excludes 413 edges even when both endpoint
tests overlap. [EXP-1944](https://github.com/blussyya/sldprt-research-dump/blob/e061808e30abc92fd97fda9d099128b5151dc182/knowledge/evidence/scripts/EXP1944/EXP1944.md)
excludes 18,402 direct CIRCLE endpoint incidences and
132 edges through the shared-center or shared-radius
equations. These tests use the owners and endpoints
stored in the selected native graph.

[EXP-1945](https://github.com/blussyya/sldprt-research-dump/blob/47069333e65ac9005cdb20af4784d399f1027bdc/knowledge/evidence/scripts/EXP1945/EXP1945.md)
excludes 21,788 own-FIN incidences on direct PLANE
carriers. A finite zero origin still describes a valid
plane; those tests contribute 1,263 exclusions.
Use the reciprocal POINT and VERTEX named by the
actual FIN. A point borrowed from another trim is not
evidence of incidence.

[EXP-1950](https://github.com/blussyya/sldprt-research-dump/blob/a459625997db18a354f23a8eb20997750540e459/knowledge/evidence/scripts/EXP1950/EXP1950.md)
excludes 17,129 owned CYLINDER FIN-point uses.
Its radial equation does not assume a unit stored
axis. A FIN's alternate curve is not a substitute
for the attached face carrier.

Across the common 1,214-file selected roster,
[EXP-2017](https://github.com/blussyya/sldprt-research-dump/blob/f0f9d4d07f5fb3a7ddf412bb61757ceab31252cd/knowledge/evidence/scripts/EXP2017/EXP2017.md)
finds a strict LINE, CIRCLE, PLANE or CYLINDER
exclusion in 734 files. Adding the owned-cylinder
comparison accounts for six more files than the
earlier three-carrier test. A file without a strict
result may have untested records or overlapping
cells. This is not an arbitrary-file failure rate.

Some mismatches do have a local exact in-cell
witness. [EXP-1947](https://github.com/blussyya/sldprt-research-dump/blob/a459625997db18a354f23a8eb20997750540e459/knowledge/evidence/scripts/EXP1947/EXP1947.md)
constructs one shared origin and two point
parameters at the unchanged LINE direction in
17,325 edges. These hypothetical coordinates
do not identify the writer's choices or prove that
a larger loop could use them together.

Exact endpoint comparisons do not settle
whether two trims follow the same finite curve.
[EXP-1951](https://github.com/blussyya/sldprt-research-dump/blob/032fd1e71fefe9ab2f955b0e88cbe4a7a71f7cd1/knowledge/evidence/scripts/EXP1951/EXP1951.md)
finds only isolated plane contacts along two
quadratic cylindrical FIN trims. Those traces
cannot share an open arc with that plane.
No receiver tolerance or source edit follows.

The [swept-section check](https://github.com/blussyya/sldprt-research-dump/blob/bdafc4f372d50718c6606f05235e4b3f6d9b53e6/knowledge/evidence/scripts/EXP1979/EXP1979.md)
finds 44 primary spline boundaries that exactly
match their literal SWEPT support. Forty-nine of
their actual FIN POINT uses still miss the opposite
planes. For the 16 edges with both points on their
peer plane, [EXP-1982](https://github.com/blussyya/sldprt-research-dump/blob/bdafc4f372d50718c6606f05235e4b3f6d9b53e6/knowledge/evidence/scripts/EXP1982/EXP1982.md)
finds four exactly coplanar knot cells, but no
contiguous run contains both unchanged endpoints.
An exact support or two exact boundary points
does not certify an exact common finite trim.

The [next selected spline solid](https://github.com/blussyya/sldprt-research-dump/blob/342dd0d5d6d5f7184e12af88f209dbd36fb35885/knowledge/evidence/scripts/EXP1988/EXP1988.md)
has 41 exact finite primary edges with both literal
auxiliary FIN curve pointers null. Another 17 edges
have both FIN points on the peer plane but one point
has no root anywhere on its saved spline. Fourteen
edges have a saved FIN point off the peer plane. The
41 finite edges do not certify the whole BODY.

The [cylindrical sector check](https://github.com/blussyya/sldprt-research-dump/blob/5f929c8028caf9338b37e9c12a1ac5c0c71b9a30/knowledge/evidence/scripts/EXP2001/EXP2001.md)
refuses all 13 selected open sheets even with exact
literal cylinder and ring frames. Fourteen axial
LINE generators lie outside their own cylinders
along the entire finite segment. The two earlier
full-ring cylindrical sheet certificates stay separate.

The [joint rounding-cell check](https://github.com/blussyya/sldprt-research-dump/blob/f0f9d4d07f5fb3a7ddf412bb61757ceab31252cd/knowledge/evidence/scripts/EXP2018/EXP2018.md)
keeps the literal cylinder, circle radii and axes fixed.
For all 26 generators a transverse point exists inside
the same cells for both saved POINTs and the LINE
origin. That includes all 14 literal misses. This
explains how rounding could permit the local joins;
it does not show how the writer computed them, change
the source or certify an unchanged sheet.

The [rolling-ball cone axis check](https://github.com/blussyya/sldprt-research-dump/blob/5f929c8028caf9338b37e9c12a1ac5c0c71b9a30/knowledge/evidence/scripts/EXP2002/EXP2002.md)
constructs a common line within the stored origin
rounding cells while preserving the axis direction.
The literal source origins do not share that line.
The published-sign meridian fails even with the
independent word cells widened, and the other sign
has no joint proof. The range words stay coarse;
no origin or radius is repaired.

### LocalBodies entries

A `LocalBodies` stream is a `u32le` entry count, then that many entries. All 41 streams (in 40
files) end exactly after their last entry: 281 entries and 289 sections. Blind-checked
([EXP-091][exp091], [EXP-092][exp092], [EXP-097][exp097]).

```
entry:
  MFC CString name     ff fe ff, a length, UTF-16LE: the import entry name
  header               10 or 18 bytes
  section              the section frame above
  (section)            more sections of the same entry, each after a 10-byte record
```

The header comes in two layouts:

```
10 bytes: u32 flag | u8 0 | u32 first section's size word + 5 | u8 0
18 bytes: u32 0 | u32 section count | the 10-byte layout
```

117 entries have the 10-byte layout (files from 2017–2019) and 164 the 18-byte one (principally
2020–2026). The section count matches the sections found in all 164. Two entries have more than one
section, one with two and one with eight. Between sections sits a 10-byte record in the same
layout as the old header, with flag 0 and the next section's size word + 5. All 289 sections end
in eight zero bytes.

Correction, 2026-12-17. This page left the multi-section entries unresolved. [EXP-174](https://github.com/blussyya/sldprt-research-dump/blob/f5654dee698db1e3499a12ae67d4da64237b7cc8/knowledge/evidence/2026-12-17_v0.5-EXP174.md)
checked every section. The entries with two bodies (`34fe5ff1`) and eight (`2e6e140a`)
lack BODY_IN_LIGHTWEIGHT_PERM throughout. Six single-body entries also lack it. That gives
eight entries but sixteen bodies without the attribute.

**The flag** is 1 on 8 entries and 0 on 273. It is 1 exactly when the body's
`BODY_IN_LIGHTWEIGHT_PERM` is explicitly 0 ([EXP-096][exp096], second reader
[EXP-101][exp101]):

| flag | attribute value | entries |
|---|---|---:|
| 1 | 0 | 8 |
| 0 | 1 | 265 |
| 0 | attribute missing | 8 |
| 0 | 0 | 0 |

The second reader chose the flag byte's position because it gave 8 ones, so what it checks
independently is the agreement with the decoded value on the 273 entries that carry the attribute.
EXP-174 also checked that each type 81 instance points to its section's own body.

Match the entry name against the [binary feature names](1-container.md#named-nodes).
Try the exact name first. If it ends in `_0` and has no match, remove that suffix once.
Require a unique feature. In `d0d61cde`, the names in both LocalBodies streams match
Config-1-ResolvedFeatures. Their compressed sections differ. The name alone doesn't
tell you which body belongs to the saved configuration.

### Internal names

`SW_INTERNAL_BODY_NAME` can belong to a face. For an XT type 81 instance, follow
`definition` to type 80 and `identifier` to type 79. Check that name before reading
the instance's first field as type 84 text. Follow the instance's `owner` pointer.
For a face, take the body from `FACE.shell` then `SHELL.body`. The path through
`SHELL.region` and `REGION.body` should give the same body.

Compare the entire string with the [VisualStates key](1-container.md#visualstates-keys)
in the same file. In a delta, resolve pointers after applying all changes at that stage.
[EXP-178][exp178] found a key in LocalBodies and again in a delta at a different XT
index. Both had face ID 46. A face ID on its own can pick several bodies, even in the
same partition. Some names have no match in either VisualStates or ResolvedFeatures.

### The other partition streams

**The ghost partition never holds the solid.** In 61 of the 73 files, `Config-0-GhostPartition`
holds one body made of a single vertex at (0,0,0) with no edges or faces, and an INT attribute
10001 (distributor has six of these, 10001 to 10006). Five files have a partition but no ghost
partition, and the three pre-2011 files have no partitions at all. In the other four, the ghost
partition holds wire and sheet bodies with real geometry and a `GHOST_REF_BODY_ID_2001` attribute
([EXP-078][exp078]):

- C16, both versions: four lines making a 10 mm square, and a circle of radius 4 mm 10 mm above
  it. Those are the loft's two profile sketches. There are also two planes, at the square and at
  the circle, and both are part planes. Every wire edge lies on a part edge.
- Helical Bevel Gear: three flat sheets and 96 circular wire edges. Two of the planes are part
  planes and the third is 0.66 mm from any of them.
- Pocket Wheel: one conical sheet 29 mm from any part cone, plus wires on part edges.

Correction, 2026-12-17. Earlier this left the lone vertex unexplained. [EXP-088][exp088ghost]
found that all 50 point-only ghosts in the controls refer to feature 5, Origin. The other
four referenced loft profiles. This identifies the target of a reference. It doesn't say
which feature first created a body.

Read `GHOST_REF_BODY_ID_2001` on the type 12 owner. The first field pointer of the type 81
instance is null. The second selects a type 82 record with one integer. Match it to the ID in
the [configuration table](1-container.md#configuration-blocks). The order can differ.

Don't assume all point references sit at zero. [EXP-179][exp179] found 35 point-only
bodies of kind 20 away from the origin. On the four controlled profile rows, the optional
word names the enclosing loft rather than the referenced sketch.

### Delta histories

A delta stream can fork. Following the successor alone skips stored changes in `05187d94` and
`4803f393`. [EXP-169](https://github.com/blussyya/sldprt-research-dump/blob/68dbc6bafe2016f5b04f8008089d3d0af7068e41/knowledge/evidence/2026-12-17_v0.5-EXP169.md) checked each change against the live node indices in its partition.
An earlier version of this page left the section unread beyond its frame. The record boundaries
below were checked on 2026-12-17. Which state a feature or a saved view uses remains open.

Start with the expanded second section of `Config-N-Partition`. Read the neutral binary XT header
and a type 3 record: a big-endian 16-bit type, `ff`, an encoded root index, the first stage pointer
and a big-endian signed i32. In 1,214 checked selected first ordinary histories, the root index
is the greatest stored base transport index plus one, the first stage pointer is the root plus
one, and this separate i32 equals the base WORLD.highest_id. The final header i32 of the first
linked stage equals WORLD.current_id. These two WORLD fields differ in 545 files.
[Root checks](https://github.com/blussyya/sldprt-research-dump/blob/5fcaa8904ce96bdd49cd46ce0792a93302a20001/knowledge/evidence/scripts/EXP2501/EXP2501.md),
[first stage](https://github.com/blussyya/sldprt-research-dump/blob/4d4ca9686fb2efe0c9f30317398e920a5030ad9c/knowledge/evidence/scripts/EXP2503/EXP2503.md),
[independent Net checks](https://github.com/blussyya/sldprt-research-dump/blob/5eec9d2ca7ea20d39e8800e82d7ffa23b435329f/knowledge/evidence/scripts/EXP2505/EXP2505.md).
Then read type 4 records:

| Field | Encoding |
|---|---|
| Type | Big-endian 16-bit 4, then `ff` on first use only |
| Links | Five XT pointers: index, successor, predecessor, sibling and back link |
| Header | Four big-endian 32-bit words, a byte, one more big-endian 32-bit word |
| Changes | Present when the successor is nonzero |

A final pair of big-endian `0001` words follows the records. Read all stages before following the
links: storage order can differ from replay order.

All 249,663 inserted indexes are new within their own file and distinct from base, root and stage
indexes. The root, stage and inserted indexes fill the introduced range. All 260,179 introduced
indexes first appear in increasing order at physical pointer sites, even when node records are
unsorted. Nine Original base transmits disprove the same ordering requirement for base indexes.
[Transport index counts](https://github.com/blussyya/sldprt-research-dump/blob/f91b39690279894b9d28a1c482531c4d95dc78aa/knowledge/evidence/scripts/EXP2506/EXP2506.md),
[first pointer order](https://github.com/blussyya/sldprt-research-dump/blob/34715e87d88ad816a7495e9dfe65c52f2ae9914e/knowledge/evidence/scripts/EXP2507/EXP2507.md).

Each change starts with typed nodes to insert, then two `0001` words. Read pairs of encoded index
and 16-bit type to remove. Stop at a null pointer (`0001`). A leading `0004` here encodes index 3.
Read the next 32-bit word, then the replacement nodes to two `0001` words. The word before the
replacements can exceed their count. Don't use it to locate the end.

[EXP-1919](https://github.com/blussyya/sldprt-research-dump/blob/25bd8fd190a94107ac68135e35270fd347b5d14d/knowledge/evidence/scripts/EXP1919/EXP1919.md)
checks the first two type 4 header words in 8,575
nonterminal stages. They bound removals, then
insertions on main stages. On forks they bound
insertions, then removals. The list sentinels still
define the ends. The third word never exceeds the
separate word before the replacement list, but
can exceed the list length. The fourth is positive
and unique among nonterminal stages in each checked
section. It does not identify the configuration
stamp or replay ordinal. The final word
is nonmonotonic along some successor links.

Read each type's schema declaration on first use within the delta stream. The base may never have
used that type. Each pointer in an inserted or rewritten node's fields has an extra tag byte.
Across 5,795,693 checked physical reads, the byte agrees with the actual resolved target type:
tag 0 for 19 checked nonnull classes (including CHART, LIMIT, NURBS records, knot arrays,
attribute-value records and GEOMETRIC_OWNER); tag 1 for 30 checked nonnull classes
(including BODY, FACE, FIN, VERTEX, geometric carriers, ATTRIBUTE and ATTRIB_DEF) and every
literal null. Both tags occur on new, rewritten and unchanged targets. All 4,359,597 independent
Net reads reproduce the Original target-type table without a mismatch. Four Original-only
types lack a Net witness. Don't infer a target from its tag or extend the table to unobserved
types. [Target-class table and physical offsets](https://github.com/blussyya/sldprt-research-dump/blob/29166d43a0a4dca032dcab96deb9296f1f6bb837/knowledge/evidence/scripts/EXP2508/EXP2508.md).
Read 11 big-endian doubles per CHART or LIMIT hvec here, compared with three in the base.

Start with the base nodes. Apply each change in insert, remove, replace order. On the main path
follow successors. Where a stage names a sibling, copy the state after that stage, apply the
sibling to the copy, then walk predecessors on the copy. The sibling points back through its
fifth pointer. Both siblings name the same successor. The header byte was 1 on those side paths
and 0 on the main paths. This interpretation has only two examples. Check every non-null pointer
after each change before using the result.

Later deltas may contain nested branches. A branch from the main graph starts after its owner changes the graph. A branch from another branch starts before that owner changes the graph. [EXP-448](https://github.com/blussyya/sldprt-research-dump/blob/b42c967c30a5e1cfa3dea2ec201fca856530abb6/knowledge/evidence/2026-12-17_v0.5-EXP448.md) checks this on depth-two and depth-three forks and visits all 1,277 delta sections across two samples. Inside each fork, take a separate copy of the graph so its changes do not alter the parent's remaining path.

Keep the typed values and declared array lengths for inserted and replaced nodes. A pointer-only replay cannot recover the earlier solid. With values retained, 1,454 earlier states pass the native graph checks across 166 tested files. Of those states, 1,121 contain bodies. Six saved fillets revert to the same six-face block as existing SolidWorks STEP controls, with matching surfaces and complete trim loops at 1 nm. Matching a native state does not establish a general archive feature ID join or exact display triangles. [Saved history replay](https://github.com/blussyya/sldprt-research-dump/blob/393b175ac57119271a2bd64bd10acaea04b8cf25/knowledge/evidence/2026-12-17_v0.5-EXP657.md).

For eight indexed fillets, the two tangent supports share one line or circle in the earlier native state and no edge in the final state. The same geometry test gives 21 held-out earlier edges. The archive input edge is confirmed only in the original eight. Its saved tag does not equal the native edge number. [Earlier fillet edge checks](https://github.com/blussyya/sldprt-research-dump/blob/3d2ae58c7fe0e7975f21680d1e9e29f3c8aeccdd/knowledge/evidence/2026-12-17_v0.5-EXP658.md).

Typed replay also passes the graph checks in all 1,277 indexed delta sections, including depth-three forks. Of 8,575 earlier states, 5,777 have native bodies that build. The two nested controls still build shapes when the wrong fork snapshot is used, but the delta lists report unmatched changes and missing references. Check the replay as well as the resulting shape. [Full native history audit](https://github.com/blussyya/sldprt-research-dump/blob/3c65d700c7b438dfcdbb11179612f8717c157953/knowledge/evidence/2026-12-17_v0.5-EXP659.md).

In a wide intersection sample, the eleven values are XYZ, U₁, U₂, V₁, V₂, the three tangent components and the chart parameter. Use the surface order from the intersection; both coordinates of a pair can be null. The tangent projection rule recovers 8,437 later chart steps from the header and sampled positions and tangents. The surface checks use the live state of each incident surface, not the finished model's surface by default. [Wide intersection checks](https://github.com/blussyya/sldprt-research-dump/blob/a5c40c7d2c2be98d62c8a2b5c3a88d345d976efb/knowledge/evidence/2026-12-17_v0.5-EXP663.md).

A compact chart can share bit-identical ordered XYZ, the same header and the same ordered support definitions with a wide chart elsewhere in its partition history. In 566 matches the wide columns agree exactly. In 13 others the UV presence differs, but the chart parameter agrees within 10⁻¹². This does not supply wide columns for a compact chart without an observed copy. [Compact and wide chart comparison](https://github.com/blussyya/sldprt-research-dump/blob/a261419a08f9a5d67d8fbbd2c6afc149384c98aa/knowledge/evidence/2026-12-17_v0.5-EXP665.md).

Ordinary LocalBodies and archived ResolvedFeatures also
store compact three-double CHART rows beside a separate
INTERSECTION_DATA record
([EXP-1689](https://github.com/blussyya/sldprt-research-dump/blob/77715b61d77dcb1248d72ddca75c092804bf1eac/knowledge/evidence/scripts/EXP1689/EXP1689.md),
[EXP-1692](https://github.com/blussyya/sldprt-research-dump/blob/e65d510fb509ba5fdef06d065a3edbc4975119d3/knowledge/evidence/scripts/EXP1692/EXP1692.md)).
Read the companion count and its ordered support slots
separately. Exact literal plane or axial projections support
some words; an axial match is not a complete curved-surface
UV pair. [EXP-1977](https://github.com/blussyya/sldprt-research-dump/blob/bdafc4f372d50718c6606f05235e4b3f6d9b53e6/knowledge/evidence/scripts/EXP1977/EXP1977.md)
verifies 38 exact stored null-double words in
this companion data, with 1,068 held-out Net
controls. Do not treat a literal zero as null or
use a null marker to identify an unproved U/V role.
[EXP-1741](https://github.com/blussyya/sldprt-research-dump/blob/c3cf1ea8f6f8f4c1bc593eace2ac0dffdba41c8b/knowledge/evidence/scripts/EXP1741/EXP1741.md) checks the stored LIMIT triplets
against both own CHART rows and native FIN points. Four first
end-T triplets copy owned FIN positions but do not occur in
the corresponding CHART. They split evenly between FIN
signs. Their extra companion-array words remain unassigned.
The sampled positions do not choose a finite branch or
establish continuous closure.

[EXP-1744](https://github.com/blussyya/sldprt-research-dump/blob/2d0265162d5d4210aeb3506897ffe79edd76e486/knowledge/evidence/scripts/EXP1744/EXP1744.md) finds 2,517 more
Original companion words whose literal plane, cylinder or cone
projection rounds to the stored value. [EXP-1745](https://github.com/blussyya/sldprt-research-dump/blob/2d0265162d5d4210aeb3506897ffe79edd76e486/knowledge/evidence/scripts/EXP1745/EXP1745.md)
finds 39 saved spline pairs whose rationally evaluated
positions round to all three recorded coordinates. None of
those spline point evaluations equals the saved XYZ exactly.
Use the rounding witnesses to identify the words, not as
intersection or closure checks.

[EXP-1837](https://github.com/blussyya/sldprt-research-dump/blob/9da0350b9dcd3a1ef5198954a8efbabe4d5eabec/knowledge/evidence/scripts/EXP1837/EXP1837.md) excludes independent UV and XYZ rounding
alone for 1,995 of the 2,910 chart misses while literal controls
and knots stay fixed. All 39 rounded positive controls overlap;
so do the remaining 915 misses. An overlap is inconclusive.

[EXP-1747](https://github.com/blussyya/sldprt-research-dump/blob/41f5e44969ec57c5a751e07963e7edce962a8cc3/knowledge/evidence/scripts/EXP1747/EXP1747.md) tests the
interior of 207 archived rational trims against their
adjacent analytic supports. It finds a nonzero exact
interior residual on at least one side of 171 trims.
Forty-six had already matched both stored endpoints
and both owned FIN points exactly. Two archived plane
sides pass the whole-cell check; neither opposite
B_SURFACE has an exact support proof.

[EXP-1749](https://github.com/blussyya/sldprt-research-dump/blob/bef9365e915c49fed74ffe88afd3da126b9b260a/knowledge/evidence/scripts/EXP1749/EXP1749.md) finds three
strictly interior chart samples on selected EDGEs in
`c292e7e2`: the exact, unrounded spline points satisfy
the peer plane. Eight other rounded coplanar chart samples
fail that unrounded test. [EXP-1754](https://github.com/blussyya/sldprt-research-dump/blob/9eff89050d70860a9f2320714a59aa69e9f8f1c9/knowledge/evidence/scripts/EXP1754/EXP1754.md)
extends the three positives to complete native traces.
Hold V at the corresponding saved knot-domain boundary;
the exact plane numerator vanishes on every occupied U
cell. Holding U instead leaves a nonzero open V cell.

[EXP-1761](https://github.com/blussyya/sldprt-research-dump/blob/696066f39e3821082ac0e42762c391bca7a93f66/knowledge/evidence/scripts/EXP1761/EXP1761.md)
proves these traces exhaust the three literal spline–plane
intersections in their recorded domains. The plane
numerator factors into the signed V offset from the saved
boundary times a U polynomial with no roots there.
On EDGE 5848, both saved FIN points are exactly coplanar
but lie nowhere on that whole intersection. One FIN on
each of 5554 and 6847 already fails its plane equation.
The tested carriers do not supply unchanged finite cuts
for these edges. This does not choose a kernel tolerance
or rule out other source representations.

### ResolvedFeatures one-face bodies

**Where the owner can be read, a one-face PLANE section is the support face of a face-attached
sketch.** It is a snapshot of the face the sketch was drawn on, taken when the sketch was made. The
survey has 40 such sections in 16 files (the 36 above plus two later copies of the same part). The
feature reader reaches the owning object for 14 of the 40. All 14 are an `sgSketch` with
`onPlane=0`, and the compressed bytes equal the separately parsed section. The other 26 lie past the
point where the reader stops, so their owner is inferred from identical framing, not shown
([EXP-089][exp089]).

Controls:

- C04's section is the 10 × 10 mm top face before the hole (one square loop, four edges, plane at
  z = 0.01 m). The finished top face has that square plus a circular inner loop, and Sketch2 holds
  only the circle.
- In C07, Sketch2 stores the untouched top face. Sketch3 stores the face after the first hole: two
  loops, five edges.

That fits the observation that the number of sections follows later cuts and split lines.

**Limit.** One-face sections also occur under other object types. In
`51065319_Mirror (opt 1-PSA)-HME_D.SLDPRT` one sits beside `moSingleFaceRef_w`, and the word after
it is `01000802` where the controlled sketches have zero. The blind scan found 516 valid one-face
sections over the three input trees. All 516 have the size-plus-five and zero-flag prefix, but 28
have a nonzero word after the section. The prefix is generic section framing and can't identify
an `sgSketch`.

## The transmit format

There are two encodings of the same content: **text** (`.x_t`) and **neutral binary** (`.x_b`, and
every partition embedded in a part). Binary is big-endian.

### Header

Binary starts with `PS 00 00`, then:

| field | type |
|---|---|
| description length, description (`: TRANSMIT FILE (partition) created by modeller version 3301247`) | u16 + bytes |
| schema name length, schema name (`SCH_3301247_33103_13006`) | u32 + bytes |
| maximum number of node types | u16 |
| user field size, must be 0 | u32 |

A standalone `.x_b` has an ASCII banner first, ending in `**END_OF_HEADER` and a newline. Text files
have the same banner, then `T`, then the same fields as text tokens.

Every modern and 2011 file in the corpus uses base schema **13006**, under five modeller versions:

| schema | files (21 original modern) |
|---|---|
| `SCH_3301247_33103_13006` | 15 |
| `SCH_3501251_35102_13006` | 2 |
| `SCH_3101290_31100_13006` | 2 |
| `SCH_3401247_34101_13006` | 1 |
| `SCH_3201230_32001_13006` | 1 |

Older files are written in schema 13006 itself or in schema 9008. Both are on
[page 5](5-pre-2011.md#the-parasolid-body).

One trap for anyone porting a reader: the constants of one modeller build are not the format's
constants. In the 24 SW2022 controls, export bytes 0–349 (13 declarations; schema token at byte
349; the partition prefix, 8 declarations, at byte 257) are byte-identical in all 24 files, so
"24 of 24 files agree" there is really one SolidWorks build read 24 times. The original corpus
alone carries five distinct prefixes ([EXP-058][exp058], [EXP-059][exp059]). The same holds the
other way: what the corpus says is the only thing verifiable — a schema-early-2022 preamble
matches because that's what's in it.

### Schema edits

A file doesn't repeat the field layout of every node type. The first time a node type shows up, it
comes with a description of how its fields differ from the base schema:

- `u8` = 255: same as the base.
- Otherwise `u8` = the number of fields, then an edit script over the base fields: `C` copy, `D`
  delete, `I` insert a new field, `A` append a new field, ending with `Z`.
- A type that has no base layout gets a full declaration: name, description and every field
  descriptor.

A field descriptor is a name (short string), `ptr_class` (i16), an element count (pointer-encoded:
0 means one, 1 means variable length, anything else is a fixed count), the type letter only when
`ptr_class` is 0, and a transmit flag for variable-length fields.

That's how one reader handles both SolidWorks 2011 and 2022 files. The 2022 BODY has three more
pointer fields than the 2011 one, and its edit script says so.

### Nodes

```
u16 node type
[i32 element count]      only for types with a variable-length field
pointer node index       unique, positive
fields                   in schema order
```

The stream ends with node type `1` and index `0`. The reference reader insists on that terminator,
rejects trailing bytes and repeated indices, and stops with the position at anything it can't
describe. It never scans ahead for a marker.

### Values

| letter | binary encoding |
|---|---|
| `u` unsigned byte, `c` char, `l` logical | 1 byte |
| `n` short, `w` unicode unit | i16 |
| `d` integer | i32 |
| `f` double | IEEE binary64 |
| `v` vector, `i` interval, `h` hvec, `b` box | 3, 2, 3, 6 doubles |
| `p` pointer | see below |

**Nulls.** The integer −32764 and the double −3.14158e13 mean null (`?` in text).

**Pointers.** A signed i16 `r`. If `r > 0` the index is `r − 1`, so null is written `0001`. If
`r < 0`, a second positive i16 `q` follows and the index is `q·32767 − r − 1`. A pointer word can
legitimately equal the integer null value, so never run pointers through null conversion.

Text files write logicals as `T` and `F`, and `c` and `l` fields have no space after them.

### The first BODY's table

In text, the declaration prefix ends with a `Z` line, and the numbers after it are the first
body's: index (1 in every corpus file), `highest_node_id`, the BODY's pointer fields, then
`res_size` (1000) and `res_linear` (1e-8) in that order. That is the 2006 spec's `BODY_s`, and
the SW2011 gap of six pointers between the ceiling and `res_size` matches the spec's own worked
example. The SW2022 gap of nine is the edit script at work: the lattice, mesh and polyline types
are inserted ahead of the residuals, which is where the pointer count goes ([EXP-067][exp067],
[EXP-068][exp068]).

`highest_node_id` is what the name says: an ID ceiling. It equals the highest decoded node_id in
94 of the 98 text and binary export pairs in the audit; the four misses are the two loft models
in both eras, whose decoded bodies run 16 IDs past the stored ceiling ([EXP-071][exp071]).
Every decoded positive ID is unique and at or below the ceiling anyway, so a reader can still
use it to bound its work. Why the lofts overshoot is open. An allocation-history explanation is
plausible but unproven.

## What's in a body

| type | node | key fields |
|---|---|---|
| 101 | WORLD | root of a partition: `body`, `highest_id`, `current_id` |
| 12 | BODY | `highest_node_id`, `res_size` (1000), `res_linear` (1e-8), `body_type`, `shell`, `region` |
| 19 | REGION | `shell`, `type` (one solid region, one void) |
| 13 | SHELL | `face`, `edge`, `vertex` |
| 14 | FACE | `surface`, `sense`, `loop`, `tolerance`, `node_id` |
| 15 | LOOP | `face`, `fin`, `next` (more loops are holes) |
| 17 | FIN | half-edge: `loop`, `forward`, `backward`, `other`, `edge`, `vertex`, `sense` |
| 16 | EDGE | `fin`, `curve`, `tolerance`, `node_id` |
| 18 | VERTEX | `point`, `tolerance` |
| 29 | POINT | `pvec` |
| 50 | PLANE | `pvec`, `normal`, `x_axis` |
| 51 | CYLINDER | `pvec`, `axis`, `radius`, `x_axis` |
| 52 | CONE | `pvec`, `axis`, `radius`, `sin_half_angle`, `cos_half_angle`, `x_axis` |
| 53 | SPHERE | `centre`, `radius`, `axis`, `x_axis` |
| 54 | TORUS | `centre`, `axis`, `major_radius`, `minor_radius`, `x_axis` |
| 124 / 126 | B_SURFACE / NURBS_SURF | degrees, vertex counts, knot types, `rational`, periodic and closed flags, control points, knot multiplicities, knots |
| 134 / 136 | B_CURVE / NURBS_CURVE | the same, for curves |
| 30, 31, 32 | LINE, CIRCLE, ELLIPSE | |
| 133 | TRIMMED_CURVE | `basis_curve`, end points and parameters |
| 137 | SP_CURVE | a curve in a surface's parameter space |
| 38, 40, 41 | INTERSECTION, CHART, LIMIT | intersection curves, stored as their defining data (below) |
| 56, 59 | BLENDED_EDGE, BLEND_BOUND | rolling-ball blends |
| 67 | SWEPT_SURF | `section`, `sweep`, `scale` |
| 60 | OFFSET_SURF | `check`, `true_offset`, `surface`, `offset`, `scale` |
| 68 | SPUN_SURF | `profile`, `base`, `axis`, `start`, `end`, `start_param`, `end_param`, `x_axis`, `scale` |
| 163 | HELIX_SU_FORM | a surface's helical shape: `axis_pt`, `axis_dir`, `hand`, `turns`, `pitch`, `gap`, `tol` |
| 184 | HELIX_CU_FORM | a curve's helical shape: `axis_pt`, `axis_dir`, `point`, `hand`, `turns`, `pitch`, `tol` |
| 100 | TRANSFORM | `rotation_matrix` (9 doubles), `translation_vector`, `scale`, `flag`, `perspective_vector` |
| 86 | VECTOR_VALUES | a list of vectors (on cosmetic threads, [page 2](2-display-mesh.md#cosmetic-threads)) |
| 70, 74, 79–84, 98 | LIST, POINTER_LIS_BLOCK, attributes and value arrays | |

[EXP-1937](https://github.com/blussyya/sldprt-research-dump/blob/f71057e4e8e342c7381694b48d5b319320f571af/knowledge/evidence/scripts/EXP1937/EXP1937.md)
verifies eight `ATTRIB_DEF.actions` bytes in
the declared physical order: rotation, scale,
translation, reflection, split, merge, transfer,
change. The linked machine-readable table names
the nominal unsigned action codes. The bytes
were already covered by EXP1712; no interval
is added. A stored code is not a demonstration
of an editor's mutation behavior.

[EXP-2510](https://github.com/blussyya/sldprt-research-dump/blob/965297922fa0e2e69db8b8d52ebc7aafeb6948b6/knowledge/evidence/scripts/EXP2510/EXP2510.md)
checks `ATTRIB_DEF.legal_owners` as a declared array of literal 0/1 bytes,
not a packed bit word. Zero-based positions 2 BODY, 4 FACE, 6 EDGE, 7 VERTEX,
9 PLANE, 10 B_CURVE and 11 POINT each have an actual typed owner with that
position as the only set byte. Across 379,009 actual attribute uses in 1,214
first ordinary histories and their base transmits, every checked use of those
types has its corresponding byte set. The Original arrays have 14, 16 or 17
bytes; Net checks 14 or 16. The VERTEX witness is Original-only; the
sole-set PLANE witness is Net-only. The separate 289 Original LocalBodies frames
reproduce BODY, FACE, EDGE and VERTEX positions across 104,117 uses, including
17,186 VERTEX uses. [Archive-local check](https://github.com/blussyya/sldprt-research-dump/blob/b97f2cb3846408f18464ae6082ae62bdc5b2c916/knowledge/evidence/scripts/EXP2511/EXP2511.md).
CONE and B_SURFACE remain ambiguous between positions 4, 8 and 9. The mask does not choose the active body or
establish a complete enumeration of legal owner types.

The one-byte U/V knot-type codes are separate
from the U/V closure and periodic flags.
[EXP-1933](https://github.com/blussyya/sldprt-research-dump/blob/972eb2d13891039fe57eb8620c2854594204c909/knowledge/evidence/scripts/EXP1933/EXP1933.md)
checks both type-code positions in 843 Original
surface records. Five stored code-4 axes are
nominally quasi-uniform, but their distinct knots
cannot form an exact arithmetic progression
even within independent binary64 rounding cells.
Read the actual knots and multiplicities for
domains and evaluation. Do not make a stored
code choose a different knot sequence.

Every surface and curve has the common geometry fields (`node_id`, `owner`, `next`, `previous`,
`geometric_owner`, `sense`). Coordinates are in **metres**. A face's outward side is the surface
normal flipped once for a `-` surface sense and once more for a `-` face sense.

Where the corpus disagrees with the 2006 reference, the corpus wins. Each of these is backed by
complete parses ([EXP-071][exp071]):

- BODY has `nom_geom_state`. The reference's field table lists it, but its C struct leaves it out.
- EDGE has one attributes pointer. The C struct lists it twice.
- ELLIPSE has the common `sense` field. The C struct leaves it out.
- LIST's base fields are a nine-field reconstruction from the edit scripts in the files. Reading
  every file all the way through backs it up, but there was no separate schema file to check it
  against.
- **The helix numbers are the other way round.** The reference's table has 163 for the curve helix
  and 184 for the surface one. In the files, a SURFACE_DATA's `analytic_form` (type 'H') points at
  a 163 with the surface layout, and a CURVE_DATA's at a 184 with the curve layout. The bytes
  settle it: read with the surface layout, ReducerBox's first 163 is 89 bytes of fields that end
  exactly where the next node's type starts, with axis (0, 0, 1), hand '+', 13.75 turns, pitch
  0.8 mm and a null gap. The curve layout would run 24 bytes into the next node ([EXP-084][exp084]).

The layouts of 60, 68, 86, 100, 163 and 184 aren't in the 13006 schema the files edit, and files
that use them say "same as the base", so the bytes don't spell them out. They come from the
reference and are checked the usual way: every node ends where the next begins, every pointer
resolves, and the graph checks pass. POINT, AXIS, TAG and DIRECTION_VALUES (85, 87, 88, 89) are in
the reader with their reference layouts but haven't turned up in a file yet.

A few more conventions came out of writing the body back out as STEP ([EXP-078][exp078]). In the
corpus, SWEPT_SURF is always a linear extrusion. Rational control points are stored homogeneous
(already multiplied by their weight). A trimmed curve runs in the direction of its own sense times
its basis curve's sense. A plane's (u, v) is `pvec + u·x_axis + v·(normal × x_axis)`.

An OFFSET_SURF lies `offset` along its basis surface's normal, and a `-` sense reverses that
normal ([EXP-086][exp086]). Reading the offset as always along the basis's du × dv put head_back's
`-` offsets on the wrong side, 2 × `offset` away from their own intersection charts. In the online
sample, 62 distinct offsets bound an intersection curve with a chart and 39 carry faces (1,180
vertices). Every point sits on the side the sense says, and none on the other. `offset` itself is
negative on about two thirds of them, and the rule holds for both signs. A second check that
started from scratch, and was told to break the rule, couldn't. One thing isn't settled. In all
592 OFFSET_SURF nodes in the sample, the offset's own sense equals its basis's, so which of the two
Parasolid reads can't be told yet. All of them are offsets of B_SURFACE or SWEPT_SURF.

Past the end of its knot range, a B-spline surface carries on flat along its edge tangent,
S(u, v0) + (v − v0)·Sv(u, v0) ([EXP-086][exp086]). Offsets reach past their basis's edge, and
the intersection charts there are exact to that extension. Only head_back and head_face have
chart points past an edge: all 28 in head_back, and all 162 in head_face that clamping would put
more than 50 µm off, lie within 1 µm of it (most under 1 nm), past edges in u and in v. Carrying the end span's
polynomial on misses by up to 0.3 mm. Corners, and rational surfaces past their edge, haven't
been seen.

### Signed torus charts

A native TORUS can have a negative major radius. To invert a point, take its nonnegative radial distance ρ, axial distance h and azimuth a in the saved frame. Test both `(a, atan2(h, ρ − R))` and `(a + π, atan2(h, −ρ − R))` against the forward surface. On the axis, the point does not choose U. [EXP-455](https://github.com/blussyya/sldprt-research-dump/blob/9bfef401bfd7374e4fe8c291c20fc0e8f9730e0f/knowledge/evidence/2026-12-17_v0.5-EXP455.md) verifies both branches on samples from the saved surface definitions, but does not use this rule to repair a STEP output.

### Faces and loops with no edges

Two kinds of face have boundaries that are easy to trip over:

- **A cone's apex** is a loop with one fin and no edge, so the loop is a single vertex.
- **A whole sphere or torus** is one face with no loops at all.

Neither has a direct form in STEP, which wants every face bounded by edges. SolidWorks' own STEP
export splits such faces along seams ([EXP-076][exp076]).

## Curves that aren't on the EDGE

On most edges the EDGE node points straight at a line, circle, ellipse or B-spline. Real parts
have two kinds of edge that don't ([EXP-077][exp077]).

**INTERSECTION curves** (node type 38) are the curve where two surfaces meet. The node holds:

- `surface[2]`: the two surfaces;
- `chart`: a CHART node (type 40) with `chart_count` points (`hvec[]`, three doubles each) along
  the curve, and the errors they were made to: `chordal_error`, `angular_error`, `parameter_error[2]`;
- `start`, `end`: LIMIT nodes (type 41) that set where the curve stops.

The first test measured 2,170 CHART samples within 3e-15 m of both supported
surfaces. This section previously called the samples exact and said the chart ran
a little past each edge. Both were wrong: a surface residual is a measurement,
and later comparisons find samples outside the finite edge or on the other root.
Use the actual EDGE and FIN vertices, support senses and directed root tests to
select a finite edge. Use CHART as independent evidence where it lies in the cut.
Equal H limits can mark a closed curve ([EXP-078][exp078]); do not collapse it to
a zero-length edge.

**Tolerant edges** may have a null EDGE curve and their own surface-parameter
curves on the FINs. [EXP-1506](https://github.com/blussyya/sldprt-research-dump/blob/e6379156e62c92e993cfe164335146265b5bd75b/knowledge/evidence/2026-12-20_v0.5-EXP1506.md) found 2,179 such edges: 2,139
have two saved curves and 40 have one.

```
FIN.curve → TRIMMED_CURVE (point_1, point_2, parm_1, parm_2)
          → SP_CURVE (surface, b_curve)
          → B_CURVE → NURBS_CURVE, with 2D (u,v) control points in that surface's parameters
```

All 4,318 carriers in that test had a positive wrapper sense; the underlying
SP_CURVE can have either sense. Verify the surface pointer against the owning face:
two carriers point elsewhere. Keep both stored traces and their tolerances.
The trace comparison does not turn the two curves into one exact edge.

For guarded one-span degree-one pairs, use each FIN's oriented trim to map both
curves to the unit interval. Full-interval bounds apply to 17 plane pairs
([EXP-1508](https://github.com/blussyya/sldprt-research-dump/blob/7bf979faa3588db6a1c49376db2a7d61f42d7de8/knowledge/evidence/2026-12-20_v0.5-EXP1508.md)), 18 pairs with constant cylindrical azimuth ([EXP-1510](https://github.com/blussyya/sldprt-research-dump/blob/f8bee3f49c5236b66c4ce7c734a16e8d344c8c89/knowledge/evidence/EXP1510.md))
and 32 pairs with varying azimuth ([EXP-1511](https://github.com/blussyya/sldprt-research-dump/blob/9353cb819fed546260489e579bc423bdd8e3b2bb/knowledge/evidence/EXP1511.md)). Each bound is within that
EDGE's saved tolerance. Four held-out varying pairs fail at a checked point under
this correspondence; a different parameterization was not ruled out. The saved
tolerance is not an export default or proof that two incident face trims can be
stitched without changing them.

**Which way round (u, v) is.** An SP_CURVE's control points are in its surface's own parameters,
so they're only right if you evaluate the surface the way Parasolid does. Plane, cylinder, torus
and B-surface match the obvious reading. Two don't ([EXP-085][exp085]):

- SPUN_SURF: u is the profile curve's parameter and v the angle of rotation.
- CONE: v runs along the axis, not the slant: the point at (u, v) is at radius r + v·tan α, a
  distance v along the axis from `pvec`.

Read the other way, the pcurves on one online part landed up to 499 m (spun) and 35 mm (a 79°
cone) from their own vertices. Read this way, every end is within 1e-6 mm.

### Intersection edges with one shared vertex

Two FINs can point to the same vertex while their intersection
curve has a nonzero path. The four checked original examples
carry H limits. A held-out edge on two cylinders carries T
limits, both at the vertex, and a saved chart with 20 points.
The chart endpoints need not reach the vertex. The paired STEP
splits the native path across several edges. See [EXP-555](https://github.com/blussyya/sldprt-research-dump/blob/76b3a5d702135a86e0a26de116079652c7535fb1/knowledge/evidence/2026-12-17_v0.5-EXP555.md).

For two perpendicular cylinders tangent on the inside, compare the
axis separation with the difference in radii before applying the
branch in [EXP-558](https://github.com/blussyya/sldprt-research-dump/blob/44b115a0fe07b3327bc32638d0c9275d1e013205/knowledge/evidence/2026-12-17_v0.5-EXP558.md). Parameterize the smaller cylinder,
solve the quadratic on the larger one, and choose the sign from
the stored chart. This retains both native T limits on edge 1444.
[EXP-559](https://github.com/blussyya/sldprt-research-dump/blob/44b115a0fe07b3327bc32638d0c9275d1e013205/knowledge/evidence/2026-12-17_v0.5-EXP559.md) verifies nine other intersections with
distinct endpoints; it excludes near-tangencies outside the
roundoff bar.


### Intersection limits and chart samples

For the [old torus–cylinder examples](https://github.com/blussyya/sldprt-research-dump/blob/2d7053ddcffaa032712a7fcf8154b47654109517/knowledge/evidence/2026-12-20_v0.5-EXP1450.md),
all 120 charts start and end at their stored LIMIT points after choosing
the endpoint order. Equal chords and uniform cylinder or torus angles
do not reproduce their interiors at 1 nm. The rotated shapes and trims
agree, but corresponding chart points shift along the curve enough to
change rounded float32 words.

Across the original and independent fixtures, 21,482 of 21,483 measured
chart points lie within 1 nm of both analytic supports. The one larger
miss is 1.164 nm on a cylinder–torus pair. This validates the stored
points in the checked analytic pairs. It does not specify sample
placement for other support types or recover SolidWorks export triangles.

[EXP-1715](https://github.com/blussyya/sldprt-research-dump/blob/68ea3be5d55fa9eb7fdb42c015a6589fb60972bb/knowledge/evidence/scripts/EXP1715/EXP1715.md)
checks 334 stored cone and cylinder angular words against
exact binary64 rounding bins. Each passing word is the
stored point's angle in its literal transverse frame,
with either no turn offset or one added turn. This
measures the sample field. It does not certify an entire
curve, support incidence or an unwrap between samples.

[EXP-1720](https://github.com/blussyya/sldprt-research-dump/blob/6c65e12a73e2ca63d665f334295893c1c42b1367/knowledge/evidence/scripts/EXP1720/EXP1720.md)
joins both witnessed angular and axial samples in 40
two-row charts to both exact ordered L-LIMIT points.
Each saved endpoint fails its literal cone under both
tested slope signs. The sample orientation checks a
short-arc direction, not the intervening turns or
a continuous finite boundary.

[EXP-1723](https://github.com/blussyya/sldprt-research-dump/blob/3faa1dd03bfe066536f0a460493f71a23c0eac09/knowledge/evidence/scripts/EXP1723/EXP1723.md)
joins 35 of those literal conflicts to selected primary
EDGEs in a single BODY. [EXP-1728](https://github.com/blussyya/sldprt-research-dump/blob/43510919396a99ade6f8aa649d9e644d660df52f/knowledge/evidence/scripts/EXP1728/EXP1728.md)
bounds their saved-LIMIT radial gaps at the unchanged axial
coordinates. With the stored-axis sign the gaps are nonzero
and no greater than 1.5718 × 10⁻¹¹ m. The actual FIN points
are distinct from those LIMITs and also miss the literal
cone. The stored precision words do not make either record
exact or assign a repair rule.

The [compact chart check](https://github.com/blussyya/sldprt-research-dump/blob/40262f59ee60a88580fe5055cde3b80feb4b30fe/knowledge/evidence/scripts/EXP1805/EXP1805.md) binds each
qualified INTERSECTION to its own two ordered
supports, LIMITs, CHART and companion record.
A shared H node can be both limits. A minus
sense does not imply reversed sample rows.
[The LIMIT term-use byte](https://github.com/blussyya/sldprt-research-dump/blob/451a97c6c589fb0d5a19c02f4629cbe362f6db01/knowledge/evidence/scripts/EXP1807/EXP1807.md) is `F`
on six T ends; known FIN coincidences occur in
both directions, so that byte cannot choose
one FIN. Ordered axial companion words can
match different [binary64 rounding
alternatives](https://github.com/blussyya/sldprt-research-dump/blob/451a97c6c589fb0d5a19c02f4629cbe362f6db01/knowledge/evidence/scripts/EXP1806/EXP1806.md) with nonunit axes. Do
not choose a general projection or tolerance
from the stored chart samples.

An exact orthonormal cylinder permits a separate
[simultaneous chart-cell test](https://github.com/blussyya/sldprt-research-dump/blob/d9f15662fc647fcacb0185e1f77538f6000e9b30/knowledge/evidence/scripts/EXP2043/EXP2043.md).
Of 94 checked Original rows with a coarse word,
93 exclude the unchanged cylinder. The remaining
row admits either sign of zero. Do not assign its
sign or fill untested fields from the passing control
rows.

### Swept section and cylinder trims

For an orthogonal cylinder axis and sweep, invert each LIMIT on the
swept support to get its section parameter. The first LIMIT fixes the
sign of the quadratic in the sweep displacement. Check the second
LIMIT and native EDGE sense before tracing. A strictly positive
control-hull margin with positive B-spline weights rules out a branch
crossing on the section domain. Two Net parts give 158 of 160 trims
within 1 nm; the two refusals show why both reconstructed limits and
native vertices need checks.
See [EXP-1453](https://github.com/blussyya/sldprt-research-dump/blob/b347bb118072bbb1d14feaf16c435a2e60390075/knowledge/evidence/2026-12-20_v0.5-EXP1453.md).

For the 20 [checked LINE edges](https://github.com/blussyya/sldprt-research-dump/blob/141109c0c999ec21d32a6a04e57f756b86a28a41/knowledge/evidence/scripts/EXP2054/EXP2054.md)
in `273a8d53`, 13 lie on both untrimmed swept
supports. Seven are disjoint from one of their
literal peers. [EXP-2059](https://github.com/blussyya/sldprt-research-dump/blob/c8c22dac8474a0c8f24f88ba8dfaeedf8c70e372/knowledge/evidence/scripts/EXP2059/EXP2059.md)
rules out the last four by checking for common
roots of the two transverse cubics on each closed
section cell. No finite face domain follows from
the shared-line cases.

### Torus and cylinder trims at tangency

The ordered support normals and stored senses selected the
tested branch for 226 direct edges in ten parts in
[EXP-1454](https://github.com/blussyya/sldprt-research-dump/blob/b90be62d525abe5df29ccc549f00ec919af78361/knowledge/evidence/2026-12-20_v0.5-EXP1454.md).
That test does not certify its terminal points. Preserve
the original T-LIMIT, but check it separately against
both literal supports.

In Original `678a73af` the measured trace error was about
4.63 nm. [EXP-1628](https://github.com/blussyya/sldprt-research-dump/blob/11e4fd7d3c0fbdc55e558b4bd616dda8c5974ee5/knowledge/evidence/scripts/EXP1628/EXP1628.md) puts
all 16 interior chart points within 5.428e-16 m of exact
generator roots. Exact exclusion and existence checks on
the unchanged supports place the two stored tangent LIMITs
and the nearby corresponding vertices about 4.09–4.13 nm
away. Smaller steps cannot make those stored points lie on
the support intersection. In a later sample of 70 mixed
T-LIMITs, [none lies exactly on the literal torus](https://github.com/blussyya/sldprt-research-dump/blob/0c850204a5453c9ff126890ad13b830036ba5859/knowledge/evidence/scripts/EXP1631/EXP1631.md).

In Net `bc6cecd6`, the equal cylinder and torus minor
radii make the two nearby saddle factors
`rho - R = ±(y - y0)`. Support order and EDGE sense
choose a factor. The far vertex, L-LIMIT and chart guide
resolve the remaining half-ray. The chosen radicals stay
real across each saved vertex y interval.
[EXP-1632](https://github.com/blussyya/sldprt-research-dump/blob/303bc68c696c3a09a81672cc1a1e893d8cfe2d6f/knowledge/evidence/scripts/EXP1632/EXP1632.md) proves three continuous
branches and separates all six endpoints from those
branches. Their nearest-distance intervals are in the
evidence. The result does not replace a stored endpoint
or prove an exact finite EDGE at the original vertices.

Do not use the saved chart polyline as the exact curve.
[EXP-1644](https://github.com/blussyya/sldprt-research-dump/blob/911601bd52f772745c1157a4f302b149b35c493a/knowledge/evidence/scripts/EXP1644/EXP1644.md)
bounds the worst nearest distance from those three exact
graphs to their stored chords at 54.62–58.76 µm on EDGE
1293 and 81.79–87.96 µm on the other two. The equal-y
distance is larger. This is a separate error from the
literal endpoint discrepancies.

### An algebraic trim on parallel axes

Use the torus meridian equation on a cylinder generator. For
exactly parallel axes, the two axial solutions differ by the
sign of a square root. The saved EDGE vertices select the sign;
the ordered surface gradients and EDGE sense select the
azimuth interval. In 122 checked edges the radicand has a
strictly positive interval bound along the entire finite arc.
The analytic endpoint-to-saved-vertex discrepancy is at most
2.42e-17 m in those checks. An exact analytic branch does not
require producing a polyline.

A curve LIMIT can lie well beyond the corresponding EDGE
vertex. Trim the selected branch at the actual EDGE vertices,
and keep any reported projection discrepancy separate from the
stored vertex. The general quartic check certifies sampled
positions, not the whole nonparallel edge. Neither method needs
writer triangle order, and float32 output quantization is a
separate operation.
See [EXP-1456](https://github.com/blussyya/sldprt-research-dump/blob/97061c1755e86523bc645c92c0d10946b03b845f/knowledge/evidence/2026-12-20_v0.5-EXP1456.md).


### Nonparallel cuts in the torus meridian angle

The cylinder azimuth may barely change along an EDGE. Use the
torus meridian angle as the free coordinate and solve the
cylinder constraint in the other angle. The saved vertex rays
give the bounds, and the ordered support senses give direction.
A strict derivative and opposite face signs certify a unique
root inside each overlapping box. The stored vertices can also
fit the complementary arc; keep the original sense and use
in-range chart points only as independent checks.
[EXP-1490](https://github.com/blussyya/sldprt-research-dump/blob/38fd498f5a26f46f7b91f3db8052d2baa0539f39/knowledge/evidence/2026-12-20_v0.5-EXP1490.md)
adds 21 scoped finite cuts to the parallel and perpendicular results.


The all-edge sweep binds 303 selected torus/cylinder intersections
to their source supports. Two lack a native vertex pair. On the
newly bound subset, 16 more cuts pass the parallel analytic
check and two more pass the nonparallel meridian chain with
separate vertex bounds. The new prefix-only checks do not
complete their edges.
See [EXP-1493](https://github.com/blussyya/sldprt-research-dump/blob/ee9534d3766934891b6a9f408734500cf6705a8a/knowledge/evidence/2026-12-20_v0.5-EXP1493.md).

### Plane and B-spline trims

With positive rational weights, the signed plane-distance numerator
has the original surface knot vectors. A monotone numerator along
one axis and opposite signs at the two bounds certify one crossing
for all parameters inside the other axis interval. The same test
can follow knot insertion in an endpoint-derived rectangle.
Certifying a root does not prove the saved EDGE uses it: compare
with ordered vertices and any independent chart witnesses.
See [EXP-1457](https://github.com/blussyya/sldprt-research-dump/blob/32d51f022078da1256069fc5a508b6ccc1585c06/knowledge/evidence/2026-12-20_v0.5-EXP1457.md).

### Periodic bands and perpendicular axes

Oriented FIN loops distinguish a torus band from its complement
when both boundaries are full isocircles. Non-simple multi-FIN
boundaries are outside that check. A tangent terminal trace
retains the original vertex; it does not replace it with a
nearby Newton root.
See [EXP-1460](https://github.com/blussyya/sldprt-research-dump/blob/4089def56821c7236d2e57900eb7f5f3e85f3727/knowledge/evidence/2026-12-20_v0.5-EXP1460.md).

An exact perpendicular-axis intersection has a nested square-root
form in the torus meridian angle. The checked signs and full
interval bounds cover 25 independent EDGE cuts; 23 more have only
a certified prefix. The gap to a saved vertex does not bound the
shape of a missing segment.
See [EXP-1461](https://github.com/blussyya/sldprt-research-dump/blob/d03ef0d0c51335ca9a89ef1e1e9ad7dbe8471697/knowledge/evidence/2026-12-20_v0.5-EXP1461.md).

In the 70 checked mixed-limit edges, the short final bridge to the
original vertex stays within 3.296e-14 m of each analytic support by
directed interval arithmetic. This is below the owning body's
stored 1e-8 m resolution. It does not bound distance to a common
intersection where the source vertex lies off the exact supports.
See [EXP-1462](https://github.com/blussyya/sldprt-research-dump/blob/dc5a9ca928ea2f455145e7b22b1ec0b95363d479/knowledge/evidence/2026-12-20_v0.5-EXP1462.md).

[EXP-2052](https://github.com/blussyya/sldprt-research-dump/blob/271cbcb915b4a3b62792e0fbb6e9e4bd76b6d640/knowledge/evidence/scripts/EXP2052/EXP2052.md)
checks two saved ELLIPSE edges on perpendicular
cylinders with skew axes and unequal radii.
No plane can contain an open common arc on those
unchanged carriers. A different planar ellipse
frame or trim cannot fix that source geometry.
A nonplanar intersection remains untested.

### Plane and cone conics

Use the stored f64 half-angle sine and cosine, plus the cone axis
and plane normal. Project the cone apex onto the plane and choose
the planar x axis along the projected cone axis. The restriction
is a quadratic of form `lambda*x^2 + y^2 + 2*M*x + Q = 0`.
Test the sign of lambda from the exact input words. Keep the native
cone sheet, the hyperbola component where applicable and the
directed vertex interval. All 1,460 admitted edges passed this
analytic branch check. Two source vertex discrepancies exceed
1 nm but lie within their own stored tolerances; preserve them.
See [EXP-1463](https://github.com/blussyya/sldprt-research-dump/blob/4610552632fe249ee4c9eb6f34b56221125713f0/knowledge/evidence/2026-12-20_v0.5-EXP1463.md).

### Segmented periodic face boundaries

Full isocircles can be split into many FINs without changing their
band winding. On a cylinder, closed hole loops remove occupied
axial intervals. Nine checked faces admit 44 holes; one requires
two separate occupied axial intervals at some azimuths. Analytic
FIN height extrema check each open cell. Event grouping and
on-boundary queries retain separate tolerances.
See [EXP-1466](https://github.com/blussyya/sldprt-research-dump/blob/a9142a068e43107635657fe14ba3651123c6032a/knowledge/evidence/2026-12-20_v0.5-EXP1466.md).

### Cylinder pairs and turning intersections

A cylinder generator intersects a second nonparallel cylinder
by a quadratic. On regular intervals, bound the radicand and
choose the root from the actual EDGE vertices. A stored H point
can seed an untrimmed closed component. The two roots may join
at exact azimuth extrema; use the analytic zeroes to join the
branches and apply both support senses and the EDGE sense to
the directed phase. The three scoped checks admit 886 of 901
edges. The rest retain uncertified intervals or discrepancies.
See [EXP-1467](https://github.com/blussyya/sldprt-research-dump/blob/66fa512e64d8745d69a664d1a3f9df97fcf20986/knowledge/evidence/2026-12-20_v0.5-EXP1467.md),
[EXP-1472](https://github.com/blussyya/sldprt-research-dump/blob/17691520a8923fb9003c3072635aa439158a6840/knowledge/evidence/2026-12-20_v0.5-EXP1472.md)
and [EXP-1474](https://github.com/blussyya/sldprt-research-dump/blob/34c5b5dbfdc12953855dfa1143d30b905ce1541b/knowledge/evidence/2026-12-20_v0.5-EXP1474.md).

[EXP-2045](https://github.com/blussyya/sldprt-research-dump/blob/d9f15662fc647fcacb0185e1f77538f6000e9b30/knowledge/evidence/scripts/EXP2045/EXP2045.md)
checks two saved torus sectors with planar caps.
One entire meridian rim lies on the literal torus;
the other has a strict nonzero quartic witness.
That second circle cannot share even an open arc
with the stored torus. The proof keeps its saved
nonunit frame and does not infer a corrected rim.

[EXP-2064](https://github.com/blussyya/sldprt-research-dump/blob/466ef22deaea41b9db0c98c243f214a1dfa9946e/knowledge/evidence/scripts/EXP2064/EXP2064.md)
finds three native spline edges on paired cylinder
faces whose two exact support equations share no
root on their 20 closed knot cells. Neither support
contains an open interval of the saved curves.
The check does not exclude cylinder intersections
away from those curves.

### Plane and torus EDGE direction

On the checked plane-torus components, the same vertices can
be connected by a direct arc or through two root mergers.
Ordered support gradients, support senses and EDGE sense select
the direct finite interval for 114 edges. Flipping either
support sense or just the EDGE sense selects the complement.
A chart belongs to the curve: 521 interior chart points lie
on the complementary component path, outside the chosen edges.
See [EXP-1470](https://github.com/blussyya/sldprt-research-dump/blob/6424316d7fea6bf42a578e117b727a1e060f0512/knowledge/evidence/2026-12-20_v0.5-EXP1470.md)
and [EXP-1473](https://github.com/blussyya/sldprt-research-dump/blob/1093675f3494899f4db5bf68f2264ac038ae93f8/knowledge/evidence/2026-12-20_v0.5-EXP1473.md).


For these cuts, use the major-angle endpoint rays and include
the extrema of the radial projection onto the plane normal
unless the orientation rules them out. The minor-angle
discriminant is concave in that signed projection. Directed
interval arithmetic on the original words proves both roots
stay separate throughout the cut, and the endpoints select
one continuous root. Keep the actual vertex words even where
they differ from the analytic branch.
See [EXP-1484](https://github.com/blussyya/sldprt-research-dump/blob/c17a1f0a390b5bc5b81ca3f68237260a010eba4d/knowledge/evidence/2026-12-20_v0.5-EXP1484.md).


Opposite endpoint roots need a different cut. For four checked
Net edges the stored directions choose one simple discriminant
zero within a shared angular window. Follow the first branch
to that merger and return on the other root. The reversed
direction reaches the other merger. Keep this rule scoped
to strictly positive endpoint discriminants and verified signs;
a tangent or ambiguous endpoint still refuses.
See [EXP-1496](https://github.com/blussyya/sldprt-research-dump/blob/6e652153557c3e1487f8400c6deb1b21a0d81295/knowledge/evidence/2026-12-20_v0.5-EXP1496.md).


Near a root merger, compare the exact signs of the algebraic
discriminant and minor-angle root label. Both can be written
as a rational term plus a rational multiple of the square
root of the vertex's transverse squared distance to the torus
axis. When the terms oppose, compare their squares and keep
exact zeros. A zero root label can coexist with a negative
discriminant and does not put the stored point on a tangent.
This admitted 50 additional directed one-merger cuts without
moving the native vertices.
See [EXP-1497](https://github.com/blussyya/sldprt-research-dump/blob/872c861b44394116c6b3896cdb6c02e043312236/knowledge/evidence/2026-12-20_v0.5-EXP1497.md).


Nine additional exact-sign intervals stay on one root and do
not reach an angular extremum of the radial projection. Their
endpoint discriminants bound the full selected interval.
Seven meet the stated stored-vertex comparison. The other
two keep a measured 2.773 nm discrepancy to the analytic
projection at the saved vertex ray; do not move the vertex
or treat that read as an export tolerance.
See [EXP-1500](https://github.com/blussyya/sldprt-research-dump/blob/3a0d66439c1452c1434d489abd7be0797870f124/knowledge/evidence/2026-12-20_v0.5-EXP1500.md).


A strictly negative discriminant at a stored vertex rules out
a real intersection at that vertex ray. In 129 checked cases
the other vertex's native direction selects a unique terminal
merger. The merger and saved vertex differ by a provably nonzero
distance even when the difference is much smaller than the
recorded body resolution. None of these cases has a typed T
LIMIT to independently identify the merger with the stored EDGE
end. Keep the vertex and analytic wing separate.
See [EXP-1502](https://github.com/blussyya/sldprt-research-dump/blob/fc73975c2bcd8a936876ea740ed1975618bcabca/knowledge/evidence/2026-12-20_v0.5-EXP1502.md).

Two distinct plane/torus roots can be equally close to an archived vertex.
[EXP-1504](https://github.com/blussyya/sldprt-research-dump/blob/50f3876c780d9abc0c9bdca2ed0d80c5ddc54828/knowledge/evidence/2026-12-20_v0.5-EXP1504.md) proves that tie at 121 endpoints of 113 edges.
The two roots are 0.0173 to 0.6304 nm apart. None of the checked
FINs or T limits selects a side. Do not pick a root by distance
alone.

### Rolling-ball sections and nearby blend clips

On 69 checked constant-radius blends, the ellipse spine is
offset by the stored radius from both supports. Circular
section FIN centres lie on the spine but need not equal saved
LIMITs. On ten checked sections, a neighbouring blend boundary
cuts an endpoint short of its nominal support contact. Use the
actual native EDGE vertices and the FIN sense to retain the
clipped arc. This does not reconstruct the whole blend patch.
See [EXP-1471](https://github.com/blussyya/sldprt-research-dump/blob/8fd7349e86105243de033976cf0fb955b9bc615b/knowledge/evidence/2026-12-20_v0.5-EXP1471.md).

### Cone and cylinder cuts

Intersect either analytic generator with the other support.
Choose the root from the native EDGE vertices and preserve the
positive-radius cone sheet throughout. When the axes are exactly
parallel, radial distance to the cone axis is constant along the
cylinder generator. The axial cone position follows directly.
The scoped test admits 123 of 125 edges.
See [EXP-1476](https://github.com/blussyya/sldprt-research-dump/blob/460ee6ca06ff9d2557ad5d73c438567bf11820b2/knowledge/evidence/2026-12-20_v0.5-EXP1476.md).


### Cylinder and swept-section cuts

For section point Q and stored sweep direction d, solve the
cylinder equation on the generator Q+td. Keep the native axis
in the vector equation, including where it is not exactly
perpendicular to d. The actual vertex chooses the sign of
the radial projection on the generator. Positive-weight
homogeneous control words bound the discriminant after exact
knot insertion on the finite interval. The bound separates
both roots; it does not make an off-support stored vertex exact.
See [EXP-1485](https://github.com/blussyya/sldprt-research-dump/blob/3a7f69edf560392d10a4ef6dbbdc658b236f19ae/knowledge/evidence/2026-12-20_v0.5-EXP1485.md).


An apparent opposite endpoint sign can come from a rounded
vertex past the real-root interval. On two checked edges,
the exact homogeneous discriminant has one terminal zero.
The first branch reaches the merger; the second vertex does
not establish a second wing. Retain the saved vertex and use
the analytic terminal bound only where it is certified.
See [EXP-1487](https://github.com/blussyya/sldprt-research-dump/blob/666a2910da9a3beecf5953b7e4cc6f7284ef81af/knowledge/evidence/2026-12-20_v0.5-EXP1487.md).


### Literal plane and cylinder supports of a blend spine

The analytic co-support is normally the owning blend operand
opposite the stored boundary selector. The pointer check keeps
six cylinder exceptions and six separate FIN-incidence exceptions.
For a checked constant-radius subset, the native spine has a
literal plane or cylinder at the signed normal offset from the
boundary co-support. Read its own support pointers rather than
assuming the spine operand slot equals the face operand slot.

Use the original signed radius word with the analytic support
sense. The checked cylinder axes are exactly coaxial and the
plane normals exactly parallel. Most literal shift differences
are nonzero at the stored binary64 values; keep both definitions.
This identifies a full support relation, not finite blend cuts.
See [EXP-1491](https://github.com/blussyya/sldprt-research-dump/blob/07bcb64b2dde26b5a56dbca0ddaeb2df7ebdca07/knowledge/evidence/2026-12-20_v0.5-EXP1491.md)
and [EXP-1492](https://github.com/blussyya/sldprt-research-dump/blob/8a38d3162b168a8c50821c061ec6f07e4ed0b345/knowledge/evidence/2026-12-20_v0.5-EXP1492.md).

### B-spline offsets and nested boundaries

The checked B-spline offset multiplies the stored distance by
the basis sense and the normalized derivative cross product.
Source support agreement does not identify a finite EDGE.
The finite continuation is sampled; it does not certify
uniqueness between samples. Two duplicate saves share a contrary
chart witness.
See [EXP-1477](https://github.com/blussyya/sldprt-research-dump/blob/d75e094b27f29a240f754c2befe9663df460fc38/knowledge/evidence/2026-12-20_v0.5-EXP1477.md).


Six checked nonrational offset cases now have continuous
unique-root certificates over their native vertex parameter
spans. Crop the original spline derivative nets to each box.
Check the normalized cross term and its derivative,
opposite signs on the box faces, and a shared root in each
bracket overlap. An offset sign flip can also yield a root
chain; its endpoints miss the stored data by about 4 mm in
the control. The archived vertex agreement is a separate
selection guard.
[EXP-1503](https://github.com/blussyya/sldprt-research-dump/blob/ee229013b348491b7244bebd6fa08b3a361a4db9/knowledge/evidence/2026-12-20_v0.5-EXP1503.md)
does not extend the result to a full offset face.

On 348 checked BLEND_BOUND/offset edges, the boundary selector
is the other operand index from the matching offset support.
Eight distinct node pairs have identical native parameters,
rather than the same pointer. The opposing FINs and exact
support joins do not prove the entire blend patch.
See [EXP-1478](https://github.com/blussyya/sldprt-research-dump/blob/ba5383506b9c403af6e880aa877d9ccf86061848/knowledge/evidence/2026-12-20_v0.5-EXP1478.md).

[EXP-1974](https://github.com/blussyya/sldprt-research-dump/blob/7cf523b07e56b2bf82859259ef1833b36065352d/knowledge/evidence/scripts/EXP1974/EXP1974.md)
reads a signed big-endian short. Its bound surface
is support index `1 - boundary` in the ordered
blend array. The owning INTERSECTION independently
names that exact surface in four Original and 14 Net
cases. Direct indexing fails all 18.

Read the two rolling-ball range words in the order of
the base supports, not the order of the spine's
surface array. A negative surface sense reverses the
normal-offset direction. [EXP-2029](https://github.com/blussyya/sldprt-research-dump/blob/8e2bdca324e8df0b6e25b9c40e65832724284ba3/knowledge/evidence/scripts/EXP2029/EXP2029.md)
reproduces two radius coefficients exactly and checks
four held-out signed cylinder pairs at the stored
coefficient level. The paired Original cones' literal
axis lines differ from the base axes. The complete
carrier test in EXP1980 still refuses the whole pairs.
The saved offsets do not establish an exact blend patch.

The [range check](https://github.com/blussyya/sldprt-research-dump/blob/bdafc4f372d50718c6606f05235e4b3f6d9b53e6/knowledge/evidence/scripts/EXP1980/EXP1980.md)
finds an exact signed cylinder radius difference
for both checked Original blends. Neither full
ordered support pair is verified. The two corresponding
cone axes are not coaxial, and the checked meridian
comparison misses the stored rounding cells. Keep
the 32 range bytes coarse; a cylinder match is not
a finite blend or an order witness for an equal pair.

[EXP-2073](https://github.com/blussyya/sldprt-research-dump/blob/ac4e35bacc13abe8a2de446d7d9cb3775daeb861/knowledge/evidence/scripts/EXP2073/EXP2073.md)
checks the ordered cylinder slots in a code-3
CHART companion. Three Net parameter rows have
joint angle, axial and XYZ rounding-cell
witnesses. Two others match the axial word but
have disjoint radial intervals. The four
nonunit Original frames stay coarse. The extra
terminal tuple does not identify a finite cut.

[EXP-2079](https://github.com/blussyya/sldprt-research-dump/blob/c487e5671aaf3f64fe67a64db1008b693ecf8df7/knowledge/evidence/scripts/EXP2079/EXP2079.md)
checks the ordered spline-side parameters of four
code-4 intersections in one Original frame. In
2,114 of 2,147 rows, the full saved UV rounding
box cannot reproduce the saved XYZ box under
the literal spline interpretation. Thirty-two
central misses are not decided over their boxes,
and one row fails the domain check. Five ends
still fail the spline test despite their exact
stored LIMIT/CHART XYZ copy. Do not infer a new
parameter field or finite trim from these rows.

Seven [plane and spline chart rows](https://github.com/blussyya/sldprt-research-dump/blob/01e08416fb638bad0212c0a15c3565d6c7d641ee/knowledge/evidence/scripts/EXP2084/EXP2084.md)
have exact solved parameters and saved XYZ
rounding-cell witnesses on their literal spline
only in its stored extended domain. Each lies
outside the original interval. That comparison
corroborates those ordered words, not an
instruction to extend a finite trim. None of the
same-domain centre tests supplies a joint witness.

[EXP-2097](https://github.com/blussyya/sldprt-research-dump/blob/3a0d3c31a315cbf41a910e0a0ea87912f1f59eb9/knowledge/evidence/scripts/EXP2097/EXP2097.md)
proves the observed fixed-V boundary is the
only plane-contact trace on each of the seven
checked spline strips. The equality holds over
all ten original and 23 explicitly extended U
span uses. It certifies the literal carriers.
In the same seven edges, [EXP-2090](https://github.com/blussyya/sldprt-research-dump/blob/2e9ceecb76eb89caf42c40efca46fc3f14fa0112/knowledge/evidence/scripts/EXP2090/EXP2090.md)
finds null FIN curve slots and no saved LIMIT
equal to either actual FIN endpoint. Three edges
also have a strict off-plane endpoint witness.
A whole support trace does not choose a finite
native cut or extend the original interval.
[EXP-2100](https://github.com/blussyya/sldprt-research-dump/blob/612960ef61d4e528495d4423a59ebdaffc425d8c/knowledge/evidence/scripts/EXP2100/EXP2100.md)
also excludes the other 12 actual FIN endpoints
from that exact common trace in both intervals.
They lie on the literal plane but do not occur
on the fixed-V spline. Seven reconstructed
controls recover the expected exact parameters.

A code-4 swept chart supplies a different witness.
[EXP-2107](https://github.com/blussyya/sldprt-research-dump/blob/fc4c185b1b00c5a26a6e5a27762a7d48137ddcbe/knowledge/evidence/scripts/EXP2107/EXP2107.md)
finds four exact terminals in one code-11000
optional frame. Evaluate the literal rational
section and add the stored V times the unit sweep
direction. At each saved U the plane gives the
same exact V, and the evaluated position equals
both the saved XYZ and its own L LIMIT. An
independent basis sum agrees with de Boor.
The other chart rows do not establish a shared
role for their coarse words. Saved terminals
alone do not bind actual FIN endpoints.

[EXP-2108](https://github.com/blussyya/sldprt-research-dump/blob/ece4faf53a9a8090dee8e60801ea8127d815ce1f/knowledge/evidence/scripts/EXP2108/EXP2108.md)
rereads the four actual attached EDGE records.
One has a simple exact finite path: lift the
unchanged rational section along the unit sweep
to the literal plane at each U. Its ten spans
join exactly and have no self-crossing. Both
ordered FIN points equal the two clamped ends
and their saved L LIMITs; both attached loop
vertex walks close. Its final saved UV still
does not evaluate to the final saved XYZ.
Three other edges retain literal endpoint
conflicts. The proof is local to one optional
frame and does not certify either FACE or BODY.

The [ordinary primary scope](https://github.com/blussyya/sldprt-research-dump/blob/9371dfea130fca29ce5487e8055ce96e879fe130/knowledge/evidence/scripts/EXP2113/EXP2113.md)
is different. It has seven direct swept-plane
INTERSECTION EDGEs; only five bind their declared
supports to both attached faces. Each such edge
has an actual FIN point off its plane. Four
spline-profile edges also have no exact projection
root for either actual FIN point, even though both
saved L LIMITs lie exactly on the plane. The
ordinary first transmit in the file with the
optional positive is empty. The five [wrapped
primary cases](https://github.com/blussyya/sldprt-research-dump/blob/901b50b2c90d4bafe2a660204cad18e13ff250378/knowledge/evidence/scripts/EXP2117/EXP2117.md)
also refuse: both actual FIN points and both
stored trim points miss the complete saved sweep
in every case.

[EXP-2111](https://github.com/blussyya/sldprt-research-dump/blob/80f602b2a1011da1405b851e0fcfa388595c689a/knowledge/evidence/scripts/EXP2111/EXP2111.md)
tests 150 direct swept-cylinder EDGEs in one
selected code-13000 body. Two exact spline
evaluators reproduce 110 chart positions from
the saved sweep parameters. None lies on its
literal cylinder, and all 300 actual FIN endpoint
uses miss the opposing carrier. Twenty-two
FIN rounding boxes exclude the fixed cylinder.
The other 278 boxes admit a cylinder point while
their stored centres still miss. That does not
give a joint sweep-and-cylinder point or a trim.

[EXP-2109](https://github.com/blussyya/sldprt-research-dump/blob/ece4faf53a9a8090dee8e60801ea8127d815ce1f/knowledge/evidence/scripts/EXP2109/EXP2109.md)
adds literal cylinder XYZ-cell exclusions to
a native spline UV-cell check. All 2,147 joined
rows fail at least one necessary condition.
Four independent rows admit a cylinder point
in their saved cells, but have no joint spline
witness. A cylinder-only witness cannot locate
a spline trim or identify its saved parameters.

[EXP-2106](https://github.com/blussyya/sldprt-research-dump/blob/09d4679510de4feb592517ac93215842cf052359/knowledge/evidence/scripts/EXP2106/EXP2106.md)
finds eight XYZ rounding cells containing exact
points on both an unchanged plane and cone in one
other frame. This is a point-existence result
inside each cell, not equality to the saved
centre or evidence for continuous finite trims.

[EXP-2116](https://github.com/blussyya/sldprt-research-dump/blob/2c9f122f47d48a6313d809e9902f386ca7065b93/knowledge/evidence/scripts/EXP2116/EXP2116.md)
finds one ring-torus and cylinder chart cell with
a joint point under each of two explicit cylinder
interpretations. An exact square-root branch stays
inside the saved XYZ box while the torus residual
changes sign. The two interpretations need not
give the same point. The saved centre equals one
actual FIN point, and both actual FIN points remain
off the literal supports. The calculation does not
repair an endpoint or assign a sampled UV word.

In the [archived owner census](https://github.com/blussyya/sldprt-research-dump/blob/f5c727a7fc5252b9bbef4c03c6f7f6f635a6b14f/knowledge/evidence/scripts/EXP2123/EXP2123.md),
236 of 269 coarse chart records bind to the same
two physical face supports. Only 14 of the 232
with two actual POINTs match both stored XYZ and L
LIMIT endpoints. Test the actual loops and surface
IDs rather than following a chart by type alone.

Four [declared and incident cone pairs](https://github.com/blussyya/sldprt-research-dump/blob/1078e8c0bdad8a5cb6b8e4546c163373d1d378ed/knowledge/evidence/scripts/EXP2124/EXP2124.md)
share their literal origin and axis but differ in
radius and angle. They meet at one exact ring.
All saved chart boxes miss that ring's axial
height, and every actual FIN point misses both
cones. Rebinding an owner does not choose an
exact endpoint or fix the stored chart.

The [blind-bore primary control](https://github.com/blussyya/sldprt-research-dump/blob/f5c727a7fc5252b9bbef4c03c6f7f6f635a6b14f/knowledge/evidence/scripts/EXP2121/EXP2121.md)
has three exact cone-to-cylinder join rings and
three actual isolated apex FIN loops. The saved
tip POINTs miss their literal cones. Each exact
mathematical apex needs an X coordinate whose
reduced denominator has an odd factor, so no
binary64 word equals it. The mouth rings also
miss their cap plane. Complete topology does not
remove those geometry conflicts.

The [broader apex census](https://github.com/blussyya/sldprt-research-dump/blob/517a7c0d50a95b3df17fa2700ddd6fddfc6ebe5b/knowledge/evidence/scripts/EXP2130/EXP2130.md)
finds 700 non-dyadic mathematical apex points
among 734 admitted isolated loops. The other 34
are exact saved POINTs. [The placement audit](https://github.com/blussyya/sldprt-research-dump/blob/0df6a99751e8b3af6391cf8a98c7334899ed60ee/knowledge/evidence/scripts/EXP2131/EXP2131.md)
compares each recorded point with the nearest
possible binary64 point. Of the 700 non-exact
points, 276 attain that minimum distance and 424
do not. The VERTEX and FACE precision words are
literal null. The BODY resolution is separately
stored and does not supply an acceptance rule.

[EXP-2085](https://github.com/blussyya/sldprt-research-dump/blob/75e72f54555f4971526dfac8a96daea17141d1b9/knowledge/evidence/scripts/EXP2085/EXP2085.md)
checks a code-4400 body with four literal null
primary EDGE slots. Both attached FIN records
at each seam contain typed curves on their own
surfaces. All eight unchanged endpoint uses
miss their opposing analytic carrier before a
p-curve is evaluated. Selecting one of the saved
FIN curves cannot remove that conflict.

### Cone intersections and conflicting stored circles

Of 696 checked vertexless edges whose saved CIRCLE radius and
literal cone disagree, [257 cone-plane contacts](https://github.com/blussyya/sldprt-research-dump/blob/303126cb5b66d10cc71db789d1cc204eb2a8b4df/knowledge/evidence/scripts/EXP2137/EXP2137.md)
have an exact common circle at the saved centre with another
radius. A further [405 circles](https://github.com/blussyya/sldprt-research-dump/blob/62b0e99eed0c9b683296152c5f85fe749fd7d13d/knowledge/evidence/scripts/EXP2138/EXP2138.md)
have a different axial height. The two nonparallel plane cases
have [complete ellipses](https://github.com/blussyya/sldprt-research-dump/blob/03e731db50f482464bff0d7cac8b3af0c2858094/knowledge/evidence/scripts/EXP2140/EXP2140.md).
Another [21 cylinders with offset parallel axes](https://github.com/blussyya/sldprt-research-dump/blob/3e1e8430d9a052a300a0dab1013054ed370573df/knowledge/evidence/scripts/EXP2141/EXP2141.md)
give simple nonplanar loops. Their two radial branches meet at
both axial extrema. Both checked frame interpretations agree on the shown
positive-nappe intersection in all 685 cases.

The 11 nonunit cylinder frames need an explicit interpretation.
[Ten coaxial cases](https://github.com/blussyya/sldprt-research-dump/blob/6fc7c54083fc503fbe964ed773d1650165d13c3a/knowledge/evidence/scripts/EXP2145/EXP2145.md)
give a circle in the axis-line model and a nonplanar loop in the
raw affine model. The remaining [oblique case](https://github.com/blussyya/sldprt-research-dump/blob/cfc4368aa42e313c872cfa1aec0d6fcdcf8ae74b/knowledge/evidence/scripts/EXP2146/EXP2146.md)
has a different exact positive-nappe loop in each model. The
checks do not pick a cylinder rule for nonunit frames.

Each tested archived circle lies off the saved cone throughout.
The exact support intersections therefore demonstrate what
the carrier equations permit, not what the unchanged archived
EDGE, bounded FACE or BODY represents. A reader can preserve the
original curve and both support records even where it cannot
certify a consistent finite boundary.

### Exact miter branches and saved ring conflicts

Two [correlated miter saves](https://github.com/blussyya/sldprt-research-dump/blob/591d381af87f4eb08a51e8be0f3e95978851f6ad/knowledge/evidence/scripts/EXP2148/EXP2148.md)
have four distinct exact half-ellipse boundaries on their
unchanged cylinder supports. Each alternative joins the original
FIN points and agrees with both FIN senses. The archived ellipse
has a different major radius, outside the closest binary64
encoding of the required irrational value. The exact alternative
does not preserve that archived curve.

In the [974-edge direct-ring check](https://github.com/blussyya/sldprt-research-dump/blob/fe4ac142e0c28d03ec2e158f57b63e3eea3dbf7c/knowledge/evidence/scripts/EXP2156/EXP2156.md),
415 saved CIRCLEs had exact full-locus inclusion on both actual
supports under the unit-frame guards. Rechecking both unit and
nonunit frames with [three separate model combinations](https://github.com/blussyya/sldprt-research-dump/blob/c725aba1da31707856c6acac96b465dc4d616cf0/knowledge/evidence/scripts/EXP2160/EXP2160.md)
finds 643 ring-to-FACE uses whose strict mismatch survives
all three. Each of the 83 selected ring-only candidates has
at least one of those common failures. This is a scoped native
geometry refusal rather than a general file failure rate.

A [selected-source radius witness](https://github.com/blussyya/sldprt-research-dump/blob/8a9b05eb24d090f7251ca6d33148c08778a6263e/knowledge/evidence/scripts/EXP2155/EXP2155.md)
joins two RF words to a unique actual FACE and its literal
CYLINDER radius or TORUS minor radius. The other 29 Net and
all 221 Original words identify no unique selected face under
the same test. Read selection from the independent archive
metadata; do not choose a body by radius alone.

At those shared conflicts, the [local precision slots](https://github.com/blussyya/sldprt-research-dump/blob/564ebce136ad913691f707d1552d58a075964308/knowledge/evidence/scripts/EXP2162/EXP2162.md)
are null on both the EDGE and FACE. An [independent rounding
test](https://github.com/blussyya/sldprt-research-dump/blob/564ebce136ad913691f707d1552d58a075964308/knowledge/evidence/scripts/EXP2164/EXP2164.md)
still excludes a common radius for 151 coaxial cylinder uses
and a plane incidence in 56 cases even with both normals
allowed to vary in their source rounding cells. Another 102
plane uses admit a local in-cell incidence, not a consistent
whole geometry. The default BODY number does not remove any
literal source conflict or define an output tolerance.

Among [237 exact directed CIRCLE arcs](https://github.com/blussyya/sldprt-research-dump/blob/70f595475b174f134a1dc1c50c8c2fc296d0524a/knowledge/evidence/scripts/EXP2166/EXP2166.md),
both actual saved FIN points lie on the literal circle and
both attached supports contain the complete circle. The
stored reciprocal senses agree on the simple arc. These local
proofs do not settle the other edges. In [one mixed source](https://github.com/blussyya/sldprt-research-dump/blob/318d3c771b51672b1f29d0576afd4d9009487ec8/knowledge/evidence/scripts/EXP2171/EXP2171.md),
all eight circles pass, while 14 complete LINE uses either
cross their literal plane once or miss it entirely.

The [shared-plane rounding check](https://github.com/blussyya/sldprt-research-dump/blob/65fece558eb6c5cb04032f634da42c863e13e845/knowledge/evidence/scripts/EXP2168/EXP2168.md)
finds four groups whose rings admit an in-cell plane one
at a time but cannot share a single such plane. Each centre
and the shared origin gets its own saved coordinate box.
The shared normal gets one box, not a separate choice for
every edge. The inference does not replace a stored plane.

### Literal offset trim disagreement

Keep the 2D chart sense separate from the basis surface sense.
On two checked rational offset faces, six paired FIN records
have separate trim charts rather than a primary EDGE curve.
[EXP-1618](https://github.com/blussyya/sldprt-research-dump/blob/8026465c9984ccbd52909a920d5fc6e47ce9b888/knowledge/evidence/2026-12-20_v0.5-EXP1618.md)
checks their saved parameter rectangles and four in-domain
endpoints against literal opposite cylinder supports.

[EXP-1621](https://github.com/blussyya/sldprt-research-dump/blob/c1dfeb34bbee7c20af1e3da2e2ede9dde2c69269/knowledge/evidence/2026-12-20_v0.5-EXP1621.md)
bounds the whole saved chart of EDGE 7055 rather than only its
endpoints. The maximum distance to the full opposite cylinder
is strictly between 3.288 and 3.353 pm. A separate rational
reader checks the same polynomial construction
([EXP-1622](https://github.com/blussyya/sldprt-research-dump/blob/77906cb2a32e0ced7b0c33ad3a955959fe7e887d/knowledge/evidence/2026-12-20_v0.5-EXP1622.md)).
These exact statements do not authorize an approximation, set
a tolerance, or certify the finite face.

### Offset cuts at interior knots

[EXP-1507](https://github.com/blussyya/sldprt-research-dump/blob/6f4c2d25863088c850fa5e267cc69b0983272544/knowledge/evidence/2026-12-20_v0.5-EXP1507.md) proves unique local root chains for 37 of 38 selected
original Config-0 edges with in-cut chart corroboration. Keep the
source vertex unchanged: its measured displacement from the
certified root reaches 0.1854 nm. The boxes certify the selected
cut, not all intersections of those surfaces.

On the refusal, f666f342 edge 11249, the one-sided base derivatives
and normals differ. Both plane residuals are strictly positive
through the checked near-knot range. There is no root to join in
that range; this does not exclude another branch elsewhere.
See [EXP-1509](https://github.com/blussyya/sldprt-research-dump/blob/727aef4927000cacc4838517a2199ca331f87423/knowledge/evidence/2026-12-20_v0.5-EXP1509.md).

A separate cohort has no CHART point inside the selected cut.
[EXP-1512](https://github.com/blussyya/sldprt-research-dump/blob/551f6b1944126c136bbed43f04f29d7c5d5f54fb/knowledge/evidence/EXP1512.md) proves 145 more oriented local root chains with two
matching ordered root signs each. The source-vertex displacement
is bounded separately; nearby out-of-cut samples are not in-cut
corroboration. At the two remaining knots, f666f342 edges 1682 and
11522, both one-sided roots exist but differ by at least
5.8293396e-17 m. A common base boundary does not establish a common
offset root. See [EXP-1514](https://github.com/blussyya/sldprt-research-dump/blob/69056f90bc2657d188fd8e9979f6997c3c469710/knowledge/evidence/EXP1514.md).

### Raw rational spline controls

Keep the original homogeneous coordinates and weights. Derive
Euclidean controls as a separate numerical representation.
Dividing by the weight and recombining changes 448 binary64
words in the checked records. With positive weights and
unchanged knots, the whole spline's mathematical displacement
from that normalization is bounded by the largest control
displacement; the checked maximum is 3.0943e-17 m. This is
not a bound on export or floating evaluation error.
See [EXP-1479](https://github.com/blussyya/sldprt-research-dump/blob/8d7f076cf7d0955c74e190448305380c7d189e0f/knowledge/evidence/2026-12-20_v0.5-EXP1479.md).

### Counted knot sequences

Read the distinct-knot count in NURBS_SURF or
NURBS_CURVE before expanding the linked arrays.
The guarded records have a finite increasing prefix
whose multiplicities produce a clamped spline.
Ninety-four knot directions in six parts have an
extra one or two null/zero pairs after the prefix.
Retain those words separately; they add no knots.
[EXP-1617](https://github.com/blussyya/sldprt-research-dump/blob/601e1f0fc65fe01ac4138f8d9103fa9f6a0b6f29/knowledge/evidence/2026-12-20_v0.5-EXP1617.md)
recovers two rational offset basis domains without
extrapolation. None of their five source cells can
contain an open plane or cylinder patch. The finite
offset faces are not proved by that check.

[EXP-1733](https://github.com/blussyya/sldprt-research-dump/blob/0fda9369ceec310325b83535e7b38b2fad1a22fe/knowledge/evidence/scripts/EXP1733/EXP1733.md)
compares the SURFACE_DATA intervals to the effective
domain from the counted and expanded NURBS knots.
In 842 native surfaces, 16 saved original U intervals
lie inside the knot domain and 113 saved extended V
intervals reach past one endpoint. Keep the declared
ranges separate from the domain supported by those
knots. Agreement does not recover the face trim.

[EXP-1736](https://github.com/blussyya/sldprt-research-dump/blob/b89187999c8b59fcd13d3ccd12574fb551709475/knowledge/evidence/scripts/EXP1736/EXP1736.md) compares literal
spline seam boundaries under two exact basis evaluations.
Two have equal positions and first derivatives, but a
second derivative differs. Two other periodic-V surfaces
do not have equal literal boundary positions.

[EXP-1743](https://github.com/blussyya/sldprt-research-dump/blob/01d017a65067272a0b49843d3663ccafe2b618db/knowledge/evidence/scripts/EXP1743/EXP1743.md) traces the latter
faces to selected Config-0 BODY 2 in `7920fd2d`. On each
face, one stored UV trim crosses the full V domain at an
interior U. Its two exact composed 3D endpoints differ
despite identical saved wrapper endpoints. The other trim
lies below the literal U domain and was not evaluated.
Neither a substitute support nor an exact closure rule
was established. The periodic flag alone does not authorize
wrapping, replacing a curve, or moving an endpoint.

[EXP-1899](https://github.com/blussyya/sldprt-research-dump/blob/81b10e8ff3f2161ef9e05ee5952bc261fc745329/knowledge/evidence/scripts/EXP1899/EXP1899.md)
checks the whole transverse knot cell of both code-5000
faces. An exact sign persists through the cell for
one component of position and each of the first two
derivatives, so no matching U gives seam equality.
Two other faces agree in position and first derivative.
On the Original face, each of the 138 transverse cells
has a second-derivative counterexample. The local
mismatches do not select another periodic interval.

Read [the eight spline interval marker
bytes](https://github.com/blussyya/sldprt-research-dump/blob/451a97c6c589fb0d5a19c02f4629cbe362f6db01/knowledge/evidence/scripts/EXP1808/EXP1808.md) separately from their numeric
endpoints. A B byte does not require equality
to the native knot bound. P repeats on two Net
periodic surfaces with exact seam failures.
[Form and self-intersection codes](https://github.com/blussyya/sldprt-research-dump/blob/1bcf27c977d118e6f5e130b682a22bcb5be8303f/knowledge/evidence/scripts/EXP1809/EXP1809.md)
are saved enum bytes; the checked control grids
all have affine rank three, so that rank alone
does not distinguish the form codes or settle
closure.

[EXP-1821](https://github.com/blussyya/sldprt-research-dump/blob/cc20cb92291265b4240e3fbb5731963703674fe7/knowledge/evidence/scripts/EXP1821/EXP1821.md) reads the remaining four
original/extended interval fields even where a value
does not equal the native knot bound. The historical
reference describes extension, so equality to the
native knots is not the field definition. The saved
D marker also does not prove an exact collapse:
[EXP-1827](https://github.com/blussyya/sldprt-research-dump/blob/2a9e286e5effe69c58ae98b2de2ae125cc616497/knowledge/evidence/scripts/EXP1827/EXP1827.md) finds eleven collapsed Original
boundaries and nine with nonzero literal variation.

[EXP-1831](https://github.com/blussyya/sldprt-research-dump/blob/6b517495e0f60784ade0c1fe2e0f71c7c4eb72ca/knowledge/evidence/scripts/EXP1831/EXP1831.md) proves literal straight
rulings on 28 archived form-9 grids and all 347
form-11 grids. In 313 form-11 grids the whole
profile pair also has one fixed nonzero translation.
The other 34 retain straight individual rulings;
[EXP-1834](https://github.com/blussyya/sldprt-research-dump/blob/bc20710529147d1b51830bfde43fc9c12e9f3c6f/knowledge/evidence/scripts/EXP1834/EXP1834.md) proves their displacement is
nonconstant. [EXP-1835](https://github.com/blussyya/sldprt-research-dump/blob/392064c9140e89ec183c40665a2ce44205745b2b/knowledge/evidence/scripts/EXP1835/EXP1835.md) excludes even an in-cell fixed
coefficient translation for 31 of those 34 grids under the tested
common-weight form.
In the other fourteen form-9 grids, [EXP-1833](https://github.com/blussyya/sldprt-research-dump/blob/bc20710529147d1b51830bfde43fc9c12e9f3c6f/knowledge/evidence/scripts/EXP1833/EXP1833.md)
finds exact nonstraight sections in both literal
parameter directions. [EXP-1836](https://github.com/blussyya/sldprt-research-dump/blob/392064c9140e89ec183c40665a2ce44205745b2b/knowledge/evidence/scripts/EXP1836/EXP1836.md) finds positive
Gaussian curvature at regular points on four of those grids.
No regular straight ruling passes through such a point.
The 51 positive samples retain their sign in the tested
control and weight rounding cells with fixed knots
([EXP-1838](https://github.com/blussyya/sldprt-research-dump/blob/9da0350b9dcd3a1ef5198954a8efbabe4d5eabec/knowledge/evidence/scripts/EXP1838/EXP1838.md)). The other ten grids have no such positive
witness in this check. The form byte does not replace the
stored spline or identify a finite face.

The [periodic-U FACE 81 check](https://github.com/blussyya/sldprt-research-dump/blob/4466294cc72fbb028fb6fe2cf018f1ffd8381f58/knowledge/evidence/scripts/EXP1812/EXP1812.md)
proves that the two literal U boundary profiles
share position and first derivative. None of the
nine EDGEs repeats on that face. Two stored UV
trims start at opposite U bounds at different V
parameters and leave those bounds. In
[EXP-1816](https://github.com/blussyya/sldprt-research-dump/blob/93b66a6d24da17f86d8b0f445759664f8bcfca73/knowledge/evidence/scripts/EXP1816/EXP1816.md), neither trim
meets both literal saved endpoints; the peer
plane frames fail the exact orthonormality guard.
Periodic profile equality does not certify a
closed finite trim. [EXP-1830](https://github.com/blussyya/sldprt-research-dump/blob/2a9e286e5effe69c58ae98b2de2ae125cc616497/knowledge/evidence/scripts/EXP1830/EXP1830.md)
also excludes rounding alone for the eight checked
peer plane-to-point uses. The normal and each point
and origin word may vary within its own closed
binary64 cell; the residual signs remain nonzero.

Five formerly withheld [B-curve owner
links](https://github.com/blussyya/sldprt-research-dump/blob/1bcf27c977d118e6f5e130b682a22bcb5be8303f/knowledge/evidence/scripts/EXP1810/EXP1810.md) point to a SWEPT_SURF whose
section directly names the same B_CURVE. This
identifies the section dependency without
proving a selected trim.

### Exact plane-section root rectangles

Build the signed plane-distance numerator from raw homogeneous
B-spline controls. Restrict the native knot data to the
rectangle proposed from the two EDGE vertices. Positive
weights, strict monotonicity in one coordinate and opposite
signs at the bracket ends certify one root over the entire
other-coordinate interval. Zero-multiplicity slots add no
occupied knot. The exact certificate is separate from the
measured projection of each saved vertex. In the checked
plane/B-spline family, 356 boxes certify and 351 also pass
the measured finite-edge checks.
See [EXP-1483](https://github.com/blussyya/sldprt-research-dump/blob/6de83926b4cce7664b6e665962d8a15b9f0c4f3e/knowledge/evidence/2026-12-20_v0.5-EXP1483.md).

### B-spline and cylinder cut boxes

Use raw homogeneous spline controls for the cylinder equation.
Check a strict derivative sign and opposite face signs in the
finite root box. When a free-coordinate span crosses a knot,
use the same bracket in both adjacent cells and check spline
continuity. Their unique roots then coincide. [EXP-1513](https://github.com/blussyya/sldprt-research-dump/blob/794ae735956330ab25f23181ca6b0592a66e9f3c/knowledge/evidence/EXP1513.md)
certifies 21 of 53 selected edges, 12 across multiple cells.
The nine single-cell and 12 shared-cell proofs do not select
every branch or validate unsupported closed or periodic cuts.

[EXP-1534](https://github.com/blussyya/sldprt-research-dump/blob/3e46e219cb9129bd97bb2298aae0a6777a298c7e/knowledge/evidence/EXP1534.md) splits the polynomial in both spline coordinates. Seven
additional edges have a continuous, oriented root through 186
knot cells. Every stored EDGE vertex and every wrapper point
fails the literal cylinder equation. The certified branch
extends to the proposed spline-domain ends; neither that
domain nor the nearby points prove the original trim bounds.

[EXP-1537](https://github.com/blussyya/sldprt-research-dump/blob/4bf6993bb7ef6ee656bf13f7a4763f085a3d33e1/knowledge/evidence/EXP1537.md) reads the missing archive relationship: both
wrapper XYZs match the two basis LIMITs and the endpoint
CHART rows. The first stored parameter also matches the
chart base. The final numeric parameter does not match
the tested exact-support chart recurrence. [EXP-1541](https://github.com/blussyya/sldprt-research-dump/blob/069a4991aa1403c3f541cb6ae832003b6aec0eef/knowledge/evidence/EXP1541.md) bounds
distinct left and right roots at all 28 interior joins
under the literal chord-plane construction. Their gaps
survive a tighter solve.

[EXP-1544](https://github.com/blussyya/sldprt-research-dump/blob/fde2a038726743c7d60a709ccbd14bcb85af3ec8/knowledge/evidence/EXP1544.md) instead uses the free spline coordinate to
parameterize the exact support branch. Over each certified
slab, multiply the parameter step by one quarter of the
norm of the derivative interval widths to bound chord
error. Add endpoint uncertainty and output rounding. This
rule covers the curve between samples, but does not
replace the stored trim or set a tolerance.

### Native plane faces with holes

Follow the literal FACE, LOOP, FIN, EDGE and vertex pointers.
A closed line loop needs the same vertex IDs as its neighbors.
A full circle on one FIN may have no stored vertex. Use the
plane, face and curve senses with exact signed winding to
identify the outer loop. The first saved loop is not the outer
on 2,895 of the 3,762 incidence-qualified plane faces in
[EXP-1515](https://github.com/blussyya/sldprt-research-dump/blob/d8458b7fbd8762bab860ac17b87777902b91c465/knowledge/evidence/EXP1515.md).

Exact containment proceeds only when the circle centres and
any polygon vertices lie on the saved plane. Check the raw
curve placement too. Compare disk distances in exact dyadic
arithmetic, with strictly convex supporting half-planes for
a polygon outer. [EXP-1516](https://github.com/blussyya/sldprt-research-dump/blob/a8147e78ac728b6c429b1d0f2db103edeb095569/knowledge/evidence/EXP1516.md) proves strict containment and
nonintersection on 2,320 such faces. Do not infer a finite trim
for inexact, touching, or otherwise untested loops from link
closure alone.

[EXP-1634](https://github.com/blussyya/sldprt-research-dump/blob/295e43849d5c3d0ba5a49bf439d444d4c4c17bf5/knowledge/evidence/scripts/EXP1634/EXP1634.md) clips both finite
planar faces of Net `580d8676` to their intersection.
They meet only along EDGE 87. Its opposite FINs connect
unchanged vertices 12 and 72. Four closed circle holes
lie strictly inside one face and away from the shared edge.
The check refuses seven other face pairs.
For the refused `a395b70c` loop, [EXP-1637](https://github.com/blussyya/sldprt-research-dump/blob/ae1a5ca1773958589396a4d30c3a6c023f1c5ca0/knowledge/evidence/scripts/EXP1637/EXP1637.md)
separates all eight saved arc endpoints from their own
circles even though the four LINE sides agree exactly.

### Native cylinder bands with two whole rings

The two rings need direct native circles, reciprocal FINs in
the same body, exact coaxial centres, parallel normals and the
same radius as the cylinder. A stored seam vertex on a ring
must be the same raw vertex on both of its ends and lie on
its circle. Set the lower and upper boundaries by exact axial
level and raw winding, not archive order.

[EXP-1522](https://github.com/blussyya/sldprt-research-dump/blob/a93083f8843a0f09be712c049dacb1040558f6a5/knowledge/evidence/EXP1522.md) certifies 5,363 of 21,673 checked cylindrical faces
under these rules. Swapping levels or reversing the face sense
fails on every passing case. The test gives no longitudinal seam
parameter copies and does not convert mismatched radii.

[EXP-1854](https://github.com/blussyya/sldprt-research-dump/blob/1911830e1f00464c1c0c6e49fe69ba5876c7e208/knowledge/evidence/scripts/EXP1854/EXP1854.md)
checks 4,625 exact bands in independent Net parts.
Both rings follow the product of FACE and CYLINDER
sense in every band. FACE sense alone fails all
907 minus-CYLINDER cases. This rule is checked only
for the admitted direct two-ring scopes.

[EXP-1713](https://github.com/blussyya/sldprt-research-dump/blob/398df817a93aeda1e6d5534b4710ea87a6f01526/knowledge/evidence/scripts/EXP1713/EXP1713.md)
proves exact two-support inclusion for 78 vertexless
CIRCLE carriers in ordinary LocalBodies. A rational
half-angle parameter accounts for the entire circle.
This is a support check, not an angular interval or
winding test. In 45 checked counterexamples,
[EXP-1716](https://github.com/blussyya/sldprt-research-dump/blob/848baa3ed9a7019b18954d8f9aa73566e86211af/knowledge/evidence/scripts/EXP1716/EXP1716.md)
finds no common open arc under the literal support laws,
including both tested cone signs. Six cases retain two
isolated candidate points. Do not force a segment from
the archived topology.

### Native ring radius disagreements

For coaxial literal circles on the same body, a different
saved radius gives an exact point-to-cylinder distance equal
to the absolute difference in radii. [EXP-1523](https://github.com/blussyya/sldprt-research-dump/blob/9f6607722c8b500b535752ddf4542f1d7326a8ca/knowledge/evidence/EXP1523.md) isolates
this disagreement on 2,032 otherwise qualifying two-ring
faces. On 377 rings an opposing cone has the ring's exact
centre and radius; the cylinder face still names its own
support. Preserve both source values. The saved body resolution
does not authorize choosing one or moving either edge.

### Keep the original revolved profile

A revolved circular profile can give a torus even when
its exact major radius requires more than 53 significand
bits. Eighteen code-17000 profiles in
[EXP-1611](https://github.com/blussyya/sldprt-research-dump/blob/b0124b1184ece540e46e826ac107cc009f64be3d/knowledge/evidence/2026-12-20_v0.5-EXP1611.md)
cannot use a literal binary64 TORUS radius without a change.
On 17 vertexless FIN edges in `a4ecc6f5`, the two saved
wrapper points agree but the literal SPUN chart falls
2.4493e-16 radians short of a full turn. The opposed
PLANE chart is a nonconstant polynomial on its first
active cell and cannot trace that same circle there.
Six other edges fail the strict frame check.
[EXP-1636](https://github.com/blussyya/sldprt-research-dump/blob/fefb68f12eb05bbd3403537ba45bcec7abd4d251/knowledge/evidence/scripts/EXP1636/EXP1636.md) preserves the
original charts and bounds the seam discrepancy. Do not
replace their stated angle span with exact 2π to close it.

A nominal spherical support does not prove ring incidence:
[EXP-1613](https://github.com/blussyya/sldprt-research-dump/blob/9fa14ab1b7ad5b1f15f3579e12064545e7465aa8/knowledge/evidence/2026-12-20_v0.5-EXP1613.md)
bounds every point of one saved ring strictly outside the
sphere by 5.5690742e-13 to 5.5690754e-13 m. That bound is
independent of tracing and does not set an acceptance tolerance.

### Native cone bands with two whole rings

Use the literal ratio of saved sine and cosine for the signed
slope. In the ring-radius equation, account for the norm of the
raw axis without changing its stored words. Check the sign as
well as the squared relation. Positive radii at both checked
levels exclude the apex between them. [EXP-1529](https://github.com/blussyya/sldprt-research-dump/blob/b273f9f052b48122956479a751d1639f39018883/knowledge/evidence/EXP1529.md) verifies 40
such bands, all with one ring at the reference level. Another
920 pass the placement and topology checks but fail the literal
cone equation. Those cases have no exact band certificate.

[EXP-1532](https://github.com/blussyya/sldprt-research-dump/blob/c1713e17a13a664c3694eda1c7888b9ec72def5f/knowledge/evidence/EXP1532.md) proves a positive distance for all 938 mismatching
ring incidences under the same literal slope. The orthogonal
distance to the unbounded positive cone is at most
1.29 × 10⁻¹⁵ m. That distance does not identify the closest
point on a finite face. A direct support on the opposite FIN
contains 787 of those rings exactly.

### Constant-round blend contacts

A checked blend against a cylinder can give two separated
analytic radius-shift branches. [EXP-1536](https://github.com/blussyya/sldprt-research-dump/blob/c02191311a28caa9032dcd3de8b4bb8fcd771709/knowledge/experiments/EXP1536.md) finds eight contacts
where both EDGE vertices and all four saved limits favor the
same branch. Seven other contacts have conflicting witnesses.
The saved vertices and limits differ from the selected
branch by up to 3.301 nm in the originals and 0.2480 nm in
the independent set. Those are same-azimuth distances. The
branch test does not recover a finite cut or set a tolerance.
[EXP-1540](https://github.com/blussyya/sldprt-research-dump/blob/cf1c7f61b55757f73bc0870dc4c24d57ab299f04/knowledge/evidence/EXP1540.md) verifies the direction against 76 held-out chart
steps. The chart LIMIT sectors and actual EDGE vertex
sectors differ; the direction says nothing about an
additional full traversal.

### Native partial arcs on plane faces

Exact loop closure and supported endpoints do not determine
an arc's full wrap. [EXP-1526](https://github.com/blussyya/sldprt-research-dump/blob/b9c20c263be6e160d2882c90a074c2039adfc6c3/knowledge/evidence/EXP1526.md) verifies 38 refused plane
faces for raw ownership and exact finite line/circle support.
The signed cross and dot tests distinguish complementary arcs
under a single-sweep interpretation. [EXP-1528](https://github.com/blussyya/sldprt-research-dump/blob/1d90c83d973b8a1ca3810ca9d087998b8b34122d/knowledge/evidence/EXP1528.md) finds no
independent turn marker in its checked native attribute and
archive tuple scopes. A matching endpoint pair does not
identify the branch or exclude an extra revolution.

Where a CIRCLE has a typed TRIMMED_CURVE wrapper, read its
literal parameters in their stored order. [EXP-1542](https://github.com/blussyya/sldprt-research-dump/blob/2509130df17af6875e169497072ba271c6afd0ad/knowledge/evidence/EXP1542.md) verifies
that 1,190 distinct-vertex trims span less than one turn.
On the 942 exact orthogonal frames, the stored parameter
order fits the endpoint pairs better than swapping them.
The EDGE vertices can still differ from the positions
of the evaluated trim. Two of the 39 ring spans exceed one period and 37 fall
short. Do not force exact closure.
[EXP-1546](https://github.com/blussyya/sldprt-research-dump/blob/b6dbca0351cd474d5a2e8eafa19e1ff30ff8283b/knowledge/evidence/EXP1546.md) tests 255 nonorthogonal source frames.
The endpoint evidence does not support one general
choice of frame to orthogonalize. The three exact
incident plane joins favor retaining the axis on
those cases only; the archived endpoints still
differ from the resulting circles.

### Native ellipse support and trim

A direct wrapped ellipse supplies two saved parameter
words. [EXP-1547](https://github.com/blussyya/sldprt-research-dump/blob/f41eb6f9f93e1fb1814f826bfdf14775e6ab7e17/knowledge/evidence/EXP1547.md) verifies the direction on 40 such edges.
Its whole-locus tests prove 59 exact plane incidences
for orthogonal source frames, but none of 625 checked
cylinder incidences is an exact match.

An exact plane/cylinder section can be constructed
from the two literal surfaces when its projected axes
meet the source guards. [EXP-1551](https://github.com/blussyya/sldprt-research-dump/blob/3eed3b862aa913ce293554b46a3b900053ab3f45/knowledge/evidence/EXP1551.md) verifies 29 such
sections. Every derived minor radius agrees with the
archived ellipse, and every major radius differs.
The full-curve upper bound is 1.176 × 10⁻¹⁴ m in
the originals and 2.103 × 10⁻¹⁷ m in the independent
set. A supported section does not replace the stored
curve or identify an unwritten trim. [EXP-1558](https://github.com/blussyya/sldprt-research-dump/blob/13f7305bf572a227c908625c920e3938ef0df64e/knowledge/evidence/EXP1558.md) checks
binary64 rounding separately. Thirteen of the 29 radius
and centre comparisons have a rounding witness from
the exact adjacent surfaces. Four disagree even when
every stored surface word allows its full independent
rounding bin; twelve remain unresolved. This does not
name a writer rule for the ellipse.

### Exact finite B-curves and separate FIN carriers

Restrict a direct rational B-curve by its saved
TRIMMED_CURVE parameters. Check the homogeneous
support equation in every occupied Bernstein piece.
[EXP-1552](https://github.com/blussyya/sldprt-research-dump/blob/138d6aed03d133e68752248d64ce6c53ee8c6090/knowledge/evidence/EXP1552.md) finds two exact finite plane-supported
curves whose wrapper points and actual EDGE vertices
all match. [EXP-1561](https://github.com/blussyya/sldprt-research-dump/blob/92e792d790e9efc9cd58be6080356529e51961d6/knowledge/evidence/EXP1561.md) proves the full stored open basis
is the unique cut through the ordered EDGE vertices
on a further 503 curves, spanning 15 parts. Each also
lies exactly on an owned incident plane. Use exact
Bernstein signs for a strict chord projection, or
isolate the common roots of all three homogeneous
coordinate equations. The cut is inferred within that
basis domain; the file does not store trim words for it.

Do not use the whole basis by default.
[EXP-1566](https://github.com/blussyya/sldprt-research-dump/blob/3c4c0440b7c2eba748b23091e868075b9c6a28b4/knowledge/evidence/EXP1566.md) finds five exact proper cuts
joined to actual EDGE vertices. Four cut at interior
knots. The fifth starts at an isolated irrational
cubic root, for which no binary64 word is exact.
[EXP-1568](https://github.com/blussyya/sldprt-research-dump/blob/588c969c41abe5c6db6ef1d511c1b929dd96b3a7/knowledge/evidence/EXP1568.md) proves each cut lies on its
owned spline side, but not on the literal cylinder
on its other side. The measured upper bounds on
distance to those cylinders are 3.470 × 10⁻¹⁸ m and
3.1705 × 10⁻¹⁷ m, respectively. Keep the literal
support records separate.

A FIN may retain a separate nonrational polynomial
curve in the plane of an exact primary circle.
[EXP-1548](https://github.com/blussyya/sldprt-research-dump/blob/13d68083eba10d698cca8959d8068c742244320f/knowledge/evidence/EXP1548.md) verifies a common direction and ordered
endpoint join on 40 carriers, but none is exactly
the circle. Four additional carriers reverse under
the tested sense rule. Retain both records; neither
close points nor LOOP incidence makes the two
geometric carriers identical.

[EXP-1699](https://github.com/blussyya/sldprt-research-dump/blob/aab71370c6eca3630b170807afa0bb27b51970ff/knowledge/evidence/scripts/EXP1699/EXP1699.md)
checks a separate straight-line case. In 36 distinct archived
segments, the literal unit direction, origin and interval reproduce
both trim points and both actual FIN vertices in stored order.
Another 409 unit-direction candidates fail an exact endpoint check.
[EXP-1701](https://github.com/blussyya/sldprt-research-dump/blob/ab745a7156085e9b4e42b1357722224e8c019067/knowledge/evidence/scripts/EXP1701/EXP1701.md)
tries the normalized-direction law on 949 nonunit wrappers. None
matches both ordered endpoint pairs. Do not replace the stored line
direction or use either check to certify its adjacent faces.

[EXP-2035](https://github.com/blussyya/sldprt-research-dump/blob/8e2bdca324e8df0b6e25b9c40e65832724284ba3/knowledge/evidence/scripts/EXP2035/EXP2035.md)
checks a selected body with 60 LINE-backed trim wrappers.
All 240 endpoint and incident-plane uses are exact.
Three literal LINEs still meet both their owned planes
at only one point each, so no finite common cut exists
on those edges. The separate unit-direction cases
admit exact alternate parameters for the unchanged
endpoints: 12 round to the stored word and 41 are
different representable words. That diagnostic does
not replace a saved parameter or certify the body.

### Rims in distinct planes

[EXP-2041](https://github.com/blussyya/sldprt-research-dump/blob/0696e16dfc9307ea3c5699c8a15ba08addfe005a/knowledge/evidence/scripts/EXP2041/EXP2041.md)
finds three planar faces whose two full rim circles
lie in distinct parallel planes. No alternative plane
can contain either pair. Both selected bodies have
reciprocal rings, and their cylindrical bands pass
separate exact checks. No whole-body certificate
follows from those bands.

### Inward components and separate exterior failures

[EXP-2037](https://github.com/blussyya/sldprt-research-dump/blob/d4622f46db86482a7fdc62391c1283a0a4cf7ab1/knowledge/evidence/scripts/EXP2037/EXP2037.md)
checks a closed inward cylinder and two disk faces on
one BODY in `010d17d5`. Exact coaxial rims, planes
and opposed FIN uses bound that component. On a
separate exterior shell, a saved POINT misses its
literal PLANE. The component proof does not certify
containment in an exact whole solid. Three other
checked BODYs consist of touching outward boxes
and contain no inward box.

[EXP-2039](https://github.com/blussyya/sldprt-research-dump/blob/d4622f46db86482a7fdc62391c1283a0a4cf7ab1/knowledge/evidence/scripts/EXP2039/EXP2039.md)
finds ten code-2 chart rows on two Net planes whose
ordered UV and XYZ rounding cells admit a common
point. Swapped, sign-flipped and displaced pairs fail.
A cylinder tail pair separately matches the projected
first saved T point, not the second. Neither test gives
a general code-2 rule or a finite trim.

### Explicit spline extensions

[EXP-2049](https://github.com/blussyya/sldprt-research-dump/blob/ede77481a26b5e12eb3d635109fb15a8872d545c/knowledge/evidence/scripts/EXP2049/EXP2049.md)
reads 22 planar U-extension cells on 15 B_SURFACE
faces. They are linear in U and meet the original
domain exactly in position. The two literal tangent
planes differ at every checked boundary point.
Keep the explicit stored extension; extrapolating
the original-side tangent produces a different
surface.

[EXP-2055](https://github.com/blussyya/sldprt-research-dump/blob/3927bec8cc0235eaf92dc937d4df78faa461dd49/knowledge/evidence/scripts/EXP2055/EXP2055.md)
finds eight archived XYZ triplets with identical
rounded words under these two different evaluations.
None equals an unchanged FIN point. Rounded chart
agreement cannot choose the extent law or certify
a finite trim.

The [full-cell bound](https://github.com/blussyya/sldprt-research-dump/blob/f048fbee60c4b909fc33cfdbc5093ae99f00bae2/knowledge/evidence/scripts/EXP2058/EXP2058.md)
reaches its exact maximum at a far-edge corner.
For these 22 cells, the maximum squared difference
from the tangent law is positive and less than
2⁻¹¹⁷ m². This is a source-interpretation bound,
not a tolerance, and does not make either law
interchangeable with the other.

### Periodic spline seam limits

[EXP-2061](https://github.com/blussyya/sldprt-research-dump/blob/365c321dd4fdbd126d0566fe9c93cc2b6007d8ca/knowledge/evidence/scripts/EXP2061/EXP2061.md)
checks ten literal periodic, closed axes at the two
stored knot-domain limits. Two agree in position and
first derivative across their paired seam. A third
agrees in position and tangent plane where regular,
but its saved derivative differs. In the other seven
one unchanged coordinate stays strictly separated at
every matching transverse parameter. Read the flags
as stored; they do not guarantee exact seam closure
or choose a finite wrap.

A [separate derivative replay](https://github.com/blussyya/sldprt-research-dump/blob/8f4058feb87363b645258c1555bf5cbde865553e/knowledge/evidence/scripts/EXP2070/EXP2070.md)
checks the same Original seam from its LocalBodies frame.
Derivative control polygons and direct de Boor evaluation
agree on all 138 transverse cells.

[EXP-2065](https://github.com/blussyya/sldprt-research-dump/blob/229a74b65006376e328e9f5bb048a2c5b717450b/knowledge/evidence/scripts/EXP2065/EXP2065.md)
follows the actual Net trim around its closed native
spline seam. The entire trim lies on that spline and
closes exactly, but it does not lie on its opposing
cylinder. Two Original affine trims also fail their
opposing planes. [Exact root isolation](https://github.com/blussyya/sldprt-research-dump/blob/8f4058feb87363b645258c1555bf5cbde865553e/knowledge/evidence/scripts/EXP2071/EXP2071.md)
finds four cylinder contacts and three plane contacts
on those three trims. None is at a stored limit or
knot, and none supplies an open shared arc.

### Spline boundary sections and stored precision roles

[EXP-2066](https://github.com/blussyya/sldprt-research-dump/blob/5f581740e48ddaf72e0d3f1aa8311cb95218ab07/knowledge/evidence/scripts/EXP2066/EXP2066.md)
certifies 20 ordered finite edges of BODY 2
in Original `9cc04b03` from literal swept sections
on both native carriers. Sixty-nine more sections
stay strictly off their opposing cap planes over
their whole stored domains. The 31 remaining
plane identities do not match both ordered clamped
ends. For 12 of those, both saved FIN points lie on
the plane, but [all tested closed knot cells](https://github.com/blussyya/sldprt-research-dump/blob/5f581740e48ddaf72e0d3f1aa8311cb95218ab07/knowledge/evidence/scripts/EXP2069/EXP2069.md)
exclude one of the two points from the stored
spline. Changing the cut interval cannot recover
that endpoint. No complete face or solid follows.

On one planar face in `c292e7e2`, all eleven
PLANE/B_SURFACE intersections are exact spline
boundaries. [EXP-1565](https://github.com/blussyya/sldprt-research-dump/blob/db59da3e6f391e7b338d150223e3fca4ac5b8bac/knowledge/evidence/EXP1565.md) proves the plane
predicate and its linear dependence on the root
parameter over every span. The root is seven times
at `v=0` and four times at `v=1`. The earlier strict
interior bracket cannot select a boundary root.
None of the 22 stored EDGE vertices or 22 saved LIMIT
points lies exactly on its literal support.
[EXP-1567](https://github.com/blussyya/sldprt-research-dump/blob/0cb3cf19c436a78952be1608d766b292932aa5f0/knowledge/evidence/EXP1567.md) proves 26 more whole
support sections, including 18 from the independently
transposed linear-axis pattern in another part.
None of their 52 actual EDGE vertices lies exactly
on its section. Six pairs of exact, ordered LIMIT
points cannot substitute for those source vertices.
[EXP-1571](https://github.com/blussyya/sldprt-research-dump/blob/93a70f3e7dffcad0eec49d2f75d4136fd1745d14/knowledge/evidence/EXP1571.md) checks the earlier whole-domain
refusals. Seventeen have no intersection anywhere
in the stored spline domain. Ten have a total of
eleven local exact components, none with an exact
stored endpoint pair.

Read precision words from their own raw fields.
[EXP-1562](https://github.com/blussyya/sldprt-research-dump/blob/f5380fbd007905d982ccaa420275cb166c4e49d5/knowledge/evidence/EXP1562.md) distinguishes null EDGE
and FACE tolerance slots from the 10 nm BODY resolution
word and positive VERTEX words on this face. The
12.443 nm LINE end error exceeds that BODY word
but not its own 500 nm VERTEX word.
[EXP-1559](https://github.com/blussyya/sldprt-research-dump/blob/ae6e70f5c942618de72ec9f53d79ec673f876bfd/knowledge/evidence/EXP1559.md) separately excludes single
independent binary64 rounding for 95 of 103 discrepant
LINE edges. Neither comparison authorizes a point
correction or an effective tolerance rule.

[EXP-1589](https://github.com/blussyya/sldprt-research-dump/blob/91b3c39d8917bcef2ce36541b2bd9c3c4f88f74d/knowledge/evidence/EXP1589.md) checks 156,974 endpoints
of direct LINEs with two reciprocal FINs and no
auxiliary FIN curve. The 57,371 nonzero exact
point-to-line gaps are below their own BODY words.
Every EDGE and VERTEX tolerance in these admitted
uses is null; positive words elsewhere in the
selected solids do not fill those slots. The earlier
wrapped EDGE3175 comparison is outside this narrower
test. The result describes the stored words, not a
rule to move an endpoint.

[EXP-1638](https://github.com/blussyya/sldprt-research-dump/blob/2feb69b1145a1dbb4a1c8fd11a447a04986dc6d7/knowledge/evidence/scripts/EXP1638/EXP1638.md) binds the open SPUN seams to
positive saved EDGE and FACE tolerances. Both SP_CURVE
tolerance-to-original words are null, and these FINs
have no vertices. [EXP-1639](https://github.com/blussyya/sldprt-research-dump/blob/2feb69b1145a1dbb4a1c8fd11a447a04986dc6d7/knowledge/evidence/scripts/EXP1639/EXP1639.md) finds
null EDGE, VERTEX and FACE words in nine different exact
source-disagreement cases. The separate BODY linear
word is 10 nm in those cases. All 18 checked distances
are below it and still strictly nonzero. The two families
do not support filling null local slots or changing a
stored point to enforce closure.

[EXP-1652](https://github.com/blussyya/sldprt-research-dump/blob/5d5aa660c9d91c32a719c60553a722d89575b45f/knowledge/evidence/scripts/EXP1652/EXP1652.md) bounds the
entire period of twelve stored B-curves against their
opposite planes at less than 5.347365 × 10⁻¹⁵ m.
The one-sided seam gap is a separate 3D measurement
below 2.15626 × 10⁻¹⁹ m. Both kinds of local tolerance
contain literal null words. The plane discrepancy
remains nonzero, even where the seam closes exactly.

[EXP-1653](https://github.com/blussyya/sldprt-research-dump/blob/5d5aa660c9d91c32a719c60553a722d89575b45f/knowledge/evidence/scripts/EXP1653/EXP1653.md) checks two
literal LINEs on distinct pairs of exact common
supports. Their stored parameter segments differ from
the actual FIN vertex segments by [2⁻⁶⁰, 2⁻⁵⁹) m and
[2⁻⁵⁷, 2⁻⁵⁶) m in Hausdorff distance. The proof uses
the unmodified direction and explicit limits. Exact
carrier incidence does not settle the finite trim.

### Preserve raw geometry words before reconstruction

[EXP-1596](https://github.com/blussyya/sldprt-research-dump/blob/2b8e1c6052abd7d73ee0630ec813d562c59cfd47/knowledge/evidence/EXP1596.md) preserves the bits of
3,875,368 audited native words as sixteen hex
digits. A null sentinel is not a geometry value.
All 3,572,004 finite words also round-trip through
decimal strings in Node and Python, including a
literal `-0` spelling. Ordinary JSON numbers lose
153,411 negative zero signs. The check preserves
literal stored values, not a reconciled solid.
[EXP-1592](https://github.com/blussyya/sldprt-research-dump/blob/8473f1b990d23369265c747ace79bb508d31d4eb/knowledge/evidence/EXP1592.md) gives exact counterexamples in both
directions: two planes and both vertices can
disagree with the saved LINE, or the planes and
LINE can disagree with a saved vertex.

### Complete native sheets

[EXP-1658](https://github.com/blussyya/sldprt-research-dump/blob/5cde9873c2fd6a129ad6e0aff9b74a0b889ea1d9/knowledge/evidence/scripts/EXP1658/EXP1658.md) verifies two
open cylindrical sheet BODYs in `47b2b860`, separate from the
thirteen exact planar sheets in EXP-1610. Each owns one face
and two exact circumferential CIRCLE boundaries. The saved
FIN senses choose the finite band. The two raw faces have
the same section-node alias but different verified owners
and different literal radii. No cap or material REGION
follows from either open body.

Across the same 29 one-face curved sheet candidates,
the other thirteen [cylindrical sectors](https://github.com/blussyya/sldprt-research-dump/blob/5ec7a5aa47b321d65c7f10251645df6c7e28c63d/knowledge/evidence/scripts/EXP1659/EXP1659.md),
ten [cone sheets](https://github.com/blussyya/sldprt-research-dump/blob/3b5fd137f8b16f6bcab5f6232ac8c83f3ac45a57/knowledge/evidence/scripts/EXP1660/EXP1660.md) and four
[spin sheets](https://github.com/blussyya/sldprt-research-dump/blob/8ccced9b362e20873eba3324700b34739f55aaa8/knowledge/evidence/scripts/EXP1663/EXP1663.md) fail exact unchanged
boundary checks. Readable reciprocal topology is a
separate result from exact geometric closure. Some of
the carriers agree with the surface and still miss a
literal vertex. The checks do not predict a kernel's
tolerance or justify moving a source point.

The 37 checked multiface sheets come from two selected
Original configurations. Five all-planar bodies fail LINE
endpoint checks ([EXP-1672](https://github.com/blussyya/sldprt-research-dump/blob/429e43dbeff05ab75f29f62d43cdbc44b7e4ce20/knowledge/evidence/scripts/EXP1672/EXP1672.md)).
Among the mixed bodies, sixteen fail LINE checks and thirteen
fail exact circular endpoint incidence
([EXP-1677](https://github.com/blussyya/sldprt-research-dump/blob/3c6fd5e45e43e049e205e0ae380809fe15328c6a/knowledge/evidence/scripts/EXP1677/EXP1677.md),
[EXP-1678](https://github.com/blussyya/sldprt-research-dump/blob/9c2d72b89e605c7de748135ba93d18b6602afe95/knowledge/evidence/scripts/EXP1678/EXP1678.md),
[EXP-1679](https://github.com/blussyya/sldprt-research-dump/blob/3ae7e04a001a979978fcd0fb55ae28a66adcc334/knowledge/evidence/scripts/EXP1679/EXP1679.md)).

The last three have no vertices on their direct CIRCLE FINs.
The [single-face conical sheet check](https://github.com/blussyya/sldprt-research-dump/blob/2e9ceecb76eb89caf42c40efca46fc3f14fa0112/knowledge/evidence/scripts/EXP2096/EXP2096.md)
covers ten LocalBodies frames in one Original file
with only Header2 selection authority. All 20 saved
straight carriers fail to lie on the written cone
over an open interval. This does not mark all ten
frames as currently visible, or evaluate the other
single-face carrier classes.

[EXP-1680](https://github.com/blussyya/sldprt-research-dump/blob/3ae7e04a001a979978fcd0fb55ae28a66adcc334/knowledge/evidence/scripts/EXP1680/EXP1680.md) checks their remaining source constraints.
Two cap rings miss their cone sections under both checked
axis-sign conventions. Two explicit point-only sphere
boundaries miss their saved centre/radius spheres and the
alternate affine surfaces made from the literal frames.
These checks refuse unchanged recovery in the tested models;
they do not fix the four uncertified circles or choose a
finite sweep.

In the five all-planar bodies, [EXP-1675](https://github.com/blussyya/sldprt-research-dump/blob/e65d09b9bb114df4cf6fdf18a30d33a80bc0a56f/knowledge/evidence/scripts/EXP1675/EXP1675.md)
reads null in all 485 local FACE, EDGE and VERTEX tolerance
fields, although all 646 measured positive gaps are below
the stored BODY linear-resolution word (about 10 nm).
Keep those fields distinct. The comparison does not make
the saved points coincide with their carriers and does not
choose a repair tolerance.

Across the broader 289-frame LocalBodies cohort,
[EXP-1690](https://github.com/blussyya/sldprt-research-dump/blob/2b04a8a41869b3306900a5a6e0d21c1399e22cfc/knowledge/evidence/scripts/EXP1690/EXP1690.md)
finds that every positive FACE tolerance word equals
its same-frame BODY linear-resolution word. The positive
EDGE and VERTEX words are larger. Keep their separate
raw values and nulls. This does not establish an
effective tolerance or interpretation of BODY.res_size.

[EXP-2182](https://github.com/blussyya/sldprt-research-dump/blob/62c4b0283fbd95690e132fd0f255e6598eeb2411/knowledge/evidence/scripts/EXP2182/EXP2182.md) finds regular primary-edge FIN-to-plane
mismatches in all 16 checked no-named-display files, with null
local EDGE, own FACE and own VERTEX precision words. Thirteen
still have an excluded incidence when the stored words vary
inside their independent binary64 rounding cells. An interval
that contains zero does not prove a joint fit.

Treat the 56 uses with no primary EDGE curve and two own-surface
SP trims separately. All 56 checked vertex-to-plane distances
are below the respective positive VERTEX words. That is a minimum
distance to the support and says nothing about the finite FIN curve.
In [EXP-2183](https://github.com/blussyya/sldprt-research-dump/blob/62c4b0283fbd95690e132fd0f255e6598eeb2411/knowledge/evidence/scripts/EXP2183/EXP2183.md), both tested planar p-curves are periodic;
the saved trim XYZ and FIN vertices miss their literal plane.
No curve-wide or peer FIN agreement is claimed.

### Complete native solids

A complete source certificate checks the selected raw
BODY, reciprocal solid and exterior shell, and every
finite boundary. The [whole-solid fixture manifest](https://github.com/blussyya/sldprt-research-dump/blob/af81ce64dc8939303a95f9185e0e9960cee97818/knowledge/evidence/EXP1590.md)
separates these proofs from output tests.
A selected multibody file also needs proof for
each visible BODY. [EXP-1595](https://github.com/blussyya/sldprt-research-dump/blob/a7ba33e98e6771bd96325af9dc07340dd8daacba/knowledge/evidence/EXP1595.md) checks three separate
native tubes and proves strictly disjoint intervals
along their shared raw axis. Their conservative
bounding boxes overlap, so the boxes do not supply
that proof.

The [stepped hemisphere](https://github.com/blussyya/sldprt-research-dump/blob/f9f500ac3ce355f94da1c0b0a2bfd2a0d0c2f9d5/knowledge/evidence/EXP1600.md)
has a strictly separate open axial interval for
its spherical cap. The [bounded torus shell](https://github.com/blussyya/sldprt-research-dump/blob/820c4d4c68bb16e2f4a68582bc3d1c0a35e5cdd0/knowledge/evidence/EXP1605.md)
uses exact quarter-meridian arcs with checked
FIN direction and tangency to the adjacent
surfaces. Chords certify the topology only;
the source curves are not replaced. Similar
parts with a positive literal ring discrepancy
are excluded, however small the discrepancy.

For a straight-sided prism, match both exact planar
profiles by a source translation. The source side
planes must join every paired boundary edge.
[EXP-1579](https://github.com/blussyya/sldprt-research-dump/blob/373b642cea2e81a06cbdbc50c6ef08be6b62954e/knowledge/evidence/EXP1579.md) proves that straight-sided
case. [EXP-1582](https://github.com/blussyya/sldprt-research-dump/blob/cbe410eea2bf843a1d040068f86d69bcf1359a05/knowledge/evidence/EXP1582.md) also matches the
vertexless circular cap holes to their inward native
cylinder walls and checks the entire translated profile.

For coaxial walls, exact shared rings give a meridian
made of finite plane, cylinder or cone sections.
[EXP-1581](https://github.com/blussyya/sldprt-research-dump/blob/3df8c5125d5bf8c4a523b5e1638a7fa11d30ad87/knowledge/evidence/EXP1581.md) checks that the complete
clockwise meridian is a simple cycle. An axis closure
is used only between the two planar disk caps.

[EXP-2514](https://github.com/blussyya/sldprt-research-dump/blob/5b3d8db80ddd33676033b7dceb667a22be0e50c7/knowledge/evidence/scripts/EXP2514/EXP2514.md)
checks six cardinal stepped-coaxial solid boundaries using the actual typed ring,
FIN and face orientations. Each axial slab has one radial material interval;
adjacent intervals overlap positively. The plane faces tile the exact radial
symmetric difference at every level. Signed wall, independent slab and full
boundary volume calculations agree exactly as dyadic rational coefficients
of π in cubic metres. No source vertex or local precision is used to close a gap.
The six were already in the whole-solid inventory. `20960ff5` has one separate
PLANE owned only by WORLD, not a missing BODY boundary face. The noncardinal
and non-direct-surface-owner controls remain outside this narrower family.
No converted output is certified by the source proof.

[EXP-1576](https://github.com/blussyya/sldprt-research-dump/blob/768aff4178a077f0a12f0eb55429cc1de4196a31/knowledge/evidence/EXP1576.md) keeps a whole untrimmed
sphere or ring torus as a separate exact analytic case,
without invented seam records.

[EXP-2516](https://github.com/blussyya/sldprt-research-dump/blob/a3a3685ad683e0cf19b013a0934f93c1a877b934/knowledge/evidence/scripts/EXP2516/EXP2516.md)
rechecks the three whole spheres and two ring tori. All have exact cardinal
frames and a single outward FACE without stored loops. Source volume coefficients
are exact dyadics multiplied by π or π². The three spheres' derived pole
coordinates fit binary64 exactly in metres, but the frozen converter's
trigonometric evaluator differs at 30 of 54 cardinal corner component uses.
For both ring tori, the exact outer parallel radius and two outer corner
components cannot be represented as metre binary64 numbers. Keep their
analytic source values; don't substitute rounded derived radii. The separate
millimetre scaling check concerns serialization. These evaluations do not
establish a converted STEP surface or an acceptable output tolerance.

### Open planar sheets

An open native sheet can carry two reciprocal FINs per
EDGE with only one active loop. A second FIN with null
loop, forward and backward links does not make the region
a solid. [EXP-1610](https://github.com/blussyya/sldprt-research-dump/blob/dc49f3f6a2f82eebf5806c79862ca9d234c30509/knowledge/evidence/2026-12-20_v0.5-EXP1610.md)
checks 13 straight four-edge sheets in four Original graphs.
No Net sheet passed that narrow check. Sheets do not count
toward the whole solid manifest.

### Native and display geometry

A usable saved DisplayList supplies a mesh. Native reconstruction
starts from the selected Parasolid bodies and the stored curve,
surface, trim and incidence records. The native checks above treat
saved chart coordinates as holdouts where available. A native reader
can approximate supported geometry to a chosen mesh tolerance
without reproducing the writer's triangle order. Equal display
meshes do not establish equal native trims or active body membership.

[Three native source certificates](https://github.com/blussyya/sldprt-research-dump/blob/b0079f0d0a7500e67a4702be741c758903c915e5/knowledge/evidence/scripts/EXP2173/EXP2173.md)
come from directories without a known DisplayLists name:
`f750218b` (six planar faces), `d472197d` (four-face tube)
and `5a8321d3` (23-face plate with nine bores). These are
native-only regression source controls, not converted-output
tests. In other files, a named entry does not say whether a
saved mesh is present or usable.

An exact analytical intersection is not enough to certify a saved
finite edge. [EXP-2176](https://github.com/blussyya/sldprt-research-dump/blob/a06f1aac9c58d42533a072f2037793f964aa91b3/knowledge/evidence/scripts/EXP2176/EXP2176.md) compares three explicit models of
177 nonunit ellipses; none produces a finite cut on both attached
supports. [EXP-2177](https://github.com/blussyya/sldprt-research-dump/blob/a06f1aac9c58d42533a072f2037793f964aa91b3/knowledge/evidence/scripts/EXP2177/EXP2177.md) gives three exact skew-cylinder support
loops whose stored endpoints miss both cylinders. In
[EXP-2180](https://github.com/blussyya/sldprt-research-dump/blob/bb9e94bdf7528543db6220b45b9ba47dcbe35cb7/knowledge/evidence/scripts/EXP2180/EXP2180.md), the actual spline meets both unchanged FIN
points, yet intersects its attached torus exactly once in the open
interval and cannot be a common arc. Retain these as separate source
and support checks.

## Native-only STEP holdout

On 1,000 paired SLDPRT and STEP samples, the pinned reader outputs a readable STEP for 987 without using the display streams. In 827 pairs, both shapes are valid with the same nonzero solid count, all box limits agree within 10 nm, and the relative area and volume errors are at most 10⁻⁸ under default OCP integration. The same checks at 1 µm and 10⁻⁴ pass on 965 parts. [EXP-447](https://github.com/blussyya/sldprt-research-dump/blob/b42c967c30a5e1cfa3dea2ec201fca856530abb6/knowledge/evidence/2026-12-17_v0.5-EXP447.md) records the failures and [EXP-449](https://github.com/blussyya/sldprt-research-dump/blob/b42c967c30a5e1cfa3dea2ec201fca856530abb6/knowledge/evidence/2026-12-17_v0.5-EXP449.md) tests the active configuration on the seven ambiguous inputs. The checks do not compare display triangles.

Repeating the volume and area integration adaptively changes nine tighter verdicts. The latest run gives 830 tighter passes, with 824 passing every integration setting. [EXP-453](https://github.com/blussyya/sldprt-research-dump/blob/652c81ab03741e1486f11e3423ae9e73a30b7da9/knowledge/evidence/2026-12-17_v0.5-EXP453.md) separates these numerical effects from errors that persist.

Three lost STEP solids trace to one-use torus seams inserted by the exporter. Their native shell edges have two uses each. Some unpaired seams share endpoints but cover opposite semicircles, so endpoint equality does not settle the problem. [EXP-454](https://github.com/blussyya/sldprt-research-dump/blob/652c81ab03741e1486f11e3423ae9e73a30b7da9/knowledge/evidence/2026-12-17_v0.5-EXP454.md) gives the arc interval checks.

The whole [baseline incidence audit](https://github.com/blussyya/sldprt-research-dump/blob/9bfef401bfd7374e4fe8c291c20fc0e8f9730e0f/knowledge/evidence/2026-12-17_v0.5-EXP456.md) finds four outputs with new single-use edges and loss of solids. Every counted native edge on the 987 successfully emitted inputs has two uses before the split. The extra diagnostic does not make edge incidence a test of geometric accuracy.

## How well it reads

| set | result |
|---|---|
| 49 controlled models, `.x_t` and `.x_b` exports (98 files) | every file parses to its terminator; 28,428 graph checks, 0 failures; face counts equal SolidWorks' own |
| the same 49 models' embedded partitions | 8,209 nodes, 287 faces, 14,262 graph checks, 0 failures; face counts equal the exports' |
| 21 original modern parts | 43,158 nodes, 1,272 faces, 0 graph failures |
| 136 online parts saved 2007–2026, from public GitHub repositories | every body reads to its terminator, 0 graph failures; the face count equals the mesh's on all but one part ([EXP-084][exp084]) |
| C00 cube, both versions | 6 planes, 12 edges, 8 vertices, Euler characteristic 2, loops facing outward, corners exactly at 0 and 0.01 m, volume exactly 1e-6 m³ |

The graph checks cover who owns each face and loop, closed fin rings, forward and backward fins
that point at each other, edges with two fins of opposite sense, vertex points, and B-spline
control-point and knot array sizes with knots that go up.

**The text and binary exports differ only in IDs.** A model's `.x_t` and `.x_b` are two separate
exports. Across all 49 pairs they differ only in 24 `BODY.highest_node_id` values and 308
attribute node IDs, plus floating-point noise up to 1.1e-13. No FACE ID differs.

**It matches SolidWorks' own STEP.** On all 49 controlled models, the body decoded from the SLDPRT
matches the `model.step` SolidWorks exported from the same part, face for face, edge for edge and
vertex for vertex. The worst difference is 9e-18 m, which is double-precision rounding of the same
numbers printed in millimetres. The checks:

- every vertex in the body is a STEP vertex;
- every STEP edge lies on exactly one body edge's curve, inside its extent;
- the STEP pieces of each body edge add up to its exact length;
- every STEP face lies on one body face's surface, on the same side;
- the two faces of every edge correspond.

The only differences are seams. STEP splits closed faces (cylinders, cones, spheres, tori) along
seam edges, so 287 faces in the bodies become 331 STEP faces through 90 seams. Even the B-spline
loft surfaces have identical control points and knots. Twenty deliberate errors of 1e-7 m or less,
four of them wrong-model pairings, all get caught, so the agreement isn't a loose test letting
things through ([EXP-075][exp075]).

**The embedded body and the exported one.** Compared node graph against node graph from the BODY
down, the body inside the part equals the exported one on 47 of 49 models. The two lofts (C16, in
both versions) differ: the embedded `nom_geom_state` is 2 where the export has 1, and several curve
references and types differ ([EXP-072][exp072]).

[partition.js]: https://github.com/blussyya/solidworks-converters/blob/main/src/parasolid/partition.js
[xt.js]: https://github.com/blussyya/solidworks-converters/blob/main/src/parasolid/xt.js
[topology.js]: https://github.com/blussyya/solidworks-converters/blob/main/src/parasolid/topology.js
[exp071]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-29_v0.4.9-EXP071.md
[exp072]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-29_v0.4.9-EXP072.md
[exp074]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-29_v0.4.9-EXP074.md
[exp075]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-03_v0.5-EXP075.md
[exp067]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-22_v0.5-EXP067.md
[exp068]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-22_v0.5-EXP068.md
[exp058]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-21_v0.4.9-EXP058.md
[exp059]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-21_v0.4.9-EXP059.md
[exp076]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-03_v0.5-EXP076.md
[exp077]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-03_v0.5-EXP077.md
[exp078]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-04_v0.5-EXP078.md
[exp084]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-27_v0.5-EXP084.md
[exp085]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-28_v0.5-EXP085.md
[exp086]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-31_v0.5-EXP086.md
[exp089]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-05_v0.5-EXP089.md
[exp091]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-05_v0.5-EXP091.md
[exp092]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-05_v0.5-EXP092.md
[exp094]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-05_v0.5-EXP094.md
[exp106]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-09_v0.5-EXP106.md
[exp096]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-06_v0.5-EXP096.md
[exp097]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-06_v0.5-EXP097.md
[exp098]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-06_v0.5-EXP098.md
[exp101]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/scripts/EXP101/findings.md
[exp102]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-09_v0.5-EXP102.md
[exp178]: https://github.com/blussyya/sldprt-research-dump/blob/4a8d9bdba424615052306457df0711aceeaede22/knowledge/evidence/2026-12-17_v0.5-EXP178.md
[exp088ghost]: https://github.com/blussyya/sldprt-research-dump/blob/868088b6a9a3cc73811f0f611c146e4fdd61dc89/knowledge/evidence/2026-11-05_v0.5-EXP088.md
[exp179]: https://github.com/blussyya/sldprt-research-dump/blob/868088b6a9a3cc73811f0f611c146e4fdd61dc89/knowledge/evidence/2026-12-17_v0.5-EXP179.md
