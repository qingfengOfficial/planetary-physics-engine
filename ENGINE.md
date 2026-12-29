# planets-engine v3.65.0 单文件引擎包

本仓库的 [`planets-engine-v3.65.0-full.js`](planets-engine-v3.65.0-full.js) 由 **planets-engine v3.65.0** 完整源码工程编译并合并为**一个 JS 文件**，可以直接用 `<script>` 引入，或在任意 JS 运行环境中加载。

| 项目 | 值 |
|---|---|
| 引擎版本 | `3.65.0`（`package.json` version / 源码 README 标题均为 v3.65） |
| 单文件包 | `planets-engine-v3.65.0-full.js` · **5,988,088 字节** |
| SHA-256 | `bc6397069faab10de7e32fe23a45380133d7ae25d270d617f18fd5a64066a37b` |
| 源码工程包 | `planets-engine-v3.65.0-source.tar.gz` · **15,054,650 字节** |
| 源码包 SHA-256 | `a1b41734191304c5d7080ed9c3c01ae7b1037796d240fda2854d341e461734fc` |
| 打包格式 | IIFE，全局变量 `PlanetsEngineFull`，ES2020，压缩，`legal-comments=none` |
| 模块 | `dist/src` 下 **5,163** 个 JS 模块全部打入（缺失 0） |
| 导出 | **6,936** 个导出；与原生 ESM 入口 `dist/src/index.js` 的导出名逐项一致（缺失 0） |
| 引擎自述测试 | 全量 `tests/*.test.mjs` 13,333 项，parity harness 5,555 项（来自源码工程 README） |
| 许可证 | MIT |

## 1. 引擎定位

**planets-engine 是《引力纪元》唯一的物理仿真引擎（物理 / 演化内核）**，从 **Universe Sandbox v36.4.4** 反编译源码逐条抽出公式、重写成 TypeScript 的 N 体引力 / 潮汐 / 撞击碎裂 / 大气气候 / 恒星演化等物理引擎，浏览器与 Node 直接运行，零第三方运行时依赖。v3.65 的 `src/` 共 5,163 个 TypeScript 模块，`package.json` 的主入口与 `exports["."]` 都指向 `./dist/src/index.js`；本次就是从这个正式主入口全量导出的。

定位要点：

- **唯一引擎，不是多引擎体系**：没有经典引擎 / 多引擎切换，没有引擎总开关，升级 = 替换同一引擎的版本，而不是新增第二套引擎。
- **负责物理与演化，不负责渲染**：输出数值状态与事件（位置 / 速度 / 质量 / 温度 / 成分 / 碰撞结果等）；画面渲染、交互、场景、存档、日志与时间控制由调用方（游戏或宿主应用）实现。
- **零第三方运行时依赖**：纯 TypeScript 编译产物，浏览器 `<script>`、任意 JS 运行时、Node 均可直接运行；不需要后端服务。
- **引擎内部覆盖**：N 体引力积分（verlet / hermite4 / hermite6 / hermite8 等）、Barnes-Hut 引力树、碰撞 / 并合 / 洛希撕裂 / 自转 / 碎裂、潮汐锁定与潮汐加热、形变张量、大气逃逸与气候、宜居带、多层温室、磁场与行星环、内部结构、恒星演化、轨道共振、相对论修正、生命与遗传、组成与质量追踪、World 调度系统与检查点等。
- **分发形态**：① 单文件 JS 包（本仓库，供外部复用、测试与集成）；② 完整源码工程归档（含 `src/`、`dist/`、`tests/`、`docs/`、`demo/`、`bin/`）。
- **本仓库范围**：只发布引擎本体与引擎文档；不包含游戏主包、游戏源码、游戏截图或其他非引擎内容。

## 2. 如何编译合并

```bash
# 1) 解压源码工程
tar -xzf planets-engine-v3.65.0-source.tar.gz
cd planets-engine

# 2) 全量编译 TypeScript → dist/（tsc 6.0.3，0 报错）
rm -rf dist
tsc -p tsconfig.json
find dist/src -name '*.js' | wc -l     # 5163

# 3) 用 esbuild 0.28.2 合并成单个 IIFE 文件
cat > pe365-full-entry.js <<'EOF'
export * from '/绝对路径/planets-engine/dist/src/index.js';
EOF
npx --yes esbuild@0.28.2 pe365-full-entry.js \
  --bundle --format=iife --global-name=PlanetsEngineFull \
  --minify --target=es2020 --legal-comments=none \
  --outfile=planets-engine-v3.65.0-full.js
```

最后在压缩产物前加一段说明头注释（来源、编译方式、导出统计、构建日期），即本仓库发布的 5,988,088 字节版本。

> 旧版 v3.61 全量包（5,708,027 B）使用同一套入口和 esbuild 参数，全局名也是 `PlanetsEngineFull`。

## 3. 完整性验证

| 检查 | 结果 |
|---|---|
| `tsc -p tsconfig.json` | 退出码 0，0 报错，生成 `dist/src` 下 5,163 个 `.js` |
| esbuild `--metafile` 输入清单 | 5,163 个 `dist/src/*.js` + 1 个入口，`dist/src` 文件全部命中，未打入 **0** 个 |
| 原生 `import(dist/src/index.js)` 导出数 | **6,936** |
| 单文件包加载后的 `PlanetsEngineFull` 导出数 | **6,936**，与原生导出名排序后逐项比较 **identical = true** |
| 冒烟测试（Node `vm` 隔离上下文） | 建 `Body` 恒星 + `Body.orbit` 地球，`new World({dt:900,integrator:'hermite4'})`，`world.add(sun, earth); world.step()` 返回 `time=900`，2 个天体，地球日心距 `1.000000000000181 AU` |
| 关键导出存在性 | `World`、`Body`、`MATERIALS`、`v3`、`AU`、`DAY`、`YEAR`、`accelerations`、`determineCelestialType`、`Composition`、`worldCheckpoint` 全部存在 |

说明：单文件包只包含引擎运行时（`src/` 编译后的全部模块）；源码工程里的 `demo/`（Three.js 演示页）、`bin/`（CLI）、`tests/`、`docs/` 不参与运行时打包，保留在源码归档中。

## 4. 浏览器 / JS 中的用法

```html
<script src="planets-engine-v3.65.0-full.js"></script>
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
  }
  console.log(world.stats());
</script>
```

Node 中可结合 `node:vm` 或直接把该文件当普通脚本执行后读取全局 `PlanetsEngineFull`；它不是 ESM 模块（没有 `export` 语句）。

## 5. 许可

planets-engine 采用 MIT License（源码 `package.json` 与 README 标注）。其公式和系统语义参考 Universe Sandbox v36.4.4 反编译源码重写，不包含原版资源文件。
