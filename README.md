# Максим Иванов | Junior Data Engineer

Перехожу из ритейла и e-commerce в инженерию данных. Разрабатываю учебные ETL-пайплайны, работаю с хранилищами данных и распределённой обработкой.

Учусь в магистратуре НИУ ВШЭ «Инженерия данных» и на программе профессиональной переподготовки МФТИ «Инженер данных».

Ищу стажировку или позицию Junior Data Engineer.

## Технологии

- Языки — Python, SQL, Bash
- Базы данных — PostgreSQL
- Обработка данных — pandas, PySpark, Spark SQL, Hive
- Хранение данных — HDFS, Parquet, S3
- Оркестрация — Prefect
- Инфраструктура — Docker, Linux, Git, GitHub Actions
- Мониторинг — Prometheus, Grafana
- BI — Apache Superset

## Основные проекты

### ETL-пайплайн для выявления подозрительных операций

**Python · PostgreSQL · SQLAlchemy · pandas**

Пакетная загрузка банковских транзакций и справочников, историзация данных по SCD2, построение витрины подозрительных операций.

- Инкрементальная загрузка и обработка поздних данных
- Контроль качества и восстановление после сбоев
- 47 116 транзакций в учебном наборе
- 37 интеграционных тестов

[Открыть проект](https://github.com/maksimivanov-de/etl_project)

### US Flights & Weather Pipeline

**PySpark · Spark SQL · Prefect · Parquet · Pydantic**

Объединение данных о рейсах и погодных наблюдениях для исследования задержек вылетов.

- Валидация входных данных
- Партиционирование по датам
- Повторная загрузка отдельных дней
- Исходное исследование на 1,19 млн рейсов
- Воспроизводимый локальный пример

[Открыть проект](https://github.com/maksimivanov-de/us-flights-weather-pipeline)

### CI/CD для Python-приложения

**Docker · GitHub Actions · Trivy · GHCR · Artifactory**

Автоматическая проверка приложения, сборка и публикация Docker-образов, smoke-тестирование и отработка отката версии.

[Открыть проект](https://github.com/maksimivanov-de/pipeline-lab)

## Другие проекты

- [Биграммы и поиск в ширину (BFS) на PySpark RDD](https://github.com/maksimivanov-de/mipt-spark-hw)
- [Обработка логов в Apache Hive](https://github.com/maksimivanov-de/mipt-hive-hw)
- [Hadoop Streaming и MapReduce](https://github.com/maksimivanov-de/mipt-mapreduce-hw)
- [Анализ продаж в Apache Superset](https://github.com/maksimivanov-de/superset-lab-report)
- [Мониторинг в Prometheus](https://github.com/maksimivanov-de/prometheus-lab-report)
