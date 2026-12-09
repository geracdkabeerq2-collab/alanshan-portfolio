# 成文聪 · 阿尔山研学体验官 线上作品集

**线上地址**：https://geracdkabeerq2-collab.github.io/alanshan-portfolio/

一个单页静态站点，无依赖、无构建，直接打开 `index.html` 即可看。

## 版本

- `index.html` —— **正式版（第二版）**：深空蓝 + 坐标母题 + 概念片 + 六个地点卡 + 滚动淡入/阅读进度/落雪粒子
- `index-v1.html` —— 第一版（浅色极简），留档对比，不参与部署

## 目录

```
web/
├── index.html        # 全部样式内联，单文件
└── assets/           # 9 张压缩后的图片，共约 2 MB
    ├── portrait.jpg  # 证件照
    ├── trail-01..06  # 徒步六图
    ├── douyin.jpg    # 抖音主页截图
    ├── concept.mp4   # 15 秒 AI 概念片（1280x720，无声，自动循环）
    ├── concept-poster.jpg # 概念片封面帧
    ├── village-loop.mp4   # 10 秒透视错觉循环（3D + 墨线合成，720p）
    ├── village-poster.jpg # 错觉循环封面
    └── footprint.jpg # 足迹地图（暂未在页面中使用，留作备用）
```

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库，名字随意，例如 `alanshan`，可见性选 **Public**。
2. 把 `web` 文件夹里的**全部内容**（不是 web 文件夹本身）上传到仓库根目录：
   网页界面拖拽上传即可，或命令行：
   ```bash
   cd web
   git init
   git add .
   git commit -m "portfolio"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/alanshan.git
   git push -u origin main
   ```
3. 仓库 **Settings → Pages** → Source 选 `Deploy from a branch` → Branch 选 `main` / `root` → Save。
   等 1—2 分钟，地址形如：
   `https://<你的用户名>.github.io/alanshan/`

## 部署之后

把上面的网址发给我，我做两件事：

1. 在 PDF 报名材料里加一行「线上作品集：<网址>」，放在「三、能力佐证」末尾；
2. 生成一张二维码图片，贴在 PDF 同一行右侧，方便评委扫码。

## 改内容

页面文字都在 `index.html` 里，中文直接改即可。几个常见位置：

- 首屏一句话：搜 `tagline`
- 首屏标签：搜 `class="chips"`
- 三条片子：搜 `class="film"`
- 数字：搜 `class="stats"`

改完直接刷新浏览器就能看到，不需要任何编译。
