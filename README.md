# Android Auto+ 3.6.2-zh · Homebrew repository

A Homebrew (SPAppstore) repository for **Android Auto+ 3.6.2, USB/无线 by Université fork**, 中文界面版本，面向 Volvo Sensus **IHU 3.2**。

| 项目 | 值 |
|---|---|
| 包 | `packages/AndroidAutoPlus_v3.6.2-zh.vbf` |
| 大小 | 2,524,257 字节 |
| sha256 | `77e213262c6ca42f2eeb670b7d248837f20d145d04bf5e858ca9aa3eefd9c02a` |
| 部件号 / 版本字母 | `31667039` / `DR` |
| PackageID / versionCode | `0x000000DA` / `76` |

汉化来源：[don2ccc/SensusAndroidAutoPlus](https://github.com/don2ccc/SensusAndroidAutoPlus) v3.6.2（上游 [aaayd](https://github.com/aaayd/SensusAndroidAutoPlus)，GPL-3.0）。只把界面文字换成中文，协议、解码、无线逻辑未动。

## 添加源

Homebrew → **Repositories** → **Add repository** → `csco11094995/aaplus-homebrew` → 列表里安装 **Android Auto+ 中文**。不需要 U 盘。

## 安装前

- 停车，电源 ON，安装中不要断电。
- **关掉车机自带 Android Auto 的自动启动**（IHU 3.2 会在它回到屏幕时关掉第三方 App）。
- 与已装的 Android Auto+ 同 PackageID，会覆盖升级（versionCode 75 → 76）。
- 部件号是 Gracenote 的 31667039，重启后可能弹 Gracenote 更新提示，关掉即可。

## 连接

- 有线：插车机原 Android Auto 那个 USB 口，解锁手机，打开 App。
- 无线：手机 Android Auto 设置连点 Version 十次 → 菜单 Start head unit server；车机连手机热点；打开 App。

## 中文显示的前提

界面文字靠车机 Qt 的字体渲染。中文市场车机一般自带中文字体；若出现方块，请在设置里回退到英文包。

Unofficial. "Android Auto" is a trademark of Google; not affiliated with Google or Volvo.
