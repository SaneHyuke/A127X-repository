# A12s Porting Guide — Galaxy A14 4G as Base ROM

> **PT-BR:** [README-A14-4G.pt-BR.md](README-A14-4G.pt-BR.md)

Variant of the [main guide](README.md) that uses the **Galaxy A14 4G (SM-A145x)** ROM as the
target/base instead of the S23FE. Same method (Step 1 imports → Step 2 smali → Step 3 repack),
only the donor changes.

## Why the A14 4G is a better base than the S23FE

- **Same SoC:** Exynos 850 (s5e8500) — same kernel family (4.19), same GPU (Mali-G52), same
  modem generation and same DVFS/SIOP file family (`dvfs_policy_exynos850_*`,
  `siop_*_exynos850`). No cross-SoC HAL gaps to patch.
- **Same VNDK line:** A14 4G Android 13 firmware ships a **VNDK 33** vendor — matches
  `STOCK_VNDK_VERSION=33` in [`config`](config).
- **RIL:** modem generation matches the A12s, so the stock A12s `CP` + A14-based vendor RIL is
  far closer than with the S23FE (Exynos 2200) base.
- The main guide's warning still applies: this only gets the ROM **booting** — remaining bugs
  are yours to debug. Mediatek/MSSI bases still bootloop (irrelevant here, A14 4G is Exynos).

## Requirements

1. **A14 4G firmware — model `SM-A145F/FM/B/N`.** Do **not** use `SM-A146` (that is the
   A14 5G, Dimensity 700 — wrong SoC, it will not work). Download from SamFirm/SamFW.
2. **A12s firmware (`SM-A127x`)** — source of all device-specific imports.
3. Tools: 7-Zip, QCRB / CRB / MIO Kitchen, `lpunpack`/`lpdump`/`lpmake`, apktool, avbtool,
   a flashing recovery (TWRP).
4. **20+ GB** of free disk space (same as the main guide).

## Step 0 — Match firmware version to branch

| A14 4G firmware | One UI | Branch of this repo |
|---|---|---|
| Android 13 | One UI 5.1 | `main-init` |
| Android 14 | One UI 6.x | `fourteen-QRP0` / `fourteen-QRP2` |
| Android 15 | One UI 7 | `fifteen` |
| Android 16 | One UI 8.x | `sixteen-QRP0` / `sixteen-QRP2` |

Check after extracting: `system/build.prop` → `ro.build.version.release` /
`ro.build.version.oneui`. Then pull the matching **VNDK libs** from the
[`vndks` release](https://github.com/Dai-doz/A127X-repository/releases/tag/vndks)
(`grep ro.vndk.version vendor/build.prop`):

| Firmware | Asset |
|---|---|
| Android 13 | `Android-13_SDK-33.zip` |
| Android 14 | `Android-14_SDK-34.zip` |
| Android 15 | `Android-15_SDK-35.zip` |
| Android 16 | `Android-16_SDK-36.0.zip` / `Android-16_SDK-36.1.zip` |
| Android 17 | `Android-17_SDK-37.0.zip` |

## Step 1 — Extract both firmwares

```bash
# A14 4G (base) — AP tar contains super.img (dynamic partitions)
7z x AP_A145M_XXXXX.tar
lpdump super.img > a14_lpdump.txt      # record layout: groups, sizes, has system_ext?
lpunpack super.img out_a14/
# → system.img  vendor.img  product.img  [system_ext.img]  odm.img

# A12s (stock) — source of device-specific imports
7z x AP_A127F_XXXXX.tar
# → super.img → lpunpack → stock vendor.img etc.
```

## Step 2 — Adapt the A14 base (mirror of main guide Step 1)

1. **Import the stock A12s fingerprint stack into the target vendor** — same file list as the
   main README (HAL service, `libsynaFpSensorTestNwd`, `libegis_fp_normal_sensor_test`,
   `libgf_in_system_lib`, `libqfp_sensortest`, rc files, VINTF manifest).
2. **Import init blobs** from `blobs/system` → system, and `blobs/product` → product/overlay.
3. **Device-specific configs: copy from stock A12s vendor → A14 target vendor:**
   - `/vendor/etc/camera/` (A14 sensors differ: 50 MP vs 48 MP — camera breaks without this;
     `cameradata` itself already ships in `blobs/system`)
   - display/touch configs, NFC, sensors, biometrics — anything keyed to the board, not the SoC
   - **fstab:** diff `vendor/etc/fstab.*` between the two vendors; mount sources and flags
     must match the A12s partition table
   - **DVFS/SIOP:** `config` expects `dvfs_policy_exynos850_xx` and
     `siop_a12s_exynos850` — keep the A12s files (or rename A14's and fix the init
     references that load them)
4. **VNDK** — import libs from the `vndks` release matching the vendor's `ro.vndk.version`.
5. **SELinux** — apply the same removals as the main README (fabricrypto, audiomirroring,
   hal_dsms_default, qb_id_prop, sec_diag, kpoc_charger, perf_prop, …; the genfscon/property
   context removals too), **but verify each symbol exists** in the A14-based
   `plat_sepolicy.cil` / `system_ext_sepolicy.cil` — the list was written against the
   S23FE build and will not match 1:1.
6. **FRP:** `ro.frp.pst=` empty in `product/build.prop`.
7. **Overlays:** remove `SystemUI_*` / `TeleService_*` from `product/overlay`.
8. **Identify as A12s:** adjust `ro.product.*` / `ro.build.*` device & model props in
   system/product build.prop to the A12s (`SM-A127F`, tree name `a12snsxx`).
9. **system_ext checkpoint:** `lpdump` the A14 super — if it has a `system_ext` logical
   partition and the A12s does not (`STOCK_HAS_SEPARATE_SYSTEM_EXT=FALSE`), let your pipeline
   merge it into system (or merge manually). Never flash `system_ext.img` into a partition
   that does not exist.
10. **Size budget:** system + vendor + product + odm (+ system_ext) must fit the
    **A12s super = 5700 MB**. Over? Debloat, or repartition (main guide: optional).
11. **ff.xml:** merge stock A12s values from `floating_feature.xml` into the target's; add
    `extra.xml` only if you want GalaxyAI on a base that does not already ship it
    (A14 4G One UI 6.1+ already has GalaxyAI).
12. **Debloat** [optional] and import the per-branch patches of this repo (Step 3).

## Step 3 — smali patches

Same as the main guide: apktool-decompile `services.jar` / `ssrm.jar` **from the A14 base**,
apply the smali changes of the branch chosen in Step 0.

> **Note:** `patches.txt` is referenced by the main README but was **never published** — no
> branch of this repo (or its upstream `Vought-Project/SM-A127X`) contains any `.jar`/`.txt`,
> and the only release (`vndks`) holds VNDK zips. Get it from the original author, or produce
> your own diff from a patched `services.jar`.

## Step 4 — Repack & flash

- Repack `system.img` / `product.img` / `vendor.img` / `odm.img` (system_ext already merged).
- **Repack to super.img** [optional] — if you do, copy group names/metadata flags from
  `lpdump` of the **stock A12s super** and keep the total ≤ 5700 MB:
  ```
  lpmake --metadata-size 65536 --super-name super --metadata-slack 8192 \
         --device super:<stock size> --group <stock group>:<size> \
         --partition system:readonly:<size>:<group> ...   # sizes from lpdump
  ```
- **Keep from the A12s:** `BL`, `CP` (modem), `dtbo`, and flash this repo's
  `prebuilts/boot/boot.img` (KernelSU). **Never flash the A14's BL/CP/dtbo.**
- **vbmeta/AVB:** run `avbtool info_image --image vbmeta.img` on the stock A12s vbmeta.
  If it already ships with verification disabled (`flags = 2`), nothing to do. If not, flash
  a vbmeta built with `avbtool make_vbmeta_image --flags 2` — the replaced images will not
  match the stock hashes and the device will refuse to boot.
- Flash the images in recovery, wipe cache/dalvik, reboot.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Bootloop at logo | AVB/vbmeta | vbmeta with `--flags 2` |
| Bootloop before logo / dm-verity | fstab mismatch | diff `vendor/etc/fstab.*` vs A12s |
| No signal | RIL (A14 vendor) × A12s CP | same modem generation — check RIL logs first; as a fallback test the A14's CP (same SoC), then revert |
| Camera black / crash | sensor configs | import `/vendor/etc/camera/` from stock A12s vendor |
| Fingerprint dead | missing HAL import | re-do Step 2.1 file list |
| Wrong resolution / refresh rate | display config | import A12s display configs from stock vendor (dtbo already stays A12s) |
| `system_ext.img` flash fails | partition does not exist | merge into system (Step 2.9) |
| super.img too big | 5700 MB limit | debloat / repartition |
| Secure Folder / screenshot / KnoxGuard broken | unpatched framework | Step 3 smali patches for your branch |
