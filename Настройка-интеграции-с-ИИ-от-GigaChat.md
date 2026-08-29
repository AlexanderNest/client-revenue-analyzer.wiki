# Настройка интеграции с ИИ от GigaChat

GigaChat используется одной командой — «Анализ клиентов ИИ» (`POST /ai/generateRecommendation`).
Интеграция **необязательна**: без ключа приложение работает, падает только этот эндпоинт.

## Получение ключа

1. Зарегистрируйтесь в личном кабинете [Sber Studio](https://developers.sber.ru/studio),
   используя свой аккаунт Сбер ID.
2. Создайте проект в левом меню.
3. Выберите **GigaChat API** в разделе AI-модели.
4. В открывшемся окне:
   * введите название проекта;
   * ознакомьтесь и примите условия пользовательского соглашения.
5. Сгенерируйте **Authorization key** — это base64 от `client_id:client_secret`.
6. Укажите его в настройке `giga-chat.auth-key`, положив её в `application-local.properties`:

   ```properties
   giga-chat.auth-key=MDQ2YjdkYTE...
   ```

   Файл в `.gitignore` — см. [Установка секретных настроек](Установка-секретных-настроек-или-установка-своих-значений).

## Остальные настройки

Менять их обычно не требуется:

| Настройка | Значение по умолчанию |
|---|---|
| `giga-chat.auth-url` | `https://ngw.devices.sberbank.ru:9443/api/v2/oauth` |
| `giga-chat.base-url` | `https://gigachat.devices.sberbank.ru/api/v1` |
| `giga-chat.text-generation-url` | `https://gigachat.devices.sberbank.ru/api/v1/chat/completions` |
| `giga-chat.prompt.path` | `classpath:giga-chat-prompt.txt` |

## Как это работает

```mermaid
sequenceDiagram
    participant S as AiAnalyzerServiceImpl
    participant T as GigaChatTokenService
    participant G as GigaChat API

    S->>S: статистика по клиентам за месяц
    S->>S: отбросить клиентов без встреч
    S->>S: ClientAnalyticsFormatter → компактная строка
    S->>S: подставить в {{ClientData}} промпта
    S->>T: getToken(false)
    alt токен протух или его нет
        T->>G: POST /oauth (Basic auth-key, scope GIGACHAT_API_PERS)
        G-->>T: access_token + expires_at
    end
    T-->>S: access_token
    S->>G: POST /chat/completions (Bearer)
    alt 401
        S->>T: getToken(true) — принудительное обновление
        S->>G: повторный запрос
    end
    G-->>S: текст рекомендаций
```

### Токен

`GigaChatTokenServiceImpl` кеширует access-token в памяти и обновляет его,
когда `expires_at` прошёл или пришёл `401`. Обновление синхронизировано (double-checked locking),
поэтому параллельные запросы не дёргают `/oauth` многократно.

Если `giga-chat.auth-key` пустой — при первом обращении сработает
`Asserts.check(..., "auth key is required")`.

### Промпт

Лежит в `web/src/main/resources/giga-chat-prompt.txt` и содержит плейсхолдер `{{ClientData}}`,
куда подставляется статистика в компактном формате:

```
Иванов Иван:SuccessfulHours|12.0,CancelledHours|2.0,PromoHours|0.0,SuccessRate|85.71%,
LostIncome|5000.00,ActualIncome|30000.00,SuccessfulEvents|12,...;
```

Формат нарочно сжатый — модель ограничена по количеству токенов. Формирует его
`ClientAnalyticsFormatter`. Меняете формат — правьте и промпт.

Системное сообщение («Отвечай как научный сотрудник») и модель (`GigaChat`) сейчас захардкожены
в `GigachatIntegrationService.getGigaChatTextGenerationRequest`.

### TLS

`NonValidatingClientHttpRequestFactory` отключает проверку сертификата и имени хоста
для запросов к GigaChat — российские корневые сертификаты не входят в стандартный truststore JDK.
Этот `RestTemplate` помечен квалификатором `gigachatRestTemplate` и используется **только** здесь.

## Ошибки

Любой сбой интеграции оборачивается аспектом `ExceptionAspect` в `AiException`
и превращается в `500` с телом `{"message": "Ошибка при подключении к ИИ"}`
(`GigachatRestControllerAdvice`). Подробности ищите в логах.

Из России доступ к API может требовать корректной сетевой настройки; при проблемах с подключением
проверяйте доступность `gigachat.devices.sberbank.ru` до того, как искать баг в коде.
