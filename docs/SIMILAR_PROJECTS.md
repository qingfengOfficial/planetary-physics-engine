# 相似项目调研与定位对比（中文版）

> **免责声明**：本调研为独立文档，与 Universe Sandbox 的开发商、发行商无任何关联、授权或背书关系；相关名称仅用于描述性比较，商标归其权利人所有。

> 调研对象：[qingfengOfficial/planetary-physics-engine](https://github.com/qingfengOfficial/planetary-physics-engine)（planets-engine v3.65.0）
> 调研日期：2026-12-29
> 数据来源：GitHub Search API 与 GitHub REST API（仓库元数据 + 公开 README）
> 说明：Star、许可证、语言、更新时间均为 2026-12-29 快照；功能对比依据公开描述与 README，未逐个仓库做源码级审计。
> English version: [SIMILAR_PROJECTS.en.md](SIMILAR_PROJECTS.en.md)

## 结论

GitHub 上**有相似项目，但直接对标的开源项目很少**：

- Universe Sandbox 本体是商业闭源软件，不在 GitHub 开源。
- 高星项目主要集中在两类：**太阳系/天文可视化**（Celestia、OpenSpace、Solar-Wanderer、jsOrrery）和 **N 体引力库/演示**（nbodysim、particular、grav_sim）。
- 直接自称 Universe Sandbox 克隆/仿制的仓库搜索结果只有少数几个，Star 在 0–2 之间，属于小实验或半成品。
- **定位空白**：开源、跨平台（浏览器 + Node）、单文件零依赖、覆盖 18 类行星物理/演化子系统的 TypeScript 引擎，目前只有本仓库具备这类完整度。

## 相似项目清单

### 1. 太阳系/宇宙模拟器（最接近交互形态）

| 项目 | Star | 语言 | 许可证 | 最近更新 | 定位与特点 |
|---|---:|---|---|---|---|
| [KikiLetGo/UniverseSim](https://github.com/KikiLetGo/UniverseSim) | 284 | JavaScript | 无 | 2021-02-20 | 宇宙模拟程序，含多组双星/三体/碰撞剧本数据；已停更 |
| [qunabu/Gravity](https://github.com/qunabu/Gravity) | 226 | TypeScript | GPL-3.0 | 2026-09-21 | TypeScript + Three.js 太阳系重力轨道模拟器，有 43 步引导与自由探索，程序化贴图 |
| [mgvez/jsorrery](https://github.com/mgvez/jsorrery) | 431 | JavaScript | MIT | 2026-11-28 | WebGL 太阳系与轨道力学模拟器，行星位置可按日期精确计算 |
| [hyqzz/Solar-Wanderer](https://github.com/hyqzz/Solar-Wanderer) | 800 | JavaScript | MIT | 2026-11-13 | 浏览器 1:1 实时太阳系探索器，NASA JPL 星历、WebGL2 + Three.js，偏探索展示 |
| [celestiary/web](https://github.com/celestiary/web) | 54 | JavaScript | 无 | 2026-12-21 | 浏览器天文模拟器：太阳系、恒星和星系，使用 VSOP87 / ELP 等星历 |
| [tmanderson/Accrete.js](https://github.com/tmanderson/Accrete.js) | 40 | JavaScript | 无 | 2026-01-27 | 按 Dole 论文实现的行星系统形成模拟，只覆盖行星形成阶段 |
| [sksalahuddin2828/NASA](https://github.com/sksalahuddin2828/NASA) | 243 | Python | 无 | 2023-07-14 | Python 的行星/轨道/太阳系 3D 可视化项目集合，已停更 |

### 2. 科研向行星演化与天体可视化

| 项目 | Star | 语言 | 许可证 | 最近更新 | 定位与特点 |
|---|---:|---|---|---|---|
| [VirtualPlanetaryLaboratory/vplanet](https://github.com/VirtualPlanetaryLaboratory/vplanet) | 172 | C | MIT | 2026-12-29 | 虚拟行星模拟器：耦合 ODE 模拟行星系统长期演化，偏科研与宜居性/大气/气候 |
| [CelestiaProject/Celestia](https://github.com/CelestiaProject/Celestia) | 2443 | C++ | GPL-2.0 | 2026-12-22 | 实时 3D 天文可视化，偏展示与天文数据浏览 |
| [OpenSpace/OpenSpace](https://github.com/OpenSpace/OpenSpace) | 1365 | C++ | NOASSERTION | 2026-12-26 | 开源天文可视化平台，用于展示与探索大型天文数据集 |
| [cosmoscout/cosmoscout-vr](https://github.com/cosmoscout/cosmoscout-vr) | 432 | C++ | NOASSERTION | 2026-12-23 | 虚拟宇宙/行星数据集可视化平台 |

### 3. N 体引力库与物理模拟

| 项目 | Star | 语言 | 许可证 | 最近更新 | 定位与特点 |
|---|---:|---|---|---|---|
| [timokoesters/nbodysim](https://github.com/timokoesters/nbodysim) | 513 | Rust | 无 | 2021-11-04 | 实时 3D N 体模拟，已停更 |
| [Canleskis/particular](https://github.com/Canleskis/particular) | 173 | Rust | Apache-2.0 | 2026-03-06 | Rust N 体交互库，支持 Barnes-Hut 与 GPU，不含积分器 |
| [alvinng4/grav_sim](https://github.com/alvinng4/grav_sim) | 140 | C | MIT | 2026-10-19 | C/Python N 体引力库，含 10 种积分器与 Barnes-Hut |
| [nuzzles/nbody-wasm-sim](https://github.com/nuzzles/nbody-wasm-sim) | 253 | Rust | 无 | 2022-12-01 | Rust + WebGPU 的 N 体 WASM 模拟演示 |
| [aromanro/SolarSystem](https://github.com/aromanro/SolarSystem) | 67 | C++ | GPL-3.0 | 2025-12-29 | C++ + OpenGL 太阳系模拟器，使用 Verlet 积分 |

### 4. 太空游戏/飞行模拟（非行星沙盒）

| 项目 | Star | 语言 | 许可证 | 最近更新 | 定位与特点 |
|---|---:|---|---|---|---|
| [orbitersim/orbiter](https://github.com/orbitersim/orbiter) | 2032 | C++ | MIT | 2026-12-29 | Orbiter 太空飞行模拟器，偏航天器飞行 |
| [pioneerspacesim/pioneer](https://github.com/pioneerspacesim/pioneer) | 1963 | C++ | 无 | 2026-12-18 | 太空探索冒险游戏，偏飞船与星际探索 |

## 能力维度对比（代表性项目）

| 能力 | 本仓库 planets-engine | Gravity | jsOrrery | Solar-Wanderer | VPLanet | Accrete.js | particular / grav_sim |
|---|---|---|---|---|---|---|---|
| 定位 | 全子系统行星物理引擎 | 太阳系轨道模拟/教学 | 太阳系星历轨道模拟 | 实时太阳系探索 | 科研向行星演化模拟 | 行星系统形成 | N 体引力库 |
| 语言/运行环境 | TypeScript/单文件 JS，浏览器 + Node | TypeScript/Three.js | JavaScript/WebGL | JavaScript/Three.js | C/命令行 | JavaScript/浏览器 + Node | Rust / C、Python |
| N 体引力与多积分器 | 有（Verlet、Hermite 4/6/8、Barnes-Hut 等） | 有（轨道重力模拟） | 轨道计算 | 星历位置 | 耦合 ODE 演化 | 不涉及 | 有（库） |
| 碰撞与碎裂 | 有（碰撞结局、碎裂、碎块预算） | 公开说明未提及 | 未提及 | 未提及 | 未提及 | 未提及 | 一般不涉及 |
| 潮汐、自转、形变 | 有（潮汐加热/锁定、形变张量） | 未提及 | 未提及 | 未提及 | 部分科研模型 | 未提及 | 未提及 |
| 大气、气候、磁场、恒星演化 | 有（多子系统） | 未提及 | 未提及 | 未提及 | 有（大气/气候/宜居性等） | 未提及 | 未提及 |
| 浏览器 3D 渲染/交互界面 | 不含渲染（引擎与渲染分离，可接 Three.js） | 有 | 有 | 有 | 无 | 有简单 WebGL 演示 | 无（库） |
| 单文件零依赖发行 | 有（单文件 JS，6,936 导出） | 否 | 否 | 否 | 否 | 否 | 否 |

## 本仓库的差异化定位

1. **全链路物理演化**：N 体引力、碰撞碎裂、潮汐锁定与形变、大气气候、磁场、行星环、恒星演化、地质、生命、辐射等 18 类子系统在同一引擎内耦合。
2. **引擎与渲染解耦**：只输出数值状态与事件，不绑定渲染器；可直接作为 WebGL/Three.js 前端、Node 服务或 AI Agent 的物理后端。
3. **单文件零依赖**：5,163 个 TypeScript 模块构建为 5.99 MB 单文件 IIFE（6,936 个导出），浏览器 `<script>` 与 Node 都能直接运行。
4. **开源许可证**：MIT，便于商用与二次开发。
5. **差异化功能**：碰撞后的并合、质量/体积/行星类型演化、塑性形变与碎块生成等能力，公开的高星项目中少见完整实现。

## 局限与说明

- 本仓库目前 0 Star、仓库较新，搜索曝光与社区认知仍在起步阶段。
- 宽泛搜索词（如 planet simulator、solar system simulator）结果量在 1,000 以上，短期排名受压；精准长尾词（universe sandbox engine、universe sandbox alternative、开源 宇宙沙盘 等）已可排到前列。
- 以上对比来自公开仓库描述与 README；如需决策级对比，建议对候选项目做源码级功能核验。