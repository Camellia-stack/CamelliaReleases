<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.png">
  <img src="docs/logo-light.png" width="360" alt="Camellia Music">
</picture>

### 山茶花音乐 · 一个好看、轻盈的三端音乐播放器

iPhone · Mac · Windows 同一种审美

<p>
  <img src="https://img.shields.io/badge/iOS-26%2B-000000?style=flat-square&logo=apple&logoColor=white" alt="iOS">
  <img src="https://img.shields.io/badge/macOS-Intel%20%7C%20Apple%20Silicon-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS">
  <img src="https://img.shields.io/badge/Windows-%E6%A1%8C%E9%9D%A2%E7%89%88-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Android-%E5%8D%B3%E5%B0%86%E5%88%B0%E6%9D%A5-9E9E9E?style=flat-square&logo=android&logoColor=white" alt="Android">
</p>
<p>
  <img src="https://img.shields.io/badge/SwiftUI-%E5%8E%9F%E7%94%9F-F05138?style=flat-square&logo=swift&logoColor=white" alt="SwiftUI">
  <img src="https://img.shields.io/badge/Flutter-Windows-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/%E5%85%8D%E8%B4%B9-%E6%97%A0%E5%B9%BF%E5%91%8A-2ea44f?style=flat-square" alt="free">
  <img src="https://img.shields.io/badge/%E9%9F%B3%E6%BA%90-%E4%B8%8D%E5%86%85%E7%BD%AE-4B3BB5?style=flat-square" alt="no built-in source">
</p>

[**下载**](#-下载) · [功能](#-功能) · [常见问题](#-常见问题)

</div>

---

> [!IMPORTANT]
> Camellia 只是一个播放器，**本身不内置任何音源**。在线播放需要你自行导入音源脚本，本地音乐可直接播放。

## ✨ 功能

### 听歌
- **多平台搜索**：可在多个平台的公开曲库信息之间切换搜索，歌曲 / 歌手 / 专辑一键切换
- **音质偏好**：流畅 / 标准 / 高品质 / 无损四档可选，实际能播的音质取决于你导入的音源，不可用时自动降档
- **真交叉淡入**：下一首提前预载，两首歌无缝交接；随机、循环、自动连播随手切
- **沉浸歌词**：逐行高亮滚动，当前行放大、邻行渐隐，支持歌词翻译

### 发现
- 每日推荐、新歌速递、排行榜、推荐歌单、新碟上架、热门歌手、为你推荐
- 浏览分类：华语、欧美、日语、韩语、流行、摇滚、民谣、电子、说唱、轻音乐、爵士、古风

### 我的音乐
- 我喜欢的音乐、最近播放、下载管理、本地音乐，一页看全
- **歌单导入**：粘贴常见音乐平台的歌单分享链接导入歌单信息；也可以新建自己的歌单
- 离线下载，下载后优先播放本地文件

### 外观
- 浅色 / 深色 / 跟随系统
- 背景跟随封面取色，或换成内置背景、自定义图片
- 毛玻璃卡片、大圆角、整窗封面渐变

### 可扩展
- **自定义音源脚本**：三端都支持导入外部 `.js` 音源（本地文件或粘贴链接），兼容 **CA-Protocol v1** 与 **LX Music（洛雪）** 两种格式，在独立沙盒中运行，可在设置里切换当前音源
- **接入自建音乐服务**：把你自己 NAS 或服务器上的曲库接进来，填入搜索 / 解析 / 歌词接口地址即可，也可以只填一个基地址自动补全 `/search`、`/resolve`、`/lyrics`；一键测试接口，地址只保存在本机

<details>
<summary>自定义 API 接口格式</summary>

| 接口 | 请求 | 返回 |
|---|---|---|
| 搜索 | `GET 搜索接口?q=关键词&limit=20&offset=0` | `{"results":[{"trackId","title","artist","album","duration","cover"}]}` |
| 解析 | `GET 解析接口?trackId=xxx&quality=320k` | `{"url","headers"}`，点播放时才请求 |
| 歌词 | `GET 歌词接口?trackId=xxx` | `{"lrc","plainText"}` |

</details>

## 🖥 三端各有所长

| | iPhone | Mac | Windows |
|---|---|---|---|
| 界面 | 纯 SwiftUI，Liquid Glass，悬浮胶囊导航 + 迷你播放条 | 侧边栏音乐库 + 发现分组，底部整宽播放条 | 玻璃侧边栏，时段问候首页 |
| 专属 | 锁屏、控制中心、耳机线控 | 17 个排行榜、36 个推荐歌单网格浏览 | **3D 封面流**：像翻唱片一样选专辑 |
| 歌词 | 全屏歌词 + 翻译 | 全屏歌词 | 全屏歌词 + 翻译 |

## 📦 下载

所有安装包都在 [Releases](https://github.com/Camellia-stack/CamelliaReleases/releases/latest)。

| 平台 | 文件 | 安装方式 |
|---|---|---|
| iPhone / iPad | `.ipa` | 未签名 IPA，用 SideStore 或 AltStore 自签安装（iOS 26+） |
| Mac | `CamelliaMusic-Mac*.zip` | 解压后右键「打开」（Intel 与 Apple Silicon 通用） |
| Windows | `CamelliaMusic-Windows.zip` | 解压后运行 Camellia |
| Android | — | 即将到来 |

**SideStore 订阅源**（添加后可一键更新）：

```
https://raw.githubusercontent.com/Camellia-stack/CamelliaReleases/main/source.json
```

iOS 版「设置 → 检查更新」会自动读取订阅源，有新版时跳转 SideStore 更新。

## ❓ 常见问题

**Mac 提示「无法打开」？** 右键 App →「打开」，再点一次「打开」即可，只需第一次。

**iOS 7 天后打不开？** 免费 Apple ID 签名有效期 7 天，在 SideStore 里刷新即可。

**搜不到某首歌？** 换一个搜索平台或音源试试，不同平台曲库不同。

## ⚠️ 声明

使用 Camellia 即表示你同意以下内容：

1. **数据来源**：Camellia 本身没有获取音频的能力，不存储、不提供、不分发任何音乐内容。在线播放的音频链接全部来自你自行导入的音源脚本，歌曲与歌单信息来自各平台公开接口，本项目不对其合法性、准确性负责。
2. **第三方音源**：音源脚本均为第三方提供，与本项目无关。请自行判断其安全性与合法性，因第三方脚本产生的任何问题由使用者自行承担。
3. **版权数据**：使用过程中可能产生受版权保护的数据，本项目不拥有其所有权，请在 24 小时内删除。
4. **非商业**：本项目免费、无广告，仅供个人学习交流，不接受任何商业合作，禁止用于商业用途。
5. **合法使用**：禁止在违反当地法律法规的情况下使用本项目，由此产生的一切后果由使用者承担。
6. **尊重版权**：音乐创作不易，请支持正版。如有权利人认为本项目侵犯其权益，请通过 Issues 联系，我们会及时处理。

源码为私有仓库，本仓库仅用于发布安装包与更新订阅源。

<details>
<summary>开发者打包说明</summary>

### iOS（手动 IPA，免费账号）
1. 运行目标选真机，**Product → Archive**
2. Organizer 右键归档 → **Show in Finder** → 右键 → **Show Package Contents**
3. 进 **Products → Applications**，取出 **CamelliaMusic.app**
4. 新建文件夹 **Payload**，把 .app 放进去
5. 压缩 Payload，改名为 `CamelliaMusic-v<版本>.ipa`

不要点 Distribute App（免费账号用不了）。dSYMs 和 Info.plist 不用动。

### Mac
1. 运行目标选 **My Mac (Mac Catalyst)**
2. **Product → Archive**，同上取出 **CamelliaMusic.app**
3. 右键 .app → **Compress** 成 zip

免费账号签名的 .app，别人第一次打开要右键 →「打开」。

</details>

<div align="center"><sub>© 2026 Camellia</sub></div>
