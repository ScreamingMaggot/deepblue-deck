# 深蓝铸剑 · 答辩放映（PPT 自托管）

V4.4.pptx 的 23 页静态渲染 + 原位嵌入的动图与视频，一个文件夹即整站，7.85 MB。

## 1. 里面是什么

| 目录 | 内容 | 体积 |
|---|---|---|
| `slides/01..23.webp` | PowerPoint 以 1920×1080 导出的每页静图，WebP q88 | 5.17 MB（原 PNG 41 MB） |
| `media/gif29.mp4`、`media/gif30.mp4` | 第 10 页那两张动图；原 GIF 14.6 / 27.9 MB，转 H.264 后 0.99 / 1.67 MB，静音循环 | 2.67 MB |
| `index.html` | 放映页：23 页切换 + 媒体覆盖层 + 键盘/点击翻页 | 12 KB |

## 2. 媒体位置是量出来的，不是估的

坐标由 `_probe/_parse_media.mjs` 从 pptx 的 `a:off` / `a:ext`（EMU）直接换算成 1920×1080 舞台的百分比：

| 页 | 媒体 | x | y | w | h |
|---|---|---|---|---|---|
| 9 | B站播放器 `BV1HBNi6QEWz`（8s） | 2.724 % | 13.685 % | 90.708 % | 79.944 % |
| 10 | 动图 `gif29` | 4.927 % | 12.472 % | 43.417 % | 43.028 % |
| 10 | 动图 `gif30` | 49.995 % | 57.074 % | 43.104 % | 42.065 % |
| 13 | B站播放器 `BV1BhkkzgEqm`（52s） | 3.667 % | 9.491 % | 89.776 % | 87.009 % |
| 15 | B站播放器 `BV1HqNi6HEXv`（32s） | 31.161 % | 37.889 % | 60.339 % | 54.157 % |

第 9 页那两个 GIF 在 PPT 里被放在画布外（x = −44.7 % 与 111 %），是进场动画的储备位，静态页上看不见，所以没有渲染。

## 3. 不自动播放

三处播放器都是 `autoplay=0`，且 `allow` 里**不写** `autoplay`：

```html
<iframe src="https://player.bilibili.com/player.html?isOutside=true&aid=…&bvid=…&cid=…&p=1&autoplay=0"
        frameborder="no" scrolling="no" allowfullscreen="true"
        allow="fullscreen; picture-in-picture; encrypted-media"></iframe>
```

实测（强制 `--autoplay-policy=no-user-gesture-required` 的浏览器）：第 9 / 13 / 15 页隔 4.5 秒截两张图，像素完全一致 → 停在封面不播。

## 4. 怎么用

- 本机：`node ../_probe/_serve-dir.mjs . 8814` → 打开 `http://127.0.0.1:8814/`
- 直达某页：`#p9`，或 `?page=9`
- 翻页：←/→、PageUp/PageDown、空格；点左 22% 回退、其余前进；`F` 全屏

## 5. 公网托管（当前唯一不确定项）

页面里的资源基址会自动判断：

```js
// github.io 上 → 资源走 jsDelivr；其他环境（本机 / 自有服务器）→ 相对路径
var ASSET = /\.github\.io$/.test(location.hostname)
  ? 'https://cdn.jsdelivr.net/gh/ScreamingMaggot/deepblue-deck@v1/' : '';
```

实测（本机，同一时段）：

| 源 | 首页 HTML | 静态资源 |
|---|---|---|
| `*.github.io` | 11 KB 可用 | **28 KB/s**（23 张图 30 秒只下来 7 张） |
| `cdn.jsdelivr.net` | .html 被当 `text/plain`，**不能当页面地址** | 277 KB/s → 后来掉到 10 KB/s，波动极大 |

结论：这两个源都只适合「先跑通」，不适合公示现场。真要对外，把整个文件夹丢到国内可达的静态托管（腾讯云 CloudBase 静态托管 / 自有服务器 + https），`ASSET` 自然回落成相对路径，一行都不用改。

注意：jsDelivr 对 `@v1` 是永久缓存。更新资源后要打新 tag（`v2`）并改 `index.html` 里的版本号，否则永远是旧图。
