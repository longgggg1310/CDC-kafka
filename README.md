# 🧩 Change Data Capture (CDC) Demo — PostgreSQL ➜ Debezium ➜ Kafka


## Provision the infrastructure
Dựng toàn bộ stack (PostgreSQL, Kafka, Zookeeper, Debezium, Schema Registry, Control Center, …):

```shell
docker compose -f docker-compose up -d
```
## Register connectors

Sau khi hạ tầng đã sẵn sàng, đăng ký Debezium PostgreSQL Connector để Debezium có thể đọc WAL log của PostgreSQL và đẩy event vào Kafka.


Script bash `run.sh` dùng để đăng kí connector vào kafka
File `postgresql-cdc.json` là file cấu hình connector để để định nghĩa cách Debezium kết nối đến PostgreSQL.

```shell
bash streaming_demo/run.sh register_connector configs/postgresql-cdc.json
```

Nếu thành công, bạn sẽ thấy :

```shell
Registering a new connector from configs/postgresql-cdc.json
HTTP/1.1 201 Created
Date: Mon, 18 Mar 2025 04:26:52 GMT
Location: http://localhost:8083/connectors/devices-cdc
Content-Type: application/json
Content-Length: 370
Server: Jetty(9.4.44.v20210927)

{"name":"devices-cdc","config":{"connector.class":"io.debezium.  connector.postgresql.PostgresConnector","database.hostname":"po    stgresql","database.port":"5432","database.user":"k6","database    .password":"k6","database.dbname":"k6","plugin.name":"pgoutput"    ,"database.server.name":"test","table.include.list":"public.dev    ices","name":"devices-cdc"},"tasks":[],"type":"source"}
```


## Initialize the database

Tạo bảng devices và gen dữ liệu Python:

```shell
# Create an empty table in PostgreSQL
python streaming_demo/utils/create_table.py
# Periodically insert a new record to the table
python streaming_demo/utils/insert_table.py
```

## Observe new records on Kafka

Access the `control center` at the address `http://localhost:9021/` to see the new records
![control center](./imgs/control-center.png)

You can also verify whether your CDC connecter has been registered successfully in `control center`
![cdc connector](./imgs/cdc-connector.png)


## In conclusion
Luồng hoạt động cụ thể

┌──────────────────┐
│ PostgreSQL DB │
│ (có WAL log) │
└──────┬───────────┘
│ (1) Ghi log khi dữ liệu thay đổi
▼
┌──────────────────┐
│ Debezium │
│ (đọc WAL log) │
└──────┬───────────┘
│ (2) Convert thành event JSON
▼
┌──────────────────┐
│ Kafka Connect │
│ (chạy connector) │
└──────┬───────────┘
│ (3) Gửi event
▼
┌──────────────────┐
│ Kafka Broker │
│ (topic: postgres.public.devices) │
└──────────────────┘