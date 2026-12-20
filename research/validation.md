# Validation

What each finding is checked against, and the current numbers. Unless a row links to an
experiment, the [solidworks-converters][code] test suite re-checks it on every run against the
research corpus (see its [test/README.md][tests]).

## The corpus

| set | files | why it's useful |
|---|---|---|
| `test files new/SW2022` | 24 | Built for this project, one feature per model, with sizes picked before building. Each comes with `model.SLDPRT`, `model.step`, `model.STL`, `model.x_t` and `model.x_b`, and the build log records the face count and SolidWorks' own surface type for every face. |
| `test files new/SW2011` | 25 | The same models built in SolidWorks 2011 (legacy container), with matching geometry. |
| `test files original` | 24 | Real parts (a gear, a sprocket, enclosures, an ornamental panel, an imported STEP body), the first controlled cubes C00–C12, and three parts older than 2011 (one of them empty). |

That's 73 SLDPRT files. The corpus lives in the [research dump][dump].

## Byte maps

[EXP-169](https://github.com/blussyya/sldprt-research-dump/blob/68dbc6bafe2016f5b04f8008089d3d0af7068e41/knowledge/evidence/2026-12-17_v0.5-EXP169.md) checked 217 distinct part files across 20 saved document codes. The
physical ranges cover every byte without overlap. This includes free sectors and unknown gaps.
The maps distinguish those ranges from the field spans inside an expanded native section.

The reader followed all 257 [delta histories](../format/3-parasolid-body.md#delta-histories).
Every non-null pointer resolved after each change. Plain bodies detached from a partition can
still have `next` and `previous` targets outside their section.

Of the 19 inputs without readable display faces, 15 had faces in LocalBodies alone. Two had
faces in a primary partition alone. The other two were the master sketch and SW2000-s01.
These counts test where a reader can find faces. They don't measure export accuracy.

On the same inputs, the [name check](https://github.com/blussyya/sldprt-research-dump/blob/e754449a6a5467b78f4151343e9f2996b0342aef/knowledge/evidence/2026-12-17_v0.5-EXP170.md) recovered all
7,109 distinct nonnegative feature ID and name pairs from the index. A shifted ID read
matched none. The [preview check](https://github.com/blussyya/sldprt-research-dump/blob/e754449a6a5467b78f4151343e9f2996b0342aef/knowledge/evidence/2026-12-17_v0.5-EXP171.md) consumed every bitmap row and PNG
chunk. The [database check](https://github.com/blussyya/sldprt-research-dump/blob/e754449a6a5467b78f4151343e9f2996b0342aef/knowledge/evidence/2026-12-17_v0.5-EXP172.md) followed every hash bucket and checked
each value boundary. [EXP-173](https://github.com/blussyya/sldprt-research-dump/blob/e216774d42c3ef3676a46c988e0b0afdecbfac29/knowledge/evidence/2026-12-17_v0.5-EXP173.md)
located the [default planes](../format/1-container.md#default-planes) in 260 archives.
The [lightweight records](../format/1-container.md#lightweight-plane-and-axis-records)
agree with the default planes on all 759 comparable matrices.

The [file atlas](https://github.com/blussyya/sldprt-research-dump/blob/c4622285581a539b70093457caf7f3c8b80ba5e8/knowledge/evidence/scripts/EXP186/atlas.json.xz) gives the offsets in
each part and in its expanded sections. The [ledger](https://github.com/blussyya/sldprt-research-dump/blob/c4622285581a539b70093457caf7f3c8b80ba5e8/knowledge/evidence/scripts/EXP186/ledger.json.xz)
lists ranges in the extracted streams. [EXP-186](https://github.com/blussyya/sldprt-research-dump/blob/c4622285581a539b70093457caf7f3c8b80ba5e8/knowledge/evidence/2026-12-17_v0.5-EXP186.md)
shows how to look up one file by SHA-256. The [totals](https://github.com/blussyya/sldprt-research-dump/blob/c4622285581a539b70093457caf7f3c8b80ba5e8/knowledge/evidence/scripts/EXP186/counts.json)
leave 43,349,500 of 178,721,829 extracted bytes outside the selected records. Every
sampled save code has gaps. Even a labelled record can have unknown fields.

[EXP-194](https://github.com/blussyya/sldprt-research-dump/blob/0c2b763b86991903e8b0c8af78673cd659cbecbf/knowledge/evidence/2026-12-17_v0.5-EXP194.md)
adds the tested display prefixes, manager rows and sketch ranges without changing the
physical map. Apply its offset delta after EXP-186. It leaves 40,822,323 extracted bytes
and 1,753,967 expanded bytes outside the selected records. Those layers count different
representations of the data; do not add their totals.

Apply [EXP-200](https://github.com/blussyya/sldprt-research-dump/blob/3926cf20afcb6e08d07f21c35728523187be4bf3/knowledge/evidence/2026-12-17_v0.5-EXP200.md)
after EXP-194. It adds the named parameter, ellipse and appearance ranges and splits
the external-object body fields. The newer totals are 40,019,976 bytes outside the
selected extracted spans and 1,736,960 bytes outside the selected expanded spans.
An appearance boundary crossed a separate plane in one file; the script drops it.

[EXP-205](https://github.com/blussyya/sldprt-research-dump/blob/41025bbe7b2111c0cf84ffd11402d0c48462e6de/knowledge/evidence/2026-12-17_v0.5-EXP205.md)
splits the earlier feature-tail spans into typed fields and unknown bytes.
It adds 375 bytes that were outside the older extracted maps. The latest
outside totals are 40,019,601 extracted bytes and 1,736,960 expanded bytes.

[EXP-209](https://github.com/blussyya/sldprt-research-dump/blob/59245a50042c37d24ac5e12df14ae82d7fb27e1a/knowledge/evidence/2026-12-17_v0.5-EXP209.md) added 489,477 bytes in configuration unit tables and CAMWorks headers to selected extracted ranges. Of those, 263,797 bytes are still unknown fields within bounded unit records. The 217-file ledger now leaves 39,530,124 extracted bytes and 1,736,960 expanded bytes outside selected ranges.

[EXP-212](https://github.com/blussyya/sldprt-research-dump/blob/84d8132b5508d46b67d79c340f493df6578c122f/knowledge/evidence/2026-12-17_v0.5-EXP212.md) assigned 2,353,767 additional extracted bytes to header logs, Definition fields and exact transform copies. The original ledger leaves 37,176,357 extracted bytes and 1,736,960 expanded bytes outside selected ranges. Those numbers exclude unknown fields already inside bounded intervals.

[EXP-213](https://github.com/blussyya/sldprt-research-dump/blob/02ecaa07dfab8e70306a7046774e8853a62c403a/knowledge/evidence/2026-12-17_v0.5-EXP213.md) checked 2,379 ordered sketch chains against saved endpoint slots. The members use each segment's first u32 (the P number), not its second u32 ID. Closure alone does not certify that the contour is suitable for a feature.

[EXP-215](https://github.com/blussyya/sldprt-research-dump/blob/286e04cadc2a8d8ce3815d6a60340066ef62b0e2/knowledge/evidence/2026-12-17_v0.5-EXP215.md) assigned a further 166,460 extracted bytes to sketch chains and dimensions. The original set has 37,009,897 extracted bytes and 1,736,960 expanded bytes outside selected ranges. The largest remaining extracted group is `Config-N-ResolvedFeatures`, with 18,035,052 bytes.

[EXP-217](https://github.com/blussyya/sldprt-research-dump/blob/b195661859d930a151190bcc2a6b3d256598beb9/knowledge/evidence/2026-12-17_v0.5-EXP217.md) assigned 916,402 additional extracted bytes to counted sketch lists. The original set has 36,093,495 extracted bytes and 1,736,960 expanded bytes outside selected ranges. The `Config-N-ResolvedFeatures` group accounts for 17,118,650 of the extracted bytes still outside selected ranges.

[EXP-220](https://github.com/blussyya/sldprt-research-dump/blob/d4aa35b1b24b0004df1557e08543cc5807250c86/knowledge/evidence/2026-12-17_v0.5-EXP220.md) assigned 11,554 newly selected spline-tail bytes and refined 32,290 bytes already inside external objects. The atlas leaves 36,081,941 extracted bytes and 1,736,960 expanded bytes outside the selected ranges.

[EXP-223](https://github.com/blussyya/sldprt-research-dump/blob/66ecf33eb3ca4ef68c92a4589bca7fa0defd22e3/knowledge/evidence/2026-12-17_v0.5-EXP223.md) assigned 300,536 previously open extracted bytes to embedded headers and equation strings. The original set leaves 35,781,405 extracted bytes and 1,736,960 expanded bytes outside selected ranges, including 4,708,726 extracted bytes in `Config-N`.

[EXP-227](https://github.com/blussyya/sldprt-research-dump/blob/caadaebb1771e1f3ad02f1053898261acfc93012/knowledge/evidence/2026-12-17_v0.5-EXP227.md)
assigned 159,257 more extracted bytes to embedded sketch arrays and
plane placements. The original set has 35,622,148 extracted bytes
and 1,736,960 expanded bytes outside the selected ranges.

[EXP-229](https://github.com/blussyya/sldprt-research-dump/blob/4b172c709581d32ada55bcad1558a1e6ea8cc32b/knowledge/evidence/2026-12-17_v0.5-EXP229.md)
added 100,522 extracted bytes in repeated plane records and
component tags. The original set has 35,521,626 extracted bytes
and 1,736,960 expanded bytes outside selected ranges. Of the
extracted bytes, 16,906,930 are in Config-N-ResolvedFeatures.

[EXP-233](https://github.com/blussyya/sldprt-research-dump/blob/af1c9a55ad500958736dbf2b3bc9e35f4f815a3a/knowledge/evidence/2026-12-17_v0.5-EXP233.md)
added 3,020 extracted bytes from checked extrusion end specs.
[EXP-235](https://github.com/blussyya/sldprt-research-dump/blob/264def602d58eff5a488cc41d18a57a49e9889d9/knowledge/evidence/2026-12-17_v0.5-EXP235.md)
added 499,270 bytes of standard model views. The original set
leaves 35,019,336 extracted bytes and 1,736,960 expanded bytes
outside selected ranges. Config-N accounts for 4,151,375 of
the extracted bytes.

[EXP-238](https://github.com/blussyya/sldprt-research-dump/blob/ac609d19bedfba0a24ad2f20bfd26023d18872c1/knowledge/evidence/2026-12-17_v0.5-EXP238.md)
added 144,028 extracted bytes from annotation views and display
body property prefixes. The atlas leaves 34,875,308 extracted
bytes and 1,736,960 expanded bytes outside selected ranges.

[EXP-241](https://github.com/blussyya/sldprt-research-dump/blob/5b8d48ab3482882d00cabaa77d3fd3ae474d14bd/knowledge/evidence/2026-12-17_v0.5-EXP241.md)
added 137,818 extracted bytes from bounded display light lists
and matching configuration copies. The original set leaves
34,737,490 extracted bytes and 1,736,960 expanded bytes outside
selected ranges. The lights do not add any mesh faces.

[EXP-244](https://github.com/blussyya/sldprt-research-dump/blob/fac0ff60f463fd8d5f1758d7265fa355af5e0744/knowledge/evidence/2026-12-17_v0.5-EXP244.md)
added 382,544 extracted bytes of display line-font tables and
78,235 expanded bytes of legacy settings. The original set
leaves 34,354,946 extracted bytes and 1,658,725 expanded bytes
outside selected ranges.

The [style check](https://github.com/blussyya/sldprt-research-dump/blob/c4622285581a539b70093457caf7f3c8b80ba5e8/knowledge/evidence/2026-12-17_v0.5-EXP180.md) counted 19,372 fonts and
7,081 unit records. In the [sketch lists](../format/1-container.md#sketch-lists),
all 221 records with an out-of-range endpoint or centre have bit 0 set in the
attribute tail. Skip all flagged segments and preserve their slots. Then all 11,310
inline point handles have an incident match and the centre counts agree at all
12,536 points. A match needn't be unique.

The [physical replay](https://github.com/blussyya/sldprt-research-dump/blob/e903ff9e17319846181d5aee0f56fccca802a430/knowledge/evidence/2026-12-17_v0.5-EXP181.md) matched all 483,909 bytes in the modern
[filler blocks](../format/1-container.md#filler-blocks). Those bytes lie outside the
streams.

[EXP-179](https://github.com/blussyya/sldprt-research-dump/blob/868088b6a9a3cc73811f0f611c146e4fdd61dc89/knowledge/evidence/2026-12-17_v0.5-EXP179.md) matched all 588 ghost body IDs
to configuration rows. Of 93 tables with multiple bodies, 68 differ from XT instance order.

Of 3,189 GUID strings in XT fields, 3,045 have exact matches in both VisualStates and
ResolvedFeatures. Changing the last digit gave no match. The [owner check](https://github.com/blussyya/sldprt-research-dump/blob/4a8d9bdba424615052306457df0711aceeaede22/knowledge/evidence/2026-12-17_v0.5-EXP178.md)
uses only the native sections and the two archives. It doesn't test a tessellation.

[EXP-251](https://github.com/blussyya/sldprt-research-dump/blob/6c0512980fce1e1d27aced1f53b6fe20d8861ab4/knowledge/evidence/2026-12-17_v0.5-EXP251.md)
adds 111,554 extracted bytes in ResolvedFeatures and splits existing display metadata by array.
There are 34,243,392 extracted and 1,658,725 expanded bytes outside selected records.
The ResolvedFeatures gaps account for 16,792,356 of the extracted bytes. These counts leave out
fields whose boundaries are known but whose values are not understood.

[EXP-255](https://github.com/blussyya/sldprt-research-dump/blob/b92591d22a13c55459d808105dc5dd6f4f2dc154/knowledge/evidence/2026-12-17_v0.5-EXP255.md)
adds History items and declared spline lists, with 205,250 more extracted bytes assigned.
There are 34,038,142 extracted bytes outside selected records, of which 16,587,106 are in
ResolvedFeatures. The expanded count is unchanged.

[EXP-258](https://github.com/blussyya/sldprt-research-dump/blob/52bff726893d7700b5d93b34b53a4ada7b86faab/knowledge/evidence/2026-12-17_v0.5-EXP258.md)
adds Origin and displayed-dimension fields, and
[EXP-260](https://github.com/blussyya/sldprt-research-dump/blob/bbb907d038404f207afcb0557133fe87bf60168a/knowledge/evidence/2026-12-17_v0.5-EXP260.md)
adds the counted sketch relation lists. These changes assign 676,712 more extracted bytes in
ResolvedFeatures. There are 33,361,430 extracted bytes outside selected records: 15,910,394
in ResolvedFeatures. The expanded count that remains outside records is 1,658,725.

[EXP-263](https://github.com/blussyya/sldprt-research-dump/blob/b138c69c8dd8ca6dfd618b0c3917d791ea3223d2/knowledge/evidence/2026-12-17_v0.5-EXP263.md)
adds 107,671 extracted bytes in single-entity relation lists and three complete variant lists.
[EXP-267](https://github.com/blussyya/sldprt-research-dump/blob/c49a562fc0fcac65de6f5731c125f5673e873380/knowledge/evidence/2026-12-17_v0.5-EXP267.md)
adds 1,199,737 more in component and topology-reference prefixes and one counted
external-edge list. The original atlas now has 32,054,022 extracted bytes outside located
records, including 14,602,986 in ResolvedFeatures, and 1,658,725 outside located records
at the expanded layer. Some bytes inside located records still have unknown meanings.

[EXP-273](https://github.com/blussyya/sldprt-research-dump/blob/85fc675c98b5d301a71774d8c9208e4b1672fce4/knowledge/evidence/2026-12-17_v0.5-EXP273.md)
adds 758,175 extracted bytes in checked topology naming rows and displayed-dimension
handles. It also assigns 4,512 already located bytes to edge ordinals. The atlas has
31,295,847 extracted bytes outside located ranges, including 13,844,811 in
ResolvedFeatures, and 1,658,725 outside located ranges at the expanded layer.

[EXP-277](https://github.com/blussyya/sldprt-research-dump/blob/0629cd83d67f7cd5a352848f62333f44597b86be/knowledge/evidence/2026-12-17_v0.5-EXP277.md)
adds 76,902 extracted bytes for nested third-party compound-file structures
and bend-line trailer fields. It leaves 31,218,945 extracted and 1,658,725
expanded bytes outside located ranges. Of the extracted bytes, 13,844,471
are in ResolvedFeatures and 946 are the two nested application payloads.

[EXP-282](https://github.com/blussyya/sldprt-research-dump/blob/555c1d333b1c95c7693d28fcb6ce444f85de7cd0/knowledge/evidence/2026-12-17_v0.5-EXP282.md)
adds 148,218 extracted bytes in downstream references and configuration appearances.
[EXP-287](https://github.com/blussyya/sldprt-research-dump/blob/1068848c33a2c791d49b1d0a86a29059e225c5e2/knowledge/evidence/2026-12-17_v0.5-EXP287.md)
adds 78,972 in the document content manager and splits previously located external tails.
[EXP-290](https://github.com/blussyya/sldprt-research-dump/blob/9a43e890e80e1c11cc9afbb5e5134b207558cf77/knowledge/evidence/2026-12-17_v0.5-EXP290.md)
locates the last 56,758 bytes in the original document content manager streams.
[EXP-293](https://github.com/blussyya/sldprt-research-dump/blob/c95b153e48b40b631440515a0ab8011a2b03ae05/knowledge/evidence/2026-12-17_v0.5-EXP293.md)
locates 58,960 bytes in the NSri rows of one feature archive.
[EXP-297](https://github.com/blussyya/sldprt-research-dump/blob/7a5fd0545c40aecf29895256f537e0477f3cc9ce/knowledge/evidence/2026-12-17_v0.5-EXP297.md)
adds 2,542,036 bytes of annotation bitmaps and textual naming trees to DisplayLists.
[EXP-300](https://github.com/blussyya/sldprt-research-dump/blob/aa2133dd47b2c948147cd475563f6e6ef13b2081/knowledge/evidence/2026-12-17_v0.5-EXP300.md)
adds 28,672 bytes in saved display line records.
[EXP-303](https://github.com/blussyya/sldprt-research-dump/blob/26eb260d5a1e75e6d12605abf0e75abcd2e713d2/knowledge/evidence/2026-12-17_v0.5-EXP303.md)
adds 82,711 bytes of component property starts and face wrappers.
[EXP-306](https://github.com/blussyya/sldprt-research-dump/blob/4929a5faa7c3b956f360dc83292d47da1dd0507a/knowledge/evidence/2026-12-17_v0.5-EXP306.md)
adds 468,926 bytes of dimension prefixes and favourite-handle regions.
[EXP-310](https://github.com/blussyya/sldprt-research-dump/blob/74a93f6fe27261d45ee30e5c9739bb9c3fcd68fe/knowledge/evidence/2026-12-17_v0.5-EXP310.md)
adds 35,002 bytes of spline prefixes and splits the earlier located prefixes.
[EXP-316](https://github.com/blussyya/sldprt-research-dump/blob/31b3eb4ca6f727053b20c671865c353ebc4c9285/knowledge/evidence/2026-12-17_v0.5-EXP316.md)
adds 14,612 bytes of display curves, fonts and text and divides
6,888 previously grouped vertex bytes into fields.
[EXP-320](https://github.com/blussyya/sldprt-research-dump/blob/fcb2cbb550aba3a1310d64c4f5ef66cf94c2092f/knowledge/evidence/2026-12-17_v0.5-EXP320.md)
adds 1,377,793 extracted bytes from component appearances and
copied feature links, and refines 40,488 earlier grouped bytes.
[EXP-323](https://github.com/blussyya/sldprt-research-dump/blob/39bb0841b5b8469fbde78c000d492301da10f5a6/knowledge/evidence/2026-12-17_v0.5-EXP323.md)
adds 10,894 bytes of naming-list counts, contexts and ordinals.
[EXP-328](https://github.com/blussyya/sldprt-research-dump/blob/3dcad9a47062a3206b94a2f86031cabf47480b84/knowledge/evidence/2026-12-17_v0.5-EXP328.md)
adds 1,115,300 bytes of copied appearances across four archive
families and refines 315,426 previously grouped bytes.
[EXP-332](https://github.com/blussyya/sldprt-research-dump/blob/62f0acfc05814cd0c1521d080d9821b86aba3deb/knowledge/evidence/2026-12-17_v0.5-EXP332.md)
adds 93,747 bytes of external document fields.
[EXP-334](https://github.com/blussyya/sldprt-research-dump/blob/633936c4b86031f207cb6b6ea88a19f3d7670cef/knowledge/evidence/2026-12-17_v0.5-EXP334.md)
adds another 612,714 bytes of display-dimension prefixes.
There are 24,493,630 extracted bytes outside located ranges,
including 11,727,443 in ResolvedFeatures, 4,111,907 in
DisplayLists and 3,236,693 in Config-N. Another 1,658,725 bytes
remain outside the located expanded ranges.

[EXP-338](https://github.com/blussyya/sldprt-research-dump/blob/35f1bcd5a7b6a897c2a38c7398bcefe1b4497d9a/knowledge/evidence/2026-12-17_v0.5-EXP338.md) adds the dimension tails and nested reference spans. Apply the deltas listed in the [save-code audit](https://github.com/blussyya/sldprt-research-dump/blob/9e76e9a6fc406ce88312796e0f9e7bf3a696c96e/knowledge/evidence/2026-12-17_v0.5-EXP339.md) in order, then apply [EXP-341](https://github.com/blussyya/sldprt-research-dump/blob/d42250e7328cb3cffcac52eae66adc11df0b5369/knowledge/evidence/2026-12-17_v0.5-EXP341.md) for the compressed display ranges. The maps leave 23,998,532 extracted bytes and 263,797 expanded bytes outside assigned ranges. The audit also counts at least 7,952,560 extracted bytes inside ranges already labelled as unknown. All 20 sampled codes still have extracted gaps.

[EXP-345](https://github.com/blussyya/sldprt-research-dump/blob/8e395d9fa3695f9f1897f99edb7009587b2808f3/knowledge/evidence/2026-12-17_v0.5-EXP345.md) leaves 21,859,726 extracted bytes outside assigned ranges after adding longer dimension tails and numbered display points. It does not change the expanded totals.

[EXP-348](https://github.com/blussyya/sldprt-research-dump/blob/0e8ed3a409b2bbb72bfc16a8975983ffb6c7571d/knowledge/evidence/2026-12-17_v0.5-EXP348.md) locates 15,653 further extracted bytes in angular and reference dimension records. It leaves 21,844,073 extracted bytes outside assigned ranges.

[EXP-351](https://github.com/blussyya/sldprt-research-dump/blob/1f52dee694b3c47247a13a4c49812d9b5a69e226/knowledge/evidence/2026-12-17_v0.5-EXP351.md) leaves 21,698,759 extracted bytes outside assigned ranges. Its [reverse angular check](https://github.com/blussyya/sldprt-research-dump/blob/1f52dee694b3c47247a13a4c49812d9b5a69e226/knowledge/evidence/2026-12-17_v0.5-EXP349.md) locates 249 further original and 1,755 held-out frames from the copied value. It does not resolve the short class indices.

[EXP-354](https://github.com/blussyya/sldprt-research-dump/blob/a1375d6d0d75ec2592e567a566defabd76b9c1c1/knowledge/evidence/2026-12-17_v0.5-EXP354.md) locates 12,711 more older sketch bytes and leaves 21,686,048 extracted bytes outside assigned ranges.

The [atlas lookup](https://github.com/blussyya/sldprt-research-dump/blob/961b42c15795ee140c994b9f7856919498ca6f3c/knowledge/evidence/2026-12-17_v0.5-EXP357.md) selects a checked file by SHA-256 and reads a physical, extracted or expanded range. Its snapshot through EXP-356 leaves 21,685,710 extracted bytes and 263,797 expanded bytes outside assigned ranges.

[EXP-360](https://github.com/blussyya/sldprt-research-dump/blob/fe82edf05820a59ad1ca5b93ca3cb0897a0314ad/knowledge/evidence/2026-12-17_v0.5-EXP360.md) locates 63,088 more extracted reference-display bytes. It leaves 21,622,622 extracted bytes and 263,797 expanded bytes outside assigned ranges.

[EXP-363](https://github.com/blussyya/sldprt-research-dump/blob/62e030b72e11f475a70c076a9dcacf0f8f18bb1a/knowledge/evidence/2026-12-17_v0.5-EXP363.md) locates 622,176 more bytes from naming links and their checked topology prefixes. [EXP-365](https://github.com/blussyya/sldprt-research-dump/blob/73dff184bf3858d4568d91b8784076580ea01a47/knowledge/evidence/2026-12-17_v0.5-EXP365.md) adds 139,602 bytes from CMgr conversion tables. The extracted ledger leaves 20,860,844 bytes outside assigned ranges.

[EXP-369](https://github.com/blussyya/sldprt-research-dump/blob/b9667646f4004ca07a88aae4030ac9b916e730c2/knowledge/evidence/2026-12-17_v0.5-EXP369.md) locates the visual-state
key tables and dimension caption. That atlas leaves 20,768,313 extracted
bytes and 259,272 expanded bytes outside located ranges.

[EXP-372](https://github.com/blussyya/sldprt-research-dump/blob/d744e44f1f97998526867b51463791b443bc5465/knowledge/evidence/2026-12-17_v0.5-EXP372.md) locates root-component
and appearance spans in four archive families. The original atlas leaves
20,292,843 extracted and 253,965 expanded bytes outside located ranges.

[EXP-375](https://github.com/blussyya/sldprt-research-dump/blob/eae4b1020e29a2f8dd4b48aa76da0bf8e5fe7cc9/knowledge/evidence/2026-12-17_v0.5-EXP375.md) adds the second
plane placement form and first visual-state rows. The original atlas now
leaves 20,270,299 extracted and 253,805 expanded bytes outside located ranges.

[EXP-378](https://github.com/blussyya/sldprt-research-dump/blob/d6e3854eb8782f8849d7b813e88526b1479f1e1f/knowledge/evidence/2026-12-17_v0.5-EXP378.md) adds the CAMWorks
settings and index spans. The original atlas leaves 19,828,725 extracted
and 253,805 expanded bytes outside located ranges.

The [revision-aware lookup](https://github.com/blussyya/sldprt-research-dump/blob/50415e660ad3eb4ebf761ec7aad4ec9da7c5d2fe/knowledge/evidence/2026-12-17_v0.5-EXP380.md) shows
the evidence behind a range, even when its current label is unknown.
[EXP-383](https://github.com/blussyya/sldprt-research-dump/blob/50415e660ad3eb4ebf761ec7aad4ec9da7c5d2fe/knowledge/evidence/2026-12-17_v0.5-EXP383.md) locates 11,096 more
expanded bytes. [EXP-385](https://github.com/blussyya/sldprt-research-dump/blob/50415e660ad3eb4ebf761ec7aad4ec9da7c5d2fe/knowledge/evidence/2026-12-17_v0.5-EXP385.md) assigns
a meaning to already located direct-display pairs. The atlas leaves
19,828,725 extracted and 242,709 expanded bytes outside located ranges.

The coverage updates through [EXP-391](https://github.com/blussyya/sldprt-research-dump/blob/c0e8aa262cf3004c48c32300c71187d5655ca07a/knowledge/evidence/2026-12-17_v0.5-EXP391.md) leave 19,635,445 extracted bytes and 194,475 expanded bytes outside located ranges. These are gaps in the original atlas, not a count of undecoded meanings. Located ranges can still contain unknown fields.

[EXP-396](https://github.com/blussyya/sldprt-research-dump/blob/68c072abbcd518e19f130e5371e1bc1a8673f7c6/knowledge/evidence/2026-12-17_v0.5-EXP396.md) adds 55,598 extracted bytes in counted sketch-pattern relations and 6,690 expanded bytes in old display appearances. The original atlas still has 19,579,847 extracted bytes and 187,785 expanded bytes outside located ranges.

[EXP-398](https://github.com/blussyya/sldprt-research-dump/blob/a040e9f73d48b2541f07092e6c7cd8c72db32498/knowledge/evidence/2026-12-17_v0.5-EXP398.md) adds 14,014 extracted bytes in further pattern variants. The atlas has 19,565,833 extracted bytes and 187,785 expanded bytes outside located ranges.

[EXP-401](https://github.com/blussyya/sldprt-research-dump/blob/e3765e66fb09fe7e9f86694e984b7382edb40505/knowledge/evidence/2026-12-17_v0.5-EXP401.md) adds 22,932 extracted bytes and distinguishes the placement coordinates from a previously unknown interval. The atlas has 19,542,901 extracted bytes and 187,785 expanded bytes outside located ranges.

[EXP-410](https://github.com/blussyya/sldprt-research-dump/blob/3c77251d2cc9aa4f50fcfa9aa3464c98a0ed809f/knowledge/evidence/2026-12-17_v0.5-EXP410.md) adds 55,279 extracted bytes of sketch lists and external-reference boundaries. The original atlas still has 19,487,622 extracted bytes and 187,785 expanded bytes outside located ranges.

[EXP-418](https://github.com/blussyya/sldprt-research-dump/blob/94ebca0b6a85127bdbe3aac75c396e8ef1b168e9/knowledge/evidence/2026-12-17_v0.5-EXP418.md) adds 3,270 extracted bytes in coincident relation helpers. The original atlas has 19,484,352 extracted bytes and 187,785 expanded bytes outside located ranges.

The [original byte atlas](https://github.com/blussyya/sldprt-research-dump/blob/50f2ac069f8c2c447b5fea098716cd9adbf47dbb/knowledge/evidence/2026-12-17_v0.5-EXP477.md) covers 217 files and 20 save codes. Of 178,721,829 extracted bytes, 19,302,625 are outside located ranges and 9,076,433 have an explicit unknown label. In the expanded layer, 187,785 bytes are outside located ranges and 1,084,637 explicitly unknown. Do not add bytes across layers. These counts exclude the 1,000-part independent sample.

[EXP-487](https://github.com/blussyya/sldprt-research-dump/blob/4f7dcbd511abf295af7534c5f3d89fd7e24490f8/knowledge/evidence/2026-12-17_v0.5-EXP487.md) adds counted sketch regions and their handle fields. The original atlas now leaves 19,223,639 extracted bytes outside located ranges and 9,088,702 explicitly unknown. ResolvedFeatures accounts for 10,546,830 of the extracted bytes outside located ranges. The expanded counts are unchanged.

[EXP-490](https://github.com/blussyya/sldprt-research-dump/blob/b7b0600e417e59ab70843ba20a3997fa832ab0a5/knowledge/evidence/2026-12-17_v0.5-EXP490.md) adds CAMWorks object metadata. The original total outside located extracted ranges is now 19,042,298 bytes. Another 9,096,730 extracted bytes have an explicit unknown label. There is no change to physical or expanded offsets.

The [external-document map through EXP-498](https://github.com/blussyya/sldprt-research-dump/blob/d3af9022d3095274f0e83a25f785773eec394e2c/knowledge/evidence/2026-12-17_v0.5-EXP498.md) leaves 19,020,366 extracted bytes outside located ranges and 9,108,946 with an explicit unknown label. It does not change the physical or expanded offset counts.

The [atlas through the display chart checks](https://github.com/blussyya/sldprt-research-dump/blob/f9ab0d4f71905adf18ffd60fc5190bcadf7eac16/knowledge/evidence/2026-12-17_v0.5-EXP525.md) leaves 18,168,494 extracted bytes and 187,785 expanded bytes outside mapped ranges. It marks 9,824,859 extracted bytes and 74,325 expanded bytes explicitly unknown. ResolvedFeatures accounts for 9,677,823 of the extracted bytes outside located ranges. The three offset spaces are separate representations and cannot be added.

The [component-field atlas](https://github.com/blussyya/sldprt-research-dump/blob/95332867202da4833cfd074cffc948300b24afea/knowledge/evidence/2026-12-17_v0.5-EXP529.md) relabels 159,806 previously unknown extracted bytes. The [extended sketch list atlas](https://github.com/blussyya/sldprt-research-dump/blob/c7d413e92a7595218bac3fa6a122162377bf1552/knowledge/evidence/2026-12-17_v0.5-EXP531.md) then locates 175,914 extracted bytes and marks the former handle-count word unknown. The original corpus has 17,992,580 extracted bytes outside located ranges, including 9,501,909 in ResolvedFeatures, and 9,789,419 explicitly unknown. The separate expanded layer still has 187,785 bytes outside located ranges and 74,325 explicitly unknown.

The [reopened sketch atlas](https://github.com/blussyya/sldprt-research-dump/blob/9dd5c6f0b21257dacb78ef8e47cd9b90a4588a04/knowledge/evidence/2026-12-17_v0.5-EXP536.md) adds 84,469 extracted bytes in counted display frames and type-43 angle lists. It leaves 17,908,111 extracted bytes outside located ranges, including 9,417,440 in ResolvedFeatures, and 9,869,028 explicitly unknown. Expanded offsets are unchanged.

The [inline tolerance atlas](https://github.com/blussyya/sldprt-research-dump/blob/d57c46d2b7f3c3dd98e7862e1e0f4a8cccab3866/knowledge/evidence/2026-12-17_v0.5-EXP539.md) adds 60,677 extracted bytes. The original corpus has 17,847,434 extracted bytes outside located ranges, including 9,356,763 in ResolvedFeatures, and 9,908,001 explicitly unknown. The expanded totals do not change.

The [compressed bounds atlas](https://github.com/blussyya/sldprt-research-dump/blob/c5f67a51fb8fce4d934fabfbdbca02f34e374cd3/knowledge/evidence/2026-12-17_v0.5-EXP541.md) locates 92,404 expanded bytes without changing the extracted map. Of 75,183,326 expanded bytes, 95,381 are outside located ranges and 136,209 explicitly unknown. The increase in explicit unknowns comes from newly located fields whose roles are still open.

The [animation atlas](https://github.com/blussyya/sldprt-research-dump/blob/d004a9858d098337ffcb8da15b6610efbd4e1c3a/knowledge/evidence/2026-12-17_v0.5-EXP543.md) locates 52,980 extracted and 4,036 expanded bytes. It covers all original expanded Animator offsets. All families together still have 17,794,454 extracted bytes and 91,345 expanded bytes outside located ranges, with 9,926,882 extracted bytes and 137,668 expanded bytes explicitly unknown.

The [nested animation atlas](https://github.com/blussyya/sldprt-research-dump/blob/6d2b706328dea22d3db4e357ba0a2aa374b7eba9/knowledge/evidence/2026-12-17_v0.5-EXP545.md) locates the remaining 7,040 original extracted Animator bytes. The separate expanded totals do not change. The original corpus has 17,787,414 extracted bytes outside located ranges and 9,932,074 explicitly unknown.

The [display-state link atlas](https://github.com/blussyya/sldprt-research-dump/blob/a87387ab22a6f02521151ff6433520e81c62cf61/knowledge/evidence/2026-12-17_v0.5-EXP547.md) locates 114,598 extracted and 13,826 expanded bytes. The original atlas leaves 17,672,816 extracted bytes and 77,519 expanded bytes outside located ranges, with 10,005,101 extracted and 146,433 expanded bytes explicitly unknown. Physical and ResolvedFeatures offsets are unchanged.

[EXP-548](https://github.com/blussyya/sldprt-research-dump/blob/b14985f6fc718a4e87c9a60df83f8bac5c536941/knowledge/evidence/2026-12-17_v0.5-EXP548.md) checked 16,001 copies of the saved face ID in
22- and 30-byte direct naming frames; 15,251 of 15,256 also matched
independent native ownership. The 20-byte form's label separates the
native bodies in all 17 checked multi-body parts. [EXP-549](https://github.com/blussyya/sldprt-research-dump/blob/b14985f6fc718a4e87c9a60df83f8bac5c536941/knowledge/evidence/2026-12-17_v0.5-EXP549.md)
locates 633,770 more original extracted bytes. Flags and other fields
remain explicitly unknown.

[EXP-550](https://github.com/blussyya/sldprt-research-dump/blob/d368db5c2f25cd9f36fe7c82a9d4ada2f2281c79/knowledge/evidence/2026-12-17_v0.5-EXP550.md) reads 14,218 dimension style tails across
three sets. A field in either column can differ from its counterpart;
the two rows are not a single repeated constant. [EXP-551](https://github.com/blussyya/sldprt-research-dump/blob/d368db5c2f25cd9f36fe7c82a9d4ada2f2281c79/knowledge/evidence/2026-12-17_v0.5-EXP551.md)
reads 339 cut-list properties and checks all 67 matched editable words
against the saved XML. [EXP-552](https://github.com/blussyya/sldprt-research-dump/blob/d368db5c2f25cd9f36fe7c82a9d4ada2f2281c79/knowledge/evidence/2026-12-17_v0.5-EXP552.md) adds 352,880 original
extracted bytes; unassigned fields keep their own ranges.

[EXP-553](https://github.com/blussyya/sldprt-research-dump/blob/e1a09de20beb3d6005e6cd098cdae2721041fce1/knowledge/evidence/2026-12-17_v0.5-EXP553.md) verifies 10,573 direct trailers against their
saved face IDs and both feature indices. Native edge ownership agrees
with 9,720 of 9,739 comparable face IDs. All 5,562 two-flag bounds
frames have a unit vector; the neighbouring scalar is not the minimum
saved normal dot product in general. [EXP-554](https://github.com/blussyya/sldprt-research-dump/blob/e1a09de20beb3d6005e6cd098cdae2721041fce1/knowledge/evidence/2026-12-17_v0.5-EXP554.md) locates
188,742 more original extracted bytes and narrows 481,440 bytes
previously grouped as display metadata.

[EXP-560](https://github.com/blussyya/sldprt-research-dump/blob/f71e3b2f40051675aac75b4ccda24def47519821/knowledge/evidence/2026-12-17_v0.5-EXP560.md) reads 29 bounded offset-index forms and verifies
two ordered 282-handle joins in the original code-11000 archive. Shifting
one row or sorting the fit-spline list fails the order check. [EXP-561](https://github.com/blussyya/sldprt-research-dump/blob/f71e3b2f40051675aac75b4ccda24def47519821/knowledge/evidence/2026-12-17_v0.5-EXP561.md)
locates 13,020 more original ResolvedFeatures bytes.

[EXP-562](https://github.com/blussyya/sldprt-research-dump/blob/d3a8cfade0e9904700b7b3a8dbead55cd3113977/knowledge/evidence/2026-12-17_v0.5-EXP562.md) checks 271,136 intervals between copied feature
links and three complete naming trees. [EXP-563](https://github.com/blussyya/sldprt-research-dump/blob/d3a8cfade0e9904700b7b3a8dbead55cd3113977/knowledge/evidence/2026-12-17_v0.5-EXP563.md) adds
620,266 original ResolvedFeatures bytes. The read class and context
fields bound the records but do not identify their native faces.

[EXP-564](https://github.com/blussyya/sldprt-research-dump/blob/793054ac5434ec4caaca79ab298f65539c68d3fe/knowledge/evidence/2026-12-17_v0.5-EXP564.md) finds two counted handles in 137,548 named
parameter bodies from three corpora. The stored f64 matches PMI bits for
798 of 2,648 candidate names; reading two bytes early or late matches
none. This checks the scalar location, not the meaning of each handle.

[EXP-566](https://github.com/blussyya/sldprt-research-dump/blob/d108de07be909c9fbe74137d20da5aef3453dd9c/knowledge/evidence/2026-12-17_v0.5-EXP566.md) predicts all 334 checked word-0 line angles
from the footer selector and the two sketch lines, within 2.34×10⁻¹⁴
rad. No shifted slot matches when the shift changes the compared angle.
[EXP-567](https://github.com/blussyya/sldprt-research-dump/blob/d108de07be909c9fbe74137d20da5aef3453dd9c/knowledge/evidence/2026-12-17_v0.5-EXP567.md) locates 69,957 topology prefixes without
component wrappers whose first naming row carries an indexed feature ID.
Of those, 3,753 also match the stored creation second independently.

[EXP-569](https://github.com/blussyya/sldprt-research-dump/blob/ed9b6971483da1a19c00d4c4c84931e3c49cc3a0/knowledge/evidence/2026-12-17_v0.5-EXP569.md) reads 1,354 downstream item tables across
seven streams. [EXP-570](https://github.com/blussyya/sldprt-research-dump/blob/ea16050592e3acd5d71a078a99c24029836ba93a/knowledge/evidence/2026-12-17_v0.5-EXP570.md) finds a complete same-configuration
native ID match in three. There, all 534 directly joined edges agree on
four ordered faces with the native fin graph. Two further edges have
unique candidates but no direct lookup. The other four streams do not
have a complete native ID match.

[EXP-572](https://github.com/blussyya/sldprt-research-dump/blob/254920559ced4d34027951cb2ff25965c9784b67/knowledge/evidence/2026-12-17_v0.5-EXP572.md) recovers all 18 older lookup IDs in one part by
matching the full incidence graph, without trusting saved node numbers.
A second part admits 96 complete assignments; only two IDs agree in all
of them. Do not choose an arbitrary match for the rest.

[EXP-573](https://github.com/blussyya/sldprt-research-dump/blob/8bf2b63e1f609072588ced46bf47a31ffa23f8dc/knowledge/evidence/2026-12-17_v0.5-EXP573.md) and [EXP-575](https://github.com/blussyya/sldprt-research-dump/blob/372cb212feda40413b3e786c20454dcbe72b6356/knowledge/evidence/2026-12-17_v0.5-EXP575.md) check 15,862 sign pairs
in 1,133 long style records. The later font-relative tail fits 1,114
records. The other 19 use the longer code-5000 form.

[EXP-579](https://github.com/blussyya/sldprt-research-dump/blob/8b4d7d0409efb55221be6ac7980fbe62faa4288b/knowledge/evidence/2026-12-17_v0.5-EXP579.md) accounts for the offsets of all 185,199 bytes
in the four original DownstreamIdData streams. Of those bytes, 120,391
remain explicitly unknown. This is stream-boundary coverage, not a
complete semantic decode of the downstream data.

[EXP-581](https://github.com/blussyya/sldprt-research-dump/blob/f27ea6fce3597a1aa8cff90eaf8331e013fe65e8/knowledge/evidence/2026-12-17_v0.5-EXP581.md) locates 40,472 bytes of copied document and hatch fields.
[EXP-583](https://github.com/blussyya/sldprt-research-dump/blob/a32ccd34d108305e93b0f9da9c47c8d225820c76/knowledge/evidence/2026-12-17_v0.5-EXP583.md) adds 74,606 bytes in counted atom graphs. The extracted
layer now has 14,243,113 bytes outside mapped ranges, of which
720,033 are in CMgr. The expanded layer still has 77,519 bytes
outside mapped ranges.

[EXP-586](https://github.com/blussyya/sldprt-research-dump/blob/9bbd1b4d4e4263faa441fb768f27cce3db2eb9a4/knowledge/evidence/2026-12-17_v0.5-EXP586.md) adds 65,642 bytes in creation and property lists.
The extracted layer now has 14,177,471 bytes outside mapped
ranges. CMgr accounts for 654,391 of those bytes.

[EXP-588](https://github.com/blussyya/sldprt-research-dump/blob/83e17caa3f01246eab731214775ed224a0175e2b/knowledge/evidence/2026-12-17_v0.5-EXP588.md) adds 38,090 located bytes across CMgr and DisplayLists.
The extracted layer has 14,139,381 bytes outside mapped ranges.
The expanded layer still has 77,519 outside.

[EXP-590](https://github.com/blussyya/sldprt-research-dump/blob/80e80d59e46a83aa71a508d58ccc6b0062452a01/knowledge/evidence/2026-12-17_v0.5-EXP590.md) adds 23,569 located bytes from alternate dimension bodies
and corrects the earlier handle-count label. The extracted layer has
14,115,812 bytes outside mapped ranges, of which 7,446,206 are in
ResolvedFeatures.

[EXP-592](https://github.com/blussyya/sldprt-research-dump/blob/5f4ef1ef833769dc771896a601ccce7cb57310c9/knowledge/evidence/2026-12-17_v0.5-EXP592.md) locates 6,572 bytes in literal from-end records.
[EXP-595](https://github.com/blussyya/sldprt-research-dump/blob/126d4661db61f5944dc1368e998dd5163982fdfc/knowledge/evidence/2026-12-17_v0.5-EXP595.md) locates 3,280 bytes in literal end headers. The extracted
layer has 14,105,960 bytes outside mapped ranges. Of those,
7,436,354 are in ResolvedFeatures.

[EXP-597](https://github.com/blussyya/sldprt-research-dump/blob/f780be372a6a64f95908dd6b24e0de7a685aedb2/knowledge/evidence/2026-12-17_v0.5-EXP597.md) labels 25 original direction bytes that were previously unknown.
No outside-range counts change.

[EXP-599](https://github.com/blussyya/sldprt-research-dump/blob/ae4a74d7b8a05c0a1ab864eaeeca88bfb5d317fb/knowledge/evidence/2026-12-17_v0.5-EXP599.md) locates 92,368 bytes in compact topology reference footers.
The extracted layer has 14,013,592 bytes outside mapped ranges, of
which 7,343,986 are in ResolvedFeatures.

[EXP-601](https://github.com/blussyya/sldprt-research-dump/blob/03acf5401999eb279d948534fab59955fe3330a7/knowledge/evidence/2026-12-17_v0.5-EXP601.md) locates 113,180 bytes in topology component preludes.
The extracted layer has 13,900,412 bytes outside mapped ranges,
including 7,230,806 in ResolvedFeatures.

[EXP-603](https://github.com/blussyya/sldprt-research-dump/blob/13c956d2a3111f40b179b3208f69c85f614067a3/knowledge/evidence/2026-12-17_v0.5-EXP603.md) labels 331 geometry-checked circle scalars in the original atlas.
[EXP-605](https://github.com/blussyya/sldprt-research-dump/blob/13c956d2a3111f40b179b3208f69c85f614067a3/knowledge/evidence/2026-12-17_v0.5-EXP605.md) locates 233,356 bytes between direct and copied topology names.
The extracted layer has 13,667,056 bytes outside mapped ranges,
including 6,997,450 in ResolvedFeatures.

[EXP-607](https://github.com/blussyya/sldprt-research-dump/blob/b8f7e3db5ceb6c97593eb63c86c8fa07808d25ee/knowledge/evidence/2026-12-17_v0.5-EXP607.md) adds 18,242 expanded bytes in legacy display roots. The 217-file original atlas now has 59,277 expanded bytes outside mapped spans and 156,864 explicitly unknown inside those spans. Extracted and physical ranges are unchanged.

[EXP-609](https://github.com/blussyya/sldprt-research-dump/blob/ce03a7077cdf302bd3c2f1317ca0b5ae3e31f51f/knowledge/evidence/2026-12-17_v0.5-EXP609.md) locates another 23,467 expanded bytes in repeated legacy display appearances. The original atlas has 35,810 expanded bytes outside mapped spans and 170,348 explicitly unknown inside them.

[EXP-611](https://github.com/blussyya/sldprt-research-dump/blob/4061f3d7ba1a2a4649ca1572d2343785e80de01a/knowledge/evidence/2026-12-17_v0.5-EXP611.md) adds 11,483 expanded bytes between legacy fonts and lights. The original atlas has 24,327 expanded bytes outside mapped spans and 177,083 explicitly unknown inside them.

[EXP-613](https://github.com/blussyya/sldprt-research-dump/blob/198583375fbf95fcb474cd436a1070c4f28435c6/knowledge/evidence/2026-12-17_v0.5-EXP613.md) adds 9,138 expanded bytes in code-1950 display strip tables. The original atlas has 15,189 expanded bytes outside mapped spans and 178,973 explicitly unknown inside them.

[EXP-615](https://github.com/blussyya/sldprt-research-dump/blob/a98ce278d31117ed692827cd08af9b68c86b9cd7/knowledge/evidence/2026-12-17_v0.5-EXP615.md) adds 7,142 extracted and 361 expanded bytes in VisualStates face-reference wrappers. The original atlas has 13,659,914 extracted bytes outside mapped spans and 12,551,978 explicitly unknown inside them; the corresponding expanded counts are 14,828 and 179,158.

[EXP-617](https://github.com/blussyya/sldprt-research-dump/blob/26415e805f78023e0e1105de993ce898cd8aef88/knowledge/evidence/2026-12-17_v0.5-EXP617.md) adds 3,221 extracted bytes in named radius dimension records and refines 232 previously mapped bytes. The original atlas has 13,656,693 extracted bytes outside mapped spans, including 6,994,229 in ResolvedFeatures.

[EXP-619](https://github.com/blussyya/sldprt-research-dump/blob/75b89ef81d58165223641b997b20078ff7fb78b2/knowledge/evidence/2026-12-17_v0.5-EXP619.md) adds 8,466 extracted and 834 expanded bytes in visual feature documents. The original atlas has 13,648,227 extracted and 13,994 expanded bytes outside mapped spans; explicit unknown totals are 12,554,094 and 179,266 respectively.

[EXP-621](https://github.com/blussyya/sldprt-research-dump/blob/14159521e81225f63ba402284e31f495e7f4ffa1/knowledge/evidence/2026-12-17_v0.5-EXP621.md) adds 18,116 extracted bytes for reference-axis geometry and literal declarations. ResolvedFeatures has 6,976,113 bytes outside mapped spans. The original atlas has 13,630,111 extracted bytes outside mapped spans and 12,554,094 explicit unknown bytes. Expanded counts are unchanged.

[EXP-623](https://github.com/blussyya/sldprt-research-dump/blob/71fa415b90cc80fe294bf69c5dcd522846d39024/knowledge/evidence/2026-12-17_v0.5-EXP623.md) adds 1,075 extracted bytes beside reference-axis geometry. ResolvedFeatures has 6,975,038 bytes outside mapped spans. The original atlas has 13,629,036 extracted bytes outside mapped spans and 12,554,394 explicitly unknown. Expanded counts are unchanged.

[EXP-625](https://github.com/blussyya/sldprt-research-dump/blob/106c212852bccca2be68407f0671ed8e4fd96139/knowledge/evidence/2026-12-17_v0.5-EXP625.md) adds 31,489 extracted bytes in literal feature-class declarations. ResolvedFeatures has 6,943,549 bytes outside mapped spans. The original atlas has 13,597,547 extracted bytes outside mapped spans; explicit unknown and expanded totals are unchanged.

[EXP-627](https://github.com/blussyya/sldprt-research-dump/blob/444a0e15d8927c67a937a639183fc05c7f73fb4e/knowledge/evidence/2026-12-17_v0.5-EXP627.md) adds 174 extracted bytes in axis plane references. ResolvedFeatures has 6,943,375 bytes outside mapped spans. The original atlas has 13,597,373 extracted bytes outside mapped spans and 12,554,544 explicitly unknown. Expanded counts are unchanged.

[EXP-629](https://github.com/blussyya/sldprt-research-dump/blob/36c3369dd31ad8e5e2a681328f9762b7551739b0/knowledge/evidence/2026-12-17_v0.5-EXP629.md) adds 314 extracted bytes as verified short feature classes and preserves 536 bytes already mapped as plane records. The original atlas has 13,597,059 extracted bytes outside mapped spans; ResolvedFeatures accounts for 6,943,061 of them.
The atlas through EXP-631 covers the same original 217 parts. Extracted ranges leave 13,583,559 bytes outside mapped fields and 12,559,152 bytes explicitly unknown. Expanded ranges leave 13,994 outside and 179,266 explicitly unknown. Of the extracted bytes outside mapped fields, 6,929,561 are in ResolvedFeatures. [Atlas build and byte counts](https://github.com/blussyya/sldprt-research-dump/blob/f4eca2271ad722d201c00c1c0eeed994ba929a2f/knowledge/evidence/2026-12-17_v0.5-EXP631.md) and [next checks](https://github.com/blussyya/sldprt-research-dump/blob/f4eca2271ad722d201c00c1c0eeed994ba929a2f/knowledge/RESEARCH_HANDOFF.md) are in the research dump.

Through EXP-634, 13,573,764 extracted bytes are outside mapped ranges. Another 12,565,233 are marked unknown within mapped ranges. ResolvedFeatures accounts for 6,919,766 of the outside bytes. The original 217 parts and expanded counts are unchanged. [Updated atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/24babfd4880538d6fd24118d8fb6b31c9179c52e/knowledge/evidence/2026-12-17_v0.5-EXP634.md).

Through-cut direction was also checked on 25 bores from 21 paired controls. The blind-boss direction rule predicts the wrong side of the sketch plane for all 25. [Cut geometry checks](https://github.com/blussyya/sldprt-research-dump/blob/24babfd4880538d6fd24118d8fb6b31c9179c52e/knowledge/evidence/2026-12-17_v0.5-EXP635.md).

EXP-637 assigns 21 formerly unknown bytes to through-cut direction without adding ranges. Extracted bytes marked unknown now total 12,565,212. [Direction byte audit](https://github.com/blussyya/sldprt-research-dump/blob/fd2e18925b61d042e5454d74422326f23fb2d06b/knowledge/evidence/2026-12-17_v0.5-EXP637.md).

EXP-640 adds 2,824 scope-tail bytes and assigns eight previously unknown sketch boxes. The original atlas leaves 13,570,940 extracted bytes outside mapped ranges and 12,566,724 marked unknown. ResolvedFeatures accounts for 6,916,942 outside bytes. [Scope atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/be259c79ce01fcbba869b3047fec8ef9e9507313/knowledge/evidence/2026-12-17_v0.5-EXP640.md).


EXP-643 assigns 348 previously unknown bytes to scope words confirmed against earlier feature headers. Extracted bytes marked unknown now total 12,566,376. No new ranges are added. [Scope key atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/ad97d27ffdd8dede4d621cf86030f37ad15dc15a/knowledge/evidence/2026-12-17_v0.5-EXP643.md).

EXP-645 adds 504 extracted bytes from checked closing-folder prefixes. Extracted bytes outside mapped ranges total 13,570,436; another 12,566,824 are marked unknown. ResolvedFeatures accounts for 6,916,438 outside bytes. [Closing-folder audit](https://github.com/blussyya/sldprt-research-dump/blob/cc2cf7b5589351230cce6ef016f66b7aab4a869d/knowledge/evidence/2026-12-17_v0.5-EXP645.md).

EXP-648 adds 1,248 bytes for the measured distance-dimension point triples. Extracted ranges leave 13,569,188 outside, of which 6,915,190 are in ResolvedFeatures. The explicit unknown count stays at 12,566,824. [Dimension point audit](https://github.com/blussyya/sldprt-research-dump/blob/913798647042f964c082b05a84de7584cb31a324/knowledge/evidence/2026-12-17_v0.5-EXP648.md).

The tolerance-aware placement reader predicts the cap-point offsets in 99 distinct held-out parts. Five use an inline tolerance object and three check reversed blind direction. This extends the paired geometry evidence without changing the original atlas. [Tolerance and direction checks](https://github.com/blussyya/sldprt-research-dump/blob/f3e0e1bc375b890eccbc0ca27791d0a7da3eb6bd/knowledge/evidence/2026-12-17_v0.5-EXP649.md).

EXP-651 adds 384 extracted bytes for the two later point pairs in four original parts. Twenty independent pairs support the layout without changing the original atlas. Extracted ranges leave 13,568,804 bytes outside, of which 6,914,806 are in ResolvedFeatures. The explicit unknown count stays at 12,566,824. [Translated point audit](https://github.com/blussyya/sldprt-research-dump/blob/8fdecf17dc1fdc0e154e77d86dc8b68a639f9ff9/knowledge/evidence/2026-12-17_v0.5-EXP651.md).

EXP-653 adds 384 extracted bytes for eight confirmed radius centre pairs. The original extracted atlas leaves 13,568,420 bytes outside, of which 6,914,422 are in ResolvedFeatures. Another 12,566,824 bytes are marked unknown. Held-out circle and cylinder checks do not change these counts. [Radius centre atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/95a35fbf682d7f1bfb2844696d0607168409409e/knowledge/evidence/2026-12-17_v0.5-EXP653.md).

EXP-656 adds ten bytes for five short radius records that point to the fillet's earlier input edge. The extracted atlas leaves 13,568,410 bytes outside, including 6,914,412 in ResolvedFeatures. The explicit unknown count remains 12,566,824. [Input edge atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/20852ac7d2cedda561cfe34ae687d6fa66fe4b07/knowledge/evidence/2026-12-17_v0.5-EXP656.md).

EXP-662 adds 1,310 extracted bytes and resolves 1,546 previously unknown bytes from typed surface naming contexts. The extracted atlas leaves 13,567,100 bytes outside, including 6,913,102 in ResolvedFeatures, plus 12,565,278 explicitly unknown. [Surface context atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/1449efaf1ff6bc711db4769acb76f802e218ecc2/knowledge/evidence/2026-12-17_v0.5-EXP662.md).

EXP-669 adds four extracted bytes to an unknown markup-folder field; the tested History widths were already bounded. The extracted atlas leaves 13,567,096 bytes outside, including 6,913,098 in ResolvedFeatures, and 12,565,282 explicitly unknown. The expanded counts are unchanged. [Folder boundary atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/a88a7303ce0e5779542a9e38d6859dc2c68ee4bd/knowledge/evidence/2026-12-17_v0.5-EXP669.md).

EXP-676 assigns 17,736 extracted bytes to the original sketch relation ranges. The resulting atlas leaves 13,549,360 extracted bytes outside, including 6,895,362 in ResolvedFeatures, and 12,576,654 within ranges with unknown meanings. The expanded counts are unchanged. [Sketch relation byte audit](https://github.com/blussyya/sldprt-research-dump/blob/4e855715062bda9c1d13a9c444f3f2fd08ac5cd1/knowledge/evidence/2026-12-17_v0.5-EXP676.md).

The linear and circular pattern checks add 162 original extracted bytes and give meanings to 216 previously unknown bytes. The atlas leaves 13,549,198 extracted bytes outside mapped ranges, including 6,895,200 in ResolvedFeatures, and 12,576,438 explicitly unknown within ranges. The expanded counts are unchanged. [Linear step audit](https://github.com/blussyya/sldprt-research-dump/blob/f647d93d15d4601de930bbf5ce49adff1282addd/knowledge/evidence/2026-12-17_v0.5-EXP678.md) and [circular centre and step audit](https://github.com/blussyya/sldprt-research-dump/blob/29ff368a62814c6b0c1522fdb6d6c6e4e10d711d/knowledge/evidence/2026-12-17_v0.5-EXP680.md).

The two fully checked two-direction patterns add 140 extracted bytes and resolve 732 previously unknown bytes. At EXP-682 the original atlas leaves 13,549,058 extracted bytes outside, including 6,895,060 in ResolvedFeatures, and 12,575,706 within ranges with unknown meanings. The expanded counts are unchanged. [Two-direction atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/aa32506e9bc6b8178828b2c54c4ce8378d4bc3b7/knowledge/evidence/2026-12-17_v0.5-EXP682.md).

## Display mesh

| check | result |
|---|---|
| Parse output equals the recorded output (SHA-256 of the full parse) | 73 of 73 files |
| SW2011 files read, face count equals SolidWorks' | 25 of 25 files, 145 faces |
| Modern files read with no rejected record, face count equals SolidWorks' (2022 set) | 45 of 45 files, 1,414 faces |
| Modern faces with a surface record | 1,414 of 1,414 |
| Surface tag equals the type SolidWorks reports (2022 set, without the upgraded C23) | 136 of 136 faces |
| The browser decompressor gives the same parse as Node's zlib | 73 of 73 |
| Stream CRC-32, inflated size and extra length as stored | 1,730 of 1,730 named streams |
| Strip triangles that agree with the stored normals (original modern parts) | 50,976 of 50,976 |
| Boundary annotations nonzero, interior annotations zero | 41,010 of 41,010 and 71,037 of 71,037 |
| 2011 mesh box equals the sizes picked before building ([EXP-066][exp066]) | 7 of 7 |
| 2011 mesh box equals the matching 2022 model's (within 2e-5 m) | 22 of 22 |
| Pre-2011 meshes read, face count equals the body's ([EXP-077][exp077]) | chainwheel 189 of 189, plate4 14 of 14. SW2000-s01 has no solid and no faces |
| PKWARE implode streams decoded with every input byte used | 3 of 3 |

Corruption controls: a flipped CRC bit, a truncated OLE header, truncated OLE sectors, a bad sector
shift, a directory chain that loops, a bad zlib Adler-32, truncated zlib data, and an edge table
that disagrees with Block1. Each one is rejected or reported.

The independent 11-part code-7000 set validates another display-footer layout and distinguishes interior point sampling from larger boundary differences in the tested B-spline faces. These comparisons do not verify triangle regeneration. See [EXP-403](https://github.com/blussyya/sldprt-research-dump/blob/fa619ddedfef1c7d684e476f839cb7e9ca96bcd1/knowledge/evidence/2026-12-17_v0.5-EXP403.md) and [EXP-407](https://github.com/blussyya/sldprt-research-dump/blob/fa619ddedfef1c7d684e476f839cb7e9ca96bcd1/knowledge/evidence/2026-12-17_v0.5-EXP407.md).

## STL and mesh STEP

Against SolidWorks' own exports of the 13 controlled cubes C00–C12:

| check | result |
|---|---|
| STEP has no dangling references | 13 of 13 |
| The exported mesh is closed | 13 of 13 |
| Bounding box equals SolidWorks' STL | 13 of 13, difference 0 |
| STL identical to SolidWorks' | C00, C01, C02, C10 |
| STL has everything SolidWorks' has and more (SolidWorks' is missing a face) | C09 |
| Volume, flat-faced models | exact: 1000, 8000, 1000, 995, 424 mm³ |
| Volume, curved models | within 0.09%. That's the difference between the stored mesh and SolidWorks' re-tessellated STL, not a decoding error |

SolidWorks' own STL exports of C03, C09 and C11 have no −X face at all, and C04's has no top cap.
The mesh stored in the SLDPRT has them. Don't use those STL files as watertight ground truth.

The legacy corpus's references are worse. On 12 of the 25 SolidWorks 2011 models the vendor STL
misses a whole planar cap, always the face that carries an inner loop — the through-hole and
shell models ([EXP-066][exp066]). On C04 the top face has 38 triangles in the stored mesh and 0
in the STL. The affected set: C04, C05, C06, C07, C08, C10, C11, C16, C17, C19, C20, C26. On
those files, triangle-for-triangle agreement with the vendor STL is not a usable correctness
gate, at all.

## Exact STEP

Every corpus part was written out as exact STEP ([exact STEP](../export/exact-step.md)) and loaded in
OpenCascade:

| result | files |
|---|---|
| Valid solid, volume and area equal to SolidWorks' own STEP export | 64 |
| Valid solid, no SolidWorks export to compare with, volume within 0.4% of the display mesh | 6 |
| Older than 2011 | 3 (see below) |

On the 64 with a SolidWorks export, volume and area differ only at rounding level (under 3e-16
relative) on every part with only exact geometry. Parts with fitted curves or blends differ by at
most 2.6e-6 (USB hub case BOTTOM). There, SolidWorks' own edges sit up to 7.1e-4 mm off its
surfaces while ours sit 3.4e-6 mm off, so most of that difference is theirs. The worst fit error
anywhere is 9.9e-6 mm. Face counts go up where periodic faces get cut at seams, for example from 1
to 4 on the torus.

That run happened before the pre-2011 reader existed, so it refused the three older files. They
read now. plate4 and chainwheel both export exact STEP, and EXP-078 found both to be valid single
solids in OpenCascade ([EXP-078][exp078]). SW2000-s01 has no solid to export.

Four models built by hand cover what the corpus doesn't have (a void, two bodies, an offset face, a
spun face). All four load as valid solids with the right volume to 1e-9.

A separate SolidWorks 2025 benchmark adds 12 code-18000 parts
with paired STEP exports. The original display-related streams
were excluded before selecting and assembling the native geometry.
All 12 output solids are valid. OpenCascade matched 1,114 faces
and 2,180 vertices; the bounding boxes are equal and the maximum
relative volume error is 1.89 × 10^−16. This tests native STEP,
not exact regenerated triangles. See [EXP-440](https://github.com/blussyya/sldprt-research-dump/blob/0379bfaaed8c56a77bf4e8d3d1dc98ef96c026b4/knowledge/evidence/2026-12-17_v0.5-EXP440.md).

Three measured failure modes remain distinct. [EXP-555](https://github.com/blussyya/sldprt-research-dump/blob/76b3a5d702135a86e0a26de116079652c7535fb1/knowledge/evidence/2026-12-17_v0.5-EXP555.md)
locates an intersection whose two FINs share a vertex. All 20 saved
chart points agree with the independent STEP within 0.189 µm; the
pinned fit uses two identical samples instead. Diagnostic seam
changes give valid outputs for two other parts in [EXP-556](https://github.com/blussyya/sldprt-research-dump/blob/76b3a5d702135a86e0a26de116079652c7535fb1/knowledge/evidence/2026-12-17_v0.5-EXP556.md).
[EXP-557](https://github.com/blussyya/sldprt-research-dump/blob/76b3a5d702135a86e0a26de116079652c7535fb1/knowledge/evidence/2026-12-17_v0.5-EXP557.md) finds 0.569–1.787 mm fit errors on four nested
blend faces despite much smaller saved spine and contact errors.
These probes do not change the converter or establish a mesh match.

[EXP-558](https://github.com/blussyya/sldprt-research-dump/blob/44b115a0fe07b3327bc32638d0c9275d1e013205/knowledge/evidence/2026-12-17_v0.5-EXP558.md) recovers the closed branch of edge 1444 from
its two saved cylinders. All 65 checked points are within 0.198 µm
of the paired STEP path. [EXP-559](https://github.com/blussyya/sldprt-research-dump/blob/44b115a0fe07b3327bc32638d0c9275d1e013205/knowledge/evidence/2026-12-17_v0.5-EXP559.md) checks nine more
intersections against their native charts, not against STEP or
saved triangles.

## Parasolid body

| check | result |
|---|---|
| `.x_t` / `.x_b` exports parsed to the terminator, every binary byte accounted for | 98 of 98 |
| Graph checks on the exports | 28,428, 0 failures |
| Face count equals SolidWorks' | 98 of 98 |
| Text and binary export of the same model differ only in IDs | 49 of 49 pairs |
| Embedded partitions parsed (controlled models) | 49 of 49: 8,209 nodes, 287 faces, 14,262 checks, 0 failures |
| Embedded body equals SolidWorks' STEP export: every vertex, edge and face within 1e-8 m (worst 9e-18 m) | 49 of 49 |
| Deliberate errors of 1e-7 m or less, and wrong-model pairings, caught by that comparison | 20 of 20 |
| Embedded body equals the export, node graph against node graph ([EXP-072][exp072]) | 47 of 49 (both lofts differ) |
| Pre-2011 bodies parsed to the terminator, every byte used, 0 graph failures | chainwheel (Parasolid 13, 4,279 nodes, 13,527 checks), plate4 (Parasolid 9, 277 nodes, 900 checks) |
| INTERSECTION chart points lie on both of their surfaces | 392 of 394 curves checkable (2 touch a blend), 2,170 points, worst 3e-15 m |
| Tolerant edges: fin curves hit their stored trim points, and the two fin curves stay within the edge tolerance | 54 of 54 (1e-16 m) and 27 of 27 |
| Original modern parts parsed | 21 of 21: 43,158 nodes, 1,272 faces, 0 failures |
| Body face count equals display face count | 70 of 70 files |
| C00 decoded exactly: corners at 0 and 0.01 m, volume 1e-6 m³, Euler characteristic 2 | both versions |
| Display face ID = body FACE `node_id` | 1,414 of 1,414 |
| Display edge IDs = body edges around the face | 1,408 of 1,408 (plus 6 empty tables) |
| Display tag = one Parasolid surface type | 1,414 of 1,414 |
| Analytic modern faces with every display vertex within 1e-6 m of the body's surface | 796 of 1,024 (the rest are boundary chord points, [EXP-074][exp074]) |

Reader controls: a corrupted fin pointer gets caught by the graph checks. Truncation, a trailing
byte, a malformed number and the node limit each stop the reader. The long pointer encoding is
tested on made-up data.

The checked delta histories include 24 earlier states in eight original files and 1,430 in 158 SLDPRT-Net files. Face, loop, fin and spline-array graph checks pass with typed values and array lengths retained. Only the six equivalent pre-fillet blocks were checked against complete STEP trims. [History validation and scope](https://github.com/blussyya/sldprt-research-dump/blob/393b175ac57119271a2bd64bd10acaea04b8cf25/knowledge/evidence/2026-12-17_v0.5-EXP657.md).

The expanded history check replays all indexed delta sections in 214 original and 1,000 SLDPRT-Net parts. All 8,575 earlier states pass the pointer and graph checks. This validates the tested transitions, not the geometry of every state against an independent export. [Full history audit](https://github.com/blussyya/sldprt-research-dump/blob/3c65d700c7b438dfcdbb11179612f8717c157953/knowledge/evidence/2026-12-17_v0.5-EXP659.md).

A broader STEP comparison finds 33 earlier states from original files with matches to another part's export. All match the same six-face geometry. Four Net earlier states match their own STEP without a detected change from the current solid; the test finds no separate Net export of an earlier shape. Check the midpoint as well as both endpoints on partial circular trims. Replacing the arc with its complement loses both partial-arc history matches. [Analytic history comparisons](https://github.com/blussyya/sldprt-research-dump/blob/c19cb86cfd0853c98e992c9090f3d4ddc22ba933/knowledge/evidence/2026-12-17_v0.5-EXP660.md).

The wide history comparisons evaluate 20,431 UV pairs on live native surfaces, with a largest position error of 6.22×10⁻¹² m. All 8,437 later parameter steps agree within 10⁻¹² chart units. Fifty-seven populated blend pairs remain untested. [Wide intersection validation](https://github.com/blussyya/sldprt-research-dump/blob/a5c40c7d2c2be98d62c8a2b5c3a88d345d976efb/knowledge/evidence/2026-12-17_v0.5-EXP663.md).

Of 536 saved sketch-plane frames, 531 match complete analytic trim loops in the same configuration at 1 nm. For 519 frames the match occurs only in history; 12 match a final face. Counting endpoints without the partial-circle midpoint would not distinguish complementary arcs. Choosing the complement loses all 50 matches added by the corrected reader. Five frames and nonanalytic trims remain unverified. [Partial-arc and history checks](https://github.com/blussyya/sldprt-research-dump/blob/5f2ae46c73483259c2dac1c55b23601fc1306543/knowledge/evidence/2026-12-17_v0.5-EXP673.md).

Fifty-five archive box records match an earlier analytic solid and no fully compared final solid at 1 nm. Forty-two uniquely match one earlier state and body among those compared. The independently indexed source shape and complete support-face loops agree on the same saved body and state in 44 cases. A held-out counterexample reuses the body number at two different matching states. [Earlier bounds](https://github.com/blussyya/sldprt-research-dump/blob/24a6d60731e24e53f3ce34d80b8fe8d184cabe98/knowledge/evidence/2026-12-17_v0.5-EXP683.md) and [support-face joins](https://github.com/blussyya/sldprt-research-dump/blob/24a6d60731e24e53f3ce34d80b8fe8d184cabe98/knowledge/evidence/2026-12-17_v0.5-EXP684.md).

## Sketch receiver points on historical faces

Of 109 wrapped vertex points with a checked face-plane placement, 79 identify one exact 3D vertex on a historical body with the same complete support trim at a 1 nm tolerance. The raw native face loops contain 78 of those vertices (12 original and 66 Net). One exact point is on the same body and plane but on different faces, and one projection-only comparison has two native vertices above or below the receiving plane and none at the actual point. Moving the receiving point 1 µm gives no exact match. This does not validate the remaining vertex-reference fields. [Native pointer replay](https://github.com/blussyya/sldprt-research-dump/blob/ea2517c22395119197a9d3fbb1ed642556f7d413/knowledge/evidence/2026-12-17_v0.5-EXP685.md) and [archive feature-name joins](https://github.com/blussyya/sldprt-research-dump/blob/ea2517c22395119197a9d3fbb1ed642556f7d413/knowledge/evidence/2026-12-17_v0.5-EXP686.md).

An earlier held-out file family at codes 9000 through 14000 has 240 checked sketch support faces that match only in native history. All 239 receivers with a checked support land on one vertex within 1 nm on the exact earlier face loops. None match a final vertex. In the 173 with a sequential archive read, the point's first local f64 follows the external-reference CString by 21 bytes at code 9000 or 29 at code 11000. This gives an independent endpoint check for the archive reader. [Held-out checks](https://github.com/blussyya/sldprt-research-dump/blob/a77db39254b1b34c3a4f044b07a03bd12c2d518f/knowledge/evidence/2026-12-17_v0.5-EXP688.md).

The three vertex name rows reproduce all three incident faces in 233 earlier held-out files. The best recipe using the word alone reaches 158. The archive reader independently identifies the source profile for 173 of the points and verifies 173 cap vertex sets and 346 side segments at 1 nm. No face passes when the projected vertices are shifted by 1 µm. [Role fit and controls](https://github.com/blussyya/sldprt-research-dump/blob/0432e197838cd79de6e0804fc17df6619d83d80b/knowledge/evidence/2026-12-17_v0.5-EXP689.md) and [source geometry](https://github.com/blussyya/sldprt-research-dump/blob/0432e197838cd79de6e0804fc17df6619d83d80b/knowledge/evidence/2026-12-17_v0.5-EXP690.md).

## External single-face snapshots

The one-face check compares 63 analytic trims in their own configuration; 55 match exactly, including 53 whose only matches are in earlier native states. One further snapshot has an untested spline trim. A 1 µm shifted plane matches no complete trim. Fifty-seven references name an independently indexed earlier feature, but six saved seconds agree with the feature clock. [Trim and archive checks](https://github.com/blussyya/sldprt-research-dump/blob/be560d856ec1a754db6a1312543fa1406c5e38d9/knowledge/evidence/2026-12-17_v0.5-EXP692.md).

The added literal declarations and frame words account for 812 original extracted bytes. At EXP-693 the atlas has 13,548,246 extracted bytes outside mapped ranges, including 6,894,248 in ResolvedFeatures, and 12,575,735 extracted bytes with unknown meanings inside mapped ranges. The expanded counts remain 13,994 outside and 179,266 unknown. The layers are nested. [Atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/be560d856ec1a754db6a1312543fa1406c5e38d9/knowledge/evidence/2026-12-17_v0.5-EXP693.md).

Of 20 line references with an independently checked receiving-sketch placement, 18 transform both saved endpoints onto the native wire at 1 nm. Two differ in sketch Y. The native wire coordinates match no body edge in the sampled states; the separately saved part-space line matches one earlier native edge exactly. Final edges on the same infinite line have different endpoints. [Projection and edge checks](https://github.com/blussyya/sldprt-research-dump/blob/a3607255b86c670cea61ec0d8629c777eea938df/knowledge/evidence/2026-12-17_v0.5-EXP694.md).

## Cylinder axes and configuration scope

Of 150 original cylinder references from one part, 72 match a native cylinder with the same boundary levels in their own configuration. All 78 without a same-configuration coaxial face match those levels in four or eleven other configurations. Two held-out axes have several coaxial radii, and only one gives a verified analytic axial span. No tested little-endian word at a fixed reference offset identified an exact original native face. [Configuration and ID controls](https://github.com/blussyya/sldprt-research-dump/blob/c50cf941e9da93d00c9330d141a253caf1af77c6/knowledge/evidence/2026-12-17_v0.5-EXP696.md).

The cylinder class map adds 207 extracted bytes. At EXP-697 the original atlas has 13,548,039 extracted bytes outside mapped ranges, 6,894,041 in ResolvedFeatures. Explicitly unknown extracted bytes remain at 12,575,735, and the expanded counts remain unchanged. [Atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/c50cf941e9da93d00c9330d141a253caf1af77c6/knowledge/evidence/2026-12-17_v0.5-EXP697.md).

## Plane-intersection axes

Both named planes and both cached poses agree with the independently indexed lightweight geometry in two original and 651 Net axes. The saved endpoints are on both planes at 1 nm, and the ordered normalized cross product agrees with the signed axis at 1e-11. Reversing plane order, duplicating the first plane or misplacing the second tag gives no match. The final pose reaches a checked next class tag in 652 cases. [Axis construction checks](https://github.com/blussyya/sldprt-research-dump/blob/8f266adf2d7ffc6817107db7d8a51f2ff024cea3/knowledge/evidence/2026-12-17_v0.5-EXP698.md).

The two original records add 742 extracted bytes, including 282 marked unknown. At EXP-699 the original atlas has 13,547,297 extracted bytes outside mapped ranges, including 6,893,299 in ResolvedFeatures, and 12,576,017 extracted bytes mapped to unknown fields. The expanded totals remain unchanged. [Atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/8f266adf2d7ffc6817107db7d8a51f2ff024cea3/knowledge/evidence/2026-12-17_v0.5-EXP699.md).

The reference version words match the axis feature's last-change release in all 1,306 checked blocks. Both source clocks agree in 427 axes; neither agrees in 226. Adding the release blocks removes 72 original extracted bytes from the outside count and resolves one previously unknown four-byte clock. The current totals are 13,547,225 extracted bytes outside and 12,576,029 inside unknown ranges. [Release checks](https://github.com/blussyya/sldprt-research-dump/blob/158aac713ea481b0f39ad4b03cf9fbf57504d56d/knowledge/evidence/2026-12-17_v0.5-EXP700.md) and [atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/158aac713ea481b0f39ad4b03cf9fbf57504d56d/knowledge/evidence/2026-12-17_v0.5-EXP701.md).

A temporary-axis sketch point lies on a native cylinder axis in 229 of 245 checked placements at 1 nm. Ten match only in earlier states. An earlier named feature also matches in 138 cases, but coaxial faces can share the point and direction. No face selector was verified. [Temporary-axis checks](https://github.com/blussyya/sldprt-research-dump/blob/20daf1cbe64d95c4eca57078aec82fec6280eecb/knowledge/evidence/2026-12-17_v0.5-EXP702.md).

The temporary-axis tail release equals the containing feature's last-change release in 162 of 166 checks. Two Net words instead match creation; two are zero. A proposed length formula reaches the terminal CString in only one of 182 marker runs. Do not use it to skip this tail. [Tail checks](https://github.com/blussyya/sldprt-research-dump/blob/20daf1cbe64d95c4eca57078aec82fec6280eecb/knowledge/evidence/2026-12-17_v0.5-EXP703.md).

Twelve checked temporary-axis receivers and their indexed source boxes agree on an earlier native body and state. In three Net parts that restriction leaves one coaxial face where the geometry alone matched several. The source boxes were located by feature interval, not a verified archive-owner link. [Body-state checks](https://github.com/blussyya/sldprt-research-dump/blob/a72983e6fb246de7a4d79f12adaa7ad7d980073d/knowledge/evidence/2026-12-17_v0.5-EXP704.md).

The empty second handle in the circle record leaves one local arc slot. At 1 nm, all 126 original and 222 Net word-0 values match the indexed radius (type 3) or diameter (type 15). Word 1 does not reliably match. The original atlas adds 4,844 extracted bytes with 6,888,383 remaining outside ResolvedFeatures ranges. [Geometry checks](https://github.com/blussyya/sldprt-research-dump/blob/9a0520669c6782b0c146b8f8c4a8070a4d74e636/knowledge/evidence/2026-12-17_v0.5-EXP705.md) and [atlas delta](https://github.com/blussyya/sldprt-research-dump/blob/9a0520669c6782b0c146b8f8c4a8070a4d74e636/knowledge/evidence/2026-12-17_v0.5-EXP706.md).

Long named-parameter intervals contain 321 original and 13,594 Net display tails. The copied nonzero value matches only 2,310 of 5,371 immediately preceding Net parameter scalars, and none of 218 same-name PMI values. Do not read the copy as model geometry. The 275 original tails with independent tag witnesses add 41,800 bytes to the atlas; the owner is unassigned. [Display checks](https://github.com/blussyya/sldprt-research-dump/blob/7ec143f4ad837419834a55716fd92e49191b5352/knowledge/evidence/2026-12-17_v0.5-EXP707.md) and [atlas delta](https://github.com/blussyya/sldprt-research-dump/blob/7ec143f4ad837419834a55716fd92e49191b5352/knowledge/evidence/2026-12-17_v0.5-EXP708.md).

A wider search finds 1,025 additional original and 549 additional Net display tails with independent same-archive tag witnesses. The original delta adds 157,146 display bytes. ResolvedFeatures still has 6,689,437 extracted bytes outside mapped ranges. No native source or display-object owner is implied by those tail boundaries. [Wider checks](https://github.com/blussyya/sldprt-research-dump/blob/3a3c80accdcee1f2261dceb29ab64d8542adb222/knowledge/evidence/2026-12-17_v0.5-EXP709.md) and [atlas delta](https://github.com/blussyya/sldprt-research-dump/blob/3a3c80accdcee1f2261dceb29ab64d8542adb222/knowledge/evidence/2026-12-17_v0.5-EXP710.md).

All 234 later wrapped vertices land on earlier support-loop vertices at 1 nm, with none matching a final-state vertex. Their long and short naming rows select all three incident faces from the separately read source extrusion profile, including 61 uses of P8. The archive-index adjustment is diagnostic only; the missing allocations stay unresolved. [Native vertex checks](https://github.com/blussyya/sldprt-research-dump/blob/21de315f4b83be5dcc94e8c62bececd309447ce5/knowledge/evidence/2026-12-17_v0.5-EXP711.md) and [source segment checks](https://github.com/blussyya/sldprt-research-dump/blob/21de315f4b83be5dcc94e8c62bececd309447ce5/knowledge/evidence/2026-12-17_v0.5-EXP712.md).

A standalone short-vertex layout check finds 679 counted point boundaries without an archive-index adjustment. It reproduces all 234 earlier diagnostic witnesses and checks 68 additional native vertices, including 25 at save code 10000. The preloaded context pointer and other naming counts remain unresolved. [Standalone vertex check](https://github.com/blussyya/sldprt-research-dump/blob/de3dcafe0beff44c5b3dabade642aef707be57d0/knowledge/evidence/2026-12-17_v0.5-EXP713.md).

Three original vertex-name packets link three or four earlier indexed features through 16-, 20- and 24-byte rows. The same layout checks 512 mixed-source packets in the earlier sample. Their IDs do not identify native faces, and their stored seconds generally do not match the source-node clock. The atlas refines 317 generic sketch bytes without changing the outside count. [Naming checks](https://github.com/blussyya/sldprt-research-dump/blob/a905d25e205321ff1e9de820c94650deb47e06f5/knowledge/evidence/2026-12-17_v0.5-EXP714.md) and [atlas refinement](https://github.com/blussyya/sldprt-research-dump/blob/a905d25e205321ff1e9de820c94650deb47e06f5/knowledge/evidence/2026-12-17_v0.5-EXP715.md).

Independently checked short placements put 512 earlier multisource receiving points on actual earlier support loops at 1 nm. In the original comparison, the point matches a final vertex but only projects onto the matched earlier support body. Two held-out points have different vertex IDs in two earlier states with the same trim, and combining the sketch's points does not choose one. [Support-loop checks](https://github.com/blussyya/sldprt-research-dump/blob/848462e5aad3995e818dc0b10e858d192785550a/knowledge/evidence/2026-12-17_v0.5-EXP716.md) and [state ambiguity](https://github.com/blussyya/sldprt-research-dump/blob/848462e5aad3995e818dc0b10e858d192785550a/knowledge/evidence/2026-12-17_v0.5-EXP717.md).

Literal ring order or coordinate bits narrow three of 30 scopes with several geometrically matching earlier states. In `c7f9f188`, state 2105 copies the coordinate bits; state 2150 differs in one component by 3.47 × 10⁻¹⁸ m. Neither embedded vertex IDs nor the plane chart distinguish those candidates. The other 27 scopes remain tied. [Order and bit comparisons](https://github.com/blussyya/sldprt-research-dump/blob/3ce43b7fa6c827e1456d0e9c6e3b901152b8f931/knowledge/evidence/2026-12-17_v0.5-EXP718.md).

Reading the dimension handle's literal class at a 67-byte prefix for save code `9000`, or 91 bytes for `11000`, restores the omitted class and object allocations. All 173 saved D1 depths match the independently read native far-cap height by bits. All 234 later wrapped vertices replay without shifting an index. The reader still stops farther into the archive. [EXP-719](https://github.com/blussyya/sldprt-research-dump/blob/22d3e7a57ee7d880e0841a7adcac2d3b3089409c/knowledge/evidence/2026-12-17_v0.5-EXP719.md).

The next wrapped edge references contain four typed face names. In 365 checked lines, the receiving endpoints match one earlier native support edge at 1 nm. The names select the four faces incident to its endpoints. The two faces shared by those endpoints are the faces that meet on the edge. No final-state edge matches. A 24-byte row selects a cap and a 20-byte row selects a source-sketch side. Neither the ordering of the names nor the raw edge word gives a general ID rule. [EXP-720](https://github.com/blussyya/sldprt-research-dump/blob/97b3350b00f81a1083248c9d5c5dac23f368b90d/knowledge/evidence/2026-12-17_v0.5-EXP720.md).

The edge objects after an embedded support face also contain four names each. In 168 sketches, all 672 names select the exact earlier support edges in the saved FIN order, including its first edge. The following local words run from 2 to 5 and do not match native edge or FIN IDs. Correcting these objects reaches the literal `moOneContour_c` declaration; EXP-722 reads its first counted edge set and box. [EXP-721](https://github.com/blussyya/sldprt-research-dump/blob/f5051296ba5fcc61ba1172ba144caf405c13cb7e/knowledge/evidence/2026-12-17_v0.5-EXP721.md).

The first `moOneContour_c` holds three named edge references and one box. The names in all 168 parts link to their indexed sketch, but the trim words cannot be substituted for P numbers or segment IDs to close the contour. The box center and diagonal match one independently closed triangle in 96 sketches and two in 16; 56 have no match among the tested three-line regions. EXP-724 reads the later contour branch and chooser copy order. [EXP-722](https://github.com/blussyya/sldprt-research-dump/blob/f9887379033690728001e08d8970d74c1a84e600/knowledge/evidence/2026-12-17_v0.5-EXP722.md).

The other five sketches reach the contour box after two adjacent `sgAnglDim` records each. Modes 2 and 3 store identical value bits and line handles. Eight records match the supplementary line angle within 10⁻⁹ radians. Both records in the fifth sketch request a line slot outside its checked list, so its angle is unresolved. [EXP-723](https://github.com/blussyya/sldprt-research-dump/blob/ecbe3bb382454558d20b283f0337043d819e645d/knowledge/evidence/2026-12-17_v0.5-EXP723.md).

The later sketch placement repeats the hidden plane's rotation and translation numerically in all 173 checked parts. The differing components are signed zeros. The counted chooser copies 285 boxes and refers back to the open profile object that matches the separate feature index. Within the checked forms, selector 100000 preserves the inline box order and 100001 reverses the pair. The following profile fields remain open. [EXP-724](https://github.com/blussyya/sldprt-research-dump/blob/0ec5765f2d8ead23cb35968368d2cd718a906177/knowledge/evidence/2026-12-17_v0.5-EXP724.md).

The profile's 285 left-trim keys match the selected contour keys in chooser order across all 173 checked profiles. Each selected contour repeats its one left key on all three edges. The right keys do not give a complete copy of either saved segment-number column. The counted name lists end at a literal `moICE_c` object. [EXP-725](https://github.com/blussyya/sldprt-research-dump/blob/5c5a8d0f89716b8ac940f2d0125b3973c2e3dde3/knowledge/evidence/2026-12-17_v0.5-EXP725.md).

All 1,004 checked `moICE_c` declarations across 16 save codes open at the indexed extrusion node. The ResolvedFeatures tag identifies the exact node in 950 cases; the independently stored configuration tag identifies the other 54. In the 173 sequential replays the extrusion's sole child points to the preceding typed profile. This checks the node and child, not the extrusion's body scope or end conditions. [EXP-726](https://github.com/blussyya/sldprt-research-dump/blob/48741b33d4c260f4b5bc926cd149d945b2ee1e57/knowledge/evidence/2026-12-17_v0.5-EXP726.md).

Matching ICE scope side names against sketch P numbers gives 169 opposite-face candidates. A separate segment-ID test resolves the four P misses to the sketch support itself. In 108 of the 169 P matches the secondary IDs also pass, but name the support instead of its opposite. The two candidates are on the same body and have the same checked forward FIN order. The other 61 cases match only by P number. [EXP-727](https://github.com/blussyya/sldprt-research-dump/blob/1807d861831dc33b9f2f296431a04eaa4806ab8f/knowledge/evidence/2026-12-17_v0.5-EXP727.md).

The ICE node evidence also maps 260 previously unassigned bytes from 20 original class declarations. The original atlas now has 13,343,175 extracted bytes outside mapped ranges, of which 6,689,177 are in ResolvedFeatures. This changes class coverage, not geometry or archive closure. [EXP-728](https://github.com/blussyya/sldprt-research-dump/blob/a5f97bedfc1a44ee2847f405411a119e7dcb700c/knowledge/evidence/2026-12-17_v0.5-EXP728.md).

The scope's stored topology word is zero in these 173 parts, so it does not distinguish the two faces. Keep both in the 108 ambiguous cases. [EXP-736](https://github.com/blussyya/sldprt-research-dump/blob/d56e1634d4a5ab12f7a16ef0cefdf7c370b2dba9/knowledge/evidence/2026-12-18_v0.5-EXP736.md).

The primary ICE chooser number names the child sketch's P segment in all 173 checked cases. Native history faces project to both endpoints of those segments at 1 nm; none matches in the checked pre-cut body. The 16 competing segment IDs that select different lines produce no exact projections. [EXP-729](https://github.com/blussyya/sldprt-research-dump/blob/9f4c8ce6c0210111d81b2d9ed3d168122d10ac94/knowledge/evidence/2026-12-17_v0.5-EXP729.md).

In the 61 ambiguous P8 cases, the named earlier sides P2/P3 and near/far caps narrow the projection to one native face and state. Compare the four FIN neighbors against the earlier planes at 1 nm, rather than assigning the raw topology word to a native ID. [EXP-730](https://github.com/blussyya/sldprt-research-dump/blob/4e6332357dba177a86baa0833007ebbfb4e11509/knowledge/evidence/2026-12-17_v0.5-EXP730.md).

The hidden sketch plane carries a typed component, a face and five linked names. Across 173 checked planes those objects identify the independently matched earlier support at 1 nm. The short wrapper allocates 13 object indices; the literal form adds one class index. Reading them restores 1,660 direct references to the two earlier ICE chooser face lists. [EXP-731](https://github.com/blussyya/sldprt-research-dump/blob/0f0e0673ffe62fe6f41ecc9b9934613b791231fe/knowledge/evidence/2026-12-17_v0.5-EXP731.md).

The four derived chooser cases add 40 direct references when child names are visited after their parent. In save code 9000 a four-byte field precedes the typed ICE from-end object; save code 11000 uses eight bytes. The two widths lead to the exact next indexed sketch in 169 parts. [EXP-732](https://github.com/blussyya/sldprt-research-dump/blob/e928a1c80d6f53eb91a073bfc4b8fcc44cddfe03/knowledge/evidence/2026-12-17_v0.5-EXP732.md).

The four derived cases use a two-byte shorter zero field on the last chooser face. The following box repeats its centre and diagonal in a second record, bit for bit. This reaches the next indexed sketch in all 173 tested ICE records. It does not close the containing archive or match the boxes to a specific native solid. [EXP-733](https://github.com/blussyya/sldprt-research-dump/blob/1f1ccabcffaed690436a497854abd42b9e32ecad/knowledge/evidence/2026-12-17_v0.5-EXP733.md).

The next indexed sketch has 511 checked receiving points that match unique native vertex pointers on the earlier support loops at 1 nm. In all 216 two-source wrappers, the long row with a signed −1 trailer names the preceding ICE feature. [EXP-734](https://github.com/blussyya/sldprt-research-dump/blob/d342219068d2151f8e1e02a23b4b90279b01a35f/knowledge/evidence/2026-12-18_v0.5-EXP734.md).

Three f64 values after four counted display strings have unit norm within 1e−12 in 1,300 original records and 9,536 held-out Net records. That assigns 31,200 original bytes. The vector is usually planar; its native entity and display owner remain unassigned. The atlas now leaves 13,311,975 extracted bytes outside mapped ranges. [EXP-735](https://github.com/blussyya/sldprt-research-dump/blob/c3dce8d83b39ecaf0c5b55be9e98d2c35511abae/knowledge/evidence/2026-12-18_v0.5-EXP735.md).

The four derived cases have eight receivers with a 50-byte header instead of 52. Their signed sentinels and `Vertex` string move back by two bytes. The shorter form exposes four later ordinary receivers, making 12 new exact native-loop matches and 523 independently checked receiver bounds. These records stop at later wrapped edges. [EXP-737](https://github.com/blussyya/sldprt-research-dump/blob/2ff987f915e7f3f7b816c553132e3b96e7fed274/knowledge/evidence/2026-12-18_v0.5-EXP737.md).

For the 511 original next-sketch receivers, each of 702 checked native states has exactly one assignment of the three names to distinct incident faces. The face pointers remain the same across all checked states in 328 cases. The other 183 have different valid faces in two states. The signed rows project to the same source line by both columns; the state and that identifier choice remain open. [EXP-738](https://github.com/blussyya/sldprt-research-dump/blob/006a359efe55e7e20613e71e748958a0c10d0faf/knowledge/evidence/2026-12-18_v0.5-EXP738.md).

The first word after a copied feature link cannot be assigned from a sketch-number lookup alone. In 1,034 original and 3,843 earlier held-out records, both columns match different entities in the indexed sketch. The document context is nonzero and unresolved in every checked record. These comparisons did not change the atlas. [EXP-739](https://github.com/blussyya/sldprt-research-dump/blob/0317b6b4cfe147549172f750970e5ddd1b56128d/knowledge/evidence/2026-12-18_v0.5-EXP739.md).

The original configuration table folder reaches the next exact indexed sketch in 40 configurations across five files. Its 39 design-table children end at their typed node. The enclosing footer then accounts for the intervening bytes. The atlas adds 926 original bytes and leaves 13,311,049 extracted outside mapped ranges. No containing archive closes. [EXP-740](https://github.com/blussyya/sldprt-research-dump/blob/054d184c3c8f1777873dc197a3ff8a2f31904afb/knowledge/evidence/2026-12-18_v0.5-EXP740.md).

Six original imported base-body records repeat their exact indexed feature name in a counted CString after the typed P-mark. Three continue to the next indexed feature; three reach the extracted stream end after zero padding. The atlas adds 252 original bytes and leaves 13,310,797 extracted outside mapped ranges. [EXP-741](https://github.com/blussyya/sldprt-research-dump/blob/2fe745c75f2803b4a0b70d1d99e20fa45e7f711d/knowledge/evidence/2026-12-18_v0.5-EXP741.md).

All 993 records in two original imported-face tables point to a unique native face through the `SW_INTERNAL_BODY_NAME` attribute on the same configuration's LocalBodies. One table covers all 946 faces of its solid, and the other covers 47 of 675. The record's raw topology word is zero. The atlas accounts for 133,628 additional original extracted bytes, 131,636 of which remain semantically unknown, and identifies the owners of 75,544 already bounded GUID bytes. [EXP-742](https://github.com/blussyya/sldprt-research-dump/blob/5b1a3afba370c38a432a9c36cbedf33b15bc7c6b/knowledge/evidence/2026-12-18_v0.5-EXP742.md).

The native `FACE_ID_2001` attribute supplies a distinct ordinal for all 1,621 faces in the two imported solids. All 5,115 related-face numbers in the larger archive table select the owner or a neighbor across a reciprocal FIN. In 931 records the number set covers the owner and all its neighbors; 15 omit faces. Of the two tables in EXP-742, only the 946-record table follows descending ordinal order. The atlas assigns meaning to 20,108 already bounded bytes and leaves the original outside count at 13,177,169 extracted bytes. [EXP-743](https://github.com/blussyya/sldprt-research-dump/blob/74da86afe254fec410fe02a9e094f3ec38c59d92/knowledge/evidence/2026-12-18_v0.5-EXP743.md).

The same-configuration LocalBodies test finds 2,000 distinct native face owners and 190 body owners among counted feature-archive GUID strings in 15 original files (save codes 10000 through 17000). It leaves 36 strings unmatched. Neither held-out corpus supplies an eligible LocalBodies comparison. The atlas assigns 90,896 already bounded bytes to the checked owner roles. [EXP-744](https://github.com/blussyya/sldprt-research-dump/blob/89bf54fd6c82630fbc1895d49d592aa97a66839e/knowledge/evidence/2026-12-18_v0.5-EXP744.md).

Another 22 counted imported-face tables cover all 948 faces of their matching native bodies across three original files. One save-16000 file uses ascending, nonconsecutive `FACE_ID_2001` values in twelve multi-face tables; the six other save-16000 tables and the 15-face save-17000 sibling use descending ranks. The ranges stop at the final face GUID. The atlas adds 35,888 original extracted bytes and leaves 13,141,281 outside mapped ranges. [EXP-745](https://github.com/blussyya/sldprt-research-dump/blob/3f55852c36da71ae1e53c8c36e8a20d80592179b/knowledge/evidence/2026-12-18_v0.5-EXP745.md).

The 15-face save-17000 sibling names its owner and both FIN neighbors in every row. All 45 source IDs match the indexed feature; none of the stored seconds matches that feature's indexed creation second. In the 933 save-16000 records, the nonzero short-word count equals all native FINs plus one in 917 cases and one loop's FINs plus one in the other 16. This does not identify the short objects or the loop selector. All 948 release suffixes agree with both creation and last change on the indexed feature. The atlas assigns roles to 9,570 already bounded bytes. [EXP-746](https://github.com/blussyya/sldprt-research-dump/blob/19a495bcdcc47bca9412441308854ccec494b3a4/knowledge/evidence/2026-12-18_v0.5-EXP746.md).

Eight imported tables repeat their indexed feature name after the final face GUID. Six reach the next feature node and two reach the stream end. A fixed 62-byte footer in one original file reaches the next indexed node after all 15 tables. Those fixed words remain unassigned. The atlas adds 1,906 original bytes and leaves 13,139,375 extracted bytes outside mapped ranges. [EXP-747](https://github.com/blussyya/sldprt-research-dump/blob/1339ddef442ca574cc219732d41effe481083af5/knowledge/evidence/2026-12-18_v0.5-EXP747.md).

The native primary Partition supplies a unique same-configuration owner for 426 original GUID strings, 1,433 earlier held-out strings and 2,842 Net strings. Every match uses the exact `SW_INTERNAL_BODY_NAME` attribute without using the display mesh. No original matched offset overlaps the LocalBodies joins in EXP-744. The atlas assigns roles to 32,376 already bounded original bytes. Missing GUIDs may refer to earlier states or other record families. [EXP-748](https://github.com/blussyya/sldprt-research-dump/blob/973106578729657aee880926b8d2db5bff874a5f/knowledge/evidence/2026-12-18_v0.5-EXP748.md).

Same-configuration delta replay finds consistent earlier native owners for 301 original feature GUID strings without a direct owner in either checked source: 194 faces and 107 bodies. Seventy-nine strings recur across several stages with the same native owner, face ID where present and body index. This does not identify the intended stage or certify equal geometry across stages. The atlas assigns roles to 22,876 already bounded bytes. [EXP-749](https://github.com/blussyya/sldprt-research-dump/blob/70d69ac6f1cd7726e237ed12e5ce0a9be5ea512d/knowledge/evidence/2026-12-18_v0.5-EXP749.md).

Among the 19 original files whose display reader returns no faces, the native reader builds 1,901 faces in 17 files: 92 named LocalBodies sections and three bodies in the two remaining primary-only partitions. The 15 solid and 80 sheet bodies pass 136,307 graph checks. Two other files have no faces in either checked native source. The test does not select the active output bodies or compare triangle exports. [EXP-750](https://github.com/blussyya/sldprt-research-dump/blob/5683911b3e07aa75faa9b76a352742cae7b9d8ca/knowledge/evidence/2026-12-18_v0.5-EXP750.md).

Two cached display positions match the same earlier indexed sketch in seven original and 3,324 Net records at 1 nm. In Net they identify 1,480 unique sketch segments, of which 19 have a saved unit vector that is not perpendicular to the pair. No shifted or translated comparison matches. The geometry check does not decode an archive pointer. A fixed f64 value of −1 appears in all 10,836 records and stays semantically unknown. The original atlas adds 10,736 bytes and leaves 13,128,639 extracted outside mapped ranges. [EXP-751](https://github.com/blussyya/sldprt-research-dump/blob/aa5594e081c9f4d4e783a15d807e0b772eb39574/knowledge/evidence/2026-12-18_v0.5-EXP751.md).

The checked save-6000 through save-9000 integer-dimension form has a zero word before the value. The checked save-5000 and 10000-and-later forms read the value directly. The chosen width agrees with active Keywords in 77 of 78 comparisons. In one original part, native cylindrical stations independently match stored counts 30, 25 and 60 in three configurations. The active fourth configuration still stores 60 but has seven stations in its checked group. Do not use the stored count to select output bodies. [EXP-752](https://github.com/blussyya/sldprt-research-dump/blob/7c2fb0b91b95e90c708486b6a24a86b12616221d/knowledge/evidence/2026-12-18_v0.5-EXP752.md).

Two changed words in the linear-pattern record of `c613782b` are configuration-local `moAtom_c` references. Indices 85 and 86 swap between configurations, but their resolved atom IDs are always 108 and 107 in that order. The replay matches 71 independently counted atoms in four configurations. The third differing word, 669 versus 754, does not acquire a role from the atom check. The atlas adds 16 original bytes. [EXP-753](https://github.com/blussyya/sldprt-research-dump/blob/bc7149817e2959240f329bdb982e90d7958e22d9/knowledge/evidence/2026-12-18_v0.5-EXP753.md).

The indexed pattern in `c613782b` uses a preloaded `moPMarkRecord_c` tag identified independently from its configuration's counted annotation views. All four mark records have the checked zero-entry shape and end at two counted object lists. The leading word increases from 669 to 754 between configurations 2 and 3. Six indexed features share that increase of 85 and one other paired feature rises by 29, so the pattern comparison does not identify a suppression field. The atlas adds 312 original bytes, of which 248 remain semantically unknown. [EXP-754](https://github.com/blussyya/sldprt-research-dump/blob/7103a343fc2502e82cbaaa0e59f97ff89428a0e1/knowledge/evidence/2026-12-18_v0.5-EXP754.md).

## Exact volume

See [exact volume](../export/exact-volume.md). Against SolidWorks' STEP on the 49 controlled models
the worst difference is 5.6e-15 relative, and against hand-worked values on 24 files it's 4.3e-15
([EXP-076][exp076]).

## Online sample

The 141 openly licensed parts in `test files online/` (saved 2007 to 2026) are checked with
[`tools/resolve-sweep.js`](../tools/resolve-sweep.js) ([EXP-086][exp086], last run
[EXP-103][exp103]). This section used to say 139. The folder holds 141, and EXP-086's sweep file has 140
(`f666f342` is missing). Where 139 came from isn't recorded (corrected 2026-11-22).

| check | result |
|---|---|
| Exact B-rep resolves | 134 of the 136 real parts (141 files) |
| ...with every fitted curve and surface within 1e-8 m of it | 130 of them. Over it: `f0b9a118` (4.49e-4 m) and `0739c559` (1.57e-4 m), each with a vertex far outside its tolerance, so their exact STEP export refuses. `3c4752f1` (2.53e-8 m), two edges where a blend touches a plane. `82981f2a` (surface 1.54e-8 m), four blends whose spines run to a T limit, where the exact spine can't be found to 1e-8 m. Since EXP-103 the fitter checks 8 more points per interval and counts a pinned end's gap to its vertex. Before that, this row listed `3c4752f1` 3.95e-8, `2e6e140a` 2.7e-8 and `f0b9a118` 1.6e-8 m. `2e6e140a` is within now. The vertex gaps on `f0b9a118` and `0739c559` were there before but weren't counted. Earlier still, this row claimed all of them were within. |
| Files in `not-a-part/`, which aren't SolidWorks files at all (4 are STEP text, 1 is undecodable text; found by the EXP-112 blind check, earlier listed as parts with no partition stream) | 5 |
| Parts that still stop | 2: `2f121983` (a blend spine on two offset swept surfaces) and `f666f342` (doesn't finish in 2,400 s). `82981f2a` (head_back) resolves in about 14 minutes |

The code-7000 sample also supports a forward check on two B-spline
faces in one part. With the step calibrated from one saved edge per
face, the predicted grid gives 3,193 exact positions out of 3,200 on
the other edges. The predicted native midpoint rows match all 3,197
saved parameter pairs and 3,191 saved position triples bit for bit.
This does not recover the step from a meshless file.
See [EXP-421](https://github.com/blussyya/sldprt-research-dump/blob/9ff5bc9311ea6adf02998401f08439e75ab20a4a/knowledge/evidence/2026-12-17_v0.5-EXP421.md)
and [EXP-427](https://github.com/blussyya/sldprt-research-dump/blob/0443573266c39bedbc36a78a09374a74ff56d209/knowledge/evidence/2026-12-17_v0.5-EXP427.md).

## Copied feature documents at save codes 9000 and 11000

The configuration archive resolves all 936 selected copied feature links
in 173 earlier held-out parts to their own saved document and configuration.
The checks cover 660 links at save code 9000 and 276 at 11000. Both
configuration manager streams confirm the matching ID, and the saved
document and path basename agree with the part node. These checks do not
identify the sketch segment or native edge, or close either whole archive.
See [EXP-755](https://github.com/blussyya/sldprt-research-dump/blob/65a01c5174f2ad02bfa382dfba46f0239708ee04/knowledge/evidence/2026-12-18_v0.5-EXP755.md),
[EXP-756](https://github.com/blussyya/sldprt-research-dump/blob/6bf113e17035984b4daca2eaa7f586f49bb3f69a/knowledge/evidence/2026-12-18_v0.5-EXP756.md) and
[EXP-757](https://github.com/blussyya/sldprt-research-dump/blob/864913ada8f7027615481258b3721a95ca5815a8/knowledge/evidence/2026-12-18_v0.5-EXP757.md).

The wider earlier set verifies the same document and configuration for
8,025 of 9,737 compared links, including those 936. The verified links
come from 203 parts. The reader has not checked 717 links at save code
10000, and 995 more do not resolve at 9000 or 11000.
See [EXP-758](https://github.com/blussyya/sldprt-research-dump/blob/0fd4fd2dbd03994360b46f07928c8dcd8ceb8ca2/knowledge/evidence/2026-12-18_v0.5-EXP758.md).

## Original configuration object sequences

At save codes 9000 and 11000, 30 checked original configuration streams
from five parts reach their byte ends. Each final object index matches
the first index in the feature archive it precedes. Independent readers
and extraction maps agree on the counted atoms, ghost records and views.
Some payloads remain unassigned, including the legacy mark block. This
does not close the feature archives or test model geometry.
See [EXP-759](https://github.com/blussyya/sldprt-research-dump/blob/39cee59755885922666e9d49d05064dfb8ae98f0/knowledge/evidence/2026-12-18_v0.5-EXP759.md).

## Original custom reference planes

For 12 code-11000 custom planes in two parts, the `moRefPlnData_c`
origin and normal match their own indexed `LWDATA` plane by bits.
The rotation and translation agree within 1e-12 in matrix components
and 1e-12 m, respectively. A clear flag omits the rotation matrix and
uses the identity. The final 66 bytes per object and the native source
geometry that defines the plane remain unassigned.
See [EXP-760](https://github.com/blussyya/sldprt-research-dump/blob/92bdd1495938b999e8f50a16c82293ea07f3f458/knowledge/evidence/2026-12-18_v0.5-EXP760.md).

## Earlier native faces of original legacy profiles

All 27 code-9000 profiles from two parts match one earlier native face
each. The four stored segments match both endpoints at 1 nm in their
own configurations. None matches a final face or a plane shifted by
1 µm. The 54 word-0 stored distances match the local point slots at
the same bar, while none of the paired word-1 values does. The
20-byte profile footer reaches the separately indexed extrusion in
all 27 cases. The evidence does not supply a general native history
selector or a decoder for the following extrusion.
See [EXP-761](https://github.com/blussyya/sldprt-research-dump/blob/8d8b0cf6e67b94b86028d8f577e20ab9358d410b/knowledge/evidence/2026-12-18_v0.5-EXP761.md).

## Native cap names in original legacy extrusions

Across 27 code-9000 extrusions, the main chooser's end 0 follows the
earlier sketch-plane cap's FIN order and end 1 follows the opposite
cap's FIN order. The projected endpoints agree at 1 nm. P numbers
reproduce all 54 directed cycles; the second segment ID column
reproduces 50. The main boxes all point to the named extrusion,
but only 6 of 27 match the selected earlier body's center and
diagonal within 1 nm. Each part repeats one box across its checked
configurations. Do not use that box to select active geometry.
See [EXP-762](https://github.com/blussyya/sldprt-research-dump/blob/71fdcd3faeae4216fa5c5b84ebdec306ea28b2fd/knowledge/evidence/2026-12-18_v0.5-EXP762.md).

## Legacy extrusion depth magnitude

In 27 code-9000 extrusions, the positive f64 in the typed
`ParallelPlaneDistanceDim_c` length parameter matches the earlier
native cap separation by bits after taking its magnitude. Only two
agree with the signed separation along the sketch-plane normal.
The value alone does not determine the direction or other end
conditions. [EXP-763](https://github.com/blussyya/sldprt-research-dump/blob/b1f69cd67b7642e6ded91bf0176dea7e7167112d/knowledge/evidence/2026-12-18_v0.5-EXP763.md)
adds the 27 checked scalars to the byte atlas.

## Fixed reference-plane frames

Across 595 literal `moFixedRefPlnData_c` records and 15 save codes,
the normal matches column three of the right-handed rotation and
the translation equals the negative transpose applied to the origin.
A clear flag uses the identity. In 501 records a later placement
repeats the transform by bits and follows it with a scale of 1.
The intervening bytes and the geometry that defines each plane are
unassigned. See [EXP-764](https://github.com/blussyya/sldprt-research-dump/blob/154d7a3d96efd7d7e485cdb666fb4ec274e4cf32/knowledge/evidence/2026-12-18_v0.5-EXP764.md).

## Code-10000 configuration archives

Eighteen earlier code-10000 configuration streams reach both their
byte ends and the first index in their own feature archives. The
counted views and real light objects are part of that walk. A
separate configuration supplies the registered same-document and
same-configuration object for three copied links. Of 714 targets
local to the feature archive, 591 now resolve to the live document
object in the first extrusion. The last 123 and the native edge
identities remain open. See [EXP-766](https://github.com/blussyya/sldprt-research-dump/blob/0be80e5b159a360455a34c546999ce6034dc583e/knowledge/evidence/2026-12-18_v0.5-EXP766.md). The 195-byte final manager still has unassigned
fields. See [EXP-765](https://github.com/blussyya/sldprt-research-dump/blob/5d7f61ff4668773d26b87567ee298f70639ba2d5/knowledge/evidence/2026-12-18_v0.5-EXP765.md).

### Four code-10000 configuration variants

Four more configuration streams reach their exact byte ends and the
independently stored first feature index. All 22 namespaces required by
the local copied links now close across 634,512 extracted bytes. Both
configuration maps reproduce the checked counts and indices. Two mark
records use version 57, with a 193-byte prefix before one typed annotation
view. Its meaning is unknown.

Those checks establish the configuration namespaces, not the feature
references. See [EXP-767](https://github.com/blussyya/sldprt-research-dump/blob/70dcdd75fa9908ca0c01b86d3036a44780b8f7ed/knowledge/evidence/2026-12-18_v0.5-EXP767.md).

### Local document links at save code 10000

All 717 selected links now resolve to the same document and active
configuration. In 22 checked feature archives, 714 use the document
object allocated by the first extrusion. The other three use a preloaded
object. The alternate cabinet has a literal closing-note class with 20
opaque bytes between opening and self references. The ordinary form has
24 bytes. The live document target does not select the native edge.
See [EXP-768](https://github.com/blussyya/sldprt-research-dump/blob/1b924960b8d3019aade6e0b3dc9054d6504de2a9/knowledge/evidence/2026-12-18_v0.5-EXP768.md).

### Native source body for a linear-pattern matrix scope

The four checked save-code-18000 matrix helpers point to a body scope
with atom 111. The copied source names extrusion 139. In 28 native
states, one body has both values as its atom and last-modifying feature.
All 26 trimmed faces agree at 1 nm across those bodies. Configuration 3
retains this geometry in earlier states but not its final state.

The 12-word array repeats unchanged. Native groups with 12 cylinder axes
belong to different atoms. The array does not yet identify individual
transforms. See [EXP-769](https://github.com/blussyya/sldprt-research-dump/blob/63166ba559b4ba2af4615ae3e7ce52e68c01364b/knowledge/evidence/2026-12-18_v0.5-EXP769.md).

### Two matrix scopes on one native body

The code-16000 scopes in `4803f393` carry atom pairs (127, 127) and
(132, 127). Those atoms occur in different earlier states of one native
body, with 11 and 16 faces and last modifiers 493 and 527. Seven planes
keep their face IDs and analytic supports at 1 nm. Only one keeps all
its trim loops. Both configuration maps reproduce the scope offsets
and native checks. See [EXP-770](https://github.com/blussyya/sldprt-research-dump/blob/dd0089dab08c3525c89a792d9c13ef4356788485/knowledge/evidence/2026-12-18_v0.5-EXP770.md).

### Reference to an earlier sheet face

In `d0d61cde` the move/copy sheet scope reuses the face allocated by
a literal surface-body object earlier in the same feature. The two
79-byte component bodies are identical. Their atom 118 identifies a
single planar sheet whose four trim edges match at 1 nm in the final
state and three earlier states. The local archive index does not map
directly to a native face number. See [EXP-771](https://github.com/blussyya/sldprt-research-dump/blob/e6ab140b5af9ca4e2e21cc365508af103a1d403c/knowledge/evidence/2026-12-18_v0.5-EXP771.md).

### Three sheet copies from a saved move/copy transform

In `d0d61cde`, the column-major rotation and translation reproduce
the trim edges of output atoms 119 through 121 with matrix powers 1
through 3. The separately stored axis and angle give the same result:
all 36 edges match at 1 nm across three native states. The saved
ordinals 0 through 2 match the ordered output atom list in this scope.
A 1 µm pivot shift or the row-major reading matches no complete copy.
The test does not establish other layouts or original tessellation.
See [EXP-772](https://github.com/blussyya/sldprt-research-dump/blob/cdf31e9e35c7847d9227d4319e21e43be8906846/knowledge/evidence/2026-12-18_v0.5-EXP772.md).

### Coordinates in two network-blend selector groups

In `d0d61cde`, four nonzero primary point slots match two complete
endpoints on each of native sheet edges 7 and 8 at 1 nm. Selector 1
selects edge 7 and selector 2 selects edge 8 in these records. Both
edges agree across four native states. Eight alternate records and
two zero point slots are unassigned. A later tail contains points
on both edges, so a coordinate search alone does not select the
source edge. See [EXP-773](https://github.com/blussyya/sldprt-research-dump/blob/693a37237c11ed83206414dbda953cd4de183d26/knowledge/evidence/2026-12-18_v0.5-EXP773.md).

### Constructing a sheet from an archived 3D sketch

One checked 3D sketch in `d0d61cde` gives eight stored points and nine
lines. Its two contour chains name P12 and P11 and give directed
endpoint handles. The two rails and the saved copy transform construct
the source sheet and all three copies without native vertices or
display data as construction inputs.

All 52 checked trim edges agree with native geometry at 1 nm across
13 sheets in four states. All 104 endpoint comparisons match in
float32 in metres and millimetres; 28 match in float64. This tests
one planar sheet family, not general lofts, triangle splits, normals
or ordering. See [EXP-774](https://github.com/blussyya/sldprt-research-dump/blob/33cc196c28be67941a1b570faa60b0d52e27d205/knowledge/evidence/2026-12-18_v0.5-EXP774.md).

### Literal body scope atoms across save codes

The first component word resolves to a unique native body of the
expected type in 212 of 216 checked literal scopes over 16 save codes.
Only six match a final body; 206 only match earlier states. The second
word resolves in 209 scopes. In 25 scopes the body carrying the first
atom has different face counts in different states. Read the atom as
body context, not as a snapshot selector. See [EXP-775](https://github.com/blussyya/sldprt-research-dump/blob/cbabf341f5f5c77563080cee544dfd08f65765ae/knowledge/evidence/2026-12-18_v0.5-EXP775.md).

### Versioned 3D sketch point arrays

A checked counted-point layout reads 423 positions in 30 indexed
3D profiles over ten save codes. The later accepted form has eight
zero bytes before the coordinate marker; the earlier form does not.
Of the positions, 199 match a native or ghost vertex in the same
configuration at 1 nm, including 112 nonzero positions. A 1 µm X shift
matches none. The positions do not establish native vertex identity
or the following curve layout. See [EXP-776](https://github.com/blussyya/sldprt-research-dump/blob/51614678388fe33e099a84d4d57a32f800772120/knowledge/evidence/2026-12-18_v0.5-EXP776.md).

## 3D profile curve endpoints

Six 3D profiles at save codes 7000 and 18000 store two endpoint slots per curve.
Both endpoints match one native edge at 1 nm for 22 of 24 rows, including all four
later rows. All 22 matches occur in earlier states of their own configuration;
13 also occur in the final state. The four later rows copy the endpoint triples
bit for bit. The same ordinary line misses in both older configurations. The
slots do not identify a unique native edge or describe the interior of a curve.
[EXP-777](https://github.com/blussyya/sldprt-research-dump/blob/bd4506929aac92b61f685808187062dd3140fc7f/knowledge/evidence/2026-12-18_v0.5-EXP777.md)
gives the offsets and the 1 µm shift check.

## Linear display lengths

For the checked 310-byte display form, read two f64 anchor triples at offsets 56 and
104 after the four strings. Each triple has a bit-exact copy 24 bytes later.
The XY distance perpendicular to the stored vector matches the linear dimension
at 1 nm for 258 original records with PMI and 46 separate Net records with
indexed parameter values. Direct 3D distance misses one original record.
[EXP-778](https://github.com/blussyya/sldprt-research-dump/blob/4ac04e20ef77069bfd462065739480a3d48e7eb9/knowledge/evidence/2026-12-18_v0.5-EXP778.md)
gives the scalar offsets and controls. The coordinate frame and native edge
ownership are still open.

## Cached radius, diameter and angle values

The f64 at byte 298 after the four-string block copies the checked named parameter
bit for bit in 81 original records and 35 Net records. Radius and diameter also
copy the length at byte 40. Angle records in this sample do not. Byte 274 holds
another copy in a subset. Nineteen original records with a shorter gap from the
parameter to the vector do not copy it at byte 298.
[EXP-779](https://github.com/blussyya/sldprt-research-dump/blob/fa507d6315c89129bb5e3f91e6060eb6b67ff682/knowledge/evidence/2026-12-18_v0.5-EXP779.md)
lists the offsets by form. The reference geometry is still open.

## Source of four 3D curves

In four configurations of the checked code-18000 part, the saved curve endpoints
match native edge 110 on body atom 101 from an earlier state. Both the copied
feature names and that body's last modifier identify extrusion 57. Three curve
records reuse a preloaded document and the fourth writes an inline one. Both
documents name the part; neither saved configuration name matches either current
configuration index. A repeated value of 110 also appears in 16 older curve
records where it does not identify the edge.
[EXP-780](https://github.com/blussyya/sldprt-research-dump/blob/dd1aec1636696c6994fe69f2374009fd1ff55bf9/knowledge/evidence/2026-12-18_v0.5-EXP780.md)
describes the source checks and the scope limits.

## Copied links to preloaded documents

In six checked feature archives, 11,163 copied link slots resolve to a typed
document object with the correct path and part title. The saved context names the
owning active configuration in both managers for 9,438 links. The remaining 1,725
resolve to the current document with a configuration name absent from both
indexes. A further 1,560 links of the same class in these streams are unproved.
[EXP-781](https://github.com/blussyya/sldprt-research-dump/blob/ca10c91310c70ad6e7e8877bec5e7559c70b4e26/knowledge/evidence/2026-12-18_v0.5-EXP781.md)
reports the counts by part. The slot alone does not select native geometry.

## Two code-7000 configuration archives

Both configuration archives of the checked legacy part replay to their physical
ends, covering 60,310 bytes with some fields still unassigned. The feature reader
continues those actual namespaces and allocates local document slots 388 and 385.
Those slots resolve 612 copied links and 16 spatial curve links. Both documents
name the current part and configuration 0, including the one in the
configuration-1 feature stream. The feature prefix stops in the first
solid-body folder at byte 2720.
[EXP-782](https://github.com/blussyya/sldprt-research-dump/blob/551ab51a4b42177b51a732cceb5f9495ad4332c8/knowledge/evidence/2026-12-18_v0.5-EXP782.md)
gives the archive boundaries and checks.

## Earlier solids in a legacy cut list

A seven-member list in each code-7000 configuration names seven separate earlier
solid bodies, not the final body. Across the matching snapshots, 336 vertex triples
and 246 face signatures agree by bits. The comparisons include the oriented trim
loops and the parsed plane, cylinder, line, circle and trimmed-curve data.
The solid-folder replay reaches the equation folder at byte 7128.
[EXP-783](https://github.com/blussyya/sldprt-research-dump/blob/653401b9577e4f7a05310d711b845ae7c770041d/knowledge/evidence/2026-12-18_v0.5-EXP783.md)
gives the atom IDs, source features and comparisons. It does not test display
triangulation.

## Default planes and the Origin point

Both code-7000 archives store the same three default-plane frames as their
separate LWDATA streams, by bits. Each Origin sketch creates an empty
`suObList` that still takes an archive index. The first ordinary sketch names
feature 5, point slot 0, and the matching one-vertex ghost body in its own
configuration. Its typed dimension lists close, but stored values do not
always match the current sketch. One radius and ten distance or angle records
per configuration agree with the independent geometry check.
[EXP-784](https://github.com/blussyya/sldprt-research-dump/blob/657be1a967bf6f67a2939382f59c36b034c68ec5/knowledge/evidence/2026-12-18_v0.5-EXP784.md)
gives the field widths and controls.

## Legacy sketch display copies

Both first ordinary code-7000 sketches close at byte 30105. Each stores nine
typed displays. The little-endian f64 at favorite −12 matches the checked
sketch scalar in all eighteen records. The two extension-line indicators in
each archive name that same live sketch. Its placement matrix matches plane 3
from LWDATA, and its three-member chain keeps the order 3, 2, 1; the outer
endpoints do not share a slot.
[EXP-785](https://github.com/blussyya/sldprt-research-dump/blob/382c06b9b71d2c0847d15b1b79790baa916c26f3/knowledge/evidence/2026-12-18_v0.5-EXP785.md)
records the controls and the two unresolved relation references.

## Legacy sheet template values

Both code-7000 sheet-metal template records close at byte 37484. Their radius
and preloaded thickness are each 1 mm. The parallel-plane dimension references
the same configuration's thickness object, whose f64 follows an extra zero u32.
The following base flange, feature 80, references sketch 22 and is the last
modifier of the first native solid. Six coaxial cylinder pairs from those
native states agree with the template thickness within 1 nm. Four pairs
also have exact 1 mm inner and 2 mm outer radii, so the template radius
alone does not distinguish the bends.
[EXP-786](https://github.com/blussyya/sldprt-research-dump/blob/6565ef9816e0f0a5e13b6e9a8a22e6ae68649cee/knowledge/evidence/2026-12-18_v0.5-EXP786.md)
gives the corrected read and the native comparison.

## Legacy bend centres and angles

All three bend children in both code-7000 base flange nodes point to their
own source sketch. Their six archived centres each match one native
coaxial cylinder pair by bits. The angle measured from twelve trim loops
matches the stored angle to within 1 nrad; the first stored rotation gives
the signed angle by bits. The radius parameter names the outer cylinder in
the two small bends and the inner cylinder in the larger one. The angle
display uses the outer radius in all three cases.
[EXP-787](https://github.com/blussyya/sldprt-research-dump/blob/124fb2d81956d1096523c36645a5b4b73f134891/knowledge/evidence/2026-12-18_v0.5-EXP787.md)
gives the centre offsets, owner checks and controls.

## Legacy flange depth and derived edges

Both code-7000 base flanges end at byte 75155. Their component records name
native atom 101, the three indexed bends and source sketch 22. The 336 mm
distance matches native cap separation by bits. The derived sketch names
plane 3 and stores two externally referenced lines whose endpoint triples
match eight native cap edges. The other two lines do not match. Its chain
order reverses between configurations without changing those edge matches.
[EXP-788](https://github.com/blussyya/sldprt-research-dump/blob/79f74f1efc1e1c93605262900be0779362d8b964/knowledge/evidence/2026-12-18_v0.5-EXP788.md)
records the external naming trees and their archive references.

## First legacy cut depth

Both first code-7000 cut-extrudes end at byte 78057. Their archived scope
names native atom 101 and source profile 117. The result is atom 102,
last modified by cut feature 137. Its fourteen new cap-facing planes and
forty vertices across the two configurations agree with the saved 10 mm
depth within 1 nm. The far-cap vertex triples do not change.
[EXP-789](https://github.com/blussyya/sldprt-research-dump/blob/b401ecff97412210af13e3dd4ac47527cf58f4fd/knowledge/evidence/2026-12-18_v0.5-EXP789.md)
gives the typed selectors and the before-and-after checks.

## Template radius versus effective radius

The template radius layout agrees across save codes 12000, 14000 and 18000.
The value matches native cylinders in two of the three parts. In the
code-14000 counterexample, the 1.2 mm template value never appears on a
native cylinder. Four later bend records store 1.9 mm, which agrees with
the inner radii of twelve native cylinder pairs across three saved states.
Do not use a template radius in place of a later bend parameter.
[EXP-790](https://github.com/blussyya/sldprt-research-dump/blob/c7860590eb3d331fcd76759bb889adcbaad59428/knowledge/evidence/2026-12-18_v0.5-EXP790.md)
gives the offsets and native comparison.

## Frames distinguish equal-radius bends

Each of the four code-14000 edge-bend frames selects a different native
cylinder axis. In three states, the signed normal offset agrees with
`angle × (inner radius + 0.5 × thickness) − outer radius` in all twelve
assignments. This check uses the measured native thickness; changing the
frame, angle or coefficient fails all controls. The repeated display points
do not distinguish the bends.
[EXP-791](https://github.com/blussyya/sldprt-research-dump/blob/5b8703dde30b19ed9893420a6d99eb27c9b53703/knowledge/evidence/2026-12-18_v0.5-EXP791.md)
gives the frame offsets and the native comparisons.

## Archive-only sheet-bend axes

For one code-14000 part, the four saved bend frames, D1 and D4,
default plane 2 and a repeated chart position fix four cylinder
axis lines without reading native geometry or saved triangles.
The chart position gives the outer radius; subtract the bend's
D1 to get sheet thickness. Offset the frame along its normal by
the bend allowance minus outer radius, and set its distance from
the plane to the outer radius on the original side.

All 12 assignments across three native states are unique at
1 nm. The largest axis separation is 4.11e−15 m and the largest
radius error is 2.52e−17 m. This test fixes infinite cylinder
axes, not finite trims or a general choice of datum.
[EXP-792](https://github.com/blussyya/sldprt-research-dump/blob/d080071136763aabf3d822fdc4cb8937b27d01e5/knowledge/evidence/2026-12-18_v0.5-EXP792.md)
has the prediction, replay and negative controls.

## Finite sheet-bend corners

For the same part, the four base-sketch corners give the axial
half-span of each bend. The root ends lie one outer radius
inside that span. The flange ends lie one thickness and the
projected corner gap inside it. The early bent state fits a
1 mm gap (the thickness); the two later states use the 0.1 mm
corner value. The flange ends extend by about 0.6364 mm each.

Archive-only predictions match all 96 corners of 24 native
trim loops to 4.45e−15 m. This checks cyclic order up to
reversal, not the trim interiors or original FIN orientation.
[EXP-793](https://github.com/blussyya/sldprt-research-dump/blob/b89d1a146da92deff34a3d139e87f5dd450e162a/knowledge/evidence/2026-12-18_v0.5-EXP793.md)
includes the state selection and 96 failed controls.

## Where finite bend-corner prediction stops

For this same part, linearly interpolating between the corners
in the unrolled bend chart comes within 2.13 nm of the earlier
intersection charts, but only 16 of 64 interior points are
within 1 nm. Applying it after corner closure misses the
native interior by up to 0.406 mm.

Eight later trims use edge-level trimmed intersections. Eight
instead store a separate curve on each FIN. The four
corresponding inner/outer cylinder curve pairs share the exact
quadratic UV control bits. The feature-archive origin of
those controls remains open.
[EXP-794](https://github.com/blussyya/sldprt-research-dump/blob/761d0e3bbada4dc17b972eaa6f645988aa1a313a/knowledge/evidence/2026-12-18_v0.5-EXP794.md)
gives the native records and the failed interpolation test.

## Earlier flange cap planes

The code-14000 corner record has four centre and normal pairs
under a counted planar-face class. Each plane is coplanar
with two earlier native quads. The saved centre, sheet
thickness, bend-axis level and 20 mm flange depth resolve the
right quad of each pair and reproduce all 16 corners within
1.34e−15 m. No coplanar quad matches in the later states.
The nearby 30 mm scalar does not describe these caps.
[EXP-795](https://github.com/blussyya/sldprt-research-dump/blob/708a8db6a0427f314b8a526486a3cf13a1915d7f/knowledge/evidence/2026-12-18_v0.5-EXP795.md)
has the byte offsets and comparisons.

## Offset-sketch relation handle companions

Four code-18000 configurations preserve a 63-row sketch
relation table after a 2 mm offset dimension. A handle's
u32 companion is not always the all-ones sentinel. There
are 36 exceptions; treating them as errors stops the walk.

All 32 saved offset pairs agree with the sketch's independent
line and arc coordinates at 1 nm. Another 32 tangent pairs
and 16 extended-line intersections agree. These checks
cover one sketch repeated in four configurations. The
non-sentinel companions and most relation payload bytes
still have no semantic assignment.
[EXP-796](https://github.com/blussyya/sldprt-research-dump/blob/76b5227976da62f91dbf9351f8c830e3859347f4/knowledge/evidence/2026-12-18_v0.5-EXP796.md)
lists the record offsets and explains which parts remain
unknown.

## Directed bend angles on held-out sheets

Five public code-16000 parts confirm the local bend radius and
angle using 132 directed native circle intervals. The rolled
sheet has a 120 mm inner radius and a 357.61 degree sweep. The
unsigned endpoint angle of 2.39 degrees is the complement,
not the saved sweep. Read the positive edge FIN and the curve
sense to distinguish them.

The distance of a copied chart point to default plane 2
equals the outer radius in only one of the five parts. It
equals the inner radius in two and is zero in two. Treat the
code-14000 outer-radius witness above as a checked case, not
a general rule. The new parts are outside the original
byte ledger.
[EXP-797](https://github.com/blussyya/sldprt-research-dump/blob/c8ebab7ebf286d0862ec62323a2723744759aab4/knowledge/evidence/2026-12-18_v0.5-EXP797.md)
has the fixtures, check and limits.

## Literal offset dimensions in held-out sketches

Starting at a literal `sgSkOffsetDim` and following the counted
relation lists works on five earlier holdouts and 45 Net
scopes. The earlier sketch coordinates support all 34
checked line or arc offsets; Net supports 133 of 177.
In Net, 28 of those matches also fit at least one adjacent
second-handle slot. A matching distance therefore does not
prove a unique slot or native feature owner. The original
byte counts do not change.
[EXP-798](https://github.com/blussyya/sldprt-research-dump/blob/6a42175ab07a262ce4b7738e697366bd8efcc3b4/knowledge/evidence/2026-12-18_v0.5-EXP798.md)
gives the counts, ambiguous cases and controls.

## Legacy cut-list property cache

Both code-7000 configurations store an identical 16-property
table. Each row reads as a property name, display type,
expression, flags and evaluated text. A flag after the
evaluated text distinguishes the empty values. Parsing the
cached length, thickness and radius reproduces the already
checked flange and template values by f64 bits. This test
does not recompute area, cutting length or mass.
[EXP-799](https://github.com/blussyya/sldprt-research-dump/blob/78cde8e7f5da3aa7c3b67150dd39584ea2fcdb63/knowledge/evidence/2026-12-18_v0.5-EXP799.md)
gives the boundaries and independent comparisons.

## Relation dispatch before display lists

Seventeen original gaps close as counted sketch relation
tables immediately before a known display class. Their 644
relations span eight parts and five save codes. The
dispatch word is separate from the list's handle count:
valid two-handle records use dispatch values 3 or 6 as
well as 2. An arc-line tangent and two point-on-line
relations provide geometry checks for the non-2 cases.

These tables locate 56,656 bytes, including 38,416 which
remain explicitly unknown. The geometry checks do not
assign every sketch handle to a native owner.
[EXP-800](https://github.com/blussyya/sldprt-research-dump/blob/f5bedceb3f99f84e86c13ce79904efdf971676a7/knowledge/evidence/2026-12-18_v0.5-EXP800.md)
gives the boundaries, shifted-slot controls and exceptions.

### Legacy relation-table lead

Two `ResolvedFeatures` streams of one code-7000 part have eight zero bytes before a relation table. Each table has 19 one-handle, six two-handle and 11 three-handle rows. Both stop at the next checked record. Testing other starts through 80 bytes did not reproduce those boundaries. Seven of 11 axis candidates in each stream agreed with saved sketch geometry; shifted slots can also agree. The table bounds do not establish universal handle ownership or an eight-byte lead for other code-7000 tables. [Evidence and reader](https://github.com/blussyya/sldprt-research-dump/tree/6cd096577e2e924409e215897f9b3563900377a1/knowledge/evidence/scripts/EXP801).

### First offset extrusion from the feature archive

For one code-18000 part, local line and arc handles recover two closed profiles. Subtract either of the two identical saved chain translations, then extrude from zero to negative D1. All 72 analytic faces of the four earlier native bodies agree within 1.12e−16 m at the trim loops. Both translation and depth controls failed all 16 altered comparisons. The four configurations share one profile. This checks its earlier bodies without reading their native geometry or triangles into the predictor. It does not establish a general chain placement, extrusion direction, oriented FIN or tessellation rule. [Evidence and predictor](https://github.com/blussyya/sldprt-research-dump/tree/10e6d53439b72801eb4080467ae7fd4bba252646/knowledge/evidence/scripts/EXP802).

### Held-out mid-plane extrusion

The two saved region lists of one independent code-13000 part produce closed 32- and 16-edge profiles. The archive's mode 6 centers the full 0.498 m depth on reference plane 3. The prediction matches all 50 native faces and both caps at ±0.249 m, including semicircle midpoints that would differ on the complementary arcs. The paired SolidWorks STEP has 53 faces: three cylinder supports contain an extra axial seam. Joining those identified STEP edges restores the matching 50-face geometry. The maximum residual is 7.68 × 10⁻¹⁸ m. This checks the geometry for one part, not the exporter’s general face-splitting or triangle rules. [Evidence and predictor](https://github.com/blussyya/sldprt-research-dump/tree/8036c018034610068dc1df9eed736e3179153c59/knowledge/evidence/scripts/EXP803).

### Contour boxes copied between configurations

One code-9000 part has 150 paired contour boxes across 25 configurations. Both copies in each pair agree by bits, and all 3,600 saved names refer to the indexed sketch. Of 100 placements that agree with same-configuration LWDATA, ten boxes lie 3.5–18.5 mm off that plane. Their bytes match boxes of the same sketches in configurations where the boxes do lie on the plane. The copied boxes cannot substitute for current geometry. None matches the tested whole sketch triangles or saved native planar loops. [Evidence and reader](https://github.com/blussyya/sldprt-research-dump/tree/5a585680374263c841fa7ef8727cd1509f364ba7/knowledge/evidence/scripts/EXP804).

### A 44-edge fillet and its native predecessors

One code-19000 fillet stores 44 selection components. Their local references run in reverse allocation order. All 43 reference gaps agree with the earlier named-edge objects and their naming frames. On native body atom 115, all 44 new cylinders match distinct sharp edges from the preceding state through their tangent planes and axial spans. The displayed radius also identifies one cylinder and its predecessor by the saved circle centre. The final body has 70 cylinders of the same radius under a different modifier. The archive reference numbers are not native edge IDs. [Evidence and readers](https://github.com/blussyya/sldprt-research-dump/tree/af3e6e1f24f4ab2c3fc0eb2f697d55515d488449/knowledge/evidence/scripts/EXP805).

### Fill-pattern placements without display data

One code-19000 `moAPattern_c` stores a seed centre, radius and 163 translations in 35 groups. Adding the saved translations to the seed predicts all hole centres and radii exactly in the matching native history state. Each cylinder has one matching circle on each of the two existing caps, 326 total. A 1 µm centre or radius shift matches none; a 1 µm pitch change leaves only the untranslated seed. This checks the stored pattern placements, not how SolidWorks selects the boundary or tessellates the holes. [Evidence and readers](https://github.com/blussyya/sldprt-research-dump/tree/62873733fc4ab34ff78633af51f6743682efd708/knowledge/evidence/scripts/EXP806).

### Older fill-pattern rows and hexagonal holes

A held-out code-6000 compound file also uses 38-byte fill-pattern placement rows. Here the translations lie in XZ, the group and member IDs are not ordinal positions, and the archive tail is nine bytes rather than the five-byte follower checked in code 19000. The saved seed dimensions and translations match 566 native hexagonal cap loops and 1,698 side faces within 3.11 × 10⁻¹⁷ m. Negating all translations gives the same geometry in this symmetric sample, so the geometry check does not assign instance order. The earlier body supplies the cap levels for this check. [Evidence and readers](https://github.com/blussyya/sldprt-research-dump/tree/c3609d3e393bb30180b6ae604a98ea06abcb9053/knowledge/evidence/scripts/EXP807).

### A complete held-out patterned plate

The code-6000 plate’s four-edge sketch, reference-plane pose and blind extrusion predict its six outer faces, including both cap levels. The separately checked hexagon placements supply 1,698 hole sides and 566 inner cap loops. These checks account for all 1,704 final native faces and all 568 cap loops, with maximum vertex error of 3.11 × 10⁻¹⁷ m. This is whole-part analytic geometry for one held-out part, without using the display mesh to construct it. The loop comparison allows reversal and rotation; it does not establish SolidWorks’ exact FIN or triangle order. [Evidence and readers](https://github.com/blussyya/sldprt-research-dump/tree/a5c359a1a1ad781c2f59ce350d9a30a71cc5d9f1/knowledge/evidence/scripts/EXP808).

### Endpoint helpers in a spline relation

Two code-11000 sketches have type-6 relation helpers that store 1 or 0 for one side and a null object for the other. The saved value selects the last or first spline point, respectively. Both chosen points coincide exactly with the referenced line endpoint; the alternative endpoints miss by more than 23 mm. The adjacent control chords are parallel to those lines. This checks two endpoints and the counted relation layout, not arbitrary spline parameters or derivatives. [Evidence and reader](https://github.com/blussyya/sldprt-research-dump/tree/a73e4413868a14e4d0eeba03fd0c80e20b5a00c3/knowledge/evidence/scripts/EXP809).

### Saved regions and selected extrusion chains

One code-18000 sketch stores 30 regions and only 29 active chains. The two counts are distinct. Match the regions to chains through their saved segment keys; chain ordinal 2 selects region 29, and region 0 has no selected chain. One rectangle and 28 circles, together with the saved plane and 0.007 m depth, predict all 34 faces of the earlier native extrusion within 1.74 × 10⁻¹⁸ m. The extra rectangle does not belong to that profile. This does not establish a general rule for which region is omitted. [Evidence and reader](https://github.com/blussyya/sldprt-research-dump/tree/2061019a255f20fb6a4b198418e7521e2faf2940/knowledge/evidence/scripts/EXP810).

The next feature in the same code-18000 part adds 24 raised stops.
In [EXP-811](https://github.com/blussyya/sldprt-research-dump/blob/3288c69ce084c348e65978eff28640c8bbf75909/knowledge/evidence/2026-12-18_v0.5-EXP811.md), the archive supplies selected region handles, a face-based pose and the reused blind end spec. Six stop footprints touch the plate boundary. All 148 faces match native state 7147 at 1 nm, including both main cap trims and the 28 inherited holes. This is the state before either later fillet. The construction-line exceptions in the evidence still need independent checks on other profiles.

Feature 472 rounds the vertical edges of those same 24 stops. [EXP-812](https://github.com/blussyya/sldprt-research-dump/blob/c26f84745ad889a9232736517375ffc337929df9/knowledge/evidence/2026-12-18_v0.5-EXP812.md) joins all 96 named side pairs to the earlier sharp edges. The two boundary keys replace a sketch P number where a stop meets the plate side. The saved 1 mm radius and those footprints reproduce all 244 analytic supports and 346 trim loops in state 7146 at 1 nm. This comparison does not use display data or establish a general fillet or tessellation rule.

The final saved body of that code-18000 part also matches. [EXP-813](https://github.com/blussyya/sldprt-research-dump/blob/05962b5a1a39e697cd9b2c5e081bcdf404499d92/knowledge/evidence/2026-12-18_v0.5-EXP813.md) reads 28 lower hole rims and two upper long edges from the final fillet's names. The archive predicts all 274 analytic supports and 404 trim loops at 1 nm without display data. This is one complete scoped support and trim comparison, not proof of general format support, absolute archive indices for the short references, or exact FIN or triangle order.

In one code-9000 part, [EXP-814](https://github.com/blussyya/sldprt-research-dump/blob/71b11c6e414b9ce9db3141215a16f523790bf3b1/knowledge/evidence/2026-12-18_v0.5-EXP814.md) reads 150 line profiles and full-turn angles across 25 configurations. The two older pose forms either omit the identity matrix or store a rotation that matches LWDATA. All 50 profiles with owning native states match the cone support, singular apex, circular rim and adjacent cylindrical bore at 1 nm. The other 100 have no owning state in the replay, so they do not count as geometry checks.

[EXP-815](https://github.com/blussyya/sldprt-research-dump/blob/94b806ece5071a44ad262da098afbcee75594c24/knowledge/evidence/2026-12-18_v0.5-EXP815.md) reads the axis, section keys and sweep independently in eight controls saved at codes 4700 and 15000. The cone, sphere, full torus and quarter torus match all 14 checked analytic faces and 14 loops. The measured quarter sweep is +π/2 about the archived axis in both versions. Neither result fixes display grid size or triangle order.

The shade-quality formula does not by itself give the minimum circumferential count. In [EXP-816](https://github.com/blussyya/sldprt-research-dump/blob/b2a55381ea236da7c0ed5a0f6fb62439fa29ea05/knowledge/evidence/2026-12-18_v0.5-EXP816.md), two 3 mm cylinders use 26 sectors where the 2024 formula and a minimum-count rule with a floor of 24 would use 24. A pair of actual native trim vertices supplies the bound, independent of an estimate of the enclosing box. An older published factor is compatible with this example. No metadata scalar was identified as the saved setting.

The uniform-grid position rule is exact on the four untrimmed sphere and ring-torus controls if the grid counts are supplied. [EXP-817](https://github.com/blussyya/sldprt-research-dump/blob/76a1a992ef4367dc0521eb0b470581de1baf0e1f/knowledge/evidence/2026-12-18_v0.5-EXP817.md) advances the azimuth pair by a rotation recurrence and starts the torus meridian recurrence at −π. All 10,412 distinct float32 positions match apart from the sign of zero. The independent sphere still differs in 68 axial equator values, so the precise latitude rule is not general. Grid counts and serialized triangle order remain open.

The two quarter-torus controls match on the trimmed toroidal face as well. [EXP-818](https://github.com/blussyya/sldprt-research-dump/blob/df95afb18d6f662ec6c88911fa4a39a5cc22ddba/knowledge/evidence/2026-12-18_v0.5-EXP818.md) applies the native rim phase after stepping the azimuth and makes a three-triangle fan at each extra rim point. With the measured grid counts, both saves reproduce every float32 position and all 2,862 triangle triples with winding. The planar cap meshes and serialized order are outside this test.

[EXP-819](https://github.com/blussyya/sldprt-research-dump/blob/4d633bb8ef25445162d504b0fb6515c9815758a3/knowledge/evidence/2026-12-18_v0.5-EXP819.md) reproduces every f32 metre position on the cone sides and planar caps of the C13 pair (save codes 4700 and 15000), given 48 measured sectors on their shared native rim. Side azimuth uses a pair rotation; the cap accumulates scalar azimuth and evaluates the wrapped zero at 2π. Re-evaluating the raw native cone at the tip gives the stored residual radius, which the raw tip vertex lacks. Each side matches all 48 oriented fan triangles, and the 15000 cap matches all 48 centre-fan triangles. The 4700 cap has no centre; its diagonals and the original sector-count rule remain open.

[EXP-820](https://github.com/blussyya/sldprt-research-dump/blob/650c7ef66d20e31cf7ec2802b49f3a836c8c29aa/knowledge/evidence/2026-12-18_v0.5-EXP820.md) resolves the 68 equator position mismatches in the independent code-9000 closed sphere. With the measured 68-by-35 grid, a polar cosine recurrence matches all 2,246 distinct f32 positions and all 4,884 raw records. Choosing the step sign from the native SPHERE sense fits the three checked saves; using the archived axis relative to native cannot explain the difference. The code-9000 sphere also matches all 4,488 oriented triangles with the rising diagonals of the 4700 control, whereas the 15000 control uses falling diagonals. Counts, serialized order and the diagonal change's version boundary remain open.

[EXP-821](https://github.com/blussyya/sldprt-research-dump/blob/17146a96213f1e3613d15b4d80416e2d961624e1/knowledge/evidence/2026-12-18_v0.5-EXP821.md) reads a 251-row section table before feature 57 in code-18000 part `50af9019`. In 148 checked rows, the key is a line P number and tags 0x87c7/0x87cb choose reverse/forward endpoint order. Thirty-seven directed four-line paths match all coordinates on 19 native stop-cap loops after the saved clipping and pose, with 18 native FIN traversals and 19 reversed ones. None matches the actual predecessor. The other 103 rows have no assigned key or direction meaning. The atlas locates 6,050 new extracted bytes, with 6,245,940 bytes still outside located ResolvedFeatures ranges.

[EXP-822](https://github.com/blussyya/sldprt-research-dump/blob/3749385ea638cd888bd4c950cc176bafdf22e732/knowledge/evidence/2026-12-18_v0.5-EXP822.md) reads 220 counted relations in five later sketch tables at codes 13000 and 16000. In the three repeated code-13000 scopes, the third handle's line reflects the two selected point slots in all 51 type-11 rows with paired 0x80c1 handles, within 1 nm. None of the nine paired 0x8183 rows fits that point-slot interpretation. Two code-16000 variants use a typed two-slot helper array rather than the ordinary pair tail. Their numeric helper meanings are not assigned. The atlas locates 19,821 more extracted bytes; 6,226,119 bytes remain outside located ResolvedFeatures ranges.

[EXP-823](https://github.com/blussyya/sldprt-research-dump/blob/9016717d4a638ed66a14293ad1c14eae7201097b/knowledge/evidence/2026-12-18_v0.5-EXP823.md) reads three identical procedural tables in code-13000 part `72b08e3e`. One-based line starts 5, 11 and 17 each select six consecutive lines forming a regular hexagon. The signed centre value agrees bit for bit with the typed point slot. A fourth row has a centre but a sentinel in the line-start slot. Two sides of one archive hexagon match the trimmed supports on native faces 756 and 752, within 8.68×10⁻¹⁹ m. The witness does not give a complete native hexagonal face. ResolvedFeatures outside located ranges falls to 6,224,691 bytes.

[EXP-824](https://github.com/blussyya/sldprt-research-dump/blob/122136767603c6ddd64a699d81a320930315245c/knowledge/evidence/2026-12-18_v0.5-EXP824.md) reads four ordered rectangular chains and 69 typed trim names in code-16000 part `4803f393`. Three source chains, the saved rotation and inverse origin, and a signed 4 mm cut reproduce 18 complete native loops on 16 faces of modifier 485 within 1.74×10⁻¹⁷ m. The fourth valid chain matches neither a complete opening, floor nor wall in that native body. Four right-name groups reverse the chain order; three left-name groups preserve it and one does not follow cyclic order. The selection state of the fourth chain and the general stored direction rule remain open. ResolvedFeatures has 6,222,537 bytes outside located ranges.

[EXP-825](https://github.com/blussyya/sldprt-research-dump/blob/1e94c5417cebadb73b259f3ed5e8b5d7fd661555/knowledge/evidence/2026-12-18_v0.5-EXP825.md) finds that the hexagon start word is not a universal one-based line slot. The first row stores 5 in five sampled files, but begins at zero-based line slot 1 in the independent 7000/9000/11000 parts, 4 in the 13000 part, and 5 in the 16000 part. Both stored centre doubles agree bit for bit with the selected point in all eleven checked rows. The offset from the word to the actual slot is consistent within each sampled table; the format rule that chooses it is open. The code-16000 witness accounts for 1,276 more extracted bytes, including the preceding counted relations.

[EXP-826](https://github.com/blussyya/sldprt-research-dump/blob/70db10205ca350ccefdc00e72cf133386b648c4e/knowledge/evidence/2026-12-18_v0.5-EXP826.md) reads an eight-row backup outline in code-16000 part `4803f393`: four lines and four 9 mm-radius arcs. The rows name earlier sketch 127, whose non-construction geometry matches every edge; receiving sketch 303 has matching construction copies. Reversing each arc's stored endpoint order closes the outline within 6.94×10⁻¹⁸ m. Both sketches have geometric aliases, and just two saved handle slots select a match as direct source array indices. The atlas locates 2,098 additional bytes without assigning a general slot mapping.

[EXP-827](https://github.com/blussyya/sldprt-research-dump/blob/21b1dd838fc7eb268bb53b7f3b4df77b4b7bc868/knowledge/evidence/2026-12-18_v0.5-EXP827.md) rebuilds the eight-segment non-construction inset in that code-16000 sketch from its saved 0.2 mm offset and the copied clockwise outline. Move the straight edges inward and reduce each arc radius without moving its centre. Every predicted segment matches both saved copies within 1.39×10⁻¹⁷ m; zero, outward and double offsets match none. The eight later type-16 pairs name identical inset copies, while only five of the eight earlier pairs agree under direct slot interpretation. The atlas ranges are unchanged.

[EXP-828](https://github.com/blussyya/sldprt-research-dump/blob/49496cae27100ba725604d43493aa842cf9923ef/knowledge/evidence/2026-12-18_v0.5-EXP828.md) reconstructs the code-8000 plane 876 in `0739c559`. The typed pointer selects sketch 852 point slot 8; evaluating its earlier saved frame yields the referenced world point bit for bit. The new plane keeps base plane 5's normal and rotation and moves its origin along the normal through that point. The resulting pose agrees with the independent LWDATA record. Adjacent slots and using the wrong translation sign miss the world point by millimetres. The atlas locates 482 additional extracted bytes.

[EXP-829](https://github.com/blussyya/sldprt-research-dump/blob/480443b2d49ea53b7b0618de6a2c7a8b6faed591/knowledge/evidence/2026-12-18_v0.5-EXP829.md) checks point-defined planes at save codes 15000 and 16000. The cached point projected onto the reference normal gives the saved origin in both parts. One record omits its rotation; the other stores it. The earlier sketch point was recovered bit-for-bit in the 16000 file, but its duplicate slots are indistinguishable by geometry. The 15000 source slot remains unchecked against its sketch.

[EXP-830](https://github.com/blussyya/sldprt-research-dump/blob/7f8914ae17d5fa77b493fc94a069c7bb48427341/knowledge/evidence/2026-12-18_v0.5-EXP830.md) reads three cycles of eight cap-path rows in a save-code 16000 part. The last cycle names every FIN of a tilted terminal cap and all eight incident side faces. Projecting the four-line, four-arc source profile onto the referenced plane at a signed 2 mm offset matches the native cap within 0.072 femtometres. The first two cycles close by name, but their feature owner was not found in native history; the clipped opening is also outside this check.

[EXP-831](https://github.com/blussyya/sldprt-research-dump/blob/8ea7ee57fcb162224fb60063509d0b6a600e57f6/knowledge/evidence/2026-12-18_v0.5-EXP831.md) traces six save-code 16000 edge lists to six native body atoms. The archived dimensions match four cylindrical fillets, one toroidal fillet and 18 chamfer planes within 2.364 × 10⁻¹⁷ m. All 17 local-reference gaps agree with four earlier name frames per edge, in reverse allocation order. None of the local keys equals a native edge pointer, node ID or section-node ID in the checked state pairs.

[EXP-832](https://github.com/blussyya/sldprt-research-dump/blob/077712f1458ffe139ec73f42273294b58b2fccfb/knowledge/evidence/2026-12-18_v0.5-EXP832.md) reads two closed save-code 8000 sketches with 14 points each. Two native state pairs give 16 finite cap-edge matches and four matches on extensions of the source lines, with a maximum distance of 2.776 × 10⁻¹⁷ m. The 88-byte placeholder with a missing second endpoint must stay out of the finite profile. Ten cap edges and their full clipping rules remain unassigned.

[EXP-833](https://github.com/blussyya/sldprt-research-dump/blob/eb54b41e38c54b0486b710e6acd6dd2d829e2422/knowledge/evidence/2026-12-18_v0.5-EXP833.md) verifies the repeated placement fields in 12 original records and 689 outside records across save codes 7000–11000. Four tested profiles predict six native cylinder supports and four incident origin rings within 5.722 × 10⁻¹⁷ m. Three origin spans are shorter than the source profile, while a fourth partitions across two bodies. The outside records verify the placement layout, not the corresponding native geometry.

[EXP-834](https://github.com/blussyya/sldprt-research-dump/blob/3ab42d53f1873df779daf19ce0d448e5f991722b/knowledge/evidence/2026-12-18_v0.5-EXP834.md) checks 234 indexed rectangular profiles from the outside sample across save codes 7000–11000. Native comparisons find 211 incident origin rings, 10 additional cylindrical supports without an origin ring, and 13 profiles with neither support. Of the 211 rings, 168 reach the full source length in at least one snapshot. One support-only case fits both proposed axes; 161 ring matches do not select a unique historical face or owner.

[EXP-835](https://github.com/blussyya/sldprt-research-dump/blob/5b928b4b224d42291aad2d0e86ec7d1c69881364/knowledge/evidence/2026-12-18_v0.5-EXP835.md) uses native endpoint limits and oriented surface normals to recover the analytic branch and directed sweep of 22 distinct cylinder intersection edges. All 864 chart samples and four trim vertices agree within 4.984 × 10⁻¹⁶ m; all 820 sampled steps follow the predicted direction. The tested axes are perpendicular and intersect, and uniform sampling does not reproduce the saved angles.

[EXP-836](https://github.com/blussyya/sldprt-research-dump/blob/3f2db125fb35c0a49e074fdb134f75c76232dbeb/knowledge/evidence/2026-12-18_v0.5-EXP836.md) reads two save-code 8000 split-line lists with 24 and 159 rows. Their keys name one and five source profile segments respectively. Sixteen native edges separate faces on the same surface object and project onto the named finite paths within 5.003 × 10⁻¹⁵ m. Neither the predecessor states nor shifted profiles give matches. The two per-row flag arrays and individual row-to-edge assignments remain unknown.

[EXP-837](https://github.com/blussyya/sldprt-research-dump/blob/2f4ab64237adb25c933348dd5532a38ff332f0ba/knowledge/evidence/2026-12-18_v0.5-EXP837.md) adds five split features in save codes 4700, 15000, 16000 and 19000. Their archived sketches identify 18 projected native edges, with zero matches in the three available predecessor states. In the save-code 19000 case, one source line becomes eleven edge fragments; the earlier cut outline, ten stored instances and 63.5 mm pitch predict all 22 local endpoints exactly. The result does not assign native edges to individual rows or interpret the two flag arrays. The same literal layout was absent from the independent 1,000 parts.

[EXP-838](https://github.com/blussyya/sldprt-research-dump/blob/031e6af9016ac7111ffe8b832bca6f83ff8b84bf/knowledge/evidence/2026-12-18_v0.5-EXP838.md) reads two parallel sketch patterns in save code 19000. The stored pitches and ordinals recover 23 arc translations at 1 nm; those targets and their three seeds match 26 native cylinders and 52 cap edges absent from the prior saved state. All 23 translated rows have reciprocal links. Neither link returns in the other eleven rows: six readable targets do not match the geometry, and five slots are outside the saved arc array. Do not use those rows to create additional cuts.

[EXP-839](https://github.com/blussyya/sldprt-research-dump/blob/8f1b2e9973f5a4e15121b256fb3f11232590ec55/knowledge/evidence/2026-12-18_v0.5-EXP839.md) ties four save-code 12000 and 16000 fillets to their native body atoms. Their stored radii and retained tangent supports identify 104 distinct earlier sharp edges: 96 ordinary cylinder cases and eight split into four pairs around removed bridge planes. Eight spherical corners also match the common endpoint of three earlier sharp edges. The four archives store 72 edge components, so these checks do not assign each component to one resulting face. The two tori and 32 blend surfaces have checked incidence but no construction rule from this test.

[EXP-840](https://github.com/blussyya/sldprt-research-dump/blob/5c2b17dcd6bf19cfe96444f401624b134c4b5ae6/knowledge/evidence/2026-12-18_v0.5-EXP840.md) recovers all 80 trim vertices of a 20-edge asymmetric chamfer, once the matching earlier native edges are identified. The stored 0.3 mm distance and 60° angle, with the ordering and surface sense of the earlier FINs, predict the corners within 1.088 × 10⁻¹⁷ m. All 80 predictions round to the same f32 bits as the saved native vertices. This test does not select the old edges from archive names alone or establish display triangle parity.

[EXP-841](https://github.com/blussyya/sldprt-research-dump/blob/c0470cbefcbfe68d375bba40e628848799e83b7c/knowledge/evidence/2026-12-18_v0.5-EXP841.md) predicts four rectangular bosses in save code 12000 from one archived rectangle, its construction centreline, the stored pitch, the sketch frame and the extrusion depth. All 20 wall and cap loops match in the owning native state and none match in its predecessor. The 32 distinct vertices agree after f32 rounding. Eight stored translation links fit exactly; ten other relations in the checked list still do not identify the current geometry. The reconstruction does not depend on those links or on display meshes.

[EXP-842](https://github.com/blussyya/sldprt-research-dump/blob/28f1eedc56b89ddc0157827e9ff72add16ff061e/knowledge/evidence/2026-12-18_v0.5-EXP842.md) joins all 118 archived wrap keys in a save-code 18000 part to the root trim edge, cap trim edge and connecting wall. The feature ID, stamp and permanent key agree in the native edge and face attributes. Every cap loop occupies a contiguous run in the archive; twelve recover native order up to rotation, and two run in reverse. Radial contraction by the saved 0.5 mm matches all trim endpoints, but 43 of the 74 spline pairs differ by more than 1 nm in the sampled nearest-point comparison. Exact curve interiors and display triangles remain open.

[EXP-843](https://github.com/blussyya/sldprt-research-dump/blob/95554ec3c94e9e3bb3901535258475f7be45fdaf/knowledge/evidence/2026-12-18_v0.5-EXP843.md) checks a save-code 16000 wrap. Four archive keys identify five native walls and ten trims: key 7 names two pieces. Group by permanent name, then use shared wall incidence to pair the trims. The named sequence agrees with the native cap loop in reverse after ignoring five unnamed edges and collapsing the two adjacent occurrences of key 7. The native cap is an inward 0.4 mm offset from a swept face. The check does not recover the unnamed edges or the exact spline interiors.

[EXP-844](https://github.com/blussyya/sldprt-research-dump/blob/c0e9c77e833adc7dbe9896cd1ac614e9c9d56bd6/knowledge/evidence/2026-12-18_v0.5-EXP844.md) closes the earlier-edge selection gap in EXP-840. The ordered archive names select one sharp edge in the prior native body for each of the twenty rows, without using the finished chamfer. The first two names are the positive and negative FIN faces; the other two identify faces at the start and end vertices. Ignoring order leaves four ambiguous rows. The named predecessors and stored dimensions recover all eighty corners at the same f32 rounding as the native result. This check does not establish other chamfer schemas or triangle order.

The ordered name check also recovered 104 earlier sharp edges in four fillet parts at save codes 12000 and 16000, including the eight earlier edges from four full rounds. Two code-12000 rows reverse both the FIN and endpoint pairs; the other matched rows use positive order. Eight checked code-16000 rows have all four names somewhere in the body but no matching edge. See [the fillet name comparison](https://github.com/blussyya/sldprt-research-dump/blob/dc7ac926bed68db582ac8016a181f057952f8e3e/knowledge/evidence/2026-12-18_v0.5-EXP845.md).

One code-17000 mirror part keeps its input in `Config-0-StockBodies`. The archived plane at Z = −50 mm reproduces all 270 final vertex triples bit for bit. The 453 edge references and 186 full face-name lists agree. All 209 loops reverse both order and coedge sense. Matching charts by owning face instead of default position resolves the 18 initial spline-trim mismatches: all 120 parameter controls on 40 charts agree byte for byte after the applicable coordinate change, and 680 sampled positions agree within 1 nm. All 129 intersection seed points reflect bit for bit, but interpolation between them wasn't checked. See [the paired trim comparison](https://github.com/blussyya/sldprt-research-dump/blob/c950644a0e311d9437b0c8e3ee6d0ea623044f9c/knowledge/evidence/2026-12-18_v0.5-EXP847.md). See [the mirror stock comparison](https://github.com/blussyya/sldprt-research-dump/blob/4b74ffbfbb01901412f614cdce307bf56d9b76f4/knowledge/evidence/2026-12-18_v0.5-EXP846.md).

Five flange frames at save codes 12000 and 14000 identify earlier sheet edges by exact midpoint and the outward normals of the two adjacent faces. The saved radius and earlier sheet thickness reproduce the axes of all ten later cylinder faces in the checked parts. The two files bend to opposite sides of the sheet frame; the archive field that selects that direction is still unassigned. See [the earlier flange frame comparison](https://github.com/blussyya/sldprt-research-dump/blob/21c3234c0410f8a92948bdf9cdf8fc4add5ea074/knowledge/evidence/2026-12-18_v0.5-EXP848.md).

Three archived copies of each flange selection in the code-14000 part independently name the same four earlier edges. The code-12000 part is a counterexample to picking the first ordered name copy: it selects edge 124, while the other copies and the measured frame select edge 125. See [the flange name comparison](https://github.com/blussyya/sldprt-research-dump/blob/8672b4f7354f2b4d1baad78c0c1f55d879a0a33a/knowledge/evidence/2026-12-18_v0.5-EXP849.md).

One code-12000 patterned sketch reaches 22 dimensions and 44 relations before a trailer the earlier reader rejected. Four zero-selector rows reproduce its reflected point pairs; 16 other symmetry rows do not match a direct reflection. The alternate trailer occurs in one original and no independently screened ResolvedFeatures streams. See [the patterned sketch checks](https://github.com/blussyya/sldprt-research-dump/blob/4e629b7a98a603e2a9750cb5562089d02c69bf0a/knowledge/evidence/2026-12-18_v0.5-EXP850.md).

Three helix records at save codes 10000 and 15000 store height, pitch and turns together: height divided by pitch gives the saved turn count by exact bits. Native curves verify two of those records. A nearby 5 mm value in the coupling is not the 3.175 mm source circle radius. See [the cross-version helix checks](https://github.com/blussyya/sldprt-research-dump/blob/3f23435e757717dca4826d09090c882d939a0a55/knowledge/evidence/2026-12-18_v0.5-EXP851.md).

The code-15000 coupling's four helical rails use 128 rational 45° sections. With the native axis and four starting vertices, the archived pitch and turn count reconstruct every knot and weight exactly and all 1,028 control triples within 3.274 × 10⁻¹⁷ m. The rails reproduce the four ruled faces and two cap loops. This does not imply exact f64 controls or triangle parity. See [the rational sweep comparison](https://github.com/blussyya/sldprt-research-dump/blob/403599d960a6ff337be6a752f36961f1a5f0db60/knowledge/evidence/2026-12-18_v0.5-EXP852.md).

The coupling's saved D7 points and plane frame can replace the native seeds in that sweep. With the tested 60° profile proportions, the archive predicts all four starts, all 1,028 controls within 3.487 × 10⁻¹⁷ m, and both cap profiles. The same radial depth predicts two code-10000 screw root starts. The profile option and old cubic interiors remain unassigned. See [the archive-only start-frame check](https://github.com/blussyya/sldprt-research-dump/blob/e07783a98356384dfe21fa70f6a3ccc1531318c3/knowledge/evidence/2026-12-18_v0.5-EXP853.md).

A cached native body under a sketch can be a copy of a support face. In one code-12000 part, a cache under Sketch16 matches an earlier filleted face with all 16 edges in nine loops. A second cache under that same sketch matches only two trimmed side supports in the later cut. Identical frame copies and packed lengths don't distinguish the two roles. See [the cached profile comparison](https://github.com/blussyya/sldprt-research-dump/blob/90848e48162e46370f3fdef14a7df2a57cb460b3/knowledge/evidence/2026-12-18_v0.5-EXP854.md).

[EXP-855](https://github.com/blussyya/sldprt-research-dump/blob/250ce12d35adee9272682c790271ec69866c9ed2/knowledge/evidence/2026-12-18_v0.5-EXP855.md) checks one-face planar caches with line and circle boundaries. Of 497 original and 1,488 independent comparable caches, 425 and 1,430 match a complete face only in native history. Direct matches use a 1 nm world-space tolerance; the controls shift each accepted cache 1 µm in its own plane and get no matches. The check does not identify which feature created the cached face, and it excludes spline trims.

[EXP-856](https://github.com/blussyya/sldprt-research-dump/blob/ad62a521574c1494db68bd171d9606897f6c7516/knowledge/evidence/2026-12-18_v0.5-EXP856.md) reads three cubic guide wires from save codes 10000 and 15000. The older screw's consuming sweep repeats all 266 guide controls. Two corners of its saved profile give both native root starts by exact bits. Across those wires, the archived axial selector changes the sign of the rise, while all three guides turn clockwise around the archived frame normal. This does not recover either 300-control root spline's interior from the guide alone.

[EXP-857](https://github.com/blussyya/sldprt-research-dump/blob/a542f9c37ebc625059d13cdee250843d8de09450/knowledge/evidence/2026-12-18_v0.5-EXP857.md) identifies the three retained code-10000 screw sweep surfaces as ruled between four 300-control cubic rails. All four rail starts match the saved profile, and the two inner rows repeat the native root edge coefficients. The common 149-span knot grid is tied to the archived guide's 263-span grid, but rotating and translating the archived guide at equal angle still misses the stored rails by up to 3.781 µm. Exact rail generation from the guide remains unverified.

[EXP-858](https://github.com/blussyya/sldprt-research-dump/blob/32ee73eca83a5cd2263a4ac3b1429a94831fc015/knowledge/evidence/2026-12-18_v0.5-EXP858.md) checks a code-16000 encoder's copied sketch. Replacing the nested configuration context with the compact context makes all six enlarged edge records match their original names in order. Both repeated boxes give exact binary64 bounds of the preceding native annulus clipped on the source chord's centre side. The next cap retains the outer 240° arc and chord, without the inner ring. The boxes lie at 11.8 mm, while the 15 mm extrusion length starts from the separate 6.3 mm reference. The nested context outside its configuration name remains unknown.

[EXP-859](https://github.com/blussyya/sldprt-research-dump/blob/518f9070042240fe674dcc2196807076d03ab7d7/knowledge/evidence/2026-12-18_v0.5-EXP859.md) reads ten flat-pattern rectangles across save codes 12000, 14000 and 18000. The 186-byte point records contain three coordinates and two incident-line slots each. For one code-18000 panel, applying the stored frame and developing three connected native edges with a half-thickness radius correction agrees with all four bounds of each of its three boxes within 9.715 × 10⁻¹⁷ m. Its folded projection misses the far bound by 22.778 µm. The same geometry check has not been shown for the older records.

[EXP-860](https://github.com/blussyya/sldprt-research-dump/blob/ce3a07a46b25c1e030b6fc81e5ae1882ce83c42e/knowledge/evidence/2026-12-18_v0.5-EXP860.md) extends the native check to older sheets. A code-14000 tray's four developed flanges give all four bounds of two larger saved rectangles within 3.331 × 10⁻¹⁶ m; the smaller rectangle remains unexplained. A code-12000 bracket gives both transverse bounds and its positive developed bound within 6.939 × 10⁻¹⁸ m in four checked states, but the other side still differs by millimetres. No saved placement is claimed for the two larger tray boxes.

[EXP-861](https://github.com/blussyya/sldprt-research-dump/blob/ba40c1b08052cc8da0b5de0f28967c466ecdf6c3/knowledge/evidence/2026-12-18_v0.5-EXP861.md) resolves fifteen code-16000 fillets from the archived wall names and endpoint-incident face key. The repeated wall pair alone leaves two candidates per edge. The correct end key selects the stated cylinder trim; its alternative is displaced 110 mm along the same infinite axis. Using the named predecessors and the saved radius reproduces the fifteen native axes within 4.287 × 10⁻¹⁷ m and all sixty trim corners within 7.758 × 10⁻¹⁸ m. The adjacent body record's varying word is not a direct predecessor edge ID. Tessellation remains untested.

[EXP-862](https://github.com/blussyya/sldprt-research-dump/blob/f0cfc20e0f4e897d13b1bad52a5b897cb4e29d21/knowledge/evidence/2026-12-18_v0.5-EXP862.md) checks the compact 148-byte body-reference records across save codes 13000 to 16000. Their repeated words agree with the native body atom and archived feature in 50 of 50 original and 51 of 54 independent groups. One unmatched independent group has no resolved feature index; two have no matching native owner and atom. Only one of 149 tested changing words equals a raw edge ID in the corresponding predecessor, which does not identify it as the selected edge.

[EXP-863](https://github.com/blussyya/sldprt-research-dump/blob/80f85557841303e5e135a4f75208569a8c1fec3c/knowledge/evidence/2026-12-18_v0.5-EXP863.md) resolves the fifteen changed words in the code-16000 dock's body records. Reverse their order to pair with the earlier named wrappers, then match each set of four typed names to the later result face. This binds every word to the native predecessor already checked in EXP-861. Keeping body-list order gives fourteen wrong bindings. These local references are not raw edge IDs, and the absolute starting word is still unverified.

[EXP-864](https://github.com/blussyya/sldprt-research-dump/blob/2b7f767433150580e1d714c16c2998754c3a0422/knowledge/evidence/2026-12-18_v0.5-EXP864.md) checks reverse order on 178 compact words in 44 named wrapper groups across four save codes, including 36 independent groups. Each recognized four-name wrapper step is nine in reverse order. Two original groups have extra wrappers and remain outside this simple pairing. This is an archive ordering check; it does not identify every corresponding native edge.

[EXP-865](https://github.com/blussyya/sldprt-research-dump/blob/78610096635c778497304c0cd88ab70dd7c4c397/knowledge/evidence/2026-12-18_v0.5-EXP865.md) resolves one extra-wrapper case from EXP-864. Of six declared encoder chamfer keys, only 5 and 6 survive in native state 3209. Their named supports select the earlier top chord and arc. The 0.5 mm by 45° chamfer reproduces the four common corners within 2.169 × 10⁻¹⁸ m and both cap arc spans within 1.333 × 10⁻¹⁵ rad. The two intersection charts hold only endpoints; no interior comparison is claimed.

The code-15000 collar's three compact words and one nested end-face selector account for all five chamfer cones. The nested selector's three names resolve to an end face and two cylinders in the earlier native body; their common circular edges select the first two results. The other three results use the compact words in reverse order. The archived 0.2 mm and 45° parameters predict all ten native trim circles within 7.373 × 10⁻¹⁸ m. A 1 µm increase fails all five comparisons. [Evidence and reader](https://github.com/blussyya/sldprt-research-dump/blob/2148d56c22ef51ffcde9e5971f140b6ea8b7cc7b/knowledge/evidence/2026-12-18_v0.5-EXP866.md).

Four three-name selectors across save codes 13000 and 15000 pick the two circular edges of a single older face. In three cases the shared face is a cylinder; in the collar it is a plane. The archived parameters reproduce 16 trim circles on six cones and two tori to within 1.388 × 10⁻¹⁷ m, including two held-out files. Four other candidate groups have more name frames than the byte-99 value and do not follow this rule. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/192b64c5c7e968030b9c5da70f8044d8ea3f2a8b/knowledge/evidence/2026-12-18_v0.5-EXP867.md).

The four alternative groups use five selectors with four name frames each. The first two names pick the two old support faces. For a straight edge, the last two name the faces incident to its start and end vertices. This distinguishes two collinear edges where the support planes and infinite fillet cylinders coincide. The five comparisons recover three fillet axes, four planar bevel corners and two cone trim circles within 2.082 × 10⁻¹⁷ m. The full-circle selector repeats one plane name instead of naming two endpoints. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/02b2ec8501d7d23064c007c33f709354541d9e6a/knowledge/evidence/2026-12-18_v0.5-EXP868.md).

One code-13000 chamfer has a nested edge record and a compact record in the same body list. The first copies four names from result key 1. The compact record is the second selection: its earlier wrapper picks a different sharp edge, and the new plane carries result key 2. The eight native corners agree with the archived 3 mm and 45° within 2.195 × 10⁻¹⁷ m. Exchanging the result faces misses by 5.831 mm. The absolute local value 2376 has no general decoding rule here. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/ba1814eb0b4f728184d451664346fa67251eaa3d/knowledge/evidence/2026-12-18_v0.5-EXP869.md).

In the checked code-4700 dimensions, all 17 word-0 copies match both the sketch and a separately saved keyword label; 16 adjacent word-1 values with the same name and handles differ. The checks include two directed line angles, a diameter equal to twice the gap between parallel lines, and an arc-centre-to-line distance. Some word-1 angles also match the finished sketch, so the flag alone does not identify an edit stage. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/d1335b10cec6cb60f3488291c3fe58939676511a/knowledge/evidence/2026-12-18_v0.5-EXP870.md).

A custom-named 90° dimension opens three code-4700 relation lists with 41 records. The preceding D4 names the same line slots but stores 120°. The measured directed lines support 90°, and all four selector-zero axis constraints and both selector-zero mirror pairs match. The two perpendicular rows have a dispatch word of three but only two stored handles. This checks the bounds of a 2,813-byte legacy gap; 1,929 of those bytes still have unknown meaning. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/26e00eac707711722238765713f5ef8b294eff4c/knowledge/evidence/2026-12-18_v0.5-EXP871.md).

The seven old failed modern relation groups close with two handles even when the dispatch word is three, and with an extra i32 −1 in twelve code-19000 records. One reader had treated the last −1 as a count of 65,535. All nine checked selector-zero point pairs coincide, and both checked kind-14 pairs agree in line length. Some selector-one values do not match the saved sketch. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/702df2b9078b4a44d7d07b8f30e56ccce2545293/knowledge/evidence/2026-12-18_v0.5-EXP872.md).

A code-10000 copied plane with two elliptical trims reproduces a native offset face in seven earlier states. The source frame, exact 0.1 mm parameter and body atom are independently indexed. Translating the complete eight-edge loop along its normal gives positions within 1.063 × 10⁻¹⁵ m, with no difference in the ellipse radii or absolute spans. Zero, reversed and 1 µm larger offsets all fail. The body's history, not its final state, supplies the matches. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/aaf326736cb9d37c1a7d8d05037ff5154be4a61a/knowledge/evidence/2026-12-18_v0.5-EXP873.md).

The full-loop comparison also matches all five cached plane faces with ellipses across save codes 8000, 10000, 11000 and 16000. Four match the native faces at their written positions and the fifth uses the separately checked 0.1 mm offset. Wrong-radius and in-plane shift controls fail all 13 state-and-face comparisons. One held-out snapshot matches the same face through three body modifications, so geometry does not identify one of those states by itself. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/ed26835e203da084dba930fc3ddffe2325416407/knowledge/evidence/2026-12-18_v0.5-EXP874.md).

Two named configuration thicknesses, 1.2192 mm and 0.889 mm, reproduce the native parallel-plane distances within 8.674 × 10⁻¹⁹ m. Seven coaxial bend pairs in the first part also agree by radius difference. The second scalar copy in each template matches the named value by bits; one earlier copy differs by eight representable f64 steps. These checks do not identify which of the two separate 0.5 values controls the bend correction. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/ca7c4e874b890cc4d652435e2571b95902d0e7e7/knowledge/evidence/2026-12-18_v0.5-EXP875.md).

The six handles of every checked straight-slot record select the centreline, midpoint, two sides and two cap arcs in that order. This holds in 30 original and 48 held-out records across six save codes, with geometric residuals below 2.776 × 10⁻¹⁶ m; moving the last arc slot fails all 122 valid controls. The atlas locates 4,488 more extracted bytes, including 2,370 still-unknown bytes inside the slot records. These checks do not yet choose an arc traversal or a native cut state. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/852b4e8d40ad9690ae8b1df43b76a584119bfc0d/knowledge/evidence/2026-12-18_v0.5-EXP876.md).

The 14 saved profiles in code-12000 sketch 101 reproduce both native cap contours for each slot in the later Cut-Extrude4. All 28 loops, including the arc midpoints, match within 2.433 × 10⁻¹⁶ m. The prior body provides the two levels, 0 and 2.5 mm, and has none of those contours. Two alternative rotations, the opposite half-turn and a 1 µm cap displacement fail. This verifies the trimmed boundary, not its display triangles or the later cut's archived sketch pointer. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/f3806c42cec7c8f62577605be5b62e3899f4b66c/knowledge/evidence/2026-12-18_v0.5-EXP877.md).

A signed word 16 bytes from the start of the cap arc's endpoint block chooses the outward half-turn. A value of +1 is counterclockwise in sketch coordinates, and −1 is clockwise. All 156 checked slot arcs give their outward midpoints within 1.666 × 10⁻¹⁶ m, including eight clockwise cases. Opposite signs miss by at least 2 mm. This checks straight slots, not other arc sweeps or their original triangles. [Comparison](https://github.com/blussyya/sldprt-research-dump/blob/bffd6e512fb3e86d593359cbf0639436b62aeebb/knowledge/evidence/2026-12-18_v0.5-EXP878.md).

[EXP-879](https://github.com/blussyya/sldprt-research-dump/blob/b7a3ae1974a293749287a01d416ad8cbe773c6d1/knowledge/evidence/2026-12-18_v0.5-EXP879.md) reads 165 more straight slots with three marker forms. Save codes 4700, 5000 and 6000 use eight-byte handles; the checked codes at or above 7000 use twelve. The first handle starts 64 bytes after the marker in the checked codes through 10000 and 72 bytes after it in later examples. Both wrong width and wrong offset controls fail for every added slot. The two readers now check 243 records across 14 save codes. The signed arc rule also checks all 330 added caps, including 56 clockwise arcs. No curved slot was identified.

[EXP-880](https://github.com/blussyya/sldprt-research-dump/blob/074760e50e262026ad1fe91ba6045d672750afcd/knowledge/evidence/2026-12-18_v0.5-EXP880.md) checks three independent code-16000 flange frames. Use the paired earlier straight edges to identify the actual thickness normal N: it is U in two frames and V in the third. The new cylinders are coaxial at C + rN with no offset along the side normal. Both older axis formulas fail here. The inset along the thickness normal is one tenth of stock thickness. The other inset points toward an opposite plane in two files and an earlier bend axis in the third. One part still fails the full native spline array check; its selected lines, planes and two new cylinders can be checked separately. The archive word that selects the bend convention remains unknown.

[EXP-881](https://github.com/blussyya/sldprt-research-dump/blob/9f284b8e4a6c047fceb04df8c77de29206579ed1/knowledge/evidence/2026-12-18_v0.5-EXP881.md) resolves the native spline array warning in the second flange example. Read the declared prefix of 67 controls and 67 knot entries for type-136 node 1823. The larger stored arrays contain 18 extra zero control scalars and six extra knot slots, four with positive multiplicities. The counted prefix gives 71 expanded knots and passes the topology audit in three states. Thirty-two native trim positions on eight swept faces agree to 14.016 nm at a 20 nm tolerance. This was the only nonzero knot tail in the three checked sets; the extra bytes' provenance remains unknown.

[EXP-882](https://github.com/blussyya/sldprt-research-dump/blob/9f6afae5f30a5d8341f6d86c8f8e82c6ee9a0226/knowledge/evidence/2026-12-18_v0.5-EXP882.md) reads two bit-identical placements 173 bytes apart in each of the three checked flange sketches. With the rotation stored as three rows, use Rᵀx + t. The stored construction segment gives the earlier edge, and the four profile lines give the six native cylinder trim extents. The tip is at the stored D7 height minus stock thickness. In the shortened 140 mm edge, two typed 50 mm constraints name the corresponding profile and stock-end construction lines and leave a 40 mm bend. The other checked profiles use the whole edge. This does not select the archived bend-axis convention.

[EXP-883](https://github.com/blussyya/sldprt-research-dump/blob/98db8546081ef834ebf873511cb0ac601b350d26/knowledge/evidence/2026-12-18_v0.5-EXP883.md) locates four repeated 1,798-byte radius records in a code-12000 part. Their copied origin and third frame direction identify native faces 127 and 135 on the earlier base bend, retained through the final state. The other bend has the same radii but is 30.491 mm off that axis. All bytes agree apart from a signed ±21 field whose meaning remains open. The records also copy a counted workbook path; this does not show whether the workbook is used. The atlas assigns locations to all four records but retains 5,600 of their bytes as explicitly unknown.

[EXP-884](https://github.com/blussyya/sldprt-research-dump/blob/2d4c1deb752c1a0b22429e2b6c99aa34dcead7e8/knowledge/evidence/2026-12-18_v0.5-EXP884.md) reconstructs all eight rim centres from two archived sheet-cut supports. The paired f64 reference triples sit on the outer and inner stock edges, separated by the named 1.2192 mm thickness. The cached rectangle and two one-inch sketch labels give the inward offsets from its ends. All centres agree with the native replay within 3.899 × 10⁻¹⁷ m. Interpreting the labels as millimetres misses by at least 24.4 mm. The displayed diameter rounds to 0.17 inch; neither it nor the separate D2 length in a cut record gives the exact radius.

[EXP-885](https://github.com/blussyya/sldprt-research-dump/blob/56294bad07c9960f91cbcb10a4b60d6183b8d663/knowledge/evidence/2026-12-18_v0.5-EXP885.md) solves the three named datum planes in code-10000 part `51065319` as three perpendicular plane equations. Their independently solved intersection equals the translation of a repeated common placement and the world origin of each centred placement. Fourteen later Surface-Offset2 placements repeat the same translation to within 9.814 × 10⁻¹⁸ m of the intersection. None of the three planes coincides with a parallel native face in the seventeen checked states. The comparison locates the datum geometry and does not identify the source face of any later cached offset.

[EXP-886](https://github.com/blussyya/sldprt-research-dump/blob/836a52972867cbd1b85506d10e39df0699e0f6f3/knowledge/evidence/2026-12-18_v0.5-EXP886.md) reads D1 and the placement 156 bytes later in seven Move Face records of code-10000 part `51065319`. Use the rotation’s first column U: the source plane is U·x + tₓ = 0 and the moved plane is U·x + tₓ = D1. Intersect the moved plane with each corner’s two unchanged neighbour planes. Thirty such corners agree with replayed native positions to 2.711 × 10⁻¹⁵ m; 42 other vertex occurrences stay fixed. Simply translating the old corner by D1 misses six corners at slanted joins. The comparison covers planar faces with straight trims only.

[EXP-887](https://github.com/blussyya/sldprt-research-dump/blob/69793f6422b027acd7e6848618676d52ab182472/knowledge/evidence/2026-12-18_v0.5-EXP887.md) matches all fourteen Surface-Offset2 caches to the fourteen faces on four native bodies. The remaining cache at byte 28,715 uses two finite line wrappers. Evaluate their stored trim endpoints on the basis lines before comparing the closed loop. The native trim intervals are bit-identical in four replayed states, and all fourteen matched loops agree at zero measured endpoint error. Neither the preceding native state nor the final state retains a face owned by this feature. This check does not assign a source selector or a tessellation rule.

[EXP-888](https://github.com/blussyya/sldprt-research-dump/blob/2e45743ab2fae9c8bd5fc76d82a9b11ada3a37c5/knowledge/evidence/2026-12-18_v0.5-EXP888.md) repeats the finite straight-trim comparison with the decoder rule on and off. It admits 70 previously skipped cached faces in 31 separate held-out parts at nine save codes. Each matches earlier native history, none the final body. The same check admits four more original caches: two have direct earlier matches, one matches only after a normal shift, and one remains unmatched. Four already readable held-out caches gain alternative normal shifts without changing match status. This supports finite lines, not arbitrary trimmed curves.

Two code-16000 face moves use the same positive normal translation as the code-10000 examples. In the eight-selection move, the earlier cap loops independently identify four planar walls and four cylinder walls. The cap planes translate 2 mm and the cylinders keep their axes while changing radius from 9 mm to 7 mm. The resulting boundaries recover all 16 cap vertices within 7e-18 m. Forty other vertex occurrences stay fixed, seven with new vertex IDs but unchanged incident edge IDs. The order that ties individual selection rows to faces is not known. [EXP-889](https://github.com/blussyya/sldprt-research-dump/blob/48833377bd75e63a94eb92562858a2680a62efb4/knowledge/evidence/2026-12-18_v0.5-EXP889.md)

In one code-6000 derived-edge list, all 23 outer wrappers reuse the same local feature, document object and stamp. Forty-one more typed name prefixes use a different document object and name 13 other features. The native 732-face body independently names the local feature as its last modifier. Neither that attribute nor the archive prefixes assign individual names to edges, and the external document handles are unresolved. [EXP-890](https://github.com/blussyya/sldprt-research-dump/blob/b56410e8a7c4e06cc50694b8134dfb81008e7b45/knowledge/evidence/2026-12-18_v0.5-EXP890.md)

Nine component-body capsules in code-6000, 10000 and 19000 files match their own native configuration by face, edge and vertex IDs and exact geometry, despite different body and atom IDs. The 535-face pair at the oldest and newest codes is the same geometry and should not count as two independent shapes. An identity matrix follows each capsule at one of three checked offsets. No nonidentity capsule placement was tested, and one candidate translation word carries nonzero low bits despite an exact vertex match. [EXP-891](https://github.com/blussyya/sldprt-research-dump/blob/307bf40cd427750f39fd46865b1ead44d6269980/knowledge/evidence/2026-12-18_v0.5-EXP891.md)

Two older Move/Copy records each preserve five indexed datum rotations. In the nonzero case the five archived origins follow the negative of the same 46.645 mm Move/Copy translation, rather than the unadjusted LWDATA origins. The fourth datum matches native support planes in both parts, but neither Move/Copy feature owns a body in the available history. In an independent face-plane record the correct sign matches face 83, while the wrong sign matches a different parallel face. [EXP-892](https://github.com/blussyya/sldprt-research-dump/blob/07c3723da768a2c5a876bd1526e4ae1d4ca46c99/knowledge/evidence/2026-12-18_v0.5-EXP892.md)

One code-10000 Move/Copy record selects a native imported LocalBodies atom and produces a new atom in a directly owned historical state. Its identity rotation and zero translation preserve all eight faces, 18 edges and 12 vertices by ID and exact geometry. The final configuration is a poor control because later features changed all 12 positions. The transform starts at a different offset than the newer checked records, and the mate's own edge selectors remain unresolved. [EXP-893](https://github.com/blussyya/sldprt-research-dump/blob/25d73d56dba90866c33d760a9cb35ef0971b4fca/knowledge/evidence/2026-12-18_v0.5-EXP893.md)

The literal arc-backup record carries two linked points and a separate center. Both endpoint radii agree in 31 original and held-out records. Six find a native circle in the same configuration or its history: one finite 30° trim and five full turns. One full turn is split across native edge segments. The remaining backups have no native circle match in the checked states, and equal endpoints alone do not prove a full turn. [EXP-894](https://github.com/blussyya/sldprt-research-dump/blob/dd2a8018e0abd128f2f11c47f2e0fe775c4a3ff0/knowledge/evidence/2026-12-18_v0.5-EXP894.md)

The same three-point layout appears in 144 short-tag arc backups. Each participating stream has one structurally checked short tag; the full archive index was not replayed. Native history supports 35 of the original backups, including nine exact finite trims and twelve full turns. The held-out short forms read the same way but did not match a native circle at the stored location. [EXP-895](https://github.com/blussyya/sldprt-research-dump/blob/cc43fd2e6e1750e3825423ef6f859a3b2559addc/knowledge/evidence/2026-12-18_v0.5-EXP895.md)

The arc backup is not a substitute for its named source curve. In 103 counted receiving arcs, all 309 backup XY pairs match the receiving sketch bits and the third coordinates are zero. Nineteen of 27 comparable local source arcs disagree even after reversal. This check establishes the receiving sketch coordinate space, not the part-space placement or source geometry. [EXP-896](https://github.com/blussyya/sldprt-research-dump/blob/008390d9f4acb96149534e1c9aece7cc33a341a8/knowledge/evidence/2026-12-18_v0.5-EXP896.md)

Using an independently checked receiving sketch frame, 78 of 88 arc backups match native circle geometry, versus 22 left in their stored coordinates. The 56 extra matches include 17 exact finite trims. Twenty-three matches fail all three untransformed, wrong-sign and transposed controls; other cases are less discriminating. This validates the receiving transform on those scopes, not the identity of their external sources. [EXP-897](https://github.com/blussyya/sldprt-research-dump/blob/0703caa3d7c3d4c9b9aabb7f36fa07e9034c7f6c/knowledge/evidence/2026-12-18_v0.5-EXP897.md)

Line backups carry two linked endpoints in receiving sketch space. Of 544 complete records and one separate unresolved footer, 509 bind to counted receiver lines in the stored endpoint order at 1 pm. Reverse order and a two-byte coordinate shift miss every bound receiver. Eight of 26 resolved local source lines disagree, so the copied points should not be substituted for the named source. [EXP-898](https://github.com/blussyya/sldprt-research-dump/blob/a47ae2f3de8a49e35eb634db86038af8d7934fba/knowledge/evidence/2026-12-18_v0.5-EXP898.md)

Applying the checked receiving frame gives both endpoints of a native straight edge for 343 of 462 line backups. Relative to the stored coordinates there are 248 new matches and six direct-only counterexamples. A unique native edge exists in at least one checked state for each match; five records also have ties in other states, so the endpoint test does not assign a source across history. [EXP-899](https://github.com/blussyya/sldprt-research-dump/blob/c2aa94de2375172a4532e5edcc2f3b39c0a07756/knowledge/evidence/2026-12-18_v0.5-EXP899.md)

The linked points in the arc backups are checked, but the candidate footer is not a proven boundary in 71 original records. Sixty-five purported text fields contain control bytes and six are empty after a nonzero prefix. The earlier footer label assignments were withdrawn where they lacked independent support. The receiver and native geometry checks use the earlier point fields and remain valid. [EXP-900](https://github.com/blussyya/sldprt-research-dump/blob/0c418c161622503f3b4f20863d3bc2daf67ecb9a/knowledge/evidence/2026-12-18_v0.5-EXP900.md)

The standalone point layout gives 508 receiving point copies with identical XY bits and zero third coordinates. A short point tag gives a coordinate start 20 or 24 bytes after the saved version word; an inline class declaration adds 25 bytes. The shift control rejects all nonzero receiving points. One comparable named local source disagrees with its receiving copy, and the zero fields still lack a semantic assignment. [EXP-901](https://github.com/blussyya/sldprt-research-dump/blob/0fd56e595ec790baaf1d772e40e8b69c8ea0f8b7/knowledge/evidence/2026-12-18_v0.5-EXP901.md)

Checked receiving sketch placements give a native vertex for 203 of 486 standalone point backups. Relative to using the stored points directly, there are 120 new matches and one direct-only counterexample. Every match has a state with one matching vertex; two point backups have ties in other states. These are part-space geometry checks, not external source assignments. [EXP-902](https://github.com/blussyya/sldprt-research-dump/blob/c2244a7eb245dda3241619308aea87517ffc5c0f/knowledge/evidence/2026-12-18_v0.5-EXP902.md)

Among 283 posed receiving points without a vertex witness, 25 lie inside a native finite edge trim and 21 are at a midpoint within 1 nm. Only two of these supports reject every tested placement control. The midpoint is a geometric observation, not a decoded sketch relation, and no source feature is assigned by the trim match. [EXP-903](https://github.com/blussyya/sldprt-research-dump/blob/9cc1d2d082872716fbcc70aa01ab69b7fc339e18/knowledge/evidence/2026-12-18_v0.5-EXP903.md)

[A counted terminal span also identifies external point backups when there is no version marker](https://github.com/blussyya/sldprt-research-dump/blob/16853cf2de508c73064742f369db2f9368af5580/knowledge/evidence/2026-12-18_v0.5-EXP904.md). All 81 accepted rows repeat nonzero receiving sketch coordinates exactly in the checked layout. Two competing typed rows in the independent set miss by 0.166 mm. The two original rows with a checked receiving pose also land on native vertices in the owning context; all 78 posed independent rows lack a native vertex match in the checked states. The field identifies a receiving point, not necessarily a native vertex.

[Three archived flat boxes independently preserve the earlier bracket's smaller flange span](https://github.com/blussyya/sldprt-research-dump/blob/534d49dc20aa67f4434cea8d3d0fb6705f8e16e1/knowledge/evidence/2026-12-18_v0.5-EXP905.md). Adding the inverse of the previously measured 2.794 mm display offset to the lower native region makes all four bounds agree in ten of sixteen box and state comparisons. The unmodified body, opposite sign, and 1 µm larger shift give no matches. The first archived box still differs. The offset is measured from a separate display comparison; the result does not recover a native state with that shape or predict the shift without that measurement.

[Counted sheet-metal tables link body atoms to the features that last changed them](https://github.com/blussyya/sldprt-research-dump/blob/69bcdfcaba3fd12655d18c5f52ca1acc07fe46a0/knowledge/evidence/2026-12-18_v0.5-EXP906.md). Both saved IDs agree with native history for 68 of 72 entries over five save codes. All 65 parent links resolve inside the table, and 54 identify bodies in the immediately preceding native state. One five-parent entry names five bodies that coexist in that state. Four entries in the code-18000 panel have no matching atom in the checked native partition.

[Five named combine inputs predict sixteen new vertices without display data](https://github.com/blussyya/sldprt-research-dump/blob/de376315f0e5b132caf7bb6668961f2b94e01bd4/knowledge/evidence/2026-12-18_v0.5-EXP907.md). Intersecting the finite source lines with the two source circles yields exactly the sixteen new vertices, within 6.993 × 10⁻¹⁸ m. A 1 µm larger radius gives no matches, and unbounded lines produce sixty-four extra occurrences. This checks one combine's geometry, not a general boolean or triangle-order rule.

[The guarded combine result field agrees with four native output bodies](https://github.com/blussyya/sldprt-research-dump/blob/0df5e3b0472310f51f68eceb0ab32193b72826c4/knowledge/evidence/2026-12-18_v0.5-EXP908.md). Its offset varies after the feature-name record. Two code-16000 examples also store eleven paired source atoms that disappear across the native transition while the other body and feature pairs persist. The two other examples verify the output atom only; the earlier source references do not identify the immediate predecessor.

[All 72 checked flat patterns repeat the atom of their sheet body](https://github.com/blussyya/sldprt-research-dump/blob/8ea7a684bc67cc25824fc34ee7a8e6ea83b9cad1/knowledge/evidence/2026-12-18_v0.5-EXP909.md). Read the u32 eight bytes before the class in code 7000 and twelve bytes before it in the four later tested codes. The copy assigns ten checked rectangles to separate bodies even when bounding-box sketch IDs repeat. A linked archive atom does not guarantee that a corresponding native body or matching geometry remains.

[Seven archived rectangles select a unique native body state](https://github.com/blussyya/sldprt-research-dump/blob/f24bfd0e925558e8da84c31c96bac46df77f88a7/knowledge/evidence/2026-12-18_v0.5-EXP910.md). Two tray boxes match their own bend development, and three bracket boxes match their own bodies only with the earlier 2.794 mm displacement. The smallest tray box still differs from its earlier stock by 500 mm in width, and the earliest bracket box misses by 17.158 mm without the displacement. Three other rectangles name atoms absent from the checked native partition.

[Eight legacy flat boxes use shorter point and line records](https://github.com/blussyya/sldprt-research-dump/blob/fafefe1fdcf9826f18f349ffaf0e1ec0528040e8/knowledge/evidence/2026-12-18_v0.5-EXP911.md). Code 7000 uses 178-byte points and 84-byte lines. Twenty-three separately sourced code-16000 rectangles use the newer widths, and five have duplicate full-width placements. In both layouts, the four lines close and each point's two saved references identify those lines. The shapes alone do not establish that the owning native body has the same developed extents.

[Twenty placements use the abbreviated form without a stored rotation matrix](https://github.com/blussyya/sldprt-research-dump/blob/7963f405d9645da4174518cf0b6a8a35af2dbcef/knowledge/evidence/2026-12-18_v0.5-EXP912.md). A zero flag precedes three zero translations and unit scale; the two records are 101 bytes apart instead of 173. This resolves the apparent missing placements for the two larger tray boxes and eighteen code-16000 boxes. Three newer boxes agree with their owning native XY vertex bounds, but the other fifteen do not match folded vertex bounds.

[The thirty-one remaining scoped box sketches explicitly store zero point and line counts](https://github.com/blussyya/sldprt-research-dump/blob/74b956ac0169fd7e86ba28ccdbe2a3155c5300a1/knowledge/evidence/2026-12-18_v0.5-EXP913.md). Their short array class matches the populated boxes in the same stream. Thirty empty sketches still name an atom and modifier present in native history, so the zero sketch counts do not imply a missing native body. The writer's reason for leaving those arrays empty remains unknown.

[The stored D2 value of 0.125 predicts two flat flange widths](https://github.com/blussyya/sldprt-research-dump/blob/5217315c089b1ada7524afa6b96f279feb20089d/knowledge/evidence/2026-12-18_v0.5-EXP914.md). Use the native inner radius plus D2 times stock thickness when developing the arc. Both boxes agree within 2.776 × 10⁻¹⁷ m. The former half-thickness rule misses by 0.884 and 1.178 mm, and the simple sum still does not explain a third flange on a previously combined body.

[Walking connected native bend faces reproduces seven flat boxes without using prior boxes or display data](https://github.com/blussyya/sldprt-research-dump/blob/4ed49549aa0cb1200fef19dce9b6e62ae24b5c66/knowledge/evidence/2026-12-18_v0.5-EXP915.md). Six contain bends; one requires carrying the development through two successive bends before reaching the other box axis. All seven agree within 10.735 pm on the tested part. Four other states have no qualifying connection from the stock plane in this walk. Matching these bounds does not recover display triangles.

[The older sheet-metal templates store D2 = 0.5](https://github.com/blussyya/sldprt-research-dump/blob/609aa1a21a1f47d8c0a5485f7b6647164610afd2/knowledge/evidence/2026-12-18_v0.5-EXP916.md). Their factors agree with eight checked widths over three save codes; substituting the newer example's 0.125 fails all eight. Use the actual native radius and measured stock thickness: per-body template defaults can differ from the effective bend. The comparison does not establish the selector for a custom bend allowance.

[The remaining late boxes need coplanar patches and finite arc extrema](https://github.com/blussyya/sldprt-research-dump/blob/071ba3bbdcc33619c139a88445db16f60c4fad67/knowledge/evidence/2026-12-18_v0.5-EXP917.md). One box agrees exactly with both five-face native skins. Three others miss by 15.826 mm if only vertices are used; extrema inside the supported circles reduce that gap to 24–37 nm. That is not a 1 nm match, and the surface-parametric trims remain outside the check.

[Twenty code-7000 boxes carry explicit placement pairs 167 bytes apart](https://github.com/blussyya/sldprt-research-dump/blob/33600246b2a535fd7be159047a1181a025bba8e9/knowledge/evidence/2026-12-18_v0.5-EXP918.md), including twelve boxes with no stored points or lines. The later 173-byte stride fails each of them. For the populated records, the stored orientation and translation identify an exact native plane in four of eight cases. The boxes belong to two configurations of one part.

The twenty checked code-7000 sheet-body templates store their f64 values after six zero bytes, measured from the preceding `ff ff ff ff` sentinel. The older short read expects two. Separate dimension labels confirm 56 values. Four native sheet gaps agree with the stored 1 mm thickness, but the folded-to-flat X extent still differs by 108.219 mm in the tested bend walk. [EXP-919](https://github.com/blussyya/sldprt-research-dump/blob/134cf54fd5e75c85491460dcd46f38f53c039961/knowledge/evidence/2026-12-18_v0.5-EXP919.md) records the fields and failed bounds.

The longer zero prefix is not confined to sheet bodies. [EXP-920](https://github.com/blussyya/sldprt-research-dump/blob/076ad4959e1492d3d9a394ceb6e7811036bda399/knowledge/evidence/2026-12-18_v0.5-EXP920.md) finds 489 scoped named scalars in original last-save codes 7000, 8000 and 9000, plus 4,293 in a separate code-9000 set. All match at the longer offset and reject the old read. Unmatched rows and save code 6000 are not covered; the label check alone does not identify the geometry that consumes a value.

Use the owning native body and its immediate predecessor to check a legacy fillet radius. [EXP-921](https://github.com/blussyya/sldprt-research-dump/blob/dae0105636962d8ce7c326614379648a13d7b9bc/knowledge/evidence/2026-12-18_v0.5-EXP921.md) finds exact D1 radius bits on 18 of 19 code-8000 fillets and all 149 code-9000 holdouts. Cylinders use the radius, tori use the minor radius, and rolling `BLENDED_EDGE` type R uses the magnitudes of both range words. One source feature has only spline faces; two repeated values on a variable fillet do not identify its individual radius assignments.

The spline-only fillet left open by EXP-921 does not have a constant principal radius equal to D1 on six sampled trimmed patches. [EXP-922](https://github.com/blussyya/sldprt-research-dump/blob/955cae10a0e4031cd16a9fbd20aca54eca123b81/knowledge/evidence/2026-12-18_v0.5-EXP922.md) finds a minimum 0.490301 mm difference over 17,124 points and leaves two unclosed parameter charts untested. Do not substitute D1 for the spline's actual curvature.

A cone, apex, full rim and adjoining cylinder can coincide across two features in one configuration. [EXP-923](https://github.com/blussyya/sldprt-research-dump/blob/0230f7ff10b8c66356647d59e7cbbc31bc62c484/knowledge/evidence/2026-12-18_v0.5-EXP923.md) rejects 57 such observations with conflicting kind-74 face claims. In 109 genuine later observations, the claim retains the originating feature and the replay chain reaches its owning state. Do not infer ownership from the geometry alone.

Ten checked code-8000 variable fillet rows carry two copies of a section center and several copies of the radius. [EXP-924](https://github.com/blussyya/sldprt-research-dump/blob/2f0839b9fa85e847b3675231d0bb1e819f9d2e9d/knowledge/evidence/2026-12-18_v0.5-EXP924.md) uses those values and a preceding finite native line to predict 20 trim endpoints within 3.284 × 10⁻¹⁷ m. The two procedural intersection trims get a support-distance check, not an exact curve solver. The radius law between sections remains open.

Archived body atom 105 and three typed face names select all ten earlier variable-fillet corners without reading point coordinates. [EXP-925](https://github.com/blussyya/sldprt-research-dump/blob/855164c3af306138a54e682637fe55394dd78a7c/knowledge/evidence/2026-12-18_v0.5-EXP925.md) finds the same corners as EXP-924. Leaving out the face roles gives two to eight choices per row, and incrementing them can select a different valid corner. Some earlier states share the names, so the replay step still matters.

The counted code-8000 variable-fillet edge list has five rows. [EXP-926](https://github.com/blussyya/sldprt-research-dump/blob/d1b3ec463f4afb57526863b9044977aa837f59a0/knowledge/evidence/2026-12-18_v0.5-EXP926.md) independently selects all five earlier native lines, with the first two face names giving their sides and the next two setting the endpoint order. Swapping the endpoint names reverses all five. The reader reaches the following ten-vertex list without a byte search; the 74-byte edge trailers are still unassigned.

The two varying straight-edge bands use `r(t) = r0 + (r1 − r0)(3t² − 2t³)`; the other three keep a constant radius. [EXP-927](https://github.com/blussyya/sldprt-research-dump/blob/fa587ef7f33e7462ea0ea8363fd91d83894d81a6/knowledge/evidence/2026-12-18_v0.5-EXP927.md) recovers the five ordered rational spline control grids and 525 interior points. The source names set both chart directions. The 20% extension of two constant-radius support surfaces was observed in the native domains and is not yet an archive rule.

Four earlier circular edges connect the five verified straight-edge bands. [EXP-928](https://github.com/blussyya/sldprt-research-dump/blob/9eedb8bce90c6b13d9b1f866c4921e8d2a2f98e3/knowledge/evidence/2026-12-18_v0.5-EXP928.md) reconstructs their torus axes, centers, radii and all sixteen finite trim bounds from the old circles and archived sections. Every minor radius matches by bits. The observed patches are bounded by quarter turns in both angular directions; this is not a tessellation rule.

The five spline bands' 20 finite trim bounds agree with the reconstructed section law on 174 points. [EXP-929](https://github.com/blussyya/sldprt-research-dump/blob/0549f34de3bbc1d00a29a309499b20e43de1d473/knowledge/evidence/2026-12-18_v0.5-EXP929.md) also finds two exact quarter-circle intersection charts whose stored parameter span differs from true arc length by 15.357 µm. These parameters cannot be substituted for arc length when placing interior mesh points. Neighboring old-face trimming and the original triangle order remain unverified.

The counted variable-fillet lists and duplicated triples transfer across six sampled save codes. [EXP-930](https://github.com/blussyya/sldprt-research-dump/blob/2f35a10b38a63af138c8a11985f4eaafb5ace0cf/knowledge/evidence/2026-12-18_v0.5-EXP930.md) checks 240 independent later files: not one of their 1,938 nonzero sections reproduces the finite endpoint pair with the right-angle rule from the code-8000 part. The newer original also fails both of its nonzero sections. A repeated triple and even a matching corner distance do not establish that geometry.

Projection onto two earlier support planes recovers all eight endpoints of four code-11000 trims. [EXP-931](https://github.com/blussyya/sldprt-research-dump/blob/e7ebafe13069aa0eb88f923a0bb7b859d2ea9483/knowledge/evidence/2026-12-18_v0.5-EXP931.md) finds that their spline-plane intersection charts nevertheless bow 91.286 µm out of the predicted planar section arcs. Do not substitute a circle just because the endpoints and radius agree.

The later code-16000 variable fillet retains both zero-radius vertices. [EXP-932](https://github.com/blussyya/sldprt-research-dump/blob/d6f55d153155ddc7e815c7cc2558e90e9ca023fd/knowledge/evidence/2026-12-18_v0.5-EXP932.md) reads two ordered old intersection edges and all four vertices from 20 archived face names. The edge list selects atom 162; the individual vertex body slots are zero, and companion 143 is unassigned. The two 2 mm triples are not unchanged vertex coordinates.

The first edge-dimension body word at byte 11 matches the native owning atom on all 976 tested rows across six save codes. [EXP-933](https://github.com/blussyya/sldprt-research-dump/blob/7d7adcef9569b3d8f001a7bdc7c99474beeffe55/knowledge/evidence/2026-12-18_v0.5-EXP933.md) rejects the second word as a general owner: it differs in 33 scopes, and no differing nonzero value identifies the same body node on its earlier native chain. The later checked vertex-body slots are zero; use the parent edge scope rather than interpreting those zeros as object IDs.

The two later zero-radius sections each collapse a complete spline control column to an unchanged native vertex. [EXP-934](https://github.com/blussyya/sldprt-research-dump/blob/6a01125113253faebd27fdbc6924287edae29747/knowledge/evidence/2026-12-18_v0.5-EXP934.md) verifies one three-coedge boundary at each tip. The two positive triples are 2 mm from their old plane and cylinder supports but are not on either new 2 mm cylinder's axis. Do not infer the resulting surface from radius agreement alone.

Four cached displays lag their model counters by 18 to 152 counts. [EXP-935](https://github.com/blussyya/sldprt-research-dump/blob/d34561bb06e0d89e0d94f5bea39554eccf2575e5/knowledge/evidence/2026-12-18_v0.5-EXP935.md) finds none of their 148 missing face IDs in the 64 earlier native states or the four final states. Counter differences do not show whether a missing number reflects a different shape or a different naming scheme, and the checked histories do not supply those IDs.

On the two save-code-11000 planar-footprint checks, five display IDs missing from every tested native state still have a final native plane with the same finite straight-edge footprint. The bidirectional boundary error is at most 28 nm. The ID changes are +1, +1, −3, −3 and +4, not one fixed offset. The other 30 missing plane records are not explained by this check; curved trims are outside its test. [EXP-936](https://github.com/blussyya/sldprt-research-dump/blob/fd7cfe2feec758f0c3c3da88e1551eecab9e03c6/knowledge/evidence/2026-12-18_v0.5-EXP936.md).

For code-8000 curve pattern 914 in `0739c559`, the saved direction and 6.35 mm step reproduce 32 new vertices and 16 named faces' complete boundary vertex sets on copies 1–4. Native names identify the same four seed faces for all seven copies, but extrapolating the straight step does not reproduce any of copies 5–7. This does not validate the saved curve path, trim interiors or original triangles. [EXP-937](https://github.com/blussyya/sldprt-research-dump/blob/0aa1e3b9d84e8796690a72a3070b5132c70c3cea/knowledge/evidence/2026-12-18_v0.5-EXP937.md).

In `0739c559`, mirror feature 919's saved plane and nested native names identify and reflect all 32 added faces to within 5.12 fm at the boundary vertices. An unlabelled vertex match cannot distinguish this reflection from a translation; the translation fails 16 of the named face comparisons. The literal mirror plane word joins 9 of 18 original configuration rows and 2 of 2 independent rows to same-configuration lightweight planes. This does not identify the nonjoining words or establish the other mirror modes, curve interiors or tessellation. [EXP-938](https://github.com/blussyya/sldprt-research-dump/blob/b4bab16de157e1f59f27727f81da0c28eadfdbe6/knowledge/evidence/2026-12-18_v0.5-EXP938.md).

The atlas refinement for verified mirror and curve-pattern fields leaves 12,754,135 extracted bytes outside selected records, including 6,100,263 in ResolvedFeatures. Another 12,935,108 extracted bytes are explicitly unknown inside located records. Expanded coverage did not change. These are totals across the original set, not missing geometry from one part. [EXP-939](https://github.com/blussyya/sldprt-research-dump/blob/01b5e23af966df58345c1871a2fe75826cdca61f/knowledge/evidence/2026-12-18_v0.5-EXP939.md).

The same curve pattern's typed profile selects sketch 909. The 29.336 mm line and 15.875 mm arc predict the remaining three turn angles. A tangent correction derived from the earlier 1.27 mm cylinder radius gives all 12 curved-copy analytic supports within 0.106 fm; two shifts agree on those supports. Neither gives the finite curved boundaries, and no display mesh was used to obtain the path. [EXP-940](https://github.com/blussyya/sldprt-research-dump/blob/ac14bdb58d6857283e285ede357d284cdbe9879d/knowledge/evidence/2026-12-18_v0.5-EXP940.md).

A chord-count model fitted to the full sphere and torus predicts both quarter-torus grids using the same assumed setting, but predicts 68 cone sectors where both cone saves have 48. The apparent Config-N quality candidate is always 95 in 508 original and independent records, including the cones. No source setting was identified. [EXP-941](https://github.com/blussyya/sldprt-research-dump/blob/f81c86de0c4d632aaeec5fe5337da4b17ae6f54f/knowledge/evidence/2026-12-18_v0.5-EXP941.md).

For three closed spheres, growing strips backwards through the seed list and stopping at a pole gives all 13,464 ordered triples without any measured strip lengths. The SW2011 seed list also gives all 4,488 triples on the separate SW2016 sphere. The grid size and initial seed list still came from display witnesses; the transfer does not select them in a new file. [EXP-942](https://github.com/blussyya/sldprt-research-dump/blob/c12a1dcd2de51b31303e5ede3abbf9d0a97cffd8/knowledge/evidence/2026-12-18_v0.5-EXP942.md).

The legacy 3D sketch in `300f9732` stores 52 world-coordinate triples in each of two configurations; all 52 copy exactly. Twenty nonzero rows match same-configuration native history and none of their point words is a native vertex ID. Two measured distances use positional slots rather than those words; one alternative slot shares the same coordinates. The other 19 nonzero rows and the following relations remain unassigned. [EXP-943](https://github.com/blussyya/sldprt-research-dump/blob/82a176e3f15b3e92199caabe618a5eb31a0fe4f8/knowledge/evidence/2026-12-18_v0.5-EXP943.md).

All nine literal 3D point-to-plane envelopes reach their point slot and plane class across five save codes. The seven independent samples confirm the scalar and handle widths. A zero first plane word occurs in both continuation forms, so it cannot pick the format alone. The plane identity, scalar's geometric meaning and two exceptional continuations remain unassigned. [EXP-944](https://github.com/blussyya/sldprt-research-dump/blob/bc65926ef039bfbd773349907110bcd060c9059b/knowledge/evidence/2026-12-18_v0.5-EXP944.md).

The 3D-reference atlas patch locates 283 more extracted bytes, 124 with meanings still unknown. It leaves 12,753,852 extracted bytes outside selected records, including 6,099,980 in ResolvedFeatures; another 12,935,232 are explicitly unknown inside located records. Expanded coverage is unchanged. [EXP-945](https://github.com/blussyya/sldprt-research-dump/blob/fe26e11e1e58aaaa390bf272a9d5bff9017e78c3/knowledge/evidence/2026-12-18_v0.5-EXP945.md).

For code-14000 flange 57 in `86514282`, the parent D7 and D8 give the height and stock thickness. Their difference, 19 mm, gives all four lip heights exactly from the earlier edge. The four bend children each have a different D8, 0.75 mm, whose role remains unknown. This verifies the four lips, not the full wall and closure trim geometry. [EXP-946](https://github.com/blussyya/sldprt-research-dump/blob/8a2cc7dc239f9cc86eeb86fe9fe5cf649d370ec8/knowledge/evidence/2026-12-18_v0.5-EXP946.md).

The archived path and earlier stock reproduce all 60 added curve-pattern vertex positions within 4.985 fm. Clipping gives 56 tangent-generator endpoints and four extra seam vertices on copy 5. The alternate tangent shift from EXP-940 fits the supports but misses six curved-copy vertices. This still does not recover the full native curve records or exact tessellation. [EXP-947](https://github.com/blussyya/sldprt-research-dump/blob/1454e7a2da95c4851b779adb76884ed520884cb2/knowledge/evidence/2026-12-18_v0.5-EXP947.md).

The same curve pattern's earlier stock and copied supports give four ellipse supports and all 159 saved positions in twelve two-cylinder charts. The wide rows carry optional surface parameter pairs and ordered unit tangents. Four charts include positions on the opposite cylinder half, so the chart extent is not the retained trim. [EXP-948](https://github.com/blussyya/sldprt-research-dump/blob/200656acfaac9325e3f20a739d8f7d94b152ea81/knowledge/evidence/2026-12-18_v0.5-EXP948.md).

The literal Config-N reference-plane object carries three bounding-box triples and a half-diagonal in 246 original and 250 held-out parts. The candidate is checked by corner order, midpoint and diagonal, and 12 original records do not pass. Eight analytic controls agree with bounds computed from native geometry; the cone and sphere controls even store bit-identical boxes and use the same 5 mm radius, yet save 48 and 68 sectors. Replacing an approximate box with the exact saved one does not resolve their sector-count difference. This does not identify the document's quality setting or a shape-specific selection rule. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/e2a28040b82d523f456220c4560e485bdd43e678/knowledge/evidence/2026-12-18_v0.5-EXP949.md)



The 246 verified reference-plane box records add 19,680 extracted bytes to the original atlas. The census leaves 12,734,172 extracted bytes outside selected records, including 6,099,980 in ResolvedFeatures. A further 12,935,232 extracted bytes have explicit unknown labels. The expanded sections retain 13,994 bytes outside selected records and 179,266 explicitly unknown bytes. These are totals across 217 parts, not a measure of missing geometry. [Atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/bea522236b1189d33efac533332c5225006213ca/knowledge/evidence/2026-12-18_v0.5-EXP950.md)



The saved box can mix native states. In one code-12000 part its limits agree with the final native envelope, while the centre and half-diagonal agree with state 413. Neither state matches the whole record. In three code-18000 configurations exact final limits coexist with half-diagonal errors of 82.076–437.514 µm, so do not accept the half-diagonal on the strength of the limits alone. The atlas leaves these exceptions unassigned. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/b2a69df6b57efddb246fff53d189dab318158ab8/knowledge/evidence/2026-12-18_v0.5-EXP951.md)



In one code-16000 linear pattern, little-endian dimension values give counts 16 and 1 and pitches 3.2 mm and 10 mm. The active pitch and native copy ordinals place all 120 named faces at their earlier trim shape along native −Z. All 660 directed coedges agree at five samples each to within 0.016 fm; sign reversal and the X/Y substitutions fail. The first five words of each nested name select the earlier face in this control. The sixth can change for a copied type-74 name. The observed −Z direction is not yet read from a general direction selector. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/2c5279d83f1340bc4d5a083d18c9d6cae655d9d3/knowledge/evidence/2026-12-18_v0.5-EXP952.md)



In a code-16000 thin cut, eight new type-78 walls agree with earlier type-81 walls bearing the same local indices at a 0.4 mm offset. The nearest earlier surfaces are a different owner's walls, 0.2 mm away. Separate thin cuts give cap spacing and cylinder offsets that agree with saved dimensions, but equal scalar values or already-existing caps prevent assigning every dimension role from those measurements. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/c013ea5d968813ac966327fd4ad82749128a798b/knowledge/evidence/2026-12-18_v0.5-EXP953.md)



The two initial references in a literal linear-pattern surface-ID object start at body offsets 2 and 18. Each has a little-endian class word, document word, feature ID and saved second. Across 8 original and 6 independent records in six save codes, the first ID and second match the native pattern owner and the second pair matches one nested seed. More seeds can follow at other offsets; the second reference is not an exhaustive seed list. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/d19839d019663c62076d9e063590e4b71ac5d8e4/knowledge/evidence/2026-12-18_v0.5-EXP954.md)



For the checked linear-pattern prefixes, a pair of little-endian copy indices follows at offsets 36 and 40 in code 11000 and 40 and 44 in codes 14000 and 18000, relative to the owner prefix. The indices and two nested seed words agree with 377 native names. In four code-18000 configurations the archive retains eleven groups each, while native names show only five, four, eleven and eleven groups. Keep the saved groups separate from the copies present in a particular native state. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/56bd2c5cdd8838cdb27c9d18c5ac9121012939b1/knowledge/evidence/2026-12-18_v0.5-EXP955.md)



The checked pattern prefixes and copy indices place 5,387 additional bytes in the original ResolvedFeatures atlas. Across 217 parts, 12,728,785 extracted bytes remain outside selected records, including 6,094,593 in ResolvedFeatures. Another 12,935,219 extracted bytes have explicit unknown labels; the two expanded counts remain 13,994 outside and 179,266 explicitly unknown. These are byte totals, not missing-geometry totals. [Atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/5c89d754207e39d68fa0885851fd9bcc82c959f1/knowledge/evidence/2026-12-18_v0.5-EXP956.md)



For the checked code-16000 linear pattern, two archived face names also supply the direction. In the earlier native state their planes meet at a single straight edge. The ordered normal cross gives −Z, opposite the edge's stored +Z. That direction and the saved pitch place all 120 earlier named faces and their 660 directed coedges within the measured bounds. Omitting the second name's final word admits a different plane; that candidate and the reversed cross fail. This does not establish a general direction selector. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/cbf1922cf345b2111b3f8456f4d661719c0e34d3/knowledge/evidence/2026-12-18_v0.5-EXP957.md)

In 1,256 independently matched closed cone grids, the native circle basis gives the angular phase once the measured sector count is supplied. All 1,824 rings pass the phase check; a half-sector shift fails all of them. The coedge-order and face-sense diagonal rule fits 501 of 568 two-ring grids, including all 162 through save code 7000, but misses 67 newer ones. Twenty-eight tested faces have fewer than 24 sectors, so do not impose that floor on every complete cone. The grid count and strip seeds still need separate source rules. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/c9626a34ee8ab2f39c5154ccb7f69bb0afadc6b0/knowledge/evidence/2026-12-18_v0.5-EXP958.md)

All 68 native shared-ring components with at least two checked cone bands use the same saved sector count across those bands. Nineteen same-body groups contain different counts, so native connectivity is a narrower constraint than body membership. A code-15000 part has equal 16 mm outer radii but 52 and 44 sectors in two different bodies. A single minimum-chord deviation using the raw radius fails across the part. The sample does not rule out body-specific sizing or select the count from connectivity. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/c9626a34ee8ab2f39c5154ccb7f69bb0afadc6b0/knowledge/evidence/2026-12-18_v0.5-EXP959.md)

Measuring the two separate native body boxes explains why the equal-radius cone bands can admit different counts under one fitted setting. At the older deviation factor and Q=22 their 52 and 44 sectors both fit. The newer factor needs disjoint integer Q sets for the pair, although it fits 47 of 50 parts on the broader sample; the older factor fits 42. Neither uses a quality field recovered from source or gives one Q across parts. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/42b759a1e6164c8a404ab4e11e50015636fef01b/knowledge/evidence/2026-12-18_v0.5-EXP960.md)

Removing the two CAM streams leaves the native configuration and built geometry unchanged in all 124 checked parts, covering 13,268 native faces. The machine archive has its own counted text and object records. Its separate simulation facet value did not fit the three checked above-floor cone grids at the tested unit scales. Treat this metadata as separate from the native body and do not use that field as a direct display tolerance. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/352303c89df82d561a4edf9b851497917bc35353/knowledge/evidence/2026-12-18_v0.5-EXP961.md)

The original atlas now places 426,930 additional counted-text bytes in the CAM archive. Across 217 parts, 12,301,855 extracted bytes remain outside selected records, including 477,508 CAM bytes and 6,094,593 ResolvedFeatures bytes. Another 12,935,219 extracted bytes have explicit unknown labels. The expanded counts stay at 13,994 outside and 179,266 explicitly unknown. The new labels identify text framing and payload ranges, not solid geometry or machining behavior. [Atlas audit](https://github.com/blussyya/sldprt-research-dump/blob/5eacf259cfaffbcb44e5ad2ebe60c9fcae267f9c/knowledge/evidence/2026-12-18_v0.5-EXP962.md)

The fitted body-box quality sets do not identify a stored quality word. In 77 save-code, factor and metadata-family comparisons, neither the fixed-offset search nor 714,641 comparisons relative to unique class declarations find a value in every relevant part's fitted set. This negative result does not rule out a different formula, encoding or stream. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/00d6cc44bffd2d603ce16903907cd0f78bcc4995/knowledge/evidence/2026-12-18_v0.5-EXP963.md)

The 585 literal right- and left-trim prefixes each identify an indexed sketch. Short forms place the local trim number at body byte 14; longer forms include a counted configuration name before the same indexed fields. Comparing independently read sketch arrays, the two number columns both give a unique row in 243 cases but point to different rows in 152 of those. Do not choose a column just because the value exists in it. The saved reference seconds are earlier than the indexed sketch seconds in these cases. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/b8dc2d6bfa2e520eed3b48110640780a111187b6/knowledge/evidence/2026-12-18_v0.5-EXP964.md)

Literal right/left trim references give an indexed sketch and a local number. Check both sketch segment columns: they point to different rows in 152 comparisons. On the finite native-line tests, only the second column fits 25 configurations of the code-9000 part `118a3cb0`, while only the P-number column fits `1ee60868` at code 15000. Congruent native loops can still give several edge pairs. The two files do not establish a save-code rule. The [prefix offsets](https://github.com/blussyya/sldprt-research-dump/blob/b8dc2d6bfa2e520eed3b48110640780a111187b6/knowledge/evidence/2026-12-18_v0.5-EXP964.md), [atlas patch](https://github.com/blussyya/sldprt-research-dump/blob/6f115d4d6a435fc82653dc7c68090442b0437ec5/knowledge/evidence/2026-12-18_v0.5-EXP965.md) and [native comparison](https://github.com/blussyya/sldprt-research-dump/blob/8968a8362086e9794a56b5317920c6727c57fcea/knowledge/evidence/2026-12-18_v0.5-EXP966.md) keep that distinction.

One code-10000 annotation has 47 top-level text objects and two 16-object custom-property lists. The property prefixes select an exact caption substring; the nested glyphs reproduce a brace-form copy of the expression. The saved bare key does not prove the note stores an evaluated value. The [checked annotation reader](https://github.com/blussyya/sldprt-research-dump/blob/54730ea81b876019876d439aa9c96308949510d5/knowledge/evidence/2026-12-18_v0.5-EXP967.md) locates these bytes without reading them as native geometry.

A `moFilletSurfIdRep_c` prefix at +2 matches a stamped type-72 native owner, and its u32 at +14 gives a native face key in 118 of 130 checked literals. Ten replayed states still have several faces with the same key. A `moMirPatternSurfIdRep_c` prefix additionally holds a stamped seed at +18 in 14 of 19 records; its following number has no common checked key rule. The [literal and repeated-name tests](https://github.com/blussyya/sldprt-research-dump/blob/847c183652e55ac85ceaf58aec0572bdf3429c10/knowledge/evidence/2026-12-18_v0.5-EXP968.md) preserve the unmatched rows.

Final analytic shape and release do not alone determine saved tessellation. In three code-15000 control pairs the analytic supports and every trim loop agree, but one save has four more nondegenerate display triangles. The checked native cylinder axes and local X directions reverse. Both copies retain the same base angular intervals; the copy with more triangles includes the antipodal station on each odd ring. An even-ring control retains all ring vertex bits. The [paired comparison](https://github.com/blussyya/sldprt-research-dump/blob/e93a31fb2ac5d27a7e8d1de9aa065429862f7154/knowledge/evidence/2026-12-18_v0.5-EXP969.md) does not assume the reversal caused that insertion or equate saved mesh with STL export.

For a two-ended cylindrical face with complete circular trims, express each native trim circle's X direction in the cylinder's chart. Given the measured regular sector count, retain that direction as an extra sample when it falls off the regular grid. The [cross-corpus check](https://github.com/blussyya/sldprt-research-dump/blob/7d09e4b8f7bfb751634d4bd74e01943dd0c35304/knowledge/evidence/2026-12-18_v0.5-EXP971.md) explains all 251 single extra stations and matches 11,101 of 11,105 rings that admit a regular base. Four rings have other stations and one has no checked base. This is a source rule for the trim station, conditional on base density; it does not select the sector count.

A body-wide chord deviation fits the measured base counts on 218 of 219 checked analytic bodies before any off-grid trim station is added. In `3edbf014`, four 1.5 mm cylinders and four 2 mm cylinders each use 315 sectors on the same body. The two radii require disjoint deviation intervals, so changing the shared box alone cannot make the chord rule fit. The [body-box test](https://github.com/blussyya/sldprt-research-dump/blob/3c7b4c6b8f62f37589cfb444773d3e8795e86d8b/knowledge/evidence/2026-12-18_v0.5-EXP972.md) does not recover a stored quality value or an angular control for the exception.

A compact offset-face wrapper in `51065319` contains both its stamped local owner and a nested stamped seed/key. Thirty-one archive rows select all 18 type-55 names on the 14 native faces matched independently to cached geometry. Four faces have two names in each of four earlier states. Eleven candidate owner positions remain unmatched. The [checked name join](https://github.com/blussyya/sldprt-research-dump/blob/ccf2faa648986a75f0042f041d2ac3969691ff73/knowledge/evidence/2026-12-18_v0.5-EXP973.md) does not infer external document identity from the context words.

Given the measured base counts, native cylinder evaluation rounds to the exact three float32 position words on 277,155 of 293,923 checked ring vertex records. The largest rounded position discrepancy is 2 fm, and every mismatching component lies within 0.286 pm of zero. Snapping tiny coordinates to zero improves one fixture set and worsens the other. The [position check](https://github.com/blussyya/sldprt-research-dump/blob/8352552387818f507ec7cf3d4e3ad393384ecc01/knowledge/evidence/2026-12-18_v0.5-EXP975.md) separates geometric agreement from bit-exact reproduction; it does not predict density, normals or triangle order.

The four cylindrical rings with extra points beyond the single-anchor rule all share those points with the native adjoining planar face under the same saved edge label. Forty-four of the 46 positions agree bit-for-bit. In the code-9000 case, the two faces split 22 consecutive intervals of a 23-station base at their midpoints and leave the closing interval unsplit. The [shared-edge check](https://github.com/blussyya/sldprt-research-dump/blob/2445c4bb73dddaf228ea19f2eb9569d7891fdfaa/knowledge/evidence/2026-12-18_v0.5-EXP976.md) does not identify the source trigger for this pattern.

The fitted cylindrical density does not identify a stored quality setting. A [non-display metadata search](https://github.com/blussyya/sldprt-research-dump/blob/12085b1c05083cbe085bbcaebc48c236d8a5bed4/knowledge/evidence/2026-12-18_v0.5-EXP977.md) checks both documented quality formulae and direct deviation encodings on 180 single-body files. No fixed or class-relative position fits a discriminating group. Other encodings and density rules remain open.

The [configured contour read](https://github.com/blussyya/sldprt-research-dump/blob/436d1b28fb49576e61799d8db7670352d73a5949/knowledge/evidence/2026-12-18_v0.5-EXP978.md) locates 462 four-name groups beyond the original literal-prefix tests. The checked edge header leads to one shared configuration string, sketch ID and reference second per group. A 12- or 16-byte gap follows the string. Some held-out gap bytes are nonzero. The local number still needs the appropriate segment namespace and is not a universal P-number key.

Four code-18000 configurations of `c613782b` store 38 counted sketch regions followed by the [eight selected groups](https://github.com/blussyya/sldprt-research-dump/blob/ef4d21b445163eaf40ed287921820de1a354650f/knowledge/evidence/2026-12-18_v0.5-EXP983.md): seven single circles named by their P numbers and a slot ordered by the 1-based permutation 4, 3, 1, 2. Selection order changes between saves. The [native comparison](https://github.com/blussyya/sldprt-research-dump/blob/10ee456e9bca932df138f62556aed1f75d0489dc/knowledge/evidence/2026-12-18_v0.5-EXP981.md) recovers the same eight loops on 18 caps; adjacent face names select one of four geometrically symmetric placements. The [counted region read](https://github.com/blussyya/sldprt-research-dump/blob/8e991e5e82244b1c9db6d39130d312ac3fac3a71/knowledge/evidence/2026-12-18_v0.5-EXP980.md) still leaves the higher line slots outside its checked source table.

ResolvedFeatures can hold multiple zlib chunks in one native cache. Read two little-endian lengths before GUID `231dd571da8148a2a85898b21b89ef99`: the outer length exceeds the inner by five bytes. The inner length includes the GUID, each pair of expanded and compressed counts and its zlib data, then an eight-byte zero terminator. All 3,631 checked frames reach the native XT terminator. Three originals need 2, 5 and 212 chunks; a single-chunk reader truncates them. [Frame layout and census](https://github.com/blussyya/sldprt-research-dump/blob/5849a24ac7fbeb71d21cec64d9d1de1133c72f35/knowledge/evidence/2026-12-18_v0.5-EXP986.md). The two checked slot configurations in `c613782b` repeat one byte-identical cached face. Its 16 loops match earlier faces in both configurations; one configuration no longer has a matching final face. [Same-configuration native control](https://github.com/blussyya/sldprt-research-dump/blob/2236522bcaa18ac256fa06481a748083301a6f2f/knowledge/evidence/2026-12-18_v0.5-EXP985.md).

Native caches often store earlier faces. Comparing complete planar loops yields 3,220 same-configuration matches; 3,122 appear only in the checked earlier states. An expanded spline and intersection check matches 243 of the 264 caches left out of the analytic comparison. [Analytic loops](https://github.com/blussyya/sldprt-research-dump/blob/22abc4cacd954c1235aec64c90d9bcc9490c833e/knowledge/evidence/2026-12-18_v0.5-EXP988.md) · [Spline and intersection checks](https://github.com/blussyya/sldprt-research-dump/blob/1a8b26171e8d21991ea32d62e981e45d1728ac2d/knowledge/evidence/2026-12-18_v0.5-EXP990.md). The expanded cache ledger accounts for 20,516,409 bytes. Its missing pointer targets occur only in `BODY.next`, `BODY.previous` and `ATTRIB_DEF.next`; the cache does not give those targets locally. [Payload ranges](https://github.com/blussyya/sldprt-research-dump/blob/b869afb7d9e8324a211e0ca411b8e60e7e8b7387/knowledge/evidence/2026-12-18_v0.5-EXP989.md). The extracted atlas refines previously generic compression ranges and leaves the nested payloads in their own ledger. [Extracted atlas](https://github.com/blussyya/sldprt-research-dump/blob/d5131cd502ade4f781fae1c722e15e54247b8cce/knowledge/evidence/2026-12-18_v0.5-EXP987.md).

Shared circles can carry a combined station set. In code 9000 part `5265b0e7`, the cylinder and annulus both use a 46-station grid with station 45 absent on their shared edge. Given the measured count, gap and starts, two strips match all 182 saved ordered triples with winding. [Strip check](https://github.com/blussyya/sldprt-research-dump/blob/49b76b01b7776c4e422cdd023c4250a7a39581de/knowledge/evidence/2026-12-18_v0.5-EXP991.md). In code 19000 part `696d56a5`, measured 53- and 75-station grids on other cylinder and torus rings predict the 126 shared stations after dropping two nearby cylinder stations. [Joined boundary](https://github.com/blussyya/sldprt-research-dump/blob/45e3f65469fc90787efcefcfd953c8f900216393/knowledge/evidence/2026-12-18_v0.5-EXP992.md). The other 22 comparable cylinder/torus seams fit one grid. None of these checks derives the counts from native fields. [Transfer check](https://github.com/blussyya/sldprt-research-dump/blob/0311b353fbb7bceae8c2aa62bd1e9266316c2af3/knowledge/evidence/2026-12-18_v0.5-EXP993.md).

A cached face can come from `Config-N-GhostPartition`. Five caches absent from the ordinary partition comparison match ghost heads in their own configuration, with zero position error and 24 matching coedge tags. Keep ghost matches separate from ordinary final geometry. [Ghost checks](https://github.com/blussyya/sldprt-research-dump/blob/7b5ddecc9e68fd6668c6542aa0e62ee5dd966047/knowledge/evidence/2026-12-18_v0.5-EXP994.md).

Legacy code-7000 flat patterns store two identical placement records 167 bytes apart. The third stored column and the signed local translation match faces for 16 of 20 records, including four inclined records where the third row gives no parallel plane. [Flat placements](https://github.com/blussyya/sldprt-research-dump/blob/9ea96ef3211e0df817ed44494a15e91c593d8bdc/knowledge/evidence/2026-12-18_v0.5-EXP995.md). In another legacy form, two earlier axis objects give the signed plane normal and origin; the older rotated variants use the stored matrix transposed. Native cylinders confirm the two axes in nine configurations. The other 16 archive copies match cylinders only in other configurations and cannot stand in for their own native bodies. [Two-line poses](https://github.com/blussyya/sldprt-research-dump/blob/ae3c09285220d164e2882b97084a96bc7a4f20e7/knowledge/evidence/2026-12-18_v0.5-EXP996.md) · [Native axis check](https://github.com/blussyya/sldprt-research-dump/blob/204e0ff50892cc008bfaff7e52ff67cfed08e9f8/knowledge/evidence/2026-12-18_v0.5-EXP997.md).

The remaining checked two-line reference planes use either parallel temporary axes or nonparallel sketch lines. The seven temporary pairs name the two earlier native cylinders by feature, timestamp and local key. In the four older held-out files, the saved sketch frames recover both finite lines, including their endpoints and signed directions. These four files share a design. [Plane poses](https://github.com/blussyya/sldprt-research-dump/blob/2f2735305a9243d433ea0c5bb2c80082ed932c67/knowledge/evidence/2026-12-18_v0.5-EXP999.md) · [Native axis names](https://github.com/blussyya/sldprt-research-dump/blob/ff788605c42c035840630c98b47a6b60085c3ec8/knowledge/evidence/2026-12-18_v0.5-EXP1000.md) · [Finite lines](https://github.com/blussyya/sldprt-research-dump/blob/125d32961da5fdc201bec03d9bd8a79d2ad3c9af/knowledge/evidence/2026-12-18_v0.5-EXP1001.md).

After a display dimension's four counted strings, four f64 point triples can store the two repeated ends of a distance or two rays with a shared pivot. For 110 distance records, the second saved unit vector follows the measured chord. Thirty-five records locate native circles by opposite endpoints or by their centre and size. For 210 of 227 typed angle records the rays give the stored angle within 1 nrad; 14 more have coincident rays and a stored full turn. The two checked Draft exceptions give the lengths and angles of earlier native corners between two orthogonal drafted sides, but their point triples do not match native coordinates directly. [Distance fields](https://github.com/blussyya/sldprt-research-dump/blob/36a224fc9417289dc95854c1500f521256ad6e5b/knowledge/evidence/2026-12-18_v0.5-EXP1002.md) · [Angular rays](https://github.com/blussyya/sldprt-research-dump/blob/7b41b27d177801d6adf9685f1800e28b13cf52e6/knowledge/evidence/2026-12-18_v0.5-EXP1004.md) · [Earlier draft corners](https://github.com/blussyya/sldprt-research-dump/blob/7aff48125745af9561d1d68faa5f97fa97f4233c/knowledge/evidence/2026-12-18_v0.5-EXP1005.md).

Four populated legacy flat boxes in `300f9732` put their local origin at a native vertex where three incident planes agree with the stored axes. The four other populated boxes have no native vertex at that origin in the checked configuration histories. In the same part, sheet-body template frames identify an earlier bend axis: 18 later frame origins shift by 1 mm in world X and 0.5 mm in Z while the native bend stays on the first frame's line. [Box origins](https://github.com/blussyya/sldprt-research-dump/blob/835f85849355d06f90f88db7007b029db1aaab10/knowledge/evidence/2026-12-18_v0.5-EXP1006.md) · [Bend frames](https://github.com/blussyya/sldprt-research-dump/blob/fdd942b08fc7634d0ff281a915aa33f7c7b5dfd2/knowledge/evidence/2026-12-18_v0.5-EXP1007.md).

The 310-byte display tail can store the projected length at +274 after its four counted strings. In 633 of 637 distinct, paired-point records with zero at +40, +274 gives the point separation projected onto the unit vector at +194. The later value at +298 can differ or be zero. In four cases both lengths are zero, but the projection still agrees with a typed D1 and the native cap separation. [Projection fields](https://github.com/blussyya/sldprt-research-dump/blob/08b59e9270a843e042e13c44386ad8534ca34ea8/knowledge/evidence/2026-12-18_v0.5-EXP1010.md) · [Native depth checks](https://github.com/blussyya/sldprt-research-dump/blob/068595431422cbb0f34ce66ab225460fb57e92c8/knowledge/evidence/2026-12-18_v0.5-EXP1012.md).

An option value of 0.01 occurs in both parts with 315-station cylinder rings and in 820 option records with different measured counts. The nearby flag and unit-table step also transfer to four older examples with 24 stations. These fields do not give a cross-release selection rule. [Dense-ring option comparison](https://github.com/blussyya/sldprt-research-dump/blob/7c321ae8fe1371699327337c602535e2df953f0c/knowledge/evidence/2026-12-18_v0.5-EXP1008.md).

The atlas leaves 12,099,658 extracted bytes outside selected records across the 217 originals, of which 5,892,396 are in ResolvedFeatures. Another 12,997,663 extracted bytes lie inside selected records with explicitly unknown meanings. The checked display gaps add 132,696 bytes, including 68,424 whose purpose remains unknown. These are range counts, not a count of missing native geometry. [Updated atlas](https://github.com/blussyya/sldprt-research-dump/blob/f7ff94d5b71bc03fc7d2b55a36e5c801ccab6060/knowledge/evidence/2026-12-18_v0.5-EXP1011.md).

### Legacy extrusion state and dimension tails

In the checked code-9000 extrusion class, read u32 at 18 bytes after the end of the feature ID. Zero has a directly named native face in the same configuration's head; one has none in the checked heads or histories. The six states independently read from the embedded design table agree. All 39 one-word cases come from configurations of one part, so do not extend this offset to other versions or feature classes. See [the native and workbook checks](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1015.md).

The two projected-length fields are not interchangeable. In the tested distance form with zero at q+40 and a unit vector at q+194, q+274 holds the projected separation when checked. In the tested positive q+40 form, q+40 agrees instead; q+274 need not agree. See [the transfer tests](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1013.md).

### Embedded items

OleItems starts with a little-endian u32 count. The tested zero-count streams end there. In the one-item streams, a counted ASCII class name follows the marker and schema. The u32 18 bytes after the name gives the nested compound-file length. The OLE signature begins at 41 for CRectItem or 45 for CWordRectItem. The SolidWorks trailer is outside that length; its extent pair can differ from the cached presentation dimensions. [All 14 nested allocations close](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1018.md). The payload formats and unknown wrapper fields remain separate from native geometry.

### Stored boxes and cylinder counts

Replacing the calculated native body box with the checked saved configuration box changes no candidate quality list across 181 single-body parts. The two diagonals are identical in the dense part whose two radii require disjoint chord intervals. [This box substitution does not resolve the grid count](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1017.md).

### The named link closes a configuration object group

In the checked CnfgObjs design-table part, read each feature object under the first named configuration link that follows it. The link's counted name and ID agree with the manager records. The preceding and following assignments both happened to pass the original limited native check. The independent workbook separates them: the group before its own named link matches all 1,160 lengths and all 580 suppression states, while moving it one link in either direction matches 849 of 1,140 lengths and 544 of 570 states.

Read the parameter count 12 bytes after the object flag when the four bytes before the count are zero. Each checked item has a declared or referenced class, a counted Unicode name, an f64 value and a 16-byte tail. The parameter grammar reads in five save codes; the workbook ownership check comes from one code-9000 part. See [the boundary and state comparisons](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1022.md).


In the same code-9000 archive, a guarded `CObject` packet names
an earlier object slot and a target kind. The following link
owns all 406 checked references; the previous link owns none.
The ten bytes between slot and kind still have unknown roles,
and these references do not identify native bodies.
[Packet boundaries and scope](https://github.com/blussyya/sldprt-research-dump/blob/3f38631a2189f1f16cfda4643ed8682f47918a31/knowledge/evidence/2026-12-20_v0.5-EXP1489.md).


Three additional code-9000 files recover 154 parameter
references with different words after the `CObject` string.
That trailing word is not the packet count. The subsequent
configuration link still owns the references.
[Further layouts](https://github.com/blussyya/sldprt-research-dump/blob/53178a56f7727783f2ecd218ce7a4590236b1e67/knowledge/evidence/2026-12-20_v0.5-EXP1494.md).


Two code-15000 CnfgObjs archives repeat a 192-byte appearance
body after a locally allocated `moVisualProperties_c` tag.
The copies identify the class and end boundary, not the
rendered properties. In a separate three-file sample,
`moParameterToleranceData_c` rows follow a two-byte count.
Each row holds a counted name and 30 bytes whose field
roles remain open. The independent Net checks did not
reproduce either guarded layout.
[Appearance](https://github.com/blussyya/sldprt-research-dump/blob/0cebc5c2fd21358b0dc655186eb679add01c532b/knowledge/evidence/2026-12-20_v0.5-EXP1498.md)
and [tolerance lists](https://github.com/blussyya/sldprt-research-dump/blob/f02391bbdc27253476edfc87660fb514a1df7062/knowledge/evidence/2026-12-20_v0.5-EXP1499.md).


Independent Keyword dimensions agree with 44 of the 45 named
tolerance rows. Only one also has an RF scalar with a verified
same-configuration bind; that file has no semantic PMI record.
The nominal value is not present in the candidate body's f64
positions. Do not infer a mode or variation from the name.
[Scope comparison](https://github.com/blussyya/sldprt-research-dump/blob/fd5eab99c86fea9fb188824cc5635ca9bd6cdca0/knowledge/evidence/scripts/EXP1499/scope-comparison.md).

### Historical parameter differences can change native geometry

For one code-9000 part, neither of the two measured historical widths is just a stale label. The 23 archives missing from the current manager each differ at two named lengths from their closest current table row. Both lengths agree with the saved sketch corners and with rectangular trim loops in earlier native bodies of the same archive. Substituting the current table width finds no matching loop in all 46 historical cases. A closest row is not a configuration alias; four archives also disagree on two native suppression states. See [the parameter comparison](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1024.md) and [the native trim checks](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1025.md).


A different archived scalar agrees with the separation of two
parallel feature-161 planes in 11 same-configuration native
heads. Both planes have independent names on the same body.
The other 14 checked heads have no matching named geometry;
leave their scalar role open.
[Native plane separation](https://github.com/blussyya/sldprt-research-dump/blob/5dc161cb6919fc0d7b27febc434a656b0afb866d/knowledge/evidence/2026-12-20_v0.5-EXP1495.md).

### Two grids on one circle

The remaining irregular cylinder ring in the base-grid check is shared with a torus. The two unshared rings give 53 cylinder stations and 75 torus stations in their native charts. The shared edge retains all 75 torus stations and 51 cylinder stations. The two omitted cylinder stations lie 61.70 µm from a torus station, versus at least 185.10 µm for a retained cylinder station. Each face stores all 126 shared stations; 125 match their coordinate bits. [The same-edge comparison](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1029.md) explains the irregular ring with measured counts. It does not give a source-only density rule or a general merge threshold.

### Choosing between shared-edge grids

The two-grid ring is an exception in the checked parts. In 74 of 75 comparisons, the torus grid alone accounts for the shared cylinder-to-torus edge. In 44 of those cases, retaining independent cylinder stations would add points absent from the file. A second code-19000 file with the same 53 and 75 counts and phases saves only the 75 torus stations. The [cohort comparison](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1031.md) therefore does not support a rule that always merges the two grids. [No fixed chord-deviation ratio](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1034.md) fits the 12 unequal pairs under the tested radius choices.

### Compact configuration object references

In the five checked CnfgObjs streams, read compact references after the named configuration or property helper record. The first u16 is an object slot in the archive's class/object table. After ten bytes of unassigned fields, a u16 value of 8 refers to a parameter and 128 refers to a part object. All 1,505 references resolve to an earlier object of that class in the same configuration. The slots do not name native faces or edges. See [the allocation replay and scope checks](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1032.md).

Secondary Parasolid frames can store a pre-edit body. [EXP-1039](https://github.com/blussyya/sldprt-research-dump/blob/0fe31e3c3e27f923eae0d8db90653b5aebd4cdab/knowledge/evidence/2026-12-18_v0.5-EXP1039.md) read thirteen auxiliary frames without display streams. Six face signatures matched the selected final body, four matched an earlier state, two stored no faces and one held stock before a reflection. Match the configuration and state before you use a secondary frame. Its face count alone does not identify the final body.

The right-side token count in an equation includes its leading equals sign. [EXP-1040](https://github.com/blussyya/sldprt-research-dump/blob/5d4179f3172cac64be2b943535fdd0d300785663/knowledge/evidence/2026-12-18_v0.5-EXP1040.md) checked 154 count-one equations against their stored formula text. Later records repeat the quoted left operand; codes 6000 and 7000 put an empty or unquoted string first. The code-6000 operator object's text can also be empty. Equation references and evaluation still require separate checks.

The presence of `moCThreadRefMgr_c` settings is not a cosmetic thread. [EXP-1043](https://github.com/blussyya/sldprt-research-dump/blob/56b23e82de2e49da70aaf81f625cb79ae6120e56/knowledge/evidence/2026-12-18_v0.5-EXP1043.md) found active settings in 51 files; none had a saved thread band. All seven files with a band had a separate typed reference holder. Nine more files had a holder without a saved band. This identifies distinct record forms, not a native thread or a one-to-one overlay reference.

For a closed convex planar quad with four straight edges, number the directed start vertices from the first stored FIN. The native tuple order `(2, 3, 1), (1, 3, 0)` matches 17,379 of 17,380 paired saved faces in [EXP-1045](https://github.com/blussyya/sldprt-research-dump/blob/4d1458622343dc1658201d8ced0f3d008f757059/knowledge/evidence/2026-12-18_v0.5-EXP1045.md). One reflected face uses the other diagonal, and its saved stock explains the diagonal without reproducing the exact tuple order. The check matches a face against saved geometry but uses no saved triangle to propose its diagonal. It does not predict the tessellation of curved or subdivided faces, or file-wide STL order.

A three-corner planar face saves `(1, 2, 0)` in native FIN order. All 1,576 checked triangular faces also match the float32 position bits in [EXP-1046](https://github.com/blussyya/sldprt-research-dump/blob/e713efd3234f67f65b8e2f62ed3e36cd767d95d3/knowledge/evidence/2026-12-18_v0.5-EXP1046.md). The pentagon strips require a measured start; the tested geometric rankings do not choose it.

[EXP-1049](https://github.com/blussyya/sldprt-research-dump/blob/b7767ec74da1628d6a52098b5c9c976b737e0857/knowledge/evidence/2026-12-18_v0.5-EXP1049.md) reconstructs the 604-byte STL payload in twelve existing six-face pairs without display data. Swap the final two faces in the native enumeration, use the quad tuples, and scale metres to millimetres. The tested code-4700 exports use positive-zero normal components; code 15000 keeps the cross product's signs. All 144 triangles and their attribute words match. There are six distinct payloads; this test excludes the 80-byte header, other part layouts and other export settings. [EXP-1048](https://github.com/blussyya/sldprt-research-dump/blob/af1133eb59a788706e305016606b8af8e6af4be7/knowledge/evidence/2026-12-18_v0.5-EXP1048.md) has a code-3400 saved face-order counterexample.

Use `SHELL.face` and follow `FACE.next` for the order of faces in one solid shell. [EXP-1052](https://github.com/blussyya/sldprt-research-dump/blob/9ffce5b4cd2098c6b45c546e4827c46bbfdfcf5b/knowledge/evidence/2026-12-18_v0.5-EXP1052.md) reproduces all 32 checked six-face and 19 through-hole saved face orders, including the code-3400 order missed by the final-two swap. It also gives the order of the faces present in the 19 through-hole STLs. Eight of those STLs omit a native face; do not copy that omission. [EXP-1053](https://github.com/blussyya/sldprt-research-dump/blob/16daf788e8559c2ac39776956cabb5ac975bd259/knowledge/evidence/2026-12-18_v0.5-EXP1053.md) verifies 164 complete analytic sequences with 5,075 matched faces, including 82 independent Net parts. These checks do not order multiple shells or choose triangles inside a holed cap.

The earlier bare-body quad layout needs a separate start rule. In [EXP-1050](https://github.com/blussyya/sldprt-research-dump/blob/3092718d9a129b55f3f6ada8a8381ee3cfac1d80/knowledge/evidence/2026-12-18_v0.5-EXP1050.md), only five of nine checked code-629 quads use the newer FIN start. The other four keep the alternating strip but shift its start. [EXP-1051](https://github.com/blussyya/sldprt-research-dump/blob/5eb4cd910bf1fdd98f2ef84855b4c65e3dffc5d8/knowledge/evidence/2026-12-18_v0.5-EXP1051.md) verifies whole face and tuple order on three entirely triangular bodies; 24 of their 1,452 triangles still differ in position bits.

Native shell order has one checked trim-level exception. In one code-11000 part, all 15 saved boundaries match finite native trims within 3.279 nm, but the first linked face occurs seventh in the saved mesh. The first nine raw IDs match an earlier shell order, although two of those nine boundaries already include the later holes. Do not use that earlier shell as a replacement. [EXP-1059](https://github.com/blussyya/sldprt-research-dump/blob/5d6aa67c5b408a6d12549d7e0163a5daaa9a9990/knowledge/evidence/2026-12-18_v0.5-EXP1059.md) compares the exact states and trims.

The existing through-hole exports also rule out one guessed cap triangulation rule. Of 31 exported caps in the controlled code-4700 and code-15000 parts, 21 cannot satisfy local Delaunay constraints under any constant positive planar metric, even when each cap gets its own metric. [EXP-1058](https://github.com/blussyya/sldprt-research-dump/blob/d68995f8988606e5e5c4805d7c424dd5e556bedf/knowledge/evidence/2026-12-18_v0.5-EXP1058.md) uses the exported vertices as a diagnostic; it does not choose the connectivity or order from native data.

The 310-byte dimension display tail has a second little-endian f64 direction at +194, measured from the end of the four counted strings. In the independently tagged Net set, projecting the difference of two repeated attachment points onto this axis gives both saved lengths at +274 and +298 in all 3,346 eligible cases at 1 nm. The two directions need not have the same sign or be perpendicular: 15 Net examples are opposite and two are oblique. [EXP-1060](https://github.com/blussyya/sldprt-research-dump/blob/723a6fe9929b3461c24b513fec0619bc487ab59c/knowledge/evidence/2026-12-18_v0.5-EXP1060.md) gives the test conditions. The 282-byte form has no checked second direction at that offset. The direction is not a world-space placement, and the original controls in EXP-1010 include exceptions to treating +298 as a universal length.

Two unchanged native planar FIN loops yield different display counts after a re-save. The older code-6000 mesh adds two samples to one straight trim edge on each face and uses four nondegenerate triangles; the code-19000 mesh uses two. The extra samples are within 0.826 nm of the same finite native trims. [EXP-1063](https://github.com/blussyya/sldprt-research-dump/blob/aaddda30af9e828adbbc373ee07d3d20ca547bf6/knowledge/evidence/2026-12-18_v0.5-EXP1063.md) checks the face correspondence without trusting old display identifiers. Treat the exact single-quad rule as conditional on the saved mesh using only the four native corners.

On the controlled holed caps, adding one unknown weight per loop still leaves 12 of 31 impossible under the tested local rule, even when the quadratic metric varies by cap. [EXP-1064](https://github.com/blussyya/sldprt-research-dump/blob/865f28bdb4523b3b2917d84fb52bf4ddfb9056d8/knowledge/evidence/2026-12-18_v0.5-EXP1064.md) finds strict per-vertex weight fits when supplied the exported triangles. This does not choose those weights from native data. The twelve paired caps have identical XY sites but different connectivity, so one strict weighting of those shared sites cannot give both meshes.

The two older planar trim subdivisions can be evaluated from their neighboring native splines. Eight equal intervals over the full U domain put stations 3 and 4 on each finite edge; all four stored points match the native evaluations in signed float32. Sixteen intervals contain all sixteen measured extra points across the checked old and newer edges, but also unretained points. The grid is therefore a location rule for those cases, not a selection rule or an order rule. [EXP-1067](https://github.com/blussyya/sldprt-research-dump/blob/0cbff3f920b88038c4b2e2267c3c24504c8b6c35/knowledge/evidence/2026-12-18_v0.5-EXP1067.md) gives the native stations and negative controls.

A CMgr component list is scoped to its stored configuration. It can keep hidden sheets or atom keys from earlier states, and its count need not equal the visible head's body count. [EXP-1065](https://github.com/blussyya/sldprt-research-dump/blob/8a415b929b07af18a5e425bbf04e037f63cb006c/knowledge/evidence/2026-12-18_v0.5-EXP1065.md) checks whole lists against the owning configuration's native atom attributes.

A [wider spline check](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1071.md) found 162 exact float32 positions among 174 saved interior points on 111 checked edges. A fixed 32-interval full-domain grid produced 3,077 candidates. Four saved positions did not match the grid to 20 nm, and eight near matches differed by bits. Ordinary knots did not improve the result. This does not validate selection of retained sites or triangle order.

For [wide Extrusion display attachments](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1072.md), the archived rotation and a three-word vector place the attachment points on independently selected native cap planes in 243 archive records. Two records of one code-10000 part fail all tested frame forms despite having qualifying caps. The experiment does not assign the frame of the shorter prefix or the location of a point within a finite cap trim.

A [paired legacy spline check](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1074.md) places all four non-dyadic samples at a supplied fraction of 0.56 on four edges. The later save omits all four. Each of the eight remaining bit discrepancies is a near-zero midpoint component; seven source midpoint evaluations miss the saved bits. The tested files do not establish when to select 0.56 or how the writer rounds those midpoints.

The [legacy contour frame check](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1075.md) reads a fixed placement in save codes 9000, 10000 and 11000. It places both endpoints of 593 counted sketch lines on native straight edges. All tested lines match a single native face and state in 57 scopes; 29 of the original scopes test only one line. Two independent complete scopes reject every tested alternate frame. No native display triangles are needed; owning features and untested arcs and constraints remain open.

The [short bounding-box check](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1078.md) reads an empty list after the coordinates in 562 checked records across six save codes. Native centers and full diagonals match 226 records; typed literal boxes independently match 106. The witnesses overlap. Neither the short tag nor the box dimensions select a unique native history state.

A [feature-stream appearance check](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1077.md) reproduces a 1,001-byte payload in four configurations and the same bytes in the configuration manager. The match identifies appearance fields, not the face or feature to which they apply.

The [short-box GUID check](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1080.md) resolves 66 extensions to one native body ID per configuration. In 14 records the GUID and numeric box identify the same body in at least one saved state. Eight records pass both checks separately but identify different bodies or states. The GUID alone does not choose the cached box's source state.

The [cylinder count check](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1082.md) fits 676 of 677 bounded bodies with a chord deviation and a minimum of 12 or 24 sectors. The remaining body fits a minimum of 315. These fits use measured counts, and the metadata search did not identify the selector. The [literal 0.02 check](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-18_v0.5-EXP1083.md) finds the same word in 13 other checked parts with lower counts, so that word alone cannot select 315.

The [whole-cylinder strip check](https://github.com/blussyya/sldprt-research-dump/blob/c099b3b89f8e2e593b46740f8b2d1f3a9dd0483f/knowledge/evidence/2026-12-19_v0.5-EXP1085.md) gives four station orders. With the measured sector count and strip mode, they reproduce all 264,074 ordered triangle triples across 5,390 regular single strips. Split strips and extra trim stations are outside that result. The [float32 check](https://github.com/blussyya/sldprt-research-dump/blob/56d62198e9d3cdfe0ee52d177a411cc6de2efcd4/knowledge/evidence/2026-12-19_v0.5-EXP1086.md) matches 258,614 of 274,854 saved positions. The differences are confined to components below 1e-12 m and differ by at most 1.782 femtometres. [The Animator test](https://github.com/blussyya/sldprt-research-dump/blob/0290304579dbdbcc3f293e83eae5c521c2a32193/knowledge/evidence/2026-12-19_v0.5-EXP1087.md) includes byte-identical streams with opposite modes. Neither sector count nor mode is established from the source alone.

The [cylinder arithmetic checks](https://github.com/blussyya/sldprt-research-dump/blob/5d649ef11a6859e80fa8ab6dd719cc61d63a8760/knowledge/evidence/2026-12-19_v0.5-EXP1088.md) increase the exact position count to 259,313 with raw-axis projection. The [normal comparison](https://github.com/blussyya/sldprt-research-dump/blob/672d8de78f46eedeeaf4a40e6d1577fb78619eb0/knowledge/evidence/2026-12-19_v0.5-EXP1089.md) matches 244,399 of 274,854 saved normal triples after canonicalizing exact zero signs and evaluating the angle as a fraction of a turn. One of 10,780 repeated seam stations stores different normal bits at its two occurrences. This measures display normals given the observed grid. It does not establish a source-only grid or the normals written to STL.

The [nested face-name check](https://github.com/blussyya/sldprt-research-dump/blob/03f1f30f5dbc396f719a3b694bf49429ef6e552a/knowledge/evidence/2026-12-19_v0.5-EXP1090.md) finds exact native names for 5,324 of 5,470 shell records. The same fields plus a copy ordinal select all 28 checked curve-pattern faces in one part. References to ordinals 8 and 9 do not resolve. The [shell thickness check](https://github.com/blussyya/sldprt-research-dump/blob/1d8ff32a237b576a04b42111dd526f9fbbbf7f80/knowledge/evidence/2026-12-19_v0.5-EXP1092.md) gives the inward displacement for 1,264 plane, cylinder and spline offsets in the immediately preceding state of the same body. Code-8000 and code-9000 shell records place D1 four bytes later than the generic scalar reader. Two coincident planes and 20 changed spline bases are not included in the offset count. The checks do not recover finite trim curves.

The [planar shell boundary check](https://github.com/blussyya/sldprt-research-dump/blob/f173d8fc829db647acf7221f14ef96fbffa83bd3/knowledge/evidence/2026-12-19_v0.5-EXP1094.md) reconstructs all 96 vertices in five planar shell saves from named previous planes, D1 and the saved FIN topology. The [triangle check](https://github.com/blussyya/sldprt-research-dump/blob/6d858947921d01b5b1663f590f020fdad681e773/knowledge/evidence/2026-12-19_v0.5-EXP1095.md) reproduces the complete ordered display coordinates on three saves of one controlled shell without using display geometry as input. In the [paired export check](https://github.com/blussyya/sldprt-research-dump/blob/7836b80829a60564d2b388b95cb74518a1e00cf2/knowledge/evidence/2026-12-19_v0.5-EXP1096.md), the two code-15000 files also give the exact STL payload after its 80-byte header, including all 28 facet normals per file. The one older export omits the eight rim triangles despite its native body containing them. These are bounded results for the checked shell, not a general STL writer or an export rule for older files.

### Independent annular-shell and typed-name checks

[EXP-1099](https://github.com/blussyya/sldprt-research-dump/blob/d98cabb171e26a125e5d3a115a0da8bfbd0aa98c/knowledge/evidence/2026-12-19_v0.5-EXP1099.md) reproduces all 32 ordered display triangles of an independent code-9000 shell from its native face chain and FIN loops. All 1,152 position bytes match. Two code-11000 parts have matching corner sets but a different rim start or split. A code-5000 part has a stale display counter; no rounded native corner matches its cache within 20 nm in the checked states. This comparison does not use the display mesh to produce the positions.

[EXP-1100](https://github.com/blussyya/sldprt-research-dump/blob/55588f8e3810b909f99b4e62d9c5b26cd0d1fd01/knowledge/evidence/2026-12-19_v0.5-EXP1100.md) checks a local 28-byte cap and side name form in a code-16000 feature stream. Its three i32 words at +16, +20 and +24 match the stamped native tuple in 617 cap and 3,839 side records. The preloaded class tags are local and a tuple can recur across states. [EXP-1101](https://github.com/blussyya/sldprt-research-dump/blob/d94b142f63a35f6d924b3d12e5ed49d43ebfb066/knowledge/evidence/2026-12-19_v0.5-EXP1101.md) uses the first word to recover five exact planar side supports for one extrusion. The alternative secondary line ID misses by at least 1.5 mm at each of the twenty-six distinguishing references.

### Repeated sketch poses and finite native trims

[EXP-1103](https://github.com/blussyya/sldprt-research-dump/blob/3fd682a5947d9c8c6ba7eefa949dcc54650c7892/knowledge/evidence/2026-12-19_v0.5-EXP1103.md) matches 2,338 stamped side supports using twenty-four repeated code-16000 face-placement records. [EXP-1105](https://github.com/blussyya/sldprt-research-dump/blob/dd30867475b289d1a3fccca908750b05735f2412/knowledge/evidence/2026-12-19_v0.5-EXP1105.md) accounts for the other 212 in that scope by turning three sketch frames 180° without moving their origins. The tested geometry, not a decoded field, chooses those turns. [Independent files](https://github.com/blussyya/sldprt-research-dump/blob/432638d65ceea016167652cdbed5f75273a178dc/knowledge/evidence/2026-12-19_v0.5-EXP1107.md) disprove using the plane angle to choose: two oblique frames use their stored axes, while three axis-aligned native states contain faces requiring different choices under the same name test.

[EXP-1108](https://github.com/blussyya/sldprt-research-dump/blob/11ebd4f2bcece0bfab120d23140a5d7db3ef8063/knowledge/evidence/2026-12-19_v0.5-EXP1108.md) matches both projected endpoints of one straight FIN edge for 1,594 references. Six secondary IDs had selected the same infinite support but miss by at least 6 mm on the finite edge. Four other distinct source pairs still agree. This does not establish trim sweeps, axial levels or tessellation.

[EXP-1104](https://github.com/blussyya/sldprt-research-dump/blob/f35bbfc21bf5a4e096e3874302fa3e4ea740ef51/knowledge/evidence/2026-12-19_v0.5-EXP1104.md) checks two cap selectors on five native extrusion pairs. Selector 0 names the nearer plane; on two features that plane is already offset from the sketch. The native cap span, not the height from the sketch, matches the checked 6 mm D1. This test does not read the start offset. The [atlas refinement](https://github.com/blussyya/sldprt-research-dump/blob/5919ee00824ed8f2adbe9fc5e30bc9a5600504bd/knowledge/evidence/2026-12-19_v0.5-EXP1106.md) assigns meanings to 9,316 previously unknown key bytes without changing the outside-range totals.

### Compact and detailed configuration graphs

Before the detailed CMgr atom graph, [EXP-1109](https://github.com/blussyya/sldprt-research-dump/blob/386149c2b17e32d7022dbf22014c93362bfa1914/knowledge/evidence/2026-12-19_v0.5-EXP1109.md) reads counted atom-key pairs, an unknown word and counted links in child-parent order. All fields are little-endian u32. The second word of each key pair remains unknown. [EXP-1110](https://github.com/blussyya/sldprt-research-dump/blob/f1cdfbd677dddb371becb2c2d6c80cd7e13161fb/knowledge/evidence/2026-12-19_v0.5-EXP1110.md) extends the bounded reader to 693 tables: 305 graphs are identical, 381 detailed graphs are proper induced subsets and seven configurations have other edge differences. Six detailed edges have no compact path, even through removed keys.

[EXP-1112](https://github.com/blussyya/sldprt-research-dump/blob/ec50ddee7f42647c4700d67b9e580fd86bb2a964/knowledge/evidence/2026-12-19_v0.5-EXP1112.md) checks exact native body atoms in the owning configurations. No checked compact-only key occurs in a readable native state. Of the shared keys, 844 occur at the saved head and 2,769 occur only in history. Do not use either roster as an active body list. The [original atlas patch](https://github.com/blussyya/sldprt-research-dump/blob/f1cdfbd677dddb371becb2c2d6c80cd7e13161fb/knowledge/evidence/2026-12-19_v0.5-EXP1111.md) locates 15,588 CMgr bytes without assigning the trailer or second words.



Two checked CMgr tables put the compact child-parent list
before the roster. The counted lists and exact induced
edges agree with the separately checked detailed graph.
The reverse ordering leaves the bridge and each roster
entry's second word unassigned.
[Parent-first lists](https://github.com/blussyya/sldprt-research-dump/blob/08fda3b8982a93f7adc2a576067e73f72c9d800c/knowledge/evidence/2026-12-20_v0.5-EXP1501.md).

The short CMgr `User Generated` property tables use the preceding
counted label to distinguish a named configuration from document
scope. A document `@User Generated` table is not the preceding
configuration's property list. The original and independent same-scope
XML checks support the name and table framing; the two saved
strings cannot always be assigned evaluated and unevaluated roles.
See [EXP-1505](https://github.com/blussyya/sldprt-research-dump/blob/8263b39d21101827665b4f91765f50b6336813f6/knowledge/evidence/2026-12-20_v0.5-EXP1505.md).

Three full counted strings in a short external-document record
can match a separately typed `moExtObject_c` in the same Config-N
or ResolvedFeatures stream. Match the numeric configuration and
its declaration before accepting a copy. Two independent examples
match only a sibling and do not qualify. This does not identify
the short class number or the words after the copied text.
See [EXP-1517](https://github.com/blussyya/sldprt-research-dump/blob/b768a8d776abc276af4e3eea9cde6ea415eedb23/knowledge/evidence/EXP1517.md).

A literal `moSwiftSchemaRef_c` can copy the node name from
byte 43 of the same configuration's typed
`SWIFT/ConfigN-Schema1` stream. The checked copy is not the
configuration name or alias. The three words after it remain
unassigned. See [EXP-1518](https://github.com/blussyya/sldprt-research-dump/blob/1d676e8e30310235cf43d0a9d7ed976f735204cf/knowledge/evidence/EXP1518.md).

All ten checked code-3800 Net files formerly selected by the
single-native-configuration fallback have a CMgrHdr2 with no
row tail or footer. Require complete header consumption, exact
CMgr name and ID, and agreement between the active flag and
`ModelStamps` +4. This verifies the existing Config-0 choice.
Nine have nonempty native bodies; one has a genuinely empty
selected partition. Missing header or body evidence is a
different outcome. See [EXP-1521](https://github.com/blussyya/sldprt-research-dump/blob/822ca466d65dc5debbb3fd57111d90e7489bc039/knowledge/evidence/EXP1521.md).

The schema starts with the saved code and typed SWIFT schema
and node-name classes. Its counted name matches the exact
numeric configuration's manager copy. A typed detail-folder
frame follows the name in all 11 original streams and 10 of
14 independent streams. Read only fields in the guarded frame.
See [EXP-1524](https://github.com/blussyya/sldprt-research-dump/blob/f6ce3c0c7e8020cc6dbfd0ead2a4785031ddc9f2/knowledge/evidence/EXP1524.md).

A SWIFT face reference can match two native name records in
the same configuration. In [EXP-1527](https://github.com/blussyya/sldprt-research-dump/blob/c492986e61c78f06a283fe068e76e106e88ec410/knowledge/evidence/EXP1527.md), the two original
faces have distinct parallel plane supports. Do not select a
face by the last name word alone.

A copied archive placement can preserve the geometry without
uniquely naming its owner. [EXP-1519](https://github.com/blussyya/sldprt-research-dump/blob/e861e1bfd3499af9ee89b725061a02d1fc4601e6/knowledge/evidence/EXP1519.md) locates four exact
point/direction copies on named original native planes; the
independent near match does not pass exact source predicates.
[EXP-1525](https://github.com/blussyya/sldprt-research-dump/blob/0d59e073cf0a82a2baff0213aee5c29dd26a1b2f/knowledge/evidence/EXP1525.md) finds a line backup whose two saved points join a
native edge in five replay states. One endpoint differs from
the native vertex, and the preceding named face does not own
that line.

The three words after a matched SWIFT reference name have no
verified role. The first two equal one in all 25 comparisons,
so their two possible copies cannot be ordered by value. The
variable word fails the tested schema, configuration and body
joins. See [EXP-1530](https://github.com/blussyya/sldprt-research-dump/blob/bb4e9c45cee6b07910883956f7db9664ae3e52f2/knowledge/evidence/EXP1530.md).

The SWIFT release word matches a History row in all 11
original and 10 independent comparisons. The low three
build-date bytes occur in that row in 11 originals and nine
independent streams. Two independent matches use an earlier
date in the same row. One stream has no matching date. This
does not assign the fourth byte or select the latest save.
See [EXP-1533](https://github.com/blussyya/sldprt-research-dump/blob/37311faef92f38a9bea51e4afbd75e94219f55e7/knowledge/evidence/EXP1533.md).

The literal edge-radius class joins four native FIN side
pairs in five replay states. A separately saved scalar has
the same radius bits as 12 result cylinders in three other
states. Neither join assigns the class's component slot.
See [EXP-1531](https://github.com/blussyya/sldprt-research-dump/blob/db4fd8f7f850e7161595a82b388f2773d2d4156f/knowledge/evidence/EXP1531.md).

A later ResolvedFeatures frame can copy an earlier typed
plane placement and its corresponding LWDATA words. In
[EXP-1535](https://github.com/blussyya/sldprt-research-dump/blob/7c8ccf251a73fb7c4fb4b3946ee47a7fa2f3c09f/knowledge/evidence/EXP1535.md) the exact copy belongs to plane 193, although
the adjacent feature node names a different plane. The
copy assigns no ownership across the surrounding gap.

[EXP-1538](https://github.com/blussyya/sldprt-research-dump/blob/ce64b9444a58c8cb61f864c6335b601eb32e3846/knowledge/evidence/EXP1538.md) locates the appearance-end prefix in the same
numeric SWIFT and CMgr configuration. Ten original and
two independent schemas copy 93 bytes. The clock-shaped
field that follows differs from its CMgr counterpart.
It does not identify a clock event.

[EXP-1539](https://github.com/blussyya/sldprt-research-dump/blob/5fd5a59396bb96a1df85ca95a9dc5420b85be57c/knowledge/evidence/EXP1539.md) verifies four original lists of earlier body
atoms against same-body state backlinks, deduplicated by
first occurrence below the anchor atom. Six independent
lists match, one same-owner list does not, and two match
only a neighboring owner. A matching list does not
always name a unique archive owner.

A component can repeat a native body atom without
selecting its saved state. [EXP-1545](https://github.com/blussyya/sldprt-research-dump/blob/bbd11e0c5e0eace3cc2a41401460f73d3af2add2/knowledge/evidence/EXP1545.md) verifies five
such words against the indexed feature and the exact
same-body face name. The matching face also occurs
in other replay states.

A repeat appearance body is not a body selector.
[EXP-1549](https://github.com/blussyya/sldprt-research-dump/blob/ac0d0e977d7e4139989c335c5dd4a94c0529b175/knowledge/evidence/EXP1549.md) finds 82 ordinary Config-0 occurrences
of each checked 152-byte CMgr appearance body.
A distinct literal face-reference prefix has one
archive counterpart but does not identify a native
face owner.

A nested RF selector can choose a reference plane
rather than a native face. [EXP-1550](https://github.com/blussyya/sldprt-research-dump/blob/6105323ba203ce5d48992a50fb9da19a6ed7452a/knowledge/evidence/EXP1550.md) checks three
same-configuration LWDATA placements. The origins
and translations are bit-exact. One rotation word
differs only in the sign of zero. The adjoining
stamp stays unassigned.

### Cached mass properties and build metadata

[EXP-1116](https://github.com/blussyya/sldprt-research-dump/blob/acc86bd4d666edcf120038c1de176772f7d791c5/knowledge/evidence/2026-12-19_v0.5-EXP1116.md) verifies centroid, volume, area and the centroid-relative inertia layout against independent native boundary integrals in 176 configurations. The CMgr core agrees with the owning native head in all 161 analytically checked cases with an exact Config-N copy. [EXP-1119](https://github.com/blussyya/sldprt-research-dump/blob/b6e0f0f584f6f05123d2f753420c7f7257cbc093/knowledge/evidence/2026-12-19_v0.5-EXP1119.md) uses separately decoded material density to verify the mass in kilograms and all six inertia terms. No display triangles enter the calculation.

[EXP-1117](https://github.com/blussyya/sldprt-research-dump/blob/8d0aedd2104fa5f5bdf49cd705b6ef4c6b36cae6/knowledge/evidence/2026-12-19_v0.5-EXP1117.md) finds seven uncopied CMgr caches that match earlier native states instead of the head. Eighteen other mismatches remain unmatched. Matching mass properties can check a state, but are not a unique signature of an arbitrary shape.

[EXP-1113](https://github.com/blussyya/sldprt-research-dump/blob/698b04a41bf50f7a27d0746297db37764f762783/knowledge/evidence/2026-12-19_v0.5-EXP1113.md) verifies the unaligned CMgr release and build-day words after the appearance record. They do not necessarily date the file's creation. [EXP-1115](https://github.com/blussyya/sldprt-research-dump/blob/df989d85911e8a8677494c6fa3bc9909fae14e9e/knowledge/evidence/2026-12-19_v0.5-EXP1115.md) checks their use as tessellation selectors: files with the same save code, exact CMgr build pair and native schema still use different cylinder strip orders and different minimum sector counts.


### Density in counted configuration slots

[EXP-1120](https://github.com/blussyya/sldprt-research-dump/blob/c7423996e62cc8392b71963957117f1d9694ab19/knowledge/evidence/2026-12-19_v0.5-EXP1120.md) verifies mass properties inside counted Config-N slots after the thread-reference manager. A little-endian f64 eight bytes before the centroid supplies the density factor. Thirty-four checked slots match their native head with that factor, including twenty with factor 1 and fourteen with their typed material density. Four configurations store both factors for the same native geometry. Six other analytically comparable slots match a different saved state instead. The factor is not at that relative byte in the CMgr copies.

[EXP-1121](https://github.com/blussyya/sldprt-research-dump/blob/6ec15a1fc40a65da93fbb0cc7cd1c2a7e9b3fca5/knowledge/evidence/2026-12-19_v0.5-EXP1121.md) assigns the factor and twelve doubles across thirty original native-head slot matches. The audit reconstructs all twenty-six changed Config-N streams against the earlier closed atlas. It resolves 3,120 previously anonymous bytes and does not change their existing bounds.

Three rotated `CMgr` records store their principal moments at +152, +160 and +168 and the corresponding axis rows at +176. QIQᵀ matches the saved diagonal within 3.19 × 10⁻¹⁵ of the largest original tensor term. Transposed axes fail. No owning native state was checked for those three. In one code-9000 part, the later revolution cache gives the correct axis direction, up to sign, in all 150 checked records. Five points in that cache belong to a different profile position and are up to 28.74 mm off their own axis line. Read the sketch for placement. See [principal moments](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1123.md) and [cached axes](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1122.md).

For checked named sketch axes, read a little-endian f64 scalar at −57 from the `moRevEndSpec_c` tag, a point at −49 and a unit vector at −25. In 83 original and independent configurations the point is the named line’s first endpoint and the vector points to its second. The scalar gives the length in 82; one code-13000 cache stores 1 for an 18.55 mm segment. Use the line for geometry when the cache disagrees. See [paired axis checks](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1124.md) and [corpus checks](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1125.md).

For the checked older revolve wrappers, the u32 at +45 from the short unit-component tag names the earlier axis or sketch. In the sketch form, the line P number follows 20 bytes after that ID. All 125 checked sketch references select their own axial segment. All 25 other references name axis 77; use its live stored geometry. In five configurations the geometric cache agrees with axis 178 instead, although the actual link still names 77. See [legacy axis links](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1126.md).

The same axis cache also checks out in seven Net parts/configurations that use short wrappers, and in one literal reference-axis case, code 10000. In the latter, use the named earlier axis payload; no sketch line is needed. Separately, exact style-template copies locate another 396,237 original Config-N bytes between checked fonts. Those bytes have checked extents and unknown meanings. See [short axis wrappers](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1128.md) and [style template bounds](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1127.md).

In the checked code-18000 part, the live preloaded side and cap classes give exact native name tuples for 830 of 1,018 side references and 32 of 40 cap references. Four source poses recover all 472 comparable finite planar side spans. A secondary number can give the same infinite plane and still miss its finite span by at least 56 mm. In the four matched cap pairs, selector 0 lies on the sketch plane and selector 1 lies −4 mm along its normal. See [native name tuples](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1129.md) and [finite side spans](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1130.md).

[EXP-1131](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1131.md) separates the regular line record from construction-like copies in four configurations of one code-18000 part. The 184 references with no stamped native match select only five keys that the archived contour excludes; this is not a general rule for the low bit. [EXP-1132](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1132.md) and [EXP-1133](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1133.md) reproduce 16 distinct four-edge native loops from archived profiles and depth. The source winding agrees with 3,304 ordered native float32 position comparisons; that part has no eligible saved two-triangle quad.

[EXP-1135](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1135.md) reads the short blind EndSpec direction word and typed D1 and D19 without native or display data. The signed levels match nine native cap pairs across two save codes. On feature 574 of the code-16000 part, its four archived side lines reproduce eight saved ordered triangles, all 288 float32 position bytes exact. A separate check opens the display only after the predictions are built; a reversed extrusion and a 1 µm shift match none of the 680 eligible saved quads. This replaces the native-cap direction used in [EXP-1134](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1134.md). The adjacent repeated vectors point the wrong way in that example. Caps, display normals, other end modes and separate STL parity remain unchecked.

[EXP-1136](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1136.md) applies the archived profile and depth rule without native geometry to 46 parts with one indexed blind extrusion and a checked closed line contour. It matches 74 of 192 predicted quads (148 ordered triangles with exact float32 positions) in 21 parts across seven save codes. All predicted sides match in 14 parts. Neither the reversed nor the 1 µm shifted control matches any saved quad. All three reversed profiles fail to match, and three other parts have no eligible two-triangle faces. A miss does not identify whether the placement, trim or saved state differs.

[EXP-1137](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1137.md) maps 266 more short blind-header bytes; 171 stay explicitly unknown. In the nine cap-checked extrusions, the repeated vector always has the depth's magnitude, but only six vectors give the actual displacement. Two point the other way. The oblique case is perpendicular to the sketch normal.

[EXP-1138](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1138.md) verifies the blind depth and direction against 109 native cap pairs. In all 36 tested code-6000 through code-9000 cases, D1 lies four bytes after the generic value offset. The regular offset matches the other 73. The direction flag agrees with six reversed parts, including the three whose source profiles still miss the saved display. The width correction adds 28 exact ordered saved triangles. Combined with EXP-1136, the archive-only comparison matches 88 quads in 28 parts across nine save codes, with all predicted sides matching in 15 parts.

[EXP-1139](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1139.md) compares the archive-only side predictions against the independent cap-checked native state in 67 parts. All 282 four-edge side loops match the native start, winding and corner positions with zero residual; the float32 bits agree. This includes all 12 sides of the three reversed extrusions whose display quads did not match. Across those 282 sides, 204 have no matching saved display quad. A matched native extrusion state does not by itself identify the state shown in the saved mesh.

[EXP-1140](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1140.md) compares the saved display in 54 parts where at least one source side misses. The tested Net extrusion states match 27 of 291 eligible saved quads; the same configurations' primary native shapes match 201 with exact ordered position bits. Twenty Net parts match every eligible quad only in the primary shape. For the three reversed profiles, the extrusion states match none of 37 eligible saved quads, while primary bodies with different last modifying feature IDs match 31. The original counterexample still has six unmatched saved quads. This distinguishes the body state in some display comparisons without decoding the modifying features or recovering a whole mesh.

[EXP-1141](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1141.md) projects the archived distance and angle from the earlier body's edge and directed FIN turn. Among 153 added planes in the tested primary shapes, every one of the 108 with comparable retained walls matches one predicted bevel plane. This includes 33 planes in the three reversed-extrusion examples. Simple endpoint setbacks also reproduce 29 complete four-corner trims, none from those three examples. The other 79 trims and the archive's edge-selection list remain open.

[EXP-1142](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1142.md) reads the first counted chamfer list in 16 independent parts. Each of its 109 four-name records selects one earlier edge by the ordered FIN faces and the faces incident to the two directed endpoints. The FIN names alone leave 20 ambiguous. The full names identify the same 108 edges that supplied all comparable bevel planes in EXP-1141, without using those planes to choose an edge. Twenty further marker records lie outside the first counts and stay open.

[EXP-1143](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1143.md) constructs three-way corner cuts from the archived edge selections and earlier native walls. All 42 predicted triangular corner faces match distinct native faces. Clipping the selected bevels against those corner planes and their neighbors reproduces 100 of 108 finite native bevel loops, including 29 of the 33 from the reversed-extrusion examples. With corners clipped first, 96 bevel loops also match float32 positions after alignment. Start, winding and saved triangle order are not established by this test.

[EXP-1144](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1144.md) verifies that all 20 marker records beyond the first counts in three parts repeat earlier name sequences. All 80 name frames are byte-identical. A separate 18-record group reaches its counted end, but none of its FIN name pairs resolves in the checked earlier state.

[EXP-1145](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1145.md) applies the archived chamfer and earlier-body rules before opening the display witness. The predictions match the saved float32 corner sets of 61 bevel quads and 22 triangular corners, all with outward winding. The source-computed start gives 62 exact ordered triangles. The other 82 require a cyclic start chosen during the comparison, so these checks do not give full saved ordering.

[EXP-1146](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1146.md) widens the allowed interval between counted chamfer name frames to 20, 24 or 28 bytes. Earlier native body atoms and directed FIN and endpoint names verify 37 original and 1,007 Net edges, including 354 records with a 28-byte step. The larger interval does not itself assign the added words. Some endpoint names alias the same edge in either order, and shifting all four keys finds a different valid edge in two cases.

[EXP-1147](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1147.md) maps 344 more original ResolvedFeatures bytes and assigns 356 previously unknown bytes from the counted chamfer checks. [EXP-1148](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1148.md) compares the two extra words in the 28-byte frame after selecting the earlier edge. Both match the native suffix in 529 frames; 12 retain multiple possible suffixes. The checks assign another 224 original bytes without increasing coverage. The physical and expanded layers are unchanged.

[EXP-1149](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1149.md) verifies literal face-name widths against stamped native attributes: 409 original and 1,362 Net matches. It maps 1,376 more original bytes and assigns 1,208 prior unknown bytes. Short fields can have type and offset aliases, so the atlas uses only exact unshifted checks with a single corroborated native type.

[EXP-1150](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1150.md) checks inline document tails before the feature ID. The word 12 bytes after the configuration string is either the feature ID or zero followed by the ID four bytes later. That rule agrees with all 599 matched native name frames. The audit adds 13,543 original bytes and leaves 3,195 of them explicitly unknown; 174 earlier unknown bytes are assigned. Other inline links without an exact native match remain open.

A compound face name can repeat the same 14-byte context and feature link in one literal fillet child and further 20-byte short children. The following edge count equals the child count in the 385 checked groups, including a group of 100. Native type 72 confirms 1,421 of 1,508 child keys; shifting the key offset by two or four bytes matches none. The first edge marker checks the count boundary. It does not resolve the context reference. [EXP-1151](https://github.com/blussyya/sldprt-research-dump/blob/6a45f2289ec50e6f0e4356b6a374ebdc3a04dffe/knowledge/evidence/2026-12-19_v0.5-EXP1151.md)

Within that counted edge list, seek the first name 18 bytes after the marker starts, then require one four-name path with 20-, 24- or 28-byte advances and matching link and document fields. The ordered FIN faces and endpoint names select one earlier native edge for 1,135 of 1,336 tested records. One original and one Net record are ambiguous. Swapping the FIN names or endpoints can select a different edge. The counted path does not locate the end of the last edge or recover saved triangles. [EXP-1152](https://github.com/blussyya/sldprt-research-dump/blob/5e87d1f6ba8bbe39bc52688b9e4f75e9a16e0823/knowledge/evidence/2026-12-19_v0.5-EXP1152.md)

Child order carries the edge association in the tested compound layout. Geometry alone selects one later type-72 face for 1,050 straight edges between two planes; every chosen name is at the same index as the edge. The matches include 457 cylindrical fillets and 593 planar bevels, so the literal fillet class does not determine the surface type. Neighboring keys produce no matches in 2,721 comparisons. Another 28 cases have more than one possible face, and 21 have none. This checks native geometry and name order, not trim reconstruction or tessellation. [EXP-1153](https://github.com/blussyya/sldprt-research-dump/blob/d61b04b419fefef53ad2f44e6f40654fe335d9f5/knowledge/evidence/2026-12-19_v0.5-EXP1153.md)

For a straight fillet between two planes, the archived owner's checked radius and the earlier ordered FIN normals give the cylinder axis. Offset both sharp-edge endpoints by the sum of the outward normals scaled by the signed radius divided by one plus their dot product. The sign comes from the FIN turn about the ordered edge. The later faces agree in all 340 checked cases; the largest axis separation is 0.509 femtometres. Both tangent line supports agree for every case, but the same construction recovers both finite rail endpoints only for 300 cylinders. This uses earlier native geometry and no display data. End-arc trims and the triangle grid remain open. [EXP-1154](https://github.com/blussyya/sldprt-research-dump/blob/eb300fd7d8b59b72e1982930e1474c4e6b923fed/knowledge/evidence/2026-12-19_v0.5-EXP1154.md)

A straight fillet rail can end where it meets the next selected rail on the shared FIN plane. The tested neighbour rule intersects a straight rail with another predicted line or a predicted offset circle, or uses an earlier adjacent plane when neither selected neighbour yields one candidate. It recovers 85 additional endpoints at 1 nm without losing any earlier matches. The result is 1,314 of 1,360 endpoints, with both finite rails exact for 313 of 340 cylinders. Eight endpoints on one original part miss the adjacent-line prediction by 0.475 mm, so this is not a general corner rule. End-arc and triangle-grid recovery remain open. [EXP-1155](https://github.com/blussyya/sldprt-research-dump/blob/25b4b10b2114a2c9f1d30ef7d4522e4666333f77/knowledge/evidence/2026-12-19_v0.5-EXP1155.md)

The earlier cut plane and predicted rail ends recover 642 of 680 finite cylinder end curves: 628 circular arcs and 14 elliptical arcs from oblique planes. Both rails and both end curves account for one four-edge native boundary in 311 of 340 faces. The rule uses the minor cylinder sweep and rejects the opposite interval in every tested match. Nineteen ends lack a valid common cut plane; another 19 have a plane candidate without a matching edge. The width of the saved triangle grid and the original FIN order remain open. [EXP-1156](https://github.com/blussyya/sldprt-research-dump/blob/c460770501a5c75b9b475ec086adfe31fdc31b6f/knowledge/evidence/2026-12-19_v0.5-EXP1156.md)

The fourth compound edge name can carry one or two additional native integer words at offset +20 from its short tag. Matching the earlier second-endpoint labels confirms the words in 673 of 779 comparisons; 176 reject every tested shifted read. The next edge's tag bounds the test but does not select the word count, so the remaining terminal bytes and the end of the last edge stay open. [EXP-1157](https://github.com/blussyya/sldprt-research-dump/blob/1e255dd6107e09a1fcea49f376a9b444b5592723/knowledge/evidence/2026-12-19_v0.5-EXP1157.md)

A fixed 15° grid and the earlier FIN turn and face senses reproduce bit-exact ordered Float32 triangle positions for 167 cylindrical fillet faces without using the display mesh as input. The fixed count matches 1,994 of 2,132 ordered triangles in the regular two-row subset. Supplying each measured count reconstructs the order and positions on 176 of 178 faces; both remaining failures are positions. Some 3 mm radius, 90° faces use six sectors and others use seven. These results do not give a general sector count, normal order or whole-part export. [EXP-1158](https://github.com/blussyya/sldprt-research-dump/blob/29f6792f1c9303a74b5837d8b42c3403f7c48fbd/knowledge/evidence/2026-12-19_v0.5-EXP1158.md)

For fillet grids, a fixed chord deviation tied to the native body diagonal raises the best count fit from 56 to 58 of 62 bounded faces. With the reconstructed face's own diagonal, the best original-fit rule does no better than the fixed 15° rule when checked on Net. Two 2 mm, 90° Net fillets measure seven sectors, while both tested body formulas predict six for every quality from 1 to 105. A source count selector is still unknown. [EXP-1159](https://github.com/blussyya/sldprt-research-dump/blob/5745ed95d1dbd6c39ec5482477020e5ee4744cbf/knowledge/evidence/2026-12-19_v0.5-EXP1159.md)

Copied short links can carry the complete native face-name tuple immediately after their owner and saved second. Exact comparisons to the same numeric configuration select one native integer layout without a shifted alternative for 7,809 original and 6,646 independent records. The original atlas locates 73,768 more bytes. More than one earlier face can still have the same tuple; neither the short class number nor the active state follows from this match. [EXP-1160](https://github.com/blussyya/sldprt-research-dump/blob/2650c86fe484da2ffad14ffc8c26a3f45296790a/knowledge/evidence/2026-12-19_v0.5-EXP1160.md)

The literal curvature record before the plane settings carries a high-word-first FILETIME after five little-endian f64 values. The 48-byte layout holds in 1,269 configurations; one code-1950 record adds a four-byte word after the clock. The planes keep their checked centre, limits and half-diagonal; the clock's event and the variable settings remain open. This locates 38,240 more Config-N bytes, of which 21,172 remain explicitly unknown. [EXP-1161](https://github.com/blussyya/sldprt-research-dump/blob/56a7aa85d2a79c8b9729a42a2c71803112c98892/knowledge/evidence/2026-12-19_v0.5-EXP1161.md)

Using the checked part diagonal stored in Config-N adds five exact fillet triangle sequences, for 172 of 178 checked regular faces. The chord quality was fixed from the original bounded tests and applied without refitting to Net; it is not a recovered setting. The neighbouring u32 is 95 on every checked face and does not explain their different sector counts. Four faces still have a count mismatch and two have position-word mismatches. [EXP-1162](https://github.com/blussyya/sldprt-research-dump/blob/0e75b9d33844ce2b22b95dd6cf78147492542239/knowledge/evidence/2026-12-19_v0.5-EXP1162.md)

The favourite display record contains three fixed subranges totalling 174 bytes, checked in 3,363 original and 14,583 independent records. The original atlas locates 280,238 previously outside bytes. The ranges contain fixed values and a binary word whose role remains open; it is not the count of annotation views. Zero runs are recorded as observed values, not padding. [EXP-1163](https://github.com/blussyya/sldprt-research-dump/blob/7cd849dd49d990a787eeac55c7bd76afd4710646/knowledge/evidence/2026-12-19_v0.5-EXP1163.md)

Evaluating the angular samples in the stored native cylinder frame recovers another exact fillet face, with no lost matches. The stored-box count now gives 173 of 178 whole faces and 2,068 of 2,132 ordered triangles. With measured counts, 177 faces agree. The remaining row differs by at most 5.527 nm, and none of the three readable saved states containing that face reproduces its position words. Normal words and general count selection stay open. [EXP-1164](https://github.com/blussyya/sldprt-research-dump/blob/cbd950251210daf138b255069585e8c37458a363/knowledge/evidence/2026-12-19_v0.5-EXP1164.md)

For 1,560 favourites, an independently located next display dimension confirms the fixed suffix end. In the last 16 bytes, an isolated little-endian u32 starts six bytes before that end in codes below 15000 and ten bytes before it in later codes. The other 12 bytes are zero in these records. In 188 of 207 nonzero examples, every two- or four-byte shift fails. The word does not copy the checked part color and its role remains open. The [suffix check](https://github.com/blussyya/sldprt-research-dump/blob/88e495fcf7ece4c7f1248610d9a27e0b1f6804c6/knowledge/evidence/2026-12-19_v0.5-EXP1165.md) separates confirmed boundaries from versions and records that still lack a typed end.

In CMgr, the nonempty CString at configuration appearance-end +43 matches the CMgrHdr2 alias in all 110 checked rows. Move 46 bytes past the end of that string to read a FILETIME, with its high u32 first. The word pair repeats immediately before the corresponding named node in 1,061 rows, at versioned offsets. It survives the controlled 2011-to-2022 save without rebuild. The clock and nearby release-and-build pair do not identify the same checked History entry. An empty CString here also does not mean an empty header alias. See the [alias and clock check](https://github.com/blussyya/sldprt-research-dump/blob/4e23d2ddeed7adaa6131fc3cc8e472c3c9fdd871/knowledge/evidence/2026-12-19_v0.5-EXP1166.md) for the field markers and counterexamples.

Under one topology prefix, two independently checked naming rows 20 bytes apart bound a little-endian i32 at +16 in the first row. The word matches a complete stamped native face name in 171 original and 3,714 independent rows. Other bounded words stay unassigned, including 19,852 original rows without a complete native one-word face name at that owner and second. A match does not select an active configuration or resolve the last row of the group. The [cross-archive word check](https://github.com/blussyya/sldprt-research-dump/blob/e763a9fc213ea2cbca1375842c1060991fe35b27/knowledge/evidence/2026-12-19_v0.5-EXP1167.md) gives the per-archive counts and shift controls.

In 1,957 original and 28 held-out VisualStates trailers, the checked inner triplet `1, 1, 2` precedes 16 all-ones bytes by 63 bytes. An independently checked next topology prefix closes the trailer, and the short tag immediately before that prefix repeats the preceding topology tag. The distance from the sentinel to the next prefix changes between and within save codes. The [trailer check](https://github.com/blussyya/sldprt-research-dump/blob/2271b74144b09ad72902d530a4945423e5632a4b/knowledge/evidence/2026-12-19_v0.5-EXP1168.md) locates the ranges and leaves the settings meanings open.

A single rounding tolerance for the angular sector rule cannot fit all 178 checked fillet faces. Seven angular reads, including the stored native circle end intervals, fail with both the fixed 15-degree and stored-box chord steps. Choosing one tolerance per save code for each tested angular read still fails. In one fillet feature the two 3 mm faces have the same earlier angular ratio, stored box and FIN traversal rule, yet save with six and seven sectors. See the [rounding bounds](https://github.com/blussyya/sldprt-research-dump/blob/ad1bd8ae5a4740fe2c06edfe4ac4082252136a76/knowledge/evidence/2026-12-19_v0.5-EXP1169.md) for the counterexample and the failed absolute-phase control.

The two-word native type-49 form is confirmed in 1,650 copied names whose indexed owner is a Hole Wizard feature. The second word resolves a previously ambiguous face name in 1,477 rows. In the checked native states, 419 of 429 same-second-word axial pairs are coaxial. The other ten connect through parallel tangent slot walls, directly or through a coaxial step. A different second word never gives a coaxial pair in these checks. The [type-49 study](https://github.com/blussyya/sldprt-research-dump/blob/e253ba0a2a91c68c56c016b0fb79c82aa165fbed/knowledge/evidence/2026-12-19_v0.5-EXP1170.md) gives the limits: this is not a universal axis ID or a placement-sketch index.

The second type-49 Hole Wizard name word acts as a zero-based child-sketch point slot in 526 checked names using the stored pose. Reversing only U recovers 15 additional Net names, but forcing that reflection loses 487 existing matches. The [placement comparison](https://github.com/blussyya/sldprt-research-dump/blob/d335c0232c46dba1e848cbbdd2e512033d257899/knowledge/evidence/2026-12-19_v0.5-EXP1171.md) uses the named native axis as an independent check and keeps 14 aligned names without a confirmed slot. It does not decode a general orientation flag or recover the mesh.

For the checked placed Hole Wizard families, a uniquely named source dimension predicts all 554 compared cylindrical bore diameters and all ten near-countersink diameters and included angles. Read those f64 values four bytes past the generic offset at codes 6000 through 9000 and at the generic offset in the other tested codes. The [dimension check](https://github.com/blussyya/sldprt-research-dump/blob/3c7d8f1ea0856d6f29687827bf68f5848cc60382/knowledge/evidence/2026-12-19_v0.5-EXP1172.md) separates those quantities from the hole's axial limits and saved tessellation.

The archived Hole Wizard entry plane and named counterbore depth give both signed end levels for all 210 compared counterbore faces. The depth does not generally give the length of a through or tap-drill face. In one original part, two coexisting body faces reach the through depth only in later native replay states. The [axial limit checks](https://github.com/blussyya/sldprt-research-dump/blob/80eb2e664e7a481421b1a02c071f93102fc7cf26/knowledge/evidence/2026-12-19_v0.5-EXP1173.md) distinguish contiguous spans from cases whose outer limits match but leave a gap.

The archived Hole Wizard placement, counterbore depth and two named diameters predict 198 complete native shoulder annuli in 30 Net parts. Both circular trims close and join the named outer and inner walls. All 205 checked placements reach a shoulder plane at the predicted depth; seven retain a one-loop or noncircular trim. Another 16 have both an annular and a nonannular saved state. The [shoulder comparison](https://github.com/blussyya/sldprt-research-dump/blob/8a5c757c20d3247cc525b03a33a9d19fa7ec670b/knowledge/evidence/2026-12-19_v0.5-EXP1174.md) verifies the analytic boundary without selecting a replay or reconstructing the mesh.

With a fixed 24-sector grid and no saved count or start, the source shoulder geometry reproduces the complete Float32 oriented triangle set for 54 of 59 distinct checked annular display faces. It reproduces the original sequence for only two. Supplying the measured count and starting sector gives 57 of 59 in original order. The [annular triangle comparison](https://github.com/blussyya/sldprt-research-dump/blob/c6d7851c5ddf94e585a8c031b1f2f1f4d9b3dad8/knowledge/evidence/2026-12-19_v0.5-EXP1175.md) separates exact oriented sets from sequence matches and excludes unequal-ring grids from those counts.

For the four checked 24-inner/25-outer shoulder meshes, the two native circle bases and the measured inner starting sector determine the outer start. With both counts supplied, the resulting single strip matches all 196 ordered Float32 triangles. The [unequal ring check](https://github.com/blussyya/sldprt-research-dump/blob/53ecdc9e378ab71581340299cb1c1e32f1b44a02/knowledge/evidence/2026-12-19_v0.5-EXP1176.md) also rules out one shared stored-box preset over the checked counts. Neither the inner start nor a general source count is known.

A measured grid does not determine the starting sector of a cached annular shoulder. The best tested geometric start rule matched 15 of 59 distinct cached faces. Nine groups in the same feature and configuration, with equal ring radii, directions and counts, still use different starts; their centres differ, so this does not rule out a centre-dependent or another archived selector. Given the measured grids and starts, 192 numerical forms raise the best ordered match from 2,745 to 2,749 of 2,760 triangles without adding to the 57 complete faces. The two remaining faces disagree in near-zero position components. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1177.md).

The configuration's literal hatch, material and model-data declarations close 252 original and 1,003 independent material records. Read the versioned hatch width, the counted density comment when present, and the density f64 before the model-data declaration. The first Config-N size boundary confirms model-data bodies of 18, 22, 30 or 34 bytes in 1,214 records; 41 wider intervals are not assigned. The hatch name copies the same configuration's lightweight name in all 1,254 comparisons, but 24 numeric settings blocks differ. The atlas maps 79,870 additional bytes and retains 43,798 of those as unknown in meaning. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1178.md).

The 22 bytes before a checked named parameter repeat in 1,456 original and 5,846 independent records. Read the zero and −1 words, six zeros, short parent tag, u32 mode, and short parameter tag in order. An earlier literal dimension in the same archive gives a length or angle witness for 5,670 tags; all 416 independently typed PMI comparisons agree. Radial, linear and diameter dimensions can share the same length tag. The tag before the mode and the mode's role remain open. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1179.md).

Modern ResolvedFeatures can store a 425- or 429-byte block before a named parameter lead-in. Two zero/−1 word pairs and a counted empty CString locate it in 662 original and 202 independent records. The four repeated 1.0 values and the following varied triple do not establish the standard favourite layout or a native point: only three of 263 native comparisons give a vertex within 1 nm. The atlas locates 267,928 more outside bytes and keeps 265,416 of them explicitly unknown in meaning. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1180.md).

For axis-aligned holes with one checked source placement and box, clipping the named depth to the configuration box recovers 11 comparisons in five independent parts that fail the nominal limits. An axial-only clip recovers 11 more tap drills whose axes miss the box at the declared radius, so a matching axial range does not prove the box describes their stock. In `f1946d7b`, the same stamped bore reaches 5.0 mm in the primary state and 6.5 mm in earlier replays; the box matches the former and the nominal depth matches the latter. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1181.md).

The finite earlier stock predicts both saved cylindrical bore limits in 186 of 186 distinct comparisons across 38 Net parts. Follow the verified main replay to the adjacent state without the stamped owner. Require persistent body geometry, intersect the archived axis with finite planar face loops, and clip the named interval to the one stock interval. The nominal depth matches 176 and the axial-only saved box 173. Three comparisons in two parts need the local stock to recover the shortened limits. This does not establish side trims, triangle order or active-state selection. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1182.md).

The earlier-stock check also handles closed circular loops and cylinders whose supports cannot cross the archived axis. It adds 68 tests to the 186 planar cases. All 254 cases across 49 independent parts match the cylinder support and both complete circular boundary loops from the named radius and source-clipped ends, without reading a display mesh. In `37d69d3a` the local stock gives the 22 mm bore where both the nominal depth and saved box miss by 38 mm. This verifies the analytic boundary, not the saved triangles or active state. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1183.md).

The stored cache writer version predicts the two bore strip starts in 613 of 613 original holdout faces and 4,233 of 4,235 Net holdout faces. Below 8000 the lower rail starts one sector before the native X direction and the upper rail starts at zero; the newer form starts both at zero. Both exceptions are in `8579d521`, which stores writer 8000. Using the rule and a fixed 24 sectors gives 57 of 76 complete ordered Float32 sequences. With measured counts it gives 62 exactly and all 76 within 1 pm, matching the measured-start control. Sector counts and the remaining near-zero bits are still open. A retained writer tag can differ from the last save version. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1184.md).

All 74 tested bodies with mixed bore sector counts admit one chord tolerance per body with a 12- or 24-sector floor. One common absolute tolerance fits at most six, and one common factor of the saved configuration diagonal at most 36 of 73. These are feasible intervals derived from measured counts, not a stored selector. A sweep of 648 fixed arithmetic forms improves the measured-grid result from 3,195 to 3,197 ordered exact triangles but leaves 62 of 76 complete faces; the native-rim alternative gives no additional complete faces on the independent code-5000 holdout. [Evidence](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1185.md).

The [native-body controls](https://github.com/blussyya/sldprt-research-dump/blob/a2ab5729480f5dae0f0844ab8a20aa09845a62c2/knowledge/evidence/2026-12-19_v0.5-EXP1186.md) matched the native body graph and 26 corresponding bore faces in `82981f2a` and `316fc38a`. Both copies use 24 sectors. All 26 cached starts move from sectors 23 and 0 to sectors 0 and 0 between writers 6000 and 19000 without changing the checked native geometry. This rules out ordering from the native body graph alone, not from the full archive. Measured analytic native body and union bounds did not improve the best common scaled chord tolerance in the matched 38- and 37-group subsets. Apparent quality words at two header locations were characters in counted UTF-16 strings.

Compact sweep-side names can copy two i32 words from the same configuration's native `FACE_ID_2001` type-46 suffix at +16 after the short tag. The [original gaps and independent sweep check](https://github.com/blussyya/sldprt-research-dump/blob/237480f7d5b3c3c4b772b4cfbfea9fcd998b7b5c/knowledge/evidence/2026-12-19_v0.5-EXP1187.md) verify 52 original gap rows and 848 rows in four public parts; a literal `moSweepSideSurfIdRep_c` corroborates the width. The second word narrows 253 independent ambiguous first-word matches to one native body/face pair. It does not yet identify the profile or path role, and the full pair can still occur on several saved faces. The 452-byte original atlas delta also locates corroborated compact suffix words of types 44, 78 and 100.

Checked form-2 wire contacts can lead to an indexed sketch or curve. The [wire-component test](https://github.com/blussyya/sldprt-research-dump/blob/71f274b2a0b02cf87a4a08d395a63c757dd82e59/knowledge/evidence/2026-12-19_v0.5-EXP1188.md) found three tag shapes, with the target at child +85 or +128 in code 16000, and at +111 and +115 in the literal reference-curve variant in codes 15000 and 18000. In `0d68d32d`, the reference selects helix 382 before any fit, and the stored native sweep curves independently agree with its pitch and turn count. The adjacent release-shaped word is not always the document save code. The legacy short, circle and loft synchronization variants remain unassigned.

The [linked code-18000 helix check](https://github.com/blussyya/sldprt-research-dump/blob/2bfb43ea27a2713dcc67524741106b55825528f0/knowledge/evidence/2026-12-19_v0.5-EXP1189.md) reads 5.8 mm, 0.45 mm and 12.888888888888888 turns, with exact typed copies. Three native sweep-side charts named by the linked feature run about one extra turn on the same body cylinder axis. The stored pitch gives at most 0.678 µm axial residual on nine full-chart paths and 1.332 µm on four long trimmed edges. The finite edges have different turn spans from the full charts and from the nominal helix. This verifies the linked pitch in one additional part, not the chart extension rule or exact spline generation.

A scoped [display lead-in family](https://github.com/blussyya/sldprt-research-dump/blob/81ee873994db34c51641cd6124f91c701e264db8/knowledge/evidence/2026-12-19_v0.5-EXP1190.md) ends before the four counted strings with an f64 1.0 at −17 and an integer duplicated as u16 at −6 and u32 at −4. The layout holds in 286 original and 5,070 independent intervals. Values 0 and 1 occur with linear, radial and diameter PMI types and do not identify the annotation record. A subset of 28 original and 104 independent intervals also copies the first named f64 at +63. Other lead-in fields and the duplicated integer's purpose are not yet assigned.

The [display-prefix frame check](https://github.com/blussyya/sldprt-research-dump/blob/d7190e676cf08864b62d6187dfa284683669d85c/knowledge/evidence/2026-12-19_v0.5-EXP1191.md) verifies a proper 3×3 binary64 rotation at −113 before the four strings in 221 original and 4,680 independent records. All shifted matrix reads fail. The following three words are finite but do not give a universal plane origin or attachment point. Only five of 58 oblique independent rotations match stored reference-plane rotations, and no nonzero triple furnishes the same plane's origin or inverse offset. The original map adds 15,912 matrix bytes and 5,304 explicitly unknown following bytes.

For the [checked radius records](https://github.com/blussyya/sldprt-research-dump/blob/d167760a1713c81edf900889e23d476b77f98bec/knowledge/evidence/2026-12-19_v0.5-EXP1192.md), the three words after the proper rotation can be used as `t` in `local = Rᵀ·world + t`. Computing the origin `−Rt` finds a native circle of the named radius, with its normal parallel to column three of `R`, in 15 original and 73 independent rows. The original map refines only those 15 witnessed triples. Diameter-marked rows do not share this exact circle-center rule, and an exact match in one saved state need not identify an active edge.

The [coaxial display-axis check](https://github.com/blussyya/sldprt-research-dump/blob/41d36a643e26733c42ede5ee97c7f5eccb22aca2/knowledge/evidence/2026-12-19_v0.5-EXP1193.md) finds 67 independent diameter rows whose frame origin and third column give the native circle's axis at the named diameter. In all 67 the nearest qualifying circle center is at another axial level (0.2455 to 22.3235 mm away), and the match exists in the primary partition. Four additional original radius frames satisfy the axis and size test without a center witness. The frame selects an axis in these cases, not a finite station or a uniquely active edge.

Six named surface axes in each of 25 code-9000 configurations have a [checked trailing cache](https://github.com/blussyya/sldprt-research-dump/blob/5f4a03e98729f105dd69b40590f58f8b50a2b234/knowledge/evidence/2026-12-19_v0.5-EXP1194.md): span at +80, start at +104 and unit direction at +128 relative to the checked naming prefix's end. Twenty caches describe another parallel line. The source line matches a native cylinder in every changed case; the cache line never does. One independent code-7000 case instead moves the cached start along the same line and preserves the endpoint. The final scalar equals a cylinder radius in two independent parts but fails that interpretation in all 52 comparable original rows.

In the [checked code-9000 forward references](https://github.com/blussyya/sldprt-research-dump/blob/6cb542b9122da090459e35951d48f535bb91b4eb/knowledge/evidence/2026-12-19_v0.5-EXP1195.md), a 126-byte interval following a stamped topology prefix stores a later feature ID at +78, the containing numeric configuration ID at +86, and save code at +106. All 100 original rows resolve these fields. Only 28 target IDs have a named face in the checked native configuration; the reference alone is not a body-state selector. Nine independent older prefixes with configuration zero fail the original ending guard and do not establish the full layout.

The [older parameter-marker check](https://github.com/blussyya/sldprt-research-dump/blob/56a9b4db345ab90fcc8db338c89b0922612b8ddb/knowledge/evidence/2026-12-19_v0.5-EXP1196.md) finds the same empty string and +62/+120 unit f64 values as the later layout in 124 original and 4,549 Net records. The +176 `(0, -1)` pair occurs in all matching code-11000 to code-13000 records and none of the matching code-7000 to code-10000 records. A nearby triple matches zero of 86 original and seven of 1,238 readable Net native vertex cases within 1 nm. The marker sequence locates a range; its object class and most field roles remain open.

The [drafting exclusion list](https://github.com/blussyya/sldprt-research-dump/blob/10b80621e059095458d3a59d7b84e716a8188e37/knowledge/evidence/2026-12-19_v0.5-EXP1197.md) precedes the first checked drafting font in 224 original and 720 Net configurations. A u32 count of 10 or 20 introduces one or two exact copies of a sequence of wide unit strings. The same ordered labels appear in SolidWorks’ capitalization exclusions. The count does not select the configuration’s separate length unit. The two words before the count and the settings between the list and the font stay unknown.

The [shared rectangle edge check](https://github.com/blussyya/sldprt-research-dump/blob/101356a1700e0f5faedef1da428efd19a412ce5b/knowledge/evidence/2026-12-19_v0.5-EXP1198.md) finds 45 saved rectangular faces with extra triangles in 13 Net parts. All 84 added positions lie on native edges and reappear in the adjacent planar cache; 80 have identical Float32 coordinates. The current native vertices and 114 verified replay states do not contain them. Only 21 are edge midpoints within the comparison tolerance. A rectangle-to-two-triangle rule loses these shared samples, and the native-only subdivision selector remains open.

The [planar chart-ray check](https://github.com/blussyya/sldprt-research-dump/blob/aadcf5fe9bdc0d5457e05da954706825cb496324/knowledge/evidence/2026-12-19_v0.5-EXP1199.md) matches all 84 shared rectangle positions to chart-axis rays through the adjacent face’s saved samples, including 78 exact Float32 positions. Native chart candidates cover 18; a further test with measured same-radius bore counts covers six and still uses display-derived inputs. Fractions of the full neighboring plane’s extent fit 43 of 80 eligible positions but do not supply a grid selector.

The [parallel length check](https://github.com/blussyya/sldprt-research-dump/blob/40f96ea5e3821a72cff66962793da937316d5d9e/knowledge/evidence/2026-12-19_v0.5-EXP1200.md) locates the f64 14, 18 or 22 bytes after the counted parameter name in 182 original and 841 Net records. All 110 exact PMI witnesses identify Linear values. Native states selected without comparing the stored value give the same plane separation within 1 nm in 71 of 76 original and 125 of 151 Net cases. An earlier four-byte error in the code-6000 to code-9000 layout could turn positive depths into negative or subnormal reads. These lengths do not determine an extrusion direction or tessellation.

The [fillet radius copy check](https://github.com/blussyya/sldprt-research-dump/blob/34bb091b4c51aeba76091bcc83f5a9308443f0df/knowledge/evidence/2026-12-19_v0.5-EXP1201.md) finds a unique three-copy group in 56 original and 160 Net radius wrappers. The later copies start 234 and 258 bytes after the first, even when the first copy moves between layouts. The saved radius agrees by f64 bits with a same-feature native surface in all 56 original and 159 Net records. Three Net matches appear only in verified replays. This does not identify a selected edge or the exact finite blend.

The [signed end-spec check](https://github.com/blussyya/sldprt-research-dump/blob/9df2d563dc67db2c13f18b8b069516b1cd10aba6/knowledge/evidence/2026-12-19_v0.5-EXP1202.md) joins 172 original and 755 Net end headers with typed parallel lengths. Using one archived profile frame and an explicit zero start, the blind or centered source cap levels match all four original and 161 eligible Net native pairs within 1 nm; 164 pairs are numerically exact. Six Net predictions have no eligible native cap pair. Wrong-direction, off-center and 1 µm translation controls fail in their checked scopes. This establishes signed levels for the isolated cases, not the exported triangles.

The [isolated profile check](https://github.com/blussyya/sldprt-research-dump/blob/7697fb5efc05b43081b7c91a51490c2c82701ca0/knowledge/evidence/2026-12-19_v0.5-EXP1203.md) predicts side quads from the archived straight contour, frame and signed depth without reading a native body or mesh. All 326 eligible native side corner sets agree after Float32 rounding. Saved position words match in order on every side of one original and 16 independent parts. Twelve further Net saved faces have the same finite footprint but more than two triangles. This predicts the exact sides in the matched scope, not cap triangles, whole-model order or a separate STL export.

The [whole-prism check](https://github.com/blussyya/sldprt-research-dump/blob/4d1af853854e730b102c718b369f24e5bb0a160a/knowledge/evidence/2026-12-19_v0.5-EXP1204.md) combines source-generated sides with the two native cap loops and the native face chain. It reproduces all 12 triangles’ ordered Float32 position words in one original and 12 independent prisms, without the display mesh as an input. Each complete match contains 432 position bytes. All exact cases have equal display and model counters, but another 43 parts with equal counters do not match. Normals, separate STL exports and arbitrary curved parts are outside this result.

The [primary-state comparison](https://github.com/blussyya/sldprt-research-dump/blob/14a52cd2c8e2d0501ccdabfd7eea029f395aa6cb/knowledge/evidence/2026-12-19_v0.5-EXP1205.md) finds 333 exact saved quad arrays in the Net primary shapes, compared with 104 in the selected earlier extrusion bodies. The 39 changed modifiers with exact matches all occur later in the same archive. On the remaining six-face, equal-counter prism, the corner-mapped index order agrees, but the cached sides and caps disagree in near-zero Y bits by up to 3.47 × 10⁻¹⁸ m. The counters and body owner narrow this scope; they do not establish exact rounding.

For a native planar face with a single closed loop of three straight FINs, [EXP-1206](https://github.com/blussyya/sldprt-research-dump/blob/dbba02085ac71512449b8ab34d1443b86cdcbb56/knowledge/evidence/2026-12-19_v0.5-EXP1206.md) takes the directed FIN starts in order `[1,2,0]`, with zero at the first stored FIN. All 1,575 uniquely matched Float32 corner sets use that order and agree in position bits. Another 78 match the order within 20 nm with differing near-zero bits. Three complete code-18000 triangle shells also match the native linked face order; each still differs in 12 near-zero components. The comparison does not assign those rounding differences or check separate STL exports.

For strictly convex faces with five or more straight FINs, [EXP-1207](https://github.com/blussyya/sldprt-research-dump/blob/d3fd5acd372bc8a5e554fdefabb49ce94183f057/knowledge/evidence/2026-12-19_v0.5-EXP1207.md) found 190 single alternating strips and 37 multi-strip faces in 227 matches. A convenient extension of the three- and four-corner tuples yields only 46 correct index sequences. Searching start and direction against the saved positions explains the 190 single strips, but does not give a native start selector. Ten of those strips cannot result from sorting the corners along any in-plane direction, even with ties.

The angular dimension tail in [EXP-1208](https://github.com/blussyya/sldprt-research-dump/blob/481b94a17002bd49cb75122abb9d81ed2e56fe47/knowledge/evidence/2026-12-19_v0.5-EXP1208.md) has four little-endian f64 triples at offsets +56, +80, +104 and +128 from the end of its four strings. The second and fourth share centre bits; the others are the two ray endpoints. The f64 at +274 matches their chord in metres in 329 records and copies the angle in radians in 338. The smaller ray angle agrees with the stored angle modulo a turn in 663 of 667 tails. Keep the stored parameter in the remaining cases; the cached rays are not a universal substitute. The fixture does not establish the transformation into model space.

Before the four parameter display CStrings, [EXP-1209](https://github.com/blussyya/sldprt-research-dump/blob/3595db279d593344359b6d1791a897f7fb2b06b9/knowledge/evidence/2026-12-19_v0.5-EXP1209.md) found a 104-byte packet at −113 or −115 bytes in 5,537 validated records. The first nine little-endian f64s form orthonormal axes, three values follow at +72, and +96 is 1.0. The arrangement matches the first 13 values of the public MathTransform layout. Native-vertex matches from inverse transforms were limited. Do not infer a coordinate-space direction from the frame alone.

The three code-18000 shells that fail direct native position reads in EXP-1206 pass [EXP-1210](https://github.com/blussyya/sldprt-research-dump/blob/9f6bedbc21b2c72674b7bb80bf793e5198bec004/knowledge/evidence/2026-12-19_v0.5-EXP1210.md) in full. Start at the native plane origin `o`, use its `x` axis and `y = unit(n × x)`, and for each directed FIN start `p` compute `(o + x * dot(p-o,x)) + y * dot(p-o,y)` before Float32 rounding. The native linked face order and `[1,2,0]` within each face reproduce all 1,452 positions-by-triangle; repeat the sense-adjusted plane normal with positive zeros to reproduce all three saved normal arrays as well. The independent Net face check gives 126 of 172 exact positions, compared with 120 for direct reads. Net has no complete shell in this three-straight-FIN class; separate STL parity is untested.

The component release word can start 16 or 88 bytes before the inner tag in [EXP-1211](https://github.com/blussyya/sldprt-research-dump/blob/fb34de03509d60234a7d5814e711bc87fe0d2477/knowledge/evidence/2026-12-19_v0.5-EXP1211.md), in addition to the earlier 72-byte layout. Compare the little-endian u32 with the current or an earlier release from the counted History bytes. The short form has ten intervening zero bytes; the long form has 66 zero bytes, two words and a positive f64 at −10 before the outer short tag. The longer scalar does not reliably match a radius or length on either neighboring named native feature.

The native linked shell order with projected triangle corners, direct quad corners and positive-zero plane normals matches both complete arrays in 33 of 45 eligible shells in [EXP-1212](https://github.com/blussyya/sldprt-research-dump/blob/6a202326dee9f982000483cb9b490fb50dbdfb8a/knowledge/evidence/2026-12-19_v0.5-EXP1212.md). That includes 15 independent Net parts and 1,812 triangles in total. The exact shells are entirely triangles or entirely quads. [EXP-1213](https://github.com/blussyya/sldprt-research-dump/blob/6a202326dee9f982000483cb9b490fb50dbdfb8a/knowledge/evidence/2026-12-19_v0.5-EXP1213.md) checks the mismatches with readable witnesses. Eight have older display counters and different geometry. Two equal-counter boxes keep the exact face and triangle index orders but have tiny coordinate differences under this rule. Projecting all quad corners fixes one of those two boxes and breaks four earlier exact matches. A general rounding selector and parity with separately exported STL remain unverified.

In Config-N, [EXP-1215](https://github.com/blussyya/sldprt-research-dump/blob/c7c417fb2e43d337e9a89dd6a6253a9992888dd1/knowledge/evidence/2026-12-19_v0.5-EXP1215.md) verifies 3,756 topology-component bodies using the reference sentinel and the known writer width. The body ends before the short reference tag in 168 cases and is followed by one zero byte in 3,588; literal outer classes identify SolidBody or SurfaceBody in 17 records. The +15 word stays zero and does not identify a ghost body in these records. Separately, [EXP-1214](https://github.com/blussyya/sldprt-research-dump/blob/c7c417fb2e43d337e9a89dd6a6253a9992888dd1/knowledge/evidence/2026-12-19_v0.5-EXP1214.md) shows that the top two fixed-address bore quality fits read class-name lengths. A source field selecting the tested bore tolerance remains unassigned.

[EXP-1216](https://github.com/blussyya/sldprt-research-dump/blob/3869f9207c8ee7003574a383cab6ea5e7a7121b0/knowledge/evidence/2026-12-19_v0.5-EXP1216.md) verifies the native linked order against twelve existing, digest-checked SolidWorks STL exports from the exact-display set. In these six-face boxes, linked order equals node-table order with the final two faces swapped, so the linked traversal needs no explicit swap. Scaling to millimetres and using the previously checked zero-sign rule reproduces each 604-byte payload after the header. The remaining 21 exact-display shells have no paired STL in the checked roots. Two further boxes reconstruct natively with no DisplayLists stream, but neither has an export witness.

[EXP-1217](https://github.com/blussyya/sldprt-research-dump/blob/2e7d334333abf1b073f22a77f03f8cf7e1be3e87/knowledge/evidence/2026-12-19_v0.5-EXP1217.md) locates a 12-byte suffix before checked font labels: two little-endian `(u16, f32 -1)` pairs. Separate fixed packets span 17 or 19 bytes. The integer values are not reliable copies of neighboring font flags, so their roles remain unknown. [EXP-1218](https://github.com/blussyya/sldprt-research-dump/blob/2e7d334333abf1b073f22a77f03f8cf7e1be3e87/knowledge/evidence/2026-12-19_v0.5-EXP1218.md) compares normals for 2,570 bore strips using measured sector counts and checked writer order. Native radial normals match numerically within 7.33 × 10⁻¹⁵ but give only 68 complete normal arrays. The rails differ at 58 shared stations; exact bit reconstruction cannot assume a shared tuple per station. None of the tested native typed attribute or geometric tolerance values selects the observed chord intervals.

[EXP-1219](https://github.com/blussyya/sldprt-research-dump/blob/40131210d34b9e0bb795ee7f349d016a7aae8698/knowledge/evidence/2026-12-19_v0.5-EXP1219.md) reads 66 compiled dimension and 42 file-property operands at fixed positions. It closes 71 more right-hand sides. Dimension values agree with 58 rounded keyword labels and all 13 bit-comparable active PMI values. The 13 unassigned reference opportunities and the property prefix fields stay open; this does not solve feature dependencies. The extracted atlas now has 9,055,520 outside and 15,463,592 explicitly unknown bytes.

[EXP-1220](https://github.com/blussyya/sldprt-research-dump/blob/9c0c71dd9b98cf23ab8af21198a3e4fa02a12112/knowledge/evidence/2026-12-19_v0.5-EXP1220.md) reads a release u32 95 bytes before the older parameter block's first f64. It agrees with counted History in 255 original and 4,549 Net records, including 2,566 earlier releases. Another 131 original blocks follow copied topology names. None of their 100 comparable triples is a native vertex within 1 nm. The atlas locates 59,607 ResolvedFeatures bytes, 58,063 still explicitly unknown. Across extracted streams, 8,995,913 bytes remain outside located fields and 15,521,655 have explicitly unknown meanings.

[EXP-1221](https://github.com/blussyya/sldprt-research-dump/blob/7947d6f4f3e052233e642300615fbde59a2fcc64/knowledge/evidence/2026-12-19_v0.5-EXP1221.md) verifies the f64 at body +6 in 12 longer dimension operands. Eight match rounded keyword labels and four match active PMI bits. Two Net parallel dimensions repeat those value bits in a nested parameter. The end of each long operand and the next token's address remain open. The atlas adds 244 Config-N bytes and leaves 8,995,669 extracted bytes outside located fields and 15,521,763 explicitly unknown.

[EXP-1222](https://github.com/blussyya/sldprt-research-dump/blob/bc5d9fede2b226b8b6df256d57faa3aeabdb506d/knowledge/evidence/2026-12-19_v0.5-EXP1222.md) resolves two legacy sketch keys against same-owner native trim lines in 24 configurations of one file. The opening key uses the second segment-number column; the closing key uses P. Only that column combination passes, with two congruent pairs per configuration. Another 25 blocks select an arc by P; the 11 configurations with an owning native state match the arc radius and miss its finite chord by at least 4.24 mm. No matching layout appeared in 182 independent code-9000 parts. The new atlas leaves 8,994,599 extracted bytes outside and 15,522,057 explicitly unknown.

[EXP-1223](https://github.com/blussyya/sldprt-research-dump/blob/291fd1aadaed42518860e2a0e811777457654f09/knowledge/evidence/2026-12-19_v0.5-EXP1223.md) tests native body scales against held-out bore counts. The fitted body vertex diagonal succeeds in 11 of 29 readable cases and the saved configuration box in 15 of 31, even with an allowed choice of sector floor. Generated-rail tangents recover four complete Net normal arrays, compared with 68 direct radial arrays. SOLIDWORKS exposes [separate system options for STL export](https://help.solidworks.com/2022/English/api/swconst/FileSaveAsSTLOptions.htm), so export parity needs the actual export settings as well as native geometry. The atlas does not change.

[EXP-1224](https://github.com/blussyya/sldprt-research-dump/blob/7b92de4f9321d584df3d98b52a1e8931a219b66b/knowledge/evidence/2026-12-19_v0.5-EXP1224.md) locates CMgr mass fields after two counted strings. The layout matches same-configuration native centroid, volume, area and normalized inertia in 26 original and 173 Net records. Fourteen original and 33 Net matches lack the later identity matrix. Four Net head failures agree with a different saved state, so the cache does not always describe current geometry. The atlas adds 2,072 CMgr bytes: 8,992,527 extracted bytes remain outside located fields and 15,522,577 remain explicitly unknown.

[EXP-1225](https://github.com/blussyya/sldprt-research-dump/blob/da7a06c2c4ad47a2756fd790cda61e7f0f92a1b4/knowledge/evidence/2026-12-19_v0.5-EXP1225.md) closes 49 additional compiled equations, including all 12 long dimension references checked in EXP-1221. It locates each end from a unique typed continuation and saved right-side copy before checking the reference name. All 235 measured span widths match their token's UTF-16 length; 69 do not index the matching token in either saved spelling. The atlas adds 63,492 Config-N bytes, 60,784 still explicitly unknown. Across extracted streams, 8,929,035 bytes remain outside located ranges and 15,583,361 explicitly unknown.



Five long compiled dimension operands have a bit-identical nested f64 and a length recovered from the preceding embedded sketch array. Four select aligned point pairs and one selects a circle diameter; all agree within 3.47 × 10⁻¹⁸ m. Four alternative records with the same counted name carry different values, including two with the same slots as the matching record. The embedded handles do not identify the native body state or explain those alternatives. [EXP-1226](https://github.com/blussyya/sldprt-research-dump/blob/9ded043df8d141164aa904f1bec18489808f4fad/knowledge/evidence/2026-12-19_v0.5-EXP1226.md) refines 214 previously bounded bytes; 68 move out of explicit unknown.



A checked copied-circle envelope selects the source arc by its P number and stores its world centre at +32 and the full-circle bounding-box diagonal at +56. The diagonal is 2√2 times the radius. Across 21 original and three held-out code-16000 records, these values and the saved sketch axis identify one primary native circle per record without display data. Two other structurally valid, closed-arc candidates disagree, so the bytes and P number alone do not decide the geometric role. [EXP-1227](https://github.com/blussyya/sldprt-research-dump/blob/72267ba964fb8f260c3fb4e7aa2e49face652d24/knowledge/evidence/2026-12-19_v0.5-EXP1227.md) adds 2,034 ResolvedFeatures bytes, including 942 explicitly unknown bytes. The recovered circle support does not tell us its tessellation count.



Two counted lists of four-byte entries precede a release-dependent body and a checked topology reference in 643 original and 1,137 independent records. The original sample includes both empty lists, two populated lists and a first list with an empty second list. The eight earlier checked configuration atom references sit in the second words of these entries. Most other words do not identify indexed sketch numbers, so their role remains open. [EXP-1228](https://github.com/blussyya/sldprt-research-dump/blob/336193a15c2018c573f6a0ca2a7f6f4555f7b7f4/knowledge/evidence/2026-12-19_v0.5-EXP1228.md) adds 68,095 ResolvedFeatures bytes and keeps 48,117 explicitly unknown.



The counted prelude's +4 body word selects a native atom modified by the indexed feature in 488 original and 1,030 Net records. Its +29 word selects an atom recorded with a different feature modifier in history in 487 original and 1,017 Net cases. The +33 word sometimes repeats that second ID, but it remains open where it differs. Nine code-15000 list pairs also replay to the same two configuration atom IDs. An atom can survive with different modifiers, so these joins do not select a unique saved body state. [EXP-1229](https://github.com/blussyya/sldprt-research-dump/blob/55b8b565dd9781c55422520373e7d1b7bdf4945c/knowledge/evidence/2026-12-19_v0.5-EXP1229.md) moves 5,664 previously located bytes out of explicit unknown.



A code-9000 copied-name packet repeats four f64s around two packed u16 lists. The list counts and duplicate bytes bound 49 original packets. Four copies match the centre and diagonal of native bounds, but 20 other configurations carry the exact same 401-byte layout and numeric values without matching their saved native states. The nonzero list values remain unassigned. [EXP-1230](https://github.com/blussyya/sldprt-research-dump/blob/73166bfdcd5285066d51d590219b03660e1cd9b1/knowledge/evidence/2026-12-19_v0.5-EXP1230.md) adds 19,393 ResolvedFeatures bytes, 15,070 of them explicitly unknown. Use the box as a saved copy, not as an active-body selector.



Code 10000 starts the two lists eight bytes after the checked feature body, four bytes earlier than the code-11000-and-later form. After the list trailer, its 65-byte body matches the older layout. The native +4 result word passes all four original and 202 of 208 independent checks; the paired +29 word has a different modifier in a saved state in four and 200 cases. The list entry targets remain unassigned. [EXP-1231](https://github.com/blussyya/sldprt-research-dump/blob/3be0961a337c458ae2b787b1e2c10fcca9529504/knowledge/evidence/2026-12-19_v0.5-EXP1231.md) adds 356 original ResolvedFeatures bytes, including 224 explicitly unknown bytes.



Code 4700 and 5000 place the lists four bytes after the verified feature body. A stricter check identifies the main-chain step where the indexed feature’s faces disappear during rollback, while its body slot survives and changes atom ID. The result and earlier atom words reproduce that pair in all four original and 346 independent qualifying cases, with no swapped or neighboring matches. Checking mere face membership instead accepts a later atom in 242 independent records, so it cannot choose the state. [EXP-1232](https://github.com/blussyya/sldprt-research-dump/blob/b53bbbbc878dab8bdd8da968826744eb1c791266/knowledge/evidence/2026-12-19_v0.5-EXP1232.md) adds 356 original bytes and keeps 220 explicitly unknown.



Across 16 save codes, the independent main-chain face test selects 2,126 unique adjacent body-state transitions. The result word matches all of them, and the earlier word matches 2,125. In the remaining code-16000 sweep, atom 108 exists in the counted configuration table but not as a saved native body; the adjacent rollback body is atom 123. The third word differs in 175 qualifying cases and never identifies a separate body consumed at the step. [EXP-1233](https://github.com/blussyya/sldprt-research-dump/blob/570117e6e6405a5f13876845b626661214c41e00/knowledge/evidence/2026-12-19_v0.5-EXP1233.md) moves another 80 original bytes out of explicit unknown without treating either unmatched role as solved.



The exact historical feature boundary does not supply a common bore-count scale. Using the output body’s analytic bounding diagonal at that boundary fits 11 of 24 held-out mixed-count bodies, tying the saved configuration diagonal on those same bodies. Using only the feature’s own face bounds fits none of 27. [EXP-1234](https://github.com/blussyya/sldprt-research-dump/blob/fa3f93a92351cf7e62bcfdae85f80f7ad59bec76/knowledge/evidence/2026-12-19_v0.5-EXP1234.md) leaves the source-only count selector and the atlas unchanged.

[EXP-1235](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1235.md) follows 4,019 direct naming continuations from checked topology prefixes. The runs add 80,380 bytes to the original ResolvedFeatures map. [EXP-1236](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1236.md) verifies that the word before the new name completes the preceding native face name in 3,808 original rows and 1,158 of 1,253 independent rows. The same word reaches several native face IDs in 1,192 original rows, so it does not select an active face or a triangle grid.

[EXP-1237](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1237.md) bounds 401 body-scope lists before the topology chooser. The member words do not match the same-feature native face or edge name suffixes. [EXP-1238](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1238.md) checks the release and marker placement in 135 legacy display lead-ins, including an earlier code-7000 variant. Their trailing gap bytes remain unknown.

[EXP-1239](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1239.md) reads the compiled equation's left-side dimension f64 in 56 original and 46 independent operands. All 29 available active PMI f64s agree by bits. The embedded sketch calculation agrees by bits and geometry in 12 original and nine independent operands; it does not validate every handle type. [EXP-1240](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1240.md) matches the configuration stamp and copied header detail in 1,152 checked manager records. The trailing parent list reconstructs the corresponding detailed graph in 195 checked records, but three lists miss edges.

[EXP-1241](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1241.md) matches 467 original and 66 independent component-tail doubles to new native fillet radii by exact f64 bits. The remaining candidates, including 17 revolved-feature entries, do not have that witness. [EXP-1242](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1242.md) predicts a 68 × 34 grid for the independent 6 mm sphere with a fitted quality index and produces all 4,488 ordered f32 triangle position triples using seeds from a separate 5 mm training sphere. The same rule matches only 28 of 46 larger held-out cone checks. Eight paired STL files use denser grids than their displays. Neither the preset nor the seed order is recovered from the tested archive alone.

[EXP-1243](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1243.md) checks following same-tag component counts in 133 original and 159 independent references and separately identifies display view lists. [EXP-1244](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1244.md) recovers an angular display affine frame whose checked origin maps to local zero in 202 original and 397 independent records. One independent origin-slot counterexample remains. [EXP-1245](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1245.md) identifies the saved part-space `(minX, maxY, 0)` sketch-box corner in all 273 original and 1,530 independent checked poses. Native history usually corroborates the plane, not a unique saved face or state.

[EXP-1246](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1246.md) replaces the transferred sphere seed list with a schedule fitted to the SW2011 example. Given the explicit 68 × 34 grid, the Net holdout's Float32 positions and u32 triangle indices match by bytes; 4,883 of 4,884 normal triples match. The same schedule produces zero ordered triangle matches on the SW2022 control with the same native sphere frame. No different-sized real sphere has validated the fitted schedule.

[EXP-1247](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1247.md) separates 23 local global references from file properties by independently checked class tags. The global value field is still open. [EXP-1248](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1248.md) shows that neither of the tested CMgr value-side words reliably assigns a typed property ID and that neither string is a universal XML copy.

[EXP-1249](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1249.md) matches 69 original and 1,120 independent indexed reference-plane poses bit for bit against their same-configuration lightweight records. It verifies the identity branch when the rotation is omitted and the translation relation `−Rᵀ origin`. Two different plane IDs can still have the same pose; the owner comes from the indexed feature.

[EXP-1250](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1250.md) checks the SW2022-fitted falling-diagonal schedule on independent code-13000 and code-15000 spheres at the same specified 68 × 34 grid. Both holdouts match all 4,488 ordered index triples. The first holdout exposes an equator precision error; a direct-latitude control then matches the position bytes on both, including a third-file check on the tilted sphere without refitting. Six normal records still differ on the first holdout, 147 on the tilted sphere. The experiment does not choose the grid from native data or validate a different-sized grid.

Four sketch limits and a coplanar marker follow the indexed reference-plane pose. All 69 original and 1,120 independent records copy the limits from same-configuration LWDATA by bits; the marker need not be a box corner and five original records store the Y limits out of order ([EXP-1251](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1251.md)). A separate sketch continuation has the same layout in 247 original and 833 independent one-point relations. The point, line and arc counters are at least the corresponding greatest saved ID plus one in ordinary sketches with positive IDs. Some counters are larger, so the stored IDs do not replay allocation ([EXP-1253](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1253.md)).

The public PracticalStudent sphere uses a 129 × 65 grid. This paragraph previously called it code 9000. The final History record and both OLE version storage entries give code 4100. A stream-only name scan misses the OLE storage entries. The existing legacy strip schedule reproduces no saved triangles in order, though the native chart reproduces all 17,276 positions when matched by grid address. A north-pole stop restores the saved order only when supplied with the saved strip starts. A south-pole stop fails on this part, and no independent odd-grid part verifies the fitted rule ([EXP-1252](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1252.md)).

A sketch frame can store a point on the support plane without storing that point at the local origin. The normal, orthonormal matrix and translation give zero local Z in 149 original and 1,648 independent records. An earlier typed sketch pose gives the same oriented plane in all 375 comparable records; 28 of those have a different full transform ([EXP-1254](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1254.md)). In Config-N, the feature-color appearance count reaches the next sketch-block manager in 257 original and 1,013 independent archives. The checked manager fields lead to annotation lists in 219 and 1,002 records respectively ([EXP-1255](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1255.md)).

The first little-endian u32 in `Definition` is a useful predictor for the saved chord budget. Use it as the denominator of `0.05 × native box diagonal / word`, with the separate two-axis split in EXP-1242. This predicts all faces' counts in 176 of 212 independent cylinder bodies, compared with 109 at fixed Q=46. It predicts five of six tested whole sphere grids; the 129 × 65 sphere still comes out 98 × 49. This is a source-only count prediction, not a verified writer setting or a reconstruction of strip order and normals ([EXP-1256](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1256.md)).

Two archived axes recover an old reference plane's orientation, origin and translation in all 50 checked records. The axis order controls the normal's sign. The independently saved bounds still supply the rectangle; the axes do not give it ([EXP-1258](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1258.md)). Separate legacy revolve records contain two counted local short-index lists and a repeated tuple. The tuple does not match a native circle or cylinder in 1,518 checked record-state comparisons ([EXP-1257](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1257.md)).

The Definition count rule predicts an independent 39 × 20 sphere. Both frozen strip schedules reject that grid; an altered schedule gets every outward triangle but only one in the saved order. A forward-latitude recurrence recovers all 1,664 signed positions by chart address, with the saved order still external. On a separate 68 × 34 sphere, the count rule, that recurrence and the previously frozen modern order produce all 5,004 signed position records and all 4,488 index triples from source without the cache. Six controls still have equator position mismatches and there is no verified field that selects the phase. Normals were not tested in this comparison ([EXP-1259](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1259.md), [EXP-1261](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1261.md)).

The Config-N style ending contains counted lengths and, in some versions, three document template strings. A stored length named for thickness matches native primary-body plane separation in six of seven original cases and three of 28 independent cases. It cannot generally select the active sheet body ([EXP-1260](https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-12-19_v0.5-EXP1260.md)).

Definition's document prefix reads in 216 original and 993 independent streams. The final named environment frame reads in 201 and 971; all 176 and 561 applicable comparisons to the root transform agree by bits. The +12 word is not a display presence flag. See [EXP-1264](https://github.com/blussyya/sldprt-research-dump/blob/776f43d10e8f8ee35f205e8006f41bbc01d15926/knowledge/evidence/2026-12-19_v0.5-EXP1264.md).

MATERIALTREE closes as UTF-16LE XML in all nonempty original records and 604 of 605 nonempty Net records. The density agrees with the same-configuration binary value in 35 of 36 original and 333 of 360 independent comparisons; keep both values, since a match does not identify the active material. See [EXP-1265](https://github.com/blussyya/sldprt-research-dump/blob/776f43d10e8f8ee35f205e8006f41bbc01d15926/knowledge/evidence/2026-12-19_v0.5-EXP1265.md).

MBLinkData reaches stream end in all 660 sampled streams. Eight contain counted pairs of face-name holders and a final external-object wrapper. Same-part native name checks match the full selector in 2,059 of 2,160 non-null B slots and in none of 2,296 A slots. The pair key, A destinations and wrapper text roles remain unknown. See [EXP-1267](https://github.com/blussyya/sldprt-research-dump/blob/776f43d10e8f8ee35f205e8006f41bbc01d15926/knowledge/evidence/2026-12-19_v0.5-EXP1267.md).

The legacy forward link after three native type-83 names shares a target with four adjacent link records in each of 25 configurations. The primary partition independently contains that named target in 21 configurations; the Net structural match has ambiguous naming. See [EXP-1263](https://github.com/blussyya/sldprt-research-dump/blob/776f43d10e8f8ee35f205e8006f41bbc01d15926/knowledge/evidence/2026-12-19_v0.5-EXP1263.md).

Two saved points give all 217 original independently typed linear dimensions within 1 nm. Of the 1,648 positive Net long-form scalars, 1,646 match direct separation and two match one local projection. Three points recover the minor or reflex angle in 17 of 18 original and 300 of 303 independent short angle records. The display normal does not always select the angle sense, and most checked points have no unique native vertex match. See [EXP-1269](https://github.com/blussyya/sldprt-research-dump/blob/dc0437a4c999af69d4699d0e78891c7f4d3a7c39/knowledge/evidence/2026-12-19_v0.5-EXP1269.md).

The MBLinkData A wrapper copies the terminal header word in all 2,296 A slots, while none of 2,160 B slots does. A also shares its nearby words at shifted reads. No available external part matches A's feature and saved second. The copy separates the roles of the wrappers but does not assign a meaning to the word or the pair key. See [EXP-1270](https://github.com/blussyya/sldprt-research-dump/blob/dc0437a4c999af69d4699d0e78891c7f4d3a7c39/knowledge/evidence/2026-12-19_v0.5-EXP1270.md).

VisualStates short continuations close 471 of 503 selected original gaps and transfer to 545 held-out records. Separately, 220 surface documents in 44 frames from one code-15000 part copy the feature ID and saved second of the named configuration. None has a comparable native face naming record in three checked states, and the exact face-document frame does not transfer to either holdout. See [EXP-1268](https://github.com/blussyya/sldprt-research-dump/blob/dc0437a4c999af69d4699d0e78891c7f4d3a7c39/knowledge/evidence/2026-12-19_v0.5-EXP1268.md) and [EXP-1271](https://github.com/blussyya/sldprt-research-dump/blob/dc0437a4c999af69d4699d0e78891c7f4d3a7c39/knowledge/evidence/2026-12-19_v0.5-EXP1271.md).

The MahsaScript native-only sphere predictor gives 4,998 of 5,004 exact signed Float32 normals with the already verified position and triangle order. Six pole components differ by at most 9.790 × 10⁻³⁰. PracticalStudent has exact normals only when the measured strip neighbours and 129 × 65 grid are supplied. An always-minimum degree rule does not select the saved seeds in any of the four checked schedules. See [EXP-1272](https://github.com/blussyya/sldprt-research-dump/blob/dc0437a4c999af69d4699d0e78891c7f4d3a7c39/knowledge/evidence/2026-12-19_v0.5-EXP1272.md).

A counted DisplayLists table between the line fonts and the later root frame copies 276 original and 1,178 independent same-named annotation view IDs and frames. A second pass recovers all 14 previously excluded Net tables. Nine nonzero translations copy the separate annotation view by bits. The leading transform's role and the active view are not established. See [EXP-1273](https://github.com/blussyya/sldprt-research-dump/blob/2718dcac9f6b1d5fff132b4342680da751ec4107/knowledge/evidence/2026-12-19_v0.5-EXP1273.md) and [EXP-1274](https://github.com/blussyya/sldprt-research-dump/blob/2718dcac9f6b1d5fff132b4342680da751ec4107/knowledge/evidence/2026-12-19_v0.5-EXP1274.md).

For the code-4100 PracticalStudent whole sphere, the maximum extent and outer tangent deviation predict 129 × 65 intervals without an added count. That branch was chosen after seeing this miss. A same-writer short-header cylinder requires the diagonal instead, and the older native census found no second whole sphere from writer 4100 to test a sphere-specific branch. The source sizes remain unverified as a general selector. See [EXP-1275](https://github.com/blussyya/sldprt-research-dump/blob/2718dcac9f6b1d5fff132b4342680da751ec4107/knowledge/evidence/2026-12-19_v0.5-EXP1275.md).

The Config-N annotation tail contains counted mark packets and a terminal manager. The manager's release and low 24 build-date bits match counted History in 192 original, 239 earlier holdout and 712 Net records. Mark-entry IDs and the upper build-date byte remain unverified. A separate configuration tail copies the first 96 bytes of a native-checked CMgr mass record. See [EXP-1276](https://github.com/blussyya/sldprt-research-dump/blob/78a1bf7a9107912328f11aa8a280889b1de5e4d4/knowledge/evidence/2026-12-19_v0.5-EXP1276.md).

Same-stream short class witnesses resolve 25 native type-74 suffixes in one code-11000 part. Row and width comparisons still leave more than one native face in 11 cases. The same class rule gives no accepted result in the disjoint checked Net sample. See [EXP-1277](https://github.com/blussyya/sldprt-research-dump/blob/78a1bf7a9107912328f11aa8a280889b1de5e4d4/knowledge/evidence/2026-12-19_v0.5-EXP1277.md).

Definition +0 and the native body diagonal predict 43 of 46 larger cone-band sector counts, but only 7 of 800 bounded held-out cone faces. All 793 misses undercount full-turn trims. Equal counters, matching versions and the tested archive state groups do not select the successful cases. The three controlled saves use 48 sectors while their paired STLs use 55. See [EXP-1278](https://github.com/blussyya/sldprt-research-dump/blob/78a1bf7a9107912328f11aa8a280889b1de5e4d4/knowledge/evidence/2026-12-19_v0.5-EXP1278.md).

Earlier named Definition environment transforms and settings transfer across both independent cohorts. Four original code-9000 configuration tables copy all 87 ordered configuration names and 34 feature-name/ID pairs. The final workbook row accounts for 18 of 20 tested numeric entries in one part; the two other values and status fields remain unknown. See [EXP-1279](https://github.com/blussyya/sldprt-research-dump/blob/78a1bf7a9107912328f11aa8a280889b1de5e4d4/knowledge/evidence/2026-12-19_v0.5-EXP1279.md).

### Fixed-plane frames and light lists in Config-N

[EXP-1280](https://github.com/blussyya/sldprt-research-dump/blob/6844182c344bcbdda3267f6a04319db594834043/knowledge/evidence/2026-12-19_v0.5-EXP1280.md) uses an archived setup frame and a saved `D1` value to find the level of both newly named caps in 13 original and two Net records. Eight of those original frames belong to one part and also reproduce at least three noncollinear sketch endpoints on each cap. The remaining cap pairs check the normal and signed depth, without proving the full in-plane pose.

[EXP-1281](https://github.com/blussyya/sldprt-research-dump/blob/af662d45462ed6bca35cd150a733e0718f133944/knowledge/evidence/2026-12-19_v0.5-EXP1281.md) verifies that the counted Config-N light list reaches the environment tail in 247 original, 248 earlier holdout, and 943 Net streams. Most comparable directional light records duplicate a 16-byte pair from DisplayLists; the units are unknown. The same check reads the right-handed frame of two original and twelve independent `moFixedRefPlnData_c` records and verifies a subsequent duplicate frame. No same-configuration LWDATA owner was found.

### Older expanded appearance archives

[EXP-1282](https://github.com/blussyya/sldprt-research-dump/blob/df89f477cee0f2d56b42d5945d0ecfc8770aa18b/knowledge/evidence/2026-12-19_v0.5-EXP1282.md) checks the literal visual-properties header and the records on either side of the copied appearance. The same nonzero word occurs at both required offsets in 33 original and 209 independent sections. Its purpose is unknown.

[EXP-1283](https://github.com/blussyya/sldprt-research-dump/blob/bef70590bd2c82140460fb259275c8d7fb99ca5d/knowledge/evidence/2026-12-19_v0.5-EXP1283.md) replays the short class and object references in 31 original and 106 independent expanded VisualStates lists. Each checked feature ID is indexed. In the one 30-row code-7000 archive, two final state references point to the root state object rather than the newer state used earlier in each row.

### Native head and LocalBodies

[EXP-1284](https://github.com/blussyya/sldprt-research-dump/blob/93581ab6afb9658d682c3100451785059e06f12e/knowledge/evidence/2026-12-19_v0.5-EXP1284.md) builds 95 body candidates and 1,901 faces in 17 of 19 parts without readable display faces. The head read excludes ghost partitions. Two unmarked imported solids have independent archived owner evidence. In a separate group with complete saved face tags, 16 of 20 selected configurations agree with the checked display face set and sampled analytic supports. An alternate configuration does not recover the other four. This evidence does not establish the intended exported body set or triangle parity.

### Legacy dimensions and saved display tails

[EXP-1287](https://github.com/blussyya/sldprt-research-dump/blob/7d12ffdd7c34bc534bdd790b5d81763f69eae0c8/knowledge/evidence/2026-12-19_v0.5-EXP1287.md) reads the code-4400 annotation view count and the 57-byte feature-handle body. The older favourite frame uses an identity matrix at +54. One radial copy layout transfers to seven Net cases; the other holds in two original records and none of the eleven Net comparisons.

[EXP-1285](https://github.com/blussyya/sldprt-research-dump/blob/1aa1ca6659023faab244c0dad8882f47f48bf41c/knowledge/evidence/2026-12-19_v0.5-EXP1285.md), [EXP-1286](https://github.com/blussyya/sldprt-research-dump/blob/4ad71f9a68c420e0a51325120b97526f6225da81/knowledge/evidence/2026-12-19_v0.5-EXP1286.md), and [EXP-1289](https://github.com/blussyya/sldprt-research-dump/blob/23aa4ac22dc9df4c0783967e73d4a8b25be444e2/knowledge/evidence/2026-12-19_v0.5-EXP1289.md) check the old terminal appearance, face footer, and same-file settings copies. The code-4700 compact footer's last two words fit before either the next face or the counted body-property header. One original and one Net longer footer hold a reused visual class and RGB instead. There are 749 bytes outside the expanded atlas after these checks; many located fields retain unknown meanings.

### Independent primary-head checks

[EXP-1288](https://github.com/blussyya/sldprt-research-dump/blob/a347744beaf348fb0825605f4fefc1135dda5cc5/knowledge/evidence/2026-12-19_v0.5-EXP1288.md) finds 1,378 explicitly in-part solids in 1,255 independent files. The selected current heads agree with 558 checked atom-owner tuples and 978 saved STEP solid counts. This pass does not recheck STEP geometry. The independent series has no LocalBodies, so the three additional import checks are withheld files from the original collection. Their separately checked saved displays agree with the archived owner rule.

### Counted sketch-name tables

[EXP-1290](https://github.com/blussyya/sldprt-research-dump/blob/51819aefd41bc6ebdafb88f2210b549c084b5b8d/knowledge/evidence/2026-12-19_v0.5-EXP1290.md) reads a 22-byte header and counted 24-byte leaves that copy the preceding sketch ID and saved second. The inner table transfers to earlier fixtures and seven Net tables at save codes 8000, 10000 and 11000. Point and segment number tests do not identify one key namespace. [EXP-1293](https://github.com/blussyya/sldprt-research-dump/blob/55e52a2475a0caa7860d0ea2602a1232d59dd6cb/knowledge/evidence/2026-12-19_v0.5-EXP1293.md) verifies 125 shorter tables against independently read Rotation tags and wrapped contours. The one separate Net literal Rotation case has a typed same-sketch chooser, but its repeated keys still do not identify one edge.

### Archived dimension directions

[EXP-1291](https://github.com/blussyya/sldprt-research-dump/blob/06a5ff865923df62e9121eb64222faa57fb779ea/knowledge/evidence/2026-12-19_v0.5-EXP1291.md) reads the two unit directions immediately before the display frame. The first recovers both earlier projected lengths in the measured 148-byte form. [EXP-1295](https://github.com/blussyya/sldprt-research-dump/blob/b7f0903b0581423a96fb5dcad7e4c58ade905512/knowledge/evidence/2026-12-19_v0.5-EXP1295.md) finds the older 150-byte form's scalar at a different offset. Its two projected cases match both axes, rather than selecting one. One positive scalar still fails the distance and both projections.

### Sphere diagonal and verified STL provenance

[EXP-1292](https://github.com/blussyya/sldprt-research-dump/blob/44715baec3de670eddbc97be77bb68d33d9bd23b/knowledge/evidence/2026-12-19_v0.5-EXP1292.md) freezes 62 documented source/export pairs. None repeats the same source with a second verified STL, and none belongs to the 19 parts without readable display faces. In [EXP-1294](https://github.com/blussyya/sldprt-research-dump/blob/a92f5cba99cb1601974dde9f9f681b1bbd8b7dec/knowledge/evidence/2026-12-19_v0.5-EXP1294.md), two C14 exports have identical native sphere fields and a common 77 × 39 chart grid, but choose opposite diagonals in every interior cell. Each agrees with its own coarser saved display. An independent code-15000 cache also uses the observed falling diagonal. There is no third verified sphere STL and no rule here for choosing the exact diagonal from a meshless source.

### Older dimension frames and exact local STL corners

[EXP-1293](https://github.com/blussyya/sldprt-research-dump/blob/55e52a2475a0caa7860d0ea2602a1232d59dd6cb/knowledge/evidence/2026-12-19_v0.5-EXP1293.md) verifies a short Rotation table in 125 of 134 original archive transitions. Its copied sketch keys do not select one earlier edge. The independent corpus instead contains a literal form without the same short closure.

[EXP-1295](https://github.com/blussyya/sldprt-research-dump/blob/b7f0903b0581423a96fb5dcad7e4c58ade905512/knowledge/evidence/2026-12-19_v0.5-EXP1295.md) and [EXP-1296](https://github.com/blussyya/sldprt-research-dump/blob/67f7cbce8132e8fe05157f9f17fe7d66e9e5ab66/knowledge/evidence/2026-12-19_v0.5-EXP1296.md) verify 150-byte linear-dimension frames on save codes 7000, 8000 and 9000. Read the named little-endian f64 154 bytes before the frame and the two three-component points 125 and 101 bytes before it. The check finds unique pairs on both distinct current native vertices in 23 of 134 original records with a readable native body, with no pairs in the 404 earlier holdouts. The saved points do not establish a general native vertex reference.

The two existing [C14 sphere exports](https://github.com/blussyya/sldprt-research-dump/blob/a92f5cba99cb1601974dde9f9f681b1bbd8b7dec/knowledge/evidence/2026-12-19_v0.5-EXP1294.md) use the same native sphere and angular grid. All 2,849 interior cells use opposite diagonals. Each export agrees with the diagonal of its separately saved display mesh, whose grid is smaller. The writer and save code vary together, and no third verified sphere export checks those labels.

The sphere labels disagree with 85 of 220 exact rectangular face matches in [EXP-1297](https://github.com/blussyya/sldprt-research-dump/blob/f49e37cf94cf0cbb854fb440c5ba988ff8e5fab9/knowledge/evidence/2026-12-19_v0.5-EXP1297.md). Native FIN indices `(2,3,1)` and `(1,3,0)` give the signed float32-mm corner bits in written local order for all 220. They do not give STL file order, normals or wholly absent faces.

[EXP-1298](https://github.com/blussyya/sldprt-research-dump/blob/ff7662ec0dc7c7e0ce53aea917dfeee32532d068/knowledge/evidence/2026-12-19_v0.5-EXP1298.md) finds known display settings between 105 checked short boxes and the following named parameter. The shorter box remains a distinct independent boundary; the region directly after that box is still not decoded.

### Older contour and dimension ownership checks

The six exact native rectangles with zero coplanar STL coverage in [EXP-1300](https://github.com/blussyya/sldprt-research-dump/blob/7f233490c650857fee5467a2c5eaf42ee6076c86/knowledge/evidence/2026-12-19_v0.5-EXP1300.md) share their solid body and ordinary shell chain with present faces. Each body has `BODY_IN_LIGHTWEIGHT_PERM=1`. These checks rule out omitting a whole body or shell in those cases; they do not find a marker for omitting the six faces.

For older [dimension display frames](https://github.com/blussyya/sldprt-research-dump/blob/9bb7e59995b9c81860fb371ea16e03edb610abba/knowledge/evidence/2026-12-19_v0.5-EXP1301.md), read the point triples at F−125 and F−101 and the translation at F+72. The local calculation `Rᵀp+t` maps both points onto XY and the first to zero in 169 original and 2,783 independent records. Reading the translation with opposite sign, as zero or shifted by two or four bytes fails where the checked translation is nonzero. Some row-order transforms also give zero and cannot distinguish the convention alone.

[EXP-1299](https://github.com/blussyya/sldprt-research-dump/blob/ed0ae951b09c5e6593a764ede779af1acf5d0418/knowledge/evidence/2026-12-19_v0.5-EXP1299.md) finds 36 dimension point pairs in earlier verified main-chain states that do not appear as a pair in the first Partition. [EXP-1302](https://github.com/blussyya/sldprt-research-dump/blob/bf87e83c99ba1bc799e7e27dff69c9f597a9c0f3/knowledge/evidence/2026-12-19_v0.5-EXP1302.md) shows how to select one earlier state for each: the points are the unique ends of an edge and that edge's body's last-modifying feature ID matches the indexed archive feature that precedes the dimension. This narrows 124 states to 36. One other record retains 21 states. None of the 404 earlier held-out dimensions gives the required two-vertex edge. The rule does not give the final body or an export state.

### Convex STL order, saved lights and contour planes

The [six C09 pentagons](https://github.com/blussyya/sldprt-research-dump/blob/d975c201bc752da154e43737d2ef612cbf3b7fb9/knowledge/evidence/2026-12-19_v0.5-EXP1303.md) all match the source loop's exact signed float32-mm corner bits and outward winding in the existing STLs. The fixed alternating FIN start gives the written triangles in three; the other three use different diagonals. Picking a start from the STL matches all six but cannot predict a new export. The 62 verified pairs give no eligible triangles or six- to eight-corner faces for this test.

The [code-15000 directional light](https://github.com/blussyya/sldprt-research-dump/blob/7a8036ee7f38977f9996566f2ec2a6c5fb209116/knowledge/evidence/2026-12-19_v0.5-EXP1304.md) copies the same f64 at Config-N name end +52 and DisplayLists second-name end +56. It follows the previously measured pair and precedes a zero f64. Both ends agree by bits in 164 original and 44 independent records; shifted reads and wrong lights do not match. Its units and the following zero's role stay unknown.

In the [older contour record](https://github.com/blussyya/sldprt-research-dump/blob/3655ffb5ef4e340f1416608f4230c4af6f4f0ec8/knowledge/evidence/2026-12-19_v0.5-EXP1305.md), read little-endian f64 triples at +56 and +80 from the double −12345 sentinel. The first is on the checked matrix's XY plane and the second is its unit normal, up to sign, in 151 original and 338 independent records. Eight independent normals point opposite the frame column. The first point need not be the frame origin. Neither field selects the owner or consumes the contour.


## Native finite EDGE evidence

The selected native census contains 5,643 implicit intersection
edges. Through EXP-1485, the published finite-cut checks join
3,034 different edges at a 1 nm endpoint comparison, with 203
complete closed edges counted separately. That comparison is a
research reporting bar, not a native geometry or export default.
The underlying 1,214 admitted face graphs cover one selected
configuration per file. The join does not establish all branches,
whole-file conversion, usable display extraction or mesh parity.
[Replay and exact keys](https://github.com/blussyya/sldprt-research-dump/blob/04ac5e0b9688d41b02b7fdfa6c9b2cd42b56dc28/knowledge/evidence/2026-12-20_v0.5-EXP1488.md).

[EXP-1630](https://github.com/blussyya/sldprt-research-dump/blob/a2d726a8aab5cb5ca29ffd2e568439c623c69b2d/knowledge/evidence/scripts/EXP1630/EXP1630.md) checks the archived
length, start and direction against both unchanged endpoints
of ten primary LINEs. Seven have other native EDGE candidates.
[EXP-1633](https://github.com/blussyya/sldprt-research-dump/blob/303bc68c696c3a09a81672cc1a1e893d8cfe2d6f/knowledge/evidence/scripts/EXP1633/EXP1633.md) verifies eight against both
literal plane supports and checks the finite clip on one side
of each. The companion faces have multiple loops and were
not clipped by that test. [One later two-sided check](https://github.com/blussyya/sldprt-research-dump/blob/295e43849d5c3d0ba5a49bf439d444d4c4c17bf5/knowledge/evidence/scripts/EXP1634/EXP1634.md)
includes four strictly nested circular holes. [EXP-1632](https://github.com/blussyya/sldprt-research-dump/blob/303bc68c696c3a09a81672cc1a1e893d8cfe2d6f/knowledge/evidence/scripts/EXP1632/EXP1632.md)
gives three exact curved support branches but proves their
stored endpoints do not belong to those branches. Neither
result chooses a numerical tolerance for native conversion.

## Whole-face checks with exact native curves

[c292e7e2 FACE3548](https://github.com/blussyya/sldprt-research-dump/blob/f40b6be474b6a357c89057558e81551b42300b1b/knowledge/evidence/EXP1556.md) closes all 15 stored
loops by raw vertex IDs. The exact finite B-curves and
two isolated nested circles pass their local checks.
[Eleven spline boundary supports](https://github.com/blussyya/sldprt-research-dump/blob/db59da3e6f391e7b338d150223e3fca4ac5b8bac/knowledge/evidence/EXP1565.md) also
pass whole-curve predicates, but their saved endpoints
do not lie exactly on those supports. Neither those
support proofs nor the [LINE rounding exclusions](https://github.com/blussyya/sldprt-research-dump/blob/ae6e70f5c942618de72ec9f53d79ec673f876bfd/knowledge/evidence/EXP1559.md)
certify the whole face. The [503 unique open B-curve
cuts](https://github.com/blussyya/sldprt-research-dump/blob/92e792d790e9efc9cd58be6080356529e51961d6/knowledge/evidence/EXP1561.md) are edge-level results, not a count
of converted parts.

## Whole selected native solids

The [EXP-1602 manifest](https://github.com/blussyya/sldprt-research-dump/blob/b8be2af8fe16111ec30bdbfe3cf35bde8399ed41/knowledge/evidence/EXP1602.md) lists 111 distinct
selected native files with 113 whole solid BODYs
across 19 save codes. Three bodies belong to
one strictly separated multibody file. One
additional [stepped hemisphere proof](https://github.com/blussyya/sldprt-research-dump/blob/f9f500ac3ce355f94da1c0b0a2bfd2a0d0c2f9d5/knowledge/evidence/EXP1600.md)
retains its literal sphere.

[EXP-1605](https://github.com/blussyya/sldprt-research-dump/blob/820c4d4c68bb16e2f4a68582bc3d1c0a35e5cdd0/knowledge/evidence/EXP1605.md) adds a new file
with two bounded torus faces, bringing the
combined count to 112 files and 114 solid BODYs.
The other torus candidates retain exact refusal
records. These source certificates do not test
an output converter, STEP or STL.

## What isn't validated

- Real-browser use of the viewer. The worker and the server are tested, but no browser runs in the
  suite.
- Hostile input in general. The readers have limits (128 MiB, 2 million vertices, 50,000 faces) and
  they're strict, but nobody has done a security audit.
- The 231 interior and 11 boundary display vertices that sit off their surface with no explanation
  yet ([page 4](../format/4-mesh-and-body.md#how-close-the-mesh-sits-to-the-surface)).
- Any file unlike the corpus: other SolidWorks versions, assemblies, drawings, parts with several
  bodies, sheet metal, weldments.

[code]: https://github.com/blussyya/solidworks-converters
[tests]: https://github.com/blussyya/solidworks-converters/blob/main/test/README.md
[dump]: https://github.com/blussyya/sldprt-research-dump
[exp066]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-22_v0.5-EXP066.md
[exp072]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-29_v0.4.9-EXP072.md
[exp074]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-29_v0.4.9-EXP074.md
[exp076]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-03_v0.5-EXP076.md
[exp077]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-03_v0.5-EXP077.md
[exp086]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-31_v0.5-EXP086.md
[exp103]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-22_v0.5-EXP103.md
[exp078]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-04_v0.5-EXP078.md
