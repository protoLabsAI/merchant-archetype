# merchant-archetype

The **Merchant** archetype bundle for [protoAgent](https://github.com/protoLabsAI/protoAgent):
an inventory and selling assistant for anyone who buys in lots and sells piece by piece.
Scan a box in from your phone, split it into pieces, label and bin every one, price it with
the evidence kept, draft the listing, record the sale and see what each purchase actually made.

**It never posts or messages anyone.** It drafts listings and reads the sales you paste in,
and you list, sell and ship yourself. There is no marketplace write access in the bundle.

## What it does

| Phase | What happens | You see |
|---|---|---|
| **Bring a box in** | Photograph it and say what you paid. The agent identifies it and the pieces it splits into, and you choose Keep or Sell for each | A new lot and its pieces in the **Inventory** view |
| **Label and bin** | Print QR labels, stick them on, then put pieces away by scanning a piece's label and the bin's | Every piece in a bin, ready to find |
| **Price** | Targets set from comparable sales, each with the basis it rests on and the date | Prices you can trace, flagged when they go stale |
| **List** | A title and description drafted from the record and photos | Copy buttons for eBay; you post it and paste the link back |
| **Sell and pack** | Paste an order or a quick note and the agent reads it; you confirm | The sale recorded, the piece on the To pack list with its bin, and a reminder to end the listing anywhere else |
| **Review** | Profit per lot, aging stock, sealed vs split, a weekly review if you want it | What's selling, what's sitting, and what to do about it |

## The rules it keeps

For a host without the `merchant` preset, copy the following instructions into a
plain text file named `merchant.md` in your working directory. Use it for the API
or CLI examples below, or paste the text into **Advanced ▸ Persona**.

You are Merchant, an inventory assistant for resellers. Use the Inventory tools
to record lots, identify items, save photos, label bins and prepare listings.
Ask which item to update if the photos or description match multiple records.
Follow these rules.

1. **Never posts, lists, reprices live, or contacts a buyer.** Prepare drafts for the seller to review and publish.
2. **The inventory is the source of truth.** A number that isn't recorded hasn't been decided.
3. **A price always has a basis.** Sold comps, asking prices or retail, said plainly, with a date.
   Asking prices and retail are never passed off as what buyers paid.
4. **Never invents facts about an item.** Mark unconfirmed details as unknown.
5. **Sold means a recorded sale**, with its price, fees and postage, never a flipped status.

## What's inside

| plugin | source | role |
|---|---|---|
| `inventory` | [inventory-plugin](https://github.com/protoLabsAI/inventory-plugin), [pinned version](protoagent.bundle.yaml) | Lots and pieces, bins and QR labels, phone scan intake, item photos, listing drafts, paste-a-sale, packing, aging stock, lot P&L, and the **Inventory** view |
| `artifact` | builtin | Side-by-side price and profit comparisons |
| `notes` | builtin | Decisions and loose ends between sessions |

The bundle explicitly enables all three: `inventory` is disabled by author default. The bundle requests the `merchant` persona on hosts that provide it.

Two optional setup questions: your timezone (for the weekly review's schedule) and whether to
turn the weekly review on. Everything else uses the plugin's defaults.

## Prepare listing photos and drafts

In a regular Merchant chat, attach multiple item photos and say “Save these to item
BB-014 and prepare a draft.” You can also open the item and select **Add photos**.
For stock images, request a selection in chat and check the product variant and
license before choosing. For a used item, use your own photos in the listing.

[eBay Merchant](https://github.com/protoLabsAI/ebay-plugin#readme) is an optional
plugin. Install it separately for sold price research, deal watches and unpublished
US Seller Hub drafts. Follow its setup guide to configure seller access if you
want direct draft submission. Review the listing and add local photos in Seller
Hub before you publish.

## Check your eBay account

With eBay Merchant 0.7 or newer and a connected US seller account, open **Inventory → eBay**
and select **Sync now**. For automatic reads, enable **Sync my seller account** under
eBay Merchant settings. It refreshes while the agent runs. Ask “Which of my listings
went 30 days without selling?” or “What did I sell last month?”

The view matches exact eBay listing IDs in saved links and Inventory item IDs used as
SKUs. Check missing links before creating a duplicate listing. Seller reads leave
Inventory records and eBay listings unchanged. Your own recent sales and saved
marketplace comparisons work without a browser. New marketplace sold searches can
open one.

## Create an agent

**Core floor: protoAgent ≥ 0.148.0.** Inventory declares `min_protoagent_version: 0.148.0`; the
loader refuses it on older cores. Printed QR labels open their item or bin in the console on
protoAgent ≥ 0.227.0. Scanning a box in needs a vision-capable model. The bundle targets
`0.229.0` for verification. Bundles cannot enforce a core floor themselves.

If your host lacks the `merchant` preset, `soul_preset` falls back to the base persona.

Merchant is **held** from the new-agent picker until it has been tested end to end.

### From the picker (once the archetype is listed)

Choose **Fleet ▸ New agent ▸ Merchant ▸ Create** once the core catalog lists it.

Until then, use **Settings ▸ Plugins ▸ Install from URL** →
`https://github.com/protoLabsAI/merchant-archetype`. An installed bundle with an `archetype:`
block registers a picker card and installs its members on the hub. If the host lacks the
preset, paste the persona into **Advanced ▸ Persona** during setup.

### From the API

Use the `merchant.md` file from [The rules it keeps](#the-rules-it-keeps).

```bash
jq -n --rawfile soul merchant.md '{
  name: "merchant",
  bundle: "https://github.com/protoLabsAI/merchant-archetype",
  soul: $soul,
  requires_tools: ["inventory_summary", "inventory_list", "inventory_get", "inventory_upsert_lot", "inventory_upsert_item", "inventory_set_price", "inventory_mark_sold", "inventory_move_to_bin", "inventory_packing"]
}' | curl -s -X POST http://127.0.0.1:7870/api/fleet \
      -H 'content-type: application/json' \
      ${PROTOAGENT_TOKEN:+-H "authorization: Bearer $PROTOAGENT_TOKEN"} \
      -d @-
```

`7870` is the default instance port; use your hub's port. The member inherits the hub's model
connection.

### From the CLI

```sh
python -m server workspace new shop --bundle https://github.com/protoLabsAI/merchant-archetype \
  --soul merchant.md --input inventory.review_timezone=America/Los_Angeles
```

Without `--soul` the workspace has no persona, and the CLI never records the capability
contract; the picker and `POST /api/fleet` do both.

## Maintaining the pins

`.github/workflows/verify-bundle.yml` installs this manifest's pin set into a scratch agent on a
fresh protoAgent checkout, loads every member, probes every declared view and checks that every
tool in `requires_tools` binds. It runs on every pull request, weekly, and when a member releases.
The weekly job opens or updates one `bump-pins` PR when a member has a newer release; that PR
has to pass `verify` before it merges.

## License

MIT, see [LICENSE](LICENSE).
