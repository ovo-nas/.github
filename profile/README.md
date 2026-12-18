<div align="center">

# ovoNAS

**面向 Linux 的轻量、开源、可自托管 NAS 管理套件**

不发行独立操作系统，也不接管宿主机；用非特权 Core + root Helper 架构，把 Linux 的存储、用户、文件共享、任务与审计能力组织成统一、安全、可审计的管理平面。

[![Status: Demo](https://img.shields.io/badge/status-demo-blue?style=flat-square)](https://github.com/ovo-nas/ovonas#demo-状态)
[![Rust](https://img.shields.io/badge/Rust-edition%202024-orange?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![React](https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react)](https://react.dev/)
[![License](https://img.shields.io/badge/license-AGPL--3.0--or--later-green?style=flat-square)](https://github.com/ovo-nas/ovonas/blob/main/LICENSE)

</div>

---

## 核心原则

> **不擅自转换数据，不隐式销毁数据，不绕过用户授权。**

1. 开源、透明、社区驱动。
2. Core 不依赖容器运行时即可完成存储、文件、用户与共享管理。
3. 不擅自修改、转换或迁移用户数据。
4. 不接管宿主机包管理器。
5. 默认安全，同时保留高级用户的控制权。
6. 尽可能复用 Linux 原生机制与成熟工具。
7. 危险操作必须明确目标、展示影响并获得重新认证。
8. Web UI、CLI 与其他客户端共用同一套 `/api/v1`。
9. 不隐藏底层配置。

---

## 仓库

| 仓库 | 说明 |
|---|---|
| [`ovonas`](https://github.com/ovo-nas/ovonas) | 超项目：部署资产、文档、规格与 submodule 集成 |
| [`ovonas-core`](https://github.com/ovo-nas/ovonas-core) | 非特权 Core：API、认证、RBAC、Task Manager、共享服务、审计、Web 托管 |
| [`ovonas-helper`](https://github.com/ovo-nas/ovonas-helper) | Root Helper：47 个白名单 RPC，存储/文件/共享/身份/探测执行 |
| [`ovonas-rpc`](https://github.com/ovo-nas/ovonas-rpc) | Unix socket RPC 传输、`SO_PEERCRED`、帧协议、HMAC 票据 |
| [`ovonas-pam`](https://github.com/ovo-nas/ovonas-pam) | 专用 `ovonas` PAM service 校验管理员密码 |
| [`ovonas-common`](https://github.com/ovo-nas/ovonas-common) | 共享契约：配置、错误、RPC、任务/审计/权限/摘要 |
| [`ovonas-storage`](https://github.com/ovo-nas/ovonas-storage) | 存储纯逻辑：设备发现、SMART、挂载/UUID、安全判定、操作计划 |
| [`ovonas-cli`](https://github.com/ovo-nas/ovonas-cli) | 统一命令行客户端 `ovocli`，只通过 Core API 操作 |
| [`ovonas-web`](https://github.com/ovo-nas/ovonas-web) | React 19 + TypeScript + Vite 7 管理界面 |

---

## 架构

```text
浏览器 / ovocli
      │  /api/v1 (JSON, Cookie + CSRF) / SSE
      ▼
ovonas-core ──非 root（nas）──
  session / RBAC / reauth 票据转发
  TaskManager（SQLite 状态机 + 并发 worker）
  FileAccess / StorageMonitor / Shares / Audit
  内置 WebDAV & FTP 服务
      │  Unix socket 0600，SO_PEERCRED，framed RPC
      ▼
ovonas-helper ──root──
  白名单 RPC（禁止任意 Shell）
  存储安全复检 / 命令白名单
  openat 文件访问（切换目标 UID/GID）
  SMB / NFS 配置与重载
  PAM 二次认证 + 一次性 HMAC 票据
  审计日志
```

---

## Demo 能力

- **存储池**：ext4 / Btrfs 多盘 + Data/Metadata profile；设备稳定标识与系统盘硬锁；创建/导入/挂载/卸载/Scrub/擦除/完全清零；删除存储池合并为单一操作；成员盘离线自动卸载 + 主页告警 + 自动恢复。
- **文件管理**：统一根视图、内部位置栏、固定文件夹、拖拽移动、框选、右键菜单、多选与快捷键、后台跨池复制/移动、右下角任务提示（刷新恢复）。
- **回收站**：普通删除进入回收站；恢复/永久删除/清空；`Ctrl+Z` 撤销普通操作。
- **共享**：SMB、NFS、WebDAV（PROPPATCH + TLS）、FTP / FTPS；用户组 ACL。
- **任务与审计**：SQLite 持久化状态机、SSE 进度；审计筛选/分页/清空（清空需二次认证）。
- **设置**：全宽工作区 + 内部侧栏：关于 / 日志 / 用户 / 存储；依赖与 Docker 运行时只读探测。

### Demo 已知边界

- 应用商店目前只支持 Catalog 浏览与风险预审；安装/更新/卸载接口尚未开放。
- Docker 只做状态与容器列表只读探测，不提供自动安装或容器编排。
- 日志自动归档设置保存在浏览器本地，尚无后台归档任务。
- WebDAV LOCK 为进程内锁；Btrfs 在线扩容与 RAID5/6 尚未开放。
- Core 管理面当前为 HTTP，公网访问请置于 HTTPS 反向代理后；WebDAV/FTP 可单独启用 TLS。

---

## 快速开始

```bash
git clone --recurse-submodules git@github.com:ovo-nas/ovonas.git
cd ovonas

cd web && npm ci && npm run build && cd ..
make dev-ui
# http://127.0.0.1:8443，开发模式 admin / ovonas-dev
```

Debian 部署：

```bash
cargo build --release -p ovonas-core -p ovonas-helper -p ovonas-cli
sudo ./deploy/install.sh --dry-run
sudo ./deploy/install.sh
```

首次打开页面进入安装引导创建管理员。详见 [ovonas README](https://github.com/ovo-nas/ovonas#readme) 与 [部署文档](https://github.com/ovo-nas/ovonas/blob/main/deploy/README.md)。

---

## 文档与安全

- [架构总览](https://github.com/ovo-nas/ovonas/blob/main/docs/architecture.md)
- [ADR 决策记录](https://github.com/ovo-nas/ovonas/blob/main/docs/adr/README.md)
- [安全审计报告](https://github.com/ovo-nas/ovonas/blob/main/docs/security-audit-2026-12-16.md)
- [安全策略与漏洞报告](https://github.com/ovo-nas/ovonas/blob/main/SECURITY.md)
- [贡献指南](https://github.com/ovo-nas/ovonas/blob/main/CONTRIBUTING.md)

---

## 许可证

[AGPL-3.0-or-later](https://github.com/ovo-nas/ovonas/blob/main/LICENSE)。
