# SolarEdge – Solar EPC Business Dashboard v1.0

A lightweight, browser-based business dashboard for an Indian rooftop / C&I Solar EPC company. Built with HTML5, CSS3, vanilla JavaScript, Chart.js and LocalStorage. No build step or server is required for normal local use.

## Run locally
1. Keep `index.html`, `style.css`, `app.js` and `sample-data.js` in the same folder.
2. Open `index.html` in a modern version of Chrome, Edge or Firefox.
3. An internet connection is required for the Chart.js CDN and Google Fonts. The application shell and data entry still load without the font service; charts require Chart.js to be reachable.
4. Use the left navigation to move between modules. Use the global filters for month, customer segment and project status.

## Modules
- Executive Overview: 12 KPI cards, revenue trend, project status and segment charts.
- Sales & Leads: lead register, funnel stages, salesperson view, search, CRUD.
- Projects: project register, capacity, dates, status, progress, budget and actual cost.
- Finance: invoice / revenue, collection and expense transactions; cost mix and project contribution view.
- Inventory: stock ledger with calculated closing quantity and low-stock status.
- Management Reports: portfolio, segment, receivables and inventory summary.

## Data and financial definitions
- Order booking value is shown separately from recognised revenue. Order booking value is the sum of project `orderValue` fields. Won leads remain a separate sales-pipeline measure; this avoids adding a won lead and its converted project as two separate bookings.
- Recognised revenue is the sum of `Invoice` (or `Revenue`) transactions. Customer collections are `Collection` transactions. Advances should be recorded as a collection / receipt once and must not be counted again as revenue.
- Outstanding receivables = invoice/revenue transactions less collection transactions, floored at zero in the KPI. For production, allocate receipts to invoice IDs and calculate invoice-level ageing; this demo uses a portfolio-level balance.
- Direct project costs are `Expense` transactions. Gross profit = recognised revenue less recorded direct costs. Margin = gross profit / recognised revenue.
- Lead conversion = won leads / total leads. Project completion rate = completed projects / total projects.
- Inventory closing = opening + purchases - issued.

## CSV import/export
Open the target module before selecting **Import CSV**. Import appends rows; it does not replace existing data. Required headers:
- Leads: `name,status` (other supported fields include `company,phone,city,type,source,owner,value,date,id`).
- Projects: `name,status` (other supported fields include `customer,city,capacity,startDate,plannedDate,actualDate,progress,budget,actualCost,orderValue,id`).
- Finance: `date,projectId,type,amount` (also `customer,category,notes,id`). `type` should be `Invoice`, `Collection` or `Expense`.
- Inventory: `name,opening,purchases,issued` (also `category,unit,minStock,id`).

Export downloads the current module's complete collection as CSV. **Download backup** creates a JSON snapshot of all collections; **Restore backup** restores a snapshot. Data is stored in the current browser profile's LocalStorage and is not synchronised between devices.

## Demo dataset
The initial dataset contains 30 leads, 20 customers, 15 projects, 36 financial transactions across 12 months and 15 inventory SKUs. All records are simulated and intended for demonstration only. The demo transaction series contains invoice, collection and expense entries for each month.

## QA / verification report
Development verification performed:
- JavaScript syntax check (`node --check app.js` and `node --check sample-data.js`).
- Data-volume assertions for the seeded dataset (30 leads, 20 customers, 15 projects, 36 transactions, 15 inventory items).
- Calculation spot checks for revenue, collections, expenses, receivables, gross profit, margin, lead conversion and inventory closing.
- CSV parser/export logic reviewed for quoted values, commas and escaped quotes; backup JSON round-trip structure validated.
- Responsive layouts defined for desktop, tablet and mobile breakpoints (1100px, 800px and 480px).

Limitations / production hardening recommended:
1. This is a single-user local demo, not a multi-user ERP. LocalStorage has no authentication, access control, audit trail or server backup.
2. Chart.js is loaded from a CDN; download/vendor it locally for fully offline use.
3. Receipt-to-invoice allocation, advance adjustment, GST/TDS, credit notes, retention, payment ageing and project-level cost allocation need formal accounting rules before operational finance use.
4. Sales target values and lost-opportunity reasons need dedicated fields / configuration for meaningful target attainment and loss analysis.
5. Customer master is seeded for demo context; customer CRUD and project/customer foreign-key selectors can be added in the next iteration.
6. CSV import is intentionally append-only and basic. Validate imported data externally and take a backup first.

## Recommended next release
Add a proper customer master, invoice-level receipt allocation, purchase / issue vouchers, GST-aware accounting, role-based access, audit history, automated backups and a hosted database/API.
