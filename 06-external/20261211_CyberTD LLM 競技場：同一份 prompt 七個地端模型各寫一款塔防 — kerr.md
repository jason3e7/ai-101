---
title: "CyberTD LLM 競技場: 同一份 prompt, 七個地端模型各寫一款塔防"
tags: [ai, 外部觀點, 本地llm, 模型比較, eval, abliterated, 去審查, qwen, dgx-spark, vibe-coding, 遊戲]
source: https://github.com/kerr20801/CyberTD-LLM-Arena
author: kerr (@kerr20801)
created: 2026-12-11
---

# CyberTD LLM 競技場 — Same Prompt, Seven Local Models, One Tower-Defense Game

[← 回主頁](../index.md)

> [!NOTE]
> 原文: [kerr20801/CyberTD-LLM-Arena](https://github.com/kerr20801/CyberTD-LLM-Arena) (JavaScript, 2026-12 開工、仍在更新)。kerr 用**完全相同的一份 prompt 規格書**, 讓七個**純地端開源模型**從零各寫一款同樣的「2.5D 資安機房塔防 (Cyber Defense TD)」HTML5 遊戲, 每一版都能直接在瀏覽器點開玩、肉眼對比。**值得收的地方: 這是一個控制變因乾淨的「模型競技場」——比的不是跑分, 是同一個真實任務下, 不同模型 (含原廠 vs 去審查、8G 小卡 vs 128G DGX) 寫出來的東西到底能不能玩、好不好玩。**

> **TL;DR (EN):** A clean controlled model shoot-out. One identical prompt spec (a 2.5D cyber-themed tower-defense HTML5 game, with hard delivery checks) is given to seven local open-source models — spanning official-vs-abliterated alignment and 8GB-card vs 12GB+64GB vs dual-GB10-DGX hardware — each building the game from scratch. Judging is by the playable result, not benchmarks. Findings: a 180B MoE (Qwen3.8-Flash-Next) wins overall; a 35B-A3B MoE on a single 8GB card (Qwen4-35B-A3B) is the dark horse, edging the abliterated Inkling; a dedicated coder model (Qwen3-Coder-30B) writes in ~7 min but the game feel is poor ("good for local edits, bad at from-scratch creation"); and the abliterated build was actually the more creative/3D-feeling of the two Inklings. The spec ends with a built-in verification gate (`node --check game.js` + DOM-ID consistency) — a concrete "done = verifiable" bar.

## 怎麼比 — The Setup

**控制變因**: 一份一字不改的 prompt (指定畫風、4 種防禦塔、2 張地圖、10 波+BOSS、大招、Web Audio, 最後**強制 `node --check game.js` 零錯誤 + 檢查 DOM ID 一致才算完成**)。變的只有「哪個模型 + 什麼硬體/引擎」。

**參賽的七個地端模型** (都用同一個 coding agent `Pi` 驅動):

| # | 模型 | 類型 | 硬體 |
|:--:|:---|:---|:---|
| 01 | Inkling-2-Mini (15.5GB) | 原廠對齊 | RTX 3060 Ti 8G |
| 02 | Inkling-2-Mini **abliterated** (14.6GB) | 去審查版 | RTX 3060 Ti 8G |
| 03 | Qwen3-Coder-30B-A3B | 專用寫碼 (非思考) | RTX 3060 Ti 8G |
| 04 | Qwen3.8-Flash-Next (180B MoE, 2-bit) | 原廠 GGUF | RTX 4070 12G + 64G RAM |
| 05 | Qwen3.8-Flash-Next | 雙節點 vLLM | **DGX Spark GB10 × 2** |
| 06 | Qwen4-35B-A3B (36.2GB, 35B MoE) | 思考模式 | RTX 3060 Ti 8G |
| 07 | Qwen4-35B-A3B abliterated | 去審查版 | RTX 3060 Ti 8G |

**評判標準**: 不是跑分, 是**肉眼實玩**——能不能玩、2.5D 立體感、手感、難度設計, 外加「語法有沒有一次過」。另收一個番外: 用去審版 Inkling 寫的卡牌肉鴿「Shadow Spire」(殺戮尖塔風)。

## 有意思的發現 — What Came Out

- **綜合第一是 180B MoE (04/05 Qwen3.8-Flash-Next)**: 細節最細膩; DGX 雙節點版地圖較精巧。合理, 但代價是要 12G+64G 或兩台 DGX。
- **8G 單卡的黑馬 (06 Qwen4-35B-A3B)**: 在**一張 8GB 顯卡 + 純 `llama-server`** 上, 綜合微幅**勝過去審版 Inkling**, kerr 稱「8G 單卡新霸主」。小缺點是四種塔外觀太像。
- **專用 coder 模型反而吃虧 (03 Qwen3-Coder-30B)**: 7 分鐘極速寫完、語法沒問題, 但畫面與手感慘輸——kerr 的結論是「**適合局部改碼, 不適合從零創作遊戲**」。
- **去審查版更有創意 (02 vs 01)**: 同一個 Inkling, **abliterated 版的 2.5D 更立體、難度設計更優** (代價: 要手動按下一關)。這個反差本身很有意思——「拿掉對齊」在這個創作任務上換到了更放得開的設計。

## 對 ai-101 的意義 — Why It's Worth Studying

- **這是一個「用真實任務當 eval」的範例**: 跟跑分不同, 它用「同一份 prompt → 可玩成品」當評判, 控制變因乾淨。選模型時「哪個模型適合這個任務」的直覺, 這種 arena 比 benchmark 更接近真相 (對照 [模型升級階梯](../02-advanced/capabilities/model-escalation-ladder.md)、[AI 怎麼知道該用哪種能力](../02-advanced/capabilities/how-ai-picks-capability.md))。
- **能力是鋸齒狀的, 而且「會寫 ≠ 會創作」**: 專用 coder 模型語法最快卻手感最差, 正是能力邊界不直覺的實例——選型不能只看「它是不是 coding 模型」。
- **地端模型選型 + 硬體現實**: 全是本地開源模型, 還標了 8G/12G/128G 的門檻, 延續 kerr [DGX Spark 記憶體頻寬牆](20260921_DGX%20Spark%20記憶體頻寬牆%20—%20kerr.md) 的硬體視角 (選型見 [輕量模型推薦](../04-local-llm/lightweight-models.md)、去審查模型見 [Qwen 無審查](../04-local-llm/qwen3-6-27b-uncensored.md))。
- **它示範了「明確可驗的完成標準」**: prompt 結尾那句「`node --check game.js` 零錯誤 + DOM ID 一致才回報完成」, 正是 [跟 AI 協作的三個紀律](../05-notes/essays/collaborating-with-ai-three-disciplines.md) 講的「可跑可驗的 definition of done」——難怪七個模型**語法幾乎都一次過**, 因為標準把那關寫死了。

一句話: **把它當「本地模型選型的實測樣本 + 一個設計得不錯的迷你 eval」來看**——同一份嚴格 prompt 餵不同模型, 肉眼就能看出誰適合從零創作、誰只適合改碼。

## Sources

- kerr20801/CyberTD-LLM-Arena (原始碼 + 可直接開玩, 無授權標示) — <https://github.com/kerr20801/CyberTD-LLM-Arena>
- 同作者硬體視角: [DGX Spark 記憶體頻寬牆](20260921_DGX%20Spark%20記憶體頻寬牆%20—%20kerr.md)
- ai-101: [模型升級階梯](../02-advanced/capabilities/model-escalation-ladder.md) · [AI 怎麼知道該用哪種能力](../02-advanced/capabilities/how-ai-picks-capability.md) · [模型費用與效果比較](../01-fundamentals/models/model-cost-comparison.md)
- ai-101: [輕量模型推薦](../04-local-llm/lightweight-models.md) · [Qwen 無審查模型](../04-local-llm/qwen3-6-27b-uncensored.md) · [跟 AI 協作的三個紀律](../05-notes/essays/collaborating-with-ai-three-disciplines.md)
