# planets-engine

**《引力纪元》唯一的物理仿真引擎（物理 / 演化内核）** — 从 **Universe Sandbox v36.4.4** 反编译源码逐条抽出公式、重写为 **TypeScript** 的 N 体引力 / 潮汐 / 撞击碎裂 / 大气气候 / 恒星演化物理引擎。纯数值计算、零第三方运行时依赖，浏览器与 Node 均可运行。

> 本仓库只发布**引擎本体**：单文件 JS 包、完整源码归档和引擎文档；不包含游戏主包、游戏源码、游戏截图或其他内容。

## 引擎定位

- **唯一物理仿真引擎**：负责《引力纪元》的物理与演化计算；不是渲染引擎，也不是多引擎体系（无经典引擎/多引擎切换，无引擎总开关，升级 = 替换同一引擎的版本）。
- **负责“算什么”，不负责“怎么画”**：输出数值状态与事件（位置 / 速度 / 质量 / 温度 / 成分 / 碰撞结果等）；渲染、界面、场景、存档、日志与时间控制由调用方实现。
- **零第三方运行时依赖**：纯 TypeScript 编译产物，无 WASM / 原生模块硬依赖，无 Node.js 后端要求；可在浏览器 `<script>`、任意 JS 运行时与 Node 中直接执行。
- **分发形态**：
  1. **单文件 JS 包**（本仓库 [`planets-engine-v3.65.0-full.js`](planets-engine-v3.65.0-full.js)）— 全量运行时打包为 IIFE，全局变量 `PlanetsEngineFull`；
  2. **完整源码工程归档**（Release 资产 `planets-engine-v3.65.0-source.tar.gz`，含 `src/`、`dist/`、`tests/`、`docs/`、`demo/`、`bin/`）。

## 下载（Release v3.65.0）

| 文件 | 说明 | 大小 |
|---|---|---:|
| [planets-engine-v3.65.0-full.js](https://github.com/qingfengOfficial/planets-engine/releases/download/v3.65.0/planets-engine-v3.65.0-full.js) | 全量单文件 JS 引擎（IIFE，全局 `PlanetsEngineFull`，ES2020 压缩） | 5,988,088 B |
| [planets-engine-v3.65.0-source.tar.gz](https://github.com/qingfengOfficial/planets-engine/releases/download/v3.65.0/planets-engine-v3.65.0-source.tar.gz) | 完整源码工程（5,163 个 TS 源码模块 + 编译产物 + 测试 + 文档 + demo） | 15,054,650 B |
| [SHA256SUMS.txt](https://github.com/qingfengOfficial/planets-engine/releases/download/v3.65.0/SHA256SUMS.txt) | 上述文件的 SHA-256 校验清单 | — |

单文件 JS 包同时保存在仓库内：[`planets-engine-v3.65.0-full.js`](planets-engine-v3.65.0-full.js)。

**SHA-256**

- `planets-engine-v3.65.0-full.js`：`bc6397069faab10de7e32fe23a45380133d7ae25d270d617f18fd5a64066a37b`
- `planets-engine-v3.65.0-source.tar.gz`：`a1b41734191304c5d7080ed9c3c01ae7b1037796d240fda2854d341e461734fc`

## 快速使用

```html
<script src="planets-engine-v3.65.0-full.js"></script>
<script>
  const PE = window.PlanetsEngineFull;

  const sun = new PE.Body({
    mass: 1.989e30, radius: 6.96e8, position: PE.v3(),
    material: PE.MATERIALS.star, kind: 'star'
  });
  const earth = PE.Body.orbit(sun, PE.AU, { mass: 5.972e24, radius: 6.371e6 });

  const world = new PE.World({ dt: 900, integrator: 'hermite4' });
  world.add(sun, earth);
  for (let i = 0; i < 10; i++) world.step();
  console.log(world.stats());
</script>
```

## 版本与完整性（v3.65.0）

| 项目 | 值 |
|---|---|
| 版本 | `3.65.0`（`package.json` version / 源码 README 标题均为 v3.65） |
| 模块 | `src/` 与 `dist/src/` 各 **5,163** 个 TypeScript / JS 模块 |
| 导出 | **6,936** 个导出；单文件包与原生 ESM 入口 `dist/src/index.js` 导出名逐项一致（缺失 0） |
| 打包 | esbuild 0.28.2 `--bundle --format=iife --global-name=PlanetsEngineFull --minify --target=es2020 --legal-comments=none` |
| 冒烟测试 | Node 隔离 VM：恒星 + `Body.orbit` 地球，`World.step()` 返回 `time=900`，2 天体，日心距 `1.000000000000181 AU` |
| 引擎自述测试 | 全量 `tests/*.test.mjs` 13,333 项，parity harness 5,555 项（来自源码工程 README） |
| 许可证 | MIT |

## 文档

- [ENGINE.md](ENGINE.md)：引擎定位、编译合并方法、完整性验证、浏览器/Node 用法、许可说明。

## 许可

planets-engine 采用 **MIT License**（源码 `package.json` 标注）。其公式与系统语义参考 Universe Sandbox v36.4.4 反编译源码重写，不包含原版资源文件。
