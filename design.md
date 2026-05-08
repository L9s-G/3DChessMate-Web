# ChessMate Web 技术设计文档

## 1. 资源存放规范 (Assets Structure)

为了确保构建工具（如 Trunk）能正确打包资源，并让 Rust 代码能定位到二进制文件，必须遵循以下目录结构：

### 1.1 3D 模型资产

- **目录：** `/assets/models/`
- **文件：**
    - `chess_set_1k.gltf` (主场景文件，定义节点层级与材质引用)
    - `chess_set.bin` (几何数据与动画关键帧的二进制块)
    - `textures/` (PBR 贴图目录，包含棋盘与棋子的 diff/nor/arm 三件套)
- **说明：** 使用 Poly Haven 提供的 glTF 原始格式，Bevy 原生支持加载，无需转换为 `.glb`。

### 1.2 象棋引擎资产

- **目录：** `/assets/engine/`
- **文件：**
    - `stockfish-18-lite.js` (Worker 胶水代码)
    - `stockfish-18-lite.wasm` (编译后的引擎核心)
- **说明：** 必须使用 lite 版本以兼顾 Web 端的加载速度。

## 2. 项目初始化配置

### 2.1 依赖管理 (Cargo.toml)

核心依赖项应包括：

- **bevy:** 3D 渲染与 ECS 框架。
- **bevy_mod_picking:** 3D 物体点击交互。
- **bevy_tweening:** 处理棋子抛物线等非线性动画。
- **shakmaty:** 高性能 Rust 象棋逻辑库。
- **wasm-bindgen-futures:** 用于处理 window.ai 的异步请求。

### 2.2 构建工具 (Trunk.toml)

Trunk 必须配置为自动监听并同步 `assets` 目录：

```toml
[[assets]]
stage = "build"
source = "assets"
```

## 3. 核心运行逻辑

### 3.1 AI 教练调度 (Hybrid AI Adapter)

1. **优先级 1：** 用户提供的 Cloud API (OpenAI 兼容格式)。
2. **优先级 2：** Chrome 本地 Gemini Nano (window.ai)。
3. **回落方案：** 若以上皆不可用，UI 引导用户配置 API 信息（Key & BaseURL）。

### 3.2 离线化 (PWA)

- 在项目根目录放置 `sw.js`，拦截所有对 `/assets/` 路径的请求并进行离线缓存。

## 4. 自动化开发提示 (For Claude Code/OpenCode)

- **渲染主轴：** 所有的 3D 渲染必须在 `src/main.rs` 的 Bevy App 中完成。
- **引擎隔离：** Stockfish 必须在独立的 Web Worker 中初始化，不得阻塞 Wasm 主线程。
- **坐标映射：** 将 FEN 字符串解析后的棋子坐标映射至 Bevy 的 3D 空间（基准单位：1.0 对应一个棋盘方格）。
