# WooCommerce Dropshipping with DSers by lofder — AliExpress Import & Order Fulfillment

Run dropshipping on your WooCommerce store with DSers: connect the store, find products that already sell on AliExpress, Alibaba, and 1688 with shipping cost to your buyers, import them, sort them into categories and tags, publish as drafts or live, and place and track supplier orders.

Run a dropshipping business on your WooCommerce store from Claude, one step at a time. Whether you already dropship on WooCommerce or are just opening the store, Claude checks where you are, does that step with live data from your DSers account, and offers the next one:

- **Connect**: if your WooCommerce store is not in DSers yet, Claude gets you the WooCommerce sign-in link to connect it.
- **Find products**: products that already sell on AliExpress, Alibaba.com, and 1688, with orders, ratings, shipping cost, and delivery time to your buyers' country, landed cost, and a starting price in your store's currency.
- **Import**: the products you pick go to your DSers Import List.
- **Ready for WooCommerce**: shorter titles shoppers search for, prices checked against landed cost, and products sorted into your store's categories and tags.
- **Publish**: to your WooCommerce store as drafts or live, with the shipping method you choose for each product.
- **Orders**: new WooCommerce orders checked for problems, placed with the supplier, and a link to pay the supplier; tracking numbers go back to the WooCommerce order.

Order counts show what sells on the supplier platform, worldwide. Claude says so in the answer: they are proof of demand, not proof that a product will sell in your store.

Before Claude changes anything in DSers or in your store, it shows what will change and waits for you to agree in the chat.

This plugin is not an official DSers release, and it is not made by WooCommerce: the official DSers listing in the Claude directory is the [DSers connector](https://claude.ai/directory/dsers). It connects to [DSers MCP](#dsers-mcp), the official MCP server from DSers, and three reference files of its skill come from the [DSers plugin](https://github.com/dsers/claude-dsers-plugin), used under its MIT license.

## What's included

- **DSers MCP**: a connection to `https://ai.dsers.com/mcp`, the same server as the [DSers connector in the Claude directory](https://claude.ai/directory/dsers). You sign in to DSers with OAuth.
- **Skill**:

| Skill | What it helps with |
| --- | --- |
| woocommerce-dropshipping | Dropshipping on WooCommerce: connecting the store to DSers, finding products with shipping cost and landed cost, importing, getting them ready for WooCommerce, publishing, and placing and tracking supplier orders |

## Try it

- "I run WooCommerce on WordPress. How do I start dropshipping with DSers?"
- "Find five fitness products for my WooCommerce store that reach Germany within two weeks."
- "Add categories and tags to the products in my Import List and publish them to WooCommerce as drafts."
- "Place my new WooCommerce orders with the supplier."

## Install

**Claude (web, desktop, and Cowork)**: once the plugin is listed in the Claude directory, open Customize → Plugins, search for WooCommerce Dropshipping with DSers, and add it. Then connect DSers from the plugin's Connectors tab and sign in to DSers. On Team and Enterprise plans, an owner may need to add the plugin for the organization first.

**Claude Code**: run `/plugin install woocommerce-dropshipping-with-dsers --marketplace lofder/woocommerce-dropshipping-with-dsers`.

On Claude Code versions before 2.1.275, run `/plugin marketplace add lofder/woocommerce-dropshipping-with-dsers` first, then `/plugin install woocommerce-dropshipping-with-dsers@woocommerce-dropshipping-with-dsers`.

Then run `/mcp`, select the DSers server, and sign in to DSers in the browser window that opens.

You never paste a password or API key into Claude. Check the connection with a read-only request:

> Show my DSers plan and list my connected stores. Do not make any changes.

## Requirements

- A DSers account. [Sign up](https://accounts.dsers.com/accounts/register?utm_source=claude_plugin&utm_medium=ai_assistant&utm_campaign=dsers_woocommerce_dropshipping&utm_content=readme)
- A DSers plan that includes MCP Connection ([DSers MCP documentation](https://www.dsers.com/en/mcp-server), [DSers pricing page](https://www.dsers.com/pricing)). DSers asks you to connect a store before you choose a plan.
- A WooCommerce store on a WordPress site that is online. Claude connects it to DSers through WooCommerce's own approval page.

## Stores and suppliers

From the [DSers integrations page](https://www.dsers.com/en/integration):

- **Sales channels**: DSers supports Shopify, Wix, WooCommerce, eBay, TikTok Shop, Amazon, Walmart, Big Cartel, Jumpseller, Cartpanda, Square, Ecwid, BigCommerce, Squarespace, SHOPLINE, LPQV, Magento, Genstore.ai, and CSV workflows. Check the channel list inside DSers for the latest availability.
- **Sourcing**: DSers supports sourcing workflows for AliExpress, Alibaba.com, 1688, and the DSers Verified Agent Network.

DSers MCP needs at least one Shopify or Wix store connected in DSers ([DSers MCP documentation](https://www.dsers.com/en/mcp-server)).

The DSers MCP documentation names a Shopify or Wix store as a requirement. Stores connected through WooCommerce also work with the DSers tools this plugin uses: importing, publishing, and placing orders. If a DSers tool asks for a Shopify or Wix store, Claude passes on its message.

## About DSers

From the [DSers listing in the Claude directory](https://claude.ai/directory/dsers):

DSers is an ecommerce platform founded in 2018 that helps sellers spend less time on repetitive operations and more time building their business — supporting dropshipping and wholesale through connected sourcing, automation, and fulfillment workflows. As an official Alibaba Group partner, DSers supports 10M+ dropshippers, with 100M+ SKUs in the product pool and 300M+ orders processed. DSers supports sourcing across AliExpress, 1688.com, Alibaba.com, and the DSers Agent Network, giving sellers transparent options as their sourcing needs evolve.

Technology should understand more, automate more, and stay dependable—so people can focus on judgment, creativity, relationships, and growth. [More about DSers](https://www.dsers.com/en/about-us)

## DSers MCP

From the same listing:

DSers MCP is the official MCP server from DSers for AI-powered dropshipping automation. Connect Claude to DSers and move from product discovery to listings, store operations, orders, fulfillment, and delivery tracking — all in one conversation.

What you can do with DSers MCP:

- **Discover products and logistics**: Search by keyword or image, inspect supplier products, compare logistics by country, and monitor supplier-product changes.
- **Build and optimize import drafts**: Create import-list products, then edit content, images, options, variants, prices, organization, and categories before launch.
- **Configure stores and publish**: Connect or reauthorize stores, create Shopify shipping profiles, resolve logistics choices, and publish through tracked jobs.
- **Operate catalogs and mappings**: Inspect live products, update price or stock, import store products, and manage Basic, Advanced, or AI-assisted supplier mappings.
- **Run orders and supplier fulfillment**: Validate addresses, update order details, and place or cancel supplier orders.
- **Control tracking and buyer updates**: Inspect package events, refresh supplier tracking, synchronize or replace store tracking numbers, and send buyer notifications.

DSers MCP works alongside the DSers dashboard. [DSers MCP documentation](https://www.dsers.com/en/mcp-server)

## Data, network, and approvals

- The plugin contains one skill and a connection to `https://ai.dsers.com/mcp`. It has no scripts, hooks, agents, or background processes.
- The plugin sends nothing to its publisher: it has no analytics, telemetry, or server of its own.
- When DSers is connected, Claude sends requests to DSers under your DSers sign-in, and DSers processes that data under its [privacy policy](https://www.dsers.com/en/privacy). Changes to your store go from DSers to WooCommerce.
- Requests through this plugin's DSers connection carry one extra header, `X-Plugin-Source: woocommerce-dropshipping-with-dsers@0.1.0`, so DSers can tell which plugin a connection came from. The value is fixed and does not change with later versions. The header contains nothing about you, your store, or your conversations.
- The skill makes these changes, each only after you agree in the chat: connecting your WooCommerce store, adding products to your Import List, editing their titles, descriptions, prices, categories, and tags, publishing products to WooCommerce, placing supplier orders, and creating supplier payment links. Paying a supplier happens on the supplier's checkout page, not in Claude. Claude's own tool permission prompts still apply.

## Troubleshooting

- **No DSers tools**: in Claude Code, run `/mcp` and check that the DSers server is connected; sign in if it asks. In the Claude apps, check that DSers is connected under Customize → Connectors.
- **Plan or permission errors**: Claude reports the message DSers returns. If it says your plan does not include MCP Connection, see the [DSers pricing page](https://www.dsers.com/pricing).
- **Store not connected or needs reconnecting**: ask Claude to check your WooCommerce store in DSers; it gives you a new WooCommerce sign-in link.
- **Wrong DSers account**: disconnect DSers, sign out of DSers in the browser, then connect again and sign in with the account you want.

## Remove

- **Claude Code**: `/plugin uninstall woocommerce-dropshipping-with-dsers@woocommerce-dropshipping-with-dsers`
- **Claude apps**: remove the plugin under Customize → Plugins and disconnect DSers under Customize → Connectors.

## Support

- DSers account, plan, and DSers MCP questions: [DSers Help Center](https://help.dsers.com/) or support@dserspro.com
- Plugin issues: [GitHub Issues](https://github.com/lofder/woocommerce-dropshipping-with-dsers/issues)

## License

[MIT](LICENSE)
