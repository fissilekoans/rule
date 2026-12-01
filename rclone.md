# Windows 11 + rclone + Pulsed Media + HostBrr 加密備份架構

## 一、整體目標

希望建立一套私人資料備份系統，主要備份內容包括：

- 個人照片、影片。
- 個人文件及資料。
- 私人資料及可能涉及成人內容的檔案。
- 其他需要長期保存的資料。

隱私需求：

1. 上傳前先在 Windows 11 本機加密。
2. 雲端業者不能直接讀取原始檔案內容。
3. 加密檔案名稱及資料夾名稱。
4. 不希望雲端業者透過一般內容掃描直接讀取照片、影片及文件。
5. 兩個雲端空間各保存一份加密副本。
6. 家裡網路上傳速度不快，希望只從家裡上傳一次，第二份由伺服器之間傳輸。
7. 備份時間由自己決定，不需要自動排程。
8. 新增、修改、刪除資料，都希望可以同步反映到雲端。
9. 外接硬碟另外保存一份離線備份。

主要工具：rclone。

---

## 二、本機資料配置

目前有一顆原始資料硬碟，另外將資料複製一份到 Windows 11 的 D 槽。

預計使用：

```text
D:\CloudUpload\
```

這個資料夾是所有雲端備份的主要來源。

本機資料配置：

| 儲存位置 | 用途 |
|---|---|
| 原始資料硬碟 | 第一份原始資料 |
| D 槽 CloudUpload | 第二份本機備份 |
| Pulsed Media | 第三份加密副本 |
| HostBrr | 第四份加密副本 |
| 外接硬碟 | 第五份離線副本 |

外接硬碟預計在其他備份完成後，再另外複製一份資料進去。

外接硬碟不跟隨雲端自動刪除，保留獨立備份。

---

## 三、最終決定的雲端架構

原本考慮由 Windows 11 同時上傳到兩家雲端，後來決定改成：

**Windows 11 → Pulsed Media → HostBrr**

原因是家裡網路上傳速度有限，如果同時上傳兩家雲端，容易造成頻寬不足及傳輸失敗。

改成伺服器之間傳輸，可以讓家裡只需要上傳一份資料。

架構：

```text
Windows 11
D:\CloudUpload
       |
       |
       v
rclone crypt
本機加密
       |
       |
       v
Pulsed Media
儲存第一份加密資料
       |
       |
       v
Pulsed Media 上的 rclone
直接複製已加密資料
       |
       |
       v
HostBrr
儲存第二份加密資料
```

重要原則：

- 加密只在 Windows 11 執行一次。
- Pulsed Media 不需要解密資料。
- Pulsed Media 只負責搬運已加密的檔案。
- HostBrr 收到的是與 Pulsed Media 相同的加密資料。
- 不需要在 Pulsed Media 上安裝或使用 Crypt 密碼。
- 不使用 Union。
- 不需要從 Windows 11 再上傳第二份到 HostBrr。

---

## 四、rclone 加密設定

預計使用 rclone Crypt Remote。

建議設定：

| 項目 | 設定 |
|---|---|
| File content encryption | 啟用，使用預設檔案內容加密 |
| Filename encryption | standard |
| Directory name encryption | true |
| Password | 自訂高強度密碼 |
| Salt password | 另外設定一組密碼 |

加密效果：

1. 檔案內容加密。
2. 檔案名稱加密。
3. 資料夾名稱加密。
4. PDF、圖片、影片及壓縮檔都會在上傳前加密。
5. 雲端業者無法直接從密文還原原始檔案內容。

加密密碼與 Salt 必須妥善保存。

另外需要備份 rclone.conf，並考慮使用 rclone 的設定檔加密功能。

不要只把加密密碼或設定檔存在雲端。

### SHA-256 與 Hash

加密後：

- 原始檔案的 SHA-256 與加密檔案的 SHA-256 不相同。
- 每次重新加密相同檔案，由於使用隨機 Nonce，通常會產生不同密文。
- 雲端可以計算密文自己的 Hash，但無法直接透過它取得原始檔案的 Hash。

本架構還有一個優點：

Pulsed Media 傳送到 HostBrr 時，應該直接複製原本的密文，不重新加密。

因此，只要傳輸沒有改變檔案內容，PM 與 HostBrr 上的加密檔案位元組應該完全一致。

---

## 五、兩家雲端的連線情況

### 1. Pulsed Media

官方網站：

https://pulsedmedia.com/

官方 Storage Box：

https://pulsedmedia.com/storage-boxes.php

目前已確認的資訊：

- 支援 SFTP。
- 官方有 rclone 使用教學。
- 部分環境提供 rclone。
- 可以使用 SSH/SFTP 管理資料。

預計用途：

- 接收 Windows 11 上傳的加密資料。
- 在 Pulsed Media 伺服器上執行 rclone。
- 將加密資料複製到 HostBrr。

需要確認實際使用的 PM 方案是否具備可執行的 rclone CLI、Shell 權限，以及是否允許向 HostBrr 發起外部連線。

### 2. HostBrr

官方網站：

https://hostbrr.com/

官方 Storagebox：

https://hostbrr.com/storageboxes.html

目前已知：

- 官方 Storagebox 頁面列出 SSH、FTP、FTPS、Rsync。
- 是否支援 SFTP 尚未完全確認。
- SSH 不等於一定支援 SFTP。
- 需要向客服確認 SFTP Subsystem 是否啟用。

預計優先使用：

1. SFTP。
2. 如果不支援，考慮 FTPS。

如果使用 FTP/FTPS，rclone 的 Checksum 支援會受到限制，還需要確認修改時間的讀取與保存能力。

### HostBrr 尚待確認的問題

需要向客服確認：

- Storagebox 是否支援 SFTP。
- SFTP 的 Hostname。
- SFTP Port。
- 如果不支援 SFTP，是否支援 Explicit FTPS。
- 是否允許從 Pulsed Media 的伺服器連線。
- 是否有外部傳輸流量限制。

可詢問客服：

Does your Storagebox service support SFTP (SSH File Transfer Protocol) for external clients such as rclone?

If supported, could you confirm the SFTP hostname and port?

If SFTP is not supported, does your Storagebox support explicit FTPS?

---

## 六、預計的 rclone Remote 架構

Windows 11：

| Remote 名稱 | 類型 | 用途 |
|---|---|---|
| PM-RAW | SFTP | 直接連接 Pulsed Media |
| PM-CRYPT | Crypt | PM 的加密儲存入口 |

PM-CRYPT 包裝 PM-RAW 的專用資料夾。

例如：

```text
PM-RAW:EncryptedBackup
```

Windows 11 的正式上傳操作透過 PM-CRYPT 進行。

Pulsed Media 伺服器：

| Remote 名稱 | 類型 | 用途 |
|---|---|---|
| HB-RAW | SFTP 或 FTPS | 連接 HostBrr |

在 Pulsed Media 上，使用本機檔案系統作為來源，直接複製已經加密的檔案到 HB-RAW。

注意：

Pulsed Media 上的來源必須是實際儲存密文的目錄。

不能使用 Crypt Remote 解密後再上傳。

不能讓 PM 取得 Crypt Password 或 Salt。

如果日後要直接從 HostBrr 還原資料，可以在可信任的 Windows 電腦上建立 HB-CRYPT，使用相同的密鑰進行解密。

---

## 七、同步模式：使用 rclone sync

原本考慮過 rclone copy，但後來決定使用 sync。

原因是希望新增、修改、刪除都能反映到雲端。

預期行為：

| D 槽操作 | Pulsed Media | HostBrr |
|---|---|---|
| 新增檔案 | 新增 | 新增 |
| 修改檔案 | 更新 | 更新 |
| 刪除檔案 | 刪除 | 刪除 |
| 沒有變動 | 略過 | 略過 |
| 修改檔名 | 新增新名稱、移除舊名稱 | 跟隨同步 |

執行順序：

第一階段：

```text
D:\CloudUpload
        |
        v
PM-CRYPT
```

第二階段：

```text
Pulsed Media 的加密資料目錄
        |
        v
HB-RAW
```

兩階段都使用 sync，使兩份雲端資料維持一致。

### 非常重要的刪除風險

sync 會將目的地調整成與來源一致。

如果 D 槽發生誤刪，後續同步可能同時刪除 PM 及 HostBrr 的資料。

因此：

- 不設定自動監控。
- 不使用 Windows 工作排程器。
- 每次由自己決定何時啟動。
- 正式執行前先使用 Dry Run 檢查。
- 確認來源路徑及目的地路徑正確。
- 第一次正式同步前，先用測試資料驗證新增、修改、刪除。
- PM → HostBrr 必須等 W11 → PM 完成並確認成功後才開始。
- 不可因為第一階段失敗，就直接執行第二階段。

特別需要防範來源目錄錯誤或空目錄造成的大量刪除。

建議研究使用備份目錄或版本保留機制，避免錯誤刪除後完全無法還原。

---

## 八、隱私與中繼資料

rclone Crypt 能保護：

- 原始檔案內容。
- 原始檔名。
- 原始資料夾名稱。
- 照片 EXIF 內容。
- PDF 文字。
- 影片及音訊內容。

雲端業者不能直接讀取密文中的原始資料。

不過仍會暴露部分資訊：

| 項目 | 是否可見 |
|---|---|
| 原始檔名 | 加密後不可直接辨識 |
| 資料夾名稱 | 加密後不可直接辨識 |
| 檔案內容 | 不可直接讀取 |
| 檔案大小 | 可以推算 |
| 修改時間 | 可以看到 |
| 上傳時間 | 可以看到 |
| 檔案數量 | 可以推算 |
| 帳號活動 | 仍然可見 |
| 連線 IP | 服務商仍可能取得 |

檔案大小不等於檔案類型，業者不能單靠大小確定內容是不是照片、影片或成人內容。

但仍可能推測檔案類型及備份習慣。

先前查閱的業者政策：

- Pulsed Media 官方 Wiki 表示其服務不進行內容掃描，但這是業者自己的說明，不代表獨立安全稽核。
- HostBrr 的資料處理文件提到 Storage Server 使用 cPGuard / Imunify360 惡意程式掃描功能。

使用 Crypt 能讓服務商無法直接分析原始檔案，但不代表可以規避業者的使用條款、著作權政策或其他合法限制。

---

## 九、預計正式操作流程

每次由自己手動決定備份時間。

### 第一階段：Windows 11 → Pulsed Media

1. 將原始硬碟資料複製到 D:\CloudUpload。
2. 檢查本機資料是否完整。
3. 啟動 rclone。
4. 使用 PM-CRYPT 加密同步。
5. 等待上傳完成。
6. 確認傳輸結果。
7. 必要時進行完整性檢查。

### 第二階段：Pulsed Media → HostBrr

1. 登入 Pulsed Media。
2. 執行 rclone。
3. 以 PM 上的密文資料夾作為來源。
4. 連接 HostBrr 的原始儲存 Remote。
5. 直接同步加密檔案。
6. 等待傳輸完成。
7. 確認 HostBrr 資料完整。

### 第三階段：外接硬碟

1. 將資料另外複製到外接硬碟。
2. 檢查副本。
3. 完成後拔除外接硬碟。
4. 離線保存。

外接硬碟不自動跟隨 D 槽刪除資料。

---

## 十、目前尚未完成的技術事項

下一個聊天室請從這些事項繼續，不需要重新討論整體架構。

### 優先事項 1：確認 Pulsed Media 環境

需要確認：

- 目前使用的 PM 方案及伺服器。
- rclone 是否已安裝。
- rclone 版本。
- 是否有 SSH Shell 權限。
- 是否能在伺服器上執行 rclone。
- 加密資料在 PM 上的實際絕對路徑。
- 是否允許對 HostBrr 發起外部連線。
- 是否有出站流量限制。

### 優先事項 2：確認 HostBrr SFTP

取得客服回覆：

- SFTP 是否支援。
- Hostname。
- Port。
- 帳號及連線方式。
- 如果沒有 SFTP，確認 FTPS。

### 優先事項 3：測試兩家機房間的傳輸

確認：

- PM → HostBrr 的傳輸速度。
- 是否有流量計費或流量上限。
- 連線是否穩定。
- 長時間傳輸是否會中斷。
- 是否可以透過 rclone 直接從 PM 同步至 HostBrr。

### 優先事項 4：測試完整性驗證

需要確認：

- Pulsed Media 的 SFTP 是否提供可用 Hash。
- HostBrr 的 SFTP 或 FTPS 是否支援 Hash。
- 修改時間能否正確保存。
- rclone cryptcheck 是否能正常使用。
- 如果無法取得遠端 Hash，應採用何種替代驗證方式。

### 優先事項 5：正式建立設定

預計流程：

1. 設定 PM-RAW。
2. 設定 PM-CRYPT。
3. 設定並加密保護 rclone.conf。
4. 上傳少量測試資料。
5. 測試還原。
6. 確認加密資料的檔名及內容。
7. 在 PM 設定 HB-RAW。
8. 測試 PM → HostBrr 密文複製。
9. 測試新增、修改、刪除。
10. 確認沒問題後再正式使用。

---

## 十一、操作及回答偏好

請依照以下方式協助後續設定：

- 使用繁體中文（台灣用語）。
- 先講結論，再說明原因。
- 技術操作採取一步一步進行。
- 每次提供目前階段需要的操作，不要一次丟出大量指令。
- 執行一步後先讓我回報結果，再進行下一步。
- Linux 路徑預設使用 `/root`，除非實際帳號或服務目錄另有要求。
- Linux 編輯器使用 `vim`。
- 不要為了安全性而無故增加複雜設定，但重要的刪除風險要提醒。
- 優先使用穩定、容易維護的方案。
- 不要擅自改變已經確定的備份架構。
- 不需要自動上傳或 Windows 工作排程器。
- 不要使用 Union。
- 不要讓家裡同時上傳兩家雲端。
- 不要在 Pulsed Media 解密或重新加密資料。
- 正式使用 sync 前必須先做 Dry Run 測試。

**目前最終決定：Windows 11 使用 rclone Crypt 加密，上傳一份到 Pulsed Media；再由 Pulsed Media 上的 rclone 將加密資料直接同步到 HostBrr。兩階段都由使用者手動啟動，並且希望新增、修改及刪除能夠反映到兩份雲端備份。**
