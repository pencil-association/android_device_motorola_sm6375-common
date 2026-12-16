# Shared Malmo video stack

The main development branches give Malmo, Fogos, Bangkk, Corfur and Rhodep
one shared Malmo native 6.1 VIDC and Codec2 video stack.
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

The signed Fogos build completed incrementally in the existing Android `out`
directory. Its ZIP and payload signatures, installed video libraries, firmware
and video module were checked. Package the matching kernel DTB, vendor
firmware/libraries and vendor module together. Preserve incremental output and
check the packaged image for removed legacy components after switching stacks.

Test boot and GPU startup, modem/data operation after the memory-layout change,
AVC/HEVC encoding, AVC/HEVC/VP9 decoding, portrait screen recording, camera
preview/recording with the changed NV12 layout, protected playback and suspend.
Firmware authentication on Bangkk, Corfur and Rhodep remains an on-device check.

## Fogos bugreport review, 2026-12-16

The report identifies the signed `24.0-20261215-UNOFFICIAL-fogos` build and
`6.1.145-android14-0-sedona` kernel. Native VIDC probes all four context banks.
The initial direct-load `-2` for `venus_ecdsa.mbn` is followed by a request for
the Android firmware fallback; subsequent hardware sessions prove that the
firmware starts. There is no Venus authentication failure, firmware watchdog,
subsystem crash or VIDC IOMMU fault in the captured log.

Media metrics record nine AVC decoder sessions with 2,599 latency samples and
three AVC encoder sessions producing 3,286 frames at 720x1600. The HEVC decoder
is instantiated at 1920x1080 but reports no completed frames, so this report does
not validate HEVC playback, HEVC encoding, VP9 or protected playback.

The report also contains real failures. Concurrent codec use exceeds the
489,600 macroblock/s hardware budget (requests reach 544,500 and 621,000).
One AVC encoder fails to start with `-12`; later encoding sessions succeed.
Unsupported-control, unsupported-stream and corrupt-input diagnostics also
appear. The driver reports `unknown buffer type 0xe` and
`fw pipe mode(1) not matching the capability value(0)`, alongside output-format
failures. Their impact still needs investigation; successful AVC sessions do
not establish that these diagnostics are harmless.

At 03:29:01, `mediaserver` crashes in
`MediaCodecSource::feedEncoderInputBuffers()+128`. Symbolizing the matching
Fogos library locates `mPuller->readBuffer()` at line 750: the register used for
`mPuller` is null. Surface-input encoders have no Puller, but an input-available
callback reaches that path. The framework follow-up in
`patches/0001-MediaCodecSource-ignore-surface-input-availability.patch` ignores
those callbacks before queuing a byte-buffer input index. This addresses the
captured null dereference; it does not increase the hardware throughput limit.
The patch needs a rebuilt ROM and device retest. It is separate from the
firmware and kernel-module migration.
