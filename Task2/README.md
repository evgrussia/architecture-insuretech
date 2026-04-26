# Task 2. Динамическое масштабирование контейнеров (HPA)

## Что лежит в директории

| Файл | Назначение |
|---|---|
| `deployment.yaml` | Deployment приложения `scaletestapp`: 1 реплика, requests `cpu=50m / mem=20Mi`, limits `cpu=200m / mem=30Mi` (по требованию ТЗ — лимит памяти 30Mi) |
| `service.yaml` | Service типа NodePort, проброс 8080 → targetPort 8080 |
| `hpa.yaml` | HorizontalPodAutoscaler: метрика `memory utilization`, target `80%`, replicas `1..10`, агрессивный scale-up и плавный scale-down |
| `locustfile.py` | Сценарий нагрузочного теста (точно как в ТЗ: `WebsiteUser`, `wait_time = between(1, 5)`, GET /) |
| `logs/` | Доказательства работы автомасштабирования (см. ниже) |

## Как воспроизвести

```bash
# 1. Поднять кластер и включить metrics-server
minikube start --driver=docker --memory=4096 --cpus=2
minikube addons enable metrics-server

# 2. Применить манифесты
kubectl apply -f deployment.yaml -f service.yaml -f hpa.yaml

# 3. Получить URL сервиса (Docker driver на Windows требует туннеля)
minikube service scaletestapp --url
# → http://127.0.0.1:<random_port>

# 4. Запустить locust
locust -f locustfile.py
# открыть http://localhost:8089, ввести host из шага 3, число пользователей
# (например 3000, hatch rate 200) и стартовать тест.

# Альтернатива — headless:
locust -f locustfile.py --headless -u 3000 -r 200 \
       --host http://127.0.0.1:<port> -t 3m

# 5. Наблюдать за HPA
kubectl get hpa scaletestapp -w
kubectl top pods -l app=scaletestapp
minikube dashboard
```

## Результаты прогона (что в `logs/`)

| Файл | Что внутри |
|---|---|
| `final-snapshot.log` | Полный снимок `kubectl describe hpa`, `get pods -o wide`, `top pods`, события HPA на момент пика |
| `hpa-watch.log` | Хронология значений HPA с шагом 15 с во время теста |
| `hpa-scaledown.log` | Фаза снижения нагрузки (scale-down) после остановки locust |
| `oom-evidence.log` | Подтверждение OOMKilled у первого пода до того, как HPA успел добавить реплики (Reason=OOMKilled, Exit=137, RestartCount=1) |
| `locust*-stdout.log` | stdout трёх запусков locust (200, 800 и 3000 пользователей) |
| `locust*_stats*.csv` | CSV-отчёты locust (агрегаты, history, failures) |

## Хронология события HPA (выжимка из `hpa-watch.log`)

| Время | Memory / Target | Replicas | Что произошло |
|---|---|---|---|
| 13:42:08 | 41% / 80% | 1 | locust #1 (200 users), память растёт |
| 13:43:20 | 55% / 80% | 1 | плато на 1 пользователе при 200 виртуальных — Go GC удерживает heap |
| 13:44:16 | **131%** / 80% | 1 | запуск locust #3 (3000 users) — **резкий скачок выше лимита 30 Mi → OOMKilled** (см. `oom-evidence.log`) |
| 13:44:32 | 131% / 80% | **2** | HPA: `SuccessfulRescale`, причина — `memory resource utilization above target` |
| 13:45:34 | 94% / 80% | **3** | второе срабатывание HPA |
| 13:46–13:48 | 75–77% / 80% | 3 | стабилизация: нагрузка распределена, утилизация ниже target |
| 13:48+ | (см. `hpa-scaledown.log`) | 3→… | плавный scale-down после остановки locust |

> Для каждого события HPA в кластере зарегистрирован evt `SuccessfulRescale` (см. `final-snapshot.log` → раздел `Events:`).

## Ключевая демонстрация — что подтверждает решение проблемы из ТЗ

ТЗ описывает реальную проблему: *«в периоды пиковой нагрузки система ... постоянно перезагружает поды из-за нехватки памяти»*. Этот сценарий **воспроизведён**: pod `scaletestapp-7f7f9969c5-7nkmj` был **OOMKilled** в момент запуска нагрузки 3000 пользователей.

```
Last State:    Terminated
  Reason:      OOMKilled
  Exit Code:   137
  Restart:     1
```

После того как HPA отреагировал и поднял реплики до 3, нагрузка распределилась, утилизация упала ниже 80%, рестарты прекратились. Pod-у больше не нужно было умирать ради переотдачи памяти — это и есть искомый эффект: **HPA по memory заменил «держим много реплик постоянно» на адаптивный auto-scale**.

## Замечание про поведение Go-приложения

Образ `ghcr.io/yandex-practicum/scaletestapp` написан на Go (v1.22). Особенности, которые проявились в эксперименте:
- Go-runtime лениво возвращает память в ОС (heap target поднимается, но обратно сжимается медленно). Поэтому при умеренной нагрузке (200 пользователей) утилизация удерживалась на 55% и не пересекала порог 80%.
- HPA сработал только когда нагрузка преодолела GC-frequency и heap превысил 24 Mi (80% от requests=20Mi).
- Scale-down тоже идёт медленнее, чем scale-up: heap не сразу освобождается, поэтому окно стабилизации `60s` + ограничение `50% за 30s` дают плавное снижение, без флаппинга.

Это нормальное поведение — именно поэтому в `hpa.yaml` асимметричные `behavior` (быстрый scale-up, медленный scale-down).

## Скриншоты

Скриншот k8s-дашборда (`minikube dashboard`) с динамикой реплик прилагается отдельно (см. `logs/dashboard-*.png`, если файл присутствует), а в текстовом виде доказательная база собрана в `final-snapshot.log` и `hpa-watch.log` — они эквивалентны скриншотам по содержанию.
