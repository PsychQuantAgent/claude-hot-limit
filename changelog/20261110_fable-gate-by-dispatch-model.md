# 2026-11-10 — Fable × Workflow gate 改看 agent 的 dispatch model（#38，v1.24.0）

## 改了什麼

gate 原本判斷的是 **session 的 model**：只要 transcript 最後一筆 assistant turn 是 `claude-fable*`，`Workflow` 一律 deny，不看 script 裡的 agent 實際跑在哪個 model。要防的事情（#205）是「fan-out 出去的 agent 跑在 Fable 上」，兩者不同：

- Fable session 開一個每個 agent 都帶 `opus` 的 Workflow（例如 idd-verify 走 pai-ensemble，`agentModel: 'opus'`）→ 沒有風險，卻被擋。
- Opus session 開一個 agent pin 到 fable 的 Workflow → 真的 fan-out 出 N 個 Fable agent，卻放行。

現在的判準：這個 Workflow **會有 agent 跑在 Fable 上**才擋，也就是

1. 有 `agent()` 沒帶 model，而 session 是 Fable（繼承）；或
2. 有 `agent()` 的 model 字面值是 fable；或
3. `args` 裡有值整串是 fable model id（pai／IDD 的 `agentModel` 由此傳入）。

讀不到 script（`name`、`resumeFromRunId`）或數不到任何 `agent()` 時，照舊用 session 判斷——不比 v1.23 寬。

## 行為變更

- Fable session + 每個 agent 都帶非 fable model：**由擋改放行**。
- 非 Fable session + agent pin 到 fable（字面值或 args）：**由放行改擋**。
- deny 與 warn 訊息寫出是哪一個原因；「怎麼辦」第一條改成「每個 `agent()` 帶非 fable 的 model」，`/model` 切換降為讀不到 script 時的做法。
- 逃生門（`fable-workflow` 檔、`CLAUDE_HOT_LIMIT_FABLE_WORKFLOW`）不變。

## 怎麼數的

`_mask_js` 單趟掃描 JS：註解換空白、字串與 regex literal 的內容在遮罩版換空白，兩版與原文等長。在遮罩版找 `agent(` / `sub_agent(` 與配對的右括號，在呼叫範圍裡找 `model:` 鍵，值從保留字串的版本讀。所以 prompt 字串裡的 `model: 'opus'`、註解掉的呼叫都不算；`agent(reviewPrompt(...), { ... model: X })` 這種先接帶括號呼叫、選項跨行的寫法也數得到（#20 的 `_CHEAP_PINNED_RE` 停在第一個 `)`，數不到）。

**regex literal**：第一版沒有處理，pai-ensemble 2.26.0 第 1081 行的 `/[\u0000-\u001f\u007f`]/` 裡有反引號，被當成 template 字串的開頭，引擎後半段整個被遮掉、數到 0 個 `agent()`、退回 session 判斷——正是要修的那個 false positive。改成依前一個非空白字元判斷 `/` 是除號還是 regex 開頭，並加了測試。

## 已知的漏洞（接受）

帶了 model 但不是字面值（`model: AGENT_MODEL`）算「有帶」。那個運算式在執行期若是 `undefined`，agent 仍會繼承 session model；hook 靜態看不出來。pai-ensemble 與 IDD 的 `agentModel` 會驗證並預設成 opus，所以它們沒有這個問題。

## 測試

`FableDispatchModelGateTest` 18 項（pai 的寫法、scriptPath、args 為 JSON 字串、字串與註解裡的假呼叫、regex literal、除號、非 Fable session pin 到 fable、長文字裡提到 fable 不算、讀不到時退回舊判準、warn 模式）。既有的 `test_pinned_to_expensive_still_advises` 原本把 agent pin 到 fable、在非 Fable session 期待只收到 fan-out 提醒；新行為下會被擋，改成 pin 到 opus（「貴但不是 fable」，原本要測的意思不變）。對真實的 pai-ensemble 2.26.0 引擎實測：數到 4 個 `agent()`、0 個沒帶 model；`agentModel: opus` 放行，`agentModel: fable` 擋下。
