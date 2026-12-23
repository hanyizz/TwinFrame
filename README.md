# TwinFrame

**[简体中文](README.zh-CN.md)** · [How to use](#how-to-use) · [Device profiles](#device-profiles) · [Report an issue](https://github.com/hanyizz/TwinFrame/issues)

Turn one photo or silent looping video into a continuous wallpaper for your dual-screen Android handheld. TwinFrame uses each screen’s physical dimensions and an adjustable hinge gap to line up the image across both displays. You can keep your stock launcher.

**Free for personal, non-commercial use · No ads · Works offline · No root required**

**[Download TwinFrame v1.3.1 APK for free](https://github.com/hanyizz/TwinFrame/releases/download/v1.3.1/TwinFrame-1.3.1.apk)** · [SHA-256 checksum](https://github.com/hanyizz/TwinFrame/releases/download/v1.3.1/TwinFrame-1.3.1.apk.sha256) · [Release notes](https://github.com/hanyizz/TwinFrame/releases/tag/v1.3.1)

Requires Android 11 or later and a handheld that supports an independent second display and live wallpapers on both screens. Try the built-in **Misty Peaks** image first.

## TwinFrame or DuoFrame?

**Same wallpaper, two editing layouts.** The left image compares the two editors using Misty Peaks. The right image shows DuoFrame’s controls on the lower screen. Select either image to enlarge it.

<p align="center">
  <a href="docs/images/editor-comparison.png"><img src="docs/images/editor-comparison.png" width="49%" alt="TwinFrame shows controls beside the preview. DuoFrame dedicates the top screen to the preview." /></a>
  <a href="docs/images/duoframe-editor.png"><img src="docs/images/duoframe-editor.png" width="49%" alt="DuoFrame shows the composition above and controls for zoom, hinge gap and motion below." /></a>
</p>

Both apps support photos, video, zoom, hinge adjustment, motion effects and full-screen previews across both displays.

| Feature | TwinFrame · Free Version | DuoFrame · Paid Version |
| --- | --- | --- |
| Editor | Preview and controls share the top screen | Preview on top, controls below |
| Video sound | Silent looping video | Optional audio with its own volume control |
| When you open a game | Wallpaper stays silent | With auto-mute on, audio fades out and returns when both screens are back home |

DuoFrame can keep playing sound for selected apps. Only this optional exception list needs Android’s **Usage access** permission.

<details>
<summary>View the feature comparison and auto-mute example</summary>

<p align="center">
  <a href="docs/images/feature-comparison.png"><img src="docs/images/feature-comparison.png" width="49%" alt="TwinFrame and DuoFrame compared by editor layout, video sound, volume and auto-mute options." /></a>
  <a href="docs/images/duoframe-auto-mute.png"><img src="docs/images/duoframe-auto-mute.png" width="49%" alt="Wallpaper sound fades out when a game opens and fades back in on returning home. You can choose exceptions." /></a>
</p>

</details>

**[Get DuoFrame on Ko-fi Shop](https://ko-fi.com/s/f0483dc6a8)** · One-time purchase from US$2.99. No subscription. You can pay more if you wish.

DuoFrame installs alongside TwinFrame. To switch, import your original media again, adjust the framing and apply the wallpaper in DuoFrame. Try TwinFrame first to check that wallpaper appears on both screens.

You can also [leave a tip on Ko-fi](https://ko-fi.com/hanyizz) to support TwinFrame. A regular tip does not include a DuoFrame download.

<img width="960" height="540" alt="TwinFrame editor in English" src="https://github.com/user-attachments/assets/ce854465-0d8e-44a9-999e-4710681d2ea0" />

## How to use

1. **Choose your media.** Turn on the lower screen and open TwinFrame on the upper screen. Tap **Open** to select a photo or video. You can also use **Share file** in another app. A shared link does not include the media file.
2. **Check your device.** Tap the **Dual-screen preview** heading to check or change the detected model. TwinFrame saves your choice when you apply the wallpaper.
3. **Frame the image.** Drag to move, pinch to zoom and double-tap to center. The two frames show what will appear on each screen. Start with portrait media to avoid cropping too much from the sides.
4. **Adjust the hinge gap.** Start at 20.2 mm and adjust between 0 and 40 mm. Tap **Full screen** to check alignment at your usual viewing angle. Tap either screen to return. The editor shows a still frame. Video loops silently in full-screen preview and on the home screens.
5. **Apply the wallpaper.** Tap **Apply to both screens**. Confirm in Android the first time or after switching wallpaper services. Android may preview only the top screen. Once TwinFrame is active, you can update the wallpaper directly. To switch back, reapply the wallpaper in the other app.

TwinFrame follows your system language by default. Tap **中/EN** in the top right to choose English, Chinese or **Follow system**.

## React to motion

Tap **React to motion**, choose a mode and set the strength from 0% to 200% (default 100%). Tap **Done**, try **Full screen**, then apply. Photos and videos move across both screens together.

- **Disabled** · Keeps the framing fixed by default. Setting strength to 0% also stops movement.
- **Device Motion** · Hold the device steady as you enter the preview, then tilt it. TwinFrame uses the rotation-vector sensor when available, with gravity or accelerometer fallback. It stops listening when neither wallpaper is visible.
- **Homescreen Scrolling** · Swipe in full-screen preview to simulate changing pages. On the home screen, the effect depends on launcher support and may be invisible with only one page.

TwinFrame may zoom in slightly to leave room for movement. Motion is limited near the edges of the original image.

## Device profiles

| Device | Upper screen | Lower screen |
| --- | --- | --- |
| AYN Thor | 6″ · 1920×1080 | 3.92″ · 1240×1080 |
| AYANEO Pocket DS | 7″ · 1920×1080 | 5″ · 1024×768 |
| Retroid Pocket Duo | 5.5″ · 1920×1080 | 4.5″ · 1280×960 |
| Retroid Pocket Duo Lite / Lite Plus | 5.5″ · 1920×1080 | 4.2″ · 1280×960 |
| ANBERNIC RG DDS | 4.7″ · 1200×720 | 4″ · 960×720 |
| ANBERNIC RG DS (Android) | 4″ · 640×480 | 4″ · 640×480 |

TwinFrame includes seven Android device profiles. It checks the system model first, then screen dimensions. Firmware can report different identifiers, so verify the detected profile before applying. Linux editions are unsupported.

<sub>Tested on AYN Thor running Android 13. The other six profiles passed cropping tests and have not been verified on hardware.</sub>

## Media compatibility

- Choose a still image your device can decode, such as JPEG, PNG or static WebP. H.264 MP4 is recommended for video. The limit is 2 GiB per file.
- Compatible PKGM / PKGV packages must contain a single standalone video or image. Scenes, TEX textures, web pages, interactive effects and full library sync are unsupported.
- Both screens share one video decoder. Playback pauses when neither wallpaper is visible and starts from the beginning if Android recreates the service.

## Storage and privacy

TwinFrame requests no internet or shared-storage permissions. It contains no ads, analytics or third-party SDKs. Motion sensor readings are processed on the device and are never stored. See the [privacy policy](PRIVACY.md).

TwinFrame keeps the last saved media in private storage to restore the wallpaper after a restart. It also uses a temporary copy while editing. Tap **…** next to the media name to reload your last wallpaper or select **Clear saved media**. **Clearing removes the saved framing and restores the built-in image.** Uninstalling or clearing app data also removes local copies. Your original files stay intact.

## Verify the APK

This repository distributes the official TwinFrame APK and documentation. Get the APK from [Releases](https://github.com/hanyizz/TwinFrame/releases). GitHub’s automatic “Source code” archives contain only repository files. They do not include the app’s source code or installer.

The package name is `local.twinframe.thor`. Save the APK and checksum file in the same folder and run the following command there.

```sh
shasum -a 256 -c TwinFrame-1.3.1.apk.sha256
```

- APK SHA-256: `62420b7f490cc1b3e27566c99084b3697eda8fa76e90b30ca067f5ee6f3f1b4e`
- Signing certificate SHA-256: `d0704750262ee4c974f0686712a4babb8706290994b4abeca5edf6791b0fd407` (`CN=TwinFrame Local Release`)

Official updates will use the same signing certificate. If Android reports a signature mismatch, stop and download again from this repository.

## License and disclaimer

TwinFrame is proprietary freeware. All rights reserved. Personal, non-commercial use is permitted. You may share the unmodified official APK at no charge with its license and SHA-256 checksum. See [LICENSE](LICENSE) for terms covering modification, redistribution and commercial use.

TwinFrame is an independent app and is not affiliated with, endorsed by, or sponsored by Wallpaper Engine, Valve, Steam or any device manufacturer (including AYN, AYANEO, Retroid and ANBERNIC). Third-party names and trademarks belong to their respective owners and are used only to describe compatibility or supported hardware. Screenshots use the app's built-in Misty Peaks image.

Feedback, compatibility reports and licensing enquiries: [GitHub Issues](https://github.com/hanyizz/TwinFrame/issues).
