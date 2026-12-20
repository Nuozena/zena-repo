将控制中心低电量模块图标替换为状态栏电池胶囊图标（适合非全面屏或隐藏了控制中心状态栏、且未开启顶部电量百分比时，方便查看实时电量）。基于 futur3sn0w 开源项目修改，去除设置项 Replaces Low Power Mode toggle icon with statusbar battery pill icon for easier battery viewing in Control Center。
**插件形态**：注入式插件，无独立设置面板

**作用范围**：桌面 SpringBoard、等 1 个应用/进程

**实现方式**：通过 Substrate 注入目标进程，修改系统界面与行为，无需额外配置
