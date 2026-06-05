# Snipe-IT — Comprehensive Coverage Audit & ISO/IEC/IEEE 29119 Unit Test Plan

> **Role:** Senior QA Engineer & Software Architect  
> **Project:** Snipe-IT (IT Asset Management)  
> **Coverage Goal:** >85% Backend Coverage  
> **Document Date:** June 5, 2026  

---

## 1. Complete Repository / Test Inventory

This section provides a full inventory of Snipe-IT's backend code elements and the mapping of the existing test suite (comprising **364 test files**: **296 Feature tests** and **43 Unit tests** plus support files).

### 1.1 Codebase Structure & Component Counts
* **Models (Eloquent):** **41 models** (found in `app/Models/` and sub-directories like `Models/Labels`, `Models/Builders`, `Models/Recipients`).
* **Controllers:** **91 controllers** (61 Web controllers in `app/Http/Controllers/` + 30 API controllers in `app/Http/Controllers/Api/`).
* **Blade Views:** **393 templates** in 35 sub-directories.
* **Migrations:** **444 files** (in `database/migrations/`).
* **Database Seeders & Factories:** **20 seeders** and **29 factories**.
* **Form Requests:** **30 custom requests** + 1 trait (handling validation).
* **Policies:** **22 policy files** (authorizing access based on user groups).
* **Transformers:** **33 classes** (used in `app/Http/Transformers/` to format API outputs).
* **Notifications & Mailables:** **25 notifications** (checkout/checkin events, alerts, audits) + **16 mail classes**.
* **Observers:** **10 active observers** (intercepting model lifecycle events).
* **Events & Listeners:** **6 events** + **5 listeners** (orchestrating the checkout/checkin side effects).
* **Console Commands:** **49 artisan commands** (data cleaning, LDAP syncing, alert mailing).
* **Middleware:** **20 HTTP middleware classes** (handling security headers, locale, 2FA, permissions).
* **Helpers:** **3 helper classes** (`Helper.php`, `IconHelper.php`, `StorageHelper.php`).
* **Services:** **3 service classes** (`PredefinedKitCheckoutService`, `Saml`, `SnipeTranslator`).
* **Actions:** **8 action classes** (performing atomic mutations, such as normalising permissions payload).
* **Validation Rules:** **15 custom rules** (primarily validating crypt fields, database integrity).

### 1.2 Test Suite Inventory
The existing tests are split into two major test suites managed by PHPUnit:
* **Feature Tests (`tests/Feature/`):** 296 files. These boot the Laravel application, execute database migrations, dispatch requests, and run integration scripts.
* **Unit Tests (`tests/Unit/`):** 43 files. These focus on testing methods in isolation, mock dependencies where appropriate, and run fast.

---

## 2. Coverage Status by Module

The following table summarizes the coverage status of the various system modules, indicating whether they have unit tests, feature tests, or are completely uncovered.

| Module / Component | Criticality | Feature Tests Count | Unit Tests Available? | Coverage Type & Level | Audit Details |
|:---|:---:|:---:|:---:|:---:|:---|
| **Assets (Hardware)** | **Tier 1** | 29 files | ✅ `AssetTest.php` (17KB) | **Unit + Feature** (🟢 Good) | Full CRUD, checkout/checkin logic, custom scope tests, and presenters covered. |
| **Users** | **Tier 1** | 23 files | ✅ `UserTest.php` (9KB) | **Unit + Feature** (🟢 Good) | Permissions payload, company scoping, manager relationships covered. |
| **Licenses & Seats** | **Tier 1** | 12 files | ✅ `LicenseTest.php` | **Unit + Feature** (🟢 Good) | Seat allocation math, inactive/expired detection covered in unit tests. |
| **Accessories** | **Tier 1** | 15 files | ✅ `AccessoryTest.php` | **Unit + Feature** (🟡 Moderate) | Checkout availability and presenter covered; logic gaps remain. |
| **Components** | **Tier 1** | 10 files | ✅ `ComponentTest.php` | **Unit + Feature** (🟡 Moderate) | Checkout counts, remaining quantities covered. |
| **Consumables** | **Tier 1** | 12 files | ✅ `ConsumableTest.php` | **Unit + Feature** (🔴 Low Unit) | Consumable model has only a minimal unit test (1.1KB). |
| **Asset Models** | **Tier 2** | 9 files | ✅ `AssetModelTest.php` | **Unit + Feature** (🔴 Low Unit) | Unit test is minimal (3KB) and only covers image defaults. |
| **Categories** | **Tier 2** | 10 files | ✅ `CategoryTest.php` | **Unit + Feature** (🔴 Low Unit) | Unit test is minimal (1.6KB) and covers basic counts. |
| **Locations** | **Tier 2** | 12 files | ✅ `LocationTest.php` | **Unit + Feature** (🔴 Low Unit) | Unit test is minimal (819B) and covers only factory instantiation. |
| **Status Labels** | **Tier 2** | 5 files | ✅ `StatuslabelTest.php` | **Unit + Feature** (🔴 Low Unit) | Unit test is minimal (1.2KB) and only tests basic instantiations. |
| **Depreciations** | **Tier 3** | 6 files | ✅ `DepreciationTest.php` | **Unit + Feature** (🟡 Moderate) | Basic depreciation calculations tested. |
| **Maintenances** | **Tier 3** | 15 files | ✅ `MaintenanceTest.php` | **Unit + Feature** (🟢 Good) | Custom query builders and maintenance logs covered. |
| **Companies** | **Tier 2** | 8 files | ✅ `CompanyScopingTest.php` | **Unit + Feature** (🟢 Good) | Multi-company (FMCS) query boundaries are well covered. |
| **Manufacturers** | **Tier 2** | 9 files | ❌ **None** | **Feature Only** (🔴 Low/No Unit) | No unit tests exist for Manufacturer model or scopes. |
| **Suppliers** | **Tier 2** | 6 files | ❌ **None** | **Feature Only** (🔴 Low/No Unit) | No unit tests exist for Supplier model logic. |
| **Departments** | **Tier 2** | 8 files | ❌ **None** | **Feature Only** (🔴 Low/No Unit) | No unit tests exist for Department model logic. |
| **Groups (Roles)** | **Tier 2** | 7 files | ❌ **None** | **Feature Only** (🔴 Low/No Unit) | Permission serialization and roles have no unit tests. |
| **Predefined Kits** | **Tier 3** | 5 files | ❌ **None** | **Feature Only** (🔴 Low/No Unit) | No unit tests for PredefinedKit model or checkout service. |
| **Custom Fields** | **Tier 2** | 2 files | ✅ `CustomFieldTest.php` | **Unit + Feature** (🟡 Moderate) | Custom field encryption and validations unit tested. |
| **Checkout Acceptances**| **Tier 1** | 3 files | ❌ **None** | **Feature Only** (🔴 Low/No Unit) | No unit tests for the acceptance/declination lifecycle. |
| **Checkout Requests** | **Tier 2** | 2 files | ✅ `CheckoutRequestTest.php` | **Unit + Feature** (🟡 Moderate) | Basic checkout request lifecycle covered. |
| **Action Logs** | **Tier 3** | 3 files | ❌ **None** | **Feature Only** (🔴 Low/No Unit) | No unit tests for Actionlog model scopes or serialization. |
| **Helper Classes** | **Tier 1** | ❌ None | ✅ `HelperTest.php` | **Partial Unit** (🔴 Low Coverage) | `Helper.php` is 61KB but `HelperTest` is small and only tests 3 methods. |
| **Searchable Trait** | **Tier 2** | ❌ None | ❌ **None** | **Uncovered** (🔴 No Tests) | Critical trait powering search query generation across all models. |
| **Loggable Trait** | **Tier 2** | ❌ None | ❌ **None** | **Uncovered** (🔴 No Tests) | Trait intercepts Eloquent events to write audit trails. |
| **CheckoutableListener**| **Tier 1** | 13 files | ❌ **None** | **Feature Only** (🔴 Low/No Unit) | 23KB class dispatching notifications for checkin/checkout has zero unit tests. |
| **SAML Service** | **Tier 4** | ❌ None | ❌ **None** | **Uncovered** (🔴 No Tests) | SAML integration has no tests at all. |
| **SCIM Integration** | **Tier 4** | ❌ None | ❌ **None** | **Uncovered** (🔴 No Tests) | SCIM provisioning has no tests. |
| **Importers** | **Tier 2** | 15 files | ✅ `AssetImportTest.php` | **Unit + Feature** (🔴 Low Unit) | 13 importer classes but only one asset importer test exists. |
| **Middleware** | **Tier 4** | 1 file | ❌ **None** | **Feature Only** (🔴 Low/No Unit) | SecurityHeaders, 2FA, locale, and permissions middleware have no unit tests. |
| **Validation Rules** | **Tier 3** | 2 files | ❌ **None** | **Feature Only** (🔴 Low/No Unit) | 15 custom rules are not unit-tested directly. |

---

## 3. Critical Gaps and Technical Debt

This audit identifies that although the project has a mature suite of **Feature tests** (which test end-to-end HTTP endpoints, hitting the DB and rendering HTML), it suffers from **significant Unit testing gaps** that threaten code maintainability, execution speed, and block reaching the **>85% coverage target**.

### 3.1 Critical Coverage Gaps
1. **The Global Helper (`Helper.php` - 61KB):**
   * **Debt:** Contains 1,860 lines of static procedures (parsing, formatting, colour allocation, CJK/RTL checks, select-box mappings).
   * **Gap:** Only 3 methods out of 30+ are unit-tested. This helper is executed in almost every request, view, and CLI command.
2. **The Event Listener (`CheckoutableListener.php` - 23KB):**
   * **Debt:** Orchestrates the mailing and notification dispatch for every single item checkin/checkout.
   * **Gap:** Completely lacks unit tests. Changes to notifications can lead to silent failures.
3. **Cross-Cutting Traits (`Searchable.php` - 51KB & `Loggable.php` - 18KB):**
   * **Debt:** Embedded in all major Eloquent models. `Searchable` builds complex, nested SQL query structures. `Loggable` hooks into Eloquent events.
   * **Gap:** No dedicated unit tests exist for either trait.
4. **Custom Validation Rules (15 rules):**
   * **Debt:** Validates settings, LDAP configs, encrypted field parameters, locales, and unique constraints.
   * **Gap:** Not tested in isolation, making refactoring validation boundaries high-risk.

### 3.2 Technical Debt Inhibiting Coverage Goals
* **Tight Coupling to Database (Eloquent):** Many models mix pure domain logic (e.g., date calculations, remaining quantities) with database queries. This makes unit testing slow because it forces database bootups.
* **Lack of Isolation in Feature Tests:** The test suite depends heavily on `RefreshDatabase`. Rerunning all 296 feature tests is time-consuming, hindering developer velocity in CI/CD pipeline runs. Reaching 85% coverage solely through Feature tests is computationally expensive.
* **Monolithic Controllers:** `ReportsController.php` (61KB) and `AssetsController.php` (67KB) contain nested query construction and formatting. Moving logic into repository, service, or query builder patterns would make unit testing significantly easier.

---

## 4. Prioritized List of Modules to Extend Coverage

To reach the **>85% coverage target** efficiently, we must prioritize extending unit tests for the most complex, business-critical, and weakly-covered files.

```mermaid
graph TD
    A[Reaching >85% Coverage] --> B[Tier 1: High Priority - Core Infrastructure]
    A --> C[Tier 2: Medium Priority - Business Entities]
    A --> D[Tier 3: Low Priority - Integrations/UI]
    
    B --> B1["Helper.php Utilities (61KB)"]
    B --> B2["CheckoutableListener (23KB)"]
    B --> B3["Searchable (51KB) & Loggable (18KB) Traits"]
    
    C --> C1["Consumables, AssetModels, Categories (Minimal Unit)"]
    C --> C2["Manufacturers, Suppliers, Departments (No Unit)"]
    C --> C3["Custom Validation Rules (15 classes)"]
    
    D --> D1["PredefinedKitCheckoutService (7.8KB)"]
    D --> D2["SecurityHeaders & 2FA Middleware"]
    D --> D3["Transformers & Presenters"]
```

### 4.1 Tier 1: High Priority (Core Infrastructure & High Impact)
* **Helper.php (Utility):** Massive file, used everywhere. Increasing coverage here directly lifts the coverage percentage of common paths.
* **CheckoutableListener.php (Listener):** Core side-effect driver. Ensures checkout mails and notifications function.
* **Searchable & Loggable Traits:** Underlying traits that are compiled into every model. Writing unit tests for their core helper methods will secure system-wide query-building.

### 4.2 Tier 2: Medium Priority (Core Business Entities with Minimal Unit Tests)
* **Uncovered Models (Manufacturers, Suppliers, Departments, Groups):** Add basic model tests to ensure validation rules, attributes, fillables, and relationships are locked.
* **Weakly Covered Models (Consumables, AssetModels, Categories, Locations, Status Labels):** Expand their minimal unit tests to cover calculation scopes, boolean flags (e.g., `isDeletable()`), and presenters.
* **Custom Validation Rules:** Write a dedicated unit test suite for custom validation classes, testing them against various inputs (positive and negative cases).

### 4.3 Tier 3: Low Priority (Integrations & Supporting Services)
* **PredefinedKitCheckoutService:** Unit test the batch transaction logic when checking out predefined bundles of assets.
* **Middleware (SecurityHeaders, CheckForTwoFactor):** Validate headers, redirects, and session state guards in isolation.
* **Transformers & Presenters:** Expand coverage to ensure serialized JSON representations remain backward compatible.

---

## 5. Proposal of Additional Unit Tests Required

To achieve the 85% target, the following new unit test suites must be created or expanded.

### 5.1 `tests/Unit/Helpers/HelperDetailedTest.php` (New)
* **UT-HELP-001: Currency Formatting:** Test `formatCurrencyOutput` under US, EU, and invalid settings.
* **UT-HELP-002: RTL & CJK Detection:** Test `hasRtl`, `isChinese`, `isJapanese`, and `isKorean` against sample unicode strings.
* **UT-HELP-003: Color Calculations:** Test `adjustBrightness` with various hex values and adjustment percentages.
* **UT-HELP-004: Random String Generation:** Test `generateRandomString` for length, randomness, and character set constraints.
* **UT-HELP-005: Dropdown Mappings:** Test `statusLabelList`, `categoryTypeList`, and `predefined_formats` output structures.

### 5.2 `tests/Unit/Listeners/CheckoutableListenerTest.php` (New)
* **UT-LIST-001: Asset Checkout Notification:** Verify notification dispatching when an asset is checked out to a user.
* **UT-LIST-002: Asset Checkin Notification:** Verify notification dispatching when an asset is checked in.
* **UT-LIST-003: Muted Notifications:** Ensure no notifications are sent if the user has opted out or settings disable email notifications.

### 5.3 `tests/Unit/Traits/SearchableTraitTest.php` (New)
* **UT-TR-001: Search Scope Builder:** Create a mock model using `Searchable` and test `scopeSearch` with simple strings, multiple tokens, and wildcards.
* **UT-TR-002: Custom Field Search:** Test query building logic when search terms involve custom field structures.

### 5.4 `tests/Unit/Traits/LoggableTraitTest.php` (New)
* **UT-TR-003: Eloquent Interception:** Test that `creating`, `updating`, and `deleting` hooks register events into the `Actionlog` queue.

### 5.5 `tests/Unit/Models/MissingModelsTest.php` (New)
* **UT-MOD-001: Manufacturer Logic:** Test relationship scopes and deleted constraints.
* **UT-MOD-002: Supplier Logic:** Test `isDeletable` constraints (e.g., cannot delete when associated with active assets).
* **UT-MOD-003: Department Logic:** Test organization hierarchal query scopes.

---

## 6. ISO/IEC/IEEE 29119 Unit Test Plan Structure

The following structure outlines the formal Unit Test Plan, complying with the **ISO/IEC/IEEE 29119-3:2013** standard.

### 6.1 Introduction
* **Document Purpose:** Establishes the formal approach, resources, tools, and schedule for the Unit Testing Phase of Snipe-IT.
* **Project Context:** Mature open-source IT asset management system. Reaching >85% backend coverage is required for validation.
* **Scope:** Covers unit-level validation of Snipe-IT models, helper functions, listeners, custom validation rules, and cross-cutting traits.

### 6.2 Test Items (System Components)
* **Unit Level Components:**
  * `App\Helpers\Helper`
  * `App\Listeners\CheckoutableListener`
  * `App\Models\Traits\Searchable` and `Loggable`
  * Eloquent Models: `Accessory`, `Consumable`, `Manufacturer`, `Supplier`, `Department`, `Category`, `Location`, `Statuslabel`.
  * Custom Validation Rules under `App\Rules\`.

### 6.3 Tested Features
* Pure calculations (e.g. remaining item quantities, depreciation, currency formatting).
* Model-level validation boundaries and property fillability.
* Scoped query builders (multi-company support, keyword search matching).
* Lifecycle listeners (notification dispatches upon database hooks).

### 6.4 Features Not to be Tested (Out of Scope for Unit Phase)
* HTTP request-response routing (covered by Feature/Integration tests).
* Frontend layout, JavaScript interactivity, and blade templates.
* External services (LDAP servers, SMTP relays, SAML Identity Providers) - these are mocked or stubbed.

### 6.5 Test Design Techniques
* **Black-Box Testing:** Boundary Value Analysis (BVA) and Equivalence Partitioning (EP) for helpers and validators.
* **White-Box Testing:** Statement Coverage and Branch Coverage tracking using PHPUnit's Xdebug/PCOV code coverage drivers.
* **State-Transition Testing:** Tracking entity lifecycles (e.g., checkoutable statuses).

### 6.6 Pass/Fail Criteria
* **Unit Tests Execution:** 100% of the unit test cases must pass.
* **Code Coverage:** The target is >85% path and line coverage across the backend unit files.
* **No Regressions:** Execution of the existing 364 tests must remain green.

### 6.7 Test Deliverables
* **Test Code:** PHPUnit test scripts saved under `tests/Unit/`.
* **Coverage Reports:** HTML and Clover reports generated via `--coverage-html`.
* **Defect Logs:** Issues identified during testing logged in Github Issues / project trackers.
* **Walkthrough Report:** Final test execution report.

### 6.8 Environmental Needs
* **Runtime:** PHP 8.2+ with `pcov` or `xdebug` extension installed.
* **Framework:** Laravel 12 workspace.
* **Database:** SQLite in-memory configuration (`sqlite_testing` connection).

### 6.9 Responsibilities
* **Senior QA Engineer (Architect):** Defines test strategy, reviews test cases, inspects coverage reports, and designs templates.
* **QA Developers / Team Members:** Implement the PHPUnit test classes, write factories/stubs, run execution commands, and fix regressions.

### 6.10 Schedule & Milestone Tracking
* **Milestone 1 (Audit & Approval):** Current stage.
* **Milestone 2 (Infrastructure Setup):** Implement mocks, base test utilities, and custom rule tests (Est: 3 days).
* **Milestone 3 (Helper & Trait Unit Tests):** Write `HelperDetailedTest` and Trait tests (Est: 5 days).
* **Milestone 4 (Model & Listener Tests):** Add missing model tests and listener scenarios (Est: 5 days).
* **Milestone 5 (Verification & Integration):** Run coverage tools, review metrics, and finalize documentation (Est: 2 days).

### 6.11 Risks and Contingencies
* **Risk: Database dependencies slow down unit tests.**
  * *Contingency:* Utilize mock Eloquent models and model-less stubs where possible to avoid booting database transactions.
* **Risk: Environment lacking PHP coverage drivers (Xdebug/PCOV).**
  * *Contingency:* Use Docker containers or CI/CD pipelines to run test execution and collect coverage reports automatically.
