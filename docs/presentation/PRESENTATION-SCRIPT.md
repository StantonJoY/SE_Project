# 讲稿（第四版）：技术分享的讲法

> 这一版按"技术分享"来写：**每页直接陈述，不设悬念，不追求金句**。
> 每页四块：**这页讲什么 → 三个点 → 怎么说（直接说 / 关键词 / 收在）→ 不用讲**。
> 结构：① 系统做了什么（V1→V2→V3）→ ② 需求怎么拆 → ③ 第一轮怎么约束 AI → ④ 定稿设计与架构演进 → ⑤ 后段（追溯、门禁、改进、演示）。
> 时长：20 分钟（A：1–11 页 11:40；D：12–20 页 8:05；19:45 后 Q&A）。

---

## 讲法约定

1. **直接进入内容**，不需要每页一句"hook"。第一句说清这页讲什么，然后给证据。
2. **一页一件事**，说完就翻页；不要在同一页塞第二件事。
3. **数字只说支撑结论的那些**；不背规格，不确定的数字不说。
4. 幻灯片是英文，现场用英文讲；讲稿里的英文句子是"可以直接说出口"的版本，不是逐字稿。

---

## A 部分（第 1–11 页）

### 1 · 封面 —— 0:00–0:30

**这页讲什么**：介绍一下项目是什么、我们是谁，然后直接进入第一轮。

**三个点**：一个广告推荐系统；做了三轮；四个人。

**怎么说**
- 直接说：*"We built an ad recommendation system. This talk follows its three iterations, V1 to V3."*
- 关键词：`ad recommendation` → `three iterations` → `team`
- 收在：*"I'll start with what V1 actually does."*

**不用讲**：架构理念、技术栈、"我们很努力"。

---

### 2 · 第一轮：系统做什么 —— 0:30–1:45

**这页讲什么**：输入一个场景，输出一条广告，或者输出"不投广告"。

**三个点**
1. 输入：时段、设备、用户标签；候选来自 14 条手写素材。
2. 流程：规则预筛 → 模型从候选里选一条 → 五步合规 → 渲染。
3. 合规判定失败就是 `no_ad`，不降级到次优广告。

**怎么说**
- 直接说：*"V1 has five stages: scene input, rule-based filtering, model selection, compliance, rendering."*
- 关键词：`14 ads` → `filter` → `pick one` → `five checks` → `no_ad`
- 收在：*"So the system has two outputs: one ad, or an explicit no-ad. There is no third state."*

**举例子**（10 秒）：晚上、手机、校园标签 → 出一条；把标签换成成人向 → 返回 `no_ad`。

**不用讲**：五步的每一步细节（第 6 页）、模型名称。

---

### 3 · 第二轮：计价在代码，一次请求只扣一次 —— 1:45–3:00

**这页讲什么**：V2 只讲两件事——**计价发生在代码里**，模型不参与；**一次请求只扣一次**，重试不重复计费。

**两个点**
1. 模型不计价：它只给相关性；代码算 `相关性 × 出价`（整数分）、确定性选一个赢家、按出价扣费。
2. 一次请求一次扣费：预算、请求记录、审计记录同一事务提交；同一 `request-id` 返回同结果、不二次扣费；重启不重置预算。

**怎么说**
- 直接说：*"V2 adds money, and the interesting question is who handles it."*
- 关键词：`relevance only` → `code prices in cents` → `atomic commit` → `idempotent by request id`
- 收在：*"Deterministic settlement: the code prices, and the charge commits once."*

**不用讲**：Vickrey、账本表结构、幂等实现方式。

---

### 4 · 第三轮：真实数据，契约不变 —— 3:00–4:15

**这页讲什么**：V3 只讲两件事——**换成了真实语料**，但**契约没变**；数据本身逼出两条新规则（分级与定价）。

**两个点**
1. 真实数据、同一份契约：5,000 条只读；场景标签 → 确定性 top-K → 投影成 `Ad`，必须过既有 `AD_SCHEMA`，额外事实走旁路。
2. 数据逼出来的两条规则：内容分级（family / campus / competitive + 年龄兜底）；定价（出价 = 定价 5%，四舍五入到分，最低 1 分，预算 = 20 倍）。

**怎么说**
- 直接说：*"V3 is real data with an unchanged contract."*
- 关键词：`read-only corpus` → `top-K` → `projection through the schema` → `grading and pricing`
- 收在：*"Real data, unchanged schema."*

**不用讲**：Steam API、抽样算法、25,899 这个总数（第 18 页再说）。

---

### 5 · 需求怎么拆 —— 4:15–6:00

**这页讲什么**：每条需求都指向一个具体功能，功能背后有测试；每轮挑三条说。

**三个点**
1. V1：`ARCH-002` 只能在闭集里选；`FR-003` 失败给 `no_ad`；`FR-004` 两种输出形态。
2. V2：`ARCH-008` 整数分；`ARCH-005/007` 预算不变式与入账精确；`ARCH-012` 模型不决定成交。
3. V3：`ARCH-013` 投影不扩 schema；`NFR-SAFETY-008/010` 内容分级；`FR-012` 5% 定价。

**怎么说**
- 直接说：*"Requirements are written so that each line names the code it must hit. I'll take three per round."*
- 关键词：`V1 closed set / no_ad / two shapes` → `V2 cents / budget / model excluded` → `V3 projection / tiers / 5%`
- 收在：*"If a requirement cannot name the function and the test, it is not ready yet."*

**不用讲**：61 条总数、MoSCoW 数字（第 7 页一句带过）。

**动作**：说到 `ARCH-012`（模型不决定成交）时停一下，这是第 6 页的入口。

---

### 6 · 第一轮的设计：怎么约束模型 —— 6:00–7:30

**这页讲什么**：模型只负责建议，能不能展示由确定性代码决定；做法是四个约束。

**三个点**
1. 闭集：候选集之外的 `ad_id` 一律无效。
2. 输出格式固定：恰好三个字段，多一个少一个都判失败。
3. 合规在模型之后，五步依次为 `output_exists` → `banned_words` → `banned_check` → `category` → `scene`，任一失败即 `no_ad`；`selector/` 结构上禁止 import `compliance/`。

**怎么说**
- 直接说：*"This is where our main design rule applies: the model is an advisor, the code is the executive."*
- 关键词：`closed set` → `three fields` → `five checks after the model` → `import forbidden`
- 收在：*"The worst outcome is no ad. A wrong ad is not possible through this path."*

**为什么放在这里**：第 2 页已经看到"拒绝"是正常输出，这一页解释它靠什么保证。

**不用讲**：prompt 全文、temperature、模型对比。

---

### 7 · 定下来的设计：加了什么约束，舍弃了什么 —— 7:30–8:45

**这页讲什么**：三轮里我们逐轮加约束，也逐轮放弃了一些本来可以做的选择。

**三个点**
1. V1 加的：闭集、五步合规、两种输出、每条请求一条审计；舍弃：生成式文案、多轮状态、检索。
2. V2 加的：整数分、预算不变式、模型不得写成交字段、`request-id` 幂等、预算/请求/审计同一事务；舍弃：次价、多赢家、免费重试。
3. V3 加的：语料只读、投影必须过 `AD_SCHEMA`、候选确定性、分级主判据 + 年龄兜底、5% 单点定义；舍弃：RAG、全量语料、改 schema、第六步。

**怎么说**
- 直接说：*"Each round added constraints and dropped options. The table lists both."*
- 关键词：`V1 closed set` → `V2 cents and one transaction` → `V3 read-only and one price rule`
- 收在：*"Everything we kept has a test; everything we dropped is recorded in the registry."*

**不用讲**：把舍弃讲成道歉；13 条被否方案逐条念（附录里有）。

---

### 8 · 架构怎么演进 —— 8:45–9:45

**这页讲什么**：不是一条直线，而是三条带：候选被收窄 → 模型只给建议 → 决策层可以否决或扣费；账本与审计在**旁边**，不在链上。

**三个点**
1. 带 1（确定性）：场景、语料、投影、规则过滤、top-K —— 把候选收窄。
2. 带 2（建议，虚线）：模型只能从收窄后的集合里返回一个 `ad_id`，不能写价格、预算或最终决定。
3. 带 3（确定性）：竞价 + 账本 → 合规五步 → 渲染；`beside the path` 是预算账本、append-only 审计、5% 定价规则。

**怎么说**
- 直接说：*"This is not a straight pipeline. The model sits between two deterministic bands."*
- 关键词：`narrow → advise → decide` → `ledger and audit beside the path` → `V2 inserted bidding, V3 prepended corpus`
- 收在：*"Everything above narrows; everything below can veto or charge."*

**指着图说三句**
1. 上面一条带：候选是怎么被收窄的（V3 的语料、投影、top-K 是蓝的）。
2. 中间一条虚线：模型只是建议，写不了价格和最终决定。
3. 下面一条带：竞价与合规；账本和审计在带外面，属于状态与证据，不是流程步骤。

**不用讲**：逐盒介绍；不要念图例。

---

### 9 · 团队与贡献 —— 9:45–10:20

**这页讲什么**：角色先确定，贡献比例按角色和交付物算。

**三个点**：四人各一句职责；1.333 / 0.889 ×3，平均 1.000；依据是角色和交付物，不用工时。

**怎么说**
- 直接说：*"Roles were assigned before implementation; the contribution weights follow those roles."*
- 关键词：`who owned what` → `1.333 / 0.889` → `roles and artifacts`
- 收在：*"The average is 1.0, agreed in a team meeting."*

**不用讲**：自评内容。

---

### 10 · 三种角色 —— 10:20–11:00

**这页讲什么**：写实现的人不读测试，写测试的人不改实现。

**三个点**：BUILD 只写 `src/`；TESTER 只写 `test/`；VERIFY 只写报告。原因是出现过 agent 改松断言的事故。

**怎么说**
- 直接说：*"We split the work into three roles with disjoint write access."*
- 关键词：`blind builder` → `mirror tester` → `relaxed assertion`
- 收在：*"After the split, making a test green requires changing the implementation."*

**不用讲**：课程出处。

---

### 11 · agent 犯的错 —— 11:00–11:40

**这页讲什么**：三个失败案例，都不是读代码能发现的。

**三个点**：四条"反例"怎么改都绿；CI 显示成功但 0 个 job；清单哈希按 CRLF 算，Linux 对不上。

**怎么说**
- 直接说：*"Three failures we hit, none of which were visible in code review."*
- 关键词：`decorative counterexamples` → `zero jobs` → `CRLF hashes`
- 收在（交接）：*"D will cover how we detect this: traceability, gates, and the process changes."*

**不用讲**：修复细节（第 17 页）。

---

## D 部分（第 12–20 页）

### 12 · 可追溯：一条链 —— 11:40–12:30

**这页讲什么**：需求到测试的链上，每一环由不同脚本检查。

**三个点**：需求 → 矩阵 → 覆盖表 → 测试 → 变异；八个脚本各管一环；指向已删除符号的需求会让构建失败。

**怎么说**：*"Each link in the chain is checked by a different script."* → `matrix / coverage map / eight scripts` → *"A broken link fails the build."*

**不用讲**：脚本名字全列。

---

### 13 · FR-012：从需求到变异 —— 12:30–13:20

**这页讲什么**：一条需求怎么落到一个函数、三条测试和一次变异。

**三个点**：需求指向一个函数；三条测试断言具体金额（$14.99 → 75 分）；变异把 5% 改成 10%，套件红（`assert 150 == 75`）。

**怎么说**：*"Take one requirement: the fee is five percent of the price."* → `one function / three tests / 75 cents` → 停一下 → `50 != 75` → *"That is what we mean by traceable."*

**不用讲**：定价推导。

---

### 14 · 七道门禁 —— 13:20–14:10

**这页讲什么**：每个 PR 上跑七道检查，Gate 1 比较时间戳。

**三个点**：七道各管一类错误；批准时间必须早于实现提交；因此"先写测试后补批准"会被拦。

**怎么说**：*"Seven checks run on every pull request."* → `seven / timestamp / before` → *"A test cannot be approved after it was written."*

**不用讲**：每道门禁实现。

---

### 15 · 门禁实测 —— 14:10–15:00

**这页讲什么**：配置不等于生效，所以我们实测了两次。

**三个点**：直推被拒的原文；真实 PR 停在 6/7；红的是回归门。

**怎么说**：*"Configuration is not evidence, so we tested it twice."* → `declined / 6 of 6 / 6 of 7` → *"The check that blocked the PR was regression, not approval."*

**不用讲**：规则页选项。

---

### 16 · 规则页与 PR 列表 —— 15:00–15:35

**这页讲什么**：六道必需检查、owner 在 bypass 名单、文档免审但必须过 CI。

**三个点**：六道检查针对默认分支；bypass 公开披露；`docs/` 不是 Code-Owner 路径。

**怎么说**：*"Two points from this screen."* → `six checks / bypass / docs` → *"Documentation needs no approval, but it still needs green CI."*

**不用讲**：16 个 PR 逐个。

---

### 17 · 三个转折 —— 15:35–16:25

**这页讲什么**：三次流程改动，每次都由具体证据触发，并且有代价。

**三个点**：假反例 → 变异门（+50 秒）；0-job → 先数 job；规则三处漂移 → 单一来源。

**怎么说**：*"Three changes to our process, each triggered by evidence."* → `fake counterexamples / count jobs / single source` → *"Mutation adds about fifty seconds per run; we kept it because its failure mode is silent."*

**不用讲**：日期。

---

### 18 · 还不成立的四处 —— 16:25–17:10

**这页讲什么**：四件目前不成立的事，以及它们记在哪。

**三个点**：Gate 1 对 V3 历史是红的（TD-018）；monitor 登记 22 条、实际采 2 条；语料 5,000/25,899；5% 是演示口径。

**怎么说**：*"Four things do not hold yet."* → `red gate / 2 of 22 / 5000 of 25899 / demo fee` → *"All four are in the debt register with re-open conditions."*

**不用讲**：辩解。

---

### 19 · 现场演示 —— 17:10–19:10（D 讲 + D 操作）

**这页讲什么**：同一场景两个档位结果不同；同一请求第二次不扣费。

**三个点**：family 出广告，student 多数被拒并说明原因；$59.99 → 300 分；同 `request-id` 不二次扣费。

**怎么说**：*"Two minutes, three commands."* → `family / student` → `300 cents` → `same id` → *"This runs on the delivered commit."*

**不用讲**：边敲边解释；先跑完再讲。

---

### 20 · 收尾 —— 19:10–19:45

**这页讲什么**：我们交付的重点是让系统可检查的那套约束。

**三个点**：需求不实现就不构建；不变量不可证伪就不构建；测试作者不能读测试；门禁公开自己的历史失败。

**怎么说**：*"The deliverable is not only the recommender, but the constraints that keep it checkable."* → 提词 `four lines` → *"That is what we would like you to take away."*

**不用讲**：新信息。

---

## 节奏卡（打印一页）

| 页 | 第一句（直接说） | 关键词 | 收在 |
|---|---|---|---|
| 1 | We built an ad recommendation system. | three iterations / team | I'll start with V1. |
| 2 | V1 has five stages. | 14 ads / pick one / five checks | two outputs: ad or no-ad |
| 3 | V2 adds money. | cents / relevance×bid / persist | state + exactly-once charge |
| 4 | V3 replaces the catalogue with 5,000 games. | read-only / top-K / tiers / 5% | data forced grading and price |
| 5 | Each requirement names the code it hits. | closed set / cents / projection | name the function and the test |
| 6 | The model advises; the code decides. | closed set / three fields / five checks | no ad, never a wrong ad |
| 7 | Each round added constraints and dropped options. | closed set / cents / read-only | kept has a test, dropped recorded |
| 8 | This is the same diagram growing. | seven boxes / insert / prepend | compliance stays last |
| 9 | Roles before implementation. | who / 1.333 / artifacts | average 1.0 |
| 10 | Three roles, disjoint write access. | blind builder / mirror tester | change implementation, not assertion |
| 11 | Three failures, none visible in code review. | counterexamples / zero jobs / CRLF | D will continue |
| 12 | Each link is checked by a script. | matrix / coverage map / eight scripts | broken link fails build |
| 13 | Take one requirement: five percent. | one function / three tests | 50 != 75 |
| 14 | Seven checks on every PR. | seven / timestamp | cannot approve after |
| 15 | We tested the gates twice. | declined / 6 of 6 / 6 of 7 | regression blocked it |
| 16 | Two points from this screen. | six checks / bypass / docs | docs need green CI |
| 17 | Three process changes, each from evidence. | counterexamples / jobs / single source | 50 seconds, kept it |
| 18 | Four things do not hold yet. | red gate / 2 of 22 / subset | debt register |
| 19 | Two minutes, three commands. | family / student / same id | runs on delivered commit |
| 20 | The deliverable is the constraints. | four lines | keeps it checkable |
