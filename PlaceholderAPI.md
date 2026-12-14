# PlaceholderAPI

If [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) is installed, BetterAuctions registers
these placeholders automatically. No eCloud download is needed. Without PlaceholderAPI, the plugin works the same.

| Placeholder | Shows |
|---|---|
| `%betterauctions_listings%` | The player's active listings |
| `%betterauctions_listing_limit%` | The player's listing limit, or `unlimited`. Offline players show `limits.default-listings`. |
| `%betterauctions_leading_bids%` | Auctions the player is currently winning |
| `%betterauctions_mailbox%` | Unclaimed mailbox entries |
| `%betterauctions_mailbox_money%` | Unclaimed money in the mailbox |
| `%betterauctions_held%` | Money currently held for the player's bids |
| `%betterauctions_active_auctions%` | Active auctions on the whole server |

Values are cached for about 5 seconds, so they can lag slightly behind. They show `0` until the first lookup
finishes.

Before 1.3.0 the placeholders started with `%betterauction_` (no "s"). See [Upgrading](Upgrading.md).
