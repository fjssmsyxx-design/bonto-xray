# Bonto 部署配方（未实测）

## 平台（2026-12-03 10:02–10:06 只讀檢查，Environment 2）

- Bonto（bonto.dev）。免費層真實且永久（"Free forever"），免卡。
- 免費規格：Unlimited apps；**75 usage hours/mo**；0.50 CPU / 512M RAM per app；256M storage；**0 always-on apps**。頻寬數字未公布。
- 時數計算：按分鐘計量，每月 1 日 UTC 00:00 重置；用完後應用休眠、等下月重置才能喚醒。75 小時約等於每天 2.5 小時常駐，**不足以 24/7 運行**。
- 休眠：文件稱免費 30 分鐘無活動休眠，Terms §5 稱 15 分鐘；喚醒需 3–10 秒；連續 30 天無活動的應用可能在警告後刪除。
- **保活手段被禁**：Terms §5 禁用 uptime monitors、cron、外部 ping 等自動流量刻意保持免費應用喚醒。
- 註冊：Email＋密碼、GitHub OAuth 或 Discord OAuth；Email 註冊後須點驗證信連結。一人一帳號。
- 地區：未找到可選區域；隱私權政策稱資料主要在 OVH 歐盟／英國資料中心。無美國、日本、新加坡選項。
- **條款（用戶 2026-12-03 10:08 決定照艦隊做法部署，紙面禁令僅供參考、遇執法即收手）**：Terms §5 明文禁止免費方案用作代理、VPN、流量中繼、隧道，點名 VLESS、VMess、Trojan、Shadowsocks、Hysteria、WireGuard、cloudflared 等，以及 "any other proxy / VPN / tunnelling technology"（Xray 未逐字點名，但涵蓋在內）。**若平台執法（停用部署/帳號），立即收手，不換號繞行。**

## 部署形態

- Git push-to-deploy：`git remote add bonto https://git.bonto.dev/<username>/<app-name>.git`，`git push bonto main` 即自動部署；亦可用 `npx -y bonto-cli@latest login`／`deploy`；另有瀏覽器編輯器（Monaco）、儲存即自動重啟。
- **連接埠：$PORT 慣例**，預設 3000，須綁 0.0.0.0。
- 免費 HTTPS 子網域：yourapp.bonto.page（Quickstart 另寫 .bonto.run，兩處後綴不一致，以實際建立時顯示為準）。
- 即時日誌：Live logs 串流至 Logs 面板。
- WebSocket：未明文保證；間接證據只有自動休眠文件稱 "WebSocket connections count as activity. If your app has an active WebSocket connection, it will stay awake."
- 前置層：server.js 監聽 0.0.0.0:$PORT（預設 3000），`/` 與 `/health` 回 200，WSPATH 的 WS Upgrade 透傳給本機 xray（內部 10000）。
- xray 在**建置期**由 download-xray.js 從本掃輪的 GitHub Release 資產下載（裸二進位，>30 MB 驗大小，chmod 755）；server.js 啟動時若本地已有則跳過下載（備援）。
- 環境變數 UUID / WSPATH 在控制台設定。憑據只存本地 600 權限檔案，絕不寫進對話或檔案。
- 檔案：README + server.js + config.json.template + package.json + download-xray.js + .gitignore（local.env、xray、config.json、node_modules 排除）。
- 部署方式注意：Bonto 沒有 GitHub 倉庫匯入入口，部署走 git push 到 git.bonto.dev 或瀏覽器編輯器貼上檔案；瀏覽器任務須先在面板確認實際可用的檔案寫入方式。

## 須實測的三點

1. 平台前置是否透傳 WebSocket Upgrade（文件未明文保證）。
2. 建置期/啟動期能否從 GitHub Release 下載二進位檔。
3. 免費額度內的可用性：75 小時/月、15–30 分鐘休眠，保活手段被禁。

三點任一失敗即停在該步、回报考點，不硬繞。驗收：generate_204 ×3 + 出口 IP 三庫核對 + 5 MB 下載；手機實測終判。

## 交付時須說明

- 每月只有 75 小時，約每天 2.5 小時常駐，用完即休眠至下月 1 日；免費 0 個 always-on。
- 15–30 分鐘無活動即休眠，喚醒需 3–10 秒；不得用監控/ping 保活（條款禁止）。

## 檔案

- `server.js` — 前置層（$PORT，預設 3000）
- `config.json.template` — Xray VLESS+WS 配置模板（內部 10000）
- `package.json` — build: download-xray.js；start: server.js
- `download-xray.js` — 建置期下載 xray（Eurobase Release 資產）
- `.gitignore` — 排除 local.env、xray、config.json、node_modules
