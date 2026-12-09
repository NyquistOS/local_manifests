# NyquistOS local manifests

NyquistOS is LineageOS for the ZAQE P30 digital audio player (MediaTek MT6765).

```
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone https://github.com/NyquistOS/local_manifests -b nyquist-24.0 .repo/local_manifests
repo sync
```
