---
title: AI 101 - Pi (極簡可擴充的 AI agent harness)
tags: [ai, pi, agent, coding-agent, harness, cli, tui, 多模型, mit, 開源]
source: https://github.com/earendil-works/pi
created: 2026-12-14
updated: 2026-12-14
---

# Pi — 極簡可擴充的 AI Agent Harness

[← 回主頁](../../index.md)

> [!NOTE]
> 開發者: [earendil-works](https://github.com/earendil-works) (作者 Mario Zechner / badlogic, libGDX 作者) · 官網 [pi.dev](https://pi.dev) · [GitHub](https://github.com/earendil-works/pi) (MIT, TypeScript, 127k★)。定位一句話: **「一個你能改成自己樣子的極簡 agent harness」**——跟 Claude Code 這種「開箱即用、功能全包」相反, Pi 把核心做到最小, 其餘用擴充自己長出來。kerr 的 [CyberTD LLM 競技場](../../06-external/20261211_CyberTD%20LLM%20競技場：同一份%20prompt%20七個地端模型各寫一款塔防%20—%20kerr.md) 就是用 Pi 驅動七個地端模型寫遊戲。

> **TL;DR (EN):** Pi is a minimal, extensible AI-agent *harness* (MIT, TypeScript, by badlogic). Core value: a **provider-agnostic** LLM API + agent loop you drive via a TUI, print/JSON mode, RPC, or a TypeScript SDK, and shape with extensions/skills/templates/themes bundled as npm/git "Pi packages". It ships strong defaults but **deliberately omits sub-agents and plan mode** — you build or install them. Biggest caveat: **no built-in permission system** — Pi runs with your full user rights, so you sandbox it yourself (micro-VM / Docker / policy sandbox). Pick Pi when you want control, embeddability, and multi-model freedom; pick Claude Code when you want batteries-included workflow and built-in permissions.

```markdown
# Pi: 極簡可擴充的 agent harness, 一切自己組
* 定位
  * 核心極小, 你來擴充
  * 刻意跳過 subagent / plan mode
  * 函式庫優先 (拿它的包做自己的 app)
* 骨架
  * pi-ai 統一多家 LLM API
  * pi-agent-core agent 迴圈
  * pi-coding-agent CLI / TUI
  * 控制面 TUI / print / JSON / RPC / SDK
* 優勢
  * 不綁單一廠商, 本地模型友善
  * 極度可改、可嵌入
  * 供應鏈硬化
* 要注意
  * 沒有內建權限 / 沙箱
  * 要自己 containerize
  * 很多功能要自己裝
* 怎麼選
  * 要掌控 / 嵌入 / 多模型 → Pi
  * 要開箱即用 / 權限內建 → Claude Code
```

## 是什麼 — What It Is

Pi 是一套**分層的 agent 工具包 (monorepo)**, 不是單一程式。它的設計哲學寫在 README 第一句: **「Adapt Pi to your workflows, not the other way around」**——先給你強預設, 但把客製的門全開著: [extensions](https://github.com/earendil-works/pi)、skills、prompt templates、themes, 都能打包成 **Pi package** 用 npm/git 分享。

和一般「coding agent」最大的不同: Pi 把自己定位成 **harness (外層框架)**, 核心小到刻意**不內建 sub-agents 和 plan mode**——要就自己叫 Pi 幫你寫, 或裝別人寫好的 package。這跟 ai-101 [Harness Engineering](../../02-advanced/engineering/harness-engineering.md) 的主張同源: 真正決定好不好用的是外層框架, 而 Pi 把這層**整個交到你手上**。

**分層套件** (可單獨拿去用):

| 套件 | 做什麼 |
|:---|:---|
| `pi-ai` | **統一多家 LLM API** (OpenAI / Anthropic / Google …)——單獨就很好用 |
| `pi-agent-core` | agent 執行期: tool calling + 狀態管理 |
| `pi-coding-agent` | 互動式 coding agent CLI (就是 `pi` 指令) |
| `pi-tui` | 終端 UI 函式庫 (差分渲染) |
| `pi-durable` / `chord` | 持久對話/任務/文件執行期、跨程序物件執行期 |

## 功能與怎麼用 — Features & Usage

**裝與起步** (需 Node 22.19+):

```bash
curl -fsSL https://pi.dev/install.sh | sh   # 或 npm i -g @earendil-works/pi-coding-agent; 或 nix run github:earendil-works/pi/stable
cd /path/to/project
pi                                          # 進去後 /login 接訂閱或 API key, 再派任務
```

**四種控制面** (這是 Pi 的強項): 互動 **TUI**、**print/JSON 模式** (自動化腳本)、**RPC** (遠端控制)、**TypeScript SDK** (把 agent 嵌進自己的 app)。真實整合案例: [OpenClaw](openclaw.md) (通訊平台閘道器) 就是建在 Pi 上。

**不綁廠商 + 本地模型友善**: 透過 `pi-ai` 可接任何供應商; kerr 在競技場裡用它跑本地 GGUF / 雙節點 vLLM 的開源模型 (選型見 [輕量模型推薦](../../04-local-llm/lightweight-models.md))。要換模型省錢的心法見 [模型升級階梯](../../02-advanced/capabilities/model-escalation-ladder.md)。

## 優劣分析 — Strengths & Caveats

**優勢:**

- **不綁單一廠商**: `pi-ai` 統一多家 API, 想換模型/換供應商/接本地模型都行, 不被鎖死。
- **極度可改、可嵌入**: extensions/skills/templates/themes + TS SDK + RPC, 能把它當**函式庫**組進自己的產品, 不只是一個 CLI。
- **供應鏈硬化** (難得): 直接相依鎖死版本、`min-release-age=2` 不吃當天發布的套件、`--ignore-scripts`、CI 跑 `npm audit`——對一個會在你機器上**跑指令、改檔案**的 agent, 這點很重要。
- **開源 MIT、社群大、更新勤**, 還推「公開分享 coding session 資料」的文化 (用真實任務而非 toy benchmark 改進 agent)。

**要注意 (劣勢 / 風險):**

- ⚠️ **沒有內建權限系統**: 這是最大的一條。Pi **預設用啟動它的使用者的完整權限**跑, 沒有 Claude Code 那種 [權限模式](../../01-fundamentals/claude-code/permissions.md) (Plan/Accept/Ask…)。官方的答案是「要隔離請自己 containerize」, 提供三種 pattern: Gondolin micro-VM 擴充、純 Docker、OpenShell 政策沙箱。**不先做隔離就讓它自動跑, 風險比 Claude Code 高。**
- **刻意不內建 sub-agents 與 plan mode**: 要這些功能得自己寫或裝 package——比「開箱即用」多一道工 (subagent 的用法與計費概念見 [Subagent 使用與計費](../../02-advanced/engineering/subagent-usage-and-billing.md))。
- **極簡 = 更多 DIY**: 想要 turnkey 體驗的人會覺得要自己組的東西偏多; 生態較新, 想要的功能可能得等 package。
- **貢獻門檻特別**: 新貢獻者的 issue/PR 預設會被自動關閉 (維護者每日人工複審)——是維護者高度把關的專案。

## 跟 Claude Code 怎麼選 — Pi vs Claude Code

| | **Pi** | **Claude Code** |
|:---|:---|:---|
| 廠商 | 不綁 (多供應商 + 本地) | 綁 Anthropic |
| 核心哲學 | 極簡, 你來擴充 | 功能全包, 開箱即用 |
| Sub-agents / Plan mode | 刻意不內建 (自己裝) | 內建 |
| 權限 / 沙箱 | **無內建, 自己 containerize** | 內建權限模式 |
| 嵌入自己的 app | 強 (SDK / RPC / 函式庫化) | 以 CLI/IDE 為主 |
| 適合誰 | 想**掌控、嵌入、換模型**的人 | 想**少設定、快上手、要權限保護**的人 |

> [!TIP]
> 一句話: **Pi 把「agent 的外層框架」整包交給你**——這既是它最強的地方 (可控、可嵌、不綁廠商), 也是它最需要你負責的地方 (權限與沙箱得自己顧)。要快速安全上手選 Claude Code; 要當基礎建設去組自己的 agent 產品、或要跑一堆本地模型比較 (像 kerr 的競技場), Pi 很合。

## Sources

- earendil-works/pi (GitHub, MIT) — <https://github.com/earendil-works/pi>
- Pi 官網 — <https://pi.dev> · 文件 <https://pi.dev/docs/latest>
- ai-101: [Harness Engineering](../../02-advanced/engineering/harness-engineering.md) · [Claude Code 生態系](../../01-fundamentals/claude-code/ecosystem.md) · [權限模式](../../01-fundamentals/claude-code/permissions.md)
- ai-101: [模型升級階梯](../../02-advanced/capabilities/model-escalation-ladder.md) · [CyberTD LLM 競技場 (kerr, 用 Pi 驅動)](../../06-external/20261211_CyberTD%20LLM%20競技場：同一份%20prompt%20七個地端模型各寫一款塔防%20—%20kerr.md)
