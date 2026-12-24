# migrate-to-orca

将 Codex 项目交接给 Orca，保留源项目，整理关键决策、开发经验和下一步工作，并检查目标端能否接手。

## 安装

复制下面这段给 Codex。

```text
请使用 $skill-installer 从 https://github.com/HANSEN749/migrate-to-orca-public/tree/main/skills/migrate-to-orca 安装 migrate-to-orca。先检查内容，有同名技能时不要覆盖。安装后核对 SKILL.md 和 agents/openai.yaml。仅安装，不迁移项目。
```

安装后重启 Codex。在需要交接的项目中打开新对话，先试用只读检查。

```text
使用 $migrate-to-orca 只读检查当前项目，列出可迁移内容、历史会话覆盖情况、缺失权限和目标主机要求。先不写入文件或连接远端。
```

## 执行交接

确认目标主机、Orca 连接和接手工具可用后，再发送下面的请求。请替换尖括号内的名称。

```text
使用 $migrate-to-orca 将当前项目交接到 <目标主机> 上的 Orca，复用 <已有 Bot>，保留源项目，整理历史决策和未完成事项，并验证 Claude Code 能否接手。
```

技能只提供操作指引。历史对话的可读范围取决于本机保存情况和授权。不要把项目、密钥、对话或交接包提交到此公开仓库。
