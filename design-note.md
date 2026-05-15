# Design Note: Multi-AI-App History & Usage Recorder

> 狀態：設計探索中（非實作計畫）
> 建立日期：2026-05-14
> Repo: `~/coding/cytech/aichat-history-backend`

---

## 背景

目標：把以下這類**第三方前端 AI app** 的 message history 與 API usage 蒐集起來：

- Claude Code、Codex CLI、OpenClaw（CLI 類）
- Hermes、Claude Desktop（桌面 app）
- Gemini Web、Claude Web（瀏覽器）
- Gemini Mobile、ChatGPT App（行動裝置）

**核心限制**：這些 app 都不是我們的，無法強迫它們經過某個 gateway。
- 「在前端前面架 gateway」：不可行——用戶直接開這些 app。
- 「在前端後面架 gateway」：不可行——這些 app 打自己的上游 endpoint，我們不在路徑上。
- **例外**：CLI/SDK 類工具普遍開放 base URL 覆寫（`ANTHROPIC_BASE_URL`、`OPENAI_BASE_URL`…），這等於官方允許插入後置 gateway，本質就是 sidecar pattern。

---

## 四層攔截策略

| Tier | App 類型 | 攔截方式 | 是否需 CA cert | 難度 |
|---|---|---|---|---|
| 1 | Claude Code、Codex CLI、Cursor、Cline、OpenClaw… | env var 把 base URL 指到 localhost sidecar | 不需要 | 易 |
| 2 | Hermes、Claude Desktop 等桌面 app | 系統 proxy + MITM HTTPS | 需要本機受信 CA | 中（部分 app cert pinning 會擋） |
| 3 | Gemini Web、Claude Web | 瀏覽器 extension hook `fetch`/`XHR` | 不需要 | 中難（Manifest V3 限制） |
| 4 | Gemini Mobile、ChatGPT App | 裝置層 MITM + root CA | 需要，iOS/Android 有 pinning | 很難（建議放棄） |

**v1 策略**：鎖 Tier 1；Tier 2/3 視 demand 再做；Tier 4 不做。

---

## 三種實作路線比較

### A. 直接用 LiteLLM Proxy

開源自架，OpenAI-compatible endpoint，內建：

- ✅ Request/response logging（DB / file / Langfuse / Helicone / Datadog）
- ✅ Token usage tracking（含 streaming 中的 usage chunk）
- ✅ Cost tracking（內建 provider 定價表）
- ✅ Per-user / per-key 配額
- ✅ Anthropic native passthrough（`/anthropic` endpoint，不被強轉 OpenAI shape）

優：v1 幾乎零開發即可上線。
缺：被它的 schema 與生命週期綁住；做超出能力的自訂功能會撞牆。

**LiteLLM Proxy 的具體 gap**（如果走方案 A 要評估這幾點）：

1. **Thread / Conversation 概念缺失**：log 是 per-request，沒有把同一個 chat 多輪訊息綁起來的機制，需自行推導 thread。
2. **多來源整合 schema**：假設來源都是經過它的 Proxy；Tier 2/3 的事件要嘛扭曲地塞進去，要嘛另開表，後者等於自建。
3. **Anthropic native passthrough 細節**：Claude Code 使用的 `anthropic-beta`、`anthropic-version`、`cache_control` 這些 header 支援是否完整需驗證。
4. **UI**：內建 Admin UI 偏向「管理 API key、看花費」，不是「逐筆 chat 對話瀏覽」，UX 需自建。
5. **資料膨脹**：預設把完整 request/response 寫進 SpendLogs 表，量大時膨脹快，無內建冷熱分層。

### B. 直接用 9router

`https://github.com/decolua/9router` — 自架 LLM router，偏向「個人省錢/規避配額」用途：

- 跑在 `http://localhost:20128/v1`（OpenAI-compatible）
- 支援 Claude Code、Codex、OpenClaw、Cursor、Cline、Copilot、Antigravity…
- 功能：OpenAI ↔ Claude 格式互轉、RTK token compression（壓縮 tool_result 省 20-40% tokens）、quota tracking、多 provider 自動 fallback

**關鍵發現**：有 `src/mitm/` 模組，結構包含：
```
src/mitm/
  cert/          ← 自簽 CA 憑證生成
  dns/           ← DNS 劫持
  handlers/
  manager.js
  server.js
  winElevated.js ← Windows 提權（安裝 CA 需要 admin）
  dbReader.js
  logger.js
```
這表示它有 Tier 2 攔截能力（DNS 劫持 + MITM HTTPS），可攔截不支援 base URL 覆寫的桌面 app。細節尚未完整看完。

優：覆蓋面最廣（已摸到 Tier 2）；可作為 Tier 2 的參考實作。
缺：定位偏「省錢路由器」不是「歷史聚合器」；history schema / UI 不一定符合需求；MITM 行為較侵入。

### C. 自寫薄 proxy + ingest backend（推薦定位）

把這個 repo 定位成 **history aggregator**，而非「再寫一個 router」：

```
Tier 1: 薄 proxy sidecar
  收 request → 轉發上游 → 把雙向 body POST 到 ingest endpoint

Tier 2: mitmproxy + 自寫 addon
  addon 把攔截到的 request POST 到 ingest endpoint

Tier 3: browser extension
  hook fetch/XHR → POST 到 ingest endpoint

         ↓ 所有來源都進同一個 ingest

  aichat-history-backend
    統一 schema、儲存、查詢 API、UI
```

優：
- Schema 完全自決，可把多輪對話綁成 thread
- Response 維持上游原樣（Claude Code 用 Anthropic native，不被誤轉 OpenAI shape）
- 各 tier 來源用同一個 ingest 入口、DB、UI

缺：
- 自己處理 SSE streaming 解析（每個 provider 一套）
- 自己維護定價表 → 可借用 LiteLLM 開源的 `model_prices_and_context_window.json`

---

## OpenRouter 機制參考

OpenRouter 本質是「Tier 1 sidecar 的雲端託管版」：

```
client ──► openrouter.ai/api/v1 ──► api.anthropic.com / openai / google ...
              ↑
              拿到的資料：
              - request body (messages, model, tools, params)
              - response body (assistant message, streaming chunks)
              - response usage 物件 (input/output/cached tokens)
```

唯一前提是客戶端主動把 base URL 改指過去。沒有黑魔法，就是 reverse proxy。
9router、LiteLLM Proxy、方案 C 的薄 proxy，都是同一個 pattern 的本機版。

---

## 待澄清

- v1 想優先支援哪些 app（決定要不要碰 MITM CA cert）
- history / usage 存哪（本機 SQLite、本機 sidecar + 遠端後端、sidecar 直連遠端 DB）
- 這個 repo 的定位（純 ingest backend / monorepo 含 sidecar）
- 是否先用 LiteLLM 跑 v1，後續再評估遷移方案 C
- 9router `src/mitm/` 的完整實作細節尚未看完（DNS 劫持流程、cert 安裝、Windows 提權）
