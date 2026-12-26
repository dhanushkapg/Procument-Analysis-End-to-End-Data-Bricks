# Procurement Document Pipeline in Databricks

An end-to-end pipeline that turns PDF invoices, purchase orders and receipts into structured tables, using Databricks SQL and its built-in AI functions.

## Pipeline

```
PDFs in a Databricks Volume
   -> read_files()           read the raw files
   -> ai_parse_document()    parse each PDF
   -> silver table           flatten the parsed JSON into text
   -> ai_classify()          label as invoice, receipt, purchase order or other
   -> ai_extract()           pull out the fields for each type
   -> gold tables            one per document type
```

## Gold tables

| Table | Main fields |
|---|---|
| `invoices_gold_table` | Vendor, invoice number, date, due date, currency, payment method, total |
| `receipt_gold` | Vendor, address, date, receipt number, total, payment method |
| `po_gold` | Buyer, vendor, PO number, PO date, ship date, currency, total |

## Files

- `Notebook.html`: the exported notebook with outputs. Download it and open it in a browser.
- `Procument Analysis End to End Project Using Databricks.pdf`: project write-up
- `invoice_*.pdf`, `purchase_order_*.pdf`, `receipt_*.pdf`: sample documents

## Running it

You need a Databricks workspace with Unity Catalog and AI functions enabled. Create the `invoiceread` catalog, an `invoices` schema and an `invoicestore` volume, upload the sample PDFs, then run the notebook's SQL in order.
