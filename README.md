<p align="center">
  <img src="https://raw.githubusercontent.com/teyra-project/teyra/main/.github/assets/teyra.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Teyra Skills</h1>

<p align="center">
  Agent skills for building software in <a href="https://github.com/teyra-project/teyra">Teyra</a>.
</p>

<p align="center">
  <b>English</b> · <a href="README.ru.md">Русский</a>
</p>

## Install

Run this in your project to choose skills and agents with the [skills CLI](https://skills.sh/docs/cli).

```sh
npx skills add teyra-project/skills
```

For Codex, install all three into the current project in one step. Check for local edits in `.agents/skills/teyra-*` before using `-y`.

```sh
npx skills add teyra-project/skills -a codex -s "*" -y
```

To select just one skill, replace `"*"` with its name. Add `-g` for a user-wide installation. Run `npx skills add teyra-project/skills --list` to inspect the collection without installing it.

## Look up the installed SDK

Run `teyra sdk --help` with your project compiler. Builds with this command can look up
the SDK offline. An agent can find a component, check its contract and request just one
example without loading the entire book.

```sh
teyra sdk search "virtual list" --limit 3
teyra sdk inspect 'std/ui/kit/virtual#VirtualList' --target ios --json
teyra sdk examples 'std/ui/kit/virtual#VirtualList' --limit 1
```

For an MCP client, run `teyra sdk mcp --stdio` with the same executable. To register it
in Codex, use `codex mcp add teyra-sdk -- teyra sdk mcp --stdio`. Use the full compiler
path for a pinned toolchain. The three read-only tools accept `query` and optional
`target`, `lang`, `limit` and `offset`. They return JSON in a single text block.

Preview 8 and earlier builds can still use the [book and declaration lookup](skills/teyra-language/references/language.md#find-an-api).

## Choose a skill

| Skill | Use it for |
| --- | --- |
| [teyra-language](skills/teyra-language/SKILL.md) | Select SDK APIs, reason about ownership and borrows, compose reactive state and queries, and check style, performance and input boundaries. |
| [teyra-ui](skills/teyra-ui/SKILL.md) | Design native desktop and mobile screens with JSX, themes, typography, forms, navigation, gestures and virtual lists. Includes [layout](skills/teyra-ui/assets/layout-test.te) and [interaction](skills/teyra-ui/assets/setting-test.te) tests. |
| [teyra-backend](skills/teyra-backend/SKILL.md) | Build typed HTTP routes, streams and WebSockets. Review authorization, retries, database access, ORM mappings and migrations. The guide is in Russian. |

## Try it

In Codex, ask `$teyra-ui` to check a conversation at 320 points and 120% text size, then write a test that catches an overlap between message text and its timestamp.

The skills target Preview 8 and the development branch. Run the [Teyra compiler](https://github.com/teyra-project/teyra#install) separately. Check examples against the SDK that will build your project.

[Teyra Book](https://movpushmov.dev/teyra-language/en/book/) · [SDK](https://movpushmov.dev/teyra-language/en/sdk/) · [Runnable examples](https://github.com/teyra-project/teyra-docs/tree/main/examples)
