# VPS-Toolbox

[![Release](https://img.shields.io/github/v/release/shui1iao/VPS-Toolbox?style=flat-square&color=2563eb)](https://github.com/shui1iao/VPS-Toolbox/releases/latest)
[![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)](vps-toolbox.sh)
[![Platform](https://img.shields.io/badge/Platform-Debian%20%7C%20Ubuntu-1e293b?style=flat-square&logo=linux&logoColor=white)](https://github.com/shui1iao/VPS-Toolbox/releases)

**中文** | [English](README.en.md)

**常用 Linux VPS 交互式脚本工具箱**——聚合系统初始化、性能与网络测试、端口转发、Docker 与常用安全优化工具，执行前透明展示完整命令并需确认。

## 核心特性

- **系统初始化与维护**：常用系统重装、基础环境配置与安全优化入口。
- **网络与质量检测**：集成性能跑分、IP 质量、流媒体解锁与回程路由测试。
- **运维与代理工具**：内置常用端口转发、Docker 安装与管理脚本快捷入口。
- **安全可控**：执行前预览实际命令并需确认，强制 root 权限校验，全链路 HTTPS 获取外部工具。

## 快速开始

### 方式一：短链一键运行（推荐）

```bash
bash <(curl -Ls https://vps.siaoz.si)
```

### 方式二：运行最新正式发布版

```bash
curl -fsSLO https://github.com/shui1iao/VPS-Toolbox/releases/latest/download/vps-toolbox.sh
bash vps-toolbox.sh
```

## 注意事项

- 面向 **Debian / Ubuntu** 环境，请在可信 VPS 上以 `root` 身份执行。
- 涉及防火墙、SSH 端口修改、系统重装或转发规则变更前，建议保留一个当前可用的 SSH 会话不断开。
