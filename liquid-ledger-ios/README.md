# 液态记账 · iOS 原生安装包工程（Capacitor + GitHub Actions）

这是一个已经配置好的 **iOS 原生外壳工程包**，里面自带你定制好的 `www/index.html`（100 款节日与节气主题、每日自动换色、节日详情实时倒计时、液态玻璃底部水珠拖动菜单栏、重排明细页、长按修改快捷模板、大白话备份与数据查看）。

## 三步装进苹果手机桌面（不需要 Mac）

### 第 1 步：上传到 GitHub
1. 登录 [GitHub](https://github.com/) 并新建一个仓库（公开或私有都可以，例如 `liquid-ledger-ios`）。
2. 把本压缩包解压后的**全部文件和隐藏文件夹**（务必包含 `.github/workflows/build-ios-ipa.yml`）上传并推送到仓库的 `main` 分支。

### 第 2 步：自动编译下载 `.ipa`
1. 打开你的 GitHub 仓库，点击顶部的 **Actions** 标签页。
2. 看到 `Build iOS IPA (Unsigned)` 正在运行（也可以手动点进去点 **Run workflow**）。
3. 大约等 3～5 分钟变成绿色对勾后，点进去在底部 **Artifacts** 里下载 **`LiquidLedger-iOS-IPA`**，解压得到 **`LiquidLedger.ipa`**。

### 第 3 步：用 Windows 11 装进 iPhone
1. 在 Windows 11 上安装 **Sideloadly** 以及**苹果官网独立版 iTunes 和 iCloud**（不要用微软商店版）。
2. 用可传输数据的连接线连上 iPhone。
3. 打开 Sideloadly，把 `LiquidLedger.ipa` 拖进去，填入你的普通 **Apple ID** 并点 Start 开始签名安装。
4. 装完后在 iPhone 打开：
   - **设置 → 通用 → VPN 与设备管理** → 信任你的 Apple ID 证书
   - **设置 → 隐私与安全性** → 开启 **开发者模式**（iOS 16 及以上）

> **重要提醒**：使用免费个人 Apple ID 侧载安装的应用，苹果规定每 **7 天**需连一次电脑重新点击安装续期（账单数据不会丢）。如果想长期免续签，需使用苹果开发者账号（约 688 元/年）。

## 目录说明
- `www/index.html`：液态玻璃记账本完整页面源码
- `package.json` / `capacitor.config.json`：Capacitor 原生 iOS 外壳配置
- `.github/workflows/build-ios-ipa.yml`：免费云端 macOS 编译打包 `.ipa` 的脚本（已自动开启 iPhone「文件」App 共享支持）
