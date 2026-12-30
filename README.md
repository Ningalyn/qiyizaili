# 器以载礼：马王堆汉墓漆器一器多用与用器秩序研究

以湖南博物院藏马王堆汉墓漆器为对象的单文件网页数字叙事。全片 04:40，结构为「序章 → 第一幕 · 一器多用 → 第二幕 · 用器秩序 → 礼成」，十四件器物逐一呈现「形（器形为用）—用（本器之职 / 功能转换）」，再以一日礼仪五站（晨起、宴前、设席、荐享、归位）呈现多器组合之序，末尾以「一器多用，见其能；多器有序，见其礼。」收束。

## 目录结构

```
.
├─ index.html      网页主体（单文件，图像与隶书字形均已 base64 内嵌）
├─ media/          九条用法演示视频（页面按器物与用法按需调用）
├─ .nojekyll       让 GitHub Pages 原样发布本目录（跳过 Jekyll 处理）
└─ README.md       本说明
```

- 浏览器需横屏观看，建议宽度 1280px 以上，按下底部播放键即可按序自动播放。
- 进度条上金色菱形为奁／盒／盘三类、朱红空心圆与实心方为十四件器物节点、金色空心菱形为第二幕五站，悬停显示对应文字，点击直达该段。
- 本地预览：可直接双击 `index.html` 打开；若浏览器限制本地视频自动播放，在本目录执行 `python -m http.server 8000` 后访问 `http://localhost:8000/`。

## 部署到 GitHub Pages（获得公开链接）

`index.html`、`media/`、`.nojekyll` 必须位于仓库**根目录**（不要多套一层文件夹），仓库须为 **Public**。

### 方式一：网页上传

1. 在 GitHub 新建仓库（Public），名称例如 `qi-yi-zai-li`。
2. 在仓库页选择 **Add file → Upload files**，把本文件夹中的 `index.html`、`media` 文件夹、`README.md` 整体拖入，Commit changes。
3. 进入 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，Save。
4. 约 1–2 分钟后访问：`https://<你的用户名>.github.io/<仓库名>/`。

### 方式二：命令行推送（本目录已初始化并提交）

```bash
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

推送后在 **Settings → Pages** 选择 `main` / `/ (root)` 即可，链接同上。

> 提示：单个文件 21 MB，在 GitHub 网页端上传接近 25 MB 上限；若网页上传失败，改用命令行或 GitHub Desktop 推送更稳妥。首次上传后仓库约 38 MB。

## 素材说明

- 器物图像取自湖南博物院官网公开著录图，已内嵌于 `index.html`，无需额外图片文件。
- 用法演示视频九条，均为自制，已去除生成工具水印。
- 第二幕「一日礼仪 · 器物总览」场景另预留 `media/一日礼仪_总览.mp4`，该片未随此目录提供；页面会以「五站器物总览」文字板自动代替，不影响播放。
- 页面除访问统计脚本（`<head>` 中的一条 jsdelivr 异步脚本，加载失败不影响播放）外无外部网络依赖，离线可运行；配色沿用金、纸、朱三色，片尾「礼成」为隶书收束。若不需要统计，删除该 `<script>` 行即可。
