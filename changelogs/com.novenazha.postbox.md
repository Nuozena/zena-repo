### 9.2（修复 iOS 15 闪退 · 无 Firestore 版）

- 改用不含 Firebase/Firestore 的老版本构建，彻底移除启动后台崩溃的 Firestore 本地数据库
- 数据源改为直接读取官方 JSON（CoreData 本地缓存），适配 iOS 15
- 已适配 rootless（iphoneos-arm64），安装路径 /var/jb
- 保留 PostBox 资讯 / 插件浏览 / 软件源管理等核心功能与简繁中文支持

### 9.1

- 改用 iOS 14.4 SDK 兼容版，尝试修复 iOS 15 闪退（Firestore 仍会导致后台崩溃）

### 0.8.1

- 基于 PostBox 官方 0.8.1 转换为 rootless（iphoneos-arm64）版本
