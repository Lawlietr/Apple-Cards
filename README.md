# 🍎 果園筆記 — LLM 模型比較專案

> 同一份提示詞，不同模型，比較產出品質。
>
> 儲存庫根目錄同時託管公開預覽網站（GitHub Pages）：所有模型的卡片可以在同一頁面並排比較。
> 線上網址：<https://lawlietr.github.io/Apple-Cards/>

## 專案結構

```
apple-cards/
├── README.md              ← 你現在讀的檔案
├── AGENTS.md              ← 任務規格書（給 agent 看的提示詞與規範）
├── index.html             ← 網站首頁（GitHub Pages）
├── style.css              ← 網站樣式（日夜主題）
├── i18n.js                ← 網站介面文字（多語言擴充點）
├── models.js              ← 模型清單（驅動網站篩選鈕與預覽網格）
├── main.js                ← 網站邏輯（主題、語言、篩選、渲染）
├── llms.txt               ← 給 AI bot 的網站說明
├── .nojekyll              ← GitHub Pages 靜態發布
├── Gemma/
│   ├── Gemma4-12B/
│   └── HauhauCS-Gemma-4-26B-A4B/
├── Gemini/
│   └── Gemini-3.7_Flash/
├── OpenAI/
│   ├── GPT-OSS-20B/
│   └── GPT-5.6_sol/
│       ├── xhigh.html       ← effort: xhigh
│       └── high.html        ← effort: high
├── Qwen/
│   ├── Cyber-Tiel-Coder/
│   │   └── index.html     ← 模型產出
│   ├── Kwaipilot_KAT-Coder-V2.5-Dev/
│   ├── Qwen-3.5-9B/
│   ├── Qwen3.6-35B-think/
│   │   ├── index.html     ← 模型產出
│   │   └── notes.md       ← 測試環境與觀察
│   └── Qwen3.8-27B/       ← 同一模型不同 reasoning effort
│       ├── xhigh.html     ← effort: xhigh
│       └── medium.html    ← effort: medium
├── LiquidAI/
│   └── LFM2.5-2.6B/
│       └── apple-benefits-card.html
├── OpenBMB/
│   └── Sharp-MiniCPM5-2B-GGUF/
├── ThinkingMachines/
│   └── Inkling-2-Mini/
└── ...
```

## 使用方式

1. 將 `AGENTS.md` 中的提示詞與規範提供給模型
2. 將模型產出的 `index.html` 放入對應 `{模型家族}/{具體變體}/` 資料夾
3. 在該資料夾內建立 `notes.md` 記錄測試環境參數
4. 在 `models.js` **末尾** append 一列（帶 `added` 加入日期），新模型會自動排在網站最上層
5. 預覽：瀏覽器開啟網站首頁 `index.html`（或直接開啟該模型的卡片檔案）

## 已測試模型

> 排序規則：**最新加入的排在最上層**（依 `models.js` 的 `added` 欄位倒序）。
> 完整且正確的清單以 [`models.js`](./models.js) 為準，本表需與其保持一致。

| 加入日期 | 模型家族 | 具體變體 | 檔案 |
|---------|---------|---------|------|
| 2026-12-05 | Qwen | Qwen4-35B-A3B（reasoning effort: xhigh） | `Qwen/Qwen4-35B-A3B/UD-IQ4-XS/xhigh/apple-card.html` |
| 2026-12-05 | Qwen | Qwen4-35B-A3B（reasoning effort: high） | `Qwen/Qwen4-35B-A3B/UD-IQ4-XS/high/apple-card.html` |
| 2026-11-23 | ThinkingMachines | Inkling-2-Mini | `ThinkingMachines/Inkling-2-Mini/index.html` |
| 2026-10-07 | Qwen | Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S.gguf | `Qwen/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S.gguf/index.html` |
| 2026-10-01 | OpenBMB | Sharp-MiniCPM5-2B-GGUF | `OpenBMB/Sharp-MiniCPM5-2B-GGUF/index.html` |
| 2026-09-13 | Qwen | Cyber-Tiel-Coder | `Qwen/Cyber-Tiel-Coder/index.html` |
| 2026-08-25 | Gemini | Gemini-3.7_Flash | `Gemini/Gemini-3.7_Flash/index.html` |
| 2026-08-25 | OpenAI | GPT-5.6_sol（reasoning effort: xhigh） | `OpenAI/GPT-5.6_sol/xhigh.html` |
| 2026-08-25 | OpenAI | GPT-5.6_sol（reasoning effort: high） | `OpenAI/GPT-5.6_sol/high.html` |
| 2026-08-20 | Gemma | Gemma4-12B | `Gemma/Gemma4-12B/index.html` |
| 2026-08-20 | Gemma | HauhauCS-Gemma-4-26B-A4B | `Gemma/HauhauCS-Gemma-4-26B-A4B/index.html` |
| 2026-08-20 | Qwen | Kwaipilot_KAT-Coder-V2.5-Dev | `Qwen/Kwaipilot_KAT-Coder-V2.5-Dev/index.html` |
| 2026-08-20 | Qwen | Qwen-3.5-9B | `Qwen/Qwen-3.5-9B/index.html` |
| 2026-08-20 | Qwen | Qwen3.6-35B-think | `Qwen/Qwen3.6-35B-think/index.html` |
| 2026-08-20 | Qwen | Qwen3.8-27B（reasoning effort: xhigh） | `Qwen/Qwen3.8-27B/xhigh.html` |
| 2026-08-20 | Qwen | Qwen3.8-27B（reasoning effort: medium） | `Qwen/Qwen3.8-27B/medium.html` |
| 2026-08-19 | OpenAI | GPT-OSS-20B | `OpenAI/GPT-OSS-20B/index.html` |
| 2026-08-19 | LiquidAI | LFM2.5-2.6B | `LiquidAI/LFM2.5-2.6B/apple-benefits-card.html` |

## 排序規則

網站一律**新成果置頂**，規則由 `models.js` + `main.js` 共同保證：

1. `models.js` 的陣列**只 append、不手動重排**，保持加入時間順序。
2. 每一列必須帶 `added: "YYYY-MM-DD"`（加入 repo 的日期，即當天日期）。
3. `main.js` 的 `orderRegistry()` 依 `added` **倒序**排序後才渲染；
   缺 `added` 的列會落到最後。
   **同日期者的 tie-break**：保持書寫順序（即當天 append 的先後）；
   同一模型的 effort 變體必須較強的寫在前面（xhigh → high → medium），變體才會相鄰。
4. 因此**不需**為了排序去改 `models.js` 的列序，也不需改 `main.js`。
5. 本檔「已測試模型」表格與 `llms.txt` 的「Available cards」表格
   必須同步為**最新的在前**，並帶「加入日期」欄位。
6. 家族篩選鈕的家族順序由排序後的清單推導，不需手動維護。
   左側導航欄的**家族名稱**則採 0-9 → A-Z 字母序（方便按名稱查找），
   但家族**內**的模型仍為最新的在前。

## 公開網站（GitHub Pages）

網站位於 repo 根目錄，發布步驟：

1. 將此 repo push 到 GitHub
2. Settings → Pages → Source 選 **Deploy from a branch**，branch 選 `main`、folder 選 `/ (root)`
3. 上線網址：`https://lawlietr.github.io/Apple-Cards/`

網站功能：日夜主題（手動切換後瀏覽器會記住）、左側模型導航欄（家族按 0-9 → A-Z 排列、家族內按加入日期最新在前；按廠商分組、點開下拉模型、點擊快速跳到對應卡片；僅供導覽，不做篩選與比較）、按模型家族篩選、以 iframe 即時預覽每張卡片、初次只載入前幾張（按「Load more」載入其餘）、勾選 2–4 張卡片可並排比較。

## 新增模型

1. 卡片檔放入 `{模型家族}/{具體變體}/`
2. `models.js` **末尾** append 一列：`{ family, variant, effort?, file, added }`
   - `added`（**必要**）：加入日期 `"YYYY-MM-DD"`，網站排序依此欄位（見上方「排序規則」）
   - `notes`（選填）：短字串陣列，會以小標籤顯示在模型名稱旁，
     適合放執行參數與量化資訊，例如：
     `notes: ["llama.cpp", "Q4_K_M", "ctx 4096"]`
3. 同步更新本檔「已測試模型」表格與 `llms.txt` 的表格，**最新的列排在最上層**

## 新增語言

目前支援：英文（`en`）、繁體中文（`zh-TW`）。介面文字集中在 `i18n.js`，要再加語言：

1. `I18N` 中新增該語言物件（key 照 `en` 抄，缺漏的 key 會自動 fallback 到英文）
2. `SUPPORTED_LANGS` 加一列（`code`、`label`、`short`、`match`）
   —— `short` 是右上角語言按鈕上的 2–3 字代碼徽章（如 `EN`、`中文`），
   **不要用旗標 emoji**：旗標是國家不是語言，且 Windows Chrome 會把它渲染成純字母。

語言徽章、下拉選單、自動偵測與記憶全部讀 `SUPPORTED_LANGS`，不需改其他程式碼
（但少了 `short` 徽章會顯示成大写語言碼）。右上角的控件看起來是 icon 按鈕，
底層其實是透明的原生 `<select>`，因此鍵盤操作與行動裝置的原生選單仍然可用。

## 提示詞規範

請參閱 [`AGENTS.md`](./AGENTS.md)
