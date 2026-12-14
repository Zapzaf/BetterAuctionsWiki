# Upgrading

## From BetterAuction (1.2.x and older)

In 1.3.0 the plugin was renamed from **BetterAuction** to **BetterAuctions**, together with its permissions and
placeholders. The `/ah` command is unchanged.

1. Stop the server.
2. Remove the old `BetterAuction-x.y.z.jar` from `plugins/` and add the new `BetterAuctions-x.y.z.jar`.
3. Start the server. `plugins/BetterAuction/` is moved to `plugins/BetterAuctions/` automatically. You keep your
   config, SQLite database, recovery journal and edited `lang/` and `gui/` files. MySQL data isn't affected.

Two safety stops protect your data:

- If the old jar is still installed, BetterAuctions refuses to start. Remove the old jar and restart.
- If the old folder can't be moved, for example because a file is locked, BetterAuctions refuses to start rather
  than begin with an empty database. Stop the server and rename the folder by hand.

### Update permissions and placeholders

| Before | From 1.3.0 |
|---|---|
| `betterauction.sell`, `betterauction.admin`, ... | `betterauctions.sell`, `betterauctions.admin`, ... |
| `betterauction.limit.8`, `betterauction.limit.vip` | `betterauctions.limit.8`, `betterauctions.limit.vip` |
| `%betterauction_listings%`, ... | `%betterauctions_listings%`, ... |

Player permissions such as sell, bid and mailbox are granted to everyone by default, so they keep working. Update
anything you set by hand:

- staff permissions given to players who aren't operators
- listing limits
- permissions set to `false`
- placeholders on scoreboards, tab lists and holograms

With LuckPerms, rename each node you use, for example:

```
/lp bulkupdate all update permission betterauctions.limit.vip "permission == betterauction.limit.vip"
/lp bulkupdate all update permission betterauctions.admin "permission == betterauction.admin"
```

To find old nodes that are still in use, run `/lp search betterauction.` and update every result that doesn't
start with `betterauctions.`.

### Confirm button text

The confirm dialog's language keys `gui.confirm.yes` and `gui.confirm.no` are now `gui.confirm.confirm` and
`gui.confirm.back`. Your existing `lang/` files need no change: the bundled text fills in. Re-apply your wording
only if you had customized those two buttons.

## From 1.1.0 and older: messages.yml

Messages moved from `messages.yml` to `lang/<language>.yml`. `messages.yml` is no longer read. Copy any custom
edits into `lang/en_US.yml`, or into the language you use.

## From 1.0.0: storage

1.0.0 only supported MySQL. A `config.yml` without `database.type` keeps using MySQL, so an upgraded server never
silently switches to an empty SQLite database. Add `type: MYSQL` to make that explicit.
