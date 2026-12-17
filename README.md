# 叠景 · TwinFrame

让一张图片或一段视频贯穿 AYN Thor 的上下屏。叠景按两块屏幕的物理尺寸分别取景，并为中间的转轴留出距离。可直接使用原厂桌面，无需 Root。

**[下载 v1.0.0 APK](https://github.com/hanyizz/TwinFrame/releases/download/v1.0.0/TwinFrame-1.0.0.apk)** · [SHA-256 校验文件](https://github.com/hanyizz/TwinFrame/releases/download/v1.0.0/TwinFrame-1.0.0.apk.sha256) · [版本说明](https://github.com/hanyizz/TwinFrame/releases/tag/v1.0.0)

已在运行 Android 13 的 AYN Thor 上测试。应用界面为简体中文。

## 如何使用

1. 在上屏打开「叠景」，确保下屏已开启。点「选择文件」导入图片或视频，也可以先用内置图片「云岫」试一下。
2. 如果素材在 Wallpaper Engine 中，长按壁纸，选择「分享文件」并发送到「叠景」。分享链接不包含壁纸文件。
3. 在预览区拖动画面，双指缩放，双击居中。转轴间距默认按 20.2 mm 估算，可在 0 至 40 mm 之间调整。建议用竖版素材，横版素材铺满两屏时会裁掉较多左右画面。
4. 点「实机预览」查看上下屏的衔接效果。点任意一屏即可返回。编辑器显示视频单帧，实机预览和桌面上静音循环播放。
5. 点「应用到双屏」。首次应用时，在系统页面确认「设置壁纸」。系统可能只预览上屏，应用后两屏都会更新。叠景已启用时可直接切换素材。

要恢复 Wallpaper Engine 壁纸，在 Wallpaper Engine 中重新应用即可。原厂桌面的应用图标和下屏搜索框不受影响。

## 素材兼容性

- 支持系统可解码的静态图片，如 JPEG、PNG、静态 WebP。视频建议使用 H.264 MP4。单个素材上限为 2 GiB。
- 兼容部分含独立视频或图片的 Wallpaper Engine 分享包。当前不支持场景、TEX 纹理、网页、交互效果或整个壁纸库同步。
- 两屏共用视频解码器。任一屏壁纸可见时播放，两屏壁纸都隐藏时暂停。服务重建后从头播放。

## 存储与隐私

应用不请求联网或共享存储权限。为在重启后恢复壁纸，叠景在应用私有目录保留上次保存的素材，编辑新素材时另有临时副本。点素材右侧「…」可清除本地副本，外部原文件不受影响。

## 校验安装包

安装包名为 `local.twinframe.thor`。将 APK 与校验文件下载到同一目录，在 macOS 或 Linux 上运行以下命令。

```sh
shasum -a 256 -c TwinFrame-1.0.0.apk.sha256
```

APK SHA-256 为 `f8d22957e728c5faeb3328e4cfc5546bc0d5e51e98cd27cf44b8dd1dc280d6cd`。

本仓库用于分发安装包和使用说明。请从 [Releases](https://github.com/hanyizz/TwinFrame/releases) 下载 APK。GitHub 自动生成的归档仅含仓库文档。

---

**English** · TwinFrame spans a photo or a muted looping video across both AYN Thor displays using the stock launcher. It offers adjustable hinge spacing, pan and zoom, and a full-screen preview. Open a local file or use **Share file** in Wallpaper Engine to send a compatible standalone video or image. Scene and interactive wallpapers are unsupported. The app UI is in Simplified Chinese.
