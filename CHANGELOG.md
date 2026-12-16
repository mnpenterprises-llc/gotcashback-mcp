# Changelog

The hosted server at `https://mcp.gotcashback.com` is deployed continuously; the version number is
the one reported in `serverInfo` and the server card, and is bumped when the registry listing is
republished. Dates are the dates the change went live.

## 1.3.0 — 2026-12-16

Registry republish; the server reports 1.3.0, and the changes below are available, once this
release is deployed.

- **Gift card deals** — new anonymous, read-only tool `get_gift_card_deals`: the stores in a country
  whose best gift card discount right now is well above their usual discount, best first. Each deal
  carries `discount_percent`, `usual_discount_percent`, `sellers`, `url` and `gift_cards_url`. Takes
  an optional `country_code` (default `us`) and `limit` (default 10, at most 50). It is the same
  list as the Gift Card Deals card on the GotCashback home page.
- **Usual gift card discount** — both gift card tools now return, per store, `best_discount_percent`
  (the best discount on sale now) and `usual_discount_percent` (the median of the store's daily best
  discount over the last 30 days), so an assistant can say whether today's discount is better than
  usual. `usual_discount_percent` is absent when the store has fewer than 14 days of history.

## 1.2.1 — 2026-12-13

Registry republish; the change below is live, and the server reports 1.2.1 once this release is
deployed.

- **Multi-store gift cards** — a gift card that works at several stores (a restaurant group card
  such as Darden Restaurants, or a brand family card such as Gap Brands) is now returned for every
  store that accepts it, not only for the store it is sold under. Such a card carries the new
  field `multi_store_card` with the name of the card; a store's own cards do not have the field.
  Both gift card tools return it.

## 1.2.0 — 2026-11-29

Registry republish; the server reports 1.2.0, and the tools below are available, once this release
is deployed.

- **Credit card catalog** — three anonymous, read-only tools: `get_credit_cards` (filters for card
  type, issuer, no annual fee, spend category, card name, store cards and closed cards),
  `get_credit_card_by_id` (one card in full) and `get_credit_card_offers_by_store_name` (issuer
  card-linked offers and PayPal at a store). United States catalog at present.
- **Your own cards** — four read-only account tools: `get_my_cards`,
  `get_my_best_cards_by_store_name` (your cards ranked at a store, plus complete ways to pay that
  combine a cashback portal, a card-linked offer or PayPal with a card),
  `get_my_best_cards_by_category` and `get_my_card_alerts`.
- **New OAuth scope `cards`** for the wallet tools. A connection authorized before 1.2.0 does not
  have it: remove and re-add the connector to grant it. `get_my_card_alerts` uses the existing
  `alerts` scope.
- Every card carries `url` and a tracked `apply_url`; store cards are marked `store_only`, and
  cards closed to new applicants are marked `open_to_applicants: false` and carry no apply link.

## 1.1.2 — 2026-11-27

Registry republish; the server reports 1.1.2 once the release below is deployed.

- **Points and miles as cash** — cashback rates from airline-miles, credit-card and points portals
  are reported as the cash they are worth, converted with the programme's point value: "600 miles"
  at 0.01 a mile is a `fixedamount` of 6, and "2 miles / $" at 0.015 a mile is a `percent` of 3.
  Previously `rate` carried the raw points number.
- **`original_rate`** — new field on a cashback rate with the portal's own wording ("Up to 600
  miles"); absent for cash portals.
- **`points` rate type** — a points or miles rate whose programme has no point value is typed
  `points` (in addition to `percent` and `fixedamount`); `rate` is then the raw points number and
  should not be shown as a percentage or an amount of money.
- `get_best_deals_by_brand` / `get_best_deals_by_category` rank a miles rate by its converted
  percentage; one with no point value can no longer be a store's best rate.

## 1.1.1 — 2026-10-09

Registry republish with an updated listing description; the server reports 1.1.1. Rolls up the
behaviour changes deployed since the 1.1.0 publish:

- **2026-09-08** — Cashback alerts fire only on a store's best **flat** rate from a cash-paying
  portal. "Up to" tiered rates and airline-miles, credit-card and points portals no longer satisfy a
  threshold; alerts last notified on an excluded rate re-arm. The `set_store_alert` description states
  the rule.
- **2026-09-07** — Store-name search (`get_cashback_rates_by_store_name`, `get_gift_cards_by_store_name`,
  `get_stores_by_name`) matches at word boundaries instead of anywhere in the name, so "Gap" no longer
  matches every store containing those letters. Best match still comes first.
- **2026-09-06** — The account reads (`get_my_profile`, `get_my_favorite_stores`, `get_my_alerts`)
  return the same snake_case field names as the comparison tools (`store_id`, `alert_type`, …) in both
  the text block and `structuredContent`; `alert_type` round-trips as `cashback` / `gift_card`, so a
  value read from `get_my_alerts` can be passed straight to `set_store_alert` / `remove_store_alert`.
- **2026-09-05** — The server description and initialize instructions quote the live coverage
  figures (portals, countries, US portals) from `/v1/coverage` instead of a fixed "30+ countries".
- **2026-09-04** — Server-side telemetry (Application Insights) for availability monitoring. No
  change to tool behaviour.

## 1.1.0 — 2026-09-04 (Official MCP Registry publish)

Listed as `com.gotcashback/gotcashback` on https://registry.modelcontextprotocol.io.

- Optional OAuth 2.1 sign-in (authorization code + PKCE, dynamic client registration, refresh tokens)
  and the six account tools: `get_my_profile`, `get_my_favorite_stores`, `toggle_favorite_store`,
  `get_my_alerts`, `set_store_alert`, `remove_store_alert`. Anonymous calls to them return a 401
  challenge; the comparison tools stay anonymous.
- Portal payout terms (`sign_up_bonus`, `minimum_payout`, `payment_frequency`, `payment_methods`) on
  every portal result, with the sign-up bonus linked through its own tracked `url`.
- `get_best_deals_by_brand` and `get_best_deals_by_category`.
- Tracked GotCashback links (`url`, `gift_cards_url`) on every store, rate, gift card and portal
  result; the initialize instructions require clients to show every returned portal with its link,
  not only the best rate.
- Tool metadata tuned for discovery: titles, when-to-use descriptions, read-only / idempotent /
  destructive annotations and published output schemas with typed `structuredContent`.
- Stateless Streamable HTTP transport; SEP-1649 server card at
  `/.well-known/mcp/server-card.json`.

## 1.0.x — 2026-02 to 2026-07

- 2026-02-25 — First release: cashback rates by store id, stores by country, countries, portals.
- 2026-02-26 — Gift cards by store id; cashback rates by store name.
- 2026-03-03 — Gift cards by store name; portals by name.
- 2026-07-27 — Server card and agent-discovery metadata.
