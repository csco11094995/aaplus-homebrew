# Android Auto+ 3.6.2-zh2 · Homebrew repository

A Homebrew (SPAppstore) repository for **Android Auto+ 3.6.2, USB/无线 by Université fork**，中文界面版本，面向 Volvo Sensus **IHU 3.2**。

| 项目 | 值 |
|---|---|
| 包 | `packages/AndroidAutoPlus_v3.6.2-zh2.vbf` |
| 大小 | 2,524,368 字节 |
| sha256 | `790bb98eebdfc350ac70493b26c25897e3894d637eed5891151b7d55dcc8ab80` |
| 部件号 / 版本字母 | `31667039` / `DS` |
| PackageID / versionCode | `0x000000DA` / `77` |

汉化来源：[don2ccc/SensusAndroidAutoPlus](https://github.com/don2ccc/SensusAndroidAutoPlus) v3.6.2（上游 [aaayd](https://github.com/aaayd/SensusAndroidAutoPlus)，GPL-3.0）。只把界面文字换成中文，协议、解码、无线逻辑未动。

## 与 3.6.2-zh（v76）的差别

本版只改默认参数，界面文字与 v76 一致：

- `wireless = 1`：打开即同时在 Wi‑Fi 上找手机（上一版默认也是 1）。
- `driver_display = 2`：仪表盘显示歌名，导航时把转向卡放到同一位置。
- 首次启动时**一次性覆盖车上已保存的设置文件**（`defaults` 轮次升到 2），所以旧版留下的 `wireless = 0` / `driver_display = 0` 不会继续生效。
- `phone_address` 保持为空：自动发现（已知地址 → 网关 → 两跳 traceroute → 依次试探 192.168.43.x）。不确定手机热点网关时不要硬写 IP。

> 注意：`driver_display = 2` 时，若 `driver_display_map` 从未被选择过，车机自动落到实时地图（3）。如实车出现仪表卡顿或花屏，在 Advanced 页把“实时地图”关掉（或 `driver_display_map = 0`），只保留歌名与转向卡。

## 添加源

Homebrew → **Repositories** → **Add repository** → `csco11094995/aaplus-homebrew` → 列表里安装 **Android Auto+ 中文**。不需要 U 盘。

## 安装前

- 停车，电源 ON，安装中不要断电。
- **关掉车机自带 Android Auto 的自动启动**（IHU 3.2 会在它回到屏幕时关掉第三方 App）。
- 与已装的 Android Auto+ 同 PackageID，会覆盖升级（versionCode 76 → 77）。
- 部件号是 Gracenote 的 31667039，重启后可能弹 Gracenote 更新提示，关掉即可。

## 连接

- 有线：插车机原 Android Auto 那个 USB 口，解锁手机，打开 App。
- 无线：手机 Android Auto 设置连点 Version 十次 → 菜单 Start head unit server；车机连手机热点；打开 App。
- 手机端用 Google 官方 Android Auto（18.x）即可，无需改手机端协议。

## 中文显示的前提

界面文字靠车机 Qt 的字体渲染。中文市场车机一般自带中文字体；若出现方块，请在设置里回退到英文包。

Unofficial. "Android Auto" is a trademark of Google; not affiliated with Google or Volvo.
