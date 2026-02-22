# Ubuntu Noble Cloud-Init Seed ISO 配置

该目录用于 Ubuntu 云镜像（Ubuntu 24.04 LTS / Noble）启动时的 cloud-init 初始化配置。

## 文件说明

- `meta-data`：实例基础元数据（实例 ID、主机名）。
- `user-data`：cloud-config 主配置，包含用户、密码、SSH、软件源与初始化命令。

## 当前配置摘要

- 创建/配置用户：`root`、`ubuntu`
- 允许密码登录与 root 登录（`ssh_pwauth: true`、`disable_root: false`）
- 设置默认密码：`root:123`、`ubuntu:123`
- 开机后将 apt 源切换到 USTC Noble 镜像
- 执行 `apt update` 并安装 `fish`

## 生成 Seed ISO

在本目录下执行：

```bash
cloud-localds seed.iso user-data meta-data
```

生成后可将 `seed.iso` 与 Ubuntu 云镜像一起启动。

## 启动示例（QEMU）

```bash
qemu-system-x86_64 \
  -m 2048 \
  -smp 2 \
  -drive file=ubuntu-noble-server-cloudimg-amd64.img,if=virtio \
  -drive file=seed.iso,if=virtio,format=raw \
  -net nic -net user,hostfwd=tcp::2222-:22
```

然后通过以下方式登录：

```bash
ssh ubuntu@127.0.0.1 -p 2222
```

## 安全提示

当前配置使用了弱密码并开启 root 密码登录，仅建议用于本地测试环境。
用于生产环境前请至少完成以下修改：

1. 改为 SSH Key 登录并关闭密码登录
2. 禁止 root 远程密码登录
3. 使用强密码或移除明文密码配置
