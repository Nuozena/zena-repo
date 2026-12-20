Neutralizes CALayer disableUpdateMask in the render server 是一个iOS调整，它降低了普通应用程序检测或干扰屏幕截图、屏幕录制和隐藏图层标志的能力。
**插件形态**：设置面板开关

**作用范围**：桌面 SpringBoard、等 1 个应用/进程

**使用方式**：安装后进入「设置」→ 插件设置 → 对应插件名中调整各项参数

---

**功能一览**

- Enable Unseen
- Reveal Hidden Content
- Protect System UI
- Hide Screenshot Events
- Hide Recording State
- Restart Rendering Services

---

**补充说明**

- When disabled, Unseen will not handle hidden content, screenshot notices, or screen recording state. Restart rendering services after changing these settings.
- When enabled, screenshots and recordings avoid showing system interface elements that should remain hidden.
- When enabled, apps can usually no longer learn when you take a screenshot through the system screenshot notification.
- When enabled, apps can usually no longer learn that the screen is being recorded or mirrored through the system capture-state notification.
- Restart backboardd and SpringBoard to reload rendering-related settings immediately.
