[手机首页](README.md) / 试用包

# Android 1.15.2 · 下载与安装

适合在 **ARM64 安卓手机** 上导入旧记录、主动记录一趟旅行，再导出到电脑。沿用首发 APK 的应用标识和试用签名，版本码从 `1011000` 提升到 `1015002`。请先查看下方注意事项。

## 安装前先保护旧资料

- 从 1.11.0 更新时请保留旧应用，尝试直接覆盖。首发版与本版只做了包级对照，尚未在 ARM64 实体手机上直接升级。已装相同的 1.15.2 预览包无需重复安装。
- 使用旧版时，先结束并保存进行中的记录，另存[导入原件和重要 GPX](guide/export.md)。手机暂不支持整库备份恢复，备注和标签请另留副本。新版会转换较早版本的录制草稿，请先保存旧草稿，勿依赖降级找回。
- 请核对来源与签名。仅在系统识别为更新且没有冲突时按需继续。若提示卸载、清除数据或签名不兼容，请取消，保留原应用和资料。**卸载或清除存储会丢失本机资料和草稿。** 不要为试装关闭设备保护。

## 下载手机预览版

[**下载 ARM64 APK · 36.75 MiB**](https://github.com/Sense-Uesugi/Chrona-Android/releases/download/v1.15.2-preview.1/Chrona-1.15.2-android-arm64-preview.apk) · [GitHub 发布页](https://github.com/Sense-Uesugi/Chrona-Android/releases/tag/v1.15.2-preview.1) · [文件校验表](https://github.com/Sense-Uesugi/Chrona-Android/releases/download/v1.15.2-preview.1/SHA256SUMS.txt)

请选 `Chrona-1.15.2-android-arm64-preview.apk`。GitHub 自动生成的 **Source code** 压缩包只有文档和示例，无法安装到手机。

## 第一次打开

1. 面向 ARM64，最低系统版本为 Android 7.0。地图需要支持 WebGL 2 的现代系统 WebView。最低安装版本不代表在每部设备上都能流畅运行。
2. 在自己的设备上核对这份 APK 的来源和摘要，阅读[试用条款](TERMS.md)，再按系统提示安装。安装失败时保留提示文字，去除个人信息后[反馈](CONTRIBUTING.md)。
3. 先设置回顾时区。[选择一份自己的 GPX 或 CSV](README.md#把以前的路线放到地图上)，查看旧轨迹不需要定位权限。保存前能取消，保存后会留存完整原件，暂不能永久删除单趟行程。
4. 要[记下新路线](guide/record.md)，点 **记录**，按需授权精确位置。点 **开始记录** 后查看点数，抵达后记得 **结束并保存**。锁屏、切换应用或关闭页面不一定会停止记录。[位置与隐私](PRIVACY.md)

## 核对这份文件

**36.75 MiB**　38,539,592 字节

文件名为 `Chrona-1.15.2-android-arm64-preview.apk`。

SHA-256

`46145742551c24845582a9e52f86db90bbab1fb950604990390aab291e372630`

在下载文件所在目录打开 Windows PowerShell，执行下面一行。使用其他设备时，可用可信的本地 SHA-256 校验工具检查安装包，无需上传文件。

把输出的 64 位摘要与上面逐位比对，字母大小写不影响结果。如果不一致，请停止使用。校验只说明文件是否相同，仍需确认来源。

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\Chrona-1.15.2-android-arm64-preview.apk').Hash
```

应用标识为 `app.lifemap.desktop`，版本码 `1015002`。试用签名证书的 SHA-256 指纹如下，它与上面用于核对整份 APK 的摘要用途不同。

`438F37BB1458695A77F4304B10643C3B9B2DE3B5824DF0D1D721A4F16A7A33CD`

## 验证范围

已核对 ARM64 包的架构、签名、标识、版本、权限与界面资源。配套的 Android 15 x86_64 模拟器从 1.14.0 更新到本版后，保留了虚构行程和显示设置。刚启动时自动查找控件有时超时。**未验证 ARM64 真机安装、覆盖升级、锁屏续航和读屏操作。** 重要行程请保留原来的记录方式。[已测范围与限制](guide/version.md)

## 资料与校验附件

只用软件时下载上面的主程序包即可。示例完全可选，拿到自己的 GPX 或 CSV 就可以开始。示例文件和第三方源码包沿用首发版本，文件名或说明可能保留当时的版本号。公开试用范围见[试用条款](TERMS.md)。

- Android 第三方软件声明　[`Chrona-1.15.2-Android-THIRD-PARTY-NOTICES.txt`](https://github.com/Sense-Uesugi/Chrona-Android/releases/download/v1.15.2-preview.1/Chrona-1.15.2-Android-THIRD-PARTY-NOTICES.txt)
- 第三方 MPL 组件源码　[`Third-party-MPL-2.0-sources-Windows-1.12.0-Android-1.11.0.zip`](https://github.com/Sense-Uesugi/Chrona-Android/releases/download/v1.15.2-preview.1/Third-party-MPL-2.0-sources-Windows-1.12.0-Android-1.11.0.zip)
- 可选示例文件合集　[`Chrona-sample-trips.zip`](https://github.com/Sense-Uesugi/Chrona-Android/releases/download/v1.15.2-preview.1/Chrona-sample-trips.zip)
- 以上四份文件（含主程序包）的 SHA-256 清单　[`SHA256SUMS.txt`](https://github.com/Sense-Uesugi/Chrona-Android/releases/download/v1.15.2-preview.1/SHA256SUMS.txt)

[第三方软件说明](THIRD-PARTY.md) · [内置地图与联网服务](MAPS.md) · [Windows 版](DESKTOP.md) · [反馈](CONTRIBUTING.md)
