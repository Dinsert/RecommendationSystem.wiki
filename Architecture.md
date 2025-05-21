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

### Текстовое описание
Алгоритм выдачи рекомендаций включает следующие шаги:
1. `RecommendationService` получает идентификатор пользователя.
2. Динамические правила загружаются из PostgreSQL через `DynamicRuleRepository`.
3. Для каждого правила вызывается `DynamicRuleSet.checkRuleForUser`, который проверяет выполнение всех условий.
4. Параллельно проверяются статические правила через реализации `RecommendationRuleSet` (`Invest500RuleImpl`, `TopSavingRuleImpl`, `UsualCreditRuleImpl`).
5. Все подходящие рекомендации собираются в список и возвращаются в формате `RecommendationResponse`.
