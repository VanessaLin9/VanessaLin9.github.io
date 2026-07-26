# VanessaLin9.github.io

Vanessa Lin 的雙語個人網站（繁中 `/`、英文 `/en/`），以橫向投影片呈現介紹、經歷與 Selected Work。

線上：https://vanessalin9.github.io/

## 技術棧

- Vite 6 + React 19
- Tailwind CSS 4
- Motion（動畫）
- Lucide React（圖示）
- GitHub Pages（`main` push 自動部署）

## 本機開發

```bash
npm install
npm run dev
```

| 指令 | 說明 |
|------|------|
| `npm run dev` | 本機開發伺服器 |
| `npm run build` | 建置到 `dist/`（含 `/` 與 `/en/`） |
| `npm run preview` | 預覽建置結果 |

## 專案地圖（找程式用）

修功能時優先對照這裡，再進檔案開頭的功能註解。

| 你要找的東西 | 位置 |
|--------------|------|
| 幾乎全部 UI / 互動邏輯 | `src/App.jsx` |
| 全站樣式與 RWD | `src/index.css` |
| React 進入點 | `src/main.jsx` |
| 繁中 / 英文靜態入口與 OG meta | `index.html`、`en/index.html` |
| 多入口建置 | `vite.config.js` |
| 部署流程 | `.github/workflows/deploy.yml` |
| 社群分享圖 | `public/og-card.png` |

### `App.jsx` 內功能對照

| 功能 | 關鍵字 / 區塊 |
|------|----------------|
| 雙語文案、作品列表、經歷 | `localeContent` |
| 語系路徑與 URL | `getLocaleFromLocation`、`getLocalePath` |
| OG / title / hreflang | `updateMetaTag`、`updateLinkTag`、語系 `useEffect` |
| 投影片切換（滾輪 / 鍵盤 / 觸控） | `useSlideNavigation` |
| 頂部列、社群、語系按鈕 | `topbar`、`socialLinks`、`locale-switch` |
| 各投影片 UI | `slide.id === "intro" \| "about" \| "work" \| "strengths" \| "projects"` |
| Selected Work 軌道與詳情 | `orbit-stage`、`activeProjectId`、`handleOrbitMove` |
| 底部進度與前後頁 | `hud` |

投影片順序：`intro` → `about` → `work` → `strengths` → `projects`

### `index.css` 內樣式對照

| 區塊 | class / 區段 |
|------|----------------|
| 色彩 token | `:root` |
| 頂部列 | `.topbar*`、`.locale-*`、`.social-*` |
| 投影片軌道 | `.viewport`、`.slides`、`.slide*` |
| 各頁版面 | `.intro-*`、`.story-*`、`.work-*`、`.projects-*`、`.orbit-*` |
| 底部 HUD | `.hud`、`.progress`、`.slide-dot` |
| 窄螢幕垂直捲動 | `@media (max-width: 1100px)` |

## 語系行為

- `/` → 繁中；`/en/` → 英文
- 切換語系會更新 URL、`localStorage`（`site-locale`）、document title / meta / OG
- 內容來源：`src/App.jsx` 的 `localeContent.zh` / `localeContent.en`

## 部署

- Workflow：push 到 `main` 時 `npm ci` → `npm run build` → 上傳 `dist/` 到 GitHub Pages
- 也可在 Actions 手動觸發 `workflow_dispatch`

## 註解慣例

程式註解偏向**功能性說明**（這段負責什麼、從哪找），方便人類與 agent 快速定位。

- 檔案開頭：功能地圖
- 重要 function / 區塊：一句說明用途
- 不寫 PR 流水帳，也不複述顯而易見的程式碼

若功能有變動，請同步更新本 README 的「專案地圖」與相關檔案開頭註解。

## 其他

- `docs/` 為面試 talk track 等私人筆記，已在 `.gitignore`，不會進版控。
