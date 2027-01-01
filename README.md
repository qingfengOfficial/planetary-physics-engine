<p align="center">
  <img src="docs/assets/banner.png" alt="planets-engine · 开源行星物理引擎" width="100%">
</p>

<p align="center">
  <a href="https://github.com/qingfengOfficial/planetary-physics-engine/releases/tag/v3.69.0"><img alt="Version" src="https://img.shields.io/badge/version-3.69.0-blue"></a>
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5%2C236%20modules-3178C6">
  <img alt="Runtime dependencies" src="https://img.shields.io/badge/runtime%20dependencies-0-success">
  <img alt="Single-file JS" src="https://img.shields.io/badge/single--file%20JS-6.31%20MB-orange">
  <img alt="Language" src="https://img.shields.io/badge/language-TypeScript%20%2F%20JavaScript-3178C6">
  <img alt="GitHub stars" src="https://img.shields.io/github/stars/qingfengOfficial/planetary-physics-engine?logo=github">
  <img alt="GitHub forks" src="https://img.shields.io/github/forks/qingfengOfficial/planetary-physics-engine?logo=github">
</p>

<p align="center">
  <a href="#下载release-v3690"><b>下载</b></a> ·
  <a href="#画面与演示"><b>演示截图</b></a> ·
  <a href="#架构"><b>架构</b></a> ·
  <a href="#为什么选择本引擎"><b>为什么选择</b></a> ·
  <a href="#快速开始"><b>快速开始</b></a> ·
  <a href="ENGINE.md"><b>引擎文档</b></a> ·
  <a href="docs/SIMILAR_PROJECTS.md"><b>相似项目（中文）</b></a> ·
  <a href="docs/SIMILAR_PROJECTS.en.md"><b>English Docs</b></a>
</p>

> **设计参考 / Design reference**：宇宙沙盘（Universe Sandbox）游戏引擎。
> Design reference: the Universe Sandbox game engine.

**《引力纪元》唯一的物理仿真引擎（物理 / 演化内核）** —— **TypeScript** 行星物理引擎（设计参考宇宙沙盘游戏引擎），覆盖 N 体引力、碰撞碎裂、潮汐形变、大气气候、磁场、恒星演化、地质、生命、辐射等 18 类子系统。纯数值计算、零第三方运行时依赖，浏览器与 Node 均可运行。

**English overview** — planets-engine is an open source planetary physics engine written in TypeScript, designed with reference to the **Universe Sandbox** game engine. It simulates **N-body gravity simulation** (Verlet / Hermite 4/6/8, Barnes-Hut tree), **planet collisions and fragmentation**, **tides / tidal locking**, **atmospheres and climate**, **magnetic fields**, **planetary rings**, **stellar evolution**, geology, life and radiation across 18 subsystems. Use it as a **universe simulation** or **astrophysics simulation** backend in the browser or Node.js: the full engine ships as a **single zero-dependency JavaScript file** (IIFE, global `PlanetsEngineFull`, 5,236 modules / 7,563 exports) or as a complete TypeScript source archive. No rendering layer, no backend service, no third-party runtime dependencies.

**搜索关键词 / Keywords**：行星物理引擎、宇宙沙盘、引力模拟、planet simulator、solar system simulator、universe sandbox、N-body gravity simulation、gravity simulation、astrophysics simulation、universe simulation、physics engine、TypeScript、单文件 JS 引擎、WebGL 行星模拟、碰撞碎裂、潮汐锁定、大气气候、恒星演化、astronomy、space simulation。

**适用场景**：行星 / 太阳系沙盒或网页宇宙模拟器；N 体引力、碰撞、潮汐、气候等天体物理教学与科普；浏览器（WebGL / Three.js 前端）或 Node.js 的物理计算后端；行星演化、积分器与天体物理算法研究。

> 本仓库只发布**引擎本体**：单文件 JS 包、完整源码归档、引擎文档与演示截图（取自基于本引擎的《引力纪元》实机画面）；不包含游戏主包、游戏源码或其他非引擎内容。

## 画面与演示

下表为基于本引擎的《引力纪元》实机截图（v124–v132 桌面 1440×900，Three.js WebGL 前端 + planets-engine 物理内核）；**引擎本体不含渲染层**，画面与界面由宿主前端负责。

| 太阳系 · 地球 | 木星近景 · 气候能量账本 |
|---|---|
| ![太阳系 · 地球](docs/assets/game-solar.png) | ![木星近景 · 气候能量账本](docs/assets/game-jupiter.png) |
| **行星工坊 · 地球** | **并合演化 · 恒星** |
| ![行星工坊](docs/assets/game-forge.png) | ![并合演化 · 恒星](docs/assets/game-evolve.png) |

## 架构

![planets-engine 架构图](docs/assets/architecture.png)

**引擎与渲染解耦，只负责“算”**：`planets-engine` 输出数值状态、事件、快照与 MCP Tool API；WebGL / Three.js 渲染、UI、存档与时间控制由调用方实现。完整说明见 [引擎定位](#引擎定位) 与 [ENGINE.md](ENGINE.md)。

## 为什么选择本引擎

- **单文件零依赖**：6.31 MB 单 JS 包（IIFE，全局 `PlanetsEngineFull`），浏览器 `<script>` 与 Node 直接运行，无需 WASM、后端或第三方运行时依赖。
- **计算覆盖广**：N 体引力（Hermite 4/6/8、Barnes-Hut 八叉树）、碰撞碎裂、潮汐锁定、洛希撕裂、大气气候、磁场、行星环、恒星演化等 18 类子系统的数值计算。
- **引擎与渲染解耦**：只输出数值状态、事件、快照与 MCP Tool API，可接 Three.js / WebGL 或任意前端、Node 后端。
- **可核验**：完整 TypeScript 源码归档、13,997 项自测、5,555 项 parity harness，以及明确的已知边界说明。
- **与同类项目差异**：现有高星项目多为太阳系/天文可视化或通用 N 体库；本引擎定位为可嵌入的行星物理/演化计算内核。详细对比见 [相似项目（中文）](docs/SIMILAR_PROJECTS.md) / [English](docs/SIMILAR_PROJECTS.en.md)。

## 引擎定位

- **唯一物理仿真引擎**：负责《引力纪元》的物理与演化计算。**不是渲染引擎**（不含渲染/场景/UI），**不是多引擎体系**（无经典引擎/多引擎切换、无引擎总开关，升级 = 替换同一引擎的版本），**不需要后端服务**（运行时无需 Node.js；Node 只用于离线构建、打包和测试）。
- **负责“算什么”，不负责“怎么画”**：输出数值状态与事件（位置 / 速度 / 质量 / 半径 / 温度 / 成分 / 碰撞结果等）；渲染、交互、场景、存档、日志与时间控制由调用方实现。
- **零第三方运行时依赖**：纯 TypeScript 编译产物，无 WASM / 原生模块硬依赖；可在浏览器 `<script>`、任意 JS 运行时与 Node 中直接执行。
- **两种分发形态**：
  1. **单文件 JS 包**（本仓库 [`planets-engine-v3.69.0-full.js`](planets-engine-v3.69.0-full.js)）——全量运行时合并为一个 IIFE，全局变量 `PlanetsEngineFull`；
  2. **完整源码工程归档**（Release 资产 `planets-engine-v3.69.0-source.tar.gz`，含 `src/`、`dist/`、`tests/`、`scripts/`、`demo/`、`bin/`、`docs/` 与原始文档）。

## 下载（Release v3.69.0）

| 文件 | 说明 | 大小 |
|---|---|---:|
| [planets-engine-v3.69.0-full.js](https://github.com/qingfengOfficial/planetary-physics-engine/releases/download/v3.69.0/planets-engine-v3.69.0-full.js) | 全量单文件 JS 引擎（IIFE，全局 `PlanetsEngineFull`，ES2020 压缩） | 6,305,688 B |
| [planets-engine-v3.69.0-source.tar.gz](https://github.com/qingfengOfficial/planetary-physics-engine/releases/download/v3.69.0/planets-engine-v3.69.0-source.tar.gz) | 完整源码工程（5,236 个 TS 源码模块 + 编译产物 + 测试 + 文档 + demo） | 13,632,509 B |
| [SHA256SUMS.txt](https://github.com/qingfengOfficial/planetary-physics-engine/releases/download/v3.69.0/SHA256SUMS.txt) | 上述文件的 SHA-256 校验清单 | — |

单文件 JS 包同时保存在仓库内：[`planets-engine-v3.69.0-full.js`](planets-engine-v3.69.0-full.js)。

**SHA-256**

- `planets-engine-v3.69.0-full.js`：`ed4b442c1a2d303c5b8d454740cde6259b3f296febf8b98a17f527673ceb2196`
- `planets-engine-v3.69.0-source.tar.gz`：`3821906822c6ca8722f918489a1082747b3537c626b557b62bdb0bc95ce37d3d`

### v3.69.0 更新要点

- **Surface CPU 编辑/读回闭环**：补齐 Surface 编辑命令准备、SurfaceReadback Group 调度、MaterialTracker、TransferMaterial、PrepareTransferDataJob 与 SurfaceCellInspectorSystem，并接入 World 碰撞/读回路径。
- **DOTS 积分器与 CPU 计算层端口**：Hermite 4/6/8 预测-校正与方向积分、GravityTree/OrbitCalculator/TimeStepUtilities/TimeStepData/TimeStepPerformance、KNN/QuadtreeECS/BVH/Trail/GPULaser、OrbitalElementsUtils、ExpansionSystem、GlobalDrag 与 SimulationProperties。
- **US 物理系统端口与全树覆盖收口**：StarSystem、StellarLookup、EntityTypeFactory、AppearanceStamp、MassTransfer、UpdateCompositionLayers、Elements、Temperature（8 Job）、LifetimeDecay、SmoothDouble/SmoothObliquity、InstantiateCore、Fireworks、Categorization、GameLifecycle 等；全树 205 个 `*System.cs` 覆盖核对为 ported 144 / partial 0 / shell 54 / wrapper 7 / gap 0。
- **可选 World 接线**：`WorldOptions.usPhysics` 共 14 项开关（MassTransfer / Elements / Temperature / CompositionLayers / LifetimeDecay / SmoothObliquity / StarSystem / InstantiateCore / Fireworks 及子项），全部默认关闭；默认路径与 parity 四个快照 hash 不变。
- **边界说明**：只包含纯物理内核，不包含渲染/宿主/UI 系统；独立 CPU 计算层端口保持独立，不替换 World 默认碰撞/引力路径；Surface 与部分 US 公式为 CPU 行为近似，仍不保证逐行数值等价。

## 能力总览

引擎自述按 **18 类子系统**组织（覆盖级近似 parity：每类都有实现、自动化测试与显式边界，详见源码归档内 `PARITY.md` 与 `README.md`）：

| 子系统 | 主要能力 |
|---|---|
| 引力 / 积分器 | Verlet、Hermite 4/6/8、Euler、RK2、Forrest-Ruth、PEFRL、Yoshida 6/8 阶；block KDK / block Hermite；树码（Barnes-Hut）与 J2；误差控制 `treeTolerance` / `gravityTolerance` |
| 碰撞 / 碎裂 | 10 类经典碰撞结局、碎块预算、`fragmentGroup` 掩码、洛希流、自转/摩擦甩块、天体上限；撞击坑、冲击压、抛射物与能量 |
| 潮汐 / 形变 | 洛希、潮汐锁定、潮汐加热/Q、Holsapple 张量、多体潮汐、塑性-断裂耦合、3×3 Maxwell 粘弹性、模拟 J2 |
| SPH | 核函数、密度、压力、吸积、撞击溅射、粒子-天体扫掠、引力 + 压力反冲、粒子分裂/合并、天体表面气压、非等温 EOS 与辐射 |
| 大气 / 海洋 | 标高、阻力、Jeans 逃逸、1D GCM、热成风、2D 浅水、3D 环流 + 云、逐体网格配置、光解/臭氧、2D β 平面海洋 GCM、3D 海洋/大气/光化学示踪 |
| 气候 | 0D 温室、冰-反照率、纬向带、GCM 强迫、日序日照、海洋热输运、2D 等面积季节 EBM、日循环短波/长波耦合 |
| 磁场 | 偶极、发电机标度、磁层顶、重联、平均场增长 + Lorentz 反馈、磁尾、2D/3D 感应、散度清理、1D/3D MHD |
| 恒星 / 双星 | 主序、次巨星、Reimers 风、残骸、Skumanich 自转减慢、Eggleton 洛希瓣、洛希溢流、坍缩、共同包层、质量转移稳定性、双星耦合 |
| 相对论 | 1PN / 2PN / 2.5PN、PN jerk、GW 内旋、Kerr 视界/ISCO/影、并合残骸与铃宕、NR 替代波形、反冲、自旋-轨道进动 |
| 行星环 | 开普勒环、共振缝、牧羊犬清除、自引力、碰撞、天体局部环、光学厚度、卫星迁移、碰撞级联、环动理学 |
| 地质 | 2/3 层转动惯量、塑性屈服、Rayleigh/Nusselt 对流、热流、对流发电机 α、板块运动、2D Boussinesq 地幔、3D 地幔网格 |
| 生命 / 遗传 | 宜居度、logistic 生物圈、三级生态、Shannon 多样性、数量遗传、空间生物群系生产力、多基因座单倍体群体 |
| 激光 / 等离子体 | 烧蚀、冲量、坑、等离子体频率/临界密度/Debye 长度、透射、衍射、屏蔽、尾场、自聚焦；1D3V 静电 PIC 与电磁 PIC |
| 辐射 / 光化学 | 1D 灰体辐射流体、8 物种/14 反应光化学网络、3D 光化学示踪、多群 SPH 辐射、短波/长波双带传输 |
| 轨道动力学 | 测试粒子 Kozai-Lidov 四极、Laplace-Lagrange 长期矩阵、共振角、Tisserand 参数、Hill 半径 |
| 热 / 内部结构 | 1D 多方球静水平衡 RK4、0D 地幔/地核热收支、放射性衰变、Arrhenius 粘度、多方球分层/相图 |
| 潮汐演化 | 均匀 Maxwell 复 Love 数 k2*(ω)、Kaula 偏心率潮汐功率、Hut 常时滞平衡潮迁移 |
| 逐体时间步 | block 调度器、KDK/Hermite 子循环、滞回细化、碰撞排序、层级重平衡 |

**架构与扩展能力（v3.69）**

- **唯一时间推进入口**：`World.step()`；自适应积分拒绝时整步回滚，不执行后续系统。
- **显式系统调度器**：`World.systems`（`WorldSystemScheduler`）按 `postIntegrate → postStructure → postParticles → postCollisions → postTides → postStep` 六个阶段执行，阶段内按 `priority` 升序、`name` 字典序决胜；支持自定义系统、`listSystems()` / `stats()` 与运行时 `configureSystem()` 覆盖。
- **分组配置**：`WorldOptions` 保持向后兼容的扁平接口，同时支持 `{ groups: { core: { dt }, gravity: { useTree: true } } }` 分组写法（同名分组字段优先），并提供 `groupWorldOptions` / `resolveWorldOptions`。
- **US 可选物理接线（v3.69）**：`WorldOptions.usPhysics` 14 项开关默认关闭，开启后可按顺序接入 MassTransfer、Elements、Temperature、CompositionLayers、LifetimeDecay、SmoothObliquity、StarSystem、InstantiateCore、Fireworks 等纯物理路径；默认路径不变。
- **快照 / 检查点 / 回放**：v1 / v2 快照（`serializeWorld` / `serializeWorldV2`）、可选子系统状态、`worldCheckpoint` 自描述封套（FNV-1a 校验 + `label` / `metadata`）、`worldReplay`（支持 v1/v2 帧与混合序列）、`worldSchedulerV2`。
- **行星沙盒常见系统补移植**：质心/拉格朗日点 L1–L5（`computeBarycenter` / `computeLagrangePoint`）、Tether 运行时（`addTether` / `listTethers`）、CompositionTransfer（`Composition` / `CompositionDepot`）、ExplosionFragmentation、MassLossSystem、PolytropeSystem、MaterialData / Composition MOI / GasThickness、Deformation J2、TabulatedFunction、Factorization 等。

## 快速开始

### A. 浏览器 / 任意 JS 环境（单文件包）

```html
<script src="planets-engine-v3.69.0-full.js"></script>
<script>
  const PE = window.PlanetsEngineFull;

  const sun = new PE.Body({
    mass: 1.989e30, radius: 6.96e8, position: PE.v3(),
    material: PE.MATERIALS.star, kind: 'star'
  });
  const earth = PE.Body.orbit(sun, PE.AU, { mass: 5.972e24, radius: 6.371e6 });

  const world = new PE.World({
    dt: 900,               // 秒
    integrator: 'hermite4' // verlet / hermite4 / hermite6 / hermite8
  });
  world.add(sun, earth);

  for (let i = 0; i < 10; i++) {
    const report = world.step();   // { dt, time, collisions, corrections }
  }
  console.log(world.stats());
</script>
```

Node 中可结合 `node:vm` 或直接把该文件当普通脚本执行后读取全局 `PlanetsEngineFull`；它不是 ESM 模块（没有 `export` 语句）。

### B. 源码工程（Node 22 + TypeScript）

```bash
tar -xzf planets-engine-v3.69.0-source.tar.gz
cd planets-engine

# 编译（tsc 6.0.3，0 报错；无需 npm install）
rm -rf dist && tsc -p tsconfig.json

# 物理核测试（449 项）
node --test tests/engine.test.mjs

# 全量测试（5,672 个测试文件，13,997 项）
node --experimental-test-isolation=none --test tests/*.test.mjs

# parity 校验（5,555 项）
node scripts/parity-harness.mjs

# CLI
node bin/planets.js help
node bin/planets.js demo        # 太阳系 30 天演示
node bin/planets.js solar       # 太阳系天体状态
node bin/planets.js simulate    # 双星 + 行星自定义模拟
node bin/planets.js info        # 引擎信息与 API 概览
node bin/planets.js benchmark   # 性能基准

# 本地演示（Three.js WebGL + 原生 WebGPU 两版）
python3 -m http.server 8123 --bind 127.0.0.1
# http://127.0.0.1:8123/demo/index.html
# http://127.0.0.1:8123/demo/webgpu.html
```

> 演示页场景：太阳系 / 巨撞击 / 洛希撕裂 / 土星环；Three.js 版从 CDN 加载 Three.js 0.160.0，WebGPU 版为自绘 WGSL 管线；演示页只属于 `demo/`，不进入运行时单文件包。

## 核心 API 速览

| 类别 | 主要导出 / 入口 | 用途 |
|---|---|---|
| 世界与天体 | `World`、`Body`、`Body.orbit`、`MATERIALS`、`v3`、`AU`、`DAY`、`YEAR`、`solarSystem`、`accelerations` | 创建世界、天体、轨道与预设太阳系，读取引力加速度 |
| 分组选项 | `groupWorldOptions`、`resolveWorldOptions`、`WorldOptions`（类型） | 扁平或 `groups` 分组配置的解析/校验 |
| 调度器 | `WorldSystemScheduler`、`world.registerSystem`、`world.listSystems`、`world.configureSystem`、`worldSchedulerV2` | 注册/查看/运行时调整系统与调度计划 |
| 快照与检查点 | `serializeWorld`、`deserializeWorld`、`stringifyWorld`、`serializeWorldV2`、`deserializeWorldV2`、`validateWorldSnapshotV2`、`worldCheckpoint`、`worldReplay`、`migrateWorldSnapshot` | 保存/恢复/校验/回放模拟状态 |
| 原生系统 | `computeBarycenter`、`computeLagrangePoint`、`LAGRANGE_POINT_TYPES`、`Composition`、`CompositionDepot`、`Tether`、`TetherSegment`、`TETHER_MATERIALS`、`createExplosionField`、`EXPLOSION_FRAGMENTATION_CONSTANTS` | 质心/拉格朗日点、成分转移、系绳、爆炸碎片场 |
| 工具 / 其它 | `makeMcpToolApi`、`worldCheckpoint` 封套、`validateWorldCheckpointEnvelope` | MCP 控制面与检查点封套校验 |

> 完整导出清单共 **7,563** 个符号（单文件包与原生 ESM 入口一致），上表只列常用入口。

### 分组配置

```js
const world = new PE.World({
  groups: {
    core: { dt: 900, seed: 7 },
    gravity: { useTree: true, softening: 1e4 },
    climate: { climate: true, gcm: false }
  }
});
```

### 自定义系统（六阶段调度）

```js
const reg = world.registerSystem({
  name: 'my:diagnostic',
  stage: 'postStep',        // postIntegrate | postStructure | postParticles | postCollisions | postTides | postStep
  priority: 0,
  interval: 1,
  enabled: (w) => true,
  handler: (w, dt, ctx) => ({ tick: ctx.tick, bodies: ctx.bodies.length })
});
```

`world.configureSystem(name, { priority?, interval?, enabled? })` 可运行时覆盖（`null` 恢复注册值）；`preStep` 不开放，所有自定义系统都在积分通过后执行。

### 快照与检查点

```js
const snap = PE.serializeWorldV2(world);         // v2 快照（含 checksum）
PE.validateWorldSnapshotV2(snap);                // 校验结构
const saved = PE.worldCheckpoint(world, { includeSubsystems: false, label: 'nightly', metadata: { build: 42 } });
// saved.envelopeJson 为自描述封套（含 FNV-1a 校验），saved.json 为裸 v2 检查点
const restored = PE.worldCheckpoint(saved.envelopeJson, { mode: 'restore' });
```

## 版本与完整性（v3.69.0）

| 项目 | 值 |
|---|---|
| 版本 | `3.69.0`（`package.json` version / 源码 README 标题为 v3.69.0） |
| 模块 | `src/` 与 `dist/src/` 各 **5,236** 个 TypeScript / JS 模块 |
| 导出 | **7,563** 个导出；单文件包与原生 ESM 入口 `dist/src/index.js` 导出名逐项一致（缺失 0） |
| 打包 | esbuild 0.28.2 `--bundle --format=iife --global-name=PlanetsEngineFull --minify --target=es2020 --legal-comments=none` |
| 单文件包冒烟 | Node 隔离 VM：恒星 + `Body.orbit` 地球，`World.step()` 返回 `time=900`，2 天体，日心距 `1.000000000000181 AU`；另实测分组配置、自定义 `postStep` 系统、v1/v2 快照与检查点保存/恢复 |
| 引擎自述测试 | `tests/engine.test.mjs` 449 项；全量 `tests/*.test.mjs` 13,997 项（5,672 个文件）；parity harness 5,555 项（来自源码工程 README / `使用说明.md`） |
| 许可证 | MIT |

## 已知边界

- **覆盖级近似 parity**：18/18 子系统均有实现与自动化测试，但**不保证与参考实现逐行数值等价**。
- `hermite6/8` 为 Richardson 外推，不是解析 snap/crackle 导数的 6/8 阶 Hermite；阶数与精度对齐，实现路径不同。
- 碎块仍是刚体球，且只再碎一代（`generation > 0` 只合并或弹开）；用代际上限 + `maxBodies` 合并控制碎块总量。
- 三维大气 / 二维感应 / 三维感应默认关闭，开启后按固定低分辨率网格推进；3D 地幔 / 海洋 / MHD / 光化学等为缩比粗网格模型，不是完整全分辨率求解器。
- 相对论覆盖 1PN/2PN/2.5PN、PN jerk、Kerr 诊断、NR 替代波形与反冲拟合；强场并合仍走替代波形，不做网格数值相对论。
- 块时间步有 KDK/Hermite 子循环与一层滞回细化；跨层碰撞排序未做。
- 快照不持久化自定义系统与运行时覆盖（恢复后需重新 `registerSystem` / 配置）；不提供跨版本状态迁移。
- `usPhysics` 可选 World 接线全部默认关闭；开启后才执行对应 US 系统端口，不替代默认积分/碰撞/引力路径。
- 205 个 US `*System.cs` 中 54 个宿主/渲染/UI/输入/音频壳与 7 个 ECS CommandBuffer 调度壳不在纯物理内核重复实现；独立计算层端口（CollisionDetector/AccelerationCalculator/BvhJobs 等）保持独立，不改默认 World 路径。
- 单文件包只包含引擎运行时（`dist/src` 全部模块）；`demo/`、`bin/`、`tests/`、`docs/`、`scripts/` 不参与运行时打包，保留在源码归档中。

## 源码工程结构（源码归档内）

```text
planets-engine/
├── src/                 # 5,236 个 TypeScript 源码模块（vec3/mat3/body/world/gravity/collision/tidal/climate/mhd/sph/...）
├── dist/src/            # tsc 编译产物（主入口 index.js / index.d.ts）
├── tests/               # 5,672 个 node:test 测试文件（13,997 项）
├── scripts/             # parity-harness 与各类审计脚本
├── bin/planets.js       # CLI（demo / solar / simulate / info / benchmark / parity）
├── demo/                # index.html（Three.js）+ webgpu.html（原生 WebGPU）+ scenarios.js + 截图
├── docs/                # asset-map.md 等
├── PARITY.md            # 子系统 parity 账本（18 类子系统 + 边界）
├── README.md            # 引擎原始完整文档（含各轮增量与边界）
├── 使用说明.md / 快速开始.md
└── package.json         # name=planets-engine, version=3.69.0, license=MIT, exports 子路径
```

## 文档

- [ENGINE.md](ENGINE.md)：引擎定位、包结构与子路径导出、编译合并方法、完整性验证、浏览器 / Node 用法、测试与边界说明。
- 源码归档内的原始文档（365 KB `README.md`、`使用说明.md`、`快速开始.md`、`PARITY.md`、`PARITY_AUDIT.md`）保留完整开发记录与逐项边界。
- 相似项目调研与定位对比：[中文版](docs/SIMILAR_PROJECTS.md) · [English](docs/SIMILAR_PROJECTS.en.md)（同文档亦包含在源码归档 `docs/` 中）。

## 许可

planets-engine 采用 **MIT License**（源码 `package.json` 标注）。本项目为独立实现，不包含任何原版代码、资源文件或商标素材。

如果这个项目对你有帮助，欢迎 **Star / Fork**，或分享给需要行星物理仿真的朋友。
