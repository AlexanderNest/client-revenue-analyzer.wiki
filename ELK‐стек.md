# ELK-стек, логирование и трейсинг

## Логи в консоли (режим по умолчанию)

При `elk.enabled=false` работает консольный аппендер из `web/src/main/resources/logback-spring.xml`.
Формат строки:

```
2026-02-28 10:15:42.331  DEBUG 12345 --- [http-nio-8080-exec-1] [65f1c...] [123456789] r.n.c.s.e.EventsAnalyzerServiceImpl : ...
                                                                          ^traceId    ^x-username
```

Два поля в квадратных скобках после имени потока:

| Поле | Откуда |
|---|---|
| `traceId` | Micrometer Tracing (Brave), `management.tracing.sampling.probability=1.0` — трассируются все запросы |
| `x-username` | `ClientIdBaggageFilter` кладёт заголовок `X-username` в MDC и в baggage. Если заголовка нет — `unknown` |

Благодаря этому можно грепать логи по конкретному пользователю или по одному запросу.

Уровни: `logging.level.ru.nesterov=DEBUG`, `logging.level.org.zalando.logbook.Logbook=TRACE`.

## Логирование HTTP-запросов

Zalando Logbook пишет тела входящих запросов и ответов. `LogbookSecurityConfig` маскирует
всё, что похоже на секрет: заголовки, query-параметры и JSON-поля, в названии которых
встречается `token`, `secret`, `key` или `pass` — они заменяются на `<masked>`.

То есть заголовок `X-secret-token` в логах не появится.

## Включение ELK

1. Поднять контейнеры (для загрузки образов может потребоваться VPN):

   ```bash
   docker compose -f docker/docker-compose.yml up -d elasticsearch logstash kibana
   ```

2. Выставить настройку:

   ```properties
   elk.enabled=true
   ```

3. Перезапустить приложение.

| Сервис | Порт |
|---|---|
| Elasticsearch | 9200, 9300 |
| Logstash (TCP-вход) | 5044 |
| Kibana | 5601 |

Kibana: [http://localhost:5601](http://localhost:5601). Индекс — `logstash-*`.

## Как это работает

```mermaid
flowchart LR
    App[Приложение<br/>logback-spring.xml] -->|elk.enabled=false| Console[Консоль]
    App -->|elk.enabled=true| LS["Logstash :5044<br/>LogstashTcpSocketAppender"]
    LS --> ES[(Elasticsearch :9200)]
    ES --> K[Kibana :5601]
```

`logback-spring.xml` содержит два блока `<if condition>` по значению `elk.enabled`
и включает ровно один аппендер: `console` или `stash`. Условные блоки в logback требуют
библиотеку **janino** — она уже в зависимостях модуля `web`.

При `elk.enabled=true` логи уходят в Logstash в **JSON**, с полями `timestamp`, `threadName`,
`level`, `loggerName`, `message`, `stackTrace` и MDC-ключами `traceId` и `x-username`.

Конфигурация Logstash — `docker/logstash.conf`: TCP-вход на 5044 с кодеком `json`,
выход в Elasticsearch с индексом `logstash-%{+YYYY.MM.dd}`.

## Полезные запросы в Kibana

| Задача | Запрос |
|---|---|
| Все логи одного пользователя | `x-username: "123456789"` |
| Один HTTP-запрос целиком | `traceId: "65f1c..."` |
| Только ошибки | `level: ERROR` |
| Проблемы с календарём | `loggerName: *GoogleCalendar*` |

## Что учитывать

* При `elk.enabled=true` вывода в консоль **не будет** — если Logstash недоступен, логи вы не увидите.
  Для локальной отладки оставляйте `false`.
* Корневой уровень логирования в обоих режимах — `INFO`; `DEBUG` включён точечно
  для пакета `ru.nesterov` настройкой `logging.level.ru.nesterov`.
* Версии образов ELK в compose-файле — 7.10.1.
