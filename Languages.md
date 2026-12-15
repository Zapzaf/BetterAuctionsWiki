# Languages

Set `language` in `config.yml` and run `/ah reload` to switch without a restart.

| File | Language |
|---|---|
| `en_US` | English (default) |
| `de_DE` | German |
| `es_ES` | Spanish |
| `fr_FR` | French |
| `ja_JP` | Japanese |
| `ko_KR` | Korean |
| `pl_PL` | Polish |
| `pt_BR` | Portuguese (Brazil) |
| `ru_RU` | Russian |
| `tr_TR` | Turkish |
| `zh_CN` | Simplified Chinese |

All bundled files are copied to `plugins/BetterAuctions/lang/` on startup. Files you have edited are never
overwritten.

## Editing messages

Messages use [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting, for example
`<gold>`, `<white>` or `<bold>`. Placeholders are written as `{name}`, for example `{item}` or `{amount}`. Keep the
placeholders a message already has; they are filled in by the plugin.

Money is formatted by your economy plugin, so you don't need to add a currency symbol. With `economy.type: EXP`,
`economy.exp-format` in `config.yml` sets how amounts look (default `{amount} XP`).

If a key is missing from your file, the bundled text for that language is used, then English. A broken message is
reported on `/ah reload`, and the previous language stays active until you fix it.

## Your own language

Copy `en_US.yml` to a new name in `lang/`, for example `fil_PH.yml`, translate it, and set `language: fil_PH`.

## Chat prompt words

When a player types into a chat prompt, such as a bid amount, they can type a word to cancel or clear it. These
words are set per language:

```yaml
prompt-words:
  cancel: 'cancel'
  clear: 'clear'
```

English `cancel` and `clear` always work as well. If you change the words, update the prompt messages that mention
them too.
