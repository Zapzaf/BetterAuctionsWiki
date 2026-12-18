# GUI Layouts

Every menu's layout is a file in `plugins/BetterAuctions/gui/`. Edit it and run `/ah reload`. If a file has an
error, such as an invalid slot, material or MiniMessage tag, the reload is refused and the previous layout stays
active.

| File | Menu |
|---|---|
| `navigation.yml` | The bottom bar shared by the browse and list menus: bids, listings, mailbox, browse, history, watchlist, sell help |
| `browse.yml` | The main auction house (`/ah`, `/ah search`, `/ah admin`) |
| `lists.yml` | Personal lists (`/ah bids`, `/ah listed`, `/ah history`, `/ah watchlist`) |
| `categories.yml` | The category picker |
| `detail.yml` | One listing (`/ah view <id>`) with bid, Buy Now, watch and cancel buttons |
| `confirm.yml` | The confirmation for Buy Now and cancelling |
| `mailbox.yml` | The Auction Mailbox (`/ah mailbox`) |
| `preview.yml` | The contents viewer: opens when a player clicks a shulker box, barrel or other filled container in the detail view |

## What you can change

| Key | Meaning |
|---|---|
| `rows` | Menu height, 1 to 6 |
| `title` | Menu title (MiniMessage). Leave it out to use the language file. |
| `content-slots` | Where listings or mailbox entries go, in the browse, list and mailbox menus |
| `item-slot` | Where the item being viewed or confirmed is shown, in the detail and confirm menus |
| `filler` | Glass panes (or any material) that fill the empty `slots`. Set `enabled: false` to turn it off. |
| `items` | The buttons, by name |
| `decorations` | Extra items that only look nice and do nothing when clicked |

Each button under `items`, and each decoration, supports:

| Key | Meaning |
|---|---|
| `slot` or `slots` | One slot (`46`), a list (`[10, 11, 12]`) or ranges (`'0-35'`) |
| `material` | Any item material, for example `EMERALD` |
| `custom-model-data` | A custom model number for resource packs |
| `glow` | `true` adds an enchantment glint |
| `enabled` | `false` hides the button |
| `name`, `lore` | MiniMessage text. Leave them out so the button follows the active language. |

Slots count from 0 in the top-left corner, 9 per row. A 6-row menu has slots 0 to 53.

## Example: a resource-pack button

```yaml
items:
  mailbox:
    slot: 48
    material: PAPER
    custom-model-data: 10042
    glow: true
```

## Example: a decoration

```yaml
decorations:
  border-accent:
    slots: [42, 43]
    material: BLACK_STAINED_GLASS_PANE
    name: ' '
```

## Tips

- Prefer leaving `title`, `name` and `lore` out. Then the menus switch language with `language` in `config.yml`,
  and wording changes go in `lang/`.
- Buttons only appear when they apply: for example, the bid button only shows on auctions you can bid on, and
  admin buttons only for staff.
- Menus never let players take or move items, whatever the layout.

## Contents viewer (`preview.yml`)

When a listing is a shulker box, barrel, chest, hopper, dispenser or dropper with items inside, its detail view
shows **Click to view contents**. Clicking opens a read-only menu: the container's slots on top, in the same
places as in the container, and one row of buttons under them. A container inside a container (a shulker in a
chest) opens the same way, and **Back** steps out one level. Nothing can be taken out.

`preview.yml` only lays out that bottom row, so it always has `rows: 1` and its slots are `0`-`8`, left to right.
Set `enabled: false` to turn the viewer off; the "Click to view contents" line disappears with it.
