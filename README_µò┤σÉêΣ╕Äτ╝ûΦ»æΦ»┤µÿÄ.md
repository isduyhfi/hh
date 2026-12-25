# V8.1 整合与编译说明

本包包含 XcodeGen `project.yml`，Codemagic 会先运行 XcodeGen 生成 `YoujinMahjongAI.xcodeproj`，再构建主 App 和 ReplayKit Broadcast Upload Extension。详见 `README_先看这里.md`。

- 无签名模拟器验证：`ios-simulator-validation`
- 签名 iPhone IPA：`ios-development-ipa`

IPA 工作流必须使用你自己的 Bundle ID、App Group、Apple Development 证书及主 App / Broadcast Extension 两份 provisioning profile。示例标识不能直接签名。

源码包不是 IPA。训练好的识牌模型、完整游金特殊规则和真机验证仍未完成。
