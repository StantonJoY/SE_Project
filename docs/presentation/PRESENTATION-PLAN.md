# 汇报准备计划（20 分钟 · A / D 分工）

> **来源**：课程 PDF 没有 presentation 章节；汇报依据老师公告的 7 个方面。
> **已定**：20 分钟；**A（Shen Jiyun）讲 1–10 页（到 10:25）**，**D（Gao Zhechun）讲 11–19 页**。
> **交付物**：`CS5351_Group26_Presentation.pptx`（19 页）、`PRESENTATION-SPEECH.md`（朗读稿）、`PRESENTATION-SCRIPT.md`（提词卡）。
> 更新：2026-11-29（删除原第 7 页"约束/舍弃"表，全片改为 19 页）

---

## 1. 老师公告（原文）

> Your group may select one or more members to deliver the presentation in person.
>
> The presentation should explain your team's software engineering process from start to finish.
> Please cover the following areas:
>
> 1. **Requirements and specification**: How did you turn initial ideas into clear functional and
>    non-functional requirements? How did you refine them and define how to verify that they were met?
> 2. **Architectural design and integration**: What were the main design decisions for the new
>    features? How did you guide their implementation and integrate them into the existing codebase
>    while keeping complexity manageable?
> 3. **Team coordination and individual contributions**: Explain how your team divided and
>    coordinated the work, and summarize each member's actual contributions, such as requirements,
>    design, agent supervision, implementation, testing, code review, or project management.
> 4. **Human–agent interaction**: What were the agents' actual responsibilities, when and how were
>    they invoked, and how did team members review, approve, correct, or redirect their output?
> 5. **Traceability throughout development**: How did you maintain the links between requirements,
>    design, code, and tests as new requirements, implementation changes, and bug fixes were
>    introduced over the weeks?
> 6. **Code review, quality assurance, and CI/CD**: What review strategies and tests did you use to
>    assess the generated code? What CI/CD gate checks were implemented, and how did they prevent
>    unsuitable changes from being merged or released?
> 7. **Challenges, rework, and improvement**: What significant problems did you encounter, how did
>    you resolve them, and what needed to be revised? Explain what your team learned and how you
>    improved the development process.

---

## 2. 逐条覆盖核对

| # | 公告要求 | 覆盖 | 幻灯片 | 证据（可现场打开） |
|---|---|---|---|---|
| 1 | Requirements and specification | ✅ | 3–6 | V1/V2/V3 的规则；`requirements.yaml`（61 条，14 FR / 47 NFR） |
| 2 | Architectural design and integration | ✅ | 7 | 三条带架构图；`git diff` 证明基线未改 |
| 3 | Team coordination and individual contributions | ✅ | 8 | 角色 + 份额 33.33% / 22.22%×3 + 权重 1.333 / 0.889×3 |
| 4 | Human–agent interaction | ✅ | 9–10 | 三角色盲测；三个失败案例 |
| 5 | Traceability throughout development | ✅ | 11–12 | 覆盖表 + `assert 150 == 75` |
| 6 | Code review, QA, CI/CD | ✅ | 13–15 | 七道门禁 + 三张截图 |
| 7 | Challenges, rework, improvement | ✅ | 16–17 | 三个转折；四处不成立（TD-018 等） |
| — | 允许 1 人或多人现场讲 | ✅ | — | A + D 两人，D 从第 11 页接手 |

---

## 3. 分工与时间（**D 从第 11 页开始**）

| 页 | 幻灯片标题 | 讲者 | 累计时间 |
|---|---|---|---|
| 1 | 封面（三轮迭代主线） | A | 0:00 |
| 2 | V1：系统做什么（五步 + 两种输出） | A | 0:30 |
| 3 | 第一轮设计：输出字段与五步检查 | A | 1:45 |
| 4 | **V2：计价在代码、一次请求只扣一次** | A | 3:20 |
| 5 | V3：换成真实语料（分级与 5% 定价） | A | 4:35 |
| 6 | 需求怎么拆（14 FR / 47 NFR 饼图） | A | 5:50 |
| 7 | 架构：三条带与旁路 | A | 7:20 |
| 8 | 团队与贡献 | A | 8:25 |
| 9 | 三种角色（盲测） | A | 9:00 |
| 10 | agent 犯的错（交接） | A | 9:40 |
| **11** | **可追溯：一条链（D 接手）** | D | 10:25 |
| 12 | FR-012：从需求到变异 | D | 11:15 |
| 13 | 七道门禁 | D | 12:10 |
| 14 | 门禁实测 | D | 13:05 |
| 15 | 规则页与 PR 列表 | D | 14:00 |
| 16 | 三个转折 | D | 14:35 |
| 17 | 还不成立的四处 | D | 15:25 |
| 18 | 现场演示（讲解 + 操作） | D | 16:10 |
| 19 | 收尾 | D | 18:10 |

**交接点**：A 在第 10 页末尾说 *"D will take you through traceability, the gates, and what we changed."*
**此后到结束全部由 D 承担**：11–17 页讲解、18 页演示、19 页收尾。**18:45 之后 Q&A。**

---

## 4. 逐页要点

| 页 | 一句话要点 | 现场可打开的证据 |
|---|---|---|
| 1 | 三轮迭代，每轮由上一轮做不到的事触发 | `README.md` |
| 2 | 五步流程；两种输出（ad / no_ad） | `src/app/pipeline.py` |
| 3 | 三个字段、五个检查、两种输出形态 | `render/schema.py`、`compliance/pipeline.py` |
| 4 | 计价在代码；原子提交 + 幂等 | `src/bidding/ledger.py` |
| 5 | 只读语料、投影不扩 schema、分级、定价 | `src/corpus/` |
| 6 | 61 条：14 FR / 47 NFR，每条指向代码 | `requirements.yaml` |
| 7 | 模型夹在两条确定性带之间 | 架构图 PNG |
| 8 | 角色先定；份额与权重（1.333 / 0.889×3），平均 1.0 | `Report.md` §3.2 |
| 9 | 写实现的不读测试 | `test-approvals.yaml` |
| 10 | 三个失败都不是读代码能发现的 | `bug-diary.md` |
| 11 | 八个脚本各守一环 | 覆盖表 |
| 12 | `assert 150 == 75` | `test_v3_pricing.py` |
| 13 | 七道门禁，Gate 1 比时间戳 | `ci.yml` |
| 14 | 直推被拒 + 6/7 的真实 PR | 三张截图 |
| 15 | 六道必需检查；docs 免审但必须过 CI | 规则页截图 |
| 16 | 三个转折：触发→改动→代价 | `Report.md` §7.9 |
| 17 | 四处不成立 | `debt-register.md` |
| 18 | 两档位结果不同；幂等不二次扣费 | 终端 |
| 19 | 交付的是约束集 | — |

---

## 5. 现场演示（2 分钟）

```bash
python -m app --corpus --time-slot afternoon --device desktop --tag family
python -m app --corpus --time-slot afternoon --device desktop --tag student
python -m app.cli_v2 --corpus --request-id demo1 --time-slot afternoon --device desktop --tag family --db demo.sqlite3
```

**兜底**：`docs/testing/V3-Demo-Screenshots.md` 的 10 张图。

---

## 6. Q&A 预演（全员在场）

| 问题 | 30 秒答案 |
|---|---|
| 为什么第二轮不做次价？ | 理论更优但难解释、易被策略化；pay-as-bid 可解释、可审计 |
| V3 为什么不改 Ad schema？ | 会触碰 V1/V2 契约与全部既有测试；旁路 facts 让 V1 代码零改动 |
| 分级为什么不做第六步？ | 第五步已握有场景与品类；加第六步要重写"五步"契约与 36 条不变量 |
| Gate 1 为什么红？ | V3 测试写于 11-17；保留缺口（TD-018），TA-0005 建前向机制 |
| 为什么不用 RAG？ | 向量库破坏零依赖与可复现；13 条被否方案在 `option-ledger.md` |
| 怎么证明测试有效？ | 变异 33/33；第一次跑抓出 4 条"怎么改都绿"的假反例 |
| 5% 有依据吗？ | 演示口径、无对账；真实计费引入税/退款/币种三条失败路径 |
| 贡献怎么算的？ | 角色先定 + 交付物对照 + 团队会议确认；平均 1.0 |

---

## 7. 准备清单

- [x] 时长 20 分钟、讲者 A + D（D 从第 11 页接手）
- [x] 幻灯片 19 页（CityU 模板，备注为提词卡）
- [x] 朗读稿 `PRESENTATION-SPEECH.md`（19 页，可直接念）
- [ ] 在目标机器预跑演示命令
- [ ] 离线备份：截图 + 录屏
- [ ] 每人准备 1 个"我做的具体决定"故事（30 秒）
