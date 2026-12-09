# NyquistOS local manifests

NyquistOS is LineageOS for the ZAQE P30 digital audio player (MediaTek MT6765).

```
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone https://github.com/NyquistOS/local_manifests -b nyquist-24.0 .repo/local_manifests
repo sync
```

`repo sync` also checks out the bootloaders under `bootloader/zaqe/`:
Trusted Firmware-A (BL31, `tee` partition) and U-Boot (BL33, `lk`
partition). They are built on their own, not by `m`; the build steps
are in each repo's MT6765 / ZAQE P30 documentation.
