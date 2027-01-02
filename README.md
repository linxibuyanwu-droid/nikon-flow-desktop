# Nikon Flow 电脑端（Windows 便携伴侣版）

> **闭源发布仓库（`linxibuyanwu-droid/nikon-flow-desktop`）**：本仓库仅发布经合规剥离后的 Windows 便携安装包、校验值与第三方许可证说明，不包含源代码。

## 与「Nikon Flow 灵活色彩（Windows V5）」的区别
| 产品 | 定位 | 仓库 |
| --- | --- | --- |
| **Nikon Flow 电脑端（本仓库）** | 轻量免装 Windows 相机伴侣：PTP/IP 连接相机、实时监看、图库浏览/评级、多设备加密互传、实况照片导出、连接「灵活色彩 V5」发起显影 | `nikon-flow-desktop` |
| **Nikon Flow 灵活色彩（Windows V5）** | RAW / `.NP3` 显影工作台与跨端色彩桥服务端（Electron + C++，可同机通过 UDP `49271` 被本端自动发现） | `nikon-flow-flexible-color` |

## 当前版本
- **版本**：`v5.3.57`
- **下载包**：`NikonFlow-Portable-v5.3.57-win-x64-oss.zip`（`201391472` B）
- **ZIP SHA-256**：`85e04e550e7a225fa483c3833f723f567dd7e23244c2435f877308fad9ede9ad`
- **使用方式**：解压后双击 `启动 Nikon Flow.cmd` 或 `NikonFlow-v5.3.57.exe`（需要 Windows 10/11 x64 + .NET Framework 4.x）

## 主要特性
- 直连尼康 Z 系列 PTP/IP（AP / STA）、实时取景、触摸对焦、直方图、自定义参数磁贴布局与倒计时/间隔拍照
- 与 Android `v5.3.92+` 同账号局域网协同（默认 `GW1` 零错误兼容，Windows 端之间自动升级 `GW2` 128 MiB 流式高速通道）
- `.nflowpack` 功能包验签缓存与局域网共享（已支持 `portrait` / `watermark` / `filters` / `wl_builder`，兼容 `minAppVersionCode <= 690`）
- 局域网 UDP `49271` 自动发现灵活色彩 V5 工作台，支持 `.NP3`（含云端配方拉取）与独立 `.cube` 3D LUT（单次降维禁止伪造 `.NKSC`）与上传断点续传
- 实况照片导出（内置独立 GPLv3 `ffmpeg.exe` / `ffprobe.exe`，支持动态时长封面帧微调与音频封装）
- `PerMonitorV2` DPI 感知、Win11 Snap Layouts 原生吸附分屏、深浅色自适应主题与 GDI+ 矢量窗口控制图标

## 合规与隐私声明
- 本公开分发包**不包含**任何 Nikon 官方商业 SDK、`.NP3`/`.NCP` 预设、相机固件、私钥或未授权第三方图库（`assets/poses.zip` 已剥离；用户可在软件内自行导入合法授权的 `.nfpose` 姿势库）。
- 完整第三方许可证与 GPLv3 FFmpeg 构建来源说明见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。
- 全部文件校验见 [SHA256SUMS-oss.txt](./SHA256SUMS-oss.txt)。
- 统一下载中心：[https://linxibuyanwu-droid.github.io/](https://linxibuyanwu-droid.github.io/)

## 致谢上游项目

感谢以下开源项目与创作者（完整许可证见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)）：

- [FFmpeg](https://ffmpeg.org/) / [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)（GPLv3，实况照片视频/音频导出与探测）
- [BouncyCastle.Cryptography](https://www.bouncycastle.org/)（MIT）、[microsoft/onnxruntime](https://github.com/microsoft/onnxruntime)（MIT）
- [opencv/opencv_zoo](https://github.com/opencv/opencv_zoo)（PP-HumanSeg，Apache-2.0）
- [OpenShot/openshot-qt](https://github.com/OpenShot/openshot-qt/tree/develop/src/colors)（freshLUTs，CC0）、[t0saki/lumix-original-looks](https://github.com/t0saki/lumix-original-looks)（MIT）
- [WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30)（Z30 功能包与扩展生态协同参考；MIT / MIT-NC / Community License）
