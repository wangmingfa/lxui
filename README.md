# lxui

用流星语言（`lx`）实现的 UI 框架：声明式 `ui` DSL + 值树组件模型，自带布局、事件派发、绘制、主题、图标与无障碍语义，适合直接构建桌面应用界面。

> 本仓库由 [`wangmingfa/liuxing-lang`](https://github.com/wangmingfa/liuxing-lang) 的 `packages/lxui` 拆分而来；完整设计稿仍维护在主仓库 `docs/design/`。

## 亮点

- **纯 lx 的 UI 内核**：组件、布局、事件分发、绘制与 DSL 绑定全部用 `lx` 编写，可读可改、零外部运行时依赖。
- **声明式 `ui` DSL**：用 `<column>`、`<button>`、`<tabs>` 等标签搭界面，同时保留 `style` 逃生舱；所有对外控件都同步提供 DSL 用法。
- **完整布局与交互模型**：支持 flex / stack / grid、浮层、滚动、缩放，以及命中测试、焦点管理、键盘快捷键与文本选区。
- **从绘制到位图输出**：内置文本排版、图标、主题、图片解码、PNG 编码与无障碍树，可离屏渲染做快照回归。
- **动画与低开销重绘**：支持 `<transition>` 声明式属性/入场/退场过渡、分段滑块等控件动画，以及 damage 增量重绘。
- **统一应用运行时**：`run_app` / `run_app_window` 直接驱动窗口、事件循环、高 DPI 送帧；支持主窗之外的独立悬浮面板（无边框、置顶、透明、点击穿透等）。
- **丰富控件与可交互画廊**：覆盖表单、选择、日期、导航、表格、树、分页、弹层、菜单、代码编辑器等场景，`gallery_demo` 可逐个点开体验。

## 在项目中引用

在你的 `lx` 项目根目录 `lx.toml` 的 `[deps]` 中加入：

```toml
[deps]
lxui = { git = "https://github.com/wangmingfa/lxui.git", rev = "1b8cc7a410a320a8170dbdd47167ec3574eee2ab" }
```

也可以引用本地目录（例如和本仓库同级）：

```toml
[deps]
lxui = { path = "../lxui" }
```

- `lxui` 会通过 `lx.toml` 自动带入 [`lxpf`](https://github.com/wangmingfa/lxpf) 依赖；`lxpf` 的 FFI 声明与平台链接参数会由入口包自动收集，应用不需要重复写 `[[ffi]]`。
- 建议在 `rev` 中锁定提交号，避免上游变动影响你的项目；升级时更新 `rev` 即可。
- 最小使用示例见 [`examples/hello/main.lx`](examples/hello/main.lx)，更多控件用法见 [`examples/gallery_demo/`](examples/gallery_demo/) 与 [`gallery_demo` 源码](examples/gallery_demo/main.lx)。

## 快速开始

需要 `PATH` 上有 `lx` 编译器（安装方式见[主仓 README](https://github.com/wangmingfa/liuxing-lang#安装-lx)），或设置 `LX_BIN=/path/to/lx`。

```sh
# 最小布局示例
lx run examples/hello/main.lx

# 控件画廊（可交互）
lx run examples/gallery_demo/main.lx

# 纯 lx 端到端回归
LX_BIN=/path/to/lx lx test tests/lxui_e2e.lx -j 2

# 全仓库静态检查
lx check .
```

## 文档

- [lxui 设计稿](https://github.com/wangmingfa/liuxing-lang/blob/main/docs/design/流星语言lxui设计-v1.md)
- [独立悬浮窗口设计](https://github.com/wangmingfa/liuxing-lang/blob/main/docs/design/流星语言lxui独立悬浮窗口设计-v1.md)
- [代码编辑器控件设计](https://github.com/wangmingfa/liuxing-lang/blob/main/docs/design/流星语言lxui代码编辑器控件设计-v1.md)
- `examples/`：每个模块都有可运行示例；`tests/lxui_e2e.lx`：端到端回归用例。

## 未来规划

- 持续打磨控件覆盖、交互细节与无障碍语义，补齐更多真实应用常用场景。
- 优化布局、文本排版、动画与增量绘制性能，降低大界面与复杂交互的帧开销。
- 扩展图片格式、字体与平台能力的可插拔适配，保持核心模块纯 lx、跨平台一致。
- 与 [linc](https://github.com/wangmingfa/linc) 等上层应用联动，沉淀代码编辑器、设置页等复杂组件能力。

## 相关仓库

- [liuxing-lang](https://github.com/wangmingfa/liuxing-lang)：`lx` 语言、编译器与文档
- [lxpf](https://github.com/wangmingfa/lxpf)：平台原语薄层
- [linc](https://github.com/wangmingfa/linc)：用流星语言实现的桌面代码编辑器
