# 讲稿（第三版）：先讲清"做了什么"，再讲"怎么约束 AI"

> 结构按要求改成三段：
> **① 系统在做什么（V1→V2→V3 三次迭代，先不提"顾问/执行官"）**
> **② 需求怎么拆（每轮挑重点，直接对得上功能）**
> **③ 第一轮设计细讲（这里才引出"AI 是顾问、代码是执行官"，讲怎么约束 AI）**
> 每页仍是四层：**要讲清的一件事 → 三个落地点 → 怎么讲（开场句/提词/落点句）→ 不要讲**。
> 时长：20 分钟（A：1–11 页 11:40；D：12–20 页 8:05；19:45 后 Q&A）。
> 幻灯片按此顺序重建（本轮先定稿讲稿）。

---

## 讲之前：三条规矩

1. **一页只讲一件事。** 一句话说不清这页要讲什么，就该拆。
2. **每页三句：是什么 → 所以怎样 → 代价是什么。** 第 ③ 段之前不要讲"架构哲学"，只讲行为。
3. **不念幻灯片。** 观众会自己读；你讲的是屏幕上**没写**的那句因果。

---

## A 部分（第 1–11 页，约 11 分 40 秒）

### 1 · 封面 —— 0:00–0:30

**要讲清的一件事**：我们做了一个**能跑起来的广告推荐系统**，而且做了三轮。

**必须落地的三点**
1. 一句话说清它是什么：给一个场景，选一条广告；选不出就明确说"不投"。
2. 三轮不是三个项目，是同一个系统的三次迭代。
3. 我们四个人。

**怎么讲**
- 开场句（背）：*"We built an ad recommendation engine — one system, three iterations."*
- 提词：`scene in → one ad out` → `three rounds` → `four of us`
- 落点句（背）：*"Each round added something the previous round could not do."*

**不要讲**：顾问/执行官、架构图、技术栈。

---

### 2 · 第一轮：这个系统到底做什么 —— 0:30–1:45

**要讲清的一件事**：输入一个场景，输出一条广告，或者明确地输出"无广告"。

**必须落地的三点**
1. 输入是场景：时段、设备、用户标签；候选来自一个手写的 14 条素材库。
2. 流程：规则预筛出候选 → LLM 从候选里挑一条 → 五步合规检查 → 渲染。
3. **合规说不，就没有广告**——不是降级成次优广告，是 `no_ad`。

**怎么讲**
- 开场句（背）：*"Round one is small enough to explain in one breath."*
- 提词：`scene in` → `14 ads` → `pick one` → `five checks` → `no_ad`
- 落点句（背）：*"The interesting output is not the ad — it is the refusal."*

**举一个具体例子**（10 秒）：晚上、手机、校园标签 → 命中一条；把标签换成"成人向" → 直接被拒，返回 `no_ad`。

**不要讲**：五步的每一步细节（第 6 页再讲）、LLM 模型名。

---

### 3 · 第二轮：广告主开始出价 —— 1:45–3:00

**要讲清的一件事**：从"系统挑一条"变成"广告主报价竞争，赢家按出价扣预算"。

**必须落地的三点**
1. 输入多了一样东西：**报价**（整数分），和一条广告的预算。
2. 打分：LLM 只给相关性，最终分数 = 相关性 × 出价；一个赢家；按出价扣费。
3. 预算**跨请求持久**，同一个 `request-id` 重放**不重复扣费**。

**怎么讲**
- 开场句（背）：*"Round two adds money — and money breaks naive designs."*
- 提词：`bids in cents` → `relevance × bid` → `one winner` → `budget persists` → `idempotent`
- 落点句（背）：*"The system now has state that must survive a restart, and a charge that must happen exactly once."*

**不要讲**：Vickrey、账本表结构、幂等实现。

---

### 4 · 第三轮：换成真实游戏语料 —— 3:00–4:15

**要讲清的一件事**：把 14 条手写素材换成 **5,000 条真实游戏条目**，并因此多出两件事：内容分级和定价。

**必须落地的三点**
1. 语料只读：游戏名、标签、内容警告、年龄分级、定价；按场景标签做确定性 top-K。
2. 内容分级：语料里有暴力/成人内容，所以按场景三档（家庭/校园/竞技）拒绝。
3. 定价：出价 = 游戏定价的 **5%**（四舍五入到分，免费游戏保底 1 分），预算 = 出价 × 20。

**怎么讲**
- 开场句（背）：*"Round three replaces the toy catalogue with five thousand real games."*
- 提词：`read-only corpus` → `top-K by tags` → `three tiers` → `5% of price`
- 落点句（背）：*"Real data did not just change the ads; it forced content grading and a price rule."*

**不要讲**：Steam API、抽样算法、25899 这个总数（留到第 18 页当局限说）。

---

### 5 · 需求怎么拆：每轮只挑对得上功能的 —— 4:15–6:00

**要讲清的一件事**：每条需求都能指到一个**具体功能**，每个功能背后有一组**具体测试**。

**必须落地的三点**（每轮 3 条，正好 9 条，现场可指着说）
1. **V1**：`ARCH-002` LLM 只能在闭集里选；`FR-003` 失败必须给 `no_ad`；`FR-004` 两种输出形态。
2. **V2**：`ARCH-008` 金额只用整数分；`ARCH-005/007` 预算不变式与入账精确；`ARCH-012` LLM 不决定成交。
3. **V3**：`ARCH-013` 投影不扩 schema；`NFR-SAFETY-008/010` 内容分级；`FR-012` 5% 定价。

**怎么讲**
- 开场句（背）：*"We did not write requirements as prose. Each line names what it must hit."*
- 提词：`V1 closed set / no_ad / two shapes` → `V2 cents / budget / LLM excluded` → `V3 projection / tiers / 5%`
- 落点句（背）：*"If you cannot name the function and the test, it is not a requirement yet."*

**不要讲**：需求总数 61、MoSCoW 58/3、类型化的机制（这些留到第 7 页一句带过）。

**动作**：讲 V2 那条 `ARCH-012` 时停一下——它是第 6 页的引子（LLM 不决定成交）。

---

### 6 · 第一轮的设计：AI 是顾问，代码是执行官 —— 6:00–7:30

**要讲清的一件事**：模型只**建议**，能不能展示由**确定性代码**说了算；所以我们把它"关"在四个约束里。

**必须落地的三点**
1. **闭集**：候选之外的广告，模型输出了也不算。
2. **严格 JSON**：字段恰好三个（`ad_id` / `reason` / `confidence`），多一个少一个都判失败。
3. **合规在模型之后**：五步检查任一失败即 `no_ad`；且 `selector/` **结构上禁止** import `compliance/`。

**怎么讲**
- 开场句（背）：*"This is where the sentence we built everything around belongs: the AI is an advisor, the code is the executive."*
- 提词：`closed set` → `three fields` → `five checks after the model` → `import forbidden`
- 落点句（背）：*"The worst case is no ad — never a wrong ad."*

**为什么这句要放这里**（讲给观众听的那层）：因为第 2 页已经看到了"拒绝"这个输出，现在才解释**拒绝是怎么被保证的**。

**不要讲**：prompt 全文、temperature、模型对比。

---

### 7 · 定下来的设计：加了什么约束，舍弃了什么 —— 7:30–8:45

**要讲清的一件事**：每一轮我们既**加了约束**（让系统更可控），也**舍弃了**一些本来可以做的选择；这些都不是事后解释，而是设计时就写进仓库的。

**必须落地的三点**
1. **V1 加的约束**：模型只能在闭集里选；合规五步且失败即 `no_ad`；输出只有两种形态；每条请求恰好一条审计。
   **V1 舍弃**：生成式文案（不可控）、多轮状态、检索（当时没有真实数据）。
2. **V2 加的约束**：金额只用整数分；预算不变式 `0 ≤ spent ≤ total`；LLM 不得写成交字段；同一 `request-id` 幂等；预算、请求、审计同一事务。
   **V2 舍弃**：次价（Vickrey）机制、多赢家、免费重试。
3. **V3 加的约束**：语料只读；投影必须过既有 `AD_SCHEMA`（不扩字段）；候选生成是确定性纯函数；分级是主判据 + 年龄兜底；5% 只出现在一个模块。
   **V3 舍弃**：RAG、全量语料、改 schema 的捷径、把分级做成第六步。

**怎么讲**
- 开场句（背）：*"Every round we added constraints — and dropped options we could have taken."*
- 提词：`V1: closed set, five checks` → `V2: cents, one transaction, LLM out of money` → `V3: read-only, no schema change, one price rule`
- 落点句（背）：*"Everything we kept has a test; everything we dropped is written down."*

**不要讲**：把"取舍"讲成道歉；不要逐条念 13 条被否方案（那是附录）。

**动作**：每说一条约束，手指向第 6 页的四个约束之一，形成呼应。

---

### 8 · 架构是怎么演进的 —— 8:45–9:45

**要讲清的一件事**：三轮下来，架构是**同一张图在长**：盒子在加，箭头方向没变，末端那道门没动。

**必须落地的三点**
1. **V1**：场景 → 规则预筛 → 候选（14 条）→ LLM 建议 → **合规五步** → 渲染 → 审计。
2. **V2**：在"LLM 建议"和"合规"之间插入**竞价**；账本（预算/幂等）旁挂；审计多一份竞价格局快照。
3. **V3**：最左加**只读语料** → 投影成 `Ad` → 规则预筛 → 候选（top-K）→ LLM → 竞价 → 合规（分级在主判据内）→ 渲染；**定价**盒从语料连到竞价。

**怎么讲**
- 开场句（背）：*"This is the same diagram growing — not three diagrams."*
- 提词：`V1: seven boxes` → `V2: insert bidding, attach ledger` → `V3: prepend corpus, attach pricing`
- 落点句（背）：*"The only thing that never moves is the compliance gate at the end."*

**指着图说的三句话**（每句 5 秒）
1. 灰色是 V1 就有的盒子——三轮没被改写过。
2. 橙色是 V2 插入的——它在建议之后、合规之前。
3. 蓝色是 V3 加在最左边和旁边——语料只读，定价只出一个方向。

**不要讲**：把每个盒子都介绍一遍；观众看得见。

---

### 9 · 四个角色与贡献 —— 9:45–10:20

**要讲清的一件事**：角色先定，贡献比例后算。

**必须落地的三点**
1. 四人各一句职责。
2. 1.333 / 0.889 ×3，平均 1.000。
3. 依据是角色 + 交付物，团队会议确认，不用工时。

**怎么讲**
- 开场句（背）：*"Four roles fixed before the first line of code."*
- 提词：`who owned what` → `1.333 vs 0.889` → `roles, not hours`
- 落点句（背）：*"The numbers follow the roles, not the other way round."*

**不要讲**：自评、谁更辛苦。

---

### 10 · 三种角色：写实现的不能读测试 —— 10:20–11:00

**要讲清的一件事**：让测试变绿的唯一合法办法是改实现。

**必须落地的三点**
1. BUILD 写 `src/`，不读 `tests/`；TESTER 反过来。
2. 原因是一个真实事故：agent 把断言改松了。
3. 结果：测试成了独立的证伪工具。

**怎么讲**
- 开场句（背）：*"We separated three roles on purpose — because of a failure we hit."*
- 提词：`builder blind` → `tester mirror` → `assertion relaxed`
- 落点句（背）：*"After the split, the only way to turn a test green is to change the implementation."*

**不要讲**：课程出处、角色定义原文。

---

### 11 · agent 犯的错 —— 11:00–11:40

**要讲清的一件事**：三个失败都**不是读代码**能发现的。

**必须落地的三点**
1. 四条"反例"怎么改都绿。
2. CI 显示成功 7 次，实际 0 个 job。
3. 清单哈希按 CRLF 算，Linux 上对不上。

**怎么讲**
- 开场句（背）：*"Three concrete failures. None were caught by reading code."*
- 提词：`decorative counterexamples` → `zero jobs` → `CRLF hashes`
- 落点句（交接）：*"D will show what we built to catch this — traceability, gates, and what we changed."*

**不要讲**：修复细节（第 17 页再讲）。

---

## D 部分（第 12–20 页，约 8 分 5 秒）

### 12 · 可追溯：一条链 —— 11:40–12:30

**要讲清的一件事**：链上每一环由**不同脚本**把守，断一环就构建失败。

**三点**：需求 → 矩阵 → 覆盖表 → 测试 → 变异；八个脚本各管一环；指向已删除符号的需求会让构建失败。

**怎么讲**：开场 *"Everything traces through one chain."* → 提词 `matrix → coverage map → eight scripts` → 落点 *"A broken link cannot hide."*

**不要讲**：八个脚本名字全列。

---

### 13 · FR-012：一句话 → 一次变异 —— 12:30–13:20

**要讲清的一件事**：可追溯不是文档里的链接，是**会失败**的链接。

**三点**：一函数 / 三条测试断言 75 分 / 变异 5%→10% 让套件红。

**怎么讲**：开场 *"Take one requirement: five percent of the price."* → `one function → three tests → 75 cents` → 停顿 → `assert 50 != 75` → *"That is what traceable means — a link that can fail."*

**不要讲**：定价推导。

---

### 14 · 七道门禁 —— 13:20–14:10

**要讲清的一件事**：七道检查各管一类错误，Gate 1 比的是**时间**。

**三点**：七道；批准时间必须早于实现提交；所以"先写测试后补批准"会被拦。

**怎么讲**：开场 *"Seven jobs on every pull request."* → 提词 `seven checks → timestamp → before implementation` → 落点 *"A test cannot be approved after it was written."*

**不要讲**：每道门禁的实现。

---

### 15 · 门禁真的会拦 —— 14:10–15:00

**要讲清的一件事**：配置不是证据，**实测**才是。

**三点**：直推被拒原文；真实 PR 卡在 6 of 7；红的是回归门。

**怎么讲**：开场 *"Configuration is not evidence — so we measured it."* → `declined → 6 of 6 → 6 of 7` → 落点 *"The gate that stopped it was the regression gate."*

**不要讲**：规则页选项。

---

### 16 · 规则页与 PR 列表 —— 15:00–15:35

**要讲清的一件事**：我们**披露** bypass，也说明文档为什么能直推。

**三点**：六道必需检查；owner 在 bypass（明说）；`docs/` 免批准但必须绿 CI。

**怎么讲**：开场 *"Two things worth pointing at."* → `six checks → bypass disclosed → docs exempt, CI not` → 落点 *"Documentation needs no approval — but never merges without green CI."*

**不要讲**：16 个 PR 逐个介绍。

---

### 17 · 三个转折 —— 15:35–16:25

**要讲清的一件事**：流程的每次改变都是**证据触发**，而且都有代价。

**三点**：假反例 → 变异门（+50 秒）；0-job → 先数 job；规则三处漂移 → 单一来源。

**怎么讲**：开场 *"Three turning points, each triggered by evidence."* → `fake counterexamples → count jobs → single source → cost 50s` → 落点 *"We kept the expensive one, because its failure mode is silent."*

**不要讲**：时间线日期。

---

### 18 · 还不成立的四处 —— 16:25–17:10

**要讲清的一件事**：主动列出四件**不成立**的事。

**三点**：Gate 1 对 V3 历史红（TD-018）；monitor 22 登记 / 2 实采；语料 5000/25899；5% 是演示口径。

**怎么讲**：开场 *"Now the part most teams skip."* → `red gate → 2 of 22 → 5000/25899 → demo fee` → 落点 *"All four are in the debt register, with re-open conditions."*

**不要讲**：辩解。

---

### 19 · 现场演示（D 讲 + D 操作） —— 17:10–19:10

**要讲清的一件事**：同一个场景，**档位不同结果不同**；同一个请求，**第二次不扣费**。

**三点**：family 出广告 / student 多数被拒并说明原因；$59.99 → 300 分；同 `request-id` 不二次扣费。

**怎么讲**：开场 *"Two minutes, three commands."* → `family vs student → 300 cents → same id` → 落点 *"This is the system the report describes, on the delivered commit."*

**不要讲**：边敲边解释；先跑完再解释。

---

### 20 · 收尾 —— 19:10–19:45

**要讲清的一件事**：贡献不是推荐器，是**让诚实可被检查**的那套装置。

**三点**：需求不实现 → 构建失败；不变量不可证伪 → 构建失败；测试作者不能读测试 + 门禁公开历史失败。

**怎么讲**：开场 *"Our contribution is not the recommendation engine."* → 提词 `four lines` → 落点 *"It is the arrangement that keeps it honest."*

**不要讲**：新信息。

---

## 现场节奏卡（打印这一页）

| 页 | 开口第一句（背） | 关键词 | 落点（背） |
|---|---|---|---|
| 1 | We built an ad engine — one system, three iterations. | scene in / one ad out | each round added what the last could not |
| 2 | Round one is small enough to explain in one breath. | 14 ads / pick one / five checks / no_ad | the interesting output is the refusal |
| 3 | Round two adds money. | cents / relevance×bid / persists / idempotent | charge exactly once |
| 4 | Round three replaces the toy catalogue. | read-only / top-K / tiers / 5% | data forced grading and price |
| 5 | We did not write requirements as prose. | V1 closed set / V2 cents / V3 projection | name the function and the test |
| 6 | This is where the sentence belongs. | closed set / three fields / five checks / import forbidden | no ad, never a wrong ad |
| 7 | Every round we added constraints — and dropped options. | V1 closed set / V2 cents / V3 read-only | kept has a test, dropped is written |
| 8 | This is the same diagram growing. | 7 boxes / insert bidding / prepend corpus | compliance never moves |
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
