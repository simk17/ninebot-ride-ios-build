# Ninebot Ride iOS — encrypted build repository

这是一个**仅用于公开 GitHub Actions 构建**的仓库。Swift 源码不在 Git 历史中，存放在 `encrypted/source.7z` 中，并使用仓库 Secret `BUILD_PASSWORD` 解密。

## 安全边界

- 仓库不包含明文 Swift 源码、真实账号凭据、行程数据或签名证书。
- Actions 只在 macOS runner 的临时工作目录解密源码，构建结束后 runner 会销毁。
- IPA 在上传 Artifact/Release 前再次使用同一密码加密。
- 密码不写入仓库、日志或 Release。请使用随机生成的高强度密码，通过私下渠道发送。
- 任何加密方案都无法保证绝对不可破解；密码泄露、GitHub 管理权限或构建链遭入侵都可能导致泄露。

## 维护者操作

1. 在仓库 Settings → Secrets and variables → Actions 新建 `BUILD_PASSWORD`，值为私下保存的强密码。
2. 推送 `v*` tag 或手动运行 `Build encrypted iOS IPA`。
3. Release 附件是 `NinebotRide-unsigned.ipa.7z`，需要密码解压。
4. 该 IPA 未使用 Apple 证书签名，解压后需用个人 Apple ID/签名工具重新签名。

请不要把密码提交到仓库，也不要把解密后的源码重新推送到公开仓库。
