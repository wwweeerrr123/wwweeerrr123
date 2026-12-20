<div align="center">

<img src="https://raw.githubusercontent.com/wwweeerrr123/wwweeerrr123/main/assets/hero-galaxy.svg?v=1" width="100%" alt="Rotating galaxy banner" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=800&color=2F81F7&center=true&vCenter=true&width=560&lines=Reproducible+data+pipelines+for+simulation+logs;YAML+declared+rules%2C+one+command%2C+auditable+manifest;Packaged+as+a+DeepSeek+Harness+native+tool" alt="Typing SVG" />

**GreenRune · 费清风**

把仿真与实验日志清洗成「论文里敢写、评审能复现」的指标，<br />
再把整条流程打包成别人装得上、跑得通、查得到的工具。

[![CI](https://github.com/wwweeerrr123/scidata-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/wwweeerrr123/scidata-pipeline/actions/workflows/ci.yml)
[![CodeQL](https://github.com/wwweeerrr123/scidata-pipeline/actions/workflows/codeql.yml/badge.svg)](https://github.com/wwweeerrr123/scidata-pipeline/actions/workflows/codeql.yml)
[![Release](https://img.shields.io/github/v/release/wwweeerrr123/scidata-pipeline?label=release)](https://github.com/wwweeerrr123/scidata-pipeline/releases)
[![npm](https://img.shields.io/npm/v/dsh-scidata-plugin?label=dsh-scidata-plugin&color=CB3837&logo=npm)](https://www.npmjs.com/package/dsh-scidata-plugin)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](https://github.com/wwweeerrr123/scidata-pipeline/blob/main/LICENSE)
[![Python 3.9–3.13](https://img.shields.io/badge/python-3.9%20%7C%203.13-blue)](https://github.com/wwweeerrr123/scidata-pipeline)
[![Docs](https://img.shields.io/badge/docs-mkdocs--material-4B8BBE)](https://wwweeerrr123.github.io/scidata-pipeline/)

</div>

## 🔭 重点

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wwweeerrr123/wwweeerrr123/main/assets/cozy-coding-loop-dark.gif?v=3" /><img align="right" width="352" alt="Cozy coding loop" src="https://raw.githubusercontent.com/wwweeerrr123/wwweeerrr123/main/assets/cozy-coding-loop-light.gif?v=3" /></picture> **可复现的数据管线**：清洗口径固定在 YAML（列、填充策略、异常策略、`iqr_k`），同一份配置复跑逐位一致；每次运行自动写 `manifest`——输入 SHA256、配置快照、git commit、Python/pandas 版本、UTC 时间。
- **质量门禁进 CI**：`scidata validate` 跑必需列、最小行数、缺失比例、取值范围、唯一性，可直接挡在合并之前；默认截断不删行，`rows_in == rows_out` 能当审计条件用。
- **生态适配**：把 CLI 包成 DeepSeek Harness 原生工具插件（TypeScript 只做 schema、spawn、取消与超时，清洗逻辑仍在 Python），发布到 npm 并接入社区目录。

<br clear="right" />

## 🧩 精选项目

**[SciData-Pipeline](https://github.com/wwweeerrr123/scidata-pipeline)**<br />Python · pandas · numpy · PyYAML · pytest<br />
科研仿真 / 实验日志的清洗与批量指标：一份 YAML in，一条命令产出 cleaned + summary + manifest + report；大文件走 `chunksize` 两遍扫描，分块与单遍结果严格一致。

**[dsh-scidata-plugin](https://www.npmjs.com/package/dsh-scidata-plugin)**<br />TypeScript · Node.js · yaml<br />
同一套能力的 DSH 插件：暴露 `scidata_demo` / `scidata_run` / `scidata_validate`，支持临时派生配置覆盖 `chunksize` 与异常策略，取消、超时、进程树清理齐全；`0.2.0` 已发布。

- `pip install -e ".[dev]" && scidata demo` — Python CLI：30 行示例数据端到端出 cleaned / summary / manifest / report
- `npm i dsh-scidata-plugin` — 或装成 DSH 插件，在 Agent 里直接调这三个工具

文档站 <https://wwweeerrr123.github.io/scidata-pipeline/>　·　发布记录 [releases](https://github.com/wwweeerrr123/scidata-pipeline/releases)（当前 v1.0.3，MIT）

## 🌱 开源

✅ **已合并**　[awesome-dsh-plugin#24699](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/24699) — 把插件录入 dsh 社区插件目录<br />
🕓 **review 中**　[awesome-deepseek-harness-plugins#1266](https://github.com/imsai-sh/awesome-deepseek-harness-plugins/pull/1266) — 录入 1024 Store 的 catalog<br />
🕓 **审核中**　**dsh.so 插件索引** — 已提交 0.2.0 条目，等待维护者审核

**协作方式**：自己的仓库也走 PR，最近一次提交 main 上 23 个 check 全部通过才合；外部只提交能复现的修复与目录条目，不刷不存在的数据。发现问题请直接开 Issue / PR，别人也搜得到答案。

## 🛠 技术栈

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,docker,ts,nodejs,pnpm,git,github,githubactions,linux,bash,vscode,markdown&perline=12" alt="Tech stack" />
  <br />
  <b>数据</b>　pandas · numpy · PyYAML　｜　<b>质量</b>　pytest · ruff · mypy · CodeQL　｜　<b>文档</b>　mkdocs-material
</p>

## 🐍 贡献

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wwweeerrr123/wwweeerrr123/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/wwweeerrr123/wwweeerrr123/output/github-snake.svg" alt="Contribution snake" />
  </picture>
</p>

<div align="center">徽章与卡片都是实时链接：CI / CodeQL 反映当次提交的真实状态，release 与 npm 版本指向线上产物，没有写死的数字。</div>