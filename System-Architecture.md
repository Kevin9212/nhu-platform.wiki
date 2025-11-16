# 系統架構說明（System Architecture）

本文件說明「NHU 二手交易平台」之整體系統架構，包括前後端運作方式、資料庫設計、即時通訊技術、系統模組構成與安全性機制。  
This document describes the overall system architecture of the NHU Second-hand Trading Platform, including frontend–backend workflow, database design, real-time communication technology, module structure, and security mechanisms.

---

## 1. 系統概觀（System Overview）

本系統以 Laravel 12 為後端框架，前端採用 Blade + TailwindCSS + Bootstrap，並以 Vite 建置資源。資料庫使用 MySQL（InnoDB），所有資料存取均透過 Laravel Eloquent ORM。  
The system uses Laravel 12 as the backend framework, Blade + TailwindCSS + Bootstrap for the frontend, and Vite for asset compilation. MySQL (InnoDB) serves as the primary database, accessed through Laravel Eloquent ORM.

此外，系統使用 Laravel Reverb（WebSocket）以提供即時聊天與通知推播功能。  
The system also uses Laravel Reverb (WebSocket) to support real-time chat and push notifications.

---

## 2. 系統高階架構（High-Level Architecture）

以下展示本系統之高階架構流程圖：  
The following diagram illustrates the high-level system architecture:

```plaintext
╔══════════════════════════════════════════════════════════════════╗
║                             Frontend                             ║
║   Blade Templates · TailwindCSS · Bootstrap · Vite (HMR/Build)   ║
╚═══════════════════════════════════════╦══════════════════════════╝
                                        │  HTTP Request
                                        ▼
╔══════════════════════════════════════════════════════════════════╗
║                           Laravel Backend                        ║
║    Controllers → Services Layer → Models (Eloquent ORM)          ║
╚═══════════════════════════════════════╦══════════════════════════╝
                                        │  SQL Queries
                                        ▼
╔══════════════════════════════════════════════════════════════════╗
║                             MySQL 8 DB                           ║
║        Tables: users · idle_items · negotiations · orders …      ║
╚══════════════════════════════════════════════════════════════════╝


╔══════════════════════════════════════════════════════════════════╗
║                           Reverb Server                          ║
║      WebSocket: Real-time Chat · Negotiation Updates · Alerts    ║
╚══════════════════════════════════════════════════════════════════╝
```



## 3. 後端架構（Backend Architecture）

### 3.1 控制器層（Controllers）

控制器負責接收請求、驗證資料、調用 Model 或 Service，並回傳 View 或 JSON。  
Controllers handle incoming requests, validate input, invoke models or services, and return views or JSON responses.

主要控制器如下：  
Key controllers include:

- **IdleItemController** — 商品刊登、修改、刪除、顯示  
- **SearchController** — 搜尋、分類、排序  
- **MemberController** — 會員中心、個人資料  
- **FavoriteController** — 收藏新增/移除  
- **ConversationController** — 聊天室（Reverb）  
- **NegotiationController** — 議價流程  
- **OrderController** — 訂單建立、查詢  
- **RatingController** — 評價系統  
- **NotificationController** — 通知中心  

---

### 3.2 資料模型層（Models）

Models 負責資料存取與關聯定義。  
Models manage data retrieval and define relationships.

本系統主要關聯如下：  
Common relationships:
User 1 ─ N IdleItem
IdleItem 1 ─ N ProductImage
User N ─ N IdleItem (Favorites)
IdleItem 1 ─ N Negotiation
Negotiation 1 ─ N Message
Negotiation 1 ─ 1 Order
Order 1 ─ 1 Rating


---

## 4. 前端架構（Frontend Architecture）

前端以 Blade 模板為核心，配合 TailwindCSS 與 Bootstrap 實作 UI 與互動設計。  
The frontend uses Blade as the primary template engine, paired with TailwindCSS and Bootstrap for layout and UI components.

主要頁面：  
Key pages:

- `home.blade.php` — 首頁  
- `search/index.blade.php` — 搜尋頁  
- `item/show.blade.php` — 商品詳情  
- `member/*` — 會員中心頁面  
- `chat/*` — 聊天室頁面  
- `negotiation/*` — 議價頁  

Vite 用於 JS/CSS 編譯與 Hot Reload 提升開發效率。  
Vite handles JS/CSS bundling and improves development performance through hot module replacement.

---

## 5. 資料庫架構（Database Architecture）

本系統使用 MySQL 8（InnoDB, utf8mb4）。  
資料表共分為四大類：  
The system uses MySQL 8 (InnoDB, utf8mb4).  
Tables are categorized into four groups:

### (1) 核心資料表（Core Tables）
- users  
- idle_items  
- product_images  

### (2) 使用者互動表（Interaction Tables）
- favorites  
- negotiations  
- messages  

### (3) 交易流程表（Transaction Tables）
- orders  
- ratings  

### (4) 系統管理表（System Tables）
- notifications  
- password_reset_tokens  
- failed_jobs  

---

## 6. 即時通訊架構（Real-Time Communication）

即時功能由 Laravel Reverb 提供 WebSocket 支援：  
Real-time features are supported using Laravel Reverb:

- 即時聊天（Real-time chat）  
- 議價狀態同步（Negotiation updates）  
- 訂單通知（Order notifications）  
- 系統通知（System notifications）  

即時訊息流程如下：  
Flow:
User A → WebSocket → Reverb Server → Broadcast → User B 接收並更新 UI

---

## 7. 安全性架構（Security Architecture）

本系統採用多層安全機制：  
The system enforces several security layers:

- CSRF Token 保護  
- 密碼 bcrypt 雜湊  
- 中介層（auth, verified）保護路由  
- Eloquent ORM 防止 SQL Injection  
- Storage / uploads 資料夾權限控管  

---

## 8. 結語（Conclusion）

本系統整合前端、後端、資料庫、即時通訊與安全性機制，提供一個可維護、可擴充的校園二手交易平台。  
The system integrates frontend, backend, database, real-time communication, and security mechanisms to form a maintainable and scalable campus marketplace platform.


