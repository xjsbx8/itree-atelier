# iTree '26 — Spatial & Atelier

一个冬季主题的交互式「空间光影画报」单页应用。纯 HTML/CSS/JS，零依赖、零外部请求，所有素材内嵌，双击即可运行。

在线体验：<https://xjsbx8.github.io/itree-atelier/>

## 开篇

- 火漆印章封口的对开精装贺卡：可倾斜把玩，点火漆「轻启」后双门折页展开，卡片推入景深，树景随之生长入场
- 侧栏「重回贺卡」可随时重播这段启封仪式

## 两个页面

**01 · Spatial Light Installation（暗厅）**
- Canvas 手写的 3D 冷杉雕塑：可拖拽旋转、惯性自转、指针视差推拉
- 四种形态：冷杉、蛙树、双螺旋、棱锥；四套光色：冷杉极光、金松、流光、冰镜钛银
- 36 / 64 / 88 只奶蛙挂满树梢，五种角色（贴贴双蛙、抱星奶蛙、叠叠奶蛙、红斗篷奶蛙、镜湖围舞）
- 摘星派对小游戏（15 颗星）、弹簧拉杆蓄力弹射、全员跳跃、多米诺音浪、拨弦连奏、交响律动、随机唤醒
- 镜湖倒影、极光粒子、景深飘雪、3D 特写贴贴镜头、一键保存树景 PNG

**02 · Atelier · 光影画报（工作室）**
- 5 个内置场景（贴贴双蛙、红斗篷、星芒舰队、叠叠奶蛙、镜湖围舞）+ 自定义上传
- 5 种典藏版式：档案、黑胶、宝丽来、装裱、黑金
- 纸面工艺：午后窗影、棉浆纸纹
- 可编辑标题、寄语与落款，一键导出 1200×1500 典藏 PNG

## 使用

直接用浏览器打开 `index.html`，或访问 GitHub Pages：

<https://xjsbx8.github.io/itree-atelier/>

## 技术

无框架、无外部请求。3D 雕塑、雪花、闪光与镜湖均由 Canvas 2D 手写渲染，精灵图预烘焙、绘制对象池化，画报导出使用 Canvas 合成，因此完全离线可用。

---

A zero-dependency interactive winter poster atelier. Drag the sculpture, hang the frogs, pick a scene and an edition, and export a 1200×1500 print.
