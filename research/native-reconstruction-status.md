# Native reconstruction checks (2026-12-22)

The exact source inventory contains 133 whole solid BODYs in 131 files across 19 save codes, plus 15 open sheets. These are native source certificates. They do not establish converter output or full SLDPRT format coverage. [Inventory][inventory]

## Select the source before reading its geometry

A usable saved DisplayList can supply a mesh. Without one, start with the independently selected native BODY, its finite trims and original source parameters. Read an ordinary native stream and its applicable LocalBodies separately. A native carrier, a topology name and an active configuration are different checks.

In one four-configuration part, both BODYs named by the cross-configuration face references carry the same native atom, membership and last modifier. Those words cannot choose between the two configurations. Only Config-3 has both the active flag and a complete ModelHeader equal to Header2. In five additional non-face or unresolved cases, none has competing numbered native primaries: two have completed empty primaries, two have readable legacy solids without an independently selected numbered configuration, and one has no recognized ordinary carrier. [Configuration evidence][member] · [Legacy and empty carriers][legacy]

## Distinguish incompatible regular edges from tolerant pairs

Thirteen of 16 checked no-named-display parts have a regular primary-edge FIN-to-plane conflict even when the stored words vary within their independent binary64 rounding cells. The implicated local precision words are null. Increasing tessellation density cannot settle that source conflict. [Regular and tolerant FIN comparison][precision]

On two other FIN pairs within the checked cohort, the separate finite traces have a whole-interval separation bound. The checked maximums are at most 7.731832 µm and 7.713391 µm under the explicit chart models, below those two EDGE words of about 15 µm. Each endpoint also fits its own saved VERTEX word. These are source closure tests on two tolerant pairs, not an allowed mesh or export error. The curves remain distinct and the application frame choice is unverified. [Whole-curve bounds][pairs]

A third pair is bounded by 0.361728 µm under the same affine-parameter check, below its own 0.5 µm EDGE word. Two other equal-parameter matches fail at exact interior checks. Pairing those two by monotone projection progress along their actual VERTEX chord gives whole-curve bounds below their own EDGE words, without moving either trace. The bounds also hold under unit scaling of the plane axes. Both pairs retain their distinct FIN curves. Neither a failed correspondence nor a successful one selects a kernel matching rule. [Tighter affine check][tight] · [Monotone pairing][projection]

The [Parasolid XT Format Reference, April 2008, pp. 36–39](https://ww3.cad.de/foren/ubb/uploads/Rainer%2BSchulze/XT_Format_April_2008_tcm73-62642.pdf#page=44) defines the canonical knot interval and periodic continuation separately. The checked peer path stays inside the stored interval, so the bound does not need a wrap rule. In the same reference's [PLANE definition, pp. 54–55](https://ww3.cad.de/foren/ubb/uploads/Rainer%2BSchulze/XT_Format_April_2008_tcm73-62642.pdf#page=62), the two in-plane axes are unit axes. The checked literal reference words are not exactly perpendicular to their normals, so the raw, projected and normalized chart evaluations remain separate.

## Use bounded positives and negatives

The three exact source solids with no known named DisplayLists entry are `f750218b` (six planar faces), `d472197d` (four-face tube) and `5a8321d3` (plate with nine bores and four shoulders). These are native-input regression fixtures. An absent known stream name cannot establish absence of every other representation. No output is tested here. [Directory and source proofs][native-only]

There is no byte-identical certificate transfer among 1,139 comparable ordinary native primaries. All 26 same-length pairs with one certified source and one unadmitted source also have different literal geometry words, independent of record order. These checks neither rule out transformed congruence nor admit it as byte identity. [Transmit comparison][same] · [Geometry-word comparison][geometry]

## Keep the byte ledger separate

The verified extracted ledger has 6,623,949 outside bytes, including 3,693,804 in ResolvedFeatures and 783,071 in ordinary Config-N. The latest passes add guarded feature and topology-name declarations and 95 four-byte empty strings. Their neighboring payloads and the semantic role of the empty string stay open. The static expanded, LocalBodies and INTERSECTION_DATA ledgers use different offset scopes and are not a whole-format percentage. [Ledger][ledger]

[inventory]: https://github.com/blussyya/sldprt-research-dump/blob/1037e18eb7fc2ef2d27f0457c7e449c669f9fef2/knowledge/evidence/scripts/EXP2082/EXP2082.md
[native-only]: https://github.com/blussyya/sldprt-research-dump/blob/b0079f0d0a7500e67a4702be741c758903c915e5/knowledge/evidence/scripts/EXP2173/EXP2173.md
[member]: https://github.com/blussyya/sldprt-research-dump/blob/14b1ec28a05477afec8012ce0e7a15afe3607103/knowledge/evidence/scripts/EXP2185/EXP2185.md
[precision]: https://github.com/blussyya/sldprt-research-dump/blob/62c4b0283fbd95690e132fd0f255e6598eeb2411/knowledge/evidence/scripts/EXP2182/EXP2182.md
[same]: https://github.com/blussyya/sldprt-research-dump/blob/5cfac39300841de3e385b9215a433eb7fe35eb02/knowledge/evidence/scripts/EXP2187/EXP2187.md
[ledger]: https://github.com/blussyya/sldprt-research-dump/blob/6e96d130171389762cbe4fc96f8f964a33c094a9/knowledge/evidence/scripts/EXP2196/EXP2196.md
[geometry]: https://github.com/blussyya/sldprt-research-dump/blob/a9f10811ebc5107743b14926090d1805f4750d06/knowledge/evidence/scripts/EXP2190/EXP2190.md
[legacy]: https://github.com/blussyya/sldprt-research-dump/blob/a9f10811ebc5107743b14926090d1805f4750d06/knowledge/evidence/scripts/EXP2191/EXP2191.md
[pairs]: https://github.com/blussyya/sldprt-research-dump/blob/a9f10811ebc5107743b14926090d1805f4750d06/knowledge/evidence/scripts/EXP2192/EXP2192.md
[tight]: https://github.com/blussyya/sldprt-research-dump/blob/6fd7e58c64081a281b8c07e85b3a3e737e3f73c2/knowledge/evidence/scripts/EXP2193/EXP2193.md
[projection]: https://github.com/blussyya/sldprt-research-dump/blob/b1e7318ee138ff04c8f782c5b0241a552e25b2c9/knowledge/evidence/scripts/EXP2195/EXP2195.md
