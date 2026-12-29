<p align="center">
  <img src="https://raw.githubusercontent.com/teyra-project/teyra/main/.github/assets/teyra.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Teyra Skills</h1>

<p align="center">
  Скиллы для разработки на <a href="https://github.com/teyra-project/teyra">Teyra</a>.
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Русский</b>
</p>

## Установка

Запусти команду в папке проекта и выбери скиллы и агентов в [меню установщика](https://skills.sh/docs/cli).

```sh
npx skills add teyra-project/skills
```

Чтобы установить все три скилла для Codex в текущем проекте, выполни одну команду. Перед запуском с `-y` проверь, нет ли локальных правок в `.agents/skills/teyra-*`.

```sh
npx skills add teyra-project/skills -a codex -s "*" -y
```

Для установки одного скилла укажи его имя вместо `"*"`. Добавь `-g`, чтобы использовать скиллы во всех проектах. Команда `npx skills add teyra-project/skills --list` показывает список без установки.

## Поиск по установленному SDK

Проверь `teyra sdk --help` в компиляторе проекта. В сборках с этой командой агент
может без сети найти компонент, прочитать его контракт и запросить один пример.

```sh
teyra sdk search "виртуальный список" --lang ru --limit 3
teyra sdk inspect 'std/ui/kit/virtual#VirtualList' --target ios --lang ru --json
teyra sdk examples 'std/ui/kit/virtual#VirtualList' --lang ru --limit 1
```

Для MCP запусти `teyra sdk mcp --stdio` с тем же компилятором. Команда регистрации
в Codex — `codex mcp add teyra-sdk -- teyra sdk mcp --stdio`. Если проект закреплён
за конкретной сборкой, укажи полный путь к ней. Три инструмента только для чтения
принимают `query` и необязательные `target`, `lang`, `limit`, `offset`. Ответ приходит
одним текстовым блоком с JSON.

Для Preview 8 и более ранних сборок остаётся [поиск по книге и сигнатурам](skills/teyra-language/references/language.md#find-an-api).

## Какой скилл выбрать

| Скилл | Для каких задач |
| --- | --- |
| [teyra-language](skills/teyra-language/SKILL.md) | Выбрать API, разобраться с владением и ссылками, настроить реактивность и запросы, проверить стиль кода, производительность и обработку внешних данных. |
| [teyra-ui](skills/teyra-ui/SKILL.md) | Спроектировать экран для десктопа и телефона. Настроить JSX, темы, типографику, формы, навигацию, жесты и виртуальные списки. В комплекте есть тесты [вёрстки](skills/teyra-ui/assets/layout-test.te) и [взаимодействия](skills/teyra-ui/assets/setting-test.te). |
| [teyra-backend](skills/teyra-backend/SKILL.md) | Реализовать типизированные HTTP-маршруты, потоки и WebSocket. Проверить права доступа, повторы запросов, работу с БД, ORM и миграциями. |

## Пример задачи

В Codex попробуй такой запрос.

> $teyra-ui Проверь чат при ширине 320 точек и масштабе текста 120%. Добавь тест, который поймает наложение времени отправки на текст сообщения.

Скиллы рассчитаны на Preview 8 и ветку разработки. [Компилятор Teyra](https://github.com/teyra-project/teyra#install) устанавливается отдельно. Проверяй примеры на той версии SDK, с которой собирается проект.

[Книга Teyra](https://movpushmov.dev/teyra-language/book/) · [SDK](https://movpushmov.dev/teyra-language/sdk/) · [Примеры с кодом](https://github.com/teyra-project/teyra-docs/tree/main/examples)
