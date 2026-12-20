据说这是一款模仿iOS26样式的控制中心插件，安装之后注销生效，无效也不用反馈，卸载即可。
**插件形态**：设置面板开关

**使用方式**：安装后进入「设置」→ 插件设置 → 对应插件名中调整各项参数

---

**功能一览**

- 顶部按钮
- Add Button Color、Power Button Color
- Enable Liquid Glass
- Render Rate
- Capture Rate、Adaptive Capture
- Capture Quality
- Glass Tint、Backdrop Blur、Chromatic Dispersion、Specular Highlights
- **GLASS SHAPE**：Bezel Width、Glass Thickness
- Refraction Scale、Refractive Index
- Specular Intensity、Light Angle
- 模糊半径
- Enable Material Overrides
- 顶部按钮、Media Player
- **Liquid Glass Add-On**：Liquid Glass、Material Settings
- Enable Tinted Slider Glyphs
- **Brightness Slider**：图标颜色
- **Volume Slider**：图标颜色

---

**补充说明**

- Render Rate controls how often the glass shader draws. Higher = smoother but more GPU usage.
- Capture Rate controls how often the wallpaper behind modules is re-captured. This is the main CPU cost — lower values reduce scroll stutter. Each capture takes ~30ms on A-series chips.
- Capture Quality sets the resolution of the backdrop texture. 15% = fastest/blurriest, 35% = balanced (default), 100% = pixel-perfect but heavy on CPU/GPU.
- Glass Tint (0–80%): darkens the backdrop behind modules for better readability. 0 = fully clear, 15% = subtle tint, 50%+ = very dark. Default 15%. Disabling other effects reduces GPU workload.
- Bezel Width (2–40): thickness of the refractive edge ring. Default 14. Glass Thickness (10–200): depth of the virtual lens. Higher values increase refraction distortion. Default 80.
- Blur Radius (0.5–20): Gaussian sigma applied to the captured backdrop. 0.5 = nearly clear, 4 = frosted, 20 = heavily blurred. Default 4. Higher values slightly increase GPU load.
- Controls the material for auxiliary elements such as expanded module overlays and secondary panels. Blur Radius adjusts the background blur intensity behind these elements.
- Set to -1 to use default values.
