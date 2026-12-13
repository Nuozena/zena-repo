### 3.7.6

- 依赖索引更新：AltList 改包名后，Depends 指向 com.novenazha.altlist
- 搬运自蚂蚁源 Shadow（作者 jjolano），改包名为 com.novenazha.shadow
- 屏蔽越狱检测，防止软件检测越狱环境（效果因 App 而异）
- 已声明与原包 com.cydia.love.shadow-rootless 及 shadow.beta 冲突，安装时自动顶替旧包
- 所需的 jjolano 框架依赖已全部搬运改名进本源（HookKit/Modulous/RootBridge/Substrate/fishhook/libSandy），依赖索引已指向本源包，装 Shadow 会自动拉齐依赖
- 功能文件与原包完全一致，未做任何改动
