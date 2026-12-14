### 9.1（兼容版，修复 iOS 15 闪退）

- 改用 iOS 14.4 SDK（Xcode 12.4）构建的兼容版本，移除会导致 iOS 15 闪退的 Swift 并发运行时
- 保留 PostBox 全部功能与简体中文 / 繁体中文支持
- 已适配 rootless（iphoneos-arm64），安装路径 /var/jb，可在多巴胺等 rootless 越狱环境使用

### 0.8.1

- 基于 PostBox 官方 0.8.1 转换为 rootless（iphoneos-arm64）版本
- 安装路径迁移至 /var/jb，适配多巴胺等 rootless 越狱环境
- 保留官方全部功能与简体中文 / 繁体中文支持
