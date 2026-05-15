# 9router 實作深度分析（待 review，預計追加到 design-note.md）

> 來源：`https://github.com/decolua/decolua/9router`（master 分支）
> 探索方式：`gh api` 讀取 repo 內容
> 用途：研究它怎麼跟 Claude Code、Codex、OpenClaw、Gemini 系等 app 互動 + 紀錄資料，作為自寫 history backend 的參考

---

## 1. 雙模架構（剛好對應 Tier 1 + Tier 2）

9router 同時提供兩種攔截路線，每個 target app 用適合的那一條。

### 模式 A — Localhost Reverse Proxy（Tier 1，主要）

跑在 `http://localhost:20128/v1`，**同時暴露四種 API 形式**：

| Endpoint                     | 格式                 | 主要 client                            |
| ---------------------------- | -------------------- | -------------------------------------- |
| `/v1/messages`             | Anthropic native     | Claude Code、OpenClaw                  |
| `/v1/chat/completions`     | OpenAI               | Codex、Cursor（OpenAI mode）、Cline 等 |
| `/v1/responses`            | OpenAI Responses API | 新版 Codex                             |
| `/v1beta/models/[...path]` | Gemini / Vertex      | Gemini CLI、Antigravity（部分）        |

另外還有 `/v1/embeddings`、`/v1/audio/{speech,transcriptions,voices}`、`/v1/images/generations`、`/v1/search`、`/v1/web/fetch`、`/v1/models` 等多模態端點。

內部有 **format translator**（`open-sse/translator/`）：自動偵測客戶端格式 → 翻成 upstream 真正需要的格式 → 上游回應再翻回客戶端期望的形狀。

#### 自動配置 endpoint 的 API

每個被支援的 CLI 工具都有對應 API route，讓 dashboard 「按一下」幫使用者改 config：

```
src/app/api/cli-tools/
  claude-settings/route.js      ← 改 ~/.claude/settings.json，寫 env.ANTHROPIC_BASE_URL
  codex-settings/route.js
  cline-settings/route.js
  copilot-settings/route.js
  cowork-settings/route.js
  deepseek-tui-settings/route.js
  droid-settings/route.js
  hermes-settings/route.js
  jcode-settings/route.js
  kilo-settings/route.js
  openclaw-settings/route.js
```

`claude-settings/route.js` 機制：

1. `which claude` / `where claude` 確認 CLI 已安裝（fallback：看 `~/.claude/settings.json` 是否存在）
2. 讀現有 `settings.json`、merge 新 env、確保 `ANTHROPIC_BASE_URL` 結尾有 `/v1`
3. 寫回，並把覆寫前的舊值備份

### 模式 B — MITM HTTPS on Port 443（Tier 2，`src/mitm/`）

針對**不支援 base URL 覆寫**的 app（Antigravity、Copilot、Cursor、Kiro 等），跑完整 MITM。

關鍵流程：

1. **佔用本機 port 443**（HTTPS）
2. **編輯 hosts 檔**（`/etc/hosts` / Windows 同位置）把 target host 指向 `127.0.0.1`
   - macOS/Linux：透過 `sudo`（必要時 stdin pipe 密碼）
   - Windows：`runElevatedPowerShell` 提權，atomic rename + `.bak` rollback
3. **自簽 root CA** 放在 `MITM_DIR/rootCA.{key,crt}`，需安裝到 OS trust store
4. **SNI 動態生 leaf cert**：`sniCallback()` 對每個 servername 即時生憑證並 cache
5. **用 Google DNS 8.8.8.8 解析真實上游 IP**，避開自己的 hosts hijack；轉發前 host header 還原成原始 host
6. **per-tool handler**：`handlers/{antigravity,copilot,cursor,kiro}.js`，各自 decode 該 app 的 wire format
   - **Cursor 用 Protocol Buffers**，不是 JSON
   - **Kiro 的 model 藏在 `conversationState.currentMessage.userInputMessage.modelId`**
7. **Anti-loop**：自己外送的 request 蓋 header `x-request-source: local`，遇到這 header 直接 passthrough 不再攔
8. **退出清理**：`SIGTERM`/`SIGINT`/`SIGBREAK` 時 `removeAllDNSEntriesSync()` 把寫進 hosts 的條目刪掉
9. **退化 host 改寫**：發現 PROD `cloudcode-pa.googleapis.com` 被 rate-limit 時改打 dev endpoint `daily-cloudcode-pa.googleapis.com`

```js
// 簡化版 sniCallback
function sniCallback(servername, cb) {
  if (certCache.has(servername)) return cb(null, certCache.get(servername));
  const certData = getCertForDomain(servername);    // 即時簽發
  const ctx = tls.createSecureContext({
    key: certData.key,
    cert: `${certData.cert}\n${rootCAPem}`
  });
  certCache.set(servername, ctx);
  cb(null, ctx);
}
```

---

## 2. 資料儲存 Schema（SQLite）

DB driver 支援多種 adapter：`better-sqlite3`、`bun:sqlite`、Node 內建 `node:sqlite`、`sql.js`（瀏覽器 fallback）。

```
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA mmap_size   = 30000000;
PRAGMA cache_size  = -64000;
PRAGMA foreign_keys = ON;
```

### 與 history / usage 直接相關的三張表

```sql
-- 每 call 一筆彙整（給 dashboard 列表、查詢用）
usageHistory(
  id INTEGER PK AUTOINCREMENT,
  timestamp TEXT,
  provider TEXT, model TEXT,
  connectionId TEXT, apiKey TEXT, endpoint TEXT,
  promptTokens INTEGER, completionTokens INTEGER,
  cost REAL,
  status TEXT,
  tokens TEXT,   -- JSON: 完整 token breakdown
  meta TEXT      -- JSON: 自由欄位
)
-- index: timestamp DESC、provider、model、connectionId

-- 每日 rollup（給 charts 用）
usageDaily(
  dateKey TEXT PK,
  data TEXT  -- JSON
)

-- 每 call 一筆完整 payload（給單筆 detail view）
requestDetails(
  id TEXT PK,
  timestamp TEXT,
  provider TEXT, model TEXT,
  connectionId TEXT, status TEXT,
  data TEXT  -- JSON: 完整 request/response 細節
)
-- index: timestamp DESC、provider、model、connectionId
```

### `requestDetails.data` 內部結構（`buildRequestDetail()`）

```js
{
  provider, model, connectionId, timestamp,
  latency: { ttft, total },           // ttft = time to first token
  tokens,
  request,            // ← client 原始 request body
  providerRequest,    // ← 翻譯後送上游的 request
  providerResponse,   // ← 上游原始 response
  response,           // ← 翻譯回 client 看到的 response
  status
}
```

**設計重點**：同時保留「翻譯前/後」兩端的完整 payload。

- `request`/`response` 是 client 視角（例如 Claude Code 看到的 Anthropic 格式）
- `providerRequest`/`providerResponse` 是真實上游視角（例如背後其實打 OpenAI）
- Debug、重播、重新翻譯都可以用任一端做基準

---

## 3. Token Usage 三方格式統一

`extractUsageFromResponse()` 處理三家差異：

| 格式      | 輸入 token 欄位                    | 輸出 token 欄位                        | 特殊                                                                                    |
| --------- | ---------------------------------- | -------------------------------------- | --------------------------------------------------------------------------------------- |
| Anthropic | `usage.input_tokens`             | `usage.output_tokens`                | `cache_read_input_tokens`、`cache_creation_input_tokens`                            |
| OpenAI    | `usage.prompt_tokens`            | `usage.completion_tokens`            | `prompt_tokens_details.cached_tokens`、`completion_tokens_details.reasoning_tokens` |
| Gemini    | `usageMetadata.promptTokenCount` | `usageMetadata.candidatesTokenCount` | `thoughtsTokenCount`                                                                  |

寫進 DB 統一成 OpenAI shape `{prompt_tokens, completion_tokens}`，原始細節進 `tokens` JSON 欄位保留。

---

## 4. Streaming 紀錄的核心模式：Tee

MITM `passthrough()` 用標準 tee pattern（**SSE 必用**）：

```js
forwardRes.on("data", chunk => {
  if (dumper)    dumper.writeChunk(chunk);   // 落地寫檔
  if (onResponse) chunks.push(chunk);        // in-memory buffer 給 callback
  res.write(chunk);                          // 即時轉給 client（不延遲）
});
forwardRes.on("end", () => {
  if (dumper) dumper.end();
  res.end();
  if (onResponse) onResponse(Buffer.concat(chunks), forwardRes.headers);
});
```

要訣：

- **轉發第一**，logging 不可以 block 流
- 同時 buffer 整段（給 callback 算 usage / 算 cost）
- 同時可選擇 dump 進檔（debug 用）

對應的 Tier 1 proxy 在 `open-sse/handlers/chatCore/streamingHandler.js`（沒看完，邏輯類似），其中 SSE chunk 還要解析「usage 在哪個 chunk」——OpenAI usage 在最後一塊；Anthropic 在 `message_delta` event；Gemini 散在多個 `usageMetadata`。

---

## 5. 對自寫 backend 的 takeaway

1. **Schema 直接抄**：`usageHistory` + `usageDaily` + `requestDetails` 三表設計剛好，沒必要重新發明。
2. **多 API 入口是必要的**：Anthropic native 不能強轉 OpenAI shape（cache_control marker、tool_use block 等會掉資訊），要原樣保留。
3. **`buildRequestDetail()` 記翻譯兩端** 這設計值得仿——讓 history 同時呈現「client 看到什麼」與「真實打到哪」。
4. **Cursor 用 protobuf** 的 catch 提醒：別假設 client 一定吐 JSON；遇到不熟的 app 先抓一份 raw dump 看。
5. **MITM 路線需要的工程量**：
   - 跨平台 hosts 檔操作（含 Windows atomic rename + Windows UAC 提權）
   - 自簽 CA + SNI 動態憑證
   - DNS cache flush（macOS `dscacheutil`、Linux `resolvectl`）
   - 退出時清理 hosts，否則 client 在你離線後也會打不到上游
   - 處理 cert pinning 失敗的 app（有些直接放棄）
6. **「per-tool handler」是必要的擴展點**：不同 app 的 wire format / model 欄位位置都不一樣，要有 plugin 結構。

---

## 6. 待澄清（更新）

- 是否要支援 Anthropic 以外的 provider（決定要不要做多 API 入口 + translator，或保持單一 passthrough）
- 是否需要走 MITM 路線（決定要不要碰 CA 安裝 / hosts 編輯 / 跨平台提權）
- 後續是否要做 SSE 中途的 usage 攔截，還是只記 non-streaming 結果（streaming 要每家分別 parse）
- DB 走 SQLite 還是 Postgres（SQLite 對單機 sidecar 很自然，跨機聚合則 Postgres）

---

## 7. 還沒看的部分（可以下次續挖）

- `open-sse/handlers/chatCore/streamingHandler.js`：SSE chunk 分發 + usage 攔截細節
- `open-sse/translator/`：四種格式互轉的 mapping table 與規則
- `src/mitm/cert/install.js`：實際把 CA 安裝到 OS trust store 的指令（macOS keychain / Windows certutil / Linux ca-certificates）
- `src/lib/db/repos/requestDetailsRepo.js`、`usageRepo.js`：DB 寫入的批次/節流策略
- `src/mitm/handlers/cursor.js`：protobuf decoder 怎麼接的（gen 的 .proto 從哪來）

---

## Action（待 user approve）

把以上整份內容**追加**到 `~/coding/cytech/aichat-history-backend/design-note.md`（不覆寫已有章節）。
不寫程式碼、不安裝套件、不動其他檔。
