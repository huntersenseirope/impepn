> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# Stock Trading Agent — Single-User, Local Primary Agent

![License](https://img.shields.io/badge/License-MIT-blue) ![Platform](https://img.shields.io/badge/platform-macOS-lightgrey)

Built on top of [vibe-stock](https://github.com/ThreeFish-AI/vibe-stock)'s deterministic stock-diagnosis foundation, this is a single-user primary Agent that uses local Claude Code (headless CLI subprocess channel) as its sole LLM brain: orchestration across four capability domains — **stock diagnosis · market monitoring · operation strategy · paper trading**. It is an orchestrator and session brain, not a new signal source (the only mandatory LLM segment of the five-stage pipeline is untouched).

![Main Agent two-layer architecture overview](docs/diagrams/main-agent/main-architecture/main-architecture.svg)

> **Red line**: This product's output is for learning and research reference only and does not constitute investment advice; the system does not place, modify, or cancel orders, and does not guarantee returns; **the paper trading system never connects to real order interfaces and is physically isolated from live trading** (NR-2).

## Relationship with vibe-stock (SSOT boundary)

| Source of truth | Repository | Content |
| :--- | :--- | :--- |
| Mechanism SSOT | [ThreeFish-AI/vibe-stock](https://github.com/ThreeFish-AI/vibe-stock) | Diagnosis Skill routing shell (SKILL.md), references/01–11 specs, strategy library, the six scripts, batch and monitoring reference implementations |
| Product implementation SSOT | This repository | Research report, product and technical proposal, architecture diagrams, prototypes, implementation specs and code for CCClient / Loop / assertor / paper engine / panel / budget gate, NR-1~NR-5 product red lines |

This product installs the vibe-stock Skill (a symlink at `~/.claude/skills/vibe-stock` pointing to its clone) to launch the diagnosis pipeline in the form `/vibe-stock <code>`; references to vibe-stock mechanisms always use absolute links to its repository, and its spec sentences are not restated here (no second source of truth is created).

## Key Documents

- [docs/research/main-agent.md](docs/research/main-agent.md) — preliminary technical and product research report (159-agent pipeline, 646 findings, 14 chapters + exclusion list)
- [docs/research/main-agent-proposal.md](docs/research/main-agent-proposal.md) — product and technical proposal (19 sections across two parts; M1/M2/M3 phases, 13 inherited red lines + NR-1~5, decision points D1–D8, risk map R-01~R-13)
- Four architecture diagrams (archify grade-A four-piece set): [overview](docs/diagrams/main-agent/main-architecture/main-architecture.svg) · [Loop sequence](docs/diagrams/main-agent/agent-loop-sequence/agent-loop-sequence.svg) · [state dataflow](docs/diagrams/main-agent/state-extension-dataflow/state-extension-dataflow.svg) · [paper trading lifecycle](docs/diagrams/main-agent/paper-trading-lifecycle/paper-trading-lifecycle.svg)
- Four-page product prototypes (synthetic data): [today overview](docs/prototypes/main-agent/overview.png) · [diagnosis workbench](docs/prototypes/main-agent/diagnosis.png) · [monitoring and T2 review](docs/prototypes/main-agent/monitor-advice.png) · [paper trading](docs/prototypes/main-agent/paper.png)

## Install and Run

Prerequisites: [uv](https://docs.astral.sh/uv/), macOS, and optionally a local `claude` CLI (the dry-run channel is used if it's absent).

```bash
git clone https://github.com/ThreeFish-AI/stock-trading-agent.git
cd stock-trading-agent
uv sync                       # 建 .venv 并按 uv.lock 锁定依赖
uv run pytest -q              # 测试门禁（全绿才可提交）
uv run stock-trading-agent selftest   # 仓级 selftest（与 pytest 同源判据）
uv run stock-trading-agent serve      # 本地面板（127.0.0.1:8730：Loop 运行时 + htmx 轮询，dry-run 通道）
STA_ALLOW_REAL_CC=1 uv run stock-trading-agent probe   # 真实 CC 通道探针（不带 env 即 dry-run 报告）
uv run stock-trading-agent run-once --kind diagnose_quick --code 600519  # CLI 消费一单（与 serve 抢 daemon 锁）
uv run stock-trading-agent paper-import --file ~/.vibe-stock/reports/_scans/<日期-组>/portfolio/allocation.json  # allocation 导入三批建仓
uv run stock-trading-agent paper-eod        # paper 日终驱动（--date 补跑；serve 内 16:05+ 市场钟面自动）
uv run stock-trading-agent archive-state    # 六桶状态归档（默认 dry-run，--apply 落盘；见 12-orchestration §⑯）
uv run stock-trading-agent repair-decisions # 决策链断链一次性修复（保行重链+备份）
```

Panel pages ①②③④⑤⑥⑦ are all fully rendered (SSE live stream + first paint on load + 180s polling fallback; ④ paper trading confirmation queue + equity curve + performance three-cell, ⑤ advice card library + detail four-block, ⑥ ex-post track record, pre-market morning report / post-market review action-item cards; local vendor, zero CDN); keyboard accessible (tablist + :focus-visible) with a global error banner (data channel anomalies are visible). T1 auto-refresh (zero-LLM monitor ledger → rerun after close to produce a new context-pack) runs resident alongside the panel process. The real CC channel (headless CLI subprocess: timeout SIGINT→SIGKILL state machine, stream-json parsing, audit archiving) is enabled via `STA_ALLOW_REAL_CC=1` and defaults to dry-run.

### launchd fourth slot (panel daemon, optional)

```bash
mkdir -p ~/.vibe-stock/agent/logs
sed -e "s|__REPO_PATH__|$(pwd)|g" -e "s|__HOME__|$HOME|g" \
    ops/launchd/com.threefish.stocktrading.agent.plist > ~/Library/LaunchAgents/com.threefish.stocktrading.agent.plist
```
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.threefish.stocktrading.agent.plist
```

与 vibe-stock 三槽并存收编不替代；逐键取值与运维见 [docs/ops/launchd.md](docs/ops/launchd.md)。交易日验证（D8 定谳、T2 出卡真跑）见 [docs/ops/trading-day-verify.md](docs/ops/trading-day-verify.md)。

## 仓库结构

```text
├── AGENTS.md               # 协作规约：SSOT 边界、红线（NR-1~5）、测试门禁、目录速查
├── CHANGELOG.md            # 版本登记（Keep a Changelog，0.0.x patch 序列）
├── docs/
│   ├── research/           # 调研报告与产品技术方案（自 vibe-stock 0.0.28 迁入）
│   ├── diagrams/main-agent/  # 四张架构图 archify A 档四件套
│   ├── prototypes/main-agent/  # 四页产品原型（自包含 HTML + 整页 PNG，全合成数据）
│   ├── specs/              # 实施规约：12-orchestration.md + 13-paper.md + 14-design-system.md
│   ├── ops/                # 运维文档：launchd 安装、升级 runbook、交易日验证、评审记录
│   └── .agents/            # knowledge-map（文档统一入口）+ issue.md
├── ops/                    # 运维件（与 src/ 同级）：
│   ├── launchd/            #   第四槽 LaunchAgent 模板（面板守护）+ d8 采样槽模板
│   ├── upgrade-gate/       #   CLI 升级门禁基线（pinned.json + 快照族）
│   ├── state_probe.py      #   状态根只读巡检　┆ upgrade_changelog.py 网络层（仅 ops/ 有网络）
│   └── d6_sdk_compare.py / d8_probe.py  # SDK 对照与 D8 采样脚本
├── src/stock_trading_agent/
│   ├── cc_client/          # CCRequest/CCClient 契约、CLI 旗标构建、dry-run 与真实 headless 通道（STA_ALLOW_REAL_CC=1 门）
│   ├── loop/               # 意图路由（YAML 零 LLM）、NR-3 断言器、Loop 六段、T1 刷新链、
│   │                       # monitor 监听（watchfiles）、paper 日终驱动、LoopRuntime 消费者（daemon/queue 双锁）
│   ├── state/              # ~/.vibe-stock/agent/ 状态布局、原子写、hash 链 decision log
│   ├── paper/              # 模拟盘引擎：批状态机、严格穿价撮合、费用栈、逐笔确认、allocation 导入
│   ├── budget/             # 预算闸（默认关）
│   └── server/             # FastAPI 本地面板：只读态 + 提交半边 + monitor 投影 + htmx fragment
├── tests/                  # unit（纯函数）+ integration（tmp 状态目录端到端）
└── .github/workflows/ci.yml  # uv sync → ruff → pytest
```

## 免责

本项目输出仅供学习与研究参考，不构成投资建议；不下单、不保证收益；模拟绩效均为假设性推演（含费用与滑点），全部产物带 AI 生成标注、用户复核前置。

## License

MIT © 2026 ThreeFish-AI


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
