# AI PM LAB — AI PM × Vibe Coding 互動展示站

以 Astro 打造的單頁互動展示站，用生成式視覺化與 3D 互動場景呈現「AI 產品經理如何透過 Vibe Coding 快速驗證產品想法」。頁面內容以正體中文為主、英文為輔。

## 功能亮點

- **3D Hero 背景**：使用 Three.js 繪製粒子雲與線框環面結，並跟隨滑鼠移動視角。
- **生成式數據視覺化**：使用 p5.js 呈現轉換漏斗流場、使用者關係網路與即時活躍脈搏。
- **AI PM 工作流**：以四個步驟說明從描述想法、AI 生成、即時調整到部署上線的流程。
- **3D 產品功能地圖**：以互動式 Three.js 場景呈現產品功能節點與依賴關係。
- **響應式版面**：針對小螢幕調整工作流程區塊的排列方式。

## 為什麼漏斗末端的粒子越來越多？

在[「轉換漏斗流場」](src/pages/index.astro)追蹤一顆位於 Interest 的粒子。它每次抵達底部，若 `p.random() > 0.3` 就前進到 Decision，否則回到 Interest 頂端再試一次。依 [p5.js 的均勻分布定義](https://p5js.org/reference/p5/random/)，假設兩次抽樣獨立，兩次都留在 Interest 的機率約為 `0.3 × 0.3 = 9%`。

可以先預測再觀察動畫。200 顆粒子一開始隨機散在四個階段，進入 Action 後只會在當欄循環。想用這個畫面討論真實轉換率，還需要另記同一批使用者的起點、完成時間及中途離開的人數。

## 技術堆疊

- [Astro](https://astro.build/) 7
- [Bun](https://bun.sh/)（套件管理與執行專案指令）
- [Three.js](https://threejs.org/) r128（由 CDN 載入）
- [p5.js](https://p5js.org/) 1.9.0（由 CDN 載入）
- Google Fonts：Space Grotesk、JetBrains Mono、Noto Sans TC

## 環境需求

- Node.js 22.23.4 以上（本機建置使用 Node.js 26）
- Bun（專案附有 `bun.lock`）
- 開發時需要可連線到外部 CDN，才能載入 Three.js、p5.js 與 Google Fonts

## 安裝與啟動

```bash
bun install --frozen-lockfile
bun run dev
```

啟動後，依終端機輸出的網址開啟開發伺服器；Astro 預設網址通常為 `http://localhost:4321`。

## 常用指令

```bash
bun run dev       # 啟動開發伺服器
bun run build     # 建置靜態網站到 dist/
bun run preview   # 本機預覽建置結果
bun run astro     # 執行 Astro CLI
```

## 專案結構

```text
.
├── astro.config.mjs      # Astro 設定；目前使用預設設定
├── package.json          # scripts 與 Astro 相依
├── bun.lock              # Bun 鎖定的相依版本
├── tsconfig.json         # 繼承 astro/tsconfigs/strict
├── public/
│   ├── favicon.ico
│   └── favicon.svg
└── src/
    └── pages/
        └── index.astro   # 單頁內容、樣式與互動腳本
```

## 設定說明

- `astro.config.mjs` 目前未加入自訂選項，使用 Astro 預設行為。
- 專案沒有需要設定的環境變數；`.env` 與 `.env.production` 已在 `.gitignore` 中排除。
- `dist/` 為建置輸出目錄，已在 `.gitignore` 中排除。

## 部署

執行 `bun run build` 後，將 `dist/` 部署到支援靜態網站的平台即可。頁面內容提到 Zeabur，但此專案目前未包含 Zeabur 或其他平台的專屬部署設定。

## 常見問題

### 開啟頁面後沒有動畫或 3D 效果

請確認瀏覽器可以連到 `cdnjs.cloudflare.com`，因為 Three.js 與 p5.js 是由 CDN 載入；另外也請確認瀏覽器未停用 JavaScript。

### 字體顯示與預期不同

頁面使用 Google Fonts。若外部字體載入失敗，瀏覽器會改用系統 sans-serif 字體，視覺效果會略有差異。

### 可以改用 npm 或 pnpm 嗎？

`package.json` 的 scripts 本身也可由其他套件管理器執行，但專案目前的鎖定檔是 `bun.lock`，因此建議優先使用 Bun，以維持一致的相依解析結果。
