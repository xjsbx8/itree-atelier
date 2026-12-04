# iTree '26 — Spatial & Atelier

一个冬季主题的交互式「空间光影画报」单页应用。纯 HTML/CSS/JS，零依赖，所有素材内嵌，双击即可运行。

## 两个页面

**01 · Spatial Light Installation（暗厅）**
- Canvas 绘制的 3D 树形雕塑，可拖拽旋转、惯性自转
- 四种雕塑形态：金松、蛙树、双螺旋、棱锥
- 多套配色、环境光与极光粒子，配合全场飘雪
- 点击雕塑可许愿，愿望以漂浮文字出现

**02 · Atelier · 光影画报（工作室）**
- 5 个内置画面场景（实景冷杉、双人合影、红斗篷、星芒、金字塔）+ 自定义上传
- 5 种典藏版式：档案、黑胶、宝丽来、装裱、黑金
- 纸面工艺：午后窗影、棉浆纸纹
- 可编辑标题与寄语，一键导出 1200×1500 典藏 PNG

## 使用

直接用浏览器打开 `index.html`，或访问 GitHub Pages：

<https://xjsbx8.github.io/itree-atelier/>

## 技术

无框架、无外部请求。3D 与雪花均由 Canvas 2D 手写渲染，导出使用 Canvas 合成，因此离线也能完整使用。

---

A zero-dependency interactive winter poster atelier. Drag the sculpture, pick a scene, choose an edition, and export a 1200×1500 print.
