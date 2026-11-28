# 安装引导（交给 Claude Code 执行）

> 这份文件是写给 Agent 看的。用户把它交给你，请你照着在用户的电脑上装好「多 Agent 协作」这一套。本文件所在的仓库里还有 `bin/agent-run`（脚本）、`templates/AGENT-CLIS.md`（说明书模板）和 `docs/guide.md`（给用户看的指南，你也读一遍，理解目的）。下文提到的路径都相对于仓库根目录。

## 规矩（全程遵守）

- 只改用户目录下的 Agent 配置（`~/.agents/`、各家全局规则文件、`~/.local/bin` 等），不改任何项目仓库。
- 不用 `sudo`；不擅自改 `~/.zshrc`、`~/.bashrc` 等 shell 启动文件，需要时把要加的那一行给用户，经同意再改。
- 不建议、也不擅自把权限改成完全放行（例如 Claude 的 `bypassPermissions`、Codex 的 `danger-full-access`）。
- **删除任何东西之前先问用户**。唯一例外：第 6 步你自己用 `mktemp -d` 建的临时目录，用完直接删。
- 改已有的全局规则文件前先备份（同目录加 `.bak.<日期>`），改完把差异给用户看。整个流程可能被重复执行：已经存在的内容先对比再更新，不要重复追加。
- 遇到需要用户决定的事（权限设置、要不要清理某个目录）停下来问，给出你的建议和理由，一次问清。
- 不读、不输出任何密钥和登录凭据的内容；配置文件只看需要的字段。
- 每一步做完都验证结果，不要只说「已完成」。
- 向用户汇报用简短的大白话：先说结果，再说需要他决定的事。

## 第 1 步：盘点

0. 先确认环境：`uname -s` 是 Darwin 或 Linux（原生 Windows 不支持，请用户改在 WSL 里装）；`python3 --version` 在 3.8 及以上。不满足就停下告诉用户。
1. 查哪些 Agent CLI 装了：`claude`（Claude Code）、`codex`、`agy`（Antigravity CLI）、`grok`。用 `command -v` 和 `--version` 查。注意：交互 shell 里 `claude` 可能是函数或别名，要找到真实的可执行文件位置。
2. Claude Code 和 Codex 是主线，**这两个没装齐或没登录就停下告诉用户**；agy 和 Grok 是可选的，没装就跳过，后面涉及它们的步骤都跳过。
3. 看各家的全局目录（`~/.claude/`、`~/.codex/`、`~/.gemini/`、`~/.grok/`）和全局规则文件是否存在。注意：`~/.gemini/` 是 agy 在用的目录，不是残留。
4. 问用户项目放在哪个目录（不要直接扫整个用户目录），在那里找出各项目的规则文件（`AGENTS.md`、`CLAUDE.md`、`CLAUDE.local.md`、`GEMINI.md`），最多往下 4 层，跳过 `node_modules`、`.git`、虚拟环境，用树状结构展示给用户。顺带指出：只有 `CLAUDE.md` 的项目，Codex 读不到项目规则；装了 Grok 的话，两个文件都有且内容重复的会被读两遍；装了 agy 的话，`AGENTS.md`/`GEMINI.md` 超过 24KB 会被截断。只指出问题，不擅自修改项目文件。

## 第 2 步：检查无人值守时的权限（要用户决定）

被派活的 Agent 是在后台、没人盯着的情况下运行的，它能做什么取决于各家自己的权限设置：

- **Codex**：看 `~/.codex/config.toml` 里的 `sandbox_mode` 和 `approval_policy`（只看这两个字段；文件或字段不存在就是 Codex 的默认设置）。如果是只读沙箱，派给它写代码的活会改不了文件。建议 `sandbox_mode = "workspace-write"`：只能改工作目录，`agent-run` 会额外放行协作空间，方便它写留言板。
- **Claude Code**：Claude 平时是总控，直接和用户交互，很少被后台调用，**不需要为了这套工具放宽它的权限**，保持用户现有设置即可。
- agy 和 Grok：`agent-run` 会自动放行它们的工具调用（加 `--readonly` 时 Grok 不放行）。

把当前设置和影响用一两句话告诉用户，给出建议，**由用户决定改不改**，不要擅自修改。如果用户的电脑能连生产环境，提醒他确认全局规则里写了生产操作的限制。

## 第 3 步：安装 agent-run

1. `mkdir -p ~/.agents/bin ~/.agents/runs`，把仓库里的 `bin/agent-run` 复制到 `~/.agents/bin/agent-run`，`chmod +x`。
2. 在一个已在 `PATH` 里、且不需要 `sudo` 的目录建软链（优先 `~/.local/bin`）：`ln -sf ~/.agents/bin/agent-run <目录>/agent-run`。如果 `~/.local/bin` 不在 `PATH` 里，把需要加到 shell 启动文件的那一行给用户，经同意再加；当前会话里后续步骤直接用 `~/.agents/bin/agent-run` 全路径。
3. 验证：`agent-run --check`，结果要和第 1 步盘点一致。如果某个装了的 CLI 显示「未安装」（常见于用 nvm 等工具装的，后台进程的 `PATH` 里找不到），把它的真实位置软链到同一个目录。

## 第 4 步：生成共用说明书

把 `templates/AGENT-CLIS.md` 复制成 `~/.agents/AGENT-CLIS.md`（如果已经存在，先备份，再对比合并，保留用户改过的内容），然后：

- 第 1 节填上实际的命令位置，删掉没装的 Agent 的行。
- 第 2 节填上用户的项目目录，删掉没装的 Agent 的行。
- 第 3、4、6 节里没装的 Agent 相关内容删掉，并把句子改通顺。
- 其余章节（调用方式、协作空间、原则、存储）原样保留。
- 把「最后核对」日期改成今天。

## 第 5 步：在各家全局规则里加指针

在下面这些文件末尾加一个小节（文件不存在就新建；已存在先备份；已经有「## 多 Agent 协作」小节的，对比后更新，不要重复加）：

- `~/.claude/CLAUDE.md`（Grok 默认也读这个文件）
- `~/.codex/AGENTS.md`
- `~/.gemini/GEMINI.md`（装了 agy 才加）

小节内容：

```markdown
## 多 Agent 协作

- 本机的 Agent CLI、规则文件位置、调用方式和协作约定见 `~/.agents/AGENT-CLIS.md`；需要把任务派给其他 Agent 时先读它，派活优先用 `agent-run`，同一件事用同一个 `--space`，让各家通过协作空间互相看结果和留言。
- 当你作为总控直接和用户对话时：大方案（架构、数据怎么存、长期绑定哪个服务、系统整体怎么改、产品方案）不等用户提醒，主动让其他 Agent 独立各出一份，只给用户原话和必要背景、不给自己的草稿，再核实合并成一份给用户；做法见该文件第 6 节。小事自己想清楚就做。
- 当你是通过 `agent-run` 被派活的执行方时：专注完成当前任务，不再派活给其他 Agent。
```

加完把差异给用户看。

## 第 6 步：冒烟验证

在一个临时目录里（例如 `mktemp -d` 建的目录，结束后删掉）：

```bash
agent-run claude <临时目录> "只回复 OK" --space 安装自检 --temp --readonly --timeout 300
agent-run codex  <临时目录> "只回复 OK" --space 安装自检 --temp --readonly --timeout 300
# 装了 agy / Grok 的也各跑一条
agent-run --list
agent-run --resume <上面 codex 那条输出的记录目录> "上一句你回复了什么？只答那两个字母" --timeout 300
```

如果用户同意了 Codex 用 `workspace-write`，再加一条：`agent-run codex <临时目录> "在当前目录建一个 hello.txt，内容写 hi" --space 安装自检 --temp --timeout 300`，然后确认文件真的写出来了。

通过标准：每条都是「状态: done」并回复 OK；`--list` 里它们在同一个空间；追问能接上。哪条失败就看对应记录目录里的 `raw-*.log` 找原因，能修的修好（多半是没登录、权限设置或不在 `PATH`），修不了的告诉用户原因和下一步。

验证完运行 `agent-run --clean`，只列出可清理项。自检空间刚建好，还不到清理时间，不会被列出；它只占几 KB，用户想删可以直接删掉 `~/.agents/runs/_misc/` 下名字带「安装自检」的目录（删除前先问用户）。

## 第 7 步：向用户汇报

用几句话告诉用户：

- 装了哪几家，哪几家可以被派活。
- 改了哪些文件（附备份位置）。
- 需要他决定、但还没定的事（比如权限设置）。
- 以后怎么用：照常跟 Claude Code 提需求，大方案它会主动找其他 Agent 一起出；也可以直接说「让 Codex 去做」「让几家都出个方案」。
