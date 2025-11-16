```yaml
system_architecture:
  title_zh: "系統架構說明"
  title_en: "System Architecture Overview"
  description_zh: >
    本文件提供「NHU 二手交易平台」的完整系統架構，包括系統概觀、
    前後端運作流程、資料庫架構、即時通訊與安全性設計。
  description_en: >
    This document provides the complete architecture of the NHU Second-hand
    Trading Platform, including system overview, backend and frontend workflow,
    database design, real-time communication, and security considerations.

  system_overview:
    backend:
      framework: "Laravel 12 (PHP 8.2+)"
      description_zh: "負責業務邏輯、資料處理、API 與驗證"
      description_en: "Handles business logic, data processing, APIs, and authentication"

    frontend:
      stack:
        - Blade Templates
        - TailwindCSS
        - Bootstrap
        - Vite
      description_zh: "提供頁面渲染與使用者操作介面"
      description_en: "Provides UI rendering and user interaction"

    database:
      engine: "MySQL 8 (InnoDB, utf8mb4)"
      description_zh: "儲存使用者、商品、議價、訂單、聊天等資料"
      description_en: "Stores users, items, negotiations, chats, orders, etc."

    realtime:
      engine: "Laravel Reverb (WebSocket)"
      features:
        - Chat
        - Negotiation Updates
        - Notifications
      description_zh: "負責即時溝通與通知推播"
      description_en: "Handles real-time communication and notification push"

  high_level_diagram:
    ascii_diagram: |
      ┌──────────────────────────────────────────────────────────┐
      │                        Frontend                          │
      │  Blade / TailwindCSS / Bootstrap / Vite                  │
      └───────────────────────────┬──────────────────────────────┘
                                  │ HTTP Request
                                  ▼
      ┌──────────────────────────────────────────────────────────┐
      │                       Laravel Backend                     │
      │  Controllers → Services → Models (Eloquent ORM)          │
      └───────────────────────────┬──────────────────────────────┘
                                  │ SQL Queries
                                  ▼
      ┌──────────────────────────────────────────────────────────┐
      │                         MySQL 8 DB                        │
      │   users / idle_items / negotiations / orders / ...        │
      └──────────────────────────────────────────────────────────┘

      ┌──────────────────────────────────────────────────────────┐
      │                        Reverb Server                      │
      │   Real-time Chat / Negotiation Updates / Notifications    │
      └──────────────────────────────────────────────────────────┘

  backend_architecture:
    controllers:
      description_zh: "控制器負責請求處理、驗證與商業邏輯的分發。"
      description_en: "Controllers handle request processing, validation, and business logic routing."
      list:
        - IdleItemController
        - SearchController
        - MemberController
        - FavoriteController
        - ConversationController
        - NegotiationController
        - OrderController
        - RatingController
        - NotificationController

    models:
      description_zh: "Models 以 Eloquent ORM 與資料庫互動並定義關聯。"
      description_en: "Models interact with the database and define relationships."
      relations_ascii: |
        User 1 ─ N IdleItem
        IdleItem 1 ─ N ProductImage
        User N ─ N IdleItem (Favorites)
        IdleItem 1 ─ N Negotiation
        Negotiation 1 ─ N Message
        Negotiation 1 ─ 1 Order
        Order 1 ─ 1 Rating

  frontend_architecture:
    templates:
      - "home.blade.php"
      - "search/index.blade.php"
      - "item/show.blade.php"
      - "member/*"
      - "chat/*"
      - "negotiation/*"
    css_js_pipeline:
      - "TailwindCSS"
      - "Bootstrap"
      - "Vite build pipeline"

  database_architecture:
    engine: "MySQL 8"
    core_tables:
      - users
      - idle_items
      - product_images
    interaction_tables:
      - favorites
      - negotiations
      - messages
    transaction_tables:
      - orders
      - ratings
    system_tables:
      - notifications
      - password_reset_tokens
      - failed_jobs

  realtime_architecture:
    engine: "Laravel Reverb"
    flow_ascii: |
      User A → Browser
         ↓ WebSocket Connection
      Reverb Server
         ↓ Broadcast Message
      User B Browser → UI Update

  security_architecture:
    features:
      - CSRF Protection
      - Session-based Auth
      - bcrypt Password Hashing
      - Validation Middleware
      - Eloquent Prevents SQL Injection
      - Storage Permission Control

  deployment:
    commands:
      - "composer install"
      - "npm install"
      - "npm run build"
      - "php artisan migrate --seed"
      - "php artisan storage:link"
      - "php artisan reverb:start"

  summary_zh: >
    本系統整合前端、後端、資料庫與即時通訊，形成可維護、可擴充的校園二手交易平台。
  summary_en: >
    This system integrates frontend, backend, database, and real-time
    communication into a maintainable and scalable marketplace platform.
```
