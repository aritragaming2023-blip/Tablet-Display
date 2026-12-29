# Portrait display and touch setup

This guide covers a Windows PC streaming to an Android tablet in portrait. The
Windows app now rotates portrait GPU-capture frames into the tablet's portrait
pixel layout before encoding. Touch fractions stay mapped to the same Windows
desktop coordinates, so the picture and touch targets line up.

## Runtime requirements

- Windows 10 or 11 x64, with the virtual display target already available to
  Second Monitor.
- Second Monitor for Windows and the Android companion app (APK 1.2 or newer).
- A USB data connection, Android USB debugging enabled, and the tablet
  authorized in ADB.
- Android Platform Tools (`adb`).
- FFmpeg 6.0 or newer with the `ddagrab` filter and the selected hardware
  encoder. Intel systems using Quick Sync need `h264_qsv`.
- .NET 10 Desktop Runtime for the Windows release build.

The installer can offer to install missing dependencies through winget. The
dependency task is optional; existing installations do not need to reinstall
drivers or other working tools.

## Build requirements

- .NET 10 SDK for the Windows app.
- Inno Setup 7 to build the Windows installer.
- For an Android release APK: a JDK, Android SDK Platform 37, Build-Tools
  36.0.0, and the original signing key. The signing key is deliberately not
  stored in this repository.

FFmpeg, ADB, the signing key, and compiled installers are not vendored in the
source repository. Use the project's release build script to package the
verified tablet APK and Windows app.

## Portrait setup

1. Connect and authorize the tablet over USB. Confirm ADB sees exactly the
   intended device:

   ```powershell
   adb devices
   adb shell wm size
   adb shell dumpsys input
   ```

   For an 800 × 1280 tablet in portrait, `wm size` should report 800x1280 and
   `dumpsys input` should report `SurfaceOrientation: 0`.

2. In Windows Display Settings, select the Second Monitor virtual display,
   set its orientation to **Portrait**, and choose **800 × 1280 at 60 Hz** if
   that mode is available. Keep the display connected and extended.

3. In Second Monitor, select that display and set **800 × 1280**, **60 FPS**,
   GPU capture, and the available low-latency encoder. On an Intel UHD 620,
   the tested path is `h264_qsv`.

4. Leave **Display only (disable input)** off. Keep touch-screen input enabled.
   In the Android app, enable **Portrait orientation**. Restart streaming after
   changing display or tablet orientation.

5. Open **Tablet and tools → Touch tools → Test Windows touch**. Tap the
   center and all four corner circles on the tablet. The green mark and desktop
   coordinate readout should follow each tap in the matching place. A tap on
   **End test** at the tablet's upper-left corner should close the PC test.

## What this build changes

Desktop Duplication normally exposes the rotated virtual display as a
1280 × 800 landscape scanout, while Windows and Android use an 800 × 1280
portrait desktop. During a display-mode transition it can briefly return a
portrait-sized frame. The GPU-capture path now transposes only landscape
frames, passes portrait frames through, and scales both cases to the configured
800 × 1280 output before converting to NV12 for Quick Sync. This keeps a brief
mode transition from rotating the tablet image. Standard GDI capture is
already in desktop orientation and is not rotated.

On the Intel Quick Sync path, frame rotation adds CPU pixel work after the
existing GPU readback. It does not eliminate capture, encode, USB, decode, or
display work, and it cannot guarantee zero gaming impact. Check the app's live
FPS and skipped-frame readings while gaming to measure the effect on your PC.
