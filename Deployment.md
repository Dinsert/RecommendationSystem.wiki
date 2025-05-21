# Инструкция по развертыванию

## Необходимые сервисы
- **PostgreSQL** (версия 13 или выше): Для хранения динамических правил (порт 5432).
- **H2**: Встроенная база данных для транзакций (не требует установки).
- **Telegram Bot API**: Для работы бота (нужен токен).

## Сборка JAR-архива
Убедитесь, что у вас установлена Java 17 или выше.

1. Склонируйте репозиторий:

```bash
git clone https://github.com/Dinsert/RecommendationSystem
```

2. Перейдите в директорию проекта:

```bash
cd recommendation-system
```

3. Выполните сборку:

```bash
./mvnw package
```

## Запуск приложения

1. Убедитесь, что PostgreSQL запущен и база данных rules_db создана:

```bash
psql -U username -c "CREATE DATABASE rules_db;"
```

2. Запустите JAR-файл:

```bash
`java -jar target/recommendation-system-1.0.0.jar`
```

## Переменные среды

Для подключения к PostgreSQL задайте следующие переменные:

- SPRING_SECOND_DATASOURCE_URL: URL базы данных (например, jdbc:postgresql://localhost:5432/rules_db)
- SPRING_SECOND_DATASOURCE_USERNAME: Имя пользователя (например, username)
- SPRING_SECOND_DATASOURCE_PASSWORD: Пароль (например, password)
- SPRING_LIQUIBASE_URL: URL для Liquibase (например, jdbc:postgresql://localhost:5432/rules_db)
- SPRING_LIQUIBASE_USER: Имя пользователя для Liquibase (например, username)
- SPRING_LIQUIBASE_PASSWORD: Пароль для Liquibase (например, password)
- TELEGRAM_BOT_USERNAME: Имя бота (например, RecommendationTeam3Bot)
- TELEGRAM_BOT_TOKEN: Токен бота (например, 8039753322:AAFFl6Xhppq0s5M4ccVQ5HQWqH0uj9vegEw)

Примечание: Если переменные не заданы, приложение завершится с ошибкой. Логи можно найти в консоли или в файле logs/app.log.

Пример команды с переменными:

```bash
SPRING_SECOND_DATASOURCE_URL=jdbc:postgresql://localhost:5432/rules_db \
SPRING_SECOND_DATASOURCE_USERNAME=username \
SPRING_SECOND_DATASOURCE_PASSWORD=password \
SPRING_LIQUIBASE_URL=jdbc:postgresql://localhost:5432/rules_db \
SPRING_LIQUIBASE_USER=username \
SPRING_LIQUIBASE_PASSWORD=password \
TELEGRAM_BOT_USERNAME=RecommendationTeam3Bot \
TELEGRAM_BOT_TOKEN=8039753322:AAFFl6Xhppq0s5M4ccVQ5HQWqH0uj9vegEw \
java -jar target/recommendation-system-1.0.0.jar
```