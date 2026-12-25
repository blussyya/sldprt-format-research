# Open questions

What isn't known yet, roughly in the order it gets in the way. Each item says what would settle
it. The research queue, with its full history, is [NEXT_QUESTIONS.md][next] in the dump.

## Exact geometry

**Checked on the control set.** The decoded body agreed with paired SolidWorks STEP exports
on 49 controlled models to 9e-18 m ([page 3](../format/3-parasolid-body.md#how-well-it-reads)).
Those exports are comparison fixtures. They do not define the native format or validate every part.

**Bounded native results.** Tested intersection families, SP_CURVE edges, swept surfaces and
rolling-ball sections can be read from native records. Coverage is not complete. Exact
analytic geometry is separate from a selected EDGE cut, unchanged vertex coordinates and
any approximation made for export. See [native geometry](../format/3-parasolid-body.md#native-and-display-geometry).

Still open:

- **Two online parts don't resolve yet.** In `2f121983` a blend's spine is where two offset swept
  surfaces cross. The file's chart for it is exact, but it has 5 points over 28 mm and the curve
  bows 1.4 mm away from the first chord, and near the start the foot on the offsets jumps.
  `f666f342` (head_face) doesn't finish in 2,400 s, and where the time goes isn't known
  ([EXP-103][exp103]).
- **head_back (`82981f2a`) resolves, but four of its blends report 1.48e-8 to 1.54e-8 m.** Their
  spines run to a T limit. Within a few tenths of a micron of it the exact spine itself can't be
  found to 1e-8 m, so whether these blends are within the bar isn't known. Fitting the nested
  spines much tighter than 1e-10 m would settle it ([EXP-103][exp103]). Getting this far needed
  tolerant vertices handled, offsets on the right side, B-splines carried on past their edge, and
  closed spines ([EXP-086][exp086]). This item used to say head_back was within 1e-8 m by the
  fitter's own check, with one edge at 1.12e-8 m on a dense check. The dense check is now in the
  fitter and that edge is 9.44e-9 m, but it also found a 1.13e-6 m hook on edge 844 that the old
  check reported as 8.9e-9 m. The hook is fixed (corrected 2026-11-22).
- **Two vertices far outside their tolerance.** `0739c559` edge 6075 has a vertex 1.57e-4 m off
  its curve (vertex tolerance 4.8e-5 m), and `f0b9a118` edge 152 has one 4.49e-4 m off (tolerance
  1e-6 m). Exact STEP refuses both parts. Whether the vertex, the curve or our evaluation of its
  surface is wrong isn't known ([EXP-103][exp103]).
- `3c4752f1`: two plane × blend edges where the blend touches the plane are 2.53e-8 m off, over
  the 1e-8 m bar ([EXP-103][exp103]).
- Variable-radius blends and chamfer blends. None of the corpus parts with a solid needs them, but
  the export stops if it meets one.
- Whether an OFFSET_SURF's side comes from its own sense or its basis's. In all 592 in the online
  sample the two agree, so a part where they differ would settle it ([EXP-086][exp086]).
- Vertices 0.1 to 1 mm off thread and degree-1 B-spline surfaces, inside the knot range, in 5 online
  parts (d799e9a3, 073482d3, 0d68d32d, db8a97e2, f0b9a118). Found in passing, not looked at yet.
- **The two lofts.** In C16, in both versions, the embedded body differs from the exported one in
  `nom_geom_state` and in several curve references. Which one SolidWorks treats as the part isn't
  known.
- **Off-surface display vertices.** 231 interior and 11 boundary vertices in the real parts are
  neither on their surface nor on a chord between on-surface points
  ([page 4](../format/4-mesh-and-body.md#how-close-the-mesh-sits-to-the-surface)). Everything else
  that's off the surface is explained, except 173 vertices in `2f121983` and 899 in `a4ecc6f5` that
  are on no chord of their own face ([EXP-105][exp105]).

## Partition streams

- Which saved state uses each [delta history](../format/3-parasolid-body.md#delta-histories)?
  The node lists replay, and the pointer tag now has a checked target-class table.
  The scope excludes unobserved target types. The excess words before change lists remain
  unexplained. No checked header word identifies which saved state a feature or view uses.
  [Pointer-tag checks](https://github.com/blussyya/sldprt-research-dump/blob/29166d43a0a4dca032dcab96deb9296f1f6bb837/knowledge/evidence/scripts/EXP2508/EXP2508.md).
- The ghost partition holds feature inputs (profile sketches, section planes, reference surfaces),
  never the solid ([page 3](../format/3-parasolid-body.md#the-other-partition-streams)). Still
  open: which feature each body belongs to, and what the single default vertex in most files
  stands for.
- The one-face PLANE bodies in `ResolvedFeatures`. Where the owner can be read (14 of 40
  sections), it is a face-attached `sgSketch` and the body is its support face
  ([page 3](../format/3-parasolid-body.md#resolvedfeatures-one-face-bodies)). Still open: the owner
  of the other 26, and which object types own the one-face sections that aren't sketch supports
  (one sits beside `moSingleFaceRef_w`).
- The [LocalBodies flag](../format/3-parasolid-body.md#localbodies-entries) now checks out
  on all sections, including the two multi-section entries. How does a feature distinguish
  separate sections of the same named import?
- Which configuration was active when independent flags, header copies, stamps and CMgr
  evidence do not agree. The [native membership checks](../format/3-parasolid-body.md#native-only-membership-controls)
  include same-face-count controls with different vertices. An equal display count or copied
  stamp does not establish configuration identity.
- A counted modern RF parameter lead stores an annotation-view ID. Forty-three Original slots
  and 30 independent Net slots match unique rows in the same-numbered ordinary Config-N table;
  16 Original IDs also occur in another configuration. Three Original nonempty slots have no
  matching row. The checked 172 bytes reduce the extracted outside ledger to 6,614,494 bytes.
  The remaining settings and actual feature ownership stay open. [View membership checks](https://github.com/blussyya/sldprt-research-dump/blob/415ff9d5bac50a4cbd90862de180c4e35faf387c/knowledge/evidence/scripts/EXP2509/EXP2509.md)
- Eighteen large RF gaps between named parameters contain checked display-shaped fields and
  History-backed releases. The 3,514 new bytes lower the extracted outside count to 6,610,980
  (3,683,372 in RF), distinct from already bounded fields with unknown meanings. Independent
  Net checks reproduce the whole bounded shape in 251 records. The Original short class tags
  and parameter ownership remain unknown. [Bounded fields](https://github.com/blussyya/sldprt-research-dump/blob/4604bee0825b1ef86d5616af7f0dd27fc5791a93/knowledge/evidence/scripts/EXP2512/EXP2512.md).
- Three between-font gap widths contain one six-byte counted Unicode string at a checked
  offset (56 Original and 708 Net). Its glyph has no independently checked font-setting role.
  The 336 additional framed bytes leave 6,610,644 extracted bytes outside, including
  780,198 ordinary Config-N bytes. [Counted string checks](https://github.com/blussyya/sldprt-research-dump/blob/4093209da88bf63f1346d37ce964012fcfa2eaa6/knowledge/evidence/scripts/EXP2513/EXP2513.md).
- Two named `moDimTolerance_c` records have 107-byte bodies and fixed distances to a checked
  parameter node. Thirty-one independent Net records in six save codes match that layout.
  The class and bounded body add 258 mapped RF bytes; their mode and variation meanings remain
  unknown. The extracted outside count at EXP-2517 was 6,610,386, of which 3,683,114 bytes are RF.
  [Tolerance record checks](https://github.com/blussyya/sldprt-research-dump/blob/c6b1c8d9611935b356297f71f314d8dd27ffbbd3/knowledge/evidence/scripts/EXP2517/EXP2517.md).
- Two triples of saved f64 values between the drafting name and exclusion list obey one exact
  arithmetic relation through the independently read inline unit angle in 145 Original and
  583 Net windows. Eleven other windows fail the relation. Two bounded empty CStrings match all
  739 windows. The new 8,152 Config-N bytes leave 6,602,234 extracted bytes outside, including
  772,046 ordinary Config-N bytes. The actual setting and its units remain unassigned.
  [Paired scalar checks](https://github.com/blussyya/sldprt-research-dump/blob/a432822a877567e69ca5a0482818bbeb01ba0838/knowledge/evidence/scripts/EXP2518/EXP2518.md).
- A separate scalar pair in the width-257 and width-261 drafting windows obeys the same
  relation in all 147 Original and 410 Net checks. Document XML unit enums do not explain the
  earlier triple failures across both sets. Another 2,352 bytes are mapped; the extracted outside
  count is 6,599,882, including 769,694 ordinary Config-N bytes. No geometry precision or unit policy
  is derived from the pair. [Separate pair checks](https://github.com/blussyya/sldprt-research-dump/blob/49f9dd83a2213521046115286fac2409dbac61a1/knowledge/evidence/scripts/EXP2519/EXP2519.md).
- Three counted empty Unicode strings occur at offsets +47, +53 and +59 after the journal-name
  end in 205 Definition tails of nine widths. Independent Net supplies 820 checks. The string
  roles and surrounding words remain unknown. The separate Definition rank leaves 94,571 bytes
  outside; the extracted outside count across all streams is 6,597,422.
  [Journal-tail checks](https://github.com/blussyya/sldprt-research-dump/blob/d912635fa519f60a473c50ac19a2de8e186f0ce6/knowledge/evidence/scripts/EXP2520/EXP2520.md).
- The CMgr prefix contains a release word corroborated by the first History entry in 175 Original
  and 877 Net files. A separate build-day word matches the same entry in 152 Original and 445
  Net cases. Six Net release words instead match other entries; the copied clock and the creation
  marker do not identify the pair in general. The 1,308 mapped bytes leave 504,743 CMgr bytes
  outside and 6,596,114 across all extracted streams. No active-source selection follows.
  [CMgr prefix checks](https://github.com/blussyya/sldprt-research-dump/blob/c95a3f791771b544489af61af176f277077a97e2/knowledge/evidence/scripts/EXP2521/EXP2521.md).
- Counted CMgr prefix strings add 1,396 bytes. Three width-199 prefixes hold a nonempty
  name whose full extent matches the unique Header2 log-name field in each file. All three
  have the same text, and Net provides no width-199 witness. The shorter checked layouts
  supply 1,303 independently checked empty-string occurrences in Net. String roles, feature
  ownership and active-source selection remain open. The extracted outside count is 6,594,718,
  including 503,347 CMgr bytes.
  [Prefix string checks](https://github.com/blussyya/sldprt-research-dump/blob/4f99d87b03705564cabafa14ed9b63356d5f09eb/knowledge/evidence/scripts/EXP2522/EXP2522.md).
- The nondefault four-f64 tuple after the Definition root transform has an exact second copy
  two bytes after the checked first transform in a named environment: 197 Original files,
  222 copies; 982 Net files, 1,038 copies. One fully scoped Net file has no copy. The tuple
  roles remain unknown; 221 Original environment copies were already bounded. The 197 target
  extents and one outside source extent account for 6,336 new bytes. Definition now has
  88,235 outside bytes and all extracted streams have 6,588,382. No native geometry or
  precision rule follows.
  [Environment tuple checks](https://github.com/blussyya/sldprt-research-dump/blob/41be2e4dbf009111d0c7d0db17607df643d33793/knowledge/evidence/scripts/EXP2523/EXP2523.md).
- Those same 222 Original and 1,038 Net environment copies have a common 39-byte exact
  extent, from the first transform end through five bytes after the second tuple. An extra byte
  matches only 174 occurrences; no complete gap matches. The extra 1,386 mapped bytes are copied
  framing with unresolved field roles. Definition has 86,849 bytes outside; the extracted total
  is 6,586,996. [Copy extent checks](https://github.com/blussyya/sldprt-research-dump/blob/c43aed11aaf1c89230edc3a5b1796435293a9bde/knowledge/evidence/scripts/EXP2524/EXP2524.md).
- The second counted Unicode string in Header2 starts two bytes after the file-definition
  string and ends three bytes before the independently checked pre-pair ModelStamps copy in
  126 of 155 Original gaps and 757 of 944 independently bounded Net streams. Its role and the
  other framing variants remain unknown. The checked Original extents map 3,540 bytes;
  Header2 has 60,434 bytes outside and the extracted total is 6,583,456.
  [Counted string bounds](https://github.com/blussyya/sldprt-research-dump/blob/94f8b0d5edc287226761743ac2c94ab01c2ba296/knowledge/evidence/scripts/EXP2525/EXP2525.md).
- The longer Header2 form fits the counted-string bounds of the external-document reader
  in 22 of the remaining 29 Original gaps and 184 of 187 independent Net gaps. The check maps
  1,504 more Original bytes but does not assign the strings' roles or the short lead's class.
  Header2 has 58,930 bytes outside; the extracted total is 6,581,952.
  [Long-form checks](https://github.com/blussyya/sldprt-research-dump/blob/018c35ab66bfea1420b4aceb0483c163096c1a74/knowledge/evidence/scripts/EXP2526/EXP2526.md).
- The Header2 gap between stamp copies has a release-dependent counted-string layout in
  all 195 checked Original rows and 940 of 944 Net rows. The nonempty final string equals
  the unique active CMgrHdr2 name in 119 of 121 Original and 77 of 78 Net cases; the three
  counterexamples prevent a selection rule. The proposal maps 4,370 Original bytes. Header2
  has 54,560 bytes outside; the extracted total is 6,577,582.
  [Stamp-gap string checks](https://github.com/blussyya/sldprt-research-dump/blob/e6c1cb43ad02f3c5dbdae846b31a23816104d586/knowledge/evidence/scripts/EXP2527/EXP2527.md).
- The u32 after a uniquely named Header2 stamp-gap configuration equals its numeric CMgrHdr2
  ID in all 120 Original and 77 Net cases, including one inactive Original configuration.
  A different u32 before the name has an exact XML modified, History or log Unix-second witness
  in 133 Original and 239 Net rows. Nonzero ID and clock shift controls have no matches;
  zero ID controls do. Neither field establishes source precedence or a particular writer
  event. The 1,012-byte proposal leaves Header2 with 53,548 bytes outside and the extracted
  total at 6,576,570.
  [ID and clock checks](https://github.com/blussyya/sldprt-research-dump/blob/34bc697ad3be33acaee5bf826cc505ba5ff63a04/knowledge/evidence/scripts/EXP2528/EXP2528.md).
- The u32 at byte 22 after the final Header2 ModelStamps word-0 copy matches an independently
  read Unix second in 122 of 194 Original tails and 377 of 954 Net tails with that word.
  It does not always match the latest log event. The 488-byte proposal assigns exact-witness
  words only. [Post-pair clock checks](https://github.com/blussyya/sldprt-research-dump/blob/0bdd52d6b561e1cb8633ebb08e370e1f04c0f752/knowledge/evidence/scripts/EXP2529/EXP2529.md).
- The whole remaining Header2 stream has a unique nonzero ModelStamps pair beyond the earlier
  500-byte limit in ten additional Original and 28 Net files. The earlier pre-pair copy is
  unique in ten and 27 respectively; the existing stamp-gap string reader passes eight and
  26. Four Original files lack a ModelStamps stream. The new fields cover 1,506 Original bytes;
  Header2 has 51,554 bytes outside and the extracted total is 6,574,576. The longer anchor
  search doesn't establish source selection. [Long-header checks](https://github.com/blussyya/sldprt-research-dump/blob/0bdd52d6b561e1cb8633ebb08e370e1f04c0f752/knowledge/evidence/scripts/EXP2530/EXP2530.md).
- All 59 remaining Original gaps immediately before a literal CMgr property-list class
  contain a checked counted owner label: 51 document labels and eight configuration labels.
  Net confirms 409 document and 120 configuration labels; one label names configuration 0
  after node 1, so that value is refused. The prefix sometimes matches the stored file basename
  or a literal external-document name, but not in every case. The 4,118-byte proposal leaves
  CMgr with 499,229 outside bytes and the extracted total at 6,570,458.
  [Property-list owner checks](https://github.com/blussyya/sldprt-research-dump/blob/38247d396915dc0b73a02d8ade44117c3c52e3f2/knowledge/evidence/scripts/EXP2531/EXP2531.md).
- Thirteen of 91 checked Original compact CMgr rosters and 24 of 265 Net rosters have a
  unique complete byte copy later in the same named configuration. Their second row words
  repeat but remain unexplained. The 21 matching Net parent-pair arrays are previously checked
  appendices. The Original proposal maps 652 bytes, leaving CMgr with 498,577 outside bytes
  and the extracted total at 6,569,806.
  [Roster copy checks](https://github.com/blussyya/sldprt-research-dump/blob/1436986137dfaedb95aa53f54e030afbcd7d8f2c/knowledge/evidence/scripts/EXP2532/EXP2532.md).
- The previously bounded Definition PWMaterialProperties_c declarations have four chained
  six-string groups in three Original records and 55 groups in 36 of 37 Net records.
  Two unjoined Net shapes are excluded. The counted strings and literal class declarations
  map 834 Original bytes, with string roles unresolved. Definition has 86,015 bytes outside;
  the extracted total is 6,568,972.
  [Material-property string bounds](https://github.com/blussyya/sldprt-research-dump/blob/b5262154ccce17aa46ecda0ff11dd41a8142c4b6/knowledge/evidence/scripts/EXP2533/EXP2533.md).
- The CusProps root declaration is reproducible across all 163 Original and 351 Net streams.
  The checked empty and container forms cover 163 and 350 archives respectively; one Net
  container has a nonzero fourth prefix word. Exact counted user-defined property-name
  copies match the same-file XML property and dictionary ID in 727 Original and 1,892 Net
  guarded occurrences. The preceding words don't establish ID or TypeID roles. The 33,328
  new Original bytes also include literal class declarations and bounded structural fields;
  property values remain undecoded. CusProps has 69,212 outside bytes and the extracted
  total is 6,535,644.
  [Property archive checks](https://github.com/blussyya/sldprt-research-dump/blob/3f100836f98bcdfdf079edc3a9432bc30e75d9c1/knowledge/evidence/scripts/EXP2534/EXP2534.md).
- The first literal CusProps advanced-property list has a count and complete zero-based
  name-slot ordinal sequence in 28 Original and 45 Net archives after the class and
  independently witnessed name guards. Two otherwise complete cases have extra name-shaped
  strings and are refused. The 482 Original ordinal words and 28 count fields map 1,984
  bytes. CusProps has 67,228 outside bytes and the extracted total is 6,533,660.
  [List count and ordinal checks](https://github.com/blussyya/sldprt-research-dump/blob/8424b51b61e390931691b359c1c8dcf7b82f9411/knowledge/evidence/scripts/EXP2535/EXP2535.md).
- Three counted Unicode string frames occupy 389 Original and 966 Net intervals between
  consecutive checked CusProps name-slot ordinals. The 18-byte and 43-byte bridges have
  separate short-tag and literal-class guards; their contents and string payloads remain
  uninterpreted. The proposed 1,167 Original frames account for 16,490 bytes. CusProps has
  50,738 outside bytes and the extracted total is 6,517,170.
  [Opaque string frame checks](https://github.com/blussyya/sldprt-research-dump/blob/05baacdcf5dcdafecbfda7d61a02511a43dd5c93/knowledge/evidence/scripts/EXP2536/EXP2536.md).
- The final checked CusProps list slot has two opaque counted strings and a 14- or 22-byte
  terminal envelope in 27 Original and 40 Net lists. The first 12 terminal bytes copy a
  checked earlier bridge; missing bridge witnesses and nonzero terminal extensions are
  refused. The 81 Original frame ranges account for 2,050 bytes, with contents and
  terminal-word roles unknown. CusProps has 48,688 outside bytes and the extracted total
  is 6,515,120.
  [Final list suffix checks](https://github.com/blussyya/sldprt-research-dump/blob/3ae9d475dc233d0cae80129ae3ba11cf1dd57127/knowledge/evidence/scripts/EXP2537/EXP2537.md).
- The checked CusProps root allocation assigns the advanced-property class slot 11.
  All 389 Original and 966 Net bridges use its short tag. When the first string-element
  class is declared immediately inside the first advanced-property object, slot 13
  also matches all 87 Original and 30 Net short tags. Other child allocations remain
  unresolved. The 476 Original tag words map 952 bytes; CusProps has 47,736 outside bytes
  and the extracted total is 6,514,168.
  [Local class allocation checks](https://github.com/blussyya/sldprt-research-dump/blob/df52379f16b2c7e00032c15f185e2bd939a8765d/knowledge/evidence/scripts/EXP2538/EXP2538.md).
- The numbered configuration XML name dictionaries corroborate 22 additional Original
  and 120 Net CusProps name occurrences. Combining those with the document dictionary
  yields complete name-slot censuses for all eight Original and 21 Net checked short
  lists, as well as 16 additional Original and 25 Net literal counts. The short-list
  class aliases follow the checked root allocation. None of the short lists has a
  zero-based word sequence, so those words remain unassigned. The Original proposal
  adds 360 bytes; CusProps has 47,376 outside bytes and the extracted total is 6,513,808.
  [Short-list and configuration name checks](https://github.com/blussyya/sldprt-research-dump/blob/2bab94216eb1f61a622947a36452a59fd713481a/knowledge/evidence/scripts/EXP2539/EXP2539.md).
- Applying that expanded list census extends the prior CusProps three-string framing
  to 133 Original and 172 Net intervals, plus nine and 14 terminal suffixes. Everything
  previously checked in both corpora reproduces. The additional scope has two
  independently allocated local class aliases and the 12-byte terminal form before a
  checked short-list header. The Original proposal maps 8,018 bytes, including opaque
  string frames, not their contents. CusProps has 39,358 outside bytes; the extracted
  total is 6,505,790.
  [Expanded list frame checks](https://github.com/blussyya/sldprt-research-dump/blob/a15c93da44735baf619450fe0776acf4cda4b95a/knowledge/evidence/scripts/EXP2540/EXP2540.md).
- The checked CusProps advanced-property lead has u16 zero with no preceding child,
  or u16 one before a directly framed string-element child, in 45 Original and 69 Net
  first slots. Another 113 Original and 105 Net bridges have the one-child form.
  Shifted word reads can match zero or the class schema; the exact class and name
  boundaries are needed. The 177 Original ranges add 1,058 bytes. CusProps has 38,300
  outside bytes and the extracted total is 6,504,732.
  [Child-presence checks](https://github.com/blussyya/sldprt-research-dump/blob/4b3bf0bd75d5dbd731a93e8b95c7dd7c492b4600/knowledge/evidence/scripts/EXP2541/EXP2541.md).
- Replaying the bounded zero-child CusProps form (20 Original and 97 Net intervals)
  identifies five Original and two Net delayed string-element class allocations.
  Local slots 14 and 15 predict all 39 Original and nine Net later aliases; slot 15
  has only Original witnesses. The new 158 Original ranges account for 1,020 bytes
  of opaque string framing, child-presence words and class tags. CusProps has 37,280
  outside bytes and the extracted total is 6,503,712.
  [Delayed class allocation checks](https://github.com/blussyya/sldprt-research-dump/blob/ee7dcff6ade7694c878b28a259eb2cf0a6e6cecc/knowledge/evidence/scripts/EXP2542/EXP2542.md).
- The checked CusProps bridge has an exact same-list terminal-prefix copy in 527
  Original and 1,078 Net intervals. A further 120 Net bridges have the pattern
  without the checked terminal source and receive no copy label. The post-name
  zero word is bounded before the checked string header. The Original proposal
  accounts for 8,636 framing bytes, with word roles unknown. CusProps has 28,644
  outside bytes; the extracted total is 6,495,076.
  [Bridge-prefix and zero-word checks](https://github.com/blussyya/sldprt-research-dump/blob/4a0df2acf0765ddf564d63539e5036a16090364d/knowledge/evidence/scripts/EXP2543/EXP2543.md).
- An alternate four-frame CusProps interval occurs in 68 Original and 212 Net
  checked name-slot intervals. Only the leading two opaque string frames, bounded
  zero word, advanced-property tag and independently witnessed bridge-prefix copy
  are assigned. The alternate child payload remains outside. The 339 Original
  ranges add 6,420 bytes, leaving CusProps with 22,224 outside bytes and the
  extracted total at 6,488,656.
  [Alternate interval leading-frame checks](https://github.com/blussyya/sldprt-research-dump/blob/8b383999f239b272ba7dabddb4865371630a99ab/knowledge/evidence/scripts/EXP2544/EXP2544.md).
- All 5,801 Original and 817 Net direct VisualStates key second words join the
  unique same-stream name-ID set. The first root-state word is always 1 in 836
  tables; fourteen lack that name ID, and each apparent match is repeated at the
  row count four bytes earlier. The name owner-candidate word also lacks a
  universal CMgrHdr2 join. Root and owner roles stay unknown; no atlas change.
  [Direct identifier checks](https://github.com/blussyya/sldprt-research-dump/blob/343cd1fe91853c30b5852ca9f5fb0376a7318e15/knowledge/evidence/scripts/EXP2545/EXP2545.md).
- The nested ThirdPtySTGStore allocation check closes all 49 Original and
  605 Net wrappers. The two Original inner streams are complete XML documents;
  six declaration, whitespace and closing-tag ranges account for 134 bytes.
  The 17 Net inner streams are not XML-prefix records. Application fields remain
  outside; ThirdPtySTGStore has 812 outside bytes and the extracted total is
  6,488,522.
  [Nested XML framing](https://github.com/blussyya/sldprt-research-dump/blob/0a11b979379e782eb96d153c8589c8ac9b4a1d15/knowledge/evidence/scripts/EXP2546/EXP2546.md).
- The 87 checked code-9000 CnfgObjs reference groups each contain an exact
  18-byte counted `CObject` CString at +36. The 990-stream Net check has one
  bare counted spelling and no following packet shape. The string role, lead
  and following word remain unknown. The 87 new Original ranges add 1,566
  bytes, leaving CnfgObjs with 21,815 outside bytes and the extracted total at
  6,486,956.
  [Reference-group string checks](https://github.com/blussyya/sldprt-research-dump/blob/3378f83110e0b69ff4d8c9b6e36f1da0b597349f/knowledge/evidence/scripts/EXP2547/EXP2547.md).
- All 87 CObject leads start at checked parameter-record ends. The two fixed
  zero bands before the counted string account for 3,045 bytes, with roles
  unknown. The later word equals the initial typed parameter count plus the
  variable lead byte in the four Original files, but no Net count witness exists.
  The single Net zero lead has a literal property-helper boundary and no verified
  preceding parameter boundary. The lead byte and word stay outside. CnfgObjs
  has 18,770 outside bytes; the extracted total is 6,483,911.
  [Bounded lead checks](https://github.com/blussyya/sldprt-research-dump/blob/294dd4b5c299f5eb703b25e11ac1db9e7bbdf0df/knowledge/evidence/scripts/EXP2548/EXP2548.md).
- The direct VisualStates archive replay closes 849 Original and 5,518 Net
  adjacent feature-component gaps. The short class, count and local object
  references identify property and state attributes. All 734 Original property
  and 734 state references (5,001 and 5,014 Net) point to earlier objects of
  the expected type; shifted and wrong-type controls fail. The 2,158 Original
  ranges add 6,386 bytes, including 1,840 state-word bytes with unknown roles.
  VisualStates has 267,332 outside bytes and the extracted total is 6,477,525.
  This proves archive references only; native ownership and selection remain
  unresolved.
  [Direct attribute replay](https://github.com/blussyya/sldprt-research-dump/blob/9a1eead73b90117a5df387951f329246a80bbbc0/knowledge/evidence/scripts/EXP2549/EXP2549.md).
- The same direct VisualStates replay closes the final property and state
  attribute references in 103 Original and 270 Net streams. Each reference
  addresses an earlier object of the expected type, followed by eight zero bytes
  at the exact logical stream end. Shortened, extended and shifted controls fail.
  The 309 Original ranges add 1,236 bytes; the terminal zero-word roles remain
  unknown. VisualStates has 266,096 outside bytes and the extracted total is
  6,476,289.
  [Terminal attribute checks](https://github.com/blussyya/sldprt-research-dump/blob/1233cb190ccaf9fa9d16fa57fa56cb00955bd77e/knowledge/evidence/scripts/EXP2550/EXP2550.md).
- Seven Original and 192 Net direct VisualStates continuations close the
  two earlier attribute-object references just before a verified following
  literal component declaration. The check stops at the declaration and does
  not assign its body. The 14 Original reference ranges add 28 bytes, leaving
  VisualStates with 266,068 outside bytes and the extracted total at 6,476,261.
  [Literal-boundary attribute checks](https://github.com/blussyya/sldprt-research-dump/blob/89fdbc70ec48f76ef4a2783ce1b319941d4bc530/knowledge/evidence/scripts/EXP2551/EXP2551.md).
- Seven Original and thirteen Net direct VisualStates continuations use an
  inline property-attribute class, count 1 and short visual-property class.
  The Original starts match independent body boundaries. A pair of counted
  strings and the fixed following marker also checks the Net prefix, without
  assigning body values or later allocations. The 21 Original header ranges
  add 56 bytes; VisualStates has 266,012 outside bytes and the extracted total
  is 6,476,205.
  [Inline property header checks](https://github.com/blussyya/sldprt-research-dump/blob/672d2101f96b95352f6a91e845c850665161f5f8/knowledge/evidence/scripts/EXP2552/EXP2552.md).
- Structural property-body and release-tail boundaries let the direct
  VisualStates archive replay continue across nine Original and eighteen Net
  inline property objects. Later references identify the newly allocated
  attribute in 21 Original and 23 Net cases. The 209 new Original header and
  attribute ranges account for 572 bytes, including 144 unknown state/terminal
  bytes. VisualStates has 265,440 outside bytes; the extracted total is
  6,475,633. The body values and native associations remain unassigned.
  [Resumed inline attribute checks](https://github.com/blussyya/sldprt-research-dump/blob/2aadec154610451803990d059b592b4dd27f8ca9/knowledge/evidence/scripts/EXP2553/EXP2553.md).
- All 88 Original CMgr creation-list suffixes of the checked late-release
  widths and one independent Net code-15000 suffix end with the same empty
  counted CString and fixed zero/FF byte blocks. Shifts fail the exact terminal
  boundary guard. The 287 Original ranges account for 1,932 bytes, leaving the
  word roles outside semantic assignment. CMgr has 496,645 outside bytes;
  the extracted total is 6,473,701.
  [Creation-list terminal framing](https://github.com/blussyya/sldprt-research-dump/blob/4d3c0af94db0b0418488433a0a5d069191d859f3/knowledge/evidence/scripts/EXP2554/EXP2554.md).
- The earlier bounded CMgr terminal suffixes match the release/width-specific
  zero-band shapes in 57 Original and 404 Net cases. The 137 Original ranges
  add 1,414 bytes, with the variable fields and zero-band roles still unknown.
  CMgr has 495,231 outside bytes and the extracted total is 6,472,287.
  [Earlier creation-list terminal checks](https://github.com/blussyya/sldprt-research-dump/blob/043403880c83aa70636714fff442cf8a759592a5/knowledge/evidence/scripts/EXP2555/EXP2555.md).
- The checked CMgr release/build-day pair has ten zero bytes between the
  u16 release and u32 day in 300 Original and 1,078 Net records. The first two
  extend the checked release read; the remaining eight have no assigned
  purpose. The 600 Original ranges add 3,000 bytes. CMgr has 492,231 outside
  bytes; the extracted total is 6,469,287.
  [Build-pair zero bands](https://github.com/blussyya/sldprt-research-dump/blob/89968f5b362530ae8e0339a5b1d618de291a759a/knowledge/evidence/scripts/EXP2556/EXP2556.md).
- A counted empty CString and four FF bytes before the copied CMgr header
  detail recur in 252 Original and 874 Net rows. The longer variant also
  contains one fixed u32 equal to one. The same-ID header strings and stamps
  are checked again. The 670 Original ranges add 2,680 bytes; 1,672 of them
  hold constant words with unknown roles. CMgr has 489,551 outside bytes,
  the combined extracted total is 6,466,607.
  [Pre-header framing](https://github.com/blussyya/sldprt-research-dump/blob/15f69051d4ca7f7b9aeec2eadef6d6514ad8998e/knowledge/evidence/scripts/EXP2557/EXP2557.md).
- Without an earlier CMgr clock-copy witness, the first named-node boundary
  and matching configuration header still locate a first-History release
  word in 29 Original and 56 Net files. The nearby build day agrees in 26
  and 49 cases. Independent counted History and CString checks add 436
  Original bytes, with earlier widths, unmatched days and refused headers
  unassigned. CMgr has 489,115 outside bytes; the extracted total is
  6,466,171.
  [Root build-word checks](https://github.com/blussyya/sldprt-research-dump/blob/0c79384a553bb19d53a594f32e739c7a5106adb2/knowledge/evidence/scripts/EXP2558/EXP2558.md).
- The literal CMgr root class declaration spans bytes [0,26) in all 216
  Original and 1,000 independent Net streams. Three Original roots also
  have a literal node-name class at [26,44); their already checked
  following strings are not counted again. The 219 Original ranges add
  5,670 bytes. The sixteen refused configuration-header joins remain
  unassigned; CMgr has 483,445 outside bytes and the extracted total is
  6,460,501.
  [Root class declaration checks](https://github.com/blussyya/sldprt-research-dump/blob/64e1bfef2e2c3ca4caf0a8e136f5303c1f709389/knowledge/evidence/scripts/EXP2559/EXP2559.md).
- Release-specific gaps after the first CMgr named configuration contain
  fixed zero bands and, in the 12-byte form, an empty CString. The same-ID
  header and literal class boundary check passes in 204 Original and 982
  Net records, without inspecting the next object's body. The 368 Original
  ranges add 1,516 bytes. The variable lead and refused cases remain
  outside; CMgr has 481,929 outside bytes and the extracted total is
  6,458,985.
  [Named-node tail framing](https://github.com/blussyya/sldprt-research-dump/blob/87c035e82372639d1a6d55764949dbb9367446da/knowledge/evidence/scripts/EXP2560/EXP2560.md).
- Forty-nine Original and 402 Net CMgr document property labels start
  20 bytes after the checked creation-list end. The bounded prefix includes
  twelve zero bytes and a final u32 one; the middle variable word does not
  match a general property-count or creation-count rule. The 147 Original
  ranges add 784 bytes of unknown-purpose fixed fields. CMgr has 481,145
  outside bytes and the extracted total is 6,458,201.
  [Document property prefix framing](https://github.com/blussyya/sldprt-research-dump/blob/13106777cc087a168a02ace8ae5258cfa3df621f/knowledge/evidence/scripts/EXP2561/EXP2561.md).
- Four two-byte zero bridges around the Definition journal CString triple
  recur in 205 Original and 939 Net tails, including 119 Net width-139
  forms. The 820 Original extents add 1,640 bytes of unknown-purpose
  structure without counting the strings again. Definition has 84,375
  outside bytes and the extracted total is 6,456,561.
  [Journal bridge framing](https://github.com/blussyya/sldprt-research-dump/blob/93dcfe3f20ffb7e8ed86928d8a15ac0eee552bfa/knowledge/evidence/scripts/EXP2562/EXP2562.md).
- The eight-byte gap between the independently checked Header2 stamp copies
  is zero in all 200 Original and 963 of 964 Net rows. One Net first word
  equals one, so the band is not unconditionally zero. The 200 Original
  ranges add 1,600 unknown-purpose bytes. Header2 has 49,954 outside bytes;
  the extracted total is 6,454,961.
  [Header2 stamp-pair gap](https://github.com/blussyya/sldprt-research-dump/blob/82604fbe327395890ccb714558a98ae10946ea23/knowledge/evidence/scripts/EXP2563/EXP2563.md).
- The simple Header2 nonempty CString is bounded by a high short lead and
  the fixed 02 00 00 trailer in 166 Original and 757 Net streams. The
  332 Original ranges add 830 bytes without labeling the previously
  checked string again. Neither the short lead's allocation nor the
  trailer's purpose is assigned. Header2 has 49,124 outside bytes;
  the extracted total is 6,454,131.
  [Simple counted-string framing](https://github.com/blussyya/sldprt-research-dump/blob/684b8cbc2ed1240b8dd588f3122abaaee85e6c53/knowledge/evidence/scripts/EXP2564/EXP2564.md).
- Local class and object allocation replay identifies the simple Header2
  counted-string lead as a reference to the earlier literal
  `moCStringHandle_c` in all 166 Original and 757 Net records. The
  108,267 earlier typed reference checks and every target comparison
  agree; shifted reads and wrong class indices do not. This refines
  332 already-bounded bytes, so the extracted outside total stays
  6,454,131. The string's application role and trailer remain unknown.
  [CString handle allocation proof](https://github.com/blussyya/sldprt-research-dump/blob/3d97b13e4a40f69a8e688899469060909ced817e/knowledge/evidence/scripts/EXP2565/EXP2565.md).
- The immediate Header2 CString-handle class resolves by the same local
  replay in 22 Original and 184 Net longer forms, with 36,264 earlier
  typed reference checks. The later short lead has identical bits but
  is separated by unparsed records, so its object allocation is not
  certified. Both leads and trailers add 220 Original bytes; Header2 has
  48,904 outside bytes and the extracted total is 6,453,911.
  [Longer CString-handle checks](https://github.com/blussyya/sldprt-research-dump/blob/e17eaeccd3d5465e1e7ef371a730c5517a132c10/knowledge/evidence/scripts/EXP2566/EXP2566.md).
- A distinct counted part path in the longer Header2 gap has the
  normalized basename of the later string in all 22 Original and 182
  of 184 Net forms. The path and the preceding copied short-tag bits
  place 2,964 new Original bytes. Another 568 existing bytes receive
  the scoped basename relationship, without an ownership or class
  allocation claim. Header2 has 45,940 outside bytes and the combined
  extracted total is 6,450,947.
  [Paired part-path and basename checks](https://github.com/blussyya/sldprt-research-dump/blob/23663358d231896c879b32bbdd9f9a2d17e6907f/knowledge/evidence/scripts/EXP2567/EXP2567.md).
- The path/name pair and immediately preceding external-class tag join the
  second external-shaped Header2 record to the separately checked stamp
  gap in 22 Original and 181 Net cases. One other Net record reads with
  a nonempty inline CString and fails the earlier empty-string guard.
  The 22 external-class tags add 44 bytes; 88 handle-tag bytes are refined
  as local class matches and 65 existing Original strings are linked
  without relabeling them. Header2 has 45,896 outside bytes; the extracted
  total is 6,450,903.
  [Second external-shaped record checks](https://github.com/blussyya/sldprt-research-dump/blob/c088e9cd73c1579d87d1d57b7cff6519e016c77c/knowledge/evidence/scripts/EXP2568/EXP2568.md).
- The simple Header2 external-shaped record and independently bounded
  stamp-gap strings agree in all 166 Original and 748 of 757 Net
  scopes. Six early-release and three nonempty-inline-string Net cases
  remain refused. Together with the longer-form links, 612 of the
  640 Original EXP-2527 strings have a verified association to the
  external-shaped framing. Existing labels and outside counts are
  unchanged.
  [Simple external-shaped record checks](https://github.com/blussyya/sldprt-research-dump/blob/408c559f0833bf201b56ba5675546c8ff377b45f/knowledge/evidence/scripts/EXP2569/EXP2569.md).
- All seven remaining Original longer Header2 shape refusals have trailer
  05 00 00; three Net variants have 03 00 01. Separate bounded readers
  recover their counted strings, local class-tag matches and second
  external-shaped stamp-gap layout, adding 1,710 Original bytes. The
  final 28 existing string links bring the checked EXP-2527 Original
  association to 640/640 ranges, without changing their labels.
  Header2 has 44,186 outside bytes and the extracted total is 6,449,193;
  numeric gaps and trailer roles remain unresolved.
  [Alternative trailer variants](https://github.com/blussyya/sldprt-research-dump/blob/b2c45f0358b408761a9e83195946ab29e5197d0b/knowledge/evidence/scripts/EXP2570/EXP2570.md).
- Fixed zero bands before and after the final counted string in the Header2
  stamp gap recur in 195 Original and 940 Net frames. The extended suffix
  adds another four zero bytes. The 628 Original ranges add 2,512
  unknown-purpose bytes without changing the mapped clock or name/ID
  fields. Header2 has 41,674 outside bytes; the combined extracted count
  is 6,446,681.
  [Stamp-gap zero bands](https://github.com/blussyya/sldprt-research-dump/blob/5e3f58b70c20a816cd9d0a2773b3962e84faf360/knowledge/evidence/scripts/EXP2571/EXP2571.md).
- The checked CusProps literal-list prefix has a two-byte lead word
  in 44 Original and 70 Net streams. A separate cut-list class terminates
  with a fully zero suffix in 112 Original and 48 Net streams. Excluding
  previously mapped suffixes, the two shapes add 518 Original bytes.
  The lead role and terminal zero purposes remain unknown. CusProps
  has 21,706 outside bytes and the extracted total is 6,446,163.
  [Literal-list and terminal framing](https://github.com/blussyya/sldprt-research-dump/blob/5f4480abadc224d9cebc4f5457376defa2781580/knowledge/evidence/scripts/EXP2572/EXP2572.md).
- The two nested ThirdPtySTGStore XML documents have verified tag
  syntax at 12 element starts and 32 attribute leads, adding 444 Original
  bytes. Exact payload and chunk identities agree with EXP-2546. The 368
  remaining bytes are not assigned by this grammar check; Net has no
  matching XML document. The extracted outside total is 6,445,719.
  [Nested XML tag syntax](https://github.com/blussyya/sldprt-research-dump/blob/e3663287e777b7b1417c600fb479725cdd5ea647/knowledge/evidence/scripts/EXP2573/EXP2573.md).
- The bounded late CMgr creation-list terminator has three zero bands
  before its empty CString in 88 Original and one Net scope. A further
  middle zero band passes 84 Original and the Net scope; four Original
  middle bands stay outside. The 348 ranges add 4,634 bytes with no
  assigned word roles. CMgr has 476,511 outside bytes and the combined
  extracted total is 6,441,085.
  [Late terminal zero bands](https://github.com/blussyya/sldprt-research-dump/blob/c17745d6df9602817930fb04b19b192ca743ba29/knowledge/evidence/scripts/EXP2574/EXP2574.md).
- The three oldest standalone Header streams (save codes 629, 1500 and
  1950) have complete counted string-array and log-list prefixes,
  including the old CStringArray class name in two cases. All 42 log
  rows and 66 stamps are readable, with 22 exact History seconds
  matches. The common grammar also reads 998 modern Net Header2
  prefixes; 992 reproduce the existing reader's log end. No independent
  legacy Header occurs in Net. The 3,398 Original bytes leave 565
  outside in this namespace; the extracted total is 6,437,687.
  [Standalone legacy Header logs](https://github.com/blussyya/sldprt-research-dump/blob/cf76dbfb73c17424bd8a57a74df53777a120642f/knowledge/evidence/scripts/EXP2575/EXP2575.md).
- The legacy Header suffixes at save codes 629 and 1950 contain the
  literal external-object and file-definition classes, followed by two
  bounded counted Unicode strings. The code-1500 suffix lacks the
  guarded pair. Five literal classes, four opaque strings and two
  following zero words add 319 bytes, without assigning the bridge
  or string roles. The standalone Header outside count is 246 bytes;
  the extracted total is 6,437,368.
  [Legacy Header external-class frames](https://github.com/blussyya/sldprt-research-dump/blob/ae0fbaec722775c702af633ada0fb1e8768cd56a/knowledge/evidence/scripts/EXP2576/EXP2576.md).
- All eight Original and 20 Net Printing streams have the literal
  root class and a bounded first counted string. Seven Original and
  three Net longer forms also have the literal header/footer class and
  two four-string groups, with an exact fourth-string copy in every
  case. The new ranges cover 1,404 Original bytes; the remaining
  1,402 Printing bytes and application settings are unassigned.
  The combined extracted outside count is 6,435,964.
  [Printing metadata framing](https://github.com/blussyya/sldprt-research-dump/blob/f3080efc1a12d354ebf0f4254f1a987135d50463/knowledge/evidence/scripts/EXP2577/EXP2577.md).
- Five Original and two Net longer Printing frames contain identical
  opaque payloads after both fourth CStrings. Two Original and one Net
  further frame have identical prefixes with differing final four-byte
  blocks. The two-byte word before the second group repeats, but no
  class allocation or application field is assigned. Source and exact
  copy spans add 998 Original bytes. Printing has 404 outside bytes
  and the combined extracted total is 6,434,966.
  [Opaque Printing group copies](https://github.com/blussyya/sldprt-research-dump/blob/029ba656329d974a06af65376767487c237439fc/knowledge/evidence/scripts/EXP2578/EXP2578.md).
- All 124 Original and 25 independent Net OLE_Item_Data streams
  consist of exactly four zero bytes. The complete Original extents
  add 496 bytes and leave zero outside in this specific metadata
  namespace. The word role remains unknown, and no conclusion about
  embedded objects follows. The extracted outside count is 6,434,470.
  [Whole OLE_Item_Data zero words](https://github.com/blussyya/sldprt-research-dump/blob/1df73e71b66a054ff5ae3a422557d74fae054cc9/knowledge/evidence/scripts/EXP2579/EXP2579.md).
- The numbered ModelHeader short external CStringHandle layout is
  verified in 129 Original and 268 Net scopes by archive-local class
  allocation (47,220 earlier typed references). Forty Original string
  labels already exist; the remaining ranges and the short words add
  3,363 bytes. No active header or native body selection is performed.
  The numbered ModelHeader outside count is 49,898; the extracted
  total is 6,431,107.
  [Numbered ModelHeader CStringHandle frames](https://github.com/blussyya/sldprt-research-dump/blob/981a19c900e70d27e13140785ed14f6464f7cd44/knowledge/evidence/scripts/EXP2580/EXP2580.md).
- The remaining 20 Original long pre-boundary numbered ModelHeader
  forms have bounded external-class and string framing; 13 use the
  ordinary trailer, seven the alternate forms. Net supplies 71
  ordinary forms. The local class and paired string checks now cover
  all 149 Original and 339 Net pinned simple/long scopes, without
  assigning intervening fields or selecting an active header.
  The 4,448 new bytes reduce numbered ModelHeader outside to
  45,450 and the extracted total to 6,426,659.
  [Longer ModelHeader metadata frames](https://github.com/blussyya/sldprt-research-dump/blob/ffc81b97a489169088764cd7ccfbf68a8eebace4/knowledge/evidence/scripts/EXP2581/EXP2581.md).
- Direct external-object reads corroborate the counted strings between
  the pinned numbered ModelHeader metadata fences in all 149 Original
  and 337 of 339 Net cases. Two Net simple forms have different inline
  strings and a shifted final string start; both remain outside.
  The 574 new Original string ranges add 3,846 bytes, with no current
  ModelStamps read or active configuration selection. Numbered
  ModelHeader has 41,604 outside bytes, and the extracted total
  is 6,422,813.
  [Numbered ModelHeader gap strings](https://github.com/blussyya/sldprt-research-dump/blob/5a2a7817d08a21ecc396d1aa70f10f8ef536c2ce/knowledge/evidence/scripts/EXP2582/EXP2582.md).
- Fixed zero bands beside the final counted string recur in all
  149 Original and 337 Net numbered ModelHeader gaps. The adjacent
  eight-byte fenced gap is zero in 149 Original and 336 Net scopes;
  one Net exception remains outside. The 637 new ranges account
  for 3,144 bytes with unknown purposes, not a selection or geometry
  rule. Numbered ModelHeader has 38,460 outside bytes and the
  extracted total is 6,419,669.
  [Numbered ModelHeader zero bands](https://github.com/blussyya/sldprt-research-dump/blob/f2334d64b2ffdf423cd953630207cebb9e2f4654/knowledge/evidence/scripts/EXP2583/EXP2583.md).
- The first external-document-shaped record after the numbered
  ModelHeader log end is independently framed in 15 of 21 Original
  and 14 of 15 Net windows without a pinned stamp-pair witness.
  The local class tag and counted strings account for 1,157 Original
  bytes; the trailer and string roles remain unknown. Seven reader
  refusals remain outside. Numbered ModelHeader has 37,303 outside
  bytes and the extracted total is 6,418,512. No selection or
  geometry rule follows from these fields.
  [First ModelHeader metadata records](https://github.com/blussyya/sldprt-research-dump/blob/f19e269d6206e0c2f749b917a855a52dbbbace44/knowledge/evidence/scripts/EXP2584/EXP2584.md).
- Two of the six Original first-record refusals and the independent
  Net refusal have the alternate ModelHeader string frame followed by
  a separately parsed external class and path/basename pair. The 34
  Original ranges account for 1,080 bytes; the four remaining unpaired
  windows stay outside. This does not identify the intervening fields
  or establish configuration selection. Numbered ModelHeader has
  36,223 outside bytes and the extracted total is 6,417,432.
  [Alternate ModelHeader metadata frames](https://github.com/blussyya/sldprt-research-dump/blob/cf8dbfcc9df997b67fbaf32c07d76ec9dba183c9/knowledge/evidence/scripts/EXP2585/EXP2585.md).
- Nine of fifteen Original and thirteen of fourteen Net directly
  parsed first ModelHeader records also have a unique following
  external class and path/basename pair. The 90 additional Original
  ranges account for 2,647 bytes. Six Original and one Net scope
  lack a unique pair. The record's intervening fields remain
  unknown, and no selection or geometry rule is implied. Numbered
  ModelHeader has 33,576 outside bytes and the extracted total
  is 6,414,785.
  [Following ModelHeader metadata pairs](https://github.com/blussyya/sldprt-research-dump/blob/db0d34a958e070a7c5e0310f24dddcc3e4ab6996/knowledge/evidence/scripts/EXP2586/EXP2586.md).
- The four-byte guarded word between each checked CusProps ordinal
  and name occurs in all 482 Original and 1,232 Net slots from the
  complete literal list proof. Shifted ordinal/word pairs give zero
  matches. The word's application role remains unknown; the earlier
  XML TypeID comparison gives no matches. The 1,928 Original bytes
  reduce CusProps outside to 19,778 and the combined extracted total
  to 6,412,857.
  [CusProps guarded name leads](https://github.com/blussyya/sldprt-research-dump/blob/9446f7e021f1d5b0e695643b50d6000f8ce90056/knowledge/evidence/scripts/EXP2587/EXP2587.md).
- Two fixed zero bands lie between the checked CMgr prefix CString
  and earlier FILETIME copy in all 178 Original and 883 Net prefixes.
  Their 356 Original ranges account for 4,094 bytes; the zero-byte
  roles and intervening fields remain unknown. CMgr outside falls
  to 472,417 bytes and the combined extracted total to 6,408,763.
  [CMgr prefix zero bands](https://github.com/blussyya/sldprt-research-dump/blob/3dc30dec1bd237bad7b2a92709e91baed7d4a823/knowledge/evidence/scripts/EXP2588/EXP2588.md).
- The 147-byte CMgr prefix has two zero bands between its first
  counted empty CString and History-corroborated release. All
  141 Original and 418 of 420 Net scopes pass; two Net release
  mismatches remain outside. The 4,230 Original bytes reduce
  CMgr outside to 468,187 and the combined extracted total to
  6,404,533. The separator byte and zero-band roles are unknown.
  [CMgr first-prefix zero bands](https://github.com/blussyya/sldprt-research-dump/blob/ff7c2a03b019b228d02f4b36921dd64dc42c74cf/knowledge/evidence/scripts/EXP2589/EXP2589.md).
- The remaining complete CusProps lists contain another 226
  Original and 422 Net guarded name lead words. This includes
  non-zero-based lists, so the preceding saved words are used
  only as controls, without assigning ordinal meaning. The 904
  Original bytes reduce CusProps outside to 18,874 and the combined
  extracted total to 6,403,629. The guard's numeric role remains
  unknown.
  [Remaining CusProps name leads](https://github.com/blussyya/sldprt-research-dump/blob/2e116512a0ef4e458ca60effae34919c2f293238/knowledge/evidence/scripts/EXP2590/EXP2590.md).
- Five of nine Original and one of 28 Net Header2 windows outside
  the earlier pair scopes have a checked first external metadata
  record. Three positives equal a separately parsed same-file
  numbered ModelHeader in length, complete stream digest and
  checked extents. There is no selected same-file Net counterpart.
  The 299 Original bytes reduce Header2 outside to 41,375 and
  the extracted total to 6,403,330. No active selection follows
  from the duplicate metadata witness.
  [First Header2 metadata records](https://github.com/blussyya/sldprt-research-dump/blob/99c65f40721173676a08eb72f2e64f9ccb6c2f4b/knowledge/evidence/scripts/EXP2591/EXP2591.md).
- Complete Header2 and one numbered ModelHeader stream are
  byte-identical in 125 of 166 Original and 333 of 351 independent
  Net files with both types. No file in this scope has two equal
  numbered streams. Exact copies of already checked metadata
  strings, tags and trailers add 60 ranges (2,031 bytes) in eight
  Original files. Header2 has 39,436 outside bytes, ModelHeader
  33,484 and the extracted total 6,401,299. No active selection,
  copy direction or native-geometry rule follows from this equality.
  [Equal header metadata streams](https://github.com/blussyya/sldprt-research-dump/blob/da4d25e53a8226d737ef985c1b048e4673a6e011/knowledge/evidence/scripts/EXP2592/EXP2592.md).
- Of the nonidentical header pairs, 43 of 45 Original and 19 of 21
  Net have an exact common prefix of at least 256 bytes. Only five
  previously outside Original metadata bytes qualify for copying
  within these prefixes. A further 44 bytes of already checked
  empty-string and zero-band framing transfer across complete equal
  pairs. Header2 has 39,431 outside bytes, ModelHeader 33,440 and the
  extracted total 6,401,250. No fields after the first differing
  byte are assigned by the prefix rule.
  [Partial header copy bounds](https://github.com/blussyya/sldprt-research-dump/blob/797badf9a6c6d81a689664d7ea11065bb77a821c/knowledge/evidence/scripts/EXP2593/EXP2593.md).
- The exact complete header equality proof also transfers
  131 previously corroborated Unix-second fields to equal numbered
  ModelHeader streams in 96 Original files (242 fields in 191
  independent Net files). Only earlier History, Header2 log or
  core XML time witnesses qualify. The 524 Original bytes reduce
  ModelHeader outside to 32,916 and the extracted total to
  6,400,726. The writer event and configuration selection remain
  unknown.
  [Corroborated time copies](https://github.com/blussyya/sldprt-research-dump/blob/273e0d56b7fab70d5a9571d8e5dd1329c3d1f82e/knowledge/evidence/scripts/EXP2594/EXP2594.md).
- Six zero bands precede the checked Definition journal CString
  triple in all 205 Original and 939 Net forms. None of the
  8,610 Original or 39,438 Net candidate four-byte prefix reads
  matches an available History release, build day or time second.
  The 6,970 new Original bytes have unknown purposes. Definition
  has 77,405 outside bytes and the extracted total is 6,393,756.
  [Definition journal prefix zero bands](https://github.com/blussyya/sldprt-research-dump/blob/402966c874c7ab880c028ca89b7a78fe3d7da6ef/knowledge/evidence/scripts/EXP2595/EXP2595.md).
- Ten of eighteen repeated Original zero runs in the final
  32 bytes of the checked Definition journal tails also pass
  every Net width-matched comparison. Six original candidate
  runs have independent counterexamples; two have no matching
  Net width. Assign only the ten complete runs (2,914 Original
  bytes), with their purposes unknown. Definition has 74,491
  outside bytes and the extracted total is 6,390,842.
  [Definition terminal zero runs](https://github.com/blussyya/sldprt-research-dump/blob/068b8d2e83fa2439728d315e0a9fa8d9e843b145/knowledge/evidence/scripts/EXP2596/EXP2596.md).
- Four Original-derived zero runs after a corroborated Header2
  tail time hold in every corresponding Net width. Seven candidates
  have counterexamples and three have no width counterpart. The
  accepted runs add 162 Header2 and 100 equal numbered ModelHeader
  bytes, only where the same timestamp field is already corroborated.
  Header2 outside falls to 39,269, ModelHeader to 32,816 and the
  extracted total to 6,390,580. The zero-band purposes remain unknown.
  [Post-time metadata zero runs](https://github.com/blussyya/sldprt-research-dump/blob/481303d600c0439b9b45cddbe5c56689996679e8/knowledge/evidence/scripts/EXP2597/EXP2597.md).
- All 749 Original and 2,012 Net independently witnessed CusProps
  counted names retain their four-byte guarded lead and four-byte
  zero trailer. The remaining 41 lead words and 103 zero trailers
  add 576 Original bytes without interpreting the word roles or
  property values. CusProps has 18,298 outside bytes and the extracted
  total is 6,390,004.
  [CusProps complete guarded name framing](https://github.com/blussyya/sldprt-research-dump/blob/8b875a307afb242bdaa720ce108023cec44e043a/knowledge/evidence/scripts/EXP2598/EXP2598.md).
- Eight Original and 86 independent Net bounded CMgr records contain
  an exact path and basename CString pair from previously checked
  same-file Header2 or numbered ModelHeader records. No pair matches
  the tested earlier literal CMgr records. The 1,772 Original bytes
  reduce CMgr outside to 466,415 and the extracted total to 6,388,232.
  The third string, short class role and document ownership remain unknown.
  [CMgr paired header strings](https://github.com/blussyya/sldprt-research-dump/blob/ee74aba3fc4e931c3f9ce15d894e7011cde4719b/knowledge/evidence/scripts/EXP2599/EXP2599.md).
- All 57 remaining Original checked name-gap windows and 1,927
  independent Net consecutive-name intervals begin with two complete
  counted Unicode frames. The 1,380 new Original bytes reduce CusProps
  outside to 16,918 and the extracted total to 6,386,852. An alternate
  four-frame shape matches neither the tested earlier string-element
  class tags (0/4 Original, 0/5 Net) nor the checked same-list terminal
  at its final twelve bytes (0/67 and 0/174). Those fields and all
  property string meanings remain unassigned.
  [Remaining guarded name gaps](https://github.com/blussyya/sldprt-research-dump/blob/6b61945e0de113d31635096be9f10982e5e88489/knowledge/evidence/scripts/EXP2600/EXP2600.md).
- The modern container's local +10 and central +12 words are exact
  copies in 7,895 Original and 28,901 independent Net records. Identity,
  per-byte nibble rotation, byte reversal, half-word swap and first-file-word
  XOR yield no exact saved History or checked Header2 log timestamp match.
  The word remains unknown; the already accounted physical ranges and
  the 6,386,852 extracted outside bytes are unchanged.
  [Container date-position word](https://github.com/blussyya/sldprt-research-dump/blob/10ad4c487ec7d458919ae8fc11361908f9b03fb7/knowledge/evidence/scripts/EXP2601/EXP2601.md).
- The modern container first-word/signature relation holds across 178
  Original and 661 independent Net files: all 345 same-key pairs share
  all three signatures, while 351,196 different-key pairs share no
  corresponding signature. There are 573 distinct keys and triplets.
  All 36,796 local and central records retain the earlier fixed tuples.
  The signature generation mechanism and full key space remain unknown;
  no logical stream was decompressed and the extracted ledger is unchanged.
  [Container signature census](https://github.com/blussyya/sldprt-research-dump/blob/27423b3eb3593bf1f8bcc54f5a1a00c8ddda175d/knowledge/evidence/scripts/EXP2602/EXP2602.md).
- All 17,024 nonempty legacy OLE directory entries across 39 Original
  and 339 Net files are reached exactly once from the root. Despite
  complete reachability, 23 Original and 744 Net sibling trees have
  unequal black heights. The Original physical directory sector bounds
  agree exactly with EXP-186. Storage time words have plausible dates,
  but no exact integral-second History match; one Net storage reverses
  their usual order. This is directory metadata, not model ownership,
  and the extracted ledger is unchanged.
  [OLE directory links and times](https://github.com/blussyya/sldprt-research-dump/blob/842a548fb7aef83969b8ea0dbf55c0983e59fd00/knowledge/evidence/scripts/EXP2603/EXP2603.md).
- A metadata-only allocation walk accounts for all 120,919,040 physical
  bytes in 39 Original and 339 independent Net OLE parts with no gaps or
  overlap. Each Original merged physical class-range digest matches
  EXP-186. No logical payload was extracted; allocation extents do not
  decode their contents. The 6,386,852 extracted outside bytes are unchanged.
  [OLE physical allocation census](https://github.com/blussyya/sldprt-research-dump/blob/c006d1f3dbf6bf583b315f0e16e539b43b888d6c/knowledge/evidence/scripts/EXP2604/EXP2604.md).
- The physical container census accounts for all 268,112,173 bytes in
  1,217 distinct Original and independent Net part fixtures, with zero
  physical allocation gaps or overlaps. All 217 Original physical maps
  agree with EXP-186 and the 1,000 Net identities and lengths reproduce
  the exact fixture manifest. Ten independent code-8000 modern files
  are completely filler-free; the other 829 modern files fit the checked
  filler bounds. This is physical allocation, not semantic decoding.
  The extracted outside count remains 6,386,852 bytes.
  [Complete physical allocation census](https://github.com/blussyya/sldprt-research-dump/blob/7f6748f9e852cecadb0a0fefb49b1fa9dc2daf35/knowledge/evidence/scripts/EXP2605/EXP2605.md).
- Twelve remaining Original literal CMgr external-document class pairs
  contain an empty first counted Unicode string and a nonempty second.
  The independent Net check finds 95 such empty-first forms among 971
  bounded pairs. Neither the empty-first shape nor the literal class
  establishes a path/basename or owner. A separate 99-candidate short
  document scan adds zero exact header or earlier literal pair matches.
  The 742 Original metadata bytes reduce CMgr outside to 465,673 and
  the extracted total to 6,386,110.
  [Literal document string bounds](https://github.com/blussyya/sldprt-research-dump/blob/8efb91312b22bed1244639dcf043c5d670fcbe22/knowledge/evidence/scripts/EXP2606/EXP2606.md).
- Eleven of twelve Original and 36 of 79 independently witnessed Net
  empty-first CMgr second strings exactly repeat the same-file checked
  Header2 CString-handle string. All Original positives use code 4700;
  the code-9000 row differs. Other-file source matches occur in four
  Original and 30 Net positives, so the 176-byte Original copy witness
  does not establish document identity or ownership. The existing
  CString extents and 6,386,110 extracted outside bytes are unchanged.
  [Empty-first copied metadata](https://github.com/blussyya/sldprt-research-dump/blob/4dc2bfdc867293bb204da15c34518034dece025b/knowledge/evidence/scripts/EXP2607/EXP2607.md).
- The final counted string of eleven Original and 78 independent Net
  empty-first literal CMgr document records exactly matches both the
  preceding named CMgr node and its same-ID CMgrHdr2 name. Twelve Net
  mismatches instead match a sibling name; the code-9000 Original row
  also fails the same-name copy. No active flag or current stamp is used,
  and ownership or selection is not established. The 198 new Original
  bytes reduce CMgr outside to 465,475 and extracted outside to 6,385,912.
  [Final named metadata copies](https://github.com/blussyya/sldprt-research-dump/blob/8a3085d499aafbfaafcdfb7ed949ac37759affbf/knowledge/evidence/scripts/EXP2608/EXP2608.md).
- All eleven Original and 31 independent Net empty-first literal CMgr
  records with both document-string and final-name copy witnesses also
  copy the immediately following three-byte Header2 trailer. The source
  first CString is empty, but the two archives' short-handle tag bits
  differ in every tested pair. The 33 new Original bytes reduce CMgr
  outside to 465,442 and extracted outside to 6,385,879. Trailer roles
  and model ownership or selection remain unknown.
  [Copied document metadata trailer](https://github.com/blussyya/sldprt-research-dump/blob/d8320ac8c7f3f44e842db3d7e646bf494524c88a/knowledge/evidence/scripts/EXP2609/EXP2609.md).
- The paired clock-tail CString fences contain no nonempty short-count Unicode CString in 57 Original windows. Across 69 Net windows, 51 complete copies (580 bytes) match the preceding named CMgr node and its matching numeric CMgrHdr2 name, with no sibling-name or shifted matches. No exact History integer-second match occurs under the checked four-byte word or high-word-first FILETIME-floor encodings. The string placements do not determine owner or active selection; the Original extracted ledger is unchanged at 6,385,879 bytes outside. ([EXP-2610](https://github.com/blussyya/sldprt-research-dump/blob/2345aa936fce20293615854d8dec2ac43ff69f0e/knowledge/evidence/scripts/EXP2610/EXP2610.md))
- Four maximal zero runs in the checked CMgr root prefix account for 2,545 further Original bytes. The first pair is confirmed in 141 Original and 418 Net prefixes (two Net release mismatches refused); the second in 178 and 883. Shifted pairs never match, though a separate two-byte run adjoining the empty string matches an individual shift. CMgr outside is 462,897 bytes and the extracted total is 6,383,334. The purposes of the runs and intervening bytes remain unknown. ([EXP-2611](https://github.com/blussyya/sldprt-research-dump/blob/176c4782012aed5792caff0fdb5efa73e7e10356/knowledge/evidence/scripts/EXP2611/EXP2611.md))
- The bounded CMgr ranges following the checked build-day field yield no additional same-file History release/day pair in 45,324 Original and 599,320 Net candidate reads across four layouts. The Original gap width is 638 bytes in 18 windows; the 108 independent Net windows have other widths. Another 970 Net rows have no next named-node fence and are not searched. No new extracted interval is assigned. ([EXP-2612](https://github.com/blussyya/sldprt-research-dump/blob/dab48109b6b2eee3ce53cc381caeccabdafc2782/knowledge/evidence/scripts/EXP2612/EXP2612.md))
- In 127 Original and 390 Net Header2 tails after a corroborated time, none of 14,353 and 36,140 in-bounds reads matches another parsed log or History second, or starts a bounded counted Unicode CString. The negative is restricted to these encodings and the checked tail scopes. ([EXP-2613](https://github.com/blussyya/sldprt-research-dump/blob/fd5958f61a2d47d03cdde418d0003aaea5c27e5f/knowledge/evidence/scripts/EXP2613/EXP2613.md))
- Complete same-file Header2/numbered ModelHeader equality establishes 22 Original and 16 Net source external-record bridges with exact peer copies. The bridges are 17 or 18 bytes between independently checked CStrings; no shifted equal-peer copy occurs. Six Original intervals partly intersect existing labels and are left unchanged. The 32 wholly outside intervals add 284 Header2 and 284 numbered ModelHeader bytes as opaque copies, not interpreted fields. The extracted outside count is 6,382,766. ([EXP-2614](https://github.com/blussyya/sldprt-research-dump/blob/099eef212cce7659dde49455dfb2c72fd6dfeac2/knowledge/evidence/scripts/EXP2614/EXP2614.md))
- Of 48 Original and 45 Net checked external-record bridges, the u32 at relative +2 matches a typed earlier log, History or core XML time in three and two spans respectively, with no shifted match. Two Original XML-modified matches were already mapped; the new save-code-18000 numbered ModelHeader word is corroborated by its earlier log. The four-byte field adds no event or configuration-selection rule. The extracted outside count is 6,382,762. ([EXP-2615](https://github.com/blussyya/sldprt-research-dump/blob/b16f821f3847d32eccf6473d4d2e3427baba50dc/knowledge/evidence/scripts/EXP2615/EXP2615.md))
- The last 368 outside Original ThirdPtySTGStore bytes are exact XML lexical extents: 334 opaque attribute-value bytes and 34 intertag whitespace bytes. Two independent parsers and the nested chunk proof close both 473-byte XML payloads; all 49 Original wrappers are now structurally accounted for. The 605 Net wrappers have 17 inner payloads (170 bytes) without the XML prefix, so no XML or application-value semantics are transferred. Original ThirdPtySTGStore outside is zero; the extracted total is 6,382,394. ([EXP-2616](https://github.com/blussyya/sldprt-research-dump/blob/3b882e1b9e285bbfb7a9a27b799d9d14d3fb1984/knowledge/evidence/scripts/EXP2616/EXP2616.md))
- The 17 non-XML Net nested payloads are each ten bytes and share one nested stream-name digest. All eight suffix bytes are invariant; ten distinct two-byte prefixes account for the ten complete payload digests. The two zero intervals and exact container chunks reproduce, but no tested complete CString, length field or same-file History word matches. Their application meaning remains unknown; the Original ledger is unchanged. ([EXP-2617](https://github.com/blussyya/sldprt-research-dump/blob/95b4ff605c78798b0a2ebb14d6e2ad1ae19b85c1/knowledge/evidence/scripts/EXP2617/EXP2617.md))
- The first word after each of the three old standalone Header logs matches a separately parsed log second. A fourth old suffix word also matches, and the code-629 literal external-list count is one. Among 992 independently parsed modern Header2 logs, 881 first post-log words match a log/History second; the other 111 remain unassigned. All 218 modern list forms have checked counts 1–3. No independent standalone legacy Header occurs in Net. Five Original fields add 18 bytes, leaving 228 legacy Header bytes and 6,382,376 combined extracted bytes outside. ([EXP-2618](https://github.com/blussyya/sldprt-research-dump/blob/a3100556aa47e2576c08354f56d1821f388f1341/knowledge/evidence/scripts/EXP2618/EXP2618.md))
- The first u32 of the already bounded eight-byte post-log field gains a direct History/log/core-XML time witness in 202/214 Original Header2, 161/170 Original numbered ModelHeader, 881/992 Net Header2 and 312/354 Net numbered ModelHeader streams. All shifted comparisons fail. The second nonzero word has no matching tested release, day or time source. The independent semantic-refinement file covers 363 Original words (1,452 already structurally assigned bytes), leaving the 21 Original misses unknown and the extracted outside count unchanged. No specific writer event is identified. ([EXP-2619](https://github.com/blussyya/sldprt-research-dump/blob/17870dbfc8f35481a016d35ba8d401b042eb7de4/knowledge/evidence/scripts/EXP2619/EXP2619.md))
- The second post-log word is nonzero with zero upper sixteen bits in all 384 Original and 1,346 Net eligible headers. Every one of 170 Original and 352 Net same-file ordinary/numbered header comparisons has the exact word copy, including 45 and 19 pairs with different complete header digests. The shifted searches and the parsed History row-field tests supply no shared source; three Net ordinary words have an incidental same-offset suffix match. The relationship is recorded separately; its application role and the extracted outside count are unchanged. ([EXP-2620](https://github.com/blussyya/sldprt-research-dump/blob/d3887d68ba19fbc26c19b89951de058d608e614a/knowledge/evidence/scripts/EXP2620/EXP2620.md))
- The counted History list leaves a 22-byte footer in 216 Original and all 1,000 Net streams. One code-629 Original has no footer. The older zero-first-word guard has seven Net counterexamples; byte 18 is nonzero in one more Net case. No tested in-bounds integer release/day/second or nonzero 1980-or-later FILETIME candidate matches its source metadata. The four invariant zero runs and exception offsets are recorded as framing, not interpreted words. ([EXP-2621](https://github.com/blussyya/sldprt-research-dump/blob/4abe07abdaef3e68feb1d3dba6d5872f88700b5b/knowledge/evidence/scripts/EXP2621/EXP2621.md))
- The bounded alternate CusProps suffix first word matches the following document name's dictionary ID in 15/68 Original and 45/212 Net intervals, but those positives involve only one distinct ID/name in each cohort. Another 18 and 54 words match other document IDs; no counted-string witness corroborates the name association. The apparent matches and their shifted controls are recorded without assigning a dictionary-ID role or changing the ledger. ([EXP-2622](https://github.com/blussyya/sldprt-research-dump/blob/fc715450949bb7f8d653bcf862b92237122f63a8/knowledge/evidence/scripts/EXP2622/EXP2622.md))
- The standard short CusProps property-child bridge has a two-byte 1 followed by a high-bit short tag in 502 Original and 1,083 Net intervals. The earlier locally allocated string-element tag matches 126 and 39 of those respectively; no corresponding earlier allocation was proved for the rest. The shifted whole-pattern checks fail. A further 370 completely outside Original bridges account for 1,480 bytes of framing, not class identity or an interpreted child count. CusProps has 15,438 bytes outside; the combined extracted ledger has 6,380,896. ([EXP-2623](https://github.com/blussyya/sldprt-research-dump/blob/01134dcbfc4f6bca5891368ee6f5791351ff193c/knowledge/evidence/scripts/EXP2623/EXP2623.md))
- Four of eight Original and eleven of seventeen Net complete multi-list CusProps archives have a distinct, zero-based permutation of the name-slot words across every checked list. Their 163 and 205 words are strictly ascending within each list; none of the shifted whole-roster comparisons matches. The other ten complete multi-list archives and four additional incomplete Net censuses are not used. A further 122 Original four-byte gaps now have checked multi-list roster indices, not dictionary IDs or configuration ownership. CusProps has 14,950 bytes outside; the combined extracted ledger has 6,380,408. ([EXP-2624](https://github.com/blussyya/sldprt-research-dump/blob/1df64b9777cc3de479c4515448dcf094eec6678f/knowledge/evidence/scripts/EXP2624/EXP2624.md))
- Two opaque counted Unicode strings precede the first checked cut-list, PRP or string-element literal after a witnessed CusProps name in 55 Original and 98 of 106 eligible Net cases. All shifted exact ends fail. The physical-property class fences (24 Original and 73 Net) are excluded. Eighteen Original gaps add 338 bytes of string framing; the suffixes and other gaps stay unassigned. CusProps has 14,612 bytes outside and the combined extracted ledger has 6,380,070. ([EXP-2625](https://github.com/blussyya/sldprt-research-dump/blob/046d021abd812f9268854db7eb25850ff0e0690d/knowledge/evidence/scripts/EXP2625/EXP2625.md))
- The two earlier standalone legacy Header external metadata string pairs now have exact case-sensitive path/basename-stem relationships. The code-629 stream has a third such pair after adjacent tags equal to the independently replayed local class indices 51 and 53. Both crossed name/path joins fail. Two modern Net adjacent-tag candidates lack a following counted name, so the later legacy layout remains a one-file witness. Four new fields add 116 bytes; the earlier 210 string bytes retain their existing labels and separate relationships. Standalone Header has 112 bytes outside; the combined extracted ledger has 6,379,954. ([EXP-2626](https://github.com/blussyya/sldprt-research-dump/blob/983e80df50ce1215887e983cd96d5e49d3d8d57d/knowledge/evidence/scripts/EXP2626/EXP2626.md))
- The second post-log word is nonzero with zero upper sixteen bits in all three standalone legacy Headers and 992 independent modern Header2 reads. The six-byte code-1950 direct external-object lead also has two exact modern copies (save codes 4400 and 11000) among 774 direct forms. The other 772 leads differ; no shifted complete lead matches. Four new legacy ranges account for 18 bytes, with application roles unknown. Standalone Header has 94 outside bytes; the combined extracted ledger has 6,379,936. ([EXP-2627](https://github.com/blussyya/sldprt-research-dump/blob/59ad2268792df12617a013b2b62c3fb949e3c93d/knowledge/evidence/scripts/EXP2627/EXP2627.md))
- A further source comparison for the second post-log word uses 214 Original and 992 Net ordinary Header2 scopes. No History or configuration-header count matches; one Original and three Net container stream counts happen to match. The ModelStamps +8 u32 matches in three of 992 Net and zero of 210 Original records, although every compared +8 word fits the nonzero sixteen-bit range. No eligible numeric core-XML revision occurs. These isolated matches do not assign the field's role, and the extracted ledger is unchanged. ([EXP-2628](https://github.com/blussyya/sldprt-research-dump/blob/25f7c47c7bd21efb76bc17b259f4c1881dcd8b7b/knowledge/evidence/scripts/EXP2628/EXP2628.md))
- In 251 checked Original and 735 Net CMgr post-stamp metadata packets, 196 and 198 respectively store zero everywhere except byte 100, which equals one. Seven smaller zero bands (31 bytes) are invariant across all checked packets. Of the 164 remaining Original 144-byte packet windows, 160 match the exact pattern and four retain the common bands only. Shifted complete patterns and counted-string ends fail. The 23,004 new bytes are observed zero framing, not interpreted fields or a selection rule; 612 bytes remain outside within these windows. CMgr has 439,893 outside bytes and the combined extracted ledger has 6,356,932. ([EXP-2629](https://github.com/blussyya/sldprt-research-dump/blob/942a6ebc4bd011c117d272b8bab7f4d784d48290/knowledge/evidence/scripts/EXP2629/EXP2629.md))
- All 57 Original and 69 Net bounded CMgr clock-tail windows begin with the same complete 104-byte prefix; the full windows range from 112 to 5,727 bytes. No shifted prefix matches. The 97 zero bytes and seven other fixed bytes of each Original prefix account for 5,928 newly bounded bytes. Their field purposes remain unknown. The later 14,514 bytes in these Original windows stay outside; the 623 Net empty CString markers do not establish a fixed later layout. CMgr has 433,965 outside bytes and the combined extracted ledger has 6,351,004. ([EXP-2630](https://github.com/blussyya/sldprt-research-dump/blob/ca8fa36423350950cb0c14cc333a3462f3006897/knowledge/evidence/scripts/EXP2630/EXP2630.md))
- Forty of 52 maximal Original-derived zero runs between the journal CString triple and the final 32 bytes recur unchanged in the independent Net tails of the same width. Four candidates fail eleven Net comparisons and eight width-223 candidates have no independent witness; none is narrowed or included. The 1,114 Original ranges add 13,583 bytes of unknown-purpose framing in 191 streams. Definition has 60,908 outside bytes and the combined extracted ledger has 6,337,421. ([EXP-2631](https://github.com/blussyya/sldprt-research-dump/blob/51376701cdc4338d04ca10e57769056b21f0436f/knowledge/evidence/scripts/EXP2631/EXP2631.md))
- The nonempty counted Definition journal names in 205 Original and 939 Net scopes do not match the independently checked Header2 document CString, CMgr document-label prefix or configuration-header names, even by basename stem. Seven Original and six Net distinct complete encodings recur, with no directory component or part-file suffix. No document-name role is assigned and the extracted ledger is unchanged. ([EXP-2632](https://github.com/blussyya/sldprt-research-dump/blob/a673c76c7e45a166b233010fc79bb6e170b358be/knowledge/evidence/scripts/EXP2632/EXP2632.md))
- All 68 Original and 212 Net alternate-property four-frame intervals reproduce the later one-word lead, unresolved high-bit tag and two complete counted Unicode CStrings. Three bytes of their final twelve-byte suffix are invariant zeros. All shifted full-lead and string-end comparisons fail. The 340 new spans account for 6,642 bytes of framing, not an alternate class identity, child-count rule or property value. The 688 remaining bytes in those gaps stay outside. CusProps has 7,970 outside bytes and the combined extracted ledger has 6,330,779. ([EXP-2633](https://github.com/blussyya/sldprt-research-dump/blob/781bc5f970e0f86fc3ea79998dc0a54b5188188f/knowledge/evidence/scripts/EXP2633/EXP2633.md))
- The exact twelve-byte metadata bridge-prefix pattern follows two checked opaque strings in 41/57 Original and 1,733/1,854 eligible Net inter-name frames, and in 50/55 Original and 80/98 Net pre-literal frames. Seventy-three Net physical-literal cases are excluded; all shifted exact patterns fail. The 54 complete currently outside spans add 648 bytes of fixed pattern framing, without a same-list copy or field-purpose claim. CusProps has 7,322 outside bytes and the combined extracted ledger has 6,330,131. ([EXP-2634](https://github.com/blussyya/sldprt-research-dump/blob/14fb2655d6533255e1db166044e4e55d3df7c4e9/knowledge/evidence/scripts/EXP2634/EXP2634.md))
- After the checked bridge prefix, all 41 Original and 1,707/1,733 Net inter-name frames carry 0x800b. Only 3 Original and 1,395 Net have the independent enclosing-list count and bound needed for the class alias. Of these frames' later structures, 29 Original and 1,219 Net have one complete bounded opaque CString; 3 and 180 have the zero-lead shape. The pre-literal forms have 26/17 terminal zero words and 24/63 literal one-lead forms. All shifted complete comparisons fail. The 148 new Original spans assign 550 bytes, including six checked class aliases; other tag bits and lead words stay semantically unknown. CusProps has 6,772 outside bytes and the combined extracted ledger has 6,329,581. ([EXP-2635](https://github.com/blussyya/sldprt-research-dump/blob/ae94b8d5c705a6ae0923fb708bd7d82d2a3cd4ce/knowledge/evidence/scripts/EXP2635/EXP2635.md))
- Fixed zero bands occur before checked CMgr named nodes in 178 Original and 883 Net windows after an earlier exact FILETIME copy, and in 29 Original and 56 Net bounded root windows without that copy. All width-matched checks pass; short clock-copy masks also pass 38/712 Original and 561/3,532 Net shifted controls, so the existing clock or CString fence and same-ID header join remain necessary. No shifted root mask passes. The 684 Original ranges add 1,677 zero bytes with unknown purposes. CMgr has 432,288 outside bytes and the combined extracted ledger has 6,327,904. ([EXP-2636](https://github.com/blussyya/sldprt-research-dump/blob/007857fac29ae5aeb839fcec00552da9269ca46c/knowledge/evidence/scripts/EXP2636/EXP2636.md))
- All 22 Original and 182 independent Net Header2 document-path and basename pairs from EXP-2567 recur as exact, uniquely adjacent counted CStrings in CMgr, with one intervening high-bit short word. Six extra Net basename copies lack the adjacent path. Shifted exact string and pair comparisons all fail. One previously outside Original pair (66 bytes) and eleven unresolved high-bit words account for 88 new bytes; the other strings were already mapped. No local tag allocation, owner or selection meaning follows from this comparison. CMgr has 432,200 outside bytes and the combined extracted ledger has 6,327,816. ([EXP-2637](https://github.com/blussyya/sldprt-research-dump/blob/400d6464b6fcc6dc706a38b8363bbb364aecee5a/knowledge/evidence/scripts/EXP2637/EXP2637.md))
- The simple Header2 CString has an exact CMgr copy in all 166 Original and 756/757 Net files; 19 Original and 319 Net also have a unique adjacent counted part path with a matching normalized basename, and two identical high-bit short words. All shifted exact pair comparisons fail. Ten Original path/name pairs are wholly outside and nine already have string labels; all 38 high-bit words are outside. The 58 new ranges add 2,324 bytes without a local class allocation or configuration ownership claim. An exact full-path copy to Header2 is not established by this basename check. CMgr has 429,876 outside bytes and the combined extracted ledger has 6,325,492. ([EXP-2638](https://github.com/blussyya/sldprt-research-dump/blob/954d44d95c0d9e59d4505a28dfde831b98a873e8/knowledge/evidence/scripts/EXP2638/EXP2638.md))
- A distinct immediate literal external-document pair carries the exact simple Header2 basename and normalized counted part path in 69 Original and 376 Net files. All have the literal first string-handle declaration and a high-bit second lead. These file sets are disjoint from EXP-2638's short pairs, so the two checked forms cover 88 Original and 695 Net files. All shifted pairs fail, and all complete Original literal pairs are already mapped. Neither local short-tag allocation nor configuration identity is established; the extracted ledger stays 6,325,492. ([EXP-2639](https://github.com/blussyya/sldprt-research-dump/blob/12a304323271e74a1de6427245aab8847a7fb13a/knowledge/evidence/scripts/EXP2639/EXP2639.md))
- Of 106 complete remaining Definition journal gap shapes, 73 are constant across their full Original width cohorts and 52 also match every equal-width independent Net tail. Eighteen candidates fail 588 complete comparisons and three width-223 candidates have no Net witness; none is narrowed. The confirmed short patterns can match shifted reads (108/5,216 Original, 96/21,464 Net), so existing journal fences and width remain necessary. The 1,304 new intervals account for 2,861 opaque framing bytes. Definition has 58,047 outside bytes and the combined extracted ledger has 6,322,631. No field role or physical settings are assigned. ([EXP-2640](https://github.com/blussyya/sldprt-research-dump/blob/5dc8b126a07e37a4f2d9f43e8ecc5a276bb6c304/knowledge/evidence/scripts/EXP2640/EXP2640.md))
- Header2 bridges between the checked earlier external-record CString and later external-class tag have 16- and 20-byte zero-band forms in 21 Original and 158 Net streams. A longer terminal-16 empty-CString form matches one Original and 21 Net; one independent terminal-20 case also passes. The 194-byte Net bridge 8a5446c0 is refused. All shifted complete-mask and whole-bridge comparisons fail. The 54 Original ranges add 153 opaque zero bytes and one four-byte empty CString. Header2 outside is 38,828 and the combined extracted ledger has 6,322,474; no field purpose or owner is assigned. ([EXP-2641](https://github.com/blussyya/sldprt-research-dump/blob/c47438d6dc62f6953ab00a21c9ca8936007309c4/knowledge/evidence/scripts/EXP2641/EXP2641.md))
- The EXP-2530 longer Header2 document bridges contain eight Original and 26 Net path/basename pairs with short tags matching earlier local external and string-handle class indices. The 4 Original and 33 Net refused basename relationships stay unassigned; shifted complete pairs never match. One Original file has a separate intermediate pair. Four pairs in three previously outside windows contribute 992 bytes (24 local tag matches and 968 complete counted-string bytes); already mapped fields stay unchanged. Header2 has 37,836 outside bytes and the combined extracted ledger has 6,321,482. This is not uninterrupted object replay or evidence of configuration ownership. ([EXP-2642](https://github.com/blussyya/sldprt-research-dump/blob/9898e5926e5193f61054ca686872cf6b7ab912d1/knowledge/evidence/scripts/EXP2642/EXP2642.md))
- Each of the four Original and 33 Net refused basename candidates in EXP-2642 has two complete nonempty opaque Unicode CStrings after the same local tag matches and a fixed 03 00 00 trailer. The prior refusal addresses reproduce, and all shifted complete pairs fail. The 24 entirely outside Original spans add 1,078 bytes of bounded framing, including 1,042 opaque CString bytes. The path/basename relationship is still refused in every case; no string purpose or owner is assigned. Header2 outside is 36,758 and the combined extracted ledger has 6,320,404. ([EXP-2643](https://github.com/blussyya/sldprt-research-dump/blob/1ec737618644472e0e89715fb2d20ca5841256d3/knowledge/evidence/scripts/EXP2643/EXP2643.md))
- All five Original and 33 Net adjacent longer Header2 document pairs have the checked release-dependent suffix string and zero-band structure. The 13 Original/53 Net inline CStrings include one nonempty Net case; all five/33 final CStrings are empty. Shifted exact ends and complete masks fail. The 45 new Original ranges add 156 bytes (72 empty-CString, 81 zero-band and three trailer bytes), without interpreting intervening words. Header2 outside is 36,602 and the combined extracted ledger has 6,320,248. ([EXP-2644](https://github.com/blussyya/sldprt-research-dump/blob/07781fff3fb077dc91106e17c5bd9dd722db18bc/knowledge/evidence/scripts/EXP2644/EXP2644.md))
- The bounded Header2 gap before the first longer document-pair class tag has a common [5,8) zero band in seven Original and 26 Net windows; width 16 admits two additional zero positions and an adjacent byte. No independent width-20 comparison exists, so only the common band is assigned there. Of two Original and ten Net same-width later suffixes, only one Net suffix is an exact complete copy. The short zero masks give 6/28 Original shifted matches; the established fences remain required. The nine new Original ranges add 27 opaque zero bytes. Header2 outside is 36,575; the combined extracted ledger is 6,320,221. ([EXP-2645](https://github.com/blussyya/sldprt-research-dump/blob/46ccd451ade9d06f001e53cfcbb1b7b69175deeb/knowledge/evidence/scripts/EXP2645/EXP2645.md))
- The two 18-byte CMgr root-prefix blocks from EXP-2611 share identical complete or masked byte patterns across both cohorts: 141 Original/418 Net first-block copies and 178 Original/883 Net later-block masked copies. The latter has two complete patterns differing at relative byte 5. All shifted full or masked comparisons fail. Their fixed parts not covered by the earlier zero runs add 3,019 opaque bytes across 675 ranges; the 178 varying bytes remain outside. CMgr outside is 426,857 and the combined extracted ledger has 6,317,202. No field purpose or application meaning is assigned. ([EXP-2646](https://github.com/blussyya/sldprt-research-dump/blob/4974261ffcb7a5e016fbec4b4778ec89673cbad3/knowledge/evidence/scripts/EXP2646/EXP2646.md))
- The eight-byte and two-byte zero bands around already History-corroborated CMgr root release/day words match in 152 Original/445 Net earlier-clock prefixes and 26 Original/49 Net other roots. The individual eight-byte band has a -2 shifted match in every row, but the combined mask and existing typed fences distinguish the interval. The 356 new Original spans add 1,780 zero bytes of unknown purpose. CMgr outside is 425,077 and the combined extracted ledger has 6,315,422. ([EXP-2647](https://github.com/blussyya/sldprt-research-dump/blob/c985157ef747ed0141010268250e4fea3f878705/knowledge/evidence/scripts/EXP2647/EXP2647.md))
- The entire earlier 18-byte CMgr prefix including its relative byte 5 variant matches the indexed later prefix before the exact paired clock in all 178 Original and 883 Net records. Shifted later complete comparisons fail. This resolves the remaining 178 earlier variant bytes as exact stored copies rather than a constant field. Earlier fixed-byte labels remain unchanged; the two prefix patterns' application meanings and configuration ownership remain unknown. CMgr outside is 424,899 and the combined extracted ledger has 6,315,244. ([EXP-2648](https://github.com/blussyya/sldprt-research-dump/blob/f2e20077b9aa38f0fb698a262f4ca2e1be7c2c8e/knowledge/evidence/scripts/EXP2648/EXP2648.md))
- The full earlier/later CMgr 46-byte clock prefixes, and the 54-byte regions including the clocks, are exact copies in 177/178 Original and 883/883 Net records. Only relative prefix byte 32 differs in code-15000 file 0d68d32d (stream offset 133). Complete and masked shifted comparisons fail. Of 356 earlier outside intervals, 355 exact byte-copy intervals add 889 bytes; the one-byte counterexample stays outside. CMgr outside is 424,010 and the combined extracted ledger is 6,314,355. The copied field roles and configuration ownership remain unknown. ([EXP-2649](https://github.com/blussyya/sldprt-research-dump/blob/da3c91ca4dca75659b1bc28911a6621e5b208323/knowledge/evidence/scripts/EXP2649/EXP2649.md))
- CMgr contains additional paired counted document-path and basename strings after earlier literal archive classes. In 89 bounded Original pairs and 2,774 independent Net pairs, the normalized basename agrees, the same high-bit word precedes both CStrings, and trailer 02 00 00 follows. Shifted comparisons fail. The Original proposal assigns 16,143 outside bytes; CMgr outside is 407,867 and the combined extracted ledger is 6,298,212. The short word, trailer meaning, identity and configuration ownership remain unresolved. ([EXP-2650](https://github.com/blussyya/sldprt-research-dump/blob/6aa19169c7f59685dc9a34430d63db345f79b05e/knowledge/evidence/scripts/EXP2650/EXP2650.md))
- After the CMgr paired document names, all 89 Original and 2,774 Net records reproduce the release-dependent counted-string run found in longer Header2 bridges: zero through code 8000, one in 9000, two through 12000, three from 13000. All 251 Original strings are empty; 19 of 3,787 Net strings are nonempty. Nine Original and 154 Net preceding four-byte words also exactly equal a same-file parsed History time. Shifted controls fail. The 260 Original spans add 1,040 bytes, leaving CMgr outside at 406,827 and combined extracted outside at 6,297,172. Other words and string roles remain unknown; no source identity or current state follows. ([EXP-2651](https://github.com/blussyya/sldprt-research-dump/blob/4e609ef7621b49b71a8b992a50b3fab055c8333b/knowledge/evidence/scripts/EXP2651/EXP2651.md))
- Between adjacent CMgr document pairs, the exact 40, 44 and 49-byte intervals following the checked string runs contain a bounded nonempty CString, fixed zero bands and a terminal byte 0x80. All 31 Original and 233 Net intervals of those widths agree on those fields; shifts fail. Other widths and variable bytes remain unassigned. The 198 Original spans add 1,019 bytes, leaving CMgr outside at 405,808 and combined extracted outside at 6,296,153. No application role or ownership follows from these fields. ([EXP-2652](https://github.com/blussyya/sldprt-research-dump/blob/5288f4a9515633bcdde43bafe7f2200019f3e1fc/knowledge/evidence/scripts/EXP2652/EXP2652.md))
- The EXP-2630 bounded clock-tail windows have additional code-7000 and code-9000 fixed front masks in all 57 Original and nine held-out same-release Net windows. A complete final 34-byte copy occurs in 55/56 Original and 3/6 Net code-9000 windows despite different total widths. The 365-byte Original and three 114-byte Net refusals remain outside; one individual shifted three-byte mask is not a unique locator. All complete prefix-and-mask and terminal-copy shifts fail. The 225 new spans account for 2,265 bytes of fixed opaque framing, leaving CMgr outside at 403,543 and combined extracted outside at 6,293,888. No semantic or selection rule follows. ([EXP-2653](https://github.com/blussyya/sldprt-research-dump/blob/2344796763fa0d5e908330368c1706ade5d49102/knowledge/evidence/scripts/EXP2653/EXP2653.md))
- STL from the B-rep, for parts with no display mesh, doesn't close on every online part yet
  ([EXP-085][exp085], section 7).
- What makes a save rewrite DisplayLists. In 18 of 175 files the stream is from an older save
  than the last one, but four community re-saves all got a new one ([page 1](../format/1-container.md#displaylists-version)).
- XT types 85, 87, 88 and 89 are in the reader with their 2006-reference layouts but haven't
  been seen in a file.

## Display mesh

- The SolidWorks 2011 surface record. 2011 faces have geometry and bounding records but no decoded
  surface record, so no face ID or tag. The body still has both, and the mesh joins it by edge IDs.
- Block3's strip-control bytes: what 4 means against 0 on later strips. The edge bytes and the
  first-strip flag are decoded ([page 2](../format/2-display-mesh.md#face-record)). This item used
  to say every Block3 byte was zero, which held only for the original corpus (corrected 2026-11-23).
- The cosmetic-thread band record after its normals, and how a band links to its VECTOR_VALUES
  node in the body ([page 2](../format/2-display-mesh.md#cosmetic-threads)).
- Where the display's ids part from the body's node ids in two 2013 files (`f666f342`: 0, −1, +1;
  head_back: 0 to −44), and whether offset 82 of the legacy tail is the face id in every pre-2014
  file ([EXP-118][exp118]).
- One 2013 part (head_back) has 535 faces in its body and 532 in its mesh. Which three faces have
  no tessellation, and why, isn't known.
- The optional per-vertex arrays (1,545 faces) are (u, v), checked only on a cone, a sphere and
  four B-surfaces; planes, cylinders, tori, blends and tags 4008 and 4010 are untested
  ([page 2](../format/2-display-mesh.md#surface-record-modern-only)). The 8-byte extra array (8 faces)
  is still undecoded. The edge type tags are decoded ([EXP-108][exp108]); the objects after the edge
  table, past the face's persistent-id string, aren't.
- The bounding record: its first 12 bytes, word +96, how SolidWorks computes the normal cone's
  cosine, what decides which files store cones, and whether +100's low bits are feature IDs
  ([page 2](../format/2-display-mesh.md#the-tail-of-the-bounding-record)). What the configuration
  envelope is used for, and why `ac760485` has one larger than its faces.
- Where the 190 faces of the 140-byte layout keep their IDs, if anywhere. Their display record has
  none. (The 2025/2026 layout's IDs and tags are read now, [EXP-116][exp116].)
- Faces with zero normals. Another project's code allows them. None turn up here, and the
  reference reader rejects them.
- The tessellation vertex count of a cylindrical face doesn't track diameter. 70 vertices for
  the 5 mm hole, 56 for the 3 mm one: a 1.25 ratio against an expected 1.67. Two diameters isn't
  enough to guess the rule, only to kill the linear one ([EXP-028][exp028]).
- What makes Block1's tokens change. Faces next to a newly added face changed in 17 of 17 cases;
  36 of 36 untouched non-adjacent faces kept theirs. Between those sit the 12 faces whose
  vertices moved without new neighbours: 11 changed, one (the C06 cylinder) didn't. So neither
  candidate explanation, adjacency or own vertices moving, can be eliminated yet — the
  discriminating cell, adjacent faces whose vertices did not change, had zero rows corpus-wide
  ([EXP-041][exp041]). C18, the split-line cube, was built later in both the SW2011 and SW2022 sets.
  It shows that a new neighbour alone didn't change Block1 on the y = 0 side
  ([page 2](../format/2-display-mesh.md#block1-which-edges-are-face-boundaries)). It doesn't cover a
  change to the shared edge itself, so the question stays open for that case.

## Container and versions

- **Answered: the modern container's directory.** It's a ZIP central directory with per-file
  signatures and offsets counted from byte 8, and it lists every stream
  ([page 1](../format/1-container.md#the-directory)). The value at stream header +0 is one of
  those signatures.
- How the three signatures follow from the 4-byte key at the start of the file. About 1,000 keys
  exist; the map isn't an XOR, rotate or linear one ([EXP-112][exp112]).
- The 4 bytes at the ZIP time/date position of each stream header. Not a plain DOS time/date:
  2 to 44 values per file, 2,474 of 7,895 valid as DOS time.
- Whether the name rotation follows byte 7. Byte 7 is 4 in all 178 modern files, so a fixed 4-bit
  rotation reads every one. (The directory's blind disprove check, pending here before, holds:
  [EXP-112][exp112].)
- The filler: its full record shapes, the 220–798 bytes after the real end record, and whether
  any reader needs any of it. Nothing in the directory points into it.
- Whether assemblies and drawings use the same directory.
- Files older than 2011: what strip control word 0 means beyond "a single triangle", and the two
  empty arrays in chainwheel's face records ([page 5](../format/5-pre-2011.md#the-mesh)).
- Releases 2008, 2009 and 2012 have no sample yet. Every other release from 2007 to 2026 is
  covered by at least one public part ([page 6](../format/6-version-history.md#verified-on)).
- Assemblies and drawings haven't been looked at yet. One suspicion ahead of that: a display
  reader run on two assemblies outside the corpus — SolidWorks 2020 and 2023 — decoded the
  first's mesh but found no strip-length signatures in the second's (DisplayLists 16000), and
  neither file offered a `Config-N-Partition`. Parts through 17000 read fine, so nothing here
  contradicts [page 1](../format/1-container.md). But both observations come from one run each,
  on files nobody stored, so treat them as something to test, not as facts.

## Feature tree

The history (features, sketches, dimensions, configurations, materials) is stored in MFC
`CArchive` object streams. The tree itself is in `Config-N-ResolvedFeatures`. The class names are
plain text (`moPart_c`, `moRefPlane_c`, `moOriginProfileFeature_c`, `sgSketch`, …), so the stream
reads as a tree of objects.

Decoding the fields has started, and it's in progress in the dump:

- Earlier this described KeyWords as plain XML with every feature ID. One index lacks IDs,
  and others have a byte before the XML. The [name records](../format/1-container.md#named-nodes)
  cover the indexed names. Which binary nodes does the index omit?
- Sketches decode on every SolidWorks 2022 controlled model, and a sequential reader gets through
  all 24 of those models to the end of the stream ([EXP-079][exp079]).
  The [point and segment lists](../format/1-container.md#sketch-lists) also occur in
  other versions. What sets bit 0 after an external object? Which records explain
  the extra uses on 390 points?
- Per-feature times: a FILETIME on every feature node and a unix-second stamp in each History item
  ([page 6](../format/6-version-history.md#per-feature-times)). Open: whether the History stamp is
  the creation time, and the sketch case against the SolidWorks 2011 log ([EXP-111][exp111]).
- What SolidWorks 2022 changes when it re-saves a 2011 file ([EXP-080][exp080]), the `Config-0`
  configuration archive ([EXP-081][exp081]), and the first real parts ([EXP-082][exp082]).

- Component references: the current reader recovers 863 unique `@comp` blocks from 205 feature
  streams (222 part paths), and each matches the raw stream at the component object's offset +17.
  The first u32 of the 28-byte block is the ghost-body join ID. The six words after it are zero in
  862 of 863 blocks. The exception is `moCompFace_c` in the helical gear's Plane1, with a 1 at byte
  16 of the block; 30 other `moCompFace_c` blocks have 0 there. One example can't name the field, so
  it is unnamed ([EXP-089][exp089]).
- Dimension-placement ranges, the bytes between a displayed dimension and its favourite handle: 100
  ranges in 51 files, 51,738 bytes, 13 distinct lengths from 308 to 587. Four SW2011/SW2022 pairs
  grow by 2 bytes (585 to 587, 539 to 541, 513 to 515, 336 to 338). The first differing byte is
  often byte 3, so the growth doesn't point to a length field. No layout is decoded
  ([EXP-089][exp089]).

A reader can use the saved boundary representation without replaying the feature history.
Rebuilding from that history would require each feature type in the part.

[next]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/NEXT_QUESTIONS.md
[exp079]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-04_v0.5-EXP079.md
[exp028]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-08-14_v0.4.7-EXP028.md
[exp041]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-09-13_v0.4.7-EXP041.md
[exp080]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-05_v0.5-EXP080.md
[exp081]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-05_v0.5-EXP081.md
[exp082]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-05_v0.5-EXP082.md
[exp084]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-27_v0.5-EXP084.md
[exp085]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-28_v0.5-EXP085.md
[exp086]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-10-31_v0.5-EXP086.md
[exp089]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-05_v0.5-EXP089.md
[exp112]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-09_v0.5-EXP112.md
[exp105]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-09_v0.5-EXP105.md
[exp108]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-09_v0.5-EXP108.md
[exp111]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-09_v0.5-EXP111.md
[exp115]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-24_v0.5-EXP115.md
[exp116]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-24_v0.5-EXP116.md
[exp118]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-26_v0.5-EXP118.md
[exp103]: https://github.com/blussyya/sldprt-research-dump/blob/main/knowledge/evidence/2026-11-22_v0.5-EXP103.md
