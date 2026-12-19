# Configuration

All settings live in `plugins/BetterAuctions/config.yml`. Settings are checked on start and on `/ah reload`. If
anything is invalid, nothing is applied and every error is listed in the console.

Durations use `s`, `m`, `h`, `d` and `w`, for example `30s`, `5m`, `24h`, `7d` or `1d12h`. Changes to
`database` and `economy.type` need a restart. Everything else applies with `/ah reload`.

To reset a file, delete it and run `/ah reload`: missing files are recreated with their defaults. See
[Troubleshooting](Troubleshooting.md#resetting-files-to-defaults).

## language

| Setting | Default | Meaning |
|---|---|---|
| `language` | `en_US` | Which file from `lang/` to use. See [Languages](Languages.md). |

## economy

What players pay with. Changing `type` needs a restart; `exp-format` applies with `/ah reload`.

| Setting | Default | Meaning |
|---|---|---|
| `type` | `VAULT` | `VAULT`: your economy plugin through Vault. `EXP`: players' own vanilla experience, counted in points. Vault isn't needed for `EXP`. |
| `exp-format` | `{amount} XP` | `EXP` only: how amounts are shown. `{amount}` is the points, `{levels}` the level those points make from level 0. |

With `EXP`:

- Amounts are experience **points**, not levels. A level costs more points the higher you are, so points keep
  prices fair. For example, 1,395 points take a player from level 0 to level 30.
- Every amount must be a whole number: typed prices and bids with decimals are refused, and every amount in
  `config.yml` must be whole. `auction.maximum-price` can be at most 2,147,483,647.
- Tax rounds down (the seller keeps the remainder), percentage bid steps round up, and cancellation fees round to
  the nearest point.
- Experience can only be given to online players. Sale proceeds and refunds wait in the mailbox as always. Tax or
  fees sent to a player (`tax.destination`, `cancellation.fee-destination`) are paid when that player is next online.

Switching between `VAULT` and `EXP` on a server that already has open auctions, bids or unclaimed money is refused
at startup. See [Switching currency](Troubleshooting.md#switching-currency).

## database

See [Storage](Storage.md) for choosing between SQLite and MySQL.

| Setting | Default | Meaning |
|---|---|---|
| `type` | `SQLITE` | `SQLITE`, `MYSQL`, `MARIADB` or `POSTGRESQL` (see [Storage](Storage.md)) |
| `file` | `database.db` | SQLite only: the database file, relative to the plugin folder or an absolute path |
| `host`, `port` | `localhost`, `3306` | MySQL server |
| `database` | `betterauction` | MySQL database name |
| `username`, `password` | `root`, empty | MySQL login |
| `table-prefix` | `ba_` | Prefix for every table name (SQLite and MySQL) |
| `pool.maximum-pool-size` | `10` | MySQL connections at most |
| `pool.minimum-idle` | `2` | MySQL connections kept open |
| `pool.connection-timeout-ms` | `10000` | How long to wait for a connection |
| `properties` | see below | Extra JDBC properties for MySQL |

The default `properties` are `useSSL: 'false'`, `allowPublicKeyRetrieval: 'true'` and `serverTimezone: UTC`. MySQL 8
needs `allowPublicKeyRetrieval` when SSL is off. Alternatively, turn SSL on with `sslMode: REQUIRED`.

## auction

| Setting | Default | Meaning |
|---|---|---|
| `default-duration` | `24h` | Used when `/ah sell` has no duration |
| `minimum-duration` | `5m` | Shortest listing allowed |
| `maximum-duration` | `7d` | Longest listing allowed |
| `minimum-price` | `1` | Lowest starting or Buy Now price |
| `maximum-price` | `1000000000` | Highest starting or Buy Now price |

## anti-sniping

| Setting | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Extend auctions that receive a late bid |
| `trigger-window` | `30s` | A bid this close to the end extends the auction |
| `extension-duration` | `30s` | How much time each extension adds |
| `maximum-extensions` | `10` | Extensions per auction at most |

## bidding

Every bid is a maximum (proxy) bid. See [How It Works](How-It-Works.md#bidding).

| Setting | Default | Meaning |
|---|---|---|
| `increment.mode` | `FIXED` | How much each new bid must beat the current price by: `FIXED`, `PERCENTAGE` or `BRACKETS` |
| `increment.fixed` | `10` | `FIXED` mode: the increment |
| `increment.percentage` | `5` | `PERCENTAGE` mode: percent of the current price |
| `increment.percentage-minimum` | `1` | `PERCENTAGE` mode: the increment is never lower than this |
| `increment.brackets` | see below | `BRACKETS` mode: `from price: increment` |

The default brackets mean: below 100, bids go up by 1; from 100, by 10; from 1,000, by 50; from 10,000, by 250; and
from 100,000, by 1,000. The first bracket must start at `'0'`.

```yaml
brackets:
  '0': 1
  '100': 10
  '1000': 50
  '10000': 250
  '100000': 1000
```

## buy-now

| Setting | Default | Meaning |
|---|---|---|
| `price-rule` | `AT_LEAST_NEXT_BID` | `AT_LEAST_NEXT_BID`: if bidding passes the Buy Now price, Buy Now costs the minimum next bid instead, so it never undercuts the high bidder. `FIXED`: Buy Now always costs the listed price. |

## tax

| Setting | Default | Meaning |
|---|---|---|
| `percentage` | `5` | Percent of the sale price taken as tax. The seller receives the rest. |
| `destination` | `NONE` | `NONE` removes the tax from the economy. Or give an account name or UUID that receives it. |

## cancellation

Sellers pay a fee to cancel their own listing.

| Setting | Default | Meaning |
|---|---|---|
| `fee-base` | `1000` | The fee is `fee-base` × `fee-percentage` / 100, so 100 by default. It doesn't depend on the item's price. |
| `fee-percentage` | `10` | See above |
| `exempt-when-no-bids` | `false` | `true`: cancelling a listing with no bids is free |
| `insufficient-funds` | `REJECT` | When the seller can't pay: `REJECT` refuses the cancellation, `WAIVE` cancels for free |
| `fee-destination` | `NONE` | `NONE` removes the fee from the economy, or an account name or UUID that receives it |
| `cooldown` | `0s` | Time between two cancellations by the same seller (`0s` = off) |

## listing-fee

| Setting | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Charge a fee for every new listing |
| `amount` | `0` | The listing fee |

## limits

| Setting | Default | Meaning |
|---|---|---|
| `default-listings` | `3` | Active listings for players without a [limit permission](Permissions.md#listing-limits) |
| `named-listing-limits` | `vip: 8`, `mvp: 12` | Names for `betterauctions.limit.<name>` and the number each one allows |
| `max-active-bids` | `0` | Auctions a player can lead at once (`0` = unlimited) |
| `listing-cooldown` | `10s` | Time between two new listings by the same player |
| `max-unclaimed-mailbox-entries` | `0` | Refuse new listings while the seller has this many unclaimed mailbox entries (`0` = no limit) |

## items

| Setting | Default | Meaning |
|---|---|---|
| `mode` | `BLACKLIST` | `BLACKLIST`: the listed materials can't be sold. `ALLOWLIST`: only they can be sold. |
| `materials` | admin and debug blocks | Material names, for example `BEDROCK` or `COMMAND_BLOCK`. Also editable with `/ah blacklist`. |
| `name-contains` | empty | Parts of item names to match as well (case doesn't matter) |
| `require-exact-round-trip` | `true` | Refuse any item that doesn't come back identical after being stored. Keep this on. |

## notifications

| Setting | Default | Meaning |
|---|---|---|
| `watch-ending-window` | `5m` | Watchers are told when a watched auction is this close to ending |
| `sound` | `minecraft:entity.experience_orb.pickup` | Sound played with notifications (empty = none) |
| `action-bar` | `true` | Also show notifications on the action bar |

## processing

| Setting | Default | Meaning |
|---|---|---|
| `expiry-check-interval` | `5s` | How often ended auctions are settled |
| `expiry-batch-size` | `50` | Auctions settled per check |

## gui

| Setting | Default | Meaning |
|---|---|---|
| `chat-prompt-timeout` | `60s` | How long players have to answer a chat prompt, such as typing a bid amount |

## update-checker

| Setting | Default | Meaning |
|---|---|---|
| `update-checker` | `true` | Checks SpigotMC for a newer BetterAuctions version on startup and every 6 hours. When one is out, the console says so once, and players with `betterauctions.update` (operators by default) get a message with a download link when they join. Only the plugin's public SpigotMC id is sent. Set `false` to never check. |

## discord

A public feed of auction events in a Discord channel. Off until you set `webhook-url`. In Discord: channel
settings > **Integrations** > **Webhooks** > **New Webhook** > **Copy Webhook URL**, paste it here, then `/ah reload`
and `/ah webhook test`. Keep the URL secret: anyone with it can post in the channel.

| Setting | Default | What it does |
|---|---|---|
| `webhook-url` | `''` | The channel's webhook URL. Empty = the feed is off. |
| `image-url` | `''` | Optional thumbnail picture; `{material}` becomes the item's material in lower case (e.g. `diamond_sword`). Needs an image site of your choice. |
| `events.<event>.enabled` | see below | Post this event or not. |
| `events.<event>.url` | `''` | Post this event to another channel instead. Empty = `webhook-url`. |
| `events.<event>.color` | per event | The card's color, like `'#2ECC71'`. |
| `events.ending-soon.window` | `5m` | How long before the end the "ending soon" card is posted (once per auction). |

Events: `listed`, `sold` and `expired` (ended without a sale) are on by default. `bid` (only bids that take the
lead), `ending-soon` and `withdrawn` (cancelled by the seller or an admin; never says who or why) are off.

The card text is in `lang/<language>.yml` under `discord:`, as plain text with Discord markdown (`**bold**`), not
MiniMessage. Placeholders: `{id} {item} {seller} {player} {price} {buynow} {time}`. Item names and player names are
escaped, and no card can ping anyone.

Cards are sent in the background, one at a time, and the server never waits on Discord. If Discord asks to slow
down, BetterAuctions waits; if it stays unreachable, a card is dropped after 3 tries with one console warning. The
webhook URL never appears in logs. Events are only posted after they are saved, and with several servers sharing
one MySQL database each event is posted once.
