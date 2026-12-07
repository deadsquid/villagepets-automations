# Shopify product sales report (Google Apps Script)

Builds a daily Google Sheet of product sales and on-hand inventory from Shopify
and saves it to a Google Drive folder. One tab per vendor, plus a combined
"Sales by SKU" tab.

- Sales come from ShopifyQL (`shopifyqlQuery`, Admin GraphQL API).
- On-hand inventory comes from the Admin GraphQL API (`productVariants`).
- Each day's report is saved as `<REPORT_NAME> - YYYY-MM-DD`; files older than 30 days go to the Drive trash.

## Setup

1. Create an app in the Shopify Dev Dashboard with the scopes `read_reports`,
   `read_products` and `read_inventory`, and install it on your store.
   `shopifyqlQuery` also needs Level 2 protected customer data access.
2. Create a new Apps Script project at script.google.com and paste in `Code.gs`.
3. Add these **Script Properties** (Project Settings). Never commit them.

   | Property | Value |
   |---|---|
   | `SHOPIFY_SHOP` | `your-store.myshopify.com` |
   | `SHOPIFY_CLIENT_ID` / `SHOPIFY_CLIENT_SECRET` | from the Dev Dashboard app (or use `SHOPIFY_TOKEN` for a legacy custom app) |
   | `DRIVE_FOLDER_ID` | the ID at the end of the Drive folder URL |
   | `VENDORS` | vendors to include, separated by `\|`. Add `=Distributor` to show a vendor's distributor: `Vendor One=Distributor A\|Vendor Two` |
   | `SKU_MERGES` | optional. Old SKU `>` new SKU pairs, separated by `\|`: `OLD-1>NEW-1\|OLD-2>NEW-2`. Add `=Title` to set the new row's title |
   | `REPORT_NAME` | optional, default `Product Sales - Last 90 Days` |
   | `TIMEZONE` | optional, default `America/Vancouver` |

4. Run `buildReport` once to test, then run `installDailyTrigger` once to schedule it.

Settings that are not specific to your store (window length, API version,
colours, font) are in the `CONFIG` block at the top of `Code.gs`.

## Distributors

If a vendor has a distributor set in `VENDORS`, the report shows it in a **Distributor**
column (right after Vendor) and uses it as a prefix on that vendor's tab name, for example
`Distributor A - Vendor One`. Tabs are sorted by their full name, so vendors sharing a
distributor sit together. Vendors without a distributor keep their plain name.

## Combining SKUs (packaging changes)

`SKU_MERGES` folds an old SKU into its replacement: the old SKU's weekly sales are added to the
new SKU's row, its on-hand is added to the new SKU's on-hand, and the old row is removed. All
the calculated columns (min, max, average, last 4 weeks, suggested mins, total) then work from
the combined numbers.

- The merge happens even if the new SKU has no sales yet, or is not in Shopify yet. In that case a row
  is created for the new SKU from the old SKU's sales and on-hand.
- The new row's title is the one you set (`OLD-1>NEW-1=Product title`), otherwise the title Shopify has
  for the new SKU, otherwise the old row's title (a note is written to the log when that happens).
- If neither SKU has sales in the window, nothing is shown for them.
