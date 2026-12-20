功能丰富的剪切板管理器，基于 Kayoko (乌龙版本) 进行修改。
**插件形态**：设置面板开关

**作用范围**：桌面 SpringBoard、系统 UI

**使用方式**：安装后进入「设置」→ 插件设置 → 对应插件名中调整各项参数

---

**功能一览**

- 剪贴板
- Always Scroll to Top
- **Gesture Recognizer**：Gesture Recognizer
- **Dangerous Zone**：Restore Tags、Clear Favorites、Clear History
- Check Data Directory、Reset Thumbnail Cache、Import from CopyLog、Import from CopyVault
- **Project Origin**：Original Source
- **OwnGoal Studio Edition**：OwnGoal Studio Source
- Enable Kayoko
- 最大数量、保存文本、保存图片
- **Content Display**：Display Lines
- **Height (Points)**：Show Kayoko
- 自动粘贴、Touch Outside to Dismiss
- Swipe to Select Words
- 播放音效、触发触感反馈
- Advanced Options、黑名单
- OwnGoal Studio Kayoko

---

**补充说明**

- Ignore clipboard events received through iOS Continuity’s Universal Clipboard, so Kayoko does not save content copied from nearby Apple devices.
- Choose where the Clear button appears. “History Only” shows it only in History, while “Always” also shows it in Favorites.
- “Simulated” mode sends the hardware Command-V shortcut to trigger paste. “Auto” mode uses “Classic” when the current app is ready, and falls back to “Simulated” when needed.
- “Classic” uses the original in-app keyboard gesture recognizer. “System” listens from SpringBoard, so one-finger swipe up can still work when app-side hooks are unavailable.
- Kayoko was originally created by Alexandra Aurora Göttlicher.
- Direct and indirect daemon assistance: uroboro and absidue. Testing: 0xilis, denial, flower and MrGcGamer.
- The “Prediction Bar” method displays custom suggestions on the “More Keyboard Keyplane” (123).
- Choose which list Kayoko opens when it is shown. “Previous” keeps the list you last used.
