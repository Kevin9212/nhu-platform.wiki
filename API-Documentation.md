# API 說明文件（API Documentation）

本文件整理「NHU 二手交易平台」之後端 API，包含路由、HTTP 方法、參數與回應格式。  
所有 ASCII 圖示皆以 plaintext code block 呈現，以確保 GitHub Wiki 顯示不跑版。  
This document provides the API specification for the NHU Second-hand Trading Platform, including routes, HTTP methods, parameters, and response formats.  
All ASCII diagrams use plaintext code blocks to ensure consistent rendering.

---

# 1. 基本資訊（Basic Information）

| 項目 (Item) | 說明 (Description) |
|-------------|---------------------|
| API 風格 | RESTful API |
| 資料格式 | JSON |
| 驗證方式 | Laravel Session Auth（登入後才能訪問會員功能） |
| 語系 | UTF-8 |

---

# 2. 使用者 API（User API）

---

## 2.1 註冊帳號（Register User）

**POST** `/register`

| 參數 | 必填 | 說明 |
|------|------|------|
| name | Yes | 使用者名稱 |
| email | Yes | 電子郵件 |
| password | Yes | 密碼 |
| password_confirmation | Yes | 確認密碼 |

成功回應：

```plaintext
{
  "message": "Registration successful.",
  "user_id": 12
}
```

---

## 2.2 使用者登入（Login）

**POST** `/login`

| 參數 | 必填 | 說明 |
|------|------|------|
| email | Yes | 電子郵件 |
| password | Yes | 密碼 |

成功回應：

```plaintext
{
  "message": "Login successful",
  "user": { ... }
}
```

---

## 2.3 使用者登出（Logout）

**POST** `/logout`

成功回應：

```plaintext
{
  "message": "Logged out"
}
```

---

# 3. 商品 API（Idle Item API）

---

## 3.1 取得所有商品（Get All Items）

**GET** `/idle-items`

成功回應：

```plaintext
[
  {
    "id": 1,
    "title": "iPad Pro",
    "price": 12000,
    "cover_image": "storage/items/1_cover.jpg"
  },
  ...
]
```

---

## 3.2 取得單一商品（Get Item by ID）

**GET** `/idle-items/{id}`

成功回應：

```plaintext
{
  "id": 1,
  "title": "iPad Pro",
  "description": "...",
  "price": 12000,
  "images": [...],
  "seller": {...}
}
```

---

## 3.3 新增商品（Create Item）

**POST** `/idle-items`

| 參數 | 必填 | 說明 |
|------|------|------|
| title | Yes | 商品標題 |
| description | No | 描述 |
| price | Yes | 價格 |
| category_id | Yes | 分類 |
| images[] | No | 多張圖片 |

成功回應：

```plaintext
{
  "message": "Item created successfully",
  "id": 15
}
```

---

## 3.4 更新商品（Update Item）

**PUT** `/idle-items/{id}`

成功回應：

```plaintext
{
  "message": "Item updated"
}
```

---

## 3.5 刪除商品（Delete Item）

**DELETE** `/idle-items/{id}`

成功回應：

```plaintext
{
  "message": "Item deleted"
}
```

---

# 4. 收藏 API（Favorites API）

---

## 4.1 加入收藏（Add to Favorites）

**POST** `/favorites/{item_id}`

成功回應：

```plaintext
{
  "message": "Added to favorites"
}
```

---

## 4.2 移除收藏（Remove Favorite）

**DELETE** `/favorites/{item_id}`

成功回應：

```plaintext
{
  "message": "Removed from favorites"
}
```

---

# 5. 搜尋 API（Search API）

---

## 5.1 商品搜尋（Search Items）

**GET** `/search`

可用參數：

| 參數 | 說明 |
|------|------|
| keyword | 搜尋關鍵字 |
| category | 分類 |
| min_price | 最低價格 |
| max_price | 最高價格 |

成功回應：

```plaintext
[
  { "id": 1, "title": "Laptop", "price": 9000 },
  { "id": 5, "title": "Laptop Bag", "price": 300 },
  ...
]
```

---

# 6. 議價 API（Negotiation API）

---

## 6.1 建立議價（Create Negotiation）

**POST** `/negotiations`

| 參數 | 必填 | 說明 |
|------|------|------|
| item_id | Yes | 商品 ID |
| offered_price | Yes | 出價 |

成功回應：

```plaintext
{
  "message": "Negotiation created",
  "negotiation_id": 18
}
```

---

## 6.2 取得議價資訊（Get Negotiation）

**GET** `/negotiations/{id}`

成功回應：

```plaintext
{
  "id": 18,
  "buyer": {...},
  "seller": {...},
  "item": {...},
  "offered_price": 500,
  "status": "pending"
}
```

---

## 6.3 更新議價狀態（Update Negotiation）

**PUT** `/negotiations/{id}`

| 參數 | 說明 |
|------|------|
| status | pending / accepted / rejected / closed |

成功回應：

```plaintext
{
  "message": "Negotiation updated"
}
```

---

# 7. 訊息 API（Messages API / Chat）

---

## 7.1 取得訊息（Get Messages）

**GET** `/negotiations/{id}/messages`

成功回應：

```plaintext
[
  { "sender_id": 1, "content": "Hi, still available?" },
  { "sender_id": 2, "content": "Yes!" }
]
```

---

## 7.2 發送訊息（Send Message）

**POST** `/messages`

| 參數 | 必填 |
|------|------|
| negotiation_id | Yes |
| content | Yes |

成功回應：

```plaintext
{
  "message": "Message sent"
}
```

---

# 8. 訂單 API（Order API）

---

## 8.1 產生訂單（Create Order）

**POST** `/orders`

需要一個已接受的 Negotiation。

成功回應：

```plaintext
{
  "message": "Order created",
  "order_id": 30
}
```

---

## 8.2 查詢訂單（Get Order）

**GET** `/orders/{id}`

```plaintext
{
  "id": 30,
  "buyer": {...},
  "seller": {...},
  "item": {...},
  "final_price": 550,
  "status": "pending"
}
```

---

## 8.3 更新訂單狀態（Update Order）

**PUT** `/orders/{id}`

| 參數 | 說明 |
|------|------|
| status | pending / completed / cancelled |

成功回應：

```plaintext
{
  "message": "Order updated"
}
```

---

# 9. 評價 API（Rating API）

---

## 9.1 建立評價（Create Rating）

**POST** `/ratings`

| 參數 | 必填 |
|------|------|
| order_id | Yes |
| score | Yes (1–5) |
| comment | No |

成功回應：

```plaintext
{
  "message": "Rating submitted"
}
```

---

# 10. 通知 API（Notification API）

---

## 10.1 取得未讀通知（Get Unread Notifications）

**GET** `/notifications/fetch-unread`

成功回應：

```plaintext
[
  {
    "id": "xxxx",
    "type": "NewMessage",
    "data": { ... }
  }
]
```

---

## 10.2 標記通知為已讀（Mark as Read）

**POST** `/notifications/{id}/read`

成功回應：

```plaintext
{
  "message": "Notification marked as read"
}
```

---

## 10.3 全部標記為已讀（Mark All as Read）

**POST** `/notifications/read-all`

```plaintext
{
  "message": "All notifications marked as read"
}
```

---

# 11. API 流程圖示（Flow Diagrams / plaintext）

以下為主要 API 流程（以 plaintext 呈現，不會跑版）：

### 11.1 使用者登入流程（Login Flow）

```plaintext
Client → POST /login → Server
Server → 驗證成功 → 回傳 session
Client → 後續 API 帶 session cookie
```

---

### 11.2 議價 + 聊天 + 訂單流程（Negotiation → Chat → Order）

```plaintext
Buyer → 建立議價
       ↓
Seller → Accept / Reject / Counter
       ↓ (若 Accept)
建立訂單
       ↓
Buyer & Seller 透過 Chat 溝通
```

---

# 12. 小結（Summary）

此《API Documentation》提供平台完整 API 規格，並配合 plaintext code block 呈現所有 ASCII 流程，以確保在 GitHub Wiki 中不會跑版。  
This documentation provides full API specifications with plaintext diagrams to ensure consistent formatting on GitHub Wiki.
