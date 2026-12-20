Claude Code / Codex API 配置管理工具 内置ai终端，双指缩放页面，claude和codex然后执行一次“claude”和“codex”命令初始化文件，更新面板显示🤔。
**插件形态**：注入式插件，无独立设置面板

**实现方式**：通过 Substrate 注入目标进程，修改系统界面与行为，无需额外配置

---

**功能一览**

- **功能说明**：\\\\n[进程已退出]\\\\n；模型抓取地址: {Base URL}/v1/models；修改后点“保存”写入文件，Claude Code 下次启动生效；编辑 auth.json；编辑 config.toml；自动读取 auth.json 的 API Key 和 config.toml 的 base_url 进行抓取；auth.json 存储 API Key，config.toml 存储模型和连接配置；将删除 credentials 和 .credentials.json
- **可调项**：AI 配置、输入命令，回车发送、终端会话、Claude 配置、%@ 已更新、配置文件、Codex 配置、用户 Skills、清除所有凭据、确认清除、当前服务商、需要先初始化配置、服务商
