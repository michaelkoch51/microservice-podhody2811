# Домашнее задание к занятию Микросервисы
---

## Задача 1: Обеспечить разработку

### Сравнительная таблица решений

| Критерий | **GitLab CI** | **Jenkins** |
| :--- | :--- | :--- |
| **Облачная система** | Да (SaaS или self-managed) | Нет (только self-managed) |
| **Система контроля версий Git** | Встроенная (GitLab SCM) | Требуется отдельный Git-сервер |
| **Репозиторий на каждый сервис** | Да (множество проектов в GitLab) | Да (через Git-плагины) |
| **Запуск сборки по событию из SCM** | Да (webhooks, триггеры) | Да (webhooks, SCM polling) |
| **Запуск сборки по кнопке с параметрами** | Да (Manual job, variables) | Да (Parameterized build) |
| **Привязка настроек к каждой сборке** | Да (`.gitlab-ci.yml`, variables) | Да (Jenkinsfile, job config) |
| **Шаблоны для конфигураций сборок** | Да (`include`, `extends`, components) | Да (Shared libraries, Job templates) |
| **Безопасное хранение секретов** | Да (CI/CD Variables, Vault) | Да (Credentials plugin, Vault) |
| **Несколько конфигураций из одного репозитория** | Да (matrix builds, multiple jobs) | Да (Multi-branch pipelines, matrix) |
| **Кастомные шаги при сборке** | Да (скрипты в YAML) | Да (Groovy-скрипты, плагины) |
| **Собственные Docker-образы для сборки** | Да (любой образ в `image:`) | Да (Docker agents, Kubernetes plugin) |
| **Агенты сборки на собственных серверах** | Да (self-managed runners) | Да (агенты на любых ОС) |
| **Параллельный запуск нескольких сборок** | Да (parallel jobs) | Да (parallel stages, distributed builds) |
| **Параллельный запуск тестов** | Да (parallel: N) | Да (parallel stages, plugins) |

### Обоснование выбора: **GitLab CI**

Для обеспечения процесса разработки в микросервисной архитектуре выбран **GitLab CI**. Основные причины:

1.  **Единая платформа**: GitLab объединяет системы контроля версий, CI/CD, реестр контейнеров и управление секретами в одном интерфейсе. Это упрощает администрирование и снижает количество интеграций между разрозненными системами[reference:0].
2.  **Встроенные шаблоны и компоненты**: GitLab CI предоставляет готовые шаблоны (templates) и возможность их повторного использования через `include` и `extends`, что идеально подходит для создания шаблонов сборок для разных микросервисов[reference:1].
3.  **Управление секретами**: Встроенные CI/CD Variables с возможностью маскировки и защиты, а также интеграция с HashiCorp Vault, обеспечивают безопасное хранение паролей и ключей доступа.
4.  **Гибкость агентов**: Поддерживаются как облачные runners, так и self-managed агенты на собственных серверах, что позволяет использовать собственные Docker-образы для сборки и запускать параллельные сборки и тесты[reference:2].
5.  **Декларативность**: Конфигурация пайплайнов описывается в YAML (`.gitlab-ci.yml`), что делает её прозрачной и легко версионируемой вместе с кодом[reference:3].

Jenkins, хотя и обладает огромной гибкостью за счёт плагинов, требует значительных усилий для поддержки и интеграции с Git-сервером, реестром контейнеров и системой управления секретами, что в данном случае является избыточным.

---

## Задача 2: Логи

### Сравнительная таблица решений

| Критерий | **ELK Stack (Elasticsearch + Logstash + Kibana)** | **EFK Stack (Elasticsearch + Fluentd + Kibana)** | **Vector + Elasticsearch + Kibana** |
| :--- | :--- | :--- | :--- |
| **Сбор логов со всех хостов** | Да (Logstash, Beats) | Да (Fluentd, Fluent Bit) | Да (Vector agent) |
| **Сбор из stdout** | Да (через драйверы Docker) | Да (через драйверы Docker) | Да (напрямую из Docker daemon) |
| **Гарантированная доставка** | Да (персистентные очереди) | Да (буферизация) | Да (буферизация на диске) |
| **Поиск и фильтрация** | Да (Elasticsearch Query DSL) | Да (Elasticsearch Query DSL) | Да (Elasticsearch Query DSL) |
| **Пользовательский интерфейс** | Да (Kibana) | Да (Kibana) | Да (Kibana) |
| **Сохранённый поиск (ссылка)** | Да (Saved Search) | Да (Saved Search) | Да (Saved Search) |
| **Производительность и потребление ресурсов** | Высокое (JVM) | Среднее | Низкое (Rust), в 5–10 раз быстрее Logstash[reference:4] |
| **Простота эксплуатации** | Средняя | Средняя | Высокая (один бинарник, простой конфиг) |

### Обоснование выбора: **Vector + Elasticsearch + Kibana**

Выбран стек **Vector + Elasticsearch + Kibana**. Это решение оптимально закрывает все требования:

1.  **Сбор логов из stdout**: Vector напрямую читает stdout/stderr контейнеров через Docker socket, что предъявляет минимальные требования к приложениям[reference:5].
2.  **Гарантированная доставка**: Vector использует дисковые буферы для надёжной доставки логов в Elasticsearch даже при временной недоступности хранилища[reference:6].
3.  **Производительность**: Vector, написанный на Rust, значительно превосходит Logstash по скорости и потреблению памяти, что критично для высоконагруженных систем[reference:7].
4.  **Поиск и сохранённые запросы**: Kibana предоставляет полноценный интерфейс для поиска, фильтрации и сохранения поисковых запросов (Saved Search), которыми можно делиться ссылками с разработчиками[reference:8][reference:9].

---

## Задача 3: Мониторинг

### Сравнительная таблица решений

| Критерий | **Prometheus + Grafana + Node Exporter + cAdvisor** | **Zabbix** | **TICK Stack (Telegraf + InfluxDB + Chronograf)** |
| :--- | :--- | :--- | :--- |
| **Сбор метрик со всех хостов** | Да (Node Exporter) | Да (Zabbix Agent) | Да (Telegraf) |
| **Метрики ресурсов хостов (CPU, RAM, HDD, Network)** | Да (Node Exporter) | Да | Да |
| **Метрики ресурсов сервисов** | Да (cAdvisor для контейнеров) | Да (UserParameters) | Да (inputs.docker) |
| **Метрики, специфичные для сервиса** | Да (custom exporters / instrumented endpoints) | Да (UserParameters) | Да (inputs.*) |
| **UI для запросов и агрегации** | Да (PromQL в Grafana) | Да (встроенный) | Да (InfluxQL) |
| **Настраиваемые панели (Dashboard)** | Да (Grafana) | Да | Да (Chronograf) |
| **Модель сбора** | Pull (scraping) | Push/Pull | Push |

### Обоснование выбора: **Prometheus + Grafana + Node Exporter + cAdvisor**

Выбран стек **Prometheus + Grafana + Node Exporter + cAdvisor**:

1.  **Сбор метрик хостов и контейнеров**: Node Exporter собирает системные метрики (CPU, RAM, диск, сеть), а cAdvisor — метрики потребления ресурсов каждым контейнером[reference:10].
2.  **Метрики, специфичные для сервиса**: Приложения (например, `security`, `uploader`) могут предоставлять собственные метрики в формате Prometheus (endpoint `/metrics`), которые Prometheus будет автоматически собирать.
3.  **Мощный UI и дашборды**: Grafana предоставляет гибкий интерфейс для выполнения запросов на языке PromQL, агрегации данных и создания настраиваемых панелей (dashboard) для отслеживания состояния системы.
4.  **Стандарт де-факто**: Prometheus является стандартом для мониторинга в cloud-native и микросервисных средах, что обеспечивает совместимость с большинством инструментов.

---

## Задача 4: Логи 

### Архитектура

`Приложения (stdout) → Vector (сбор и парсинг) → Elasticsearch (хранение) → Kibana (UI)`

### Файл `docker-compose.yml` (фрагмент для логирования)

```yaml
version: '3.8'

services:
  # ... (существующие сервисы: gateway, security, uploader, minio)

  vector:
    image: timberio/vector:0.44.0-alpine
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./vector.toml:/etc/vector/vector.toml:ro
    depends_on:
      - elasticsearch
    restart: unless-stopped

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
    volumes:
      - es_data:/usr/share/elasticsearch/data
    expose:
      - "9200"
    restart: unless-stopped

  kibana:
    image: docker.elastic.co/kibana/kibana:8.15.0
    ports:
      - "8081:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    depends_on:
      - elasticsearch
    restart: unless-stopped

volumes:
  es_data:
