---
name: products-and-promo-codes
description: Use when the user wants to sell shoes, clothing or accessories in udansa Hub, update prices or stock, or create, limit, check or switch off discount codes for courses, events or products.
---

# Products and promo codes

## Products

1. Read `udansa_products_list` first, so that you do not create a product twice.
2. Collect name, `category` (`shoes`, `clothing` or `accessories`), `price`, sizes with the pieces in stock, and pictures. Ask only for what is missing.
3. Show the product in plain words and save after the user agrees, with a new `idempotency_key` per product.

- An active product needs a `price` above 0. Without a price, save it with `is_active: false`.
- With sizes, use `variants`: each size once, with its `stock_quantity`. A write replaces the whole list. To change one size, read the product and send all sizes back.
- `image_urls` are public addresses, the first one is the main picture. A write replaces the list.
- Take a product off sale with `is_active: false`. Delete it only when the user says so.

## Promo codes

The hub calls them "Discount codes", in German "Rabattcodes". Use the word of the hub when you talk to the user.

Clear these points before you save:

- What the code gives. `discount_type` is `percentage`, `fixed_amount`, `early_bird` (percent until `early_bird_deadline`) or `group` (percent from `min_group_size`). A `fixed_amount` counts once per order.
- What it applies to: one course (`course_id`), one event (`event_id`), some ticket categories of it (`ticket_category_ids`) or one product (`product_id`). Without any of these it applies to everything. Say that clearly, because it is easily overlooked.
- How long and how often: `valid_until` and `max_uses`. When both are missing, point out that the code has no limit.

The `description` of a code is internal. The `code` itself is stored in capitals.

## Check and end codes

- `current_uses` says how often a code was used. Compare it with `max_uses`.
- End a code with `udansa_promo_codes_update` and `is_active: false`. A used code cannot be deleted: that answers `conflict`.
- This connection does not see orders. Say so when the user asks what a code earned.
