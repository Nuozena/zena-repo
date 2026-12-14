### 9.3（汉化版）

- 移植官方简体和繁体中文语言包，主界面设置、软件包、搜索、外观等约 28 处核心文案显示中文
- 保留 9.2 的无 Firestore 架构，不触发 iOS 15 后台闪退
- 说明：因基于老版本（0.5），部分新增功能文案仍为英文

### 9.2（修复 iOS 15 闪退 · 无 Firestore 版）

- 改用不含 Firebase/Firestore 的老版本构建，彻底移除启动后台崩溃的 Firestore 本地数据库
- 数据源改为直接读取官方 JSON（CoreData 本地缓存），适配 iOS 15
- 已适配 rootless（iphoneos-arm64），安装路径 /var/jb

### 0.8.1

- 基于 PostBox 官方 0.8.1 转换为 rootless（iphoneos-arm64）版本
