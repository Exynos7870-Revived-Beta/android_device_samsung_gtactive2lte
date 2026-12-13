# TWRP for the Samsung Galaxy J7 2016

TWRP device tree for Samsung Galaxy J7 2016 (`gtactive2lte`), based on the TWRP AOSP 12.1 manifest.

## Build
```bash
source build/envsetup.sh
lunch twrp_gtactive2lte-eng
mka recoveryimage
```
The recovery image is `out/target/product/gtactive2lte/recovery.img`.
