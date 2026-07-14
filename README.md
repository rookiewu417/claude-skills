# claude-skills

存放个人 [Claude Code](https://docs.claude.com/en/docs/claude-code) skills 的仓库。

本仓库位于 `~/.claude/skills`,目录下可能有多个本地 skill,但**仅追踪 `grok-cli`**(其余通过 `.gitignore` 白名单排除)。

## Skills

### grok-cli

在 shell 中以 headless 模式调用 xAI 的 `grok` agent(`~/.grok/bin/grok`)。默认走「编排/实现」分工:Claude 负责规划、拆解、写 spec 与复核,grok 负责具体实现(改文件、跑命令)——借 grok 的速度加速流程、节省 Claude 的 token。

- [`grok-cli/SKILL.md`](grok-cli/SKILL.md) — skill 主文件
- [`grok-cli/reference.md`](grok-cli/reference.md) — 参数、结构化输出、会话恢复等参考

## 新增追踪其他 skill

编辑 [`.gitignore`](.gitignore),在白名单里加一行,例如:

```gitignore
!some-other-skill/
```
