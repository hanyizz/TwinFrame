# 叠景 · TwinFrame

让一张图片或一段视频贯穿安卓双屏掌机的上下屏。叠景按两块屏幕的物理尺寸分别取景，并为中间的转轴留出距离。可直接使用原厂桌面，无需 Root。

**[下载 v1.3.0 APK](https://github.com/hanyizz/TwinFrame/releases/download/v1.3.0/TwinFrame-1.3.0.apk)** · [SHA-256 校验文件](https://github.com/hanyizz/TwinFrame/releases/download/v1.3.0/TwinFrame-1.3.0.apk.sha256) · [版本说明](https://github.com/hanyizz/TwinFrame/releases/tag/v1.3.0)

首次启动跟随系统语言，点右上角「中/EN」可切换中文和英文。

## 机型与验证范围

| 机型 | 上屏 | 下屏 |
| --- | --- | --- |
| AYN Thor | 6″ · 1920×1080 | 3.92″ · 1240×1080 |
| [AYANEO Pocket DS](https://ayaneo.com.cn/article/952) | 7″ · 1920×1080 | 5″ · 1024×768 |
| [Retroid Pocket Duo](https://www.goretroid.com/products/retroid-pocket-duo-handheld) | 5.5″ · 1920×1080 | 4.5″ · 1280×960 |
| [Retroid Pocket Duo Lite / Lite Plus](https://www.goretroid.com/products/retroid-pocket-duo-lite-handheld) | 5.5″ · 1920×1080 | 4.2″ · 1280×960 |
| [ANBERNIC RG DDS](https://anbernic.com/products/rg-dds) | 4.7″ · 1200×720 | 4″ · 960×720 |
| [ANBERNIC RG DS 安卓版](https://anbernic.com/products/rgds) | 4″ · 640×480 | 4″ · 640×480 |

**AYN Thor 已实机验证。** 在 Android 13 上从 v1.0.0 覆盖升级，原双屏视频壁纸继续播放。其他六款已加入机型配置并通过裁切测试，尚未逐台实测。副屏需要系统支持独立显示和动态壁纸。Linux 版不适用。

叠景优先匹配系统型号，再根据双屏分辨率等信息推断机型。点「双屏预览」标题可核对或手动指定，应用壁纸时保存选择。不同固件可能使用不同的设备标识，建议先检查机型并使用实机预览。

## 如何使用

1. 在上屏打开「叠景」，确保下屏已开启。点「打开」导入图片或视频，也可以先用内置图片「云岫」试一下。
2. 如果素材在 Wallpaper Engine 中，长按壁纸，选择「分享文件」并发送到「叠景」。分享链接不包含壁纸文件。
3. 取景框内是两屏的实际画面，框外压暗的部分帮助判断原图边界。拖动画面，双指缩放，双击居中。各机型的转轴间距都从 20.2 mm 起步，可在 0 至 40 mm 之间调整。请根据开合角度和视角校准。建议用竖版素材，横版素材铺满两屏时会裁掉较多左右画面。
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
shasum -a 256 -c TwinFrame-1.3.0.apk.sha256
```

APK SHA-256 为 `c47c62f28123384d35341147afadc63bf4e3234abc28277f4ca2e333f2e95c30`。

本仓库用于分发安装包和使用说明。请从 [Releases](https://github.com/hanyizz/TwinFrame/releases) 下载 APK。GitHub 自动生成的归档仅含仓库文档。

---

**English** · TwinFrame spans a still image or muted looping video across two Android displays. It follows the system language on first launch. Tap **中/EN** to switch languages. Check the model under **Dual-screen preview**, adjust the hinge gap and test **Full screen** before applying. AYN Thor was tested on Android 13. The six additional device profiles have passed geometry tests. On-device verification is pending for those models. Both screens must support Android live wallpapers.
