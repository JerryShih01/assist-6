# PharmaCare AI - 藥學諮詢網站

這是一個基於 React 和 Vite 構建的 AI 藥學諮詢網站，使用 Google Gemini API 提供智能問答服務。

## 功能特色

- **AI 藥師諮詢**：24小時即時回答藥物與健康問題。
- **專業介面**：醫療級設計，簡潔易用。
- **響應式設計**：支援手機、平板與電腦瀏覽。

## 部署至 GitHub 與 Vercel

本專案已準備好部署至 GitHub 並透過 Vercel 發佈。請按照以下步驟操作：

### 1. 推送至 GitHub

首先，將專案推送到您的 GitHub 儲存庫：

```bash
# 初始化 git
git init

# 加入所有檔案
git add .

# 提交更改
git commit -m "Initial commit"

# 連結到您的 GitHub 儲存庫 (請替換為您的儲存庫 URL)
git remote add origin https://github.com/您的用戶名/您的儲存庫名稱.git

# 推送代碼
git push -u origin main
```

### 2. 在 Vercel 上部署

1. 登入 [Vercel](https://vercel.com)。
2. 點擊 **"Add New..."** -> **"Project"**。
3. 選擇 **"Import"** 您剛才推送的 GitHub 儲存庫。
4. 在 **"Configure Project"** 頁面：
   - **Framework Preset**: 選擇 `Vite`。
   - **Root Directory**: 保持預設 `./`。
   - **Build Command**: 保持預設 `npm run build`。
   - **Output Directory**: 保持預設 `dist`。
   - **Install Command**: 保持預設 `npm install`。

### 3. 設定環境變數 (重要！)

在 Vercel 的 **"Environment Variables"** 區塊中，新增以下變數：

- **Name**: `GEMINI_API_KEY`
- **Value**: 您的 Google Gemini API 金鑰

> **注意**：您可以在 [Google AI Studio](https://aistudio.google.com/) 獲取 API 金鑰。

5. 點擊 **"Deploy"**。

### 4. 完成

部署完成後，Vercel 會提供一個網址 (例如 `https://your-project.vercel.app`)，您就可以開始使用了！

## 本地開發

如果您想在本地運行專案：

1. 克隆儲存庫：
   ```bash
   git clone https://github.com/您的用戶名/您的儲存庫名稱.git
   ```
2. 安裝依賴：
   ```bash
   npm install
   ```
3. 建立 `.env` 檔案並填入 API 金鑰：
   ```env
   GEMINI_API_KEY=您的_API_KEY
   ```
4. 啟動開發伺服器：
   ```bash
   npm run dev
   ```

## 技術棧

- React 19
- Vite
- Tailwind CSS v4
- Google Gemini API (@google/genai)
- Lucide React (圖標)
