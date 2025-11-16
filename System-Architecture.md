System Architecture
系統架構說明（中英雙語｜學術風格）

本章節旨在提供「NHU 二手交易平台」完整之系統架構說明，包括系統分層、運作流程、後端架構、前端架構、資料庫存取模式、即時通訊設計及系統整體相依關係。
This section provides a comprehensive architectural description of the NHU Second-hand Trading Platform, including layered structure, operational flows, backend architecture, frontend architecture, database access patterns, real-time communication design, and overall system dependencies.

1. System Overview / 系統概觀

「NHU 二手交易平台」採用前後端整合式的 Web 系統架構，後端以 Laravel 12（PHP 8.2+）為主體，前端以 Blade + TailwindCSS + Bootstrap 配合 Vite 編譯。資料庫使用 MySQL 8（InnoDB），並以 Laravel Eloquent ORM 進行資料存取。
The NHU Second-hand Trading Platform adopts an integrated web architecture with Laravel 12 (PHP 8.2+) as the backend, Blade + TailwindCSS + Bootstrap as the frontend, and Vite as the asset compiler. MySQL 8 (InnoDB) is used for persistent storage, accessed through Laravel’s Eloquent ORM.

為實現即時聊天與即時通知功能，系統採用 Laravel Reverb（WebSocket）建立持續連線通道。
Real-time chat and notification features are powered by Laravel Reverb (WebSocket-based persistent connections).

2. High-Level Architecture Diagram / 高階系統架構圖

以下為本系統的高階架構流程（可作為口試簡報使用）：
The following diagram represents the high-level architecture of the system:

 ┌─────────────────────────────────────────────────────────┐
 │                        Frontend                         │
 │  Blade Templates | Tailwind | Bootstrap | Vite          │
 └──────────────────────────┬──────────────────────────────┘
                            │ HTTP Request
                            ▼
 ┌─────────────────────────────────────────────────────────┐
 │                      Laravel Backend                     │
 │  Controllers → Services → Models (Eloquent ORM)         │
 └──────────────────────────┬──────────────────────────────┘
                            │ SQL Queries
                            ▼
 ┌─────────────────────────────────────────────────────────┐
 │                        MySQL 8 DB                        │
 │   users / idle_items / negotiations / orders / ...       │
 └──────────────────────────────────────────────────────────┘

 ┌─────────────────────────────────────────────────────────┐
 │                       Reverb Server                      │
 │   WebSocket: Chat, Negotiation Updates, Notifications    │
 └──────────────────────────────────────────────────────────┘

3. Backend Architecture / 後端架構
3.1 Controllers（控制器層）

控制器負責接收前端請求、驗證資料並調用 Model 或 Service，最後回傳視圖或 JSON。
Controllers are responsible for handling requests, validating input, invoking models/services, and returning views or JSON responses.

你的專案常見控制器包括：
Key controllers in your project include:

IdleItemController：商品刊登、更新、刪除、顯示

SearchController：搜尋功能、篩選邏輯

MemberController：會員中心、收藏管理

FavoriteController：新增/取消收藏

ConversationController：聊天功能（Reverb）

NegotiationController：議價處理（建立、接受、拒絕）

OrderController：訂單建立與查詢

RatingController：評價與星等

NotificationController：未讀通知、更新通知

3.2 Models（資料模型）

Models 使用 Laravel Eloquent ORM 定義資料表、欄位與關聯。
Models define database tables, columns, and relationships through Laravel Eloquent ORM.

常見資料表關聯：

User 1 ─ N IdleItem
IdleItem 1 ─ N ProductImage
User N ─ N IdleItem (Favorites)
IdleItem 1 ─ N Negotiation
Negotiation 1 ─ N Message
Negotiation 1 ─ 1 Order
Order 1 ─ 1 Rating

3.3 Middleware（中介層）

Middleware 用於處理每個請求前後的驗證與過濾，包括：
Used for request filtering:

auth（登入驗證）

verified（信箱驗證）

web（Session、CSRF 保護）

3.4 Services（可擴充）

若功能複雜，例如議價或通知，可抽到 Service 層。
For complex logic (e.g., negotiation or notifications), a service layer can be introduced.

4. Frontend Architecture / 前端架構
4.1 Blade（主視圖引擎）

負責渲染 HTML：
Used for generating HTML:

home.blade.php（首頁）

search/index.blade.php（搜尋結果）

item/show.blade.php（商品詳情）

member/*（會員中心）

chat/*（聊天室）

negotiation/*（議價頁面）

4.2 Tailwind + Bootstrap + Vite

Tailwind 用於快速實作 UI 設計

Bootstrap 提供版面與元件工具

Vite 編譯 JS/CSS，速度快於 Webpack

Vite benefits include:

Hot module replacement

Faster build

Better developer experience

5. Database Architecture / 資料庫架構
5.1 使用 MySQL 8（InnoDB, utf8mb4）

專案所有資料存取均由 Laravel Eloquent ORM 操控。
All data interactions are managed by Eloquent.

5.2 資料表類別分層：

核心資料表（Core Tables）

users

idle_items

product_images

互動資料表（Interactive Tables）

favorites

negotiations

messages

交易流程資料表（Transaction Tables）

orders

ratings

系統輔助資料表（Support Tables）

notifications

password_reset_tokens

failed_jobs

6. Real-Time Communication Design / 即時通訊架構

本系統採用 Laravel Reverb 實現即時通訊，包括：
The system uses Laravel Reverb to enable real-time communication:

6.1 Realtime Features:

即時聊天室（Instant Messaging）

議價狀態更新

訂單通知

系統通知（通知中心）

6.2 WebSocket Flow
User A → Browser  
   ↓ WebSocket Connection  
Reverb Server  
   ↓ Broadcast  
User B → Browser → 更新畫面

7. Request-Response Lifecycle / 請求與回應的生命週期

以下示範「買家對商品進行議價」的流程：
Example flow for a buyer negotiating an item:

[Buyer]  
   │ 1. POST /negotiations  
   ▼  
[NegotiationController]  
   │ 2. 建立 negotiation 記錄  
   ▼  
[Database - negotiations table]  
   │ 3. 透過 Reverb 廣播消息  
   ▼  
[Seller Browser receives update]  
   │ 4. 顯示通知 + 新議價紀錄  

8. Security Architecture / 安全性架構

Laravel CSRF Token 保護表單

Middleware 驗證使用者身份

密碼加密（bcrypt）

Storage 和 uploads 文件權限設定

SQL injection 防護（Eloquent 預設）

9. Deployment Structure / 部署架構（摘要）

可部署於：
Deployable to:

Windows Laragon

Linux / Ubuntu / WSL2

VPS（需設定 Nginx 或 Apache）

關鍵指令：

composer install
npm install
npm run build
php artisan migrate --seed
php artisan storage:link
php artisan reverb:start

10. Summary / 結語

本系統採用現代化 Laravel 架構，整合前端、後端、資料庫以及即時通訊技術，形成一套完整、多模組且可維護性高的校園二手交易平台。
This system utilizes a modern Laravel architecture, integrating frontend, backend, database, and real-time communication technologies to form a complete, multi-module, and maintainable marketplace platform.