# Kaleido languages

The languages and voices of [Kaleido](https://github.com/Hey-Kaleido/kaleido), as plain files. You can add or fix one without knowing how to program.

| Language | Folder | State |
| --- | --- | --- |
| Español | `languages/es` | Complete |
| English | `languages/en` | Complete |
| Português (Brasil) | `languages/pt` | Complete, needs a review by someone who speaks it |
| Français | `languages/fr` | Complete, needs a review by someone who speaks it |
| Deutsch | `languages/de` | Interface only, a machine draft that needs a review |
| Italiano | `languages/it` | Interface only, a machine draft that needs a review |
| Nederlands | `languages/nl` | Interface only, a machine draft that needs a review |
| Polski | `languages/pl` | Interface only, a machine draft that needs a review |
| Türkçe | `languages/tr` | Interface only, a machine draft that needs a review |
| Русский | `languages/ru` | Interface only, a machine draft that needs a review |
| 日本語 | `languages/ja` | Interface only, a machine draft that needs a review |
| 한국어 | `languages/ko` | Interface only, a machine draft that needs a review |
| 简体中文 | `languages/zh-Hans` | Interface only, a machine draft that needs a review |

## What a language is

```mermaid
flowchart LR
  subgraph folder["languages/pt"]
    commands[commands.toml]
    examples[examples.toml]
    loose[loose.toml]
    interface[interface.json]
    permissions[permissions.json]
  end
  commands -->|what people say| parser[Commands without a model]
  examples -->|sentences to try| tests[Tests]
  loose -->|how people really ask| model[Model on the computer]
  interface -->|what Kaleido says| app[Windows, menus, answers]
  permissions -->|why it asks| app
```

| File | What it holds |
| --- | --- |
| `language.toml` | Its own name, its order, and whether it is a draft |
| `commands.toml` | Optional. Ways to ask for each thing, and words for time, numbers and units |
| `examples.toml` | Goes with `commands.toml`. Sentences, each with the command it must produce |
| `loose.toml` | Optional. Loose ways to ask, by the tool that gives the result. A model on the computer reads the closest ones before it decides |
| `interface.json` | Every text of the app. The key is the English text |
| `permissions.json` | Why Kaleido asks for the calendar, the microphone and so on |

## What a voice is

One file in `voices`. It says where a voice that runs on the computer can be downloaded, the hash of each of its files, its languages and its license. Kaleido can read voices made for the `supertonic` engine. Another engine needs code in the app first.

## Help

[CONTRIBUTING.md](CONTRIBUTING.md) explains how to review a draft, add a language or propose a voice.

## License

[GPL-3.0](LICENSE), the same as Kaleido. Each voice has its own license, named in its file.
