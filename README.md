# Camellia Music

山茶花音乐 Camellia，当前版本 **iOS 1.1.3 / Mac 1.0**。

原生 SwiftUI iOS 音乐播放器：发现、搜索、我的音乐库、歌单与排行榜、交叉淡入淡出、歌词滚动、锁屏控制。

## 下载与更新

- IPA 发布在 [Releases](https://github.com/Camellia-stack/CamelliaReleases/releases)，下载后用 SideStore / AltStore 签名安装。
- SideStore 订阅源：`https://raw.githubusercontent.com/Camellia-stack/CamelliaReleases/main/source.json`
- App 内「设置 → 检查更新」会自动读取订阅源，有新版可跳转 SideStore 更新。

## 系统要求

- iOS 26.0+
- iPhone / iPad

源码为私有仓库，本仓库仅发布 IPA 与更新订阅源。

## 打包说明

### iOS 版打包（手动 IPA，免费账号）
1. 运行目标选真机，**Product → Archive**（归档）
2. Organizer 右键归档记录 → **Show in Finder** → 右键文件 → **Show Package Contents**（显示包内容）
3. 进 **Products → Applications**，取出 **CamelliaMusic.app**
4. 新建文件夹命名 **Payload**，把 .app 放进去
5. 右键 Payload → **Compress**（压缩），把 Payload.zip 改名为 `CamelliaMusic-v<版本>.ipa`
- 不要点 Distribute App（免费账号用不了）。
- 归档里的 dSYMs / .app.dSYM 是崩溃调试符号，Info.plist 是归档说明，打包都不用动。

### Mac 版打包
1. Xcode 顶部运行目标选 **My Mac (Mac Catalyst)**
2. 菜单 **Product → Archive**（归档）
3. Organizer 里右键归档记录 → **Show in Finder** → 右键文件 → **Show Package Contents**（显示包内容）
4. 进 **Products → Applications**，取出 **CamelliaMusic.app**
5. 右键 .app → **Compress**（压缩）成 zip，即 Mac 版安装包
- 免费账号签名的 .app，别人下载打开会被系统拦，要右键 → 打开才能运行；自己这台直接能开。
