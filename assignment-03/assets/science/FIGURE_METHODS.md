# A3 rebuild v3 — figure methods

## What changed
The blue/teal website and the 12 original colored quantitative SVGs are preserved. Their file hashes, all original tables and the aggregate evidence.json are unchanged from A3_Scientific_Website_Upgrade.zip. Liquid-glass styling applies to the page; scientific canvases remain white. No grayscale filter is applied.

Figures 1 and 3 and Figure 4a–4e are native monochrome vector SVGs with serif text, explicit dimensions and orthogonal arrows. They imitate academic diagram conventions; no LaTeX installation is required. They are not raster images or TeX-compiled assets.

## Implementation accuracy
- Frozen ResNet-18 features: 512 dimensions, ImageNet preprocessing and average pooling.
- Frozen DistilBERT features: 768 dimensions, attention-mask-weighted mean pooling, maximum 128 tokens.
- Each model fits independent 128-D projections; their learned weights are not shared between variants.
- Image/text only: projection + ReLU, Dropout(0.2), Linear(128,5).
- Concatenation: independent projection + ReLU branches, dropout on each branch, concatenate to 256-D, Linear(256,128), ReLU, Dropout(0.2), Linear(128,5).
- Learned gate: undropped projected a,b feed both Linear(256,1)+sigmoid and the weighted sum. Scalar g controls z=g*a+(1-g)*b. Then Dropout(0.2), Linear(128,128), ReLU, Dropout(0.2), Linear(128,5).
- Fixed gate: constant g=0.5, no learned gate layer; same post-fusion architecture.
- Predictions are argmax over five logits; dropout is inactive in evaluation.
- Leakage components are constructed before quarantine. Of 8,079 source pairs, 16 quarantined and 125 lower-priority records are excluded. The retained 7,938 remain in original splits, with test > dev > train priority.

## Verification in this rebuild
All 78 archived input hashes, 15 run logs, 15 test confusion matrices, 15 metric CSV rows, five means/sample SDs, three paired bootstrap point estimates and five latency summary rows passed consistency checks. Seven new diagrams passed geometry checks and browser text-bound checks with no text overlap after a pipeline spacing correction. Desktop and narrow layouts were inspected in the in-app browser. All 31 distinct A3-local resource URLs returned HTTP 200.

The replacement retains 13 sections, all 77 original href occurrences (50 distinct values), and 10 original tables. Main-page navigation still points to the existing parent website. External URLs were preserved; their destinations were not re-certified.

## Regeneration
The replacement ZIP includes reproduction/redraw_diagrams.py (standard library only), reproduction/rebuild_page.py and reproduction/verify_evidence.py (beautifulsoup4). The archived experiment.py and DATASET.md used for the architecture audit are in reproduction/reference.

The original build_a3_science.py remains for historical quantitative-figure reproduction. It generates the original design; after using it, run redraw_diagrams.py and rebuild_page.py to restore this version. For a preservation-only rebuild, copy the original quantitative SVGs rather than replotting them.

Bootstrap confidence intervals were read from archives, not resampled. No new training, inference, GPU timing or data authentication was performed.

---

# A3 scientific visualization — methods and audit

This publication-only enhancement uses saved experiment outputs supplied by the student. It is not new experimental work. Figure numbers 1–15 identify the new scientific figures; existing EDA graphics remain in place.

## Verification
- 15 primary run logs match local archive; seed identity, epochs, checkpoint-selection metadata checked
- 15 test confusion matrices have correct class supports; precision, recall, F1 and accuracy recomputed
- 15 test metric rows and 5 mean/sample-SD summaries matched
- Three published paired bootstrap point estimates matched; intervals read, not independently recomputed (test predictions excluded from ZIP)
- Gate class-level dev summaries recomputed from 3 seed-level aggregates; individual sample weights not supplied
- Latency table matches published summary and local trade-off data; raw timing samples not included
- Seed-42 qualitative category counts reconciled to 951; omitted remainder explicitly restored
- All original hrefs and article paragraphs preserved except redundant original chart helper; 13 sections retained
- All 15 new SVG figure files present; sequential numbering in reading order

## Scope and limitations
- Test metrics: 951 identical held-out pairs per seed, 3 seeds; mean and sample standard deviation. No repeated test sets.
- Bootstrap: original paired group-based percentile intervals, 949 groups, 500 replicates per seed. Intervals not regenerated because individual predictions were excluded.
- Gate: dev class-wise seed statistics; within-class quartiles, not inferential intervals. No causal attribution.
- Confusion: summed across seeds, row-normalized; no independence claim.
- Complementarity: seed 42, 951 total, 36 explicitly derived remainder.
- Benchmark: RTX 4060 Laptop GPU, 48 dev pairs, 2 repetitions per pair, 5 warmups/model, batch size 1, seed 42. No general latency guarantees.
- Exploratory CLIP/residual results: development only. No claim of test improvement.
- Source hashes in evidence.json identify archived inputs, not independent authentication. No model rerun.
- Existing raw-media restrictions, slide clearance, hosted demo, video and LMS status remain unchanged.

## Reproduce figure generation locally
Use the accompanying build_a3_science.py with the original A3_Scientific_Evidence.zip. Requires Python, matplotlib, numpy and beautifulsoup4. This script does not need GPU or raw dataset access.
