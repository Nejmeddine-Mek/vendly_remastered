# Vendly Remastered

Desktop point-of-sale (POS), inventory, and purchasing management application built with **JavaFX** (`module-info.java`, FXML + CSS), an integrated **Java** backend, and **SQLite** via repository interfaces and SQLite implementations. Evolved from an earlier C/CSV-based store prototype with a decoupled, layered architecture.

## Architecture

- **UI / Controllers (`controls/`, `resources/.../*.fxml`, `MainViewStyles.css`):** JavaFX view and modal controllers coordinated via `ControllerDispatcher`, `ControllerInitializer`, and `MessageBoxService`.
- **Domain Models (`models/entity/`, `models/dto/`):** Core entities (`Product`, `Batch`, `Stock`, `Category`, `Promotion`, `Client`, `Supplier`, `SaleHeader`, `SaleDetailItem`, `PurchaseHeader`, `PurchaseDetailItem`, `User`, `Role`) and dashboard/cart DTOs (`CartItem`, `ClientDashboardItem`, `ProductDashboardItem`, `RevenueDashboardItem`, `SupplierDashboardItem`).
- **Services (`service/`):** Transaction and operational workflows (`SalesServices`, `PurchasesServices`), plus `AuditLogsService` and `ErrorLogsService`.
- **Persistence (`repository/`, `repository/impl/`, `utils/DatabaseManager.java`):** Repository interfaces paired with SQLite implementations (`*SQLiteImpl` / `BarcodeSQLImpl`), including archive support (`IArchiveRepository` / `ArchiveSQLiteImpl`).
- **Caching (`cache/`, `cache/model/`):** In-memory caches for clients, products, and navigation pages (`ClientsCache`, `ProductsCache`, `PagesCache`).
- **Security & Session (`security/`):** Authentication and access control (`Config`, `PasswordHasher`, `PrivilegeState`, `UserSession`).
- **Localization (`resources/i18n/`):** Resource bundles for default/English (`messages.properties`), Arabic (`messages_ar.properties`), and French (`messages_fr.properties`).

## Features

### 1. Sales Window (`SalesViewController`, `NoBarCodeSelectionController`, `SaleDetailsModalController`)
- Integrated POS with search by name or barcode based on user preference.
- Separate pop-up window (`NoBarCodeSelection.fxml`) to browse and search uncoded products or view all products.
- Client-linked checkout with automatic debt calculation: unpaid balances are added to the client's debt, and overpayment reduces existing debt.
- Support for recording returned or lost items.
- **Save and Print** action (print output is not yet implemented).
- **Queue** action that opens a temporary instance to handle concurrent sales.
- Drill-down inspection of sale records via `SaleDetailsModalController`.

### 2. Products Window (`ProductsViewController`, `ProductModalController`, `ExpiryAlertModalController`)
- Lists all registered products with in-memory caching (`ProductsCache`) and multi-barcode support (`IBarcodeRepository`).
- View and edit products, including bundle/quantity promotions (`Promotion`: sell `N` units for a special price).
- Product fields: name, optional list of barcodes, cost price, retail price, stock quantity, low-stock alert threshold, category (`Category`), and optional promotion.
- Batch and stock tracking (`Batch`, `Stock`) with expiry alerts (`ExpiryAlertModalController`).
- Soft deletion only: products can be deactivated rather than physically removed.

### 3. Clients Window (`ClientsViewController`, `ClientDetailsModalController`, `ClearDebtsController`)
- Lists all registered clients (backed by `ClientsCache`).
- Inspect, edit, and settle client debts (`ClearDebtsController` / `ClearDebtsModal.fxml`).
- Client fields: name, optional company name (for restaurant or shop owners), initial debt, email, phone number, and address.
- Editable records with soft deletion only (deactivation instead of physical removal).

### 4. Suppliers Window (`SuppliersViewController`, `SupplierDetailsModalController`, `ClearSupplierDebtsController`)
- Lists and manages registered suppliers and supplier profiles (`SupplierDetailsModalController`).
- Tracks and settles supplier balances/debts (`ClearSupplierDebtsController` / `clearSupplierDebtsModal.fxml`).
- Soft deletion / archival support via the repository and archive layer (confirm exact UI rules in `SuppliersViewController`).

### 5. Sales History Window (`HistoryViewController`, `SaleDetailsModalView.fxml`)
- Displays historical sales records and opens detailed line-item breakdowns in `SaleDetailsModalView.fxml`.
- Pairs with `AuditLogsService` and `ErrorLogsService` for traceability (confirm filtering/export capabilities in `HistoryViewController`).

### 6. Purchases Window (`PurchaseEntryViewController`, `PurchaseHistoryViewController`, `PurchaseDetailsModal.fxml`)
- **Purchase Entry (`PurchaseEntryViewController`):** Records incoming stock orders via `PurchasesServices`, linking `PurchaseHeader` and `PurchaseDetailItem` entries to suppliers, batches, and stock levels.
- **Purchase History (`PurchaseHistoryViewController`):** Reviews past purchase orders and inspects line items in `PurchaseDetailsModal.fxml`.

### 7. Settings Window (`SettingsController`, `SettingsView.fxml`)
- Manages application configuration (`Config`), page priorities (`PagesPriorities`), and localization (`messages.properties`, `messages_fr.properties`, `messages_ar.properties`).
- Confirm exact exposed controls (database paths, backup/archive triggers, POS defaults) directly against `SettingsController.java`.

### 8. Users & Access Window (`LoginViewController`, `UsersViewController`, `UserDetailsModalController`)
- Handles sign-in and session state (`LoginViewController`, `UserSession`, `PasswordHasher`).
- Manages user accounts, roles (`Role` / `IRoleRepository`), and privilege states (`PrivilegeState`).
- Confirm account deactivation vs. deletion rules in `UsersViewController.java`.

### Additional Module: Dashboard (`DashboardController`, `DashboardView.fxml`)
- Aggregates KPIs and summary views using `ClientDashboardItem`, `ProductDashboardItem`, `RevenueDashboardItem`, and `SupplierDashboardItem` via `DashboardSQLiteImpl`.

## Project Layout

```text
src/main/
├── java/
│   ├── module-info.java
│   └── org/example/vendly_remastered/
│       ├── Launcher.java
│       ├── VendlyApplication.java
│       ├── cache/
│       ├── constants/
│       ├── controls/
│       ├── models/{dto,entity}/
│       ├── repository/impl/
│       ├── security/
│       ├── service/
│       └── utils/
└── resources/
    ├── i18n/
    ├── images/vendly_remastered_icon.png
    └── org/example/vendly_remastered/