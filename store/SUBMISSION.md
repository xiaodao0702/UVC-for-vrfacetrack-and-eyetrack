# 云杪（手机端）上架指引 — Meta Horizon Store / PICO 商店

> 说明：开发者账号的注册、实名/企业认证、签署平台协议与"提交审核"必须由账号持有人本人在商店后台完成；
> 本文档与 `store/` 下素材已把可自动完成的准备工作做好，你只需按步骤注册并上传。
> 商店版分支：`store/quest-pico`（不含 Babble 面捕模型/ONNX Runtime）。

## 一、已完成 / 待完成

| 项目 | 状态 |
|---|---|
| 商店版代码（去 Babble/ORT，保留三路采集 + HTTP 推流 + 云杪直连） | ✅ 分支 `store/quest-pico` |
| Release 签名密钥（keystore） | ✅ 已生成，见下方"签名密钥" |
| **已签名的 Release APK** | ✅ `dist/Yunmiao-1.0.0-store-release.apk`（约 5 MB，arm64-v8a，v2 签名） |
| 技术合规：minSdk 29 / targetSdk 37（2D 应用）/ 仅 arm64 / versionCode 1 | ✅ |
| 权限精简：移除 `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`、`RECORD_AUDIO`（视频版不录麦） | ✅ |
| 商店图标 | ✅ `store/assets/icon-1024.png`（Meta 1024²）、`icon-512.png`（PICO 512²） |
| 主视觉图 Hero art 2560×1440 | ✅ `store/assets/hero-2560x1440.png`（另有 1280×720） |
| 中英文商店文案 | ✅ `store/listing.md` |
| 隐私政策 | ✅ `PRIVACY.md`（商店版分支） |
| **开发者账号注册 + 认证** | ⬜ 需你本人操作（下面有步骤） |
| **真机运行截图** | ⬜ 需你（或接上设备后由我）在头显/手机上截 3–5 张 |
| 提审（提交审核） | ⬜ 账号开通后在后台点提交 |
| PICO 中国区合规（软著 / APP 备案） | ⬜ 见 PICO 章节，按控制台要求准备 |

## 二、签名密钥（务必妥善备份）

- 位置：`E:\7项目制作\面影面捕方案\keystore\yunmiao-release.jks`
- 别名 alias：`yunmiao`
- 密码：`E:\7项目制作\面影面捕方案\keystore\keystore.properties`（`storePassword` / `keyPassword`；工程根目录的 `keystore.properties` 是供 Gradle 构建读取的同内容副本，已被 `.gitignore` 忽略，**不会**进 GitHub）
- 有效期 10000 天，RSA 2048，PKCS12
- 证书 SHA-256：`00:30:B5:C8:FC:CE:0E:54:30:C4:F3:2A:18:81:0B:64:A5:D2:90:99:15:BE:40:E6:99:84:A7:92:FD:73:93:17`（构建时 `apksigner` 输出，可在后台核对）
- ⚠️ 这是**永久身份**：以后所有更新必须用同一个 keystore 签名；丢失后无法更新已上架应用，只能换新包名重新上架。请把 `.jks` 与密码备份到离线位置（U 盘/密码管理器），不要上传到 GitHub 或聊天工具。
- CI（GitHub Release Actions）用到的 4 个 secrets 可用这个 keystore 的 Base64 值配置：`RELEASE_KEYSTORE_BASE64` / `RELEASE_STORE_PASSWORD` / `RELEASE_KEY_ALIAS`（=yunmiao）/ `RELEASE_KEY_PASSWORD`。

## 三、Meta Horizon Store（Quest 商城）

参考：Meta 官方提交清单（2026）与 `meta-quest/agentic-tools` 的 `hz-store-submit` 资料。

### 1. 注册与认证（你操作）
1. 用你的 Meta/Facebook 账号登录 <https://developers.meta.com/horizon/>，注册成为开发者；
2. 按提示完成**组织/个人验证**（Meta Horizon 要求开发者完成身份与组织认证，可能需要企业资料或身份证明，审核需要时间）；
3. 登录开发者后台 <https://developers.meta.com/vr/manage/>。

### 2. 创建应用
- 点击 **Create New App**，选择 **2D 应用**（Android 兼容应用 / 非沉浸式；本应用是平板/头显里的 2D 界面，不需要 `com.oculus.intent.category.VR`）；
- 填写应用名 **云杪**（≤30 字符）、分类（工具/生产力）、定价：免费。

### 3. 上传安装包
- 上传 `dist/Yunmiao-1.0.0-store-release.apk`（已满足：release 签名 + APK Signature v2、arm64-only、minSdk 29、targetSdk 37、versionCode 1 高于历史）；
- 技术要点：2D 应用 targetSdk 要求 34–37，minSdk 要求 29–34 → 当前 37/29 ✓。
- 若使用命令行工具，`metavr store dist upload --app-id <APP_ID> --channel ALPHA --apk <path>` 仅上传到渠道，**不会**替你完成列表与提审；正式提审仍需在后台操作。

### 4. 商店素材（直接取用）
- 应用图标：`store/assets/icon-1024.png`（1024×1024，方形无圆角）
- 主视觉图：`store/assets/hero-2560x1440.png`（文字在内 80% 安全区）
- 截图：需**真实App截图**（不能用效果图/设计稿），2D 应用按 Dashboard 的截图规格（通常是多张横屏截图）；建议截：
  1. 摄像头连接页（三路卡片采集中）
  2. 电脑连接页（三个推流地址）
  3. 面捕与眼追页（云杪直连已连接状态）
  4. 本机预览开启的画面
  5. 插入摄像头自动唤起/授权流程
- 可选项：30–60 秒宣传视频。

### 5. 列表与合规
- 应用名/简短描述/完整描述：`store/listing.md`（中英文）
- 隐私政策 URL：`https://github.com/xiaodao0702/UVC-for-vrfacetrack-and-eyetrack/blob/store/quest-pico/PRIVACY.md`（需先 push 分支公开）
- 支持 URL：仓库 Issues 页
- 完成 **IARC 内容分级问卷**（工具类，无暴力/社交内容）
- 填写 **Data Use Checkup**（声明不收集数据；只需本地网络与 USB 摄像头权限）
- 权限核对：当前 APK 权限为 CAMERA、`horizonos.permission.USB_CAMERA`、INTERNET、网络状态/Wi‑Fi 状态、WAKE_LOCK、前台服务、通知；无位置/存储/通讯录/短信/通话记录，无 `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`。

### 6. 提交审核
- 后台 **Submission** 页所有项变绿 → **Submit for Review**；
- 审核一般 1–2 周，建议在目标上线日前至少 2 周提交；
- 审核环境提示：审核员可能没有插入 USB 摄像头，应用会显示「未检测到 UVC 设备」与引导文字，属于正常空状态；如果审核要求可演示，需要后续加一个“演示/回放模式”。
- 审核通过后选择立即发布或定时发布。

## 四、PICO 商店（PICO Developer / 中国区）

参考：PICO 开发者平台文档 <https://developer-cn.picoxr.com/document/distribute/app-publish-prepare/> 与 <https://developer-cn.picoxr.com/document/distribute/app-publish-first-version/>。

### 1. 注册与认证（你操作）
1. 访问 <https://developer-cn.picoxr.com/>（中国区）或 <https://developer.picoxr.com/>（国际版）注册开发者账号；
2. 按平台要求完成**实名认证 / 企业认证**（中国大陆上架通常需要开发者主体信息；具体材料以控制台为准）；
3. 进入开发者控制台。

### 2. 创建应用并上传
- 新建应用，应用类型选 **Android 兼容应用**（2D 应用，非 OpenXR 沉浸式）；
- 上传同一个签名 APK：`dist/Yunmiao-1.0.0-store-release.apk`（PICO 设备为 arm64，minSdk 29 ✓）；
- 版本号 1.0.0 / versionCode 1。

### 3. 应用信息与素材
- 名称：云杪；图标：`store/assets/icon-512.png`（512×512）；宣传图：`store/assets/hero-2560x1440.png`（按控制台尺寸要求可再裁剪）；
- 截图：真机截图（同上 3–5 张）；
- 文案：`store/listing.md`；分类：工具/实用工具；年龄分级按问卷填写；
- 隐私政策 URL：同 Meta（GitHub 链接）；国内隐私政策建议同时在应用内可查看；
- 权限说明：USB 摄像头（相机权限用于打开外接 UVC）、通知（前台服务）、网络（局域网推流）、唤醒锁/前台服务（锁屏继续传输）；无麦克风权限。

### 4. 中国大陆上架的常见额外资料（按控制台实际要求准备）
- **APP 备案**：工信部要求在中国大陆分发的移动应用完成 APP 备案（通过云服务商/接入商备案系统办理），上架时填写备案号；
- **软件著作权登记证书（软著）**：部分类别/商店会要求（个人可申请；周期较长，建议提前准备）；
- 如仅上架 PICO 国际商店（developer.picoxr.com），一般不需要上述中国大陆备案，但需要隐私政策与合规声明。
- 这些资质我无法代办，需要你以自己的主体办理。

### 5. 提交审核
- 按控制台流程提交 → 审核 → 通过后发布/定时发布。
- 同样注意审核员可能没有 UVC 摄像头；若需要可增加演示模式或附上硬件使用说明。

## 五、审核通过前的建议

1. **真机验证**：当前 APK 只验证了编译、签名与内容，还没有在 Quest/PICO 真机上跑过（未连接设备）；提审前建议在目标头显上安装并走一遍：插入 UVC 摄像头 → 授权 → 三路采集 → HTTP/云杪直连 → 锁屏保活。确认 USB Host 在目标系统上确实可用。
2. **截图**：真机连上后可按上面 5 张清单拍摄。
3. **应用名一致性**：应用内标题已是「云杪」，与商店名一致。
4. **更新策略**：后续更新用同一 keystore 签名并提高 `versionCode`（`-PreleaseVersionCode=` / `-PreleaseVersionName=`）。
5. **重新构建命令**（本机无 vcpkg/VS 时用内置依赖副本）：
   ```powershell
   cd E:\easyuvc-build5
   .\gradlew.bat :app:assembleRelease
   ```
   产物：`app/build/outputs/apk/release/app-release.apk`。

## 六、当前 Release APK 校验信息

- 文件：`dist/Yunmiao-1.0.0-store-release.apk`
- 包名：`com.omoai.simpleuvcstreamer`，versionCode 1，versionName 1.0.0
- minSdk 29，targetSdk 37，compileSdk 37，仅 `arm64-v8a`
- APK Signature Scheme v2：已验证；证书 SHA-256 见"签名密钥"一节
- 大小约 5 MB（R8 优化后；不含 Babble 模型与 ONNX Runtime）
