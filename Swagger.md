# Swagger

Интерактивная документация API генерируется springdoc-openapi и доступна при запущенном бэкенде:

* UI: [http://localhost:8080/revenue-analyzer/swagger-ui/index.html](http://localhost:8080/revenue-analyzer/swagger-ui/index.html)
* Спецификация OpenAPI: [http://localhost:8080/revenue-analyzer/v3/api-docs](http://localhost:8080/revenue-analyzer/v3/api-docs)

Пути настраиваются свойствами `springdoc.swagger-ui.path` и `springdoc.api-docs.path`.

## Доступ без токена

`SecretTokenFilter` пропускает без проверки все запросы, в URL которых встречается
`/swagger-ui` или `/api-docs` — сама страница открывается всегда.

А вот **запросы, отправленные из Swagger UI, проверяются как обычные**. Поэтому в каждом
запросе нужно вручную заполнять поля заголовков:

| Заголовок | Значение |
|---|---|
| `X-secret-token` | `secret-token` (значение `app.secret-token`) |
| `X-username` | Идентификатор вашего пользователя |

Если надоело заполнять их руками при локальной отладке, отключите проверку в
`application-local.properties`:

```properties
app.secret-token.enabled=false
```

## Откуда берётся описание

Общие сведения об API — из `@OpenAPIDefinition` в `web/config/SwaggerConfig.java`
(название «Client revenue analyzer», версия, контакты).

Описания эндпоинтов — из аннотаций `@Tag` и `@Operation` **в интерфейсах контроллеров**,
не в реализациях. Как выглядит такая пара «интерфейс + `Impl`» —
[Архитектура бэкенда](Архитектура-бэкенда#контроллеры-интерфейс-и-реализация).

## Обязательное правило

Расположение аннотаций — не вопрос вкуса: за ним следит тест, который роняет сборку.
Правила перечислены в [Процессе разработки](Процесс-разработки#тесты-стандарты).

Отдельные поля DTO можно описывать `@Schema` — так сделано, например,
в `AveragePriceResponse` и `ClientScheduleResponse`.

## См. также

* [REST API](REST-API) — текстовый справочник с примерами тел запросов
* [Postman](Postman) — готовая коллекция запросов
