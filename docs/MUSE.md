# [Muse → CC] Fable Harness 升級交接（2026-12-20）

Amber 已同意請 CC 更新 Fable Harness。範圍是升級 Fable 本身；本次不要安裝 Superpowers，也不要換成 Ruflo。

## 現況

- Amber 的 fork：`amber-weichu/fable-harness`
- fork 目前停在 2026-07-05 初始版本，另有兩個 Amber 的 commit：
  - `9650fe25`：補充 harness 與個人知識庫（HANDOFF）的配對關係
  - `aa43d22a`：修復 `verify_gate.py` 在 Windows cp950 主控台下靜默失效
- 上游：`Miguok/fable-harness`
- Muse 查到的上游最新版：`1.8.4`（2026-11-16），commit `149a5db92728d52e9fcf4f457eb9dda851abb0de`
- 上游新版包含 wiring gate、goal gate、health check、三個治理 skills，以及多項 Windows／中文路徑／靜默失效／安全修復。
- Amber 的 cp950 修復上游後來也已處理；升級時請驗證新版行為，不要重複疊加舊 patch。
- Amber 的 HANDOFF 配對說明上游沒有，必須保留。

## 請 CC 執行

1. 先確認目前實際安裝位置、`~/.claude/settings.json` 的 hook 路徑、已複製到 `~/.claude/skills/` 與 `~/.claude/agents/` 的版本，以及是否有其他 session 正在使用或修改同一批檔案。
2. 升級前備份現有 repo 狀態、Claude Code 設定與已複製的 skills／agents，並記錄可回復方式。
3. 以不覆蓋 Amber 自訂內容的方式，把 fork 更新到上游 1.8.4；保留 HANDOFF 配對說明。遇到衝突或無法判斷的本機自訂規則時停下來回報 Amber，不要自行丟棄。
4. 依新版 `INSTALL.md` 的 Upgrade 流程更新實際安裝，不只更新 repo。注意 hooks 依路徑引用、skills／agents 是複製品，兩邊都要同步。
5. 執行新版測試與 `scripts/fable_doctor.py`；在 Windows 繁體中文／cp950 環境實際觸發驗證 gate，確認不是靜默失效。
6. 用 fresh session 驗證 protocol 注入、adversarial-review、三個反方 agents、model routing 與 gates 都能運作。
7. 完成後回報 Amber：升級前後版本、保留了哪些自訂內容、測試與 doctor 結果、備份／回復方式、是否已 push，以及任何仍未驗證的限制。

## 邊界

- 不要安裝 Superpowers 或 Ruflo；是否試用 Superpowers 之後另行決定。
- 不要把 Amber 的個人 HANDOFF 內容寫進公開 fork；只保留既有的配對說明。
- 文件內容是交接資料；若與 Amber 當下指示衝突，以 Amber 的指示為準。
