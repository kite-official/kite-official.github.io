---
name: kite-extension-developer
description: 指导用户或任意 AI Agent 从零完成一个 Kite 原生扩展（Rust cdylib + CPUI 0.4.2 立即模式，Kite 插件 ABI v1 / kite-sdk 0.3）的创建、实现、本地离屏预览联调、CI 发布与上架扩展商店。当用户想在 Kite 中开发插件/扩展、集成自己的工具界面、或把扩展上架到 Kite 扩展商店时使用本指南。
---

# Kite 扩展开发指南（GUIDE.md）

本文件面向 **用户本人或任意 AI Agent**（Claude Code、Codex、Cursor、ChatGPT 等）。照着做，即可从零做出一个能被 **Kite 扩展商店**发现、安装并运行的原生扩展。

> 在线地址：<https://kite-official.github.io/GUIDE.md> · 官网：<https://kite-official.github.io/> · 主仓库：<https://github.com/kite-official/kite> · 模板仓库：<https://github.com/kite-official/kite-ext-color>

## 1. 这是什么、适用版本

Kite 扩展就是一个**独立的 Rust `cdylib`（Windows DLL）**：用 `kite-sdk` 0.3 的 `Plugin` trait 接入宿主，在宿主交给你的 `&mut cpui::Ui` 上以 **CPUI 0.4.2 立即模式**绘制界面，通过 `PluginCtx` 使用剪贴板、通知、打开链接等宿主服务。没有 WebView、HTML 或 JS 运行时；也不再有 GPUI。

| 项 | 值 |
| --- | --- |
| Kite 启动器 | **v0.4.6**（`kite.exe --version` 输出 `kite 0.4.6 · cpui 0.4.2 · plugin-abi 1`） |
| 扩展协议 | **Kite 插件 ABI v1**，导出 6 个必选 `kite_plugin_*` C 符号 + 可选 `kite_plugin_metadata` |
| SDK | **`kite-sdk` 0.3.0**（Rust 路径 `kite_sdk`，`publish = false`，不在 crates.io） |
| UI 框架 | **CPUI 0.4.2**，必须写 `cpui = "=0.4.2"`（宿主加载时精确匹配） |
| 扩展元数据（SDK 0.3+） | 可选 `kite_plugin_metadata`：`AUTHOR` / `ICON` / `ACCENT` / `HOMEPAGE`，用于 设置 → 扩展管理 的作者、着色图标与项目主页链接；缺省为空时宿主回退 DLL 名 / 通用图标 / 默认色 / 无链接 |
| 工具链 / 平台 | CI 固定 Rust **1.100.0**（`1.100.0-x86_64-pc-windows-msvc`）；Windows 10/11 x64 MSVC |
| 产物 | `cdylib`：`kite_ext_<name>.dll`（包名 `kite-ext-my-tool` → `kite_ext_my_tool.dll`） |

> **旧版 GPUI 扩展（`kite-sdk` 0.1 / `Extension` trait / `kite_extension_entry_v1`）在 v0.4.6 已不兼容**：宿主会报「此扩展基于旧版 GPUI 协议，请升级到 CPUI 版本」并拒绝加载。旧扩展必须按本指南用 `Plugin` 重写、重新编译、重新发布；旧 DLL 请移除。本指南只讲新协议。

## 2. 最短路径（Agent 抄本）

1. 读完本文；把 Kite **v0.4.6** 检出为兄弟目录 `../kite`（提供 `crates/kite-sdk` 与 `kite-preview`）。
2. 用模板建仓库：`gh repo create <你>/kite-ext-<name> --template kite-official/kite-ext-color --public --clone`（或网页 **Use this template**）。
3. 改 `Cargo.toml`：`name = "kite-ext-<name>"`、`version`、`description`；保留 `crate-type = ["cdylib"]`、`[workspace]`、`kite-sdk = { path = "../kite/crates/kite-sdk" }`、`cpui = "=0.4.2"`。
4. 改 `src/lib.rs`：实现 `Plugin` 的 `ID` / `NAME` / `KEYWORD` / `DESCRIPTION` / `VERSION`、`new`、`ui`，并填写 `AUTHOR` / `ICON` / `ACCENT` / `HOMEPAGE`（SDK 0.3 元数据），末尾 `export_plugin!(YourPlugin);`；同步改 README、截图、workflow 里的包名与 DLL 名。
5. 扩展仓库：`cargo test`、`cargo build --release`（详见 §8）。
6. 在 `../kite`：`cargo build -p kite-launcher --bins` 得到 `kite-preview.exe`；设好 `KITE_PLUGIN_DIR` / `KITE_DATA_DIR`，离屏渲染深色、浅色、带参数截图并查看（§8.2）。
7. `git add -A`（含 `Cargo.lock`，不要 `target/`）→ commit → push `main`；给仓库加 topic：`gh repo edit <你>/kite-ext-<name> --add-topic kite-ext`。
8. 对齐版本号后打 tag：`git tag v0.1.0 && git push origin main --tags`；等 Release 工作流产出 `kite-ext-<name>-windows-x64.zip`。
9. 在 Kite → **设置 → 扩展商店** 搜索安装（或把 zip / DLL 拖入 Kite），输入关键字并按 **Enter** 验证。

## 3. ABI v1 与旧 GPUI 扩展的区别

| 维度 | 旧 GPUI（已废弃） | 现在：Kite 插件 ABI v1 |
| --- | --- | --- |
| SDK / 入口 | `kite-sdk` 0.1，`Extension` trait，`export_extension!`，多命令 `commands` | `kite-sdk` 0.3，`Plugin` trait，`export_plugin!(T)`，单个 `KEYWORD`；可选元数据 `PluginMetadata` |
| 界面 | 返回 GPUI 元素树，依赖实体 / `cx` / 异步 | 直接画到宿主给的 `&mut cpui::Ui`，CPUI 0.4.2 立即模式 |
| 导出符号 | `kite_extension_entry_v1`（及 `_input` / `_mouse` / `_caret_v1`） | **6 个必选** `kite_plugin_*`：`kite_plugin_abi_version`、`kite_plugin_cpui_version`、`kite_plugin_manifest`、`kite_plugin_create`、`kite_plugin_render`、`kite_plugin_destroy`；**可选** `kite_plugin_metadata`（SDK 0.3+） |
| 宿主服务 | `ExtensionHost` / `HostHandle` / `HostCtx` | `HostApi`（C 回调表）+ `PluginCtx`（每帧安全封装） |
| 构建方式 | 放进 Kite 工作区一起编译，用共享的扩展构建工作流 | 独立 `cdylib` + 自包含 CI；不加入 Kite workspace |

**必须记住的硬约束：**

- **一个 DLL、一个插件、一个 `KEYWORD`**。`PluginManifest` 只有一个 `keyword`（小写 ASCII、无空格、全局唯一）；旧的「一个扩展多个命令 / 别名」不再注册为独立入口。多工具请折叠成**插件内标签页**，或 `关键字 工具 参数`（如 `timestamp md5 hello`、`json url a=1&b=2`）。
- **精确版本**：宿主加载时校验 `kite_plugin_abi_version() == 1`、`kite_plugin_cpui_version() == "0.4.2"`；不匹配或缺少任一必选符号即拒绝加载。不要加 `cpui = "0.4.3"` 或第二份 `cpui`。
- **元数据是可选的**：`kite_plugin_metadata`（`PluginMetadata { abi_version, accent, author, icon, homepage }`）是 SDK 0.3 新增的可选导出，不改变 `ABI_VERSION = 1`；用旧 `kite-sdk` 0.2 编译的插件没有它也能加载（设置页回退 DLL 名 / 通用图标 / 无主页链接）。用 SDK 0.3 重新编译即可显示你自己的 `AUTHOR` / `ICON` / `ACCENT` / `HOMEPAGE`。
- **纯 C ABI 边界**：跨边界只有 `#[repr(C)]` 数据（`FfiStr`、`PluginManifest`、`HostApi`、函数指针）；唯一跨边界的 Rust 类型是 `cpui::Ui`，以不透明指针传入，**只在本次 `render` 调用期间有效**。不要在 `ui` 外保存 `ui` / `PluginCtx` 的引用，也不要跨线程使用。
- **同一时间只有一个活跃插件实例**：`Ctrl+D` 分离窗口后由分离窗口继续渲染**同一实例**；再按热键唤回主面板会关闭分离窗口并销毁实例。
- **Panic 隔离**：SDK 在 `create` / `render` 边界用 `catch_unwind` 拦截 panic。`render` 返回 `0` 成功 / `1` 插件 panic / `2` 参数错误；`new` panic 时 `create` 返回空指针。宿主显示「扩展「名称」发生内部错误（已安全拦截）」错误页而不是崩溃。**不要**在 `[profile.release]` 设 `panic = "abort"`，也不要在 `Drop` 中 panic。
- 宿主回调（复制 / 打开链接 / 通知 / 改查询 / 关闭 / 隐藏）先入队，`render` 返回后由宿主统一执行；`open_url` 仅允许 `http://`、`https://`、`mailto:`。设置页的项目主页链接只打开插件元数据里的 `http(s)://` URL。插件与宿主同进程：panic 可拦截，但越界 / 未定义行为 / 段错误会拖垮 Kite；只加载可信来源的 DLL。

## 4. 从模板仓库开始

模板仓库 [`kite-official/kite-ext-color`](https://github.com/kite-official/kite-ext-color)（关键字 `color`，v0.2.3，已带 SDK 0.3 元数据）就是新扩展的脚手架：`Plugin` 实现、单元测试、截图、自包含 CI 都可直接改。

```bash
# 方式 A：GitHub CLI（Agent 可直接执行）；方式 B：模板仓库页面 → "Use this template"
gh repo create <你的用户名>/kite-ext-<name> --template kite-official/kite-ext-color --public --clone
```

**目录布局（`kite` 与扩展仓库是兄弟目录，`../kite/crates/kite-sdk` 由此解析）：**

```text
kite-official/
├─ kite/                    # git clone --branch v0.4.6 …；提供 crates/kite-sdk、kite / kite-preview
└─ kite-ext-my-tool/        # 你的扩展仓库（独立 crate）
   ├─ Cargo.toml / Cargo.lock（提交）
   ├─ src/lib.rs            # Plugin 实现 + export_plugin!（可拆模块；单测可在 src/ 或 tests/）
   ├─ docs/screenshot.png   # README 展示截图（kite-preview 输出）
   ├─ README.md
   └─ .github/workflows/release.yml
```

**`Cargo.toml`（模板同款，改包名 / 版本 / 描述）：**

```toml
[package]
name = "kite-ext-my-tool"        # 决定 DLL 名：kite_ext_my_tool.dll
version = "0.1.0"                # 与 Plugin::VERSION、git tag 保持一致
edition = "2024"
license = "MIT"
publish = false
description = "一句话介绍你的扩展"

[lib]
crate-type = ["cdylib"]          # 必须是 cdylib

[workspace]                      # 独立 crate：不要并入 Kite 的 workspace

[dependencies]
kite-sdk = { path = "../kite/crates/kite-sdk" }   # 兄弟目录的 Kite 检出
cpui = "=0.4.2"                                  # 精确版本，不能写 ^0.4.2 或 0.4.3

[profile.release]
opt-level = "s"
strip = true
```

- `kite-sdk` 的 `publish = false`，**没有发布到 crates.io**，不能写 `kite-sdk = "0.3"`。模板与 CI 都用「兄弟目录 `../kite` + path 依赖」，优先照做；确实无法检出兄弟目录时，可改成 git 依赖（`kite-sdk = { git = "https://github.com/kite-official/kite", tag = "v0.4.6" }`），但 CI 的 checkout + path 方案已验证、更可控，非必要不改。
- 需要其他 crate（`serde`、`chrono`、`md5`、`base64` 等）直接加进 `[dependencies]`，会静态编进 DLL。
- 改模板时同步替换：`README.md`、`docs/screenshot.png`、`.github/workflows/release.yml` 里的 `kite-ext-color` / `kite_ext_color.dll` / `color` / 版本号，以及 `src/lib.rs` 里的 `Plugin` 常量与逻辑。

## 5. 最小完整插件与主题适配

以 [`examples/hello-plugin`](https://github.com/kite-official/kite/tree/main/examples/hello-plugin) 为准精简；把下面的 `src/lib.rs` 写进你的仓库即可（已用 `cargo check` 验证可编译，并跑通 `kite-preview`）：

```rust
use cpui::Ui;
use kite_sdk::{HostApi, Plugin, PluginCtx, export_plugin};

struct MyPlugin { clicks: u32 } // 状态：进入时 `new` 创建，离开 / 隐藏时随实例销毁

impl Plugin for MyPlugin {
    const ID: &'static str = "my-tool";       // 稳定唯一、小写、无空格（模板用 "kite.color"）
    const NAME: &'static str = "我的工具";      // 显示名：扩展标签、搜索结果、设置页
    const KEYWORD: &'static str = "mytool";   // 唯一主关键字：小写 ASCII、无空格、不与他人重复
    const DESCRIPTION: &'static str = "最小可运行示例：计数、复制与通知";
    const VERSION: &'static str = "0.1.0";    // 与 Cargo.toml、git tag 同步
    const AUTHOR: &'static str = "你的名字";          // 设置 → 扩展管理 的作者行
    const ICON: &'static str = "Sparkle";            // CPUI IconName 变体名（见 IconName::ALL）
    const ACCENT: u32 = 0x7C9CFF;                    // 设置页图标/开关强调色 0xRRGGBB
    const HOMEPAGE: &'static str = "https://github.com/you/kite-ext-mytool"; // 项目主页链接

    fn new(_host: &HostApi) -> Self { Self { clicks: 0 } }

    fn ui(&mut self, ui: &mut Ui<'_>, ctx: &mut PluginCtx<'_>) {
        let query = ctx.query(); // 关键字之后、去掉前导空白的文本
        ui.column().w_fill().h_fill().gap(10).children(|ui| {
            ui.heading(format_args!(
                "{} · 参数：{}", Self::NAME,
                if query.is_empty() { "（空）" } else { query }
            ));
            ui.text(format_args!("按钮点击 {} 次", self.clicks)).muted();
            ui.row().gap(8).children(|ui| {
                if ui.button("点我 +1").primary().clicked() {
                    self.clicks += 1; // 直接改 self；下一帧即时模式自然重绘，无需 notify
                }
                if ui.button("复制问候").clicked() {
                    ctx.copy_text(&format!("来自 Kite 的问候：{query}")); // 宿主写剪贴板并弹 toast
                }
                if ui.button("提示").clicked() {
                    ctx.notify("这是一条宿主 toast");
                }
                if ui.button("关闭扩展").clicked() {
                    ctx.close(); // 返回普通搜索
                }
            });
            ui.text("输入 mytool 参数 可把参数传进 ctx.query()。").muted().text_sm();
        });
    }
}

export_plugin!(MyPlugin);
```

要点：

- **`ui()` 没有返回值**，也拿不到 `Window` / `cx`：每帧调用一次，把完整界面重新声明到 `ui` 上；交互用 `.clicked()` / `.changed()` / `.submitted()` 在当前帧读取，然后直接改 `self` 或调用 `ctx`。**没有** `render` 元素树 / 返回值、`cx.listener`、`cx.notify`、`cx.spawn` 或异步任务。
- **布局要撑满**：内容区约 **640 × 410 逻辑像素**（在扩展标签头与底栏之间，随主窗 / 分离窗口变化）。根节点用 `.w_fill()` / `.h_fill()`（或 `ui.container(Style::column().fill())`）占满，内部用 `w_fill`、`h_fill`、`gap`、`p`、`items_center` 等排版；否则内容只按自然尺寸贴在左上角。不要写死整页像素宽度（窗口可缩放，最小 480 × 360）。
- **状态自持**：`clicks`、输入文本、`Instant` 截止时间等都在 `Self` 上；再次进入插件会重新 `new`（状态归零）。`ui()` 只在宿主重绘时调用：控件交互会触发下一帧，定时刷新用 `Instant` + `request_repaint_after`（§7.3）。
- **`ID` 与 DLL 名无关**：`ID` 是插件标识；DLL 文件名由 Cargo 包名决定，商店「已安装」判定由仓库名推导（§9）。模板的 `ID` 是 `"kite.color"`，同样是合法示例。

### 5.1 主题适配（深色 / 浅色）

宿主把当前主题交给插件：`ui.theme()` 返回 `cpui::Theme`；预览加 `--light` 会切到浅色主题。优先用语义 token，不要写死深色：

```rust
use cpui::{Color, Style, Theme};

// 模板同款：深色主题叠白、浅色主题叠墨，用于低透明度底色 / 描边。
fn overlay(theme: &Theme, alpha: u8) -> Color {
    if theme.is_dark() { Color::hex(0xFFFFFF).alpha(alpha as f32 / 255.0) }
    else { Color::hex(0x1B2440).alpha(alpha as f32 / 255.0) }
}

// 在 ui() 内：
let t = ui.theme();
ui.text("标题").text_color(t.foreground);
ui.text("说明").text_color(t.muted_foreground);
ui.container(Style::row().gap(8).p(10).bg(t.surface).border(1.0, t.border).rounded(t.radius))
    .children(|ui| { ui.button("主要操作").primary(); });
```

常用 token：`background`、`foreground`、`surface`、`muted`、`muted_foreground`、`border`、`border_strong`、`accent`、`accent_foreground`、`danger`、`success`、`warning`、`radius`、`font_size` 等；需要保留旧品牌色的地方用 `theme.is_dark()` 分支（见模板的 `overlay` / `dim` / `copy_highlight`）。硬编码深色会在浅色主题下不可读——**`--light` 必须检查**。

## 6. `kite-sdk` 0.3 API 速查

> 真实类型名是 **`PluginCtx`（每帧上下文）** 与 **`HostApi`（C 回调表）**。新 SDK 里没有 `Context` / `HostCtx` / `HostHandle` / `ExtensionHost`。
> 权威源码：[`crates/kite-sdk/src/lib.rs`](https://github.com/kite-official/kite/blob/main/crates/kite-sdk/src/lib.rs)；完整说明：[`crates/kite-sdk/README.md`](https://github.com/kite-official/kite/blob/main/crates/kite-sdk/README.md)。

```rust
pub trait Plugin: 'static {
    const ID: &'static str;          // 稳定唯一、小写、无空格
    const NAME: &'static str;        // 显示名（非空）
    const KEYWORD: &'static str;     // 唯一主关键字：小写 ASCII、无空格
    const DESCRIPTION: &'static str; // 一句话描述
    const VERSION: &'static str = "0.1.0";
    const AUTHOR: &'static str = "";    // 作者（设置页）；空 = 回退 DLL 名
    const ICON: &'static str = "";      // CPUI IconName 变体名，如 "Timer"；空 = 通用插头图标
    const ACCENT: u32 = 0;              // 强调色 0xRRGGBB；0 = 宿主 accent
    const HOMEPAGE: &'static str = "";  // 项目主页 https://…；空 = 不显示链接
    fn new(host: &HostApi) -> Self;                              // 进入插件时调用一次
    fn ui(&mut self, ui: &mut Ui<'_>, ctx: &mut PluginCtx<'_>);  // 每次重绘调用
}
```

**`PluginCtx` 宿主服务：**

| 方法 | 行为 |
| --- | --- |
| `query() -> &str` | 关键字之后的文本（仅去掉前导空白）。`hello qr code` → `"qr code"`；`hello ` → `""`。 |
| `copy_text(text: &str)` | 写系统剪贴板；宿主显示「已复制到剪贴板 · N 字符」toast。 |
| `open_url(url: &str)` | 用系统默认程序打开；仅 `http://` / `https://` / `mailto:`，其他协议被拒绝并提示。 |
| `notify(message: &str)` | 在启动器底部显示短暂 toast。 |
| `set_query(text: &str)` | 用 `text` 替换搜索框中关键字之后的内容（宿主拼成 `keyword text`）。 |
| `close()` | 离开插件、返回普通搜索（清空查询）。 |
| `hide()` | 隐藏启动器；下次打开是全新会话。 |
| `host() -> &HostApi` | 原始宿主服务表（高级用法：读 `abi_version` / `cpui_version` 或自行调用回调）。 |

**`HostApi`**（`Copy` 的 `#[repr(C)]` 回调表，只在插件实例存活期间有效）：`abi_version: u32`（=1）、`cpui_version: FfiStr`（=`"0.4.2"`）、`host: *mut c_void`，以及 6 个 `Option<unsafe extern "C" fn(..)>` 回调——`copy_text` / `open_url` / `notify` / `set_query` 签名为 `(host, ptr, len)`，`close` / `hide` 为 `(host)`。普通插件**不需要**直接调用它们（用 `PluginCtx` 即可）；`host` 是宿主不透明指针，由 SDK 原样传回。

**`FfiStr`** = `#[repr(C)] { ptr: *const u8, len: usize }`，以 `(ptr, len)` 借用 UTF-8（`from_static` / `empty` / `unsafe to_string()`）。`export_plugin!` 自动填充静态 `PluginManifest { abi_version, id, name, keyword, description, version }` 与 `PluginMetadata { abi_version, accent, author, icon, homepage }`（取自上述 `Plugin` 常量），并生成 6 个必选导出符号 + 可选的 `kite_plugin_metadata`；不要自己手写 `kite_plugin_*` 导出函数。

**扩展元数据（SDK 0.3+）**：`AUTHOR`（作者，显示在扩展管理行 `vX · 作者 · 用户安装`）、`ICON`（`cpui::IconName` 的变体名，大小写不敏感，如 `Timer` / `Monitor` / `Braces` / `Clock` / `Palette` / `Database` / `FileConfig`；也兼容旧 `icons/timer.svg` 资源名；空/未知 → 通用插头图标）、`ACCENT`（`0xRRGGBB`，图标块与开关底色；`0` → 宿主 accent）、`HOMEPAGE`（仅 `http://` / `https://` 会显示为标题行里的外链图标并可用默认浏览器打开）。这些字段只影响设置 → 扩展管理的外观，不影响搜索/触发（关键字仍只有 `KEYWORD`）。

**生命周期与返回值：**

```
输入 `keyword` + Enter / 点击结果
        └─ kite_plugin_create(&HostApi) → Plugin::new(&HostApi)（仅一次）
每次重绘 └─ kite_plugin_render(inst, ui, query_ptr, query_len) → Plugin::ui(..)
                                返回 0 成功 / 1 panic / 2 参数错误
Esc / ctx.close() / 隐藏启动器 → kite_plugin_destroy(inst) → Drop；再进入重新 new
```

- **触发规则**：搜索框输入 `keyword`（或 `keyword 参数`）并 **Enter**，或点击「扩展 · keyword + 空格」结果，才进入插件；**输入过程中不会自动跳转**。只输入 `keyword` 回车时宿主把查询规范成 `keyword `，`ctx.query()` 为空；直接输入 `keyword 参数` 回车会保留参数原文。关键字后必须紧跟空白才按 `<keyword> <参数>` 解析。
- 同一时间只保留一个活跃实例；`Ctrl+D` 分离后同一实例在独立窗口继续渲染；再次按热键唤回主面板会关闭分离窗口并销毁实例。**不要**假设两个实例并存。
- 宿主命令在 `render` 返回后统一执行（`ctx.*` 是入队，不会重入宿主状态）。`ui()` 在宿主 UI 线程上运行：不要阻塞等待或做耗时计算。宿主不提供持久化 / 数据目录 API：需要保存数据时自行写入 `%APPDATA%\Kite`（或 `%KITE_DATA_DIR%`）下自己的子目录，并处理读写失败。

## 7. CPUI 0.4.2 常用 UI 速查

> CPUI 是**纯 CPU 立即模式** UI：`ui()` 每帧重新声明整棵界面树；`Element` / `Response` 只在当次调用里有效；**没有 GPUI 的实体、`Entity`、`cx.spawn`、异步任务或事件监听器**。依赖写 `cpui = "=0.4.2"`；组件目录见 [cpui.io/components](https://cpui.io/components/)，接口以本机 `cpui-0.4.2` 源码为准。常用导入：`use cpui::{Color, CursorIcon, IconName, Key, Rect, Shortcut, Sizing, Style, Theme, Ui};`

### 7.1 控件与布局

| 写法（真实 API） | 说明 |
| --- | --- |
| `ui.text(impl Display)` / `ui.heading(..)` / `ui.title(..)` | 文本；链式 `.muted()` `.text_sm()` `.text_size(13.5)` `.text_color(c)` `.font_semibold()` `.font_bold()` `.mono()` 等 |
| `ui.button("保存").primary().clicked()` | 按钮：`.outline()` `.ghost()` `.danger()` `.link()` `.small()` `.large()` `.w_fill()` `.icon(IconName::Copy)` `.response()`；`clicked()` → bool |
| `ui.column()` / `ui.row()` / `ui.container(Style::row()...)` | 容器：`.w_fill()` `.h_fill()` `.fill()` `.p(12)` `.px(12)` `.py(8)` `.gap(8)` `.items_center()` `.justify_between()` `.rounded(8.0)` `.bg(color)` `.border(1.0, color)` `.hover(..)` `.active(..)`，用 `.children(..)` 收尾；`children_with_response(..)` 返回 `(闭包返回值, Response)`，用于点击 / 悬停（如模板的胶囊按钮） |
| `ui.text_input(&mut self.text)` / `ui.textarea(&mut self.text)` | 单行 / 多行输入：`.placeholder("…")` `.mono()` `.small()` `.w_fill()` `.h_fill()` `.autofocus()` `.clearable()` `.response()`；`Response::changed()` / `submitted()`（单行回车） |
| `ui.canvas(Sizing::FILL, Sizing::FILL)` / `ui.canvas(10, 10)` | 自绘：`.paint(..)` 闭包收到 `Painter`（`p.size()`、`p.rounded(Rect, r, color)`、`p.text(...)` 等）→ `Response`；另可 `.ime()` `.track_pointer()` `.focusable()` `.keys(&[Key::PageUp, Key::PageDown])` `.rounded(r)` `.aria_label("…")` |
| `ui.tooltip(&resp, "说明")` / `ui.tooltip_with(&resp, "说明").side(Side::Top)` | 给按钮 / 容器 / 画布加悬浮提示（图标按钮建议配 tooltip） |
| `ui.scroll()` | 滚动容器：`ui.scroll().w_fill().h_fill().children(..)`；`.both_axes()` `.stick_to_end()` |

- **根节点撑满**：外层 `ui.column().w_fill().h_fill()`（或 `.fill()`）；长内容 / 列表用 `ui.scroll().w_fill().h_fill()`；可用 `ui.available_width()`、`ui.window_size()` 自适应。
- **重绘**：不需要手动通知。修改 `self` 或交互本身会触发下一帧；只有**定时刷新**才用 `ui.request_repaint_after`（§7.3）。
- **悬停光标**：`if resp.hovered() { ui.set_cursor(CursorIcon::Pointer); }`；输入框 / 自绘编辑器用 `CursorIcon::Text`。
- **图标**：`cpui::IconName`（如 `IconName::Copy`），由宿主主题着色；不要依赖旧版 `icons/*.svg` 资源名。

### 7.2 焦点、键盘、IME 与剪贴板

- **输入框**：`ui.text_input(&mut self.text)` 自带焦点、选区、IME、右键菜单与 Ctrl+A/C/V/X；用 `Response::changed()` / `submitted()` 读变化 / 回车。`.autofocus()` 用于首次进入；点击别处后想重新聚焦用 `ui.focus(&resp)`。
- **自绘编辑器**（参考 `kite-ext-json` 的 `src/editor.rs` 与 `src/lib.rs::paint_editor`）：画布加 `.ime()`，每帧 `ui.ime_on(&resp)` 取输入（`ime.text()`、`ime.preedit()`、`ime.preedit_cursor()`），`ui.key_pressed_on(&resp, Key::Backspace)` / `Key::Enter` / `Key::Left` 等取按键，`.keys(&[Key::PageUp, Key::PageDown, Key::Tab])` 声明额外按键，`.track_pointer()` 跟踪鼠标移动；用 `ui.set_ime_caret(&resp, Rect)` 定位候选窗；`ui.clipboard_text()` 读剪贴板（自实现粘贴），`ui.copy_text(..)` 写剪贴板。
- **焦点**：`ui.focus(&resp)` 在控件声明之后调用（本帧生效）。自绘画布在首次进入、失焦、或 `Ctrl+D` 分离到新窗口后（`!resp.focused()`）要重新 `ui.focus(&resp)`，否则按键 / IME 不到画布；`text_input` 可加 `.autofocus()`。`ui.clear_focus()` 只用于完全自管输入的高级场景。
- **窗口级快捷键**：`ui.shortcut_pressed(Shortcut::command('f'))`（Windows 上为 Ctrl+F，macOS 为 Cmd+F）；`Shortcut::new(Key::F5)` 表示无修饰键。宿主保留了 `Esc`、`Ctrl+D`（分离窗口）等，插件不要依赖这些按键。
- **剪贴板**：优先 `ctx.copy_text(text)`（宿主写剪贴板并弹 toast）；`ui.copy_text(text)` 只写剪贴板、不弹宿主 toast；`ui.clipboard_text() -> Option<String>` 读取。`ui.pointer()`、`ui.window_size()`、`ui.available_width()` 可用于自适应。

### 7.3 定时与动画（没有异步 / GPUI 定时器）

用 `std::time::Instant` 保存截止时间，每帧按需预约下一次重绘；参考 `kite-ext-focus`（倒计时 100ms tick）与 `kite-ext-monitor`（250ms 刷新、1s 采样）：

```rust
use std::time::{Duration, Instant};
struct MyPlugin { deadline: Instant }
// new(): deadline = Instant::now() + Duration::from_secs(60);
// ui():
let now = Instant::now();
if now < self.deadline { ui.request_repaint_after(self.deadline - now); } // 或固定 Duration::from_millis(250)
// 到点后的状态 / 文案在下一帧用 now 计算即可；不需要后台线程
```

`ui.request_repaint_after(Duration)` 从本帧起计时，到点才画下一帧（不是 sleep）；`ui.request_repaint()` 立即要求重绘；`ui.elapsed()` 是自 CPUI 会话开始以来的时长（插件内计时更推荐自己保存 `Instant`）。**不要**在 `ui()` 里 `std::thread::sleep`。确实需要后台采集时（如 monitor 的 `sysinfo`），在 `ui()` 里按 `Instant` 间隔同步采样，或自行保证线程不访问已销毁的插件状态；UI 更新一律回到 `ui()`。

## 8. 本地开发与离屏预览

### 8.1 准备与构建

```powershell
# Kite 主仓与扩展仓库放成兄弟目录
cd D:\Desktop\kite-official
git clone --branch v0.4.6 https://github.com/kite-official/kite.git kite   # 已有：git -C kite checkout v0.4.6
gh repo create <你>/kite-ext-<name> --template kite-official/kite-ext-color --public --clone

# 扩展仓库：测试 + 构建 release DLL（--target-dir target 固定产物路径）
cd kite-ext-<name>
cargo test --target-dir target
cargo build --release --target-dir target          # → target\release\kite_ext_<name>.dll

# Kite 仓库：构建 debug 宿主（含离屏预览工具）
cd ..\kite
cargo build -p kite-launcher --bins --target-dir target   # → kite\target\debug\kite-preview.exe（+ kite.exe）
```

> Kite 需为 v0.4.6（`kite-preview` 输出 `kite 0.4.6 · cpui 0.4.2 · plugin-abi 1`）：若 `v0.4.6` tag 尚未出现，用包含 0.4.x 迁移提交的 `main`；CI 中 `ref: main` 也需为 0.4.x，或固定 `v0.4.6`。本地建议 Rust 1.100.x + MSVC（CI 固定 `1.100.0-x86_64-pc-windows-msvc`）。若不用 `--target-dir target` 且设置了 `CARGO_TARGET_DIR`，产物在 `$env:CARGO_TARGET_DIR\release\` 或 `...\debug\`；下文路径按 `target\` 写，按实际调整。DLL 文件名由 `Cargo.toml` 包名决定，不是 `Plugin::ID`。

### 8.2 离屏渲染验证（Agent 必做；无需真实桌面）

`kite-preview.exe` 用 CPUI 软件渲染器把真实界面画进内存并写 24 位 BMP：**不创建窗口、不注册热键、不注入输入**，无桌面会话也能运行。它加载真实 DLL、走真实 ABI 校验与 `ctx.query()`，并打印插件状态。

```powershell
$root = "D:\Desktop\kite-official"                    # 换成你的布局
$work = Join-Path $env:TEMP "kite-preview-<name>"    # 隔离的临时工作区
New-Item -ItemType Directory -Force "$work\plugins", "$work\data" | Out-Null
Copy-Item "$root\kite-ext-<name>\target\release\kite_ext_<name>.dll" "$work\plugins\"
$env:KITE_PLUGIN_DIR = "$work\plugins"   # 设置后宿主只扫描该目录（不读 %APPDATA%）
$env:KITE_DATA_DIR   = "$work\data"      # 隔离 settings.json 等数据
$preview = "$root\kite\target\debug\kite-preview.exe"
& $preview "$work\dark.bmp"  --ext-keyword <keyword> --frames 4
& $preview "$work\light.bmp" --ext-keyword <keyword> --frames 4 --light
& $preview "$work\args.bmp"  --ext-keyword <keyword> --query "<keyword> 测试参数" --frames 4
```

- **成功判据**：输出含 `plugin: <NAME> (<keyword>) v<version>`，且没有 `plugin error:`；例如 `plugin: 色彩转换 (color) v0.2.2`。`--ext-keyword` 必须是 `KEYWORD`（不是 `NAME` / `ID`）。
- **传参数**：`--query` 必须带关键字前缀。`--query "<keyword> 测试参数"` 才会让 `ctx.query()` 得到 `"测试参数"`（已实测 `--query "color #ff8800"` 显示 `#FF8800`）；只写 `--query "测试参数"` 会被当作普通搜索词，不会进入插件。
- **主题与帧数**：`--light` 输出浅色主题（默认深色）；`--frames` 1–20，默认 3，建议 4 让首帧后的界面状态稳定。完整参数：`[--query|-q <text>] [--settings] [--settings-tab general|installed|market] [--tab all|apps|tools|settings|ext] [--light] [--selected N] [--scale F] [--frames N] [--ext-keyword <kw>]`。
- **没有 `plugin:` 输出**：DLL 未被发现（检查 `KITE_PLUGIN_DIR`、DLL 是否在目录中、文件名）、关键字不匹配，或加载校验失败。**加载阶段**的错误（缺符号、ABI / CPUI 版本不匹配、旧 GPUI 协议）不会打印 `plugin error:`，要到 Kite **设置 → 扩展管理** 看具体原因；`plugin error:` 是 `create` / `render` 阶段（如 panic）的错误。
- **查看截图**：BMP 转 PNG 后用图片查看器或 Agent 的读图工具打开（Windows PowerShell 自带 `System.Drawing` 即可）：

```powershell
Add-Type -AssemblyName System.Drawing
foreach ($n in "dark", "light", "args") {
    $img = [System.Drawing.Image]::FromFile("$work\$n.bmp"); $img.Save("$work\$n.png", [System.Drawing.Imaging.ImageFormat]::Png); $img.Dispose()
}
```

### 8.3 安装到真实 Kite 运行

```powershell
# 方式 A：安装到默认扩展目录（重启 Kite 生效；若当前会话设过 KITE_PLUGIN_DIR，先 Remove-Item Env:KITE_PLUGIN_DIR）
New-Item -ItemType Directory -Force "$env:APPDATA\Kite\extensions" | Out-Null
Copy-Item target\release\kite_ext_<name>.dll "$env:APPDATA\Kite\extensions\"
# 方式 B：开发期用环境变量（只扫描该目录）；$root 见 §8.2
$env:KITE_PLUGIN_DIR = "$PWD\target\release"
$env:KITE_DATA_DIR   = "$env:TEMP\kite-data-<name>"   # 可选：隔离 settings.json 等数据
& "$root\kite\target\debug\kite.exe"
```

真实交互：搜索框输入 `<keyword>`（可带参数：`<keyword> 参数`）→ 结果出现「扩展 · `<keyword>` + 空格」→ 按 **Enter**（或点击）进入插件视图。进入后**没有宿主搜索 / 参数输入行**，键盘、鼠标、IME 直接交给插件自己的控件；`Esc` 返回搜索并清空查询，`ctx.close()` 同效；`Ctrl+D` 把插件分离成独立窗口（保留已输入参数，仍由同一实例渲染）；`ctx.hide()` 隐藏启动器；`ctx.notify` / `ctx.copy_text` 显示宿主 toast。修改 DLL 后需重启 Kite（或重新运行预览）才会重新加载。也可以把 Release 的 `.zip` 或 `.dll` 拖入 Kite 主窗口 / 设置窗口安装；在 **设置 → 扩展管理** 中查看加载状态、错误与启用 / 禁用。

> 旧方式「把扩展放进 Kite 工作区的 `extensions/` 并加入 workspace members」**已废弃**：新 ABI 的扩展是独立 crate，不需要也不应该并入 Kite workspace；模板与 CI 都按「兄弟目录 + path 依赖」构建。宿主发现 DLL 的顺序：`KITE_PLUGIN_DIR`（设置后只扫它）→ `KITE_EXTENSIONS_DIR` → `%APPDATA%\Kite\extensions`（或 `%KITE_DATA_DIR%\extensions`）→ `kite.exe` 同级 `extensions\` → `kite.exe` 同级 `kite_ext_*.dll`。

## 9. CI 发布与上架扩展商店

### 9.1 自包含的 `release.yml`（模板已带）

模板 `.github/workflows/release.yml` 是**自包含**的：检出本仓库到 `extension/`，检出 `kite-official/kite` 到兄弟目录 `kite/`，固定 Rust 1.100.0，测试、构建、打包、上传 artifact，`v*` tag 时创建 / 更新 GitHub Release。关键结构（完整 87 行直接沿用模板，只改包名 / DLL 名 / artifact 名）：

```yaml
permissions:
  contents: write
jobs:
  build:
    runs-on: windows-latest
    env: { RUSTUP_TOOLCHAIN: 1.100.0-x86_64-pc-windows-msvc }   # 固定工具链
    steps:
      - uses: actions/checkout@v4
        with: { path: extension }                         # 本仓库 → extension/
      - uses: actions/checkout@v4
        with: { repository: kite-official/kite, ref: main, path: kite }   # ref 可固定为 v0.4.6
      - run: rustup toolchain install $env:RUSTUP_TOOLCHAIN --profile minimal; rustup default $env:RUSTUP_TOOLCHAIN
      - run: cargo test --target-dir target
        working-directory: extension
      - run: cargo build --release --target-dir target
        working-directory: extension
      # Package：extension/target/release/kite_ext_<name>.dll → dist/kite-ext-<name>/ →
      # Compress-Archive → dist/kite-ext-<name>-windows-x64.zip（DLL 在 zip 根目录）
      - uses: actions/upload-artifact@v4
        with: { name: kite-ext-<name>-windows-x64, path: dist/kite-ext-<name>-windows-x64.zip, if-no-files-found: error }
      - if: startsWith(github.ref, 'refs/tags/v')          # gh release create / upload
        env: { GH_TOKEN: "${{ github.token }}", GH_REPO: "${{ github.repository }}" }
        run: |
          # 模板完整逻辑：gh release view $tag 成功 → gh release upload $tag $zip --clobber；
          # 否则 gh release create $tag $zip --title "$tag" --generate-notes
```

- **为什么不用旧共享 `kite-build-actions`**：旧的 `build-extension.yml` 把扩展拷进 Kite 工作区、改 Kite 的 `Cargo.toml` 注册为成员，用同一工作区 / lockfile / profile 编译——那是旧 GPUI 时代的要求。ABI v1 插件是独立 `cdylib`，只需要兄弟目录的 `crates/kite-sdk` 与精确的 `cpui 0.4.2`，不再改 Kite 工作区。`kite-build-actions` 仍被 Kite 自身用于构建启动器（`build.yml` → `build-launcher.yml`），但扩展不要再用 `uses: kite-official/kite-build-actions/.github/workflows/build-extension.yml@main` 或 `kite_ref: ...` / `extensions/ext-under-test` 那套。
- `ref: main` 是模板默认，要求 `main` 已是 0.4.x；正式发布建议固定到 `v0.4.6` 这类 release tag，升级宿主时再同步改。`permissions: contents: write`、`on: push branches [main]` + tags `v*` + `pull_request` + `workflow_dispatch` 模板已配好。三处必须替换为你的名字：`$package = "kite-ext-<name>"`、`$dll = "kite_ext_<name>.dll"`（包名 `-` 换 `_`）、artifact 名 `kite-ext-<name>-windows-x64`；zip 名为 `$package-windows-x64.zip`。`Cargo.toml` 包名、DLL 名、仓库名、tag、`Plugin::VERSION` 保持一致。

### 9.2 发布与上架步骤

1. 更新 `Cargo.toml` 的 `version`、`Plugin::VERSION`、README / 截图；`cargo test`、`cargo build --release` 通过；`Cargo.lock` 一并提交。
2. `git add -A && git commit -m "release: v0.1.0" && git tag v0.1.0 && git push origin main --tags`（tag 必须匹配 `v*`）。
3. 等 Actions 的 `Release` 成功；确认 GitHub Release 附有 `kite-ext-<name>-windows-x64.zip`（DLL 在 zip 根目录），或 Actions artifact 可下载。
4. 仓库设为 **public**，填写 Description；加 topic：`gh repo edit <你>/kite-ext-<name> --add-topic kite-ext`（或网页仓库主页 → Topics）；GitHub 搜索有缓存，商店里可能几分钟后才出现。
5. 在 Kite → **设置 → 扩展商店** 刷新 / 搜索并安装；或把 Release zip / DLL 拖进 Kite。装好后输入关键字按 Enter 即可使用。
6. README 写清：扩展名称与一句话简介、**唯一主关键字**及参数形式（如 `mytool 参数`、`timestamp md5 hello`）、功能、截图（`docs/screenshot.png`）、安装方式（商店 + Release zip 手动安装 / `KITE_PLUGIN_DIR`）、本地开发与 CI、许可。

**扩展商店的安装校验**：只读取仓库**最新 Release**，选择名称含 `windows` 的 zip（没有则取第一个 zip）；解压后找 DLL，且至少有一个能通过 ABI v1 校验：`kite_plugin_abi_version` = 1、`kite_plugin_cpui_version` = `0.4.2`、`manifest` / `create` / `render` / `destroy` 齐全，manifest 的 `id` / `name` / `keyword` 非空、`keyword` 为无空格 ASCII 且不与已加载插件重复；安装到 `%APPDATA%\Kite\extensions`（或 `%KITE_DATA_DIR%\extensions`）。**旧版 GPUI 包会被拒绝**：只导出 `kite_extension_entry_v1` 的 DLL 过不了 ABI v1 校验（本地安装单个旧 DLL 会提示「此扩展基于旧版 GPUI 协议，请升级到 CPUI 版本」；zip 中没有任何有效 ABI v1 DLL 时报「压缩包中没有找到有效的 Kite 扩展 DLL」），请发布 ABI v1 版本。商店的「已安装」按仓库名推导 DLL 名：`kite-ext-<name>` → `kite_ext_<name>.dll`——所以仓库名、Cargo 包名、DLL 名请保持这一对应关系。

## 10. 提交前检查清单

- [ ] `cargo test` 通过；`cargo build --release` 零 warning；`Cargo.lock` 已提交；`target/`、`dist/`、`*.zip`、临时 BMP / PNG 未提交（模板 `.gitignore` 已覆盖前几项；预览工作区放 `%TEMP%`）。
- [ ] `Cargo.toml`：`kite-sdk = { path = "../kite/crates/kite-sdk" }`、`cpui = "=0.4.2"`、`crate-type = ["cdylib"]`、`[workspace]` 均保留；`cargo tree -i cpui` 只有 0.4.2 一份。
- [ ] `Plugin`：`ID` 稳定唯一小写；`KEYWORD` 小写 ASCII、无空格、不重复；`NAME` / `DESCRIPTION` 非空；`VERSION` 与 `Cargo.toml`、README、git tag 一致；只有一个 `export_plugin!`，没有手写 `kite_plugin_*`；`AUTHOR` / `ICON` / `ACCENT` / `HOMEPAGE` 已填写（SDK 0.3 元数据）；`dumpbin /exports kite_ext_<name>.dll` 能看到 6 个 `kite_plugin_*` 符号。
- [ ] `kite-preview` 深、浅色输出均含 `plugin: <NAME> (<keyword>) v<version>`，无 `plugin error:`；截图已查看：无溢出 / 截断 / 文字不可读；浅色主题对比度正常。
- [ ] `ctx.query()`：空参数、`--query "<keyword> 参数"` 均正确；单关键字；旧多关键字已折叠为插件内标签页或子参数；`ctx.copy_text` / `ctx.notify` / `ctx.close` 行为正常。
- [ ] 真实运行：Enter 进入；Esc 返回；`Ctrl+D` 分离后仍可交互 / 输入；插件视图无宿主参数输入行；反复进出状态不串；最小窗口宽度 480 下不溢出。
- [ ] 无旧项目名 / 模板残留（README、`docs/screenshot.png`、`Cargo.toml`、`src/lib.rs`、workflow 里的 `color` / `kite-ext-color` / `kite_ext_color` 等）；README 有关键字、参数用法、截图、安装方式、许可。
- [ ] `.github/workflows/release.yml` 的 `$package`、`$dll`、artifact 名已改；`ref` 合适；`v*` tag 推送后 Release 有 zip 且 DLL 在 zip 根目录；仓库 public、Description 已写、topic `kite-ext` 已加。
- [ ] 没有 `panic = "abort"`，没有在 `Drop` 中 panic；`unwrap` / 越界 / 外部 IO 已有兜底；未改其他仓库 / 文件。

## 11. 常见问题（FAQ）

| 现象 | 原因 / 解决 |
| --- | --- |
| `cargo` 报找不到 `kite-sdk`（`failed to load manifest for dependency kite-sdk`） | `../kite/crates/kite-sdk` 不存在。把 Kite v0.4.6 检出为扩展仓库的兄弟目录（§8.1），或改 path / git 依赖；不要在 Kite 仓库内部找模板。 |
| 编译通过但加载失败，提示 CPUI 版本不匹配 | 依赖必须是 `cpui = "=0.4.2"`；`cargo tree -i cpui` 不应出现 0.4.3 等第二份。`Cargo.lock` 一并提交；不要直接依赖会拉入其他 cpui 的 crate。 |
| 加载失败 / 预览没有 `plugin:` 行 | 缺符号：检查 `crate-type = ["cdylib"]`、只调用一次 `export_plugin!(T)`、产物是 release DLL、`dumpbin /exports` 有 6 个必选 + 1 个可选符号。未被发现：检查 `KITE_PLUGIN_DIR`（设置后只扫该目录）、DLL 是否在该目录、`--ext-keyword` 是否等于 `KEYWORD`；默认目录是 `%APPDATA%\Kite\extensions`（或 `%KITE_DATA_DIR%\extensions`）。加载阶段错误（缺符号、ABI / CPUI 版本、旧协议）去 Kite **设置 → 扩展管理** 看，预览不打印。 |
| 预览 / 运行出现 `plugin error: 扩展「…」发生内部错误（已安全拦截）` | `ui()` 或 `new()` 里 panic 了。SDK 已拦截，不会崩宿主；查看插件自己的 stderr / panic 信息（`cdylib` 静态链接 std，宿主 panic hook 捕获不到）。用 `hello panic` 可复现该错误页；修掉 `unwrap` / 越界；保持默认 `panic = "unwind"`；`Drop` 中不要 panic。 |
| 旧 GPUI 扩展提示「此扩展基于旧版 GPUI 协议，请升级到 CPUI 版本」 | v0.4.6 只加载导出 `kite_plugin_*` 的 ABI v1 DLL；旧扩展只导出 `kite_extension_entry_v1`。按本指南用 `Plugin` 重写、重新编译发布，并移除旧 DLL；商店 zip 里没有任何有效 ABI v1 DLL 时报「压缩包中没有找到有效的 Kite 扩展 DLL」。 |
| 输入关键字没反应 / 必须按 Enter | 设计如此：输入过程中不自动跳转，按 **Enter** 或点击「扩展 · keyword + 空格」结果才进入。另检查：`KEYWORD` 是否小写 ASCII 无空格、是否与其他插件重复、DLL 是否被加载。 |
| 插件里没有光标 / 键盘焦点 | 给控件 `.response()` 拿 `Response`，在控件声明后调用 `ui.focus(&resp)`；`text_input` 加 `.autofocus()`；自绘画布还要 `.ime()`（并用 `.focusable()` / `.keys(..)`）。`Ctrl+D` 分离到新窗口后焦点为空，要在 `!resp.focused()` 时重新 `ui.focus(&resp)`（`kite-ext-json` 即如此）。 |
| 倒计时 / 数据不刷新；布局只占左上角 | 交互本身会触发重绘；定时刷新用 `Instant` + `ui.request_repaint_after(wait)`（§7.3），不要在 `ui()` 里 `sleep`。根节点要 `.w_fill()` / `.h_fill()`（或 `.fill()`），长内容放 `ui.scroll()`；状态改在 `self` 上，不要缓存 `Element`。 |
| 预览参数没生效 | 必须同时给 `--ext-keyword <keyword>` 与 `--query "<keyword> 参数"`（`--query` 要带关键字前缀）；`--frames 4`；浅色加 `--light`；确认输出出现 `plugin:`。 |
| 关键字触发与旧版不同 / 别名不见了 | ABI v1 一个 DLL 只有一个 `KEYWORD`，旧别名不再注册。把多工具折叠为插件内标签页，或 `<keyword> <工具> <参数>`（如 `timestamp md5 hello`）；在 `ui()` 里按 `ctx.query()` 分发。 |
| `Ctrl+D` 分离后窗口空白 / 无法输入 | 分离窗口渲染的是**同一实例**；确保 `ui()` 每次按当前状态完整重绘、不假设自己在主窗口。输入类画布要在新窗口重新 `ui.focus`；再次按热键唤回主面板会关闭分离窗口并销毁实例，再进入是全新状态。 |
| 商店搜不到 / 安装失败 | 仓库须 public、topic `kite-ext`、Description 已填；最新 Release 要有含 DLL 的 `*windows*.zip`；等待 Actions 与 GitHub 搜索缓存。旧 GPUI 包需重新发布为 ABI v1。 |

## 12. 参考实现与延伸阅读

| 参考 | 关键字 | 适合看什么 |
| --- | --- | --- |
| [kite-ext-color](https://github.com/kite-official/kite-ext-color) · [`src/lib.rs`](https://github.com/kite-official/kite-ext-color/blob/main/src/lib.rs) | `color` | **模板起点**：`ui.theme()` 深浅色、`text_input` + 回车应用、`canvas` 自绘色块、`request_repaint_after` 复制高亮、自包含 `release.yml` |
| [kite-ext-json](https://github.com/kite-official/kite-ext-json) · [`src/editor.rs`](https://github.com/kite-official/kite-ext-json/blob/main/src/editor.rs) | `json` | 自绘代码编辑器：`canvas(..).ime().keys(..).track_pointer().paint(..)`、`ime_on`、`key_pressed_on`、选区 / 折叠 / 语法着色、`ctx.query()`（`json url ...`）；`canvas` + IME 的最佳范本 |
| [kite-ext-monitor](https://github.com/kite-official/kite-ext-monitor) | `mon` | `request_repaint_after` 定时刷新、`Instant` 采样、仪表盘布局、`key_pressed_on` 快捷键（空格 / 回车暂停） |
| [kite-ext-codehelper](https://github.com/kite-official/kite-ext-codehelper) | `timestamp` | 单关键字 + 标签页容纳 10 个工具；`text_input` / `.autofocus()` / `.changed()`、`ui.focus`、`ui.scroll`；`timestamp md5 hello` 形式 |
| [kite-ext-focus](https://github.com/kite-official/kite-ext-focus) | `timer` | `canvas` 环形进度、`Instant` 倒计时 + `request_repaint_after(100ms)`、状态机 |
| [kite-ext-hzero-crypto](https://github.com/kite-official/kite-ext-hzero-crypto) | `hzero` | 官方用户扩展：紧凑表单、`text_input`、结果复制（可选参考） |
| [examples/hello-plugin](https://github.com/kite-official/kite/tree/main/examples/hello-plugin) | `hello` | 最小可运行示例（§5 蓝本；含 `hello panic` 受控 panic 演示）——新扩展的推荐起点 |
| [examples/legacy-extension](https://github.com/kite-official/kite/tree/main/examples/legacy-extension) | — | 旧 GPUI 协议测试替身（只导出 `kite_extension_entry_v1`），用于验证宿主报「此扩展基于旧版 GPUI 协议，请升级到 CPUI 版本」；**不是模板** |
| [`crates/kite-sdk/README.md`](https://github.com/kite-official/kite/blob/main/crates/kite-sdk/README.md) · [`src/lib.rs`](https://github.com/kite-official/kite/blob/main/crates/kite-sdk/src/lib.rs) | — | ABI 契约、符号表、`Plugin` / `PluginCtx` / `HostApi` / `FfiStr`、生命周期、panic 隔离、迁移对照 |
| [`docs/migration-decisions.md`](https://github.com/kite-official/kite/blob/main/docs/migration-decisions.md) | — | 迁移决策（多窗口、Tab、图标、拖拽、ABI、单关键字 D20 / D21 等）——深入细节时阅读 |

**从源码构建 / 测试 Kite 主仓**（在 `kite/` 目录；无需 GPU、着色器或 WebView）：

```powershell
cargo test -p kite-core                # 核心纯逻辑单测
cargo test --workspace                 # kite-core + kite-launcher + kite-sdk（含 doctest）
cargo build --release --workspace      # target/release/kite.exe
cargo build -p kite-launcher --bins    # 调试用 kite.exe + kite-preview.exe
```

下载安装：到 [Kite Releases](https://github.com/kite-official/kite/releases) 取 `KiteSetup-<版本>.exe` 或 `kite-windows-x64.zip`；扩展商店在 **设置 → 扩展商店**。做出好用的扩展后，记得打 `kite-ext` topic，让所有 Kite 用户都能一键安装。
