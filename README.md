# Chrona for Android · 用手机记下走过的路

把以往旅行的 GPX 或 CSV 导入手机，出发时再记下今天的路线。几年后，翻到那一天，看看自己从哪条街走到了海边。回到电脑前，还能把一趟趟行程放在一起，慢慢积成自己的足迹地图。

[**下载 Android ARM64 · 1.11.0 预览版**](https://github.com/Sense-Uesugi/Chrona-Android/releases/download/v1.11.0-preview.1/Chrona-1.11.0-android-arm64-preview.apk)　[安装与校验](DOWNLOAD.md)　[Windows 版](https://github.com/Sense-Uesugi/Chrona-Windows)　[English](README.en.md)

> **36.64 MiB，试用签名。** 尚未验证 ARM64 真机。已装同版且使用正常可继续用。请先另存重要记录，遇到冲突请保留旧应用，勿卸载或清空数据。

[查看版本说明](https://github.com/Sense-Uesugi/Chrona-Android/releases/tag/v1.11.0-preview.1) · [已测范围与限制](guide/version.md) · [示例路线](guide/example.md) · [反馈](CONTRIBUTING.md)

<p align="center">
  <a href="images/record.png"><img src="images/record.png" alt="手机正在记录，绿色的线从橙色起点延伸到蓝色的最新位置" width="31%"></a>
  <a href="images/resume.png"><img src="images/resume.png" alt="继续记录后，画面上方两段绿线之间保留了缺口" width="31%"></a>
  <a href="images/saved.png"><img src="images/saved.png" alt="结束并保存后，行程详情显示 99 个点，422 米，跨度 2 分 53 秒" width="31%"></a>
</p>

<p align="center">开始记录　·　暂停后继续　·　保存回看<br>Android 模拟器中的虚构路线。点图可放大。<br>Natural Earth 数据 · GeoNames 地名（CC BY 4.0）</p>

## 选一个起点

- **已经有旅行记录**　[导入自己的 GPX 或 CSV](#把以前的路线放到地图上)，不需要定位权限。
- **准备出发**　[用手机记录](guide/record.md)，了解什么时候开始采集、怎样暂停和找回草稿。
- **回到电脑前**　[取回原件，导出整趟 GPX](guide/export.md)。两端各有本机资料库，文件需要自己传过去。

> **手机暂时不能整库备份和恢复。** 卸载或清除存储会丢失资料和草稿。长时间锁屏记录和耗电仍待真机验证，重要行程请保留原来的记录方式。

## 把以前的路线放到地图上

先留好原文件，选一趟熟悉的短行程。点右上角 **导入**，或在空白首页点 **选择轨迹文件**。

| 你手里的文件 | 保存前看什么 |
| --- | --- |
| GPX | 核对行程数、段数和点数，尤其是中途暂停过的路线。确认后点 **导入到资料库**。 |
| CSV | 按导出工具的说明确认坐标为 WGS84，选对经度、纬度、时间列和时间单位。点 **生成样本预览**，核对熟悉的时间和位置，再点 **完整校验此文件**。通过后点 **保存到资料库**。 |

只想看格式，可以在保存前取消。**确认入库后，移出回顾仍会保留轨迹和原文。** 手边没有文件，也可以看[一份虚构路线的导入效果](guide/example.md#在手机上打开这份-gpx)。

想按天找回行程，点 **设置回顾时区**，选定整份资料库使用的时区，点 **保存回顾时区**。未设置时暂显 UTC，日历和日期筛选暂不可用。

## 在路上记录，回来再看

点 **记录 → 授权精确位置 → 开始记录**。等点数增加再出发。中途点 **暂停记录**，回来点 **继续记录**，两段之间会留出空白。到达后点 **结束并保存**。

锁屏或切换应用后，手机仍可能继续采集。要停止，请主动暂停或结束。遇到中断，先[查看草稿状态](guide/record.md#如果途中被打断)。

## [把这趟路带回电脑](DESKTOP.md)

先取回原始 CSV，再导出整趟 GPX。开始和每次继续后，尽量等这一段收到至少 2 个点再暂停或结束。**任何一段只有 1 个点，电脑就会拒绝整份 GPX。** [了解导出与分段限制](guide/export.md)

## 一起改进 Chrona

导入时日期不对、锁屏后点数没增加，或电脑上只看见半条路线？欢迎[描述你遇到的情况](https://github.com/Sense-Uesugi/Chrona-Android/issues/new/choose)。请别公开真实路线、截图或日志。涉及资料泄露，请[私下报告](SECURITY.md)。

[位置与隐私](PRIVACY.md) · [地图来源与服务](MAPS.md) · [把路线带到电脑](guide/export.md)

---

由 [Sense-Uesugi](https://github.com/Sense-Uesugi) 维护 · [使用条款](TERMS.md) · [第三方声明](THIRD-PARTY.md) · [地图署名](MAPS.md) · 闭源试用，请分享仓库链接，勿转发软件包。
