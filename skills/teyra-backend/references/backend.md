# Практикум для серверного кода

[HTTP](#http) · [WebSocket, SSE и реактивность](#websocket) · [SQL](#sql) · [ORM](#orm) · [Проверки](#проверки)

Пути к `.te` даны от `$TEYRA_DOCS/examples/`, пути `docs/` от корня `teyra-docs`. Проверяй на своей сборке. В Preview 8 проверяй и примеры из папки `main/`.

## Версия и примеры

Запрос `teyra sdk inspect 'std/net/messages#MessagePool.listen' --lang ru` показывает несколько перегрузок. Проверь тип обработчика и момент отписки. В `examples` запись `scenario` содержит ожидаемый результат, `snippet` можно проверить отдельно, добавив `appendForCheck` в копию, а `typecheck` демонстрирует вызов внутри незапущенной функции. Если нужны дополнительные результаты, передай `nextOffset` через `--offset`.

### Проверка по исходникам книги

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

Для быстрой проверки выбери команду под версию `TEYRA`.

```sh
# Preview 8
node "$TEYRA_DOCS/scripts/check-examples.mjs" --preview typed-server-test.te main/declared-routes-test.te main/message-pool-test.te main/rollback-test.te orm-lookup-test.te orm-migration-test.te
# main
node "$TEYRA_DOCS/scripts/check-examples.mjs" typed-server-test.te main/declared-routes-test.te main/message-pool-test.te main/rollback-test.te orm-lookup-test.te orm-migration-test.te
```

Флаг `--preview` помечает отчёт. Путь к компилятору задаёт `TEYRA`. Скрипт копирует примеры во временную папку, запускает файлы с тестами через `test --memory-check --jobs 1`, остальные проверяет через `check`. При изменении сервиса добавь регрессионный тест в сам проект, собери его точку входа и проверь затронутый путь от клиента до результата. В отчёте укажи версию, цель, команды, наблюдения и непроверенные зависимости.

## HTTP

[Сервер](https://movpushmov.dev/teyra-language/sdk/network/server/) · [Обработка ошибок](https://movpushmov.dev/teyra-language/book/errors/)

Для своего формата ответа начни с `App.get` и `Context`. Сохрани этот тест в отдельной временной папке как `backend-test.te` и запусти `"$TEYRA" test backend-test.te --memory-check --jobs 1`. Он проверяет преобразование сегмента пути, отсутствие записи и успех без порта или БД.

```te
import { App, Context, HttpError, Response } from "std/app";
import { expect } from "std/testing";
import { mockRequest } from "std/testing/http";

fn note(ctx: &Context): Result<Response, HttpError> {
    const id = ctx.paramInt("id")?;
    if id != 7 { return Err(HttpError.notFound("missing")); }
    return Response.text("Field notes");
}

fn status(app: &App, path: &string): int {
    const request = match mockRequest("GET", path, [], []) {
        Ok(value) => value,
        Err(_) => panic("invalid test request"),
    };
    return app.dispatch(&request).status;
}

test "one note, missing note, invalid key" {
    const app = App.make("notes").get("/notes/{id}", note);
    expect(status(&app, "/notes/7")).toBe(200);
    expect(status(&app, "/notes/8")).toBe(404);
    expect(status(&app, "/notes/bad")).toBe(400);
}
```

- Обработчик возвращает `Result<Response, HttpError>`. `Response.text(...)` уже возвращает результат. `ctx.paramInt("id")?` передаёт ошибку разбора HTTP-обработчику. Различай корректный ключ без записи и неверный ключ. Проверяй права на объект даже после проверки синтаксиса ключа.
- Из хранилища возвращай `Result<Note | null, DbError>`. Через `match` переведи `Ok(note)` в ответ, `Ok(null)` в ожидаемый контрактом исход, а `Err(error)` в безопасную ошибку API. Сохрани диагностику в закрытом журнале без паролей, SQL-параметров и токенов. `DbError.message` — поле, `AppError.message()` — метод. Для сохранения разных ошибок через несколько вызовов смотри `learn-ports-test.te`. Оставь `panic` для нарушенных предпосылок теста.
- Для схем пути и запроса возьми `typed-server-test.te`. `App.getPathQuery<NoteKey, Display, Preview>` получает типы с `@derive(Schema)` из `std/schema`. Проверь ответ `/notes/5?lines=4`, значение по умолчанию `3` и три отказа со статусом 400 для `/notes/abc`, `/notes/5?lines=many` и `/notes/5?extra=1`. `App.client(...)` в этом тесте работает внутри процесса.
- Для общего описания обработчика и OpenAPI смотри `main/declared-routes-test.te`. Импортируй `routes` из [`std/net/routes`](https://movpushmov.dev/teyra-language/sdk/std/net/routes/). Это встроенное синтаксическое расширение компилятора. В каталоге SDK ищи метод `std/app#App.routePath`, которому передают `api.spec` и имя маршрута. Для документации включи `DocsOptions.enabled` там, где её можно публиковать. Сверь путь в `/openapi.json` с исполняемым маршрутом.
- Для клиента подставь тестовый транспорт как в `main/http-client-test.te` из главы `docs/sdk/network/fetch/index.md`. У `createClient` из `std/net/fetch` вызов `send` сохраняет HTTP-ответ 404, а `get<Note>` возвращает `Err`. Проверь отдельно ошибку сети, пустое тело и ошибку декодирования. При важных числовых ID добавь тест на значение выше 2⁵³ из `main/json-integer-test.te`.

- [`server`](https://movpushmov.dev/teyra-language/sdk/std/net/server/) описывает адрес, порт и префикс. Сокет открывает само приложение. Проверяй маршрут через `app.dispatch` и отдельно через реальный порт.

### Реальный порт

Скопируй `http.te` во временную рабочую папку. По умолчанию пример слушает `127.0.0.1:46827`. Если порт занят, замени его в копии и в запросах. Запусти `"$TEYRA" run http.te`, дождись готовности и во втором терминале выполни команды. После проверки останови свой процесс.

```sh
curl -i http://127.0.0.1:46827/health
curl -i http://127.0.0.1:46827/missing
```

Ожидай 200 и `ok`, затем 404 с JSON-кодом `NotFound` в поле `error`. Оставь ещё одно TCP-соединение без запроса и повтори проверку здоровья. Так видна зависимость от простаивающего соединения. Для проверки обычного HTTP-клиента приложения используй `App.httpClient` с `ClientOptions` и фактическим адресом сервера.

`App.listen` обслуживает несколько соединений на одном цикле, по умолчанию `ListenOptions.maxConcurrent = 64`. Долгий синхронный обработчик может блокировать цикл. В `listenWith` задай лимит и таймауты. Для `listenConcurrent` используй `ConcurrentHttpOptions` из `std/net/tcp/server`. Проверь выбранный режим `Wait` или `Reject` под нагрузкой, включая время ожидания следующего клиента.

## Двоичный заголовок

Для собственного формата пакета опиши порядок полей и ширину в битах в [`std/net/packets`](https://movpushmov.dev/teyra-language/sdk/std/net/packets/). Передай описание в [`packetLayout`](https://movpushmov.dev/teyra-language/sdk/std/net/packet/#item-packetLayout). Проверь точные байты, порядок байтов, короткий буфер и значение, которое не помещается в поле.

## WebSocket

[Соединение и сообщения](https://movpushmov.dev/teyra-language/sdk/network/websocket/) · [Реактивность](https://movpushmov.dev/teyra-language/sdk/state/reactivity/) · [События](https://movpushmov.dev/teyra-language/sdk/state/events/)

1. Для двустороннего обмена открой `websocket.te`. Это экспортируемая функция `listen(url)`, её нужно вызвать через `await` из асинхронной точки входа. Для 64-битных macOS, Linux и Windows импортируй функцию из `std/net/websocket` и вызови `(await connectWebSocketAsync(&url, &protocols, &limits))?`. Перегрузка с `Request` передаёт заголовки и позволяет различить отказ в `WebSocketConnectError`. В Preview 8 клиент на iOS и Android использует нативный транспорт хоста SDK. Проверь подключение и повторную подписку после смены сети на устройстве.
2. Выбери одного читателя. Для одиночного чтения дождись `socket.receive()`. Для потока подпишись на `socket.received` **до** `startReceiving()` и дождись завершения приёма. Сохрани функцию отписки. Дождись `socket.close(code, reason)` при штатном завершении, используй `socket.abort()` при аварийном. Перед переподключением сними старые подписки. Проверь, что одно сообщение обрабатывается ровно один раз.
3. Проверь неполный кадр по `websocket-frame-test.te`. До прихода остатка `next()` возвращает `null`, а `finish()` сообщает об усечённом потоке. В рабочем цикле вызывай `finish()` только в конце входа. Отдельно проверь соединение с локальным партнёром, текст `Hi`, ответ на Close и завершение задачи.
4. Для серверного WSS смотри `App.listenWebSocket` или `App.serveWebSocketOn` с `TlsServerContext`. Проверь доступ в `onRequest` **до** смены протокола. Для отклонённой сессии ожидай, например, 401 без `Sec-WebSocket-Accept`. Для допущенной проверь 101, затем отзыв прав во время соединения и остановку выдачи.

Для GraphQL поверх WebSocket сверь типы в [`std/graphql/transport_ws`](https://movpushmov.dev/teyra-language/sdk/std/graphql/transport_ws/). Проверь разбор `operationName`, ответ `ConnectionAck` и завершение `serveGraphqlWsSession` на целевой платформе сервера. Для проверки принятого примера сохрани поле `example` из локального поиска в `example.te` и сверь аргументы с `checkCommand`. Пустая `main` не запускает сервер. Отдельно проверь обмен сообщениями с локальным клиентом.

### Как связать события с состоянием

- **Обе версии.** В `effect-call-test.te` задача из `std/reactivity` обновляет цену через `doneData` и сохраняет последнюю цену 750 при ошибке в `failData`. В тесте очередь продвигает `runReady(64)?` из `std/tasks`. В приложении проверь, кто обслуживает планировщик и освобождает подписки при закрытии сессии. Для этого полезен `scope-cleanup-test.te`.
- **Пул сообщений.** Сначала проверь правила `messagePool` из `std/net/messages` без сети по `main/message-pool-test.te`. Невалидный объект вызывает `failed`. Следующие два события обновляют последнюю запись до `Sun` и сохраняют закреплённую `Moon`. Подключи проверенные правила через `inbox.listen(socket.received)`, сохрани функцию из `Ok`. У `reaction` вызови `stop()` либо свяжи реакции со временем жизни через `scope`, как в `main/event-reaction-test.te`.
- **Откат.** В Preview 8 `transactionResult` при `Err` восстанавливает значения хранилищ без публикации изменений. См. `main/rollback-test.te` и `main/transaction-reads-test.te`. Проверь значение после отката и число уведомлений у подписчика.

### Когда достаточно SSE

Для односторонних уведомлений создай `const source = EventSource.https(&request);` из `std/net/event_source`, подпишись на `source.received` и дождись `source.startReceiving()`. После `close()` создай новый источник. На сервере для `App.stream` проверяй `dispatchStream` и отдельный путь `serveStream` для одного принятого соединения. В `sse-buffer-test.te` очередь из одного кадра отклоняет второй с `Backpressure`, а `close()` даёт прочитать первый. Определи, как клиент восстановит пропущенные события по идентификатору либо новому снимку данных.

## SQL

[Базы данных](https://movpushmov.dev/teyra-language/sdk/network/database/) · Повторы команд в `docs/sdk/network/services/index.md`

**SQLite.** Запусти копию `sqlite.te` через `"$TEYRA" run sqlite.te --memory-check`. Результат — `Received one row`. В `std/db/sqlite` открой `open(":memory:")`, подготовь `SELECT ?`, привяжи массив `SqlParameter` из `std/db/core` с первой позицией 0. У `step` различай `SqliteStep.Row(row)` и `SqliteStep.Done`. Сразу после получения каждого ресурса поставь `defer`, чтобы `finalize` выполнился перед `close` и при раннем выходе через `?`. Учитывай результат освобождения ресурсов при обработке ошибок записи.

**PostgreSQL.** Для `std/db/postgresql` нужен совместимый libpq. Проверь подключение и TLS на целевой платформе в изолированной базе.

- Передавай SQL и параметры раздельно. Для имён таблиц, колонок и сортировки выбирай только заранее разрешённые варианты. `queryAsyncUntil` ждёт абсолютный срок по монотонным часам в наносекундах. Планируй одну активную операцию на соединение.
- В `std/db/postgresql/pool` получи соединение через `tryAcquirePostgresLease`. Используй одну аренду для `beginPostgresLease`, повторной проверки прав, блокировок, изменения и `commitPostgresLease` либо `rollbackPostgresLease`. После завершения вызови `releasePostgresLease`. Перед ожиданием повтора или внешнего ответа освободи соединение.
- Отмена после отправки допускает неизвестный результат записи. Смотри `DbError.outcome`. При `NotSubmitted` операция не отправлена. При `KnownFailure` проверь `kind` и состояние транзакции. При `Unknown` сверяй запись по ключу операции до повтора. В примере `service-inbox-test.te` на SQLite после потери ответа и повторного открытия журнала клиент получает прежние байты `[7]`, ревизия остаётся 1. В сервисе проверь и конфликт одного ключа с разным содержимым.
- Для уведомлений `openPostgresNotifications` создаёт отдельный сеанс LISTEN на поддерживаемых целях. Сначала подпишись, затем прочитай актуальный снимок. У `receiver.next(&loop, millis)` исход `Ok(null)` означает паузу без событий. После разрыва повтори подписку и синхронизацию, при завершении вызови `receiver.close()`. Одинаковые уведомления могут объединяться.

## ORM

[Типизированная ORM](https://movpushmov.dev/teyra-language/sdk/network/orm/)

1. **Опиши сопоставление.** В `orm.te` поле `Note.title: string` хранится в колонке `heading`, `id` имеет тип `i64`. Возьми `entitySchema<Note>()` из `std/orm/checked_metadata`, `CheckedOrmCatalogConfig` из `std/orm/checked_adapter` и профиль `sqliteScalarOrmProfile` из `std/orm/standard_profiles`. Собери каталог через `makeCheckedOrmProviderCatalog` из `std/orm/provider_profiles`. Сверь имена, типы, допустимость null, первичный ключ и уникальность с реальной таблицей.
2. **Построй запрос.** В `orm-lookup-test.te` с соседним `orm.te` получи поля через `checkedOrmSchema<Note>(&schema)?` и `fields.field<"id">()?`. В `checkedOrmSelect` выбери оба поля и передай `i64` в `where`. После `compile()?` передай `plan.query.sql` в `prepare`, `plan.query.parameters` в `bind`. Для связей проверь `checkedOrmQuery` и пакетную загрузку `planTypedRelationBatch`, измерь число запросов.
3. **Прочитай результат.** Пропусти строку через `materializeCheckedSqliteRow` из `std/orm/result_decode`, затем `decodeCheckedEntity<Note>` из `std/orm/entity_decode`. Для полной сущности выбери каждое поле ровно раз. При частичной выборке читай только выбранные значения. Пример проверяет заголовок `Field notes` для 7 и `Ok(null)` для 8.
4. **Проверь миграцию.** В `orm-migration-test.te` получи целевой снимок через `migrationSnapshotFromProviderCatalog`, сравни его с исходным через `reviewSchemaMigration` из `std/orm/migration_review`. Просмотри SQL, замечания, `executable()` и `checksum()`. Для выпуска передавай отдельно утверждённую контрольную сумму. `applySqliteReviewedMigration` из `std/orm/sqlite_migration_history` должен дать `Applied`, при повторе `AlreadyApplied`. В примере удаление таблицы требует разбора. Повтори проверку на копии полной истории миграций с данными.

**PostgreSQL.** Для выражений и вычисляемых колонок проверь `compileProviderPostgresExpressionSelect` в `std/orm/provider_profiles`. Для изменений с `RETURNING` или проверкой ревизии смотри `compileCheckedPostgresMutation` и `compileCheckedPostgresExpressionMutation` в `std/orm/checked_adapter`. Для именованных запросов с несколькими соединениями таблиц есть `definePostgresOrmQueries` в `std/orm/postgres_queries`. При использовании `composePostgresOrm` проверь пробелы на стыке фрагментов.

Если клиентская версия должна пережить восстановление из резервной копии, храни явную ревизию `bigint` / `i64`. Системный `xmin` меняется при восстановлении. Проверь конкурирующие изменения, запись через старый код и попытку обновления с прошлой ревизией. Для удаляемых и заново создаваемых записей учитывай версию удаления по тому же ключу.

## Проверки

[Тесты и диагностика](https://movpushmov.dev/teyra-language/book/testing/)

Из корня проекта подставь реальные пути. Выполни все три команды для каждой изменённой точки входа. Успешный `check` подтверждает проверку типов. На этапе `build` проявляются проблемы сборки и доступности ресурсов.

```sh
"$TEYRA" check src/main.te
"$TEYRA" build src/main.te
"$TEYRA" test tests --memory-check --jobs 1
```

Если сбой возникает только при сборке, проверь расположение общих SQL-файлов относительно точек входа. Для длинной цепочки регистрации маршрутов выдели минимальный воспроизводимый случай, попробуй разделить её на функции и перепроверь маршруты. Для покрытия используй `test tests --coverage --jobs 1 --coverage-report suite-coverage.json`. В Preview 6 при ошибке объединения `coverage dump branch metadata changed between children` собирай отдельный отчёт на каждый файл.

Добавь проверки по изменённым функциям.

- **Вход и загрузки.** По `docs/sdk/network/authentication/index.md` и `providers/password-record-test.te` сохраняй полную строку `record.encode()`. У `verifyPassword` из `std/auth/password` отличай `Ok(false)` от `Err`. Проверь наличие провайдера выбранного алгоритма на целевой машине. См. `docs/sdk/network/http/index.md`, `session-expiry-test.te`, `http-window-test.te`, `webhook-replay-test.te` и `multipart-upload-test.te`. Проверь истечение сессии ровно на границе, повтор исходных байтов вебхука, очистку временного файла. У буферизованного `App` в рассмотренных сборках предел тела запроса и ответа 1 МиБ. Для больших файлов проверь отдельный потоковый путь, права и размер до публикации, целостность и повторное завершение загрузки после сбоя.
- **Сервисы.** В `service-restart-test.te` проверь задержку перезапуска, в `main/service-health-test.te` — срок регистрации. Прогони остановку при активном запросе, освобождение сокетов и повторный запуск. Для Redis, JSON-RPC и gRPC используй `redis-stream-test.te`, `rpc-requests-test.te`, `grpc-stream-test.te`. В `transport-rules-test.te` проверь поведение перенаправлений HTTP и полузакрытого потока QUIC. Для каждого выбранного протокола отдельно проверь обмен с изолированным сервером, таймаут и обрыв. Проверка разбора сообщений покрывает только локальный код.
- **Очереди и звонки.** См. `docs/sdk/network/push/index.md` и `docs/sdk/media/signaling/index.md`. Свяжи запись в очереди с операцией, адресатом и сроком действия. Перед отправкой повторно проверь действующую сессию. В `push-tokens-test.te` запоздалый отказ для старого токена сохраняет новую регистрацию. В `push-sqlite-test.te` и `push-queue-test.te` проверь подтверждение и задержку повтора. По `main/push-response-test.te` различай ошибку в сообщении и отозванный токен. В `rtc-signaling-test.te` повтор кандидата ICE продвигает курсор без второй доставки. В уведомлении передавай минимум сведений, а данные соединения выдавай после авторизации. Доставку на устройство, TURN и обмен медиа подтверждай отдельными испытаниями.

Не обращайся к рабочим сервисам и реальным получателям для пробного запроса. Для интеграций используй согласованное тестовое окружение и синтетические данные. Укажи в результате, где проверен только формат, где был локальный сетевой обмен и где действительно работали целевой драйвер или устройство.
