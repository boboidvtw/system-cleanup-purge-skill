---
name: system-cleanup-purge
description: 徹底清除指定專案在系統中留下的所有檔案、程式碼、對話歷史與長期記憶 (Zero-Trace Cleanup)。
---

# 系統與記憶體徹底清理指南 (System & Memory Purge)

當使用者要求徹底刪除某個特定服務、工具或專案 (例如：不再維護的 Agent 專案、受污染的代碼) 時，AI 必須執行全方位的清理，確保不留下任何孤立檔案、日誌 (Logs)，或長期干擾判斷的「過時記憶」。

請嚴格遵循以下清理框架，並確保在執行刪除前列出清單供使用者或系統備查。

## 1. 定義目標關鍵字
確定要清理的目標關鍵字或專案名稱（例如 `ironclaw`, `openclaw`）。這些關鍵字將用於全系統掃描與搜尋。

## 2. 徹底清理檔案系統 (File System Cleanup)

請使用終端機工具 (Windows 下為 `Get-ChildItem` PowerShell 語法，Mac/Linux 下為 `find`) 進行全面搜尋。

### a. 專案本體與執行檔
- **原始碼目錄**: 下列路徑的同名或相關目錄
  - `~/.gemini/antigravity/scratch/`
  - `~/.gemini/scratch/`
- **技能目錄**:
  - `~/.gemini/antigravity/skills/` 中相關名稱的資料夾。
- **配置與二進位檔案**:
  - 用戶根目錄下的設定夾 (例如 `~/.project_name/`)
  - 編譯的二進位檔 (例如 Windows 下的 `~/.cargo/bin/*.exe` 或系統環境變數下的對應檔案)
  - 散落根目錄的日誌檔 (例如 `~/*.log`)

### b. 終止刪除操作
使用終端機大量刪除以上確認過的無用檔案或目錄 (推薦使用 `Remove-Item -Recurse -Force` 或 `rm -rf`)。

## 3. 徹底清理 AI 脈絡與記憶體 (Context & Memory Purge)

這是最重要的一步，防止未來的 LLM 透過讀取長期記憶又回憶起已經被捨棄的資訊。

### a. Brain 對話紀錄 (Brain Logs)
- **路徑**: `~/.gemini/antigravity/brain/`
- **動作**: 搜尋所有包含該關鍵字的隨機 GUID 資料夾（可透過裡面的 `*.json` 或 `*.txt` 檔案進行比對）。只要確定該次對話主軸都是該專案，或擁有該專案的大量 DOM 截圖，整個對話目錄都可以完全刪除。

### b. Code Tracker (追蹤檔)
- **路徑**: `~/.gemini/antigravity/code_tracker/`
- **動作**: 刪除追蹤過此專案的 `*.json` 與相關追蹤紀錄檔案。

### c. 系統長期記憶 (Persistent Memory & Evolution)
- **主要路徑**: 
  - `~/.gemini/.gemini/memory/`
  - `~/.gemini/memory/`
- **處理原則 - 替換而非刪除 (Replace & Edit)**:
  - 許多長期記憶檔（例如 `local_model_memory.md`, `reflections.md`, `HEARTBEAT.md`, `corrections.md` 等）包含多個專案資訊，**不可以直接刪除整個檔案**。
  - **必須使用檔案替換/編輯工具 (`replace_file_content` 或 `multi_replace_file_content`)**，精準移除檔案內容中提及目標關鍵字的那一行或區塊，保留檔案的其他結構。
  - **分類日誌**: 對於 `journal/daily` 目錄下那些「整篇都在寫這個專案」的日報 md 檔案，可以全檔刪除。而只有部分記錄的日誌，則刪除對應的重點條目。
  - **歷史帳本**: 如果發現諸如 `history/repo_analyzed_ledger.json` 記錄了該 Repo，將其對應的 JSON 物件從陣列中安全剃除。

## 4. 驗證與回查 (Final Verification)

結束操作前，務必使用高效率的字串搜尋工具（推薦 `grep_search` 工具）快速驗證核心目錄：

1. `grep_search` `~/.gemini/.gemini/memory/` 關鍵字
2. `grep_search` `~/.gemini/memory/` 關鍵字
3. PowerShell: `Test-Path` 確認主要配置目錄已不存在。

確保系統顯示為 "No results found" 或回傳空值，確保記憶體已完全淨空，並回報用戶清理完成。
