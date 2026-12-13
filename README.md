# PitchBlack Recovery Project (PBRP) for the Samsung Galaxy Tab Active 2

PitchBlack Recovery Project (PBRP) device tree for Samsung Galaxy Tab Active 2 (`gtactive2lte`, Exynos 7870), based on Android 12.1.

## Build
```bash
source build/envsetup.sh
lunch pb_gtactive2lte-eng
mka pbrp
```
The recovery image is `out/target/product/gtactive2lte/recovery.img`.
