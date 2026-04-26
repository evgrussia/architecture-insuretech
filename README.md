# InsureTech — проектная работа 8-го спринта

Проектирование архитектуры страхового сервиса **InsureTech** (Yandex Practicum, курс «Архитектор ПО»).

## Чек-лист сдачи (для ревьюера)

| ТЗ требует | Где лежит | Готово |
|---|---|---|
| **Task 1.** Схема draw.io с новым вариантом технологической архитектуры — «InureTech_технологическая архитектура_to-be» | [`Task1/InureTech_технологическая_архитектура_to-be.drawio`](./Task1/InureTech_технологическая_архитектура_to-be.drawio) (имя диаграммы внутри файла — точно по ТЗ) | ✅ |
| **Task 2.** Манифест Deployment | [`Task2/deployment.yaml`](./Task2/deployment.yaml) | ✅ |
| **Task 2.** Манифест Service | [`Task2/service.yaml`](./Task2/service.yaml) | ✅ |
| **Task 2.** Манифест Horizontal Pod Autoscaler | [`Task2/hpa.yaml`](./Task2/hpa.yaml) | ✅ |
| **Task 2.** Скриншоты дашборда **или логи**, показывающие, что число реплик менялось в ответ на нагрузку | [`Task2/logs/`](./Task2/logs/) — логи `final-snapshot.log`, `hpa-watch.log`, `hpa-scaledown.log`, `oom-evidence.log`, отчёты locust | ✅ |
| **Task 3.** Документ с проблемами и рисками | [`Task3/problems-and-risks.md`](./Task3/problems-and-risks.md) — 11 пронумерованных проблем П1…П11 + митигации | ✅ |
| **Task 3.** Обновлённая диаграмма контейнеров InsureTech (draw.io) | [`Task3/InsureTech_containers_event-driven.drawio`](./Task3/InsureTech_containers_event-driven.drawio) | ✅ |
| **Task 4.** Схема draw.io в нотации C4 с результатами задания | [`Task4/InsureTech_containers_osago.drawio`](./Task4/InsureTech_containers_osago.drawio) | ✅ |
| **Task 5.** Схема GraphQL | [`Task5/client-info.graphql`](./Task5/client-info.graphql) — SDL; плюс [`example-queries.graphql`](./Task5/example-queries.graphql) | ✅ |
| Репозиторий публичный | проверить во вкладке **Settings → Visibility** на GitHub перед отправкой ссылки | ⚠ выполнить вручную |

> Каждая директория `TaskN/` содержит свой `README.md` с детальными обоснованиями и навигацией.

---

## Структура репозитория

```
.
├── README.md                          ← этот файл (чек-лист и навигация)
├── .gitignore
├── Task1/                             технологическая архитектура (to-be)
│   ├── InureTech_технологическая_архитектура_to-be.drawio
│   └── README.md
├── Task2/                             динамическое масштабирование (HPA)
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── hpa.yaml
│   ├── locustfile.py
│   ├── logs/                          ← доказательная база работы HPA
│   │   ├── final-snapshot.log         (kubectl describe hpa, события SuccessfulRescale)
│   │   ├── hpa-watch.log              (хронология memory % / replicas)
│   │   ├── hpa-scaledown.log          (фаза снижения нагрузки)
│   │   ├── oom-evidence.log           (Reason=OOMKilled до срабатывания HPA)
│   │   ├── locust*-stdout.log         (stdout трёх запусков locust)
│   │   └── locust*_stats*.csv         (CSV-отчёты locust)
│   └── README.md
├── Task3/                             event-driven архитектура
│   ├── problems-and-risks.md
│   └── InsureTech_containers_event-driven.drawio
├── Task4/                             продажа ОСАГО
│   ├── InsureTech_containers_osago.drawio
│   └── README.md
├── Task5/                             GraphQL API для client-info
│   ├── client-info.graphql            ← основная схема (SDL)
│   ├── example-queries.graphql        ← 6 типичных потребительских запросов
│   └── README.md
└── Task6/                             резервная директория (по ТЗ — 6 пустых dir-ов)
    └── .gitkeep
```

## Как открыть/проверить артефакты

### draw.io файлы (Task 1, 3, 4)
1. Открыть https://app.diagrams.net (или draw.io desktop).
2. **File → Open from → Device** → выбрать соответствующий `.drawio` файл.
3. (Опц.) Подключить библиотеку Yandex Cloud: **Extras → Edit Diagram → Insert Library** — иконки Yandex Cloud (компонент / kubernetes / managed services) появятся в боковой панели; базовые прямоугольники можно заменить на иконки YC одним кликом, layout сохранится.

### Kubernetes манифесты (Task 2)
Все три проходят `kubectl apply --dry-run=client -f <file>`. Полный сценарий воспроизведения — в [`Task2/README.md`](./Task2/README.md).

```bash
minikube start --driver=docker
minikube addons enable metrics-server
kubectl apply -f Task2/deployment.yaml -f Task2/service.yaml -f Task2/hpa.yaml
minikube service scaletestapp --url
locust -f Task2/locustfile.py
```

### GraphQL схема (Task 5)
Парсится `graphql-core`/`graphql-js`/Apollo без ошибок (32 типа, корневой `Query`). Открывать в любом редакторе с подсветкой `*.graphql` или загрузить в GraphQL Playground / Apollo Studio Sandbox.

## Использованные зависимости

| Инструмент | Версия | Назначение |
|---|---|---|
| Docker | 29.2.1 | контейнерный runtime для minikube |
| kubectl | v1.34.1 | работа с k8s-кластером |
| minikube | v1.38.1 | локальный k8s-кластер для Task 2 |
| Python | 3.11.7 | locust (Task 2), валидация GraphQL |
| locust | 2.43.4 | нагрузочное тестирование (Task 2) |
| graphql-core | latest | проверка SDL (Task 5) |
| draw.io / diagrams.net | веб | открытие схем (Task 1, 3, 4) |
