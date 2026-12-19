# 费清风 · Fei Qingfeng

[![CI](https://github.com/wwweeerrr123/scidata-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/wwweeerrr123/scidata-pipeline/actions/workflows/ci.yml)
[![CodeQL](https://github.com/wwweeerrr123/scidata-pipeline/actions/workflows/codeql.yml/badge.svg)](https://github.com/wwweeerrr123/scidata-pipeline/actions/workflows/codeql.yml)
[![Docs](https://github.com/wwweeerrr123/scidata-pipeline/actions/workflows/docs.yml/badge.svg)](https://wwweeerrr123.github.io/scidata-pipeline/)
[![Release](https://img.shields.io/github/v/release/wwweeerrr123/scidata-pipeline?label=release)](https://github.com/wwweeerrr123/scidata-pipeline/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/wwweeerrr123/scidata-pipeline/blob/main/LICENSE)

科研数据处理 / 仿真工程化方向。在做两件事：把仿真与实验日志整理成可复核的数据；把这条流程做成别人能直接复现的工具。

> 徽章都是实时链接：CI 与 CodeQL 反映当次提交的真实状态，Release 指向最新版本，没有写死的数字。

## 方向

- 仿真 / 实验日志的清洗、缺失与异常处理、批量指标汇总
- 数据质量规则与可复现审计（输入指纹、配置快照、运行环境）
- 跨平台可复现的工程实践：测试矩阵、CI、打包与文档

## 主要项目

### [SciData-Pipeline](https://github.com/wwweeerrr123/scidata-pipeline)

面向科研仿真 / 实验日志的轻量清洗与批量评测工具链（Python 3.9–3.13，MIT）。

一句话：**一份 YAML 声明口径，一条命令产出清洗结果、指标汇总与可追溯审计 manifest**，让论文与报告里的数字能被别人复算。

```bash
git clone https://github.com/wwweeerrr123/scidata-pipeline.git
cd scidata-pipeline && pip install -e ".[dev]"
scidata demo        # 输出：填充缺失 1 个，截断异常 1 个，样本数 30
```

| 能力 | 说明 |
| --- | --- |
| 填充策略 | median / mean / ffill / bfill / constant，可按列指定 |
| 异常策略 | iqr / mad / zscore / percentile，支持多策略取交集 |
| 可追溯 | 每次运行写 `manifest`：输入 SHA256、配置快照、git commit、Python/pandas 版本 |
| 质量门禁 | `scidata validate` 校验必需列、行数、缺失率、取值范围、唯一性，可直接进 CI |
| 兼容 | 老入口 `python src/run_batch.py --config ...` 仍然可用 |

- 文档站：<https://wwweeerrr123.github.io/scidata-pipeline/>
- 发布记录：<https://github.com/wwweeerrr123/scidata-pipeline/releases>
- 个人维护的开源项目；未发布到 PyPI —— 可用上面的 `pip install -e .`，或从 [Release](https://github.com/wwweeerrr123/scidata-pipeline/releases/latest) 下载 `scidata_pipeline-1.0.3-py3-none-any.whl` 后 `pip install ./scidata_pipeline-1.0.3-py3-none-any.whl`

## 引用

```bibtex
@software{fei2026scidata,
  author  = {Fei, Qingfeng and {费清风}},
  title   = {SciData-Pipeline: A Lightweight Data Cleaning and Batch
             Metrics Pipeline for Simulation/Experiment Logs},
  year    = {2026},
  version = {1.0.3},
  license = {MIT},
  url     = {https://github.com/wwweeerrr123/scidata-pipeline}
}
```

## 联系

- 用法问题、bug、想法：优先在对应仓库开 Issue / Discussion，这样别人也能搜到答案
- 代码走查与评审建议：欢迎直接提 PR，或在该仓库的 PR 里留言

---

<sub>这里只写当前真实在做的事与可直接验证的状态，不写虚构的统计数据。</sub>