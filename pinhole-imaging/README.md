# 小孔成像教学模拟 (Pinhole Imaging Simulation)

零依赖的**小孔成像**物理教学资源，包含可直接嵌入 GitHub README 的矢量动画与可交互的课堂演示网页：

- **在线交互演示**：https://xy175.github.io/research/pinhole-imaging/pinhole-imaging-demo.html
- **矢量动画 SVG**：[`pinhole-imaging-animation.svg`](./pinhole-imaging-animation.svg)
- **平面镜成像演示**：[plane-mirror-demo.html](../plane-mirror-animation/plane-mirror-demo.html)

## 动画预览

![小孔成像原理教学动画](./pinhole-imaging-animation.svg)

## 核心物理原理与教学要点

1. **成因**：光在同种均匀介质中沿**直线传播**。
2. **成像性质**：在光屏上成**倒立的实像**（上下颠倒、左右互换）。
3. **像的大小**：由相似三角形 `△AOB ∽ △A'OB'` 可得 `h' / h = v / u`：
   - `v < u`：成**缩小**倒立实像
   - `v = u`：成**等大**倒立实像
   - `v > u`：成**放大**倒立实像
4. **像的形状与小孔形状无关**：只要小孔足够小，圆形、方形或三角形小孔成的像均与物体形状一致。
5. **孔径大小的影响**：小孔过大会导致各点光束在光屏上重叠，像变亮但逐渐模糊，孔径极大时只看到与孔形一致的亮斑。
