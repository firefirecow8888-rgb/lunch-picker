# AGENTS.md — 公司午餐吃什麼（互動抽籤神器）

本文件旨在為開發者與 AI 程式碼助理（AI Coding Agents）提供此專案的架構概覽、核心邏輯說明、品質檢查清單以及 Git 自動化推送規範，確保在後續功能擴充或維護時能維持程式碼品質與部署一致性。

## 1. 專案概述 (Project Overview)

* **專案名稱**：公司午餐吃什麼？（每日美食大轉盤）
* **核心目標**：透過互動式的幸運轉盤與拉霸機動畫，搭配智慧防重複與名單管理機制，協助辦公室團隊快速決定每日午餐。
* **技術架構**：
  * **純前端單一檔案架構（Zero-Build Single-File App）**：所有 HTML、CSS 與 JavaScript 皆整合於 `index.html`（或 `lunch-picker.html`）中，無需建置工具（Vite/Webpack）或後端伺服器即可直接在任何現代瀏覽器運行。
  * **外部 CDN 依賴**：
    * `Tailwind CSS`（透過 `cdn.tailwindcss.com` 載入，並於 `<script>` 內自訂 `cream`、`warmOrange`、`chiliRed` 等暖色系主題色票）。
    * `Google Fonts`（載入 `Noto Sans TC` 與 `Fredoka` 字體）。
    * `Canvas Confetti`（用於中獎時的彩帶噴發慶祝特效）。
  * **原生 Web API**：
    * `HTML5 Canvas API`（繪製高解析度 Retina 轉盤與直書文字）。
    * `Web Audio API`（`SoundFX` 類別，即時合成轉盤撥動音效與中獎和弦，無需外部音訊檔案）。
    * `LocalStorage API`（本地持久化儲存店家清單、歷史紀錄與使用者偏好設定）。

## 2. 檔案結構與功能模組

在修改核心網頁檔案時，請依循既有的邏輯區塊進行調整：

1. **狀態管理 (`state` 與 `LocalStorage`)**：
   * `STORAGE_KEY_FOODS` / `STORAGE_KEY_HISTORY` / `STORAGE_KEY_SETTINGS`：分別儲存餐點清單、抽籤歷史紀錄（最多保留 20 筆）與開關設定。
   * `getEligibleFoods()`：核心篩選函式，根據「是否勾選 (`active`)」、「目前分類 (`selectedCategory`)」以及「是否排除最近 3 天吃過 (`excludeRecent`)」動態計算可參與抽籤的候選名單。
2. **Canvas 轉盤繪製引擎 (`drawWheel()`)**：
   * 支援 `window.devicePixelRatio` 高解析度縮放。
   * **直書文字規範**：轉盤文字採用由外緣朝向圓心垂直排列（`ctx.rotate(Math.PI / 2)`），並使用 `Array.from()` 正確切分中英文字元與 Emoji，動態計算字級並避開中央的「開抽！」按鈕安全半徑。
3. **抽籤動畫引擎 (`startDraw()`)**：
   * **轉盤模式 (`animateWheelSpin`)**：使用 `requestAnimationFrame` 搭配 Ease-out 減速曲線（指數 `4.2`），並在指針跨越扇形邊界時觸發 `sfx.playTick()`。
   * **拉霸機模式 (`animateSlotSpin`)**：透過遞增延遲的 `setTimeout` 模擬滾動減速效果。
4. **資料分享與匯入 (`openShareModal` / `importShareData`)**：
   * 支援標準 JSON 陣列格式匯入，亦具備純文字容錯解析（每行視為一間店名，預設歸類為「中式」）。

## 3. 開發與修改準則 (Coding Guidelines for Agents)

1. **維持單一檔案結構**：除非使用者明確要求拆分檔案，否則所有樣式與腳本更新都應直接寫入單一 HTML 檔案（建議命名為 `index.html` 以相容 GitHub Pages），保持「下載即用」的零依賴特性。
2. **UI 設計一致性**：
   * 延續高食慾感的暖色調視覺風格（底色 `#FFFDF7`、主色 `warmOrange` `#F97316`、強調色 `chiliRed` `#EF4444`）。
   * **禁止使用原生 `alert()` 或 `confirm()`**：所有提示或確認操作皆須透過內建的 `showDialog()` 或 `showConfirm()` 彈出視窗元件呈現。
3. **安全性與防呆**：
   * 任何渲染至 DOM 的使用者輸入（如新增店名、歷史紀錄）**必須**經過 `escapeHTML()` 函式過濾，防止 XSS 攻擊。
   * 在進行 Canvas 繪圖或清單計算時，需妥善處理「候選名單為 0 家」或「僅剩 1 家」的邊界條件（Edge Cases）。
4. **語言與在地化**：
   * 介面文案、註解與預設資料皆使用繁體中文（台灣慣用語）。

## 4. 任務完成後自動檢查規範 (Post-Task Self-Check)

AI 程式碼助理在完成任何程式碼修改後，**必須**執行以下自我檢查，確認全數通過後方可進入 Git 提交階段：

1. **語法與標籤完整性檢查**：
   * 確認所有 HTML 標籤（特別是 `<script>`、`<style>` 與 Modal 區塊）皆正確閉合，無遺漏引號或括號。
   * 若本機環境具備 `node`，可透過擷取 `<script>` 區塊或使用靜態檢查工具確認 JavaScript 無語法錯誤（SyntaxError）。
2. **核心功能回歸確認**：
   * 確認 `drawWheel()` 的直書文字旋轉角度與安全半徑計算未被破壞。
   * 確認 `localStorage` 讀寫與「排除最近 3 天」過濾邏輯運作正常。
3. **敏感資訊檢查**：
   * 確認程式碼中未寫死任何 API Key、個人 Token 或公司內部機密資訊。

## 5. Git 自動化提交與推送規範 (Auto Git Commit & Push SOP)

當上述「任務完成後自動檢查規範」全數通過，且目前工作目錄位於有效的 Git 倉庫中時，具備終端機執行權限的 AI 助理應自動執行以下步驟將變更同步至 GitHub：

1. **檢視變更狀態**：
   ```bash
   git status
   ```
   確認僅包含預期的專案檔案（如 `index.html`、`AGENTS.md`、`.github/workflows/deploy.yml`），無多餘的暫存檔（如 `.DS_Store`）。
2. **加入暫存區並產生語意化提交訊息（Conventional Commits）**：
   ```bash
   git add .
   git commit -m "<type>: <簡短繁體中文變更說明>"
   ```
   * `<type>` 規範：`feat`（新功能）、`fix`（修復 Bug）、`style`（樣式/UI 調整）、`docs`（文件更新，如 `AGENTS.md`）、`chore`（設定檔或自動化腳本調整）。
3. **推送至遠端預設分支**：
   ```bash
   git push origin HEAD
   ```
4. **異常處理**：
   * 若執行 `git push` 時遇到權限不足、尚未設定 `remote origin` 或遠端有衝突（non-fast-forward），**不可強制覆蓋（禁止使用 `git push --force`）**，應立即停止並向使用者回報錯誤訊息與建議解決指令。