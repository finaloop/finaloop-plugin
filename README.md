# Finaloop plugin

Finaloop is an accounting and inventory service for consumer brands that sell through ecommerce, retail and wholesale. Your books run in real time and are closed every month. Your inventory is tracked across every sales channel and warehouse, from Shopify, Amazon, Walmart and TikTok Shop to big-box retail and EDI orders. Everything is reconciled order by order, so the numbers are ones you can trust.

With the Finaloop connector, you can ask your AI assistant plain questions and get answers based on those reconciled books. Which SKUs and channels actually make money, online and in retail? Are your ads paying off once fees, refunds and costs are counted? How are your customers behaving over time? You’ll see profitability, ad performance, customer lifetime value and inventory side by side, with no exports or spreadsheets to stitch together.

The connector understands how DTC businesses work. It knows the difference between gross sales and what actually hits the bank, and between platform-reported ROAS and your true blended return, so you get the right answer the first time.

## Install

Claude Code:

```
/plugin marketplace add finaloop/finaloop-plugin
/plugin install finaloop-ai@finaloop-plugins
```

Codex:

```
codex plugin marketplace add finaloop/finaloop-plugin
codex plugin add finaloop-ai@finaloop-plugins
```

## Connect your Finaloop account

Installing the plugin does not connect your account. After installing, sign in with your Finaloop account:

- Claude Desktop or claude.ai: Customize > Plugins > Finaloop > Connectors > Connect
- Claude Code: run `/mcp` and sign in to Finaloop
- Codex: run `codex mcp login finaloop`
