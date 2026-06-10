<p align="center">
  <img src="logo.jpg" alt="AgentFlow Canvas Logo" width="120" height="120" />
</p>

<h1 align="center">AgentFlow Canvas</h1>

<p align="center">
  <strong>AI Agent 工作流程視覺編排引擎</strong><br/>
  零依賴、純瀏覽器端的 AI Agent 工作流程視覺化建構工具
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-v1.0.0-blue" alt="Version" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License" />
  <img src="https://img.shields.io/badge/zero--dependencies-✓-success" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/browser-Chrome%20%7C%20Firefox%20%7C%20Safari%20%7C%20Edge-orange" alt="Browser Support" />
</p>

<p align="center">
  <a href="./README.md">简体中文</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.zh-TW.md">繁體中文</a>
</p>

---

## 🎉 專案介紹

**AgentFlow Canvas** 是一款零依賴、純瀏覽器端的 AI Agent 工作流程視覺編排引擎。透過直觀的拖曳操作，即可快速建構複雜的 AI Agent 工作流程，支援即時模擬執行、多格式匯出，開箱即用。

### 靈感來源

本專案靈感來源於 GitHub Trending 上的熱門 AI Agent 工具生態（如 agent-skills、superpowers、hermes-agent 等），旨在為 AI Agent 工作流程設計提供一個輕量級、零門檻的視覺編排工具。

## ✨ 核心特性

- 🎨 **12 種節點類型** — Agent、Tool、LLM、Condition、Transform、Input、Output、Memory、HTTP、Code、Merge、Delay
- 🖱️ **拖曳建立** — 從側邊欄拖曳節點到畫布，支援網格對齊
- 🔗 **視覺連線** — 貝茲曲線連接，連接埠自動吸附
- 📋 **5 套內建模板** — 基礎對話、RAG 管線、多Agent協作、工具呼叫、資料處理
- ▶️ **即時模擬** — 動畫展示工作流程執行過程
- 📤 **多格式匯出** — JSON / Mermaid / PNG
- 📥 **JSON 匯入** — 載入已儲存的工作流程
- 🌙 **暗色/亮色主題** — 一鍵切換
- ↩️ **撤銷/重做** — 50 步歷史記錄
- 🗺️ **小地圖導航** — 全域檢視快速定位
- 🔍 **縮放與平移** — 滑鼠滾輪縮放，拖曳平移
- 💾 **自動儲存** — localStorage 持久化
- 📦 **零依賴** — 單一 HTML 檔案，瀏覽器直接開啟

## 🚀 快速開始

### 方式一：直接開啟（最簡單）

雙擊 `index.html` 檔案，即可在瀏覽器中使用。

### 方式二：本地伺服器（推薦）

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .

# 然後訪問 http://localhost:8080
```

## 📖 詳細使用指南

### 建立工作流程

1. **新增節點** — 從左側面板拖曳節點類型到畫布，或雙擊面板項目快速新增
2. **連接節點** — 從輸出連接埠（右側）拖曳到輸入連接埠（左側）建立連接
3. **設定節點** — 選取節點後在右側屬性面板編輯參數
4. **雙擊節點** — 快速新增下游連接節點

### 節點類型詳解

| 類型 | 圖示 | 說明 | 可設定屬性 |
|------|------|------|------------|
| Agent | 🤖 | AI Agent 節點 | 模型選擇（GPT-4o/Claude 3.5/GLM-5.1/DeepSeek/Qwen/Local LLM）、Temperature、Max Tokens、System Prompt |
| Tool | 🔧 | 函式工具節點 | 工具名稱、描述、逾時時間 |
| LLM | 🧠 | 語言模型推論 | Provider（OpenAI/Anthropic/Google/DeepSeek/ZhipuAI/Ollama）、模型名稱、串流輸出 |
| Condition | 🔀 | 條件分支 | 條件運算式 |
| Transform | 🔄 | 資料轉換 | 操作類型（Extract/Filter/Map/Reduce/Sort/Format JSON/Template）、運算式 |
| Input | 📥 | 工作流程輸入 | 變數名稱、資料類型、預設值 |
| Output | 📤 | 工作流程輸出 | 輸出名稱、格式（JSON/Text/Markdown/HTML） |
| Memory | 💾 | 共享記憶體 | 作用域（workflow/session/global）、鍵名 |
| HTTP | 🌐 | HTTP 請求 | Method、URL、Headers |
| Code | 📝 | 自訂程式碼 | 語言（JavaScript/Python/TypeScript）、程式碼內容 |
| Merge | 🔗 | 合併輸入 | 策略（Concat/Zip/Interleave/First Non-null） |
| Delay | ⏱️ | 延時節點 | 延時時長（ms） |

### 鍵盤快捷鍵

| 按鍵 | 功能 |
|------|------|
| `V` | 選擇工具 |
| `C` | 連接工具 |
| `Space` | 啟動/停止模擬 |
| `Delete` / `Backspace` | 刪除選取元素 |
| `Ctrl+Z` | 撤銷 |
| `Ctrl+Y` | 重做 |
| `Ctrl+S` | 匯出 JSON |
| `Ctrl+A | 全選 |

## 💡 設計思路與迭代規劃

### 設計理念

1. **零依賴原則** — 單一 HTML 檔案包含所有程式碼，無需安裝任何依賴
2. **檔案優先** — 工作流程以 JSON 格式儲存，可版本控制、可分享
3. **Convention over Configuration** — 標準節點類型預設合理預設值
4. **漸進式複雜度** — 從簡單模板開始，逐步建構複雜工作流程

### 迭代規劃

- [ ] **v1.1** — 節點分組/折疊、右鍵選單、搜尋節點
- [ ] **v1.2** — 自訂節點類型、節點模板儲存
- [ ] **v1.3** — 工作流程版本比對、協作編輯（CRDT）
- [ ] **v2.0** — 實際 LLM API 整合、工作流程執行引擎

## 📦 打包與部署指南

### 部署到 GitHub Pages

```bash
git checkout -b gh-pages
git push -u origin gh-pages
# 在倉庫 Settings > Pages 中選擇 gh-pages 分支
```

## 🤝 貢獻指南

歡迎貢獻！請閱讀 [CONTRIBUTING.md](./CONTRIBUTING.md) 了解詳情。

## 📄 開源協議

本專案基於 [MIT License](./LICENSE) 開源。

---

<p align="center">
  Made with ❤️ by AgentFlow Team<br/>
  <sub>Inspired by the AI Agent ecosystem on GitHub Trending</sub>
</p>
