# HenshinOS (`henshin-17` · Android 17)

HenshinOS is a multi-device custom ROM built on top of LineageOS 24.0 (`android-17.0.0_r1`), keeping internal LineageOS HAL namespaces (`vendor.lineage.*`, `LineageSettings`) intact for clean security-patch merges while shipping its own UI, Liquid Glass, Performance/FAS contract, bootanimation, and product identity.

## 1. Core Repositories (`henshin-17`)
| Repo | Path | Branch |
|---|---|---|
| [`HenshinOS/android`](https://github.com/HenshinOS/android) | manifest (`default.xml`) | `henshin-17` |
| [`HenshinOS/android_build_soong`](https://github.com/HenshinOS/android_build_soong) | `build/soong` | `henshin-17` |
| [`HenshinOS/android_frameworks_base`](https://github.com/HenshinOS/android_frameworks_base) | `frameworks/base` | `henshin-17` |
| [`HenshinOS/android_packages_apps_Settings`](https://github.com/HenshinOS/android_packages_apps_Settings) | `packages/apps/Settings` | `henshin-17` |
| [`HenshinOS/android_packages_apps_SettingsIntelligence`](https://github.com/HenshinOS/android_packages_apps_SettingsIntelligence) | `packages/apps/SettingsIntelligence` | `henshin-17` |
| [`HenshinOS/android_packages_apps_HenshinOS_SetupWizard`](https://github.com/HenshinOS/android_packages_apps_HenshinOS_SetupWizard) | `packages/apps/SetupWizard` | `henshin-17` |
| [`HenshinOS/android_packages_apps_Updater`](https://github.com/HenshinOS/android_packages_apps_Updater) | `packages/apps/Updater` | `henshin-17` |
| [`HenshinOS/android_vendor_henshin_os`](https://github.com/HenshinOS/android_vendor_henshin_os) | `vendor/henshin` | `henshin-17` |

## 2. Initialize & Sync (1 Command)
```bash
mkdir -p ~/HenshinOS && cd ~/HenshinOS
repo init -u https://github.com/HenshinOS/android.git -b henshin-17 --git-lfs --no-clone-bundle
```
*(Optional GMS: copy `snippets/gapps.xml` into `.repo/local_manifests/` before syncing. Device, vendor, and kernel trees for 4.x, 5.x, or 6.x live in each maintainer's `.repo/local_manifests/`, for example `Xms-labs` for Poco F5 `marble`.)*

```bash
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune --force-sync -j$(nproc --all)
```

## 3. Build ROM
```bash
# WITH_GMS is auto-detected from vendor/gapps (Vanilla if absent).
# Override explicitly if needed:
# export WITH_GMS=true      # or false for Vanilla

source build/envsetup.sh
lunch henshin_<device>-cp2a-userdebug   # e.g. henshin_marble
m bacon                                 # omit -j4 on RBE/ServerHive
```

Output OTA zip:
```text
out/target/product/<device>/HenshinOS-<HENSHIN_VERSION>-<device>-<DATE>-<OFFICIAL|COMMUNITY>-<GMS|VANILLA>.zip
```

## 4. Porting a New Device
See [`vendor/henshin/docs/porting_device.md`](https://github.com/HenshinOS/android_vendor_henshin_os/blob/henshin-17/docs/porting_device.md) and [`vendor/henshin/docs/performance_contract.md`](https://github.com/HenshinOS/android_vendor_henshin_os/blob/henshin-17/docs/performance_contract.md).
