# 功能說明（Features）

本文件整理「NHU 二手交易平台」的完整功能模組，並以中英雙語說明其用途與角色。  
流程圖／ASCII 圖均採用 code block（plaintext），以確保 GitHub Wiki 顯示不跑版。  
This document lists all functional modules of the NHU Second-hand Trading Platform with bilingual explanations.  
All ASCII diagrams are enclosed in plaintext code blocks to prevent formatting issues.

---

## 1. 功能總覽（Feature Overview）

此區列出整體系統所有主要功能模組與用途。  
This section lists all main functional modules in the platform.

| 模組 (Module)               | 說明 (zh)                                      | Description (en)                                         |
|-----------------------------|-----------------------------------------------|----------------------------------------------------------|
| User & Authentication       | 註冊、登入、登出、信箱驗證                     | Register, login, logout, email verification              |
| Profile / Member Center     | 個人資料維護、我的商品、收藏、評價等          | Profile management, my items, favorites, ratings        |
| Item Management             | 刊登商品、編輯、刪除、上下架、圖片管理         | Post/edit/delete items, images, availability             |
| Categories                  | 商品分類、依分類瀏覽與篩選                     | Item categorization and category-wise filtering           |
| Search & Filter             | 關鍵字搜尋、價格區間、分類、排序               | Search by keyword, price range, category, sorting         |
| Favorites                   | 收藏商品、取消收藏、收藏清單                   | Favorite/unfavorite items, favorites list                 |
| Negotiation                 | 買賣雙方議價、出價記錄                          | Buyer–seller price negotiation                            |
| Real-time Chat             | 即時訊息、議價對話                              | Real-time messaging within negotiation context            |
| Orders                      | 訂單建立、查詢、狀態流轉                        | Order creation, status updates, tracking                  |
| Ratings                     | 評價交易對象、撰寫評語                          | Rate and review transaction partners                      |
| Notifications               | 新訊息、議價、訂單通知                          | Notifications for messages, negotiations, orders          |
| Admin Tools (optional)      | 使用者、商品、違規管理                          | User/item management and moderation (optional)            |

---

## 2. 使用者與會員功能（User & Member Features）

### 2.1 註冊與登入（Authentication）

- 使用電子郵件註冊帳號（建議使用學校信箱）。  
- 密碼以 bcrypt 雜湊儲存。  
- 可選擇啟用信箱驗證（email_verified_at）。  

Users register with an email (preferably school email).  
Passwords are stored using bcrypt, and email verification may be required.

---

### 2.2 會員中心（Member Center）

- 編輯個人資料  
- 查看我刊登的商品  
- 查看我的收藏  
- 查看我的訂單  
- 檢視收到／給出的評價  

The member center consolidates all personal features: posted items, favorites, orders, and ratings.

---

## 3. 商品功能（Item Features）

### 3.1 商品刊登（Item Posting）

- 填寫標題、描述、價格、分類、狀態、地點  
- 上傳多張商品圖片  
- 選擇封面圖片  

Users can create items with title, description, price, category, condition, and multiple images.

---

### 3.2 商品管理（Item Management）

- 編輯商品資訊  
- 下架商品  
- 刪除商品  

Items can be modified, hidden, or deleted.

---

### 3.3 商品圖片（Product Images）

- 每件商品支援多張圖片  
- 可設定封面照  
- 圖片儲存於 storage/app/public  

Multiple images are supported and stored in Laravel’s public disk.

---

## 4. 商品分類（Categories）

- 用於分類與過濾商品  
- 搜尋頁可依分類進行篩選  
- 分類可由 Seeder 預先建立  

Categories enable structured organization and searching of items.

---

## 5. 搜尋與收藏功能（Search & Favorites）

### 5.1 搜尋（Search & Filter）

支援下列條件：  

- 關鍵字  
- 分類  
- 價格區間  
- 商品狀態  
- 上架時間排序  

Searching supports keyword-based filtering with category and price range options.

---

### 5.2 收藏（Favorites）

- 使用者可收藏商品  
- 再次點擊可取消收藏  
- 收藏頁集中顯示  

Users may add/remove favorites and access their entire favorites list.

---

## 6. 議價功能（Negotiation Features）

### 6.1 議價流程（Negotiation Flow）

以下為議價流程以 plaintext 呈現：  

```plaintext
Buyer → 點選「議價」 → 填寫出價
      → 建立 Negotiation（status = pending）
      → 通知 Seller

Seller → 查看議價紀錄：
    - Accept  → 產生訂單
    - Reject  → 拒絕出價
    - Counter → 回覆新條件（可選）
```

---

### 6.2 議價狀態（Negotiation Status）

可能狀態包含：

- pending（待回應）  
- accepted（已接受）  
- rejected（已拒絕）  
- closed（關閉）  

Status values include pending, accepted, rejected, and closed.

---

## 7. 即時聊天功能（Real-time Chat）

聊天功能採用 **Laravel Reverb (WebSocket)**。  
所有訊息會同步存入 messages 資料表。

即時聊天傳遞示意（plaintext）：  

```plaintext
User A (Buyer)
       │ WebSocket
       ▼
  Reverb Server
       ▲
       │ WebSocket
User B (Seller)

→ 雙方介面即時更新（不需重新整理）
→ 訊息寫入 messages 資料表
```

---

## 8. 訂單功能（Order Features）

### 8.1 訂單建立（Order Creation）

- 當議價成功（accepted）時，可由系統自動建立訂單  
- 訂單包含買家、賣家、商品、議價來源、成交價  

Orders are created when a negotiation is accepted.

---

### 8.2 訂單狀態流轉（Order State Flow）

完整流程如下：

```plaintext
pending → completed
pending → cancelled
```

Pending = 等待完成  
Completed = 交易完成  
Cancelled = 交易取消

---

## 9. 評價功能（Rating Features）

- 訂單完成後，買家可對賣家評分  
- 1–5 星等  
- 可附上評論文字  
- 賣家個人頁可顯示平均評價  

Ratings allow buyers to evaluate sellers after the transaction is completed.

---

## 10. 通知功能（Notifications）

通知觸發事件：

- 新訊息（message sent）  
- 新議價（new negotiation）  
- 議價結果（accept / reject）  
- 新訂單  
- 訂單狀態變更  

由 Laravel 通知系統（Notifications）搭配資料庫 channels 實作。

---

## 11. 後台功能（Admin Tools）〔選用〕

若你的專題需要管理工具，可包含：

- 使用者管理  
- 商品審核  
- 違規處理  
- 系統公告  

Admin panel is optional and can be added if required.

---

## 12. 小結（Summary）

本平台提供從商品刊登 → 搜尋 → 收藏 → 議價 → 聊天 → 訂單 → 評價的完整交易流程，  
並搭配通知與安全機制，形成完善且可維護的校園二手交易平台。

The platform covers the complete trading workflow from posting items to searching, negotiating, chatting, creating orders, and leaving ratings, supported by notifications and security systems.
