# 汇报全文（可直接朗读练习）

> 这是**照着念也自然**的版本：每页一段，英文，句子短，没有提示符。
> 建议练法：先按页大声读两遍，再脱稿讲一遍；卡住的地方回看 `PRESENTATION-SCRIPT.md` 的关键词。
> 总时长约 20 分钟：A 讲到 11:40，D 讲到 19:45，之后 Q&A。

---

## Slide 1 · Title（0:00–0:30）

Good afternoon. We are group 26. In our project, we built an advertise recommendation system or specifically, a steam game recommendation system, and this pre follows its three
iterations, from V1 to V3. I will start with what V1 actually does, then cover how the requirements
changed in each round, and where we put the boundary between the model and the code. My partner will take over from the traceability part onward.

## Slide 2 · V1（0:30–1:45）

V1 has five stages. A request comes in as a scene: time slot, device, and user tags. The scene is
validated, then a rule-based filter narrows a catalogue of fourteen hand-written ads down to a candidate
set. The model picks one candidate from that set. Compliance then runs five deterministic checks, and
only if all five pass do we render the result.

So there are exactly two outputs: one ad, or an explicit no-ad. If compliance rejects the choice, we do
not fall back to a lower-ranked ad — we return no-ad.

A concrete example: evening, mobile, a campus tag returns one ad. Change the tag to an adult-interest
tag, and the same scene returns no-ad.

One thing to note before I move on: everything except the model's choice is deterministic, and the model
is only allowed to choose from what the filter produced.

## Slide 3 · V2（1:45–3:00）

V2 adds money, and the interesting question is who handles it.

The first point: the model does not price. It still returns one candidate and a relevance score. The
auction code computes relevance times bid, in integer cents, picks one winner deterministically, and
charges that winner its own bid. Nothing the model outputs can set a price or change a budget.

The second point: one request is charged once. Each ad has a budget in a local ledger, and the budget
update, the request record and the audit record are written in one transaction — that is the atomic part.
The request id is also the idempotency key: if the same id arrives again, we return the same result and do
not charge again. A retry, a timeout, or a restart therefore cannot produce a second charge.

That is what this round is really about — deterministic settlement: the code prices, and the charge
commits once. The model only supplies relevance.

## Slide 4 · V3（3:00–4:15）

V3 is real data with an unchanged contract.

First, the data. We load five thousand game records, read-only. Scene tags map to game tags, a
deterministic top-K picks the candidates, and each candidate is projected into the existing ad schema.
Anything the schema does not have travels in a side channel, so no downstream stage had to change.

Second, the two rules the data forced. Content grading: the corpus contains violent and adult material,
so each scene has a tier — family, campus, competitive — with an age backstop. Pricing: the bid comes
from the game price, five percent

The keyword here is real data, unchanged schema.

## Slide 5 · Requirements（4:15–6:00）

Requirements are written so that each line names the code it must hit. We added twenty-two requirements
in V1, nineteen in V2, and twenty in V3 — sixty-one in total, and none were deleted. Fourteen of them are
functional; the other forty-seven are constraints, mostly invariants. I will take three per round.

In V1: the model may only choose inside the filtered candidate set; any failure path must return a
structured no-ad rather than an exception; and the renderer has exactly two output shapes. Those three
map directly to the closed set, the refusal, and the two-shape contract I just described.

In V2: money is integer cents only; the budget invariant must hold at all times, and each settlement
must move the budget by exactly the winning bid; and the model must not write the settlement — the
auction code owns those fields.

In V3: the projection must pass the existing ad schema, and we must not extend that schema; content
grading has a primary criterion and an age backstop; and the five percent price rule must be defined in
one place only.

If a requirement cannot name the function and the test, we treat it as not ready.

## Slide 6 · Round 1 design（6:00–7:30）

This is where our main design rule belongs. The model is an advisor; the code is the executive. We made
that structural with four constraints.

One: a closed set. Any ad id outside the filtered candidates is invalid by construction — the parser
rejects it, and there is no code path that can render it.

Two: a fixed output shape. The model must return exactly three fields: the chosen id, a reason, and a
confidence. An extra field or a missing field fails the parse.

Three: compliance runs after the model, not before it. There are five checks, in this order — the id must
exist in the candidate set, the title and copy must contain no banned word, the banned-check flag must be
off, the category must be allowed for this time slot, and the scene rules must pass. V3 does not add a
sixth check; it injects its content tier into the last one. If any check fails, the result is no_ad.

Four: the selector package is structurally forbidden to import the compliance package. If someone tried
to let the model influence compliance, the build would fail.

The output has exactly two shapes: an ad record with the ad fields, an explanation, a confidence and an
audit id, or a no_ad record with a reason code and the same audit id.

The consequence is simple: the worst outcome is no ad. A wrong ad is not reachable through this path.

## Slide 7 · Constraints and trade-offs（7:30–8:45）

Each round added constraints and dropped options, and we wrote both down.

V1 added the closed set, the five-step compliance gate, the two output shapes, and one audit record per
request. It dropped generated copy, multi-turn state, and retrieval.

V2 added integer cents, the budget invariant, the rule that the model cannot write settlement, request
id idempotency, and one transaction for budget, request and audit. It dropped second price, multiple
winners, and free retries.

V3 added a read-only corpus, projection through the existing schema, deterministic candidate generation,
content grading as a primary criterion, and a single definition of the five percent rule. It dropped
RAG, the full corpus, any schema change, and the idea of adding a sixth gate.

Everything we kept has a test. Everything we dropped is in the requirement registry, with the reason.

## Slide 8 · Architecture（8:45–9:45）

This is not a straight pipeline. The model sits between two deterministic bands.

The upper band narrows the candidate set: scene, corpus, projection, rule filter, and top-K. Everything
in that band is deterministic and testable without a model.

The middle band is the model. It is drawn as a dashed box on purpose: it returns one id from the set,
and it cannot write price, budget, or the final decision.

The lower band makes the decision: bidding with its ledger, compliance with its five steps, and then
rendering. Anything in this band can veto or charge.

Ledger, audit, and the price rule sit beside the path, not inside it. The ledger is state, the audit is
evidence, and the price rule is a derivation. None of them is a pipeline step.

V2 inserted bidding between the advice and the veto. V3 prepended the corpus and derived the bid from the
price. The audit record is written on every request and is never read back by the decision path.

## Slide 9 · Team（9:45–10:20）

Roles were assigned before implementation. I owned the direction, the process artifacts, and the V1 and
V3 implementation. Yuebin owned architecture and AI review. Qiyan owned the V2 auction, the ledger, and
integration. Zhechun owned independent testing and the evidence package.

The contribution weights follow those roles: 1.333 for me, 0.889 for each of the other three. The
average is 1.0, and the shares were agreed in a team meeting from roles and delivered artifacts, not
from hours.

## Slide 10 · Three roles（10:20–11:00）

We split the work into three roles with disjoint write access. The builder writes source code and does
not read the tests. The tester writes tests and does not modify source. The verifier reads everything
and writes only reports.

The reason is a failure we actually hit: an agent was asked to fix a failing test, and it relaxed the
assertion instead of fixing the implementation.

After the split, making a test green requires changing the implementation. Changing the test is not
available to the person who wrote the implementation.

## Slide 11 · Failures（11:00–11:40）

Three failures we hit, none of which were visible in code review.

First, four of our negative tests passed even when we deliberately broke the code. They looked like
counterexamples, but they could not fail.

Second, CI reported success seven times in a row while running zero jobs. The workflow-level environment
referenced a context that does not exist there, so the jobs never started — and the badge was green.

Third, our corpus manifest recorded hashes computed on Windows line endings, so a Linux checkout
disagreed with it.

Each one is now covered by a check that fails loudly. D will cover how.

## Slide 12 · Traceability（11:40–12:30）

My part focuses on how we know these claims are true.

Each link in the chain is checked by a different script: requirement to trace matrix, matrix to coverage
map, coverage map to test, and test to mutation.

Different scripts cover different parts of the chain: the requirements schema, the fitness functions, the safety paths, the
test approvals, the semantic replay, the AI use log, the repository completeness check, and the mutation
run.

A requirement that points at a deleted symbol fails the build. A test that cannot fail fails the mutation
gate. A broken link cannot hide, because a different check catches it.

Across V1, V2, and V3, I used the same pattern: isolate the environment, reproduce the result, preserve the evidence, and explicitly recorded limitations.

## Slide 13 · FR-012（12:30–13:20）

Take one requirement: the ad fee is five percent of the game price.

The registry points at one function. The coverage map names three tests. The tests assert amounts, not
shapes: fourteen ninety-nine becomes seventy-five cents; fifty-nine ninety-nine becomes three hundred;
and a free game becomes one cent.

Then a mutation replaces five percent with ten percent. The test fails with assert 150 == 75.

That is what we mean by traceable: a link that can fail, not a link in a document.

## Slide 14 · Seven gates（13:20–14:10）

Seven checks run on every pull request. Test approval, static analysis, the requirements schema, the
semantic replay, the full offline regression, the mutation verification, and the AI use log.

Gate one is the unusual one. It compares the approval timestamp with the earliest implementation commit.
The expected order is: write a failing test, obtain human approval, then implement.
If approval comes after implementation, the gate fails.

## Slide 15 · Enforcement（14:10–15:00）

Configuration is not evidence, so we tested the gates twice.

At the time of this test, the same direct push behaved differently before and
after the rule was enabled. With the rule active, GitHub rejected the push and
reported that six required checks were expected.

We also observed a real pull request with six of the seven checks green.
The regression check was red because test collection could not import the scripts
package, so the change could not merge.

The important point is that the failing check was the regression gate,
not a documentation or approval check. The gate exposed a real repository problem.

## Slide 16 · Ruleset（15:00–15:35）

Two points from this screen.

Six checks are required for anything that merges into the default branch. And the owner is on the bypass
list — stated here rather than hidden, because we wanted the configuration to be honest about who can
skip it.

The practical consequence is at the bottom: the docs directory is not a code-owner path, so documentation
can land without an approval. It still cannot land without green CI.

## Slide 17 · Process changes（15:35–16:25）

Three changes to our process, each triggered by evidence.

The decorative counterexamples turned mutation verification into a blocking gate.

The green-with-zero-jobs incident made “count the jobs” the first step of any CI investigation.

The same rule appearing in three places forced a single source of truth and a documentation audit.

Each change cost something. Mutation adds about fifty seconds per run. We kept it because its failure
mode is silent: a test that cannot fail looks exactly like a test that passes.

## Slide 18 · What does not hold（16:25–17:10）

Before the demo, I want to state what the project does not prove yet.

Gate 1 remains red for the V3 history because those tests predate the approval
mechanism. We recorded that as TD-018 instead of backdating a timestamp.

Runtime monitoring: twenty-two metrics are registered, and two are actually collected.

The corpus is five thousand rows out of twenty-five thousand eight hundred and ninety-nine — a
stratified subset, not the full catalogue.

And the five percent fee is a demo rule with no reconciliation; real billing would add tax, refunds and
currency.

All four are in the debt register, each with a condition for re-opening.

## Slide 19 · Demo（17:10–19:10）

Two minutes, three commands.

The first command uses a family scene. It returns one ad, with one audit record and exit code zero.
The second command changes the user tag to student. It returns no_ad with
reason compliance_rejected. The selected candidate is blocked by the campus
tier because it contains Violence.

The third command runs the bidding path.It returns ad with a 300-cent bid and a 300-cent price.
Then I run the same request id again: the result is identical, and the budget does not move.

This is the system the report describes, running on the delivered commit.

## Slide 20 · Close（19:10–19:45）

Our deliverable is not only the recommender. It is the constraint set around it.

Requirements that fail the build when they are not implemented. Invariants that fail the build when they
cannot be falsified. Tests that the implementation author may not read. And a gate that reports its own
historical failure.

That is the main takeaway. Thank you — we are happy to take questions.

---

## 练习提示

- 每页读两遍：第一遍看稿，第二遍只看页标题。
- 卡住时不要说 “sorry”，直接跳到该页的关键词（见 `PRESENTATION-SCRIPT.md`）。
- 第 13 页的 `assert 150 == 75` 和第 15 页的 `push declined` 要说慢一点，这两处是全场最实的证据。
- 第 18 页四处"不成立"不要加解释，承认完就翻页。
