# Snipe-IT — Complete Repository Inventory & Architectural Map

> **Project:** Snipe-IT (Open Source IT Asset Management)  
> **Stack:** PHP 8.2+ / Laravel 12 / AdminLTE 2 / Bootstrap 3 / Laravel Mix  
> **Generated:** 2026-06-05 by Senior QA Audit

---

## 1. General System Overview

| Metric | Count |
|--------|-------|
| Models (Eloquent) | **41** files + 4 subdirectories |
| Controllers (Web + API) | **91** files across 10 subdirectories |
| Blade Views | **393** templates in 35 directories |
| Database Migrations | **444** migration files |
| Database Factories | **29** factories |
| Database Seeders | **20** seeders |
| Policies | **22** policy files |
| Requests (Form Requests) | **30** + 1 trait |
| Transformers (API) | **33** transformer files |
| Notifications | **25** notification classes |
| Mail Classes | **16** mailable classes |
| Observers | **10** observer classes |
| Listeners | **5** listener classes |
| Events | **6** event classes |
| Middleware | **20** middleware classes |
| Presenters | **30** presenter classes |
| Console Commands | **49** artisan commands |
| Importers | **13** importer classes |
| Livewire Components | **8** components |
| Service Providers | **12** providers |
| Helpers | **3** helper classes |
| Services | **3** service classes |
| Actions | **8** action classes |
| Validation Rules | **15** custom rules |
| Enums | **1** |
| Routes Files | **14** (1 API + 1 web main + 10 web partials + 1 SCIM + 1 console) |
| Existing Test Files | **364** total (**296** Feature + **43** Unit + support) |
| CI/CD Workflows | **10** GitHub Actions |

---

## 2. Module / Subsystem Discovery

### 2.1 Core Business Modules

These are the primary entities that represent the core value proposition of Snipe-IT.

| Module | Model(s) | Web Controller(s) | API Controller | Factory | Observer | Policy | Tests (Feature) | Tests (Unit) |
|--------|----------|-------------------|----------------|---------|----------|--------|-----------------|--------------|
| **Assets (Hardware)** | [Asset.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Asset.php) (72KB) | AssetsController, AssetCheckinController, AssetCheckoutController, BulkAssetsController | [AssetsController.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Http/Controllers/Api/AssetsController.php) (67KB) | ✅ | ✅ | ✅ | 29 | ✅ AssetTest |
| **Licenses** | [License.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/License.php), [LicenseSeat.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/LicenseSeat.php) | LicensesController, LicenseCheckinController, LicenseCheckoutController, BulkLicensesController | LicensesController, LicenseSeatsController | ✅ (both) | ✅ | ✅ | 11 + 1 (seats) | ✅ Models/LicenseTest |
| **Users** | [User.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/User.php) (49KB) | UsersController, BulkUsersController, LDAPImportController | [UsersController.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Http/Controllers/Api/UsersController.php) | ✅ | ✅ | ✅ | 23 | ✅ UserTest |
| **Accessories** | [Accessory.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Accessory.php), [AccessoryCheckout.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/AccessoryCheckout.php) | AccessoriesController, AccessoryCheckinController, AccessoryCheckoutController | AccessoriesController | ✅ | ✅ | ✅ | 15 | ✅ AccessoryTest |
| **Components** | [Component.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Component.php), [ComponentAssignment.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/ComponentAssignment.php) | ComponentsController, ComponentCheckinController, ComponentCheckoutController | ComponentsController | ✅ | ✅ | ✅ | 10 | ✅ ComponentTest |
| **Consumables** | [Consumable.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Consumable.php), [ConsumableAssignment.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/ConsumableAssignment.php) | ConsumablesController, ConsumableCheckoutController | ConsumablesController | ✅ | ✅ | ✅ | 12 | ✅ ConsumableTest |
| **Asset Models** | [AssetModel.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/AssetModel.php) | AssetModelsController, BulkAssetModelsController | AssetModelsController | ✅ | ✅ | ✅ | 9 | ✅ AssetModelTest |

### 2.2 Secondary Modules

Supporting entities that the core modules depend upon.

| Module | Model | Web Controller | API Controller | Factory | Observer | Policy | Tests (Feature) | Tests (Unit) |
|--------|-------|----------------|----------------|---------|----------|--------|-----------------|--------------|
| **Categories** | [Category.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Category.php) | CategoriesController, BulkCategoriesController | CategoriesController | ✅ | ❌ | ✅ | 10 | ✅ CategoryTest |
| **Locations** | [Location.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Location.php) | LocationsController | LocationsController | ✅ | ✅ | ✅ | 12 | ✅ LocationTest |
| **Manufacturers** | [Manufacturer.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Manufacturer.php) | ManufacturersController, BulkManufacturersController | ManufacturersController | ✅ | ❌ | ✅ | 9 | ❌ |
| **Suppliers** | [Supplier.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Supplier.php) | SuppliersController, BulkSuppliersController | SuppliersController | ✅ | ❌ | ✅ | 6 | ❌ |
| **Departments** | [Department.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Department.php) | DepartmentsController | DepartmentsController | ✅ | ❌ | ✅ | 8 | ❌ |
| **Companies** | [Company.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Company.php) | CompaniesController | CompaniesController | ✅ | ❌ | ✅ | 8 | ✅ CompanyScopingTest |
| **Status Labels** | [Statuslabel.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Statuslabel.php) | StatuslabelsController | StatuslabelsController | ✅ | ❌ | ✅ | 5 | ✅ StatuslabelTest |
| **Depreciations** | [Depreciation.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Depreciation.php), [Depreciable.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Depreciable.php) | DepreciationsController | DepreciationsController | ✅ | ❌ | ✅ | 6 | ✅ DepreciationTest |
| **Groups (Permissions)** | [Group.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Group.php) | GroupsController | GroupsController | ✅ | ❌ | ❌ | 7 | ❌ |
| **Maintenances** | [Maintenance.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Maintenance.php), [MaintenanceType.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/MaintenanceType.php) | MaintenancesController, MaintenanceTypesController | MaintenancesController, MaintenanceTypesController | ✅ | ✅ | ✅ | 15 | ✅ MaintenanceTest + MaintenanceQueryBuilderTest |

### 2.3 Support Modules

Infrastructure and cross-cutting concerns.

| Module | File(s) | Classification | Tests (Feature) | Tests (Unit) |
|--------|---------|----------------|-----------------|--------------|
| **Custom Fields** | [CustomField.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/CustomField.php), [CustomFieldset.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/CustomFieldset.php) | Support | 2 + 1 | ✅ CustomFieldTest |
| **Action Logs** | [Actionlog.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Actionlog.php) | Support | 3 | ❌ |
| **Report Templates** | [ReportTemplate.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/ReportTemplate.php) | Support | 5 | ✅ ReportTemplateParsingValuesTest |
| **Checkout Acceptances** | [CheckoutAcceptance.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/CheckoutAcceptance.php), [CheckoutRequest.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/CheckoutRequest.php) | Support | 3 | ✅ CheckoutRequestTest |
| **Predefined Kits** | [PredefinedKit.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/PredefinedKit.php) | Support | 5 | ❌ |
| **Labels / Printing** | 6 model files + 16 Sheets + 24 Tapes | Support | ❌ | ✅ LabelTest + DefaultLabelTest + FieldOptionTest |
| **Settings** | [Setting.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Setting.php) | Support | 7 | ❌ |
| **Reports** | ReportsController (61KB!) | Support | 3 | ✅ DepreciationReportTransformerTest |
| **Import System** | 13 importer classes | Support | 15 | ✅ AssetImportTest |
| **Notifications** | 25 notification classes | Support | 13 | ✅ NotificationTest |
| **SnipeModel (Base)** | [SnipeModel.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/SnipeModel.php) | Support | ❌ | ✅ SnipeModelTest |

### 2.4 Integration Modules

External system integrations and authentication.

| Module | File(s) | Classification | Tests (Feature) | Tests (Unit) |
|--------|---------|----------------|-----------------|--------------|
| **LDAP** | [Ldap.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/Ldap.php) (23KB), LdapSync command | Integration | ❌ | ✅ LdapTest |
| **SAML** | [Saml.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Services/Saml.php) (15KB), SamlController, SamlServiceProvider | Integration | ❌ | ❌ |
| **SCIM** | [SCIMUser.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/SCIMUser.php), [SnipeSCIMConfig.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Models/SnipeSCIMConfig.php) (24KB), scim.php routes | Integration | ❌ | ❌ |
| **Google Auth (2FA)** | GoogleAuthController | Integration | ❌ | ❌ |
| **OAuth/Passport** | config/passport.php, PersonalAccessTokens Livewire | Integration | ❌ | ❌ |
| **Authentication** | LoginController, ForgotPasswordController, ResetPasswordController, SamlController, RegisterController | Integration | 1 | ❌ |
| **Mail / SMTP** | 16 mailable classes, CheckoutableListener | Integration | ✅ Notifications | ✅ CheckoutAssetMailTest |

---

## 3. Detailed Component Inventory

### 3.1 Models (41 files + sub-models)

**Core Models (7):**
- `Asset.php` (72KB — largest model), `License.php` (28KB), `LicenseSeat.php`, `User.php` (49KB), `Accessory.php`, `Component.php`, `Consumable.php`

**Secondary Models (11):**
- `AssetModel.php`, `Category.php`, `Location.php`, `Manufacturer.php`, `Supplier.php`, `Department.php`, `Company.php`, `Statuslabel.php`, `Depreciation.php`, `Depreciable.php`, `Group.php`

**Support Models (12):**
- `Actionlog.php`, `CustomField.php`, `CustomFieldset.php`, `CheckoutAcceptance.php`, `CheckoutRequest.php`, `Checkoutable.php`, `Maintenance.php`, `MaintenanceType.php`, `PredefinedKit.php`, `ReportTemplate.php`, `Setting.php`, `Import.php`

**Infrastructure Models (7):**
- `SnipeModel.php` (base), `Ldap.php`, `SCIMUser.php`, `SnipeSCIMConfig.php`, `SamlNonce.php`, `CompanyableScope.php`, `CompanyableChildScope.php`

**Sub-models / Value Objects:**
- `Models/Labels/` — Label, DefaultLabel, Sheet, RectangleSheet, Field, FieldOption + 16 sheet templates + 24 tape templates
- `Models/Builders/` — MaintenanceQueryBuilder
- `Models/Recipients/` — AdminRecipient, AlertRecipient, Recipient
- `Models/Traits/` — 7 traits (Acceptable, CompanyableTrait, Loggable, Searchable, etc.)

### 3.2 Controllers (91 files)

**Web Controllers (61 files in `app/Http/Controllers/`):**

| Subdirectory | Controllers | Purpose |
|-------------|-------------|---------|
| `Assets/` | 4 (CRUD, Checkin, Checkout, Bulk) | Asset lifecycle management |
| `Licenses/` | 4 (CRUD, Checkin, Checkout, Bulk) | License lifecycle management |
| `Users/` | 3 (CRUD, Bulk, LDAP Import) | User management |
| `Accessories/` | 3 (CRUD, Checkin, Checkout) | Accessory management |
| `Components/` | 3 (CRUD, Checkin, Checkout) | Component management |
| `Consumables/` | 2 (CRUD, Checkout) | Consumable management |
| `Kits/` | 2 (CRUD, Checkout) | Predefined kits |
| `Account/` | 1 (AcceptanceController) | User self-service |
| `Auth/` | 5 (Login, Register, ForgotPw, ResetPw, SAML) | Authentication |
| Root level | 34 controllers | Settings, Reports, Dashboard, etc. |

**API Controllers (30 files in `app/Http/Controllers/Api/`):**
- One-to-one mirror of web controllers for REST API
- All return data via Transformers (never raw models)
- `AssetsController.php` is the largest at 67KB

### 3.3 Routes (14 files)

| File | Size | Scope |
|------|------|-------|
| [api.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/routes/api.php) | 44KB | Full REST API routes |
| [web.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/routes/web.php) | 30KB | Main web routes |
| [scim.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/routes/scim.php) | 1.5KB | SCIM provisioning |
| [console.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/routes/console.php) | 1.3KB | CLI routes |
| `web/` partials | 10 files | hardware, licenses, users, accessories, components, consumables, fields, kits, locations, models |

### 3.4 Form Requests (30 + 1 trait)

| Request | Module |
|---------|--------|
| StoreAssetRequest, UpdateAssetRequest, CreateMultipleAssetRequest, AssetCheckinRequest, AssetCheckoutRequest | Assets |
| StoreAccessoryRequest, AccessoryCheckoutRequest | Accessories |
| StoreComponentRequest, UpdateComponentRequest | Components |
| StoreConsumableRequest | Consumables |
| LicenseCheckoutRequest | Licenses |
| StoreAssetModelRequest | Asset Models |
| StoreDepartmentRequest | Departments |
| SaveUserRequest, SetupUserRequest, DeleteUserRequest | Users |
| CustomFieldRequest, CustomAssetReportRequest | Custom Fields / Reports |
| ImageUploadRequest, UploadFileRequest, ItemImportRequest, FilterRequest | General |
| SettingsLdapRequest, SettingsSamlRequest, StoreLabelSettings, StoreLdapSettings, StoreLocalizationSettings, StoreNotificationSettings, StoreSecuritySettings | Settings |
| **Trait:** MayContainCustomFields | Cross-cutting |

### 3.5 Policies (22 files)

| Policy | Base |
|--------|------|
| SnipePermissionsPolicy (5KB) | **Base policy for all entities** |
| CheckoutablePermissionsPolicy (1.1KB) | **Base for checkout-capable entities** |
| AssetPolicy, LicensePolicy | Core - extend CheckoutablePermissionsPolicy |
| AccessoryPolicy, ComponentPolicy, ConsumablePolicy | Core - extend CheckoutablePermissionsPolicy |
| AssetModelPolicy, CategoryPolicy, CompanyPolicy, DepartmentPolicy, LocationPolicy, SupplierPolicy, ManufacturerPolicy | Secondary |
| CustomFieldPolicy, CustomFieldsetPolicy, DepreciationPolicy, MaintenancePolicy, MaintenanceTypePolicy, PredefinedKitPolicy, StatuslabelPolicy, UserPolicy | Support |

### 3.6 Observers (10 files)

| Observer | Events Monitored |
|----------|-----------------|
| AssetObserver (8KB) | creating, created, updating, updated, deleting |
| UserObserver (4.3KB) | creating, updating, deleting |
| MaintenanceObserver (3.8KB) | creating, updated |
| ConsumableObserver (2.8KB) | creating, updated |
| LocationObserver (2.5KB) | creating, updating |
| AssetModelObserver (2.4KB) | creating, updating |
| ComponentObserver (2.4KB) | creating, updated |
| AccessoryObserver (1.6KB) | creating |
| LicenseObserver (1.5KB) | creating |
| SettingObserver | general settings changes |

### 3.7 Events & Listeners

**Events (6):**
- CheckoutAccepted, CheckoutDeclined
- CheckoutableCheckedIn, CheckoutableCheckedOut, CheckoutablesCheckedOutInBulk
- UserMerged

**Listeners (5):**
- CheckoutableListener (23KB — largest, handles all checkout/checkin notification dispatch)
- CheckoutablesCheckedOutInBulkListener (4.5KB)
- LogListener (5.6KB — action log creation)
- LogFailedLogin, LogSuccessfulLogin

### 3.8 Notifications (25)

| Category | Notifications |
|----------|--------------|
| **Checkout** | CheckoutAsset, CheckoutAccessory, CheckoutComponent, CheckoutConsumable, CheckoutLicenseSeat |
| **Checkin** | CheckinAsset, CheckinAccessory, CheckinComponent, CheckinLicenseSeat |
| **Acceptance** | AcceptanceItemAccepted, AcceptanceItemAcceptedToUser, AcceptanceItemDeclined |
| **Alerts** | ExpectedCheckin, ExpectedCheckinAdmin, ExpiringAssets, ExpiringLicense, InventoryAlert |
| **Audit** | AuditNotification, SendUpcomingAuditNotification |
| **Requests** | RequestAssetNotification, RequestAssetCancelation |
| **System** | CurrentInventory, FirstAdminNotification, WelcomeNotification, MailTest |

### 3.9 Console Commands (49)

**Data Integrity (11):** FixMismatchedAssetsAndLogs, FixDoubleEscape, FixBulkAccessoryCheckinActionLogEntries, FixUpAssignedTypeWithoutAssignedTo, FixupAssignedToWithoutAssignedType, CleanIncorrectCheckoutAcceptances, CleanOldCheckoutRequests, RemoveExplicitEols, RemoveInvalidUploadDeleteActionLogItems, ValidateAssets, SyncAssetCounters

**Import/Sync (6):** LdapSync, ObjectImportCommand, ImportLocations, MergeUsersByUsername, NormalizeUserNames, SyncAssetLocations

**Alerts/Notifications (6):** SendAcceptanceReminder, SendCurrentInventoryToUsers, SendExpectedCheckinAlerts, SendExpirationAlerts, SendInventoryAlerts, SendUpcomingAuditReport

**System Admin (12):** CreateAdmin, DisableLDAP, DisableSAML, GeneratePersonalAccessToken, KillAllSessions, PaveIt, Purge, PurgeEulaPDFs, PurgeLoginAttempts, RestoreDeletedUsers, SystemBackup, Version

**Encryption/Security (3):** RotateAppKey, ToggleCustomfieldEncryption, ReEncodeCustomFieldNames

**Migration/Upgrade (6):** MoveUploadsToNewDisk, RegenerateAssetTags, RestoreFromBackup, MigrateLicenseSeatQuantitiesInActionLogs, CheckinAndDeleteItems, SamlClearExpiredNonces

**Licenses (2):** CheckinLicensesFromAllUsers, CheckoutLicenseToAllUsers

**Others (3):** ResetDemoSettings, TestLocationsFMCS, LdapTroubleshooter

### 3.10 Helpers (3)

| Helper | Size | Responsibility |
|--------|------|----------------|
| [Helper.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Helpers/Helper.php) | **61KB** | Massive utility class — select lists, deploy status, redirect logic, charts, permissions, settings |
| [IconHelper.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Helpers/IconHelper.php) | 11KB | Icon mapping for UI |
| [StorageHelper.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Helpers/StorageHelper.php) | 3.8KB | File storage utilities |

### 3.11 Traits

**App-level Traits (1):**
- `DisablesDebugbar.php`

**Model Traits (7):**
- `Loggable.php` (18KB — action log creation for all model events)
- `Searchable.php` (51KB — advanced search/scope builder)
- `CompanyableTrait.php`, `CompanyableChildTrait.php` (multi-company scoping)
- `Acceptable.php` (checkout acceptance workflow)
- `HasUploads.php` (file upload association)
- `Requestable.php` (checkout request capability)

**HTTP Traits (5):**
- `CheckInOutTrait.php` (checkin/checkout shared logic)
- `ConvertsBase64ToFiles.php` (API image upload)
- `MigratesLegacyAssetLocations.php`
- `UniqueUndeletedTrait.php`, `TwoColumnUniqueUndeletedTrait.php`

### 3.12 Services (3)

| Service | Responsibility |
|---------|----------------|
| [PredefinedKitCheckoutService.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Services/PredefinedKitCheckoutService.php) | Batch checkout of kits (assets + licenses + accessories) |
| [Saml.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Services/Saml.php) | SAML SSO integration service |
| [SnipeTranslator.php](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/app/Services/SnipeTranslator.php) | Custom translation override service |

### 3.13 Middleware (20)

| Middleware | Purpose |
|-----------|---------|
| SecurityHeaders (4.5KB) | CSP, X-Frame-Options, etc. |
| AssetCountForSidebar (3.8KB) | Sidebar counts for deployed/pending/etc. |
| CheckForTwoFactor (2.7KB) | 2FA enforcement |
| SetAPIResponseHeaders (2.7KB) | API-specific headers |
| CheckColorSettings | Custom branding colors |
| CheckLocale | Language detection/setting |
| CheckPermissions | Authorization gateway |
| CheckUserIsActivated | Active user enforcement |
| CheckForDebug, CheckForSetup | App state guards |
| Others | Standard Laravel middleware |

### 3.14 Importers (13)

Full CSV/file import pipeline with a shared base class:
- `Importer.php` (base, 20KB), `ItemImporter.php` (shared, 19KB)
- Specific importers: Asset, AssetModel, Accessory, Category, Component, Consumable, License, Location, Manufacturer, Supplier, User

### 3.15 Livewire Components (8)

- `Importer.php` (30KB — full import wizard)
- `SlackSettingsForm.php` (13KB)
- `OauthClients.php` (6KB)
- `CustomFieldSetDefaultValuesForModel.php` (3.8KB)
- `AdminPersonalAccessTokens.php`, `PersonalAccessTokens.php`
- `CategoryEditForm.php`, `LocationScopeCheck.php`

---

## 4. Existing Test Coverage Analysis

### 4.1 Test Suite Summary

| Category | Files | Coverage |
|----------|-------|----------|
| **Feature Tests** | 296 files in 41 directories | Broad coverage of CRUD + API |
| **Unit Tests** | 43 files in 10 directories | Focused model/logic tests |
| **Support/Helpers** | 11 files | Traits, macros, factories |
| **Total** | **364 files** | |

### 4.2 Feature Test Coverage by Module

| Module | Test Files | Coverage Quality |
|--------|-----------|-----------------|
| Assets | 29 | 🟢 **Good** — CRUD, checkin/checkout, bulk |
| Users | 23 | 🟢 **Good** — CRUD, bulk, permissions |
| Maintenances | 15 | 🟢 **Good** |
| Accessories | 15 | 🟢 **Good** |
| Importing | 15 | 🟢 **Good** |
| Notifications | 13 | 🟢 **Good** |
| Consumables | 12 | 🟢 **Good** |
| Locations | 12 | 🟢 **Good** |
| Checkouts | 11 | 🟢 **Good** |
| Licenses | 11 | 🟢 **Good** |
| Categories | 10 | 🟢 **Good** |
| Components | 10 | 🟢 **Good** |
| Checkins | 9 | 🟡 **Moderate** |
| AssetModels | 9 | 🟡 **Moderate** |
| Manufacturers | 9 | 🟡 **Moderate** |
| Console | 9 | 🟡 **Moderate** |
| Departments | 8 | 🟡 **Moderate** |
| Companies | 8 | 🟡 **Moderate** |
| Groups | 7 | 🟡 **Moderate** |
| Settings | 7 | 🟡 **Moderate** |
| Depreciations | 6 | 🟡 **Moderate** |
| Suppliers | 6 | 🟡 **Moderate** |
| PredefinedKits | 5 | 🟡 **Moderate** |
| ReportTemplates | 5 | 🟡 **Moderate** |
| StatusLabels | 5 | 🟡 **Moderate** |
| CheckoutAcceptances | 3 | 🔴 **Low** |
| ActionLogs | 3 | 🔴 **Low** |
| Reporting | 3 | 🔴 **Low** |
| CustomFields | 2 | 🔴 **Low** |
| Livewire | 2 | 🔴 **Low** |
| Requests (validation) | 2 | 🔴 **Low** |
| History | 1 | 🔴 **Very Low** |
| Authentication | 1 | 🔴 **Very Low** |
| LicenseSeats | 1 | 🔴 **Very Low** |
| CustomFieldsets | 1 | 🔴 **Very Low** |
| Modals | 1 | 🔴 **Very Low** |
| Notes | 1 | 🔴 **Very Low** |
| Redirects | 1 | 🔴 **Very Low** |
| Search | 1 | 🔴 **Very Low** |
| Security | 1 | 🔴 **Very Low** |
| Setup | 1 | 🔴 **Very Low** |
| Dashboard | 1 standalone | 🔴 **Very Low** |

### 4.3 Unit Test Coverage by Module

| Test File | What it Tests | Quality |
|-----------|--------------|---------|
| `AssetTest.php` (17KB) | Asset model — checkout logic, scopes, relationships | 🟢 Good |
| `UserTest.php` (9KB) | User model — permissions, scoping, relationships | 🟢 Good |
| `ComponentTest.php` (5KB) | Component model — checkout counts, quantities | 🟡 Moderate |
| `CompanyScopingTest.php` (5.8KB) | FMCS (Full Multiple Company Support) | 🟢 Good |
| `CustomFieldTest.php` (4.6KB) | Custom field formatting, encryption | 🟡 Moderate |
| `MaintenanceQueryBuilderTest.php` (4.3KB) | Query builder for maintenances | 🟢 Good |
| `LdapTest.php` (11KB) | LDAP integration | 🟢 Good |
| `SnipeModelTest.php` (3.5KB) | Base model search scopes | 🟡 Moderate |
| `SnipeTranslatorTest.php` (2.9KB) | Translation service | 🟡 Moderate |
| `DepreciationTest.php` (2.8KB) | Depreciation calculations | 🟡 Moderate |
| `AssetModelTest.php` (3KB) | AssetModel — image defaults | 🔴 Low |
| `AccessoryTest.php` (2.7KB) | Accessory model — checkout/availability | 🔴 Low |
| `NotificationTest.php` (2.3KB) | Notification channels | 🔴 Low |
| `CategoryTest.php` (1.6KB) | Category counts | 🔴 Low |
| `MaintenanceTest.php` (1.3KB) | Maintenance — basic factory | 🔴 Very Low |
| `ConsumableTest.php` (1.1KB) | Consumable — minimal | 🔴 Very Low |
| `StatuslabelTest.php` (1.2KB) | Status label — minimal | 🔴 Very Low |
| `LocationTest.php` (819B) | Location — minimal | 🔴 Very Low |
| `DatabaseSslConfigurationTest.php` (3.8KB) | DB SSL config | 🟡 Moderate |
| `Models/*` (7 files) | Orphaned assignments, company scoping, labels, license, report templates, checkout requests, user pending items | 🟡 Mixed |
| `Presenters/*` (5 files) | Accessory, Asset, Component, Consumable, License presenters | 🟡 Moderate |
| `Actions/*` (2 files) | Permissions normalization | 🟢 Good |
| `Transformers/*` (1 file) | Depreciation report transformer | 🟡 Moderate |
| `Helpers/*` (1 file) | Helper utility functions | 🔴 Low |
| `Listeners/*` (1 file) | LogListener | 🔴 Low |
| `Mail/*` (1 file) | CheckoutAssetMailTest | 🔴 Low |
| `Labels/*` (1 file) | Label generation | 🟡 Moderate |
| `Importer/*` (1 file) | Asset import test | 🔴 Low |
| `BladeComponents/*` (2 files) | Icon component, user full name | 🟡 Moderate |

---

## 5. Coverage Gap Analysis

### 5.1 Critical Gaps (No/Minimal Unit Tests)

> [!CAUTION]
> These modules have **zero or near-zero unit test coverage** despite being critical or complex.

| Module | Size/Complexity | Risk | Why It Matters |
|--------|----------------|------|---------------|
| **Helper.php** | 61KB — largest helper | 🔴 Critical | Used globally; validation, permissions, redirects |
| **Searchable Trait** | 51KB | 🔴 Critical | Powers all search across every model |
| **Loggable Trait** | 18KB | 🔴 Critical | Audit trail for every model action |
| **CheckoutableListener** | 23KB | 🔴 Critical | Notification dispatch for ALL checkouts/checkins |
| **ReportsController** | 61KB | 🔴 Critical | Complex financial/inventory reports |
| **SettingsController** | 52KB | 🟠 High | System-wide configuration |
| **SAML Service** | 15KB | 🟠 High | SSO authentication — no tests at all |
| **SCIM Integration** | 24KB config | 🟠 High | User provisioning — no tests |
| **SecurityHeaders Middleware** | 4.5KB | 🟠 High | Security layer — no tests |
| **Validation Rules** | 15 custom rules | 🟠 High | Encrypted field validation — partial coverage only |
| **PredefinedKitCheckoutService** | 7.8KB | 🟡 Medium | Batch checkout logic |
| **Observers** (most) | 10 observers | 🟡 Medium | Side-effect triggers — only AssetObserver tested indirectly |

### 5.2 Modules with Feature Tests but Missing Unit Tests

| Module | Feature Tests | Unit Tests Missing For |
|--------|-------------|----------------------|
| Manufacturers | 9 | Model validation, relationships, scopes |
| Suppliers | 6 | Model validation, relationships, isDeletable |
| Departments | 8 | Model validation, relationships |
| Groups | 7 | Permission array handling, model logic |
| Predefined Kits | 5 | Kit composition logic, service class |
| Settings | 7 | Setting model accessors/mutators |
| Action Logs | 3 | Actionlog model formatters, scopes |

### 5.3 Modules Well-Covered by Existing Tests

| Module | Feature | Unit | Confidence |
|--------|---------|------|------------|
| Assets | 29 | ✅ 17KB | 🟢 High |
| Users | 23 | ✅ 9KB | 🟢 High |
| Company Scoping | 8 | ✅ 5.8KB | 🟢 High |
| Maintenances | 15 | ✅ 4.3KB + 1.3KB | 🟢 High |
| Licenses | 11 | ✅ Models test | 🟢 Moderate-High |
| Components | 10 | ✅ 5KB | 🟢 Moderate-High |
| LDAP | — | ✅ 11KB | 🟡 Unit only |

---

## 6. Documentation Inventory

| Document | Path | Purpose |
|----------|------|---------|
| [README.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/README.md) | Root | Project overview, install, community links |
| [TESTING.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/TESTING.md) | Root | How to run test suite |
| [CLAUDE.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/CLAUDE.md) | Root | Architecture guide for AI assistants |
| [CONTRIBUTING.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/CONTRIBUTING.md) | Root | Contribution guidelines |
| [SECURITY.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/SECURITY.md) | Root | Security vulnerability reporting |
| [CODE_OF_CONDUCT.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/CODE_OF_CONDUCT.md) | Root | Community code of conduct |
| [COMO_EJECUTAR.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/COMO_EJECUTAR.md) | Root | Project execution instructions (Spanish) |
| [docs/index.html](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/docs/index.html) | docs/ | QA Landing Page — GitHub Pages presentation |
| [docs/PLAN_PRUEBAS_UNITARIAS.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/docs/PLAN_PRUEBAS_UNITARIAS.md) | docs/ | Existing unit test plan (3 modules only) |
| [docs/CRONOGRAMA.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/docs/CRONOGRAMA.md) | docs/ | Sprint schedule |
| [docs/METODOLOGIA.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/docs/METODOLOGIA.md) | docs/ | Scrum methodology documentation |
| [phpunit.xml](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/phpunit.xml) | Root | PHPUnit configuration |
| Official User Manual | External | https://snipe-it.readme.io/docs/overview |
| ERD Diagram | External | https://drawsql.app/templates/snipe-it |

### CI/CD Configuration (10 workflows)

| Workflow | Purpose |
|----------|---------|
| `tests-mysql.yml` | Run test suite against MySQL |
| `tests-postgres.yml` | Run test suite against PostgreSQL |
| `tests-sqlite.yml` | Run test suite against SQLite |
| `SA-codeql.yml` | CodeQL static analysis |
| `ethicalcheck.yml` | API security scanning |
| `docker-alpine.yml`, `docker-ubuntu.yml` | Docker image builds |
| `dockerhub-description.yml` | DockerHub sync |
| `crowdin-upload.yml` | Translation upload |
| `stale.yml` | Stale issue management |

---

## 7. Criticality Classification Summary

### Tier 1 — Critical (Core Business, Highest Risk)

| Module | Reason |
|--------|--------|
| **Asset** (model + checkout/checkin) | Core entity; 72KB model; polymorphic assignments |
| **License** (model + seats) | Financial tracking; seat management |
| **User** (model + auth + permissions) | Security-critical; 49KB model |
| **Checkout/Checkin flow** | Cross-cutting lifecycle operation |
| **Authorization (Policies)** | Security enforcement across all entities |
| **Helper.php** | 61KB global utility — used everywhere |

### Tier 2 — High (Secondary Business, Significant Risk)

| Module | Reason |
|--------|--------|
| **Accessory, Component, Consumable** | Track quantities and availability |
| **AssetModel** | Defines asset types; links to depreciation |
| **Category, Location, Company** | Organizational hierarchy |
| **Searchable Trait** | 51KB — powers all search functionality |
| **Loggable Trait** | Audit trail integrity |
| **Import System** | Bulk data ingestion; data integrity risk |
| **Notifications/Listeners** | Business alert system |
| **Custom Fields/Fieldsets** | Custom data with encryption |

### Tier 3 — Medium (Support, Moderate Risk)

| Module | Reason |
|--------|--------|
| **Maintenances** | Asset maintenance tracking |
| **Depreciations** | Financial calculations |
| **Reports** | Business intelligence |
| **Settings** | System configuration |
| **Predefined Kits** | Batch workflow |
| **Action Logs** | Audit trail records |
| **Validation Rules** | Data integrity |

### Tier 4 — Low (Integration/Infrastructure)

| Module | Reason |
|--------|--------|
| **LDAP/SAML/SCIM** | External integrations (environment-dependent) |
| **Labels/Printing** | Label generation subsystem |
| **Livewire Components** | UI interactivity |
| **Console Commands** | Admin tooling |
| **Middleware** | HTTP pipeline |

---

## 8. Preliminary Unit Test Plan Candidates

> [!IMPORTANT]
> The existing test plan ([PLAN_PRUEBAS_UNITARIAS.md](file:///c:/Users/danie/OneDrive/Documentos/Teo-ProyectoFinal-PS-Grupo/snipe-it/docs/PLAN_PRUEBAS_UNITARIAS.md)) covers only **3 modules** (AssetModel, User, License). The following analysis identifies additional high-value candidates.

### 8.1 High-Priority Candidates for NEW Unit Tests

| Candidate | Type | Justification | Estimated Effort |
|-----------|------|---------------|-----------------|
| **Helper.php** utility methods | Unit | 61KB of pure functions; no dependencies on request cycle | Medium |
| **Searchable Trait** scopes | Unit | 51KB; testable with mock query builder | High |
| **Loggable Trait** methods | Unit | Audit integrity; testable with model stubs | Medium |
| **Depreciable** calculations | Unit | Pure math; straightforward AAA testing | Low |
| **Statuslabel** business logic | Unit | Status type detection (deployable/pending/archived) | Low |
| **Custom validation rules** (15 rules) | Unit | Encrypted field validation — pure logic | Low |
| **Company scoping** logic | Unit | FMCS flag-based filtering — critical for multi-tenant | Low (partially exists) |
| **Asset model** `isDeletable()`, scopes | Unit | Extend existing minimal tests | Low |
| **Accessory** availability calculations | Unit | Checkout counts, remaining | Low |
| **Consumable** availability calculations | Unit | Same pattern as Accessory | Low |

### 8.2 High-Priority Candidates for Integration/Functional Tests

| Candidate | Type | Justification |
|-----------|------|---------------|
| **Full Checkout → Acceptance → Checkin flow** | Integration | Multi-model lifecycle across events/listeners/notifications |
| **CSV Import pipeline** | Integration | End-to-end data transformation; 13 importers |
| **API rate limiting** | Functional | Security boundary verification |
| **LDAP sync command** | Integration | External integration (mockable) |
| **Reports generation** | Integration | Complex queries, data aggregation |
| **Permission matrix** | Integration | Policy + Group + User interaction |
| **Settings persistence** | Integration | Setting changes affect global behavior |
| **Bulk operations** | Functional | BulkAssetsController (40KB) — edit, delete, checkout |
| **Authentication flow** | Integration | Login, 2FA, SAML, LDAP auth |

### 8.3 Modules Already Well-Tested (Low Priority for New Tests)

- Asset model CRUD and checkout (29 feature + unit)
- User CRUD and permissions (23 feature + unit)
- LDAP integration (11KB unit test)
- Company scoping (5.8KB unit test)
- Maintenance query builder (4.3KB unit test)

---

## 9. Key Architectural Observations

> [!NOTE]
> These observations should inform the testing strategy.

1. **Two parallel controller trees** — Every entity has both a web and API controller. Tests should cover both paths.

2. **Transformer pattern** — API responses always go through Transformers. Unit-testing transformers independently is valuable.

3. **Massive files** — `Asset.php` (72KB), `Helper.php` (61KB), `ReportsController.php` (61KB), `Searchable.php` (51KB), `User.php` (49KB). These are high-risk refactoring candidates and high-value test targets.

4. **Event-driven architecture** — Checkout/checkin triggers Events → Listeners → Notifications → Mail. Testing the listener logic in isolation would be extremely valuable.

5. **Multi-company support (FMCS)** — The `CompanyableTrait` and `CompanyableScope` affect most queries. Tests must verify both FMCS=on and FMCS=off scenarios.

6. **444 migrations** — The schema is mature and complex. Migration testing is generally covered by the existing `RefreshDatabase` trait in tests.

7. **29 factories** — Excellent factory coverage; almost every model has a factory with states/sequences.

8. **PHPUnit 10.5** — Tests are configured with proper test suites (Unit and Feature) and use `sqlite_testing` for speed.
