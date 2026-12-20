# Mask review: objects SAM could not confirm

The masks in this release are the original annotation, drawn on a 224-px grid and scaled up to full resolution.
In later work (not part of this release), Segment Anything (SAM ViT-B) redrew every annotated object at full photo
resolution, prompted by the annotation. SAM's outline was kept automatically where it overlapped the annotation at
IoU ≥ 0.5; 29,883 of 31,442 objects (95 %) passed. The other 1,559 objects were reviewed by the dataset author,
class by class and, for stems, one by one.

| Class | Not confirmed by SAM | What the numbers showed | Decision |
| --- | --- | --- | --- |
| Plant pieces | 1,181 | SAM's whole-plant outline covers 9 % more area than the 224-px annotation | Stitched groups of SAM pieces plus pieces SAM matched alone, on all 436 sheets; the annotation is kept only where neither reaches |
| Stamp | 163 (15 %) | SAM's stamp outlines are tighter, covering 69 % of the annotated area | SAM outline for all 163 |
| Ruler (measurement bar) | 102 (9 %) | SAM's outlines cover 90 % of the annotated area and take in the whole bar | SAM outline for all 102 |
| Leaflet, stem, leaf | 78 (2 %) | SAM fills the whole leaf or leaflet at full resolution; stems differ sheet by sheet | SAM outline for 34 leaflets and 13 leaves; stems: SAM for 24, 6 redrawn with hand-placed SAM prompts, 1 reclassified as a stamp |
| Colour chart, barcode, label | 35 (1 %) | Colour charts overlap the measurement bar on some sheets; SAM's barcode outlines are tighter | SAM outline for 16 colour charts, 4 labels and 13 barcodes; annotation kept on 2 barcodes |

IoU here measures agreement with the 224-px annotation, not correctness: a full-resolution outline cannot reach
IoU 1.0 against a 224-px grid. The refined masks are not included in this release.
