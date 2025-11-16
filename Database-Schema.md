# 資料庫結構說明（Database Schema）

本文件說明「NHU 二手交易平台」之資料庫設計，包括主要資料表、欄位結構與表間關聯。  
This document describes the database schema of the NHU Second-hand Trading Platform, including core tables, column definitions, and relationships.

---

## 1. ER 模型概觀（ER Model Overview）

本系統以使用者（users）、商品（idle_items）與訂單（orders）為核心，  
搭配收藏、議價、訊息及評價等互動資料表。

The platform’s ER model centers around users, items, and orders,  
supported by favorites, negotiations, messages, and ratings.

以下 ER 文字圖為等寬顯示，採用 code block + plaintext，確保不跑版：  

```plaintext
User 1 ─── N IdleItem
IdleItem 1 ─── N ProductImage

User N ─── N IdleItem
     (via Favorites)

IdleItem 1 ─── N Negotiation
Negotiation 1 ─── N Message
Negotiation 1 ─── 1 Order
Order 1 ─── 1 Rating
```

---

## 2. 資料表分類（Table Categories）

- 核心資料表（Core Tables）  
  - users  
  - idle_items  
  - product_images  

- 使用者互動資料表（Interaction Tables）  
  - favorites  
  - negotiations  
  - messages  

- 交易流程資料表（Transaction Tables）  
  - orders  
  - ratings  

- 系統管理資料表（System Tables）  
  - notifications  
  - password_reset_tokens  
  - failed_jobs  
  - personal_access_tokens（如有使用 Sanctum）  

---

## 3. 核心資料表（Core Tables）

---

### 3.1 users

儲存平台使用者（買家/賣家）基本資料。  
Stores all user accounts (buyer/seller).

| 欄位            | 型別               | 約束                     | 說明 (zh)        | Description (en)         |
|-----------------|--------------------|--------------------------|------------------|---------------------------|
| id              | BIGINT UNSIGNED    | PK, AUTO_INCREMENT       | 使用者主鍵 ID     | Primary Key               |
| name            | VARCHAR(255)       | NOT NULL                 | 姓名/暱稱         | User name / display name |
| email           | VARCHAR(255)       | UNIQUE, NOT NULL         | 登入帳號          | Login email               |
| email_verified_at | TIMESTAMP        | NULL                     | 信箱驗證時間       | Email verified time       |
| password        | VARCHAR(255)       | NOT NULL                 | 雜湊密碼          | Hashed password           |
| remember_token  | VARCHAR(100)       | NULL                     | Token            | Remember me token         |
| created_at      | TIMESTAMP          | NULL                     | 建立時間          | Created at                |
| updated_at      | TIMESTAMP          | NULL                     | 更新時間          | Updated at                |

---

### 3.2 idle_items

儲存所有二手商品資訊。  
Stores all posted second-hand items.

| 欄位            | 型別                | 約束                                | 說明 (zh)                    | Description (en)       |
|-----------------|---------------------|-------------------------------------|------------------------------|------------------------|
| id              | BIGINT UNSIGNED     | PK, AUTO_INCREMENT                  | 商品 ID                       | Item ID               |
| user_id         | BIGINT UNSIGNED     | FK → users.id                       | 販售者 ID                    | Seller ID             |
| category_id     | BIGINT UNSIGNED     | FK → categories.id (若有分類表)      | 商品分類                      | Category ID           |
| title           | VARCHAR(255)        | NOT NULL                            | 商品標題                      | Item title            |
| description     | TEXT                | NULL                                | 商品描述                      | Item description      |
| price           | DECIMAL(10,2)       | NOT NULL                            | 價格                          | Price                 |
| status          | TINYINT             | default 0                           | 狀態（上架/下架/售出）         | Item status           |
| condition       | VARCHAR(50)         | NULL                                | 商品新舊程度                  | Condition             |
| location        | VARCHAR(255)        | NULL                                | 面交地點                      | Location              |
| created_at      | TIMESTAMP           | NULL                                | 建立時間                      | Created at            |
| updated_at      | TIMESTAMP           | NULL                                | 更新時間                      | Updated at            |

---

### 3.3 product_images

儲存每件商品對應之多張圖片。  
Stores multiple images for each item.

| 欄位          | 型別                | 約束                              | 說明 (zh)       | Description (en)  |
|---------------|---------------------|-----------------------------------|------------------|-------------------|
| id            | BIGINT UNSIGNED     | PK, AUTO_INCREMENT                | 圖片 ID          | Image ID          |
| idle_item_id  | BIGINT UNSIGNED     | FK → idle_items.id                | 所屬商品         | Item ID           |
| path          | VARCHAR(255)        | NOT NULL                          | 圖片路徑         | Image path        |
| is_cover      | TINYINT(1)          | default 0                         | 是否封面         | Cover image       |
| created_at    | TIMESTAMP           | NULL                              | 建立時間         | Created at        |
| updated_at    | TIMESTAMP           | NULL                              | 更新時間         | Updated at        |

---

## 4. 使用者互動資料表（Interaction Tables）

---

### 4.1 favorites

紀錄使用者收藏商品。  
Tracks which items are favorited by which users.

| 欄位         | 型別              | 約束                                | 說明 (zh) | Description (en) |
|--------------|-------------------|---------------------------------------|-----------|-------------------|
| id           | BIGINT UNSIGNED   | PK, AUTO_INCREMENT                    | 收藏 ID    | Favorite ID       |
| user_id      | BIGINT UNSIGNED   | FK → users.id                         | 使用者 ID  | User ID           |
| idle_item_id | BIGINT UNSIGNED   | FK → idle_items.id                    | 商品 ID    | Item ID           |
| created_at   | TIMESTAMP         | NULL                                  | 建立時間   | Created at        |
| updated_at   | TIMESTAMP         | NULL                                  | 更新時間   | Updated at        |

---

### 4.2 negotiations

紀錄議價流程。  
Stores all negotiation sessions.

| 欄位           | 型別              | 約束                                | 說明 (zh)      | Description (en) |
|----------------|-------------------|---------------------------------------|-----------------|------------------|
| id             | BIGINT UNSIGNED   | PK, AUTO_INCREMENT                    | 議價 ID         | Negotiation ID   |
| buyer_id       | BIGINT UNSIGNED   | FK → users.id                         | 買家 ID         | Buyer ID         |
| seller_id      | BIGINT UNSIGNED   | FK → users.id                         | 賣家 ID         | Seller ID        |
| idle_item_id   | BIGINT UNSIGNED   | FK → idle_items.id                    | 商品 ID         | Item ID          |
| offered_price  | DECIMAL(10,2)     | NOT NULL                              | 出價            | Offered price    |
| status         | ENUM(...)         | default 'pending'                     | 狀態            | Status           |
| created_at     | TIMESTAMP         | NULL                                  | 建立時間        | Created at       |
| updated_at     | TIMESTAMP         | NULL                                  | 更新時間        | Updated at       |

---

### 4.3 messages

儲存議價訊息內容。  
Stores all message logs in negotiations.

| 欄位             | 型別              | 約束                              | 說明 (zh)    | Description (en) |
|------------------|-------------------|-----------------------------------|--------------|------------------|
| id               | BIGINT UNSIGNED   | PK, AUTO_INCREMENT                | 訊息 ID       | Message ID       |
| negotiation_id   | BIGINT UNSIGNED   | FK → negotiations.id              | 所屬議價      | Negotiation ID   |
| sender_id        | BIGINT UNSIGNED   | FK → users.id                     | 發送者 ID     | Sender ID        |
| content          | TEXT              | NOT NULL                          | 內容          | Message content  |
| read_at          | TIMESTAMP         | NULL                              | 已讀時間      | Read at          |
| created_at       | TIMESTAMP         | NULL                              | 發送時間      | Sent at          |
| updated_at       | TIMESTAMP         | NULL                              | 更新時間      | Updated at       |

---

## 5. 交易資料表（Transaction Tables）

---

### 5.1 orders

儲存訂單資訊。  
Stores completed transaction orders.

| 欄位           | 型別              | 約束                              | 說明 (zh)    | Description (en) |
|----------------|-------------------|-----------------------------------|--------------|------------------|
| id             | BIGINT UNSIGNED   | PK, AUTO_INCREMENT                | 訂單 ID       | Order ID         |
| buyer_id       | BIGINT UNSIGNED   | FK → users.id                     | 買家 ID       | Buyer ID         |
| seller_id      | BIGINT UNSIGNED   | FK → users.id                     | 賣家 ID       | Seller ID        |
| idle_item_id   | BIGINT UNSIGNED   | FK → idle_items.id                | 商品 ID       | Item ID          |
| negotiation_id | BIGINT UNSIGNED   | FK → negotiations.id              | 議價 ID       | Negotiation ID   |
| final_price    | DECIMAL(10,2)     | NOT NULL                          | 成交價        | Final price      |
| status         | ENUM(...)         | default 'pending'                 | 訂單狀態      | Order status     |
| created_at     | TIMESTAMP         | NULL                              | 建立時間      | Created at       |
| updated_at     | TIMESTAMP         | NULL                              | 更新時間      | Updated at       |

---

## 6. 評價資料表（Rating Table）

### 6.1 ratings

| 欄位            | 型別              | 約束                            | 說明 (zh)    | Description (en) |
|-----------------|-------------------|----------------------------------|--------------|------------------|
| id              | BIGINT UNSIGNED   | PK, AUTO_INCREMENT               | 評價 ID       | Rating ID        |
| order_id        | BIGINT UNSIGNED   | FK → orders.id                   | 訂單 ID       | Order ID         |
| rater_id        | BIGINT UNSIGNED   | FK → users.id                    | 評分者 ID     | Rater ID         |
| rated_user_id   | BIGINT UNSIGNED   | FK → users.id                    | 被評價者 ID   | Rated user ID    |
| score           | TINYINT           | NOT NULL                         | 評分（1–5）   | Rating score     |
| comment         | TEXT              | NULL                             | 評語（選填）  | Comment          |
| created_at      | TIMESTAMP         | NULL                             | 建立時間      | Created at       |
| updated_at      | TIMESTAMP         | NULL                             | 更新時間      | Updated at       |

---

## 7. 系統管理資料表（System Tables）

### 7.1 notifications（Laravel 內建格式）

### 7.2 password_reset_tokens  
### 7.3 failed_jobs  
### 7.4 personal_access_tokens（如有使用 Sanctum）

這些可保留預設格式，不需額外修改。

---

## 8. 小結（Summary）

本資料庫 Schema 採用模組化與高度正規化設計，以 users–items–orders 為核心，  
搭配收藏、議價、聊天與評價功能，完整支援二手交易平台所有必要邏輯。

The schema is modular and normalized, centered on users–items–orders,  
with additional modules such as favorites, negotiations, messages, and ratings.

此文檔可直接用於：  
- 專題書面報告  
- 口試簡報  
- GitHub Wiki  
- 系統維護/交接  
