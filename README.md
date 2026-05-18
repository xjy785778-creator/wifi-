# Yunwifi W2 软路由刷机方案（兼容优先）

这套文件是给 Yunwifi W2 用的“先稳定可用、再慢慢优化”刷机工具包。

## 1. 固定策略

- 主线系统：`ImmortalWrt 24.10.x`
- 固定目标：`ramips/mt7620`
- W2 首选映射 profile：`domywifi_dw22d`（刷机前必须确认）
- 备选：OpenWrt 稳定版同目标（用于交叉比对文件命名）

为什么要这样：
- W2 存在不同硬件批次，profile 不能盲刷。
- 但 SoC 目标可固定为 `mt7620`，先把大方向锁死最稳。

## 2. 目录里有什么

- `scripts/Get-Firmware.ps1`
  - 先列出指定版本下可用 profile。
  - 下载 `initramfs / factory / sysupgrade` 镜像。
  - 自动做 SHA256 校验。
  - 生成 `manifest.json`（包含下载地址、哈希、本地路径）。
- `scripts/router-postflash-setup.sh`
  - 刷机后基础初始化（轻量、保守）。
  - 打开软件流量分流（flow offloading）。
  - 设置无线常用安全默认值。
- `docs/flash-checklist.md`
  - 首刷前兜底清单（Bootloader/UART/TFTP）。
  - 刷后验收清单（管理页、WAN/LAN/NAT、2.4G/5G、回滚路径）。

## 3. 直接执行步骤

### 第一步：先列 profile（必须）

```powershell
.\scripts\Get-Firmware.ps1 -Branch immortalwrt -Version 24.10.2 -Target "ramips/mt7620" -ListProfiles
```

可选：按关键字过滤

```powershell
.\scripts\Get-Firmware.ps1 -Branch immortalwrt -Version 24.10.2 -Target "ramips/mt7620" -ListProfiles -ProfileHint "domy"
```

### 第二步：下载并校验镜像

```powershell
.\scripts\Get-Firmware.ps1 -Branch immortalwrt -Version 24.10.2 -Target "ramips/mt7620" -Profile "domywifi_dw22d" -ImageTypes initramfs,sysupgrade -OutputDir .\firmware
```

说明：
- 如果你选的 profile 有 `factory`，首刷优先 `factory`（网页升级常用）。
- 如果没有 `factory`，就走 Bootloader/TFTP 用 `initramfs-kernel` 起机，再刷 `sysupgrade`。

### 第三步：首刷前做安全检查

按 `docs/flash-checklist.md` 里的“首刷前安全项”逐条确认，不要跳过备份和回滚入口。

### 第四步：刷后初始化

把脚本上传到路由器后 SSH 执行：

```sh
chmod +x /tmp/router-postflash-setup.sh
/tmp/router-postflash-setup.sh
```

## 4. 当前实现里的默认假设

- 优先目标是稳定可用，不追求极限吞吐。
- 你的 W2 属于 `MT7620A + 5G PCIe` 这类硬件。
- 脚本负责“下载和完整性校验”，不负责自动识别你设备真实 profile。

## 5. 目录结构

```text
.
├─ README.md
├─ docs/
│  └─ flash-checklist.md
└─ scripts/
   ├─ Get-Firmware.ps1
   └─ router-postflash-setup.sh
```
