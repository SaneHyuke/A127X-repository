# Guia de port para o A12s — Galaxy A14 4G como ROM base

> **English:** [README-A14-4G.md](README-A14-4G.md)

Variante do [guia principal](README.md) que usa o ROM do **Galaxy A14 4G (SM-A145x)** como
alvo/base no lugar do S23FE. Mesmo método (Step 1 imports → Step 2 smali → Step 3 repack),
só muda o doador.

## Por que o A14 4G é uma base melhor que o S23FE

- **Mesmo SoC:** Exynos 850 (s5e8500 — mesma família de kernel (4.19), mesma GPU (Mali-G52),
  mesma geração de modem e mesma família de arquivos DVFS/SIOP
  (`dvfs_policy_exynos850_*`, `siop_*_exynos850`). Nenhum gap de HAL entre SoCs diferentes
  para corrigir.
- **Mesma linha de VNDK:** o firmware Android 13 do A14 4G traz um vendor **VNDK 33** — bate
  com `STOCK_VNDK_VERSION=33` do [`config`](config).
- **RIL:** a geração de modem é a mesma do A12s, então o `CP` stock do A12s + vendor RIL do
  A14 fica muito mais próximo do que com base S23FE (Exynos 2200).
- O aviso do guia principal continua valendo: isso só faz o ROM **subir** — os bugs restantes
  ficam por sua conta. Bases Mediatek/MSSI continuam dando bootloop (irrelevante aqui, o
  A14 4G é Exynos).

## Requisitos

1. **Firmware do A14 4G — modelo `SM-A145F/FM/B/N`.** **NÃO** use `SM-A146` (esse é o
   A14 5G, Dimensity 700 — SoC errado, não funciona). Baixe no SamFirm/SamFW.
2. **Firmware do A12s (`SM-A127x`)** — origem de todos os imports específicos do aparelho.
3. Ferramentas: 7-Zip, QCRB / CRB / MIO Kitchen, `lpunpack`/`lpdump`/`lpmake`, apktool,
   avbtool, uma recovery de flash (TWRP).
4. **20+ GB** de espaço livre em disco (igual ao guia principal).

## Passo 0 — Combine firmware e branch

| Firmware do A14 4G | One UI | Branch deste repo |
|---|---|---|
| Android 13 | One UI 5.1 | `main-init` |
| Android 14 | One UI 6.x | `fourteen-QRP0` / `fourteen-QRP2` |
| Android 15 | One UI 7 | `fifteen` |
| Android 16 | One UI 8.x | `sixteen-QRP0` / `sixteen-QRP2` |

Confira após extrair: `system/build.prop` → `ro.build.version.release` /
`ro.build.version.oneui`. Depois baixe as **libs VNDK** correspondentes da
[release `vndks`](https://github.com/Dai-doz/A127X-repository/releases/tag/vndks)
(`grep ro.vndk.version vendor/build.prop`):

| Firmware | Asset |
|---|---|
| Android 13 | `Android-13_SDK-33.zip` |
| Android 14 | `Android-14_SDK-34.zip` |
| Android 15 | `Android-15_SDK-35.zip` |
| Android 16 | `Android-16_SDK-36.0.zip` / `Android-16_SDK-36.1.zip` |
| Android 17 | `Android-17_SDK-37.0.zip` |

## Passo 1 — Extraia os dois firmwares

```bash
# A14 4G (base) — o AP traz super.img (partições dinâmicas)
7z x AP_A145M_XXXXX.tar
lpdump super.img > a14_lpdump.txt      # registre o layout: grupos, tamanhos, tem system_ext?
lpunpack super.img out_a14/
# → system.img  vendor.img  product.img  [system_ext.img]  odm.img

# A12s (stock) — origem dos imports específicos do aparelho
7z x AP_A127F_XXXXX.tar
# → super.img → lpunpack → vendor.img stock etc.
```

## Passo 2 — Adapte a base do A14 (espelho do Step 1 do guia principal)

1. **Importe a pilha de digital stock do A12s para o vendor alvo** — mesma lista de arquivos
   do guia principal (HAL service, `libsynaFpSensorTestNwd`, `libegis_fp_normal_sensor_test`,
   `libgf_in_system_lib`, `libqfp_sensortest`, arquivos rc, manifesto VINTF).
2. **Importe os blobs de init** de `blobs/system` → system, e `blobs/product` → product/overlay.
3. **Configs específicas do aparelho: copiar do vendor stock do A12s → vendor alvo do A14:**
   - `/vendor/etc/camera/` (os sensores do A14 diferem: 50 MP vs 48 MP — a câmera quebra sem
     isso; o `cameradata` em si já vem em `blobs/system`)
   - configs de display/touch, NFC, sensores, biometria — tudo que depende da placa, não do SoC
   - **fstab:** compare `vendor/etc/fstab.*` entre os dois vendors; fontes de montagem e flags
     precisam bater com a tabela de partições do A12s
   - **DVFS/SIOP:** o `config` espera `dvfs_policy_exynos850_xx` e `siop_a12s_exynos850` —
     mantenha os arquivos do A12s (ou renomeie os do A14 e corrija as referências no init que
     os carregam)
4. **VNDK** — importe as libs da release `vndks` correspondente ao `ro.vndk.version` do vendor.
5. **SELinux** — aplique as mesmas remoções do guia principal (fabricrypto, audiomirroring,
   hal_dsms_default, qb_id_prop, sec_diag, kpoc_charger, perf_prop, …; também as remoções de
   genfscon/property contexts), **mas verifique se cada símbolo existe** no
   `plat_sepolicy.cil` / `system_ext_sepolicy.cil` baseado no A14 — a lista foi escrita contra
   o build do S23FE e não casa 1:1.
6. **FRP:** `ro.frp.pst=` vazio no `product/build.prop`.
7. **Overlays:** remova `SystemUI_*` / `TeleService_*` de `product/overlay`.
8. **Identificar como A12s:** ajuste as props de device/model em `ro.product.*` / `ro.build.*`
   do build.prop de system/product para o A12s (`SM-A127F`, nome da tree `a12snsxx`).
9. **Checkpoint do system_ext:** rode `lpdump` no super do A14 — se ele tiver uma partição
   lógica `system_ext` e o A12s não tiver (`STOCK_HAS_SEPARATE_SYSTEM_EXT=FALSE`), deixe seu
   pipeline mesclar no system (ou mêscle manualmente). Nunca flash `system_ext.img` em
   partição que não existe.
10. **Orçamento de tamanho:** system + vendor + product + odm (+ system_ext) precisa caber no
    **super do A12s = 5700 MB**. Estourou? Debloat, ou repartition (guia principal: opcional).
11. **ff.xml:** mescle os valores stock do A12s do `floating_feature.xml` no do alvo; adicione
    `extra.xml` só se quiser GalaxyAI num base que ainda não o traz (A14 4G One UI 6.1+ já
    vem com GalaxyAI).
12. **Debloat** [opcional] e importe os patches da branch escolhida deste repo (Passo 3).

## Passo 3 — Patches smali

Igual ao guia principal: decompile com apktool o `services.jar` / `ssrm.jar` **da base do A14**
e aplique as mudanças de smali da branch escolhida no Passo 0.

> **Nota:** o `patches.txt` citado no guia principal **nunca foi publicado** — nenhuma branch
> deste repo (nem do upstream `Vought-Project/SM-A127X`) contém qualquer `.jar`/`.txt`, e a
> única release (`vndks`) tem só zips de VNDK. Peça ao autor original, ou gere seu próprio diff
> a partir de um `services.jar` já patcheado.

## Passo 4 — Repack e flash

- Repack `system.img` / `product.img` / `vendor.img` / `odm.img` (system_ext já mesclado).
- **Repack para super.img** [opcional] — se fizer, copie nomes de grupos/flags de metadados do
  `lpdump` do **super stock do A12s** e mantenha o total ≤ 5700 MB:
  ```
  lpmake --metadata-size 65536 --super-name super --metadata-slack 8192 \
         --device super:<tamanho stock> --group <grupo stock>:<tamanho> \
         --partition system:readonly:<tamanho>:<grupo> ...   # tamanhos via lpdump
  ```
- **Mantenha do A12s:** `BL`, `CP` (modem), `dtbo`, e flash o `prebuilts/boot/boot.img` deste
  repo (KernelSU). **Nunca flash BL/CP/dtbo do A14.**
- **vbmeta/AVB:** rode `avbtool info_image --image vbmeta.img` no vbmeta stock do A12s. Se ele
  já vier com verificação desabilitada (`flags = 2`), nada a fazer. Se não, flash um vbmeta
  criado com `avbtool make_vbmeta_image --flags 2` — as imagens trocadas não batem com os
  hashes stock e o aparelho se recusa a subir.
- Flash das imagens na recovery, wipe de cache/dalvik, reboot.

## Solução de problemas

| Sintoma | Causa provável | Correção |
|---|---|---|
| Bootloop no logo | AVB/vbmeta | vbmeta com `--flags 2` |
| Bootloop antes do logo / dm-verity | fstab divergente | compare `vendor/etc/fstab.*` com o do A12s |
| Sem sinal | RIL (vendor do A14) × CP do A12s | mesma geração de modem — verifique os logs do RIL primeiro; como fallback, teste o CP do A14 (mesmo SoC) e reverta |
| Câmera preta / crash | configs de sensor | importe `/vendor/etc/camera/` do vendor stock do A12s |
| Digital morta | import de HAL faltando | refaça a lista do item 2.1 |
| Resolução/refresh errados | config de display | importe as configs de display do A12s do vendor stock (o dtbo já fica do A12s) |
| Flash de `system_ext.img` falha | partição não existe | mescle no system (item 2.9) |
| super.img grande demais | limite de 5700 MB | debloat / repartition |
| Secure Folder / screenshot / KnoxGuard quebrados | framework não patcheado | patches smali do Passo 3 da sua branch |
