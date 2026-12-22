# 1. The container

A `.SLDPRT` comes in one of two containers. Everything else in the format sits in named streams
inside it.

| | modern | 2011 (legacy) |
|---|---|---|
| SolidWorks versions in the corpus | 2015 and later (DisplayLists versions 13000–17000) | 2011 (files older than that are on [page 5](5-pre-2011.md)) |
| how to tell | bytes 4–7 are `00 00 00 04` (45 of 45 files) | the OLE2 signature `D0 CF 11 E0 A1 B1 1A E1` |
| stream names | stored rotated, undone with a bit rotation | plain UTF-16 in the OLE directory |
| compression | raw DEFLATE per stream, with a CRC-32 | zlib inside a small frame |
| reference reader | [`modern.js`][modern.js] | [`ole.js`][ole.js] |

Bytes 0–3 of a modern file are a key that varies between files, so you have to look at offset 4, not 0.
A second opinion, if you want one: every modern file in the corpus also contains the nine bytes
`34 f6 e6 47 56 e6 47 37 f2` early in the file (first occurrence at offsets 39–614, checked on
all 45 modern files), and none of the 28 legacy and pre-2011 files contains it anywhere at all.
Those nine bytes are `Contents/` with each byte rotated, so it's a containment test, not a signature.

## Offset maps

The [byte maps](../research/validation.md#byte-maps) use separate offsets for the physical file,
the extracted stream and each expanded section. When an OLE stream crosses sector boundaries,
follow the chain and stop at its declared size. Free sectors and the unused ends of allocated
sectors can contain nonzero bytes. A modern file can hold other bytes between its local records.
The map keeps those gaps separate from the bytes used by the directory.

The current [original atlas totals](https://github.com/blussyya/sldprt-research-dump/blob/01ddf72c23b16ef19f0e6154d8ce56c81e905416/knowledge/evidence/2026-12-17_v0.5-EXP460.md) are 19,393,066 extracted bytes outside a located range and 9,023,599 extracted bytes with an explicitly unknown label. The 187,785 open expanded bytes use different coordinates. The tally covers the original 217 files, not the separate STEP test sample.

## Modern container

### Stream headers

Each stream is a 30-byte header, then the stream's name, then the compressed data. The fields sit
exactly where a ZIP local file header puts them, apart from the first four bytes.

| offset | type | field | checked on |
|---|---|---|---|
| +0 | u32 | the file's local-header signature, selected by bytes 0–3 ([the directory](#the-directory)) | |
| +4 | u16 ×3 | `20`, `6`, `8` (deflate). The 6-byte pattern `14 00 06 00 08 00` a scan looks for | |
| +14 | u32 | **CRC-32 of the inflated stream** | 1,730 of 1,730 named streams, 0 mismatches |
| +18 | u32 | compressed size | |
| +22 | u32 | inflated size | 1,730 of 1,730 |
| +26 | u16 | name length | |
| +28 | u16 | extra length, always 0 | 1,730 of 1,730 |
| +30 | bytes | the name, each byte rotated left by 4 bits | byte 7 is `4` in 178 of 178 modern files, so whether the rotation follows byte 7 is untested; the reference reader takes it from `(byte 7) & 7` |
| +30+n | bytes | raw DEFLATE data | |

Everything is little-endian. The counts are over the 45 modern files.

### The directory

From byte 8 on, the file is a ZIP archive in disguise ([EXP-112][exp112]). After the stream
headers and data comes a central directory, then an end record, with their fields at the ZIP
positions. Three things differ from ZIP:

- **Signatures.** The local header, the central record and the end record each start with a
  per-file value where ZIP has `PK\3\4`, `PK\1\2` and `PK\5\6`. The value at stream header +0
  is the first of the three.
- **Offsets are counted from byte 8**, the end of the file header.
- **Filler.** Blocks that imitate headers, central records and end records sit before the first
  stream (255–900 bytes), between some streams (85–100 bytes, one size per file), after the
  directory and around the end record. The [imitations](#filler-blocks) of local and central
  headers contain the same 6-byte pattern as the real ones.

A central record:

| offset | type | field |
|---|---|---|
| +0 | u32 | per-file signature, not the local header's |
| +4 | u16 ×4 | `0`, `20`, `6`, `8` |
| +12 | u32 | the same 4 bytes as local header +10. Not decoded; not a plain DOS time/date |
| +16 | u32 ×3 | CRC-32, compressed size, inflated size |
| +28 | u16 ×3 | name length, extra length (0), comment length (0) |
| +36 | u16 | 1 on the XML streams, 0 elsewhere |
| +42 | u32 | the stream header's offset, minus 8 |
| +46 | bytes | the name, rotated like the header's |

The end record is 22 bytes: a per-file signature, 4 zero bytes, the entry count twice (u16), the
directory's size (u32, up to the end record, filler included), the directory's offset minus 8
(u32), and a zero u16.

**Finding it without the signatures.** A file holds 10 to 17 shapes that look like an end record.
Exactly one sits at `8 + offset + size`, and only its directory walks: `count` records with one
signature, each pointing at a header that repeats its CRC, sizes and name. That holds in 181 of
181 modern files. The directory lists every stream: 7,895 entries in the 178 distinct files
(7,374 nonempty, 521 empty), all inflating to their size and passing CRC-32, in increasing
offset order, no name twice. A scan for headers finds no valid stream outside it.

Two blind checks agree ([EXP-112][exp112]). The second undid the disguise: it cut bytes 0–7, put
back the PK signatures, un-rotated the names, removed the filler before the end record and set
the size field to the real central bytes. Python's `zipfile` and `unzip -t` then read 178 of 178
files with no warnings. Leave the filler in and both refuse, because the size field covers it. A
raw DEFLATE scan at every byte offset finds every nonempty stream at its exact start and nothing
valid outside the directory, down to about 90 compressed bytes, below which a scan can't tell a
stream from chance.

So read the directory, and scan only when a file has none (a truncated file). If you do scan:

- Accept a header only if its data inflates to exactly the size at +22 and the CRC matches.
  A familiar name doesn't tell you whether the header is real.
- Don't throw hits out by the size of the CRC field. An earlier reference reader skipped
  anything below 65536, which would also skip a real stream whose CRC-32 happens to be small.

**The key.** Bytes 0–3 select the three signatures: 15 pairs of unrelated files share them, and
in all 15 the signatures match too. That collision rate puts the number of keys near 1,000. 162
of the 163 keys seen are four successive `rand() & 0xff` outputs of the Microsoft C runtime. How
the signatures follow from the key isn't known. They aren't an XOR, rotate or linear map of it.

Other public projects cover this layer too (see [prior art](../research/history.md#prior-art)).

### Filler blocks

Correction, 2026-12-17. Earlier this said the imitations reuse real stream names. That was
wrong for 198 headers: their names aren't in the file's directory. The writer chooses
from a fixed table in this sample.

The gaps split into blocks of one width per kind per file. Central blocks take 101 to 116
bytes, end blocks 42 to 57. Each header starts 1 to 10 bytes into its block. Call its
offset plus four `n`. In the local and central imitations the size field equals `n` times
the block width. The CRC field is twice that size. The compressed size is half, rounded
down. The central copies all point to the last real local header.

A reader can skip these blocks. To check a physical file, [EXP-181][exp181] gives the
cuts and the recurrence for the literal bytes. After the true end record the sequence
omits any byte present in that record's four-byte signature.

The latest `modified` time in `docProps/core.xml` often predicts the sequence. Use Unix
seconds in UTC as the initial state and try draw 2 for the first offset. [EXP-182][exp182]
lists the exceptions. Don't reject a file because the time doesn't match.

### What the streams are

Unpacking a modern file gives you 37–48 named streams. These are in all 21 original modern files:

```
Contents/3DExperienceExchange2      Contents/CMgr             Contents/CMgrHdr2
Contents/CnfgObjs                   Contents/Config-0         Contents/Config-0-LWDATA
Contents/Config-0-ModelHeader       Contents/Config-0-Partition
Contents/Config-0-ResolvedFeatures  Contents/CusProps         Contents/Definition
Contents/DisplayLists               Contents/OleItems         Contents/eModelLic
Header2                             ModelStamps               Preview
PreviewPNG                          SwDocContentMgr/SwDocContentMgrInfo
ThirdPtyStore/VisualStates          [Content_Types].xml       _rels/.rels
docProps/…  swXmlContents/Features  swXmlContents/KeyWords
```

Some files have these too: `Contents/Config-0-GhostPartition` (18 of 21),
`Contents/PMISemanticDataDB` (17 of 21), and `Config-0-FeatureBodies/LocalBodies` (1 of 21, the
imported body in PTC GE8080-8).

`Config-0` is configuration 0. A part with several configurations has a `Config-N-…` set for each
one that was rebuilt, and the N can be anything (21, 1885 and 5907 turn up in vendor parts).
Which one was active when the file was saved is told by `Header2`: from about SolidWorks 2020 on,
it's a copy of that configuration's `Contents/Config-N-ModelHeader`. After a rename the document
name inside it differs, and nothing else does ([page 3](3-parasolid-body.md#which-body-is-the-part)).

The ones that matter for geometry:

| stream | holds | see |
|---|---|---|
| `Contents/DisplayLists` | the saved mesh and one surface record per face | [page 2](2-display-mesh.md) |
| `Contents/Config-N-Partition` | the Parasolid body, for configuration N | [page 3](3-parasolid-body.md) |
| `Contents/Config-0-GhostPartition` | wire and sheet bodies: feature inputs, never the solid | [page 3](3-parasolid-body.md#the-other-partition-streams) |
| `Config-N-FeatureBodies/LocalBodies` | imported bodies, one per section | [page 3](3-parasolid-body.md#which-body-is-the-part) |
| `Contents/Config-0-ResolvedFeatures` | the feature tree, plus small one-face Parasolid bodies | [open questions](../research/open-questions.md) |

In a modern file the stream really is called `Contents/DisplayLists`. No modern file has a `__ZLB`
or `__Zip` suffix on it. Those belong to the older containers.

### Saved display arcs and point arrays

After the style string, words 128 and 2 precede four
triples of f64s: start, end, axis origin, and unit axis.
The 235 checked arcs have equal endpoint radii and
their endpoints lie in the same plane perpendicular to
the axis. The axis origin can be outside that plane.
Words 120 and 6 precede a flag, count 3, and three
non-collinear point triples. Words 48 + 24 × n and 5
precede a count n and its point list. These are display
records, not native edge identifiers.
[Widths and checks](https://github.com/blussyya/sldprt-research-dump/blob/c19d08f0d636ccaf816844c8b502878d79216cdf/knowledge/evidence/2026-12-17_v0.5-EXP313.md).

### Saved display text and symbol strings

A kind-10 font record stores its Unicode font name and
an angle. The font size word is 94 plus the encoded
CString byte count. A following kind-18 text record can
store a counted f32 array, one value per UTF-16 code
unit, or a zero u16 and u32 instead. Kind-19 records
store two Unicode symbol strings after the placement
fields. Every checked oriented form repeats the font
angle and stores an orthonormal frame. The size words
are not the physical record lengths.
[Font and text checks](https://github.com/blussyya/sldprt-research-dump/blob/4546b34f2a6a44a9d12cc28ee4d96acc4b92fac2/knowledge/evidence/2026-12-17_v0.5-EXP314.md)
and [symbol variants](https://github.com/blussyya/sldprt-research-dump/blob/31b3eb4ca6f727053b20c671865c353ebc4c9285/knowledge/evidence/2026-12-17_v0.5-EXP315.md).

### DisplayLists version

The DisplayLists version is in the **name** of a stream that contains `_DL_VERSION_<n>`. Over the
45 modern files:

| version | files | faces | rejected |
|---|---|---|---|
| 13000 | 2 | 107 | 0 |
| 14000 | 1 | 375 | 0 |
| 15000 | 39 | 355 | 0 |
| 16000 | 1 | 400 | 0 |
| 17000 | 2 | 177 | 0 |

One grammar reads all five, so across this range the version doesn't pick a layout.

The 122 modern parts in the online sample (public parts saved from 2015 to 2026,
[EXP-084][exp084]) widen that to 3800–19000, still with one grammar:

| version | files | faces | no faces |
|---|---|---|---|
| 3800, 4100, 5000, 7000 | 5 | 258 | 0 |
| 8000, 9000 | 12 | 528 | 0 |
| 10000, 11000, 12000 | 26 | 4,782 | 3 |
| 13000, 14000, 15000 | 32 | 2,632 | 7 |
| 16000, 17000 | 29 | 5,061 | 4 |
| 18000, 19000 | 18 | 3,931 | 0 |

The version is the release that last wrote the stream, which isn't always the one that last saved
the file. In all 175 modern files with a save History, the DisplayLists version is one of the
releases in that History. In 157 it's the last save; in 18 it's an earlier one, and the stream was
carried through the later saves unchanged. A part saved in 2024 that started in SolidWorks 95
carries 3800 that way. Re-saving doesn't always keep it: four parts re-saved in 2026 all got 19000,
and one saved as 2025 got 18000 ([EXP-085][exp085]). The "no faces" parts were all saved without
display data: either no DisplayLists stream at all, or one that holds only view settings
([page 2](2-display-mesh.md#parts-saved-without-display-data)).

### Bounds and environment in a legacy display root

The root of the checked expanded `DisplayLists__Zip` and `DisplayLists__ZLB` sections stores a display bounding box before `uiUserModelEnv_c`. From byte 8, little-endian f64 values store the center (XYZ), upper corner (XYZ), lower corner (XYZ), then the half-diagonal, in metres. The declaration starts at byte 88 or 96. The two u32 words at the start and the optional f64 at byte 88 have unknown meanings.

An environment name follows the declaration. The optional rotation, translation and scale start 17 bytes after the name, after three prefix bytes and the rotation flag. Compare the transform with the same-name environment in `Definition` before reading the rest as a copy. Thirty-six original and 312 SLDPRT-Net boxes agree with the union of their decoded display-face boxes within 1 nm. Two SLDPRT-Net sections fail that comparison. This box describes display data; it is not a solid-model measurement. [Reader and comparisons](https://github.com/blussyya/sldprt-research-dump/blob/b8f7e3db5ceb6c97593eb63c86c8fa07808d25ee/knowledge/evidence/2026-12-17_v0.5-EXP606.md).

In 33 original `DisplayLists__ZLB` sections and 253 SLDPRT-Net sections, an appearance near the front repeats after the `uoBodyPropInfo_c` list. Match the initial color word and four stored f64s; read only the equal portion of the body. The short variant puts the first tail CString four bytes after the f32 pair (90, 1), instead of eight. The packed RGB in the later body can differ from the prefix color. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/ce03a7077cdf302bd3c2f1317ca0b5ae3e31f51f/knowledge/evidence/2026-12-17_v0.5-EXP608.md).

After the font table, 37 original and 312 SLDPRT-Net sections repeat the root environment transform and the following 35 bytes before the light list. In checked codes 3400 through 7000, the copy is preceded by another transform: a flag byte, optional 72-byte rotation, 24-byte translation and 8-byte scale. All three rotations stored in this position are orthonormal and differ from their root environment rotations. The two earlier codes omit this first transform. [Reader and comparisons](https://github.com/blussyya/sldprt-research-dump/blob/4061f3d7ba1a2a4649ca1572d2343785e80de01a/knowledge/evidence/2026-12-17_v0.5-EXP610.md).

## Legacy container (SolidWorks 2011)

The 2011 file is a normal Microsoft Compound File (CFB). The reference reader is strict about it:
it checks sector ranges, FAT and DIFAT bounds, chain cycles, stream lengths and mini-stream access,
handles CFB v3 and v4 headers (only v3 shows up in the corpus), and refuses anything it can't
account for instead of guessing. Inputs and unpacked streams are capped at 128 MiB.

The 25 SolidWorks 2011 models have `DisplayLists__ZLB` (25 of 25), `Config-0-Partition` (25 of 25)
and `Config-0-GhostPartition` (24 of 25), among others.

### The compressed-stream frame

`DisplayLists__ZLB` holds:

```
16-byte GUID 231dd571-da81-48a2-a858-98b21b89ef99
chunks, each:
  u32le inflated length
  u32le compressed length
  zlib member
8 zero bytes
```

That's the same frame a Parasolid partition section uses ([page 3](3-parasolid-body.md#section-frame)),
minus the size word in front: same GUID, same chunks, same eight zeros at the end. A mesh under
1 MiB is one chunk, so then the compressed length is the stream length − 32. Bigger ones come in
several; the 2013 head_back and head_face parts need them joined ([EXP-084][exp084]). The reference
reader rejects any other frame and checks each chunk's inflated length.

## Embedded third-party compound files

In the 61 checked `ThirdPtySTGStore` streams, the first little-endian
u32 gives the length of an OLE file beginning at byte four. Read the
directory and allocation chains within that file. Of the 61 wrappers,
five contain any application streams. The [nested sector check](https://github.com/blussyya/sldprt-research-dump/blob/647af780cdb1265d2795416c7d07af3a9848550b/knowledge/evidence/2026-12-17_v0.5-EXP276.md)
maps the wrapper and sectors, not the application fields.

The code-1950 Implode fixture stores a second strip count and an array of u32 vertex starts after each face's bounds and sphere diameter. All 867 starts equal the cumulative preceding strip lengths across 189 faces. The four checked code-6000 Implode faces have no such array. [Reader and checks](https://github.com/blussyya/sldprt-research-dump/blob/198583375fbf95fcb474cd436a1070c4f28435c6/knowledge/evidence/2026-12-17_v0.5-EXP612.md).

## Configuration blocks

In `Config-N`, the `moPart_c` declaration takes 14 bytes. At sampled save codes from
3400 on, two sizes follow. Each counts bytes after its own word.

```
p = 18 + u32le(14)
require p + 4 + u32le(p) == stream size
```

At codes 1500 and 1950, `moHeader_c` starts at offset 14 instead. The second block in the
3400 and 4400 samples differs from the layout below.

From code 4700 on in the sample, start at `p+4`. Skip six zero bytes. Read a u32 upper
bound on atom IDs and a u32 count. Walk that many `moAtom_c` objects. An ID of 101 can
occur before the last object. [EXP-179][exp179] gives the offsets within an atom.

Three u32 words follow the atoms. The first can differ from the last save code. The next
bounds the ghost IDs. The third is hex 10000000 for no rows, otherwise hex 20000000
plus the row count. All words are little-endian.

```
u32 ID, u32 kind, u32 unknown, i32 -1, u32 flag
if flag == 1: i32 feature candidate
eight zero bytes
```

The flag is 0 for kind 0 and 1 elsewhere. Check that the next class after the last row
is `moRelMgr_c`. Match the [ghost bodies](3-parasolid-body.md#the-other-partition-streams)
by ID in the same configuration.

### Code-3800 configuration header

The single `CMgrHdr2` row at code 3800 ends after its fourth CString. There is no row tail or stream trailer in the ten checked files. Use the code-3400 layout for these records. [EXP-450](https://github.com/blussyya/sldprt-research-dump/blob/652c81ab03741e1486f11e3423ae9e73a30b7da9/knowledge/evidence/2026-12-17_v0.5-EXP450.md) also confirms the saved active ID against the first CMgr row on all 1,000 parts in the independent test set.

### Equation sides

A relationship manager counts equations whose saved text starts with a quoted left name. At the side tag, the first u16 count is usually one. In eight code-16000 rows it is zero; these rows instead save the quoted left name and the right text, including its equals sign, as separate Unicode strings. The 14-byte block before the second string and the trailing index are laid out in [EXP-464](https://github.com/blussyya/sldprt-research-dump/blob/15d8006397751513c1759ec1388bd9f4cd489b39/knowledge/evidence/2026-12-17_v0.5-EXP464.md). The count does not tell us whether an expression was active or how it was evaluated.

### Fonts and dimension styles

Between `moRelMgr_c` and `moEnvFolder_c`, look for a short MFC Unicode string with a
nonempty font name. Count offsets from the end of the string. Read the first f64 as the
height field in metres. The value −1 also occurs. Its meaning is unknown.

At offset 32 require the four little-endian doubles 1, 0, 0, 1. A match on these alone can
give false hits. The next record can start at offset 64. In the samples from save code
17000 on, read one more u32 there. It always says 400. [EXP-180][exp180] gives the
remaining checks and the sizes of the unit records before a dimension font.

The settings before each inline unit set end in two MFC Unicode
strings and a 62-byte tail. At tail byte 48 read i16 −1 and at
byte 60 read u16 zero. The 44 bytes before the first string store
two rows (two f64s and one u32 each), then one more u32. The rows
can differ even within one style. [EXP-550](https://github.com/blussyya/sldprt-research-dump/blob/d368db5c2f25cd9f36fe7c82a9d4ada2f2281c79/knowledge/evidence/2026-12-17_v0.5-EXP550.md) checks
their placement; the field meanings and units remain open.

[EXP-2115](https://github.com/blussyya/sldprt-research-dump/blob/5e2b809eb0e159214b70981fb4a1b170ec1b4dba/knowledge/evidence/scripts/EXP2115/EXP2115.md)
finds a little-endian u16 count of five, 204 bytes after
a checked drafting exclusion unit CString. Five nonempty
counted Unicode strings follow and end at the first checked
font. The layout repeats in 67 Original windows at codes
16000 through 19000 and in three Net files. The string list
does not identify a setting or its effect.

In [EXP-2120](https://github.com/blussyya/sldprt-research-dump/blob/1078e8c0bdad8a5cb6b8e4546c163373d1d378ed/knowledge/evidence/scripts/EXP2120/EXP2120.md),
right-fenced 17-byte packets and left-fenced 12-byte packets
copy earlier typed packets in the same numbered archive.
Read only the form that matches both its local boundary and
the independent complete copy. The mode words and remaining
bytes in the gaps have no assigned application meaning.

In the guarded 18-byte gap before the paired font modes, the
first little-endian word matches every nonzero same-file
Definition drafting enum in the checked Original records.
The independent check repeats the match with 20 GB exceptions.
There are also 18 Original disagreements with the zero ANSI enum.
[EXP-2178](https://github.com/blussyya/sldprt-research-dump/blob/bb9e94bdf7528543db6220b45b9ba47dcbe35cb7/knowledge/evidence/scripts/EXP2178/EXP2178.md) gives the flanks and displacement controls.
The match does not establish a field width, a general copy rule,
or an application setting.

An exact native face name does not bind an archive document
pointer. In two [independent allocation checks](https://github.com/blussyya/sldprt-research-dump/blob/bb9e94bdf7528543db6220b45b9ba47dcbe35cb7/knowledge/evidence/scripts/EXP2179/EXP2179.md),
the same-numbered raw native FACE owner and final attribute word
agree with the candidate, while the ordinary archive prefix stops
before the document reference is resolved. Leave the document
pointer distinct from the native topology join.

### Part-root name and release

The [ordinary part-root prefix](https://github.com/blussyya/sldprt-research-dump/blob/0c7ff6ae1dbb28f68a810ddeb65a4193b89e5ba5/knowledge/evidence/scripts/EXP2165/EXP2165.md)
contains a complete literal `moNodeName_c` and a counted name
behind the guarded `moPart_c` sizes. In many files the name
matches the PART file stem, including siblings that share that
document. A separate little-endian word agrees with a checked
History release in 167 Original cases. It need not match the
current or first saved release.

In [six active/sibling comparisons](https://github.com/blussyya/sldprt-research-dump/blob/318d3c771b51672b1f29d0576afd4d9009487ec8/knowledge/evidence/scripts/EXP2170/EXP2170.md),
the complete root prefix repeats. The complete numbered
ModelHeader matches Header2 only in the selected configuration;
the parsed prefix alone ties one checked Net pair. The actual
selection in those cases comes from the independently checked
CMgrHdr2 flag.

### Framed drafting and light names

The [drafting-standard frame](https://github.com/blussyya/sldprt-research-dump/blob/76b19b56ef5b0741004c4c4461c3aca65c5410bb/knowledge/evidence/scripts/EXP2144/EXP2144.md)
contains a counted Unicode name in 149 checked Original
Config-N gaps. Require the complete prefix before reading
one of the three observed name offsets. The empty equation
count does not own these strings or identify how the standard
affects the application.

The [ordinary light roster](https://github.com/blussyya/sldprt-research-dump/blob/8a9b05eb24d090f7251ca6d33148c08778a6263e/knowledge/evidence/scripts/EXP2149/EXP2149.md)
binds 284 archived names to the checked configuration layout.
Read the full counted environment list and confirm the adjacent
feature-name fences against independently indexed Keywords.
A saved light name need not equal its feature title. The
complete literal directional class qualifies where present;
the following short tags and light body values stay unassigned.

### Counted references before a GUID

The [checked topology-reference records](https://github.com/blussyya/sldprt-research-dump/blob/e4a233dc5971ae73e1be722ab14a7830d77ef195/knowledge/evidence/scripts/EXP1998/EXP1998.md)
contain a counted leading null and ordered archive
reference forms. Count from the first nonnull reference:
the little-endian u32 at −30 includes the null u16 at
−2. A short reference below `0x7fff` takes two bytes.
An extended reference has `0x7fff` followed by a
non-class u32 index. Accept only the exact footer and
counted GUID fences. These checks establish 806
Original lists and 177 independent Net lists. No Net
example in the checked cohort uses the extended form.

An [earlier-copy comparison](https://github.com/blussyya/sldprt-research-dump/blob/5f929c8028caf9338b37e9c12a1ac5c0c71b9a30/knowledge/evidence/scripts/EXP2003/EXP2003.md)
finds all 8,271 earlier copies of these Original
lists before a different GUID. A full list copy does
not identify a GUID or a native topology object.
The strict allocation replays do not reach the
tested targets. The footer and GUID owner stay unknown.

### Copies beside a dimension record

The [width-282 dimension check](https://github.com/blussyya/sldprt-research-dump/blob/342dd0d5d6d5f7184e12af88f209dbd36fb35885/knowledge/evidence/scripts/EXP1990/EXP1990.md)
locates two binary64 copies of the same PMI-checked
parameter in 13 scoped records. Count from the end of
the four stored zero point triples. Read offsets +94
and +118 only inside the verified 130-byte gap before
the short favorite tag. Twelve source values are u32
integers represented as binary64 here; the other source
is a bit-exact binary64 copy. Unequal and zero pairs
also occur, so the framing alone does not supply a
role. Ninety-seven held-out integer pairs repeat the
local short-parameter comparison without a PMI join.

A separate [width-332 pose check](https://github.com/blussyya/sldprt-research-dump/blob/3d70621bc43beca1e2b84050a36fc71fe1b086cf/knowledge/evidence/scripts/EXP1991/EXP1991.md)
finds the stored origin and FACE-directed normal at
gap offsets +104 and +128 before the counted feature
name. Require the exact scoped native saved-name
attribute. The Original and independent Net records
include opposite and same-directed normals relative
to the literal plane, with different FACE senses.
The recovered tuple can match more than one native
FACE. It is not a selector or a replacement carrier.

The [type-74 name-word check](https://github.com/blussyya/sldprt-research-dump/blob/15692f2397b955a5dc1886db21e3727d96fe6e30/knowledge/evidence/scripts/EXP2004/EXP2004.md)
binds 31 saved copies to the same numbered native
FACE naming records. The full short-class, context,
FR, document, feature and second must agree in the
archive. The exact type and word can still match
more than one face in saved states, so the word
cannot select the owner alone. Independent Net
checks admit no additional copy under those guards.

The [short-reference fence check](https://github.com/blussyya/sldprt-research-dump/blob/9e124e2a8f98040dc3fce2481cc46922912b9eb0/knowledge/evidence/scripts/EXP2033/EXP2033.md)
locates four literal zero bytes at the end of the
checked 4- and 8-byte gaps. Their width as a field
and their role remain unknown. Do not apply the rule
to wider gaps.

In a [checked 44-byte variant](https://github.com/blussyya/sldprt-research-dump/blob/0ce88832902c1062a1ad69718bb41653227b0150/knowledge/evidence/scripts/EXP2034/EXP2034.md),
two 20-byte names share the same FR, document,
feature and saved second. Their final words are 1 and
2. Each joins a distinct type-72 FACE name on the
same BODY in the exact numbered source. The faces
do not share a boundary edge. The independent FR
and document anchors do not allocate the leading
short class or choose an active state.

The [nested reference check](https://github.com/blussyya/sldprt-research-dump/blob/8e2bdca324e8df0b6e25b9c40e65832724284ba3/knowledge/evidence/scripts/EXP2036/EXP2036.md)
matches 21 complete 40-byte prefixes to separately
framed references in their own code-9000 streams.
Read the nested prefix at gap +4 in the checked
224- and 232-byte layouts. The header copy does not
transfer the following name or a topology owner.

The [nested child check](https://github.com/blussyya/sldprt-research-dump/blob/d4622f46db86482a7fdc62391c1283a0a4cf7ab1/knowledge/evidence/scripts/EXP2038/EXP2038.md)
locates a short `moExtObject_c` tag and two ordered
preloaded string handles at nested-header +46. In
21 code-9000 records, the ordinary same-numbered
archive resolves both handles, and an earlier literal
FR repeats all six bytes. The parent tag and the
remaining fields are still unassigned.

Two [saved poses](https://github.com/blussyya/sldprt-research-dump/blob/d4622f46db86482a7fdc62391c1283a0a4cf7ab1/knowledge/evidence/scripts/EXP2040/EXP2040.md)
repeat a typed reference plane's origin by bits.
The Original record negates the literal normal;
the independent Net record keeps its sign. The
preceding stamped topology name does not identify
either reference plane as a native FACE.

In the [two checked deletion records](https://github.com/blussyya/sldprt-research-dump/blob/141109c0c999ec21d32a6a04e57f756b86a28a41/knowledge/evidence/scripts/EXP2051/EXP2051.md),
the u32le word 13 bytes after the literal class
declaration matches a native BODY atom in the
same numbered configuration. The next word can
match another atom in a different historical view.
Neither word supplies a unique deletion target
or chooses an active body.

A [separate delete-face declaration](https://github.com/blussyya/sldprt-research-dump/blob/c8c22dac8474a0c8f24f88ba8dfaeedf8c70e372/knowledge/evidence/scripts/EXP2057/EXP2057.md)
supplies 21 literal class bytes. Its repeated following
word does not match a typed FACE ID or native FACE
index in the checked states. Do not reuse the
delete-body offset for this record.

The [thin-spec check](https://github.com/blussyya/sldprt-research-dump/blob/5f581740e48ddaf72e0d3f1aa8311cb95218ab07/knowledge/evidence/scripts/EXP2068/EXP2068.md)
assigns 57 literal class bytes to two `moThinSpec_c`
declarations and one `moFromEndSpec_c` declaration.
A [typed thickness comparison](https://github.com/blussyya/sldprt-research-dump/blob/8f4058feb87363b645258c1555bf5cbde865553e/knowledge/evidence/scripts/EXP2072/EXP2072.md)
does not corroborate a thickness or a feature owner
in any guarded thin-spec payload. The 18 bytes after
each thin-spec declaration stay unassigned.

The [configuration stamp tail](https://github.com/blussyya/sldprt-research-dump/blob/d32a05806d6bf813e293bce075a867078256147a/knowledge/evidence/scripts/EXP2076/EXP2076.md)
contains two empty Unicode CStrings in 57 checked
Original windows, with 69 of 70 bounded Net matches.
Read the pair 144 bytes after the copied stamp ends
and within the next named-node boundary. This
assigns 456 string bytes. The rest of those tails
does not receive a role.

[EXP-2075](https://github.com/blussyya/sldprt-research-dump/blob/c487e5671aaf3f64fe67a64db1008b693ecf8df7/knowledge/evidence/scripts/EXP2075/EXP2075.md)
checks three copied document strings against one
literal source in the same numbered configuration.
Two Original windows give 448 new bytes. A Net
sibling-only counterexample rules out selecting
a configuration from the strings alone.

[EXP-2077](https://github.com/blussyya/sldprt-research-dump/blob/c487e5671aaf3f64fe67a64db1008b693ecf8df7/knowledge/evidence/scripts/EXP2077/EXP2077.md)
reads the point, three basis columns and their
negative projection in two absolute reference
records. The code-15000 point matches a literal
native POINT; the code-16000 point does not.
Neither record identifies a native face or
feature owner. The added fields take 344 bytes.

[EXP-2083](https://github.com/blussyya/sldprt-research-dump/blob/75e72f54555f4971526dfac8a96daea17141d1b9/knowledge/evidence/scripts/EXP2083/EXP2083.md)
checks one feature ID and saved second in each
of four historical GUID records against typed
native naming records. The four pairs account
for 32 more bytes. The following word does not
identify a single-word FACE or EDGE leaf.

The [reconciled extracted ledger](https://github.com/blussyya/sldprt-research-dump/blob/1db11cdba1dd50aa30266b6ef2a0525f98b5bae7/knowledge/evidence/scripts/EXP2095/EXP2095.md)
leaves 3,694,564 outside bytes in ResolvedFeatures
within 6,655,222 extracted outside bytes. Ordinary
Config-N accounts for 813,584 after locating 300
external-object class and count bytes in
[matched embedded headers](https://github.com/blussyya/sldprt-research-dump/blob/1db11cdba1dd50aa30266b6ef2a0525f98b5bae7/knowledge/evidence/scripts/EXP2093/EXP2093.md).
The adjacent 216 bytes remain outside.
The separately expanded archive has a different
offset space.

The [face-radius declaration check](https://github.com/blussyya/sldprt-research-dump/blob/e287b8c7a89adae14a966851f0b9b96a298864d5/knowledge/evidence/scripts/EXP2024/EXP2024.md)
adds two literal ResolvedFeatures class declarations.
Their saved names can point to different native plane
faces or to a cylinder. The cylinder join does not
supply a radius field in the surrounding bytes.

### Terminal exploded-view manager

Read the [four checked terminal forms](https://github.com/blussyya/sldprt-research-dump/blob/ac3fd7a75a7bfa07cef055f33b1d38918f0438a5/knowledge/evidence/scripts/EXP2021/EXP2021.md)
only after the literal `moPrtExplViewManager_c` declaration.
The 199- and 203-byte forms put the release word at +83
and the build word at +95. The 223- and 231-byte forms
use +87 and +99. These positions count from the start
of the declaration. Both words match the same typed
History entry in 217 of 221 Original and 765 of 804 Net
records. The low three bytes hold the checked build code.
The earlier History entry often matches instead of the
final one. This pair is not an active flag or transform.

A [separate same-configuration check](https://github.com/blussyya/sldprt-research-dump/blob/bd724125e00290c1486f265e5a28e5c9f5da826f/knowledge/evidence/scripts/EXP2023/EXP2023.md)
compared the manager words with the ordinary standard
and annotation view rosters. No fixed word copies a
varying tested count or view identifier reliably in the
held-out data. Exploded-view-specific fields remain unassigned.

### Cut-list property tables

Some ResolvedFeatures archives store a u32 row count and the
properties. Each row has MFC Unicode strings for name, type and
expression, two u32 words, then an MFC Unicode saved value. The
first word is 0 for read-only or 1 for editable. The checked
separators between rows take 12 bytes. The second word and separator
fields are unknown. The expression's feature name and the XML owner
can differ. See the checks in [EXP-551](https://github.com/blussyya/sldprt-research-dump/blob/d368db5c2f25cd9f36fe7c82a9d4ada2f2281c79/knowledge/evidence/2026-12-17_v0.5-EXP551.md).

### Equation lists

A `moRelMgr_c` object starts with an archive count. For a nonempty list, the first `moRelation_c` declaration precedes a CString containing the equation text. The next equation strings use the same repeat-class tag. Later saves retain a typed equation-side list after the text; its complete expression tree is not decoded. The [checks](https://github.com/blussyya/sldprt-research-dump/blob/bf59e250757330215a92465316a719dae8100cc6/knowledge/evidence/2026-12-17_v0.5-EXP222.md) find 75 original strings and another 43 in a separate fixture. All 18 supported arithmetic comparisons agree with saved dimensions at printed precision.

### Standard model views

A [standard view group](https://github.com/blussyya/sldprt-research-dump/blob/6f5f54d8163af76260edecde3c7cb1b40be7398f/knowledge/evidence/2026-12-17_v0.5-EXP234.md)
starts with `moView_c` and uses a repeated u16 class reference for
the next nine records. Read a CString name and a u8 rotation flag.
Flag 1 adds nine row-order f64 coefficients; flag 0 uses the
identity. Use the save-code table in the evidence to advance to
the next record.

The six named axial views normally have a third matrix column
along the expected axis. Three checked files reorient their
standard sets. Read the matrix instead of assigning a direction
from the view's name. The oldest checked group, save code 629,
lives in Definition rather than Config-N.

### Annotation view references

In a checked [annotation view list](https://github.com/blussyya/sldprt-research-dump/blob/a53d820f81f36f28e40dd87e1fcde7a025e98b7b/knowledge/evidence/2026-12-17_v0.5-EXP237.md),
read the u16 count before `moAnnotationView_c`. The view ID is
the u32 at byte 85 after the flag and optional matrix. The checked
displayed dimensions cite those IDs. A list can reuse an ID, so
the ID alone is not a unique key for a view record.

## Named nodes

Read `swXmlContents/KeyWords` after extraction. For `KeyWords__ZLB`, expand the
[chunk frame](#the-compressed-stream-frame) first. If the stream starts with hex `85` or
`86`, skip that byte before parsing XML. The older index in `05187d94` starts at byte zero
and lacks feature IDs.

The binary name records span two archives. Match the configuration number regardless of case.
In Config-N, find `ff ff 01 00 0d 00` and the ASCII class name `moEnvFolder_c` directly after
it. The next little-endian u16 is the name record's class reference. Check it against the
word after the first class name in Config-N-ResolvedFeatures, if that stream exists.

Look for that reference followed by `ff fe ff` in both archives. Read a count of UTF-16LE
code units: u8, or u16 after `ff`, or u32 after `ff ff ff`. Skip the string and two u32 words.
The next u32 gives the candidate ID. Check the name and ID together against the index.
[EXP-170][exp170] found candidates that don't occur there. A match doesn't give the length
of the rest of the object.

## Saved configuration

In `CMgrHdr2`, read the rows in `dmConfigMgrHeader_c`. The first u32 in a
row is 1 on the saved active configuration. Its CString name is followed
by u32 configuration ID and u32 change stamp. Read the rest of each row
with the [save-code-specific sizes](https://github.com/blussyya/sldprt-research-dump/blob/5863f2eaaa7b1ef8418c74564345041d96662f70/knowledge/evidence/2026-12-17_v0.5-EXP191.md).

The active ID also appears first in the `CMgr` configuration list. Check
the ID against the named configuration and partition streams. The u32 at
`ModelStamps` +4 agrees with the active row's change stamp in the samples,
but two rows in `03afebf4` share it. Use the active flag to disambiguate.
The flag identifies a configuration, not the age or contents of the saved
display cache.

## Configuration appearance records

In the checked Config-N layout, the first schema-1 `moVisualProperties_c`
object ends at `moUnitsTable_c`. On `05187d94`, a separate plane intervenes,
so the units declaration alone does not establish that boundary. The corresponding VisualStates object ends at
`visStateVisualStateAttribute_c` when that follower is present.
[EXP-198](https://github.com/blussyya/sldprt-research-dump/blob/2388eaf90a4dd2e2aabf31d9074db6ca35bf9763/knowledge/evidence/2026-12-17_v0.5-EXP198.md)
measures these boundaries and checks the CMgr copy byte for byte.
Several configurations can share the same payload, and the display-state
payload can differ. Do not use it to select the active configuration.

A later configuration's short property tag is 8 bytes after its node ID
through save code 9000, or 12 bytes from code 10000. The `CMgr` body
ends before a marker whose first three u32s are 0 or 1, zero, and 101.
[EXP-281](https://github.com/blussyya/sldprt-research-dump/blob/a830a739318948ea27d6e3c8d8d339bed10efb55/knowledge/evidence/2026-12-17_v0.5-EXP281.md)
locates 565 records, with the same boundary found independently in
473 same-configuration body copies. A file with two candidate markers
needs the copy or another boundary check.

## Configuration manager objects

`CMgr` stores external-document records and copies hatch settings from
`Config-N-LWDATA`. [EXP-580](https://github.com/blussyya/sldprt-research-dump/blob/f27ea6fce3597a1aa8cff90eaf8331e013fe65e8/knowledge/evidence/2026-12-17_v0.5-EXP580.md) bounds the document strings and the copied hatch
prefixes. The same-document check uses the path, name and configuration;
a path alone does not identify the configuration.

### Linked atoms

The table starts 8 bytes before the first `moLinkedAtomIdNode_c` declaration.
Read a u32 row count. Each row has a u32 key, class declaration or short class
tag, and the repeated u32 key. Two u16-counted lists of u32 feature IDs follow.

Then read four u32-counted lists of 6-byte entries (u32 atom key, u16 unknown).
In order they store incoming neighbors, outgoing neighbors, all ancestors and
all descendants. All numbers are little-endian. [EXP-582](https://github.com/blussyya/sldprt-research-dump/blob/a32ccd34d108305e93b0f9da9c47c8d225820c76/knowledge/evidence/2026-12-17_v0.5-EXP582.md) checks reachability from
the direct links in 779 tables. The meaning of an edge in the feature model
is not known.

### Creation lists and custom properties

In the zero-header CMgr `suObList` variant, a u16 zero precedes a u32 count.
Each 12-byte row stores a u32 feature ID and a Windows FILETIME, high u32
word first. All words are little-endian. [EXP-584](https://github.com/blussyya/sldprt-research-dump/blob/9bbd1b4d4e4263faa441fb768f27cce3db2eb9a4/knowledge/evidence/2026-12-17_v0.5-EXP584.md) checks the time bytes
against ResolvedFeatures. Nonzero-header objects use another layout.

In `moCustomPropertyList`, a u32 counts the rows after the class. Each row has
three Unicode CStrings, two u32 words and a fourth CString. The first three
strings give the name, type and first value; the fourth is a second value.
The 12 bytes between rows are unknown. [EXP-585](https://github.com/blussyya/sldprt-research-dump/blob/9bbd1b4d4e4263faa441fb768f27cce3db2eb9a4/knowledge/evidence/2026-12-17_v0.5-EXP585.md) checks the width and
compares the value strings with the independent OLE property stream.

### Scene material slots

A `pwSceneData_c` scene stores three Unicode CStrings, then four u32 words
and a u32 material count. Each material row contains a u32 slot, a `.p2m`
path, a role CString and 16 unknown bytes. The six tested roles are floor,
ceiling, north, south, east and west. [EXP-587](https://github.com/blussyya/sldprt-research-dump/blob/83e17caa3f01246eab731214775ed224a0175e2b/knowledge/evidence/2026-12-17_v0.5-EXP587.md) checks 192 scenes and
compares the 150 with a matching DisplayLists copy. The matching prefix
does not locate the end of a scene.

## Definition records

`Definition` stores a display transform as an optional 3 × 3 rotation, three translation values and a scale. All 442 checked rotations pass the orthonormality test, and exact 104-byte copies also appear in `DisplayLists`. These transforms do not establish a placement for the native solid.

The counted `moLineStyle_c` table gives a key, localized label and signed f64 pattern values per row. The following `uiLineFontMgr_c` table assigns a style to each use key. Each document with both tables had one `DUMMYTHREAD` style absent from the local patterns. See [the transform and line-table layout](https://github.com/blussyya/sldprt-research-dump/blob/2fca21b06f83301ee5b5429f1d6c6792ba072268/knowledge/evidence/2026-12-17_v0.5-EXP211.md).

## Document content manager strings

A checked `SwDocContentMgrInfo` layout starts with `moBCModeInfo_c`,
two empty Unicode CStrings and a u32 between them. The
[15-string walk](https://github.com/blussyya/sldprt-research-dump/blob/52c0d8bce3f0ba8dab146ea82e7a97bc71bd389e/knowledge/evidence/2026-12-17_v0.5-EXP283.md)
reaches the end in 394 streams. Eleven fields repeat the same
configuration name; the named feature fields can be checked
against KeyWords. Forty-one streams have other layouts, so an
ordinary single-configuration end does not describe every file.

The two counted lists at the start also read in all 435 checked
streams. The first count is six bytes after the second empty
CString. Each entry has a configuration CString and feature
CString. The second count immediately follows; those entries
have a configuration CString and a second string whose role
is not established. The first list can name only a subset
of configurations. See [EXP-284](https://github.com/blussyya/sldprt-research-dump/blob/aeed894b278789d4b4f2fb0314e329d5db6c1725/knowledge/evidence/2026-12-17_v0.5-EXP284.md).

### Configuration IDs and later lists

The third content-manager list has a u32 count, then a
configuration-name CString and a u32 ID per row. All 539
pairs matched `CMgrHdr2` in [EXP-286](https://github.com/blussyya/sldprt-research-dump/blob/cbdee1b5cd1de5ede13805f1cb4e08974dfc69cd/knowledge/evidence/2026-12-17_v0.5-EXP286.md).

Read one configuration CString after the list, then the
schema-0 `su_CStringArray` declaration, a u16 count and its
CStrings. One open u32 precedes a counted pair list. Both
lists and the array read in all 435 checked streams.

### Parallel content lists

After the pairs, read three open u32s, then a u32 count of
configuration groups. A group has a configuration-name
CString and a u32 item count. A nonzero count appears twice
and precedes that many u32 ID and CString rows. A zero count
has no second word. The next list uses the same group layout
but stores a u32 value instead of each CString. The ordered
IDs agree across both lists; none of the 677 name and ID
pairs identifies the same pair in `KeyWords`.

An open u32 follows. Four counted lists remain, with a
configuration-name CString and a 4-, 8-, 4- or 4-byte field
block per row. That walk reaches the exact end of all 435
checked streams ([EXP-289](https://github.com/blussyya/sldprt-research-dump/blob/e6ca449416b5c9d8ecdc26225071e2fdb9c48743/knowledge/evidence/2026-12-17_v0.5-EXP289.md)).
The row values and remaining numeric fields have no assigned
application meaning.

### Feature conversion tables

The [conversion record](https://github.com/blussyya/sldprt-research-dump/blob/62e030b72e11f475a70c076a9dcacf0f8f18bb1a/knowledge/evidence/2026-12-17_v0.5-EXP364.md) begins at `moConvertFeatIds_c` and runs to the end of the three checked CMgr streams. It gives 30-, 16- and 8-byte tables, then a fourth table whose compact rows take 93 bytes at code 15000 or 24 at 16000. The first, second and fourth tables have the same numbers in different orders. A repeated number is the key; do not pair the three tables by row.

The [cross-archive naming check](https://github.com/blussyya/sldprt-research-dump/blob/62e030b72e11f475a70c076a9dcacf0f8f18bb1a/knowledge/evidence/2026-12-17_v0.5-EXP362.md) finds the same feature IDs and stored seconds in VisualStates, Config-N and CMgr that occur in ResolvedFeatures. Learn the tag and document slot in the archive being read. They are not file-wide constants.

In the checked [code-16000 record](https://github.com/blussyya/sldprt-research-dump/blob/73dff184bf3858d4568d91b8784076580ea01a47/knowledge/evidence/2026-12-17_v0.5-EXP366.md), the third table follows the first table's order. Map its first-table number to the fourth-row key to find the named feature. The category equals that feature ID plus 22 in all 540 rows. This offsets rule has one file as a witness.

## Document header logs

`Header2` and the active `Config-N-ModelHeader` share the counted feature-log prefix in all 246 checked pairs. Only 205 of those pairs match through the end of the stream. Use the flagged configuration row to identify the active ID rather than requiring a whole-header match.

A `moLogs_c` object stores a counted list of `moStamp_c` objects, a little-endian u32 and a feature name. Each stamp stores a little-endian u16 event code (`0` created, `1` modified, `2` deleted), four bytes of unknown words, a little-endian u32 timestamp in seconds and an event string. The event word matched the string in all 63,573 compared stamps. Some logs lack a creation stamp or no longer match the keyword index. See [the header checks](https://github.com/blussyya/sldprt-research-dump/blob/6abf695d48e02e8352d72c5ff096c07fd225846f/knowledge/evidence/2026-12-17_v0.5-EXP210.md).

Legacy `Config-N` streams can contain an embedded `moHeader_c`; the oldest checked example keeps it in `Definition`. The three repeat-class tags are two higher than in a standalone `Header2`. The [embedded header checks](https://github.com/blussyya/sldprt-research-dump/blob/891412b51ae976c3336277e77bbdd5adac2f11e1/knowledge/evidence/2026-12-17_v0.5-EXP221.md) found eight original cases in which the embedded logs differ from `Header2`. Keep the logs attached to their own configuration.

### Component property list

The `moUnitComponent_c` body starts with three bytes
`02 00 00` and a u32 count. A nonempty list's first property
body starts at byte 11, after a u32 value 1. [EXP-301](https://github.com/blussyya/sldprt-research-dump/blob/040ab724bf364b8e2fafbcd5510c247f646c8f1f/knowledge/evidence/2026-12-17_v0.5-EXP301.md)
checks 1,559 property starts across 141 lists. Each checked
prefix has three more u32s, two Unicode CStrings and four
f64s. The count does not frame each later selector object.
In 368 empty lists, the next curvature class starts at
byte 12. Some other empty forms have a different ending.

## Configuration unit tables

The configuration record contains a counted unit table. Its nested length-unit objects have four observed sizes: 36, 44, 48 and 62 bytes. A separate property document, `swXMLContents`, supplies the display linear unit. In 413 documents with both records, the first length-unit object's code `2` appeared with `mm`, `cm` and `inch`. Do not use that word as a display unit enum.

The display unit and printed precision explained 1,489 of 1,498 dimensions compared with native SI ranges. All 143 compared angles agreed at the printed precision. The nine length failures include displayed values outside their paired PMI values; do not rescale native geometry to match the summary text. See [the table layout and ends](https://github.com/blussyya/sldprt-research-dump/blob/7035cef02d9afb45611da7c48cff00feba7e7252/knowledge/evidence/2026-12-17_v0.5-EXP207.md) and [the display-unit comparison](https://github.com/blussyya/sldprt-research-dump/blob/d059e774c19c32043ff19ffd6837ca84cc83bfb6/knowledge/evidence/2026-12-17_v0.5-EXP208.md).

## CAMWorks streams

A part can have both `GSSLMachineWorks` and `GSSLCAMWorksPDM`.
The first stores the CAM version as f32 at byte 8 and a counted date
string after it. The 284-byte PDM form gives the same version to two
decimal places and the same date as UTF-16LE strings. [EXP-206](https://github.com/blussyya/sldprt-research-dump/blob/f174893119b134f88bd3df577acb9340d18eabab/knowledge/evidence/2026-12-17_v0.5-EXP206.md)
gives both headers and checks them on 124 pairs. These versions do not
select the CAD file layout or identify the body geometry.

### CAMWorks settings and indices

`MWDocSettings` has 12 counted child tables. Each value uses an archive
class tag, a Unicode CString key and a scalar or CString value. The repeated
class tags use consistent widths within an archive. [EXP-376](https://github.com/blussyya/sldprt-research-dump/blob/d6e3854eb8782f8849d7b813e88526b1479f1e1f/knowledge/evidence/2026-12-17_v0.5-EXP376.md)
checks the full table order in 124 parts. Its CAMWorks simulation deviation
setting is not a verified SolidWorks display tolerance.

The first `MWConfiguration` repeats the manager's configuration key.
The schema-2 object index has counted lists of u32 object numbers preceded
by class-name CStrings. The trailing u32 can repeat the count or be zero.
[EXP-377](https://github.com/blussyya/sldprt-research-dump/blob/d6e3854eb8782f8849d7b813e88526b1479f1e1f/knowledge/evidence/2026-12-17_v0.5-EXP377.md) checks the index boundaries
without treating the numbers as native topology IDs.

### CAMWorks object metadata

Two base-class tags, `0x8004` and `0x8005`, and a zero word precede four UTF-16 CStrings. The third and fourth are empty or date-shaped. A u32 selector, u32 zero and u16 precede the fifth string. The sixth follows the words 0, −1 and a u16 zero. The fifth string often repeats the second, and the sixth sometimes repeats the declaring class name. Neither the selector nor the u16 establishes the kind of object.

[EXP-489](https://github.com/blussyya/sldprt-research-dump/blob/b7b0600e417e59ab70843ba20a3997fa832ab0a5/knowledge/evidence/2026-12-17_v0.5-EXP489.md) records the prefixes across three sets. For records without a checked declaration, it requires the copied string but leaves the class unresolved.

## Named feature-node fields

The [feature-node version and time checks](https://github.com/blussyya/sldprt-research-dump/blob/41025bbe7b2111c0cf84ffd11402d0c48462e6de/knowledge/evidence/2026-12-17_v0.5-EXP203.md)
compare both release/date pairs with History. At 46 bytes after the second
CString, read the FILETIME as two little-endian u32 words, high first.
The [child-list variants](https://github.com/blussyya/sldprt-research-dump/blob/41025bbe7b2111c0cf84ffd11402d0c48462e6de/knowledge/evidence/2026-12-17_v0.5-EXP204.md)
give the transition and short-node count positions. For an escaped reference,
read u16 `7fff` and a u32 below `80000000`. An inline object is a separate case.


Some archived Notes-end tails copy the file's latest History
release and build date before a typed surface body or ink
markup folder. The checked word pairs are at offsets +69/+81
or +61/+65 from the guarded tail start. Compare both
little-endian u32 values to History before accepting either
layout. The date uses year and ordinal day as YYYYDDD.
See [EXP-1486](https://github.com/blussyya/sldprt-research-dump/blob/256b58c0cf995b37373974e31fa0fc3fef698214/knowledge/evidence/2026-12-20_v0.5-EXP1486.md)
for the name, width and lead guards. The copies do not resolve
the native feature owner.

### Feature folder endings

After the named node's terminal u16 `2`, the shared ending occupies 4 bytes through sampled save
code 9000, 8 at 10000, and 12 from 11000. Read the class-specific fields after that. The History
folder reads its u16 item count next through 10000, or after four more bytes from 11000.
[EXP-250](https://github.com/blussyya/sldprt-research-dump/blob/950559db0b69925e7a546a3dac1e4dff3a12c32a/knowledge/evidence/2026-12-17_v0.5-EXP250.md)
gives the folder and default-plane widths tested against the next class declaration. The shared
ending's words and some folder variants remain unassigned.

The counted History items each carry a reference to a feature. From code 10000 the fixed 18-byte
item prefix is followed by a CString; the tested strings are empty. Read the feature and preloaded
component tags, then the component body: 43 bytes through code 10000, 67 at 11000, 75 at 12000,
79 at 13000–16000 or 83 at 17000–19000. The next u32 is the feature ID. The following u32 rarely
matches the matching feature node's timestamp, so its meaning is open.
[EXP-252](https://github.com/blussyya/sldprt-research-dump/blob/24aacb45a293cef299be0f5bd70aa5317da37dd3/knowledge/evidence/2026-12-17_v0.5-EXP252.md)
checks 3,471 items across 410 lists.

Walking the archive with these release-dependent widths and the checked component widths reaches 2,355 more independently indexed nodes across the original and SLDPRT-Net sets. The number of complete archives does not change. [Archive walk checks](https://github.com/blussyya/sldprt-research-dump/blob/ad97d27ffdd8dede4d621cf86030f37ad15dc15a/knowledge/evidence/2026-12-17_v0.5-EXP642.md).

In 69 checked long feature-folder endings, a short reference after a zero u32 points to an earlier note-area object. A second short reference 30 bytes later points to the closing folder itself. The reader leaves the intervening bytes and remaining ending open. One original variant points to a different class and does not have the checked self reference. [Archive reference checks](https://github.com/blussyya/sldprt-research-dump/blob/cc2cf7b5589351230cce6ef016f66b7aab4a869d/knowledge/evidence/2026-12-17_v0.5-EXP644.md).

The checked older annotation cabinet starts with u16 0 and two f64 values of 1. The guarded short reader verifies another 627 indexed nodes without adding a complete archive. The values' display role is still open. [Cabinet comparison](https://github.com/blussyya/sldprt-research-dump/blob/913798647042f964c082b05a84de7584cb31a324/knowledge/evidence/2026-12-17_v0.5-EXP646.md).

In the checked code-8000 and -9000 History lists, the 18-byte item prefix can be followed directly by a typed `moCompFeature_c`, without a CString. The adjacent feature ID appears in the independent KeyWords index in 1,232 of 1,245 items; the other 13 are original. [Short History item checks](https://github.com/blussyya/sldprt-research-dump/blob/a88a7303ce0e5779542a9e38d6859dc2c68ee4bd/knowledge/evidence/2026-12-17_v0.5-EXP667.md).

Where `moInkMarkupFolder_c` ends with a short word followed immediately by a literal solid-body or equation folder, keep the word separate from that following object. The independent index confirms 94 of 95 checked boundaries. In another guarded code-11000 variant, a short `moDetailCabinet_c` holds six zeros and one nonzero u16 before a literal solid-body folder; 104 of 105 following nodes agree with the index. Neither word resolves as a live object in these reads. Together with the older History form, these variants reach 2,919 more indexed nodes without adding any complete archive. [Markup footer checks](https://github.com/blussyya/sldprt-research-dump/blob/a88a7303ce0e5779542a9e38d6859dc2c68ee4bd/knowledge/evidence/2026-12-17_v0.5-EXP666.md) and [Cabinet footer checks](https://github.com/blussyya/sldprt-research-dump/blob/a88a7303ce0e5779542a9e38d6859dc2c68ee4bd/knowledge/evidence/2026-12-17_v0.5-EXP668.md).

## Extrusion end specs

The [checked `moEndSpec_c` records](https://github.com/blussyya/sldprt-research-dump/blob/d5defee785057cc21187fc901550e4f461deaf32/knowledge/evidence/2026-12-17_v0.5-EXP232.md)
start with 24 bytes after the class tag, then two dimension object
slots. The little-endian u32 at byte 16 is 0 in the checked
blind-depth records and 1 in the checked through-all cuts. A through-all
cut has two null slots in this sample. A depth slot leads through a
dimension handle to the length parameter in metres. Two stored
depths can be required: the paired crossed-cylinder STEP exports
span 20 mm along each extrusion axis, from two 10 mm depths.

The check covers save codes 4700 and 15000. It does not establish
the other end-condition values in the file, and the earlier u32 at
byte 10 does not reliably identify the condition.

### Mid-plane and from-end records

The checked one-depth `moEndSpec_c` mode 0 starts at the sketch plane.
Mode 6 puts the midpoint on it. Both store the full depth.
[EXP-593](https://github.com/blussyya/sldprt-research-dump/blob/126d4661db61f5944dc1368e998dd5163982fdfc/knowledge/evidence/2026-12-17_v0.5-EXP593.md) tests this against 84 existing SolidWorks STEP files at 1 nm.

For one-depth mode 0, byte 10 is 0 for the direction along the saved sketch
plane normal and 1 for the direction against it. [EXP-596](https://github.com/blussyya/sldprt-research-dump/blob/f780be372a6a64f95908dd6b24e0de7a685aedb2/knowledge/evidence/2026-12-17_v0.5-EXP596.md) checks
106 paired exports, including three reversed extrusions. The result does
not apply to two-depth or surface-driven end specs.

A literal `moFromEndSpec_c` body is 32 bytes in the cases bounded by
[EXP-591](https://github.com/blussyya/sldprt-research-dump/blob/5f4ef1ef833769dc771896a601ccce7cb57310c9/knowledge/evidence/2026-12-17_v0.5-EXP591.md). Its common body contains 28 zero bytes followed by an i32
−1. These are not required values; the meanings of the fields are unknown.

### Through-cut direction

In 21 checked `moICE_c` features with one body scope and two null dimension slots, byte 10 of `moEndSpec_c` has the opposite polarity to the one-depth blind boss. Value 0 cuts against the saved sketch normal; value 1 cuts along it. All 25 bores match the sketch radius, axis and entry plane in the paired STEP within 1 nm. The check covers save codes 4700 and 15000, not other cut modes or multibody selection. [STEP checks](https://github.com/blussyya/sldprt-research-dump/blob/24babfd4880538d6fd24118d8fb6b31c9179c52e/knowledge/evidence/2026-12-17_v0.5-EXP635.md).

In a separate SLDPRT-Net check, 43 bores from 28 features agree across ten save codes. These all use value 0. Another 18 circles fail the geometric checks and stay unassigned. [Held-out STEP comparisons](https://github.com/blussyya/sldprt-research-dump/blob/fd2e18925b61d042e5454d74422326f23fb2d06b/knowledge/evidence/2026-12-17_v0.5-EXP636.md).


Two distance placement triples project onto the two STEP cap planes in 105 paired parts. Relative to the end of the saved length parameter, they start at bytes 21 and 45 through save code 9000, or 23 and 47 from 10000 in the checked cases. The triples are little-endian f64 values in metres. A held-out follow-up accounts for the five failures. A literal tolerance tag and its 107-byte body move the modern points to 152 and 176. In three verified reversed blind cases, the pair runs from the sketch plane to the negative cap. [Tolerance and direction checks](https://github.com/blussyya/sldprt-research-dump/blob/f3e0e1bc375b890eccbc0ca27791d0a7da3eb6bd/knowledge/evidence/2026-12-17_v0.5-EXP649.md). The projection does not identify positions on the trimmed face. [Cap point comparisons](https://github.com/blussyya/sldprt-research-dump/blob/913798647042f964c082b05a84de7584cb31a324/knowledge/evidence/2026-12-17_v0.5-EXP647.md).

A later point pair starts 262 bytes after the first cap point in four original and twenty held-out parts. The two points are translated by the same nonzero vector perpendicular to the extrusion axis. They project onto the same two independent STEP cap planes within 1 nm. The next 48 bytes store those points in reverse order, bit for bit. This does not identify the dimension glyph anchor or a trimmed rim point. [Translated point pairs](https://github.com/blussyya/sldprt-research-dump/blob/8fdecf17dc1fdc0e154e77d86dc8b68a639f9ff9/knowledge/evidence/2026-12-17_v0.5-EXP650.md).

In a separate radius record, `ThreeDRadiusDim_c` stores two bitwise copies of an XYZ point. Read the triples at bytes 29 and 53 from the start of the f64 radius through save code 9000, or 31 and 55 from code 10000 in the tested files. One code-9000 tolerance object moves them to 118 and 142. The points match the centre of an equal-radius STEP circle in 146 parts and lie on an equal-radius cylinder axis in 20 others. Seven paired STEP parts give neither match. Centre and radius do not always identify a unique edge. [Radius placement checks](https://github.com/blussyya/sldprt-research-dump/blob/95a35fbf682d7f1bfb2844696d0607168409409e/knowledge/evidence/2026-12-17_v0.5-EXP652.md).

The native partition for the same configuration gives one matching circular edge in 119 of the STEP-confirmed cases, four ambiguous cases and 23 with no matching edge. Each of the 20 axis-only cases still matches a native cylinder axis. This uses no display mesh and does not prove the archive edge reference. [Same-configuration checks](https://github.com/blussyya/sldprt-research-dump/blob/1d674173e07cf4936a71309e624c9b5b28f1cca6/knowledge/evidence/2026-12-17_v0.5-EXP654.md).

The eight complete fillet archives give a separate ownership check. The radius annotation's edge points to the earlier input edge in the same fillet. Code 15000 uses a short archive reference in five cases. Code 4700 copies the input edge's tag and key in three. The input edge's naming tree points to an independently indexed extrusion. This does not identify a native edge node. [Fillet input edge references](https://github.com/blussyya/sldprt-research-dump/blob/20852ac7d2cedda561cfe34ae687d6fa66fe4b07/knowledge/evidence/2026-12-17_v0.5-EXP655.md).

### Feature bounds

A `moBBoxCenterData_c` record starts with u32 1, three little-endian f64 center coordinates in
metres and an f64 diagonal length in metres. The two u32 words at offsets 36 and 40 are unassigned.
Read the list count as u16 at 44, the observed zero or one u32 values at 46, and a zero u32 after
the list. Some records insert a GUID CString and six bytes before the owner tag.

The older u32 count takes part of the first value. That fails on five records with nonzero values.
[EXP-249](https://github.com/blussyya/sldprt-research-dump/blob/78fa6289fb082847b08e0f06cc028caefc957fe2/knowledge/evidence/2026-12-17_v0.5-EXP249.md)
gives the owner checks and 18 comparisons against native bounds from the same configuration.
The list's purpose and the two observed −1 diagonal values remain open.

Fifty-five feature boxes match an earlier native body but do not match any fully compared analytic final solid. Use a replay of the same configuration and test the centre and full diagonal at 1 nm. The box alone does not identify the shape or native state. [Historical box checks](https://github.com/blussyya/sldprt-research-dump/blob/24a6d60731e24e53f3ce34d80b8fe8d184cabe98/knowledge/evidence/2026-12-17_v0.5-EXP683.md).

After an annotation view's `templatewidth=` CString, a
bitmap can start with three u32s for width, height and row
stride, then u16 plane and bit counts. The 32 checked headers
store 80, 60, 320, 1 and 32. Read height times stride bytes;
an `IdsToShow=` CString starts immediately after those pixels.
[EXP-295](https://github.com/blussyya/sldprt-research-dump/blob/2228b9290462af004436e7f2cce87e94b95cc261/knowledge/evidence/2026-12-17_v0.5-EXP295.md)
checks that exact boundary at save codes 11000 and 15000.
The channel order and row orientation remain open.

### Saved display lines

A checked line-style record has a 26-byte prefix and a
Unicode CString. When the next u32s are 80 and 4, read two
f64 coordinate triples and one zero byte. The triples give
the endpoints. A following style header starts exactly there
in 4,082 checks. [EXP-299](https://github.com/blussyya/sldprt-research-dump/blob/75dae48/knowledge/evidence/2026-12-17_v0.5-EXP299.md)
checks 4,517 lines, including 15 original rectangles with two
diagonals. Other geometry tags use different layouts.

After the three [relation lists](https://github.com/blussyya/sldprt-research-dump/blob/dfd64cef4d07ede147a182176db0f161d94c1805/knowledge/evidence/2026-12-17_v0.5-EXP503.md), ten zero bytes precede a short class tag and a u16 count. All 650 tested lists have display records at that count. Read each view count at body byte 151, then the u32 view IDs. The child tag can start ten bytes after the ordinary save-code header. Follow the handle with four Unicode CStrings; 119 code-13000 records add four bytes before these strings. The favourite-shaped tag and two words start 310 bytes after the last CString. The [final footer](https://github.com/blussyya/sldprt-research-dump/blob/aacb845c6243fc9123caa8388b01bd27b731ab51/knowledge/evidence/2026-12-17_v0.5-EXP505.md) ends before a 170-byte sketch trailer. The tested layout has u16 2 and u16 1 at trailer byte 12 and an empty Unicode CString at byte 88. The region-list tag follows at byte 170; it can be null. The checked footer contains an identity matrix at byte 70 after the favourite words and fixed-position empty CStrings.

The [sketch trailer's u32 at byte 24](https://github.com/blussyya/sldprt-research-dump/blob/be0791ed2f4956392e83d36301e692335f54ae6e/knowledge/evidence/2026-12-17_v0.5-EXP507.md) is one above the largest stored line ID in the nearest earlier readable sketch for all 650 tested lists. The preceding u32 is one or two above the largest stored point ID. This ties the trailer counters to the sketch but does not identify the relation handles' targets.

The same layout follows [ordinary counted relations](https://github.com/blussyya/sldprt-research-dump/blob/222130788a7b3014a75e88bb0e598e6b057dc354/knowledge/evidence/2026-12-17_v0.5-EXP508.md) at save codes 7000 through 18000. The check reads 3,400 more lists and finds the same identity matrix and empty footer strings in every displayed item. The sketch trailer can start with u16 1 instead of 2 at byte 12; the following word is still u16 1. The list reader leaves other archive objects that fail its checks unassigned.

A [literal favourite handle](https://github.com/blussyya/sldprt-research-dump/blob/92f30731e6958e236332ace0616d97f3c7e8e886/knowledge/evidence/2026-12-17_v0.5-EXP510.md) can replace the short class tag. Its u32 zero and i32 −1 follow the declaration. For code 5000, read the child handle at body byte 370 plus four bytes per view, then read four Unicode CStrings after the 79-byte child payload. All 237 tested lists at that save code close. The [earlier trailer check](https://github.com/blussyya/sldprt-research-dump/blob/ed784eabef0d3a34b24177a58bb02fbec7738375/knowledge/evidence/2026-12-17_v0.5-EXP516.md) bounds the final footer in 235 of them. For codes 4700 and 5000, the trailer’s two u16 words are at byte 8, the two u32 ID bounds start at byte 16 and the CString is at byte 78. For codes 7000 and 8000 the offsets are 12, 20 and 88. The position of the following region tag remains open for these early layouts. In [longer display lists](https://github.com/blussyya/sldprt-research-dump/blob/ed784eabef0d3a34b24177a58bb02fbec7738375/knowledge/evidence/2026-12-17_v0.5-EXP514.md), a favourite can begin 318 bytes after the fourth CString with either class-tag form.

In [annotation text](https://github.com/blussyya/sldprt-research-dump/blob/92f30731e6958e236332ace0616d97f3c7e8e886/knowledge/evidence/2026-12-17_v0.5-EXP512.md), the `moGenericText_c` declaration is followed by a Unicode caption. Checked `moTextDataChar_c` bodies have the caption's code-unit index at bytes 0 and 4, and the u16 code unit at byte 36. Property substitutions and styles are not decoded by this check.

An [inline character format](https://github.com/blussyya/sldprt-research-dump/blob/9b52154a79f733f7d544a368a132f94b5eaeb9ff/knowledge/evidence/2026-12-17_v0.5-EXP518.md) can extend the displayed-dimension settings. When present in the checked code-11000 records, u32 1 at body byte 292 plus four bytes per view precedes the class tag. Read its Unicode CString and 62 more bytes. The 94-byte payload is the same in the literal and short-tag copies. The surrounding class and payload shift the later handle by 114 or 96 bytes, respectively. These records come from one archive.

The checked [annotation point and attachment declarations](https://github.com/blussyya/sldprt-research-dump/blob/9b52154a79f733f7d544a368a132f94b5eaeb9ff/knowledge/evidence/2026-12-17_v0.5-EXP519.md) lead to three f64 coordinates. The next triplet repeats the first in all checked attachments. In the sampled absolute points it either repeats it or is zero. Neither observation fixes the end of the object.

Outside the counted lists, [display frames](https://github.com/blussyya/sldprt-research-dump/blob/f622e61f3ec5cbbbe627575febc32ffced4ba141/knowledge/evidence/2026-12-17_v0.5-EXP522.md) can be recognized by eight zero bytes at body byte 0 and `ff ff 00 00` at byte 16. Check the views, child handle, CStrings and favourite. Of 4,413 comparable view IDs, 4,293 match their configuration's annotation view table. The signature does not assign the enclosing object's boundary or the display owner.

### Displayed dimension settings

For the tested `moDisplay*Dim_c` declarations, read the u32 annotation-view count at byte 151
and the u32 IDs after it. The handle starts at a base that depends on the last save code, plus
four bytes per ID. The observed bases are 370 at 4700, 392 at 7000, 396 at 8000–10000,
400 at 11000–13000, and 552 at 14000–19000.
[EXP-257](https://github.com/blussyya/sldprt-research-dump/blob/ccc64ee861b3c2a7de9d811fe0c20e26f109a19b/knowledge/evidence/2026-12-17_v0.5-EXP257.md)
checks these offsets against 530 immediate handle declarations. It does not decode the remaining
display settings.

A displayed sketch-dimension handle stores its parent
`sgSketch` pointer 12 bytes before its first Unicode
CString. [EXP-288](https://github.com/blussyya/sldprt-research-dump/blob/f0de946142f1800bfd91b518a1e7031bc537bbee/knowledge/evidence/2026-12-17_v0.5-EXP288.md)
reports the save codes, handle classes and byte offsets.
The pointer is a u16 CArchive back-reference in all
218 checked handles. It does not frame the later sketch
chain records.

In adjacent `moDisplayDistanceDim_c` rows, the next class tag
follows 42 bytes at save code 9000 and 50 at code 11000,
measured from the end of the 374-byte block after the
favourite object. [EXP-291](https://github.com/blussyya/sldprt-research-dump/blob/460a674feab395ead5a88316999c7a0e0ff80b83/knowledge/evidence/2026-12-17_v0.5-EXP291.md)
also checks the older profile ending: no bytes after the
second list, or four zero bytes after the contour chooser,
before a new extrusion or revolution declaration. This gets
180 held-out feature streams past the sketch and into the
following extrusion, where the reader stops again.

A short display-and-handle tag pair can recur with different
leading settings bytes in the same archive. Require both tags,
the checked widths and four Unicode CStrings. [EXP-304](https://github.com/blussyya/sldprt-research-dump/blob/675e4ec87c825438a4b8557664a736754e650900/knowledge/evidence/2026-12-17_v0.5-EXP304.md)
uses that check to locate 160 additional prefixes.

The favourite tag usually starts 310 bytes after the fourth
CString. A second checked shape uses 282 bytes. The literal
`moFavoriteHandle_c` and the short-tag form both store u32 0
and i32 −1 after the tag. [EXP-305](https://github.com/blussyya/sldprt-research-dump/blob/39fcaba2bea59d21638832ca2d3f9da90549bbf3/knowledge/evidence/2026-12-17_v0.5-EXP305.md)
checks 1,532 boundaries and describes how to reuse a short tag
locally. The placement fields before it remain open.

The [angular display check](https://github.com/blussyya/sldprt-research-dump/blob/0e8ed3a409b2bbb72bfc16a8975983ffb6c7571d/knowledge/evidence/2026-12-17_v0.5-EXP346.md) finds a nested `AngleDim_c` at the radial handle width minus 12 bytes after the outer handle tag. A u32 1 leads to `moAngleParameter_c`. For checked save code 9000, read the radian f64 18 bytes after the parameter name. The other checked offsets are 14 at code 4700 and 22 from 10000. A copy of that f64 appears 298 bytes after the four display CStrings in 227 cases.

The [reference dimension handle](https://github.com/blussyya/sldprt-research-dump/blob/0e8ed3a409b2bbb72bfc16a8975983ffb6c7571d/knowledge/evidence/2026-12-17_v0.5-EXP347.md) reaches `moRefDim1E_c` or `moRefDim2E_c` at the same offset. Its selector 1 leads to an RD parameter name; selector 2 begins with two unassigned u32 values.

Literal `moDimText_c` starts with a Unicode caption. After 28 bytes
come a font tag and a second Unicode CString. The gap contains three
f64 values and a u32 1. The third f64 is zero in the checked records.
[EXP-367](https://github.com/blussyya/sldprt-research-dump/blob/b9667646f4004ca07a88aae4030ac9b916e730c2/knowledge/evidence/2026-12-17_v0.5-EXP367.md) checks the offset but
does not establish an on-screen anchor.

### Long style records

Between two checked font records, the long form can start with two
17-byte fields, each a 1 followed by 16 zero bytes. Pairs of f64s
have the same bits except the sign, including signed zero in the
later block. [EXP-573](https://github.com/blussyya/sldprt-research-dump/blob/8bf2b63e1f609072588ced46bf47a31ffa23f8dc/knowledge/evidence/2026-12-17_v0.5-EXP573.md) and [EXP-575](https://github.com/blussyya/sldprt-research-dump/blob/372cb212feda40413b3e786c20454dcbe72b6356/knowledge/evidence/2026-12-17_v0.5-EXP575.md) give the offsets.
The checked 992- to 1,004-byte forms end at the next font. Four f64
constants start 84 bytes before that font. The older code-5000 forms
can be longer and need a separate tail rule. The fields' effects on
display are unassigned.

### Named parameter handles

In the checked two-handle forms, read the little-endian f64 after the
parameter header. The first handle starts 43, 44, 47 or 48 bytes after
that value starts. Each 12-byte handle has a u16 class tag, a u16 slot,
i32 −1 and u32 zero. Three u16 words follow the pair.

The u16 8 or 10 bytes before the first handle is an indicator of unknown
meaning. [EXP-589](https://github.com/blussyya/sldprt-research-dump/blob/80e80d59e46a83aa71a508d58ccc6b0062452a01/knowledge/evidence/2026-12-17_v0.5-EXP589.md) gives 707 rows with two handles and no 2 in
either candidate indicator position. In the tested line-angle records,
the third footer word is the included-angle or supplement selector.
The handle targets are not established for all other dimensions.

### Transitions to copied naming links

A direct topology name can be followed by a separately verified naming
copy. The last four bytes before that copy are a u16 class tag and u16
context word. [EXP-604](https://github.com/blussyya/sldprt-research-dump/blob/13c956d2a3111f40b179b3208f69c85f614067a3/knowledge/evidence/2026-12-17_v0.5-EXP604.md) checks 107,858 transitions and finds
984 additional naming rows between the two links. Their identities are
verified against other saved links or feature creation times, not native faces.

In 25 typed records the context slot is a short reference to the enclosing feature's already registered archive object. That feature has not finished reading when the inner naming record uses it. The following `moFR_c` independently names the same feature by ID. Another 1,466 checked slots are null even though a feature reference follows. Do not infer a native face from the context tag. [Typed context checks](https://github.com/blussyya/sldprt-research-dump/blob/1449efaf1ff6bc711db4769acb76f802e218ecc2/knowledge/evidence/2026-12-17_v0.5-EXP661.md).

### Topology reference release footers

Before some short topology references, the final eight bytes are a u32
release code and a u32 zero. The code can match an earlier save in the
same file's History. [EXP-598](https://github.com/blussyya/sldprt-research-dump/blob/ae4a74d7b8a05c0a1ab864eaeeca88bfb5d317fb/knowledge/evidence/2026-12-17_v0.5-EXP598.md) checks the next reference and a
preceding naming link independently. The small words between the naming
link and release field remain unknown.

A topology component can instead have a release word 72 bytes before its
inner tag, followed by 66 zero bytes and an outer short tag.
[EXP-600](https://github.com/blussyya/sldprt-research-dump/blob/03acf5401999eb279d948534fab59955fe3330a7/knowledge/evidence/2026-12-17_v0.5-EXP600.md) compares the prelude with the component's own later release:
in 16 checked records the prelude is older while the component matches
the current file. The zero span does not establish padding.

### Downstream reference keys

In the checked `Config-N-DownstreamIdData` references, the word
at prefix offset 8 counts short items and inline naming keys. After
the items, eight zero bytes precede the u32 archive release, u32 1,
and u32 pair count. The pairs join a zero-based item index to a
local ID. [EXP-569](https://github.com/blussyya/sldprt-research-dump/blob/ed9b6971483da1a19c00d4c4c84931e3c49cc3a0/knowledge/evidence/2026-12-17_v0.5-EXP569.md) gives the three naming-key widths.

The later `uniqueIdInfo_c` face and edge tables can map those IDs
to the same configuration's Parasolid nodes. Check each table against
all current IDs of its role. Older or different IDs can remain even
when the row counts agree. The four faces for a directly joined edge
come from its first fin, the other fin, then the other fins across
the first fin's previous and next loop edges. [EXP-570](https://github.com/blussyya/sldprt-research-dump/blob/ea16050592e3acd5d71a078a99c24029836ba93a/knowledge/evidence/2026-12-17_v0.5-EXP570.md)
gives the boundaries and controls.

The first downstream surface archive starts at offset 36, after
a u32 representation count. Its class and object index starts at 1.
[EXP-577](https://github.com/blussyya/sldprt-research-dump/blob/8b4d7d0409efb55221be6ac7980fbe62faa4288b/knowledge/evidence/2026-12-17_v0.5-EXP577.md) gives the boundary check for the surface
archive. A later appended group can carry more face and edge records
than the earlier counts. Read its own two counts and IDs separately.
[EXP-578](https://github.com/blussyya/sldprt-research-dump/blob/8b4d7d0409efb55221be6ac7980fbe62faa4288b/knowledge/evidence/2026-12-17_v0.5-EXP578.md) gives the checked example.

The four downstream tables whose IDs fail the final native join do not match any earlier state in their saved histories. The replay recovers three additional edge IDs in the union of states for one file, but no complete face-and-edge table. Keep these IDs unassigned. [Downstream history checks](https://github.com/blussyya/sldprt-research-dump/blob/a261419a08f9a5d67d8fbbd2c6afc149384c98aa/knowledge/evidence/2026-12-17_v0.5-EXP664.md).

### Literal feature classes

A new-class declaration can end immediately before a checked feature name and ID. The fields are the u16 tag 0xffff, u16 schema, u16 byte count and ASCII class name. All matched declarations in these three part sets use schema 1. KeyWords independently indexes `moICE_c` as `Extrusion` in 814 literal occurrences. A later short class tag instead needs the current archive's class table. [Cross-version checks](https://github.com/blussyya/sldprt-research-dump/blob/106c212852bccca2be68407f0671ed8e4fd96139/knowledge/evidence/2026-12-17_v0.5-EXP624.md).

A short tag is checked against the class table of the archive that contains it. The reader verifies it only when the object and its node were read, and the node starts at the indexed offset with the same feature ID. This confirms 814 short class tags across the three part sets. Tags after the reader stops are not assigned. [Reader and checks](https://github.com/blussyya/sldprt-research-dump/blob/36c3369dd31ad8e5e2a681328f9762b7551739b0/knowledge/evidence/2026-12-17_v0.5-EXP628.md).
### Counted swept-feature header words

In 933 indexed, literal-class Extrusion, ICE, Cut, Revolution and Blend headers across release codes 4700–19000, the first tagged key pair and any counted pairs precede a count and that many 32-bit words. The next words are `3` and the scope count. The checked zero-scope cases lead to a literal `moPerBodyChooserData_c`; the one-scope cases lead to a literal `moCompSolidBody_c` after a 16-bit word.

Eleven headers contain more than one list word. A first word of 101 or 102 does not identify boss versus cut. In the original active configurations, the last checked header count equals the saved display group count in 110 of 125 streams. Two six-word headers occur with one saved group. Neither the meaning of the words nor the final body count follows from the header.

[Reader, counts and display comparison](https://github.com/blussyya/sldprt-research-dump/blob/f4eca2271ad722d201c00c1c0eeed994ba929a2f/knowledge/evidence/2026-12-17_v0.5-EXP630.md).


An additional 532 headers follow the same shape after an alternate indexed node tail. In that group, three literal `moExtrusion_c` and 29 literal `moICE_c` headers start the list with 102. [Transitional cases](https://github.com/blussyya/sldprt-research-dump/blob/24babfd4880538d6fd24118d8fb6b31c9179c52e/knowledge/evidence/2026-12-17_v0.5-EXP632.md).

### Named faces in one-body swept scopes

The component body after a literal `moCompSolidBody_c` has the release-dependent width used by `moCompFace_c`, with no extra byte before the face-reference tag. A first naming pair identifies a different, earlier feature in 468 of 471 checked scopes. Eleven naming records also match an explicit sketch-plane reference: seven have one coplanar native candidate and four have more than one. This does not identify a trimmed face or the final body. [Scope and plane checks](https://github.com/blussyya/sldprt-research-dump/blob/24babfd4880538d6fd24118d8fb6b31c9179c52e/knowledge/evidence/2026-12-17_v0.5-EXP633.md).

The embedded sketch face confirms the plane in all 11 copied-name cases. Its projected limits, expanded by 5% on each side, give ten saved sketch boxes within 1 nm. One differs by 2.75 mm. In the four cases with several coplanar faces, the faces all belong to one final body. Two two-solid files share one embedded face payload. No whole final loop set matches the embedded loop set. [Embedded face comparison](https://github.com/blussyya/sldprt-research-dump/blob/be259c79ce01fcbba869b3047fec8ef9e9507313/knowledge/evidence/2026-12-17_v0.5-EXP638.md).

The saved support face matches all trim loops in one earlier state of the same configuration for each of the 11 scopes. Nine final coplanar faces retain the earlier face ID but have different trims. Replay the native history before assigning the saved support. The archive's source-feature ID is not a native snapshot or face ID. [Historical support-face checks](https://github.com/blussyya/sldprt-research-dump/blob/5f2ae46c73483259c2dac1c55b23601fc1306543/knowledge/evidence/2026-12-17_v0.5-EXP671.md).

In 109 wrapped planes whose geometry matches earlier faces, no fixed u16 or u32 offset repeats two distinct native stage, face or body numbers above 3. The common body number 2 matches one prefix word by itself and is insufficient evidence. This does not test indirect archive lookups. [Native ID comparison](https://github.com/blussyya/sldprt-research-dump/blob/7a05a4bc456adb07210d1679748d8b414cf1bc81/knowledge/evidence/2026-12-17_v0.5-EXP674.md).

Forty-four wrapped support faces match complete trim loops on the same earlier native body and state as the box of the named source feature. Eight also have a directly decoded box owner. One held-out box and support face match different states of the same body pointer. [Source feature and support joins](https://github.com/blussyya/sldprt-research-dump/blob/24a6d60731e24e53f3ce34d80b8fe8d184cabe98/knowledge/evidence/2026-12-17_v0.5-EXP684.md).

In 466 checked scopes a counted list follows the body reference, then a u32 repeats the earlier source feature ID from the face name. The largest list has 15 words. The next eight bytes and separator remain unassigned. A short chooser tag, u16 2 and a face reference with the same short class tag follow. [Scope tail checks](https://github.com/blussyya/sldprt-research-dump/blob/be259c79ce01fcbba869b3047fec8ef9e9507313/knowledge/evidence/2026-12-17_v0.5-EXP639.md).


In all 425 scopes with a checked earlier feature header, the last scope word occurs in that earlier header. The 466 checked scope lists are disjoint from their own enclosing header lists. Three scopes contain just one word of a two-word earlier header. The check does not identify a final body ID. [Earlier header comparison](https://github.com/blussyya/sldprt-research-dump/blob/ad97d27ffdd8dede4d621cf86030f37ad15dc15a/knowledge/evidence/2026-12-17_v0.5-EXP641.md).

## Sketch lists

Number the line and arc lists separately from zero. A point's inline handle number can
refer to a slot in one of those lists. Matching on segment ID loses valid references.
If two lists match, the number alone can't tell them apart. A sketch can also have
[later lists][exp184].

In `Config-N-ResolvedFeatures`, the `sgSketch` declaration or class reference precedes
a u16 point count and a zero u16 in the sampled arrays. [EXP-183][exp183] gives the
field offsets and the sizes of the two handle fields. Count offsets below from the
attribute start, 10 bytes into a point or 8 bytes into a segment.

Read the external object tag at byte 35. The attribute tail starts just after that
object, at byte 37 for a null tag. Its first u32 has a [flag][exp185] in bit 0. For
the point incidence check, skip segments with that bit set. Keep their slots. On
`0739c559` at array offset 178303, point 0 has handles 6 and 8. Those are the original
line slots, even though the first three lines carry the flag.

The tail takes 19 bytes at sampled codes 4700 through 10000 and 27 from 11000 on.
Read endpoint slots as two u16 values just after the tail. For arcs read a centre
slot 20 bytes after the endpoints start. To check the point list, count references
to each centre slot. Compare with the u16 before the i32 −2 after the two handle
fields on the point. In `4803f393` the count includes ellipse candidates.

The point-use word at byte 20 of the ordinary point payload often equals the
sum of the active lists' references, including later curves. In the bend-line
samples of [EXP-196](https://github.com/blussyya/sldprt-research-dump/blob/b469a561c16a8a6676989bc7f61adaadf613f7b7/knowledge/evidence/2026-12-17_v0.5-EXP196.md),
it can exceed that sum even in arrays that are otherwise byte-identical.
A mismatch alone does not invalidate the geometry.

In the checked bend-line tail, read a u32 42 bytes after the empty Unicode CString
at arc-list end plus 142 (save code 7000) or 146 (the later forms). It equals half
the sum of saved point-use words plus one in 30 of 36 arrays. Two byte-matched
geometries in the same archive keep the same extra 48 in this counter while
both values change. [EXP-272](https://github.com/blussyya/sldprt-research-dump/blob/4ee632b2ba8ffe84d0fe8a6d52db6034ca711432/knowledge/evidence/2026-12-17_v0.5-EXP272.md)
bounds this field but does not recover the individual saved point uses.

The [parent configuration check](https://github.com/blussyya/sldprt-research-dump/blob/1f52dee694b3c47247a13a4c49812d9b5a69e226/knowledge/evidence/2026-12-17_v0.5-EXP350.md) reads the same counted point and segment lists in eight Config-N streams, including two code-4400 streams. The saved use and centre counts agree for all 151 points when bit-0 segments are excluded. Do not require the lists to be in ResolvedFeatures. The code-1950 and 3400 variants do not fit this reader.

The point-use word can change without any change in the saved local
geometry. In the two code-14000 arrays in
[EXP-379](https://github.com/blussyya/sldprt-research-dump/blob/50415e660ad3eb4ebf761ec7aad4ec9da7c5d2fe/knowledge/evidence/2026-12-17_v0.5-EXP379.md), the local segments
use each point twice, while the stored words are 221 in one copy and 222
in the other. The words do not give local segment incidence alone.

Some planar point records extend to 142 bytes. These have no inline
external object, and the u32 at +92 is 11. Four f64 values at +106
give two additional XY pairs. In a type-18 point the pairs are on two
nonparallel lines meeting at the stored point. Two distinct forms
of type-30 points join a line and a circle, either with separate
pairs or with the intersection repeated. The two code-12000 lists
repeat the same local geometry, so a wider type rule remains open.
See [EXP-424](https://github.com/blussyya/sldprt-research-dump/blob/8f14f0af89c3ca0e1f40e9caf8af246a036c3f0d/knowledge/evidence/2026-12-17_v0.5-EXP424.md)
and [EXP-426](https://github.com/blussyya/sldprt-research-dump/blob/8f14f0af89c3ca0e1f40e9caf8af246a036c3f0d/knowledge/evidence/2026-12-17_v0.5-EXP426.md).

The remaining 104 original point-use exceptions occur in generated
flat-pattern bend-line sketches, not ordinary line-only sketches.
A separate sheet-metal holdout has 130 more in the same context.
The excess values are not a count of local segment endpoints.
See [EXP-434](https://github.com/blussyya/sldprt-research-dump/blob/731299875f532858ef23a73304a20748cd250c08/knowledge/evidence/2026-12-17_v0.5-EXP434.md).

In the sampled [bend-line point pairs](https://github.com/blussyya/sldprt-research-dump/blob/9b52154a79f733f7d544a368a132f94b5eaeb9ff/knowledge/evidence/2026-12-17_v0.5-EXP521.md), all matched endpoints of the same pair store the same use word. Valid flagged lines account for the points that otherwise look isolated. The value can differ between pairs in the same sketch and cannot be derived by counting the serialized lines alone.

In serialized copies of the same bend-line feature, the saved point-use word can increase or decrease while the point ID, exact coordinates and both endpoint counts stay the same. The changes at the ends of an unchanged line agree in all 55 checked pairs. This does not identify what updates the word, and the copies do not establish edit order. See [EXP-488](https://github.com/blussyya/sldprt-research-dump/blob/102acdb6249c61650c91fa5600310217cd1ac2aa/knowledge/evidence/2026-12-17_v0.5-EXP488.md).

A point type of 94 uses the ordinary point layout in four additional checked sketches at save codes 10000, 11000 and 13000. None of the seven type-94 points has a saved local use. Do not drop their slots: the type-94 point in the code-11000 sketch precedes the points used by four saved splines. See [EXP-492](https://github.com/blussyya/sldprt-research-dump/blob/671ad8ca3f04f52ab38b6861db5749f350f5c3ad/knowledge/evidence/2026-12-17_v0.5-EXP492.md).

### Sketch-pattern relations

Save codes 10000 through 19000 include sampled 126-byte type-57 records. Read a u16 list count and require both row links to point back to each row. In this form the first and second handles start at bytes 42 and 54. Three u16s at bytes 108, 110 and 112 are the previous row, next row, and current index. One list can have more than one cycle. [EXP-395](https://github.com/blussyya/sldprt-research-dump/blob/68c072abbcd518e19f130e5371e1bc1a8673f7c6/knowledge/evidence/2026-12-17_v0.5-EXP395.md) verifies these links on 453 rows, including 12 held-out rows. It checks line translations separately and leaves some handle forms and tail meanings open.

[EXP-397](https://github.com/blussyya/sldprt-research-dump/blob/a040e9f73d48b2541f07092e6c7cd8c72db32498/knowledge/evidence/2026-12-17_v0.5-EXP397.md) adds six lists with a flag or an inline handle class. The u16 at byte 32 selects a form, not the number of stored handles. Form 3 still has two handles in the checked rows. The u16 at byte 34 can be 1; flagged rows need not have reciprocal links. A literal slot-handle declaration lengthens its row without changing subsequent indices.

### Older spatial point lists

In one code-7000 part, a short class tag and a u32 count precede points with three f64 coordinates. The point type is u16 14. Two handle slots extend each row by ten bytes per populated slot. An all-one point number does not by itself make the coordinates zero, and the word before the slots does not count the two stored slots in every row. See [EXP-399](https://github.com/blussyya/sldprt-research-dump/blob/e3765e66fb09fe7e9f86694e984b7382edb40505/knowledge/evidence/2026-12-17_v0.5-EXP399.md).

The code-7000 selector-2 reference dimension placement reads a 3×3 matrix at byte 15 and a three-component shift at byte 87 from the end of the two selector fields. Its local positions store components in the order w, u, v. Apply the matrix to (u, v, w) after subtracting the stored shift. This recovers all 36 first positions on numbered points in two configuration copies of one part. The second position is not always on a unique point. See [EXP-400](https://github.com/blussyya/sldprt-research-dump/blob/e3765e66fb09fe7e9f86694e984b7382edb40505/knowledge/evidence/2026-12-17_v0.5-EXP400.md).

A second attribute marker allows `04 00 ff ff` where the other segment has four all-one bytes before f32 −1. It recovers six further counted arrays in the original set, two in the earlier held-out set, and one in the separate code-7000 teaching set. Keep the original and virtual-point readers for their other forms. See [EXP-406](https://github.com/blussyya/sldprt-research-dump/blob/fa619ddedfef1c7d684e476f839cb7e9ca96bcd1/knowledge/evidence/2026-12-17_v0.5-EXP406.md).

Two more reference frames lack the earlier late marker. Offsets from the favourite tag still recover the same placement layout, including both positions on each of those frames. See [EXP-402](https://github.com/blussyya/sldprt-research-dump/blob/fa619ddedfef1c7d684e476f839cb7e9ca96bcd1/knowledge/evidence/2026-12-17_v0.5-EXP402.md).

One code-14000 list has 30 two-entity relations, including two coincident records with a helper array. The two words before `suObArray` are zero here, unlike the equal-tangent form. The array holds a two-f64 helper and one null tag. The larger surrounding point-use words are still unexplained. See [EXP-416](https://github.com/blussyya/sldprt-research-dump/blob/94ebca0b6a85127bdbe3aac75c396e8ef1b168e9/knowledge/evidence/2026-12-17_v0.5-EXP416.md).

### Origin sketch

The Origin feature's first sketch carries one point, ID 1, with XY zero. After the sketch tag,
read the two f64 coordinates at byte 72 through sampled save code 10000 and at byte 80 from
11000. The reference plane is joined by its saved ID.
[EXP-256](https://github.com/blussyya/sldprt-research-dump/blob/aaa226c62235bdf6b13fe907c123d5b086297213/knowledge/evidence/2026-12-17_v0.5-EXP256.md)
checks 500 sketches and the 20- or 24-byte feature footer after the placement. The middle
objects are only partly read.

### Virtual sharps

When the point payload has u16 11 at byte 18 and eight zero bytes following
it, two f64 coordinate pairs start at byte 32. In the tested layout the
point ends after byte 67. The two stored pairs lie on the supporting
lines extended to the point at bytes 2–17. Do not read the two ordinary
inline handles or centre count from this record.
[EXP-192](https://github.com/blussyya/sldprt-research-dump/blob/a5a72f1b1484db2ea51e1172700cfb412425bf15/knowledge/evidence/2026-12-17_v0.5-EXP192.md)
gives the geometry checks and the rejected candidate paths.

In one independent code-15000 sketch, four type-26 point extensions carry the two exact contact points of their 0.5 mm fillet arcs. Their positions lie at the intersection of the two endpoint tangents. Three flag-bit-0 line records refer outside the local point list, while the unflagged slots and all six arc checks pass. [EXP-461](https://github.com/blussyya/sldprt-research-dump/blob/01ddf72c23b16ef19f0e6154d8ce56c81e905416/knowledge/evidence/2026-12-17_v0.5-EXP461.md) records the bounds and the tangent test. Keep those flagged records without reading nonexistent point slots.

### Scalar parameters

Read the value after the short `moNodeName_c` form whose ID is −1. In
[EXP-195](https://github.com/blussyya/sldprt-research-dump/blob/db323763e7248bad774170778132fc016438bd3d/knowledge/evidence/2026-12-17_v0.5-EXP195.md),
its value starts 14 bytes after the name at save codes 4700–9000, and 22 bytes
at 10000–19000. Read f64 metres for `moLengthParameter_c`, f64 radians for
`moAngleParameter_c` and u32 for `moIntegerParameter_c`. A sketch can hold two
parameters of the same name with different values; neither position alone
selects the displayed one.

### Sketch regions

Read the u16 list tag and region count. A `moSketchRegion_c` declaration or reused tag introduces each inner list. Its list tag repeats the outer tag. Each checked handle has a class tag, u16 slot, i32 −1 and u32 zero. Do not identify a short tag using its number in a different archive.

The region slots give the same ordered P-number cycle as a following chain in 542 original and 286 SLDPRT-Net regions. Shifting the slots by one matches 140 and 73. A region need not have a chain, and these checks do not distinguish an outer boundary from a hole. See [EXP-486](https://github.com/blussyya/sldprt-research-dump/blob/4f7dcbd511abf295af7534c5f3d89fd7e24490f8/knowledge/evidence/2026-12-17_v0.5-EXP486.md).

If a literal region list reaches a literal chain class through the checked count prefix, derive the region class index from the chain index. Count each region instance, inner list and non-null handle instance. Count a separate index for each literal handle class. Subtract that total plus one from the chain class index. It matches the short region tag in all 38 direct checks. [EXP-499](https://github.com/blussyya/sldprt-research-dump/blob/0574177b763b79075690635b105e3f222f6d4306/knowledge/evidence/2026-12-17_v0.5-EXP499.md) uses this to locate 507 further lists.

An [extension-line indicator list](https://github.com/blussyya/sldprt-research-dump/blob/d9f15662fc647fcacb0185e1f77538f6000e9b30/knowledge/evidence/scripts/EXP2042/EXP2042.md)
can end 24 zero bytes before the typed region.
Read its preceding little-endian u32 count and
check it against the complete sequence of indicators.
The older Boolean interpretation of the second word
does not transfer, and the short entries do not select
a sketch owner.

### Ordered sketch chains

A `moSketchChain_c` record starts with a little-endian u16 count and that many little-endian u32 entries. Select each segment by its first u32 (the P number) and follow the saved order. This closed 2,379 checked contours by endpoint slots; substituting the second u32 segment ID closed only 632. The checked layout has a further 60-byte tail whose full meaning is open. See [the chain record checks](https://github.com/blussyya/sldprt-research-dump/blob/02ecaa07dfab8e70306a7046774e8853a62c403a/knowledge/evidence/2026-12-17_v0.5-EXP213.md).

The settings can also be located from the four display
CStrings and the following favourite-shaped record.
With templates taken from literal declarations, this
backward check finds 3,412 more display prefixes without
reusing short class indices across archives. The checked
boundaries do not assign every short tag a class name.
[Reverse framing checks](https://github.com/blussyya/sldprt-research-dump/blob/633936c4b86031f207cb6b6ea88a19f3d7670cef/knowledge/evidence/2026-12-17_v0.5-EXP333.md).

After a checked favourite payload, the [post-favourite settings](https://github.com/blussyya/sldprt-research-dump/blob/35f1bcd5a7b6a897c2a38c7398bcefe1b4497d9a/knowledge/evidence/2026-12-17_v0.5-EXP336.md) have nine identity f64 values at offset 70 and fixed-position empty CStrings. Using the next checked display dimension gives ordinary tail widths of 368 to 428 bytes in 2,059 records. Other records have longer or unbounded tails; neither the fixed fields nor the next boundary identifies every object between them.

Two [longer tail forms](https://github.com/blussyya/sldprt-research-dump/blob/8e395d9fa3695f9f1897f99edb7009587b2808f3/knowledge/evidence/2026-12-17_v0.5-EXP342.md) follow the same settings. One has five flag bytes before two unit XY directions. A second has six f64 values and another empty CString. A following checked dimension confirms the end in some records only. The direction basis and the other field meanings remain open.

The [older reference-display run](https://github.com/blussyya/sldprt-research-dump/blob/fe82edf05820a59ad1ca5b93ca3cb0897a0314ad/knowledge/evidence/2026-12-17_v0.5-EXP358.md) finds the same settings beside a selector-2 reference dimension at code 7000. Four empty CStrings end 310 bytes before the favourite-shaped tag. In the two checked configuration archives, [19 frames each](https://github.com/blussyya/sldprt-research-dump/blob/fe82edf05820a59ad1ca5b93ca3cb0897a0314ad/knowledge/evidence/2026-12-17_v0.5-EXP359.md) give an orthogonal 3×3 f64 matrix 716 bytes before that tag. Those archives come from one part. This does not establish a record length or the frame's role.

The same name node and parameter prefix also appear under renamed dimensions. [EXP-458](https://github.com/blussyya/sldprt-research-dump/blob/4997ada39c6787ce753e3619165a4d8bd48ad992/knowledge/evidence/2026-12-17_v0.5-EXP458.md) checks exact nonzero f64 values against PMI in 83 original and 82 independent candidate nodes. A printable CString alone does not establish the parameter width; require the prefix, section and value checks before marking the scalar.

### Circle dimension values

For the checked circle forms with header word 0, type 3 stores the radius
and type 15 stores the diameter, in metres. Use the magnitude of the f64.
[EXP-602](https://github.com/blussyya/sldprt-research-dump/blob/13c956d2a3111f40b179b3208f69c85f614067a3/knowledge/evidence/2026-12-17_v0.5-EXP602.md) checks the indexed arc centre and ring points in 1,461 rows.
Word-1 values often differ from the sketch and the active PMI. Do not use
them as the current circle geometry.

### Duplicate dimension values

A sketch can store two values for the same dimension name and handle pair. Read the little-endian u16 word after the handle count. Among 314 pairs with words 1 and 0, the word-0 value agrees with saved sketch geometry in 295 cases, against four for word 1. The word is useful evidence, but does not resolve every dimension. In the checked word-0 circle records, type 3 gives the radius and type 15 gives the diameter. See [the layout and counterexamples](https://github.com/blussyya/sldprt-research-dump/blob/8310dd65585db21ac519260ae5f118afd1bc7ea4/knowledge/evidence/2026-12-17_v0.5-EXP214.md).

### Counted lists after dimensions

The four u16-counted dimension lists precede the three relation lists. In the tested layout, the dimension record has an additional tail after the two handles: 34 bytes in the later samples, with shorter layouts in early saves. Walk the lists before reading relations. In 2,443 sketches with nonempty dimension lists, skipping those records failed every check. See [the layout, version splits and rejected cases](https://github.com/blussyya/sldprt-research-dump/blob/2d1afc9dae8223f0fb92404fbf7253b5c023bd1f/knowledge/evidence/2026-12-17_v0.5-EXP216.md).

A type-7 parallel relation can use form 3 and still contain two short-tag handles. The type is at byte 28 or 29, followed by form 3, flag 1 and six zero bytes. The checked rows are 106 or 107 bytes. [EXP-501](https://github.com/blussyya/sldprt-research-dump/blob/93102a096f2133c4ece9c6d403f28e6d3064d67a/knowledge/evidence/2026-12-17_v0.5-EXP501.md) closes 650 groups with this form. Do not treat the form as the handle count or infer the owner from the nearest sketch.

### Point relations

For the short tail in which 38 zero bytes follow the last arc, read relation
lists after those zeros. The two counts are u16, before the one- and two-handle
lists. The relation type starts at byte 26, 28 or 29 of each record in
[EXP-193](https://github.com/blussyya/sldprt-research-dump/blob/1886f0d2124de0ffb81a04ba39099be92255e45e/knowledge/evidence/2026-12-17_v0.5-EXP193.md).
Read a u16 value 2 after the type, then the handles. Types 3/5 set horizontal
and vertical point-pair relations. They matched all 517 checked pairs within
the stated tolerance and none after swapping axes. This check does not cover
the tail with nonempty dimension lists.

If a dimension list has not yet been read, a two-entity relation list can still be located by
the internal sentinels. Require the preceding count to match the consecutive records and verify
the following three-entity count and pattern trailer before accepting that boundary.
[EXP-259](https://github.com/blussyya/sldprt-research-dump/blob/d5ad40c78f18fecdd6ca981b96471a80f78ce142/knowledge/evidence/2026-12-17_v0.5-EXP259.md)
checks 2,559 such lists. Their handles still need the owning sketch. In one checked offset and
fit-spline pair of sets, all 282 target handles are the same across both sets.

### External object tags

The non-null object starts with four archive tags in the checked records. The
first declaration is `sgExtEnt_c`; the second is `moSketchExtRef_w` or
`moTempAxisRef_w`. Target and component tags follow. An escaped tag has u16
`7fff` and a u32. The high bit of the u32 marks a class index. The name at
the end is a Unicode CString. The [span test](https://github.com/blussyya/sldprt-research-dump/blob/93ef8f9e2a2fb196597ac6e543b527bffa913f72/knowledge/evidence/2026-12-17_v0.5-EXP188.md)
does not establish the size of the body between those fields.

For a named sketch reference such as `Line5@Sketch1`, the component body
after the fourth tag takes 43, 67, 75, 79 or 83 bytes by save code.
[EXP-199](https://github.com/blussyya/sldprt-research-dump/blob/2109a6d23810f9539ade0d9a5f1b54cc45f2d6f0/knowledge/evidence/2026-12-17_v0.5-EXP199.md)
gives the code ranges. After the body read u32 source feature ID, an open
u32 field and a tagged entity handle. Its u16 selects a slot. The number
in the textual name is the entity ID stored at that slot.

Some external-reference tails contain the receiving sketch geometry. Relative to the final CString prefix, the checked point layout stores one f64 XYZ triple at −30 bytes, the line layout stores two at −64 and −38, and the arc layout stores start, end and centre at −102, −76 and −38. Select the layout using the observed version-word distance and the receiving entity kind. All 679 checks matched the receiver; 12 named lines or arcs did not match the source. See [the offsets and controls](https://github.com/blussyya/sldprt-research-dump/blob/4d207622fd503bb43e91cd19fecef8b26b6ed9b3/knowledge/evidence/2026-12-17_v0.5-EXP219.md).

For the form with a 52-byte suffix after the source handle's ten-byte trailer,
read two i32 −12345 values at suffix byte 18 and the saved reference release
word at byte 30. The Unicode CString begins exactly at byte 52. Do not skip
another eight bytes. [EXP-285](https://github.com/blussyya/sldprt-research-dump/blob/cbef2fc64e837f25d86d6aa6ba0c75cc24d501a0/knowledge/evidence/2026-12-17_v0.5-EXP285.md)
checks this boundary in 1,087 named references and also finds a separate
44-byte form.

### Offset and fit-spline handle tables

After some external edge objects, read a run of increasing u32
ordinals from 1. The same number of 14-byte rows follow: u16 1,
u16 class tag, u16 slot, i32 −1, u32 zero. In the checked offset
archive these handles match the first operand of all 282 type-16
relations in order.

The checked fit-spline table starts with a u32 row count. Its
12-byte rows repeat the class tag, slot, i32 −1 and u32 zero.
The first handle is the common owner. The remaining handles
match the second operand of the type-60 relations in order.
The table joins archive handles rather than native edge IDs.
See [EXP-560](https://github.com/blussyya/sldprt-research-dump/blob/f71e3b2f40051675aac75b4ccda24def47519821/knowledge/evidence/2026-12-17_v0.5-EXP560.md).

### Topology references

A face, edge or vertex reference can follow a versioned component body, a
one-byte field and its class tag. In the checked 38-byte prefix, two f64
10¹⁰⁰ values start at byte 20, followed by a zero u16. The u32 at byte 16
did not match any candidate native topology ID when it was nonzero in 352
comparisons. [EXP-264](https://github.com/blussyya/sldprt-research-dump/blob/0ab14b90d6f3bcf7ff8c9c9a201217abd3b9efca/knowledge/evidence/2026-12-17_v0.5-EXP264.md)
checks declarations. [EXP-266](https://github.com/blussyya/sldprt-research-dump/blob/29b6689ef17488959acfe732a69025dff5290edf/knowledge/evidence/2026-12-17_v0.5-EXP266.md)
found 32,575 short-tag cases with the same component boundary. Same-stream
declared wrappers identify the target role in 6,259 cases.

One code-11000 offset sketch has a u16 count of 282 external-edge objects.
The boundary check walks all of them. Each edge prefix is followed by four
20-byte naming rows whose feature IDs and whole seconds match two named
feature nodes. See [EXP-265](https://github.com/blussyya/sldprt-research-dump/blob/3ea7f52331300a5fb4648149eedb15d2548fce9d/knowledge/evidence/2026-12-17_v0.5-EXP265.md).
The second naming row of every edge object gives the same ordered ordinal
as both face chains at offsets 502787 and 517089. The third and fourth rows
give the predecessor and successor, with wraparound. [EXP-269](https://github.com/blussyya/sldprt-research-dump/blob/bc0a5d4ffe67b97ade18c0115ba3a29468906a98/knowledge/evidence/2026-12-17_v0.5-EXP269.md)
checks the ordinal order and resolves the two handles of each offset relation
to identical point slots. The native edge IDs remain unassigned.

[EXP-270](https://github.com/blussyya/sldprt-research-dump/blob/3473682d79b6d23bc94fdc09c66ea437e9bae8f9/knowledge/evidence/2026-12-17_v0.5-EXP270.md)
matches the resulting 282-segment loop to the earlier sketch at byte 14623.
All endpoints agree within 9.82 × 10⁻¹⁸ m, and both arc centres and radii match
exactly. This confirms which loop the stored relation handles use. It doesn't
locate a displaced output or reproduce a rebuilt feature.

Immediately after that prefix, a 16-byte naming form stores two short class tags,
two u16 words and a u32 ID and whole Unix second. The ID and second agree with a
named feature node in 5,603 rows across the original, held-out and sheet-metal sets.
Rows can start 20 bytes apart. Neither the final four bytes nor every unmatched
case are assigned by [EXP-268](https://github.com/blussyya/sldprt-research-dump/blob/6e0e9194655d36de8f5c9e5832542ee8671f965e/knowledge/evidence/2026-12-17_v0.5-EXP268.md).

A naming second can be earlier than the current feature-node second.
[EXP-275](https://github.com/blussyya/sldprt-research-dump/blob/6475a944fabab54e1ae186a8affa2751bbd88d8e/knowledge/evidence/2026-12-17_v0.5-EXP275.md)
found 107,095 such cases; a further 5,603 match exactly. No checked
in-window row with a matching ID is newer than its node. Equality
alone would discard most naming rows, and the earlier values do not
independently establish the feature's creation time.

### Downstream reference lists

In `Config-N-DownstreamIdData`, the first class declaration starts at byte
36 in the four checked streams. Use the literal face and edge component
declarations to size the unit body. Those units are 79 or 83 bytes before
a zero byte and the reference tag. The 38-byte topology-reference prefix
then follows. [EXP-280](https://github.com/blussyya/sldprt-research-dump/blob/a238e320430f91c54c03e54a425af575eb8d67d1/knowledge/evidence/2026-12-17_v0.5-EXP280.md)
checks 641 prefixes. Three files have two counted groups with sequential
ordinals; a fourth has more matching prefixes than its group words predict.
The ordinals do not give native Parasolid IDs.

In the checked short form of `moPerBodyChooserData_c`, two
face entries follow a u16 count. After each face tag and
38-byte topology prefix, read a 24-byte row and four 20-byte
rows. The shorter form omits the first row's last four zero
bytes. The next field follows 10 zero bytes at code 9000 and
14 at code 11000. The two entries name the same feature and
share four later ordinals in different order in all 209
matches ([EXP-294](https://github.com/blussyya/sldprt-research-dump/blob/f1861b2667a032e0cf7d9cf4cd3f2e3b894a5ade/knowledge/evidence/2026-12-17_v0.5-EXP294.md)).
Other declaration bodies use different layouts; the ordinal
is not a proven native topology ID.

A declared `moCompFace_c` starts with a short component tag
and a versioned body. Use 39 body bytes at code 4400, or
43, 67, 75, 79 or 83 at the later checked code groups.
A zero byte follows before the face tag and checked 38-byte
prefix. [EXP-302](https://github.com/blussyya/sldprt-research-dump/blob/460719e67903ec176b0647919611b26e1ced999b/knowledge/evidence/2026-12-17_v0.5-EXP302.md)
checks 156 literal face tags and 252 short-tag prefixes.
One wrapper has a different body. The byte-width check does
not independently recover all preloaded class names.

### Component appearance fields

A component property can carry its own appearance name,
packed RGB and texture string. After its four prefix
doubles, the compact form puts the first CString at
byte 40. The extended form puts an auxiliary CString at
byte 124 and stores a duplicated f64 before it. In
the checked compact rows the appearance RGB always
equals the original row RGB. In 29 of 162 extended
rows it differs. The appearance reader does not assign
the property to a particular native face.
[Offsets and exceptions](https://github.com/blussyya/sldprt-research-dump/blob/b8a1cf684a4f9f6133ebd466469e707acd8ebd46/knowledge/evidence/2026-12-17_v0.5-EXP317.md).

The same checked appearance fields recur in `Config-N`,
`CMgr`, `DisplayLists`, and uncompressed `VisualStates`.
A byte-identical copy does not tell which context supplies
the effective appearance. In 478 checked configurations,
the versioned tail after the appearance fields lands on
the `moUnitsTable_c` declaration. The lengths change with
the save code and, at code 19000, with the saved strings.
[Cross-archive comparisons](https://github.com/blussyya/sldprt-research-dump/blob/3dcad9a47062a3206b94a2f86031cabf47480b84/knowledge/evidence/2026-12-17_v0.5-EXP327.md)
and [configuration tail layout](https://github.com/blussyya/sldprt-research-dump/blob/56badad819064fedee3f61cdbd06e3d3b380592f/knowledge/evidence/2026-12-17_v0.5-EXP329.md).

### Compact face choosers and component vertex references

A compact two-face chooser reads 154 bytes per entry at
save code 9000 and 158 at code 11000. At code 9000 two
fewer u16s precede the checked `moFromEndSpec_c`
declaration. These boundaries let the reader finish the first
extrusion in 173 held-out feature streams. This does not
verify the extruded geometry.
[Replay and comparisons](https://github.com/blussyya/sldprt-research-dump/blob/66e3c175d6547a698ae8446c66712da89f148b3b/knowledge/evidence/2026-12-17_v0.5-EXP311.md).

The same version-dependent component widths as
`moCompFace_c` locate a literal `moVertexRef_c` in 306 of
308 declared `moCompVertex_c` wrappers. The confirmed
38-byte vertex prefix begins with two u32s of
`ffffffff` and has two f64 values of 10^100 at bytes
20 and 28. The rest of the vertex reference and its
native topology owner remain open.
[Offsets and exceptions](https://github.com/blussyya/sldprt-research-dump/blob/2fd1b9e228410dd97db569ebbe4703e3d702e7ec/knowledge/evidence/2026-12-17_v0.5-EXP312.md).

When a wrapped `moVertexRef_c` supplies a point to a sketch on a face, replay the native history for that configuration and compare the full saved support-face trim before assigning the point. Of 109 points on checked face planes, 94 match a native vertex within 1 nm somewhere in that configuration. Seventy-nine give one exact vertex on an earlier, trim-matched support body; the native FACE, LOOP and FIN pointers place 78 on the actual face loops. In the other case the vertex is on the same body and plane but belongs to different faces. A projection-only result does not identify the vertex. [Receiver and incidence checks](https://github.com/blussyya/sldprt-research-dump/blob/ea2517c22395119197a9d3fbb1ed642556f7d413/knowledge/evidence/2026-12-17_v0.5-EXP685.md).

An earlier named feature with a matching archive ID occurs for 75 of those 79 references. All 19 links with a wrapped support face copy the same relative feature ID and saved second as that wrapper, but the independently read feature clock agrees in only four. Twelve share a body and state with a matched earlier feature box. Neither test identifies an archive topology number as a native vertex ID. [Naming joins](https://github.com/blussyya/sldprt-research-dump/blob/ea2517c22395119197a9d3fbb1ed642556f7d413/knowledge/evidence/2026-12-17_v0.5-EXP686.md).

At codes 9000 and 11000, 173 earlier held-out references use three short naming rows after the prefix. Read the existing archive classes rather than starting a second object index. Two rows take 20 bytes; one row takes 24 bytes with an extra zero u32. It can come first or last. The group of 64 bytes is followed by 16 zero bytes at code 9000 or 20 at code 11000. The enclosing external-reference header then takes 52 bytes before the `Vertex` CString. Its save word at offset 30 is 9000 in both containing releases. The saved naming word orders are 0,1,2; 0,2,3; and 3,2,1. The next check identifies their face roles in this fixture family. [Sequential replay](https://github.com/blussyya/sldprt-research-dump/blob/a77db39254b1b34c3a4f044b07a03bd12c2d518f/knowledge/evidence/2026-12-17_v0.5-EXP687.md).

In 233 checked files at codes 9000, 10000 and 11000, the three rows select the three faces incident to the receiving vertex. A fit on 147 code-9000 six-face parts passes all 86 held-out parts, including four eight-face bodies. A word without its row class is ambiguous: word 1 in a long row and word 1 in a short row select different faces. The 20-byte closing footer also works at code 10000 in this family. [Face-role checks](https://github.com/blussyya/sldprt-research-dump/blob/0432e197838cd79de6e0804fc17df6619d83d80b/knowledge/evidence/2026-12-17_v0.5-EXP689.md).

In the 173 specimens with a continuous archive read, the long row selects a cap of the named extrusion: word 0 selects the cap on the source sketch plane; word 1 selects the opposite cap. Each of the 346 short-row words equals a source sketch segment's P number. The independently read source profile and native face agree at 1 nm. Treat the cap and side roles as verified for this fixture family only. [Source joins](https://github.com/blussyya/sldprt-research-dump/blob/0432e197838cd79de6e0804fc17df6619d83d80b/knowledge/evidence/2026-12-17_v0.5-EXP690.md).

The other two declared wrappers contain a
`moContextChainComponent_c`, rather than the short
component tag. Reading its reference chain and external
feature list reaches the same vertex prefix. The two
witnesses are byte-identical chain bodies saved at codes
18000 and 19000.
[Context-chain checks](https://github.com/blussyya/sldprt-research-dump/blob/8a84b614b3d34d92f65b6091b2280db3cde7ae8a/knowledge/evidence/2026-12-17_v0.5-EXP335.md).

The [silhouette wrapper check](https://github.com/blussyya/sldprt-research-dump/blob/961b42c15795ee140c994b9f7856919498ca6f3c/knowledge/evidence/2026-12-17_v0.5-EXP355.md) reaches the same 38-byte prefix in eight original edge wrappers, three original vertex wrappers and one held-out edge wrapper. Use the versioned component width for the ordinary form. The code-3400 edge and the code-13000 vertex use context chains instead. The shared sentinels do not identify the native silhouette.

The [component body check](https://github.com/blussyya/sldprt-research-dump/blob/95332867202da4833cfd074cffc948300b24afea/knowledge/evidence/2026-12-17_v0.5-EXP527.md) found a u16 value 2 at the body start, sixteen FF bytes at +43 in long bodies, and a little-endian u32 release code at +79 in the 83-byte form. Don't require the final code to equal the file version: five records in one code-18000 stream store 19000. A positive u32 at +15 can refer to a ghost body. The [native attribute check](https://github.com/blussyya/sldprt-research-dump/blob/95332867202da4833cfd074cffc948300b24afea/knowledge/evidence/2026-12-17_v0.5-EXP528.md) matches 109 of 138 comparable values to `GHOST_REF_BODY_ID_2001` in the same configuration. A missing match is inconclusive; the field's zero form and other reference scopes are not established.

The [cross-stream check](https://github.com/blussyya/sldprt-research-dump/blob/9dd5c6f0b21257dacb78ef8e47cd9b90a4588a04/knowledge/evidence/2026-12-17_v0.5-EXP535.md) finds the five outlying component codes in the paired Config-N ghost header too. Most 83-byte components still agree with the file code, not the paired header. Read the component word in place.

### Textual topology naming trees

A `DisplayLists` CString can contain class names and signed
decimal fields that name topology. Each comma introduces a
field. Angle brackets enclose a child node. A comma, space
and line feed end each root. The sheet-metal examples also
use a line feed instead of a comma before some child nodes.
[EXP-296](https://github.com/blussyya/sldprt-research-dump/blob/12819392be63ff161a0312f2bd6d8d73ac1a8a3e/knowledge/evidence/2026-12-17_v0.5-EXP296.md)
reads 31,848 such strings. The first integer usually matches
a named feature in `KeyWords`, but later fields and native
face IDs remain open.

Check root and child IDs separately. All 33,586 root IDs
matched local `KeyWords`. The 1,862 child IDs with no local
match sit under derived roots linked by `Features` to an
external model file. [EXP-298](https://github.com/blussyya/sldprt-research-dump/blob/461ddf5183d95f1e556c9278d6a84a9732070bdb/knowledge/evidence/2026-12-17_v0.5-EXP298.md)
checks the file links, not the identities of the child
features in those other files.

### Direct face naming frames

A 22- or 30-byte frame before a saved topology-name CString repeats
that face's u32 ID. Start after the numbered-point table's 1 and −1
markers. Require the CString and naming-tree boundaries. At byte 10,
the short form has u32 zero; the longer form has u32 1, i32 −1 and u32
1 or 2 at bytes 10, 14 and 18. The last two words in either form are
the face ID and zero. The first two u32s after the opening u16 are
unknown.

The 20-byte frame starts at the metadata end. Its f64 and u32 flag
are unknown. The u32 at byte 12 groups faces by native body in all 17
checked multi-body parts; the last word is zero. [EXP-548](https://github.com/blussyya/sldprt-research-dump/blob/b14985f6fc718a4e87c9a60df83f8bac5c536941/knowledge/evidence/2026-12-17_v0.5-EXP548.md)
compares the IDs with native face ownership from saved edge IDs.

### Direct face trailers and bounds frames

A 42- or 50-byte trailer follows some direct face metadata records.
Its end is ten bytes before the next geometry array. Read a u32
feature ID at byte 30 and a copied face ID in the last four bytes.
The word at byte 34 is 0 or 1 for the short and long forms. The
long form inserts i32 −1 and u32 1 or 2 before the copied ID.
Check the frame boundaries in [EXP-553](https://github.com/blussyya/sldprt-research-dump/blob/e1a09de20beb3d6005e6cd098cdae2721041fce1/knowledge/evidence/2026-12-17_v0.5-EXP553.md).

The separate 40-byte frame precedes the first auxiliary array.
With both u32 flags at bytes 12 and 16 set, the three f32s at
bytes 24–35 form a unit vector. It was perpendicular to the
surface direction on every checked cylinder. The f32 at byte 20
and the flag meanings are unknown.

### NSri rows

In one code-18000 feature archive, two runs of 368 `NSri`
rows name the same feature ID and contain the same counts
of 89 ordinal values, but only 116 ordinals agree in order.
The four bytes that spell `NSri` are this file's external-document heading time, not a fixed marker.
[EXP-497](https://github.com/blussyya/sldprt-research-dump/blob/d3af9022d3095274f0e83a25f785773eec394e2c/knowledge/evidence/2026-12-17_v0.5-EXP497.md) traces all 737 to the Features XML creation field.

In the checked rows, three empty Unicode CStrings follow that word. Read 18 bytes,
a configuration CString and 16 zero bytes; three u32s then give the feature ID,
a different second-shaped word and an ordinal.
[EXP-292](https://github.com/blussyya/sldprt-research-dump/blob/22942c12804fc09ed3ae14b782b6ef1ba0ef2c46/knowledge/evidence/2026-12-17_v0.5-EXP292.md)
checks the ID against named feature nodes. The second word has no confirmed
time source, and no link from the ordinal to a native face was established.

### Ellipse records

In the later list with an attribute marker at byte 12 after the arc run,
read the count at byte −2. The first record starts at byte 4. Its external
reference tag lies 35 bytes into the marker fields. Read the variable object
before the fixed tail; do not advance by a fixed 104-byte stride. The 12-byte
ellipse block immediately follows the shared segment fields. Its first five
u16s select the centre, two axes and the opposite axis points in the same
order. The [boundary and geometry checks](https://github.com/blussyya/sldprt-research-dump/blob/7d18430f0e8c9b5f12099c5cc2b6afed27d45e9a/knowledge/evidence/2026-12-17_v0.5-EXP197.md)
include eight objects with non-null external references.

### Null line slots

A flagged line can carry a null second endpoint (`ffff`). The two slots are followed by i32 −2, u32 zero and f64 −1. The layout closes 25 independent arrays across codes 11000, 13000 and 16000 when the reader accepts a counted arc list with zero records. The six zero bridge bytes still precede the arc count ([EXP-473](https://github.com/blussyya/sldprt-research-dump/blob/25be0a632d3ab75dc844c7ad3e76802e5a6231ff/knowledge/evidence/2026-12-17_v0.5-EXP473.md)). The i32 moves the sentinel four bytes later than in the ordinary line. Keep the row but do not dereference the null index. In one array, the type-11 points store the two exact fillet contacts; each saved corner matches the intersection of the two adjacent lines. [EXP-471](https://github.com/blussyya/sldprt-research-dump/blob/e8187f6f05bc1431354353a680aa33034437b5c9/knowledge/evidence/2026-12-17_v0.5-EXP471.md) gives the offsets and the held-out check.

Read the four counted dimension lists before the three ordinary relation lists. Two trailing zero counts can belong to empty dimension lists. Do not fold them into the last dimension's footer. The normal relation groups also occur before nonempty pattern lists. The 89 checked horizontal and vertical relations refer to their original line slots at 1 nm; this does not identify every handle target. [Ordinary relation checks](https://github.com/blussyya/sldprt-research-dump/blob/4e855715062bda9c1d13a9c444f3f2fd08ac5cd1/knowledge/evidence/2026-12-17_v0.5-EXP675.md).

### Pattern relations

The common counted form uses 126-byte rows. Five code-18000 lists use 127 bytes: type 57 is at byte 29, the line or arc handles at 43 and 55, and the three link words at 109, 111 and 113. All 164 rows link back through their predecessor and successor. Read the count and the positions to choose a form. Do not assume every patterned line is an equal-length translation. [EXP-467](https://github.com/blussyya/sldprt-research-dump/blob/cc4089c117923230962e3cc6238190c0b4c36fe3/knowledge/evidence/2026-12-17_v0.5-EXP467.md) gives the geometry checks and controls.

Three code-19000 lists use flagged 131-byte rows. The i32 −1 at byte 107 is additional, and the two link words and own index sit at 113, 115 and 117. All 83 indices are in range, but only four rows have two reciprocal links. Do not use the reciprocal walk from the 127-byte example for these flagged rows ([EXP-481](https://github.com/blussyya/sldprt-research-dump/blob/5e55750b18c257be819c46c8876ddaba4e356484/knowledge/evidence/2026-12-17_v0.5-EXP481.md)).

For the checked one-direction linear patterns, the active u16 count repeats in the pattern header and in the typed integer dimension. Read the little-endian f64 direction at header offsets 26 and 34, and the spacing after the count dimension's two null slots. In the checked 126-byte relation rows, multiply by the instance ordinal at byte 114 to get the signed translation. The result matches all 45 evaluated sketch pairs at 1 nm. [Linear spacing checks](https://github.com/blussyya/sldprt-research-dump/blob/f647d93d15d4601de930bbf5ce49adff1282addd/knowledge/evidence/2026-12-17_v0.5-EXP677.md).

A checked full-turn circular pattern repeats its count at header offsets 18 and 20. The centre handle starts 18 bytes before the literal count-dimension declaration. For the checked 126- and 127-byte rows, take the u16 ordinal 12 bytes from the end, then rotate by −2π times the ordinal divided by the count. Slot 65535 denotes the sketch origin in two held-out files. Compare full circles by centre and radius, not by their saved start point. Of 199 linked rows, 187 give an exact rotation at 1 nm; four concentric circles cannot test angle and eight pairs lack supported geometry. [Circular geometry checks](https://github.com/blussyya/sldprt-research-dump/blob/29ff368a62814c6b0c1522fdb6d6c6e4e10d711d/knowledge/evidence/2026-12-17_v0.5-EXP679.md).

Two-direction patterns store a separate direction and spacing for each axis. In the checked relation rows, read the u16 ordinals eight and four bytes from the end and sum their two displacement vectors. This gives 216 of 217 measured translations. In the held-out `sgSlotHandle` example, the handle slot selects the stored contour ordinal, which is not physical record order. All 12 line and arc support pairs agree. The check does not give arc sweep sense. [Two-direction and slot checks](https://github.com/blussyya/sldprt-research-dump/blob/aa32506e9bc6b8178828b2c54c4ce8378d4bc3b7/knowledge/evidence/2026-12-17_v0.5-EXP681.md).

### Offset dimensions and two-handle records

The [extended dimension walk](https://github.com/blussyya/sldprt-research-dump/blob/c7d413e92a7595218bac3fa6a122162377bf1552/knowledge/evidence/2026-12-17_v0.5-EXP530.md) reads two u16 words in place of typed handles for types 16 and 47. The words start at type offset +14 before code 10000 and +12 from code 10000 onward. For the other checked forms, the u16 at type offset +4 can be 3 with only two serialized handles. Don't use that word as a handle count. In the [geometry check](https://github.com/blussyya/sldprt-research-dump/blob/c7d413e92a7595218bac3fa6a122162377bf1552/knowledge/evidence/2026-12-17_v0.5-EXP532.md), 191 of 201 comparable type-47 relations match a stored offset within 1 nm. The same test does not establish a distance rule for type 16.

After the newly closed relation groups, the [display reader](https://github.com/blussyya/sldprt-research-dump/blob/9dd5c6f0b21257dacb78ef8e47cd9b90a4588a04/knowledge/evidence/2026-12-17_v0.5-EXP533.md) reaches all 412 nonempty counted lists. Where a longer search finds two candidate frames in code 4700 or 5000, use the immediate class tag at the checked short footer width: 302 or 341 bytes for code 4700; 304 or 343 for code 5000.

An [inline tolerance](https://github.com/blussyya/sldprt-research-dump/blob/d57c46d2b7f3c3dd98e7862e1e0f4a8cccab3866/knowledge/evidence/2026-12-17_v0.5-EXP537.md) can follow the saved value before the ordinary type word. Read its class tag one byte after the f64 and the checked 87- or 107-byte body. In 15 comparable [PMI rows](https://github.com/blussyya/sldprt-research-dump/blob/d57c46d2b7f3c3dd98e7862e1e0f4a8cccab3866/knowledge/evidence/2026-12-17_v0.5-EXP538.md), the u32 at body +0 matches the tolerance type and the f64s at +8 and +16 match maximum and minimum variation. Only one checked pair is nonzero. Its values support the observed order; the zero pairs do not test it.

### Stored radius annotations

A literal `ThreeDRadiusDim_c` is followed by a u32, a short class tag and a named parameter node. The checked f64 radius is in metres at the normal payload start or after four zero bytes. All 34 comparable active-configuration radial PMI values agree exactly. A label without a unique matching stored value does not establish the scalar. [Comparisons](https://github.com/blussyya/sldprt-research-dump/blob/26415e805f78023e0e1105de993ce898cd8aef88/knowledge/evidence/2026-12-17_v0.5-EXP616.md).

### Literal angle rows

The class `sgValG3Dim` can introduce a counted list of type-43 angles. Count the angle f64 from the end of the literal class name: offset 18 at code 9000 and 22 in the later checked saves. The type word follows 29, 31 or 32 bytes after that f64. Three 12-byte handles follow, even in the form with selector 2. All 19 rows close across eight save codes. A few angles agree with adjacent sketch coordinates, but no handle slot or raw point ID matched consistently. See [EXP-483](https://github.com/blussyya/sldprt-research-dump/blob/dc2e7e1456d5231c2949fe5396aa82aadf94a35a/knowledge/evidence/2026-12-17_v0.5-EXP483.md).

One u16 follows the three type-43 handles in the eight [newly closed full sketch walks](https://github.com/blussyya/sldprt-research-dump/blob/9dd5c6f0b21257dacb78ef8e47cd9b90a4588a04/knowledge/evidence/2026-12-17_v0.5-EXP534.md). Treat the next byte after that u16 as the next dimension or count. Reading a fourth tail byte pair gives no matching end. The angle vertex remains unresolved.

### Two-line angle selector

For a checked type-2 angle with word 0 at type offset +6, read the
third u16 after the two line handles. Value 1 gives the unsigned
angle between the two endpoint directions. Value 3 gives its
supplement. [EXP-566](https://github.com/blussyya/sldprt-research-dump/blob/d108de07be909c9fbe74137d20da5aef3453dd9c/knowledge/evidence/2026-12-17_v0.5-EXP566.md) checks the angle in radians.
Do not use this rule for word 1 or selector 4.

In 12 checked code-15000 `sgAnglDim` objects, the zero u32 precedes a typed angle parameter and two line handles at independently checked sketch slots. This continuous read reaches three more indexed feature nodes. It does not read inline tolerance variants or resolve the word-1 geometry. [Angular archive checks](https://github.com/blussyya/sldprt-research-dump/blob/7b5d533607c812906fd9fa8e7d6a2925d95ff99f/knowledge/evidence/2026-12-17_v0.5-EXP670.md).

### External single-face snapshots

When a checked `moSingleFaceRef_w` owns a nearby native frame, the little-endian u32 five bytes before the frame equals its byte length plus one. The remaining byte is zero in all 64 cases; its role is unknown. The ordinary component width plus one byte locates a nested short face tag in 55 cases. Five checked forms take 12 bytes after that width position and one takes nine. Three other forms have a verified frame but no confirmed component or naming boundary. Many declarations have no frame in the checked window. [Frame and prefix checks](https://github.com/blussyya/sldprt-research-dump/blob/be560d856ec1a754db6a1312543fa1406c5e38d9/knowledge/evidence/2026-12-17_v0.5-EXP691.md).

All 64 frames in this comparison contain one plane face. Compare the complete trimmed face against native history before assigning its owner. Of the 63 analytic comparisons, 53 match only in earlier states, one only in the final state, one in both and eight in neither. The plane alone, a preceding feature ID and the copied saved second do not substitute for the trim comparison. [Native history and source joins](https://github.com/blussyya/sldprt-research-dump/blob/be560d856ec1a754db6a1312543fa1406c5e38d9/knowledge/evidence/2026-12-17_v0.5-EXP692.md).

### Bounded line-reference wires

The checked `moLineRef_w` references contain a one-edge native wire with the same size convention as the external face frames. Relative to the start of the frame, the f64 length is at −63, the anchor XYZ at −55 and the unit direction XYZ at −31. The point at anchor plus length times direction has the same terminal X as the wire in all 45 checked records. One wire retains a start 0.10 mm behind the saved anchor. The archive line and the sketch-local wire should not be treated as the same coordinate frame. [Wire checks](https://github.com/blussyya/sldprt-research-dump/blob/a3607255b86c670cea61ec0d8629c777eea938df/knowledge/evidence/2026-12-17_v0.5-EXP694.md).

### Cylinder reference component tags

The 445 checked literal `moCylinderRef_w` objects contain a face component, then an ordinary versioned component body. A nested literal `moCompFace_c` declaration replaces the short tag in five Net samples. It adds 16 bytes without changing the component body width. A zero byte and a short topology tag precede the 38-byte prefix. Three Net prefixes pass this layout but have no supported first naming row. [Release and tag checks](https://github.com/blussyya/sldprt-research-dump/blob/c50cf941e9da93d00c9330d141a253caf1af77c6/knowledge/evidence/2026-12-17_v0.5-EXP695.md).

A cylinder reference can retain a valid geometric axis when no coaxial support exists in the active configuration. In the original multi-configuration part, 72 references give one radius and the same axial boundary levels in their own configuration. The remaining 78 match several other configurations. A coincident axis or saved feature ID does not authorize substituting one of those bodies. [Configuration comparison](https://github.com/blussyya/sldprt-research-dump/blob/c50cf941e9da93d00c9330d141a253caf1af77c6/knowledge/evidence/2026-12-17_v0.5-EXP696.md).

### Topology reference prefix

A reference does not require a preceding component wrapper. After
its short tag, the checked prefix uses two u32 words of 1 and 0,
or two words of −1. The two f64 values at offsets 20 and 28 equal
10¹⁰⁰, and the u16 at 36 is zero. A naming row can start at
byte 38. Check its feature ID against the archive index. The ID
alone does not identify the native face or edge.
[EXP-567](https://github.com/blussyya/sldprt-research-dump/blob/d108de07be909c9fbe74137d20da5aef3453dd9c/knowledge/evidence/2026-12-17_v0.5-EXP567.md) gives the independent checks.

### Spline curves

After a spline's endpoint block, skip a u16 and read the archive object tag. A
non-null list starts with u16 count and count 12-byte handles. The point slot is
the second u16 of each handle. Count interior slots as additional point uses;
the first and last repeat the endpoints. In the ellipse records, count the four
axis slots following the centre.

At byte 86 after the last handle, read u32 knot count and that many f64 knots.
Then read u32 control point count and three f64 coordinates per point. Use
`degree = knotCount − controlPointCount − 1`. Two records have no knots. Leave
open the bytes between the handles and the knot count.

The 86 bytes before the knot count include f64 −1000 at
bytes 8 and 16, then 48 zero bytes starting at byte 36.
The u16 at byte 84 was 0 in all 88 checked fit-parameter
lists. It was 1 in the other 354, including weight lists
and three empty knot arrays. [EXP-308](https://github.com/blussyya/sldprt-research-dump/blob/78392513770c14c7c5741ff87d6c827e1f0178ce/knowledge/evidence/2026-12-17_v0.5-EXP308.md)
checks the relation against the later mode word. The other
prefix fields have no assigned names.

For a positive count after the control vertices other than `ffffffff`, read
the f64 parameter list after the two interval values. Keep one copy of each
end parameter. The other values can lie between knots. In
[EXP-189](https://github.com/blussyya/sldprt-research-dump/blob/9fbc49d7b36590ed3cfa9ad1241d3611bfe6188e/knowledge/evidence/2026-12-17_v0.5-EXP189.md),
evaluating at the stored parameters matched all 36 points on four curves
where the earlier knot rule failed.

[EXP-187](https://github.com/blussyya/sldprt-research-dump/blob/c0608e575f9313ea8dc127269d4ffad7fc3657ea/knowledge/evidence/2026-12-17_v0.5-EXP187.md)
gives the downstream interval fields and the six endpoint checks where the raw
curve does not meet its saved point. Do not treat every curve as a confirmed
match to the sketch points.

In mode `ffffffff`, the extra f64s are weights, one per control point.
[EXP-201](https://github.com/blussyya/sldprt-research-dump/blob/a3f985a48e5a84cff8e80d54d5ca5f93b9cb520d/knowledge/evidence/2026-12-17_v0.5-EXP201.md)
matched all 23 non-unit lists to their native NURBS vertex weights. The
sketch control coordinates are already Cartesian.

The three raw curves that miss their endpoints in EXP-187 each have an
adjacent Parasolid frame with a unique clamped curve that hits both
endpoints exactly. [EXP-202](https://github.com/blussyya/sldprt-research-dump/blob/5420b33bbaf480ce78fcd64ae87b96b7d48e0141/knowledge/evidence/2026-12-17_v0.5-EXP202.md)
gives the frame's length checks. Other curves need no such frame.


The spline's scalar array can be followed by another copy of its fit points. In the three checked layouts, the u32 array gives local ordinals and the following f64 XY pairs exactly match the points selected by the original fit handles. The ordinal list does not replace the handle list. Other checked tails contain an optional Parasolid frame with a repeated length at its start and six bytes before the next record. See [the fit-point and frame offsets](https://github.com/blussyya/sldprt-research-dump/blob/9de46428be916491e719f4c2c40bb37ea4e645e2/knowledge/evidence/2026-12-17_v0.5-EXP218.md).

A declared `cptsSplineList_c` holds the knot, control-point, parameter and weight arrays after
a counted spline row. In nine checked cases it starts two bytes after the row's end. The first
and last handles repeat the row's endpoint slots. All eight nonempty curves meet those points
within 1 nm. The earlier mismatches came from using an earlier ordinary sketch instead of the
recovered owner. The join also resolves the five checked `modifSplineList_c` declarations. The last requires
reading a type-94 point. See [EXP-491](https://github.com/blussyya/sldprt-research-dump/blob/fb135e2283227768ab20993dd51cf9a295ab78b2/knowledge/evidence/2026-12-17_v0.5-EXP491.md) and [EXP-492](https://github.com/blussyya/sldprt-research-dump/blob/671ad8ca3f04f52ab38b6861db5749f350f5c3ad/knowledge/evidence/2026-12-17_v0.5-EXP492.md).

All four CherryMX and NIST declared lists match native basis curves
in control points and expanded knots.
[EXP-307](https://github.com/blussyya/sldprt-research-dump/blob/a01adf71b6704a3304e40b6817ad485924336385/knowledge/evidence/2026-12-17_v0.5-EXP307.md)
finds ten native records for those curves. Nine trims cover
the full saved interval; one cuts it short by about 52 nm.
A basis-curve match alone does not give the trimmed edge or
a unique archive owner.

### External document strings

A declared `moExtObject_c` has two archive handles, a
seven-byte heading and a version-dependent group of
CStrings before the configuration string. The path and
name agree when the path supplies a part filename.
Later short-tag bodies can copy the configuration
fields with two reference tokens in place of the
inline handle strings. The checks locate the stored
references without following the external part.
[Declared records](https://github.com/blussyya/sldprt-research-dump/blob/62f0acfc05814cd0c1521d080d9821b86aba3deb/knowledge/evidence/2026-12-17_v0.5-EXP330.md)
and [copied fields](https://github.com/blussyya/sldprt-research-dump/blob/62f0acfc05814cd0c1521d080d9821b86aba3deb/knowledge/evidence/2026-12-17_v0.5-EXP331.md).

When the external object declares the string class for the path and reuses it for the name, the short name tag gives the class index `k`. The later external class tag is `0x8000 | (k − 2)`, followed by path and name references `k + 1` and `k + 2`. [EXP-493](https://github.com/blussyya/sldprt-research-dump/blob/4bab28d2f339e386f2bfbb5252366ce09f24c739/knowledge/evidence/2026-12-17_v0.5-EXP493.md) checks 1,377 records; the configuration string can change while the references still select the same stored path and name.

Other short-tag records use two new string handles, one string and one reference, or two references to other archive objects. [EXP-495](https://github.com/blussyya/sldprt-research-dump/blob/633b78925d9efb576631673c1fcb3839fd74a2c5/knowledge/evidence/2026-12-17_v0.5-EXP495.md) verifies the boundaries of these forms without resolving all reference targets.

The u32 at heading byte 3 matches a Features XML `swFile.swCreationTime` field in 3,707 of 3,946 checked records with that XML field. All 1,653 exact path matches agree. Do not interpret a different word without locating the corresponding document. See [EXP-497](https://github.com/blussyya/sldprt-research-dump/blob/d3af9022d3095274f0e83a25f785773eec394e2c/knowledge/evidence/2026-12-17_v0.5-EXP497.md).

Older external-document records can use a [nested file definition](https://github.com/blussyya/sldprt-research-dump/blob/35f1bcd5a7b6a897c2a38c7398bcefe1b4497d9a/knowledge/evidence/2026-12-17_v0.5-EXP337.md) instead of two handles. At code 1950, read the name immediately after `moObjFileDef_c`, then the path four bytes after the name. At code 3400, a `moCStringHandle_c` declaration precedes the name; the path starts six bytes after that name. The checked later records also have a CString 22 bytes after the path. Its role remains unknown.

Later segment lists and the additional sketch arrays let the counted
chain reader close 150 more contours across the original and two
held-out sets. The chain still uses the first u32 of a segment, not
the entity ID. See [EXP-430](https://github.com/blussyya/sldprt-research-dump/blob/132114bb3812032b4bb773986b2078e96bf10d29/knowledge/evidence/2026-12-17_v0.5-EXP430.md).

### Copied feature links and counted naming lists

An archive may repeat a 12-byte link from one of its
topology prefixes: short tag, document slot, feature ID
and stored second. Of 252,675 checked copies, 7,761
have the current feature node's exact second. A copied
second need not equal the current node's second.
[Copy checks](https://github.com/blussyya/sldprt-research-dump/blob/beadb54a792a03ad6c83756483011e461f9ca334/knowledge/evidence/2026-12-17_v0.5-EXP318.md).

One counted list starts with a 16-byte head and uses
20-byte repeat items with consecutive u32 ordinals.
A branching form instead reads child objects, producing
40-, 48-, and 60-byte rows in the checked 159-item
witness. The class tag numbers are archive-local.
Neither form supplies native topology numbers.
[Fixed-width lists](https://github.com/blussyya/sldprt-research-dump/blob/fcb2cbb550aba3a1310d64c4f5ef66cf94c2092f/knowledge/evidence/2026-12-17_v0.5-EXP319.md)
and [the branching witness](https://github.com/blussyya/sldprt-research-dump/blob/b282bd850f8698a4a6c2e6d0530147c507e05a34/knowledge/evidence/2026-12-17_v0.5-EXP321.md).

Short frames between copied naming links end with a u16 class
tag and u16 context. In a checked recursive list, read a u32 count
and its u16 repeat after the last item. A branch has one child
and a trailing u32; the outer ordinals advance from 1 through the
count. A leaf takes one u32, or that word followed by i32 −1 and
u32 zero. Use the enclosing list and the archive-local tag to
check the width; it cannot be read from the context alone.
[EXP-562](https://github.com/blussyya/sldprt-research-dump/blob/d3a8cfade0e9904700b7b3a8dbead55cd3113977/knowledge/evidence/2026-12-17_v0.5-EXP562.md) gives the original and held-out checks.


#### Release before a topology reference

At some checked reference boundaries, the low word 12 bytes before the
short tag matches the archive's counted History. [EXP-1446](https://github.com/blussyya/sldprt-research-dump/blob/a0b6d88b852f14552edbc8baa5e3de7f3f2a0b12/knowledge/evidence/2026-12-20_v0.5-EXP1446.md)
verified 554 original and 252 independent occurrences. The value was
older than the file save code in 267. The field's upper bytes and the
owning class are unassigned; do not use the value as the current file
release or apply the read at every reference.

#### Short sketch-face and end-face names

A specific earlier literal pair establishes its local class slots. The
literal end-face class is two allocations before the FR class and the
literal sketch-face class three after it. For a later short name, check
zero context and the same local FR and document slots before reading its
suffix. [EXP-1449](https://github.com/blussyya/sldprt-research-dump/blob/eaae1d739f05d5bb1da5d00f755893cc6aafd00a/knowledge/evidence/2026-12-20_v0.5-EXP1449.md)
finds one little-endian integer for the verified sketch names and two
for the verified end-face names. Some values also match under a shifted
read; the class guard, not numeric coincidence, selects the offset.
The result does not identify a single active historical state.

#### Projected-line component copies

A literal `moPLineProject_c` in code 16000 contains the exact
79-byte body of an earlier typed `moCompFace_c` in the same
ResolvedFeatures stream. Both records carry the same local
class and naming scope. That scope reaches several native
faces. The code-8000 form copies three shorter bodies under
two different naming pairs, so the body bits alone cannot
supply the type or owner. [EXP-2114](https://github.com/blussyya/sldprt-research-dump/blob/5e2b809eb0e159214b70981fb4a1b170ec1b4dba/knowledge/evidence/scripts/EXP2114/EXP2114.md)
gives the type guards and the independent comparisons.

#### Literal chooser and component wrappers

The [chooser declarations](https://github.com/blussyya/sldprt-research-dump/blob/665def420929bf50a40ad97ad7cc1a94a5269e21/knowledge/evidence/scripts/EXP2122/EXP2122.md)
end 6 bytes before the checked topology prefix for
`moContourChooser_c` and 2 bytes before it for the other
three checked classes. Count the literal class text and
verify both boundaries. The packed body scope is not
established in the nine Original declarations.

Four other [literal wrappers](https://github.com/blussyya/sldprt-research-dump/blob/40e42d480c3656e123ad4295ff71263dad85c973/knowledge/evidence/scripts/EXP2128/EXP2128.md)
end before the checked component and topology prefixes.
The line and single-face placement recurs in independent
Net files. Neither the class text nor the following prefix
assigns the nested native owner.

Five [literal edge-name declarations](https://github.com/blussyya/sldprt-research-dump/blob/62b0e99eed0c9b683296152c5f85fe749fd7d13d/knowledge/evidence/scripts/EXP2133/EXP2133.md)
mark 119 bytes in ResolvedFeatures. The checked native suffixes
do not identify the owner. Three Net declarations share the
form but carry zero where the Original words differ. Read
the class text independently from the following unknowns.

Three more [literal chooser declarations](https://github.com/blussyya/sldprt-research-dump/blob/fe4ac142e0c28d03ec2e158f57b63e3eea3dbf7c/knowledge/evidence/scripts/EXP2150/EXP2150.md)
end two bytes before a checked topology header. One preceding
three-word list has complete framing, but none of its 27
same-configuration native sources corroborates the candidate
owner or members. Read the literal declaration separately
from the unresolved payload.

One [plane-reference declaration](https://github.com/blussyya/sldprt-research-dump/blob/e0a79950c8f1a4983688e32d855c87f39dddb69e/knowledge/evidence/scripts/EXP2143/EXP2143.md)
has both a complete native archive class and an independent
following feature boundary. Only its 18 declaration bytes
are mapped; its attached plane and payload remain unknown.

#### Between a projection direction and its saved length

In the checked 56-byte form, offsets +28 through +35 hold four
variable u16le words. A counted empty Unicode CString is at +44;
a 4-byte zero word and four FF bytes follow it. The word meanings
remain open. One Net record differs in the first 28 bytes.
Four original attachments match native straight edges, but that
does not establish a general coordinate frame.
See [EXP-1459](https://github.com/blussyya/sldprt-research-dump/blob/770adf3275e0140add82d429cc3ca75038d48d19/knowledge/evidence/2026-12-20_v0.5-EXP1459.md).

#### Scoped transition coordinates and box copies

A pair of coordinates after a copied face name can match a
native straight edge without belonging to the named face.
Eight checked midpoint records in another family match four
straight edges in one configuration; four independent shape
matches do not reproduce the midpoint relation. Compare the
physical stream to its actual configuration before assigning
coordinates.
See [EXP-1465](https://github.com/blussyya/sldprt-research-dump/blob/bbccc1f4f3d5947fb7d9aa23353f9e48ec20bb95/knowledge/evidence/2026-12-20_v0.5-EXP1465.md)
and [EXP-1480](https://github.com/blussyya/sldprt-research-dump/blob/22f332cbd5f5857f0ed743fe5c18363a4dd04c9f/knowledge/evidence/2026-12-20_v0.5-EXP1480.md).

For a repeated box tuple, an exact same-stream literal centre
and diagonal can verify the copy. A repeated tuple alone says
nothing about which feature owns it. A separate short-box
transition has a 28-byte bounded lead with two copied words;
their roles and the rest of the record remain unknown.
See [EXP-1481](https://github.com/blussyya/sldprt-research-dump/blob/e45ae284a99c0dbbac7a010a9b60cb62506b221e/knowledge/evidence/2026-12-20_v0.5-EXP1481.md)
and [EXP-1482](https://github.com/blussyya/sldprt-research-dump/blob/26695f72ea15e3b000472b7a182ddbcc7d372301/knowledge/evidence/2026-12-20_v0.5-EXP1482.md).

#### From-end records before a named feature

In the scoped original gaps, `moFromEndSpec_c` takes 21 bytes, then
36 bytes of body before the next feature wrapper. Independent literals
also have a 32-byte body; the short class tags in the original
170-byte gaps are unverified. No body word has a named role.
See [EXP-1451](https://github.com/blussyya/sldprt-research-dump/blob/1d24b563af6f086aa3901df42e4959465404adee/knowledge/evidence/2026-12-20_v0.5-EXP1451.md).

#### A thread record tied to a native cylinder

In the checked `moCThreadData_c` record, f64le at +62 is the axial
span in metres. The XYZ triples at +70 and +94 sit on the rims.
The next two triples at +118 and +142 repeat the near rim's centre.
The radius in metres is f64le at +190. The 25 mm D1 copy has no
verified role. Offsets are from the class declaration. The
independent fixtures check the internal geometry, not native ownership.
See [EXP-1452](https://github.com/blussyya/sldprt-research-dump/blob/56925df453c35578e67cc52ff80e29c17370ff29/knowledge/evidence/2026-12-20_v0.5-EXP1452.md).

### Saved text outlines

One code-18000 `moDimText_c` record stores 14 closed contours after its font. At 36 bytes past the font tail, read the u32 contour count, the u32 piece counts per contour, then a u32 kind and a u32 point count per piece in separate arrays. The points are f64 triples with a zero third coordinate in this example. A placement table follows with a triple, contour count and unit direction per placement, stored in separate arrays. The 11 placement counts sum to 14. The [checked layout](https://github.com/blussyya/sldprt-research-dump/blob/1a6ae0b1627a29134143230108d88f87a87904ae/knowledge/evidence/2026-12-17_v0.5-EXP444.md) gives the boundaries and the negative tests on other versions.

Two independent files at codes 10000 and 14000 use the same text outline arrays. All 259 pieces join exactly in their counted contours. [EXP-451](https://github.com/blussyya/sldprt-research-dump/blob/652c81ab03741e1486f11e3423ae9e73a30b7da9/knowledge/evidence/2026-12-17_v0.5-EXP451.md) records three and 19 points as additional sizes for kind 2.

### Sketch spline placement against native curves

All 27 checked declared sketch splines in two held-out parts
match native control points and knots without saved display
meshes. The 23 splines in one part match in their stored frame.
The four in the other match after the saved axis permutation
and one translation fitted from a single control point. A
further 35 controls verify that fitted translation. The stored
setup origin alone misses by 0.5 mm; the archive field that
supplies this difference is not identified. The matching
curves establish geometry, not ownership of the corresponding
archive objects.
[Checks and offsets](https://github.com/blussyya/sldprt-research-dump/blob/4dd0c1abc7b93a0abbd2953becc306e573b8f96e/knowledge/evidence/2026-12-17_v0.5-EXP309.md).

In a broader [curve comparison](https://github.com/blussyya/sldprt-research-dump/blob/39bb0841b5b8469fbde78c000d492301da10f5a6/knowledge/evidence/2026-12-17_v0.5-EXP322.md),
433 of 439 nonempty spline lists match native curve geometry.
The checks take either the stored controls directly or a
rigid frame fitted on three controls and verified on at
least one other distinct control. The test covers four
save codes. It does not identify a unique native copy,
recover the saved placement for each sketch, or
reproduce the original tessellation.

For two code-15000 files, applying the candidate saved
placement `R(s − offset)` matches the native controls
in 74 of 82 arrays without fitting. Adding the offset after rotation or transposing
the matrix does not match. The remaining eight
still match the native shape after fitting a placement.
Copies of the successful placements prevent an
ownership conclusion from this test alone.
[Saved placement checks](https://github.com/blussyya/sldprt-research-dump/blob/41e7792b4cb03b684f5abb36ecdf36206929701e/knowledge/evidence/2026-12-17_v0.5-EXP324.md).

The six remaining arrays have two different representations.
Three closed curves repeat two extra controls, weights and
knots beyond the active interval. The other three use
only the zero-to-one interval inside a longer Bézier
polynomial, as shown by their stored endpoint slots.
Those two checks give a native geometry match for all
439 nonempty spline arrays in this sample. They do not
give a tail rule or active interval for arbitrary splines.
[Closed curve tails](https://github.com/blussyya/sldprt-research-dump/blob/bca90d6f0d3ae617f32bba4fcef966133cd6fa5a/knowledge/evidence/2026-12-17_v0.5-EXP325.md)
and [active interval checks](https://github.com/blussyya/sldprt-research-dump/blob/bca90d6f0d3ae617f32bba4fcef966133cd6fa5a/knowledge/evidence/2026-12-17_v0.5-EXP326.md).

## Default planes

The default planes occur together, with normals along positive Z, Y and X in that order.
Look in Definition at save code 629, Config-N in the 1500 to 4400 samples, then
Config-N-ResolvedFeatures. Use the [last save code](6-version-history.md), which can
differ from the display version.

Find the class declaration for `moDefaultRefPlnData_c`. The table gives the distance in
bytes from the end of the plane ID to the data tag, then the distance from the end of the
last vector to the next object. These are the [observed layouts][exp173]. Codes absent from
the table haven't been tested.

| Save codes | ID end to data tag | After vector |
|---|---:|---:|
| 629 | 65 | 56 |
| 1500, 1950 | 107 | 56 |
| 3400 | 219 | 80 |
| 4400 | 249 | 88 |
| 4700 | 259 | 88 |
| 6000 | 265 | 88 |
| 7000, 8000, 9000 | 269 | 90 |
| 10000 | 277 | 90 |
| 11000 | 281 | 90 |
| 12000 | 281 | 96 |
| 13000 through 19000 in steps of 1000 | 285 | 96 |

The first data tag is the full class declaration. Each later tag is a u16 class reference.
Read the following fields in little-endian order:

| Offset in bytes after tag | Field |
|---|---|
| 0 | Three f64 values, the origin |
| 24 | Three f64 values, the normal |
| 48 | u8, 0 for identity, 1 for a matrix |
| 49 | Nine f64 values if the flag is 1. Transpose before comparing with the [database](#embedded-databases). |
| 49 or 121 | Three f64 zeros, purpose unknown |

The next object is another plane twice, then `moOriginProfileFeature_c`. At each new plane,
read a u16 class reference, then the [name record](#named-nodes). Code 1500 uses a u8 length
and 8-bit characters after the name reference. Don't hard-code the feature IDs. The first
one can be 1, 2 or 3.

Four f64 values at byte 9 after the last vector give two pairs of limits. Earlier this page
called the three f64 values at byte 56 the rectangle centre. In `678a73af` the limits are
asymmetric, so the centre differs. Call this vector C and use the correction below.

[EXP-253](https://github.com/blussyya/sldprt-research-dump/blob/06378156a6432d71990877198643e19daa402d5b/knowledge/evidence/2026-12-17_v0.5-EXP253.md)
checks these default plane lengths and geometry against a separate held-out set. It finds 66 more
asymmetric rectangles where C alone misses the center. The formula in the lightweight records
section below matches those centers. The matrix comparison to LWDATA uses the stored order,
unlike the transpose required by the embedded database.

### Sketch placements on planes

A sketch can carry a separate placement inside Config-N-ResolvedFeatures.
The [reference-plane form](https://github.com/blussyya/sldprt-research-dump/blob/5bbcf78135dcd5867c25778cd2fb97a2033716a7/knowledge/evidence/2026-12-17_v0.5-EXP225.md)
uses a saved plane feature ID. The rotation agrees with the lightweight
record under that ID. The checked default-plane translations are zero.

The declared [plane-record form](https://github.com/blussyya/sldprt-research-dump/blob/cdc4e2c7c282cdbc009fb9aea3776a2ed5785bad/knowledge/evidence/2026-12-17_v0.5-EXP226.md)
follows `moFaceRefPlnData_c`. It can belong to a hidden sketch plane
or a top-level reference plane. Read a 3D origin and unit normal as
f64 triplets, then a u8 rotation flag. A flag of 1 adds nine f64
coefficients in row order. A flag of 0 uses the identity. The third
column gives the normal. The following f64 triplet equals
`−Rᵀ origin`. This gives `planePoint = Rᵀ partPoint − Rᵀ origin`.
The origin need not lie on any plane of the final body.

A [repeat](https://github.com/blussyya/sldprt-research-dump/blob/08a8c1e6c550c95beb5d47fd78305aa79f2c63c6/knowledge/evidence/2026-12-17_v0.5-EXP228.md)
uses a u16 class reference instead of the declaration. The
[typed archive check](https://github.com/blussyya/sldprt-research-dump/blob/00cde05b80856acd5bc2627f604c96dc293c94b0/knowledge/evidence/2026-12-17_v0.5-EXP231.md)
found 13 sketches that carry this plane and a compressed native
copy of the supporting face. The face is separate from the final
body and the display mesh. The four saved f64 limits are ordered
Umax, Umin, Vmax, Vmin. They matched the face's projected extents
plus 5% per side in those 13 cases; the [wider comparison](https://github.com/blussyya/sldprt-research-dump/blob/b572f03bad4a08a1f96a36d3c71588c85c407a94/knowledge/evidence/2026-12-17_v0.5-EXP230.md)
found mismatches. Use the stored limits instead of assuming the
5% rule regenerates them.

A `Default` CString with heading u16 2, u16 4 and u32 1 marks a second
placement form at code 11000. Its face-plane fields start 167 bytes before
the CString, or 239 bytes before it when the rotation is stored.
[EXP-373](https://github.com/blussyya/sldprt-research-dump/blob/eae4b1020e29a2f8dd4b48aa76da0bf8e5fe7cc9/knowledge/evidence/2026-12-17_v0.5-EXP373.md) checks 60 placements
and does not assign the owning feature.

## Lightweight plane and axis records

Read `Config-N-LWDATA` as a little-endian stream. A u32 and eleven f64 values precede a
`gcXhatch_c` class declaration and an MFC Unicode string. From byte 4, read three triples.
The second and third give maxima and minima. Don't assume the first is their midpoint:
[EXP-175][exp175] found 13 exceptions.

After the string, skip 28 bytes through save code 10000 or 40 from 11000 on. Read the
plane group, then the axis group. Each starts with a u16 count. Within each group, read
a full MFC class declaration once and a u16 class reference for each later member. Read
two counted Unicode strings for the target class and feature name. Offsets below start
at the u32 feature ID that follows the strings.

| Plane offset | Fields |
|---|---|
| 12 | Origin, unit normal, rectangle centre, maximum, minimum. Each is a triple of f64 values. Lengths are in metres. |
| 132 | Half-diagonal in metres, f64 |
| 140 | Matrix R, nine f64 values in row order. Its third column is the normal. |
| 220 | Translation, three f64 values. Multiply the origin by −Rᵀ. |
| 264 | Four limits a, b, c, d in metres, all f64 |
| 296 | MFC string for the plane data class. The record ends after the string. |

With U and V the first two columns of R, the centre of a default plane is
`C + U (a + b)/2 + V (c + d)/2`. The width along axis i is
`abs(U[i] (a − b)) + abs(V[i] (c − d))`. Either pair of limits may need an absolute
difference. The rectangle can be larger than the part.

For an axis, read 22 f64 values at byte 12: two endpoints, an unknown triple, the
unit direction from first to second, then the centre, maximum, minimum and half-diagonal.
The axis record ends at 188 bytes. The [same experiment][exp175] gives the trailer and
the rarer point and coordinate system layouts.

### Axis geometry in the feature archive

A checked reference-axis feature stores 112 bytes of little-endian f64 values: start XYZ, end XYZ, start-to-origin distance, origin-to-end distance, direction XYZ and origin XYZ. The distances are signed along the unit direction. Endpoints and direction agree exactly with the same-configuration lightweight axis across 820 records, and projection of the feature origin gives both distances within 1 nm. The feature origin and the lightweight point differ in 36 original records. [Checks and reader](https://github.com/blussyya/sldprt-research-dump/blob/14159521e81225f63ba402284e31f495e7f4ffa1/knowledge/evidence/2026-12-17_v0.5-EXP620.md).

In a code-9000 part and one independent code-10000 part, a cylinder axis is followed by a `moCylinderRef_w` body with a topology-reference prefix at byte 50. The first naming link matches a feature ID and saved second from outside the axis feature, and another stored link repeats the same pair. This identifies a source feature; it does not yield a native face ID or cylinder radius. [Source checks](https://github.com/blussyya/sldprt-research-dump/blob/71fa415b90cc80fe294bf69c5dcd522846d39024/knowledge/evidence/2026-12-17_v0.5-EXP622.md).

For the checked `moPlaneRef_w` variants, read the first plane's feature ID after two short tags and the release-specific unit component. The ID selects a lightweight plane containing both saved axis endpoints within 1 nm in two original and 651 SLDPRT-Net records. The second u32 is not always the feature's saved second. [Matches and counterexamples](https://github.com/blussyya/sldprt-research-dump/blob/444a0e15d8927c67a937a639183fc05c7f73fb4e/knowledge/evidence/2026-12-17_v0.5-EXP626.md).

The second plane follows the first cached pose. Starting at the end of either named plane link, skip 78 bytes at checked codes 5000–8000, 86 at 9000–11000, 94 at 13000–14000, or 98 in the code-16000 witness. Read the origin, normal, flag and optional rotation. The tail after the rotation takes 57 bytes, eight fewer than the face-sketch variant. It ends where the short second-plane class tag starts. Check the second component and ID, then apply the same pose offset to that link. Both pose copies agree with their named lightweight planes, and the normalized first-normal × second-normal gives the saved signed axis in all 653 cases. [Both plane links](https://github.com/blussyya/sldprt-research-dump/blob/8f266adf2d7ffc6817107db7d8a51f2ff024cea3/knowledge/evidence/2026-12-17_v0.5-EXP698.md).

In each link's gap before the pose, offset 30 begins a dense run of two or three i32 markers of −12345. A zero u32 and a release u32 follow. The release equals the enclosing axis feature's saved last-change release in all 1,306 metadata blocks. It need not equal the file's save code or either plane's feature creation release. The rest of the metadata is not assigned by this check. [Release-word check](https://github.com/blussyya/sldprt-research-dump/blob/158aac713ea481b0f39ad4b03cf9fbf57504d56d/knowledge/evidence/2026-12-17_v0.5-EXP700.md).

## Curve profile and wire contacts

Ten literal curve profile references name a feature ID in KeyWords. Their adjacent time-shaped words are older than the corresponding saved node times; do not require equality. In five wire-contact declarations, selector 1 leads to the child at byte 40 and selector 2 at byte 62, measured after the declaration. [EXP-474](https://github.com/blussyya/sldprt-research-dump/blob/1289e0d4307d0c22830dc5d388738e404520d93f/knowledge/evidence/2026-12-17_v0.5-EXP474.md) lists the checked layouts. They do not assign the full sweep or loft record.

A code-16000 loft in `4803f393` stores 16 synchronization rows. Their links form two closed eight-entry cycles, and the f64 at body byte 175 advances by one within each cycle. The two ordinal words at byte 191 are not raw sketch segment IDs. See [EXP-476](https://github.com/blussyya/sldprt-research-dump/blob/50f2ac069f8c2c447b5fea098716cd9adbf47dbb/knowledge/evidence/2026-12-17_v0.5-EXP476.md) for the row widths and profile checks.

A network blend in `d0d61cde` repeats one profile reference thirteen times after its literal record. Its selector takes 1 or 2 and reappears at two later offsets. The variable gaps between prefixes are not known record widths. [EXP-478](https://github.com/blussyya/sldprt-research-dump/blob/1c50830c2db22a699bdf15936927c9fe3a4f4796/knowledge/evidence/2026-12-17_v0.5-EXP478.md) gives the checked offsets.

## Counted naming lists

In five checked parts, a u16 count can precede 20-byte naming rows in ResolvedFeatures. Each row has two short tags and three u32s at offsets 8, 12 and 16. Compare that three-word tuple across archives rather than comparing the short tags. Config-N and VisualStates contain the same nonempty tuple multiset for 84 lists. Some lists are only partly duplicated, and both can use a different order. The final word is not a verified native face or edge ID. In 100 checked lists, the middle word matches the stored feature-node timestamp in whole Unix seconds. Adjacent features can share that second. [EXP-469](https://github.com/blussyya/sldprt-research-dump/blob/6fbb64fb7cc69d702ad53df5ff37008ad3698db4/knowledge/evidence/2026-12-17_v0.5-EXP469.md) gives the comparison. [EXP-465](https://github.com/blussyya/sldprt-research-dump/blob/2de7de511b4592bb468624c5d99e30eb9fccd6f7/knowledge/evidence/2026-12-17_v0.5-EXP465.md) gives the layout and [EXP-466](https://github.com/blussyya/sldprt-research-dump/blob/2de7de511b4592bb468624c5d99e30eb9fccd6f7/knowledge/evidence/2026-12-17_v0.5-EXP466.md) gives the updated ranges.

## Embedded databases

[EXP-172][exp172] found UnQLite hash databases in `Contents/PMISemanticDataDB`,
`Contents/3DExperienceExchange2` and `Contents/3DExperienceExchange_ConfigHeader`.
Check the UnQLite signature before reading one. Parse each value as a MessagePack map.
The similarly named `3DXExperienceExchange` has an extra X. Its five examples are
[ZIP archives][exp176], each with one deflated 3DXML member.

For a `moRefPlane_c` map, `transform.elems[6:9]` gives the plane normal and `[9:12]` a point on
the plane. These slices count from zero and exclude the upper bound. In a PMI record,
`cadText` can link `dimItems[0].value` to a dimension in KeyWords. The index displays some
lengths in millimetres and others in inches. Some values don't match either scale.

Don't use `TOC.model.configid` to select the active configuration. Both multi-partition
examples in the database sample contradict the [header test](3-parasolid-body.md#which-body-is-the-part).

## VisualStates keys

A nonempty key table occupies the end of `VisualStates`. In `VisualStates__ZLB`, read
the joined output of the compressed chunks. The count and the values are little-endian.

```
u32  number of entries
repeat:
  ff fe ff, u8 character count, UTF-16LE key
  u16 value
```

The key has 36 characters in GUID form or 43 with the prefix `COPIED-`. Keep the prefix.
To locate the table, try four bytes before the first such string. Walk the declared
number of entries in strictly increasing, case-sensitive order. Require the last value
to end at the stream boundary. Trailing zeros alone don't establish an empty table.

[EXP-177][exp177] checked the layout against ResolvedFeatures strings. Some keys
[identify native faces or bodies](3-parasolid-body.md#internal-names). The u16 can
repeat across different faces. Its meaning remains open.

### Visual-state names at the start of the stream

`visStateKeyData_c` starts after the save code and an unknown u32.
The counted records have three u32s: an increasing key, a name ID and 1.
Read the name dictionary immediately after them. Each entry has a u32
ID, a Unicode CString and two u32s. Codes 8000 and later add a third u32.
The first word after the name usually matches a configuration ID, but
five original rows differ. The second word of every checked key has a
dictionary entry. This table is separate from the GUID keys at the end.

[EXP-368](https://github.com/blussyya/sldprt-research-dump/blob/b9667646f4004ca07a88aae4030ac9b916e730c2/knowledge/evidence/2026-12-17_v0.5-EXP368.md) gives version widths
and the class after the dictionary.

### Root component

After the first component declaration comes a literal `moUnitComponent_c`.
Its body begins with 35 zero bytes. The first property attribute starts
at a save-code-dependent offset after the unit declaration. It holds a u32 1
and then `moVisualProperties_c` or a null u16 at code 4400.
[EXP-370](https://github.com/blussyya/sldprt-research-dump/blob/d744e44f1f97998526867b51463791b443bc5465/knowledge/evidence/2026-12-17_v0.5-EXP370.md) gives the offsets
and which roots reach the next display-state attribute.

[EXP-371](https://github.com/blussyya/sldprt-research-dump/blob/d744e44f1f97998526867b51463791b443bc5465/knowledge/evidence/2026-12-17_v0.5-EXP371.md) follows the appearance
tail after the last earlier CString. Through code 18000 the tested tails have
fixed widths and fixed empty CString offsets. Code 19000 has a variable
sequence of strings from byte 248. The words between strings are still open.

After `visStateVisualStateAttribute_c`, the checked roots have one counted
row with three u32s and a u32 zero. The last two row values are 6 and 1.
The first matches a name in most streams, but seven original roots disagree.
[EXP-374](https://github.com/blussyya/sldprt-research-dump/blob/eae4b1020e29a2f8dd4b48aa76da0bf8e5fe7cc9/knowledge/evidence/2026-12-17_v0.5-EXP374.md) does not assign a
general name-ID meaning to that word.

The [display-state component checks](https://github.com/blussyya/sldprt-research-dump/blob/a87387ab22a6f02521151ff6433520e81c62cf61/knowledge/evidence/2026-12-17_v0.5-EXP546.md) find a versioned component body after five u32 words of 1, 1, 6, 1, 0 and a `moCompFeature_c` tag. Later records can reuse a short tag with the same inner body shape. Two u32 words follow the body before 1, 1, 2. The first matches a known file-wide feature ID on 9,680 of 10,629 checked reused rows. The second is not a universal creation time. These links do not resolve a unique configuration or the remaining appearance data.

### Face-reference wrappers

Checked `moCompFace_c` and `moCompSolidBody_c` records in `VisualStates` contain a unit component of release-specific width, then a literal `moFaceRef_c` prefix. The face wrapper adds one zero byte before that prefix; the solid-body wrapper omits it. In these streams the unit class is usually the short tag 0x8005, after an earlier literal `moUnitComponent_c`. One code-4400 solid-body wrapper declares the class inline. This identifies the wrapper and reference prefix, not the nested topology names. [Cross-version checks](https://github.com/blussyya/sldprt-research-dump/blob/a98ce278d31117ed692827cd08af9b68c86b9cd7/knowledge/evidence/2026-12-17_v0.5-EXP614.md).

A literal `moFR_c` followed by `moExtObject_c` carries two Unicode string handles. A later configuration CString can be checked against the same file's CMgrHdr2. Twelve bytes after that string, a u32 feature ID and saved second match independently named topology references in 32 original and 422 SLDPRT-Net records. Stop before the next literal class so its reference cannot count as the current document. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/75b89ef81d58165223641b997b20078ff7fb78b2/knowledge/evidence/2026-12-17_v0.5-EXP618.md).

## Animation archives

The [animation layout](https://github.com/blussyya/sldprt-research-dump/blob/d004a9858d098337ffcb8da15b6610efbd4e1c3a/knowledge/evidence/2026-12-17_v0.5-EXP542.md) starts with its own release code, a `moAnimationManager_c` declaration and a `moAnimKeyData_c` record. Read the first Unicode study name and the optional GUID-shaped and empty CStrings. Common type-6 streams end with a copy of that name. Type 2 has shorter forms. The release word can differ from the file save code; it does not select a universal payload width. The checked 1,376 complete bounds leave some flags and nested objects uninterpreted.

In [the nested viewpoint records](https://github.com/blussyya/sldprt-research-dump/blob/6d2b706328dea22d3db4e357ba0a2aa374b7eba9/knowledge/evidence/2026-12-17_v0.5-EXP544.md), nine little-endian f64s at attribute payload +20 form a proper rotation. One original animation contains a base pose and 13 repeated keys with f64 times twelve bytes before each reused class tag. The three f64 values at payload +100 follow the translation of an independently checked fixed-pivot rotation in that sample. These are view transforms, not part geometry. Other animation settings remain unassigned.

## Preview images

`Preview` starts with a little-endian u32 size that excludes the size word itself.
A 40-byte bitmap header and a 256-entry palette precede the RLE8 runs at byte 1068.
`PreviewPNG` starts with the PNG signature. Read its dimensions separately. This also
applies to configuration previews ([EXP-171][exp171]).

## What isn't read

Earlier this said the feature tree and History were unread in every version. That missed
the [named nodes](#named-nodes) and the [save list](6-version-history.md). A complete
[feature tree](../research/open-questions.md#feature-tree) still needs the unnamed records and
their links. Parts of Config-N, Header, CMgr and Definition also remain open.

[modern.js]: https://github.com/blussyya/solidworks-converters/blob/main/src/container/modern.js
[ole.js]: https://github.com/blussyya/solidworks-converters/blob/main/src/container/ole.js
[exp057]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-21_independent-verification-EXP057.md
[exp084]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-27_v0.5-EXP084.md
[exp085]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-28_v0.5-EXP085.md
[exp112]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-09_v0.5-EXP112.md
[exp095]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-05_v0.5-EXP095.md
[exp097]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-06_v0.5-EXP097.md
[exp170]: https://github.com/blussyya/sldprt-research-dump/blob/e754449a6a5467b78f4151343e9f2996b0342aef/knowledge/evidence/2026-12-17_v0.5-EXP170.md
[exp171]: https://github.com/blussyya/sldprt-research-dump/blob/e754449a6a5467b78f4151343e9f2996b0342aef/knowledge/evidence/2026-12-17_v0.5-EXP171.md
[exp172]: https://github.com/blussyya/sldprt-research-dump/blob/e754449a6a5467b78f4151343e9f2996b0342aef/knowledge/evidence/2026-12-17_v0.5-EXP172.md
[exp173]: https://github.com/blussyya/sldprt-research-dump/blob/e216774d42c3ef3676a46c988e0b0afdecbfac29/knowledge/evidence/2026-12-17_v0.5-EXP173.md
[exp175]: https://github.com/blussyya/sldprt-research-dump/blob/7edba59fd7e331983fecf1d2b0f89cec92adc210/knowledge/evidence/2026-12-17_v0.5-EXP175.md
[exp176]: https://github.com/blussyya/sldprt-research-dump/blob/7edba59fd7e331983fecf1d2b0f89cec92adc210/knowledge/evidence/2026-12-17_v0.5-EXP176.md
[exp177]: https://github.com/blussyya/sldprt-research-dump/blob/4a8d9bdba424615052306457df0711aceeaede22/knowledge/evidence/2026-12-17_v0.5-EXP177.md
[exp179]: https://github.com/blussyya/sldprt-research-dump/blob/868088b6a9a3cc73811f0f611c146e4fdd61dc89/knowledge/evidence/2026-12-17_v0.5-EXP179.md
[exp180]: https://github.com/blussyya/sldprt-research-dump/blob/71499bd0389e54b77f939a288d19ff865bdf5fc0/knowledge/evidence/2026-12-17_v0.5-EXP180.md
[exp181]: https://github.com/blussyya/sldprt-research-dump/blob/e903ff9e17319846181d5aee0f56fccca802a430/knowledge/evidence/2026-12-17_v0.5-EXP181.md
[exp182]: https://github.com/blussyya/sldprt-research-dump/blob/76ad185d79ff2514bfd1a131b4923e23be3f1317/knowledge/evidence/2026-12-17_v0.5-EXP182.md
[exp183]: https://github.com/blussyya/sldprt-research-dump/blob/c4622285581a539b70093457caf7f3c8b80ba5e8/knowledge/evidence/2026-12-17_v0.5-EXP183.md
[exp184]: https://github.com/blussyya/sldprt-research-dump/blob/c4622285581a539b70093457caf7f3c8b80ba5e8/knowledge/evidence/2026-12-17_v0.5-EXP184.md
[exp185]: https://github.com/blussyya/sldprt-research-dump/blob/c4622285581a539b70093457caf7f3c8b80ba5e8/knowledge/evidence/2026-12-17_v0.5-EXP185.md
