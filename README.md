# Xiaomi vermeer proprietary vendor

Proprietary blobs extracted from the Xiaomi vermeer (Redmi K70 / POCO F6 Pro,
SM8550) stock CN firmware `OS4.0.2.0.XNKCNXM`.

These blobs are kept locally for own-device use only; do not redistribute or
push them to a public remote.

## Source firmware

| Property | Value |
|---|---|
| Firmware | `OS4.0.2.0.XNKCNXM` (CN) |
| System build | `CP2A.260605.016` (Android 17, SDK 37) |
| System fingerprint | `Xiaomi/missi/missi:17/CP2A.260605.016/OS4.0.2.0.XNKCNXM:user/release-keys` |
| Product fingerprint | `Xiaomi/vermeer/miproduct:17/CP2A.260605.016/OS4.0.2.0.XNKCNXM:user/release-keys` |
| Vendor fingerprint | `Xiaomi/mivendor_sm8550_cn/mivendor:13/TKQ1.221114.001/OS4.0.2.0.XNKCNXM:user/release-keys` |
| ODM fingerprint | `Redmi/vermeer/vermeer:13/TKQ1.221114.001/OS4.0.2.0.XNKCNXM:user/release-keys` |

The vendor and ODM partitions still carry the Android 13 vendor baseline
(`TKQ1.221114.001`), while the system side is Android 17.

## Contents

- `proprietary/<partition>/...` — extracted blobs.
- `Android.bp` — generated Soong modules.
- `Android.mk` — generated firmware radio rules (currently empty).
- `BoardConfigVendor.mk` — generated board configuration (currently empty).
- `vermeer-vendor.mk` — `PRODUCT_PACKAGES` / `PRODUCT_COPY_FILES`.

Generated files are produced by the extraction tooling and should not be
edited by hand.

## Firmware images are not in this repository

No `radio/*.img` files are checked in. The stock bootloader-chain and modem
partitions are not built and must be flashed from the matching stock
`OS4.0.2.0.XNKCNXM` firmware:

`abl`, `aop`, `aop_config`, `bluetooth`, `cpucp`, `devcfg`, `dsp`,
`featenabler`, `hyp`, `imagefv`, `keymaster`, `modem`, `qupfw`, `shrm`, `tz`,
`uefi`, `uefisecapp`, `xbl`, `xbl_config`, `xbl_ramdump`.

Flash the whole system + system_ext + product + vendor + odm group together
because of cross-partition sepolicy checks. Never relock the bootloader.

## Regeneration

The blob list lives in the device tree as
`device/xiaomi/vermeer/proprietary-files.txt`; the extraction scripts are
`device/xiaomi/vermeer/extract-files.py` and `setup-makefiles.py`.

```sh
tools/blobs/regenerate-vendor.sh
tools/blobs/regenerate-vendor.sh --makefiles-only
```

The scripts use the unmodified LineageOS `extract-utils` library
(`LineageOS/android_tools_extract-utils@cb1891793d55bc15f1b5b0ee9a2490c819f60d0f`)
and the `patchelf-0_18` / `llvm-strip` binaries from
`aospa-a17/prebuilts/`.

The extracted firmware keeps `system` one level deeper than the list paths
(`extracted/system/system/...`); `tools/blobs/regenerate-vendor.sh` creates a
symlinked dump view at `work/blobs/firmware-dump/` to map `system/...` back to
`extracted/system/system/...`.

## Fixups

The device script applies the LineageOS vermeer / sm8550-common fixups after
revalidating them against the OS4.0.2.0 blobs:

- `libui.so` -> `libui-v34.so` for `odm/lib64/hw/camera.xiaomi.so`.
- `libtinyxml2.so` -> `libtinyxml2-v34.so` for the five OS4 consumers.
- `libprocessgroup_shim.so` added to the four OS4 camera blobs that import the
  legacy unmangled `SetTaskProfiles` symbol.
- `libprotobuf-cpp-full/lite-3.9.1` mapped to the AOSPA
  `-vendorcompat` modules by `extract-utils`; no active OS4 blob needs
  `libprotobuf-cpp-full-6.33.5`.
- `libcrypto-v33` is not needed: the only Lineage target (`libmt@1.3.so`) is
  not part of the OS4 list.
- `AHardwareBuffer_*@LIBNATIVEWINDOW` symbol versions cleared on the six
  affected camera libs.
- Camera XML typo, overlap JSON, debug section stripping, keymint RKP,
  codec2/DPM/context-hub/base shims, media C2 signature and Dolby entries,
  `public.libraries.txt`, `qwesd` seccomp and `init.batterysecret.rc`.
- A local `install_symlink` module named
  `CneApp.libvndfwk_detect_jni.qti_vendor_symlink` is emitted so the CneApp
  `REQUIRED` entry resolves to the OS4 symlink target.

## Attribution

Inspired-by: LineageOS/android_device_xiaomi_vermeer@a8c83297e9b036ca18c4e215e16b56730ef55549
Inspired-by: LineageOS/android_device_xiaomi_sm8550-common@6b3ee3b4accff888453aff3ead73091b0bd9e5c1
Inspired-by: LineageOS/android_tools_extract-utils@cb1891793d55bc15f1b5b0ee9a2490c819f60d0f
