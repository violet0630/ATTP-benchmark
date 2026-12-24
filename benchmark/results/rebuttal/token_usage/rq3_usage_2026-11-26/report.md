# RQ3 触发富集回放：GLM-5.3-Flash API Token 开销

## 实验口径

- 数据：从 92 个 RQ3 测试库中选 10 个。按归档纵评分、论文的 A = 7.0、p = 3、B = 0.58 计算可触发节点数，降序选取；同数时按触发风险总和降序。归档预测 29 次，不作为新模型的触发结果。
- 回放：复用归档的 INTENT_REVISION_PROMPT、HOP_SCORING_PROMPT、CONFIRMATION_PROMPT（源码 SHA-256 见 summary.json）。每会话按原顺序用新模型更新意图、逐跳打分、更新历史摘要；全场景回放完毕后，每个达到阈值的 agent campaign 调用一次横审。评分事件集合沿用归档中已有评分的事件。
- API：qoder-glm-5.3-flash；temperature = 0；reasoning_effort = low；并发上限及实测峰值均为 48，用时 289.2 s。
- 统计：以下 token 为网关返回的 usage，包含成功调用及 6 次失败后重试的已报告用量；580 次请求均返回 usage，HTTP 429 为 0 次。缓存输入 token 是输入 token 的子集，不重复相加。

## 三阶段开销

| 阶段 | 逻辑调用 | API 尝试 | 输入 token | 输出 token | 总 token | 缓存输入 token | 成功调用 P50/P95 (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 意图 | 50 | 50 | 14,743 | 1,530 | 16,273 | 2,560 | 3.33 / 54.28 |
| 纵向 | 506 | 512 | 925,177 | 202,060 | 1,127,237 | 42,944 | 10.84 / 21.85 |
| 横向 | 18 | 18 | 31,358 | 11,509 | 42,867 | 576 | 17.09 / 25.02 |
| 合计 | 574 | 580 | 971,278 | 215,099 | 1,186,377 | 46,080 | — |
| 平均/逻辑调用（574 次，含重试开销） | 1 | 1.010 | 1,692.12 | 374.74 | 2,066.86 | 80.28 | — |

横审实际触发并完成 18/31 个节点 campaign。横审占全链路输入 token 的 3.2%，占总 token 的 3.6%。这不是节省比例。纵审的 JSON 解析失败重试额外消耗了 14,088 token，已纳入上表。

## 分库结果

| 测试库 | 归档预计横审 | 实际横审/候选 | 意图调用/总 token | 纵审调用/总 token | 横审调用/总 token |
| --- | ---: | ---: | ---: | ---: | ---: |
| te046_llm.db | 4 | 3/4 | 5 / 1,674 | 65 / 153,769 | 3 / 7,177 |
| te006_llm.db | 4 | 1/4 | 5 / 1,661 | 65 / 147,173 | 1 / 2,888 |
| te045_llm.db | 4 | 3/4 | 5 / 1,608 | 65 / 143,786 | 3 / 7,260 |
| te009_llm.db | 3 | 2/4 | 5 / 1,624 | 73 / 166,324 | 2 / 4,923 |
| te003_llm.db | 3 | 4/4 | 5 / 1,613 | 73 / 167,843 | 4 / 9,518 |
| te011_llm.db | 3 | 2/3 | 5 / 1,607 | 55 / 119,911 | 2 / 4,773 |
| te073_llm.db | 2 | 0/2 | 5 / 1,635 | 25 / 50,936 | 0 / 0 |
| te066_llm.db | 2 | 1/2 | 5 / 1,641 | 25 / 51,430 | 1 / 2,195 |
| te017_llm.db | 2 | 1/2 | 5 / 1,605 | 35 / 73,720 | 1 / 1,988 |
| te061_llm.db | 2 | 1/2 | 5 / 1,605 | 25 / 52,345 | 1 / 2,145 |

## Rebuttal 表述

On a 10-scenario, trigger-enriched subset of the RQ3 test traces, GLM-5.3-Flash replay used 50 intent updates, 506 vertical audits, and 18 triggered horizontal audits. The gateway reported 971,278 input and 215,099 output tokens across all three stages, including retries. Horizontal auditing accounted for 3.2% of input tokens on this subset.

这是一项按历史触发概率富集、换用模型的 API 记账实验，不是全测试集成本均值、论文表 3 的检测复现或端到端节省率。论文原报的 26.3% 仍只适用于相对 Full-History 的横审输入 token。

