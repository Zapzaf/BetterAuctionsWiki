# Permissions

BetterAuctions checks permissions both in commands and when a menu button is clicked, so menus can't be used to
get around them.

## Players

Granted to everyone by default.

| Permission | Allows |
|---|---|
| `betterauctions.use` | Open and browse the auction house, search, view listings, use the watchlist |
| `betterauctions.sell` | List items, see and cancel your own listings |
| `betterauctions.bid` | Place and raise bids, see your bids |
| `betterauctions.buynow` | Use Buy Now |
| `betterauctions.mailbox` | Open the Auction Mailbox and claim money and items |
| `betterauctions.history` | View your auction history |

To take one away, set it to `false`. For example, to stop a player from selling:

```
/lp user <name> permission set betterauctions.sell false
```

## Staff

Granted to operators by default.

| Permission | Allows |
|---|---|
| `betterauctions.admin` | `/ah admin`, freezing and unfreezing listings, `/ah recover` |
| `betterauctions.cancel` | Force-cancel any listing with no fee. In the menu this also needs `betterauctions.admin`. |
| `betterauctions.reload` | `/ah reload` |
| `betterauctions.update` | Get a chat message on join when a newer BetterAuctions version is available |
| `betterauctions.blacklist` | `/ah blacklist` |
| `betterauctions.inspect` | `/ah inspect` |
| `betterauctions.tax` | `/ah tax` |
| `betterauctions.bypass.cooldown` | Ignore the listing and cancellation cooldowns |

## Listing limits

Players can have `limits.default-listings` active listings at once (3 by default). Limit permissions raise this.
Nobody has them by default. If a player has several, the highest one counts.

| Permission | Active listings |
|---|---|
| `betterauctions.limit.<number>` | That number, for example `betterauctions.limit.8` |
| `betterauctions.limit.<name>` | The number set for that name under `limits.named-listing-limits` (by default `vip` = 8 and `mvp` = 12) |
| `betterauctions.limit.unlimited` | No limit |

Example: give your VIP group 8 listings.

```
/lp group vip permission set betterauctions.limit.vip true
```

`%betterauctions_listing_limit%` shows a player's current limit (see [PlaceholderAPI](PlaceholderAPI.md)).
