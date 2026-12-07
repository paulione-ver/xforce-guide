# Mitsubishi XFORCE 2026 年 12 月選車指南 × 政府補助與配件金互動試算

純靜態、零外部付費套件依賴的單頁式響應式雲端銷售導流網頁，專為 **匯豐汽車股份有限公司 新莊營業所・董宸翔（DonDon 選車顧問）** 打造，可直接部署於 **GitHub Pages**，在手機與桌機皆可流暢操作並一鍵導流至官方 LINE 與電話聯絡。

---

## 一、核心功能特色

- **100% 專注 Mitsubishi XFORCE 產品力與顧問信任感**：零其他品牌資訊干擾，所有售價與配件價格皆採公開建議售價與官方客戶末端價（含稅）。
- **四價位即時補助試算**：支援切換「官方建議售價 / 僅含新購減徵 -5 萬 / 含新購＋汰舊換新 -10 萬」，點選版本即可連動至互動試算器。
- **升級邊界防後悔對照**：清楚區分「可加裝配件 / 選對版本直上最划算 / 定版後即鎖定無法加裝」，並附完整四價位矩陣表。
- **舊車拖吊一條龍承諾專區**：針對家中久未開、發不動老車痛點，提供專屬 LINE 一鍵諮詢按鈕（自動帶入舊車評估與拖吊需求文案）。
- **版本連動・原廠配件金額度規劃器**：
  - 選擇「樂享版特仕車」自動標記已附贈三件組（遮物網／後廂防水墊／引擎室飾板）並關閉 $15,000 配件金。
  - 選擇「酷享版 / 狂享版」自動標記已標配後倒車角雷達與車艙氣氛燈，避免重複選購，並啟用雙色黑車頂（+$15,000）選項。
  - 內建四大顧問套餐一鍵套用、分類篩選與完整原廠配件清單。
- **LINE 自動帶入完整菜單**：整合官方 LINE（`@777mkmoa`）搭配 `encodeURIComponent`，一鍵跳轉 LINE 並預先填好「車型、雙色黑頂、政府補助、舊車拖吊需求、12 月交車禮、已選配件清單與預估總價」（同時保留一鍵複製與 QR Code 桌機掃碼）。
- **手機底部固定雙 CTA 導流列**：手機瀏覽時常駐底部「📞 一鍵撥號（0983-014-626）」＋「💬 加 LINE 免費試算（即時顯示已選版本與試算價）」。
- **長輩友善「大字暖白閱讀模式」＋ 三張可儲存大字圖卡**：導覽列一鍵切換高對比暖白大字介面，頁面下方亦提供三張可放大檢視與一鍵下載轉傳家庭群組的大字圖卡。

---

## 二、專案目錄結構

```text
xforce-guide/
├── index.html                  # 主網頁（含響應式 CSS、互動試算 JS、SEO 與 OG 設定）
├── README.md                   # 部署與使用說明
└── images/
    ├── xforce-hero.jpg         # 主視覺外觀圖（同時作為 LINE / FB 分享縮圖）
    ├── xforce-cabin.jpg        # 12.3 吋雙連屏座艙視覺
    ├── delivery-gift.jpg       # 12 月伊萊克斯掃拖機器人交車禮視覺
    ├── line-qr.png             # 官方 LINE QR Code（@777mkmoa）
    ├── business-card.png       # 匯豐汽車新莊營業所 董宸翔官方名片
    └── elder-cards/
        ├── 01.png              # 長輩大字圖卡 01：XFORCE 四個價位怎麼選
        ├── 02.png              # 長輩大字圖卡 02：哪些可加裝／哪些選版本就鎖定
        └── 03.png              # 長輩大字圖卡 03：舊車換新最高省 10 萬＋協助拖吊報廢
```

> 所有圖片皆採用相對路徑（`./images/...`），部署在 GitHub Pages 子路徑（例如 `https://username.github.io/xforce-guide/`）時可 100% 正常顯示。

---

## 三、3 步驟部署到 GitHub Pages（取得免費專屬網址）

### 步驟 1：建立 GitHub Repository 並推送檔案

1. 登入 [GitHub](https://github.com/)，點選右上角 **「+」 → New repository**。
2. Repository name 輸入例如 `xforce-guide`，選擇 **Public**（公開），點選 **Create repository**。
3. 在本機終端機進入本專案資料夾，執行以下指令推送檔案（請將 `你的帳號` 換成您的 GitHub 使用者名稱）：

```bash
git init
git add .
git commit -m "Deploy Mitsubishi XFORCE 2026.12 guide"
git branch -M main
git remote add origin https://github.com/你的帳號/xforce-guide.git
git push -u origin main
```

> 不習慣使用指令的話，也可以直接在 GitHub 網頁版點選 **Add file → Upload files**，將 `index.html`、`README.md` 與整個 `images` 資料夾直接拖曳上傳並按下 **Commit changes**。

### 步驟 2：開啟 GitHub Pages

1. 進入該 Repository 的上方選單 **Settings（設定）**。
2. 左側選單點選 **Pages**。
3. 在 **Build and deployment → Source** 選擇 **Deploy from a branch**，Branch 選擇 **`main`**、資料夾選擇 **`/ (root)`**，點選 **Save**。

### 步驟 3：取得專屬雲端網址

等待約 1–2 分鐘後重新整理 Pages 頁面，上方即會顯示您的專屬網址：

```text
https://你的帳號.github.io/xforce-guide/
```

---

## 四、上線後加分小技巧（讓 LINE / FB 分享縮圖 100% 顯示大圖）

部署取得正式網址後，建議打開 `index.html` 的 `<head>` 區塊，將以下兩處的 `./images/xforce-hero.jpg` 改為您的**完整 HTTPS 網址**：

```html
<meta property="og:image" content="https://你的帳號.github.io/xforce-guide/images/xforce-hero.jpg" />
<meta name="twitter:image" content="https://你的帳號.github.io/xforce-guide/images/xforce-hero.jpg" />
```

更新推送後，將網址貼到 LINE 聊天室或 Facebook 貼文，就會自動顯示精美的 XFORCE 實車大圖與標題！

---

## 五、追蹤顧客「停留最久的頁面區塊」設定教學

本頁已內建 **區塊停留時間追蹤引擎（IntersectionObserver ＋ 分頁可見度計時）**，會精準記錄每位訪客在 7 大區塊（首頁主視覺／四大價位比較／政府補助與舊車拖吊／補助與配件互動試算器／升級邊界防後悔／座艙與核心規格／給長輩看的大字圖卡／顧問名片）的有效停留秒數、收合區展開次數與 LINE／電話點擊次數。

### 方式 A：即時查看本機數據（免設定）
- 在網址後方加上 `?stats=1`（例如 `https://paulione-ver.github.io/xforce-guide/?stats=1`），或點擊頁尾右下角的 **「📊 顧問停留數據」**，即可打開即時排行榜，查看目前停留最久的區塊與佔比。

### 方式 B：跨裝置統計所有訪客（推薦，免費）
打開 `index.html`，找到 `<script>` 頂端的 `ANALYTICS_CONFIG`，填入以下任一項並推送到 GitHub 即可：

```js
const ANALYTICS_CONFIG = {
  ga4MeasurementId: 'G-XXXXXXXXXX', // 方案 1：Google Analytics 4（推薦）
  clarityProjectId: '',             // 選填：Microsoft Clarity（免費熱點圖與瀏覽錄影）
  webhookUrl: ''                    // 方案 2：Google Sheets Apps Script（自動寫入試算表）
};
```

- **GA4 自動回報事件**：
  - `top_section_summary`：訪客離開時回報停留最久的區塊（`top_section_name`、`top_dwell_seconds`、`selected_trim`）
  - `section_dwell`：各區塊停留秒數（`section_name`、`dwell_seconds`、`is_top_section`）
  - `accordion_expand`：收合抽屜展開紀錄（看顧客最想點開哪些細節）
  - `cta_click`：各個 LINE / 電話 / 複製按鈕點擊次數

- **免費 Google Sheets 自動記錄（Apps Script 範例）**：
  1. 新增一份 Google 試算表 → 上方選單 **擴充功能 → Apps Script**，貼上以下程式碼並點選 **部署 → 新增部署 → 網頁應用程式（存取權限選「所有人」）**：
  ```javascript
  function doPost(e) {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    if (sheet.getLastRow() === 0) {
      sheet.appendRow(['時間', '裝置', '停留最久區塊', '最久秒數', '總停留秒數', '最後選定車型', '各區塊明細', '展開抽屜', 'CTA點擊']);
    }
    const d = JSON.parse(e.postData.contents);
    sheet.appendRow([
      d.timestamp, d.device, d.topSectionLabel, d.topSectionSec, d.sessionTotalSec,
      d.selectedTrim, JSON.stringify(d.sections), JSON.stringify(d.drawersOpened), JSON.stringify(d.ctaClicks)
    ]);
    return ContentService.createTextOutput('ok');
  }
  ```
  2. 把部署取得的 `https://script.google.com/macros/s/.../exec` 貼入 `ANALYTICS_CONFIG.webhookUrl`，推送更新後，每位顧客離開網頁就會自動寫入一列紀錄！

---

## 六、顧問聯絡資訊

- **選車顧問**：董宸翔（DonDon 選車顧問）
- **服務據點**：匯豐汽車股份有限公司 新莊營業所（新北市新莊區思源路 56 號）
- **專線手機**：0983-014-626
- **營業所市話**：(02) 2991-3338
- **官方 LINE**：`@777mkmoa`
- **正式上線網址**：https://paulione-ver.github.io/xforce-guide/
