# How It Works

## Listing types

| Type | How it sells |
|---|---|
| Auction | Players bid. When time runs out, the highest bidder wins. |
| Buy Now | The first player to pay the Buy Now price gets the item. |
| Auction + Buy Now | Players can bid, or end the auction at once by paying the Buy Now price. |

When you list an item, it leaves your inventory and is held by the auction house until the listing ends.

## Bidding

Every bid is a **maximum bid**. You say the most you are willing to pay, and the auction house bids for you only as
much as needed to stay in the lead.

- Your whole maximum is taken from your balance when you bid, and held for you. You can't spend it elsewhere.
- The visible price only rises as far as needed to beat the second-highest maximum, plus the increment.
- If someone else bids higher than your maximum, you're outbid, and your held money goes back to you through the
  Auction Mailbox.
- You can raise your maximum, but you can't lower or withdraw it.
- If you win, you pay the final price. The rest of your maximum is returned through the mailbox.

**Example:** an auction starts at 100 and the increment is 10. You bid a maximum of 500. You lead at 100, the
starting price. Another player bids a maximum of 300. The auction house bids for you, the price becomes 310, and you
still lead. 500 is held for you throughout.

### Anti-sniping

A bid in the last 30 seconds adds 30 seconds to the auction, up to 10 times. This gives other players a fair
chance to answer last-second bids. All three numbers can be changed in the [configuration](Configuration.md#anti-sniping).

## Buy Now while bids exist

Buy Now stays available while a listing is active, even after bids are placed. By default, if bidding goes past the
Buy Now price, Buy Now costs the minimum next bid instead, so it never undercuts the high bidder. Set
`buy-now.price-rule: FIXED` to always charge the listed price.

## The Auction Mailbox

Everything you receive from the auction house waits in your mailbox (`/ah mailbox`) until you claim it:

- items you won or bought
- money from your sales, after tax
- held money returned when you're outbid, and the unused part of a winning maximum
- your items back when a listing ends without a sale or is cancelled

Click an entry to claim it, or use the buttons to claim all money or all items at once. An item is only handed
over if the whole stack fits in your inventory. Mailbox entries are kept until claimed; nothing expires.

## Ending a listing

- **Sold:** the item goes to the buyer's mailbox, and the money minus tax goes to the seller's mailbox.
- **No bids:** the item goes back to the seller's mailbox.
- **Cancelled by the seller:** the seller pays the cancellation fee and gets the item back through the mailbox. Any
  bidder's held money is returned.
- **Cancelled by staff:** no fee. Bidders are refunded and the item goes back to the seller.

Auctions that end while the server is off are settled when it starts again.

## Fees and tax

| | Default |
|---|---|
| Sale tax | 5% of the sale price, paid by the seller |
| Cancellation fee | 100, whatever the item's price |
| Listing fee | Off |

All of these can be changed in the [configuration](Configuration.md). Tax and fees can be removed from the economy
or paid to a server account.

## Notifications

Players are told when they're outbid, when they win, when their item sells, and when a watched auction is about to
end. Players who are offline see their notifications the next time they join.

## How money and items stay safe

- Each bid, purchase and cancellation runs as one database transaction: money, items and records change together
  or not at all.
- Every action checks the listing again on the server, so a menu that's out of date can never cause a wrong
  purchase or bid.
- Before money or items move, a small recovery note is written to `journal/`. If the server crashes at that
  moment, the note is used on the next start to return the money or item through the mailbox.
- A mailbox entry can only be claimed once, even if a player clicks twice or the server crashes mid-claim.
- Every money movement is recorded in a ledger. Staff can see a player's records with `/ah inspect <player>`.
