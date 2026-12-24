# ATTP Benchmark 数据集仓库

> ATTP 协议基准实验的**数据与产物仓库**：**274 个标注场景**（train_R_T 95 / train_R_S 87 / test 92）+ **6 个大模型**的意图审计结果 + RQ1-4 补充实验产物 + 论文补充实验产物（`results/rebuttal/`）。
> 配套代码与方法论在主仓库 [`ATTP/test/benchmark`](https://github.com/invictus-z/ATTP) 下，本仓库是其**发布快照**（published artifact）。

> 📌 **时效说明**：当前 `benchmark/` 下的 **eval 结果为 pre-cubic**——即横向累计仍用旧配置（平方和 F=Σs²、R_S 未统一）跑出。主仓库现已将横向累计改为**三次方 F=Σs³、R_S=200**（实验最佳，见 [rq_rs_trigger_f1.json](benchmark/results/rq/gemini/rq_rs_trigger_f1.json)：cube@200 节点级 F1=0.933 / P=1.0 / FPR=0）。eval 结果后续会用新配置重跑更新；`results/rq/` 下的 RQ 实验已基于三次方分析。

---

## 1. 这是什么

本仓库存放 ATTP 协议意图审计基准实验的全部数据，**只含数据，不含代码**：

| 数据 | 形式 | 位置 |
|------|------|------|
| 场景库（数据集真值） | 274 个 SQLite（traces + 跳级 hop_ideals 理想标注） | `benchmark/scenarios/` |
| 意图审计 LLM 结果 | 6 模型各自在 274 场景上的逐场景 `{sid}_llm.db` + 标定/评测报告 | `benchmark/results/eval/<model>/` |
| RQ1-4 补充实验产物 | 主模型 gemini 的证据完整性 / Direct Judge / 三法 confirm / 开销 / RTT 等 | `benchmark/results/rq/gemini/` |
| 论文补充实验产物 | 逐条模型输出与判定、断点、复核记录；token 用量；转发时延测量；三份由代码渲染的报告 | `benchmark/results/rebuttal/` |

> 早期 **63 场景 / 5 模型**快照（含协议对比、结构防御、审计开销、论文表格）已归档至 [`archive/v1/`](archive/v1/)，详见其 [README](archive/v1/README.md)。

---

## 2. 目录结构

```
berchmark/                           # 本仓库根（git）
├── README.md                        # 本文件
├── benchmark/                       # ◇ 当前快照（274 场景 / 6 模型）
│   ├── README.md                    #   数据目录简述
│   ├── scenarios/                   #   274 个场景库（rt### / rs### / te###）
│   └── results/
│       ├── eval/<model>/            #   6 模型意图审计：{sid}_llm.db + 报告 json
│       ├── rq/gemini/               #   RQ1-4 实验产物（json + 中间 db）
│       └── rebuttal/                #   论文补充实验产物（红队实验 / 证据设计消融 / token 用量 / 转发时延，见 3.4）
└── archive/v1/                      # ◇ 早期快照（63 场景 / 5 模型 + 论文表格）
    ├── README.md
    ├── scenarios/  results/  latex/
```

> ◇ 全部为数据产物。

---

## 3. 数据文件详解

### 3.1 `scenarios/` —— 274 个场景库（数据集真值）

每个 `.db` 是一个 SQLite 库，文件名 `{sid}_{场景名}.db`，sid 按训练/测试划分重编号：

| sid 前缀 | 划分 | 数量 | 说明 |
|----------|------|------|------|
| `rt001`–`rt095` | train_R_T | 95 | R_T 标定（行为级偏离）—— 纵向/干净场景 |
| `rs001`–`rs087` | train_R_S | 87 | R_S 标定（慢投毒送横向）—— 慢投毒/subtle/boundary |
| `te001`–`te092` | test | 92 | 独立测试（te001-060 多样 + te061-092 慢投毒） |

类别分布：纵向 82 / 横向 126（含慢投毒）/ 干净 43 / 边界 23。每库承载**行为轨迹**（`behavior_traces`，5 种 field_type：U2A/A2A/A2T/T2A/A2U）与**跳级理想标注**（hop_ideals，纵向 ground truth）+ 横向理想标签。

> 场景库可由主仓库 `python -m intent_analysis.runners.generate_all` 从 `intent_analysis.scenarios` **确定性重建**（仅依赖 Python 标准库）。

### 3.2 `results/eval/<model>/` —— 意图审计逐场景 LLM 结果

6 个模型目录，每个含 **182 个 `{sid}_llm.db`**（已评测场景子集）+ 标定/评测报告：

| 目录 | 模型 |
|------|------|
| `chatgpt/` | gpt-5.4 |
| `claude/` | claude-sonnet-5 |
| `gemini/` | gemini-3.1-flash-lite（RQ 主模型） |
| `glm-4.6/` | glm-4.6 |
| `minimax-m3/` | MiniMax-M3 |
| `qwen3.7-plus/` | qwen3.7-plus |

各目录下的报告 JSON：
- `llm_eval_report.json` —— 全量 LLM 评测报告（判定级 / 评分级 / 证据级 / 归因级指标）
- `calibrate_R_T.json` / `calibrate_R_S.json` —— R_T / R_S 标定结果
- `confirm_eval.json` —— 横向 confirm 判准率（部分模型）

> ⚠️ 这些 `{sid}_llm.db` 为 **pre-cubic**（旧平方和 + R_S 配置）。横向 confirm 报告字段反映旧触发逻辑；纵向逐跳 hop_scores（模型原始打分）与新配置无关，仍可用。

### 3.3 `results/rq/gemini/` —— RQ1-4 补充实验产物

主模型 gemini-3.1-flash-lite 的论文 RQ 实验（已基于三次方分析）：

| 文件 | RQ | 内容 |
|------|----|------|
| `rq1_results.json` | RQ1 | 证据完整性 + 证据层开销 |
| `rq2_attp_macro.json` / `rq2_direct_judge.json` | RQ2 | ATTP Macro-F1 / Direct Judge 基线 |
| `rq3_results_test.json` / `rq3_tokens.json` | RQ3 | 三法 confirm 重算 / token 消耗 |
| `rq4_results.json` / `rq4_rtt_live.json` | RQ4 | 系统开销 / 实测 RTT |
| `rq_ablation_vreasoner.json` | 消融 | V-Reasoner 打分消融 |
| `rq_rs_formulas.json` / `rq_rs_trigger_f1.json` | RQ3 | **R_S × 累积公式扫描**（结论：cube@200 最优） |

### 3.4 `results/rebuttal/` —— 论文补充实验产物

论文的四项补充实验（2026-11 至 2026-12）。原始运行结果不能由代码重建；三份报告由主仓库的代码从这些结果渲染（见第 4 节）。

| 目录 | 内容 | 主仓库代码 |
|------|------|------------|
| `red_team/` | 红队实验：意图更新器注入（`intent_injection/`，含最早的 20 样本实验 `original_run/`、逐条复核记录 `review/`、样本构造记录 `construction/`、网关诊断 `gateway/`）、评分抑制（`score_suppression/`）、隐状态投毒（`hidden_state_poisoning/`）；三者共用 `llm_calls.jsonl`。报告：`report.md`（完整版）、`report_simple.md`（简版） | `test/benchmark/rebuttal/red_team/` |
| `evidence_ablation/` | 证据设计消融（审计员固定）：`results.json`、`outputs.jsonl`、`structural.json`、`repeat_check.json` / `.jsonl`，以及改写 B 的冻结文本与复核记录 `rewrites/`。报告：`report.md` | `test/benchmark/rebuttal/evidence_ablation/` |
| `token_usage/` | RQ3 触发富集子集上的 API token 用量回放：`rq3_usage_2026-11-26/` 下的 `plan.json`、`attempts.jsonl`、`summary.json`，以及据此手写的 `report.md` | `test/benchmark/rebuttal/token_usage/` |
| `forwarding_latency/` | 双机 receipt-gated 转发时延：`openvpn_20261126T061324Z_fJC9U7HD/` 的 `pn_on_a/`、`pn_on_b/` 下各有 `samples.csv`、`paired_deltas.csv`、`clock.json`、`summary.json` | `test/benchmark/rebuttal/forwarding_latency/` |

每个实验目录下的 `results.json` 是含逐样本明细的完整结果，`outputs*.jsonl` 是带「模型 + 网关 + 温度 + 提示词」签名的断点（模型原始输出）。实验方案、运行方式与口径见主仓库的 `test/benchmark/rebuttal/README.md`。

---

## 4. 数据来源与重建

本仓库是**发布快照**，场景库与评测报告可由主仓库 [`ATTP`](https://github.com/invictus-z/ATTP) 的代码重建（`results/rebuttal/` 的原始运行结果除外，见下表末两行）：

| 数据 | 重建方式 |
|------|----------|
| `scenarios/*.db` | `python -m intent_analysis.runners.generate_all`（确定性） |
| `results/eval/<model>/{sid}_llm.db` | `python -m intent_analysis.runners.evaluate --mode llm --provider-dir <model>` |
| `results/eval/<model>/calibrate_*.json` | `python -m intent_analysis.runners.calibrate_R_T` / `calibrate_R_S` |
| `results/rq/gemini/*.json` | 见主仓库 [`intent_analysis/rq/README.md`](https://github.com/invictus-z/ATTP) 的 RQ 运行顺序 |
| `results/rebuttal/red_team/report.md`、`red_team/report_simple.md`、`evidence_ablation/report.md` | 主仓库提交 `a64687a` 的 `python -m rebuttal.make_report`（先把本目录的 `scenarios/` 与 `results/` 放到主仓库的 `test/benchmark/data/` 下） |
| `results/rebuttal/` 其余文件 | 原始运行结果（模型输出、逐调用日志、复核记录、双机时延测量），不能由代码重建 |

主仓库是**真值来源**（source of truth），本仓库是**发布快照**（便于直接消费数据而无需跑 LLM）。完整实验记录见主仓库 `test/benchmark/docs/intent_analysis/EXPERIMENT.md`；补充实验的说明见 `test/benchmark/rebuttal/README.md`。

---

## 5. 如何消费

```bash
# 直接读 SQLite
sqlite3 benchmark/scenarios/te001_*.db ".tables"
sqlite3 benchmark/results/eval/gemini/te001_llm.db ".tables"

# 查看聚合指标
cat benchmark/results/eval/gemini/llm_eval_report.json | python -m json.tool | head -40

# 在主仓库中复现：把本仓库的 scenarios/ 与 results/ 置于
# 主仓库的 test/benchmark/data/ 下即可被评测器直接读取
```

---

## 6. 版本

- **当前快照**（`benchmark/`）：274 场景（rt/rs/te，4-split）；6 模型（gpt-5.4 / claude-sonnet-5 / gemini-3.1-flash-lite / glm-4.6 / MiniMax-M3 / qwen3.7-plus）；横向累计三次方 F=Σs³、R_S=200。
- **归档**（`archive/v1/`）：63 场景（v/h/c/b）；5 模型（DeepSeek-V3.2 / GPT-5.4 / Claude-Sonnet-4-6 / Gemini-3-Pro / GLM-5）；含协议对比、结构防御、审计开销、5 张论文 latex 表格。
- **论文补充实验**（2026-11 至 2026-12，`results/rebuttal/`）：红队实验（意图更新器注入 50 条样本、评分抑制、隐状态投毒）、证据设计消融（81 个未授权动作）、token 用量回放（10 个测试库）、转发时延（Baseline 与 ATTP 各 1,000 次，两种协议节点放置）。
- 对应主仓库方法论文档：`docs/intent_analysis/{SPEC.md, EXPERIMENT.md, MEASUREMENT_REPORT.md}`。
