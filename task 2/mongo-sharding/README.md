## Как запустить

Сначала инициализируем Replica Set для Config Server и обоих шардов, затем подключим mongos.

```shell
docker compose up -d configsvr shard1 shard2
```

Инициализация Config Server

```shell
docker compose exec -T configsvr mongosh --port 27017 --quiet <<EOF
rs.initiate({
  _id: "configRS",
  configsvr: true,
  members: [
    { _id: 0, host: "configsvr:27017" }
  ]
})
EOF
```
Инициализация первого и второго шаров
```shell
docker compose exec -T shard1 mongosh --port 27017 --quiet <<EOF
rs.initiate({
  _id: "shard1RS",
  members: [
    { _id: 0, host: "shard1:27017" }
  ]
})
EOF

docker compose exec -T shard2 mongosh --port 27017 --quiet <<EOF
rs.initiate({
  _id: "shard2RS",
  members: [
    { _id: 0, host: "shard2:27017" }
  ]
})
EOF
```
## Как проверить

Проверка Replica Set: проверяем 1 и 2 шарды
```shell
docker compose exec -T shard1 mongosh --port 27017 --quiet <<EOF
rs.status()
EOF

docker compose exec -T shard2 mongosh --port 27017 --quiet <<EOF
rs.status()
EOF
```

Проверка Config Server
```shell
docker compose exec -T configsvr mongosh --port 27017 --quiet <<EOF
rs.status()
EOF
```

В каждом случае ожидаем состояние PRIMARY у единственного узла Replica Set

После инициализации всех трёх Replica Set запускаем mongos

```shell
docker compose up -d mongos
```
Проверяем его
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
db.adminCommand({ ping: 1 })
EOF
```

Добавление шардов в кластер
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
sh.addShard("shard1RS/shard1:27017")
sh.addShard("shard2RS/shard2:27017")
sh.status()
EOF
```

Создание БД и шардированной коллекции
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
use somedb
db.helloDoc.createIndex({ _id: "hashed" })
sh.enableSharding("somedb")
sh.shardCollection("somedb.helloDoc", { _id: "hashed" })
sh.status()
EOF
```

Наполнение коллекции
```shell
scripts/mongo-init.sh
```

Проверка количества документов
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
use somedb
db.helloDoc.countDocuments()
EOF
```
Ожидаем 1000

Количество документов на первом и втором шардах
```shell

docker compose exec -T shard1 mongosh --port 27017 --quiet <<EOF
use somedb
db.helloDoc.countDocuments()
EOF

docker compose exec -T shard2 mongosh --port 27017 --quiet <<EOF
use somedb
db.helloDoc.countDocuments()
EOF
```
![docs_on_shards.png](docs_on_shards.png)

Проверка распределения через mongos. Команда показывает распределение коллекции между шардами, включая размеры и 
количество документов по шардам.
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
use somedb
db.helloDoc.getShardDistribution()
EOF
```
![docs_mongos.png](docs_mongos.png)

Можно посмотреть состояние кластера
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
sh.status()
EOF
```

Запуск приложения
```shell
docker compose up -d
```

### На локальной машине

Откройте в браузере http://localhost:8080
![localhost.png](localhost.png)![img.png](img.png)
