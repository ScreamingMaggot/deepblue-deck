# 深蓝铸剑 · 答辩放映（PPT 自托管）

V4.4.pptx 的 23 页静态渲染 + 原位嵌入的动图与视频。

- 每页底图：`slides/01..23.webp`（由 PowerPoint 以 1920×1080 导出，WebP q88）
- 动图：`media/gif29.mp4`、`media/gif30.mp4`（原为 14.6 MB / 27.9 MB 的 GIF，转 H.264 后 1.7 / 3.2 MB，静音循环）
- 视频：第 9 / 13 / 15 页嵌 B站播放器，`autoplay=0`，`allow` 不含 `autoplay`
- 坐标：由 `_probe/_parse_media.mjs` 从 pptx 的 EMU 直接换算成百分比，误差 < 1 px
- 用法：`index.html#p9` 直达第 9 页；`?page=9` 同效；←/→ 翻页；F 全屏
