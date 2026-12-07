# QuickBite – Cấu hình biến môi trường qua tệp `.env`

## Cấu trúc

```
.
├── quickbite-db/                    # DB độc lập, tạo mạng quickbite-net
├── quickbite-project/
│   ├── .env.example                 # ← nộp: mẫu cấu hình, mật khẩu đã ẩn
│   ├── .env                         # cấu hình thật – KHÔNG commit (.gitignore)
│   ├── docker-compose.yml           # ← nộp: dùng ${...} thay giá trị cứng
│   └── user-service/ restaurant-service/ order-service/ notification-service/
└── homework/session_05/exercise_03/env_config.png
```

## Chạy

```bash
cd quickbite-db && docker compose up -d              # DB + mạng quickbite-net
cd ../quickbite-project
cp .env.example .env                                 # rồi điền mật khẩu thật
docker compose config                                # kiểm tra nội suy
docker compose up -d
```

## Biến trong `.env`

| Nhóm | Biến |
|---|---|
| Dùng chung | `DB_HOST`, `DB_PORT` |
| User | `USER_DB_NAME`, `USER_DB_USERNAME`, `USER_DB_PASSWORD`, `USER_SERVER_PORT` |
| Restaurant | `RESTAURANT_DB_NAME`, `RESTAURANT_DB_USERNAME`, `RESTAURANT_DB_PASSWORD`, `RESTAURANT_SERVER_PORT` |
| Order | `ORDER_DB_NAME`, `ORDER_DB_USERNAME`, `ORDER_DB_PASSWORD`, `ORDER_SERVER_PORT` |
| Notification | `NOTIFICATION_DB_NAME`, `NOTIFICATION_DB_USERNAME`, `NOTIFICATION_DB_PASSWORD`, `NOTIFICATION_SERVER_PORT` |

Tiền tố `USER_`, `RESTAURANT_`, `ORDER_`, `NOTIFICATION_` giúp **4 service dùng chung một file `.env`
mà không đè key của nhau** (cả 4 đều cần `DB_NAME`, `DB_PASSWORD`, `SERVER_PORT`...).

## Cách nội suy trong `docker-compose.yml`

Docker Compose tự đọc `.env` cùng thư mục và thay `${TÊN_BIẾN}` trước khi tạo container:

```yaml
quickbite-user:
  ports:
    - "${USER_SERVER_PORT}:${USER_SERVER_PORT}"
  environment:
    SERVER_PORT: ${USER_SERVER_PORT}
    SPRING_DATASOURCE_URL: jdbc:postgresql://${DB_HOST}:${DB_PORT}/${USER_DB_NAME}
    SPRING_DATASOURCE_USERNAME: ${USER_DB_USERNAME}
    SPRING_DATASOURCE_PASSWORD: ${USER_DB_PASSWORD}
```

`order-service` cũng lấy cổng của service khác từ biến: `http://quickbite-user:${USER_SERVER_PORT}`.

## Kiểm thử

`docker compose config` in ra cấu hình hoàn chỉnh, mọi `${...}` đã được phân giải
(ví dụ `jdbc:postgresql://quickbite-db:5432/quickbite_user_db`, `published: "8081"`), không lỗi cú pháp.
Sau đó `docker compose up -d` → 4 container `Up`, `/actuator/health` của cả 4 trả về `UP`.

![docker compose config](homework/session_05/exercise_03/env_config.png)

> Mật khẩu trong ảnh là mật khẩu demo của môi trường học (khớp `quickbite-db/init-db.sql`).
> Với môi trường thật, không chụp/chia sẻ output `docker compose config` vì nó in ra cả mật khẩu.
