# OpenWrt ESXi Minimal - Nikki

为ESXi虚拟机优化的OpenWrt 24.10精简固件，专用于Photon OS Docker透明代理。

使用 **Nikki** (mihomo/Clash.Meta 管理界面) 替代 momo/SingBox。

## 功能特性

### 核心功能
- **Nikki管理界面** - Mihomo/Clash.Meta 可视化管理
- **透明代理** - TUN/TPROXY模式，支持Docker流量转发
- **Web SSH** - ttyd终端，浏览器操作命令行
- **精简设计** - 仅30MB固件大小

### 网络配置
- **旁路由模式**: 192.168.1.9（静态IP）
- **主路由**: 192.168.1.8（DHCP服务器）
- **关闭DHCP**: 禁用DHCP/DNS服务，由主路由提供
- **透传防火墙**: 全ACCEPT模式
- **禁用IPv6**: 完全移除IPv6支持

### ESXi优化
- **VMDK格式**: 直接在ESXi使用
- **网卡驱动**: vmxnet3驱动支持
- **x86-64架构**: ESXi原生支持

## 快速开始

### 使用GitHub Actions构建

1. 点击 `Actions` 标签
2. 选择 `Build OpenWrt 24.10 for ESXi - Nikki` workflow
3. 点击 `Run workflow`
4. 选择或输入OpenWrt版本（默认v24.10.5）
5. 等待构建完成（首次约40-50分钟，缓存后约15-20分钟）

### 下载固件

构建完成后，从Artifacts下载：
- **openwrt-squashfs-combined-efi.vmdk**: VMDK格式，直接导入ESXi

### 部署到ESXi

```bash
# 将VMDK文件上传到ESXi数据存储
# 创建新虚拟机，使用现有虚拟磁盘选择openwrt-esxi.vmdk
```

## 配置说明

### 首次启动

首次启动会自动执行：
- 设置LuCI中文界面
- 配置网络为192.168.1.9/24，网关192.168.1.8
- 启用ttyd Web SSH（端口7681）
- 禁用IPv6和DHCP
- 配置防火墙透传模式

### 访问Web界面

- **LuCI管理**: http://192.168.1.9
- **Web SSH**: http://192.168.1.9:7681

### Nikki配置

1. 通过LuCI登录
2. 进入 `服务` → `Nikki`
3. 配置订阅或手动添加节点
4. Nikki 自动管理 mihomo 核心

## 精简策略

### 保留组件
- firewall4（mihomo依赖）
- 内核模块：TUN/TAP/TPROXY/NFT
- LuCI基础 + Nikki界面 + ttyd
- 网络工具：curl/wget + ca-certificates
- ESXi驱动：vmxnet3

### 移除组件
- IPv6支持（完全）
- PPP拨号相关（全部）
- DNS/DHCP服务器（用主路由的）
- 无线驱动
- USB支持
- 其他不必要的服务

## 文件结构

```
.
├── config.seed              # OpenWrt配置文件
├── files/
│   └── etc/
│       └── uci-defaults/
│           ├── 99-custom-network    # 网络配置（旁路由模式）
│           └── 99-firstboot          # 首次启动配置（中文+ttyd）
└── .github/
    └── workflows/
        └── build-openwrt.yml # GitHub Actions构建流程
```
