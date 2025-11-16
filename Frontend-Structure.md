# 前端架構說明（Frontend Structure）

本文件說明「NHU 二手交易平台」之前端架構，包含 Blade 模板結構、CSS 與 JS 編譯流程、頁面組成與元件化設計原則。  
所有 ASCII 圖均以 plaintext code block 呈現，以確保 GitHub Wiki 顯示不跑版。  
This document describes the frontend structure of the NHU Second-hand Trading Platform, including Blade templates, CSS/JS bundling, page composition, and component design guidelines.  
All ASCII diagrams are enclosed in plaintext blocks for consistent rendering.

---

# 1. 前端技術總覽（Frontend Tech Overview）

| 技術 | 說明 (zh) | 說明 (en) |
|------|-----------|-----------|
| Blade Templates | Laravel 伺服端模板引擎，用於頁面渲染 | Server-side templating engine for UI rendering |
| TailwindCSS | 實用類別 CSS 框架，用於快速 UI 開發 | Utility-first CSS framework |
| Bootstrap | 網頁元件框架，用於表單、按鈕、Modal 等 | Component-based CSS/UI toolkit |
| Vite | JS/CSS 編譯器，提供 HMR 開發模式 | Frontend build tool with HMR |
| Alpine.js（可選） | 輕量 JS 行為處理框架 | Lightweight JS interactions (optional) |

---

# 2. Blade 模板結構（Blade Template Structure）

本系統採用「主版面 + 區塊內容」的 Blade 架構。

以下為專案常見 Blade 目錄（以 plaintext 顯示）：

```plaintext
resources/views/
│
├── layouts/
│     └── app.blade.php        # 主版面（Header + Footer + @yield）
│
├── partials/
│     ├── header.blade.php     # 導覽列
│     ├── footer.blade.php     # 頁尾
│     ├── search-bar.blade.php # 搜尋列元件
│     └── item-card.blade.php  # 商品卡片元件
│
├── home.blade.php             # 首頁
├── search/
│     └── index.blade.php      # 搜尋頁
├── item/
│     └── show.blade.php       # 商品詳情頁
├── member/
│     ├── profile.blade.php    # 個人資料
│     ├── favorites.blade.php  # 收藏清單
│     └── my-items.blade.php   # 我的商品
├── chat/
│     └── conversation.blade.php # 聊天室
└── negotiation/
      └── detail.blade.php       # 議價頁
```

---

# 3. 主版面（Main Layout）

主版面 `layouts/app.blade.php` 負責：

- 引入 Header、Footer  
- 載入 Tailwind / Bootstrap / JS  
- 提供主要內容區塊（`@yield('content')`）

頁面渲染流程（以 plaintext 顯示）：

```plaintext
app.blade.php
     │
     ├── include header.blade.php
     │
     ├── @yield('content')  ← 各頁面注入內容
     │
     └── include footer.blade.php
```

---

# 4. 前端資源編譯（CSS / JS via Vite）

系統使用 Vite 來編譯 CSS 與 JS：

- TailwindCSS → 由 `app.css` 編譯  
- Bootstrap → 在 `app.js` 或 CSS 中引用  
- 自訂 JS → `resources/js/` 底下  
- 編譯輸出 → `public/build/`（自動生成）

Vite 開發流程（plaintext）：

```plaintext
resources/
│
├── css/app.css         # TailwindCSS + Bootstrap imports
├── js/app.js           # JS entry (可含 Reverb 連線)
│
vite.config.js          # Vite 設定
public/build/           # 編譯後的產出
```

開發模式指令：

```plaintext
npm run dev
```

正式環境編譯：

```plaintext
npm run build
```

---

# 5. TailwindCSS 與 Bootstrap 並存策略

本專案使用 **TailwindCSS + Bootstrap**（兩者共存沒問題）。

建議使用策略：

| 元件類型 | 使用技術 |
|----------|-----------|
| 版面排版（Layout） | Tailwind（flex, grid, spacing） |
| UI 介面（Button、Modal） | Bootstrap |
| 自訂顏色、陰影 | Tailwind |
| 表單控件 | Bootstrap |
| 圖片、卡片樣式 | Tailwind |

此混合方式能兼顧 UI 完整度與開發速度。

---

# 6. Blade 元件化設計（Component-based Structure）

可將重複 UI 拆成 partials，例如：

- 商品卡片 `partials/item-card.blade.php`  
- 搜尋列 `partials/search-bar.blade.php`  
- Header / Footer  
- 分頁器 Pagination  
- 評價元件 Rating Component  

元件重用流程（plaintext）：  

```plaintext
view page (home.blade.php)
       │
       └── include("partials.item-card")
                         │
                         └── 顯示單一商品資料
```

---

# 7. 頁面結構（Page Structure Overview）

以下為最主要四個頁面的結構示意（plaintext）：

---

### 7.1 首頁（Home Page）

```plaintext
Header
Search Bar
Category Buttons
Latest Items (Item Cards)
Footer
```

---

### 7.2 搜尋頁（Search Page）

```plaintext
Header
Search Filters (Keyword / Category / Price)
Search Results (Item Cards)
Pagination
Footer
```

---

### 7.3 商品詳情（Item Detail Page）

```plaintext
Header
Item Title
Image Carousel
Item Description
Seller Info
Negotiation Button
Footer
```

---

### 7.4 聊天室（Chat Page）

```plaintext
Header
Negotiation Summary
Message List
Message Input Box
Footer
```

---

# 8. 即時功能與 JS（Chat / Reverb）

聊天室與通知依靠 Laravel Reverb 進行 WebSocket 通訊。

前端 JS 連線流程（plaintext）：

```plaintext
import { Reverb } from 'laravel-reverb';

const reverb = new Reverb({
    key: "...",
    wsHost: location.hostname,
    wsPort: 8080,
    encrypted: false
});

reverb.channel("conversations.1")
      .listen("MessageSent", (e) => {
          console.log(e);
      });
```

Reverb 用於以下：

- 即時聊天訊息  
- 訂單/議價即時更新  
- 通知（未讀數量 badge 更新）  

---

# 9. 表單、互動與驗證（Forms & Interactions）

- 建議使用 Laravel Blade + Bootstrap form 元件  
- 使用 Tailwind 做 spacing 排版  
- 使用 JavaScript 做簡易前端驗證（可選）

表單提交流程（plaintext）：

```plaintext
User Input
    ↓
HTML Form + CSRF Token
    ↓
POST Request (Laravel Route)
    ↓
Controller validate()
    ↓
成功 → redirect 或返回資料
```

---

# 10. 小結（Summary）

本前端架構透過 **Blade 模板、TailwindCSS + Bootstrap、Vite 編譯、元件化 partials、即時聊天 WebSocket**，  
形成一個可維護、可擴充、結構清晰的前端架構。

The frontend combines Blade templates, TailwindCSS + Bootstrap, Vite bundling, component-based design, and WebSocket real-time communication to create a maintainable and scalable UI system.

