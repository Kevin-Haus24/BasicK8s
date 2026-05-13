# BasicK8s

Проект для развертывания распределённого микросервисного приложения в Kubernetes. В репозитории собраны конфигурации для запуска сервисов, управления данными и взаимодействия компонентов через очередь сообщений.

## 📋 Обзор

Инфраструктура поднимается в Kubernetes окружении (Minikube) с полной поддержкой микросервисной архитектуры:
- 🗄️ **PostgreSQL** — центральное хранилище данных с несколькими БД для каждого сервиса
- 🐰 **RabbitMQ** — очередь сообщений для асинхронной коммуникации между сервисами
- 🌐 **7 микросервисов** — независимые приложения, взаимодействующие через API и message broker

Проект демонстрирует полный цикл развертывания:
- 🔧 управление конфигурацией через ConfigMap
- 🔐 безопасное хранение секретов через Secrets
- 📦 развертывание и управление подами через Deployments
- 🌉 сетевое взаимодействие между сервисами через Services

## 🏗️ Архитектура

### 🧱 Прикладной стек

Приложение состоит из семи микросервисов, развертываемых на Kubernetes:

- `session-service` — сервис авторизации и управления сессиями пользователей
- `hotel-service` — каталог и информация об отелях
- `booking-service` — управление бронированиями и резервациями
- `payment-service` — обработка платежей и финансовые операции
- `loyalty-service` — система начисления баллов и бонусов
- `report-service` — генерация отчётов и аналитики
- `gateway-service` — API gateway для маршрутизации запросов между сервисами

### 💾 Инфраструктура данных

Файл [src/k8s/02-postgres.yaml](src/k8s/02-postgres.yaml) описывает:
- **PostgreSQL Deployment** — основное хранилище данных
- **6 отдельных БД** для разных сервисов:
  - `users_db` — данные пользователей (session-service)
  - `hotels_db` — информация об отелях (hotel-service)
  - `reservations_db` — данные бронирований (booking-service)
  - `payments_db` — история платежей (payment-service)
  - `balances_db` — баланс бонусов (loyalty-service)
  - `statistics_db` — данные для отчётов (report-service)
- **PersistentVolume** для сохранения данных между перезагрузками

Файл [src/k8s/03-rabbitmq.yaml](src/k8s/03-rabbitmq.yaml):
- **RabbitMQ Deployment** — broker сообщений для асинхронной коммуникации
- **Web Management Console** — доступна на порту 15672 для управления очередями

### ⚙️ Конфигурация и Секреты

- [src/k8s/00-secret.yaml](src/k8s/00-secret.yaml) — хранение чувствительных данных:
  - учётные данные БД (username, password)
  - ключи для inter-service авторизации
  - конфигурация RabbitMQ

- [src/k8s/01-configmap.yaml](src/k8s/01-configmap.yaml) — некритичные параметры:
  - хосты и порты сервисов
  - URL БД и message broker
  - параметры приложений

### 🎯 Сервисы приложения

Каждый сервис имеет свой манифест в [src/k8s/services/](src/k8s/services/):

- [booking.yaml](src/k8s/services/booking.yaml) — Deployment и Service для booking-service
- [gateway.yaml](src/k8s/services/gateway.yaml) — Deployment и Service для gateway-service
- [hotel.yaml](src/k8s/services/hotel.yaml) — Deployment и Service для hotel-service
- [loyalty.yaml](src/k8s/services/loyalty.yaml) — Deployment и Service для loyalty-service
- [payment.yaml](src/k8s/services/payment.yaml) — Deployment и Service для payment-service
- [report.yaml](src/k8s/services/report.yaml) — Deployment и Service для report-service
- [session.yaml](src/k8s/services/session.yaml) — Deployment и Service для session-service

## 🚀 Быстрый старт

### 1. ⚙️ Подготовка Minikube

Запустите Kubernetes локально с достаточным объёмом памяти:

```bash
minikube start --memory 4096
```

### 2. 📋 Применить манифесты инфраструктуры

Последовательно разверните ConfigMap, Secrets и базовые сервисы:

```bash
kubectl apply -f src/k8s/00-secret.yaml
kubectl apply -f src/k8s/01-configmap.yaml
kubectl apply -f src/k8s/02-postgres.yaml
kubectl apply -f src/k8s/03-rabbitmq.yaml
```

Проверьте статус подов:

```bash
kubectl get pods
kubectl get pvc
```

### 3. 🌐 Развернуть приложение

Примените манифесты всех микросервисов:

```bash
kubectl apply -f src/k8s/services/
```

Или развертывайте их последовательно, если нужен контроль над порядком:

```bash
kubectl apply -f src/k8s/services/session.yaml
kubectl apply -f src/k8s/services/hotel.yaml
kubectl apply -f src/k8s/services/booking.yaml
kubectl apply -f src/k8s/services/payment.yaml
kubectl apply -f src/k8s/services/loyalty.yaml
kubectl apply -f src/k8s/services/report.yaml
kubectl apply -f src/k8s/services/gateway.yaml
```

### 4. 🔌 Открыть доступ к сервисам

Используйте `minikube service` для создания туннелей:

```bash
# Для конкретного сервиса
minikube service gateway-service

# Или откройте Kubernetes Dashboard
minikube dashboard
```

## 🔗 Доступные сервисы

После развертывания сервисы доступны внутри кластера и через туннели Minikube:

- **Gateway Service** — точка входа для всех API запросов
- **Session Service** — управление авторизацией и сессиями
- **Hotel Service** — каталог отелей
- **Booking Service** — управление бронированиями
- **Payment Service** — обработка платежей
- **Loyalty Service** — система бонусов
- **Report Service** — отчёты и аналитика
- **RabbitMQ Management** — управление очередями (порт 15672)
- **PostgreSQL** — основная БД (порт 5432)

## 🧪 Тестирование приложения

Используйте Postman collection для тестирования API:

- Импортируйте [src/application_tests.postman_collection.json](src/application_tests.postman_collection.json) в Postman
- Сконфигурируйте переменные для ваших URL сервисов
- Запустите тесты для проверки функциональности

## 📁 Структура проекта

```text
BasicK8s/
├── README.md
├── misc/
│   └── images/
├── src/
│   ├── REPORT.MD
│   ├── application_tests.postman_collection.json
│   ├── example/
│   │   └── microservices.yml
│   └── k8s/
│       ├── 00-secret.yaml
│       ├── 01-configmap.yaml
│       ├── 02-postgres.yaml
│       ├── 03-rabbitmq.yaml
│       └── services/
│           ├── booking.yaml
│           ├── gateway.yaml
│           ├── hotel.yaml
│           ├── loyalty.yaml
│           ├── payment.yaml
│           ├── report.yaml
│           └── session.yaml
```

## 🛠️ Полезные команды

```bash
# Просмотр всех ресурсов в кластере
kubectl get all

# Просмотр логов пода
kubectl logs <pod-name>

# Просмотр описания ресурса
kubectl describe pod <pod-name>

# Удаление всех развёрнутых ресурсов
kubectl delete all --all

# Проверка статуса Persistent Volumes
kubectl get pvc

# Получить внешний IP/туннель для сервиса
minikube service <service-name>
```

## 📝 Примечания

- Проект рассчитан на запуск в локальной среде с Minikube
- Все сервисы используют одну реплику (можно масштабировать через `replicas` в Deployment)
- Данные PostgreSQL сохраняются в PersistentVolume и доступны после перезагрузки
- Для production-окружения необходимо:
  - Использовать managed Kubernetes (EKS, GKE, AKS)
  - Настроить ingress вместо port-forwarding
  - Добавить resource limits и requests
  - Настроить health checks и auto-scaling
  - Использовать secrets management (Vault, AWS Secrets Manager)

## 📄 Дополнительные материалы

- [src/REPORT.MD](src/REPORT.MD) — подробный отчёт о развертывании и результатах
- [src/example/microservices.yml](src/example/microservices.yml) — пример конфигурации микросервисов

## 📄 Лицензия

Проект создан в учебных целях.