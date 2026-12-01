# SAN-IN TRAVEL｜山陰自駕助手

## 本版內容
- A+B 混合架構：每日行程 + 目的地索引 + 租車資訊 + 旅遊資料
- 沙色日系極簡介面，支援窄螢幕與桌面
- Mapcode 複製、Google Maps 搜尋導航、景點介紹彈出視窗
- Service Worker 離線快取（需先透過 HTTPS 網站開啟一次）

## iPhone 安裝方式
1. 將本資料夾內容部署至支援 HTTPS 的靜態網站服務（例如 GitHub Pages、Netlify）。
2. 用 iPhone Safari 開啟網站並等待首次載入完成。
3. 點「分享」→「加入主畫面」。
4. 首次載入後，行程文字及 Mapcode 可離線查詢。Google Maps 導航仍需要網路或 Google Maps 已下載離線地圖。

## 資料核對事項
PDF 第 9–11 頁的返程行程標示 12/10（五），但航班表為 12/11（五），且 12/10（四）另有松江花鳥園及 Izumo Hotel The Cliff 行程。本版暫將返程行程放在 DAY 5／12/11，並在介面中保留待確認提醒。

## 注意
- 這是可操作的第一版原型，Mapcode 與行程文字依使用者提供 PDF 整理，未逐點外部驗證。
- 景點名稱導航以 Google Maps 搜尋名稱開啟；正式使用前建議逐一測試目的地及停車場結果。
- 離線快取需在 HTTPS 或 localhost 環境運作；直接以 file:// 開啟 HTML 不會啟用 Service Worker。


## v4 更新
- 新增鳥取砂丘主視覺照片與淡入／滑動轉場。
- 租車預約代碼已從頁面與景點介紹中移除。
- 更新 Service Worker 快取版本，重新部署後請關閉舊版主畫面 App 再重新開啟一次。
- 主視覺照片由 Wikimedia Commons 載入，首次顯示照片需要網路；行程文字與 Mapcode 仍可使用既有離線快取。


## v6 更新（2026/12/02）
- DAY 1：更換皆生海灘照片。
- DAY 2：匠割烹 Mapcode 改為停車場碼 `125 582 170*21`，原餐廳 Mapcode 已從景點介紹及旅遊資料移除；更換高濱咖啡建築照片。
- DAY 4：更換 Izumo Hotel The Cliff 照片，並移除宍道湖夕景照片。
- DAY 5：更新機場前路口加油站及米子機場還車的 Google Maps 直達連結；更換稻佐之濱及出雲大社星巴克照片。
- Service Worker 快取版本升級至 v6，重新部署後可更新舊版快取。

## v6 照片來源
- 皆生海灘：Wikimedia Commons，Kaike onsen01n3200.jpg，作者 663highland，CC BY-SA 3.0 / CC BY 2.5。授權：https://creativecommons.org/licenses/by-sa/3.0/ 及 https://creativecommons.org/licenses/by/2.5/
  https://commons.wikimedia.org/wiki/File:Kaike_onsen01n3200.jpg
- 高濱咖啡：Takahama Café 官方網站外觀照片。
  https://takahama-cafe.com/pages/concept
- Izumo Hotel The Cliff：飯店官方網站照片。
  https://hotel-the-cliff.jp/access/
- 稻佐之濱：Wikimedia Commons，Bentenjima on Inasa Beach.jpg，作者 Qurren，CC BY-SA 3.0。授權：https://creativecommons.org/licenses/by-sa/3.0/
  https://commons.wikimedia.org/wiki/File:Bentenjima_on_Inasa_Beach.jpg
- 出雲大社星巴克：tabi no kiroku 拍攝之外觀照片。
  https://ameblo.jp/tabi-bbb/entry-12847609075.html

照片仍採外部網址載入，第一次顯示需要網路連線；若原始網站調整圖片網址，仍可能需要更新來源。


## v7 更新（2026/12/02）
- DAY 4：依原始行程 PDF 第 8 頁，補齊全部 7 個午餐推薦選項及 PDF 提供的 Mapcode／店家介紹。
- 旅遊資料：移除隱私提醒區塊。
- Service Worker 快取版本升級至 v7；重新部署後請重新開啟 PWA 以載入新版。

## v8 更新（2026/12/02）
- DAY1 米子機場租車保留「介紹」，移除 Google 導航按鈕。
- DAY3 倉吉白壁土藏群改用指定 Google Maps 連結，並將御宿 野乃松江移至倉吉白壁土藏群之後、嫁島夕日公園之前。
- DAY4 更新 HAMA-SUSHI、壽司郎及藏壽司的 Google Maps 連結。
- 其餘行程內容與原始 PDF 均維持不變；Service Worker 快取版本升級至 v8。
