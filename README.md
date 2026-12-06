# 321管家

> **v2026.1127.1156-st1205**：小智回答改為「邊寫邊顯示」（串流）：送出後第一個字一到就開始顯示，不必等整段回完；被截斷時續寫那一次也邊寫邊顯示；Worker 回 JSON 時自動退回原本的一次顯示。回答內容與提示詞未改。

依「神、己、人、事」的關係次序，全方位管理人生每個範疇的 321 PWA。

網址：https://spch321-sudo.github.io/321steward/

## v2026.1111.2206（連結帶入語言）
- 支援 ?lang321= 由空中團契／小智問答帶入語言：`zh` 繁、`zs` 简、`en` 英文、`ko` 韓、`ja` 日、`id` 印尼、`ceb` 宿霧語。啟動時寫入 `steward321.lang`（之後照這個語言開），並從網址拿掉 `lang321`（程式在 `src/app.js` 開頭）。
- 多語言：繁／简／EN 沿用 `T(zh,en)`；韓／日／印尼／宿霧語用按需載入的字典 `src/i18n/<lang>.js`（建置後輸出為根目錄 `i18n-<lang>.js`），以中文原句為鍵、找不到時退回英文；含 `{0}` 佔位的動態字串用 `T2`；經文放在字典的 `__v`（取自 321互動聖經 既有的韓／日／印尼 AYT／宿霧 ULB 資料，授權與出處標示請以該 App 為準）；送給小智的摘要一律英文，並要求以使用者語言回答。宿霧語朗讀暫用菲律賓語（fil-PH）聲音。新增語言字串請改 `src/i18n/*.js` 後重新建置。

## 修改與發佈
1. 只改 `src/` 裡的檔案：`app.js`（主程式）、`ext.js`（朗讀、美圖、團契、自動更新）、`plus.js`（目標、禱告、備份、九果等）、`gcal_lib.js`（日曆解析，取自每日得勝）、`style.css`、`sw.tpl.js`、`verses.json`（和合本／和合本简体／WEB 經文）。
2. 執行 `pip install opencc-python-reimplemented` 一次，之後每次 `python3 src/build.py`。
3. 建置會產生根目錄的 `index.html`、`app.js`、`sw.js`、`version.json`（三處版本號一致），整批上傳即可；已安裝的 App 會自動更新。

主程式一律 ES5（給 WPS／舊 WebView），`index.html` 維持在 183KB 以下。

## 321 共用帳號（k321acct.js）
`k321acct.js` 是所有 321 App 共用的帳號模組，放在這個 repo 根目錄，其他 App 用 `../321steward/k321acct.js` 載入。
- 一組帳號碼（`321A-…`）推算出每個 App 自己的雲端位置；內容在手機上用 AES-GCM 加密後才存到 ical-proxy Worker。
- 目前使用的位置：`steward`（管家）、`planner`／`planner-pub`（每日得勝全部資料／公開給管家的時程）、`fellowship`（空中團契個人資料）、`life`／`life-pub`（生命操練全部紀錄／公開給管家的操練摘要）、`chendu-zh`／`chendu-zs`／`chendu-en`／`chendu-pub`（晨讀321）、`bible`／`bible-pub`（321互動聖經）、`profile`（共用設定：空中團契開通 `k321_auth`）。
- 新 App 接入：載入 `k321acct.js`，登入用 `K321ACCT.open({lang,onChange})`，存取用 `K321ACCT.put/fetch(位置名稱, …)`，啟動時呼叫 `K321ACCT.syncProfile()`。
