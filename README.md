# PageServeRust · 本地 HTML 预览服务器

一个轻量的 Windows 本地 HTML 预览工具：一键把 HTML 文件托管到 `http://127.0.0.1:端口`，可选开放局域网访问（`192.168.x.x`），并支持通过 FRP 内网穿透把页面映射到公网。

本仓库为 Rust 重写版（`yangyichen2014/PageServeRust`），使用 **Rust + 系统 WebView2** 实现，单文件 exe 仅约 **0.66 MB**，双击即用，无需安装 Python 或其他运行时。

![界面预览](assets/screenshot.jpg)

## 功能特性

- **本地托管**：自定义 HTML 文件（或整个目录）与端口（1–65535），默认端口 `8000`，启动后可选自动打开浏览器。
- **局域网访问**：打开「允许局域网访问」后监听 `0.0.0.0`，自动检测并展示本机局域网 IP（优先 `192.168.x.x`），可一键复制局域网地址。
- **FRP 内网穿透**：
  - 启动时自动在程序目录创建 `FRP` 文件夹（已存在则不做任何改动）。
  - FRP 面板常驻显示；未检测到 `frpc` 时给出提示和 GitHub 下载链接，检测到后即可填写令牌。
  - 支持直接填写令牌，或直接粘贴完整启动命令（如 `./frpc -t 令牌`），程序自动解析并执行 `frpc -t <令牌>`。
  - frpc 输出实时写入访问日志，面板状态显示「正在启动 → 已登录服务器 → 已连接，隧道已启动」或失败原因；停止服务 / 关闭窗口时自动结束 frpc 进程。
- **访问日志**：记录服务启动、局域网地址、目录、HTTP 请求（按状态码着色：正常绿色、4xx 黄色、错误红色）以及 frpc 输出；日志在卡片内滚动，页面高度固定。
- **单文件 exe**：`PageServeRust.exe`（约 0.66 MB），双击即用，无需安装 Python；界面与资源在编译时内嵌进 exe，不会解压临时文件。
- **深色界面**：自绘圆角控件，内嵌 HTML/CSS/JS 控制面板，跟随深色标题栏。

## 快速开始

### 方式一：直接运行 exe（推荐给普通用户）

1. 下载 `PageServeRust.exe`（Release 附件，约 0.66 MB）放到任意目录，例如你的网页所在文件夹。
2. 双击运行。首次启动会在 exe 旁边自动创建 `FRP` 文件夹。
3. 点击「浏览…」选择要预览的 HTML 文件（若 exe 与 `index.html` 同目录，会自动填入）。
4. 按需修改端口、打开「允许局域网访问」或配置 FRP。
5. 点击「启动服务」，浏览器会自动打开页面（可在界面上关闭自动打开）。

### 方式二：从源码编译

需要 Rust stable 工具链（edition 2024，目标 `x86_64-pc-windows-msvc`）和 MSVC Build Tools：

```bat
cd rust
cargo build --release
:: 产物：rust\target\release\pageserve.exe
```

## FRP 内网穿透说明

1. 在程序目录的 `FRP` 文件夹中放入服务商提供的 `frpc.exe`（文件名带 `.exe` 或不带均可）。
   如果使用官方 frp，可到 <https://github.com/fatedier/frp> 下载对应平台版本。
2. 打开界面中的「启用 FRP 穿透」开关。
3. 在「令牌或命令」输入框里填写服务商后台提供的访问密钥（令牌），或者直接粘贴完整启动命令，例如：

   ```text
   ./frpc -t 12345:xxxxxxxx
   ```

   程序会自动提取 `-t` 后面的令牌，并以 `frpc -t <令牌>` 的方式启动。
4. 点击「启动服务」：
   - 本地服务与 FRP 隧道同时启动（frpc 以其所在目录为工作目录，如 `FRP` 目录中有 `frpc.toml` 等配置会一并生效）。
   - 面板底部状态和「访问日志」会实时显示 frpc 的连接情况。
   - 点击「停止服务」或关闭窗口时，frpc 进程会被自动结束。

> 说明：本工具的 FRP 面板只负责把 `frpc` 作为子进程拉起并展示日志，具体的服务器地址、隧道类型、本地端口与远程端口等都在 FRP 服务商后台配置。仓库不包含任何 frp 二进制文件。

## 目录结构

```text
.
├── rust/                     # Rust 源码
│   ├── Cargo.toml
│   ├── Cargo.lock
│   ├── build.rs              # 编译时嵌入 exe 图标资源
│   ├── app.rc                # 图标资源脚本
│   ├── src/
│   │   ├── main.rs           # 窗口、WebView、IPC 与业务逻辑
│   │   ├── server.rs         # 内置静态 HTTP 服务器
│   │   ├── frp.rs            # frpc 进程管理与状态解析
│   │   ├── win.rs            # Win32 封装（对话框、剪贴板、图标、深色标题栏）
│   │   └── bus.rs            # Rust → 前端事件推送
│   ├── ui/
│   │   └── index.html        # 内嵌控制面板（编译时嵌入 exe）
│   └── assets/
│       └── app.ico           # 应用图标
├── index.html                # 示例演示页（可直接用来测试工具）
├── assets/
│   ├── app.ico               # 应用图标
│   └── screenshot.jpg        # 界面截图
├── .gitignore                # 忽略构建产物、FRP/ 与 WebView2 缓存
├── FRP/                      # 运行时自动创建，放置你自己的 frpc.exe（已被 .gitignore 忽略）
├── LICENSE                   # MIT 开源协议
├── README.md
└── RELEASE_NOTES.md
```

## 常见问题

- **开启局域网访问后同网段设备打不开？** 首次监听 `0.0.0.0` 时 Windows 防火墙可能弹窗，请允许「专用网络」访问。
- **FRP 面板提示「未检测到 FRP 文件」？** 将 `frpc.exe` 放入程序目录（exe 所在目录）下的 `FRP` 文件夹后重启本程序。
- **端口被占用？** 界面会提示端口不可用，更换端口即可。
- **FRP 连不上？** 查看「访问日志」中的 `[frpc]` 输出，检查令牌、FRP 服务商后台的隧道配置（本地地址应为 `127.0.0.1`、本地端口与界面中设置的端口一致）。
- **exe 旁边多出一个 `PageServeRust.exe.WebView2` 文件夹？** 这是 WebView2 的数据缓存目录，可以忽略，也可在关闭程序后删除（下次启动会重新生成）。
- **提示缺少 WebView2？** 程序依赖系统自带的 Microsoft Edge WebView2 Runtime，Windows 10/11 一般已预装；若缺失可从[微软官网](https://developer.microsoft.com/zh-cn/microsoft-edge/webview2/)安装 Evergreen Runtime。
- **日志区太小？** 日志在卡片内部滚动并自动定位到最新一条；也可以拖动窗口边缘放大。

## 说明

- 本项目仅用于本地开发与预览场景，请勿用于未授权的网络访问。
- 浏览器访问缓存已通过响应头禁用（`Cache-Control: no-store, must-revalidate`），修改 HTML 后刷新即可看到最新内容。
- 早期 Python 版（`serve.py`、`serve_gui.py`、`serve.cmd`）位于仓库 <https://github.com/yangyichen2014/PageServe>，本仓库仅包含 Rust 版。

## 开源协议

本项目基于 [MIT License](LICENSE) 开源，Copyright (c) 2026 yangyichen2014。

项目使用的 Rust 依赖（`tao`、`wry`、`windows-sys`、`serde_json`、`embed-resource` 等）均为 MIT / Apache-2.0 等宽松协议，与本项目兼容；仓库不包含任何 frp 二进制文件。
