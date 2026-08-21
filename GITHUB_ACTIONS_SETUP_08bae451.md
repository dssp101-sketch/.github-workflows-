# 台股 AI Agent - GitHub Actions 自動發送設定

## 功能說明
使用 GitHub Actions 每天早上 8:00 (台灣時間) 自動執行股票分析並發送報告到你的信箱。

## 設定步驟

### 1. 建立 GitHub 倉庫
1. 到 [GitHub](https://github.com) 建立一個新的倉庫
2. 倉庫名稱建議：`tw-stock-agent`
3. 設為 Public 或 Private 都可以

### 2. 上傳 Workflow 文件
將 `.github/workflows/daily-report.yml` 文件推送到你的 GitHub 倉庫：

```bash
# 初始化 git
git init
git add .github/
git commit -m "Add GitHub Actions workflow"
git branch -M main
git remote add origin https://github.com/你的帳號/tw-stock-agent.git
git push -u origin main
```

### 3. 設定 GitHub Secrets
1. 到你的 GitHub 倉庫頁面
2. 點擊 **Settings** → **Secrets and variables** → **Actions**
3. 點擊 **New repository secret**
4. 設定以下 secrets：
   - **Name**: `RECIPIENT_EMAIL`
   - **Value**: 你的 email（例如：`your-email@gmail.com`）

### 4. 啟用 GitHub Actions
1. 到倉庫頁面點擊 **Actions** 分頁
2. 如果看到提示，點擊 **I understand my workflows, go ahead and enable them**
3. 確認 workflow 已啟用

### 5. 測試手動觸發
1. 到 **Actions** 分頁
2. 選擇 **Daily Stock Report**
3. 點擊 **Run workflow**
4. 選擇 branch 並點擊 **Run workflow**
5. 等待執行完成，檢查信箱是否收到報告

## 排程時間說明
- Workflow 設定為 UTC 0:00 執行
- 對應台灣時間 (UTC+8) 為早上 8:00
- 如果需要調整時間，修改 `.github/workflows/daily-report.yml` 中的 `cron` 設定

## 常見問題

### Q: 為什麼沒有收到報告？
A: 請檢查：
1. GitHub Actions 是否成功執行（到 Actions 分頁查看）
2. 股票追蹤清單是否為空（先到網站加入股票）
3. Email 設定是否正確

### Q: 如何修改發送時間？
A: 修改 `daily-report.yml` 中的 cron 設定：
- `0 0 * * *` = UTC 0:00 = 台灣 8:00
- `0 1 * * *` = UTC 1:00 = 台灣 9:00
- `30 23 * * *` = UTC 23:30 = 台灣 7:30

### Q: 如何發送到多個 email？
A: 目前系統只支援單一 email，如需發送到多個信箱，可以：
1. 使用 email 群組功能
2. 或者建立多個 GitHub Secrets，修改 workflow 發送多次

### Q: GitHub Actions 免費額度夠用嗎？
A: GitHub 免費帳戶每月有 2,000 分鐘的 Actions 使用額度，每天執行一次約需 1 分鐘，絕對夠用。

## 進階設定

### 自訂股票清單
如果需要為不同用戶發送不同股票清單，可以：
1. 建立多個 GitHub Secrets（例如：`USER1_EMAIL`, `USER2_EMAIL`）
2. 修改 workflow 使用 matrix strategy 發送多次

### 錯誤通知
可以加入失敗時的通知：
```yaml
- name: Notify on failure
  if: failure()
  uses: actions/github-script@v6
  with:
    script: |
      github.rest.issues.create({
        owner: context.repo.owner,
        repo: context.repo.repo,
        title: 'Stock Report Failed',
        body: 'Daily stock report failed to send'
      })
```

## 技術支援
如有問題，請檢查：
1. GitHub Actions 執行日誌
2. 網站訪問記錄
3. 資料庫狀態
