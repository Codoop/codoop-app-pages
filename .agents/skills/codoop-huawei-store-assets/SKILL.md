---
name: codoop-huawei-store-assets
description: Create Huawei AppGallery (华为应用市场 / AppGallery Connect) phone listing screenshots from real app captures, with a reusable Huawei Pura 70 frame and local HTML review before export.
---

# 华为应用市场应用介绍截图

## 1. 确定交付范围

适用于手机 APK 的「应用介绍截图」。用真实应用截图，按应用实际方向和目标语言组织。根据请求选择竖版、横版或两套备选。后台可提交的方向和套数以对应应用字段为准。

| 方向 | 比例 | 画布（宽 × 高） | 默认交付 |
| --- | --- | --- | --- |
| 竖向 | 9:16 | 450 × 800 px | PNG |
| 横向 | 16:9 | 800 × 450 px | PNG，可按需交付 JPG 或 JPEG |

按每套 3–5 张准备，每张 PNG、JPG 或 JPEG 不超过 2 MB。竖向 PNG 是本技能默认交付；华为手机 APK 公开规范还接受 JPG/JPEG，以及不超过 100 KB 的 WebP。设计前和导出前查阅 [华为应用素材要求](https://developer.huawei.com/consumer/cn/doc/App/agc-help-app-material-requirement-0000001146534651/) 和应用后台。平板、快应用及其他包类型按对应章节核对。素材不足时，先预览已有布局并明确缺少的真实截图。

## 2. 生成首轮 HTML

复制 [评审模板](assets/review.html) 和 [Pura 70 外框样式](assets/pura70-frame.css) 到同一目录。按实际交付范围保留所需方向，替换模板占位，给每张图独立标识。按最终像素尺寸排版，界面等比放置，在 100% 视图中检查文案和关键 UI 是否可辨认。

所有带手机框的竖版应用截图从首轮起使用固定的 Pura 70 外框。通过模板中的 stylesheet 链接加载同目录的 `pura70-frame.css`，使用 `.pura70 > .pura70-screen > img` 结构。[外框预览](assets/pura70-frame.html)可载入本地截图。外框是依据 [华为官方机身和屏幕参数](https://consumer.huawei.com/sg/phones/pura70/specs/) 制作的 CSS 近似件。默认关闭打孔，确认源图没有打孔且不会遮住 UI 时才添加 `.pura70--camera`。源图比例不适配时，优先补拍或与用户确认无框方案。外框文件缺失或加载失败时，报告实际失败路径，修复后再提交受影响的预览。

横版模板默认无框，直接展示真实横屏界面。保留真实 UI、截图比例和原图。按应用品牌调整文案和版式，用同一画布评审和导出。

## 3. 审阅并导出

交付评审前逐张打开 HTML，检查画布实际像素、方向、截图加载、裁切和可读性。逐张核对带框竖版确实加载了随附 CSS 且外框生效。检查总览、缩放和原尺寸视图，标注待确认的后台要求或缺少的素材。

获得设计确认后，把同一画布按原尺寸 1× 导出。逐张验证尺寸、实际编码、扩展名、文件大小和画面。上传或提交需要用户明确授权。
