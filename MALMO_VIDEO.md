# Malmo video experiment

The `lineage-24.0-malmo-video` branches give Malmo, Fogos, Bangkk, Corfur and
Rhodep one shared Malmo native 6.1 VIDC and Codec2 video stack.
Other legacy vendor components remain selected through
`SM6375_LEGACY_VENDOR_STACK`.

## Components

- `kernel_video`: build the native Blair/AR50 Lite backend instead of
  `legacy/Kbuild`.
- `kernel_video_devicetree`: restore Malmo's compatible strings, register
  preset, five clocks and `venus_ecdsa` firmware name; omit legacy context-bank
  buffer masks.
- Kernel base DT: use the 7 MiB Venus reservation from `blair.dtsi` and its
  adjacent IPA/GPU reservations. The old 5 MiB reservation cannot contain the
  Malmo image.
- Common vendor: use Malmo's Codec2 video libraries, filters and codec
  configuration. Keep the Lineage `libcodec2_shim` compatibility dependency.
  Remove the pinned veux codecs, their binary patches, the legacy Codec2
  store shim and the mapper 3 compatibility shim. Video blobs and firmware
  live in the shared Malmo extraction list, outside legacy vendor guards;
  Malmo's device tree no longer declares its own copies.
- Declare the Codec2 video store once in the common device manifest for every
  board. Remove the old hardware-video disable property and init stop rule.
- Display allocation: select `venus_nv12_128`, matching Malmo's native driver.
  The older path used the Venus 512 layout.
- The four kernel prebuilt repositories contain rebuilt `msm_video.ko` files
  and corresponding merged base DTBs. Their existing kernel images and other
  modules are retained.

## Firmware

Extract `radio/image/venus_ecdsa.mbn` as
`vendor/firmware/venus_ecdsa.mbn`. Prefer the radio source when both paths exist.
The Motorola-signed image is pinned by its content SHA-1:

```
b20d9e18e70709eae4a491cbae9e9361551ded2c
```

Its SHA-256 is:

```
16db7fef82f6d9fb2e6e8fa64ff589952d124ea19a3ef34ef404846e414ea481
```

The dump's `vendor/firmware` copy carries a test signature and must not
replace this image. Extracting from a dump without the radio partition can
reuse an already pinned Motorola-signed copy.

## Validation and deployment

Each rebuilt module matches its board's original vermagic, 1,088-byte
`struct module` section and all 210 imported symbol versions, including the
existing MMRM exports. DT overlays compile and preserve GPU firmware selection.
Extraction has been checked with both radio and vendor firmware copies present.

These are experimental source and prebuilt changes. A complete Android build
and device testing remain necessary. Package the matching kernel DTB, vendor
firmware/libraries and vendor module together. Use clean staging when switching
from the legacy stack so removed packages do not remain in the vendor image.

Test boot and GPU startup, modem/data operation after the memory-layout change,
AVC/HEVC encoding, AVC/HEVC/VP9 decoding, portrait screen recording, camera
preview/recording with the changed NV12 layout, protected playback and suspend.
Firmware authentication on each legacy device's secure firmware remains an
on-device check.

The existing files under `~/fogos-20261215/` are the earlier GPU fix; they do
not contain this video migration.
