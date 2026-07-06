# README-FORK — отличия форка highscrren-dotcom от upstream

> Upstream: [backtest-kit/backtest-kit-redis-mongo-docker](https://github.com/backtest-kit/backtest-kit-redis-mongo-docker).
> Роль в нашем стеке: **durable-персистенция** для paper/live (позиции переживают
> рестарт; см. `paperhands/agent/notes/fork-map.md`). Ветка правок — `integration`
> (master = чистый upstream для ребейзов).

## Отличия от upstream

1. **Фикс коллизии свечей мульти-биржи**: `exchangeName` добавлен в ключ upsert'а
   (`CandleDbService.create`) и в уникальный индекс `Candle.schema`
   (`{exchangeName, symbol, interval, timestamp}`); апстрим хардкодил
   `"ccxt_binance"` и индексировал без биржи — свечи разных бирж коллидировали.
   ⚠️ На существующей базе апстрима индекс надо перестроить (dropIndex + syncIndexes).
2. **`CC_CANDLE_EXCHANGE_NAME`** (env) вместо хардкода имени биржи.
3. **Redis-пароль из окружения** в `docker/redis/docker-compose.yaml`
   (`${CC_REDIS_PASSWORD:-mysecurepassword}`).

## Известные ограничения апстрима (не чиним, помним)

- Mongo поднимается без auth (локальный дефолт) — для VPS закрывать сетью/паролем.
- Кэши TTL=-1 (растут неограниченно), свечи пишутся по одной (медленный warmCandles).
- Пин backtest-kit@15.0.0; наш хаб example — 14.1.0: все 16 Persist-адаптеров
  совместимы по сигнатурам (проверено по исходникам форка paperhands), переносится
  без правок.
- Тестов в апстриме нет.
