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
    interface[interface.json]
    permissions[permissions.json]
  end
  commands -->|what people say| parser[Commands without a model]
  examples -->|sentences to try| tests[Tests]
  interface -->|what Kaleido says| app[Windows, menus, answers]
  permissions -->|why it asks| app
```

| File | What it holds |
| --- | --- |
| `language.toml` | Its own name, its order, and whether it is a draft |
| `commands.toml` | Optional. Ways to ask for each thing, and words for time, numbers and units. Used only when no model is chosen: a model understands requests by itself, in any language it speaks |
| `examples.toml` | Goes with `commands.toml`. Sentences, each with the command it must produce |
| `interface.json` | Every text of the app. The key is the English text |
| `desktop.json` | Texts that only the app for Windows and Linux says, where the other one says "Mac" |
| `permissions.json` | Why Kaleido asks for the calendar, the microphone and so on |

## What a voice is

One file in `voices`. It says where a voice that runs on the computer can be downloaded, the hash of each of its files, its languages, its speakers with the `names` people see, and its license. The lowest `rank` is used first. `reacts` says that it can laugh and sigh, and `is_retired` that a better one replaced it. Kaleido can read voices made for the `supertonic` engine and, on Macs with Apple silicon, for `qwen3` and `voxcpm2`, whose speakers are described in `styles`. Another engine needs code in the app first.

## Help

[CONTRIBUTING.md](CONTRIBUTING.md) explains how to review a draft, add a language or propose a voice.

## License

[GPL-3.0](LICENSE), the same as Kaleido. Each voice has its own license, named in its file.
