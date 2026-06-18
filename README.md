# Brookstrut Sample App

This is a custom version of the Original Oracle APEX App which I have modified to:
- Implement as features from the APEX Advisor Scanner as possible
- Adjusted components with the upgrade feature
- Changed the theme to Iris
- Run the APEX Object dependencies for errors
- Add help and accessibility markers

Brookstrut Sample App is a simplified retail sales analysis application. Its goal is to demonstrate Oracle APEX capabilities by letting users maintain retail reference data, generate random sales transactions, and explore the resulting sales history through dashboards, reports, charts, calendars, search pages, and administrative views.

This application is designed to run on Oracle APEX with Universal Theme 42 and the Brookstrut Iris theme style. The export was generated with APEX application version 26.1.1 and APEXlang metadata version 26.1.0+3102, and it requires an Oracle Database schema that can create tables, procedures, triggers, and views for the supporting objects.

## What Does the App Do?

The app provides a retail sample data model for regions, stores, products, store inventory, sales history, event logging, and transaction generation. Supporting objects create and seed the OOW_DEMO tables, packages, sequence, indexes, and trigger needed by the application.

Users can generate sample sales activity in bulk or one transaction at a time, then review the generated transaction history. The transaction generation process records its own log data so administrators can inspect event history, generation throughput, table counts, and summarized transaction activity by minute or hour.

The application includes several ways to analyze sales: dashboard-style pages, charts, content rows, cards, classic reports, interactive reports, interactive grids, calendar views, faceted search, and smart search. These pages show sales by product, store, region, week, day, and recent activity.

Administration pages let users manage sample data, reset or load data, review configuration options, select the theme style, and inspect application activity such as top users and page views. Modal and detail pages support focused maintenance of stores, regions, products, transactions, and transaction line items.

The customized version also reflects modernization work from APEX Advisor findings, component upgrades, Iris theme styling, object dependency checks, and additional help and accessibility markers so the sample app is easier to maintain, inspect, and use.

## Page Map

- Page 1: Home
- Page 2: Sales History Content Row
- Page 3: Store
- Page 4: Administration
- Page 5: Sales
- Page 6: Stores Report  - Content Row
- Page 7: Store
- Page 8: Store Regions
- Page 9: Region
- Page 11: Products
- Page 12: Product
- Page 13: Sales History Classic
- Page 14: About
- Page 15: Region Stores
- Page 16: Top Users
- Page 17: Activity Calendar
- Page 18: Sales by Product
- Page 19: Reports
- Page 20: Sales by Store by Day
- Page 21: Event Log
- Page 22: Sales by Store by Week
- Page 23: Sales History Interactive Grid
- Page 24: Sales History Generation Log
- Page 25: Sales by Product and Store by Week
- Page 26: Remove Transaction History
- Page 27: Product Availability
- Page 28: Generate Transactions
- Page 29: Generate Transaction
- Page 30: Transaction
- Page 31: 100 Transactions Generated
- Page 32: Table Counts
- Page 33: Transaction Log
- Page 34: Transaction Summary by Minute
- Page 35: Transaction Summary by Hour
- Page 36: Transaction Detail
- Page 38: Sales History Content Row with Menu
- Page 39: Page Views
- Page 40: Reset Sample Data
- Page 41: Load Data
- Page 42: Sales History Calendar
- Page 43: Recent Sales
- Page 45: Sales History Smart Search w Menu Actions
- Page 46: Sales History Cards
- Page 50: Sales History Classic
- Page 51: Sales History Interactive Report
- Page 101: Login
- Page 10010: Theme Style Selection
- Page 10020: Configuration Options

## Supporting Objects

### Installed Objects

- OOW_DEMO_ITEMS
- OOW_DEMO_REGIONS
- OOW_DEMO_STORES
- OOW_DEMO_STORE_PRODUCTS
- OOW_DEMO_SALES_HISTORY
- OOW_DEMO_HIST_GEN_LOG
- OOW_DEMO_PREFERENCES
- OOW_DEMO_EVENT_LOG
- OOW_DEMO_SAMPLE_DATA
- OOW_DEMO_EVENT_PKG
- OOW_DEMO_SEQ

### Install Scripts

- scope.sql
- sequence.sql
- event-log.sql
- event-pkg.sql
- start.sql
- preferences.sql
- items.sql
- regions.sql
- stores.sql
- history.sql
- products.sql
- alter-statements.sql
- create-indexes.sql
- history-generation-process-table.sql
- oow-demo-sample-data-spec.sql
- oow-demo-sample-data-body.sql
- oow-demo-gen-data-pkg-spec.sql
- oow-demo-gen-data-pkg-body.sql
- load-sample-data.sql
- seed-sample-history-data.sql
- summary.sql
- oow-demo-timing-spec-.sql
- oow-demo-timing-body.sql
- add-sales-data-column-to-oow-demo-sales-history-table.sql
- create-biu-oow-demo-sales-hist-trigger.sql

### Upgrade Scripts

No separate upgrade script files are exported. The install manifest includes conditional scripts for upgrade-safe changes, including adding the SALES_DATA column to OOW_DEMO_SALES_HISTORY and creating the BIU_OOW_DEMO_SALES_HIST trigger only when those objects do not already exist.

### Deinstall

- deinstall-script.sql
