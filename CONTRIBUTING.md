# How to help

## Review a draft

The most useful thing you can do if you speak a language marked as a draft. Read `interface.json` and `commands.toml`, fix what sounds odd, and add the ways you would ask for each thing. When you have read the whole folder, set `draft = false` in `language.toml`.

## Add a language

1. Copy `languages/en` to a folder named with the two letters of the language, such as `languages/it`.
2. In `language.toml` write its own name for itself and the next free `rank`.
3. Translate the values of `interface.json` and `permissions.json`, never the keys.
4. In `commands.toml` write what people say, not a translation of the English phrases. The comments of the English file explain each list. A list that makes no sense in the language may be empty.
5. In `examples.toml` write at least one sentence for each command of the English file.
6. In `loose.toml` write how people really ask, without naming the thing: "my eyes hurt" for `dark_or_light`. Use the tools of the English and Spanish files.

Steps 4 to 6 can wait: without those files the language has only its interface. Then leave in English the examples of requests, such as "Open Calendar", because they must work when someone clicks them.

Details that matter:

- Keep `%@`, `%lld` and `%u`: the app replaces them. If their order changes, number them: `%2$@ … %1$@`.
- Texts with `one` and `other` change with the number.
- A `null` in English marks what is the same everywhere, such as a brand. Leave it out.
- In `commands.toml`, case, accents and punctuation do not matter.
- Prefer phrases to single words. Requests are understood in every language at once, so a common word of yours may mean something else in another.
- Languages without spaces between words, such as Japanese, need work in the app first. Open an issue.

## Propose a voice

A voice must run on the computer, without an account, and its license must allow sharing it. Pin an exact revision in `source`, and give the size and SHA-256 of every file, its license included. Say in the pull request in which languages you listened to it.

## Try it

You need [Rust](https://rustup.rs) and the app next to this folder.

```bash
git clone https://github.com/Hey-Kaleido/kaleido.git
cp -R kaleido-languages/languages kaleido-languages/voices kaleido/locale/
cd kaleido
cargo test -p kaleido-domain --test languages
cargo run -p kaleido-domain --example understand -- "me lembre de ligar para a Ana amanhã às 10"
```

The last command prints an entry for `examples.toml`. Its clock always says Friday, December 25, 2026, 15:00. Check that the result is right before you copy it.

## Pull requests

Run `cargo test -p kaleido-domain -p kaleido-voice` as above before you open one: nothing runs on GitHub. One language or one idea each. Say whether you speak the language. Text from a translator, human or not, is welcome as a draft: leave `draft = true` until someone who speaks it has read it all.
