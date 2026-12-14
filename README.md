Сравнение скорости записи и чтения Redis и PostgreSQL на Go.

## Что делает:

Записывает 10 000 пар ключ-значение в PostgreSQL и Redis,
затем читает их обратно. Замеряет время каждой операции
и выводит количество операций в секунду (ops/sec).

## Запуск

```bash
docker run -d --name my-redis -p 6379:6379 redis\

```bash
docker run -d --name my-postgres -e POSTGRES_USER=test -e POSTGRES_PASSWORD=test -e POSTGRES_DB=benchmark -p 5433:5432 postgres:17

go mod tidy
go run .
