# order_service

Demo service in microservice architecture

以 CodeIgniter 4 撰寫的訂單服務（Order Service），作為微服務架構課程與 Anser 系列專案（例如 Anser-EDA 的訂單 Saga）的示範服務。服務透過 CodeIgniter4-Burner（`monken/codeigniter4-burner-roadrunner`）以 RoadRunner 執行，資料庫使用 PostgreSQL。

> **狀態：** 最後一次提交為 2023-11-30（`dev` 分支），之後未再維護。

## 環境需求

- Docker 與 Docker Compose

`docker-compose.yml` 會啟動兩個容器：

| 服務 | 映像檔 | 對外連接埠 |
| --- | --- | --- |
| `order-service` | `webdevops/php:8.1`（掛載 `./app`） | `8082` → 容器內 `8080` |
| `order_DB` | `postgres:11.12`（資料庫 `order`） | `8320` → 容器內 `5432` |

## 指令

### 初次部署
初次部署環境請記得建立 `anser_project_network` 網路，以利服務間的溝通。

```bash
docker network create anser_project_network
```

### 啟動環境
```bash
docker compose up
# 或在背景執行
docker compose up -d
```
當你執行 `docker compose up` 後，容器會執行 `app/start_service.sh`：若沒有 `vendor` 資料夾就先 `composer install`，若沒有 RoadRunner 執行檔就執行 `php spark burner:init RoadRunner`，最後以 `php spark burner:start` 打開伺服器。

`docker-compose.yml` 預設為 Mac 環境設定：
- 在 Windows 上請將 `platform: linux/x86_64` 註解掉。
- 在 Windows 上請改用檔案中註解的 `command`（會先移除 `start_service.sh` 的 `\r` 換行字元）。

### 關閉開發環境
```bash
docker-compose down
```

### 初始化資料庫
建立 `order` 與 `order_product` 資料表：
```bash
docker-compose exec order-service php spark migrate
```

資料庫連線設定在 `app/.env`（`database.default.*`，主機為 `order_DB`、驅動為 `Postgre`）。

## 可用 API

請參考根目錄下的 `Order Service.postman_collection.json` 檔案，將可使用的 API 匯入 Postman 中。

### `api/v1`（REST）

所有請求都需要帶上 `X-User-key` 標頭，否則回傳 `401`。

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| `GET` | `/api/v1/order?limit=10&offset=0&isDesc=desc` | 取得該使用者的訂單清單 |
| `GET` | `/api/v1/order/{orderKey}` | 取得單一訂單資訊（含商品） |
| `POST` | `/api/v1/order` | 建立訂單，JSON 內容為 `o_key` 與 `product_detail`（每項含 `p_key`、`price`、`amount`）；同一個 `o_key` 重複建立時直接回傳原訂單總額 |
| `DELETE` | `/api/v1/order/{orderKey}` | 刪除訂單 |

### `api/vDtm`（給分散式交易使用）

所有參數都放在 JSON 內容中，並以 `u_key` 欄位識別使用者：

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| `POST` | `/api/vDtm/order/list` | 訂單清單（`limit`、`offset`、`isDesc`） |
| `POST` | `/api/vDtm/order/show` | 單一訂單（`o_key`） |
| `POST` | `/api/vDtm/order/create` | 建立訂單（`o_key`、`productDetailArr`） |
| `POST` | `/api/vDtm/order/delete` | 刪除訂單（`o_key`） |

## 測試

測試位於 `app/tests/v1/OrderTest.php` 與 `app/tests/vDtm/DtmOrderTest.php`，可在容器內執行：

```bash
docker-compose exec order-service ./vendor/bin/phpunit
```

## 專案結構

```
├── app/                         # CodeIgniter 4 專案
│   ├── app/Controllers/v1       # REST API
│   ├── app/Controllers/Dtm      # vDtm API
│   ├── app/Filters              # UserFilter（X-User-key）、UserDtmFilter（u_key）
│   ├── app/Models/v1            # 訂單 Model 與商業邏輯
│   ├── app/Database/Migrations  # order、order_product 資料表
│   ├── tests/
│   └── start_service.sh         # 容器啟動腳本
├── docker-compose.yml
└── Order Service.postman_collection.json
```

## 授權

`app/LICENSE` 為 CodeIgniter 4 應用程式骨架附帶的 MIT 授權。
