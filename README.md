# Weather Data & Superset Dashboard Project

---

## 📦 Описание проекта

Этот проект состоит из нескольких сервисов, объединенных в Docker-кластере:

- Сбор исторических погодных данных по нескольким городам (30 дней).
- Сохранение данных в базу PostgreSQL.
- Подключение Apache Superset для визуализации и построения дашбордов на основе данных из PostgreSQL.
- Сохранение результатов (экспорт дашборда в ZIP) в HDFS.
- Загрузка экспортированного архива из HDFS на локальный компьютер.

---

## 🏗️ Архитектура и сервисы

| Сервис    | Описание                                  | Порт    | Используемый образ                         |
|-----------|-------------------------------------------|---------|--------------------------------------------|
| Postgres  | СУБД для хранения погодных данных         | 5432    | `postgres:13`                              |
| Superset  | Визуализация данных, дашборды              | 8088    | Собранный из `./superset` (на базе `apache/superset`) |
| Namenode  | Hadoop Namenode (HDFS)                      | 9870    | `bde2020/hadoop-namenode:2.0.0-hadoop3.2.1-java8` |
| Datanode  | Hadoop Datanode (HDFS)                      | -       | `bde2020/hadoop-datanode:2.0.0-hadoop3.2.1-java8`    |
| Jupyter   | Ноутбук для запуска скриптов и анализа     | 8888    | Собранный из `./jupyter` (JupyterLab + Python libs) |

---

## ⚙️ Настройки окружения

| Переменная        | Значение                       | Описание                      |
|-------------------|-------------------------------|-------------------------------|
| POSTGRES_USER     | admin                         | Пользователь Postgres          |
| POSTGRES_PASSWORD | admin                         | Пароль Postgres                |
| POSTGRES_DB       | weather                       | База данных Postgres           |
| SUPERSET_USER     | admin                         | Логин для Superset             |
| SUPERSET_PASSWORD | admin                         | Пароль для Superset            |
| HDFS_URL          | http://namenode:9870          | URL Hadoop Namenode WebHDFS    |
| HDFS_USER         | root                          | Пользователь HDFS              |
| DASHBOARD_ID      | 1                             | ID дашборда Superset               |

---

## 🚀 Быстрый старт

### 1. Docker

```bash
# сборка контейнера
docker-compose build
# запуск всех сервисов в фоновом режиме
docker-compose up -d
# Остановка всех запущенных сервисов
docker-compose down
```
### 2. Jupyter Notebook
- URL: http://localhost:8888
- Токен доступа (если установлен): supersecret
- Запуск блокнота _weather.ipynb_ для сохранения данных о погоде по крупнейшим городам за последние 30 дней

### 3. Superset
- URL: http://localhost:8088
- Войти под пользователем admin / admin
- Подключить источник данных — PostgreSQL (admin:admin@postgres:5432/weather)
- Сделать визуализации / импортировать dashboards.zip из папки dashboard_export

### 4. Jupyter Notebook / Hadoop
- URL: http://localhost:8088
- Запуск блокнота _dashboard.ipynb_ для сохранения визуализаций из Superset в HDFS и выгрузки на локальный компьютер