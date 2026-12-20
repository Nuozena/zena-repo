Per-SIM 5G NR / 4G LTE band restriction with automatic safety rollback, and a live serving-band Control Center tile。
**插件形态**：控制中心模块 + 设置面板开关

**使用方式**：安装后进入「设置」→ 插件设置 → 对应插件名中调整各项参数

---

**功能一览**

- NR Manager
- **NR Band Management**：Enable NR band management、Transition state
- **NR Band Selection**：Bands to keep enabled
- **Current State**：Requested policy、Applied policy、Current serving network、Data line、Refresh serving status
- **Recovery & Maintenance**：Recovery state、Required action、Restore saved configuration

---

**补充说明**

- When enabled, NR allows only the selected bands. LTE bands remain unchanged and can be used when 5G is unavailable.
- Choose which of the NR bands your system already allows should remain enabled. The selection is applied by the switch above; changing it requires turning the switch off first.
- Requested policy, verified applied policy, and the actual serving network are shown independently.
- Developed and maintained by the NR Manager project.
