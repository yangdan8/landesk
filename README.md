# Landesk — 局域网专用远程桌面

基于 RustDesk 的**局域网专用改版**，与官方版完全区分：应用名、配置目录、服务名、二进制均为 **Landesk**。

## 特点

- **零外部请求**：默认配置不访问任何外部服务器——
  - 无版本检测 / 无公共 hbbs・hbbr
  - 无外部 STUN・ICE（cloudflare/google 等）
  - 无心跳・审计外发，不连 admin.rustdesk.com
  - 已实测：运行 + 连接全程无非局域网连接
- **局域网直连可用**：直接 IP，或自有局域网 hbbs 的 ID 方式
- **独立身份**：配置目录 `%APPDATA%\Landesk`、独立服务名、窗口标题 Landesk，与旧 RustDesk 完全隔离
- **精简代码**：已删除自动更新 / 离线更新 / 公共 API 回退等无用逻辑
- **技术栈**：Rust edition 2024，MSRV 1.99，版本 1.0.0

## 部署

拷贝以下两个文件到局域网机器同一目录：

- `landesk.exe`
- `sciter.dll`（GUI 运行时，必需）

从 [Releases](https://github.com/yangdan8/landesk/releases) 下载。

## 使用

### 直接 IP 连接（最简，无需服务器）

1. 被控机启动 `landesk.exe`，启用 `direct-server = Y`（默认开）。
2. 主控机：`landesk.exe --connect <被控机IP> --password <密码>`。
3. 直连端口默认 21118；被占用时可设 `direct-access-port`（如 21128），连接时写 `<IP>:<端口>`。

### 通过自有 hbbs 用 ID 连接

1. 自建 hbbs/hbbr（官方 rustdesk-server 或 Docker）。
2. 被控机与主控机都设置 `custom-rendezvous-server = <hbbs局域网IP>`。
3. 用 12 位 ID 连接。

## 配置

配置位于 `%APPDATA%\Landesk\config\Landesk2.toml` 的 `[options]`：

```toml
direct-server = 'Y'                        # 允许直接连接
direct-access-port = '21128'               # 改直连端口（避开被占用端口）
custom-rendezvous-server = '10.0.0.1'      # ID 方式：自有 hbbs 地址
```

密码写在 `Landesk.toml` 的 `password`。

## 构建

```bash
# Rust 1.99+（当前用 stable 1.101）
cargo build --release --bins
# 产物：target/release/landesk.exe（需同目录放 sciter.dll）
```

## 验证

`cargo test --lib`：全部通过（1 个预存 Windows ACL 环境失败项与本项目无关）。

## 已知限制

- 子模块 `hbb_common` 的局域网改版提交（含 edition 2024）仅本地，未推入官方仓库（无写权限）；不影响本仓库构建与使用。
- 账号登录 / 地址簿等需外网 API 的功能在无局域网 API 服务器时不可用（不连公共 admin 服务）。

## 许可

见 [LICENCE](LICENCE)。
