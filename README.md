# myrepo

Partial source of a **phpFox 4 add-on** called Videoplus (author: uche_okonkwo,
HOOKCELL). It adds a paid media store on top of phpFox: cart, checkout,
subscriptions, points, vouchers and payment gateways.

This is not a standalone app. It has no entry point of its own and will not run
without the phpFox framework, its database tables and the AbstractCart /
AbstractStore modules.

## What it does

| File | Role |
| --- | --- |
| `index.php` | Placeholder service class. Returns the current user's mail through `mail.api`. |
| `buyitem.class.php` | Buys one store item for a user. Creates a cart, adds the item, marks the cart paid, then pays for it with **points** (not money) and marks the order completed. |
| `process.class.php` | Background logic for paid content: works out the next due date of a subscription, counts paid cycles, grants access, creates voucher PINs, and sends in-site mail. |
| `purchased.php` | API method that returns the products the current user has bought, filtered by media type (video, music, live, event, tv, radio). |
| `featured.php` | API method that returns featured items for the home screen, split into video and music groups. |
| `stripe.class.php` | Stripe payment gateway for phpFox (test and live keys, USD/CAD/EUR/GBP/AUD, falls back to an alternate currency price). |
| `2checout.class.php` | 2Checkout gateway for phpFox. Note the spelling: `2checout`, not `2checkout`. |
| `test.json` | Saved sample error response from an API (SSL required). Not used by the code. |
| `loadme.geojson` | Sample GeoJSON polygon for a land parcel in Yuma County, Arizona (PLSS section data). |
| `loadcredit.geojson` | Small sample GeoJSON polygon with fixed styling, used for map drawing. |
| `README.dev.md` | Notes that were added on the `dev` branch only. |

## How the money and access flows work

1. A user buys an item. `buyitem` creates a cart and a cart item, then locks the cart.
2. The cart total is turned into points with `points_exchange` from the store config.
3. If the user has enough points, the points come off the account and the order is set to `completed`.
4. `process::assign_due_date` sets the new due time from the product duration in days, stores how many cycles were paid, and marks access paid or unpaid.
5. Real money payments go through the phpFox gateway classes (`stripe.class.php`, `2checout.class.php`). They only build the payment form. The callback that marks an order paid lives in phpFox, not here.

## Requirements

- phpFox 4.x with the AbstractCart, AbstractStore, AbstractBridge and API modules.
- MySQL with the usual `phpfox_abstract_cart_carts`, `phpfox_abstract_store_prod*`, `phpfox_lavash_pins` and `phpfox_user_activity` tables.
- A web server with PHP. The code is written in the phpFox 4 style (service classes, `Phpfox::getService()`).
- No dependency manager, no build step and no autoloader of its own.

## Status and warnings

- **Incomplete.** Several classes use services and variables that are never defined in the file (for example `$oServAbsBrUser` and `$oServAbsBrActivity` in `buyitem.class.php`). They expect a bootstrap that is not in this repo.
- **Not safe to deploy as is.** Queries are built by joining strings instead of prepared statements, and `buyitem.class.php` runs `eval()` on strings from other services.
- **No tests.** There is no test runner, no fixtures and no CI.
- **Secrets:** the gateway classes read Stripe and 2Checkout keys from phpFox settings. Never commit real keys. `test.json` is sample data only.
- **Voucher PINs** are made with `str_shuffle` on a fixed digit string. That is not random enough for a value worth money. Use `random_int` instead.

## Suggested next steps

1. Add the missing bootstrap and service definitions so the classes can be loaded.
2. Replace joined-string SQL with phpFox's query builder.
3. Remove `eval()` from `buyitem.class.php` and call the bridge services directly.
4. Add a small test harness for `process::assign_due_date` and the points maths.
5. Move all keys to environment config and remove `test.json` from version control.

## Branches

- `master` — main branch.
- `dev` — adds `README.dev.md`. Kept for branch and commit-flow testing.

## License

No license file is present. Treat the code as all rights reserved until one is added.
