# SnackFlow Design Note

## Data model
- `users`: login identity and role.
- `customers`: retailer/distributor, state and GSTIN.
- `products`: finished SKU, pack size, selling price and GST rate.
- `materials`: raw/packaging material, unit, rate and valuation totals.
- `bom`: standard material quantities per production batch.
- `purchases`: supplier receipt and purchase rate.
- `production_runs` + `production_inputs`: expected/actual output, actual issues, wastage and cost.
- `orders` + `order_items`: field order and line items.
- `invoices`: invoice number, taxable value, CGST/SGST/IGST and gross total.
- `payments`: receipts allocated to invoices.
- `stock_ledger`: append-only movement records, linked to source type and source ID.
- `audit_log`: user, action, entity and timestamp.

## Stock computation
A stock balance is not overwritten by forms. It is derived as:

`SUM(in movements) - SUM(out movements)`

Opening stock, purchases, production issues, production output and dispatch each create ledger rows. Every ledger row records an item type, item ID, unit, movement direction, source type and source ID.

Production posts all actual input quantities as `out` movements and actual good packets as an `in` movement. Dispatch posts finished packets as `out`. A transaction wraps the production or dispatch posting to avoid partial updates.

## BOM and variance
For a batch, the seeded Murukku BOM expects 40 kg flour, 10 L oil, 1.2 kg spice mix, 200 pouches and 10 cartons for 200 packets. The production screen records actual issues. Variance percentage is:

`(actual - planned) / planned × 100`

Yield variance is:

`(actual good packets - expected packets) / expected packets × 100`

The benchmark run has −6% yield variance and +5% oil consumption variance. Both exceed the 3% tolerance.

## Costing
The prototype uses purchase/master rates for each recorded input and adds labour and utilities entered against the run. The run's approximate cost per good packet is:

`(material cost + labour + gas/power) / actual good output`

For the benchmark, material cost is ₹4,130, overhead is ₹1,800, total run cost is ₹5,930, and cost per good packet is approximately ₹31.54. The benchmark flour issue uses ₹45/kg, the latest purchase rate. A full production release should make the selected valuation method (FIFO, weighted average, or latest purchase) configurable and consistently apply it to each issue.

## Tax calculation
The prototype uses 5% GST from the benchmark. If the customer state is Tamil Nadu, the invoice splits tax into 2.5% CGST and 2.5% SGST. For another state, it applies 5% IGST. Monetary values are stored as integer paise to avoid binary floating-point money drift.

## Assumptions and limitations
The exercise's 200-packet BOM is treated as one production batch. The benchmark explicitly says 188 good packets and 6 damaged pouches; therefore 194 pouches are issued. Nine cartons are recorded as actual packaging consumption. Invoice PDF is a demo artifact and must be reviewed by an accountant before real use.
