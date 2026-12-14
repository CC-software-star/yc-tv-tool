# YC TV工具

> 手机连上电视，把开屏广告和预装应用收拾干净，装个自己顺手的桌面和 App。不 root、不卸载、随时还原。

![主视觉](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.1.0-01-main.png)

## 这是什么

一台国产电视开机先看 30 秒广告、桌面堆满用不上的应用，这是常态。YC TV工具 干的事很直接：手机和电视连同一个 Wi-Fi，用电视自带的无线调试（ADB 5555）连上去，然后

- 把开屏广告、预装应用**禁用**掉（`pm disable-user`，不删包）
- 装一个更干净的桌面，并设成电视的主屏
- 把手机里或云端库里的 APK 直接**装到电视**
- 想回头时，一键**恢复**原状

不用 root，不用拆机，不用 U 盘，也不卸载任何系统应用——所有改动都可逆。

## 六个功能，一屏点完

![功能总览](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.1.0-02-features.png)

从 2.1.0 起，点任意功能都是**从底部弹出一块小窗口**，不再整页跳走，关掉就回到首页；运行日志只留在首页那张卡里，一眼能看到每一步在干什么。

**扫描连接**：地址可以留空，直接点「连接」——先扫局域网，再从 5555 试到 5560，通了就握手上。电视第一次会弹「允许 USB 调试吗？」，点允许并勾「一律允许」，以后不再问。

**自动接回**：连过的那台会被记住。重开 App 或从后台切回来，它自己接回上次那台；电视待机把连接掐了也一样。握手失败**一次**就交回手动——日志写「自动接回没成，点一下「连接」手动来」，不会在那儿反复重试。

![自动接回](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.1.0-05-reconnect.png)

**清理预装**：按机型列出这台电视上真实存在的项，勾哪个禁哪个；匹配不到机型就按包名语义判断（广告、统计、商店推荐各自特征很稳），任何品牌的 Android TV 都能扫。

![清理预装](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.1.0-03-clean.png)

**装 TV 桌面**：内置三套桌面，也能装 Aerial / HaloTV 并设为主屏；「桌面管理」随时看当前桌面和守护状态。

**装软件到电视**：本地选手机里的 `.apk` 直接推给电视装；云端应用库从公开仓库拉最新版，进页面就自动列出每个应用的最新版本和大小，点「安装」直接下载装机。

![装软件](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.1.0-04-install.png)

**恢复还原**：动手前先备份，列表里点一下就能恢复；原桌面被停用了也能从「恢复应用」里拉回来。

**通道体检**：查调试通道、安装通道、备份目录是否都通，出问题会告诉你先查哪一步。

**授权诊断**：电视老是要授权的时候点它——把电视里存着的调试授权名单读出来，和本机指纹逐个比对，直接给结论：是当时没勾「一律允许使用这台计算机进行调试」，还是这台电视的固件压根不认这份名单。结论连同本机指纹一起写进运行日志。

## 界面

一屏到底，没有二级菜单：上面是运行日志（右上角那颗「● 正式版 | V x.y.z」就是检查更新入口），中间是连接卡，下面是六个功能磁贴 + 一条「APK（软件）安装至电视」。

![首页](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.2.4-home.png)

## 五套皮肤，点了就换

说明页顶部一排色块，点一下立刻生效，下次打开还是这套。

![皮肤选择面板](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.2.4-skins-panel.jpg)

- **黑白一点红**（默认）：白底黑字，只有关键状态是一点红，最正式的一套。
- **莫兰迪灰调**：低饱和灰绿，光线下不刺眼。
- **极简黑白**：纯黑白，没有第二个颜色。
- **黑白反色**：黑底白字，晚上看不晃眼。
- **莫兰迪燕麦**：暖米色，像纸。

![黑白一点红](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.2.4-skin-red.jpg)

![莫兰迪灰调](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.2.4-skin-morandi.jpg)

![极简黑白](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.2.4-skin-mono.jpg)

![黑白反色](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.2.4-skin-dark.jpg)

![莫兰迪燕麦](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.2.4-skin-oat.jpg)

## 它不会做什么

- 不 root，不刷机，不解锁
- 不卸载系统应用，只禁用
- 不碰电视里的账号、密码、观影记录
- 不联网上传任何设备信息，局域网内点对点通信

![三条安全底线](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.1.0-06-safety.png)

## 下载

- 国内直链（推荐）：[`YC-TV-2.2.4.apk.zip`](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/YC-TV-2.2.4.apk.zip)，下载后把后缀改回 `.apk` 即可安装（腾讯云 COS 默认域名不允许直接对外分发 apk，所以套了层 `.zip` 后缀，内容就是 apk）
- GitHub：[`YC-TV-2.2.4.apk`](releases/latest/download/YC-TV-2.2.4.apk) ｜ [发布页](https://github.com/CC-software-star/yc-tv-tool/releases)
- 更新清单：`update.json`，与安装包同目录；App 内置了地址，点日志卡右上角的版本胶囊即可检查更新
- 宣传片：[2.2.4-intro.mp4](https://cc-tvtool-1309343622.cos.ap-guangzhou.myqcloud.com/yctv/promo/2.2.4-intro.mp4)（1080×1920，38 秒）



检查更新不弹窗，全过程写在运行日志里：先试 COS 主源，不通会自动换 GitHub 兜底，每换一次都留一行记录。

## 变更记录

**2.2.4**（versionCode 66）

- 五套皮肤：黑白一点红（默认）、莫兰迪灰调、极简黑白、黑白反色、莫兰迪燕麦，说明页顶部色块切换，即时生效并记住选择。
- 连接卡新增「授权诊断」：读电视里的 `adb_keys` 与本机指纹比对，直接给结论。
- 修掉连上电视后首页偶发整页空白（只剩标题和「已连接」）。
- 连接失败的排查提示不再弹窗，四步检查写进运行日志。

**2.1.0**（versionCode 61）

- 所有功能改成从底部弹出的小窗口，不再整页跳转；运行日志只留在首页。
- 本地装包恢复成系统文件选择器挑单个 apk。
- 云端应用库进页面自动列出最新版本号和大小（抖音 TV 版 v0.3.15 · 13.0 MB，HGTV 1.4.1.9 · 3.8 MB）。
- 应用名统一为 YC TV工具；修好右上角状态胶囊被长标题挤成「未…」。

**1.9.6**：记住连过的电视，切回前台自动接回；ADB 密钥存在私有目录，授权一次不再弹窗。

**1.9.3**：检查更新改双源（COS 主源 + GitHub 兜底），全程只写日志。

## 关于版本

1.8.x 及更早的包名是 `com.cleantv.app`，与现在的 `com.yctv` 不是同一个应用，不能覆盖升级。装新版后旧版可以自己卸掉，但卸载会一并清空旧版里的备份记录。