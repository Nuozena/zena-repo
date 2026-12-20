基于 LockScreenRestore 1.9.7 的定制版：iOS 16 锁屏恢复 iOS 15 风格，并加入中文农历 本次修改（1.9.7+lunar1）： 1. 时钟下方日期改为「12月10日 星期四」。2. 日期下方新增农历行「丙午年冬月初二」；字号与间距参照苹果官方锁屏，农历标签并入系统日期视图，随日期的字体、颜色和动画一起变化。3. 设置页与弹窗全面简体中文，并在设置页顶部写明本次修改。4. 跨零点或切换时区时自动刷新公历与农历（明天会显示星期五），无需重新锁屏。5. 保持 arm64 + arm64e 双架构；其余功能与官方 1.9.7 一致。
**插件形态**：设置面板开关

**使用方式**：安装后进入「设置」→ 插件设置 → 对应插件名中调整各项参数

---

**功能一览**

- iOS 15 Clock
- iOS 15 Focus
- 通知
- iOS 15 Music Player
- iOS 15 Unlock Animation
- iOS 15 Icon Label Shadows
- iOS 15 Live Wallpaper
- Fix Positions
- 注销桌面
- Reset to Defaults

---

**补充说明**

- Padlock, time and date with iOS 15 sizes and positions, plain white instead of tinted, no depth effect.
- Clock size relative to the calculated iOS 15 size (1.0). Adjust it if the clock looks too small or too big on your iPhone, then respring.
- Focus shown as a pill under the date instead of at the bottom of the screen.
- Notifications listed right under the clock instead of anchored at the bottom, with iOS 15 card shape and spacing.
- Music player with the iOS 15 layout: large artwork, AirPlay next to the title, time under the progress bar and a volume slider.
- The iOS 15 unlock animation: the home screen wallpaper follows your swipe with a little parallax, and the lock screen only blurs when lock and home screen have different wallpapers.
- The lighter iOS 15 shadow under the app names on the home screen. iOS 16 draws it much darker.
- Sizes and positions are calculated for your screen every time SpringBoard starts. Fix Positions shows what was detected and recalculates.
