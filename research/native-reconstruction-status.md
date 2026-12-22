# Native reconstruction checks (2026-12-22)

The exact source inventory contains 133 whole solid BODYs in 131 files across 19 save codes, plus 15 open sheets. These are native source certificates. They do not establish converter output or full SLDPRT format coverage. The checked fixture roster spans 23 save codes; the exact solid inventory spans 19. [Inventory][inventory] · [Version matrix][version-matrix]

## Select the source before reading its geometry

A usable saved DisplayList can supply a mesh. Without one, start with the independently selected native BODY, its finite trims and original source parameters. Read an ordinary native stream and its applicable LocalBodies separately. A native carrier, a topology name and an active configuration are different checks.

In one four-configuration part, both BODYs named by the cross-configuration face references carry the same native atom, membership and last modifier. Those words cannot choose between the two configurations. Only Config-3 has both the active flag and a complete ModelHeader equal to Header2. In five additional non-face or unresolved cases, none has competing numbered native primaries: two have completed empty primaries, two have readable legacy solids without an independently selected numbered configuration, and one has no recognized ordinary carrier. [Configuration evidence][member] · [Legacy and empty carriers][legacy]

The code-629 named `Default` root has no independently selected numbered configuration. Both saved REGION shell routes reach all 14 faces and the complete reciprocal-loop check reaches every owned edge and vertex. Nevertheless, 26 actual FIN point uses miss their planes. On three faces no single plane fits even if the POINT coordinates vary anywhere inside their saved signed binary64 rounding cells. The unresolved BODY sibling links stay literal. All 74 checked local tolerance words are null. The observed misses are below the separate BODY resolution, which does not supply a local tolerance. [Legacy owned topology and supports][legacy-points] · [Coordinate-cell exclusions][legacy-cells] · [Owned tolerance words][legacy-tolerance]

## Distinguish incompatible regular edges from tolerant pairs

Thirteen of 16 checked no-named-display parts have a regular primary-edge FIN-to-plane conflict even when the stored words vary within their independent binary64 rounding cells. The implicated local precision words are null. Increasing tessellation density cannot settle that source conflict. [Regular and tolerant FIN comparison][precision] The three remaining files in that plane check admit a compatible exact incidence model inside their binary64 rounding cells for the checked 14 POINTs and 42 uses. Unit and perpendicular reference directions round back to the saved words on all 17 scoped planes. One case needs an in-cell latent normal change and fails if its normal words are held literal. This establishes compatibility, not the actual unrounded geometry. [Fixed-normal limits][rounding] · [Latent frame witnesses][latent]

On two other FIN pairs within the checked cohort, the separate finite traces have a whole-interval separation bound. The checked maximums are at most 7.731832 µm and 7.713391 µm under the explicit chart models, below those two EDGE words of about 15 µm. Each endpoint also fits its own saved VERTEX word. These are source closure tests on two tolerant pairs, not an allowed mesh or export error. The curves remain distinct and the application frame choice is unverified. [Whole-curve bounds][pairs]

A third pair is bounded by 0.361728 µm under the same affine-parameter check, below its own 0.5 µm EDGE word. Two other equal-parameter matches fail at exact interior checks. Pairing those two by monotone projection progress along their actual VERTEX chord gives whole-curve bounds below their own EDGE words, without moving either trace. The bounds also hold under unit scaling of the plane axes. Both pairs retain their distinct FIN curves. Neither a failed correspondence nor a successful one selects a kernel matching rule. [Tighter affine check][tight] · [Monotone pairing][projection]

The [Parasolid XT Format Reference, April 2008, pp. 36–39](https://ww3.cad.de/foren/ubb/uploads/Rainer%2BSchulze/XT_Format_April_2008_tcm73-62642.pdf#page=44) defines the canonical knot interval and periodic continuation separately. The checked peer path stays inside the stored interval, so the bound does not need a wrap rule. In the same reference's [PLANE definition, pp. 54–55](https://ww3.cad.de/foren/ubb/uploads/Rainer%2BSchulze/XT_Format_April_2008_tcm73-62642.pdf#page=62), the two in-plane axes are unit axes. The checked literal reference words are not exactly perpendicular to their normals, so the raw, projected and normalized chart evaluations remain separate.

Ten other quadratic peer p-curves remain inside their saved support domains. Twenty-two spans cross 38 knots at irrational parameters. One narrow bracket around a crossing has a rigorous peer-curve diameter below 2 pm. The bound does not compare the opposite curve, close the whole trim or set an output tolerance. [Quadratic knot crossings][crossings] · [Local bracket bound][bracket]

Five of those ten edges in Original `60f84235` have a saved peer point farther from the entire opposing finite planar trim than their own EDGE word, under both explicit chart models. At EDGE 3295 the disagreement persists when the saved words vary within their rounding cells, provided the perturbed planar trim remains inside its knot domain and uses the raw affine chart. The conditional distance still exceeds 0.501388 µm against a saved 0.5 µm word. [Five finite refusals][finite] · [Rounding-cell scope][finite-rounding]

A sixth edge in the same ten-case set admits a complete pairing of its distinct FIN traces. EDGE 4174 stays below its own saved 500,000 pm EDGE word, with upper bounds of 499,988 pm for the affine chart and 499,989 pm after unit scaling. Each trace uses its own attained projection range, and both actual peer knot cells enter the proof. Three more full correspondences pass under both charts. Their unit-scaled ceilings range from 499,985 to 499,996 pm against the same archived word. EDGE 8150 alone remains undecided in this ten-case set. Three tested complete correspondences fail there. All 26 tested directed points from the second map have another actual point on the opposite trace within the saved word; those local matches do not give a whole correspondence. [Near-point controls][local-pairs] [First complete correspondence][finite-positive] · [Three additional correspondences][finite-three]

## Use bounded positives and negatives

The three exact source solids with no known named DisplayLists entry are `f750218b` (six planar faces), `d472197d` (four-face tube) and `5a8321d3` (plate with nine bores and four shoulders). These are native-input regression fixtures. An absent known stream name cannot establish absence of every other representation. No output is tested here. [Directory and source proofs][native-only]

Two Net faces have complete exact oriented planar regions with holes: nested stadiums at `7cfc0b37` FACE 299, and a convex four-line outer loop with an internal stadium at `fa725a5a` FACE 283. Their 16 boundary edges lie exactly on both incident supports. Their raw FACE and PLANE senses select the material side without changing a stored coordinate or normal. [Nested stadiums][stadium] · [Straight-edged outer loop][polygon] · [Both incident supports][opposite] · [Verified orientation][plane-regions]

The same finite trim checks certify 61 cylinder half-faces in 23 independent Net files and 41 finite planar quadrilaterals that share 72 of their saved generators. These are face results. Only one of those 23 files has every cylinder face covered. Its complete two-sided shell and reciprocal topology still leave 12 saved FIN-point uses off their literal planes across six faces. That file does not join the exact whole-solid inventory. [Cylinder cohort][half-cylinder-cohort] · [Planar neighbors][planar-neighbors] · [Whole-roster refusal][full-roster-refusal]

In that partially certified file, the unchanged points of all six refused planes are exactly coplanar. An origin and a freely scaled normal can round back to the stored values. The unique point-derived unit normal misses a stored component's rounding cell on every face, and each literal transverse axis fails perpendicularity. Four of twelve literal off-carrier LINEs also fail their unit direction cells even though all twelve anchors can fit. These are fixed-point diagnostics, not permission to choose a latent model or adjust a tolerance. [Plane compatibility][plane-cells] · [Unit-frame and line exclusions][unit-cell-exclusions]

There is no byte-identical certificate transfer among 1,139 comparable ordinary native primaries. All 26 same-length pairs with one certified source and one unadmitted source also have different literal geometry words, independent of record order. These checks neither rule out transformed congruence nor admit it as byte identity. [Transmit comparison][same] · [Geometry-word comparison][geometry]

All sixteen selected code-18000 primaries in the current Original cohort have an unchanged literal geometry conflict. Thirteen concern a FIN POINT and its plane; the other three concern finite circle endpoints or vertexless circle loci. This does not make the files unreadable or rule out behavior under saved native tolerances. A separately authored public code-18000 plate has exact endpoint-to-carrier discrepancies too. [Independent public control][late-control] With fixed axis directions, 28 of 67 scoped radius groups still fail when both centre and radius words vary within their rounding cells. [Late-save cohort][late-cohort] · [Centre and radius cells][centre-cells]

For the 3,661 mismatched literal FIN-to-plane uses in the thirteen Original sources, every positive own EDGE or VERTEX tolerance exceeds its corresponding checked gap (19 and 28 uses). All FACE words are literal null. Five gaps exceed the separate BODY linear-resolution word. These observations do not choose a replacement for a null field or an exporter tolerance. [Owned local precision][late-precision]

## Keep the byte ledger separate

The verified extracted ledger has 6,621,275 outside bytes, including 3,691,154 in ResolvedFeatures and 783,047 in ordinary Config-N. Recent additions classify two saved stamp words in 144 Original RF windows and the latest saved release between two counted lists in 179 windows. A separate 56-byte range exactly repeats the preceding named feature's tail; the copy does not add a new interpretation of its individual fields. The copied stamp has multiple possible native faces; the release word does not name an active state. The adjacent word ranges remain unassigned. The static expanded, LocalBodies and INTERSECTION_DATA ledgers use different offset scopes and are not a whole-format percentage. [Ledger][ledger]

[inventory]: https://github.com/blussyya/sldprt-research-dump/blob/1037e18eb7fc2ef2d27f0457c7e449c669f9fef2/knowledge/evidence/scripts/EXP2082/EXP2082.md
[native-only]: https://github.com/blussyya/sldprt-research-dump/blob/b0079f0d0a7500e67a4702be741c758903c915e5/knowledge/evidence/scripts/EXP2173/EXP2173.md
[member]: https://github.com/blussyya/sldprt-research-dump/blob/14b1ec28a05477afec8012ce0e7a15afe3607103/knowledge/evidence/scripts/EXP2185/EXP2185.md
[precision]: https://github.com/blussyya/sldprt-research-dump/blob/62c4b0283fbd95690e132fd0f255e6598eeb2411/knowledge/evidence/scripts/EXP2182/EXP2182.md
[same]: https://github.com/blussyya/sldprt-research-dump/blob/5cfac39300841de3e385b9215a433eb7fe35eb02/knowledge/evidence/scripts/EXP2187/EXP2187.md
[ledger]: https://github.com/blussyya/sldprt-research-dump/blob/dfe0d61ee26f7201bec962f814a9e863e7ed7d82/knowledge/evidence/scripts/EXP2256/EXP2256.md
[geometry]: https://github.com/blussyya/sldprt-research-dump/blob/a9f10811ebc5107743b14926090d1805f4750d06/knowledge/evidence/scripts/EXP2190/EXP2190.md
[legacy]: https://github.com/blussyya/sldprt-research-dump/blob/a9f10811ebc5107743b14926090d1805f4750d06/knowledge/evidence/scripts/EXP2191/EXP2191.md
[pairs]: https://github.com/blussyya/sldprt-research-dump/blob/a9f10811ebc5107743b14926090d1805f4750d06/knowledge/evidence/scripts/EXP2192/EXP2192.md
[tight]: https://github.com/blussyya/sldprt-research-dump/blob/6fd7e58c64081a281b8c07e85b3a3e737e3f73c2/knowledge/evidence/scripts/EXP2193/EXP2193.md
[projection]: https://github.com/blussyya/sldprt-research-dump/blob/b1e7318ee138ff04c8f782c5b0241a552e25b2c9/knowledge/evidence/scripts/EXP2195/EXP2195.md
[rounding]: https://github.com/blussyya/sldprt-research-dump/blob/df92e40a0e2ff36c8b8a5c9755ae940c4987fb88/knowledge/evidence/scripts/EXP2199/EXP2199.md
[latent]: https://github.com/blussyya/sldprt-research-dump/blob/04c4ba820eae11394c703b4b9608af74baa23882/knowledge/evidence/scripts/EXP2202/EXP2202.md
[crossings]: https://github.com/blussyya/sldprt-research-dump/blob/00a77315b7e3a5dc8f03f1f0a2bb27f1e52bf122/knowledge/evidence/scripts/EXP2197/EXP2197.md
[bracket]: https://github.com/blussyya/sldprt-research-dump/blob/04c4ba820eae11394c703b4b9608af74baa23882/knowledge/evidence/scripts/EXP2203/EXP2203.md
[finite]: https://github.com/blussyya/sldprt-research-dump/blob/d98c3a27045883a833b6df061ff4667cbf303682/knowledge/evidence/scripts/EXP2208/EXP2208.md
[finite-rounding]: https://github.com/blussyya/sldprt-research-dump/blob/d98c3a27045883a833b6df061ff4667cbf303682/knowledge/evidence/scripts/EXP2209/EXP2209.md
[finite-positive]: https://github.com/blussyya/sldprt-research-dump/blob/93e6572794ed3b3d6d29dc80b11ed83d614e872a/knowledge/evidence/scripts/EXP2212/EXP2212.md
[stadium]: https://github.com/blussyya/sldprt-research-dump/blob/93e6572794ed3b3d6d29dc80b11ed83d614e872a/knowledge/evidence/scripts/EXP2213/EXP2213.md
[polygon]: https://github.com/blussyya/sldprt-research-dump/blob/93e6572794ed3b3d6d29dc80b11ed83d614e872a/knowledge/evidence/scripts/EXP2214/EXP2214.md
[finite-three]: https://github.com/blussyya/sldprt-research-dump/blob/94b7f44972ccd3d065207dfe23f1da99f1b5592e/knowledge/evidence/scripts/EXP2217/EXP2217.md
[opposite]: https://github.com/blussyya/sldprt-research-dump/blob/ad047a6e92b4d639a08584939844d78111dbd385/knowledge/evidence/scripts/EXP2216/EXP2216.md
[version-matrix]: https://github.com/blussyya/sldprt-research-dump/blob/379b165d31a4fc00e20f88e5fe73031ed8638774/knowledge/evidence/scripts/EXP2224/EXP2224.md
[local-pairs]: https://github.com/blussyya/sldprt-research-dump/blob/ce26cc1123aa932759764874793b6e1eb046aafd/knowledge/evidence/scripts/EXP2226/EXP2226.md
[late-cohort]: https://github.com/blussyya/sldprt-research-dump/blob/ce26cc1123aa932759764874793b6e1eb046aafd/knowledge/evidence/scripts/EXP2229/EXP2229.md
[centre-cells]: https://github.com/blussyya/sldprt-research-dump/blob/ce26cc1123aa932759764874793b6e1eb046aafd/knowledge/evidence/scripts/EXP2228/EXP2228.md
[late-control]: https://github.com/blussyya/sldprt-research-dump/blob/47dee5ad4a51b667909dd9a75bcdc4ea57a68c66/knowledge/evidence/scripts/EXP2230/EXP2230.md
[late-precision]: https://github.com/blussyya/sldprt-research-dump/blob/f97559e454d71b32d0f5b2d6372612a97177768c/knowledge/evidence/scripts/EXP2233/EXP2233.md
[plane-regions]: https://github.com/blussyya/sldprt-research-dump/blob/7ba9698313b7f929eb76d2414022a25dd4435d05/knowledge/evidence/scripts/EXP2239/EXP2239.md
[half-cylinder-cohort]: https://github.com/blussyya/sldprt-research-dump/blob/1bc74617ad0db96dcf4e7a850bff7bdde4557b74/knowledge/evidence/scripts/EXP2242/EXP2242.md
[planar-neighbors]: https://github.com/blussyya/sldprt-research-dump/blob/2b87f252e42398201e6a7780be6c89c965ea0a63/knowledge/evidence/scripts/EXP2245/EXP2245.md
[full-roster-refusal]: https://github.com/blussyya/sldprt-research-dump/blob/2b87f252e42398201e6a7780be6c89c965ea0a63/knowledge/evidence/scripts/EXP2244/EXP2244.md
[plane-cells]: https://github.com/blussyya/sldprt-research-dump/blob/68f2b42fedc5373ae4188916b1f5796333ffad08/knowledge/evidence/scripts/EXP2246/EXP2246.md
[unit-cell-exclusions]: https://github.com/blussyya/sldprt-research-dump/blob/68f2b42fedc5373ae4188916b1f5796333ffad08/knowledge/evidence/scripts/EXP2248/EXP2248.md
[legacy-points]: https://github.com/blussyya/sldprt-research-dump/blob/4c014578ee32f61244e40ea611dbd5207378e07b/knowledge/evidence/scripts/EXP2255/EXP2255.md
[legacy-cells]: https://github.com/blussyya/sldprt-research-dump/blob/ae816d2a1e6e74ca9919daa465b5c831f6be620a/knowledge/evidence/scripts/EXP2258/EXP2258.md
[legacy-tolerance]: https://github.com/blussyya/sldprt-research-dump/blob/27e7c361688b29e75e21907d988b3c88ef98e449/knowledge/evidence/scripts/EXP2260/EXP2260.md
