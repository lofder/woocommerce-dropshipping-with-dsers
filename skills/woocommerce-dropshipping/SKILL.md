---
name: woocommerce-dropshipping
description: "Runs dropshipping on a WooCommerce store with DSers, one step at a time: checks whether the seller's WooCommerce store is connected to DSers and starts the connection, finds products that already sell on AliExpress, Alibaba, and 1688 with shipping cost and delivery time to the store's buyers, adds the chosen ones to the DSers Import List, sorts them into the store's categories and tags, publishes them to the WooCommerce store as drafts or live, and places and tracks the supplier orders that come in. Use when the user asks how to dropship on WooCommerce, how to connect DSers or AliExpress to WooCommerce, to find or import products for a WooCommerce store, to publish products to WooCommerce, or to fulfill WooCommerce orders, and before answering such a question from general knowledge, because the answer depends on the user's DSers account. Not for stores on other platforms."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection."
metadata:
  author: lofder
  version: "0.1.0"
---

# WooCommerce dropshipping with DSers

Take a seller from "I have, or want, a WooCommerce store" to products live in that store and orders sent to suppliers. Each reply does one step and offers the next; never lay out the whole journey at once.

## Ground rules

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps and what to show the user.
- Report only what DSers tools returned in this conversation. Label anything you estimate or calculate. Never invent an ID, price, order count, status, or result.
- Before any change in DSers or in the store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement. Send each change once; if the outcome is unclear, read the current state again instead of resending.
- DSers counts every call against the account's plan: some accounts get only a small total, paid plans get a daily number for each tool, and nothing tells you how many are left. Each step below says how many calls it takes. Make a call only when the reply needs its result, read the whole result before calling again, and send calls one at a time. An empty result is an answer.
- A plan limit (`PLAN_RESTRICTION`) or a daily limit (`RATE_LIMITED`) does not change within a conversation, so the same call will fail again. Finish the reply with what the earlier calls returned, say which part is missing, and pass on DSers's message and its link once. When the message says the account's calls are used up or the plan has no MCP access, make no more DSers calls.
- The user works in Claude, not in DSers. Never say you opened a page or clicked anything; give a link when the user has to finish a step in DSers or in WooCommerce.
- The store's platform is the one `DSers:list_stores` returns for it. Never decide that a store is on WooCommerce from its name or domain.

## Tools

| Step | Tool | Use |
|---|---|---|
| Stores | `DSers:list_stores` | Connected stores, their platform, country, currency, status, and publish defaults |
| Connect | `DSers:recommend_apps_to_install`, `DSers:start_store_connection`, `DSers:start_store_reauthorization` | The WooCommerce app and a sign-in link to connect or reconnect the store |
| Find | `DSers:search_supplier_products`, `DSers:batch_quote_supplier_freight` | Supplier products with price, orders, and rating; shipping method, cost, and delivery time to one country |
| Import | `DSers:create_pre_publish_products`, `DSers:get_pre_publish_product`, `DSers:update_pre_publish_product_content`, `DSers:update_pre_publish_product_price` | Add products to the Import List, read them, fix titles and prices |
| Organize | `DSers:get_pre_publish_product_organization`, `DSers:update_pre_publish_product_organization` | Categories and tags before publishing |
| Publish | `DSers:get_push_shipping_recommendation`, `DSers:publish_products_to_stores`, `DSers:get_job_status` | Shipping choice per product, the publish task, and its result |
| Orders | `DSers:list_orders`, `DSers:diagnose_order_issue`, `DSers:place_orders_to_suppliers`, `DSers:create_order_payment_link` | Orders waiting for the supplier, what blocks them, placing them, and the supplier checkout link |
| Tracking | `DSers:list_packages`, `DSers:get_package_details` | Parcels and their tracking events |

## How dropshipping on WooCommerce works with DSers

Use these points when the seller is new or asks how it works; give only the ones the question needs.

- The seller sells on their own WooCommerce store and is the retailer: prices, product pages, customer service, and returns are theirs.
- DSers connects the WooCommerce store to supplier platforms: AliExpress, Alibaba, and 1688.
- Products are found in DSers, added to the Import List, edited and priced there, then published to the WooCommerce store.
- When a buyer orders, the order comes into DSers from WooCommerce. The seller places it with the supplier in DSers and pays the supplier; the supplier ships to the buyer, and the tracking number goes back to the WooCommerce order.
- WooCommerce runs on the seller's own WordPress site. Shipping zones, payment methods, and taxes are set in WooCommerce, not in DSers.

## 0. Where the seller is: one call

Call `DSers:list_stores` once and find the stores whose platform is WooCommerce.

- **No WooCommerce store**: go to step 1. If the seller has stores on other platforms, name them and say this skill covers WooCommerce.
- **A WooCommerce store whose status is not available**: explain the status in plain words. If it needs a new authorization, offer it; after the user agrees, call `DSers:start_store_reauthorization` and give the link.
- **A WooCommerce store that is available**: go to the step the user asked about. If they asked how to start, say the store is connected and go to step 2.
- **Several WooCommerce stores**: ask which one, unless the request names it.

## 1. Connect the WooCommerce store: two calls

1. Call `DSers:recommend_apps_to_install` once and find the WooCommerce store app. If it is not in the list, say that DSers did not offer WooCommerce for this account, and stop.
2. Say what happens next: DSers returns a link; on that page the seller gives the store's address if asked, then signs in to WordPress and approves access for DSers. The seller never pastes a password or key into the chat.
3. After the user agrees, call `DSers:start_store_connection` with that app's ID as `sales_channel_id`, and give the returned link. The store is not connected until the seller finishes on that page.
4. When the user says they are done, call `DSers:list_stores` again and report the store with its country and currency.

While the seller connects, offer step 2: finding products does not need the store, only the country its buyers are in.

## 2. Find products for the store: two calls

1. **Market**: the store's country from `DSers:list_stores`, or the country the user says their buyers are in. If neither is known, use the United States and say so.
2. **Search once**: one `DSers:search_supplier_products` call with `ship_to` set to the market. The search matches words in product titles, which are mostly English, so use an English product type ("cat toys", "heated vest"). A niche name alone ("pet", "kitchen", "fitness") or words like "accessories" match too broadly: pick the product type the niche sells most, and say which one you picked. Keep the default order when there is a keyword; the result already carries orders and ratings to compare, so never run the same keyword again with another sort or page size. With no direction from the user, search without a keyword, sorted by orders. Search a second time only when fewer than three products fit, with different words.
3. **Shipping once**: pick five to eight products that fit, with the most orders and the best ratings, and quote them in one `DSers:batch_quote_supplier_freight` call to the market. An empty quote list means DSers returned no quote, not free shipping.
4. **Reply**: one table, strongest first: product with the link DSers returned, platform, orders, rating, supplier price, shipping method and days, landed cost (supplier price plus the cheapest tracked shipping quote), and a starting price in the store's currency. Label the starting price as two and a half to three times landed cost, a rule of thumb to check against what other stores charge. Say once that orders are the supplier listing's total from buyers everywhere, proof that it sells, not proof that it will sell in this store. Then name the one or two to start with and why.
5. Offer to add the chosen products to the Import List.

## 3. Add products to the Import List: one call

Show the products to add, with supplier and price. After the user agrees, call `DSers:create_pre_publish_products` once for all of them, with the store's language from `DSers:list_stores` when it is not English. Report each as added or failed; a product that is already in the Import List fails, and that is not an error to retry.

## 4. Get them ready for WooCommerce: one to three calls

1. Read each product with `DSers:get_pre_publish_product`. Check three things and list what needs fixing:
   - **Title**: supplier titles are long lists of keywords. Offer a short title a shopper would search for, without brand names the seller does not own.
   - **Price**: every variant has a price above its landed cost. Flag a missing price or one that loses money.
   - **Variants and stock**: the variants the seller wants are there and in stock.
2. Make the fixes the user agrees to: titles and descriptions with `DSers:update_pre_publish_product_content`, prices with `DSers:update_pre_publish_product_price`. Show the before and after first.
3. **Categories and tags**: offer to put the products into the store's categories and tags. Read the choices with `DSers:get_pre_publish_product_organization` once for all the products, and save only the changes the user picks with `DSers:update_pre_publish_product_organization`. Skip this if the user does not want it.

## 5. Publish to WooCommerce: two or three calls

1. Call `DSers:get_push_shipping_recommendation` once for all the products and the WooCommerce store. Where it offers methods, show them and let the user pick one or keep the default.
2. Read the store's publish defaults from `DSers:list_stores` and use them unless the user chose otherwise; a setting left out of the publish call does not follow the store. For a seller's first products, recommend publishing as drafts so they can check each product page in WooCommerce before buyers see it.
3. **Preview**: one table of product, store, draft or live, categories, shipping method, and price. Get the user's agreement.
4. Call `DSers:publish_products_to_stores` once for the agreed products. If DSers blocks it before starting, nothing was published: explain each reason and fix it. Otherwise follow the task with `DSers:get_job_status` until it ends and report each product: published, failed with the reason, or unknown. Never publish a product again because its status is unclear.
5. Products published as drafts stay as drafts in the WooCommerce products list until the seller publishes them; check one product page before that.

## 6. When orders come in: two to four calls

1. Call `DSers:list_orders` with status awaiting_order. The result also counts orders in every status; use those counts instead of asking per status. No orders is an answer: say so.
2. Call `DSers:diagnose_order_issue` for the orders, with their supplier platform and status. An order is ready only when the result says it can be placed. Explain each blocker in plain words, with its fix.
3. **Preview** the ready orders: order number, items, supplier, shipping method, supplier cost, and what the buyer paid. Flag any order whose cost is higher than its revenue. Say that placing creates real supplier orders and that paying the supplier is the next step.
4. After the user agrees, call `DSers:place_orders_to_suppliers` with the exact order IDs: up to 20 orders per call, one supplier platform per call.
5. Offer the supplier payment: after the user agrees, `DSers:create_order_payment_link` for the placed orders, and give the link. Opening it charges nothing; the seller pays on the checkout page. Never say an order is paid until DSers shows it.
6. Tracking: `DSers:list_packages` for parcels and their status, `DSers:get_package_details` for one parcel's events. Tracking numbers go back to the WooCommerce order.

## WooCommerce notes

- **Store requirement**: if a DSers tool says the account needs a Shopify or Wix store, pass on its message once and say which step it blocked.
- **Site**: the WordPress site has to be online for DSers to connect, publish, and read orders. If DSers says it cannot reach the store, say so and suggest the seller check the site and reconnect the store.
- **Shipping**: shipping zones and rates are set in WooCommerce settings. Set them for the countries the seller ships to, to match the supplier's delivery times, and state delivery times on the product page.
- **Payments**: payment methods are set up in WooCommerce; a new seller needs one before launching.
- **Currency**: the store's currency comes from `DSers:list_stores`; prices in DSers are in that currency.

## Guardrails

- Never publish a product, place an order, or create a payment link that the user has not seen in a preview and agreed to.
- Recommend products from the data DSers returned in this conversation. Never call a product a winner or promise sales.
- A supplier price does not include shipping; never present it as landed cost. Compare values in one currency.
- Recommend ordering a sample before advertising a product.
- Do not say a DSers feature is free or included in a plan; DSers's own messages say what the account can use.

## References

- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, tasks, stores and currencies.
- [references/comparing-suppliers.md](references/comparing-suppliers.md): what to compare between suppliers, warning signs, and margin.
- [references/rules.md](references/rules.md): product safety and shipping restrictions, VAT and duties, with official sources.
