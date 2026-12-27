# Order Dispatch Desk

Group open order lines into a pick list, compare a purchase order to split deliveries, test a uniform carton layout and estimate billable weight using your carrier rules.

[Browser tools and ChatGPT ZIP](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs/order-dispatch-desk) · [Four example answers](https://github.com/Gout999/bot-drawer/blob/main/examples/order-dispatch-desk.md) · [Help](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support)

## Use a fictional case first

> Order A line 01 for SKU 007 at shelf X needs 2 units, with 1 already fulfilled. Order B line 01 for the same SKU and shelf needs 3, none fulfilled. A held order C asks for 4 more.

Pick 4 from X for SKU 007, allocating 1 to A and 3 to B. Keep the 4 held units outside the pick total.

## Skills included

### [Open Order Pick List](skills/open-order-pick-list/SKILL.md)

Turn active order lines into a bin-by-bin pick sheet and an order breakdown. Subtract fulfilled units, hold repeated line IDs and keep the original SKU strings intact.

No stock checks, reservations or fulfillment actions. Resolve duplicate order-line pairs before picking.

### [Split Receipt Audit](skills/split-receipt-audit/SKILL.md)

Match delivery lines to purchase-order lines and flag overages, shortfalls, unknown items and repeated receipt records. Keep separate order lines even when their item code matches.

A comparison of supplied quantities only. It cannot determine payment, transfer title or verify the physical delivery.

### [Carton Grid Check](skills/carton-grid-check/SKILL.md)

See how many identical boxes fit in a rectangular carton with uniform rotations, required wall clearance and a specified upright rule. Compare the best arrangement with a simple volume bound.

Geometry only. Does not certify a shipment or search all mixed rotations. Check a physical sample.

### [Parcel Weight Check](skills/parcel-weight-check/SKILL.md)

Apply a carrier divisor and billing increment to measured parcels. Compare actual weight with dimensional weight and see how rounding each parcel changes the total.

Checks one explicit rate rule per run. No live tariff, invoice adjustment or shipping label.

## Inputs and permissions

Use invented records or remove names, addresses and confidential details. The plugin supplies text instructions with no bundled scripts, hooks or account connections. Your host client, model and enabled tools still have their own permissions and data policies. Use a text-only chat for the example. No separate account or API key is needed by the pack.

If a field is missing, keep it open for human review. A prompt cannot establish that a real task was completed. Check important outputs against the source before acting.

You may use and adapt these instructions for your own personal or business work. Provided as is by GOUT99 with AI assistance.
