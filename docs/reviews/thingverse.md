# ThingVerse 信息采集与政策核查

采集日期：2026-12-10（Asia/Shanghai）。本次只读应用仓库，没有读取签名密钥、密码或修改应用源码。

| 基线 | 值 |
| --- | --- |
| 工作区 | `/home/kongbin/workspace/android/ThingVerse` |
| 分支／提交 | `main` / 尚无 Git 提交（全量未跟踪工作区快照，共 39 个 Kotlin 文件，最新文件修改时间 2026-11-25） |
| 工作区状态 | 未初始化首次提交；本次核查覆盖当前完整工作区源码与 `release` 合并清单 |
| 应用 | ThingVerse，`app.thingverse`，1.0.0（1） |
| 系统 | minSdk 26，compile/targetSdk 36 |
| 政策 | [中英隐私政策](../../thingverse-index.html)／[专属条款](../../terms.html#thingverse)（中文：[专属条款](../../terms.html#thingverse-zh)） |

## 功能与数据流

纯离线 2D 星系化个人物品收纳与空间管理工具（地点/恒星 → 容器/行星 → 物品层级、流浪行星独立大件、容器照片图钉定位、中英文 FTS4 搜索、漂流/借出追踪、过期日期与黑洞自动吸收归档、离线二维码/条码扫描与二维码标签生成、前台只读 NFC 锚点跳转及 `.thingverse.zip` 离线加密/明文备份）。无账号、无联网权限、无云同步、无广告、无内购、无第三方统计/崩溃 SDK。

Kotlin 文件路径均相对 `app/src/main/kotlin/app/thingverse/`。

| 信息 | 处理、保留与删除 | 主要源码依据 |
| --- | --- | --- |
| 物品与星系层级数据 | 全部保存于应用私有 Room SQLite 数据库 `thingverse.db`（`celestial_nodes` 与全文索引 `celestial_nodes_fts`），记录节点名称、别名、备注、数量、短码、NFC 标签 ID、状态（`IN_ORBIT` / `DRIFTING` / `BLACK_HOLE`）、漂流说明与时间、过期时间 `expiresAt`、相对照片路径、图钉坐标、视觉样式及创建/更新/互动时间；随手动删除、永久湮灭、二次确认“清空全部”、清数据或卸载移除 | `data/local/ThingVerseDatabase.kt`、`data/local/CelestialNodeEntity.kt`、`data/repository/ThingVerseRepository.kt` |
| 本地偏好与黑洞规则 | `SharedPreferences("thingverse_prefs")` 仅存演示数据初始化标记（`demo_seeded_v1`、`rogue_car_demo_v2`）与黑洞自动吸收配置（默认开启：吸收过期物品 + 吸收超 180 天未动物品，可选开启漂流超 60 天吸收，范围 1–3650 天；手动打捞后 24 小时宽限期防止立刻重吸收） | `ui/GalaxyViewModel.kt`、`domain/engine/BlackHolePolicy.kt` |
| 容器照片与临时文件 | 支持 `TakePicture` 拍照（通过私有 `FileProvider` `app.thingverse.fileprovider` 写 `cacheDir/captures/capture_*.jpg`）或系统 `PickVisualMedia`（仅图片，无广义存储权限）；读取 EXIF 方向校正后缩放至长边 ≤1600px 并重编码为有损 WebP（质量 82→74→66→58，目标 ≤150KB，重编码自动剥离原 JPEG EXIF）写入 `filesDir/photos/<uuid>.webp`。取消拍照立即删临时文件；应用启动、手动清理孤儿图、重置演示/清空全部及覆盖导入时自动清理未引用 WebP 与超过 1 小时的临时拍照文件 | `data/local/PhotoStorageManager.kt`、`ui/screen/GalaxyScreen.kt`、`ui/GalaxyViewModel.kt`、`res/xml/file_paths.xml` |
| 扫码与二维码生成 | CameraX + ZXing（`QR_CODE`、`CODE_128`、`CODE_39`、`EAN_13`、`DATA_MATRIX`）仅在内存中解码分析帧，不落盘、不录像、不外传；支持离线本地生成 `thingverse://node/<id>` 二维码标签 | `ui/components/ScanAnchorSheet.kt`、`ui/components/QrCodeGenerator.kt` |
| NFC 物理锚点 | `MainActivity` 通过前台调度及 `NDEF_DISCOVERED`（`scheme="thingverse"`）只读解析 NDEF URI/文本，缺省回退硬件 Tag UID（`NFC:<hexUid>`），仅在本地数据库匹配绑定/跳转；不写标签、不上传 | `MainActivity.kt`、`ui/GalaxyViewModel.kt` |
| 手动离线备份包 | 经 Android SAF（`CreateDocument` / `OpenDocument`）导入导出 `.thingverse.zip`（含 `manifest.json`、`nodes.json` 与 `photos/<uuid>.webp`）。填写密码时采用 `AES/GCM/NoPadding`（256-bit 密钥、128-bit Tag、随机 16B Salt + 12B IV、`PBKDF2WithHmacSHA256` 120,000 次迭代，魔数 `TVENC1\x00\x01`）；留空密码输出明文 ZIP。导入支持 `OVERWRITE`（事务替换全部节点并清理孤儿图）与 `MERGE`（按 ID 合并写入）；解压时校验防路径穿越（拒绝 `..` 与 `/` 开头） | `data/backup/ArchiveBackupManager.kt`、`ui/components/SettingsBackupSheet.kt` |

## 权限、依赖与备份边界

- **源清单权限**（`app/src/main/AndroidManifest.xml`）：仅 `android.permission.CAMERA` 与 `android.permission.NFC`，对应硬件特性 `android.hardware.camera` 与 `android.hardware.nfc` 均声明 `android:required="false"`。
- **release 合并清单核对**（`app/build/intermediates/merged_manifest/release/processReleaseMainManifest/AndroidManifest.xml`，`versionCode="1"` / `versionName="1.0.0"`）：仅额外合并系统标准签名权限 `app.thingverse.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`；**已实证确认不含** `INTERNET`、`ACCESS_NETWORK_STATE`、`BILLING`、`AD_ID`、`ACCESS_ADSERVICES_*`、定位、录音或外部存储权限。
- **第三方依赖核对**（`gradle/libs.versions.toml`、`app/build.gradle.kts`）：仅包含 AndroidX / Jetpack Compose BOM `2026.03.01`、Room `2.8.4`、Coil Compose `3.1.0`（无 `coil-network`）、ExifInterface `1.4.1`、CameraX `1.4.2`、ZXing Core `3.5.3` 与 `kotlinx-serialization-json 1.8.1`。无 Google Mobile Ads、UMP、Play Billing、Firebase 或任何网络客户端库。
- **自动备份现状**：已配置 `android:allowBackup="false"`，关闭 Android 自动云备份；但**尚未配置** Android 12+ 的 `android:dataExtractionRules`（`data_extraction_rules.xml`）以显式限制设备间有线/无线直连迁移，已在隐私政策中如实说明。

## 商业化与免费边界

- 当前版本 1.0.0（1）完全免费、无广告、无内购、无订阅、无付费墙。如后续版本新增广告或 Google Play 购买，须在上线前同步更新隐私政策、服务条款及 Play Console 申报。

## 待确认与建议改进事项

1. **应用内补充隐私政策与服务条款链接（上架必需）**：核查 `SettingsBackupSheet.kt` 与其余界面代码，当前应用内尚未提供指向 `https://once512.github.io/privacy/thingverse-index.html` 与 `https://once512.github.io/privacy/terms.html#thingverse`（或 `#thingverse-zh`）的入口。即使应用不声明 `INTERNET` 权限，仍可通过 `Intent(Intent.ACTION_VIEW, Uri.parse(...))` 唤起系统浏览器打开（需用 `runCatching` 兜底无浏览器环境），建议上架前在设置页补充。
2. **补充 Android 12+ `data_extraction_rules.xml`（建议）**：如需连同设备间迁移（`device-transfer`）一并显式排除私有数据库、偏好与照片，建议在 `res/xml/data_extraction_rules.xml` 中配置 `<cloud-backup>` 与 `<device-transfer>` 排除规则并在清单引用，之后同步收口政策第 6 节表述。
3. **补齐 Git 首次提交**：当前 `/home/kongbin/workspace/android/ThingVerse` 尚未产生任何 Git commit；发布前建议提交基线并将完整 commit hash 回填至本核查文档顶部基线表。
4. **Google Play 后台核对**：上架前在 Play Console 确认 Data safety 声明为“不收集、不共享用户数据”、不含广告声明、受众年龄设置、应用内与商店页填写一致的隐私政策 HTTPS 地址，并在 `once512/privacy` 推送至 GitHub Pages 后匿名验证 `HTTP 200` 可达。

## 官方参考

2026-12-10 核对口径：[Google Play 用户数据政策](https://support.google.com/googleplay/android-developer/answer/10144311?hl=en)、[Google Play 数据安全部分说明](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en)。
