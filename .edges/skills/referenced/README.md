# REFERENCED — 引用技能

> 索引：当前作用域 `.agents/skills/` 原位正文或安装链接。正文可能由本仓编写，也可能来自外部。
> 本套工具只维护索引，不创建来源目录、不改写原位正文或安装链接。
> 每个条目链接相对本类型入口，指向当前作用域来源；不同真源同名保留，同真源别名去重。
> 可读且为空的来源才是空清单；来源缺失、断链或不可读会报告诊断，不能声称刷新完整。

<!-- edges-entries-local:start -->
## 本层内容

- [edges\-onboarding](<../../../.agents/skills/edges-onboarding/SKILL.md>) — 帮用户给已有项目添加 edges harness 目录，创建独立 edges harness 仓库，或把已有个人大脑接入当前 Agent 客户端（接入已有大脑）。负责收齐必要信息、安装 CLI、初始化和验证；独立仓库默认包含 GitHub 建仓及首次推送。
- [edges](<../../../.agents/skills/edges/SKILL.md>) — Edges 可以为仓库里的任意目录添加 harness 能力，积累可复用经验并约束项目演进。内容包括 memory、skills、notes、tasks、routines、projects、compose。用户提问时、agent 动手前，先根据本 skill 查询相关材料和约束，再进行回复和行动；需要沉淀时也加载本 skill。对目录做 edges init、挂外部仓库、备份或恢复本机用户记忆，以及整理对话、边学边记或把对话整理成任务时，同样加载本 skill。
- [edges\-create\-dream\-routine](<../../../.agents/skills/edges-create-dream-routine/SKILL.md>) — 只创建 dream 例程：在仓库里添加一条绑定一台主机、一个时刻、一条路径（session 或 langfuse）的例程，到点调用 edges\-dream 复盘。创建时必须显式给出 host、时间和路径； 路径没有默认值，拒绝 both，需要两条路径就再创建另一条例程。不是通用 routine 书写入口，其他例程走 edges 的 routines 模块。复盘本身用 edges\-dream，拉取痕迹用 edges\-observe。
- [edges\-dream](<../../../.agents/skills/edges-dream/SKILL.md>) — Edges 的复盘机制（dream）：调用 edges\-observe 取运行痕迹，在路径内部去重， 对 skill、记忆或规则、例程定义提出 Harness 改进候选，并走既有笔记和任务出口。 可单独加载跑一次，也可由 dream 例程按时刻调用。当用户要复盘一台主机在一段时间内的 运行情况，或 dream 例程到点执行时加载。运行正文写 .edges/dream/\<routine\-name\>/\<YYYY\-MM\-DDTHH\-mm\-ss\+HH\-mm\>/。接入或拉取痕迹用 edges\-observe；创建 dream 例程用 edges\-create\-dream\-routine。
- [edges\-observe](<../../../.agents/skills/edges-observe/SKILL.md>) — 观察层：把 Agent 运行痕迹写进后端（连通），并按时间窗口把痕迹读出来（拉取）。 当用户要接入或修复运行追踪，或要按时间窗口拉取一台主机的运行痕迹时加载本 skill。 两个后端：Langfuse 与本地 session；一条 dream 例程显式二选一，不设默认，不允许 both。 写入侧按表面打开 references：本机 Codex、Cursor、Claude Code、OpenCode、Pi， Codex Cloud、Cursor Cloud、Grok Bot 导出。拉取侧：Langfuse 用 references/pull\-langfuse.md， 本地 session 用 references/pull\-session.md；原始痕迹只落主机本地 ~/.local/share/edges/observe/，不进 git。复盘与改进候选走 edges\-dream； 创建 dream 例程用 edges\-create\-dream\-routine。还没确定表面或后端时不要装插件、改配置或写密钥。
<!-- edges-entries-local:end -->
