# Yield Ledger — Production Cost & Yield Loss Prototype

Static, responsive Thai-language manufacturing dashboard prototype.

## Run locally
Open `index.html` in a modern browser, or serve this directory with any static web server.

## Prototype interactions
- Record production output, scrap, reason, shift, and actual cost.
- Calculate yield and cost per good unit in the form.
- Add the entry to the recent production orders table.
- Export the visible table to CSV.

All displayed records are sample data. No database, authentication, or ERP integration is included.

## Reference workflow
The planned-versus-actual manufacturing cost view and scrap tracking flow are informed by Odoo Manufacturing documentation:
- https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/basic_setup/mo_costs.html
- https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html
