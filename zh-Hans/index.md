---
title: "适用于 Polar H10 的 ECG 记录应用 (iOS)"
title_tagline: "记录、回看和导出 ECG"
subtitle: "在 iPhone 和 iPad 上记录 Polar H10 数据，回看实时 ECG 和已保存的记录，并将 30 秒片段导出为 PDF 进行分享。"
description: "使用 Polar H10 记录 ECG、HR、RR 和 HRV。回看实时 ECG、打开已保存的记录，将选定的 30 秒 ECG 片段导出为 PDF，并以 CSV 和 EDF 格式导出数据。"
screenshots_string: "屏幕截图"
screenshots_intro: "了解录制、实时 ECG 回看、已保存的记录、PDF 导出和 Apple Health。轻点任意截图即可放大查看。"
lang: zh-Hans
permalink: /zh-Hans/
---

<section class="landing-intro">
  <p class="eyebrow">为希望在 iPhone 和 iPad 上使用 Polar H10 数据的用户而设计</p>
  <p class="lead">使用 Polar H10 记录 ECG、心率、RR 间期和 HRV。在录制继续进行的同时回看实时 ECG，重新打开已保存的记录，并将关注的 30 秒片段导出为 PDF 进行分享。</p>

  <div class="value-grid">
    <div class="value-card">
      <h3>记录完整会话</h3>
      <p>记录来自 Polar H10 的 ECG、HR、RR 和 HRV 数据，并附带时间戳与已过时间。</p>
    </div>
    <div class="value-card">
      <h3>回看实时和已保存的 ECG</h3>
      <p>滚动和缩放查看最近五分钟的实时 ECG，或在内置文件查看器中打开已保存的记录。</p>
    </div>
    <div class="value-card">
      <h3>分享 30 秒 ECG PDF</h3>
      <p>导出最新的实时 ECG，或从实时回看和已保存的记录中选择片段。完整录制数据可保存为 CSV、EDF 和旧版文本文件。</p>
    </div>
  </div>

  <div class="trust-strip" aria-label="关键功能">
    <span>130 Hz ECG 采样</span>
    <span>CSV、EDF、PDF 导出</span>
    <span>支持将 HR、RR 和 HRV 导出到 Apple Health</span>
    <span>实时回看与文件查看器</span>
  </div>
</section>

{% include screenshots.html %}

## 为什么用户会使用这个应用

- 无需 Mac 或 PC，即可直接从 Polar H10 记录 ECG。
- 以适合分析、分享或归档的格式导出数据。
- 在录制继续进行的同时回看 ECG、HR、RR 和 HRV 图表。
- 重新查看已保存的 ECG 记录，在标记之间跳转，并将选定的 30 秒片段导出为 PDF。

## 回看数据，无需中断录制

轻点实时图表中的暂停按钮，即可仔细查看数据，同时录制仍在后台继续。对于 ECG，您可以滚动和双指缩放查看最近五分钟数据的快照，调整走纸速度与振幅增益，并使用中央游标定位某一时刻。轻点播放按钮即可返回实时波形。HR、RR 和 HRV 图表也支持在回看时滚动和缩放。

您可以在录制过程中设置标记，也可以在 ECG 回看时于游标位置添加标记。回看时添加的标记若位于当前录制范围内，就会保存到 EDF+ 记录中。

## 打开已保存的 ECG 记录

内置文件查看器可浏览存储在设备上，或启用 iCloud Drive 后存储在其中的 ECG 记录。直接在 iPhone 或 iPad 上打开本应用的 EDF、CSV 或旧版 TXT 记录，滚动查看波形、双指缩放并调整振幅增益。使用位置滑块浏览整段记录，或通过上一标记、下一标记按钮和标记列表跳转到某个标记。

## 导出您选择的 30 秒

您可以从实时 ECG 图表直接导出最近 30 秒。如需选择更早的片段，请进入实时回看或打开已保存的记录，将中央游标移至所需时刻，轻点 **选择30秒**，再轻点 **保存PDF**。选区会尽可能以游标为中心，靠近记录开头或结尾时会向内移动。如果可用数据不足 30 秒，则使用实际可用的时长。

PDF 使用 A4 ECG 网格，走纸速度为 25 mm/s，增益为 10 mm/mV，便于查看、分享或打印。每份 PDF 包含选定的片段；完整记录仍可作为数据文件用于进一步分析。PDF 导出需要高级功能权限。

## 应用如何工作

通过蓝牙连接 Polar H10，开始录制后，即可在 iPhone 或 iPad 上实时查看接收到的数据。本应用可记录 ECG、心率（HR）和 R-R 间期（RR）数据，并能根据被接受的 RR 间期计算 HRV。**ECG 功能要求 H10 固件版本至少为 3.0.35。**

通过订阅或一次性购买获得高级功能权限后，录制文件会保存到设备上的 ECG Recorder 应用文件夹，或在启用 iCloud Drive 后保存到其中，并可通过“文件”应用访问。文件名基于录制开始时间。ECG 可导出为 `.csv`、`.edf` 和旧版 ASCII 文本文件；HR 和 RR 可导出为 `.csv` 以及旧版 ASCII 文本文件；HRV 可导出为 `.csv`。CSV 文件包含本地时间戳和已过秒数，因此大多数情况下无需手动创建单独的时间列。高级功能还包括支持回看的 ECG、HR、RR 和 HRV 实时图表，以及从实时 ECG 和已保存记录中导出 PDF。

## 导出与分析

* `ECG`：以约 130 Hz 采样，单位为微伏（`uV`），可导出为 `.csv`、`.edf` 和旧版 ASCII 文本。
* `HR`：大约每秒一个数值，可导出为 `.csv` 和旧版 ASCII 文本。
* `RR`：逐搏间期，单位为毫秒，可导出为 `.csv` 和旧版 ASCII 文本。
* `HRV`：基于被接受的 RR 间期计算，可导出为包含 RMSSD 和 SDNN 的 `.csv`。

ECG 的 CSV 导出包含时间戳和已过秒数。您可以在应用内的文件查看器中打开已保存的记录，也可以在 [EDFbrowser](https://www.teuniz.net/edfbrowser) 中打开 `.edf` 文件，或在 Numbers、Excel 中打开 CSV 文件。如需分享或打印，可从实时回看或文件查看器中将选定的 30 秒 ECG 片段导出为 A4 PDF，也可以直接从实时图表导出最近 30 秒。另有可用于导入 Apple Numbers 和 EDFbrowser 的 [示例 ECG 数据](/ecg-examples/examples.html) 与 [演示视频](/demo-video/videos.html)。

## 应用支持与联系方式

如有任何问题或反馈，请发送电子邮件至 **ecg-recorder [ a t ] cmdline [ d o t ] net**。或在 [GitHub](https://github.com/poml88/ecg-recorder-ios) 上打开 issue。

## 关于苹果健康支持的说明
除 Apple Watch 记录的心电图外，Apple 不允许第三方应用将 ECG 波形写入 Apple Health。不过，本应用在“设置”中启用后，可以将另外三种数据类型导出到 Apple Health：心率、逐搏时间数据以及 HRV（SDNN）。

## 演示视频

请查看演示视频和示例数据，了解如何在 Apple Numbers 或 EDFbrowser 中打开录制结果。

* [在 iPhone 的 Numbers 中打开 txt ascii ECG 数据文件的演示](https://youtu.be/N58LFXaAeIQ)
* [使用 EDFbrowser 转换 txt 文件的演示](https://youtu.be/dLscFwdWxSE)

### ECG 数据

根据规格，ECG 数据以 130 Hz 的采样率采集（我的设备实测为 130.061 Hz），单位为微伏（µV）。这意味着每 7.692 毫秒（ms）记录一个数值。10 分钟录制大约会产生 78000 个采样点。将数据导入 Microsoft Excel 或 Apple Numbers 等软件后，您可以将所有 ECG 数值除以 1000 转换为毫伏（mV）。ECG 的 CSV 导出已经包含 `timestamp` 和 `elapsed_seconds` 列。
实时 ECG 图表中的标记按钮会添加一个点标记，在 CSV 和 TXT 数据中以旧版 2000 µV 数值表示，在 EDF+ 中则包含注释。标记会在实时回看和文件查看器中显示为旗标。回看时在游标位置添加的标记仅保存到 EDF+，不会更改已有的 ECG 采样值。

ECG 记录也会直接导出为 `.edf` 文件，可在应用内的文件查看器或开源软件 [EDFbrowser](https://www.teuniz.net/edfbrowser) 中打开。PDF 导出可包含最近 30 秒实时 ECG，或从实时回看及已保存记录中选定的片段，使用 A4 ECG 网格（25 mm/s，10 mm/mV）。另有可用于导入 Apple Numbers 和 EDFbrowser 的 [示例 ECG 数据](/ecg-examples/examples.html) 与 [演示视频](/demo-video/videos.html)。

### HR 数据

HR（平均每分钟心跳，bpm）大约每秒记录一个数值。HR 的 CSV 导出包含本地时间戳和已过秒数。

### RR 数据

RR 间期是指心电图中连续两个 R 波（QRS 波群）之间经过的时间（其倒数即为心率）。RR 间期以毫秒（ms）记录。RR 的 CSV 导出包含本地时间戳和已过秒数。

### HRV 数据

HRV 基于被接受的 RR 间期计算，并以毫秒为单位导出 RMSSD 和 SDNN。为减少明显伪影，300-2000 ms 之外的 RR 间期会被忽略；与前一个已接受间期相差超过 200 ms 的间期会被剔除；在建立起一个简短基线后，后续间期还必须保持在近期中位数的 20% 范围内。HRV 的 CSV 导出包含本地时间戳、已过秒数、窗口长度、RR 数量、RMSSD 和 SDNN。

## 服务条款

请注意：本应用仅用于提供信息参考。应用与网站的使用并不旨在替代专业的医疗建议，如您有任何医疗状况或医疗问题，应及时联系您的医疗保健提供者。应用与网站**不提供医学建议**，内容中没有任何部分旨在构成医学诊断或治疗的专业建议。

## 我为什么制作此应用？

我是一个热衷跑步的人，正在寻找一款适用于运动的心率监测应用。我遇到了 Polar H10，并对从该设备获取真实 ECG 数据的可能性产生了兴趣。令我惊讶的是，截至 2019 年末，App Store 上没有哪个 iOS 应用能够同时提供数据记录与显示（有一个例外，但价格偏高且功能不明确）。鉴于当时没有其他选项，而 Polar 为 H10 提供了很好的 SDK，我决定自己开发这款应用。

## 为什么采用订阅模式？

很快我发现，开发这款应用会消耗大量时间并产生实际费用。我希望收取的小额费用能够部分补偿投入的时间与成本。
该应用免费下载以便用户先行了解并连接设备，可查看几秒钟的实时图表。要激活高级功能，请购买可用的应用内购买（IN-APP 购买）之一。每个订阅均包含一周免费试用，因此所有功能都可先免费试用。我认为提供多种期限并包含一周免费试用的订阅模式是最公平的方式。也可以选择一次性付费而不使用任何循环订阅。

本应用使用优秀的 Purchase 和 PolarBle SDKs。

> **注意：** [Impressum]({{ site.de_impressum_path | relative_url }}) 与 [隐私政策]({{ site.de_privacy_path | relative_url }}) 的德文版本为具有法律约束力的版本。
