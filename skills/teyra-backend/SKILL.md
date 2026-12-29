---
name: teyra-backend
description: Build, debug, review and test Teyra backend services. Use for Teyra server APIs built with std/app, typed HTTP routes, WebSocket, SSE, std/reactivity, SQLite, PostgreSQL, checked ORM, migrations, RPC, authorization, safe uploads, concurrency, performance and delivery retries.
---

# Серверы на Teyra

Прочитай обработчик, клиент, схему БД и тесты проекта. Зафиксируй успешный ответ, ошибку и наблюдаемый эффект повторного запроса. Сохрани существующие права, формат данных и события, если задача не меняет их. Для синтаксиса, владения и времени жизни значений используй также `teyra-language`.

[Выбор API и проверка границ](references/service-checks.md) помогут выбрать транспорт, обработать повторы, ограничить нагрузку и защитить доступ к файлам. Для изменения контракта проверь хотя бы один запрос без прав на тот же объект и поведение при повторе записи. Для оптимизации сравни задержки на одинаковых данных и укажи узкий этап.

## Сначала проверь сборку

Найди компилятор проекта и целевую платформу. Сборка из исходников и Preview 8 (`v0.106.0-preview.8`) могут обе печатать `teyra 0.106.0 (release preview)`. Установи происхождение бинарника и версию его SDK. Проверь нужную перегрузку коротким вызовом на выбранной цели.

Из корня проекта укажи путь к соседнему репозиторию книги или используй уже заданный `TEYRA_DOCS`. Для `TEYRA` подставь исполняемый файл проекта.

```sh
TEYRA_DOCS="${TEYRA_DOCS:-../teyra-docs}"
export TEYRA="${TEYRA:-teyra}"
"$TEYRA" --version
node "$TEYRA_DOCS/scripts/sdk/lookup.mjs" 'std/app#App.getPathQuery' --version preview
node "$TEYRA_DOCS/scripts/sdk/lookup.mjs" 'std/net/messages#MessagePool.listen' --version main
node "$TEYRA_DOCS/scripts/sdk/lookup.mjs" queryAsyncUntil --lang ru --limit 5 --json
```

Сверь импорт, тип результата, версию и платформу. Первые два запроса находят конкретные методы, третий ищет имя в обеих версиях. Если соседней копии нет, открой [книгу](https://movpushmov.dev/teyra-language/book/) и [библиотеки SDK](https://movpushmov.dev/teyra-language/sdk/). Разделы SDK совпадают с путями импорта. Для HTTP начни с [маршрута в std/app](https://movpushmov.dev/teyra-language/sdk/std/app/#use-http), для потока сообщений открой [std/net/websocket](https://movpushmov.dev/teyra-language/sdk/std/net/websocket/#use-websocket). Под примерами проверь сигнатуры и типы событий. При расхождении проверь минимальный пример тем же компилятором, которым собирается приложение.

Для установленной Preview проверь [совместимость вызовов](https://movpushmov.dev/teyra-language/sdk/compatibility/). В ответе `--json` смотри `exampleChecks.preview.passed`, цель `target` и предупреждение `warning`. Проверь нужный метод отдельно на цели сервера, прежде чем подключать сбор метрик. При отсутствии отчёта проверь вызов вручную.

## Выбери сценарий

Пути примеров ниже и в [практикуме](references/backend.md) отсчитываются от `$TEYRA_DOCS/examples/`. Примеры из `main/` входят в проверку Preview 8. Для ранних версий сначала сверь сигнатуру и проверь тело вызова.

| Задача | С чего начать |
| --- | --- |
| [Маршрут, валидация, ошибки и реальный порт](references/backend.md#http) | `typed-server-test.te`, `http.te`, `main/declared-routes-test.te` |
| [WebSocket, SSE и реактивность](references/backend.md#websocket) | `websocket.te`, `sse-buffer-test.te`, `effect-call-test.te`, `main/message-pool-test.te` |
| [SQLite, PostgreSQL и повтор записи](references/backend.md#sql) | `sqlite.te`, `service-inbox-test.te` |
| [Типы полей, чтение и миграции](references/backend.md#orm) | `orm.te`, `orm-lookup-test.te`, `orm-migration-test.te` |
| [Проверки перед выпуском](references/backend.md#проверки) | `session-expiry-test.te`, `webhook-replay-test.te`, `service-restart-test.te` |

Для быстрой проверки выбери команду под версию `TEYRA`.

```sh
# Preview 8
node "$TEYRA_DOCS/scripts/check-examples.mjs" --preview typed-server-test.te main/declared-routes-test.te main/message-pool-test.te main/rollback-test.te orm-lookup-test.te orm-migration-test.te
# main
node "$TEYRA_DOCS/scripts/check-examples.mjs" typed-server-test.te main/declared-routes-test.te main/message-pool-test.te main/rollback-test.te orm-lookup-test.te orm-migration-test.te
```

Флаг `--preview` помечает отчёт. Путь к компилятору задаёт `TEYRA`. Скрипт копирует примеры во временную папку, запускает файлы с тестами через `test --memory-check --jobs 1`, остальные проверяет через `check`. При изменении сервиса добавь регрессионный тест в сам проект, собери его точку входа и проверь затронутый путь от клиента до результата. В отчёте укажи версию, цель, команды, наблюдения и непроверенные зависимости.
