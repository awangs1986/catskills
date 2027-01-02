<p align="center">
  <strong>BASED ON <a href="https://github.com/mattpocock/skills">MATT POCOCK'S SKILLS</a></strong>
  <a href="https://github.com/mattpocock/skills/commit/4588b32ecab9ecc9fc8cc6b6c5e7d675b6004b0d">v1.3.1</a> ·
  <a href="./README.md">English</a> | <strong>简体中文</strong> ·
  <a href="#猫咪-skills-做什么">流程与设计思路</a> ·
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
| 05 | [`/to-plan`](./skills/engineering/to-plan/SKILL.md) | 把设计和验收依据写进 `plan.md`，就绪的本地工作还可配套生成功能清单。 |
| 06 | 工单项目用 [`/to-tickets`](./skills/engineering/to-tickets/SKILL.md) | 按方案拆票，批准后才发布。使用功能清单时跳过这一步。 |
| 07 | [`/implement-spec`](./skills/engineering/implement-spec/SKILL.md) | 交给它功能清单或已批准的工单，启动一次即可按依赖推进。 |
| 08 | 技术验收 | 跑测试，用 [`verify`](./skills/engineering/verify/SKILL.md) 验证实际行为，检查测试覆盖并审查代码。 |
| 09 | 原始故事验收 · [`/story-verify`](./skills/engineering/story-verify/SKILL.md) | 对照你确认过的原话和实际证据核实体验。这个只读检查随时可以单独跑。 |
| 10 | 更新交付状态 | 记录清单验收证据或关闭通过的工单，列出还没实现或缺少证据的部分。 |
| 11 | 下一轮迭代 | 体验变了就回到故事。先更新方案，再更新清单或工单。 |

</details>

猫咪 Skills 是一套适合个人开发者和 Agent 协作的 Vibe Coding 工作流。换个会话，也能接着上次的产品设计、技术决策和验收记录往下做。它适用于 Codex、Pi、Claude Code 和其他能读取 `SKILL.md` 的 Agent。

<p align="center">
  <a href="#猫咪-skills-做什么">设计思路</a> ·
  <a href="#从故事到交付">完整开发流程</a> ·
  <a href="#工作流一览">四条开发路线</a> ·
  <a href="#认识这些猫">认识这些猫</a> ·
  <a href="#参考全部-skill">全部 skill</a>
</p>

## 猫咪 Skills 做什么

假设你这样描述一个小工具的用途。

> 我希望每晚自动把项目备份到另一块硬盘。哪天这台电脑坏了，我能在新电脑上恢复最近一次可用的备份，接着干活。

几周后，工单全关了，测试也都通过了。你换了台电脑，点「恢复」，屏幕上却写着「请在原电脑上确认」。这时才发现，大家一直在验证备份有没有写成功，没人验证原电脑坏了以后怎么办。

**我们设计这套工作流，就是想在你真正需要恢复备份之前发现这个问题。** 当 Agent 写方案、写代码、再写测试时，最初理解错的一句话，可能一路通过所有检查。所以我们保留你的原话，最后直接拿它和实际使用结果对照。

你负责讲清想要的结果，决定哪些取舍能接受。Agent 负责读代码、查证技术方案、拆分工作、实现和收集证据。中途即使换了模型，双方仍然有四份可以核对的记录。

| 要回答的问题 | 看哪里 | 为什么分开 |
| --- | --- | --- |
| 用户当初想完成什么？ | 确认过的 `story.md` 和后续更正 | 拆票时漏掉了「原电脑坏了」，验收时仍能找回这句话。 |
| 这一轮约定做什么、怎么做？ | 当前有效的 `plan.md` | 把产品设计、架构、明确约束和可调整的实现办法分开，新会话能直接接手。 |
| 哪些工作获准执行，谁在等谁？ | 功能清单或已批准的工单及其依赖 | 可以并行的工作不必排队。列表顺序也不会变成先决条件。 |
| 成品实际做到了什么？ | 对应版本的运行证据和 `Checks run` 记录 | 代码合入、测试通过和用户能完成任务，是三个可以分别核实的结果。 |

这套分工建立在 [Matt Pocock 的 Skills](https://github.com/mattpocock/skills) 之上。我们把其中的测试驱动开发、领域建模和代码审查串进个人开发流程，加上原始故事验收和跨会话交接。感谢 [Matt](https://www.aihero.dev) 的工作，也可以通过[他的通讯](https://www.aihero.dev/s/skills-newsletter)了解上游设计。

## 从故事到交付

下面沿用备份的例子，走一遍首页图里的 FULL 路线。**可以从已经谈妥的那一步接着做。** 小改动、现有方案和已有工单各有[更短的入口](#工作流一览)。

### 01 先决定项目需要记住什么

运行 [`/setup-cat-skills`](./skills/engineering/setup-cat-skills/SKILL.md)，默认选中 A，等你选择后再继续。**FULL 和 QUICK 决定资料怎么存。每次改动该走几步，取决于这次工作的复杂度。**

- **A · FULL** 适合持续迭代。你审阅并批准配置后，Agent 设置工单系统、领域文档指引和项目索引。默认从仓库根目录的 `AGENTS.md` 或同类指令文件指向 `docs/plans/index.md`。几个月后，可以沿索引查到哪些方案仍有效、哪份替代了哪份、各自关联哪些故事、架构决定和工单。
- **B · QUICK** 适合一两轮能做完的本地任务。`/setup-cat-skills quick` 复用现有的兼容配置，缺少时只创建 `docs/agents/issue-tracker.md`。工单等批准后才写，Git worktree 等执行时才建。小项目可以一直没有索引。
- **旧项目补索引** 用 `/setup-cat-skills rebuild`。你审阅并批准变更后，Agent 只修复索引和入口，保留原有工单系统、人工备注和可查证的历史。

讲故事、写方案和预览工单都可以先做。发布工单或执行工单时才需要工单配置。项目还缺少可靠的构建、测试和运行命令时，可以用 [`/setup-feedback-loops`](./skills/engineering/setup-feedback-loops/SKILL.md) 配好，并验证这些检查真的能发现错误。

### 02–04 先听你讲完，再补影响结果的缺口

[`/tell-a-story`](./skills/engineering/tell-a-story/SKILL.md) 让你用自己的话讲。Agent 整理条目、记录简短回答对应的问题，等你确认后逐字保存原文。以后改主意，只更新受影响的部分，保留更正记录。即使后来的技术方案只写了「备份成功」，也还能查到「电脑坏了也能恢复」这层原意。

保存后，如果你还没选定下一步，Agent 会主动问一次是否继续用 [`/match-story`](./skills/engineering/match-story/SKILL.md)。它检查三个问题。用户从哪里开始，最后能不能完成目标？在现有条件下做得到吗？怎样看出它真的做到了？三点都清楚了，就停止追问。

如果只提到「备份」，恢复时能否使用旧电脑会影响产品设计，值得问。上面的故事已经说清楚了这一点，Agent 就该继续。能独立推进的部分先进入方案，仍有疑问的部分保留编号和原因。

**技术讨论可跳过。** 只要有已确认、可规划的工作，`/match-story` 就可以邀请你讨论一次技术路线。愿意就从整体谈到细节，每个选择都要符合故事。也可以把技术选型交给 Agent，直接进入规划。

### 05 把决定写成另一位 Agent 能独立读懂的方案

[`/to-plan`](./skills/engineering/to-plan/SKILL.md) 先对照原始约定、当前代码和已有架构决定。重要选型会调研成熟实现，优先复用合适的能力。方案把每项承诺的来源、稳定编号、实现路径、验收条件和拆票依据放在一起。另一个 Agent 只拿到 `plan.md`，也能起草工单。

比如，把「每晚自动备份」记为 `REQ-01`，把「不用原电脑也能恢复」记为 `REQ-02`。即使接下来十轮对话都在讨论定时任务，Agent 仍要交代 `REQ-02` 的去向。恢复这一项要验到你能打开项目、接着工作才算完成。

**架构要能约束下一次改动。** 假如方案约定由同一个模块判断哪份备份可恢复，后来增加命令行入口，就要验证它也遵循这个判断。即使图形界面和命令行今天选中了同一个文件，也要查清有没有入口自己复制了一份规则。否则下次修复时，另一份很可能跟不上。职责、依赖或状态归属变化时，方案用 Mermaid 图标出模块关系，并链接相关架构决定。

**每多一层防护，都要说得清它解决了什么问题。** 先查真实风险、已有保障和剩余缺口，再看正常使用和恢复要付出什么代价。同一个猜测写进了代码、测试和文档，也不会因此多出两份证据。保留必要保护，同时找出能让用户在旧电脑损坏后恢复的办法。

方案分开记录「哪个版本有效」和「哪些工作已经就绪」。只有当前有效方案里就绪的部分才进入清单或工单。新草稿不会自动取代旧方案，暂时受阻的承诺仍会列在覆盖检查里。已有索引且有写入权限时，保存方案会更新相关条目。没有索引也能保存方案和清单。[查看覆盖检查示例](./docs/examples/plan-coverage.md)

**同一范围只维护一份执行记录。** 本地项目保存含有就绪工作的有效方案时，会调用已安装的 [`/to-list`](./skills/engineering/to-list/SKILL.md) 生成或更新 `feature_list.json`，保留仍然有效的证据。只要方案时可以明确说明。已选择工单、项目要求工单或已有活跃工单时，沿用下方的工单路线。

有对应当前方案的清单时，直接用 `/implement-spec .scratch/backup/feature_list.json`。每项首次合入时分别报告已集成和已验证数量。合入后中断的任务可以从缺失的验收继续。清单指向旧版方案时，先同步清单再执行。

### 06 使用工单时，每张工单都要能独立演示

[`/to-tickets`](./skills/engineering/to-tickets/SKILL.md) 按可观察的结果拆分工作。假设备份格式已经约定好，而且有一份兼容的样本，同一个故事就可以这样拆。

| 工单 | 怎样证明做到了 | 直接依赖 |
| --- | --- | --- |
| 01 自动备份（`REQ-01`） | 到了约定时间，无需手动操作，目标盘出现可读的副本。 | 无 |
| 02 换机恢复（`REQ-02`） | 用样本在新电脑上恢复项目，原电脑全程不可用。 | 无，样本已具备 |
| 03 从备份到继续工作（两项一起验证） | 取 01 实际生成的最近可用副本，用 02 恢复，在新电脑上打开项目继续工作。 | 01 的产物和 02 的恢复能力 |

前两张能独立验证，第三张专门抓「各自都能用，接起来却不行」的问题。Agent 会对照方案检查有没有漏掉早先的承诺、擅自增加条件或写错前置依赖，并选好从哪里观察结果。你通常只需判断拆得是否合适、是否批准发布。预览不会写入工单系统。

### 07 启动一次就能跑整份清单或整组已批准的工单

`/implement-spec .scratch/backup/plan.md` 是这个例子的执行入口。把路径换成实际方案路径即可。[`/implement-spec`](./skills/engineering/implement-spec/SKILL.md) 可以直接读方案，也兼容已有的有效 spec。只有需要单独发布规格时才用 [`/to-spec`](./skills/engineering/to-spec/SKILL.md)。

协调 Agent 保留完整依赖关系和进度。各张就绪工单在独立的 Git worktree 中开发，条件允许时并行，否则依次进行。每次先用 [`tdd`](./skills/engineering/tdd/SKILL.md) 写出能暴露问题的失败测试，再完成最小改动。合入同一个集成分支前，检查受影响的入口是否仍遵守架构决定。

- 每张工单首次合入就单独报告进度。例如 01 和 02 合入时显示 `已集成 2/3`，这时 03 可以开始。修复不会重复计数，最终验收仍待完成。
- 默认在同一障碍上连续三次尝试没有实质进展时，检查还有谁依赖它。只有能安全隔离、且剩余工单都不需要它的任务才会跳过。它仍在总数里，也保持未关闭。
- 如果后续工作依赖它，或者无法确认影响范围，就暂停整轮，保留现场，报告阻塞链、尝试过的办法和下一步。仍有跳过或受阻的工单时，只报告部分完成。

### 08–10 分开回答「代码能用吗」和「用户做得到吗」

**技术验收**检查集成后的版本。除了类型检查和完整测试，Agent 还会做以下工作。

| 检查 | 它回答什么问题 |
| --- | --- |
| [`verify`](./skills/engineering/verify/SKILL.md) | 真正跑起来，从用户或调用方的入口操作。截图、命令输出或响应能证明什么？ |
| [`test-audit`](./skills/engineering/test-audit/SKILL.md) | 测试究竟保证了哪些业务规则？故意改坏关键逻辑，测试能发现吗？读一遍 `Claims` 清单，能发现代码和测试共同误解的需求。 |
| [`code-review`](./skills/engineering/code-review/SKILL.md) | 合并起来的改动是否遵守约定、代码规范和架构边界？涉及权限、路由、数据访问、环境变量或依赖时，还会触发 [`security-review`](./skills/engineering/security-review/SKILL.md)。 |

**原始故事验收**另给结论。有确认过的故事时，`verify` 会把已有观察交给 [`/story-verify`](./skills/engineering/story-verify/SKILL.md)，直接核对故事原文和更正。你随时也能单独运行它。它只读已有证据，只在对话中汇报，不启动应用、不改文件、不关票。

回到备份的例子。自动备份成功，可以判为 `MATCH`。换机恢复要求已经损坏的原电脑确认，判为 `DRIFT`。如果根本没试过换机，又没有可用证据，这一项就判为 `UNVERIFIABLE`。明确排在后面、尚未做完的工作记为 `PENDING`。同一轮可以同时出现几种结果。

**交付按证据收尾。** 真实缺陷回到失败测试，修复后在最新集成版本复查。重复出现的加固建议仍需要独立依据。协调 Agent 在 `Checks run` 里记录已验证项、未验证项和阻塞原因，只关闭验收通过的工作。推送、发 PR、合入默认分支仍按项目授权执行。没有使用故事的任务按原有技术标准验收。

### 11 下一轮从最早出现偏差的地方继续

| 发现的问题 | 回到哪里 |
| --- | --- |
| 用户想要的体验变了 | 确认受影响的故事条目，再更新方案和相关工单。 |
| 故事写了换机恢复，方案里却只有备份 | 回到 `/to-plan` 补上被遗漏的结果和验收条件，再核对工单。 |
| 方案正确，工单漏了换机恢复 | 用 `/to-tickets` 补齐缺口，保留已有工单和已验收工作。 |
| 工单写清楚了，实际恢复仍然失败 | 在授权范围内修复代码，重新收集证据。保留原来的验收标准。 |

回到最初的故事。原电脑始终关着，你在新电脑上恢复最近一次可用的备份，打开项目，接着干活。到这一刻，才有了这个工具确实帮到你的证据。

同一项工作继续修订时，保留需求编号、修订原因和仍然有效的证据。一个方案已完整交付或被取代后，就作为历史参考。下一轮新需求建立自己的方案，并引用仍有效的约定。这样，换了模型也能分清当时为何这样做、今天还有哪些约束。

## 工作流一览

不确定下一步做什么，就在项目里运行 [`/vibe`](./skills/engineering/vibe/SKILL.md)，也可以在命令后面直接说目标。它会查看相关文件，告诉你当前路线、下一条命令、接下来会发生什么，以及是否需要换会话。已有工单在执行时，直接输入 `/vibe` 会先帮你找回进度。标为「用户调用」的步骤需要你亲自输入指令。

`/implement-spec` 启动后，尽量保留负责协调的会话。它要跟踪整组工单的方案、进度和验收结果。中途可以插问别的问题，原任务的范围保持不变。

| 现在要做的事 | 从这里进入 | 为什么这样走 |
| --- | --- | --- |
| Build · 做功能 | 体验没讲清楚用 `/tell-a-story`。已经谈妥就进 `/to-plan`，要发布工单用 `/to-tickets`，已有当前清单或获批工单就用 `/implement-spec`。 | 前面的决定仍然有效，就不用再做一次访谈。 |
| Fix · 修故障 | 原因明确就用 `tdd` 写回归测试。原因不明或问题偶发，用 [`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md) 先找到可靠的复现办法。 | 一个能反复观察到的失败，能帮你判断修复是否真的有效。 |
| Review · 审改动 | 用 `/code-review main` 对照基线检查整个分支。需要 PR 正文时用 [`/pr`](./skills/engineering/pr/SKILL.md)。 | 单张工单都正确，合起来仍可能违反同一条约定。 |
| Tidy · 降低维护成本 | 一个小改动总要动很多模块，用 [`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 找出原因，挑选值得改的地方。 | 先找出哪些职责纠缠在一起，再决定是否值得重构。 |

**Build 只走需要的步骤。** 采用 FULL 配置的长期项目也会有小改动。

- **S** 能用一句话说清行为和验收办法。直接要求先写测试、再实现，用户可见的结果再实际走一遍。
- **M** 能在一次会话里完成，但有设计选择。简短方案和一张工单就可能足够。
- **L** 跨多次会话。保留方案、依赖和证据，让新的 Agent 能独立接手。如果目标清楚但许多决定还没做，可以用 [`/wayfinder`](./skills/engineering/wayfinder/SKILL.md) 逐个梳理。

### 会话中断或方向跑偏时

- **刚才聊岔了**，用 [`/refocus`](./skills/engineering/refocus/SKILL.md) 核对当前任务和进度，把旁支话题放在一边。它会等你确认从哪里继续。上下文快满时，可以带着这份简报压缩会话。
- **准备换窗口或换工具**，用 [`/handoff`](./skills/productivity/handoff/SKILL.md) 留下决定、资料路径、版本和停点。旧会话已经结束，用 [`/takeover`](./skills/productivity/takeover/SKILL.md) 从可用记录恢复，先核实进度，再等你确认。没有故事、方案或工单时，也可以只用对话记录。
- **索引和进度对不上**，沿根指令找到索引，再打开对应方案和工单，核对集成提交与检查记录。索引用来指路，最新文件名或一个「已完成」标签都不能单独证明交付。切换环境时，确保新会话也能读到那些原文。

### 哪些工作可以单独做

| 你的问题 | 可用的技能 |
| --- | --- |
| 我装了哪些技能？下一步还可以找谁？ | [`/askcat`](./skills/productivity/askcat/SKILL.md) 根据实际安装生成一份可浏览的指南。[`/ask-matt`](./skills/engineering/ask-matt/SKILL.md) 覆盖完整技能集。 |
| 有个设计选择，想仔细推敲一下 | 用 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 深入讨论。需要实际操作才能判断时，用 [`/prototype`](./skills/engineering/prototype/SKILL.md) 试做，把结论带回方案。 |
| 我知道想要的结果，却不知道怎样验收 | [`/cattytest`](./skills/engineering/cattytest/SKILL.md) 帮你把体验写成可操作的验收用例。`verify` 可以按用例采集证据。 |
| 不建工单系统，换个会话还能接着核对功能吗？ | [`/to-list`](./skills/engineering/to-list/SKILL.md) 把要验证的结果和验收状态保存在 `feature_list.json`。详见[功能清单指南](./docs/engineering/to-list.md)。准备好后用 `/implement-spec` 执行清单。 |
| 换了新模型，想回头检查以前的代码 | [`/fresh-code`](./skills/engineering/fresh-code/SKILL.md) 区分可复现的缺陷、有证据的改进和未确认的疑点。由你选出哪些编号进入 `/to-plan`。 |
| 项目指令太长，或旧规格已经过时 | [`/fresh-agent`](./skills/engineering/fresh-agent/SKILL.md) 整理指令，保留明确审批要求。[`/fresh-spec`](./skills/engineering/fresh-spec/SKILL.md) 更新旧规格里的过时事实，保留尚未兑现的需求。 |
| 为什么每次都会漏掉同一个问题？ | [`/retro`](./skills/engineering/retro/SKILL.md) 从会话记录找出值得补的测试、指引或规则，列出候选项供你选择。 |

<details>
<summary><strong>展开七只猫的四条路线全景图</strong></summary>

<p align="center">
  <a href="./docs/engineering/vibe-workflow-poster.zh-CN.png">
    <img src="./docs/engineering/vibe-workflow-poster.zh-CN.png" alt="Vibe Coding 全景图，展示四条开发路线、验收、会话交接和日常维护" width="900">
  </a>
</p>

[打开海报原图](./docs/engineering/vibe-workflow-poster.zh-CN.png) · [查看绘图脚本](./docs/engineering/poster/build_poster_zh.py)

</details>

[完整手册](./skills/engineering/vibe/WORKFLOW.md) 还介绍了第一次试跑、原型验证、Git 分支管理和大型项目拆分。

## 上游更新

2026-10-06 已同步 Matt Pocock 的 `v1.3.1`，对应提交 `4588b32`。继承的工具集现在使用 `GLOSSARY.md` / `GLOSSARY-MAP.md`，仍支持现有项目配置的 `CONTEXT.md` 来源。`implement-spec`、`pr`、`retro` 已转为正式 skill，并加入插件。上游已移除 `resolving-merge-conflicts`，其源码保留在不发布的归档中。[同步记录](./.agents/upstream-sync.md)说明范围和保留的分支行为。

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

在 Agent 里**一次输入一条命令**。路径用上一步实际返回的结果，项目已有目录约定时尤其如此。如果已有获批工单和工单配置，可以把对应的方案或工单路径直接交给 `/implement-spec`。

**本地功能清单**

逐条执行。已谈妥的小任务可以直接从 `/to-list` 开始。使用清单无需工单系统。如果生成失败，先补齐清单再执行。

```text
/to-plan .scratch/backup/story.md
/implement-spec .scratch/backup/feature_list.json
```

**FULL · 跟着备份的例子走一遍**

```text
/setup-cat-skills
/tell-a-story
/match-story .scratch/backup/story.md
/to-plan .scratch/backup/story.md 使用工单跟踪
/to-tickets .scratch/backup/plan.md
/implement-spec .scratch/backup/plan.md
```

选 **A**，审阅并批准配置后再写入。讲出[备份的故事](#猫咪-skills-做什么)，确认保存的原话。体验已经谈妥时可以跳过故事检查。如果讨论了技术路线，记得把结论一起带进方案。工单拆好后先预览，你批准后才发布。等批准的工单就绪，再启动执行。Agent 会完成后续检查并报告还缺哪些证据。

**QUICK · 本地做一个小任务**

```text
/setup-cat-skills quick
/to-tickets <已谈妥的任务或现有方案>
/implement-spec <获批的工单路径或方案引用>
```

采用 QUICK 本地配置时，如果只有一张独立工单，结果、范围、约束和验收办法都已确定，也没有现行方案或规格约束这项工作，就可以把方案直接写进工单。工单默认放在 `.scratch/<change>/issues/`。执行时，Git 仓库需要有一次基础提交才能创建 worktree。进度统一记录在原工作区。

### 3. 用 `/vibe` 找下一步

| 试试这条命令 | 你会看到什么 |
| --- | --- |
| `/vibe` | 新项目会得到首次试跑指引，正在执行工单的项目会先找回上次的进度。 |
| `/vibe add CSV export` | 根据项目现状推荐路线，告诉你下一步具体怎么做。 |
| `/story-verify .scratch/backup/story.md` | 只读对照原始故事和现有证据，指出还缺哪些观察。 |
| `/askcat` | 一份按这台机器实际安装情况生成的技能指南。 |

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

这个分支提供 44 个技能，其中以下 17 个是我们新增的。

| Skill | 为什么原来缺它 |
| --- | --- |
| [`fresh-agent`](./skills/engineering/fresh-agent/SKILL.md) | 精简长期维护后变臃肿的 AGENTS.md：清理有证据表明已过时的内容、合并重复规则、整理结构，保留有效约束和审批要求。 |
| [`to-plan`](./skills/engineering/to-plan/SKILL.md) | 从每条需求的来源追踪到设计、验收证据和拆票指导。分别标明哪个修订有效、哪些工作已就绪。查看[覆盖审计示例](./docs/examples/plan-coverage.md)。 |
| [`to-list`](./skills/engineering/to-list/SKILL.md) | 用一份可验证的功能清单跨会话交接。约定变化后，重新核对受影响的证据。 |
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

- **`/implement-spec` 负责执行已批准的工作。** 它协调开发、集成和技术检查。有原始故事时，还会对照体验验收，再关闭通过的工单。最后的 `Checks run` 记录会列出未完成的工作和缺少的证据。
- **所有 Skill 都用温柔、自然的口吻。** 像一位耐心、细心的女秘书，少些机械感；对话的每段末尾带一个“喵！”。代码、命令、引用、表格和正式产物保持原样，验收和确认也不会放松。规则随每个 Skill 独立安装，并写入初始化配置；[统一语气规范](./.agents/conversation-style.md) 和自动校验负责防止漏掉。
- **路由和导览会检查是否漏项。** `/vibe` 逐项覆盖正式 Skill，不把讲故事、导览或会话恢复拦在初始化之前；`/askcat` 按实际文件去重，核对卡片和选择器，不再依赖旧数量或固定清单。
- **每个 skill 都不挑 agent(宿主中立)。** 到处都没有 Claude 专属的工具名。skill 里写的都是 *Invoke the "X" skill*：Claude Code 里是 Skill 工具，Codex 里是 skill 引用，Pi 这些里就是"去读那个 SKILL.md"(见 [`.agents/invocation.md`](./.agents/invocation.md))。
- **skill 用英文写，agent 用你的话回。** 没有 skill 写死输出语言。`setup-cat-skills` 的完整向导会往你的 `CLAUDE.md` / `AGENTS.md` 里加一条语言规矩：用户说啥话就回啥话，名字、命令、路径不动。
- **手册和海报。** [`WORKFLOW.md`](./skills/engineering/vibe/WORKFLOW.md) 是完整版：整套 skill、四条车道、上下文规矩、这套流程里的 git、项目长大了咋办，外加两个从头到尾的例子。上面的海报是同一份东西的一页纸版。

## 致谢与许可

这个仓库基于 [Matt Pocock](https://www.aihero.dev) 的 [mattpocock/skills](https://github.com/mattpocock/skills)，最初从 v1.2.3 分叉，已同步至 v1.3.1（4588b32）。继承的 27 个技能包括改造为 `/setup-cat-skills` 的项目配置流程。本仓库新增了 17 个技能、猫咪形象、手册和工作流海报。

`to-list` 的功能清单设计借鉴了 [Anthropic 关于长时间运行 Agent 的研究](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)。

`fresh-code` 的设计借鉴了 [shadcn/improve](https://github.com/shadcn/improve) 的规划流程、[modernize-audit](https://github.com/charlesjones-dev/ai-agent-plugins/tree/main/plugins/ai-modernize) 的审查维度，以及 [QA Bug Hunter](https://github.com/MartinHar/qa-bug-hunter) 的复现方法。

MIT 许可，跟上游一样。原来的版权声明还在 [`LICENSE`](./LICENSE) 里。 Askcat 内嵌的两字形语气词字体来自 Noto Sans SC，保留 [SIL OFL 1.1 许可](./skills/productivity/askcat/assets/OFL.txt)，生成的 HTML 里也附有该许可。

## 参考：全部 skill

只按一个标准分：谁能叫它。**用户调用**的 skill，你敲了才动(比如 `/grill-me`)，负责串流程。**模型调用**的 skill，你能敲，agent 碰到合适的活也会自己用，里面是反复用的固定做法。用户调用的 skill 能叫模型调用的 skill，但不能叫另一个用户调用的 skill。

skill 本身英文写的，下面是中文说明，名字命令跟英文版一样。

### 工程（Engineering）

天天写代码用的 skill。

**用户调用**

- **[retro](./skills/engineering/retro/SKILL.md)**：复盘一次编码会话，提出 agent 工作环境的改进建议：导航、自动检查、规范、工具和指令质量。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)** 执行功能清单或已批准的工单，按依赖集成、检查架构，并对照约定验收。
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
- **[to-plan](./skills/engineering/to-plan/SKILL.md)** 编写可独立交接的方案，维护已有索引，并可为就绪工作生成配套清单。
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
- **[to-list](./skills/engineering/to-list/SKILL.md)** 将方案、现行规格或已谈妥的小任务整理成 JSON 功能清单。修订时保留原编号和仍然有效的证据。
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
