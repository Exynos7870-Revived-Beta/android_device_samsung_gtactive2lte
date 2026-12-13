# OrangeFox for the Samsung Galaxy Tab Active 2

OrangeFox device tree for Samsung Galaxy Tab Active 2 (`gtactive2lte`, Exynos 7870), based on Android 12.1.

## Build
```bash
source build/envsetup.sh
lunch twrp_gtactive2lte-eng
mka recoveryimage
```
The recovery image is `out/target/product/gtactive2lte/recovery.img`.
