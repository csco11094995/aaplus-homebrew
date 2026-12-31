# 通过 Homebrew 源安装 Android Auto+ 3.6.2（不用 U 盘）

## 1. 添加源

车机 → **Homebrew** → **Repositories** → **Add repository**，输入：

```
csco11094995/aaplus-homebrew
```

## 2. 安装

列表里点 **Android Auto+** → Install。Homebrew 会直接下载并部署 VBF，等价于 U 盘安装，不需要 U 盘。

- 包：`AndroidAutoPlus_v3.6.2.vbf`，2,523,580 字节，sha256 `7c00ecc3…5d49`，部件号 31667039，版本字母 DQ，PackageID 0x000000DA，ApplicationVersion 75

## 3. 装完先做两件事

1. 车机设置里**关掉自带 Android Auto 的自动启动**（IHU 3.2 会在它回到屏幕时关掉第三方 App）。
2. 重启后若弹 Gracenote 更新提示，直接关掉——这是部件号 31667039 的已知现象，不影响使用。

## 4. 连接手机

- 有线：手机插车机原 CarPlay/AA 那个 USB 口，解锁，打开 Android Auto+。
- 无线：手机 Android Auto 设置里连点 Version 十次进入开发者模式 → 右上菜单 → Start head unit server；手机开热点、车机 Wi-Fi 连该热点；打开 Android Auto+。

## 5. 判断是否连上

日志：`\HDD3\homebrew\logs\AAProdigy\view.log`，看到 `[aa] stage: ... running` 即协议已通；黑屏看 `[video]`，没声音看 `[sound]`。
