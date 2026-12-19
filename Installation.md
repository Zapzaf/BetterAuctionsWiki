# Installation

## Requirements

- Paper, Purpur or Folia 26.x, running on Java 25. On Folia, use `economy.type: EXP`, or VaultUnlocked (a Folia-ready
  drop-in for Vault) with a Folia-ready economy plugin: Vault itself does not load on Folia.
- [Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin that hooks into it, unless you use
  players' vanilla experience as the currency (`economy.type: EXP`, see [Configuration](Configuration.md#economy)).
- Optional: MySQL 8, MariaDB or PostgreSQL 15+, only if you want server storage (`MYSQL`, `MARIADB` or `POSTGRESQL`) (see [Storage](Storage.md)).
- Optional: PlaceholderAPI, for [placeholders](PlaceholderAPI.md).
- Optional: LuckPerms, or any permission plugin, for [listing limits](Permissions.md#listing-limits).

## First start

1. Put `BetterAuctions-x.y.z.jar` in your `plugins/` folder, next to Vault and your economy plugin (not needed
   with EXP).
2. Start the server. BetterAuctions creates `plugins/BetterAuctions/` with:
   - `config.yml`: all settings (see [Configuration](Configuration.md))
   - `lang/`: the 11 bundled language files (see [Languages](Languages.md))
   - `gui/`: the menu layouts (see [GUI Layouts](GUI-Layouts.md))
   - `database.db`: the SQLite database
3. Open the auction house in game with `/ah`.

On first start, Paper downloads four libraries BetterAuctions needs (HikariCP and the MySQL, MariaDB and PostgreSQL drivers), so the server
needs internet access once. The SQLite driver comes with Paper.

If the configuration has an error, BetterAuctions doesn't start and lists every problem in the console. Fix them
and restart. After that, `/ah reload` applies changes without a restart. If a reloaded file has an error, the
reload is refused and the previous settings stay active.

## Selling your first item

Hold an item and run one of these:

```
/ah sell bid 100            auction, starting at 100, default duration
/ah sell buynow 500 12h     Buy Now for 500, listed for 12 hours
/ah sell both 100 500 2d    auction from 100 with Buy Now at 500, for 2 days
```

Durations use `s`, `m`, `h`, `d` and `w`, for example `30m`, `24h`, `7d` or `1d12h`.
