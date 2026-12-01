# rclone 備份規劃摘要（W11 → Pulsed Media）

查證依據：rclone 官方文件與原始碼（master），2026-12-01。rclone 1.76.0 的實際行為以實測為準。

## 1. 目標與範圍
- 把 D 槽的備份資料加密後上傳 PM，作為異地冷儲存。PM 只存密文，但看得到檔案數量、大小與時間。
- 只做「D:\CloudUpload → PM」這一段。
- 不含：E/F 等原始硬碟（篩選後才移入 D）、外接硬碟（之後再議）、HostBrr（已決定暫不使用）。

## 2. 已確認的條件
- W11；rclone 1.76.0（winget 安裝，環境變數已設定）。
- D：單顆實體硬碟。`D:\CloudUpload` 已建立且為空（測試前不放資料）。
- PM：SFTP 主機 `le4-0-104-221mawinor.pulsedmedia.com`，port 22，帳號 `vigor`。`EncryptedBackup` 已建立，目前沒有任何檔案。
- 資料量約 700–800 GB，分 1 個月以上逐步移入 D，不一次上傳。
- 上傳頻寬：扣掉必要用量後約 30 Mbps（假設為 Mbit/s）。

## 3. 尚未確認
- PM 登入方式：密碼，或 SSH 金鑰（只提供檔案路徑，不貼內容）。
- `vigor` 是否有 shell；`md5sum`、`sha1sum` 是否存在。
- PM 方案總容量（`_backup` 也會占空間）。
- PM 服務條款（ToS／AUP）是否已自行閱讀。
- D 盤的磁碟代號是否固定。

## 4. 架構與設定
- `PM-RAW`（SFTP）：host、port 22、user `vigor`。
  - `known_hosts_file` = `C:\Users\<帳號>\.ssh\known_hosts`（建議必設；rclone 預設不驗證主機金鑰）。
  - `shell_type`、`md5sum_command`、`sha1sum_command` 留空（自動偵測）。
  - `set_modtime` 預設 true；若 PM 不允許設定修改時間，改為 false。
- `PM-CRYPT`（crypt 加密層）：remote = `PM-RAW:EncryptedBackup`；filename_encryption = standard；directory_name_encryption = true；password 與 password2（salt）以 `g` 產生，離線保存，上傳後不可更改。
- 目的地：`PM-CRYPT:CloudUpload`。
- 舊版本：`PM-CRYPT:_backup/<yyyy-MM-dd_HHmmss>`，每次執行用新資料夾。與目的地同一 remote，且不重疊。

## 5. 同步指令
- 一次性準備：`New-Item -ItemType Directory -Force C:\rclone-logs`
- `--bwlimit 3M` = 3 MiB/s ≈ 25.2 Mbps。bwlimit 單位是 bytes/s，且同時限制上傳與下載。
- 每次先 dry-run（試跑）；正式執行時移除 `--dry-run`，並重新執行第一行產生 `$bk`。

```powershell
$bk = Get-Date -Format 'yyyy-MM-dd_HHmmss'
rclone sync "D:\CloudUpload" "PM-CRYPT:CloudUpload" --backup-dir "PM-CRYPT:_backup/$bk" --max-delete 20 --bwlimit 3M -v --log-file "C:\rclone-logs\sync-${bk}.log" --dry-run
```

- 結束碼：0 成功；8 表示達到 `--max-transfer`（目前未使用）；其他非 0 要看日誌。
- 日誌含路徑與檔名，不要公開分享。

## 6. 刪除保護
- 來源已刪除的檔案：移到 `_backup`，並計入 `--max-delete`（依程式路徑推論，待測）。
- 修改的檔案：舊版本移到 `_backup`。推論不計入 `--max-delete`，因此大量修改不受上限限制（待測）。
- 同一路徑的既有檔案會被覆寫，所以每次要用新資料夾。
- sync 過程若有錯誤，預設不執行刪除。
- 超過 `--max-delete` 會中止並回報 fatal error。上限目前設 20，之後依實際需求調整。
- 必須確認伺服器端搬移有生效：`-v` 日誌應出現 `Moved (server-side)`；測試時加 `-vv`，確認沒有 `Can't move, switching to copy`。

## 7. 風險
- D 是單顆硬碟，沒有冗餘；PM 是唯一異地副本。
- 把 E 的原件移到 D 後，在 PM 驗證完成前，D 是唯一本地副本。建議先複製，驗證後才處理原件（建議）。
- 上傳中斷（Ctrl+C、斷網、斷電、休眠）可能在最終路徑留下不完整檔案；下次 sync 會把它移到 `_backup`，浪費空間（推論，待測）。上傳期間避免電腦睡眠。
- 重新命名或搬移 D 內的資料夾 = 刪除 ＋ 重新上傳（未啟用 `--track-renames`）。
- 全量 `--download` 驗證會下載全部資料，需先確認 PM 流量條款。
- `rclone.conf` 的密碼只是混淆，不是加密，視為機密。
- 建議定期檢查 D 的 SMART 健康狀態（建議）。

## 8. 驗證
- 首選：`rclone cryptcheck "D:\CloudUpload" "PM-CRYPT:CloudUpload"`。crypt 本身不提供 hash，需要 PM 能執行 md5sum 或 sha1sum。PM 端計算 hash，不需下載全部資料；但本機會讀取全部檔案，耗時較長。
- 無 hash 時：`rclone check "D:\CloudUpload" "PM-CRYPT:CloudUpload" --download`（全量下載，成本高）。
- 還原測試：從 PM 還原到臨時資料夾，再用 `rclone check` 與原始資料本地比對。
- 每批上傳後再 dry-run 一次，應為零傳輸。

## 9. 測試計畫（建議與正式資料分開）
- 來源 `D:\rclone-test`，目的地 `PM-CRYPT:test`，備份 `PM-CRYPT:test_backup/<ts>`。
1. 上傳含中文、長檔名（接近 143 字元）、巢狀資料夾與 1–2 GB 大檔的測試資料，量測速度。
2. 第二次 dry-run 應為零傳輸（確認修改時間正常）。
3. 修改一個檔案：舊版本應出現在 `test_backup`，日誌有 `Moved (server-side)`，沒有 `switching to copy`。
4. 刪除 2 個檔案，`--max-delete 1`：確認超限中止與實際結果。
5. 空來源測試（模擬誤清空）：來源改為空資料夾，`--max-delete` 小於檔案數，確認會中止。
6. 中斷測試：上傳大檔途中 Ctrl+C，續跑後檢查 `test_backup` 是否出現不完整版本。
7. 驗證與還原（第 8 節）。
8. 清理：確認路徑後才 `rclone purge` 兩個測試路徑。
- 全部通過後，才把資料移入 `D:\CloudUpload`。

## 10. 每批正式流程
1. 從其他硬碟「複製」一批到 `D:\CloudUpload`。不要用 robocopy 的 `/MIR` 或 `/PURGE`，它們會刪除目的地多出的檔案。
2. dry-run，檢查傳輸與刪除數量。
3. 正式 sync（`--bwlimit 3M`）。
4. 再 dry-run 一次，應為零傳輸。
5. 驗證本批。
6. 通過後才處理原件（建議）。
7. 定期檢查 `_backup` 的大小與內容。清理前先列出路徑，確認後才 purge。

## 11. 暫不採用
- `--track-renames`：crypt 無 hash，需改用其他策略，待測。
- `--max-transfer`：會立即中止所有傳輸，可能留下未完成檔案，待測。
- 外接硬碟、HostBrr、restic／borg。若 backup-dir 測試失敗，再由你決定是否改架構。

## 12. 續聊協作
- 一次一步。sync、purge 等危險操作先 dry-run 或先列出路徑。
- 不要在聊天室貼密碼、私鑰、rclone.conf、password 或 salt。
