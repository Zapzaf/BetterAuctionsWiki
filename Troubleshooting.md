# Troubleshooting

## BetterAuctions doesn't start

Check the console. BetterAuctions says why:

| Message | Fix |
|---|---|
| `Configuration error: ...` | Fix the listed settings in `config.yml`, `lang/` or `gui/`, then restart. |
| `No Vault economy provider found` | Install Vault and an economy plugin that supports it, or set `economy.type: EXP` to use vanilla experience. |
| `economy.type is EXP, but this database was used with VAULT ...` (or the reverse) | The currency was switched while auctions, bids or money are still open. See [Switching currency](#switching-currency). |
| `The old BetterAuction jar is also installed` | Remove `BetterAuction-x.y.z.jar` from `plugins/` and restart. See [Upgrading](Upgrading.md). |
| `Could not move plugins/BetterAuction ...` | Stop the server and rename `plugins/BetterAuction` to `plugins/BetterAuctions` by hand. |
| MySQL connection errors | Check the `database` settings. MySQL 8 without SSL needs `allowPublicKeyRetrieval: 'true'`. See [Storage](Storage.md). |

## "Missing message: ..." in a menu or chat

Your language file is missing that key and no bundled text exists for it. Usually it's a custom language file:
copy the missing key from `lang/en_US.yml`. If you see `gui.confirm.yes`, update to 1.3.0 or newer.

## A player can't sell, bid or buy

- Check their permissions: see [Permissions](Permissions.md).
- They may have reached their listing limit, the listing cooldown or `max-active-bids`.
- The item may be on the blacklist (`/ah blacklist list`), or it may not come back identical after being stored.
  Some custom items can't be sold for that reason; this protects them from being changed.
- With Vault, bids, Buy Now and money claims need the economy plugin. If Vault's economy is unavailable, they're refused and
  nothing changes.
- With `economy.type: EXP`, prices and bids must be whole numbers of experience points, and the player needs that
  many points (not levels).

## Nothing happens when I change config.yml

Run `/ah reload`. Changes to `database` and `economy.type` need a full restart.

## After a crash

BetterAuctions recovers automatically on the next start. Interrupted listings, bids and claims are rolled back or
completed, and money or items in between are returned through the mailbox.

A few rare cases can't be decided automatically, for example a crash exactly while a mailbox item was being handed
over. These are left for staff:

1. Check the console for messages saying something "may already have been delivered" or "paid".
2. Run `/ah recover` to see stuck claims and payouts.
3. Check the player's inventory or balance, then resolve each one:
   - `/ah recover claim <entry-id> delivered` if the player got it, or `reset` to let them claim it again
   - `/ah recover payout <tx-id> paid` if the account received it, or `reset` to retry
4. Check `plugins/BetterAuctions/journal/review/`. Recovery notes that couldn't be read are moved there.

Auctions marked "Needs recovery" can be cancelled with `/ah cancel <id>`. This returns the item and refunds bidders.

## Tax or fees aren't arriving

`tax.destination` and `cancellation.fee-destination` must be a UUID, or the name of an account your economy already
knows. Payouts to an unknown account stay pending and are logged; they're never marked as paid. With
`economy.type: EXP`, a payout to a player waits until that player is online.

## Resetting files to defaults

Delete any file, or the whole `plugins/BetterAuctions/` folder, and run `/ah reload`. Every missing file is
recreated with its default content (`config.yml`, `lang/*.yml`, `gui/*.yml` and the `journal/` folders) and then
loaded. The reload lists which files were recreated. Files that still exist are never overwritten.

- **Data is kept.** Deleting the folder doesn't delete auctions, bids or mailbox entries while the server runs. On
  MySQL they're in the database. If the SQLite file `database.db` is deleted while the server runs (possible on
  Linux), `/ah reload` saves a complete copy of the open database back to `database.db` and turns BetterAuctions
  off. Restart the server and everything is there. If that copy can't be written, the console says so: don't
  restart, restore `database.db` from a backup first.
- **MySQL servers:** a recreated `config.yml` has the default storage, SQLite. The server keeps using MySQL until
  the next restart. Put your MySQL settings back before restarting, or it starts with an empty SQLite database.
  Your MySQL data stays safe.


## Switching currency

If you change `economy.type` (between `VAULT` and `EXP`), BetterAuctions checks the database on the next start. The
database remembers which currency it was used with. If there are still open auctions, held bids, unclaimed money in
mailboxes, unpaid tax or fee payouts, or recovery journal entries, it refuses to start and the console lists how
many of each. Otherwise their amounts would change currency one to one: 1,000 coins would become 1,000 XP.

To switch:

1. Set `economy.type` back to the old value and start the server.
2. Let open auctions end or cancel them, and have players claim their money from `/ah mailbox`.
3. Stop the server, change `economy.type`, and start again.

Finished history (sold auctions, claimed money) doesn't block a switch. Old amounts in it are shown in the new
currency.
