# GoBack 信息采集与政策核查

采集日期：2026-11-22（Asia/Shanghai）。本次只读应用仓库，没有读取 `.signing` 密钥、密码或修改应用源码。

| 基线 | 值 |
| --- | --- |
| 工作区 | `/home/kongbin/workspace/android/GoBack` |
| 分支／提交 | `main` / `cf8f36f7ed7dd46b2bed6203a8d6d61d723e43ca` |
| 工作区状态 | 采集时无未提交改动 |
| 应用 | GoBack，`app.goback`，1.2.1（9） |
| 系统 | minSdk 26，compile/targetSdk 36 |
| 政策 | [中英隐私政策](../../goback-index.html)／[专属条款](../../terms.html#goback)（中文：[专属条款](../../terms.html#goback-zh)） |

## 功能与数据流

无底图离线 3D 轨迹录制（GNSS + 气压高程融合 + 卡尔曼/RTS 平滑）、OpenGL ES 3.0 3D 轨迹浏览、纯黑 OLED 光锥返航 HUD（姿态补偿、磁干扰陀螺锁向、PDR/ZUPT、盲操震动、防误触锁屏）、本地轨迹库（GPX 1.1 与 `.goback` 包导入/导出/分享）、一键拉起外部地图导航及 6 项户外实时仪表（日落、卫星天顶图、气压、地磁、姿态/PDR、电源与落盘）。无 GoBack 账号，无轨迹上传后端，未发现独立 Firebase／第三方分析 SDK。

Kotlin 文件路径均相对 `app/src/main/kotlin/app/goback/`。

| 信息 | 处理、保留与删除 | 主要源码依据 |
| --- | --- | --- |
| 定位与轨迹 | 原生 `LocationManager`（GPS/Fused）+ 前台定位服务（带常驻通知）采集，写私有目录 `filesDir/tracks/<uuid>/`（`meta.json`、`track.bin`、`nodes.json`）及 SQLite 索引 `goback_tracks.db`；断电续录标记 `active_session.json` 正常停录时清除；支持按确认删除或随清数据/卸载移除 | `recording/TrackRecordingService.kt`、`sensor/LiveLocationProvider.kt`、`data/TrackPackageStore.kt`、`data/TrackIndexDatabase.kt`、`data/TrackRepository.kt` |
| 传感器与电量 | 气压计、磁力计、陀螺仪/旋转矢量、线性加速度、电池电量用于本机融合计算、NOAA 日落、WMM 磁偏角及 ≤15% 低电自动降档；不上传开发者服务器 | `recording/TrackRecordingService.kt`、`ui/RecordingScreen.kt`、`sensor/LiveLocationProvider.kt` |
| 路标照片 | CameraX 拍照先写 `cacheDir/goback_cap_*.jpg`，经 `PhotoCompressor` 旋正、缩放到长边 ≤1280px 并重编码为有损 WebP（≤300KB，不保留原 JPEG EXIF）写入 `filesDir/tracks/<uuid>/media/` 后立即删除临时 JPEG；取消保存自动删未提交 WebP | `ui/CameraWaypointOverlay.kt`、`media/PhotoCompressor.kt` |
| 导出、分享与外部地图 | SAF 导出 GPX 1.1（含真实坐标/海拔/时间）及 `.goback` 包（可自选是否剥离真实 WGS84 经纬度、是否含轨迹点/照片）；分享经 `FileProvider` 写入 `cacheDir/shared_tracks/`（后续分享清理 >24h 旧文件）；外部地图导航经 `geo:` Intent 向所选第三方地图传起终点坐标与标题 | `data/GpxCodec.kt`、`data/GoBackPackageCodec.kt`、`data/TrackRepository.kt`、`ui/GoBackApp.kt` |
| 离线诊断包 | 内存环形缓冲（最多 3,600 条相对 ENU 与传感器/卫星/电量健康指标），仅用户手动经 SAF 导出 `goback_debug_*.zip`（含 `device_env.json` 与 `sensor_trace.csv`），默认隐私脱敏（不含真实 GPS 与照片），关闭脱敏仅附 ~1km 粗略起点、始终不含照片，不自动上传 | `diagnostics/DiagnosticBlackBox.kt`、`ui/TracksScreen.kt` |
| 本地偏好与权益 | 采样频率档位、`goback_full_access`（首次打赏永久激活标记、累计打赏份数、最多 32 条去重购买令牌、24 小时通行证到期时间戳）及首次安装须知确认状态仅保存在本地 `SharedPreferences` | `recording/TrackRecordingService.kt`、`monetization/FullAccessEntitlement.kt`、`ui/FirstLaunchNoticeDialog.kt` |

## 权限与备份边界

- **源清单权限**（`app/src/main/AndroidManifest.xml`）：`INTERNET`、`ACCESS_NETWORK_STATE`、`ACCESS_FINE_LOCATION`、`ACCESS_COARSE_LOCATION`、`FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_LOCATION`、`POST_NOTIFICATIONS`、`CAMERA`、`VIBRATE`（已移除未使用的 `ACCESS_BACKGROUND_LOCATION`）；另声明 `geo:` `<queries>` 及 `VIEW`/`SEND` 文件导入过滤。
- **release 合并清单新增权限**（`app/build/intermediates/merged_manifest/release/processReleaseMainManifest/AndroidManifest.xml`）：`com.android.vending.BILLING`、`com.google.android.gms.permission.AD_ID`、`ACCESS_ADSERVICES_AD_ID`、`ACCESS_ADSERVICES_ATTRIBUTION`、`ACCESS_ADSERVICES_TOPICS`、`WAKE_LOCK`、`app.goback.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`，以及 `MobileAdsInitProvider` 等组件。
- **自动备份现状（1.1.1 已收口）**：已设置 `android:allowBackup="false"`，并在 `backup_rules.xml` 与 `data_extraction_rules.xml` 中显式排除私有文件、数据库、偏好与外部存储，杜绝轨迹/照片静默云备份。

## 广告与购买

- **SDK 版本**（`gradle/libs.versions.toml`、`app/build.gradle.kts`）：Google Mobile Ads `25.5.0`、Google UMP `4.0.0`、Google Play Billing `9.1.0`；已在激励广告前接入 UMP 同意门控，并在弹窗与历史轨迹页补充隐私政策、服务条款与“广告隐私设置”入口。release 生产配置：`ca-app-pub-2006196684361247~8343434887` 与激励广告单元 `ca-app-pub-2006196684361247/5882800807`。
- **免费与完整体验边界**：核心户外功能（录制、3D 查看、HUD 返航、GPX/`.goback` 导出分享导入、外部地图导航、录制页 6 仪表实时读数）永久免费；完整体验仅解锁点击进入 6 个仪表详情子页。依据：`FullAccessEntitlement.kt`、`RecordingScreen.kt`。
- **广告与野外兜底规则**：无横幅/插屏/原生信息流广告；仅在用户主动点击激活 24 小时通行证且 UMP `canRequestAds()` 允许时按需加载激励广告。若用户明确拒绝必须的 UMP 同意弹窗（`CONSENT_DECLINED`），不发起广告请求且不发放体验；若处于离线、网络/超时失败（广告加载超时 10 秒）或展示失败，自动本地免费激活 24 小时完整体验（`BackcountryAccessPolicy`）；未看完提前关闭不发奖。24 小时通行证仅存本机，不跨设备同步，清数据/卸载会丢失。依据：`FullAccessEntitlement.kt`、`FullAccessManager.kt`。
- **双商品打赏作者（首赏永久可恢复 + 多件追加打赏）**：无订阅，均使用 Play 许可 RSA-2048 公钥（`SHA1withRSA`）本地验签：（1）`goback_pro`（参考价 `$5.00`，非消耗型，`acknowledgePurchase`），首次打赏即永久激活完整体验，无本地到期计时，卸载重装/换新机通过原购买 Google 账号自动恢复，离线退款/撤销在成功刷新商店后同步；（2）`goback_pro2`（参考价 `$5.00`／份，Play Console 开启“单笔多件”，`consumeAsync`），已激活用户点击“再次打赏作者”时自动无缝切换调用，消耗结单以支持随时无限次打赏。依据：`FullAccessEntitlement.kt`、`FullAccessManager.kt`、`FullAccessDialog.kt`。

## 合规整改核复记录（2026-11-22，1.1.1 (6) / `cf8f36f`）

1. **已移除未使用的 `ACCESS_BACKGROUND_LOCATION`**：已复核 `app/src/main/AndroidManifest.xml` 与重建后的 release 合并清单（`versionCode="6"` / `versionName="1.1.1"`），确认已彻底移除 `ACCESS_BACKGROUND_LOCATION`，息屏录制仅使用 `FOREGROUND_SERVICE_LOCATION`。
2. **已补齐 UMP 4.0.0 与应用内政策/安全入口**：已在 `gradle/libs.versions.toml` 与 `app/build.gradle.kts` 接入 `user-messaging-platform:4.0.0`；`FullAccessManager.kt` 在激励广告前强制执行 UMP 同意门控并在受监管地区提供“广告隐私设置”入口；`FullAccessDialog.kt` 与 `TracksScreen.kt`（`LegalAndSafetyCard`）均已增加指向 `https://once512.github.io/privacy/goback-index.html`、`terms.html#goback` / `#goback-zh` 的链接与户外安全提示。
3. **已禁用 Android 自动备份并配置全量排除规则**：已复核 `AndroidManifest.xml` 中 `android:allowBackup="false"`，且 `backup_rules.xml` 与 `data_extraction_rules.xml`（`cloud-backup` 与 `device-transfer`）均显式排除了 `root`、`file`、`database`、`sharedpref`、`external`。
4. **待运营侧核对项**：`goback-index.html` 与 `fastlane/metadata/android/*/full_description.txt` 均已标注开发者网站 `https://sysec.cc`；仍需在发布前于 Play Console 与 AdMob 后台核对 Data safety 表单、包含广告与广告 ID 声明、前台定位服务申报、AdMob UMP 地区消息发布状态、真实交易测试，以及将 `once512/privacy` 推送至 GitHub Pages 并匿名验证线上 HTTPS 200 可达。

## 官方参考

2026-11-22 沿用核对口径：[GMA 数据披露](https://developers.google.com/admob/android/privacy/play-data-disclosure)、[Google Play 用户数据政策](https://support.google.com/googleplay/android-developer/answer/10144311?hl=en)、[Google Play 退款政策](https://support.google.com/googleplay/answer/2479637?hl=en)。
