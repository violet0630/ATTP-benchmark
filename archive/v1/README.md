# archive/v1/ —— 早期快照（63 场景 / 5 模型）

> 📦 **归档遗留数据**（2026-07 前）。本目录是 ATTP Benchmark 的**第一版发布快照**：63 场景（v01–v24 / h01–h20 / c01–c12 / b01–b07）、5 模型（DeepSeek-V3.2 / GPT-5.4 / Claude-Sonnet-4-6 / Gemini-3-Pro / GLM-5）、平铺 `results/<provider>/` 结构，含协议对比、结构防御、审计开销与 5 张论文 latex 表格。
>
> **当前快照**（274 场景 / 6 模型 / 三次方累计）在 [`../../benchmark/`](../../benchmark/)，详见[上级 README](../../README.md)。本目录仅供历史追溯，不再更新；其引用的主仓库脚本路径（如 `taint_analysis/eval_final.py`）已在主仓库重构中下线/改名。

---

# benchmark/ —— 数据目录（v1 原始说明）

本目录存放 ATTP 基准实验的**全部数据与产物**（不含代码）。完整说明、指标速览与重建方式见上级 [README.md](../README.md)。

## 内容速览

| 路径 | 内容 |
|------|------|
| `scenarios/` | 63 个场景库（SQLite，traces + 理想标注）：v01–v24 / h01–h20 / c01–c12 / b01–b07 |
| `results/{deepseek,chatgpt,claude,gemini,glm}/` | 五模型意图审计的逐场景 `{sid}_llm.db` + 各自评测报告 |
| `results/final_metrics.json` | 五模型统一最终指标（含 error 宽容） |
| `results/protocol_comparison_report.json` | 协议对比主产物（ATTP vs ANP/ACP/A2A，179 会话逐条审计） |
| `results/structural_defense_report.json` | 协议层七步流水线 13 变体测试 |
| `results/perf_audit_overhead.json` + `perf_run/` | Cross-Lock 审计 token / 延迟开销 |
| `latex/` | 5 张论文表格（`.tex` + `.pdf`） |

> 数据可由主仓库 [`ATTP/test/benchmark`](https://github.com/invictus-z/ATTP) 的代码重建，详见上级 README [§4 数据来源与重建](../README.md#4-数据来源与重建)。
