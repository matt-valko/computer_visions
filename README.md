# *Bursera* herbarium computer-vision dataset

Images and annotations of **1,081 digitised herbarium sheets** of two Neotropical species of *Bursera*
(Burseraceae; "palo santo"): **908 *B. graveolens*** and **173 *B. penicillata*** (794 unique specimens; some
specimens were photographed more than once). The sheets were annotated in Supervisely with a whole-plant region,
plant parts and the standard objects on a herbarium sheet, for classification, semantic segmentation and
object detection / instance segmentation.

Created for the dissertation: M. Valko (2024). *Benchmarking and creation of a deep learning computer vision dataset in
the taxonomic revision of the palo santo tree herbarium specimens.* PhD dissertation, George Mason University.
Please cite it when using the data.

## Contents

| Path | What |
|---|---|
| `images/<i>.jpg` | Original photographs, full resolution (1,402–10,320 px per side) |
| `images_224/<i>.jpg` | The same photographs resized to 224 × 224 px |
| `labels/species.csv` | `image,species` (`graveolens` / `penicillata`) |
| `masks_224/<i>.png` | Masks at 224 × 224 px, aligned with `images_224/` |
| `masks_full/<i>.png` | Masks at each photograph's full resolution, aligned with `images/` |
| `annotations/classes.json` | Class ids and names |
| `annotations/instances.csv` | One row per annotated object: class, bounding box and area (at 224 px) |
| `docs/mask_review.md` | How the masks were checked and refined: repairs in this release, the SAM redraw, review decisions and later class corrections |

`<i>` runs from 0 to 1080 and is the same sheet in every folder.

### Mask format
Every mask is an RGB PNG:

* **R** = whole plant (255 = plant tissue, 0 = background),
* **G** = plant-part instance id (0 = none),
* **B** = sheet-object instance id (0 = none).

The class of each instance id is given in `annotations/instances.csv` (`kind` = `plant_part` or `object`, `inst` =
the id in G or B). Classes:

| Plant parts | Sheet objects |
|---|---|
| rachis | index card (specimen label) |
| compound leaf | measurement bar |
| terminal leaf(let) | barcode |
| | color bar |
| | stamp |

Masks at full resolution were scaled up from the 224-px annotation, so they carry no finer detail than the
224-px masks. Plant parts are annotated on a subset of each sheet (typically 1–3 leaves).

## Loading

```python
import numpy as np
from PIL import Image
i = 0
img = np.asarray(Image.open(f"images_224/{i}.jpg"))
m = np.asarray(Image.open(f"masks_224/{i}.png"))
plant, parts, objects = m[..., 0] > 0, m[..., 1], m[..., 2]
```

## Licence and image rights
The MIT licence in this repository covers the documentation and annotations. The photographs remain the property of
the contributing herbaria; some carry their own copyright notice. Check with the holding herbarium before reusing
the images beyond research.
