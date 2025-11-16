# NHU 二手交易平台專題 Wiki  
# NHU Second-hand Trading Platform – Project Wiki

本 Wiki 用於記錄「NHU 二手交易平台」專題之整體設計與實作過程，包含系統需求、架構設計、資料庫 schema、後端與前端實作細節、測試計畫與未來改進方向。

This Wiki documents the overall design and implementation of the “NHU Second-hand Trading Platform” project, including system requirements, architectural design, database schema, backend and frontend implementation details, testing plan, and future improvements.

---

## 1. 系統簡介 / System Overview

本系統以南華大學學生為主要使用者，提供一個安全且便利的校園二手交易平台，支援商品刊登、搜尋、收藏、線上議價、即時聊天、訂單管理與評價機制等功能。

The system targets NHU students and provides a safe and convenient platform for campus second-hand trading. It supports item posting, searching, favoriting, online negotiation, real-time chat, order management, and rating features.

---

## 2. 目前開發狀態 / Current Development Status

- Backend (Laravel) – 部分模組已完成，持續開發中  
- Frontend (Blade + Tailwind + Bootstrap) – 主要頁面雛形已建立  
- Database (MySQL) – 主要資料表已設計並可運作  
- Real-time Features (Reverb) – 規劃中／部分測試中

- Backend (Laravel) – some modules implemented, ongoing development  
- Frontend (Blade + Tailwind + Bootstrap) – main page layouts created  
- Database (MySQL) – core tables designed and operational  
- Real-time Features (Reverb) – under design / partial experimentation

---

## 3. Wiki 章節導覽 / Wiki Structure

- [System Architecture 系統架構](System-Architecture)  
- [Database Schema 資料庫設計](Database-Schema)  
- [Features 功能說明](Features)  
- [API Documentation API 文件](API-Documentation)  
- [Frontend Structure 前端結構](Frontend-Structure)  
- [Deployment Guide 部署說明](Deployment-Guide)  
- [Testing Plan 測試計畫](Testing-Plan)  

---

## 4. 撰寫原則 / Documentation Policy

- 開發過程中持續更新本文與各子頁面。  
- 若功能尚未完成，將於對應段落標註 *In Progress* 或 *Planned*.  
- 若未來有重大架構調整，於 Changelog 中記錄版本差異。

During development, this Wiki will be continuously updated.  
For unfinished features, the corresponding sections will be explicitly marked as *In Progress* or *Planned*.  
Major architectural changes will be recorded and versioned in the Changelog.
