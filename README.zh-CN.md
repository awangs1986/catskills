<p align="center">
  <strong>BASED ON <a href="https://github.com/mattpocock/skills">MATT POCOCK'S SKILLS</a></strong>
  <a href="https://github.com/mattpocock/skills/commit/4588b32ecab9ecc9fc8cc6b6c5e7d675b6004b0d">v1.3.1</a> ·
  <a href="./README.md">English</a> | <strong>简体中文</strong> ·
  <a href="#快速开始">快速开始</a>
</p>

<h1 align="center">
  <a href="./docs/engineering/cat-skills-full.zh-CN.png">
    <img src="./docs/engineering/cat-skills-full.zh-CN.png" width="900" alt="猫咪 Skills，从故事到交付。三只猫带你走完 FULL 流程，从配置项目、讲故事、写方案和执行已批准的工单，到技术验收、原始故事验收和下一轮迭代。">
  </a>
</h1>

<p align="center">
  <strong>代码跑通了吗？用起来和你当初讲的一样吗？</strong><br>
  两件事都核实了，猫咪才会关闭对应的工单。<a href="./docs/engineering/cat-skills-full.zh-CN.png">查看高清大图</a>
</p>

<details>
<summary><strong>展开 FULL 流程文字版，复制各步指令</strong></summary>

| 步骤 | 指令或动作 | 这一轮做什么 |
| --- | --- | --- |
| 01 | [`/setup-cat-skills`](./skills/engineering/setup-cat-skills/SKILL.md) → **A. FULL** | 首次配置工单系统，建立项目索引。 |
| 02 | [`/tell-a-story`](./skills/engineering/tell-a-story/SKILL.md) | 讲讲用户要怎样完成一件事。你确认后，原话会保存在 `story.md` 里。 |
| 03 | [`/match-story`](./skills/engineering/match-story/SKILL.md) | 看故事是否闭环、产品能否实现、结果能否验证。 |
| 04 | 技术讨论**（可选）** | 可以在 `/match-story` 里讨论技术路线，也可以直接写方案。 |
| 05 | [`/to-plan`](./skills/engineering/to-plan/SKILL.md) | 把产品设计、架构和验收标准写进 `plan.md`。 |
| 06 | [`/to-tickets`](./skills/engineering/to-tickets/SKILL.md) | 按方案拆票，等你确认拆分后再发布。 |
| 07 | [`/implement-spec`](./skills/engineering/implement-spec/SKILL.md) | 启动一次，Agent 就会按依赖关系执行已批准的工单。 |
| 08 | 技术验收 | 跑测试，用 [`verify`](./skills/engineering/verify/SKILL.md) 验证实际行为，检查测试覆盖并审查代码。 |
| 09 | 原始故事验收 · [`/story-verify`](./skills/engineering/story-verify/SKILL.md) | 对照你确认过的原话和实际证据核实体验。这个只读检查随时可以单独跑。 |
| 10 | 更新交付状态 | 只关闭验收通过的工单，列出还没实现或缺少证据的部分。 |
| 11 | 下一轮迭代 | 体验变了就回到故事。先更新方案，再调整工单。 |

</details>

一个人和一个 Agent 就能跑这套流程。Claude Code、Codex、Pi 和任何能读取 `SKILL.md` 目录的 Agent 都可以用。

<p align="center">
  <a href="#工作流一览">四条开发路线</a> ·
  <a href="#猫咪-skills-做什么">有啥用</a> ·
  <a href="#认识这些猫">认识这些猫</a> ·
  <a href="#参考全部-skill">全部 skill</a>
</p>

---

> **这个项目 fork 自 [mattpocock/skills](https://github.com/mattpocock/skills)。** 这里的工程规矩，还有里面大部分 skill，都是 [Matt Pocock](https://www.aihero.dev) 写的：grilling 访谈、spec 和 ticket 那套流程、`tdd`、`code-review`、领域建模、深模块架构巡检，以及那套"一个 skill 就该小到让人敢信"的写法。没有这些，就没有猫咪 Skills。谢谢 Matt。想要原版 skill、他写每个 skill 时的想法，还有他后面更新的东西，去 [mattpocock/skills](https://github.com/mattpocock/skills) 和[他的 newsletter](https://www.aihero.dev/s/skills-newsletter)。

猫咪 Skills 把这套 skill 挑了一遍，又补了几块，专门给**一个人 vibe coding**用：你说想要啥，agent 去做，工作流负责盯着两件事，agent 做的东西是你想要的，做完之后代码库还没烂。

vibe coding 翻车一般就两种：agent 压根没听懂，做出来个别的；代码库在你发现之前已经烂成一锅粥。Matt 的 skill 两种都能治，问题是一共二十七个，你得自己知道这会儿该敲哪个。猫咪 Skills 补的就是一个人单干时最缺的几块：

- **`/vibe`**：一条命令解决"我现在该干啥"。它看一眼你的仓库，告诉你走哪条道，下一步敲哪条命令。你不用背整张地图。
- **`/tell-a-story`** 只由你讲故事。你描述成品和使用体验，Agent 引导你补足讲不清的地方，按原文建立索引，确认后保存为 `story.md`。
- **`/match-story`** 先检查产品是否逻辑闭环、可实施、可验证。三项满足就停止追问产品问题。Agent 只邀请一次，征得你同意后才从整体设计谈到技术细节。技术路线除了满足前三项，还必须与确认过的故事一致。
- **`/to-plan`** 生成本次开发的权威方案，写清产品设计和技术路线，优先复用成熟实现。方案说明每条共享规则由谁负责、怎样发现绕行，用 Mermaid 画出架构变化，并指出重要交付风险。每次修订都通过覆盖审计列清哪些结果已就绪、受阻或已经满足。新会话只凭这份方案就能拆票。
- **定期维护**。用 `fresh-code` 重查存量代码，按价值排列改进建议。`fresh-agent` 精简长期变臃肿的 AGENTS.md，清理过时内容、合并重复规则；`fresh-spec` 对照当前代码更新过时规格，同时保留未实现需求。
- **会话兜底**：`refocus`、`handoff`、`takeover`。聊偏了、要换地方、会话直接没了，都有招。
- **`/askcat`**：一只猫在一个 HTML 页面上，把你装的每个 skill 用大白话讲一遍，说的是你的话。

继承的 skill 跟随当前上游工具集，已退役命令保留在不发布的归档中。猫咪 Skills 就是一条穿过它们的路，外加这条路上缺的那几个 skill。

> **工单批准后，启动一次 `/implement-spec` 就行。** 它会找到当前方案，按依赖关系自动推进全部工单。如果同时有多个改动，可以指定方案路径。

## 猫咪 Skills 做什么

一个人开发项目，常见的十件事都有对应的技能。

| 事情 | 以前哪里出错 | 你敲什么 | agent 做什么 |
| --- | --- | --- | --- |
| **把产品想明白** | 知道想要什么体验，却不会写需求；agent 只好猜产品该长什么样 | `/tell-a-story` | 只由你讲故事；agent 补问关键缺口、索引原文并保存确认过的故事，供最终产品验收使用 |
| **检查故事能否落地** | 想查漏补缺，也想自己决定是否参与技术设计 | `/match-story` | 先检查使用过程、可行性和验收依据，再邀请一次。你愿意才讨论技术路线，并核对它与故事是否一致 |
| **拆成小块** | 拆票时漏掉了一整个产品 | `/to-plan` 然后 `/to-tickets` | agent 对照方案核查每个产品及联动的验收条件，修正依赖，选好测试边界。你只需决定是否按这个粒度发布 |
| **实现并验证改动** | 多个 ticket 已就绪，手动逐个推进很慢 | `/implement-spec` | 在独立 worktrees 中并行实现就绪任务，合入一个集成分支，验证运行结果、审计测试、审查代码，再附证据完成 tracker 收尾 |
| **测你真正想要的东西** | 全绿了，但做的根本不是你要的：agent 的测试只能证明它"听懂了"，证明不了你"要的是这个" | `/cattytest` | 站在你这边问：做完之后啥必须成立、现有检查为啥全绿了还能漏掉它、一个真人会一步步干啥、啥证据能证明苹果在篮子里；最后交出一张 `verify` 照着走的测试表 |
| **证明真能跑** | "测试全过"，应用起都起不来 | 自动跑：`verify` | 把东西真跑起来，像用户一样把验收标准走一遍，每条结论都附截图或抓到的输出 |
| **对照故事验收** | 工单都通过了，用户想要的结果却没实现 | `/story-verify` | 随时用现有证据核对原始故事，不写文件，也不启动产品。 |
| **找 bug，修 bug** | agent 靠猜，糊住表面，顺手弄坏别处 | 直接说，或者 `/diagnosing-bugs` | 知道原因的 bug，先写个失败的测试再修。吃不准的 bug，走六步，一步一过关：复现变红 → 缩小范围 → 列假设 → 加日志 → 修 → 回归测试 |
| **看代码质量** | 永远失败不了的测试、没鉴权的路由、打进包里的密钥 | 自动跑：`test-audit`、`code-review`、`security-review` | 每个测试翻译成一句你看得懂的业务话，再故意改坏代码，看测试能不能发现；从规范和约定的行为两个角度并排审 diff；专查个人项目上线时最常见的五种安全漏洞 |
| **看架构** | 改一处要碰七个文件，你都习惯了 | `/improve-codebase-architecture` | 把代码库扫一遍，找出浅模块，给你一份 HTML 报告；你挑一个，它追着你问到底，这个就是你下一件要做的事 |

另有五件事涉及维护和会话管理。

| 事情 | 你敲什么 | agent 做什么 |
| --- | --- | --- |
| **精简积累的指令** | `/fresh-agent` | 直接整理臃肿的 AGENTS.md，清理有证据的过时内容、合并重复规则；保留有效约束和明确审批要求 |
| **重查存量代码** | `/fresh-code` | 沿真实使用路径跨模块核查旧假设，记录证据。用 `/fresh-code revisit` 对照上一次报告复查 |
| **更新过时规格** | `/fresh-spec` | 对照当前代码更新 spec，附来源证据；保留未实现需求，标明差异与不确定项 |
| **插话后找回进度** | `/refocus` | 有索引时沿索引核对当前任务和实际进度，把旁支话题放在一边，确认从哪里继续。 |
| **换个会话接着做** | 离开前用 `/handoff`，接手时用 `/takeover` | 交代故事、方案和工单各自管什么、在哪里。只有对话也能交接决定和下一步。接手的 Agent 核实进度，等你确认后再继续 |

## 工作流一览

四条车道，一次初始化，外加会话出状况时的三招，以及按需使用的指令、代码与规格维护工具。海报也把三个新入口放在主流程旁：`/implement-spec` 实现整份任务图，`/pr` 整理 PR 正文，`/retro` 提出会话改进。你在任何时候都只走一条道。`/vibe` 帮你看地图；完整文字版在 [`skills/engineering/vibe/WORKFLOW.md`](./skills/engineering/vibe/WORKFLOW.md)。

<p align="center">
  <a href="./docs/engineering/vibe-workflow-poster.zh-CN.png">
    <img src="./docs/engineering/vibe-workflow-poster.zh-CN.png" alt="Vibe Coding 工作流海报中文版：七只猫带你走过产品对齐、四条车道、to-plan、to-tickets、implement-spec、pr、retro、会话兜底以及 fresh-agent / fresh-code / fresh-spec 维护工具" width="900">
  </a>
</p>

<p align="center"><sub>点开看大图。海报是 <a href="./docs/engineering/poster/build_poster_zh.py"><code>docs/engineering/poster/build_poster_zh.py</code></a> 照着手册画出来的，跟手册永远一致。</sub></p>

**本地小任务** 先运行一次 `/setup-cat-skills quick`，再用 `/to-tickets` 描述需求。确认拆分后，把返回的路径交给 `/implement-spec`。一张票能做完的任务可以把方案直接写进票里。无需填写初始化问卷，也不用连接远端服务。

**项目配置** 运行 `/setup-cat-skills` 后选 A FULL（默认）或 B QUICK。FULL 配置工单系统、领域文档和索引。已有项目可以用 `/setup-cat-skills rebuild` 单独重建索引。按需用 `/setup-feedback-loops` 配置检查命令。

**车道 1，Build**。如果还说不清产品体验，先用 `/tell-a-story`，没初始化也能用。确认逐字保留的 `story.md` 后，用 `/match-story` 检查能否写方案，再决定是否讨论技术路线。需要更广泛的设计讨论时才单独用 Grill。

产品画面对齐了，再掂掂开发的分量：

- **S**，一句话说得清：直接说，再加一句"先写测试"。agent 自己会用 `tdd`。
- **M** 一次能干完。故事完整就不再追问产品问题。技术讨论可参加也可跳过，接着用 `/to-plan` 写方案、`/to-tickets` 拆票。小功能可能一张票就够。
- **L** 跨多个会话，步骤一样。把 `plan.md` 单独交给新 agent，就可以用 `/to-tickets` 拆票。遇到只能靠运行代码回答的问题，先用 `prototype` 验证。

两种规模都先审阅拆票方案，批准后才发布。开发时用 `/implement-spec`，它会沿着工单里的引用查找方案，也会在本地 `issues/` 目录旁查找 `.scratch/<change>/plan.md`。你也可以直接指定方案或已有的规格文档，例如 `/implement-spec .scratch/search/plan.md`。只有需要另行发布正式规格时才用 `/to-spec`。

**车道 2，Fix：坏了。** 知道为啥坏？直接说，先写测试。不知道，或者时好时坏，或者变慢了？`/diagnosing-bugs`。规矩只有一条：拿出能让这个 bug 变红的命令之前，不许瞎猜。这个 skill 就这条规矩。

**车道 3，合并或上线前审查。** `/code-review main` 并行检查项目规范和约定行为。它会对照原有架构决策、获准的改动和实际决定结果的代码路径。diff 涉及鉴权、路由、查询、环境变量或依赖时，`security-review` 会自动加入。上线前再跑一遍。

**车道 4，Tidy：隔几天来一次。** `/improve-codebase-architecture` 把浅模块找出来，揪着其中一个问你。问完会落成一个想法，想法回车道 1。

**推荐的 `/implement-spec` 流程** 从 worker 用 `tdd` 先红后绿开始。涉及架构约束的工单合入前，协调 agent 会检查结果是否仍由约定的模块决定，发现绕行先修复。技术验收包括类型检查、完整测试、`verify`、`test-audit` 和 `code-review`。FAIL、存活变异体和确认的审查问题会回到红测试修复。请细看 Claims 清单，测试和代码可能同时误解了业务规则。

**如果这一轮有确认过的故事**，`/story-verify` 会拿实际证据对照故事原文。哪怕每张工单都通过了，也可能漏掉你当初想做的事。协调 agent 会记录证据，只关闭验收通过的工单，把缺口留给下一轮迭代。

每合入一张工单，你都会看到类似 `已集成 3/8 · #47 导出 CSV` 的进度。同一个问题默认连续尝试 3 次仍无进展时，如果能安全跳过且后续工单都不依赖它，就保留现场，继续做其他工单。如果有工单依赖它，或影响范围还不确定，就暂停整批任务，汇报阻塞原因。跳过的工单仍计入总数，保持未完成。

**在批量执行工单之外，错了三次就停。** 别试第四第五次。扔掉，写一句话：*当我输入 ___，我期望 ___，但得到 ___*。写不出来？那不是 bug，是需求没对上：`/refocus` 或者 `/grill-with-docs`。写得出来？先把它变成一个失败的测试。

**第一次来？** 空仓库里敲 `/vibe`。它给你一张 First run 卡片，九步带你把闭环走一遍，每步都跟你对一下。

## 上游更新

2026-10-06 已同步 Matt Pocock 的 `v1.3.1`，对应提交 `4588b32`。继承的工具集现在使用 `GLOSSARY.md` / `GLOSSARY-MAP.md`，仍支持现有项目配置的 `CONTEXT.md` 来源。`implement-spec`、`pr`、`retro` 已转为正式 skill，并加入插件。上游已移除 `resolving-merge-conflicts`，其源码保留在不发布的归档中。[同步记录](./.agents/upstream-sync.md)说明范围和保留的分支行为。

新开发优先走 `/to-plan` → `/to-tickets`。批准后，`/implement-spec` 用单独的 worktree 并行推进互不阻塞的工作。`/retro` 复盘会话，`/pr` 写 PR 正文。`/vibe` 带你走下一步，`/askcat` 解释已经安装的工具。

## 快速开始

### 1. 拿到 skill

<details>
<summary><strong>直接 clone，哪个 agent 都行(Claude Code、Codex、Pi)</strong></summary>

```bash
git clone https://github.com/awangs1986/catskills.git
cd catskills
scripts/link-skills.sh
```

这一步给每个 skill 建软链，连到 `~/.claude/skills`、`~/.agents/skills` 和 `~/.pi/agent/skills`，以后 `git pull` 一下拉三处全更新。每个 skill 都不挑 agent：没有 Claude 专属的工具名，Claude Code 的 frontmatter 和 Codex 的 `agents/openai.yaml` 都带着。文里的 `/clear` 和 `/compact`，就是你的 agent 里"开新窗口"和"压缩当前会话"，名字可能不一样。

</details>

<details>
<summary><strong>Codex 这些 agent 可以用 skills.sh 装</strong></summary>

```bash
npx skills@latest add awangs1986/catskills
```

挑你要的 skill，再挑装到哪个 agent 上。**`setup-cat-skills` 和 `vibe` 一定要装。** 文件直接放进你的项目，就是普通文件；想更新跑 `npx skills update`。

</details>

<details>
<summary><strong>Claude Code 可以当插件装</strong></summary>

这个 fork 没进官方市场。先把它加成一个市场，再装：

```
/plugin marketplace add awangs1986/catskills
/plugin install cat-skills@awangs1986
```

`claude plugins install mattpocock-skills`(官方那个)装的是 Matt 的原版，没有猫咪 Skills 加的东西；两个都装，上游 skill 会出现两遍，二选一就行。

</details>

### 2. 选择初始化方式

**快速本地开发**

```text
/setup-cat-skills quick
/to-tickets <已商定的任务或方案>
/implement-spec <已批准的工单或方案路径>
```

初始化时按需创建 `docs/agents/issue-tracker.md` 这一个文件。每张批准的工单默认单独保存在 `.scratch/<change>/issues/`。开发时仓库需要有一次基础提交，每张进行中的票使用独立的 Git worktree，进度统一写回原工作区。已有批准的票就跳过拆票。

**完整配置**

```
/setup-cat-skills
/setup-feedback-loops
```

第一条命令先和你确认工单系统和文档配置，再更新项目指令。第二条命令配置反馈回路。

### 3. 敲 `/vibe`

```
/vibe                       → 上次做到哪，现在走哪条道
/vibe add CSV export        → 一张路线卡：车道、下一条命令、然后干啥
/tell-a-story               → 你讲产品故事，逐字保存原文
/match-story                → 检查故事是否完整，再按你的意愿讨论技术路线
/askcat                     → 一只猫把装好的 skill 全讲一遍
```

要记的就这几行。别的命令，`/vibe` 会在该用的时候告诉你。

## 认识这些猫

七只猫，七种花色，各管闭环里的一摊。新增的三花猫负责 `/tell-a-story`，先把产品体验讲明白。点击猫咪可以看大图；`/askcat` 则把整套 skill 讲成一个网页导览。

<table width="100%">
  <tr>
    <td align="center" width="25%"><a href="./docs/engineering/poster/cats/cat_teacher.png"><img src="./docs/engineering/poster/cats/cat_teacher.png" width="120" alt="戴圆眼镜、拿教鞭的橘白老师猫"></a><br><strong>老师</strong><br><sub>橘白</sub><br><sub><code>/vibe</code><br><code>/askcat</code></sub></td>
    <td align="center" width="25%"><a href="./docs/engineering/poster/cats/cat_storyteller.png"><img src="./docs/engineering/poster/cats/cat_storyteller.png" width="120" alt="捧着紫色故事书的三花猫"></a><br><strong>讲故事的</strong><br><sub>三花</sub><br><sub><code>/tell-a-story</code></sub></td>
    <td align="center" width="25%"><a href="./docs/engineering/poster/cats/cat_clipboard.png"><img src="./docs/engineering/poster/cats/cat_clipboard.png" width="120" alt="拿着薄荷绿板夹的黑白奶牛猫"></a><br><strong>检查员</strong><br><sub>黑白奶牛</sub><br><sub><code>verify</code><br><code>test-audit</code></sub></td>
    <td align="center" width="25%"><a href="./docs/engineering/poster/cats/cat_detective.png"><img src="./docs/engineering/poster/cats/cat_detective.png" width="120" alt="拿放大镜的银灰虎斑侦探猫"></a><br><strong>侦探</strong><br><sub>银灰虎斑</sub><br><sub><code>diagnosing-bugs</code></sub></td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td align="center" width="33%"><a href="./docs/engineering/poster/cats/cat_shield.png"><img src="./docs/engineering/poster/cats/cat_shield.png" width="120" alt="举着青绿色盾牌的棕虎斑卫士猫"></a><br><strong>卫士</strong><br><sub>棕虎斑</sub><br><sub><code>code-review</code><br><code>security-review</code></sub></td>
    <td align="center" width="33%"><a href="./docs/engineering/poster/cats/cat_broom.png"><img src="./docs/engineering/poster/cats/cat_broom.png" width="120" alt="戴淡紫头巾、拿扫帚的暹罗猫"></a><br><strong>清扫工</strong><br><sub>暹罗</sub><br><sub><code>improve-codebase-architecture</code></sub></td>
    <td align="center" width="33%"><a href="./docs/engineering/poster/cats/cat_dizzy.png"><img src="./docs/engineering/poster/cats/cat_dizzy.png" width="120" alt="头顶绕着小星星的蓝灰杏色玳瑁猫"></a><br><strong>找不着北的</strong><br><sub>浅色玳瑁</sub><br><sub><code>refocus</code><br><code>handoff</code><br><code>takeover</code></sub></td>
  </tr>
</table>

- **老师**认路。不想动脑子就敲 `/vibe`；想一页看懂整套东西就敲 `/askcat`。
- **讲故事的三花猫**听你讲故事，追问关键缺口，将你的原话保存为确认过的 `story.md`，不改写。
- **检查员**不信绿色。`verify` 把应用跑起来，一条条过验收，每条结论一张截图；`test-audit` 把测试翻译成业务话，再故意改坏代码，看测试是真报警还是装睡。
- **侦探**不瞎猜。`diagnosing-bugs` 拿不到变红的命令就不开口，拿到了才按六步往下走。
- **卫士**把 diff 看两遍，一遍看规范，一遍看约定的行为；改动碰到网上够得着的地方，就把安全清单带上。
- **清扫工**隔几天来一趟。`improve-codebase-architecture` 专门找"改一处跳七个文件"的模块，揪一个出来跟你一起修。
- **找不着北的那只**帮你找回工作进度。`refocus` 核对相关原文，`handoff` 准备交接，`takeover` 在新会话里恢复工作。

## 这个分支新增了什么

这个分支提供 43 个技能，其中以下 16 个是我们新增的。

| Skill | 为什么原来缺它 |
| --- | --- |
| [`fresh-agent`](./skills/engineering/fresh-agent/SKILL.md) | 精简长期维护后变臃肿的 AGENTS.md：清理有证据表明已过时的内容、合并重复规则、整理结构，保留有效约束和审批要求。 |
| [`to-plan`](./skills/engineering/to-plan/SKILL.md) | 从每条需求的来源追踪到设计、验收证据和拆票指导。分别标明哪个修订有效、哪些工作已就绪。查看[覆盖审计示例](./docs/examples/plan-coverage.md)。 |
| [`fresh-code`](./skills/engineering/fresh-code/SKILL.md) | 用新模型重查长期未改的功能，区分可复现的错误、具体改进和待验证的疑点。把选中的编号交给 `/to-plan`。 |
| [`fresh-spec`](./skills/engineering/fresh-spec/SKILL.md) | 对照当前代码更新过时 spec，提供来源证据，保留未实现需求并标明尚未解决的差异。 |
| [`vibe`](./skills/engineering/vibe/SKILL.md) | 上游有个 `ask-matt`，二十七个 skill 全覆盖的路由器。一个人用不了那么多，这里换成一张小地图：每个岔路都有默认走法，再加一张 First run 卡片，和一段"隔两周回来，上次做到哪" |
| [`tell-a-story`](./skills/engineering/tell-a-story/SKILL.md) | 记录用户原文中的产品体验、约束、技术构想及心智模型，不改写；保存确认过的故事供验收使用 |
| [`match-story`](./skills/engineering/match-story/SKILL.md) | 检查故事能否进入规划，不重复询问已确定的内容。可选讨论技术路线，并核对是否符合故事。 |
| [`setup-feedback-loops`](./skills/engineering/setup-feedback-loops/SKILL.md) | `tdd` 要跑测试，`verify` 要起应用，`diagnosing-bugs` 要读日志。原来没人管这些东西接没接好，更没人证明它们真会报警 |
| [`verify`](./skills/engineering/verify/SKILL.md) | 测试全绿，应用不一定能用。总得有人把它跑起来，拿着证据一条条对验收标准 |
| [`test-audit`](./skills/engineering/test-audit/SKILL.md) | agent 写的测试，写出来就是过的。翻译成业务话、再拿变异体去捅一捅，是不懂测试的人唯一能做的检查 |
| [`security-review`](./skills/engineering/security-review/SKILL.md) | 个人项目上线，翻来覆去就是那五个安全坑。它是 `code-review` 里按条件触发的第三个检查 |
| [`story-verify`](./skills/engineering/story-verify/SKILL.md) | 即使工单全部通过，也能单独对照原始故事核实用户体验。 |
| [`refocus`](./skills/engineering/refocus/SKILL.md) | 插话或上下文丢失后，找回当前任务和继续工作的起点。 |
| [`takeover`](./skills/productivity/takeover/SKILL.md) | `handoff` 指望旧会话还活着、还配合。`takeover` 是另一头：拿着导出、ID、URL 或 handoff 文件也能接上，对完再动手 |
| [`askcat`](./skills/productivity/askcat/SKILL.md) | 拿 `teach` 来讲这套 skill 自己：一个 HTML 页面，装了的 skill 全在里面，大白话，有猫 |
| [`cattytest`](./skills/engineering/cattytest/SKILL.md) | agent 设的检查，查的都是它*以为*的东西；它理解错了，检查照样全绿。这场访谈站在你这边，专门设计查你*想要*的东西：苹果在没在篮子里，而不是测试绿没绿 |

另外还有几处整个仓库通用的改动：

- **`implement-spec` 是推荐的实现闭环。** 当前方案与已批准的工单 → 并行 `tdd` → 集成 → `verify` → `test-audit` → `code-review`（含条件式安全审查）→ tracker 收尾 → Checks run 台账。验收失败和存活变异体回到红测试修复。
- **所有 Skill 都用温柔、自然的口吻。** 像一位耐心、细心的女秘书，少些机械感；对话的每段末尾带一个“喵！”。代码、命令、引用、表格和正式产物保持原样，验收和确认也不会放松。规则随每个 Skill 独立安装，并写入初始化配置；[统一语气规范](./.agents/conversation-style.md) 和自动校验负责防止漏掉。
- **路由和导览会检查是否漏项。** `/vibe` 逐项覆盖正式 Skill，不把讲故事、导览或会话恢复拦在初始化之前；`/askcat` 按实际文件去重，核对卡片和选择器，不再依赖旧数量或固定清单。
- **每个 skill 都不挑 agent(宿主中立)。** 到处都没有 Claude 专属的工具名。skill 里写的都是 *Invoke the "X" skill*：Claude Code 里是 Skill 工具，Codex 里是 skill 引用，Pi 这些里就是"去读那个 SKILL.md"(见 [`.agents/invocation.md`](./.agents/invocation.md))。
- **skill 用英文写，agent 用你的话回。** 没有 skill 写死输出语言。`setup-cat-skills` 的完整向导会往你的 `CLAUDE.md` / `AGENTS.md` 里加一条语言规矩：用户说啥话就回啥话，名字、命令、路径不动。
- **手册和海报。** [`WORKFLOW.md`](./skills/engineering/vibe/WORKFLOW.md) 是完整版：整套 skill、四条车道、上下文规矩、这套流程里的 git、项目长大了咋办，外加两个从头到尾的例子。上面的海报是同一份东西的一页纸版。

## 致谢与许可

这个仓库基于 [Matt Pocock](https://www.aihero.dev) 的 [mattpocock/skills](https://github.com/mattpocock/skills)，最初从 v1.2.3 分叉，已同步至 v1.3.1（4588b32）。继承的 27 个技能包括改造为 `/setup-cat-skills` 的项目配置流程。本仓库新增了 16 个技能、猫咪形象、手册和工作流海报。

`fresh-code` 的设计借鉴了 [shadcn/improve](https://github.com/shadcn/improve) 的规划流程、[modernize-audit](https://github.com/charlesjones-dev/ai-agent-plugins/tree/main/plugins/ai-modernize) 的审查维度，以及 [QA Bug Hunter](https://github.com/MartinHar/qa-bug-hunter) 的复现方法。

MIT 许可，跟上游一样。原来的版权声明还在 [`LICENSE`](./LICENSE) 里。 Askcat 内嵌的两字形语气词字体来自 Noto Sans SC，保留 [SIL OFL 1.1 许可](./skills/productivity/askcat/assets/OFL.txt)，生成的 HTML 里也附有该许可。

## 参考：全部 skill

只按一个标准分：谁能叫它。**用户调用**的 skill，你敲了才动(比如 `/grill-me`)，负责串流程。**模型调用**的 skill，你能敲，agent 碰到合适的活也会自己用，里面是反复用的固定做法。用户调用的 skill 能叫模型调用的 skill，但不能叫另一个用户调用的 skill。

skill 本身英文写的，下面是中文说明，名字命令跟英文版一样。

### 工程（Engineering）

天天写代码用的 skill。

**用户调用**

- **[retro](./skills/engineering/retro/SKILL.md)**：复盘一次编码会话，提出 agent 工作环境的改进建议：导航、自动检查、规范、工具和指令质量。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**：推荐用来执行方案和已批准工单的入口。按依赖关系并行执行就绪 tickets，合入一个集成分支，完成运行验证、测试审计、代码审查和 tracker 收尾，给出检查台账。
- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**：拿不准用哪个 skill、走哪条流程，就问它。管着仓库里所有能敲的 skill 的路由器。
- **[vibe](./skills/engineering/vibe/SKILL.md)**：一个人的调度：看你走四条道里的哪条(build、fix、review、tidy)，活有多大，下一条敲啥。整张地图里专给一个人挑出来的那部分。
- **[tell-a-story](./skills/engineering/tell-a-story/SKILL.md)** 在你确认后逐字保存原始故事，主动问一次是否继续用 `/match-story` 检查。
- **[match-story](./skills/engineering/match-story/SKILL.md)** 检查故事是否完整，只邀请一次讨论技术路线，将确定的决策、可调整的建议和仍受阻的范围分别交给规划阶段。
- **[refocus](./skills/engineering/refocus/SKILL.md)** 插话或压缩后，沿已有索引核对当前任务和进度，保留待议话题，确认从哪里继续。没有索引也能用。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)** 只追问会改变结果或验收方式的决定。把长期有效的术语和难以撤销的决定记进术语表和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：issue 按分诊角色的状态机往下走。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**：扫一遍代码库，找值得加深的模块，出一份看得懂的 HTML 报告，你挑一个，它追着你问到底。
- **[setup-cat-skills](./skills/engineering/setup-cat-skills/SKILL.md)** 支持完整配置项目索引与工单系统、快速本地开发和单独重建索引。
- **[setup-feedback-loops](./skills/engineering/setup-feedback-loops/SKILL.md)**：把别的 skill 要用的反馈回路(typecheck、lint、测试、格式化、冒烟测试、开发日志、浏览器、pre-commit 门禁)接好，每条都亲手弄红一次，命令记到 `docs/agents/feedback-loops.md`。每个仓库跑一次，换技术栈再跑。
- **[to-plan](./skills/engineering/to-plan/SKILL.md)** 编写可独立使用的开发方案。已有索引时会读取并维护对应条目。小项目可以只用一份方案。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)** 按需发布传统规格文档。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)** 对照当前方案检查工单有没有漏掉承诺或擅自增加要求。Agent 自行复核依赖和测试边界。你只需决定是否按这个粒度发布。
- **[implement](./skills/engineering/implement/SKILL.md)**：兼容旧调用；新开发优先使用 `/implement-spec`。
- **[cattytest](./skills/engineering/cattytest/SKILL.md)**：站在你这边设计测试，证明软件干的是你想要的事：真人做啥操作、拿啥数据、完事之后世界上啥必须成立。跟 agent 自己的门禁两码事。最后交一张测试表，`verify` 照着走，你自己上手跑也行。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：活太大，一个会话装不下：先在 issue tracker 上铺一张决策 ticket 的地图，一个一个解，解到去目的地的路清楚为止。

**模型调用**

- **[pr](./skills/engineering/pr/SKILL.md)**：整理简洁的 PR 正文：用图示说明变化，提供前后证据，并说明合并的可逆性和影响范围。
- **[fresh-agent](./skills/engineering/fresh-agent/SKILL.md)**：精简长期维护后变臃肿的 AGENTS.md：清理有证据表明已过时的内容、合并重复规则、整理结构，保留有效约束和审批要求。
- **[fresh-code](./skills/engineering/fresh-code/SKILL.md)** 复查存量代码，复现错误，按价值排列改进建议，供后续规划。
- **[fresh-spec](./skills/engineering/fresh-spec/SKILL.md)**：对照当前代码更新过时 spec，提供来源证据，保留未实现需求并标明尚未解决的差异。
- **[prototype](./skills/engineering/prototype/SKILL.md)**：拿一次性的原型回答设计问题：状态逻辑问题给一个能点的 HTML 单文件，UI 问题给同一路由下几个长得完全不一样的版本随便切。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**：专治难缠 bug 和性能倒退，固定六步：先造一条碰到这个 bug 就变红的命令 → 缩小范围 → 列假设 → 加日志 → 修 → 回归测试。
- **[research](./skills/engineering/research/SKILL.md)**：碰到要查真凭实据的问题(库、API)，对照一手来源查，后台跑，结论写成带引用的 Markdown 存仓库里。
- **[tdd](./skills/engineering/tdd/SKILL.md)**：红绿重构的测试驱动：做功能、修 bug，一次只切一小片。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**：主动打磨领域模型：术语拿词汇表较真，边界情况往死里试，`GLOSSARY.md` 和 ADR 当场更新。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**：设计深模块的共用做法和说法：接口小，里面藏的活多，放在干净的接缝上，对着接口就能测。
- **[story-verify](./skills/engineering/story-verify/SKILL.md)** 随时对照确认过的原始故事检查实际体验。只读现有证据，在对话里报告偏差和未验证项。
- **[verify](./skills/engineering/verify/SKILL.md)** 实际运行产品，按验收条件收集证据。技术结果和故事验收分开报告。
- **[security-review](./skills/engineering/security-review/SKILL.md)**：专查个人项目最容易带上线的五种安全问题：打进包里的密钥、没按记录做鉴权的路由、没验过的输入、绕过 RLS 的数据访问、没审计过的依赖。`code-review` 里按条件触发的第三个检查。
- **[test-audit](./skills/engineering/test-audit/SKILL.md)**：这次改动的测试，是真在保护业务逻辑，还是只会绿？每条测试翻译成懂业务的人看得懂的大白话，挨个对到验收标准上，再故意改坏几处逻辑看测试叫不叫。`implement-spec` 跑完 `verify` 就叫它。
- **[code-review](./skills/engineering/code-review/SKILL.md)** 让两个 agent 并行审查 diff，一个看代码规范，另一个对照当前方案、工单或规格核对行为。
- **[wizard](./skills/engineering/wizard/SKILL.md)**：生成一个 bash 交互向导，陪人走完必须人动手的事：开基础设施、配凭据和 CI 密钥、在没见过的第三方控制台里点点点、跑一次性迁移和切换。

### 效率（Productivity）

通用工具，不只管写代码。

**用户调用**

- **[askcat](./skills/productivity/askcat/SKILL.md)**：生成一个 HTML 页面，一只卡通猫把装好的 skill 挨个讲明白：干啥的、啥时候敲、跑顺了长啥样，再加个"我该用哪个"小测试和一张第一次跑的清单。说你的话。
- **[grill-me](./skills/productivity/grill-me/SKILL.md)**：耐心地聊透你的计划，逐轮厘清设计树上的每个岔路。
- **[handoff](./skills/productivity/handoff/SKILL.md)** 把已有决定、资料的用途和位置、当前进度和下一步带到新会话。只有对话也能交接。
- **[takeover](./skills/productivity/takeover/SKILL.md)** 从记录还原约定，对照现有资料和实际成果核实进度，等你确认后再继续。没有规划文档也可以接手。
- **[teach](./skills/productivity/teach/SKILL.md)**：连着几个会话教你点新东西，拿当前目录记进度。
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**：有些决定你自己拍不了板：整理成 Markdown 问卷发给能拍板的人，异步填或者开会一起填。它问你的是"这问卷咋发"(发给谁、要拿回啥)，不问问题本身。
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**：哪句没听懂，当场敲它。agent 补上你缺的那块上下文，用大白话、你的话、你 `GLOSSARY.md` 里的词重讲一遍。

**模型调用**

- **[grilling](./skills/productivity/grilling/SKILL.md)**：耐心、细致的访谈方法：逐轮厘清计划、决定和想法，直到设计树上的每个岔路都有答案。`grill-me`、`grill-with-docs`、`triage`、`wayfinder` 和 `improve-codebase-architecture` 用的都是它。
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**：教 agent 写它看的东西：skill、AGENTS.md/CLAUDE.md，还有所有 agent 会顺着链接摸过来的文档。
