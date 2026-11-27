# Motorola Moto G71 5G (corfur) proprietary vendor files

Experimental LineageOS 24.0 bring-up vendor snapshot. Place this repository at `vendor/motorola/corfur`. The corresponding device tree is [JuanDvOS/android_device_motorola_corfur-test](https://github.com/JuanDvOS/android_device_motorola_corfur-test).

Contains 246 proprietary files from the public moto-corfur vendor snapshot at commit `51fc76ed6bbd5d75babb18df6921bd57b10fdce3`, with generated build definitions and the ELF fixups defined by the adapted device tree. Provenance is recorded in `SOURCE.json`. No private device dumps are included.

This repository preserves the complete upstream Git ancestry through `51fc76ed6bbd5d75babb18df6921bd57b10fdce3`, followed by the corfur bring-up adaptation. Upstream copyright notices remain in their original files. The [build report](https://github.com/JuanDvOS/android_local_manifest_corfur-test/blob/lineage-24.0/validation/build-2026-11-26.json) records a successful full build and VINTF checks on the previous revisions. Vendor blobs and generated build definitions are unchanged by this history reconstruction. Boot and hardware tests remain pending.

Video candidate: restores the seven original Corfur Vidhance feature plugins, including DMBR. These files were missing from the split vendor although present in the original public vendor. They match the core Vidhance build ID. This candidate still requires a rebuild and a video recording test; the previous build report predates this addition.
