# 部署說明（Deployment Guide）

本文件說明「NHU 二手交易平台」在不同環境下的部署流程，包含：

- Windows（Laragon）
- WSL2 / Linux（開發 / 部署）
- 共用設定（.env、資料庫、檔案權限、Reverb）

所有指令與流程示意皆使用 plaintext code block，以避免 GitHub Wiki 顯示錯亂。  
This document describes how to deploy the NHU Second-hand Trading Platform on Windows (Laragon) and WSL2/Linux, including environment setup, .env configuration, database migration, asset building, and Reverb startup.

---

## 1. 系統需求（System Requirements）

建議版本如下（可依實際狀況微調）：

| 項目 | 建議版本 |
|------|----------|
| PHP  | 8.2+（支援 Laravel 12） |
| Composer | 最新版 |
| Node.js | 18+ 或 20+ |
| NPM / PNPM | NPM 8+ |
| MySQL | 8.x（InnoDB, utf8mb4） |
| Web Server | Laragon (Apache/Nginx), 或 Linux + Nginx/Apache |
| WebSocket | Laravel Reverb（需支援 WebSocket 的執行環境） |

---

## 2. 專案取得與基本結構（Clone & Project Structure）

### 2.1 取得專案原始碼（Clone Repository）

```plaintext
git clone https://github.com/Kevin9212/nhu-platform.git
cd nhu-platform
```

### 2.2 專案主要目錄結構（簡化示意）

```plaintext
nhu-platform/
│
├── app/                  # Laravel 核心程式 (Models, Controllers, etc.)
├── bootstrap/
├── config/
├── database/
│     ├── migrations/     # 資料表結構
│     └── seeders/        # 初始資料
├── public/               # Web 根目錄 (index.php, assets)
├── resources/
│     ├── views/          # Blade 模板
│     ├── css/            # Tailwind / CSS
│     └── js/             # JavaScript / Reverb 連線
├── routes/
│     ├── web.php         # Web 路由
│     └── channels.php    # Reverb / Broadcast
├── storage/
└── .env.example          # 環境設定範本
```

---

## 3. Windows（Laragon）部署流程

此段說明如何在 Windows + Laragon 上啟動開發環境。

### 3.1 建立 .env 檔案

```plaintext
cp .env.example .env
```

或手動複製一份 `.env.example` 重新命名為 `.env`。

### 3.2 設定 .env（MySQL + APP_URL）

範例（請依你的 Laragon 環境調整）：

```plaintext
APP_NAME="NHU 2nd"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://nhu-platform.test

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nhu_platform
DB_USERNAME=root
DB_PASSWORD=

BROADCAST_CONNECTION=reverb
REVERB_APP_ID=local
REVERB_APP_KEY=local
REVERB_APP_SECRET=local
REVERB_HOST=127.0.0.1
REVERB_PORT=8080
REVERB_SCHEME=http
```

> APP_KEY 會在後面用 `php artisan key:generate` 自動產生。  
> 資料庫名稱 `nhu_platform` 請先在 phpMyAdmin 或 MySQL CLI 中建立。

### 3.3 安裝 PHP 相依套件（Composer）

```plaintext
composer install
```

如有錯誤，請確認：

- PHP 版本是否為 8.2+  
- `composer` 是否可在命令列使用

### 3.4 產生 APP_KEY

```plaintext
php artisan key:generate
```

### 3.5 安裝前端套件（Node + NPM）

```plaintext
npm install
```

### 3.6 建立資料表與初始資料（Migrate + Seed）

```plaintext
php artisan migrate --seed
```

> `--seed` 會執行 DatabaseSeeder，建立初始分類或測試資料（如果你有設定）。

### 3.7 建立 Storage 連結（Storage Link）

```plaintext
php artisan storage:link
```

此指令會在 `public/storage` 建立符號連結，讓上傳圖片可以被瀏覽器存取。

### 3.8 編譯前端資源（Vite）

開發模式可用：

```plaintext
npm run dev
```

正式編譯使用：

```plaintext
npm run build
```

> 在 Laragon 中，多數情況下使用 `npm run dev` 搭配自動重整即可。

### 3.9 啟動 Laravel 伺服器（若未透過 Laragon 直接指向）

```plaintext
php artisan serve
```

或在 Laragon 中新增虛擬主機，指向 `public` 目錄，將網址設為：

```plaintext
http://nhu-platform.test
```

---

## 4. 啟動 Reverb（WebSocket / Chat）

若你的聊天與即時通知已經接上 Laravel Reverb，開發環境需啟動 Reverb 伺服器：

```plaintext
php artisan reverb:start
```

簡化示意流程：

```plaintext
Client (Browser)
    ↓
WebSocket 連線到 Reverb
    ↓
Reverb 與 Laravel 溝通事件
```

> 若不啟動 `reverb:start`，聊天室/即時通知功能將無法即時更新。

---

## 5. WSL2 / Linux 部署流程（開發 / 測試）

此節說明在 WSL2 或一般 Linux 伺服器上的部署流程（步驟與 Laragon 類似）。

### 5.1 系統更新與基礎套件

以 Ubuntu 為例：

```plaintext
sudo apt update && sudo apt upgrade -y

# 安裝必要套件
sudo apt install -y php php-mbstring php-xml php-curl php-mysql php-zip unzip \
                    mysql-server nodejs npm git
```

> PHP 版本需為 8.2+，若預設版本過舊，需額外加 PPA 或使用其他方式安裝。

### 5.2 建立資料庫與帳號

```plaintext
sudo mysql

CREATE DATABASE nhu_platform CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'nhu_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON nhu_platform.* TO 'nhu_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 5.3 下載專案與 .env 設定

```plaintext
git clone https://github.com/Kevin9212/nhu-platform.git
cd nhu-platform

cp .env.example .env
```

編輯 `.env`，將資料庫與 URL 改為 Linux 環境，例如：

```plaintext
APP_URL=http://your-domain-or-ip

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nhu_platform
DB_USERNAME=nhu_user
DB_PASSWORD=your_password
```

### 5.4 Composer / NPM / Migrate / Build

```plaintext
composer install
php artisan key:generate
php artisan migrate --seed
php artisan storage:link

npm install
npm run build
```

### 5.5 設定 Web Server（Nginx / Apache）

以 Nginx 極簡示意（不含完整設定）：

```plaintext
server {
    server_name your-domain-or-ip;
    root /var/www/nhu-platform/public;

    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
    }
}
```

> 實際部署請依你伺服器需求補上 SSL（HTTPS）、防火牆、安全性設定等。

### 5.6 啟動 Reverb（Linux）

```plaintext
php artisan reverb:start
```

若要在背景執行，可搭配：

```plaintext
nohup php artisan reverb:start &
```

---

## 6. 權限與 Storage 設定（Permissions）

在 Linux／WSL2 環境中，請確保 `storage` 與 `bootstrap/cache` 具備寫入權限：

```plaintext
sudo chown -R www-data:www-data storage bootstrap/cache
sudo chmod -R 775 storage bootstrap/cache
```

> `www-data` 為常見的 Web server 使用者（Nginx/Apache），  
> 若你使用其他帳號，請改成對應的使用者名稱。

---

## 7. 常見問題（FAQ / Troubleshooting）

### 7.1 看到 500 Error 或白畫面

- 檢查 `.env` 內 DB 設定是否正確  
- 執行：

```plaintext
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

### 7.2 找不到資料庫 / SQLite 錯誤

若錯誤訊息提到 `database.sqlite`，代表 `.env` 使用了 `DB_CONNECTION=sqlite`。  
請改為 `mysql` 並設定正確的 `DB_DATABASE`、`DB_USERNAME`、`DB_PASSWORD`。

### 7.3 CSS / JS 沒有載入或畫面跑版

- 確認是否已執行 `npm run dev` 或 `npm run build`  
- 確認 Blade 是否正確使用 `@vite(['resources/css/app.css', 'resources/js/app.js'])`  
- 清掉瀏覽器快取重新整理

---

## 8. 小結（Summary）

本部署手冊說明了在 Windows（Laragon）與 WSL2 / Linux 上部署「NHU 二手交易平台」的完整流程，包括：

- 環境需求與套件安裝  
- .env 設定與資料庫初始化  
- Composer / NPM / Vite / Migrations  
- Storage 連結與 Reverb 啟動  
- 權限設定與常見錯誤排除  

此文件可作為專題報告、系統維運與後續交接的標準部署指引。  
This guide can serve as the standard deployment reference for development, presentation, and maintenance.
