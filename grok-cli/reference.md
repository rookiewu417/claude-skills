# Grok CLI 完整参考

> 基于实测:`grok 0.2.93`,登录方式 `grok.com`,当前可用模型 `grok-4.5`(默认)。
> grok 复用 `~/.claude/` 配置目录(读取同一份 `CLAUDE.md`、`settings.json`、`skills/`)。

---

## 1. 顶层调用形态

```
grok [OPTIONS] [PROMPT] [COMMAND]
```

| 形态 | 说明 | 本环境可用? |
|------|------|------------|
| `grok "..."` | 交互式 TUI,以初始 prompt 启动 | ❌ 需要真终端,Claude 会话内不可用 |
| `grok -p "..."` / `grok --single "..."` | **单轮 headless**,打印回答到 stdout 后退出 | ✅ 首选 |
| `grok --prompt-file <PATH>` | 从文件读单轮 prompt | ✅ |
| `grok --prompt-json <JSON>` | 单轮 prompt,content blocks 形式 | ✅ |
| `grok <COMMAND>` | 子命令(见第 8 节) | ✅ |

---

## 2. 模型与推理

| 选项 | 说明 |
|------|------|
| `-m, --model <MODEL>` | 模型 ID(如 `grok-4.5`)。`grok models` 查可用列表 |
| `--reasoning-effort <EFFORT>`(别名 `--effort`) | 推理强度(low/medium/high 等) |
| `--max-turns <N>` | 最大 agent 轮数 |
| `--best-of-n <N>` | 并行跑 N 次取最优(仅 headless) |
| `--check` | 追加自我验证循环(仅 headless) |

---

## 3. 输出格式

| 选项 | 说明 |
|------|------|
| `--output-format plain` | 默认,纯文本回答 |
| `--output-format json` | 单个 JSON 对象 |
| `--output-format streaming-json` | 流式 JSON(逐事件) |
| `--json-schema '<SCHEMA>'` | 约束模型输出匹配该 JSON Schema;**隐含 `--output-format json`**,并额外返回 `structuredOutput` 字段 |

**JSON 输出结构(实测):**
```json
{
  "text": "回答正文",
  "stopReason": "EndTurn",
  "sessionId": "019f52b1-0201-7792-bf31-0b5d816ec941",
  "requestId": "5f2c4620-...",
  "thought": "模型的推理过程",
  "structuredOutput": { }   // 仅在使用 --json-schema 时出现,是已解析的对象
}
```

脚本取值:
```bash
grok --output-format json -p "..." | jq -r .text          # 取回答
grok --json-schema '{...}' -p "..."   | jq .structuredOutput  # 取结构化结果
grok --output-format json -p "..." | jq -r .sessionId     # 取会话 ID 供续接
```

---

## 4. 会话 / 多轮

| 选项 | 说明 |
|------|------|
| `-c, --continue` | 续接**当前工作目录**最近一次会话 |
| `-r, --resume [<SESSION_ID>]` | 按 ID 续接(省略则最近一次) |
| `-s, --session-id <UUID>` | 为**新**会话指定 UUID(必须是合法且未使用的 UUID);与 `--resume`/`--continue` 同用时需配合 `--fork-session` |
| `--fork-session` | resume 时创建新 session ID 而非复用原 ID |
| `--restore-code` | resume 时 checkout 原会话的 commit |

会话记忆已实测有效:`--resume <id>` 能准确回忆此前对话内容。

---

## 5. 工具 / 权限 / 沙箱

grok headless **可以调用工具**(读写文件、执行命令、web 搜索、MCP)。纯问答(无工具)时 `grok -p` 会直接返回;一旦涉及工具,默认权限模式会要求审批,无人值守时需显式放开。

| 选项 | 说明 |
|------|------|
| `--permission-mode <MODE>` | `default` / `acceptEdits` / `auto` / `dontAsk` / `bypassPermissions` / `plan` |
| `--always-approve` | 自动批准所有工具执行 |
| `--allow <RULE>` | 权限允许规则(对应 Claude Code `--allowedTools`) |
| `--deny <RULE>` | 权限拒绝规则(对应 `--disallowedTools`) |
| `--tools <TOOLS>` | 只允许这些内置工具(逗号分隔) |
| `--disallowed-tools <TOOLS>` | 移除这些内置工具(逗号分隔) |
| `--disable-web-search` | 禁用 web 搜索与 web fetch |
| `--sandbox <PROFILE>`(env `GROK_SANDBOX`) | 文件系统/网络访问沙箱 profile |
| `--no-subagents` | 禁止派生 subagent |
| `--no-plan` | 关闭 plan 模式 |
| `--no-memory` / `--experimental-memory` | 关闭/开启跨会话记忆 |

> ⚠️ `--always-approve` 与 `bypassPermissions` 会让 grok **无确认地修改文件、执行命令**。仅在受控目录使用,且先与用户确认。

---

## 6. 系统提示 / 行为

| 选项 | 说明 |
|------|------|
| `--rules <RULES>` | 追加规则到系统提示 |
| `--system-prompt-override <PROMPT>` | 覆盖 agent 系统提示(对应 Claude Code `--system-prompt`) |
| `--verbatim` | 原样发送 prompt(不做包装) |
| `--agent <NAME>` | agent 名称或定义文件路径 |
| `--agents <JSON>` | 内联 subagent 定义(JSON) |

---

## 7. 运行环境 / worktree

| 选项 | 说明 |
|------|------|
| `--cwd <CWD>` | 指定工作目录 |
| `-w, --worktree [<NAME>]` | 在新 git worktree 中启动会话 |
| `--worktree-ref <REF>`(别名 `--ref`) | worktree 基于的分支/标签/commit |
| `--no-alt-screen` | 内联运行,不使用终端备用屏 |
| `--minimal` | scrollback-native 渲染(实验) |
| `--debug` / `--debug-file <FILE>` | 调试日志 |
| `--leader` / `--no-leader` / `--leader-socket <PATH>` | 共享 leader 进程(多客户端共用一个后端) |

---

## 8. 子命令

| 子命令 | 用途 |
|--------|------|
| `grok models` | 列出可用模型 |
| `grok agent stdio\|headless\|serve\|leader` | 无 UI 运行 agent(stdio / WebSocket relay / WS 服务 / leader) |
| `grok mcp list\|add\|remove\|doctor` | 管理 MCP 服务器配置 |
| `grok memory clear` | 清理跨会话记忆(默认 workspace) |
| `grok sessions list\|search\|delete` | 列出/搜索/删除历史会话 |
| `grok export <SESSION_ID> [OUTPUT]` | 导出会话为 Markdown(`-c` 复制到剪贴板) |
| `grok import [TARGETS...]` | 导入会话(`--list` 只列出) |
| `grok inspect [--json]` | 展示该目录发现的配置(指令/权限/skills/登录策略) |
| `grok setup` | 拉取并安装托管配置 |
| `grok update [--check\|--version X\|--alpha\|--stable]` | 检查/安装更新 |
| `grok plugin ...` | 管理插件与 marketplace |
| `grok worktree list\|show\|rm\|gc\|db` | 管理 git worktree |
| `grok trace <SESSION_ID>` | 导出/上传会话 trace 数据 |
| `grok leader list\|info\|kill\|profile` | 管理运行中的 leader 进程 |
| `grok login` / `grok logout` | 登录 / 登出 |
| `grok completions <shell>` | 生成 shell 补全脚本 |
| `grok wrap <command>` | 用本地剪贴板支持(OSC 52)包裹任意命令运行 |

---

## 9. 常用配方

```bash
# 默认分工:Claude 写 spec,grok 实现(改文件、跑命令),Claude 拿摘要后复核
#   spec 落文件避免转义;--always-approve 前先确认;JSON 拿简明摘要省 token
timeout 300 grok --cwd /path/to/repo --always-approve \
     --prompt-file ./scratch/grok-spec.txt --output-format json | jq -r .text

# 快速二次意见(纯问答,最安全)
grok -p "评审这个思路:<...>"

# 结构化抽取,拿到可解析对象
grok --json-schema '{"type":"object","properties":{"risk":{"type":"string"},"score":{"type":"number"}},"required":["risk","score"]}' \
     -p "评估这段代码的风险" | jq .structuredOutput

# 高推理强度 + 指定模型
grok -m grok-4.5 --effort high -p "推导这个算法的复杂度"

# 长 prompt 走文件,避免 shell 转义
grok --prompt-file ./scratch/prompt.txt --output-format json | jq -r .text

# 让 grok 在受控目录内改代码(有风险,先确认)
timeout 300 grok --cwd /path/to/sandbox --always-approve \
     -p "修复 foo.py 里的 off-by-one" 

# 续接上一轮
sid=$(grok --output-format json -p "起草大纲" | jq -r .sessionId)
grok --resume "$sid" -p "把第二节展开"
```

---

## 10. 故障排查

| 现象 | 处理 |
|------|------|
| `grok: command not found` | 二进制在 `~/.grok/bin/grok`,确认 PATH 或用绝对路径 |
| 提示未登录 / 401 | 让用户运行 `grok login`(交互式,建议用户在自己终端里 `! grok login`) |
| 卡住不返回 | 交互式 TUI 被误用了;确保带了 `-p`/`--single`/`--prompt-file`。用 `timeout` 兜底 |
| 涉及工具却无响应 | 默认权限模式在等审批;headless 下加 `--always-approve` 或合适的 `--permission-mode` |
| 想换模型但只有一个 | `grok models` 以账号实际可用为准;当前账号仅 `grok-4.5` |
