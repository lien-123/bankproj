# 網路銀行系統（Django 版）

本系統模擬網路銀行的登入、餘額查詢、約定轉帳與交易紀錄功能。本 repo 為以 Django REST Framework 開發的第一版原型；同一專案的最終版本以 Spring Boot 重寫，請見 [bankproj4](https://github.com/lien-123/bankproj4)。

## 專案資訊

| 項目 | 內容 |
|---|---|
| 類型 | 國立中央大學資管系「系統分析與設計」課程小組專案 |
| 期間 | 2025 年 11 月 |
| 我的角色 | 後端開發與前後端串接 |

## 我負責的部分
- **後端 API 設計與實作**：帳戶、約定收款人、轉帳、交易紀錄等 REST API
- **前後端串接**：前端頁面以 `fetch` 呼叫 API，搭配 Token 驗證維持登入狀態

## 功能
| 功能 | API |
|---|---|
| 登入 / 登出（Token 驗證） | `POST /api/login/`、`POST /api/logout/` |
| 查詢本人帳戶與餘額 | `GET /api/accounts/` |
| 查詢約定收款人 | `GET /api/payees/` |
| 轉帳給約定收款人 | `POST /api/transfer/` |
| 查詢交易紀錄 | `GET /api/transactions/` |

## 系統設計
- **交易一致性**：轉帳使用 `transaction.atomic()` 與 `select_for_update()` 鎖定帳戶資料列，扣款、入帳與交易紀錄在同一個資料庫交易中完成，避免並行請求造成餘額不一致
- **資料模型**：Account、Payee、Transaction

## 安全設計
- **存取控制**：API 預設需登入（`IsAuthenticated`），且使用者只能操作自己名下的帳戶與收款人
- **輸入驗證**：轉帳金額須為正數，餘額不足時拒絕轉帳

## 技術棧
Python · Django 5 · Django REST Framework · SQLite · HTML / JavaScript

## 執行方式
```bash
python -m venv .venv
.venv\Scripts\activate        # macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
開啟 http://127.0.0.1:8000/ 。可在 `/admin/` 建立帳戶與收款人測試資料。
