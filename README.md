# Shopify by Porter Metrics

Know what moved your store's sales and act on it. Claude reads orders, products and customers, and updates the catalog when you approve.

## What you can ask

- "What changed in my store's sales this month?"
- "Which products drive most of my revenue?"
- "Which best sellers are about to run out of stock?"
- "Create a 15 % discount for the summer collection."
- "Compare new and returning customers."
- "Connect my Shopify store."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `top-products`, `low-stock` and `new-product`.
- **Skills:** shopify reporting, shopify audit and shopify store management, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `landing-page-hero-section-writer`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official Shopify Admin API with the access you grant when you sign in. Through it, Claude can:

- **Read** orders, customers, products, collections, discounts, stock and sales.
- **Create** products, variants, collections, discounts and pages.
- **Change** prices, stock, descriptions, status and pages, including publishing products to your store. When you ask for it, also edit customer records and close or cancel orders.
- **Delete** variants. Products are archived, never deleted. Deleting cannot be undone.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-shopify --marketplace portermetrics/claude-porter-shopify-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the Shopify store you want to use.

Support: support@portermetrics.com
