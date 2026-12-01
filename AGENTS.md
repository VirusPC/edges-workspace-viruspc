# edges-workspace-viruspc

peng cheng 的默认工作区：工作区根以三个顶层 git submodule 挂载框架仓、公开脑与私密脑。安装并加载本入口后，以本仓作为工作区根，默认内容写入对应内容子模块，本仓 harness 作工作区级索引。

## 内容子模块

工作区根的这三个目录是普通 git submodule。新克隆本仓后，在工作区根执行 `git submodule update --init` 检出。这三份不写入 `.edges/compose/README.md`。

| 路径 | 角色 | 远程 |
| --- | --- | --- |
| `edges/` | Edges 框架仓：CLI、skills、extensions、ADR。改框架能力时写这里。 | https://github.com/VirusPC/edges.git |
| `edges-brain-viruspc/` | 公开个人大脑：默认写跨项目公开判断、笔记、任务。 | https://github.com/VirusPC/edges-brain-viruspc.git |
| `edges-brain-viruspc-private/` | 私密个人大脑：只写敏感或私密内容。 | https://github.com/VirusPC/edges-brain-viruspc-private.git |

## 内容归属

新内容（笔记、调研、任务、项目材料等）按归属写进对应内容子模块，不在本仓根目录堆正文。修改现有项目代码时，在该项目目录内完成。

目标子模块未检出时，在工作区根运行 `git submodule update --init -- <路径>`。鉴权或网络受阻时说明待归档目标，不要把缺失子模块的普通目录当作已检出仓库，也不要把私密内容改存公开脑。

<!-- edges:start -->
<!-- edges-constraints:start -->
## 本层硬约束
<!-- edges-seed:preamble -->
材料放在本层 `.edges/` 下各类型的目录里，以 `.edges/README` 的登记为准，只认已经初始化的类型。读写都走 `edges` skill，按类型用 `edges <模块>`，不要手改受管理的目录和索引。提问或动手之前，按当前任务的相关性，从该类型的根目录到相关子目录逐层查；本轮已经查过、输入也没变，就不再重复查。沉淀遵守该类型既有的创建与审批规则；识别出候选不等于获准落盘。

- 默认优先写公开脑；敏感/私密内容只写私密脑。
- Workspace 提交消息的标题与正文不得透露私密脑中的主题、项目名、文件名或内容摘要，也不得复制私密脑的提交消息。更新私密脑指针时使用中性描述，例如 `chore: update private submodule pointer`。
<!-- edges-seed:memory -->
只改文案时不查。用户要求记住、纠正你、给出约定，或结论已经验证时才沉淀。个人偏好和密钥只进 `user`；不检索就会做错事的规则，直接写进硬约束区块。
<!-- edges-seed:notes -->
话题可能已经有笔记时先查；同一主题的就更新原笔记，不新开。识别出候选可以提议一次，用户同意了才写。
<!-- edges-seed:skills -->
动手前先查本层的 managed 技能，有就照着做；`referenced` 只当索引，不改它的正文。同一串步骤做到第二遍时可以提议沉淀，用户同意了才写；沉淀的是流程，结论放进记忆。
<!-- edges-seed:tasks -->
提到待办、进度、下一步，或者要新开任务时先查；同一个意图已经有卡就沿用。可以写成文字提议开卡，背景和目标要有对话依据。
<!-- edges-seed:projects -->
给任务、笔记选主题前先查；有合适的就归进去，没有就不硬归。识别出该新建或该调整归类的候选，可以提议一次，用户同意了才写。
<!-- edges-constraints:end -->

<!-- edges-local:start -->
## 本层系统维护信息

下面这些是索引，不是正文。按条目说明挑要读的，再打开对应内容。

- [本层 harness 材料索引](.edges/README.md) — 本层 harness 材料的组织清单。各材料只在这里登记。
<!-- edges-local:end -->
<!-- edges:end -->
