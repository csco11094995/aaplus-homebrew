# 通过 Homebrew 源安装（汉化版，不用 U 盘）

## 1. 添加源

车机 → **Homebrew** → **Repositories** → **Add repository**，输入：

```
csco11094995/aaplus-homebrew
```

## 2. 安装

列表里点 **Android Auto+ 中文** → Install。Homebrew 直接下载并部署，等价于 U 盘安装。

- 包：`AndroidAutoPlus_v3.6.2-zh.vbf`，2,524,257 字节，sha256 `77e21326…c02a`，部件号 31667039DR，versionCode 76

## 3. 装完先做两件事

1. 车机设置里**关掉自带 Android Auto 的自动启动**。
2. 重启后若弹 Gracenote 更新提示，直接关掉。

## 4. 连接手机

- 有线：手机插车机原 CarPlay/AA 那个 USB 口，解锁，打开 Android Auto+ 中文。
- 无线：手机 Android Auto 设置连点 Version 十次 → 菜单 Start head unit server；手机开热点、车机连该热点；打开 App。

## 5. 判断是否连上

日志：`\HDD3\homebrew\logs\AAProdigy\view.log`，看到 `[aa] stage: … running` 即协议已通；黑屏看 `[video]`，没声音看 `[sound]`。

## 6. 回退

重新安装上游 v3.6.2 英文包（同 PackageID）即回到英文界面。
