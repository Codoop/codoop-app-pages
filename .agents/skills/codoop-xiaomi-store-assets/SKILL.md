---
name: codoop-xiaomi-store-assets
description: Create Xiaomi App Store (小米应用商店、澎湃OS开发者平台) phone screenshots and 应用品牌展示图 from real Android screenshots and brand assets. Review artwork in local HTML before PNG export.
---

# 小米应用商店素材

## 1. 确定交付项

- **应用截图**。使用真实 Android 截图，按应用方向和目标设备确定画布。
- **应用品牌展示图**。单独设计一张 **1080 × 480 px** 横版画布。用户要求整套小米商店素材时，首轮 HTML 预览必须同时包含应用截图和这张品牌展示图。用户明确只做截图时，可跳过品牌展示图。后台用途或遮挡暂未确认时，仍将整套任务的品牌图纳入首轮预览，并标明待核对事项。

读取 [小米素材规范](references/xiaomi.md)，确认后台字段、设备、方向、语言和交付范围。设计前和导出前核对当前官方规格，记录来源和日期。

## 2. 生成首轮 HTML 预览

查看真实 Android 截图、应用图标、品牌素材和用户的设计偏好。根据实际功能安排各图主题，保留原图和截图比例。复制 [审阅模板](assets/review.html)，按实际交付项建立独立画布，移除示例占位，保留总览、缩放和无控件原尺寸视图。审阅与导出共用画布。

从首轮起，所有带手机外框的竖版应用截图都必须使用技能自带的 Xiaomi 15 外框。路径相对于本 SKILL.md。

- [assets/xiaomi-frame.css](assets/xiaomi-frame.css) 是实际外框样式。在生成预览前确认文件可读取，将它原样复制到项目评审 HTML 同目录，并在 HTML 中用 `<link rel="stylesheet" href="xiaomi-frame.css">` 加载。
- [assets/xiaomi-frame.html](assets/xiaomi-frame.html) 是可独立打开的外框示例。复用 `.xiaomi > .xiaomi-screen > img` 结构，在 `img` 中加载真实截图。定位和缩放由画布布局控制，截图保持等比。
- 外框所需文件缺失、读取失败或样式无法在预览中加载时，报告失败文件的具体路径，加载失败时同时给出 HTML 解析到的 CSS 路径。修正并复验后再交付受影响的预览。禁止用通用手机框、临时绘制的外框或自动移除外框来掩盖故障。

## 3. 交给用户审阅前检查

- 对照交付清单打开 HTML 总览和原尺寸视图。整套任务应有独立的品牌展示图画布，确认其实际尺寸为 **1080 × 480 px**、内容已填充、可单独查看。缺少该图或尺寸不符时，补齐并检查后再交付。
- 逐张检查带外框的竖版应用截图，确认使用 `.xiaomi > .xiaomi-screen > img`，并在浏览器中确认随附的 `xiaomi-frame.css` 实际加载且外框样式生效。发现漏用或加载失败时，按上一步处理。
- 检查实际画面、截图加载、裁切、可读性及适用的遮挡区域。无法核对的后台字段、遮挡或预览在评审说明中标注。

## 4. 确认后导出

获得明确的设计确认后，再从审阅用画布按原尺寸 1× 导出 PNG。逐张检查尺寸、格式、文件大小和画面，记录导出目录及尚未核对的后台预览。上传或提交需要用户明确授权。
