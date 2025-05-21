# Документация REST API в формате OpenAPI (Swagger)

```yaml

openapi: 3.0.0
info:
  title: Recommendation System API
  version: 1.0.0
paths:
  /recommend/{userId}:
    get:
      summary: Получить рекомендации для пользователя
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                type: object
                properties:
                  userId:
                    type: string
                  recommendations:
                    type: array
                    items:
                      type: object
                      properties:
                        name:
                          type: string
                        text:
                          type: string
        '404':
          description: Пользователь не найден
  /rule/stats:
    get:
      summary: Получить статистику срабатываний правил
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                type: object
                properties:
                  stats:
                    type: array
                    items:
                      type: object
                      properties:
                        rule_id:
                          type: string
                        count:
                          type: integer
  /management/clear-caches:
    post:
      summary: Сбросить кеш
      responses:
        '200':
          description: Кеш успешно сброшен
  /management/info:
    get:
      summary: Получить информацию о сервисе
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                type: object
                properties:
                  name:
                    type: string
                  version:
                    type: string
```