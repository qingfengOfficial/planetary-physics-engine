# planets-engine v3.69.0 单文件引擎包

本仓库的 [`planets-engine-v3.69.0-full.js`](planets-engine-v3.69.0-full.js) 由 **planets-engine v3.69.0** 完整源码工程编译并合并为**一个 JS 文件**，可以直接用 `<script>` 引入，或在任意 JS 运行环境中加载。

> **设计参考 / Design reference**：宇宙沙盘（Universe Sandbox）游戏引擎。
> Design reference: the Universe Sandbox game engine.

| 项目 | 值 |
|---|---|
| 引擎版本 | `3.69.0`（`package.json` version / 源码 README 标题为 v3.69.0） |
| 单文件包 | `planets-engine-v3.69.0-full.js` · **6,305,688 字节** |
| SHA-256 | `ed4b442c1a2d303c5b8d454740cde6259b3f296febf8b98a17f527673ceb2196` |
| 源码工程包 | `planets-engine-v3.69.0-source.tar.gz` · **13,632,509 字节** |
| 源码包 SHA-256 | `3821906822c6ca8722f918489a1082747b3537c626b557b62bdb0bc95ce37d3d` |
| 打包格式 | IIFE，全局变量 `PlanetsEngineFull`，ES2020，压缩，`legal-comments=none` |
| 模块 | `dist/src` 下 **5,236** 个 JS 模块全部打入（缺失 0） |
| 导出 | **7,563** 个导出；与原生 ESM 入口 `dist/src/index.js` 的导出名逐项一致（缺失 0） |
| 引擎自述测试 | 全量 `tests/*.test.mjs` 13,997 项，parity harness 5,555 项（来自源码工程 README） |
| 许可证 | MIT |

## 1. 引擎定位

**planets-engine 是《引力纪元》唯一的物理仿真引擎（物理 / 演化内核）**，独立实现的 TypeScript 行星物理引擎（系统语义与玩法风格参考同类商业行星沙盒），覆盖 N 体引力 / 潮汐 / 撞击碎裂 / 大气气候 / 恒星演化等子系统，浏览器与 Node 直接运行，零第三方运行时依赖。v3.69 的 `src/` 共 5,236 个 TypeScript 模块，`package.json` 的主入口与 `exports["."]` 都指向 `./dist/src/index.js`；本次就是从这个正式主入口全量导出的。

定位要点：

- **唯一引擎，不是多引擎体系**：没有经典引擎 / 多引擎切换，没有引擎总开关，升级 = 替换同一引擎的版本，而不是新增第二套引擎。
- **负责物理与演化，不负责渲染**：输出数值状态与事件（位置 / 速度 / 质量 / 温度 / 成分 / 碰撞结果等）；画面渲染、交互、场景、存档、日志与时间控制由调用方（游戏或宿主应用）实现。
- **零第三方运行时依赖**：纯 TypeScript 编译产物，浏览器 `<script>`、任意 JS 运行时、Node 均可直接运行；不需要后端服务。
- **引擎内部覆盖**：N 体引力积分（verlet / hermite4 / hermite6 / hermite8 等）、Barnes-Hut 引力树、碰撞 / 并合 / 洛希撕裂 / 自转 / 碎裂、潮汐锁定与潮汐加热、形变张量、大气逃逸与气候、宜居带、多层温室、磁场与行星环、内部结构、恒星演化、轨道共振、相对论修正、生命与遗传、组成与质量追踪、World 调度系统与检查点等。
- **分发形态**：① 单文件 JS 包（本仓库，供外部复用、测试与集成）；② 完整源码工程归档（含 `src/`、`dist/`、`tests/`、`docs/`、`demo/`、`bin/`）。
- **本仓库范围**：只发布引擎本体与引擎文档；不包含游戏主包、游戏源码、游戏截图或其他非引擎内容。

## 2. 包结构与导出

### 单文件包（`planets-engine-v3.69.0-full.js`）

- 格式：IIFE（不是 ESM，没有 `export` 语句），加载后读取全局 `PlanetsEngineFull`。
- 内容：仅引擎运行时——`dist/src` 下全部 5,236 个 JS 模块；`demo/`（Three.js / WebGPU 演示页）、`bin/`（CLI）、`tests/`、`docs/`、`scripts/` 不参与运行时打包，保留在源码归档中。

### 源码工程（`planets-engine-v3.69.0-source.tar.gz`）

- `package.json`：`name: planets-engine`、`version: 3.69.0`、`type: module`、`license: MIT`、`main: ./dist/src/index.js`、`types: ./dist/src/index.d.ts`。
- 子路径导出（`exports`）：

| 子路径 | 入口 |
|---|---|
| `.` | `dist/src/index.js` / `index.d.ts` |
| `./world` | `dist/src/world.js` |
| `./world-options` | `dist/src/world-options.js` |
| `./scheduler` | `dist/src/world-system-scheduler.js` |
| `./snapshot` | `dist/src/snapshot.js` |
| `./snapshot-v2` | `dist/src/snapshot-v2.js` |
| `./snapshot-subsystems` | `dist/src/snapshot-subsystems.js` |
| `./body` | `dist/src/body.js` |
| `./dist/*` | 兼容历史深路径导入 |
| `./package.json` | 包清单 |

```js
import { World } from 'planets-engine/world';
import { serializeWorld, deserializeWorld } from 'planets-engine/snapshot';
import { stringifyWorldV2, deserializeWorldV2 } from 'planets-engine/snapshot-v2';
```

### 环境要求（源码工程）

- Node.js **22**（运行 `dist/`、测试与 CLI）
- TypeScript 编译器 `tsc`（本次使用 **6.0.3**；无需 `npm install`）
- Python 3（仅本地静态演示服务器需要）
- 浏览器演示页需能访问 `unpkg.com`（Three.js 版从 CDN 加载 Three.js 0.160.0；WebGPU 版不依赖 CDN）

## 3. 如何编译合并

```bash
# 1) 解压源码工程
tar -xzf planets-engine-v3.69.0-source.tar.gz
cd planets-engine

# 2) 全量编译 TypeScript → dist/（tsc 6.0.3，0 报错）
rm -rf dist
tsc -p tsconfig.json
find dist/src -name '*.js' | wc -l     # 5236

# 3) 用 esbuild 0.28.2 合并成单个 IIFE 文件
cat > pe365-full-entry.js <<'EOF'
export * from '/绝对路径/planets-engine/dist/src/index.js';
EOF
npx --yes esbuild@0.28.2 pe365-full-entry.js \
  --bundle --format=iife --global-name=PlanetsEngineFull \
  --minify --target=es2020 --legal-comments=none \
  --outfile=planets-engine-v3.69.0-full.js
```

最后在压缩产物前加一段说明头注释（来源、编译方式、导出统计、构建日期），即本仓库发布的 6,305,688 字节版本。

> 旧版 v3.61 全量包（5,708,027 B）使用同一套入口和 esbuild 参数，全局名也是 `PlanetsEngineFull`。

## 4. 完整性验证

| 检查 | 结果 |
|---|---|
| `tsc -p tsconfig.json` | 退出码 0，0 报错，生成 `dist/src` 下 5,236 个 `.js` |
| esbuild `--metafile` 输入清单 | 5,236 个 `dist/src/*.js` + 1 个入口，`dist/src` 文件全部命中，未打入 **0** 个 |
| 原生 `import(dist/src/index.js)` 导出数 | **7,563** |
| 单文件包加载后的 `PlanetsEngineFull` 导出数 | **7,563**，与原生导出名排序后逐项比较 **identical = true** |
| 冒烟测试（Node `vm` 隔离上下文） | 建 `Body` 恒星 + `Body.orbit` 地球，`new World({dt:900,integrator:'hermite4'})`，`world.add(sun, earth); world.step()` 返回 `time=900`，2 个天体，地球日心距 `1.000000000000181 AU` |
| 关键导出存在性 | `World`、`Body`、`MATERIALS`、`v3`、`AU`、`DAY`、`YEAR`、`accelerations`、`determineCelestialType`、`Composition`、`worldCheckpoint` 全部存在 |
| API 冒烟（单文件包） | 分组配置 `groups.core/gravity` 构造成功；`registerSystem({stage:'postStep'})` 注册成功；`serializeWorld` / `serializeWorldV2` + `validateWorldSnapshotV2` 通过；`worldCheckpoint` 保存→`restore` 还原 2 天体；`worldSchedulerV2` 返回完整调度计划与实时系统清单 |
| v3.69 API 冒烟 | `World` 存在，`World.prototype.stepSurfaceFrame` 为函数；单文件包导出 7,563 个与原生 ESM 逐项一致 |

说明：单文件包只包含引擎运行时（`src/` 编译后的全部模块）；源码工程里的 `demo/`（Three.js 与 WebGPU 演示页）、`bin/`（CLI）、`tests/`、`docs/` 不参与运行时打包，保留在源码归档中。

## 5. 浏览器 / JS 中的用法

### 基础：创建世界并推进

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
    integrator: 'hermite4' // 可选 verlet / hermite4 / hermite6 / hermite8
  });
  world.add(sun, earth);

  for (let i = 0; i < 10; i++) {
    const report = world.step(); // { dt, time, collisions, corrections }
    for (const e of report.collisions) console.log(e.classical, e.a, e.b, e.fragments);
  }
  console.log(world.stats());
</script>
```

Node 中可结合 `node:vm` 或直接把该文件当普通脚本执行后读取全局 `PlanetsEngineFull`；它不是 ESM 模块（没有 `export` 语句）。Node 22 下也可直接从源码工程 ESM 导入：`import { World, Body, MATERIALS, v3, AU } from './dist/src/index.js'`。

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

- 扁平 `WorldOptions` 仍完全兼容；`groups` 中同名字段优先于扁平字段。
- `groupWorldOptions(world.options)` 导出结构化视图；`resolveWorldOptions(input)` 生成完整扁平选项；未知分组/字段会抛错。

### 自定义仿真系统（六阶段调度）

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

- 阶段顺序：`postIntegrate → postStructure → postParticles → postCollisions → postTides → postStep`；阶段内按 `priority` 升序、`name` 字典序决胜。
- `world.listSystems()` / `world.systems.stats()` 查看内置与自定义系统及运行计数。
- `world.configureSystem(name, { priority?, interval?, enabled? })`（等价 `world.systems.configure`）运行时调整；`priority: null` / `interval: null` / `enabled: null` 恢复注册初值。
- `preStep` 不开放，所有自定义系统只能在积分通过后执行。
- 快照不保存自定义系统与运行时覆盖，反序列化后需重新 `registerSystem` / 配置。

### 状态快照、检查点与回放

```js
// v1 快照
const snap = PE.serializeWorld(world);          // 普通对象，可 JSON.stringify
const w2 = PE.deserializeWorld(JSON.stringify(snap));
PE.validateWorldSnapshot(snap);

// v2 快照（带 checksum）
const v2 = PE.serializeWorldV2(world);
PE.validateWorldSnapshotV2(v2);

// 检查点封套（推荐落盘方式）
const saved = PE.worldCheckpoint(world, {
  includeSubsystems: false,
  label: 'nightly',
  metadata: { build: 42 }     // 仅有限数值/字符串/布尔/null/数组/纯对象，无循环
});
saved.envelopeJson;           // 自描述封套 JSON（format: planets-engine-checkpoint，含 envelopeChecksum）
saved.json;                   // 裸 v2 检查点 JSON（向后兼容）
saved.subsystemSummary;       // { present, world, bodies, worldKeys, bodyKeys }
const restored = PE.worldCheckpoint(saved.envelopeJson, { mode: 'restore' });
```

- `worldCheckpoint` 还支持 restore 裸 v2 快照、v1 快照、旧保存结果 wrapper 与保存结果整体；`includeSubsystems` 仅 save 生效且严格 boolean（默认 `true`），restore 始终按快照实际内容恢复。
- `includeSubsystems: false` 省略 World/Body 的 `subsystems` 块，导出 core-only 快照（恢复后不保证子系统续算等价）。
- 持久子系统状态覆盖 genome/binary、mantle3d/mhd3d/radiation3d、柱模型、海洋/大气/感应网格、`systemTick`、`fragmentGroupSeq`/`streamGroups` 等；typed array 编码为 `{ __typedArray, values }` 并做维度校验。
- `worldReplay` 接受 v1 / v2 帧、检查点封套、`{snapshot}` 包装及对应 JSON 字符串，支持混合帧序列（最多 8 层包装）；快照不提供跨版本状态迁移。

### CLI（源码工程）

```bash
node bin/planets.js help
node bin/planets.js demo        # 太阳系 30 天演示
node bin/planets.js solar       # 太阳系完整天体状态
node bin/planets.js simulate    # 双星 + 行星自定义模拟
node bin/planets.js info        # 引擎信息与 API 概览
node bin/planets.js benchmark   # 性能基准
node bin/planets.js parity      # 5555 项 parity 校验
```

### 本地演示（源码工程）

```bash
cd planets-engine
python3 -m http.server 8123 --bind 127.0.0.1
# 浏览器打开 http://127.0.0.1:8123/demo/index.html
# 原生 WebGPU 版：http://127.0.0.1:8123/demo/webgpu.html
```

- Three.js 版场景：太阳系 / 巨撞击 / 洛希撕裂 / 土星环；支持选择、添加、删除、聚焦、改名、暂停、重置、速度调节与物理开关。
- WebGPU 版：自绘 WGSL 管线、不依赖 CDN，含太阳系 / 巨撞击 / 洛希撕裂 3 个场景；无 GPU 环境可用 `?offscreen=1` 走离屏纹理诊断。
- 四个场景的物理参数在 `src/presets.ts`。

## 6. 测试与 parity

```bash
# 物理核测试（449 项）
node --test tests/engine.test.mjs

# 全量测试（5,672 个测试文件，13,997 项）
node --experimental-test-isolation=none --test tests/*.test.mjs

# parity harness（5,555 项）
node scripts/parity-harness.mjs
```

- `PARITY.md` 是子系统 parity 账本：每行给出子系统、已实现内容、测试状态与**显式边界**；状态为 frozen（v3.69，覆盖级近似 parity：18/18 子系统均有实现与测试）。
- `tests/` 覆盖 5,672 个 `*.test.mjs` 文件（13,997 项）；`tests/engine.test.mjs` 是物理核 449 项测试。
- 单文件包的完整性验证（模块/导出逐项一致 + Node VM 冒烟 + API 冒烟）见第 4 节。

### 已知边界（摘要，完整列表见源码归档 `README.md` / `PARITY.md`）

- 18/18 子系统按**覆盖级近似 parity** 交付，**不保证与参考实现逐行数值等价**。
- `hermite6/8` 为 Richardson 外推，不是解析 snap/crackle 导数的 6/8 阶 Hermite；阶数与精度对齐，实现路径不同。
- 碎块仍是刚体球，且只再碎一代（`generation > 0` 只合并或弹开）；以代际上限 + `maxBodies` 合并控制碎块总量。
- 三维大气 / 二维感应 / 三维感应默认关闭，开启后按固定低分辨率网格推进；3D 地幔 / 海洋 / MHD / 光化学等为缩比粗网格模型，不是完整全分辨率求解器。
- 相对论覆盖 1PN/2PN/2.5PN、PN jerk、Kerr 诊断、NR 替代波形与反冲拟合；强场并合仍走替代波形，不做网格数值相对论。
- 块时间步有 KDK/Hermite 子循环与一层滞回细化；跨层碰撞排序未做。
- 快照不持久化自定义系统与运行时覆盖；不提供跨版本状态迁移。

## 7. 版本说明（v3.69.0）

- 模块数 5,236、导出 7,563；相对 v3.68.0（5,180 模块 / 7,087 导出）新增 56 个模块、476 个导出，保持全局名 `PlanetsEngineFull` 与主入口向后兼容。
- v3.69.0 在 v3.68.0（R41）基础上完成 R42–R89：
  - Surface CPU 编辑/读回闭环：Surface 编辑命令准备、SurfaceReadback、MaterialTracker、TransferMaterial、PrepareTransferDataJob、SurfaceCellInspectorSystem 与 World 碰撞/读回接线。
  - DOTS 积分器与计算层：Hermite 4/6/8 预测-校正、OrientationIntegrator、TimestepSystem 子步调度/预算/OrbitTree 同步、GravityTree/OrbitCalculator/TimeStepUtilities/TimeStepData、KNN/QuadtreeECS/BVH/Trail/GPULaser、OrbitalElementsUtils、ExpansionSystem、GlobalDrag/SimulationProperties。
  - US 物理系统端口与全树覆盖收口：StarSystem、StellarLookup、EntityTypeFactory、AppearanceStamp、MassTransfer、UpdateCompositionLayers、Elements、Temperature（全 8 Job）、LifetimeDecay、SmoothDouble/SmoothObliquity、InstantiateCore、Fireworks、Categorization、GameLifecycle；全树 205 个 `*System.cs` 覆盖核对 ported 144 / partial 0 / shell 54 / wrapper 7 / gap 0。
  - World 可选接线：`WorldOptions.usPhysics` 14 项开关（全部默认关闭），默认路径不变，parity 四个快照 hash 不变。
- 已知边界：无 WebGL/WebGPU compute shader 后端；Surface 与部分 US 公式为 CPU 行为近似；54 个宿主/渲染/UI 壳与 7 个 ECS CommandBuffer 调度壳不纳入纯物理内核；独立 CPU 计算层端口保持独立，不替换 World 默认路径。详见源码归档 `PARITY_AUDIT.md` 与 `US_SYSTEM_COVERAGE.md`。
- 原始完整开发记录（`README.md`、`使用说明.md`、`快速开始.md`、`PARITY.md`、`PARITY_AUDIT.md`、`US_SYSTEM_COVERAGE.md`）位于源码归档根目录。

## 8. 许可

planets-engine 采用 MIT License（源码 `package.json` 与 README 标注）。本项目为独立实现，不包含任何原版代码、资源文件或商标素材。