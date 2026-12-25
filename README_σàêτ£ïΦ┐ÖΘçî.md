# 游金麻将 AI V8.1 工程整合包

这是一个可提交到 GitHub / Codemagic 的 **XcodeGen 原生 iOS 工程源码包**。与早期版本不同，本包新增 `project.yml`，Codemagic 会在云端生成 `.xcodeproj`，不再要求你先在网页上手动创建空 Xcode 工程。

## 包含什么

- SwiftUI 主 App 与 iOS 17 起的构建设置
- ReplayKit Broadcast Upload Extension Target 与系统广播扩展 Info 配置
- App Group 两端共享配置与最新画面 JPEG / 元数据传递
- 34 类麻将牌数据、赖子通配的标准四面子一雀头胡牌检查
- 13 张结构听口检查、14 张逐张弃牌后的结构听口比较
- 手动录牌与赖子设置界面，低置信度/缺模型时不假装自动识别
- V6/V7/V8 分析与验证模块、单元测试
- Codemagic 两条工作流：模拟器验证；配置苹果签名后生成开发版 IPA

## 最重要的限制

**这个 ZIP 仍然不是已经签名的 IPA。** 当前没有真实麻将截图标注训练集，因此没有已训练的 `MahjongTileClassifier.mlmodel`。屏幕广播与画面接收代码已加入工程，但自动定位每一张牌、针对游金 App 训练识别模型、完整游金地方规则/番型/计分，以及真机兼容测试仍未完成。

13/14 张结构计算仅检查标准四面子一雀头，并把所选赖子当作万能牌；不处理七对、地方特殊牌型、花牌、杠补限制、场上剩余张数、对手危险度或真实番型计分。它不等同于完整游金策略 AI。

## 第一步：手机上最简单的上传方法

本包配套的“一键上传包”内含两个文件：`codemagic.yaml` 和 `YoujinMahjongAI_ProjectSource.zip`。把这两个文件上传到 GitHub 仓库根目录即可；Codemagic 工作流会自动解压源码 ZIP，再生成 Xcode 工程。不要只上传外层 ZIP。

仓库：`https://github.com/isduyhfi/YoujinMahjongAI_V8_Ultimate_Engineering`

如果你使用的是全量源码 ZIP 而不是两文件上传包，则需要先解压，并将解压出的全部文件和文件夹上传到仓库根目录。

上传后提交 **Commit changes**，回到 Codemagic 刷新仓库并识别根目录的 `codemagic.yaml`。建议先备份旧仓库。

## 第二步：先跑不需要签名的构建

在 Codemagic 选择工作流 **Youjin Mahjong AI - Simulator Build and Tests**。它会安装 XcodeGen、生成 Xcode 工程、执行 iPhone 模拟器构建和单元测试（有可用模拟器时）。这一步不产出可安装 iPhone 的 IPA。

## 第三步：配置真正的 iPhone 安装包

需要一个有效的 Apple Developer Program 团队，并且以下标识必须与团队里的 App ID / App Group 完全一致：

- App Bundle ID：默认 `com.example.youjinmahjongai`
- Broadcast Extension Bundle ID：自动为 App ID 加 `.broadcast`
- App Group：默认 `group.com.example.youjinmahjongai`

`com.example...` 是示例值，必须换成你自己的开发者团队已注册的标识。把 Codemagic 两个工作流里的 `APP_BUNDLE_ID`、`APP_GROUP_ID` 改成自己的值；同时把 `ios-development-ipa` 里的 `ios_signing.bundle_identifier` 改成新的 App Bundle ID。

在 Apple Developer 里为 App ID 启用 App Groups，并创建与 `APP_GROUP_ID` 一致的 Group；主 App 和 Broadcast Extension 都要有同一个 App Group entitlement。然后创建匹配的 Development Provisioning Profile：主 App 一个，Extension（`<App Bundle ID>.broadcast`）一个，并确保这两个 Profile 都包含相应 App Group capability。将 Apple Development 证书和两个 Provisioning Profiles 上传到 Codemagic 的 **Code signing identities**。

最后在 Codemagic 运行工作流 **Youjin Mahjong AI - Signed iPhone IPA**。只有构建成功并且 Codemagic 的 Artifacts 中出现 `.ipa`，才算真正产出安装包。Development Profile 只能安装到已加入该 Profile 的已注册设备；先把你的 iPhone UDID 加入 Apple Developer 设备列表并重新生成 Profile。

不要把 Apple ID 密码、证书私钥、`.p8` 文件或 GitHub Token 发到聊天里。

## iPhone 上安装与首次测试

下载 Codemagic Artifacts 中的 IPA 后，使用你团队允许的安装方式安装到已注册设备。打开 App，点击系统 Broadcast Picker，选择 Youjin Broadcast Extension，并主动开始广播。若目标麻将 App 阻止录屏，或 iOS 不提供该画面，程序无法绕过限制。

目前画面帧只是显示在 App 内，自动识牌仍需后续加入训练好的模型和牌框定位算法。可先使用“手动校牌 / 赖子设置”验证规则计算。

## 本次实际验证范围

- 已在源码层面新增 XcodeGen 工程描述、targets、entitlements、Codemagic workflows。
- 在本打包环境中不能运行 Xcode / iOS Simulator，因此未声称已通过 Xcode 构建、真机广播测试或签名 IPA 验证。
