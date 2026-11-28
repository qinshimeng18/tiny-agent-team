<p align="center"><img src="assets/hero.svg" alt="tiny-agent-team：让本地的几个 Agent 像小团队一样干活" width="100%"></p>

**tiny-agent-team** 是一个最简单的本地多 Agent 协作方法。它不是框架，没有服务要部署，只有几份文档约定加一个小脚本。装好后，你电脑上的 Claude Code 会当总控，把活分给 Codex（装了 agy、Grok 也会一起用上），你只负责提需求和拍板。

## 为什么要这么做

现在没有一个模型在所有事上都最强，每家都偏科：有的最聪明、会沟通，有的审美好、点子多，有的不太会聊天但干活又多又稳。很多人同时开了好几家的会员，平时却只用一家。

把它们组织成一个小团队：**你只跟总控说话，总控负责拆活、派活、验收，最后用你听得懂的话汇报。**

装好以后，平时大概是这样：

> **你**：帮我设计一下新报表功能的表结构和导出接口，数据量大概百万级。
>
> **总控 Claude**：这是方向性的方案，我自己出了一份，同时在后台让 Codex 独立出了一份（没给它看我的草稿）。合并结果：两份都建议按月分表、导出走异步任务；Codex 多想到了导出文件的过期清理，已采纳；它建议的另一种索引我核对后没采纳，原因是……；有一点需要你拍板：导出要不要限制每人每天的次数？

## 谁擅长什么

<p align="center"><img src="assets/roles.svg" alt="四个角色的分工" width="100%"></p>

**主线**是 Claude Code 加 Codex，**可选**的是 agy（Antigravity CLI）和 Grok CLI，装了就会一起用上，没装不影响。这张表是使用体感，用久了可以按自己的感受改。

## 一次协作是怎么跑的

<p align="center"><img src="assets/workflow.svg" alt="一次协作的流程" width="100%"></p>

三种常见的协作方式：

| 方式 | 什么时候用 | 怎么做 |
|---|---|---|
| **独立各出一份** | 架构、数据怎么存、系统怎么改、产品方案这类大事 | 几家同时出方案，只给它们你的原话，互相看不到。交回后可以再互评一轮，最后由总控合并。**这条总控会主动做** |
| **派活** | 接口和验收标准已定的成块工作 | 总控写清目标和完成标准，交给 Codex 在后台做，交回后总控看改动、跑测试 |
| **请顾问 / 找人搜** | 改文案、看视觉、查 X 或 Reddit 上的讨论 | 问一次拿结果，总控核实后采用 |

## Agent 之间怎么交流

<p align="center"><img src="assets/space.svg" alt="协作空间与留言板" width="100%"></p>

各家看不到彼此的对话，所以同一件事的几个 Agent 都进同一个**协作空间**（一个共享文件夹）：读别人的结果就知道做到哪了，有意见就写在 `board.md` 留言板上，总控核实后决定是否采纳。被派活的 Agent 只做自己的事，不会再往下派活。

协作空间统一放在 `~/.agents/runs/<项目>/`，按 git 仓库自动分组，不会混进项目代码里。以后还用得着的结论，由总控整理回项目自己的文档目录；过程记录可以按提醒清理，删之前都会先问你。

## 三步上手

> 开始前：macOS 或 Linux（Windows 请用 WSL），装了 `python3`（3.8 及以上），Claude Code 和 Codex 都已安装并登录。

```bash
# 1. 拿到这个仓库
git clone https://github.com/qinshimeng18/tiny-agent-team.git
cd tiny-agent-team

# 2. 在仓库里启动 Claude Code
claude
```

3. 对它说：

> 读一下 docs/install.md，照着帮我装好。

它会盘点你的电脑、安装脚本、生成共用说明书、在各家的全局规则里加上指引，最后跑一个小测试。遇到需要你决定的事（比如权限设置）会停下来问你，删除任何东西之前都会先问。

装好后照常跟 Claude Code 提需求就行。也可以直接点名：「这个让 Codex 去做」「让几家都出个方案对比一下」。

## 常用命令

一般由总控来跑，你不用记：

```bash
agent-run --check                                    # 看装了哪几家
agent-run codex <目录> "任务" --space <协作名>         # 派活；长任务用 -f 任务.md
agent-run agy   <目录> "任务" --space <协作名> --readonly
agent-run --resume <记录目录或会话编号> "追加的话"      # 接着同一个会话追问
agent-run --list [项目]                               # 看协作记录
agent-run --clean [项目] [--yes]                      # 清理（不加 --yes 只列出来）
```

常用选项：`--temp` 临时协作、`--readonly` 只读、`--write` 追问时解除只读、`--model` 指定模型、`--timeout` 超时秒数、`--project` 指定归属项目。完整用法见 `agent-run --help`。

## 几条原则

1. **你定方向，Agent 落地。** 觉得不对就直接否掉。
2. **先实测，再下结论。** 速度、原因、「已经好了」，都要拿实际结果验证。
3. **轻量起步。** 不提前搭复杂流程，用出问题再补。
4. **事实只写一处。** 所有 Agent 共用 `~/.agents/AGENT-CLIS.md`，各家规则文件里只放一行指针。
5. **别省额度。** 已经付费了，能并行、能交叉验证的就积极派；几步就做完的小事总控自己做。
6. **安全边界不随派活放宽。** 生产环境、密钥、用户数据这些规则对每个 Agent 都一样有效。

## 仓库里有什么

```
tiny-agent-team/
├── bin/agent-run            统一调用各家 Agent 的小脚本（Python 标准库，单文件）
├── docs/guide.md            给人看的完整指南
├── docs/install.md          给 Claude Code 照着执行的安装引导
├── templates/AGENT-CLIS.md  装好后所有 Agent 共用的说明书模板
└── assets/                  README 插图
```

## 注意

- 被派活的 Agent 在后台运行：agy、Grok 的工具调用会自动放行（`--readonly` 时 Grok 不放行）；Claude、Codex 按你本机的权限设置执行。如果你的电脑能连生产环境，请在全局规则里写明生产操作的限制。
- 只支持 macOS 和 Linux。

## License

[MIT](LICENSE)
