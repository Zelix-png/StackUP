<div align="center">
<img src="StackUP.svg" width="94" alt="StackUP logo">

# StackUP

**Look closer. Keep more in focus.**

[![Download StackUP 7.4 Preview APK](https://img.shields.io/badge/Download_APK-7.4_preview-FFCB55?style=for-the-badge&labelColor=171719)](https://github.com/Zelix-png/StackUP/releases/download/v7.4-preview/StackUP-7.4.apk)

Android 10+ &nbsp; · &nbsp; 61.3 MB &nbsp; · &nbsp; Offline processing

[First shot](#your-first-stack) &nbsp; / &nbsp; [Camera modes](#choose-your-shot) &nbsp; / &nbsp; [Release notes](https://github.com/Zelix-png/StackUP/releases/tag/v7.4-preview) &nbsp; / &nbsp; [Report an issue](https://github.com/Zelix-png/StackUP/issues/new)
</div>

---

Get close enough to a flower and you can focus on the tip of a petal or the pollen behind it. **StackUP lets you capture both.** It shifts focus through the scene, aligns the frames and combines sharp areas into a single photo saved to your gallery.

## New in 7.4 Preview

**Swipe the controls, keep your place.** The viewfinder fills the available space by default. Turn on **Show full frame** to see the uncropped preview. Swipe the bottom controls to move between complete groups. The dots show your page.

**Pro Video** shows which switches are on. Tap the recording format for available frame rates. StackUP checks both standard and high-speed camera sessions and the video encoder.

| Resolution | Target frame rates |
| --- | --- |
| 1080p and 4K | 24, 30, 60, 120 fps |
| 8K | 24, 30, 60 fps |

Availability varies by lens and device. High-speed sessions use automatic exposure and focus. **More formats** opens your phone’s camera for manufacturer-specific options.

### Camera tips

- **Rotate without interrupting the preview.** The controls stay upright in portrait. Video sets the clip orientation when you start recording.
- **Tap Quality** to switch between standard and full resolution. When only one size is available, check the lens information.

**Video** opens with automatic controls. Choose your resolution and frame rate before recording. Tap **Muted** and allow microphone access if you want sound. Clips save as MP4 files in **DCIM/Camera**.

**Video → Pro** gives you control over shutter angle, ISO, white balance, focus, stabilization, codec and bitrate. Use zebras to spot bright areas and focus peaking to check sharp edges. Available combinations depend on your lens and encoder. If recording falls back to a compatible format, check resolution and sound.

**Photo → Quick settings → Focus** brings close-up and infinity into one place. Autofocus can reuse recent confirmations. Tap the **MP** button to switch native sizes, including 50 or 108 MP where Android exposes them.

### Stack options

In **Stack → Quick tools**, choose what changes between shots.

| Choose | For | How it works |
| --- | --- | --- |
| **Focus** | Petals, watch faces, tiny textures | OpenCV helps align the sweep as focus shifts. StackUP learns how long each lens takes to settle. |
| **HDR** | A bright window behind a shaded subject | Three shutter speeds capture highlights and shadows at one focus distance. Requires manual exposure support. |
| **Night** | A still scene in low light | Up to eight aligned frames combine to reduce noise. Rest the phone on a stable surface. |

### Studio

Tap the thumbnail to browse recent photos. Swipe between shots, pinch or double-tap to zoom, then choose **Share**, **Info** or **Edit**. Hold the thumbnail to open your phone’s gallery.

- Choose from 22 looks in **Quick settings → Color** or **Edit**. Browse Natural, Black & White or independent interpretations inspired by Leica, Hasselblad, Fujifilm, Canon, Nikon, Sony and Kodak.

- Try **Amber**, **Coast**, **Silver** or **Matte**. Adjust light, contrast, color and warmth, then hold the image to compare.
- Use **Noise** and **Detail** to refine texture. **Depth** softens layers away from the center focus plane of your latest focus stack.
- **Save copy** keeps your original and exports a separate PNG. **2× AI** estimates extra detail for images up to 12.5 MP. It runs on your phone.

> **Preview status** · Desktop tests passed. Phone testing is pending. [Verify your download](SHA256SUMS)

## Your first stack

1. **Find the light.** Place a textured subject near a window. Brace your phone against something steady.
2. **Choose Stack → Focus.** Start with 20 frames and standard quality. Leave AF, AI range and Shake guard on.
3. **Tap a detail.** Drag the sun beside the focus ring to adjust brightness. Press the shutter once and watch the green dots move through the areas in focus.
4. **Hold still through the sweep.** Open the Camera album when processing finishes. Zoom in and compare the nearest and farthest edges.

> Shooting handheld? Start with the 12-frame Handheld preset. For still subjects on a tripod, try Fine detail with the two-second timer.

## Choose your shot

| Mode | When to use it |
| --- | --- |
| **Photo** | Everyday shots with tap focus and quick exposure adjustments. |
| **Stack** | 10–60 focus positions with automatic or manual limits. Requires a lens with manual focus. |
| **Video** | Record in Auto or tap Pro for manual controls and monitoring tools. |
| **Pro** | Adjust ISO, shutter speed and white balance. Save RAW + JPEG where available. |

## Camera controls

- **Smoother framing.** A sliding highlight follows your zoom selection. Tap a preset, drag across the stops or pinch the viewfinder.
- **Motion handling.** During alignment and fusion, StackUP checks for locally moving areas to reduce double edges. A moving subject can still leave artifacts.
- **Lens comparison.** StackUP checks individual sensors grouped behind a shared camera. Open **Quick settings → Lens & file settings → Compare lenses** to check available cameras.

<details>
<summary><strong>Why does my 50 MP camera show 12 MP?</strong></summary>

StackUP uses the capture sizes Android makes available to the selected lens and mode. Check Photo and Stack separately. StackUP checks additional HEIC photo and Ultra HDR streams when available. The **System camera** shortcut opens the built-in camera for single shots. A phone may reserve full resolution for its built-in camera. Check the saved dimensions in Gallery to confirm the actual output.

A 24-frame stack at 50 MP can use about 1.8 GB of temporary space before final encoding. Leave extra room for the result and any originals. Large stacks also need more working memory.

</details>

<details>
<summary><strong>Install or update on Android</strong></summary>

[Download the signed APK](https://github.com/Zelix-png/StackUP/releases/download/v7.4-preview/StackUP-7.4.apk) on your phone, open the file and choose **Install** or **Update**. Grant camera access when you first open StackUP. Photos go to **DCIM/Camera**.

This preview build uses the same development signing certificate as earlier previews. The [SHA-256 checksum](SHA256SUMS) lets you check the downloaded file. This repository distributes the Android app and documentation only.

</details>

---

**Found a camera issue?** [Share a report](https://github.com/Zelix-png/StackUP/issues/new) with your phone model, Android version, lens, mode and selected resolution. Include the frame count for stacking issues. Leave personal details out of public reports.

