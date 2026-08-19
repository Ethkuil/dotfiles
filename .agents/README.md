# .agents

我曾经这样想：「能交给agent做的，都交给agent做！」因此特意重新组织了自己关于 skills 乃至一般化的 .agents 的笔记，写成了可以直接复制粘贴给agent帮我setup的形式。

prompt & README 二合一。

帮我初始化我的 `~/.agents` 目录。

## 概念设计

希望能尽量兼容更多 agent 框架，不想不必要地跟某个框架耦合。因此优先放在 `.agents`，而不是 `.codex`、`.claude` 等目录；需要适配特定框架时，再软链接过去。然后，目前众多主流 harness 里，还需要专门适配的有且仅有 Claude Code，我对 Anthropic 的素来傲慢感到非常不满，而今日 A畜 已经没有什么傲慢的资格了，所以直接一个弃用，还顺便节约兼容成本。

优先使用 可选的 skill。只有 agent 必须看的 prompt，才写进 `AGENTS.md` 作为 必需的 rule。如果 `AGENTS.md` 变得过分复杂，可以把部分 rules 拆成单独文件，再从 `AGENTS.md` 引用。下面提到rule就是这个意思，不是仅限Cursor的rule机制（兼容性不够好）。

## 规格设计

### 通用型

先直接抄 mattpocock，再在此基础上自己额外补充少量。

核心工作流 可参考 [Claude Code 改代码的那几分钟该干什么？ - 老蔡的回答 - 知乎](https://www.zhihu.com/question/2035425750489286594/answer/2044937608770451024). 由于模型与agent领域变化太快，一些旧的最佳实践过一段时间可能就变成过度设计了……

1. [mattpocock/skills: Skills for Real Engineers. Straight from my .agents directory](https://github.com/mattpocock/skills)

   有些我原本用的 harness，Matt Pocock 已经有相同定位的了，就直接用他的。我相信他的水平。

2. [ayghri/i-have-adhd: A skill to stop your coding agent from burying the answer. ADHD-friendly output](https://github.com/ayghri/i-have-adhd)

   我非常喜欢其README中给出的示例，感觉是神器。不过实际效果如何，还需要多体验对比看。这个skill不会自动触发，我还没用过几次；有可能其实并不需要。之后确认不需要的话可以删掉。

3. [Byebai13/raolu-chengjing: Codex skill for turning agent fallbacks into capability decisions](https://github.com/Byebai13/raolu-chengjing)

   substantial task 过程中如果真的出现了 fallback、缺少前置条件或临时 workaround 之类情况，agent最后汇报工作之前应该要主动调用一下这个 skill，看看流程是否暴露了什么改进空间。

4. `report`

   先搜一下有没有现成的好 skill。没有完全合适的，就按下面的想法做一个。至少 2026年7月 时 agent 是没搜到合适的。

```md
   substantial task 完成后（trivial task 就没必要了），agent 先回答用户一般会关心的问题，之后用户有更多问题的话再进一步交流。

   「亲自 review」不需要检查每处细节，只需在所需的粒度上理解AI的工作即可。即，整体架构 + 少数关键点。就像是领导听下属汇报工作一样。

   用户一般都要问的一些问题，agent 可以预先回答：
   - 解决的是什么问题？解决前和解决后分别是什么样？
   - 遇到了哪些关键问题？你采取了什么方案，为什么选择它？用通俗易懂的语言讲解解决思路。
   - 改了哪些地方？按目的分组概述。
   - 你是如何验证结果的？
   - 是否还存在哪些不确定或未完成的地方？是否有哪些部分值得人工检查或需要人进一步干预？

   先在对话中汇报。如果用户同意的话，可以持久化到 `<project_root>/for_user/YYYY-MM-DD_<sequence>_task-description.md`。
```

某些要自动触发的写成 rule：

```md
### Completion reporting
- After substantial work, use the `report` skill before the final response.
- If the work required a material fallback, failed preflight or avoidable workaround, use `raolu-chengjing` after verification and before `report`.
```

### 领域专家型

目前在个人电脑上还没有确定要安装的。

GPU服务器上要安装若干 skills 教 agent 使用 nsys、ncu、PerfSim，还要装个 [`kda`](https://github.com/mit-han-lab/kernel-design-agents) 教 agent 写kernel.

### 业务相关型

为我的 Windows 个人电脑补点信息：

```md
I have installed Git Bash, MSYS2 and more usual Linux-style CLI tools, like uv, node, fd, rsync, zip. Use them when useful.
```

## Workspace

`~/.agents` 是 runtime workspace，不是 Git repo。目标结构大致如下：

```text
~/.agents/
├── AGENTS.md             -> sources/local/AGENTS.md
├── README.md             -> sources/local/README.md
├── source-registry.json  -> sources/local/source-registry.json
├── sync-skills           -> sources/local/scripts/sync-skills
├── notify                -> sources/local/scripts/notify
├── skills/               # flat relative symlinks
└── sources/
    ├── local/
    ├── repo_clone_1/     # git clone for convenient update
    ├── repo_clone_2/
    └── repo_clone_3/
```

- Codex 直接读 `~/.agents/skills`；保留 `~/.codex/skills/.system`，不要在那里再复制用户 skills。全局 rules 可以用 `~/.codex/AGENTS.md -> ../.agents/AGENTS.md`。

## 安装

安装完后，参考 report rule 向我报告。
