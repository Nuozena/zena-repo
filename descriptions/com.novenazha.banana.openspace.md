在 ios 17.0-17.3.1 上实现主屏幕自由布局与小组件尺寸切换。Bring free Home Screen placement and native widget resizing to iOS 17 while preserving the system layout。
**插件形态**：设置面板开关

**作用范围**：桌面 SpringBoard

**使用方式**：安装后进入「设置」→ 插件设置 → 对应插件名中调整各项参数

---

**功能一览**

- Widget Resizing
- **Private Layout**：Save Current Layout、Create Backup from System

---

**补充说明**

- When enabled, SpringBoard uses the OpenSpace private layout and lets icons remain in any Home Screen grid slot. Disable it and Respring to return to the original system layout.
- Show supported Small, Medium, and Large controls in the widget shortcut menu. Requires the master switch and a Respring.
- Only IconState_OpenSpace.plist and DesiredIconState_OpenSpace.plist are used. System icon-state files are never written or removed.
