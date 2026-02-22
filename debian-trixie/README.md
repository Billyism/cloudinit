# Debian Trixie Cloud-Init Seed ISO 配置

该目录用于 Debian 云镜像（Debian 13 / Trixie）启动时的 cloud-init 初始化配置。

## 版本与代号说明

根据 Debian 官方发行页面（2026-02），当前 stable 为 **Debian 13，代号 trixie**。

## 文件说明

- `meta-data`：实例基础元数据（实例 ID、主机名）。
- `user-data`：cloud-config 主配置，包含用户、密码、SSH、软件源与初始化命令。

## 与 Ubuntu 源配置的主要区别

Debian 源与 Ubuntu 源的命名不同，尤其是安全更新仓库：

- 主仓库：`/debian` + `trixie`
- 更新仓库：`trixie-updates`
- 安全仓库：`/debian-security` + `trixie-security`
- 回溯仓库：`trixie-backports`

另外 Debian 常用组件会包含：`main contrib non-free non-free-firmware`。

## 当前配置摘要

- 创建/配置用户：`root`、`debian`
- 允许密码登录与 root 登录（`ssh_pwauth: true`、`disable_root: false`）
- 设置默认密码：`root:123`、`debian:123`
- 开机后切换 apt 源到 USTC Debian Trixie 镜像
- 执行 `apt update` 并安装 `fish`

## 生成 Seed ISO

在本目录下执行：

```bash
cloud-localds seed.iso user-data meta-data
```

## 启动示例（QEMU）

```bash
qemu-system-x86_64 \
  -m 2048 \
  -smp 2 \
  -drive file=debian-13-genericcloud-amd64.qcow2,if=virtio \
  -drive file=seed.iso,if=virtio,format=raw \
  -net nic -net user,hostfwd=tcp::2222-:22
```

登录示例：

```bash
ssh debian@127.0.0.1 -p 2222
```

## 安全提示

当前配置使用了弱密码并开启 root 密码登录，仅建议用于本地测试环境。
用于生产环境前请至少完成以下修改：

1. 改为 SSH Key 登录并关闭密码登录
2. 禁止 root 远程密码登录
3. 使用强密码或移除明文密码配置
