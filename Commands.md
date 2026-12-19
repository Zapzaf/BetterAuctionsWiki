# Commands

Every command starts with `/ah`. The aliases `/auction` and `/auctionhouse` work too. Each command needs the
permission shown; see [Permissions](Permissions.md).

## Players

| Command | What it does | Permission |
|---|---|---|
| `/ah` | Open the auction house | `betterauctions.use` |
| `/ah sell bid <start> [duration]` | Auction the item in your hand | `betterauctions.sell` |
| `/ah sell buynow <price> [duration]` | List the item in your hand for Buy Now | `betterauctions.sell` |
| `/ah sell both <start> <buy-now> [duration]` | Auction with a Buy Now price | `betterauctions.sell` |
| `/ah listed` | Manage your listings | `betterauctions.sell` |
| `/ah cancel <id>` | Cancel your own listing (a fee may apply) | `betterauctions.sell` |
| `/ah bid <id> <maximum>` | Place or raise a maximum bid | `betterauctions.bid` |
| `/ah bids` | Auctions you have bid on | `betterauctions.bid` |
| `/ah buy <id>` | Buy a listing at its Buy Now price | `betterauctions.buynow` |
| `/ah mailbox` | Claim won items, sale money and refunds | `betterauctions.mailbox` |
| `/ah history` | Your past auctions | `betterauctions.history` |
| `/ah watchlist` | Auctions you are watching | `betterauctions.use` |
| `/ah search <query>` | Search by item name, material or enchantment | `betterauctions.use` |
| `/ah view <id>` | Open one listing | `betterauctions.use` |
| `/ah help` | Show the command list (staff commands only for `betterauctions.admin`) | none |

Durations use `s`, `m`, `h`, `d` and `w`, for example `30m`, `24h` or `1d12h`. Leave the duration out to use
`auction.default-duration` from the config.

## Staff

| Command | What it does | Permission |
|---|---|---|
| `/ah admin` | Admin view of the auction house, including frozen listings | `betterauctions.admin` |
| `/ah freeze <id>` | Freeze a suspicious listing so nobody can bid or buy | `betterauctions.admin` |
| `/ah unfreeze <id>` | Unfreeze a listing | `betterauctions.admin` |
| `/ah cancel <id> [reason]` | Force-cancel any listing with no fee. Bidders are refunded and the item goes back to the seller. | `betterauctions.cancel` |
| `/ah inspect <player>` | A player's listings, bids, held money, mailbox and recent transactions | `betterauctions.inspect` |
| `/ah recover` | List stuck claims, interrupted payouts and journal entries | `betterauctions.admin` |
| `/ah recover claim <entry-id> delivered\|reset` | Resolve a stuck mailbox claim | `betterauctions.admin` |
| `/ah recover payout <tx-id> paid\|reset` | Resolve an interrupted tax or fee payout | `betterauctions.admin` |
| `/ah blacklist add\|remove\|list [material]` | Edit the item blacklist or allowlist | `betterauctions.blacklist` |
| `/ah webhook test` | Send a sample card to the Discord feed and show Discord's answer | `betterauctions.reload` |
| `/ah tax` | Collected tax and fee totals | `betterauctions.tax` |
| `/ah reload` | Reload `config.yml`, the language file and `gui/*.yml`. Recreates missing files with defaults. | `betterauctions.reload` |

With `betterauctions.cancel`, `/ah cancel` always force-cancels, even for your own listings. See
[Troubleshooting](Troubleshooting.md#after-a-crash) before using `/ah recover`.
