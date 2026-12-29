---
name: teyra-backend
description: Build, debug, review and test Teyra backend services. Use for Teyra server APIs built with std/app, typed HTTP routes, WebSocket, SSE, std/reactivity, SQLite, PostgreSQL, checked ORM, migrations, RPC, authorization, safe uploads, concurrency, performance and delivery retries.
---

# Серверы на Teyra

Прочитай обработчик, клиент, схему БД и тесты проекта. Зафиксируй успешный ответ, ошибку и наблюдаемый эффект повторного запроса. Сохрани существующие права, формат данных и события, если задача не меняет их. Для синтаксиса, владения и времени жизни значений используй также `teyra-language`.

[Выбор API и проверка границ](references/service-checks.md) помогут выбрать транспорт, обработать повторы, ограничить нагрузку и защитить доступ к файлам. Для изменения контракта проверь хотя бы один запрос без прав на тот же объект и поведение при повторе записи. Для оптимизации сравни задержки на одинаковых данных и укажи узкий этап.

## Сначала проверь сборку

Найди компилятор проекта и целевую платформу. Сборка из исходников и Preview 8 (`v0.106.0-preview.8`) могут обе печатать `teyra 0.106.0 (release preview)`. Установи происхождение бинарника и версию его SDK. Проверь нужную перегрузку коротким вызовом на выбранной цели.

Если компилятор поддерживает `teyra sdk --help`, перед новой обёрткой поищи готовый API. Запроси нужный метод целиком и один пример. Подставь реальную цель проекта.

```sh
teyra sdk search 'WebSocket' --limit 3 --lang ru
teyra sdk inspect 'std/app#App.getPathQuery' --target linux --json --lang ru
teyra sdk examples 'std/net/messages#MessagePool.listen' --limit 1 --lang ru
```

При подключённом к тому же SDK MCP используй `teyra_sdk_search`, `teyra_sdk_inspect` и `teyra_sdk_examples`. Передавай имя в `query` и платформу в `target`. Проверь путь импорта, режимы параметров, перегрузки, ошибки и освобождение ресурсов. Не придумывай методы по аналогии. Если нет примера, посмотри точную декларацию. Для Preview 8 и старых сборок используй [поиск по книге](references/backend.md#версия-и-примеры).

## Выбери сценарий

Пути примеров ниже и в [практикуме](references/backend.md) отсчитываются от `$TEYRA_DOCS/examples/`. Примеры из `main/` входят в проверку Preview 8. Для ранних версий сначала сверь сигнатуру и проверь тело вызова.

| Задача | С чего начать |
| --- | --- |
| [Маршрут, валидация, ошибки и реальный порт](references/backend.md#http) | `typed-server-test.te`, `http.te`, `main/declared-routes-test.te` |
| [WebSocket, SSE и реактивность](references/backend.md#websocket) | `websocket.te`, `sse-buffer-test.te`, `effect-call-test.te`, `main/message-pool-test.te` |
| [SQLite, PostgreSQL и повтор записи](references/backend.md#sql) | `sqlite.te`, `service-inbox-test.te` |
| [Типы полей, чтение и миграции](references/backend.md#orm) | `orm.te`, `orm-lookup-test.te`, `orm-migration-test.te` |
| [Проверки перед выпуском](references/backend.md#проверки) | `session-expiry-test.te`, `webhook-replay-test.te`, `service-restart-test.te` |

Проверь точку входа через `teyra check` и выполни тесты с `--memory-check`. Различай проверку типов, выполнение запроса и проверку на целевой платформе. Для сетевых тестов используй локальный сервер и тестовые данные.
