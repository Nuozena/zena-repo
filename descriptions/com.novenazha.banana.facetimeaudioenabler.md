在ios 15-18 上启用 FaceTime Audio, 并按系统版本采用对应的安全流程。Enables FaceTime Audio with a scoped runtime override on iOS 15-17 and a guarded MobileGestalt workflow on iOS 18+。
**插件形态**：设置面板开关

**作用范围**：电话、等 2 个应用/进程

**使用方式**：安装后进入「设置」→ 插件设置 → 对应插件名中调整各项参数

---

**功能一览**

- **功能说明**：FaceTime Audio启用器；设置已保存，并已重新加载 FaceTime 相关进程；MobileGestalt 目标文件不安全，禁止修改；仅当当前文件和原始备份都通过完整校验时，程序才会恢复这两个值。完成后必须完整重启设备；程序会先备份原始 MobileGestalt 文件，并且只修改两个已动态定位和校验的布尔值。完成后必须完整重启设备；部分恢复已校验；冲突字段保持原值，不代表功能已完全关闭。请查看状态并在完整重启后验证；MobileGestalt 文件在备份后发生变化；持久 MobileGestalt
- **可调项**：实现方式、初始值来源、旧备份、另一项修改正在进行、恢复存在冲突、已恢复初始值、刷新状态、接管时当前值、原始值 / 未启用、忽略冲突项恢复、修改校验通过、首次操作时建立、其他值、兼容性探测
