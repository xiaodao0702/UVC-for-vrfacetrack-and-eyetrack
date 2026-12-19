# 云杪（手机端）商店文案 / Store listing copy

> 商店版（`store/quest-pico` 分支）不包含 Project Babble 面捕模型与 ONNX Runtime。
> 所有描述均避免夸大与未经证实的功能承诺。

## 基本信息 / Basic info

| 字段 | 中文 | English |
|---|---|---|
| 应用名称 / App name | 云杪 | Yunmiao |
| 副标题（可选） | USB 摄像头直推 | USB Camera Streamer |
| 包名 / Package | `com.omoai.simpleuvcstreamer` | 同左 |
| 版本 / Version | 1.0.0 (versionCode 1) | 同左 |
| 分类 / Category | 工具 / Utilities（若商店无此项：生产力 / Productivity） | Utilities (or Productivity) |
| 定价 / Pricing | 免费 | Free |
| 适用设备 / Devices | 支持 USB Host 的 Android / Horizon OS / PICO 头显与手机 | USB-Host-capable Android / Horizon OS / PICO headsets & phones |

## 简短描述（≤150 字符）/ Short description (≤150 chars)

- 中文：把外接 USB 摄像头通过局域网推到电脑：最多三路采集、HTTP 推流与云杪电脑端直连。
- English: Stream up to three USB UVC cameras to your PC over LAN — HTTP MJPEG push and the Yunmiao desktop direct link.

## 完整描述 / Long description

### 中文

云杪（手机端）把设备变成 USB 摄像头采集端：插入 UVC 摄像头，即可在局域网内低延迟推送原始 MJPEG 画面，并在顶部三个标签页中清晰管理所有功能。

**主要功能**
- 摄像头连接：最多同时采集三路 USB 摄像头，每路可单独选择设备、分辨率与帧率，支持本机预览
- 电脑连接：每路一个独立 HTTP MJPEG 端口（默认 8080 / 8081 / 8082），浏览器、VLC、ffmpeg 直接打开；按网卡列出可访问地址，点按复制
- 云杪直连：按云杪局域网协议（UDP 23302 / 23303）把画面直接发给云杪电脑端，用于面捕与眼追，三路可分别指定 左眼 / 右眼 / 嘴部 / 不发送
- 贴心的保活：前台服务、CPU/Wi‑Fi 唤醒锁、锁屏继续传输、插入摄像头自动唤起应用

**使用要求**
- 设备支持 USB Host，并连接 UVC（MJPEG）摄像头
- 手机/头显与电脑连接同一个 Wi‑Fi

**隐私**
- 无账号、无广告、无统计 SDK；画面只在你指定的局域网地址之间传输，不经过任何云端服务器
- 完整隐私政策：https://github.com/xiaodao0702/UVC-for-vrfacetrack-and-eyetrack/blob/store/quest-pico/PRIVACY.md

**提示**
- 同一台摄像头不能被多路同时占用
- 多路摄像头同时采集时对 USB 带宽要求较高，可降低分辨率/帧率

### English

Yunmiao (Mobile) turns your device into a USB camera capture station: plug in a UVC camera and stream raw MJPEG over your local network with low latency, managed from three clean top-level tabs.

**Features**
- Cameras: capture up to three USB cameras at once, each with its own device, resolution and frame rate, plus optional on-device preview
- Computer link: one independent HTTP MJPEG port per camera (default 8080 / 8081 / 8082) — open it in a browser, VLC or ffmpeg; local addresses are listed and tap-to-copy
- Yunmiao direct link: sends frames to the Yunmiao desktop app over UDP 23302 / 23303 for face and eye tracking; each of the three cameras can be assigned Left eye / Right eye / Mouth / Off
- Keep-alive: foreground service, CPU/Wi‑Fi wake locks, continue while the screen is off, auto-launch when a camera is plugged in

**Requirements**
- A USB-Host-capable device with a UVC (MJPEG) camera attached
- Phone/headset and PC on the same Wi‑Fi network

**Privacy**
- No account, no ads, no analytics SDK; frames only travel between LAN addresses you configure — never through any cloud server
- Full privacy policy: https://github.com/xiaodao0702/UVC-for-vrfacetrack-and-eyetrack/blob/store/quest-pico/PRIVACY.md

**Notes**
- A camera cannot be used by two slots at the same time
- Streaming several cameras at once needs USB bandwidth — lower resolution/frame rate if needed

## 更新说明 / What's new

- 中文：首个商店版本：三路摄像头采集、独立 HTTP MJPEG 推流端口、云杪电脑端直连。
- English: First store release: three-camera capture, per-camera HTTP MJPEG ports, and the Yunmiao desktop direct link.

## 关键词 / Keywords（若表单支持）

云杪, UVC, USB 摄像头, 摄像头推流, MJPEG, 眼追, 面捕, 局域网, 串流, Yunmiao, UVC camera, USB camera, webcam stream, MJPEG, face tracking, eye tracking, LAN streaming, VRChat

## 支持与隐私链接 / Support & privacy URLs

- 隐私政策 / Privacy policy（商店版分支）:
  `https://github.com/xiaodao0702/UVC-for-vrfacetrack-and-eyetrack/blob/store/quest-pico/PRIVACY.md`
- 支持 / Support: `https://github.com/xiaodao0702/UVC-for-vrfacetrack-and-eyetrack/issues`

> 注意：商店表单中的隐私政策 URL 必须是公开可访问的；上述 GitHub 链接在分支推送后可用（raw 地址或 GitHub Pages 也可以）。
