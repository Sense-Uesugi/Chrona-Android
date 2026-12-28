# Chrona for Android · Keep a map of your travels

Import past trips from GPX or CSV files, record a new route on your phone and return to it by date. You can take each trip to [Chrona for desktop](DESKTOP.md) to build a map of the places you’ve visited over the years.

[简体中文](README.md) · [Download ARM64 APK](https://github.com/Sense-Uesugi/Chrona-Android/releases/download/v1.11.0-preview.1/Chrona-1.11.0-android-arm64-preview.apk) · [Checksums](DOWNLOAD.md) · [Windows](https://github.com/Sense-Uesugi/Chrona-Windows) · [Release notes](https://github.com/Sense-Uesugi/Chrona-Android/releases/tag/v1.11.0-preview.1) · [Version notes](guide/version.md) · [Feedback](CONTRIBUTING.md)

**Android 1.11.0 is a closed-source trial for ARM64 phones.** The APK uses a preview signing key. It has not been tested on an ARM64 phone. If version 1.11.0 already works for you, keep it. Cancel installation if asked to uninstall the existing app. Please don’t redistribute the installer or project materials without permission. See the [trial terms](TERMS.md). The interface and linked guides are in Chinese.

**Keep your original files.** The phone and computer have separate libraries with no automatic sync. Android has no full-library backup or restore yet. Uninstalling or clearing app storage deletes the phone library and drafts. Keep your usual recording method for important trips. Long screen-off sessions and battery use still need testing on physical phones.

## Import a trip you know

Tap **导入** (Import) and choose a file. Import and replay work without location permission.

- **GPX** — Check the trips, segments and points in the preview. Tap **导入到资料库** (Import into library) to save.
- **CSV** — Confirm that the source uses WGS84. Check the longitude, latitude and time columns and the time units. Tap **生成样本预览** (Preview sample), check a familiar point and choose **完整校验此文件** (Validate entire file). After validation, tap **保存到资料库** (Save to library).

Cancel before saving if you only want to preview the file. Once saved, a trip can be hidden but its original file stays in the library. To browse by day, tap **设置回顾时区** (Set review time zone), choose the time zone for the library and tap **保存回顾时区** (Save). Until then, times appear in UTC and calendar filters are unavailable.

## Try a short walk

1. Tap **记录** (Record) and **授权精确位置** (Allow precise location). Choose precise location while using the app. Tap **单次定位** to see your position once. This does not save a point.
2. Keep the default three-second interval. Tap **开始记录** (Start recording) and wait for the point count to rise. Locking the screen or switching apps can leave recording active. To stop collecting points, tap **暂停记录** (Pause) or **结束并保存** (Finish and save).
3. If you pause along the way, tap **继续记录** (Resume) when you’re ready. Leave at least two points on each side of a pause so you can import both segments later. If recording was interrupted, reopen **记录** to check your draft before doing anything else.
4. Save the walk. Scroll down in the trip details and choose **取回原始文件** to keep the original CSV. Use **导出所属行程 GPX** to take the whole trip to a computer. Both files can reveal precise locations and times.

<p align="center">
  <a href="images/record.png"><img src="images/record.png" alt="A walk in progress, from an orange starting point to a blue marker" width="31%"></a>
  <a href="images/resume.png"><img src="images/resume.png" alt="After the pause, the line starts again on the left, leaving a gap at the top" width="31%"></a>
  <a href="images/saved.png"><img src="images/saved.png" alt="Saved trip with 99 points covering 422 metres" width="31%"></a>
</p>

The screenshots show a fictional walk on an Android emulator. The gap in the middle picture marks a pause. [Recording and draft recovery](guide/record.md) · [Transfer a trip to your computer](guide/export.md)

## Explore the sample without sharing your location

To see how a paused walk looks after import, preview [two-parts.gpx](examples/two-parts.gpx). You’ll see **one trip, two segments and 99 points**. Tap **取消** (Cancel) to leave without saving. After import, the first segment opens with 80 points. Look under **轨迹** (Tracks) for **第 2 段** (Segment 2) and the remaining 19 points. [See the screenshots](guide/example.md#在手机上打开这份-gpx)

The default map works locally. Optional online maps send requests for the area you view. Submitting an online place search sends the query and your service key to MapTiler. [Privacy](PRIVACY.md) · [Map services and credits](MAPS.md)

**Transferring a GPX file.** A single segment with only one point will block the entire import. Keep the original recording and CSV as well as the GPX. The importer accepts up to 200 segments per file.

## How to help

Tell us which step was confusing or whether the point count kept rising while the screen was locked. Include the app and Android versions if you know them. **Keep real routes, location screenshots, logs and keys private.** Refer to the fictional sample by name. [Feedback guide](CONTRIBUTING.md) · [Report a security issue privately](SECURITY.md)
