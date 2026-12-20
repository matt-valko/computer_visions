# Mask review

This page summarises how the masks of this dataset were checked and refined after the dissertation. It covers
the repairs already in this release, a later redraw of every object with Segment Anything (SAM), how each object SAM
could not confirm was decided, and the class corrections found after this release was built.

Class names follow `annotations/classes.json`: `rachis` (stem), `compound_leaf` (leaf), `terminal_leaf` (leaflet),
`index_card` (specimen label), `measurement_bar` (ruler), `color_bar` (colour chart), `barcode` and `stamp`.
Sheet numbers are the `<i>` used in every folder.

## Repairs included in this release

The masks were exported from Supervisely and checked before release. These repairs are already in `masks_224/`,
`masks_full/` and `annotations/instances.csv`:

| Problem in the export | Sheets or objects | How it was decided |
| --- | --- | --- |
| Plant mask stored transposed against the photo | all 1,081 sheets | automatic; checked against dark plant tissue |
| Plant mask also rotated 90° | 39 sheets | automatic |
| Per-object orientation wrong on photographed sheets | 23 sheets | proposed, then approved by the dataset author |
| Instance ids with gaps | 19 plant-part and 33 object sheets | renumbered by rank, checked by eye |
| Gaps in the plant mask | 418,821 px on 1,080 sheets (5 % of plant area) | added where two segmentation models agreed; 90 borderline regions decided by the author |
| Specks and tiny fragments | specks on 689 sheets; 22 fragments | removed |
| Wrong class | 3 objects (e.g. sheet 1072) | relabelled on review |
| Flagged sheets | 50 sheets | reviewed and cleared by the author |

## Redrawing every object with SAM

In later work (not part of this release), SAM ViT-B redrew all 31,442 annotated objects at full photo resolution.
Each 224-px annotation was the prompt; SAM proposed three outlines, and the best was kept if it overlapped the
annotation at IoU ≥ 0.5 and stayed within a margin of it. 29,883 objects (95 %) passed automatically.

| Class | Objects | Passed | Median IoU | SAM area ÷ annotated area |
| --- | --- | --- | --- | --- |
| index_card | 1,447 | 99.7 % | 0.92 | 1.00 |
| terminal_leaf | 1,516 | 97.8 % | 0.89 | 1.03 |
| color_bar | 713 | 97.8 % | 0.83 | 0.96 |
| compound_leaf | 1,078 | 98.8 % | 0.83 | 0.98 |
| measurement_bar | 1,129 | 91.0 % | 0.83 | 0.90 |
| barcode | 875 | 98.3 % | 0.78 | 0.93 |
| rachis | 1,488 | 97.9 % | 0.71 | 0.95 |
| stamp | 1,085 | 85.0 % | 0.63 | 0.69 |
| Whole-plant mask, per connected piece | 21,030 | 94.4 % | 0.80 | 1.09 |

IoU here measures agreement with the 224-px annotation, not correctness: an outline drawn at full resolution cannot
reach IoU 1.0 against a 224-px grid, and a median near 0.8 is what a sharper outline of the same object gives.

## Objects SAM could not confirm, and how each was decided

The other 1,559 objects were reviewed by the dataset author, class by class and, for stems, one by one.

| Class | Not confirmed by SAM | What the numbers showed | Decision |
| --- | --- | --- | --- |
| Whole-plant mask pieces | 1,181 | SAM's whole-plant outline covers 9 % more area than the 224-px annotation | Stitched groups of SAM pieces plus pieces SAM matched alone, on all 436 sheets; the annotation is kept only where neither reaches |
| stamp | 163 (15 %) | SAM's stamp outlines are tighter, covering 69 % of the annotated area | SAM outline for all 163 |
| measurement_bar | 102 (9 %) | SAM's outlines cover 90 % of the annotated area and take in the whole bar | SAM outline for all 102 |
| terminal_leaf, rachis, compound_leaf | 78 (2 %) | SAM fills the whole leaf or leaflet at full resolution; stems differ sheet by sheet | SAM outline for 34 leaflets and 13 leaves; stems: below |
| color_bar, barcode, index_card | 35 (1 %) | Colour charts overlap the measurement bar on some sheets; SAM's barcode outlines are tighter | SAM outline for 16 colour charts, 4 labels and 13 barcodes; annotation kept on 2 barcodes |

Automatic alternatives were tried before review (an edge-tolerant check, prompts guided by an instance-segmentation
model, joining nearby pieces before prompting). They confirmed few or none of these objects, so the decisions above
were made by eye.

### Stems, one per sheet

Each of the 31 stems SAM could not confirm was checked against the photo. On 24, SAM's outline was used. Six were
redrawn with SAM from points placed by hand on the stem, the candidate chosen by eye. One was a herbarium stamp.

| Sheet | IoU | Finding | Decision |
| --- | --- | --- | --- |
| 984 | 0.25 | the object is the round QCNE herbarium stamp | reclassified as stamp |
| 932 | 0.36 | both outlines cover a short piece of a long stem | redrawn |
| 246 | 0.43 | SAM's outline takes in a strip of tape | redrawn |
| 815 | 0.45 | SAM takes in a leaf and stops short of the top of the stem | redrawn |
| 211 | 0.45 | the outlines cover different parts of the stem | redrawn |
| 238 | 0.48 | both outlines follow a leaf beside the stem stub | redrawn |
| 502 | 0.48 | the annotation is a box; SAM takes a petiole | redrawn |
| 168, 418 | 0.30, 0.43 | SAM fills the whole stem | SAM outline |
| 256 | 0.46 | SAM's outline is clean apart from a few specks | SAM outline |
| 927 | 0.50 | SAM's outline is cleaner; both cover part of the stem | SAM outline |
| 38, 100, 500, 301, 975, 207, 955, 1020, 690, 45, 75, 126, 37, 268, 104, 378, 670, 267, 820, 51 | 0.38–0.50 | SAM's outline fits the stem more tightly | SAM outline |

## Corrections found after this release

A label audit on 16 December 2026 (objects whose position does not fit their class, then a colour check) found these.
They are not in this release's `annotations/instances.csv` or masks:

| Sheet | In this release | Correct class or change |
| --- | --- | --- |
| 984, 987, 1004, 1016, 1025 | plant_part 1, `rachis` | `stamp` (the round QCNE herbarium stamp) |
| 984 | object 1, `color_bar` | `index_card` (typed specimen label) |
| 1000, 1008, 1016 | the large `color_bar` | `index_card` (printed specimen label) |
| 932 | plant_part 3, `rachis` | `compound_leaf` (the end of a compound leaf) |
| 932 | plant_part 2, `rachis` | covers a fragment; the whole lower stem should be one stem |
| 932 | not annotated | the upper stem is missing as a plant part |
| 932, 813 | one `index_card` | covers a leaf lying over the label; the leaf belongs to the plant |

Sheets 243 and 973 were flagged by the audit and are correct.

## Who decided

Every change above went through a person. Code proposed a change; the dataset author viewed it as an overlay or a
contact sheet and approved or rejected it; a script then applied it and logged the decision. Where the automatic
methods failed, objects were redrawn with hand-placed prompts or fixed by eye.

The SAM-refined masks are not part of this release.
