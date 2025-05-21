# Recommendation System

## Описание проекта
Проект "Recommendation System" — это сервис рекомендаций для пользователей банка. Он предоставляет персонализированные рекомендации продуктов через REST API и телеграм-бота, поддерживает динамические правила, собирает статистику их срабатываний и предоставляет возможности управления сервисом (например, сброс кеша и получение информации о сервисе).

## Стек технологий
- **Язык**: Java 17
- **Фреймворк**: Spring Boot
- **Базы данных**: PostgreSQL (правила), H2 (транзакции)
- **Миграции БД**: Liquibase
- **Кэширование**: Spring Cache
- **API-документация**: OpenAPI
- **Инструменты**: Maven, Telegram Bot API, JUnit (тесты)

## Ссылки
- [Репозиторий проекта](https://github.com/Dinsert/RecommendationSystem)
- [Требования](https://github.com/Dinsert/RecommendationSystem/wiki/Requirements)
- [Архитектура](https://github.com/Dinsert/RecommendationSystem/wiki/Architecture)
- [Отслеживание требований](https://github.com/Dinsert/RecommendationSystem/wiki/Requirements_tracking)
- [API-документация](https://github.com/Dinsert/RecommendationSystem/wiki/API)
- [Инструкция по развертыванию](https://github.com/Dinsert/RecommendationSystem/wiki/Deployment)