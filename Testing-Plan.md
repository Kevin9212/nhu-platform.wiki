# 測試計畫（Testing Plan）

本文件說明「NHU 二手交易平台」的整體測試策略與計畫，包括測試目標、測試範圍、測試類型、環境、測試資料、缺陷管理與驗收標準。  
This document defines the overall testing strategy and plan for the NHU Second-hand Trading Platform, including objectives, scope, test types, environments, test data, defect management, and acceptance criteria.

---

## 1. 測試目標（Test Objectives）

- 確認系統各項功能符合需求規格（功能正確性）。  
- 確保主要流程（註冊、登入、刊登、搜尋、議價、聊天、訂單、評價）能順利完成。  
- 減少重大錯誤（Crash、500 Error、資料遺失）。  
- 提升使用者體驗（流程順暢、顯示清楚、錯誤訊息友善）。  

The main objectives are to ensure functional correctness, validate critical business flows, reduce severe defects, and improve user experience.

---

## 2. 測試範圍（Test Scope）

### 2.1 納入範圍（In Scope）

- 使用者相關：註冊、登入、登出、會員中心。  
- 商品相關：刊登、編輯、下架、圖片上傳與瀏覽。  
- 搜尋與分類：關鍵字搜尋、分類、價格篩選。  
- 收藏功能：加入收藏、取消收藏、收藏列表。  
- 議價與聊天：建立議價、查看議價、發送／接收訊息。  
- 訂單與評價：產生訂單、更新訂單狀態、撰寫評價。  
- 通知功能：未讀通知、已讀處理、導向相關頁面。  

All main user-facing modules and critical flows are considered in-scope.

### 2.2 排除範圍（Out of Scope）

- 大規模壓力測試與正式的負載測試（如需可在未來擴充）。  
- 正式金流串接（若目前專題不涉及實際金流）。  
- 多語系切換、行動裝置專屬 APP（如尚未實作）。  

---

## 3. 測試類型與層級（Test Types & Levels）

本專案測試主要分為下列層級：  
Testing for this project will be organized across the following levels:

1. 單元測試（Unit Test）  
2. 功能／整合測試（Feature / Integration Test）  
3. 端對端測試（End-to-End / Manual Scenario Test）  
4. 使用性測試（Usability Test）  
5. 簡易效能測試（Basic Performance Checks）  
6. 安全性基本檢查（Basic Security Checks）

### 3.1 單元測試（Unit Test）

- 對單一 function 或 Model 邏輯進行測試。  
- 例如：價格計算、狀態轉換、驗證規則。  

Example: validation rules, status transitions (e.g., order status from pending to completed).

---

### 3.2 功能 / 整合測試（Feature / Integration Test）

- 使用 Laravel 提供的 `Feature` 測試，對 Controller + Route + View 流程做測試。  
- 驗證在給定輸入下，頁面是否能正確載入、資料是否正確寫入資料庫。  

Example: submitting an item creation form should create a record in `idle_items` and redirect to the appropriate page.

---

### 3.3 端對端測試（End-to-End / Scenario Test）

以實際使用情境來測試完整流程，例如：

```plaintext
情境 1：買家尋找並購買商品
1. 使用者註冊與登入
2. 搜尋「筆電」商品
3. 點擊某筆商品 → 檢視詳情
4. 透過議價功能與賣家溝通
5. 議價成功 → 建立訂單
6. 交易完成後 → 買家撰寫評價
```

---

### 3.4 使用性測試（Usability Test）

- 確認畫面佈局是否清楚、關鍵按鈕是否易於找到。  
- 錯誤訊息是否清楚（例如輸入錯誤的帳號／密碼）。  
- 流程是否符合一般使用者直覺（不會迷路）。  

---

### 3.5 簡易效能測試（Basic Performance）

- 在瀏覽器中初步觀察頁面載入時間是否過長。  
- 針對商品列表、搜尋結果等頁面，檢查是否有明顯卡頓。  

> 若未來有時間，可透過 Lighthouse 或瀏覽器 DevTools 進一步測量。

---

### 3.6 安全性基本檢查（Security Checks）

- 確認未登入使用者無法存取需要登入的頁面。  
- 確認 CSRF Token 正常運作（表單送出不會被拒絕，也不會被繞過）。  
- 密碼欄位在畫面上不顯示明碼；錯誤訊息不洩漏敏感資訊（如 SQL 錯誤）。  

---

## 4. 測試環境（Test Environments）

### 4.1 Windows + Laragon 環境

- OS：Windows 10 / 11  
- Web Server：Laragon (Apache / Nginx)  
- DB：MySQL 8  
- PHP：8.2+  
- Node.js：18+  

### 4.2 WSL2 / Linux 環境

- Distro：Ubuntu（或等同環境）  
- Web Server：Nginx / Apache  
- PHP-FPM 8.2+  
- MySQL 8  
- Node.js：18+  

### 4.3 Browser 支援範圍

建議至少測試：

- Chrome（最新版）  
- Edge（最新版）  
- 手機瀏覽器簡單測試（Android / iOS 各一種為主）  

---

## 5. 測試資料與前置條件（Test Data & Preconditions）

### 5.1 測試帳號（Test Accounts）

建議建立下列測試帳號：

```plaintext
帳號 1：seller@test.com / password
角色：主要販售者，負責刊登商品、接受議價

帳號 2：buyer@test.com / password
角色：買家，負責搜尋商品、發起議價、下訂單
```

在 Seeder 中預先建立這兩個帳號或手動於系統中註冊。

---

### 5.2 測試商品（Test Items）

- 至少建立數筆不同分類的商品（例如：3C、書籍、日用品）。  
- 設定多張圖片，以測試圖片輪播與顯示。  

範例（plaintext 示意）：

```plaintext
Item 1: "二手筆電"     類別：3C, 價格：15000
Item 2: "教科書微積分" 類別：書籍, 價格：300
Item 3: "籃球鞋"       類別：運動, 價格：800
```

---

## 6. 測試項目與案例（Test Items & Test Cases）

以下是部分代表性測試案例範例，你可依需求擴充。

### 6.1 使用者與登入相關測試（User & Auth）

| Test ID | 測試項目 (zh)                  | 說明 (en)                          | 期待結果 (Expected Result)                       |
|---------|--------------------------------|-------------------------------------|--------------------------------------------------|
| U-001   | 註冊成功                       | Valid data registration             | 導向首頁或登入頁，資料寫入 users 表               |
| U-002   | 註冊失敗（Email 已存在）       | Duplicate email registration        | 顯示錯誤訊息「Email 已被使用」                    |
| U-003   | 登入成功                       | Valid login                         | 導向首頁，Session 建立                             |
| U-004   | 登入失敗（錯誤密碼）           | Invalid password                    | 顯示適當錯誤訊息，不暴露過多系統資訊              |
| U-005   | 未登入訪問會員頁               | Access member center without login  | 被導向登入頁                                     |

---

### 6.2 商品與搜尋測試（Items & Search）

| Test ID | 測試項目 (zh)                     | 說明 (en)                                  | 期待結果 |
|---------|-----------------------------------|---------------------------------------------|----------|
| I-001   | 新增商品（必填欄位正確）           | Create item with valid required fields      | 商品成功建立，出現在列表中 |
| I-002   | 新增商品（缺少必填欄位）           | Missing required fields                     | 顯示驗證錯誤，不建立資料   |
| I-003   | 上傳商品圖片                      | Upload product images                       | 圖片顯示正常，檔案出現在 storage |
| I-004   | 搜尋關鍵字                        | Search by keyword                           | 搜尋結果中包含關鍵字相關商品 |
| I-005   | 依分類搜尋                        | Filter by category                          | 只顯示該分類的商品          |

---

### 6.3 收藏與議價測試（Favorites & Negotiation）

| Test ID | 測試項目 (zh)                             | 說明 (en)                              | 期待結果 |
|---------|-------------------------------------------|-----------------------------------------|----------|
| F-001   | 加入收藏                                 | Add item to favorites                   | 收藏列表中出現該商品 |
| F-002   | 取消收藏                                 | Remove item from favorites              | 收藏列表中移除該商品 |
| N-001   | 建立議價                                 | Create negotiation                      | negotiations 表產生紀錄，狀態為 pending |
| N-002   | 賣家接受議價                             | Seller accepts negotiation              | 狀態更新為 accepted，可建立訂單          |
| N-003   | 賣家拒絕議價                             | Seller rejects negotiation              | 狀態更新為 rejected                      |

---

### 6.4 聊天與訂單測試（Chat & Orders）

| Test ID | 測試項目 (zh)                  | 說明 (en)                            | 期待結果 |
|---------|--------------------------------|---------------------------------------|----------|
| C-001   | 聊天訊息送出                   | Send message in chat                  | messages 表新增一筆紀錄，雙方畫面更新 |
| C-002   | 聊天訊息即時更新（Reverb）    | Real-time chat update                 | 對方頁面無需重整即可看到新訊息     |
| O-001   | 建立訂單                       | Create order from accepted negotiation| orders 表新增紀錄，連結 buyer/seller/item |
| O-002   | 更新訂單狀態為 completed      | Update order status to completed      | 訂單狀態更新，前端有正確顯示      |

---

### 6.5 評價與通知測試（Ratings & Notifications）

| Test ID | 測試項目 (zh)                 | 說明 (en)                         | 期待結果 |
|---------|-------------------------------|------------------------------------|----------|
| R-001   | 訂單完成後可新增評價          | Add rating after order completion  | ratings 表有新紀錄 |
| R-002   | 評價顯示在賣家資訊頁          | Display rating on seller profile   | 賣家頁面顯示平均評分 |
| NT-001  | 新議價通知                    | New negotiation notification       | 賣家收到未讀通知     |
| NT-002  | 訊息通知（新聊天訊息）       | New chat message notification      | 收到未讀通知，點擊導向對應聊天室 |

---

## 7. 缺陷管理與回報（Defect Management）

### 7.1 缺陷記錄（Defect Logging）

建議在共用文件或 Issue Tracker 中記錄缺陷，格式可包含：

```plaintext
Bug ID:
Summary:
Steps to Reproduce:
Expected Result:
Actual Result:
Screenshot / Log:
Status: (Open / In Progress / Fixed / Closed)
Owner:
```

### 7.2 優先順序（Priority）

- P1：系統無法使用（Crash、無法登入、無法建立訂單）。  
- P2：主要功能錯誤（無法刊登商品、無法議價）。  
- P3：一般錯誤（UI 排版、小語系錯字）。  
- P4：建議改善（UX 或設計優化）。  

---

## 8. 測試時程與責任分配（Schedule & Responsibility）

可依照專題進度拆分下列階段：

```plaintext
階段 1：基本功能完成後 → 進行功能測試（Items, Search, Favorites）
階段 2：議價與聊天完成後 → 進行整合與端對端測試
階段 3：訂單與評價完成後 → 進行完整交易流程測試
階段 4：專題前 → 集中修正缺陷，進行回歸測試
```

測試責任可依組員分工，例如：

- 成員 A：使用者與資料庫相關測試  
- 成員 B：商品與搜尋相關測試  
- 成員 C：議價、聊天、訂單、評價相關測試  

---

## 9. 驗收標準（Acceptance Criteria）

系統可被視為「可提交 / 可 Demo」的條件可以包括：

1. 所有 P1 缺陷已修正。  
2. 所有主要流程測試案例（U-001 ~ O-002 等）皆通過。  
3. 常用情境（買家尋找商品並完成交易）可順利完成。  
4. 沒有明顯的畫面錯亂或嚴重 UI 問題。  

The system is considered acceptable when all critical test cases for main scenarios pass and no P1 defects remain.

---

## 10. 小結（Summary）

本測試計畫文件定義了「NHU 二手交易平台」的測試範圍、方法、環境、測試案例與驗收標準。  
透過系統化的測試流程，可以大幅降低專題 Demo 或口試時發生重大錯誤的風險，  
也有助於未來系統維護與功能擴充時的可靠性。

This Testing Plan provides a structured framework for validating the NHU Second-hand Trading Platform, reducing critical risks during demos and ensuring future maintainability.
