# 讲稿（第二版）：先想清楚，再决定怎么说

> 第一版是"逐字稿"，读起来顺，但现场只能跟着念。这一版换成**三层**：
> **① 这页要讲清的一件事 → ② 必须落地的三个点 → ③ 怎么讲（三句话 + 提词）**。
> 目标：每页只背 **2 句**（开场、落点）+ 记 **3–5 个关键词**，其余靠现场组织。
> 时长：20 分钟（A：1–11 页 10:40；D：12–20 页 8:00；19:10 后 Q&A）。

---

## 讲之前：三条规矩

1. **一页只讲一件事。** 如果一句话说不清这页要讲什么，这页就该拆或该删。
2. **每页三句话：断言 → 证据 → 代价。** 断言是观点，证据是数字/文件/截图，代价是我们放弃了什么。
   只讲断言 = 空话；只讲证据 = 念稿；加上代价 = 可信。
3. **不念幻灯片。** 观众会自己读。你念的是幻灯片**没有写**的那句因果。

**每页的记法**：开场句（背）→ 关键词（看提示卡）→ 落点句（背）。中间允许自由发挥。

---

## A 部分（第 1–11 页，约 10 分 40 秒）

### 1 · 封面 —— 0:00–0:30

**要讲清的一件事**：这不是"我们做了个推荐系统"，而是"三轮需求把系统改成了现在这样"。

**必须落地的三点**
1. 一句话主张：AI 是顾问，代码是执行官。
2. 三轮、三个触发（不展开）。
3. 我们四个人。

**怎么讲**
- 开场句（背）：*"We built a recommendation engine — but the story is how three rounds of requirements changed it."*
- 提词：`advisor / executive` → `three rounds` → `four of us`
- 落点句（背）：*"Each round was triggered by something the previous round could not do."*

**不要讲**：功能列表、技术栈、"我们很努力"。

---

### 2 · 三个数字 —— 0:30–1:15

**要讲清的一件事**：61 不是一次写完的，是 22 + 19 + 20 **累加**，而且一条没删。

**必须落地的三点**
1. 61 条需求 / 679 个测试 / 33 条变异。
2. 679 的来源：每轮都把上一轮的测试全跑一遍。
3. 33 的意义：覆盖率说明代码跑过，变异说明断言会疼。

**怎么讲**
- 开场句：*"Three numbers — and one of them matters more than it looks."*
- 提词：`61 = 22+19+20` → `679 re-runs everything` → `33 = can fail`
- 落点句：*"Requirements were not written once; each round added a slice, and the old slices stayed in force."*

**不要讲**：每条需求的细节、测试框架选型。

---

### 3 · 三轮对照表 —— 1:15–3:00（本场最重要的一页）

**要讲清的一件事**：三轮解决的是**三个不同的问题**，不是一个问题的三次优化。

**必须落地的三点**
1. V1 的问题：AI 组件能不能被约束？（→ 闭集 + 五步合规 + 14 条手写广告）
2. V2 的问题：推荐是免费的，没有预算、没有竞争、不持久。（→ 竞价 + 账本 + 幂等）
3. V3 的问题：14 条手写广告让推荐像玩具。（→ 真实语料 + 内容分级 + 定价）

**怎么讲**
- 开场句：*"Three rounds, three different problems — and one column nobody likes to read."*
- 提词（横着走）：`V1 constraint` → `V2 money` → `V3 credibility`
- 然后竖着指最右列：`gave up: retrieval / second price / RAG`
- 落点句：*"Each round had to say what it gave up. Read the last column."*

**不要讲**：逐行念表格；不要解释"我们很忙"。

**动作**：手指（或激光笔）在最后一列停留 2 秒。

---

### 4 · 第二轮：竞价 → 需求 —— 3:00–4:20

**要讲清的一件事**：一个需求（预算必须持久、不能重复扣费）**逼出**了四个设计决定。

**必须落地的三点**
1. 整数分：账本里不出现浮点。
2. 单事务：预算 + 请求 + 审计一起写，避免"半扣费"。
3. pay-as-bid 而非 Vickrey；合规在竞价**之后**（先算钱，后否决）。

**怎么讲**
- 开场句：*"Round two is the cleanest example of requirement forcing design."*
- 提词：`integer cents` → `one transaction` → `pay-as-bid` → `compliance after auction`
- 落点句：*"We gave up second-price incentives because they are hard to explain and easy to game."*

**不要讲**：竞价算法细节、SQLite 语法、覆盖率数字。

---

### 5 · 第三轮：真实数据改的是需求 —— 4:20–5:45

**要讲清的一件事**：接语料不是"换数据"，是**三条不能动的约束**逼出的新需求。

**必须落地的三点**
1. `Ad` schema 不变 → 额外事实走旁路。
2. 不加第六步 → 分级放进既有场景步。
3. `policy=None` 时合规与 V1 **逐位一致**（有测试逐字段比对）。

**怎么讲**
- 开场句：*"Round three looks like plugging in a dataset. It was not."*
- 提词：`schema unchanged` → `not a sixth gate` → `policy=None equals V1`
- 落点句：*"The corpus changed the requirements, not just the data."*

**不要讲**：语料字段、Steam API、抽样算法。

---

### 6 · 可校验 + 四条取舍 —— 5:45–6:45

**要讲清的一件事**：每轮都必须**可校验**，并且**公开代价**。

**必须落地的三点**
1. 类型决定必填：功能→符号；不变量→兜底；质量→指标。
2. 四条取舍写在注册表里，不是口头承诺。
3. 最后一条：Gate 1 对 V3 历史是红的，我们没改时间戳。

**怎么讲**
- 开场句：*"Two rules made three rounds survivable."*
- 提词：`type → required fields` → `four tradeoffs in the registry` → `red gate, not hidden`
- 落点句：*"We wrote down what we lost — including a gate we could have painted green."*

**不要讲**：MoSCoW 定义、schema 字段名。

---

### 7 · 一条权威链 —— 6:45–7:45

**要讲清的一件事**：模型在链**里面**，不在链**上面**。

**必须落地的三点**
1. 顺序：sanitize → 闭集 → 建议 → 合规 → 渲染 → 审计。
2. 合规在模型之后，且可以否决。
3. `selector/` 结构上**禁止** import `compliance/`。

**怎么讲**
- 开场句：*"Nine elements, one chain — and the model is not on top."*
- 提词：`closed set` → `compliance vetoes` → `import forbidden`
- 落点句：*"The dependency would invert the authority boundary, so the build forbids it."*

**不要讲**：九个元素逐个介绍。

---

### 8 · 只扩展，不替换 —— 7:45–8:30

**要讲清的一件事**：三轮都在**同一套代码**上做加法，基线文件没被重写。

**必须落地的三点**
1. V2 是新入口 + 新包；V3 是第九个元素 + 注入策略。
2. `ads/`、`scene/` 在 V3 没动过。
3. 可验证：`git diff`。

**怎么讲**
- 开场句：*"Three rounds, one codebase."*
- 提词：`new entry point` → `ninth element` → `git diff proves it`
- 落点句：*"Additive is not a slogan here; it is a diff you can run."*

**不要讲**：目录树。

---

### 9 · 四个角色 —— 8:30–9:10

**要讲清的一件事**：角色**先定**，数字**后算**——所以贡献比例不是事后编的。

**必须落地的三点**
1. 四人的职责各一句。
2. 1.333 / 0.889 ×3，平均 1.000。
3. 依据：角色 + 交付物对照，团队会议确认，不用工时。

**怎么讲**
- 开场句：*"Four roles fixed before the first line of code."*
- 提词：`who owned what` → `1.333 vs 0.889` → `roles, not hours`
- 落点句：*"The numbers follow the roles, not the other way round."*

**不要讲**：自评内容、谁加班多。

---

### 10 · 三种角色：盲测 —— 9:10–9:55

**要讲清的一件事**：让测试变绿的**唯一合法办法**是改实现。

**必须落地的三点**
1. BUILD 写 `src/`，不许读 `tests/`；TESTER 反过来。
2. 原因是一个真实事故：agent 把断言改松了。
3. 结果：测试成了独立的证伪工具。

**怎么讲**
- 开场句：*"We separated three roles on purpose — because of a failure we actually hit."*
- 提词：`builder blind` → `tester mirror` → `assertion was relaxed`
- 落点句：*"After the split, the only way to turn a test green is to change the implementation."*

**不要讲**：三角色的课程出处。

---

### 11 · agent 犯的错 —— 9:55–10:40

**要讲清的一件事**：三个失败都**不是读代码**能发现的。

**必须落地的三点**
1. 四条"反例"怎么改都绿。
2. CI 显示成功 7 次，实际 0 个 job。
3. 清单哈希在 CRLF 上算的，Linux 上对不上。

**怎么讲**
- 开场句：*"Three concrete failures. None of them were caught by reading code."*
- 提词：`decorative counterexamples` → `zero jobs, green badge` → `CRLF hashes`
- 落点句（交接）：*"D will take you through what we built to catch this — traceability, gates, and what we changed."*

**不要讲**：修复细节（第 17 页再讲）。

---

## D 部分（第 12–20 页，约 8 分钟）

### 12 · 可追溯：一条链 —— 10:40–11:30

**要讲清的一件事**：链上每一环由**不同脚本**把守，断一环就构建失败。

**必须落地的三点**
1. 需求 → 矩阵 → 覆盖表 → 测试 → 变异。
2. 八个脚本各管一环。
3. 指向已删除符号的需求会让构建失败。

**怎么讲**
- 开场句：*"Everything traces through one chain."*
- 提词：`matrix` → `coverage map` → `eight scripts` → `fails the build`
- 落点句：*"A broken link cannot hide, because eight different checks would each catch it."*

**不要讲**：八个脚本的名字全列。

---

### 13 · FR-012：一句话 → 一次变异 —— 11:30–12:20（D 的王牌）

**要讲清的一件事**：可追溯不是文档里的链接，是**会失败**的链接。

**必须落地的三点**
1. 需求指向一个函数，覆盖表指向三条测试。
2. 测试断言具体数字：$14.99 → 75 分。
3. 变异把 5% 改成 10%，套件红：`assert 50 != 75`。

**怎么讲**
- 开场句：*"Take one requirement: the fee is five percent of the price."*
- 提词：`one function` → `three tests` → `75 cents` → `50 != 75`
- 落点句：*"That is what traceable means — a link that can fail."*

**不要讲**：定价公式推导。

**动作**：说到 `50 != 75` 时停一下。

---

### 14 · 七道门禁 —— 12:20–13:15

**要讲清的一件事**：七道检查各管一类错误，且 Gate 1 比的是**时间**。

**必须落地的三点**
1. 七道：批准、静态、需求 schema、语义 replay、回归、变异、AI 使用日志。
2. Gate 1：批准时间必须早于实现提交。
3. 所以"先写测试后补批准"会被拦。

**怎么讲**
- 开场句：*"Seven jobs on every pull request."*
- 提词：`seven checks` → `approval timestamp` → `before implementation`
- 落点句：*"A test cannot be approved after it was written."*

**不要讲**：每道门禁的实现细节。

---

### 15 · 门禁真的会拦 —— 13:15–14:10

**要讲清的一件事**：配置不是证据，**实测**才是。

**必须落地的三点**
1. 直推被拒的原文：`push declined due to repository rule violations`。
2. 一个真实 PR 卡在 **6 of 7**。
3. 红的是**回归**门，不是批准门。

**怎么讲**
- 开场句：*"Configuration is not evidence — so we measured it."*
- 提词：`same command` → `6 of 6 required` → `6 of 7 real PR`
- 落点句：*"The gate that stopped that PR was the regression gate, not the approval gate."*

**不要讲**：GitHub 规则页的各种选项。

---

### 16 · 规则页与 PR 列表 —— 14:10–14:50

**要讲清的一件事**：我们**披露** bypass，也说明文档为什么能直推。

**必须落地的三点**
1. 六道必需检查，目标是默认分支。
2. owner 在 bypass 名单——明说，不藏。
3. `docs/` 不是 Code-Owner 路径 → 免批准，但**必须绿 CI**。

**怎么讲**
- 开场句：*"Two things worth pointing at."*
- 提词：`six checks` → `bypass disclosed` → `docs exempt, CI not`
- 落点句：*"Documentation needs no approval — but it never merges without green CI."*

**不要讲**：16 个 PR 逐个介绍。

---

### 17 · 三个转折 —— 14:50–15:45

**要讲清的一件事**：流程的每次改变都是**证据触发**，而且都有代价。

**必须落地的三点**
1. 假反例 → 变异门（+50 秒/次）。
2. 0-job → 先数 job。
3. 规则三处漂移 → 单一来源 + 文档审计。

**怎么讲**
- 开场句：*"Three turning points, each triggered by evidence, not by plan."*
- 提词：`fake counterexamples` → `count the jobs` → `single source of truth` → `cost: 50 seconds`
- 落点句：*"We kept the expensive one, because its failure mode is silent."*

**不要讲**：时间线日期。

---

### 18 · 还不成立的四处 —— 15:45–16:35

**要讲清的一件事**：主动列出四件**不成立**的事，并说明为什么不掩饰。

**必须落地的三点**
1. Gate 1 对 V3 历史红（TD-018），不改时间戳。
2. monitor：登记 22 条，实际采 2 条。
3. 语料 5000/25899；5% 是演示口径。

**怎么讲**
- 开场句：*"Now the part most teams skip."*
- 提词：`red gate` → `2 of 22` → `5000/25899` → `demo fee`
- 落点句：*"All four are in the debt register, with re-open conditions."*

**不要讲**：辩解。承认即可。

---

### 19 · 现场演示 —— 16:35–18:35（D 讲 + D 操作）

**要讲清的一件事**：同一个场景，**档位不同结果不同**；同一个请求，**第二次不扣费**。

**必须落地的三点**
1. family 出广告；student 多数被拒，且说得出被哪条规则拦。
2. $59.99 → 300 分的报价。
3. 同 `request-id` 再跑：同结果、不二次扣费。

**怎么讲**
- 开场句：*"Two minutes, three commands."*
- 提词：`family vs student` → `300 cents from 59.99` → `same id, no double charge`
- 落点句：*"This is the system the report describes, running on the delivered commit."*

**不要讲**：边敲边解释；先跑完再解释。

**兜底**：命令失败就切 `docs/testing/V3-Demo-Screenshots.md` 的图，别现场 debug。

---

### 20 · 收尾 —— 18:35–19:10

**要讲清的一件事**：我们的贡献不是推荐器，是**让诚实可被检查**的那套装置。

**必须落地的三点**
1. 需求不实现 → 构建失败。
2. 不变量不可证伪 → 构建失败。
3. 测试作者不能读测试；门禁公开自己的历史失败。

**怎么讲**
- 开场句：*"Our contribution is not the recommendation engine."*
- 提词：`four lines on the slide`
- 落点句：*"It is the arrangement that keeps it honest."*

**不要讲**：新的信息、致谢以外的话。

---

## 现场节奏卡（打印这一页就够）

| 页 | 开口第一句（背） | 关键词 | 落点（背） |
|---|---|---|---|
| 1 | We built a recommendation engine… | advisor / three rounds | each round triggered by a gap |
| 2 | Three numbers… | 22+19+20 / 679 / 33 | not written once |
| 3 | Three rounds, three problems… | constraint / money / credibility | read the last column |
| 4 | Round two is the cleanest example… | cents / transaction / pay-as-bid | gave up second price |
| 5 | Round three looks like data. It was not. | schema / not sixth gate / equals V1 | requirements changed |
| 6 | Two rules made three rounds survivable. | type / four tradeoffs / red gate | wrote down what we lost |
| 7 | Nine elements, one chain. | closed set / veto / import forbidden | model is not on top |
| 8 | Three rounds, one codebase. | entry point / ninth element / diff | additive is a diff |
| 9 | Four roles before the first line. | who / 1.333 / roles not hours | numbers follow roles |
| 10 | We separated three roles on purpose. | blind / mirror / relaxed assertion | only way is implementation |
| 11 | Three concrete failures. | counterexamples / zero jobs / CRLF | not caught by reading code |
| 12 | Everything traces through one chain. | matrix / eight scripts | broken link fails build |
| 13 | Take one requirement: five percent. | one function / 75 cents | 50 != 75 |
| 14 | Seven jobs on every PR. | seven / timestamp / before | cannot approve after |
| 15 | Configuration is not evidence. | declined / 6 of 6 / 6 of 7 | regression gate |
| 16 | Two things worth pointing at. | six checks / bypass / docs | no approval, but CI |
| 17 | Three turning points. | fake / count jobs / single source | kept the expensive one |
| 18 | Now the part most teams skip. | red gate / 2 of 22 / 5000 | debt register |
| 19 | Two minutes, three commands. | family / 300 cents / same id | running on delivered commit |
| 20 | Our contribution is not the engine. | four lines | arrangement that keeps it honest |

> 用法：**只背这一张**。上台前扫一遍；忘词就看关键词，落点句一定要说出口。
