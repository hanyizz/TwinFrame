# 叠景 · TwinFrame

**[English](README.md)** · [使用说明](#如何使用) · [机型与验证范围](#机型与验证范围) · [问题反馈](https://github.com/hanyizz/TwinFrame/issues)

用一张照片或一段静音循环视频，做一幅贯穿安卓双屏掌机上下屏的壁纸。叠景根据两块屏幕的物理尺寸分别取景，还能调整转轴间距，让画面在两屏之间自然衔接。无需更换原厂桌面。

**个人非商业使用免费 · 无广告 · 离线运行 · 无需 Root**

**[免费下载 TwinFrame v1.3.1 APK](https://github.com/hanyizz/TwinFrame/releases/download/v1.3.1/TwinFrame-1.3.1.apk)** · [SHA-256 校验文件](https://github.com/hanyizz/TwinFrame/releases/download/v1.3.1/TwinFrame-1.3.1.apk.sha256) · [版本说明](https://github.com/hanyizz/TwinFrame/releases/tag/v1.3.1)

需要 Android 11 及以上版本，且系统支持副屏独立显示和双屏动态壁纸。建议先用内置图片「云岫」在自己的掌机上试用。

## TwinFrame 和 DuoFrame 有什么区别？

**同一张「云岫」，两种编辑方式。** 左图对比两款应用的上屏，右图展示 DuoFrame 如何把控件移到下屏。点击图片可放大。

<p align="center">
  <a href="docs/images/editor-comparison.png"><img src="docs/images/editor-comparison.png" width="49%" alt="左侧为 TwinFrame，上屏同时显示预览和控件。右侧为 DuoFrame，上屏专用于预览。" /></a>
  <a href="docs/images/duoframe-editor.png"><img src="docs/images/duoframe-editor.png" width="49%" alt="DuoFrame 双屏编辑器，上屏查看构图，下屏调整缩放、转轴间距和动态响应。" /></a>
</p>

两款应用都支持双屏图片和视频壁纸、缩放、转轴间距校准、动态响应和双屏实机预览。

| 功能 | 叠景 TwinFrame · 免费版 | 双景 DuoFrame · 付费版 |
| --- | --- | --- |
| 编辑时 | 上屏同时显示预览和控件 | 上屏看构图，下屏调参数 |
| 视频声音 | 静音循环 | 可播放原声，单独调节壁纸音量 |
| 打开游戏时 | 壁纸始终静音 | 开启自动静音后，声音淡出，双屏回到桌面后淡入 |

DuoFrame 还可为指定应用设置自动静音例外。只有这项可选功能需要 Android 的「使用情况访问」权限。

<details>
<summary>查看完整功能对比和自动静音示意图</summary>

<p align="center">
  <a href="docs/images/feature-comparison.png"><img src="docs/images/feature-comparison.png" width="49%" alt="TwinFrame 免费版与 DuoFrame 付费版的功能对照，包括编辑布局、视频原声、音量和自动静音。" /></a>
  <a href="docs/images/duoframe-auto-mute.png"><img src="docs/images/duoframe-auto-mute.png" width="49%" alt="打开游戏时壁纸声音淡出，双屏回到桌面后淡入。可为指定应用设置例外。" /></a>
</p>

</details>

**[在 Ko-fi Shop 购买 DuoFrame](https://ko-fi.com/s/f0483dc6a8)** · US$2.99 起，一次购买，无需订阅，可自愿多付。

DuoFrame 是独立应用，可与 TwinFrame 同时安装。切换时需要重新导入原素材、调整构图并应用壁纸。购买前建议先用免费版确认双屏显示正常。

如果只想支持 TwinFrame 的开发，可以[在 Ko-fi 自愿打赏](https://ko-fi.com/hanyizz)。普通打赏不包含 DuoFrame 下载。

<img width="960" height="540" alt="叠景中文编辑器" src="https://github.com/user-attachments/assets/5ea1de3e-de68-4ccc-8f8a-2e26acbc5160" />

## 如何使用

1. **选择素材。** 开启下屏，在上屏打开叠景。点「打开」选择图片或视频，也可以从相册或其他应用选择「分享文件」发送给叠景。分享链接不包含素材文件。
2. **核对机型。** 点「双屏预览」标题，检查自动识别的机型，必要时手动选择。应用壁纸时会保存选择。
3. **调整构图。** 拖动素材、双指缩放、双击居中。两个取景框内的画面会显示在桌面上。横版素材铺满两屏时，左右两侧通常会被裁去较多，建议先试竖版素材。
4. **校准转轴。** 「转轴间距」默认 20.2 mm，可在 0 至 40 mm 之间调整。点「实机预览」，从平时使用的角度观察斜线或主体在转轴处是否连贯。轻点任一屏返回。编辑器显示视频单帧，实机预览和桌面会静音循环播放。
5. **应用壁纸。** 点「应用到双屏」。首次使用或切换壁纸服务后，在 Android 系统页面确认「设置壁纸」。系统预览可能只显示上屏。叠景已启用时可直接更新。要换回其他动态壁纸，请在对应应用中重新应用。

首次启动跟随系统语言。点右上角「中/EN」可选择「跟随系统」、中文或英文。

## 动态响应

点「动态响应」，选择模式并调整强度（0% 至 200%，默认 100%）。点「完成」，用「实机预览」试用，满意后点「应用到双屏」。图片和视频都支持，两屏画面会一起移动。

- **关闭** · 默认保持原构图。强度为 0% 时画面也保持固定。
- **设备运动** · 拿稳掌机进入预览，再向左右或前后倾斜。优先使用旋转矢量传感器，也可使用重力传感器或加速度计。两屏壁纸都不可见时停止监听。
- **桌面滚动** · 在预览中左右滑动模拟翻页。实际效果取决于启动器是否提供滚动位置。桌面只有一页时可能看不到移动。

叠景会按需稍微放大画面，为移动留出余量。靠近原图边缘时，向该方向的移动会受限。

## 机型与验证范围

| 机型 | 上屏 | 下屏 |
| --- | --- | --- |
| AYN Thor | 6″ · 1920×1080 | 3.92″ · 1240×1080 |
| [AYANEO Pocket DS](https://ayaneo.com.cn/article/952) | 7″ · 1920×1080 | 5″ · 1024×768 |
| [Retroid Pocket Duo](https://www.goretroid.com/products/retroid-pocket-duo-handheld) | 5.5″ · 1920×1080 | 4.5″ · 1280×960 |
| [Retroid Pocket Duo Lite / Lite Plus](https://www.goretroid.com/products/retroid-pocket-duo-lite-handheld) | 5.5″ · 1920×1080 | 4.2″ · 1280×960 |
| [ANBERNIC RG DDS](https://anbernic.com/products/rg-dds) | 4.7″ · 1200×720 | 4″ · 960×720 |
| [ANBERNIC RG DS 安卓版](https://anbernic.com/products/rgds) | 4″ · 640×480 | 4″ · 640×480 |

叠景内置七款机型配置，优先匹配系统型号，再根据双屏分辨率等信息推断。不同固件可能使用不同的设备标识。仅适用于 Android 设备。

<sub>已在 AYN Thor（Android 13）上实测。其他六款机型已通过裁切计算测试，尚未逐台实测。</sub>

## 素材兼容性

- 支持系统可解码的静态图片，如 JPEG、PNG、静态 WebP。视频建议使用 H.264 MP4。单个素材上限为 2 GiB。
- 兼容部分包含单个独立视频或图片的第三方分享包（如 PKGM / PKGV）。当前不支持场景、TEX 纹理、网页、交互效果或整个壁纸库同步。
- 两屏共用视频解码器。任一屏壁纸可见时播放，两屏壁纸都隐藏时暂停。服务重建后从头播放。

## 存储与隐私

TwinFrame 不申请联网或共享存储权限，不含广告、分析统计或第三方 SDK。传感器数据只在本机实时处理，不保存。详见[隐私政策](PRIVACY.md)。

为在重启后恢复壁纸，应用会在私有目录保留上次保存的素材，编辑时另有临时副本。点素材右侧的「…」可重新载入上次保存的壁纸，或选择「清除叠景保存的素材」。**清除会同时移除已保存的构图，并恢复内置图片。** 清除应用数据或卸载也会删除本地副本。外部原文件不受影响。

## 校验安装包

本仓库仅提供 TwinFrame 的官方 APK 和说明文档。请从 [Releases](https://github.com/hanyizz/TwinFrame/releases) 下载 APK。GitHub 自动生成的 “Source code” 归档只包含仓库文件，不含应用源码或安装包。

包名为 `local.twinframe.thor`。将 APK 与校验文件放在同一目录，在该目录运行以下命令。

```sh
shasum -a 256 -c TwinFrame-1.3.1.apk.sha256
```

- APK SHA-256：`62420b7f490cc1b3e27566c99084b3697eda8fa76e90b30ca067f5ee6f3f1b4e`
- 签名证书 SHA-256：`d0704750262ee4c974f0686712a4babb8706290994b4abeca5edf6791b0fd407`（CN=TwinFrame Local Release）

后续官方更新会继续使用同一签名证书。若 Android 提示签名不一致，请停止安装并从本仓库重新下载。

## 许可与免责声明

TwinFrame（叠景）是免费专有软件，保留所有权利。允许个人非商业使用。免费分享官方 APK 时，请保持安装包原样，并附上许可和 SHA-256 校验值。修改、再分发、商用等限制详见 [LICENSE](LICENSE)。

叠景为独立应用，与 Wallpaper Engine、Valve、Steam 及任何设备厂商（包括 AYN、AYANEO、Retroid、ANBERNIC）均无关联，也未获其背书或赞助。文中出现的第三方名称与商标归各自权利人所有，仅用于说明兼容性或适用机型；截图中的界面使用应用内置图片「云岫」。

问题反馈、兼容性报告或授权咨询请通过 [GitHub Issues](https://github.com/hanyizz/TwinFrame/issues) 联系。
