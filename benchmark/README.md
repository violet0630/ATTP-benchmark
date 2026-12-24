# benchmark/ —— 当前数据目录

本目录存放 ATTP 基准实验**当前快照**的数据与产物（不含代码）。完整说明、指标速览与重建方式见上级 [README.md](../README.md)。

## 内容速览

| 路径 | 内容 |
|------|------|
| `scenarios/` | 274 个场景库（SQLite，traces + hop_ideals 理想标注）：`rt001`–`rt095` / `rs001`–`rs087` / `te001`–`te092` |
| `results/eval/<model>/` | 6 模型意图审计的逐场景 `{sid}_llm.db`（每模型 182 个）+ 标定/评测报告 json |
| `results/rq/gemini/` | RQ1-4 补充实验产物（gemini-3.1-flash-lite 主模型） |
| `results/rebuttal/` | 论文补充实验产物（红队实验 / 证据设计消融 / token 用量 / 转发时延），详见上级 README 的 3.4 节 |

模型目录：`chatgpt`(gpt-5.4) / `claude`(claude-sonnet-5) / `gemini`(gemini-3.1-flash-lite) / `glm-4.6` / `minimax-m3`(MiniMax-M3) / `qwen3.7-plus`。

> ⚠️ `results/eval/` 为 **pre-cubic** 结果（旧平方和 + R_S 配置）；主仓库现已改三次方 F=Σs³、R_S=200。详见上级 README 的「时效说明」。
>
> 早期 63 场景 / 5 模型快照（含协议对比、结构防御、论文 latex 表格）见 [`../archive/v1/`](../archive/v1/)。
>
> 数据可由主仓库 [`ATTP/test/benchmark`](https://github.com/invictus-z/ATTP) 的代码重建，详见上级 README [§4 数据来源与重建](../README.md#4-数据来源与重建)。
