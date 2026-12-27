# HenshinOS (`henshin-17` · Android 17)

> **Status:** Work in Progress — migrasi standalone repo inti ke [`github.com/HenshinOS`](https://github.com/HenshinOS) (tanpa badge `forked from`), rebrand builder (`lineage_*` → `henshin_*`), dan panel `Performance` + FAS sedang berlangsung.

## 1. Status Migrasi Repo Inti (`henshin-17`)
| Repo | Path | Branch | Status |
|---|---|---|---|
| [`HenshinOS/android`](https://github.com/HenshinOS/android) | manifest | `henshin-17` | Standalone ✅ |
| [`HenshinOS/android_vendor_henshin_os`](https://github.com/HenshinOS/android_vendor_henshin_os) | `vendor/henshin` | `henshin-17` | Standalone ✅ (+ `bootanimation.zip`) |
| [`HenshinOS/android_packages_apps_SettingsIntelligence`](https://github.com/HenshinOS/android_packages_apps_SettingsIntelligence) | `packages/apps/SettingsIntelligence` | `henshin-17` | Standalone ✅ |
| [`HenshinOS/android_packages_apps_HenshinOS_SetupWizard`](https://github.com/HenshinOS/android_packages_apps_HenshinOS_SetupWizard) | `packages/apps/SetupWizard` | `henshin-17` | Standalone ✅ |
| [`HenshinOS/android_packages_apps_Settings`](https://github.com/HenshinOS/android_packages_apps_Settings) | `packages/apps/Settings` | `henshin-17` | Standalone ✅ |
| `android_frameworks_base` | `frameworks/base` | `henshin-expanded-blocks` *(sementara `Xtra-Manager-Software`)* | Menunggu migrasi (repo `7.4 GB`) |

## 2. Inisialisasi & Sync Source
```bash
mkdir -p ~/HenshinOS && cd ~/HenshinOS
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --no-clone-bundle
```
Salin `snippets/henshin.xml` (dan opsional `snippets/gapps.xml`) ke `.repo/local_manifests/`, lalu tambahkan local manifest device kamu (contoh `marble` dari `Xms-labs`).

```bash
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune --force-sync -j$(nproc --all)
```

## 3. Build ROM
```bash
# GMS (default dari vendor/henshin/vendorsetup.sh)
export WITH_GMS=true
# atau Vanilla:
# export WITH_GMS=false

source build/envsetup.sh
breakfast marble        # akan menjadi: breakfast henshin_marble setelah Tier 7
m bacon                 # di ServerHive/RBE jangan tambahkan -j4
```

## 4. Output Paket OTA
`vendor/henshin/build/tasks/henshin_package.mk` otomatis menghasilkan:
```text
out/target/product/<device>/HenshinOS-<HENSHIN_VERSION>-<device>-<DATE>-<OFFICIAL|COMMUNITY>-<GMS|VANILLA>.zip
```

## 5. Build Kernel (`marble` 6.6 Kleaf / Bazel)
Kernel `6.6.166-EriPrjkt-Xms` (`kernel/platform/kernel-6.6/vendor/xiaomi/marble-kernel`) memakai **Kleaf/Bazel** via `marble-build` dan dibangun bersama `boot`, `vendor_boot`, `vendor_dlkm`, dan `system_dlkm`.
