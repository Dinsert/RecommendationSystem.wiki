# Архитектура

## Архитектура приложения

### Компоненты
- **RecommendationBot**: Обрабатывает команды Telegram и отправляет рекомендации.
- **RecommendationService**: Логика формирования рекомендаций, включая статические и динамические правила.
- **DynamicRuleSet**: Проверяет выполнение динамических правил для пользователя.
- **RecommendationsRepository**: Интерфейс для работы с базами данных (PostgreSQL и H2).
- **RecommendationController**: Обрабатывает REST-запросы для получения рекомендаций.
- **DynamicRuleController**: Управление динамическими правилами через REST API.
- **RuleStatsController**: Предоставляет статистику срабатываний правил.
- **ManagementController**: Управление кешем и предоставление информации о сервисе.

### Взаимодействия
- Бот получает команду `/recommend` и передаёт её в `RecommendationService`.
- `RecommendationService` запрашивает данные пользователя и транзакции через `RecommendationsRepository`.
- `DynamicRuleSet` загружает динамические правила из PostgreSQL и проверяет их выполнение.
- Статистика срабатываний правил обновляется через `RuleStatsController`.
- После применения статических и динамических правил формируется список рекомендаций, который возвращается пользователю.

## Диаграмма компонентов
![components_diagram](https://github.com/user-attachments/assets/0ebec4b5-c8d0-4489-a675-1c2e86136d5f)

## Диаграмма деятельности
![activity_diagram](https://github.com/user-attachments/assets/1777c64b-e428-4efa-9532-6a29cd402972)


### Текстовое описание

Алгоритм выдачи рекомендаций включает следующие шаги:

1. RecommendationService получает идентификатор пользователя.
2. Динамические правила загружаются из PostgreSQL через DynamicRuleRepository.
3. Для каждого правила вызывается DynamicRuleSet.checkRuleForUser, который проверяет выполнение всех условий.
4. Статистика срабатываний правил обновляется через RuleStatsController.
5. Параллельно проверяются статические правила через реализации RecommendationRuleSet (Invest500RuleImpl, TopSavingRuleImpl, UsualCreditRuleImpl).
6. Все подходящие рекомендации собираются в список и возвращаются в формате RecommendationResponse.