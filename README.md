# 網路銀行系統（Django 版）

小組課程專案：模擬網路銀行的登入、查詢餘額、約定轉帳與交易紀錄功能。
本 repo 是 **Django REST Framework 版本**；同一專案後續以 Spring Boot 重寫，請見 [bankproj4](https://github.com/lien-123/bankproj4)。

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

## 技術重點
- **交易一致性**：轉帳使用 `transaction.atomic()` 與 `select_for_update()`，扣款、入帳與交易紀錄在同一個資料庫交易中完成，避免餘額不一致
- **權限控管**：API 預設需登入（`IsAuthenticated`），且只能操作自己名下的帳戶與收款人
- **輸入驗證**：金額須為正數、餘額不足時拒絕轉帳
- **資料模型**：Account、Payee、Transaction、AuditLog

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
