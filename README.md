# Android Auto+ 3.6.2-zh3.1 · Homebrew repository

A Homebrew (SPAppstore) repository for **Android Auto+ 3.6.2, USB/无线 by Université fork**，中文界面版本，面向 Volvo Sensus **IHU 3.2**。

| 项目 | 值 |
|---|---|
| 包 | `packages/AndroidAutoPlus_v3.6.2-zh3.1.vbf` |
| 大小 | 2,526,455 字节 |
| sha256 | `eed94993ecb163dab8920a21ca54c214fcd01f94acf6dbcbda110dd7ed8a254b` |
| 部件号 / 版本字母 | `31667039` / `DV` |
| PackageID / versionCode | `0x000000DA` / `79` |

汉化来源：[don2ccc/SensusAndroidAutoPlus](https://github.com/don2ccc/SensusAndroidAutoPlus) v3.6.2（上游 [aaayd](https://github.com/aaayd/SensusAndroidAutoPlus)，GPL-3.0）。只改界面文字与默认参数，协议、解码、无线逻辑未动。

## 与 3.6.2-zh3（v78）的差别

1. **U 盘日志不再需要手动建文件夹**：以前 `log_to_stick = 1` 但 U 盘上没有 `AAProdigy` 文件夹时，程序会静默地什么都不写；现在会自己 `CreateDirectoryW` 建好再写，日志里出一行 `[stick] a folder ... is made`。
2. **没插盘也会有交代**：盘不在时日志写一句 `[stick] asked for the log on a stick, but no stick is in`，不再像以前一样看不见任何迹象。
3. **同一次运行里追加写**：第一次打开用重写，之后再打开是接着写（`SetFilePointer` 到文件尾），不再把已写的日志截断。
4. CarLife 日志更明确：请求画面时写 `(upright)` 或 `(across)`，一眼看出 `carlife_picture` 到底选了哪边。

## 与 3.6.2-zh2（v77）的差别（zh3 已包含）

1. **设置页与高级页可以上下滑动**：两页都包进了可滚动容器（`settingsScroll` / `advancedScroll`）。行高也压紧了：748×856 的屏上，设置页默认 696px（可视 720px）、开着实时地图 718px、高级页 844px，一般不需要滑；CarLife 模式多一张卡后 948px，会出现右侧细滚动条，可上下拖。
2. **高级页新增「CarLife 画面」**：`carlife_picture` = 0 按屏幕形状 / 1 竖屏 / 2 横屏。9 寸竖屏 Sensus 上百度 CarLife+ 请选 **横屏**——它只会横着排版，请求竖屏会被塞成 744×856 的比例，回的是横屏画面，上下留黑边（也就是“半屏”）。改成横屏请求后日志会写 `asking the phone for 1280x720 (across)`，方便判断手机回的是什么。
3. **高级页新增「日志写到 U 盘」**：`log_to_stick = 1` 时，运行日志会同时写进 U 盘根目录的 `AAProdigy\\view.log`。不打开时 U 盘保持只读，只取 `settings.txt` 与证书。
4. **仪表盘转向文字改成中文**：`直行/左转/右转/稍向左/急左转/掉头/靠左/靠右/汇入/环岛/渡口/到达`，出口写成“环岛，第 2 出口，60 m”。

## 默认参数（沿用 zh2）

- `wireless = 1`：打开即同时在 Wi‑Fi 上找手机。
- `driver_display = 2`：仪表盘显示歌名与转向卡。
- `defaults` 轮次升到 2：一次性覆盖车上旧版留下的 `wireless = 0` / `driver_display = 0`。
- `phone_address` 保持为空：自动发现（已知地址 → 网关 → 两跳 traceroute → 依次试探 192.168.43.x）。

> 注意：`driver_display = 2` 时，若 `driver_display_map` 从未被选择过，车机自动落到实时地图（3）。如实车仪表卡顿或花屏，在高级页把“实时地图”改成“标准”。

## 日志在哪

- 车机共享日志：`\\HDD3\\homebrew\\logs\\AAProdigy\\view.log`（Homebrew 里能读）。
- 每轮运行：`\\HDD3\\Qt\\0x000000da\\data\\logs\\view-NNNN.log`（编号越大越新，单文件 6 MB，最多留 12 轮）。
- 要带去电脑：高级页打开「日志写到 U 盘」，日志会写进 U 盘 `AAProdigy\\view.log`（文件夹会自动建），拔盘即可。
- 判断有没有全屏：`[view] full screen asked for`、`[view] ...: full screen by itself is on/off`、`[session] small view, ... the phone ...`。小视图里本来就没有应用抽屉，只有转向卡与歌曲卡。
- 判断 CarLife 卡在哪，看这几行：`[cl] all 6 channels are connected; asking the phone for …`、`[cl] the phone's picture is …x…`、`[cl] the phone has refused this head unit`、`[cl] port 7240 …`。

## 添加源

Homebrew → **Repositories** → **Add repository** → `csco11094995/aaplus-homebrew` → 列表里安装 **Android Auto+ 中文**。不需要 U 盘；装完 versionCode 79 > 78，会覆盖升级。

## 安装前

- 停车，电源 ON，安装中不要断电。
- **关掉车机自带 Android Auto 的自动启动**（IHU 3.2 会在它回到屏幕时关掉第三方 App）。
- 与已装的 Android Auto+ 同 PackageID，会覆盖升级。
- 部件号是 Gracenote 的 31667039，重启后可能弹 Gracenote 更新提示，关掉即可。

## 连接

- 有线：插车机原 Android Auto 那个 USB 口，解锁手机，打开 App。
- 无线：手机 Android Auto 设置连点 Version 十次 → 菜单 Start head unit server；车机连手机热点；打开 App。
- CarLife：设置页“手机连接”选 CarLife，手机装百度 CarLife+ / CarWith / Car+，手机开热点让车机连上；高级页“CarLife 画面”选横屏。CarLife 只有一路画面，仪表盘上只有歌名与歌手，没有地图/转向卡。
- AA 里只有“适配 Android Auto 的应用”会出现在启动器；手机有谷歌框架但没有 Google 地图、媒体类适配应用时，启动器是空的。

## 中文显示的前提

界面文字靠车机 Qt 的字体渲染。中文市场车机一般自带中文字体；若出现方块，请在设置里回退到英文包。

Unofficial. "Android Auto" is a trademark of Google; not affiliated with Google or Volvo.
