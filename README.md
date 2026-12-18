# 费清风 · Fei Qingfeng

科研数据处理 / 仿真工程化方向。日常在做的两件事：把仿真与实验日志整理成可复核的数据，把数据处理流程做成别人能复现的工具。

## 方向

- 仿真 / 实验日志的清洗、缺失与异常处理、批量指标汇总
- 数据质量规则与可复现审计（输入指纹、配置快照、运行环境）
- 跨平台可复现的工程实践：测试、CI 矩阵、打包与文档

## 主要项目

**[SciData-Pipeline](https://github.com/wwweeerrr123/scidata-pipeline)** — 面向科研仿真 / 实验日志的轻量清洗与批量评测工具链（Python，MIT）。

- 多填充策略（median / mean / ffill / bfill / constant）与多异常策略（iqr / mad / zscore / percentile）
- 每次运行输出 `summary.json` + 可复现 `manifest`（输入 SHA256、配置快照、git commit、运行环境）
- 旧入口 `python src/run_batch.py --config ...` 保持兼容；同时提供 `scidata` 命令行
- 文档站：<https://wwweeerrr123.github.io/scidata-pipeline/>

## 引用

```bibtex
@software{fei2026scidata,
  author  = {Fei, Qingfeng and {费清风}},
  title   = {SciData-Pipeline: A Lightweight Data Cleaning and Batch
             Metrics Pipeline for Simulation/Experiment Logs},
  year    = {2026},
  version = {1.0.0},
  license = {MIT},
  url     = {https://github.com/wwweeerrr123/scidata-pipeline}
}
```

## 联系

- 项目问题与用法讨论：优先走对应仓库的 Issues / Discussions
- 投稿与合作：邮箱待补充
- 个人站点：<https://wwweeerrr123.github.io/scidata-pipeline/>

> 这里只写当前真实在做的事，不放任何虚构的统计数字。