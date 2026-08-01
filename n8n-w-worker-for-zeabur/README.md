# n8n v2 with Worker & Task Runners — Zeabur Template

為 nocode 用戶設計的 **n8n v2** 一鍵部署模板，配備獨立 Worker 與外部 Task Runner，適合生產環境使用。

[![Deploy on Zeabur](https://zeabur.com/button.svg)](https://seafoodholdhand.com/recommends/zeabur-n8n-w-worker-template/)

## 模板連結
[Zeabur n8n Worker Template](https://seafoodholdhand.com/recommends/zeabur-n8n-w-worker-template/)

## 服務架構（6 個服務）

| Service | Image | 角色 |
|---------|-------|------|
| PostgreSQL | `postgres:18` | 資料庫 |
| Redis | `redis:7-alpine` | 佇列（BullMQ） |
| N8N | `n8nio/n8n:stable` | 主實例（`domainKey: PUBLIC_DOMAIN`） |
| Worker | `n8nio/n8n:stable`（`n8n worker`） | 背景任務處理 |
| N8N-Runners | `n8nio/runners:stable` | 主實例專用的外部任務執行器 |
| Worker-Runners | `n8nio/runners:stable` | Worker 專用的外部任務執行器 |

## 為什麼用外部 Task Runner？

此模板採用 **外部 Task Runner** — n8n 官方推薦的生產環境設定，Code 節點中的程式碼會在隔離容器中執行：

- **🔒 增強安全性**：程式碼與主 N8N 實例完全隔離
- **⚡ 更佳性能**：可依工作負載獨立擴展
- **🔄 自動關閉**：閒置 15 秒自動關閉以節省資源
- **📊 生產就緒**：符合 n8n 官方 docker-compose 最佳實踐

每個 n8n 實例有**自己專屬的 Runner**（`N8N-Runners` 連 `http://N8N:5679`、`Worker-Runners` 連 `http://Worker:5679`），這是最新架構修正後的正確做法。

## 關於環境變數

此模板啟用了重要的環境變數以確保正確運作：

- `N8N_RUNNERS_MODE=external`：使用外部 Task Runner 容器（生產環境推薦）而非內部子進程
- `EXECUTIONS_MODE=queue`：透過 Redis 使用 Bull 佇列
- `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS=true`：為未來版本做準備（手動執行將由 Worker 處理）
- `N8N_ENCRYPTION_KEY` 與 Task Runner 認證 Token 均**自動生成**，並在服務之間自動共用 — 無需手動設定

> 🔒 **安全提示**：`N8N_ENCRYPTION_KEY` 不會顯示在部署說明中（持有它即可解密所有工作流程憑證）。如有需要，可在 Zeabur Dashboard → N8N 服務 → 環境變數中找到。

## 使用方法

1. 點擊上方按鈕或[這裡](https://seafoodholdhand.com/recommends/zeabur-n8n-w-worker-template/)部署到 Zeabur
2. 只需填寫一個網域，其餘全部自動生成
3. 開始用 n8n 自動化你的工作流程！

## 更新日誌

完整更新日誌維護在模板 YAML 內的 `spec.readme`（含多語言版本），此處僅列出重點：

- **2026-07-31**：新增 healthCheck（等待相依服務就緒）；PostgreSQL 升級至 18；加密金鑰不再顯示於部署說明
- **2026-03-23**：修正 `dependencies` 位置（移至服務層級）；移除已棄用的 `N8N_RUNNERS_ENABLED`；拆分 `N8N-Runners` / `Worker-Runners`
- **2025-03-17**：修正 `N8N_ENCRYPTION_KEY` 在主實例與 Worker 之間不匹配的問題

了解更多關於 Task Runner：https://docs.n8n.io/hosting/configuration/task-runners/

## 關於作者

我是一個 nocode 的普通用家，請多多指教。有空來我網站看看 [SEAFOODHOLDHAND 史佛浩恒](https://seafoodholdhand.com)

## 反饋與改進

如在 Deploy 時遇到任何問題，可以到 Github issue 告訴我，我會盡力解決：
https://github.com/glasschan/seafoodholdhand-zeabur-templates

## 許可證

本項目採用 MIT 許可證 - 詳情請參閱 LICENSE 文件
