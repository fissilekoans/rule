# Windows 11 + rclone + Pulsed Media（PM）+ HostBrr 加密備份：技術摘要（更新至 2026-12-01）

## 1. 目標與架構
- 目標：私人資料（照片、影片、文件等）加密後，在兩家雲端各保存一份加密副本。
- 架構（已決定，不擅自更改）：
  - 第一階段：Windows 11 以 rclone crypt 本機加密 → 上傳到 PM
  - 第二階段：PM 上的 rclone 直接複製已加密的檔案 → HostBrr（HB）；PM 不解密、不重新加密
  - 第三階段：外接硬碟離線副本（最後做，不跟隨雲端自動刪除）
- 兩階段都用 sync（新增、修改、刪除都會反映到目的地）。每次由使用者手動啟動；不用排程、不用 Union、不讓家裡同時上傳兩家雲端。
- 正式來源：`D:\CloudUpload`（尚未同步）。測試來源：`C:\rclone-test`（5 個檔案，約 13.7 MB）。

## 2. 目前進度
| 項目 | 狀態 |
|---|---|
| SSH 登入 PM | 已可登入；先前首次失敗原因未確定，使用者不追究 |
| W11 rclone | 已安裝，v1.76.0 |
| remote pm-raw（SFTP） | 完成；`rclone lsd` 正常 |
| host key 固定（pm-raw） | 已執行 `--sftp-pin-host-key`；指紋比對結果未回報 |
| remote pm-crypt（crypt） | 完成 |
| rclone.conf 備份 | 已備份；存放位置未記錄 |
| 第一階段測試 | 新增、修改、刪除、改名、內容比對均通過（測試資料範圍） |
| 還原測試 | 未做 |
| rclone.conf 加密 | 未做 |
| 正式同步 `D:\CloudUpload` | 未做 |
| 第二階段（PM → HB） | 未開始 |

## 3. 環境與設定
- 本機：Windows 11 Pro，使用者 x1oa0。
- rclone.conf：`C:\Users\x1oa0\AppData\Roaming\rclone\rclone.conf`，內含 pm-raw、pm-crypt 兩個 remote。
  - 【官方】若 rclone.exe 同資料夾也有 rclone.conf，rclone 會優先讀取它。`rclone config file` 可確認實際使用的檔案。
- PM：主機 `le4-0-104-221mawinor.pulsedmedia.com`，帳號 `vigor`，port 22。
  - 主機金鑰（ED25519）SHA256 指紋（ssh 首次連線時顯示）：`SHA256:freaLpjzfakGTYJrV7IHN6T/O1hqd/pZWvnDNciRp6Q`
  - 登入帳號不是 root。PM 的絕對路徑未確認，不要假設為 `/root`。
  - pm-raw 根目錄看到的內容，應為 PM 帳號的 home【推論，未確認】。home 內已有其他資料（www、data、torrent、.config 等），本備份只使用 `EncryptedBackup`。
  - `EncryptedBackup`：今天（2026-12-01）建立，目前內含測試資料夾（名稱已加密）。
- remote 設定（指令統一用小寫）：
  - `pm-raw`：type = sftp；host = 上述主機；user = vigor；port = 22；認證 = 密碼（依設定步驟）；密碼以混淆形式存於 rclone.conf；`host_keys` 由 `--sftp-pin-host-key` 寫入（應存在，待確認）。
  - `pm-crypt`：type = crypt；remote = `pm-raw:EncryptedBackup`；filename_encryption = standard；directory_name_encryption = true；password 與 password2（salt）已設定，值不記錄於此。

## 4. 第一階段測試結果（測試資料：`C:\rclone-test`）
| 測試 | 結果 |
|---|---|
| `rclone lsd pm-raw:` | 正常 |
| `rclone check`（無 --download） | 0 differences、5 matching files；但 5 個雜湊無法檢查（crypt 不保存 hash），內容未驗證 |
| `rclone check --download` | 0 differences、5 matching files；內容比對通過 |
| 第一次 dry run | 出現 2 上傳、2 刪除，與預期不符。原因是使用者把 `hydra.json` 改名為 `tokyo.json`，並自行刪除 exe（已確認） |
| 正式 sync（新增、改名、刪除） | 新增 `4561230.txt`；`tokyo.json` 以「上傳新檔＋刪除舊檔」處理；`hydra.json` 與 exe 從 PM 刪除（exe 為使用者自行刪除後同步） |
| 修改同名檔案（`4561230.txt` 新增文字） | 只傳這一個檔案（`Copied (replaced existing)`）；`check --download` 0 differences、5 matching files |
| `rclone ls pm-crypt:test` | 顯示解密後的正確檔名 |
| PM 上的 `EncryptedBackup` | 只看到加密後的資料夾名稱，內含加密檔案，檔名不可讀 |

## 5. 操作重點與踩過的坑
- sync 會讓目的地與來源一致。本機刪除、改名（視為刪舊檔＋傳新檔）都會同步刪除 PM 上的檔案。本次測試已確認這點。
- 正式 sync 前一定先 dry run（`--dry-run -v`）。結果與預期不符時，先停止，檢查本機實際狀態。
- 目的地範圍：`pm-crypt:test` 只影響 test；`pm-crypt:` 是整個 `EncryptedBackup`；不要把 `pm-raw:` 根目錄當目的地。
- `check --download` 會讀取兩邊全部資料。資料量大時，時間與流量成本都高，要先估算。
- 第二階段也是 sync。PM 上的誤刪或損毀，會傳到 HostBrr。

## 6. 安全規則
- **rclone.conf 是機密。** PM 密碼、crypt 的 password 與 password2（salt）都以 obscure 形式存在其中。【官方】obscure 不是安全加密，rclone 可以還原。拿到此檔的人可以還原出 crypt 的密碼與 salt；若同時能取得 PM 上的加密檔，就能解密。
  - 不放在 PM、HostBrr、雲端或同步資料夾。
  - 不要把 rclone.conf 的內容貼到任何聊天室。
  - 建議加上 rclone 設定檔加密（見待辦 2）。
- **crypt 的 password 與 salt** 要獨立保存在 W11 與 PM 以外的地方。【官方】沒有設定檔時，只要記得密碼（與自訂 salt），就能重建設定並存取資料。遺失則無法依此方式存取（推論）。
- **不要更改已用於加密資料的 crypt 密碼。** 【官方】改掉後，舊資料無法解密。若密碼或設定檔外洩，官方建議用新密碼重新加密並上傳全部資料。
- PM 不取得 crypt 的密碼或 salt，不解密、不重新加密。第二階段的來源必須是 PM 上的密文目錄（本機路徑），不能是 crypt remote。
- 第二階段完成後，PM 的 rclone.conf 會含 HostBrr 的憑證，同樣需要保護。PM 的管理者理論上可讀取此檔（推論）。
- **SFTP host key：** rclone 的 pin 屬於首次信任（TOFU），首次連線未經驗證。【官方】不要把 `pin_host_key = true` 長期寫在設定檔。rclone 的 host_keys 與 ssh 的 known_hosts 各自獨立。
- **隱私限制：** 檔名、資料夾名與內容已加密，但 PM 仍可看到檔案大小、修改時間（rclone 不加密這兩項）、檔案數量（可推算）、帳號活動與連線 IP。
- 不使用 Union；不讓家裡網路同時上傳兩家雲端。

## 7. 待辦（建議順序）
1. **還原測試。** `rclone copy pm-crypt:test C:\rclone-restore`（新資料夾，不要覆蓋 `C:\rclone-test`）。開啟幾個檔案確認可正常使用。這一步模擬實際還原流程。
2. **rclone.conf 加密（建議）。** 執行 `rclone config`，選 `s`（Set configuration password），再選 `a`；或使用 `rclone config encryption set`。
   - 代價是多一組必須記住的密碼。啟用後，每次執行 rclone 都要輸入密碼；遺失密碼無法復原設定檔（官方說明）。
   - `RCLONE_CONFIG_PASS` 環境變數可免輸入，但官方只建議在環境安全時使用。
   - 完成後，重新備份加密後的 rclone.conf，並刪除舊的未加密備份。
3. **host key 指紋比對。** 目的是確認 rclone 固定的金鑰與 ssh 首次看到的是同一把。
   - 方法 A：若還留有第一次 `--sftp-pin-host-key` 的輸出，比對其中的 SHA256 指紋。
   - 方法 B：複製 rclone.conf 中 `[pm-raw]` 的 `host_keys` 那一行（格式為 `ssh-ed25519 AAAA...`，內容是完整公鑰，不是指紋）存成暫存檔，執行 `ssh-keygen -lf 暫存檔`（標準 OpenSSH 指令，本次未實測），比對輸出的 SHA256。
   - 相同只代表兩次看到的是同一把金鑰，不能證明它是 PM 的主機。如可行，向 PM 客服帶外確認。
   - 不相同：停止，先向 PM 客服確認。
4. **`--backup-dir` 測試（用 test 資料）。**
   - 修改 test 中的一個檔案，`--backup-dir` 指向另一個目錄，先 dry run，再執行。
   - 確認被覆蓋的舊版本是否出現在備份目錄。
   - 官方文件未提到自動清理，舊版本會持續占用空間，需自行管理。
   - 可再研究 `--max-delete` 之類限制單次刪除數量的旗標（本次未查證，使用前須確認語法與行為）。
5. **正式同步前的決定。**
   - 來源：`D:\CloudUpload`（先確認內容完整）。
   - 目的地（尚未決定）：
     - `pm-crypt:`（根目錄）：第二階段來源最單純，EncryptedBackup 只放正式備份。但 test 會因不在來源中而被 sync 刪除；若要清除，先 `rclone ls pm-crypt:test` 確認，再 `rclone purge pm-crypt:test`（不可逆）。`--backup-dir` 需用 filter 排除。
     - `pm-crypt:某子資料夾`：不影響 test，但 test 仍留在 EncryptedBackup 內，第二階段會一起複製到 HostBrr，需另外清理。
   - 順序：dry run → 正式 sync → `check --download` 驗證。
6. **完整性驗證。** 【官方】crypt 頁建議用 `rclone cryptcheck` 檢查加密遠端，而非 `rclone check`。cryptcheck 能否用於 PM-RAW，尚未查證。目前以 `check --download` 做內容比對。
7. **PM 前置確認（第二階段）。** `rclone version`（是否已安裝、版本）；`echo $HOME` 與 `pwd`（EncryptedBackup 的絕對路徑）；是否允許對外連線到 HostBrr；有無流量限制。
8. **HostBrr 客服確認。** 是否支援 SFTP；hostname、port、帳號方式；是否允許從 PM 連線；流量限制。若不支援 SFTP，確認 explicit FTPS。原摘要有英文問題範本。
9. **第二階段測試（PM → HostBrr）。** 在 PM 設定 `hb-raw`，先用小量資料。先 dry run，再 sync。確認 HostBrr 上是密文，且 PM 只複製密文。一致性驗證方式待定。
10. **第三階段。** 第一、二階段完成並確認後，另外複製一份到外接硬碟，檢查後離線保存。

## 8. 未確認或未查證
- 先前 ssh 首次連線為何在密碼提示前中斷：未確定。
- PM 上是否已安裝 rclone、版本、EncryptedBackup 的絕對路徑：未確認。
- HostBrr 是否支援 SFTP、hostname、port、流量限制：未確認。
- `--backup-dir` 與 crypt 的相容性：未實測。
- cryptcheck 在 PM-RAW 上能否使用：未查證。
- host key 指紋比對結果：未回報。
- rclone.conf 備份的存放位置：未記錄。需確認不在 PM、HostBrr 或雲端明文。
- 早期對話提過的 OpenSSH 預設數值（密碼嘗試次數、登入寬限時間）未經查證，不作為事實使用。

## 9. 協作偏好
- 使用繁體中文（台灣用語）；先結論，再說明原因。
- 一步一步進行，每步先回報結果再進行下一步；不要一次丟出大量指令。
- 正式 sync 前必須先 dry run；結果不符預期時先停止。
- 不擅自改變已確定的架構；不無故增加複雜度，但刪除與安全風險要事先提醒。
- 指令中的 remote 名稱用小寫（`pm-raw`、`pm-crypt`）。
- Linux 編輯器用 vim；Linux 路徑以實際帳號為準。
- 不做自動排程，不用 Windows 工作排程器。

## 10. 常用指令
```powershell
# 確認實際使用的設定檔
rclone config file
# 列出 PM 上的原始（加密）目錄，唯讀
rclone lsd pm-raw:
# 列出解密後的檔名，唯讀
rclone ls pm-crypt:test
# 正式同步前：只顯示動作，不執行
rclone sync C:\rclone-test pm-crypt:test --dry-run -v
# 確認 dry run 無誤後才執行
rclone sync C:\rclone-test pm-crypt:test -v
# 內容比對（會用 MD5 做比對）
rclone cryptcheck C:\rclone-test pm-crypt:test
```
