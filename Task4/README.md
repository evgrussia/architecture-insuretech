# Task 4. Проектирование продажи ОСАГО

Файл схемы: `InsureTech_containers_osago.drawio` — дополнение C4-диаграммы из Task 3 контейнерами и связями для онлайн-продажи ОСАГО.

## Бизнес-требования

| Требование | Значение |
|---|---|
| Пиковая нагрузка | 2 500 одновременных пользователей, создающих заявку |
| Бюджет ожидания решения от страховой | ≤ 60 сек |
| UX | Каждое предложение отображается **сразу**, как только пришло |
| Внешние API | Однотипный REST у каждой страховой: `POST /quotes`, `GET /quotes/{id}` |

## Решения

### 1. `osago-aggregator` — нужна ли своя БД и какой API он отдаёт `core-app`

**Своя БД нужна — PostgreSQL.** Основания:
- **Состояние заявки**: маппинг внутреннего `applicationId` ↔ `externalId` в каждой страховой, статусы запросов и пришедших офферов.
- **Идемпотентность Kafka-команд**: если consumer перечитает партицию (rebalance, retry), сервис не должен второй раз создавать заявку в страховой. Решается уникальностью по `(eventId, insuranceCompanyId)`.
- **Outbox-таблица** для событий `OsagoOffer*` (Transactional Outbox, как в Task 3).
- **Восстановление после рестарта pod-а**: незавершённые заявки видны в БД и продолжают опрашиваться.

**API для core-app — НЕ REST, а Apache Kafka.** Два новых топика:

| Топик | Направление | События | Ключ |
|---|---|---|---|
| `osago.applications.commands` | `core-app` → `osago-aggregator` | `CreateOsagoApplication` | `applicationId` |
| `osago.offers.events` | `osago-aggregator` → `core-app` | `OsagoOfferReceived`, `OsagoOfferRejected`, `OsagoOfferTimeout` | `applicationId` |

Почему Kafka:
- **Масштаб.** 2 500 одновременных заявок × до 10 страховых = до 25 000 параллельных интеграций. Синхронный REST между нашими сервисами создаст thread/connection pool starvation в `core-app` и ненужное межсервисное связывание.
- **Буферизация.** Kafka сглаживает всплески; при недоступности `osago-aggregator` команды накапливаются и обработаются после восстановления.
- **Однонаправленный поток событий.** Нам в принципе не нужен синхронный ответ — UX строится поверх стрима.
- **Согласованность с Task 3.** Платформа Kafka уже есть, повторно используем без новых компонентов.
- **Партиционирование по `applicationId`** даёт правильный порядок и облегчает идемпотентность: все события одной заявки → одна партиция → один consumer pod в группе.

### 2. API между web-app и `core-app` — REST + Server-Sent Events

| Эндпоинт | Протокол | Назначение |
|---|---|---|
| `POST /api/osago/applications` | REST/JSON | Создаёт заявку, возвращает `applicationId` сразу (не ждёт страховых) |
| `GET /api/osago/applications/{id}/offers/stream` | **Server-Sent Events** (`text/event-stream`) | Long-lived соединение, сервер пушит каждое предложение сразу же по приходу |
| `GET /api/osago/applications/{id}/offers` | REST/JSON | Список накопленных офферов (для перезагрузки страницы / fallback) |

**Почему именно SSE, а не WebSocket / long polling:**
- SSE — одностороннее push (сервер → браузер). Этого ровно достаточно: нам не нужен полнодуплекс.
- Чисто HTTP, легко проходит через корпоративные прокси и API Gateway.
- Auto-reconnect и `Last-Event-ID` встроены в браузер.
- Меньше overhead и проще тестировать, чем WebSocket.
- Long polling — устаревший подход с большим количеством висящих запросов, хуже UX.

**На схеме новая стрелка** (оранжевая) от API Gateway к Web App с подписью `[SSE] text/event-stream`.

### 3. Учёт того, что сервисы работают в нескольких репликах

Это ключевая часть: SSE в реплицированном бэкенде требует осознанного fan-out.

| Аспект | Решение |
|---|---|
| **Rate Limit** | Distributed через **Managed Redis** (token bucket). Иначе при N pod-ах фактический лимит умножается на N. |
| **SSE-сокет vs Kafka-партиция** | SSE-сокет «прибит» к одному pod (sticky). Kafka consumer group раздаёт партиции по подам, и pod, прочитавший событие, может быть НЕ тем, что держит SSE. **Решение** — публикуем offer в **Redis Pub/Sub** канал `osago.offers.{applicationId}`. Любой pod, получивший событие из Kafka, паблишит в канал; pod, держащий SSE на этот `applicationId`, подписан и тут же отдаёт в браузер. Альтернативы (consistent-hash routing на ALB, отдельная consumer group для каждого pod) хуже по эксплуатации/трафику. |
| **`osago-aggregator` в нескольких pod-ах** | Kafka consumer group автоматически распределяет команды по подам. Состояние заявки — в БД, поэтому любой pod может продолжить обработку. Идемпотентность по `eventId`. |
| **Circuit Breaker** | Per-pod (in-memory). При ≥ 10 подах независимое срабатывание CB на разных pod-ах даёт желаемый эффект защиты от каскада без необходимости distributed CB. |
| **Outbox-publisher** | Может быть один pod (singleton с leader election через k8s lease) или несколько с advisory-locking по строкам outbox. Я выбираю несколько pod-ов с `SELECT ... FOR UPDATE SKIP LOCKED` в PostgreSQL — горизонтально масштабируется без leader election. |

### 4. Паттерны отказоустойчивости

Значки на схеме: `RL` (синий), `CB` (красный), `R` (зелёный), `T` (жёлтый), `B` (фиолетовый).

| Где | Что | Параметры |
|---|---|---|
| **API Gateway → core-app** (`POST /osago/applications`) | **RL — Rate Limit** | 1 заявка/мин/userId; общий QPS на endpoint ≤ 200; distributed (Redis) |
| **API Gateway → Web App** (SSE) | **T — Timeout** на соединение | 75 сек (60 сек бизнес-бюджет + 15 сек запас), keep-alive ping раз в 15 сек |
| **osago-aggregator → каждая страховая** | **CB — Circuit Breaker** | Per insurance company: open при error-rate > 50% за 1 мин, half-open через 30 сек |
| **osago-aggregator → каждая страховая** | **R — Retry** | На сетевые ошибки и 5xx, 3 попытки с exp. backoff + jitter, в рамках общего бюджета 60 сек |
| **osago-aggregator → каждая страховая** | **T — Timeout** | Per-HTTP-call 5–10 сек (даёт 2–3 ретрая в бюджете 60 сек). Общий бюджет на заявку — 60 сек: по таймауту публикуем `OsagoOfferTimeout` |
| **osago-aggregator → каждая страховая** | **B — Bulkhead** | Изолированные пулы соединений per insurance company (один тормозной партнёр не съедает ресурсы остальных) |
| **osago-aggregator → каждая страховая** (опц.) | **RL** на исходящие | Если у страховой жёсткий QPS-limit — не превышаем |

### 5. Карта изменений vs Task 3

| Что добавлено | Тип |
|---|---|
| `osago-aggregator` (контейнер) | новый |
| `osago-aggregator DB` (PostgreSQL) + outbox-таблица | новый |
| `osago-aggregator outbox-publisher` (worker) | новый |
| Топик `osago.applications.commands` | новый |
| Топик `osago.offers.events` | новый |
| `core-app` consumer для `osago.offers.events` | новая роль |
| `core-app` outbox-producer для `osago.applications.commands` | новая роль |
| API Gateway / Ingress (Envoy) | новый контейнер на схеме (логически уже был в Task 1) |
| SSE-эндпоинт `core-app → web-app` | новый канал |
| Redis Pub/Sub fan-out для SSE | новая роль для существующего Managed Redis |

Декомпозиция функциональности **не менялась**: вся бизнес-логика ОСАГО (валидация заявки, выбор оффера, оформление полиса) осталась в `core-app`; `osago-aggregator` отвечает только за общение со страховыми, как и решено в условии.
