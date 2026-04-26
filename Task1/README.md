# Task 1. Технологическая архитектура InsureTech (to-be)

Файл схемы: `InureTech_технологическая_архитектура_to-be.drawio` — открыть в [draw.io / diagrams.net](https://app.diagrams.net/).

## Требования бизнеса (вход)

| Параметр | Значение |
|---|---|
| География | Все регионы и часовые пояса РФ |
| Доступность | 99,9% (≈ 8,76 ч даунтайма в год) |
| RTO | 45 мин |
| RPO | 15 мин |
| Скорость загрузки | Одинаковая во всех регионах |
| Объём данных | 50 GB (клиенты, продукты/тарифы, заявки) |
| Профиль нагрузки | Значительный рост, 24/7 |

## 1. Стратегия масштабирования

**Выбрано: горизонтальное масштабирование** для stateless-сервисов.

- **Почему горизонтальное:** экономически эффективнее (платим за пиковые ресурсы только в моменты пика), отказоустойчивость встроена, нативно ложится на K8s + HPA + Cluster Autoscaler.
- **Вертикальное** оставляем как первый шаг для PostgreSQL (50 GB — небольшой объём, шардирование преждевременно). Начинаем с одного крупного инстанса с возможностью увеличения CPU/RAM.

Конкретно:
- Pod-уровень: HPA по CPU > 70% и memory > 80%.
- Node-уровень: Cluster Autoscaler.
- БД: вертикальное + read replica, шардирование откладываем.

## 2. Зоны доступности

**Выбрано: 3 зоны доступности** в одном регионе Yandex Cloud (`ru-central1-a`, `ru-central1-b`, `ru-central1-d`).

- 3 AZ дают math availability ≈ 99,9975% по compute, что покрывает целевые 99,9%.
- Распределение Active-Active через Yandex ALB.
- Резерв мощности рассчитан так, чтобы потеря одной AZ (≈ 33%) поглощалась за счёт HPA в оставшихся двух.

Multi-region (DR) — опциональная **cold standby** площадка в `ru-central2`: cross-region replication Object Storage + восстановление PostgreSQL из PITR-бэкапа. Достаточно для текущего SLA, разворачивается при росте требований до 99,99%.

## 3. Kubernetes — конфигурация

**Выбрано: один растянутый региональный кластер Managed K8s** (control plane в 3 AZ, etcd quorum из 3 узлов; node-группы — по одной в каждой AZ).

**Почему растянутый, а не отдельные кластеры на каждую AZ:**
- Единый CI/CD pipeline и пространство имён, без сложности multi-cluster service mesh.
- Нативный zone-aware scheduling и `topologySpreadConstraints` Kubernetes равномерно распределяют поды.
- Yandex Managed Kubernetes гарантирует доступность control plane при отказе одной AZ.
- Для целевых 99,9% этого достаточно.

**Когда стоит перейти на отдельные кластеры:** при SLA 99,99%+ и/или регуляторном требовании blast-radius изоляции — тогда federation/multi-cluster gateway + GitOps на каждый кластер.

> Этот выбор и его обоснование вынесены отдельным комментарием на схеме (блок «ПРИНЯТЫЕ РЕШЕНИЯ И ОБОСНОВАНИЯ», п. 3).

## 4. Балансировка нагрузки и health-checks

Слои:
1. **Yandex Cloud DNS** + Health Check — глобальная точка входа, TTL 60 с, переключение на резервный endpoint при сбое.
2. **Yandex CDN** — статика и кеш ответов; PoP-узлы по РФ обеспечивают одинаковую скорость загрузки независимо от региона пользователя.
3. **Smart Web Security (WAF + DDoS Protection)** — защита периметра.
4. **Network Load Balancer (L4)** — TLS termination, публичный IP, проброс на ALB.
5. **Application Load Balancer (L7)** — backend-groups в 3 AZ; HTTP-проверки `/health` каждые 5 секунд.
6. **API Gateway** — rate limiting, аутентификация на уровне API.
7. **K8s Ingress (Envoy)** — внутрикластерная маршрутизация.
8. **Service ClusterIP** + readiness/livenessProbe — на уровне подов.

Health-checks (отображены на схеме):

| Где | Что проверяет | Интервал | Пороги |
|---|---|---|---|
| Yandex Cloud DNS | Endpoint NLB | 30 с | 2 неудачи → failover |
| ALB | Backend pods (`/health`) | 5 с | timeout 2 с, 2 неудачи |
| K8s | livenessProbe / readinessProbe | 5–10 с | per-deployment |
| Managed PostgreSQL | Heartbeat кластера | 5 с | failover < 60 с |

## 5. Фейловер-стратегия (на уровне клиента)

**Active-Active с многоуровневым автоматическим failover:**

1. **Уровень клиента** — DNS health check Yandex Cloud DNS: при недоступности NLB endpoint автоматически переключает на резервный (TTL 60 с).
2. **Уровень региональной балансировки** — ALB исключает упавшую backend-group (AZ) из ротации по HC за 5–10 секунд.
3. **Уровень Pod** — kube-proxy убирает Pod из endpoints при failed readinessProbe.
4. **Уровень БД** — автоматический failover Master → Sync Replica средствами Managed Service for PostgreSQL за < 60 секунд.

**Сценарий «упала вся AZ»:** в течение 60 секунд 100% трафика переходит на оставшиеся 2 AZ. Это сильно меньше RTO 45 мин.

> Failover отражён на схеме отдельной красной пунктирной стрелкой `DNS Health Check`.

## 6. База данных — конфигурация

**Выбрано: Managed Service for PostgreSQL, кластер из 3 узлов:**
- **Master** в `ru-central1-a` (write).
- **Sync Replica** в `ru-central1-b` (потенциальный failover-master, RPO ≈ 0).
- **Async Replica** в `ru-central1-d` (read-only / аналитика, резерв).

**Репликация:** synchronous между Master и Sync Replica → потеря 0 транзакций при отказе Master. Это намного жёстче целевого RPO 15 мин.

**Резервное копирование:**
- WAL-archive в Yandex Object Storage **каждые 5 минут** (PITR-восстановление).
- Полный snapshot **раз в час** в Object Storage.
- Гарантирует RPO ≤ 15 минут для любого сценария потери всей реплики/региона.
- Cross-region replication Object Storage в DR-площадку.

**Шардирование: НЕ применяем.**

Обоснование:
- 50 GB полностью размещаются на одном узле.
- Шардирование вводит сложность (роутинг, distributed transactions, reshard-операции), не оправданную текущим объёмом.
- Сначала используем partitioning по дате/client_id для горячих таблиц.
- Когда задумываться о шардировании: рост до 1+ TB или когда write-нагрузка на Master перестаёт масштабироваться вертикально. Кандидат — Citus по `client_id`.

> Решение по шардированию явно отражено комментарием на схеме (блок «ПРИНЯТЫЕ РЕШЕНИЯ И ОБОСНОВАНИЯ», п. 6).

**Фреймворк конфигурации кластера:** `etcd`-управляемая конфигурация Yandex Managed Service for PostgreSQL (внутри использует Patroni для координации failover) — это указано на схеме для прозрачности.

## 7. Дополнительные элементы архитектуры

- **Managed Redis** (master + replica) — кэш для `client-info` и `core-app`.
- **Managed Kafka** (RF=3, `min.insync.replicas=2`) — основа для перехода на event-driven (см. Task 3).
- **Object Storage** — статика для CDN и backup-хранилище для PostgreSQL.
- **Yandex Lockbox** — секреты.
- **Yandex KMS** — шифрование at-rest для дисков и БД.
- **Yandex IAM** + **Audit Trails** — RBAC и аудит.
- **Yandex Monitoring + Cloud Logging** — мониторинг с алертами при падении AZ.
- **Container Registry + Argo CD / GitLab CI** — CI/CD.

## 8. Расчёт SLA

- AZ availability ≈ 99,95%.
- 3 AZ в Active-Active: `1 − (1 − 0,9995)^3 ≈ 99,9999%` по compute.
- PostgreSQL HA failover < 60 с, его вклад в доступность пренебрежимо мал.
- Целевые 99,9% обеспечены с большим запасом.
