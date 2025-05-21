# API-документация

```yaml
openapi: 3.0.0
info:
  title: Recommendation System API
  version: 1.0.0
paths:
  /recommendation/{userId}:
    get:
      summary: Получить рекомендации для пользователя
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
            format: uuid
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
                    format: uuid
                  recommendations:
                    type: array
                    items:
                      type: object
                      properties:
                        id:
                          type: string
                          format: uuid
                        name:
                          type: string
                        text:
                          type: string
        '404':
          description: Пользователь не найден
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    type: integer
                    example: 404
                  error:
                    type: string
                    example: Not Found
                  message:
                    type: string
                    example: Пользователь не найден
                  path:
                    type: string
                    example: /recommendation/123e4567-e89b-12d3-a456-426614174000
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
          content:
            application/json:
              schema:
                type: object
                nullable: true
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
  /rule/createRule:
    post:
      summary: Создать новое динамическое правило
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                product_name:
                  type: string
                product_id:
                  type: string
                product_text:
                  type: string
                rule:
                  type: array
                  items:
                    type: object
                    properties:
                      query:
                        type: string
                      arguments:
                        type: array
                        items:
                          type: string
                      negate:
                        type: boolean
      responses:
        '200':
          description: Правило успешно создано
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                  product_name:
                    type: string
                  product_id:
                    type: string
                  product_text:
                    type: string
                  rule:
                    type: array
                    items:
                      type: object
                      properties:
                        query:
                          type: string
                        arguments:
                          type: array
                          items:
                            type: string
                        negate:
                          type: boolean
  /rule/getAllRules:
    get:
      summary: Получить список всех динамических правил
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      type: object
                      properties:
                        id:
                          type: string
                        product_name:
                          type: string
                        product_id:
                          type: string
                        product_text:
                          type: string
                        rule:
                          type: array
                          items:
                            type: object
                            properties:
                              query:
                                type: string
                              arguments:
                                type: array
                                items:
                                  type: string
                              negate:
                                type: boolean
  /rule/deleteRule/{id}:
    delete:
      summary: Удалить динамическое правило
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      responses:
        '204':
          description: Правило успешно удалено