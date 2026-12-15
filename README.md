# Force Duo 简体中文版

[English](README.en.md)

Force Duo 是一款面向 iPhone Duo 的适配工具，可让原本使用较旧 SDK 的应用以最新的 iOS 27 SDK 运行，从而在 iPhone Duo 上呈现新的界面；未适配或普通环境下通常会回退到 iPad UI。

本仓库基于原作者 [34306/ForceDuoApp](https://github.com/34306/ForceDuoApp) 的 2.1 版本制作，提供简体中文本地化与可直接侧载的未签名 IPA。原项目版权与 GPL-3.0 许可保持不变。

> [!NOTE]
> 如果遇到 `E01a` 错误，请确认签名描述文件中的 Bundle ID 与应用完全一致（Siri 相关机制需要），并确保签名配置包含 App Groups；也可以使用 Sideloadly、AltStore 或 SideStore 签名。

## 下载与安装

- 发布页面：[Releases · v2.1-zh-Hans](https://github.com/Q8918297/ForceDuoApp/releases/tag/v2.1-zh-Hans)
- 仓库内安装包：[releases/ForceDuo-2.1-zh-Hans-unsigned.ipa](releases/ForceDuo-2.1-zh-Hans-unsigned.ipa)
- 文件名：`ForceDuo-2.1-zh-Hans-unsigned.ipa`（未签名，arm64）
- Bundle ID：`com.34306.forceDuo`
- 版本：`2.1 (3)`
- 当前构建的 `MinimumOSVersion`：iOS 26.2（原工程部署目标为 iOS 27.0；应用内的沙盒逃逸方案覆盖 iOS 15.0 – 27.3 的不同版本）
- SHA-256：`45f35766614a03c5e240c35ebd095ec127db25bdaab4165f40697407ba94aa9c`

安装步骤：

1. 下载 `ForceDuo-2.1-zh-Hans-unsigned.ipa`（可从仓库内 `releases/` 目录或 Releases 页面下载）。
2. 使用 Sideloadly、AltStore、SideStore 或其他签名工具安装。
3. 签名时确保配置包含 App Groups。如果签名工具自动改写了 App Group ID，Force Duo 会从当前签名的 entitlement 中读取实际 ID，无需手动修改源码。
4. 安装完成后打开 Force Duo，按界面提示选择需要适配的应用并应用更改。

> [!IMPORTANT]
> 本仓库提供的 IPA 未签名，不能直接安装到普通设备，需要使用自己的证书签名。

### 关于 iCloud 云盘

2.1 版本不要求开启 iCloud 云盘（iCloud Drive）。hotd0g 会优先从 iCloud 云盘条目构造请求；如果设备没有 iCloud 云盘，或 `siriactionsd` 拒绝请求，Force Duo 会自动改用应用自身 Documents 目录中的隐藏文件。

## 汉化说明

- 新增 100 条简体中文本地化，覆盖主界面、筛选与状态、确认弹窗、错误提示、Respring 页面和致谢文案。
- `Legacy SDK` 在中文界面显示为“未适配”。
- Respring 页面硬编码提示与按钮已接入本地化。
- 修正备份路径提示为实际目录 `Application Support/State/Backups`。
- 保留英文与越南文资源，并补齐英文表中遗漏的本地化键。

## 功能与原理

Force Duo 通过修改 LaunchServices 缓存中应用记录的 SDK 版本，让系统按较新的 SDK 加载应用界面。修改前会自动保存备份，写入后会校验结果。

- **hotd0g**：通过 `siriactionsd` 与 `PhotosFileProvider` 实现沙盒逃逸，适用于 iOS 15.0 – 27.3 RC。
- **worse_query**：在 iOS 26 – 27.3 beta 1 上通过 App Group 与 `containermanagerd` 获取沙盒扩展；iOS 27.3 beta 2 起已修复，保留作为旧版本的兼容回退。
- **NeoSpring**：通过 WebKit 页面重启 SpringBoard（respring），使应用重新加载新的界面。

### 版本说明

- **2.1**：无需开启 iCloud 云盘即可使用。
- **2.0**：加入 hotd0g，因此支持 iOS 27.3 beta 2 及后续版本，直到 27.3 RC 和 27.3 正式版；worse_query 继续作为旧版本的回退方案。

## 背景

原作者之前发现的一个私有漏洞最终还是在外界曝光了。他在 2026 年 7 月 24 日发现该问题，并于 2026 年 7 月 30 日报告给 Apple。随后 `worse_query` 与 `hotd0g` 的相关细节也陆续公开，原作者认为到了公开实现方式的时候；后来看到有人将其做成自动修改的应用，于是发布了 Force Duo。

- [原始发布帖](https://www.reddit.com/r/sideloaded/comments/1xvhqh4/release_experimental_duo_sdk_remove_the_black/)
- [作者在《原神》上使用 worse_query 的演示](https://x.com/Little_34306/status/2118348221147992214?a=jNEfqdbm-pyJBUv4170)

演示：App Store 应用已支持 iPhone Duo 界面。

![演示](IMG_1038.PNG)

## 从源码构建

需要 Xcode 以及可用的 iOS SDK。

- 工程文件：`ForceDuoApp/ForceDuo.xcodeproj`
- 工程配置：`ForceDuoApp/project.yml`（可用 XcodeGen 重新生成工程）
- 原工程部署目标：iOS 27.0
- 当前 Release IPA 使用 Xcode 26.3 / iOS 26.2 SDK 构建，因此包内 `MinimumOSVersion` 为 26.2

模拟器构建示例（本机仅有 iOS 26.2 SDK 时）：

```bash
xcodebuild \
  -project ForceDuoApp/ForceDuo.xcodeproj \
  -scheme ForceDuo \
  -configuration Debug \
  -sdk iphonesimulator \
  -destination 'generic/platform=iOS Simulator' \
  -derivedDataPath /tmp/ForceDuoDerivedData \
  CODE_SIGNING_ALLOWED=NO \
  IPHONEOS_DEPLOYMENT_TARGET=26.2 \
  build
```

未签名真机 IPA 构建示例：

```bash
xcodebuild \
  -project ForceDuoApp/ForceDuo.xcodeproj \
  -scheme ForceDuo \
  -configuration Release \
  -sdk iphoneos \
  -destination 'generic/platform=iOS' \
  -derivedDataPath /tmp/ForceDuoDeviceDD \
  CODE_SIGNING_ALLOWED=NO \
  CODE_SIGNING_REQUIRED=NO \
  CODE_SIGN_IDENTITY='' \
  IPHONEOS_DEPLOYMENT_TARGET=26.2 \
  build
```

然后取 `Release-iphoneos/ForceDuo.app`，放入 `Payload/ForceDuo.app` 后压缩为 `.ipa`。

## 致谢

- **hotd0g**：Simon Münch（lostfnm），GPL-3.0，通过 `siriactionsd` 与 `PhotosFileProvider` 实现沙盒逃逸（iOS 15.0 – 27.3 RC）
- **[worse_query](https://github.com/forcequitOS/worse_query)**：Taj C（forcequit），GPL-3.0
- **NeoSpring / GestaltX / Ketamine**：WebKit respring 技术来自 neonmodder123、skadz108 与 rooootdev；页面来自 GestaltX / Ketamine（GPL-3.0）
- 原 Reddit 发布帖作者
- **34306**：ForceDuoApp 原作者
- **Q8918297**：简体中文汉化与发布

## 许可证

Force Duo 包含的 hotd0g 与 worse_query 均采用 GPL-3.0，因此整个应用以 GPL-3.0 发布。完整条款见 [LICENSE](LICENSE)。
