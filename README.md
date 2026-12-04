# 🏝️ 微缩手办沙盒 · Cozy Toy Diorama Sandbox

> **仅 1 个 HTML 文件，无需编译构建，双击浏览器即可畅玩的「零方块」治愈手办风 3D 沙盒探索与造景游戏。**

![License: MIT](https://img.shields.io/badge/License-MIT-ffe55c?style=flat-square&labelColor=18181b)
![Three.js](https://img.shields.io/badge/Three.js-NPR%20Toon-6ce052?style=flat-square&labelColor=18181b)
![Zero Voxels](https://img.shields.io/badge/Zero%20Voxels-100%25%20LowPoly-35d6e8?style=flat-square&labelColor=18181b)
![Single File](https://img.shields.io/badge/Single%20File-HTML-ff7a6b?style=flat-square&labelColor=18181b)

![白昼全景预览](docs/preview-day.png)

---

## ✨ 项目亮点

本项目将经典沙盒探索与自由造景玩法，完整迁移到**非真实感卡通渲染（NPR）微缩手办美学**中。全场景严格禁止使用任何立方体或像素方块（Zero Voxels / Zero `BoxGeometry`），以平滑起伏的低多边形面着色、三阶阶梯硬光影、手绘黑线轮廓与高饱和玩具色盘，打造桌面收藏品般的治愈岛屿。

### 视觉展示

| 实时黏土塑形（贴地投影环带） | 星夜亮灯（篝火、小屋、小羊与萤火虫） |
| :---: | :---: |
| ![黏土塑形](docs/preview-sculpt.png) | ![星夜亮灯](docs/preview-night.png) |

---

## 🎨 核心图形学与视觉特性

- **平滑低多边形微缩地貌**：基于 `THREE.PlaneGeometry` 结合椭圆圆盘网格映射（Elliptical Grid Mapping）与多层分形 2D Simplex 噪声生成平滑起伏的岛屿，使用 `toNonIndexed()` 实现清脆的面着色（Faceted Flat Shading），底部配以双色陶土手办展台底座与半透明动态水体。
- **三阶阶梯卡通着色（NPR Toon）**：全局使用 `MeshToonMaterial` 绑定 Canvas 动态生成的 3 阶 `NearestFilter` 灰度阶梯渐变贴图，呈现干练的暗部 / 中间调 / 高光切面光影。
- **无裂缝平滑法线反向外壳描边（Inverted Hull）**：通过空间哈希顶点焊接（Welded Smooth Normals）计算平滑平均法线，沿法线外扩并以 `THREE.BackSide` 纯黑绘制，为地形、植被、建筑、云朵、小动物与角色赋予连续无裂缝的手办线稿轮廓。
- **高饱和纯色玩具调色板**：海滨柠檬黄、低地苹果绿、高山松石青、雪顶纯白与清透半透明水体，自动适配 `THREE.ColorManagement` 色彩管理。
- **等距正交光影与零闪烁日夜流转**：标准等距仰角 `OrthographicCamera` + `2048×2048` `PCFShadowMap` 硬阴影，配合黎明/黄昏地平线平滑淡入淡出交接，阳光拉长时呈现玩具切面美感，入夜后小屋圆窗、灯笼路灯、篝火与角色背包提灯自动点亮。

---

## 🎮 玩法与交互指南

默认开启**纯粹无限资源自由创造模式**，无需繁琐采集即可随心捏地形、搭村庄、拍明信片：

1. **黏土小人漫游**：`WASD` / 方向键按相机相对方向移动，`Shift` 冲刺，`Space` 弹跳，实时平滑贴合起伏地形高度；岛屿各生态带散落 8 颗旋转星尘秘宝等待探索。
2. **底部 9 格手绘 SVG 快捷工具栏（`1`–`9` 快捷键）**：
   - `1` **搬运编辑**：左键拾取岛上任意自然或自建物件，移动鼠标实时贴地预览，再点左键落位；`R` 旋转 45°，`右键` / `X` / `Delete` 直接移除，`Esc` 放回原位。
   - `2`–`4` **生态造景**：圆冠阔叶树、雪顶高山松、红伞蘑菇 / 小花 / 鹅卵石组合。
   - `5`–`8` **零方块治愈建筑**：跳动暖光篝火、入夜亮灯的灯笼路灯、冒烟亮窗的圆顶小屋、迎风匀速旋转的治愈风车塔。
   - `9` **实时黏土塑形**：按住左键在岛上涂抹即可隆起造山（高处自动覆雪）或切换挖低模式 / 按住 `Shift` 挖出沙滩与清透湖泊，贴地投影环带实时贴合坡面形变。
3. **活体微缩生态**：草地漫步蹦跳、入夜向篝火聚拢的小羊，在浅海环随波游动的小鸭，以及夜晚树林间飞舞的萤火虫。
4. **实用工具与本地存档**：
   - 左上角新粗野主义（Neo-Brutalism）面板：一键重新生成随机种子、实时开关黑线描边、切换「跟随小人 / 展台自转」视角、拖动日夜时间滑块。
   - 右上角一键导出带奶油画框与种子邮戳的 **PNG 手办明信片**，并支持 `localStorage` 自动保存你的专属岛屿改造进度。

### 快捷键一览

| 按键 / 操作 | 功能说明 |
| :--- | :--- |
| `W` `A` `S` `D` / `↑` `↓` `←` `→` | 黏土小人移动漫游 |
| `Space` / `Shift` | 弹跳 / 冲刺 |
| `1` – `9` | 切换底部 9 格快捷工具栏 |
| `E` | 在小人脚边快速放置当前选中的植物或建筑 |
| `R` / `X` / `Esc` | 搬运模式下旋转 / 移除 / 取消放回 |
| `鼠标右键拖拽` / `滚轮` | 旋转等距视角 / 缩放画面 |

---

## 🚀 快速开始

无需安装 Node.js 或任何构建工具：

1. 直接用现代浏览器（Chrome / Edge / Safari / Firefox）双击打开 [`微缩手办沙盒.html`](./微缩手办沙盒.html) 即可畅玩。
2. 内置 7 路海内外 CDN 并发竞速加载 Three.js（支持 `file://` 本地协议直开，无 CORS 限制）。

---

## 📁 目录结构

```text
.
├── 微缩手办沙盒.html             # 单文件完整游戏源码（HTML + CSS + Three.js）
├── 微缩手办沙盒游戏.mp4          # 15 秒 1080×1920 竖屏实机宣传短视频
├── covers/                      # 多画幅短视频封面图（3:4 / 4:3 / 16:9）
│   ├── 视频封面_3x4.png
│   ├── 视频封面_4x3.png
│   └── 视频封面_16x9.png
├── docs/                        # README 实机高清预览图
│   ├── preview-day.png
│   ├── preview-sculpt.png
│   └── preview-night.png
├── LICENSE                      # MIT 开源协议
└── README.md                    # 项目说明文档
```

---

## 📄 开源协议

本项目基于 [MIT License](./LICENSE) 开源，欢迎自由学习、二次创作与分享。
