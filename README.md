# Jean Huang — 平面設計作品集 Landing Page

一個單頁式（Landing Page）個人品牌網站，用來展示平面設計作品並接受品牌與視覺設計委託。

## 網站功能

- **導覽列**：固定於頁面頂端，半透明毛玻璃效果，可快速跳到各區塊。
- **主視覺（Hero）**：大標題「讓品牌被看見，也被記住。」與行動按鈕。
- **精選作品**：以卡片網格展示品牌識別、包裝設計、編輯排版等作品。
- **聯絡區塊**：邀請訪客洽談合作，並附上社群連結。
- **星空背景**：動態閃爍的星點，延續個人品牌風格。
- **捲動淡入動畫**：區塊進入畫面時淡入出現。
- **RWD 響應式設計**：
  - 平板（≤ 920px）：作品卡片改為單欄。
  - 手機（≤ 560px）：隱藏導覽連結、標題縮小至 75%、按鈕高度至少 44px 方便觸控，並防止內容超出螢幕寬度。
- **無障礙**：支援 `prefers-reduced-motion`，偏好減少動態的使用者會關閉動畫。

## 使用技術

- **HTML5**：語意化標籤（`nav`、`section`、`footer` 等）。
- **CSS3**：CSS 變數、Flexbox、Grid、漸層背景、`backdrop-filter`、`@keyframes` 動畫、`@media` 媒體查詢。
- **少量原生 JavaScript**：產生星空、捲動淡入（IntersectionObserver）、自動更新頁尾年份。
- **Google Fonts**：Inter 與 Noto Sans TC。

不需要任何框架、套件或建置工具。

## 專案結構

```
claude-lab/
├── index.html   # 網站主頁（HTML + CSS + JS 皆在此檔）
├── note.txt     # 筆記
└── README.md    # 說明文件
```

## 如何用瀏覽器開啟

**方法一：直接開啟檔案**

1. 打開 `claude-lab` 資料夾。
2. 對 `index.html` 按兩下，就會以預設瀏覽器開啟。
   （或在檔案上按右鍵 →「開啟方式」→ 選擇 Chrome、Edge 等瀏覽器。）

**方法二：拖曳**

將 `index.html` 直接拖進瀏覽器視窗即可。

**方法三：從終端機開啟**

```bash
# Windows
start index.html

# macOS
open index.html
```

> 提示：字型由 Google Fonts 載入，需連上網路才會顯示正確字型；離線時會改用系統字型。

**檢視手機版**：在瀏覽器按 `F12` 開啟開發者工具，再按 `Ctrl + Shift + M`（macOS 為 `Cmd + Shift + M`）切換裝置模式，即可預覽 RWD 手機版畫面。
