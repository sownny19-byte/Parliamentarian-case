# 議員列管案件管控系統

純前端單頁式議員交辦與列管案件線上簽核與管考平台，支援本機瀏覽器暫存運作及可選的 Firebase Firestore 多人即時雲端同步，可直接部署於 GitHub Pages。

## 核心功能

- **六階段多層級線上簽核**：涵蓋「各科承辦人填報 → 各科股長審查 → 各科彙整人審查 → 科技正／科長審查 → 秘書室後期研考 → 局一層最終裁示」，支援退回上一階段與完整簽核歷程紀錄。
- **多科室／多股別協辦機制**：單一案件可指派多個承辦單位與人員平行填報、獨立簽核，於各單位皆送至秘書室後自動推進整體階段。
- **彙整表預覽與 Excel 匯入／匯出**：支援公文表格格式即時預覽、「提會討論（`V`）」標記切換、紅粗體重點標記轉換，以及 `.xls` / `.xlsx` / HTML 表格匯入與 `.xls` 格式匯出。
- **系統帳號與多股別權限管理**：管理員可新增、編輯、刪除帳號與密碼，並支援單一承辦人兼辦多個股別以自動對應所屬股長。
- **多風格與節氣／節慶主題**：內建預設主題、十二節氣配色及重要節慶自動切換風格（含不干擾編輯操作的邊緣節慶動畫）。
- **本機儲存與雲端同步預留**：預設採用瀏覽器 `localStorage` 自動保存異動；若填入 `FIREBASE_CONFIG` 金鑰即可切換為 Firebase Firestore 多人即時同步模式。

## 專案檔案清單

| 檔案名稱 | 用途說明 |
| --- | --- |
| `index.html` | 系統主程式（含介面樣式、簽核與彙整表邏輯、本機儲存與 Firebase 預留接口） |
| `README.md` | 專案說明文件與 GitHub Pages 部署指南 |
| `.gitignore` | Git 忽略清單（排除系統、編輯器與環境暫存檔） |
| `.nojekyll` | 告知 GitHub Pages 略過 Jekyll 編譯，直接發佈靜態網頁 |

## 系統角色說明

1. **各科承辦人（HANDLER）**：依案件類別（會勘／函轉／議會）填報辦理情形並送交股長審查。
2. **各科股長（CHIEF）**：審查所屬股別案件，可單筆或批量審查通過／退回。
3. **各科彙整人（COORDINATOR）**：審查本科全部案件並彙整送交科長。
4. **科技正／科長（DIRECTOR）**：審查本科案件並送交秘書室。
5. **秘書室（SECRETARIAT）**：負責前期建檔分案、匯入彙整表，以及後期填寫研考意見與匯出彙整表。
6. **局一層（EXECUTIVE）**：進行最終主席裁示（「持續列管」、「解除列管」結案或「其他」處置）。
7. **系統管理員（ADMIN）**：具備全府案件檢視與管理權限，以及帳號與多股別組織權限設定功能。

## GitHub Pages 發布步驟

1. 在 GitHub 建立新的 Repository（建議先評估儲存庫可見性為 **Public** 或 **Private**）。
2. 將本目錄中的所有檔案（`index.html`、`README.md`、`.gitignore`、`.nojekyll`）上傳或推送至 `main` 分支根目錄。
3. 進入該 Repository 的 **Settings** → **Pages**。
4. 在 **Build and deployment** 的 **Source** 選擇 **Deploy from a branch**，Branch 選擇 `main` 與 `/ (root)`，點擊 **Save**。
5. 等待數十秒部署完成後，即可透過 GitHub Pages 提供的網址開啟系統。

## Firebase 雲端同步設定（選用）

目前 `index.html` 內的 `FIREBASE_CONFIG` 金鑰欄位為留白狀態，系統將自動以**本機模式（`localStorage`）**運行。若需啟用多人即時同步：

1. 於 Firebase Console 建立專案並啟用 **Firestore Database** 與 **Authentication（匿名登入或自訂 Token）**。
2. 將對應組態填入 `index.html` 的 `FIREBASE_CONFIG` 物件（`apiKey`、`authDomain`、`projectId`、`storageBucket`、`messagingSenderId`、`appId`）。
3. 依組織安全需求設定 Firestore Security Rules。

## 公開發布前安全與隱私提醒

- **範例資料與人名／文號**：`index.html` 內建預設示範帳號名稱與範例列管案件資料，若預計發布於 **Public（公開）** 儲存庫，請先確認是否需要去識別化或改設為 **Private（私人）** 儲存庫。
- **預設帳號密碼**：示範帳號初始密碼為 `0000`，實際上線使用前請務必透過「帳號與組織權限設定」修改各帳號密碼（若要用於真實敏感環境，建議搭配後端驗證或 Firebase Auth 權限控管）。
- **金鑰管理**：請勿將私密金鑰或受限的後端憑證提交至公開儲存庫。
