# 平面镜成像教学动画 (Plane Mirror Image Formation)

适合放在 GitHub 仓库与课堂演示中的**平面镜成像**教学资源，包含两个零依赖文件：

1. **[`plane-mirror-animation.svg`](./plane-mirror-animation.svg)** — 纯 CSS 驱动的矢量循环动画，**可直接在 GitHub `README.md` 中渲染**，无须 GIF 压缩，任意缩放清晰。
2. **[`plane-mirror-demo.html`](./plane-mirror-demo.html)** — 单文件交互式教学网页，支持拖动物体/蜡烛、调整物距与物高、人眼观察模式、分步播放与实时角度测量，**可直接部署至 GitHub Pages**。

## 动画预览

![平面镜成像原理教学动画](./plane-mirror-animation.svg)

## 成像原理与教学步骤

1. **放置物体**：在平面镜前放置发光物体 `AB`（如箭头或蜡烛）。
2. **发出入射光**：从顶点 `A` 发出两条入射光线射向平面镜上的点 `M₁`、`M₂`。
3. **遵循反射定律**：过入射点作垂直于镜面的**法线**，按入射角 `∠i` 等于反射角 `∠r` 画出反射光线。
4. **反向延长**：两条反射光线进入空间后发散，将它们向镜后**反向延长**，交于虚像点 `A'`。
5. **形成虚像**：由于并非实际光线会聚，所成的是**虚像**（用虚线表示）。

## 平面镜成像特点

| 特点 | 数学/几何表达 |
| --- | --- |
| **等大** | 像高 `h'` = 物高 `h` |
| **等距** | 像距 `v` = 物距 `u` |
| **垂直平分** | 物像连线 `AA'` 垂直于镜面 |
| **正立虚像** | 虚像无法用光屏承接，只能用眼睛观察 |

## 如何放到你的 GitHub 仓库中

1. 将本目录下的文件提交到仓库：
   ```bash
   git init
   git add .
   git commit -m "Add plane mirror teaching animation"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```
2. **启用交互式网页（可选）**：
   - 在 GitHub 仓库打开 **Settings → Pages**
   - Source 选择 `Deploy from a branch`，Branch 选择 `main` / `/ (root)`
   - 访问 `https://<你的用户名>.github.io/<仓库名>/plane-mirror-demo.html` 即可在课堂或手机端直接交互演示！

## 仅在自己的 README 中引用 SVG

```markdown
![平面镜成像原理教学动画](./plane-mirror-animation.svg)
```
