# 云杪（手机端）隐私政策 / Privacy Policy

生效日期 / Effective date: 2026-12-20

本文档同时提供中文与英文版本。This document is provided in Chinese and English.

---

## 中文

云杪（手机端）（以下简称“本应用”）由个人开发者通过 GitHub 发布（项目地址：<https://github.com/xiaodao0702/UVC-for-vrfacetrack-and-eyetrack>）。联系方式见文末。

### 1. 我们不收集的数据

- 本应用**没有账号系统**，不要求注册或登录。
- 本应用**不收集、不上传、不出售**任何个人信息、设备标识、日志或使用统计。
- 本应用**不含**广告 SDK、分析 SDK、崩溃上报 SDK 等第三方数据采集组件。
- 本应用**不录制音频**，不申请麦克风权限。
- 本应用不会把摄像头画面发送到任何云端服务器。

### 2. 摄像头画面的处理与传输

本应用只使用你插在设备上的 **USB 摄像头（UVC）**。摄像头画面仅在本机内存中处理，并按你的配置传输到**你自己指定的局域网地址**：

- 你打开的 **HTTP MJPEG 推流端口**（默认 8080 / 8081 / 8082）：同一局域网内能访问该地址的设备可以看到画面；
- 你打开的 **云杪直连**（UDP 23302 / 23303，本地源端口 23302 / 23304 / 23305）：画面发送给同一局域网内发起心跳的云杪电脑端；
- 应用内显示的本机局域网 IP 地址，仅用于让你知道应把哪个地址告诉电脑端；该地址只在本机界面显示，不会上传。

这些传输只发生在你主动打开开关之后；关闭开关、停止采集或退出应用后即停止。

### 3. 权限用途

| 权限 | 用途 |
|---|---|
| 相机（`CAMERA` / `horizonos.permission.USB_CAMERA`） | 系统要求：用于打开外接 USB 摄像头；不会打开设备内置摄像头拍照 |
| 通知（`POST_NOTIFICATIONS`） | 采集/推流期间显示前台服务通知，便于锁屏后继续传输 |
| 网络（`INTERNET`、`ACCESS_NETWORK_STATE`、`ACCESS_WIFI_STATE`） | 局域网 HTTP 推流、云杪直连、列出本机可访问的局域网地址 |
| 唤醒锁 / 前台服务（`WAKE_LOCK`、`FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_CONNECTED_DEVICE`） | 采集期间保持 CPU/Wi‑Fi 工作，避免锁屏或切后台时中断 |

本应用不申请存储、通讯录、位置、短信、通话记录等权限。

### 4. 数据存储与删除

本应用只在本机保存少量设置（端口、所选摄像头、设备历史、开关状态等），保存在 Android 应用私有目录中。**卸载应用即全部删除**，我们不会保留任何副本，因为这些数据从未离开你的设备。

### 5. 第三方组件

本应用不包含任何第三方 SDK。它基于开源软件（Android、libusb、libuvc、libhv、libjpeg-turbo 等）构建，相关许可随仓库发布。

> 注：商店版不包含 Project Babble 面捕模型。带本机面捕 → VRChat OSC 功能的版本位于 GitHub 仓库的 `main` / `dev/vrchat-osc-facetrack` 分支，未用于本商店版本。

### 6. 政策变更与联系

如本政策发生变化，我们会在 GitHub 仓库更新本文件并修改生效日期。如有疑问、投诉或数据相关请求，请通过 GitHub Issues 联系我们：
<https://github.com/xiaodao0702/UVC-for-vrfacetrack-and-eyetrack/issues>

---

## English

Yunmiao (Mobile) (the “App”) is published by an individual developer on GitHub (<https://github.com/xiaodao0702/UVC-for-vrfacetrack-and-eyetrack>). Contact details are at the end of this document.

### 1. Data we do not collect

- The App has **no account system**; no registration or login is required.
- The App **does not collect, upload or sell** any personal information, device identifiers, logs or usage statistics.
- The App contains **no advertising, analytics or crash-reporting SDKs** or other third-party data-collection components.
- The App **does not record audio** and does not request microphone permission.
- The App never sends camera frames to any cloud server.

### 2. Camera frames

The App only uses the **USB (UVC) camera** you plug in. Frames are processed in memory on-device and transmitted only to **LAN addresses you configure yourself**:

- the **HTTP MJPEG ports** you enable (default 8080 / 8081 / 8082), reachable by devices on the same local network;
- the **Yunmiao direct link** (UDP 23302 / 23303, local source ports 23302 / 23304 / 23305), sent to the Yunmiao desktop app that announced itself on the same local network.

LAN IP addresses shown in the App are displayed locally only so you know what address to enter on your PC; they are not uploaded. Transmission only happens after you switch it on, and stops when you switch it off, stop capture, or leave the App.

### 3. Permissions

| Permission | Purpose |
|---|---|
| Camera (`CAMERA` / `horizonos.permission.USB_CAMERA`) | Required by the OS to open an external USB camera; the built-in camera is not used |
| Notifications (`POST_NOTIFICATIONS`) | Foreground-service notification while streaming |
| Network (`INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`) | LAN HTTP streaming, Yunmiao direct link, listing local addresses |
| Wake lock / foreground service (`WAKE_LOCK`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_CONNECTED_DEVICE`) | Keep CPU/Wi‑Fi active while streaming |

No storage, contacts, location, SMS or call-log permissions are requested.

### 4. Storage and deletion

The App stores only a few settings on-device (ports, selected camera, device history, switch states) in its private app storage. **Uninstalling the App deletes all of it**; we hold no copy because it never leaves your device.

### 5. Third-party components

The App bundles no third-party SDKs. It is built on open-source software (Android, libusb, libuvc, libhv, libjpeg-turbo, etc.) whose licenses ship with the repository.

> Note: the store build does not include the Project Babble face model. Versions with on-device face tracking → VRChat OSC live in the `main` / `dev/vrchat-osc-facetrack` branches of the GitHub repository and are not part of this store listing.

### 6. Changes and contact

If this policy changes, we will update this file in the GitHub repository and revise the effective date. For questions, complaints or data requests, contact us via GitHub Issues: <https://github.com/xiaodao0702/UVC-for-vrfacetrack-and-eyetrack/issues>
