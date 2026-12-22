# 叠景 · TwinFrame

让一张图片或一段视频贯穿安卓双屏掌机的上下屏。叠景按两块屏幕的物理尺寸分别取景，并为中间的转轴留出距离。可直接使用原厂桌面，无需 Root。

**免费 · 无广告 · 无网络权限**

<img width="960" height="540" alt="叠景中文编辑器" src="https://github.com/user-attachments/assets/5ea1de3e-de68-4ccc-8f8a-2e26acbc5160" />

**[下载 v1.3.1 APK](https://github.com/hanyizz/TwinFrame/releases/download/v1.3.1/TwinFrame-1.3.1.apk)** · [SHA-256 校验文件](https://github.com/hanyizz/TwinFrame/releases/download/v1.3.1/TwinFrame-1.3.1.apk.sha256) · [版本说明](https://github.com/hanyizz/TwinFrame/releases/tag/v1.3.1)

> **系统要求**：Android 11 及以上（minSdk 30），需要支持动态壁纸功能的双屏设备。AYN Thor（Android 13）已实机验证；其他机型仅通过裁切计算测试。
>
> **本仓库仅分发官方 APK 与说明文档，不包含源代码。** GitHub 自动生成的 “Source code” 归档只包含说明文档。请只从本仓库的 [Releases](https://github.com/hanyizz/TwinFrame/releases) 下载安装包。

首次启动跟随系统语言，点右上角「中/EN」可切换中文和英文。

## 支持开发

TwinFrame 免费且没有广告。如果它帮到了你，可以在 **[Ko-fi](https://ko-fi.com/hanyizz)** 请开发者喝杯咖啡，支持后续的兼容性维护与更新。

TwinFrame 会继续作为免费版本提供。计划中的进阶 Pro 版本会在准备好后另行说明；在发布前不会影响这里的免费版使用。

## 动态响应 · React to motion

在「应用到双屏」上方点「动态响应」，选择模式并调整响应强度（0% 至 200%，初始为 100%）。点「完成」后先用「实机预览」试用，再点「应用到双屏」保存。图片和视频都支持，两块屏幕共用同一个位移。

- **关闭**　默认保持原构图，升级后不会自动开启。强度为 0% 时同样保持固定。
- **设备运动**　拿稳掌机进入实机预览，再左右或前后倾斜。优先使用旋转矢量传感器，也可使用重力传感器或加速度计。两屏都隐藏时停止监听。
- **桌面滚动**　在实机预览中左右滑动模拟翻页，轻点退出。桌面上的效果依赖启动器提供壁纸滚动位置。只有一页或启动器不支持时，可能看不到移动。

开启动态响应时，叠景会在需要时稍微放大画面，为移动留出余量。画面已经靠近原图边缘时，向该方向的移动会受限。

## 机型与验证范围

| 机型 | 上屏 | 下屏 |
| --- | --- | --- |
| AYN Thor | 6″ · 1920×1080 | 3.92″ · 1240×1080 |
| [AYANEO Pocket DS](https://ayaneo.com.cn/article/952) | 7″ · 1920×1080 | 5″ · 1024×768 |
| [Retroid Pocket Duo](https://www.goretroid.com/products/retroid-pocket-duo-handheld) | 5.5″ · 1920×1080 | 4.5″ · 1280×960 |
| [Retroid Pocket Duo Lite / Lite Plus](https://www.goretroid.com/products/retroid-pocket-duo-lite-handheld) | 5.5″ · 1920×1080 | 4.2″ · 1280×960 |
| [ANBERNIC RG DDS](https://anbernic.com/products/rg-dds) | 4.7″ · 1200×720 | 4″ · 960×720 |
| [ANBERNIC RG DS 安卓版](https://anbernic.com/products/rgds) | 4″ · 640×480 | 4″ · 640×480 |

**AYN Thor 已实机验证。** 在 Android 13 上从 v1.3.0 覆盖升级，原双屏视频壁纸继续播放。其他六款已加入机型配置并通过裁切测试，尚未逐台实测。副屏需要系统支持独立显示和动态壁纸。Linux 版不适用。

叠景优先匹配系统型号，再根据双屏分辨率等信息推断机型。点「双屏预览」标题可核对或手动指定，应用壁纸时保存选择。不同固件可能使用不同的设备标识，建议先检查机型并使用实机预览。

## 如何使用

1. 在上屏打开「叠景」，确保下屏已开启。点「打开」导入图片或视频，也可以先用内置图片「云岫」试一下。
2. 如果素材来自其他壁纸应用：在该应用中使用「分享文件」或系统分享并发送到「叠景」。请使用文件分享，不要使用链接分享（链接不包含素材文件）。
3. 取景框内是两屏的实际画面，框外压暗的部分帮助判断原图边界。拖动画面，双指缩放，双击居中。各机型的转轴间距都从 20.2 mm 起步，可在 0 至 40 mm 之间调整。请根据开合角度和视角校准。建议用竖版素材，横版素材铺满两屏时会裁掉较多左右画面。
4. 点「实机预览」查看上下屏的衔接效果。点任意一屏即可返回。编辑器显示视频单帧，实机预览和桌面上静音循环播放。
5. 点「应用到双屏」。首次应用时，在系统页面确认「设置壁纸」。系统可能只预览上屏，应用后两屏都会更新。叠景已启用时可直接切换素材。

要换回其他动态壁纸，在对应应用中重新应用即可。原厂桌面的应用图标和下屏搜索框不受影响。

## 素材兼容性

- 支持系统可解码的静态图片，如 JPEG、PNG、静态 WebP。视频建议使用 H.264 MP4。单个素材上限为 2 GiB。
- 兼容部分包含单个独立视频或图片的第三方分享包（如 PKGM / PKGV）。当前不支持场景、TEX 纹理、网页、交互效果或整个壁纸库同步。
- 两屏共用视频解码器。任一屏壁纸可见时播放，两屏壁纸都隐藏时暂停。服务重建后从头播放。

## 存储与隐私

应用不请求联网或共享存储权限（安装包无任何 `uses-permission`）。应用不会收集或上传数据，也没有广告、分析统计或第三方 SDK。

为在重启后恢复壁纸，叠景在应用私有目录保留上次保存的素材，编辑新素材时另有临时副本；动态响应使用的传感器数据仅在本机实时计算，不保存。点素材右侧「…」可清除本地副本，卸载应用或清除应用数据也会删除这些副本，外部原文件不受影响。

完整说明见 **[PRIVACY.md](PRIVACY.md)**。

## 校验安装包

安装包名为 `local.twinframe.thor`。将 APK 与校验文件下载到同一目录，在 macOS 或 Linux 上运行：

```sh
shasum -a 256 -c TwinFrame-1.3.1.apk.sha256
```

- APK SHA-256：`62420b7f490cc1b3e27566c99084b3697eda8fa76e90b30ca067f5ee6f3f1b4e`
- 签名证书 SHA-256：`d0704750262ee4c974f0686712a4babb8706290994b4abeca5edf6791b0fd407`（CN=TwinFrame Local Release）

后续官方更新会继续使用同一签名证书。若系统提示签名不一致，请停止安装并从本仓库重新下载。

## 许可与免责声明

TwinFrame（叠景）是免费专有软件，**保留所有权利**。允许个人非商业使用，以及附带本许可与校验值的官方未修改 APK 原样分享；未经书面许可，禁止修改、反编译、二次打包、商业分发或预装。源码未公开。完整条款见 **[LICENSE](LICENSE)**。

叠景为独立应用，与 Wallpaper Engine、Valve、Steam 及任何设备厂商（包括 AYN、AYANEO、Retroid、ANBERNIC）均无关联，也未获其背书或赞助。文中出现的第三方名称与商标归各自权利人所有，仅用于说明兼容性或适用机型；截图中的界面使用应用内置图片「云岫」。

问题反馈、兼容性报告或授权咨询请通过 [GitHub Issues](https://github.com/hanyizz/TwinFrame/issues) 联系。

---

## English

TwinFrame spans a still image or muted looping video across both screens of dual-screen Android handhelds. It frames each display using the physical panel sizes and leaves room for the hinge gap. Works with the stock launcher; no root required.

**Free · No ads · No network permission**

<img width="960" height="540" alt="TwinFrame editor in English" src="https://github.com/user-attachments/assets/ce854465-0d8e-44a9-999e-4710681d2ea0" />

**[Download v1.3.1 APK](https://github.com/hanyizz/TwinFrame/releases/download/v1.3.1/TwinFrame-1.3.1.apk)** · [SHA-256 checksum](https://github.com/hanyizz/TwinFrame/releases/download/v1.3.1/TwinFrame-1.3.1.apk.sha256) · [Release notes](https://github.com/hanyizz/TwinFrame/releases/tag/v1.3.1)

Requirements: **Android 11 or later** (minSdk 30) and a dual-screen device with live wallpaper support. AYN Thor (Android 13) has been tested on device; the other six profiles have passed crop-calculation tests only. This repository distributes the official APK and documentation only — **no source code is published**. Please download only from [Releases](https://github.com/hanyizz/TwinFrame/releases).

### Support development

TwinFrame is free and has no ads. If you find it useful, you can support development on **[Ko-fi](https://ko-fi.com/hanyizz)**. A separate Pro edition is planned and will be announced when ready; this free edition will remain available.

### React to motion

Open **React to motion** above **Apply to both screens**, choose a mode and adjust strength from 0% to 200% (default 100%). Tap **Done**, test in **Full screen**, then apply. Still images and videos are both supported; both screens share one displacement.

- **Off** — keeps the original framing (default; also fixed at 0%).
- **Device Motion** — tilt the device in full-screen preview. Uses the rotation-vector sensor, with gravity/accelerometer fallback; stops when both screens are hidden.
- **Homescreen Scrolling** — swipe left/right in full-screen preview. Desktop scrolling depends on launcher support.

Motion may slightly zoom the image to leave room for movement; movement toward an edge is limited when the image is already near that edge.

### Supported devices

| Device | Upper screen | Lower screen |
| --- | --- | --- |
| AYN Thor | 6″ · 1920×1080 | 3.92″ · 1240×1080 |
| AYANEO Pocket DS | 7″ · 1920×1080 | 5″ · 1024×768 |
| Retroid Pocket Duo | 5.5″ · 1920×1080 | 4.5″ · 1280×960 |
| Retroid Pocket Duo Lite / Lite Plus | 5.5″ · 1920×1080 | 4.2″ · 1280×960 |
| ANBERNIC RG DDS | 4.7″ · 1200×720 | 4″ · 960×720 |
| ANBERNIC RG DS (Android) | 4″ · 640×480 | 4″ · 640×480 |

TwinFrame detects the model first by system name and then by screen metrics. Tap the **Dual-screen preview** title to check or choose a model manually; the choice is saved when you apply the wallpaper. Firmware may report different identifiers, so check the model and use full-screen preview first. The lower screen must support independent displays and live wallpapers. Linux editions are not supported.

### How to use

1. Open TwinFrame on the upper screen and make sure the lower screen is on. Tap **Open** to import an image or video, or try the built-in **Misty Peaks** image first.
2. If the media comes from another wallpaper app, use that app's **Share file** (or system share) action to send it to TwinFrame. Link sharing does not include the media file.
3. The two frames show what will appear on the screens; the dimmed area outside helps you judge the source edges. Drag to move, pinch to zoom, double-tap to center. Hinge gap starts at 20.2 mm for every profile and can be adjusted from 0 to 40 mm. Portrait media is recommended; landscape media is cropped at the sides to fill both screens.
4. Tap **Full screen** to preview the transition across both screens; tap either screen to exit. The editor shows a video frame; previews and the desktop loop the video muted.
5. Tap **Apply to both screens** and confirm in the system wallpaper screen. Android may preview only the upper screen; both screens update after confirmation. Tap **…** next to the media name to clear saved copies.

To switch back to another live wallpaper, apply it again from that app. The stock launcher icons and lower-screen search bar stay unchanged.

### Compatibility

- Supports system-decodable still images such as JPEG, PNG and static WebP; H.264 MP4 is recommended for video. Maximum file size: 2 GiB.
- Imports a single standalone video or image from compatible third-party shared packages (such as PKGM / PKGV). Scenes, TEX textures, web pages, interactive effects and full wallpaper-library sync are not supported.
- Both screens share one video decoder: playback runs while either wallpaper is visible and pauses when both are hidden. Playback restarts from the beginning after service recreation.

### Storage and privacy

TwinFrame requests no permissions at all (the APK contains no `uses-permission` entries), including no internet, sensor or shared-storage permission. It does not collect or upload data and contains no ads, analytics or third-party SDKs.

The last saved media is kept in the app's private storage so the wallpaper can be restored after a restart; an extra temporary copy is used while editing. Motion sensor readings are processed locally in real time and are not stored. Use **…** to clear local copies; clearing app data or uninstalling also removes them. Your original files are never modified. See **[PRIVACY.md](PRIVACY.md)** for details.

### Verify the APK

Package name: `local.twinframe.thor`. Download the APK and checksum file into the same folder, then run:

```sh
shasum -a 256 -c TwinFrame-1.3.1.apk.sha256
```

- APK SHA-256: `62420b7f490cc1b3e27566c99084b3697eda8fa76e90b30ca067f5ee6f3f1b4e`
- Signing certificate SHA-256: `d0704750262ee4c974f0686712a4babb8706290994b4abeca5edf6791b0fd407` (`CN=TwinFrame Local Release`)

Official updates will use the same signing certificate. If Android reports a signature mismatch, stop and download again from this repository.

### License and disclaimer

TwinFrame is free proprietary software. **All rights reserved.** Personal, non-commercial use is permitted, and unmodified official APKs may be shared with this license and checksum included. Modification, decompilation, repackaging, commercial distribution or preinstallation requires written permission. Source code is not published. See **[LICENSE](LICENSE)** for the full terms.

TwinFrame is an independent app and is not affiliated with, endorsed by, or sponsored by Wallpaper Engine, Valve, Steam or any device manufacturer (including AYN, AYANEO, Retroid and ANBERNIC). Third-party names and trademarks belong to their respective owners and are used only to describe compatibility or supported hardware. Screenshots use the app's built-in Misty Peaks image.

Feedback, compatibility reports and licensing enquiries: [GitHub Issues](https://github.com/hanyizz/TwinFrame/issues).
