---
name: grok-cli
description: >-
  Invoke the Grok CLI (xAI's `grok` agent, at ~/.grok/bin/grok) from the shell in
  headless mode, operating BY DEFAULT as an orchestrator/implementer split: Claude
  plans, decomposes, writes the spec and reviews; grok does the actual implementation
  (edits files, runs commands) — leveraging grok's speed to accelerate work and save
  Claude tokens. Use when the user wants to call grok, delegate a task to grok, get a
  second opinion / cross-check from grok, compare grok vs Claude, or script grok — e.g.
  "用 grok 跑一下", "让 grok 看看", "call grok", "ask grok", "grok headless", structured
  output from grok, or resuming a grok session. Covers single-turn prompts, JSON /
  --json-schema structured output, session resume, model/effort selection, and
  tool/permission/sandbox control. NOT for grok's interactive TUI (unavailable here).
---

# 调用 Grok CLI(headless)— Claude 编排 + grok 实现

在 shell 里以**无 UI(headless)模式**调用 xAI 的 `grok` agent。交互式 TUI 需要真终端,本会话内**不可用**——只用下面的 headless 形态。

完整选项与子命令速查见 `reference.md`(需要细节时再读)。

## 默认工作模式:Claude 编排,grok 实现

进入本 skill 后,**默认走「分工」模式**:我(Claude)负责编排与指导,grok 负责具体实现。目的是借 grok 的速度加快流程、把 token 花在刀刃上——**让 grok 干重活,我少读大段代码、少写样板**。

| 角色 | 谁来做 | 职责 |
|------|--------|------|
| **编排 / 大脑** | Claude(我) | 理解需求、拆解任务、写清晰的 spec、挑权限与目录、**复核 grok 产物**、集成、做判断与取舍 |
| **实现 / 手脚** | grok | 按 spec 写代码、改文件、跑命令、生成样板、执行界定清楚的子任务 |

**分界线**:需要深度推理、全局上下文、判断取舍的部分我自己做;界定清楚、机械、可验证的实现交给 grok。别把「想清楚要什么」这一步也甩给 grok——spec 越含糊,返工越贵。

### 标准闭环

1. **我拆解**:读足够多上下文,把要做的事写成一份精确 spec(目标、约束、涉及文件、验收标准、别碰什么)。
2. **交给 grok**:长 spec 落文件,用 `--prompt-file` 喂给 grok;涉及改文件就带 `--cwd <目录> --always-approve`(见下方风险提示)。
3. **grok 实现**:让它读写文件、跑命令、联网完成。
4. **我复核**:审 grok 改的 diff / 输出,验证正确性(遵守 CLAUDE.md「先验证再报成功」),不盲信;有问题就 `--resume` 迭代。
5. **我汇报**:向用户转述结论,注明哪些是 grok 做的。

**省 token 技巧**:让 grok 用 `--output-format json` 回一份简明的「改动摘要 + 关键 diff」,我只精读要点,不逐个重读它碰过的每个文件。

## 何时用 / 何时不用

- ✅ 用户要"用 grok / 让 grok / call grok / ask grok"做事;或本 skill 已激活时,默认按上面的分工把**实现**交给 grok。
- ✅ 界定清楚、机械、量大的实现活(改多文件、写样板、批量重构)——交给 grok 更快更省 token。
- ✅ 要 grok 的二次意见或与 Claude 对比、把 grok 接进脚本或流水线。
- ❌ 需要我全局判断、深度推理,或牵涉大量隐含上下文而难以写清 spec 的核心决策——我自己做。
- ❌ 任务很小、我一步就能做完,再起 grok 反而更慢——直接自己做。
- ⚠️ **每次调用都消耗账号 xAI/grok 额度**;`--always-approve` 放开写权限前先跟用户确认(除非已明确授权)。

## 前置检查

```bash
command -v grok && grok --version   # 确认已安装(二进制在 ~/.grok/bin/grok)
grok models                          # 确认已登录 & 可用模型
```
若未登录,请用户在自己终端里执行 `! grok login`(交互式)。当前账号可用模型:`grok-4.5`(默认)。

## 把实现交给 grok(核心用法)

```bash
# 1) 把 spec 写到文件(避免 shell 转义,且便于写长):
#    在 ./scratch/grok-spec.txt 写清 目标 / 约束 / 涉及文件 / 验收标准 / 别碰什么

# 2) 让 grok 在受控目录内实现(会改文件、跑命令),并拿回改动摘要
timeout 300 grok --cwd /path/to/repo --always-approve \
     --prompt-file ./scratch/grok-spec.txt \
     --output-format json | jq -r .text

# 3) 迭代:接着上一轮继续改(保留上下文)
sid=$(...)   # 上一步的 .sessionId
grok --resume "$sid" --always-approve -p "第 2 点漏了边界情况,补上并加测试"
```

> ⚠️ `--always-approve` / `--permission-mode bypassPermissions` 会让 grok **无确认地改文件、跑命令**。仅在受控目录用,首次对真实仓库放开前**先跟用户确认**。可用 `--sandbox`、`--tools`、`--disallowed-tools`、`--disable-web-search` 收窄权限;想更稳可加 `--check`(自我验证)或 `--best-of-n N`(并行取最优)。

## 纯问答 / 二次意见(不动手,最安全)

```bash
grok -p "你的问题"                      # 单轮问答,打印到 stdout 后退出
grok --prompt-file ./scratch/prompt.txt # 长 prompt 走文件
grok -m grok-4.5 --effort high -p "..." # 指定模型 / 推理强度
```
**始终用 `timeout` 包裹**(遵守 CLAUDE.md):`timeout 120 grok -p "..."`。超时就报告、询问,不盲目重试。

## 拿到可解析的输出

```bash
# JSON 输出,脚本里取回答
grok --output-format json -p "..." | jq -r .text
```
JSON 结构:`{ text, stopReason, sessionId, requestId, thought }`。

```bash
# 结构化输出:约束成指定 schema,额外返回已解析的 structuredOutput
grok --json-schema '{"type":"object","properties":{"city":{"type":"string"}},"required":["city"]}' \
     -p "东京在哪?" | jq .structuredOutput
```
`--json-schema` 隐含 `--output-format json`。

## 多轮 / 续接会话

```bash
sid=$(grok --output-format json -p "起草大纲" | jq -r .sessionId)
grok --resume "$sid" -p "把第二节展开"   # 保留上下文记忆(已实测有效)
grok -c -p "..."                          # 续接当前目录最近一次会话
```

## 复核与报告

- grok 改完后**必须复核**:审关键 diff、必要时跑测试/构建,遵守「先验证再报成功」。别为了省 token 就跳过验证——出错的锅还是我的。
- grok 的输出属于外部工具产物——向用户转述结论时注明「这是 grok 做的/说的」(而非我自己的判断),便于用户区分。

## 需要更多细节

所有选项(`--best-of-n`、`--check`、`--fork-session`、`--rules`、worktree、MCP、sessions/export/import 等子命令)和更多配方见同目录 `reference.md`。
