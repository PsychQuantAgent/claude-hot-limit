---
name: limiter-config
description: |
  Use when the user wants to turn claude-hot-limit's rate-limit guard on/off,
  check whether it's currently tripped/disabled, or adjust its thresholds
  (MAX / MIN_GAP / FANOUT_WIDE_MIN / UTIL_WARN). Trigger on phrasing like
  "關掉 limiter"、"暫時關閉 rate limit 保護"、"limiter 現在是開的還是關的"、
  "把 fan-out 門檻調高"、"撞到上限也沒關係，先關掉"。Covers BOTH independent
  layers: pacing-guard (fan-out launch throttle) and rate-limit-proxy
  (admission-hold on the local reverse proxy).
allowed-tools:
  - Read
  - Bash
---

# Limiter Config — 開關 / 檢查 / 調門檻

`claude-hot-limit` 有**兩層互相獨立**的節流機制，各自有自己的停用旗標。使用者說「關掉
limiter」時，先判斷是要關哪一層（通常是兩層都關，因為「撞到上限也沒關係」是對兩層都成立
的判斷），再動手。

## 兩層機制（封閉列舉，只有這兩層）

| 層 | 元件 | 管什麼 | 停用旗標 |
|---|---|---|---|
| 1 | `hooks/pacing-guard.py`（PreToolUse hook）| 主迴圈 `Workflow`/`Agent` 啟動節奏——滾動窗口內超過 `MAX` 次 → deny；兩發太近 → sleep | `<data_dir>/disabled`（檔案）或 `CLAUDE_HOT_LIMIT_OFF=1`（env，僅該 shell/session）|
| 2 | `proxy/rate-limit-proxy.py`（本地 reverse proxy，daemon）| 5h utilization 撞牆時的 admission-hold（延遲轉發請求）| `<data_dir>/limiter-off`（檔案）|

`data_dir` 預設 `~/.cache/claude-hot-limit`，可用 `CLAUDE_HOT_LIMIT_DATA` 覆寫——**所有指令
先解析這個路徑，不要硬編 `~/.cache/claude-hot-limit`**：

```bash
DATA="${CLAUDE_HOT_LIMIT_DATA:-$HOME/.cache/claude-hot-limit}"
```

第 2 層是 daemon 常駐（多 session 共用單一實例），停用/啟用不需要重啟 daemon——旗標檔每次
admission 都重新檢查。第 1 層是每次 hook 呼叫都重讀，同樣不需重開 session。

## 檢查現況（`status`）

```bash
DATA="${CLAUDE_HOT_LIMIT_DATA:-$HOME/.cache/claude-hot-limit}"
echo "-- pacing-guard --"
[ -f "$DATA/disabled" ] && echo "停用中（檔案旗標）" || echo "啟用中"
[ "$CLAUDE_HOT_LIMIT_OFF" = "1" ] && echo "另外 env CLAUDE_HOT_LIMIT_OFF=1 也在生效（本 shell）"
echo "-- rate-limit-proxy admission-hold --"
[ -f "$DATA/limiter-off" ] && echo "停用中（檔案旗標）" || echo "啟用中"
if [ -f "$DATA/limiter-tripped" ]; then
  echo "目前有 latch（曾撞牆，proxy 正在 hold）："
  cat "$DATA/limiter-tripped"
else
  echo "無 latch"
fi
echo "-- proxy daemon --"
if [ -f "$DATA/proxy.pid" ] && ps -p "$(cat "$DATA/proxy.pid")" >/dev/null 2>&1; then
  echo "daemon 活著（PID $(cat "$DATA/proxy.pid")）"
else
  echo "daemon 沒在跑（或 proxy.pid 是 stale 的）——第 2 層旗標對沒在跑的 daemon 沒有意義"
fi
```

`limiter-tripped` 不是使用者手動設的開關，是 proxy 自己維護的閂鎖檔；讀它只是為了讓使用者
知道「現在正在被 hold 住」。

## 關閉（`off`）

**預設關兩層**（使用者說「撞到上限也沒關係」通常是對兩層都成立的判斷）。只想關單一層時才
挑對應那一行：

```bash
DATA="${CLAUDE_HOT_LIMIT_DATA:-$HOME/.cache/claude-hot-limit}"
touch "$DATA/disabled"      # 關第 1 層：pacing-guard 不再 deny/sleep 任何 Workflow/Agent 啟動
touch "$DATA/limiter-off"   # 關第 2 層：rate-limit-proxy 不再 admission-hold；
                            # 且會連帶釋放現有的 limiter-tripped 閂鎖（v1.22.0 起，不是凍結）
```

`limiter-off` 生效是**下一次 admission**（daemon 下一次處理請求時）才真正移除 `limiter-tripped`，
不是 touch 的瞬間——daemon 若持續有流量，通常幾秒內就會反映；可用上面的 `status` 區塊複查。

只想關單層時：
- 只想讓 fan-out 節奏不被擋（不管 proxy 那層）→ 只 `touch "$DATA/disabled"`。
- 只想讓 admission-hold 不延遲請求（不管 pacing-guard）→ 只 `touch "$DATA/limiter-off"`。

## 重新開啟（`on`）

```bash
DATA="${CLAUDE_HOT_LIMIT_DATA:-$HOME/.cache/claude-hot-limit}"
rm -f "$DATA/disabled"
rm -f "$DATA/limiter-off"
```

**誠實邊界**：移除 `limiter-off` 後，proxy 會依**當下**的 utilization 水位重新判斷要不要 hold，
不是靠殘留檔案復活舊的 trip 狀態（`limiter-tripped` 已在關閉時被清掉）。如果目前水位仍然很
高，重開後可能馬上又觸發新的 latch——這是預期行為，不是 bug。

## 調門檻（不是關閉，是放寬/收緊）

只想放寬而不是完全關閉時，改門檻檔（優先於 env var，即時生效）：

```bash
DATA="${CLAUDE_HOT_LIMIT_DATA:-$HOME/.cache/claude-hot-limit}"
echo 10  > "$DATA/max-override"        # 滾動窗口內允許的 Workflow/Agent 啟動數（預設 3）
echo 5   > "$DATA/min-gap-override"    # 兩發最小間隔秒數（預設 20）
echo 8   > "$DATA/fanout-wide-min"     # fan-out「寬」判定的 agent() 數門檻（預設 4，#20）
echo 0.9 > "$DATA/util-warn"           # 官方 5h utilization 警示門檻（預設 0.8，#25）
```

`rm` 對應檔案可退回 env var / 內建預設。**這些門檻目前都是單一值、不分 model 桶**——per-bucket
（`opus-4` / `sonnet-5` 等）門檻是設計中的 roadmap，見 [`.claude/rules/per-bucket-settings.md`](../../../../.claude/rules/per-bucket-settings.md) 與 issue #23，尚未實作，不要假裝有這個檔案存在。

## 決策檢查表

- [ ] 使用者要「暫時撞牆也沒關係」→ 通常是兩層都關（`off` 區塊兩行都跑）。
- [ ] 使用者只抱怨 fan-out 一直被 deny → 只關第 1 層。
- [ ] 使用者只抱怨請求被 proxy delay → 只關第 2 層。
- [ ] 動手前後都跑一次 `status`，把結果讀給使用者確認，不要只憑「應該生效了」就回報完成。
- [ ] 使用者事後要恢復保護 → 用 `on` 區塊，並提醒「若水位仍高會立刻重新觸發，這是正常的」。
- [ ] 使用者要的是「放寬但不是完全關」→ 用調門檻區塊，不要 touch `disabled`/`limiter-off`。
