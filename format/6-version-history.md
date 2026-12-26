# 6. Which SolidWorks saved the file

Every part records which SolidWorks releases saved it, and when each of those releases was built.
That's enough to say "last saved in SolidWorks 2024, created in 2019" without SolidWorks.

## The last-saved version: a stream name

The container has a stream (modern) or an empty storage (OLE2) named `_MO_VERSION_<n>`. In a
modern file it's a path prefix, as in `_MO_VERSION_17000/History`; in an OLE2 file it's a
directory entry of its own (type 1, a storage, not a stream). `<n>` is the release code of the
last save.

## Release codes

[SolidWorks' API help (`VersionHistory`)](https://help.solidworks.com/2026/English/api/sldworksapi/SOLIDWORKS.Interop.sldworks~SOLIDWORKS.Interop.sldworks.IModelDoc2~VersionHistory.html) lists these release codes:

| code | release | | code | release |
|---|---|---|---|---|
| 44 | SolidWorks 95 | | 3800 | 2008 |
| 243 | 96 | | 4100 | 2009 |
| 483 | 97 | | 4400 | 2010 |
| 629 | 97 Plus | | 4700 | 2011 |
| 822 | 98 | | 5000 | 2012 |
| 1008 | 98 Plus | | 6000 | 2013 |
| 1137 | 99 | | … | +1000 a year |
| 1500 | 2000 | | 15000 | 2022 |
| 1750 | 2001 | | 16000 | 2023 |
| 1950 | 2001 Plus | | 17000 | 2024 |
| 2200 | 2003 | | 18000 | 2025 |
| 2500 | 2004 | | 19000 | 2026 |
| 2800 | 2005 | | | |
| 3100 | 2006 | | | |
| 3400 | 2007 | | | |

For the listed releases from 2013 through 2026, release = 2007 + code / 1000.
Correction, 2026-12-26: the earlier table called plate4's 629 "SolidWorks 95+".
The API identifies 629 as SolidWorks 97 Plus; 627 is not listed. Keep its raw
code rather than assigning an exact release. The official release names do not
establish reader coverage for every listed code.

## The History stream

`History` (modern: `_MO_VERSION_<n>/History`; OLE2: a stream at the root) is an
`moVersionHistory_c` object, little-endian:

```
class header        ffff, u16 1, u16 18, "moVersionHistory_c"
u32 count
count × save:
  u32                 (0 on the creating save; 3 on C23's upgrade save — meaning open)
  u16
  u32 time            unix seconds: the template's creation, not the part's
  string              comment, empty in every file seen
  u32 version         the release code
  moDateCodeHistory_c full class header the first time, a u16 class reference (top bit set,
                      e.g. 0x8003) after that
  u32 k               number of date codes
  k × u32             low 24 bits: build date YYYYDDD; top byte 1 on the release that
                      created the file, 0 on one that only re-saved it
optional trailer    22 bytes after the last counted save
```

Correction, 2026-12-17: the old trailer description (`u32 0, i32 -1, 14 zero bytes`) only fits
120 files. [EXP-169](https://github.com/blussyya/sldprt-research-dump/blob/68dbc6bafe2016f5b04f8008089d3d0af7068e41/knowledge/evidence/2026-12-17_v0.5-EXP169.md) found 96 more with nonzero bytes in the last 14. The second word
also differs in `7192bb05`. In plate4 the last save ends at the stream boundary. Read the
counted records first and keep the remaining bytes. Their meaning is unknown.

In the separate [1,000-part audit](https://github.com/blussyya/sldprt-research-dump/blob/b42c967c30a5e1cfa3dea2ec201fca856530abb6/knowledge/evidence/2026-12-17_v0.5-EXP448.md), seven of the 22-byte History trailers start with u32 3. The other 994 start with u32 0. Treat the first word as data, not as a requirement for reading the counted saves.

Two older layouts:

- **Strings.** From 2001 on a string is `ff fe ff`, a u8 count and that many UTF-16 units.
  SW2000-s01 (1500) has the older form: a u8 count and that many 8-bit characters.
- **Date codes per save.** k is 1 everywhere except plate4's second save (629), where it is 2:
  1997/203 and 1997/205. Its first save (627) has one, 1997/201. The reader reports the last.

The build dates check the codes against the calendar: 12000 built 2019/304 (SW2019 SP5), 15000
built 2022/009 (SW2022 SP1), 17000 built 2024/157 (SW2024).

## The Biography stream

`Biography` is save history too, not feature history. It records the environment each save ran
in, and nothing decoded in it names a feature or an operation. An earlier guess that the 2011
feature log moved into `Biography` in modern files is unsupported ([EXP-088][exp088]).

It is an MFC `moBiography_c` object followed by a `u32` record count. Each record is:

```
9 × u32
CString, u16
2 snapshots, each:
  3 × u32
  6 × (CString, 3 × u32)
```

A sequential reader, with no forward scanning, takes all 216 Biography streams in the dump's 222
local part files: 3,519 records, each stream ending exactly at its boundary. Six files have no
Biography stream. A second reader, written without the first parser, reproduced the boundaries on
six files (C22, C23, C24, head_back before and after its re-save, and the gear) and rejected
truncations, bad class and count fields, and bad string lengths.

What is named:

- The first two words of a record match the release code and build-date code of the
  [History](#the-history-stream) stream, in the five files checked (C22, C23, C24, head_back and
  the gear). C23 keeps C22's first two records byte for byte and adds one.
- The first two words of a snapshot form a plausible Windows FILETIME. In five checked files, one
  snapshot's whole seconds equal the first `ModelStamps` word.

[EXP-2655](https://github.com/blussyya/sldprt-research-dump/blob/c2b85980a2a91728a59b28795166f6f4a2fdf8f4/knowledge/evidence/scripts/EXP2655/EXP2655.md)
checks 13 user-authored cube controls. All 27 Biography release/build pairs match an independently
read History row, and every one of the 14 History rows has a Biography witness. In every file,
the first record's second snapshot, read as low-word-first FILETIME and reduced to whole Unix
seconds, equals a History time and a typed Header2 Created stamp. Twelve of the 13 second
records' first snapshots match a Created stamp too. Original controlled C01 does not.
The second record's second snapshot matches a Created stamp only in SW2011 C10. C23's third
record matches the upgrade release/build pair, but neither snapshot matches a History or log
second. Reversed and adjacent shifted clock pairs have no exact matches. Three of these
controls, including both counterexamples, passed an independent reader's check.

These are time-equality witnesses, not one-to-one save-event records. A History second can be
from the template; an exact log second may also belong to several stamps. Most remaining words
have no verified name. Nothing decoded in Biography says whether a file was saved by an API
call, a batch job or an interactive session. The new check did not rerun the ModelStamps
comparison or inspect environment strings.

[EXP-2656](https://github.com/blussyya/sldprt-research-dump/blob/209fb161fa2b4393354a6181111e587b54597af3/knowledge/evidence/scripts/EXP2656/EXP2656.md)
compares the same controls with the typed `docProps/core.xml` times. Nine modern files have
that stream; the four SW2011 files do not. The final Biography snapshot's whole second
equals XML modified in eight of nine modern files, including C23's third record. SW2022 C01
is one second later. None of the 38 compared snapshots is equal to XML modified at the full
100 ns FILETIME resolution. Original controlled C10 also has one created-second match, at
its second record's first snapshot. No reversed or adjacent shifted word pair matches either
XML time. The final snapshot often corresponds to the stored document modified second;
it is not a universal copy of that timestamp or proof of a particular save event.

## Standard document application properties

On the nine code-15000 cube controls, `docProps/app.xml` is byte-identical and names SOLIDWORKS with `AppVersion` set to `23.0000`. The 2022 executable revision major is 30; this field does not give that revision number. Its own version-number scheme is unknown. Do not substitute it for the saved-release code.

The four code-4700 OLE cubes have both standard SummaryInformation and DocumentSummaryInformation property sets, but none has PIDSI_APPNAME (property ID `0x12`) or GKPIDDSI_VERSION (`0x17`) in the corresponding FMTID section. [EXP-2657](https://github.com/blussyya/sldprt-research-dump/blob/c40ecf69224ed67b8296d02225c561a22e00e282/knowledge/evidence/scripts/EXP2657/EXP2657.md) records the namespace and property-table checks on these 13 controls; other releases remain unchecked.

## Per-feature times

Modern files keep a time per feature in the feature tree, not in Biography ([EXP-111][exp111]):

| record | where | encoding |
|---|---|---|
| node time | last 8 bytes of every feature node's 54-byte tail (tail offsets 46 to 53) | Windows FILETIME, high u32 first, 100 ns steps |
| History stamp | each `moHistoryFeatItemData_c` in the History folder holds a `moCompFeature_c`: u32 feature id, then u32 time | unix seconds, native SW2022 files only |

- The node time is when the feature was last written. In the 25 SolidWorks 2011 controls, its whole
  second equals the old Config-0 log's time for 39 of 39 non-sketch features (EXP-081 decoded that
  log). A blind check put 142 of 143 user features inside the file's own save window, from its
  ModelStamps time to its last Biography save. No other offset, word order or epoch comes close (0
  to 2 of 143).
- Template items in native SolidWorks 2022 files (default planes, origin, folders) carry one fixed
  time from the document template, before the file existed. A material node and some all-zero
  folder tails are the other exceptions.
- The History stamp is never later than the node time (0 of 135) and equals its whole second in 85.
  Whether it is the creation time or a first touch isn't settled. For sketches, the original check
  and the blind one disagree on whether the node time matches the old log's Created or Modified
  time, so that case is open.

The converter doesn't read either yet.

## Verified on

Every part in the corpus, 0 parse errors, saves from 1997 to 2024:

| file | saves (code, build year/day) |
|---|---|
| plate4.sldprt | 627 1997/201, 629 1997/205 |
| SW2000-s01.SLDPRT | 1500 2000/268 (created) |
| chainwheel.sldprt | 1950 2001/340 (created) |
| C00–C26 SW2011 | 4700 2010/276 (created) |
| USB hub case TOP/BOTTOM | 13000 2020/196 |
| Dekor | 14000 2020/273 |
| C23 (2011 → 2022) | 4700 2010/276 (created), 15000 2022/009 |
| cube, Helical Bevel Gear, C00–C24 SW2022 | 15000 2022/009 (created) |
| Pocket Wheel | 16000 2023/096 (created) |
| distributor main boss rev a | 17000 2024/078 (created) |
| PTC GE8080-8 | 12000 2019/304 (created), 14000 2021/301, 17000 2024/157 |
| re-exports of plate4, C00, C01 and holefillets | the original saves, then 19000 2026/138 |
| plate4 saved as 2025 | 627, 629, then 19000 2026/138 and 18000 2026/138, 24 s apart |

The re-exports came from the community: the same parts opened and saved again in SolidWorks 2026.
plate4's History goes straight from its two 1997 saves to 2026, and its body is unchanged: the same
24 vertices and the same volume ([EXP-085][exp085]).

One more plate4 was saved in 2026 and then saved as SolidWorks 2025. History keeps both saves
and puts 2025 last, so the last row is the release that wrote the file, not the newest one that
had it open. Its DisplayLists version is 18000, the 2025 one.

The same reader, run on 136 public parts from GitHub ([EXP-084][exp084]), reads every one and
gives one or more files for each of these releases. That audit had no parts saved in 2008, 2009
or 2012. The later [EXP-447 counts](https://github.com/blussyya/sldprt-research-dump/blob/2344796763fa0d5e908330368c1706ade5d49102/knowledge/evidence/scripts/EXP447/counts.json)
include 10 at code 3800, 6 at 4100 and 119 at 5000. These are sample counts, not a
claim that every file saved in those releases converts.

| release | code | files |
|---|---|---|
| 2007 | 3400 | 1 |
| 2010, 2011 | 4400, 4700 | 2 each |
| 2013, 2014, 2015 | 6000, 7000, 8000 | 3, 2, 2 |
| 2016, 2017, 2018 | 9000, 10000, 11000 | 4, 7, 7 |
| 2019, 2020, 2021 | 12000, 13000, 14000 | 15, 9, 5 |
| 2022, 2023, 2024 | 15000, 16000, 17000 | 24, 14, 16 |
| 2025, 2026 | 18000, 19000 | 15, 8 |

The reader is `src/container/history.js` in
[solidworks-converters](https://github.com/blussyya/solidworks-converters); `sldprt info` prints
"saved in" and "created in". Evidence: [EXP-083][dump].

[dump]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-27_v0.5-EXP083.md
[exp084]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-27_v0.5-EXP084.md
[exp085]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-28_v0.5-EXP085.md
[exp088]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-05_v0.5-EXP088.md
[exp111]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-09_v0.5-EXP111.md
