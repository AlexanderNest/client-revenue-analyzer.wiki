# PDF-отчёты

Отчёт по одному клиенту за произвольный период, отдаваемый файлом.
В боте — команда «Сформировать PDF-отчёт», в API — `GET /reports/client-statistic`.

Код: `core/src/main/java/ru/nesterov/core/service/report/PdfReportService.java`
Библиотека: **OpenPDF** (`com.github.librepdf:openpdf`).

## Запрос

```
GET /reports/client-statistic?clientName=Иванов Иван
    &startDate=2026-01-01T00:00:00
    &endDate=2026-02-01T00:00:00
```

Заголовки: `X-username`, `X-secret-token`.
Ответ: `application/pdf`, имя файла `report_<клиент>_<текущая дата>.pdf`.

Файл отдаётся через `StreamingResponseBody` — документ пишется прямо в выходной поток
ответа, целиком в память не собирается.

## Содержимое отчёта

**Заголовок**

```
Отчет по клиенту: Иванов Иван
за период с 01.01.2026 00:00 по 01.02.2026 00:00
```

**Сводка** (из `ClientMeetingsStatistic`):

| Строка | Источник |
|---|---|
| Доход | `getActualIncome()` — успешные часы × цена за час |
| Часов отработано | `successfulMeetingsHours` |
| Всего встреч было запланировано | `getTotalEventsCount()` |
| Из них проведено успешно | `successfulEventsCount` |
| Из них промо-встреч (бесплатных) | `promoEventsCount` |
| Часов затрачено на промо-встречи | `promoMeetingsHours` |
| Из них запланировано | `plannedEventsCount` |
| Из них требуется перенос | `requiresShiftEventsCount` |

**Таблица встреч** — по строке на событие: дата начала, дата окончания, статус (человекочитаемое
описание из `EventStatus`), доход.

Для промо-встреч доход показывается зачёркнутым, а рядом ставится `0` —
видно, сколько встреча стоила бы, и что денег по ней нет.

Если за период встреч не было, вместо таблицы печатается
«статистика встреч отсутствует (в заданный период встречи не назначались)».

## Как это устроено

```mermaid
flowchart TD
    C[PdfReportControllerImpl] --> D[CreatePdfReportDto<br/>user, clientName, start, end, outputStream]
    D --> S[PdfReportService.generateClientReportPdf]
    S --> ST[EventsAnalyzerService.getStatisticsByClientMeetings<br/>сводка]
    S --> EV[CalendarService.getEventsBetweenDates<br/>таблица встреч]
    ST --> DOC[OpenPDF Document A4]
    EV --> DOC
    DOC --> OUT[HTTP-поток ответа]
```

Обратите внимание: сводка и таблица получают данные **двумя разными способами** —
сводка через агрегирующий сервис, таблица прямым чтением событий с фильтром по имени клиента.
Поэтому доход в сводке (`часы × текущая цена за час`) может не совпасть с суммой колонки «Доход»
(точная стоимость каждой встречи с учётом истории цен и поля `доход` в описании события).

## Шрифт

Кириллица требует явного шрифта: `web/src/main/resources/fonts/arial.ttf`,
подключается как `BaseFont.IDENTITY_H` с встраиванием в документ.
Если файл потерять, генерация упадёт с `CannotCreatePDFReportException`.

## Ошибки

Любой сбой генерации логируется с указанием пользователя и клиента и оборачивается
в `CannotCreatePDFReportException` (наследник `CoreException`) → HTTP `500`
с телом `{"message": "..."}`.

В боте `GetPdfReportHandler` получает файл потоком через `ClientRevenueAnalyzerIntegrationClient
.getClientPdfReportInputStream` и отправляет его как документ (`SendDocument`).
Если бэкенд вернул пустое тело, пользователь увидит «Не удалось получить PDF-отчет».
