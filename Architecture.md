# Архитектура

## Архитектура приложения

### Компоненты
- **RecommendationBot**: Обрабатывает команды Telegram и отправляет рекомендации.
- **RecommendationService**: Логика формирования рекомендаций, включая статические и динамические правила.
- **RecommendationsRepository**: Интерфейс для работы с базами данных (PostgreSQL и H2).

### Взаимодействия
- Бот получает команду `/recommend` и передаёт её в RecommendationService.
- RecommendationService запрашивает данные пользователя и транзакции через RecommendationsRepository.
- После применения правил формируется список рекомендаций, который возвращается пользователю.

## Диаграмма компонентов
![components_diagram](https://github.com/user-attachments/assets/0246d3bc-492b-4d04-8ce7-2f7a05ba819f)

## Диаграмма деятельности
![activity_diagram](https://github.com/user-attachments/assets/00776bd6-74d3-4461-b77e-2a7d925dc107)

### Диаграмма деятельности
Алгоритм выдачи рекомендаций:
1. Получение всех динамических правил из базы данных (PostgreSQL).
2. Проверка динамических правил через `DynamicRuleSet`.
3. Проверка статических правил, реализованных в коде (`Invest500RuleImpl`, `TopSavingRuleImpl`, `UsualCreditRuleImpl`).
4. Формирование списка рекомендаций.
