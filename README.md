# 金华智慧城市 · 基础设施态势监控平台

> 基于 Vue 3 + Cesium.js 构建的 3D 城市态势监控 Web 应用，聚焦「传感器点位可视化 → 区域空间分析 → 关键位置标注」的完整业务闭环，是 WebGIS 学习与面试准备的优秀参考项目。

<p align="center">
  <img src="https://img.shields.io/badge/Vue-3.5-42b883?logo=vue.js" alt="Vue 3">
  <img src="https://img.shields.io/badge/Cesium-1.143-6ca0f0" alt="Cesium">
  <img src="https://img.shields.io/badge/TypeScript-6.0-3178c6?logo=typescript" alt="TypeScript">
  <img src="https://img.shields.io/badge/Element_Plus-2.14-409eff" alt="Element Plus">
  <img src="https://img.shields.io/badge/Pinia-4.0-ffd859" alt="Pinia">
  <img src="https://img.shields.io/badge/Vite-8.1-646cff?logo=vite" alt="Vite">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
</p>

---

## 📖 项目背景

随着智慧城市建设的深入，城市地下管网、窨井盖、路灯等基础设施逐步接入物联网传感器，产生海量时空数据。管理者需要一个直观的工具，**在三维地图上实时感知城市运行态势**：哪里正常、哪里告警、某个区域的整体情况如何、需要重点关注的现场在哪里。

传统二维地图难以直观表达建筑遮挡、地形起伏与空间分布关系。本项目基于 **Cesium.js 三维数字地球引擎**，以浙江省金华市为示范区域，构建了一个城市基础设施态势监控平台，将抽象的传感器数据映射到真实的三维地理空间，实现「一屏总览、点面结合、动态巡检」的城市管理体验。

**核心场景**：城市管理者打开平台 → 俯瞰全市传感器点位（🟢 正常 / 🔴 告警）→ 点选单个传感器查看详情 → 圈定多边形区域统计该区域正常/告警数量 → 标注需要现场检修的关键位置 → 一键自动巡检巡视全城。

---

## 🛠 技术栈

| 分类 | 技术 | 用途 |
|------|------|------|
| 前端框架 | Vue 3（Composition API + `<script setup>`） | 组件化 UI 与响应式状态 |
| 语言 | TypeScript 6.0 | 类型安全的开发体验 |
| 3D 引擎 | Cesium.js 1.143 | 三维地球、地形、3D Tiles、空间分析 |
| UI 组件库 | Element Plus 2.14 | 按钮、卡片、标签、弹窗等界面元素 |
| 状态管理 | Pinia 4.0 | 跨组件共享弹窗、图层、交互模式等状态 |
| 构建工具 | Vite 8.1 | 快速开发与打包 |
| 底图服务 | 高德地图（UrlTemplateImageryProvider） | 国内快速加载的矢量底图 |
| 数据格式 | GeoJSON | 传感器点位数据 |
| 地形/建筑 | Cesium World Terrain + OSM Buildings | 真实地形与 3D 建筑 |

---

## ✨ 功能特性

### 三大核心交互模式

| 模式 | 说明 | 关键技术 |
|------|------|----------|
| 🔍 **点选查询** | 点击任意传感器，弹出信息卡片（名称、地址、状态） | `scene.pick()` GPU 射线拾取 |
| 📐 **区域分析** | 绘制多边形，自动统计区域内传感器正常/告警数量 | 射线投射法点-in-多边形 + 坐标转换 |
| 📍 **标牌标注** | 在地图放置红色图钉标记关键位置 | `BillboardGraphics` + Canvas 动态图标 |

### 辅助功能

- 🗑️ **删除标牌**：进入删除模式，点击标牌即可移除（`scene.pick` 命中 + `entities.remove`）
- 🧹 **清除区域**：一键删除所有分析区域多边形
- 🚁 **自动巡检**：沿预设航线飞行巡视（`camera.flyTo` 链式调用 + 暂停/继续）
- 🗂️ **图层管理**：控制 3D 建筑、传感器图层可见性与透明度
- 🎨 **状态着色**：传感器按状态区分颜色（绿色=正常、红色=告警）

<img width="2556" height="1419" alt="image" src="https://github.com/user-attachments/assets/e749a5d2-3c3a-4538-b9f5-2c642b15430b" />


---

## 🔄 项目流程

### 运行时执行链路

```
浏览器加载网页
  │
  ├─ main.ts         导入 widgets.css → 设置 CESIUM_BASE_URL → 挂载 Vue/Pinia/ElementPlus
  │
  ├─ CesiumViewer.vue  onMounted 触发
  │    ├─ useViewer.ts    创建 Viewer（关闭所有默认控件、美化 Scene）
  │    ├─ 高德底图          UrlTemplateImageryProvider + 4 子域名并行加载
  │    ├─ World Terrain    加载真实地形（失败自动降级平面椭球体）
  │    ├─ OSM Buildings    加载 3D 建筑（3D Tiles）
  │    ├─ GeoJSON 传感器    GeoJsonDataSource.load() 加载金华 80 个窨井盖传感器
  │    │      └─ registerGeoJsonEntities()  按状态着色 + 提取 Entity 引用
  │    └─ startPickHandler()  默认进入点选查询模式
  │
  └─ 用户交互（点击工具栏按钮切换模式）
       ├─ 点选查询    scene.pick → 读取 properties → InfoPopup 弹窗
       ├─ 区域分析    画多边形 → 坐标转换 → 射线投射法统计 → StatsDashboard
       ├─ 标牌标注    scene.pickPosition → Canvas 图标 → Billboard
       ├─ 删除标牌    scene.pick 命中 → entities.remove
       └─ 巡检飞行    camera.flyTo → complete 回调链式飞行
```

### 代码架构

```
src/
├── main.ts                       # 入口：导入 Cesium CSS、挂载应用
├── config.ts                     # Cesium Ion Token 配置
├── types/index.ts                # TypeScript 类型定义
├── stores/viewerStore.ts         # Pinia 全局状态
├── composables/
│   ├── useViewer.ts              # Viewer 创建/销毁、窗口自适应
│   ├── useEventHandler.ts        # 核心交互：点选/区域分析/标牌/删除
│   ├── useFlyPath.ts             # 巡检飞行
│   └── useCoordinateTransform.ts # 坐标系转换工具
└── components/
    ├── CesiumViewer.vue          # 地图容器（编排所有子组件）
    ├── ToolBar.vue               # 工具栏
    ├── DrawingTools.vue          # 绘制状态栏
    ├── InfoPopup.vue             # 信息弹窗
    ├── StatsDashboard.vue        # 统计面板
    ├── PatrolControl.vue         # 巡检控制
    └── LayerPanel.vue            # 图层面板
```

---

## 🤝 利他性（本项目对他人/社区的价值）

这个项目不只是一次课程作业，更是一份**可复用、可学习、可借鉴**的开放资源：

### 1. 完整的学习教材

仓库内的 [`Cesium_API_完全解析手册.html`](./Cesium_API_完全解析手册.html) 是一份 **880+ 行的 Cesium API 深度解析文档**，按项目实际运行流程组织成 12 个节点，每个节点都包含**源码定位、逐行解释、API 参数表、底层机制、面试追问**。覆盖了 30+ 个核心 API（ImageryLayer、3D Tiles、Scene.pick、ScreenSpaceEventHandler、坐标转换、GeoJSON 加载等），是 WebGIS 初学者的系统学习路径。

### 2. 可落地的工程实践

- **Vue 3 + Cesium 集成范式**：`viewerGetter` 闭包延迟求值、Composable 拆分、Pinia 状态桥接等真实项目中的架构决策
- **空间分析算法**：射线投射法（ray-casting）点在多边形判定，这是 GIS 面试高频考点
- **坐标系转换**：WGS84 ↔ ECEF ↔ Cartographic 的完整转换链路
- **双轨架构思考**：Entity（交互）与 Primitive（性能）的取舍，以及「什么时候不该用 Primitive」的反面经验

### 3. 开箱即用的模板

项目采用「高德底图 + 免费 OSM Buildings + 本地 GeoJSON」方案，**无需付费的 Cesium Ion 资产即可运行**，适合作为智慧城市、物联网监控、园区管理等场景的启动模板。克隆后替换 GeoJSON 数据，即可改造成自己的 GIS 应用。

### 4. 面向求职者的面试参考

项目完整覆盖 WebGIS 岗位面试高频知识点：3D Tiles 的 HLOD 机制、Entity vs Primitive、requestRenderMode 性能优化、GeoJSON/KML/CZML 数据加载、射线拾取原理等。README 与 API 手册配合，帮助求职者系统梳理知识体系。

---

## 🚀 快速开始

### 环境要求

- Node.js ≥ 22.18.0（或 ≥ 24.12.0）
- npm / pnpm / yarn

### 安装与运行

```bash
# 1. 安装依赖
npm install

# 2. 启动开发服务器
npm run dev

# 3. 浏览器访问 http://localhost:5173
```

### 生产构建

```bash
npm run build
npm run preview
```

---

## ⚙️ 配置说明

### Cesium Ion Token

地形（World Terrain）和 3D 建筑（OSM Buildings）依赖 Cesium Ion 服务，需要有效的访问令牌：

1. 前往 [ion.cesium.com](https://ion.cesium.com/) 免费注册
2. 在 "Access Tokens" 页面创建 token
3. 将 token 填入 `src/config.ts` 的 `CESIUM_ION_TOKEN`

> ⚠️ **注意**：token 失效时，地图仍会以「高德底图 + 2D 模式 + 传感器点位」正常运行，只是缺少真实地形和 3D 建筑（代码已做降级处理）。上传到公开仓库前，建议将 token 移到环境变量中，避免泄露。

### 传感器数据

传感器数据位于 `public/data/jinhua_sensors.geojson`，为标准 GeoJSON 格式，可直接替换为你自己的数据（保持 `properties` 中的 `名称`、`地址`、`状态` 字段即可）。

---

## 📄 License

[MIT](./LICENSE)

---

## 🙏 致谢

- [CesiumJS](https://cesium.com/) — 开源三维地球引擎
- [OpenStreetMap](https://www.openstreetmap.org/) — 建筑数据来源
- [高德开放平台](https://lbs.amap.com/) — 底图服务
- [Element Plus](https://element-plus.org/) — Vue 3 UI 组件库
