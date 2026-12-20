### 15.0.0

- 自动控制 iPhone 响铃静音状态，支持命令行静音控制与设置启动停止开关，控制中心开关,灵动岛/HUD 弹窗的自定义隐藏开关，添加锁屏时振动开关，添加铃声音量跟媒体音量控制
- 系统兼容: - 支持 iOS 15.0 至 iOS 17.x 功能一 (LockEventRinger): - 锁屏时自动开启响铃，解锁时自动恢复静音；
- 内置状态校验逻辑，完美规避下拉通知中心
- 功能二 (RingerManagerControl): - 支持配合 Powercuts / RemoteCompanion / notifyutil 等控制静音状态与灵动岛 HUD 响应
- 开启静音: notifyutil -p com.ringer.control.mute - 关闭静音: notifyutil -p com.ringer.control.unmute - 状态切换: notifyutil -p com.ringer.control.toggle
