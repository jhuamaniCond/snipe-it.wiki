Plan-de-Pruebas-de-Integracion.md
# Plan de Pruebas de Integración

> Conforme a ISO/IEC/IEEE 29119-3. **Hito 2: solo el plan** (la ejecución se traslada al Hito 3, según indicación del docente).

| Campo | Detalle |
|-------|---------|
| **Documento** | Plan de Pruebas de Integración — Snipe-IT |
| **Versión** | 1.3 |
| **Hito / Sprint** | Hito 2 / Sprint 2 (plan) → **ejecución completada en Hito 3** |
| **Nivel de prueba** | Integración (componentes e interfaces) — alcance *Small* (subsistemas internos) |
| **Herramienta** | PHPUnit (suite `Feature`) sobre SQLite en memoria — equivalente en el stack PHP/Laravel a Supertest (pruebas de integración HTTP por código, versionadas en el repo); Postman/Newman como complemento para el contrato de la API v1 |
| **Fecha de elaboración** | 2026-06-12 |
| **Última revisión** | 2026-07-08 (v1.3: ejecución del Hito 3 completada — los 24 casos del aporte implementados y verdes; resultados en el Informe) |
| **Ejecución (resultados)** | Ver **[Informe de Pruebas de Integración](Informe-de-Pruebas-de-Integracion)** v1.2 |
| **Estándar** | ISO/IEC/IEEE 29119-3 |

---

## 1. Introducción y objetivos

Las pruebas de integración verifican que los **módulos del sistema interactúan correctamente** a través de sus interfaces: controladores ↔ modelos ↔ base de datos ↔ políticas de autorización ↔ transformers de la API. A diferencia de las unitarias (un método aislado), aquí se ejercita el **flujo completo** de una operación de negocio.

**Objetivos:**
1. Validar los flujos transversales multimodelo (checkout/checkin, asignación de licencias, descuento de stock).
2. Verificar las interfaces HTTP (rutas web y endpoints de API REST) y su contrato de respuesta.
3. Comprobar el respeto de las **políticas de autorización** y el **scoping multiempresa (FMCS)**.

> **Hallazgo verificado:** el proyecto original **ya incluye** una amplia suite de integración: **292 archivos / 1509 métodos** en `tests/Feature/` (medición 2026-07-04), organizados por subsistema. Este plan **aprovecha y documenta** esa base heredada e identifica **lo que falta** (áreas débiles y fallas de interfaz) como aporte del grupo; no parte de cero. Ver la **Matriz heredado vs aporte (§2.4)**.

---

## 2. Alcance

### 2.1 Estructura real de la suite de integración (`tests/Feature/`)
Carpetas verificadas relevantes al alcance:

`Assets/`, `AssetModels/`, `Accessories/`, `Components/`, `Consumables/`, `Licenses/`, `LicenseSeats/`, `Checkouts/`, `Checkins/`, `CheckoutAcceptances/`, `Categories/`, `Companies/`, `Users/`, `StatusLabels/`, `Requests/`, `Authentication/`, `Security/`, `Reporting/`.

### 2.2 Flujos de integración en alcance

| ID | Flujo de integración | Módulos integrados | Carpeta Feature |
|----|----------------------|--------------------|-----------------|
| INT-01 | Checkout de activo a usuario | Asset ↔ User ↔ Statuslabel ↔ ActionLog ↔ Policy | `Assets/`, `Checkouts/` |
| INT-02 | Checkin de activo | Asset ↔ User ↔ ActionLog | `Checkins/` |
| INT-03 | Aceptación de checkout | CheckoutAcceptance ↔ Asset ↔ User ↔ Notification | `CheckoutAcceptances/` |
| INT-04 | Asignación de asiento de licencia | License ↔ LicenseSeat ↔ User/Asset | `Licenses/`, `LicenseSeats/` |
| INT-05 | Checkout de consumible (descuento de stock) | Consumable ↔ User ↔ Category | `Consumables/` |
| INT-06 | Checkout de accesorio / componente | Accessory/Component ↔ User/Asset | `Accessories/`, `Components/` |
| INT-07 | Scoping multiempresa (FMCS) | Company ↔ {Asset, License, User} ↔ Policy | `Companies/` |
| INT-08 | Autorización por política | Policy ↔ Controller ↔ Modelo | `Security/`, `Authentication/` |
| INT-09 | Contrato de API (Transformer) | Controller API ↔ Transformer ↔ JSON | múltiples |
| INT-10 | Solicitud de activo (requestable) | CheckoutRequest ↔ Asset/AssetModel ↔ User | `Requests/` |
| INT-11 | Campos personalizados en creación de activo (**aporte grupo**) | CustomField/Fieldset ↔ Asset ↔ validación | `CustomFields/` |
| INT-12 | Cálculo de depreciación (**aporte grupo**) | Depreciation ↔ Asset/License | `Depreciations/` |
| INT-13 | Disponibilidad según status label (**aporte grupo**) | Statuslabel ↔ Asset (`availableForCheckout()`) | disperso |

### 2.3 Fuera del alcance de integración
Integraciones externas reales (servidor LDAP, IdP SAML/SCIM, envío de correo a un MTA real) — se simulan o se difieren a pruebas de sistema (Hito 3).

### 2.4 Matriz: lo que el proyecto YA TIENE vs lo que el GRUPO AÑADE

> "Heredado" = viene del proyecto original Snipe-IT. "Aporte del grupo" = lo que ejecutamos, documentamos y/o creamos en el Hito 3.

| Flujo | Heredado (`tests/Feature`) | Estado | Aporte del grupo (Hito 3) |
|-------|----------------------------|--------|---------------------------|
| INT-01 Checkout activo | `Checkouts/{Ui,Api}/AssetCheckoutTest`, `Assets/*` | 🟢 Amplio | Ejecutar + documentar; **fallas de interfaz FI-01/02/03** |
| INT-02 Checkin activo | `Checkins/{Ui,Api}/AssetCheckinTest` | 🟢 Amplio | Ejecutar; documentar liberación de asiento (CPF-04.3) |
| INT-03 Aceptación | `CheckoutAcceptances/*` | 🟢 | Ejecutar + documentar |
| INT-04 Asiento licencia | `Checkouts/Ui/LicenseCheckoutTest`, `LicenseSeats/*` | 🟢 | **Añadir caso "agotar asientos"** (sin cobertura previa) |
| INT-05 Consumible | `Checkouts/*/ConsumableCheckoutTest` | 🟢 | Ejecutar + documentar |
| INT-06 Accesorio/Componente | `Checkouts/*/AccessoryCheckoutTest`, `*/ComponentCheckoutTest` | 🟢 | Ejecutar + documentar |
| INT-07 FMCS | `Companies/*`, `Settings/*` | 🟡 Medio | **Reforzar**: checkout cruzado entre empresas |
| INT-08 Autorización | `Security/*`, transversal `*RequiresPermission*` | 🟢 | Ejecutar + documentar (403) |
| INT-09 Contrato API | `*/Api/*` (112 archivos) | 🟢 | Ejecutar + documentar JSON |
| INT-10 Requestable | `Requests/*` | 🟡 | Ejecutar + documentar |
| **INT-11 CustomFields↔Asset** | `CustomFields/*` (7 métodos) | 🔴 Débil | **Crear** test de validación dinámica |
| **INT-12 Depreciación** | `Depreciations/*` (9 métodos) | 🔴 Débil | **Crear** test de cálculo cross-módulo |
| **INT-13 StatusLabel↔disponibilidad** | disperso | 🔴 Débil | **Crear** test RF-08 (no deployable → no elegible) |

**Aporte del grupo, en concreto:** (1) ejecutar y documentar INT-01…INT-10 con resultados reales; (2) **crear tests nuevos** (código propio → rúbrica): FI-01/02/03 + INT-11/12/13; (3) **reforzar** FMCS (INT-07) y agotamiento de asientos (INT-04).

---

## 3. Estrategia de integración

- **Enfoque:** integración **incremental funcional** por subsistema (evita *Big Bang*), ejercitando la pila completa (ruta → controlador → modelo → BD).
- **Terminología (Modelo-V):** alcance **Small** (interfaces entre subsistemas internos); estrategia predominantemente **Bottom-Up**, donde las **factories actúan como *drivers*** de datos que disparan el flujo; los servicios externos se sustituyen con **mocks/stubs** de Laravel (`Mail::fake()`, `Notification::fake()`, `Http::fake()`).
- **Datos:** factories para construir el grafo de objetos relacionados.
- **Aislamiento:** `RefreshDatabase` para garantizar estado limpio entre pruebas.
- **Autenticación:** trait `InteractsWithAuthentication` y actuación como usuario con permisos definidos.
- **FMCS:** trait `ProvidesDataForFullMultipleCompanySupportTesting` para los casos multiempresa.

---

## 4. Casos de prueba de integración (especificación)

> Diseño para el Hito 3 (ejecución). Muchos cuentan con cobertura previa en la suite `Feature` existente, que se consolidará y ampliará.

| ID | Caso | Resultado esperado | Cobertura previa |
|----|------|--------------------|------------------|
| INT-01.1 | Checkout de activo disponible a usuario | 200/redirect; activo "Deployed"; log creado | Sí (`Assets/`, `Checkouts/`) |
| INT-01.2 | Checkout de activo no deployable | Rechazo; sin cambio de estado | Parcial |
| INT-02.1 | Checkin de activo asignado | Activo disponible; asignación liberada | Sí (`Checkins/`) |
| INT-03.1 | Aceptación de un checkout pendiente | Estado de aceptación actualizado; notificación | Sí (`CheckoutAcceptances/`) |
| INT-04.1 | Asignar asiento con disponibilidad | Asientos disponibles −1 | Sí (`LicenseSeats/`) |
| INT-04.2 | Asignar asiento sin disponibilidad | Rechazo | Parcial |
| INT-05.1 | Checkout de consumible con stock | Stock restante decrementa | Sí (`Consumables/`) |
| INT-06.1 | Checkout de accesorio a usuario | Accesorio asignado; conteo actualizado | Sí (`Accessories/`) |
| INT-07.1 | Acceso a entidad de otra empresa con FMCS activo | Acceso denegado | Sí (`Companies/`) |
| INT-08.1 | Acción sin permiso de la política | 403 / redirección | Sí (`Security/`) |
| INT-09.1 | Endpoint API devuelve estructura del Transformer | JSON con campos esperados | Sí (múltiples) |
| INT-10.1 | Solicitud de modelo requestable | Solicitud registrada | Sí (`Requests/`) |

### 4.1 Inyección de fallas de interfaz (aporte del grupo)

> Exigidas por la práctica del docente: por cada frontera A→B se diseñan 3 fallas. **Frontera:** `AssetCheckoutController` (Activos) → `Asset::checkOut()` + `User`/`Statuslabel`/`Actionlog`. Endpoint: `POST hardware/{assetId}/checkout`.

| ID | Tipo | Entrada inyectada | Resultado esperado |
|----|------|-------------------|--------------------|
| FI-01 | **Sintáctica** | Falta `assigned_user`; `status_id` con texto no numérico | Errores de validación; activo sin asignar |
| FI-02 | **Semántica** | Valores legales pero ilógicos: `expected_checkin` anterior a `checkout_at` | Rechazo por validación de fecha; sin asignación |
| FI-03 | **Resiliencia/estado** | Segundo checkout sobre un activo ya asignado (colisión) | Rechazo; sin doble asignación ni doble bitácora |

Cada falla que revele un defecto se documenta con la **plantilla de Reporte de Incidente** (Resultado Esperado vs Resultado Real) y se registra como GitHub Issue.

### 4.2 Casos de ejecución (formato del grupo)

> Formato: **#CP · Archivo de Prueba · Endpoint interceptado · Descripción de la Entrada · Resultado Esperado · Resultado Real**. `Resultado Real` se completa en la ejecución del Hito 3. Endpoints verificados en `routes/`.

| #CP | Archivo de Prueba | Endpoint interceptado | Descripción de la Entrada | Resultado Esperado | Resultado Real |
|-----|-------------------|-----------------------|---------------------------|--------------------|----------------|
| CP-01 | `Checkouts/Ui/AssetCheckoutTest.php` | `POST hardware/{assetId}/checkout` | Activo disponible + usuario + status deployable | 302; activo asignado; log `checkout` | ⟦pendiente⟧ |
| CP-02 | `Checkins/Ui/AssetCheckinTest.php` | `POST hardware/{assetId}/checkin` | Activo asignado | 302; `assigned_to` NULL; `location_id`=RTD; log `checkin` | ⟦pendiente⟧ |
| CP-03 | `Checkouts/Ui/LicenseCheckoutTest.php` | `POST licenses/{licenseId}/checkout/{seatId?}` | Licencia con asiento libre + usuario | Asiento asignado; disponibles −1 | ⟦pendiente⟧ |
| CP-04 | `Checkins/Ui/LicenseCheckinTest.php` | `POST licenses/{licenseId}/checkin/{backto?}` | Asiento asignado | Asiento liberado; disponibles +1 | ⟦pendiente⟧ |
| CP-05 | `Checkouts/Ui/ConsumableCheckoutTest.php` | `POST consumables/{consumablesID}/checkout` | Consumible con stock + usuario | Stock −cantidad; log | ⟦pendiente⟧ |
| CP-06 | `Checkouts/Ui/AccessoryCheckoutTest.php` | `POST accessories/{accessory}/checkout` | Accesorio con unidades + usuario + qty | Unidades −qty; fila en `accessories_checkout` | ⟦pendiente⟧ |
| CP-07 | `Checkins/Ui/AccessoryCheckinTest.php` | `POST accessories/{accessoryID}/checkin` | Accesorio entregado | Unidad devuelta; disponibles +1 | ⟦pendiente⟧ |
| CP-08 | `Checkouts/Ui/ComponentsCheckoutTest.php` | `POST components/{componentID}/checkout` | Componente + activo destino | Cantidad asignada al activo | ⟦pendiente⟧ |
| CP-09 | `Assets/Api/*` | `POST api/v1/hardware/{asset}/checkout` | Checkout vía API con token | JSON `status=success`; Transformer esperado | ⟦pendiente⟧ |
| CP-FI-01 | `Integracion/AssetCheckoutInterfaceTest.php` | `POST hardware/{assetId}/checkout` | Sintáctica: falta destino; status no numérico | Errores de validación; sin asignación | ⟦pendiente⟧ |
| CP-FI-02 | `Integracion/AssetCheckoutInterfaceTest.php` | `POST hardware/{assetId}/checkout` | Semántica: `expected_checkin` < `checkout_at` | Rechazo; sin asignación | ⟦pendiente⟧ |
| CP-FI-03 | `Integracion/AssetCheckoutInterfaceTest.php` | `POST hardware/{assetId}/checkout` | Estado: segundo checkout sobre activo asignado | Rechazo; sin doble asignación | ⟦pendiente⟧ |
| CP-11 | `Integracion/FmcsCrossCompanyTest.php` | `POST hardware/{assetId}/checkout` | FMCS ON; activo empresa A → usuario empresa B | Rechazo (bloqueo cross-company) | ⟦pendiente⟧ |
| CP-12 | `Integracion/LicenseSeatExhaustionTest.php` | `POST licenses/{licenseId}/checkout` | Licencia con 0 asientos libres | Rechazo; sin asignación | ⟦pendiente⟧ |

---

## 5. Entorno y dependencias

### 5.1 Entorno común del grupo (mismas condiciones para todos)

| Elemento | Configuración |
|----------|---------------|
| PHP | 8.2 / 8.3 / 8.4 (matriz del CI) |
| Base de datos | `sqlite_testing` (`:memory:`), activada por `.env.testing` (`DB_CONNECTION=sqlite_testing`) |
| Driver de aislamiento | `RefreshDatabase` |
| Drivers de servicios | `array` (cache/session/mail), `sync` (queue) — fijados en `phpunit.xml` |
| Extensiones | mbstring, pdo_sqlite, sqlite3, bcmath, gd, intl, zip, curl, fileinfo, iconv, json |
| CI (fuente de verdad) | Workflows `tests-sqlite.yml`, `tests-mysql.yml`, `tests-postgres.yml`, `tests-unit-coverage.yml` |

### 5.2 Ejecución recomendada — contenedor Docker (Opción A)

> Para asegurar **paridad total** entre integrantes (mismo PHP, extensiones y BD), la ejecución oficial del grupo es vía un **runner Docker efímero** (`docker-compose.test.yml`). No requiere levantar la app: se autodestruye al terminar. Tiene **dos variantes**:

| Variante | BD | Cuándo usarla | Comando (`run --rm <servicio>`) |
|----------|----|--------------|--------------------------------|
| `test` | SQLite `:memory:` | Día a día (rápida). Cubre ~99.7 % | `... run --rm test` |
| **`test-mysql`** | **MariaDB 11.4.7** (efímera, `tmpfs`) | **Corrida oficial 100 % de dialecto** (igual que producción/CI) | `... run --rm test-mysql` |

**Comandos (desde la raíz del repo, con Docker Desktop abierto):**
```bash
# Rápido (SQLite)
docker compose -f trabajoLibelula/HITO-3/Integracion/docker-compose.test.yml run --rm test
# Oficial (MariaDB, paridad con producción)
docker compose -f trabajoLibelula/HITO-3/Integracion/docker-compose.test.yml run --rm test-mysql
# Apagar la BD efímera de la variante MySQL al terminar
docker compose -f trabajoLibelula/HITO-3/Integracion/docker-compose.test.yml down
```
Atajo Windows: `\trabajoLibelula\HITO-3\Integracion\correr-tests.ps1`. Detalle y FAQ: `README-ENTORNO-DOCKER.md`.

**Alternativa local (Opción B, Herd):**
```bash
php -d memory_limit=-1 artisan test --testsuite=Feature      # suite completa
php artisan test tests/Feature/Checkouts                      # por subsistema
```

> **Incidencia de memoria (resuelta):** el error de "memoria insuficiente" **no** proviene de SQLite ni del hardware, sino del `memory_limit` de PHP (128M por defecto) al correr ~1509 métodos en un solo proceso. El fix definitivo es fijar `memory_limit=-1` en el **`php.ini`** (no basta `php -d`, porque `artisan test` lanza PHPUnit en un subproceso). El runner Docker ya lo trae fijado.

### 5.3 Verificación del entorno (parte del criterio de entrada)

> Solo se confirma que el **entorno de ejecución** está operativo. Los **resultados de ejecución, defectos e incidencias NO van en este Plan**: se documentan en el **Informe de Integración** (Test Completion Report, ISO 29119-3).

- ✅ Runner Docker operativo en ambas variantes: `test` (SQLite) y `test-mysql` (MariaDB). La imagen construye y ejecuta `--testsuite=Feature`.
- ✅ Incidencia de memoria resuelta (`memory_limit=-1` fijado en el `php.ini` de la imagen).
- ✅ La variante **`test-mysql`** elimina las diferencias de dialecto SQLite (mitiga el riesgo **RI-03**) → es la recomendada para la **corrida oficial**.
- 📄 **Resultados de la corrida de verificación:** ver `HITO-3/Integracion/Evidencias/RESULTADO-CORRIDA-DOCKER-Feature.md` y el **[Informe de Integración](Informe-de-Pruebas-de-Integracion)** (v1.2, ejecución completa: 24 casos del aporte, 24/24 en SQLite · 19 + 5 incomplete en MariaDB).

---

## 6. Criterios de entrada y salida

### Entrada
- [ ] Suite `Unit` estable (Hito 2 cerrado).
- [ ] Factories de los módulos integrados verificadas.
- [ ] `.env.testing` y conexión `sqlite_testing` operativas.

### Salida (a verificar en Hito 3)
- [ ] 100 % de los flujos INT-01 a INT-10 (heredados) ejecutados y documentados.
- [ ] Tests **nuevos del grupo** creados y ejecutados: FI-01/02/03 e INT-11/12/13.
- [ ] Refuerzos ejecutados: FMCS cross-company (INT-07) y agotamiento de asientos (INT-04).
- [ ] Cero FAIL al cierre (o defectos registrados con Reporte de Incidente).
- [ ] Defectos de integración registrados en GitHub Issues.
- [ ] Tabla §4.2 con `Resultado Real` completa.
- [ ] Resultados documentados en el informe de integración (Hito 3).

---

## 7. Riesgos

| ID | Riesgo | Mitigación |
|----|--------|------------|
| RI-01 | Acoplamiento entre módulos dificulta aislar la causa de un fallo | Integración incremental por subsistema |
| RI-02 | Dependencia de `Setting` (singleton) en flujos | Inicializar settings con los traits de soporte |
| RI-03 | Diferencias de comportamiento entre SQLite y MySQL/PostgreSQL | Ejecutar la matriz de los tres motores en CI |
| RI-04 | Datos compartidos entre pruebas | `RefreshDatabase` por prueba |
| RI-05 | "Memoria insuficiente" al correr toda la suite | Ejecutar con `memory_limit=-1` (ver §5.2); no es limitación de SQLite |

---

## 8. Trazabilidad

Los flujos INT-XX se vinculan a los requisitos funcionales (RF-XX) y a los casos funcionales (CPF-XX) en la [Matriz de Trazabilidad](Matriz-de-Trazabilidad).

---

## 9. Historial de cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 2026-06-12 | Plan inicial (Hito 2). |
| 1.1 | 2026-07-04 | Cifra corregida (1509 métodos); §2.4 matriz heredado/aporte; §3 terminología Modelo-V (Small/Bottom-Up/mocks); §4.1 fallas de interfaz; §4.2 casos en formato del grupo; §5 entorno común + fix de memoria; flujos INT-11/12/13; criterios de salida y riesgo RI-05. |
| 1.2 | 2026-07-04 | Añadida variante Docker `test-mysql` (MariaDB) en §5.2. **Separación Plan/Informe:** el §5.3 deja de contener resultados de ejecución (movidos al Informe/evidencia) y pasa a ser verificación de entorno. Los resultados y defectos se reportan en el Informe de Integración. |
| 1.3 | 2026-07-08 | **Ejecución del Hito 3 completada.** Los archivos de test del aporte (§4.2) fueron creados y ejecutados (se retira la etiqueta "a crear"): FI-01/02/03, CPF-08, INT-07 (FMCS), INT-11/12/13 → 24 casos. Resultados en el **Informe v1.2**. FI-02 halló el defecto del sistema INC-02 (corregido). Plan cubierto al 100 %. |

---

*Fin del documento — Plan de Pruebas de Integración (ejecución en Hito 3).*

Informe-de-Pruebas-de-Integracion.md
# Informe de Pruebas de Integración

> **Test Completion Report** conforme a **ISO/IEC/IEEE 29119-3**. Reporta la **ejecución** de las pruebas de integración planificadas en el [Plan de Pruebas de Integración](Plan-de-Pruebas-de-Integracion). El Plan planifica; este Informe reporta resultados, defectos y métricas.

| Campo | Detalle |
|-------|---------|
| **Documento** | Informe de Pruebas de Integración — Snipe-IT |
| **Versión** | 1.2 |
| **Hito / Sprint** | Hito 3 (ejecución) — **cerrado** |
| **Nivel de prueba** | Integración (componentes e interfaces) — alcance *Small* |
| **Herramienta** | PHPUnit (suite `Feature`) — rol de Supertest en el stack PHP/Laravel |
| **Entorno** | Runner Docker (`docker-compose.test.yml`): SQLite `:memory:` y MariaDB 11.4.7 |
| **Fecha de ejecución** | 2026-07-04 (suite heredada) · 2026-07-05 (FI-01/FI-02) · 2026-07-08 (FI-03, CPF-08, INT-07/11/12/13) |
| **Estándar** | ISO/IEC/IEEE 29119-3 (Test Completion Report) |

---

## 1. Resumen ejecutivo

Se ejecutó la **suite de integración** de Snipe-IT (`tests/Feature`, nivel integración/funcional HTTP) en un **entorno Docker reproducible**. De **1653 casos efectivos**, **1649 resultaron PASS** en SQLite. Los **4 fallos** se analizaron y clasificaron por causa raíz:

- **3 fallos = diferencias de dialecto SQL** (SQLite no soporta `HAVING` sobre alias no agregado). **Pasan en MariaDB** (BD de producción). No son defectos funcionales → confirman el riesgo **RI-03** del Plan.
- **1 fallo = defecto en un test del propio grupo** (aserción incompatible con un evento falseado). **Corregido**; verificado verde en SQLite y MariaDB.

**Veredicto global: la integración entre subsistemas es correcta.** Tras el fix y usando la variante MariaDB, **no quedan fallos reales**. Se detectó y documentó **1 incidente** (defecto de prueba, resuelto).

**Actualización v1.1 (2026-07-05):** se implementaron y ejecutaron los casos de **inyección de fallas de interfaz FI-01 y FI-02** (aporte propio, `tests/Feature/Integracion/AssetCheckoutInterfaceTest.php`, 4 métodos). **FI-02 reveló un defecto real del sistema (INC-02):** Snipe-IT aceptaba un checkout con fecha esperada de devolución anterior a la fecha de entrega. Se corrigió con una regla de validación y se verificó con una regresión de 140 tests sin fallos (§7).

**Cierre v1.2 (2026-07-08): pruebas de integración COMPLETADAS.** Se implementó y ejecutó el resto del aporte propio en `tests/Feature/Integracion/`: **FI-03** (resiliencia/doble checkout), **CPF-08** (agotamiento de asientos de licencia), **INT-07** (FMCS cross-company), **INT-11** (CustomFields ↔ Asset), **INT-12** (Depreciación) e **INT-13** (StatusLabel ↔ disponibilidad). La carpeta suma **24 casos**: **24/24 PASS en SQLite** y **19 PASS + 5 incomplete en MariaDB** (los 5 de campos personalizados se omiten por diseño en MySQL, como en la suite original). El plan de integración queda **cubierto al 100 %**.

---

## 2. Base de la prueba

- **Plan de referencia:** [Plan de Pruebas de Integración](Plan-de-Pruebas-de-Integracion) v1.2.
- **Trazabilidad:** los flujos INT-XX se vinculan a los RF-XX y CPF-XX en la [Matriz de Trazabilidad](Matriz-de-Trazabilidad).
- **Suite base heredada:** el proyecto original ya incluye **292 archivos / 1509 métodos** en `tests/Feature/` (nivel integración). Este Informe documenta su **ejecución**, la **clasificación de fallos** y el **aporte del grupo**.

---

## 3. Alcance ejecutado

| Flujo | Descripción | Estado de ejecución |
|-------|-------------|---------------------|
| INT-01…INT-10 | Flujos de integración heredados (checkout/checkin de activos, licencias, accesorios, consumibles, componentes; aceptación; FMCS; autorización; contrato API; requestable) | ✅ Ejecutados en la corrida completa |
| INT-04 (aporte) | Asiento de licencia asignado en checkout — test del grupo | ✅ Ejecutado y **corregido** |
| FI-01/FI-02 (aporte) | Inyección de fallas de interfaz sintáctica y semántica — `Integracion/AssetCheckoutInterfaceTest.php` | ✅ **Ejecutados** (2026-07-05) — FI-02 detectó el defecto **INC-02**, corregido y verificado |
| FI-03 (aporte) | Inyección de falla de resiliencia/estado (doble checkout sobre activo ya asignado) — `Integracion/AssetCheckoutInterfaceTest.php` | ✅ **Ejecutado** (2026-07-08) — rechazo con `error`, sin doble asignación; verde en SQLite y MariaDB |
| INT-11 (aporte) | CustomFields ↔ Asset (validación dinámica) — `Integracion/CustomFieldAssetTest.php` (merge #42) | ✅ **Ejecutado** — 5 casos verdes en SQLite; en MariaDB se **omiten por diseño** (`markIncompleteIfMySQL`, convención de la propia suite de Snipe-IT: los campos personalizados alteran la tabla y no operan con MySQL+RefreshDatabase). No es defecto |
| INT-12 (aporte) | Depreciación ↔ AssetModel ↔ Asset (valor depreciado lineal) — `Integracion/DepreciacionIntegracionTest.php` | ✅ **Ejecutado** (2026-07-08) — 3 casos verdes en SQLite y MariaDB |
| INT-13 (aporte) | StatusLabel ↔ disponibilidad (`availableForCheckout()`, RF-08) — `Integracion/StatusLabelDisponibilidadTest.php` (merge #42) | ✅ **Ejecutado** — 8 casos verdes en SQLite y MariaDB |
| CPF-08 (aporte) | Agotamiento de asientos de licencia — `Integracion/LicenseSeatExhaustionTest.php` | ✅ **Ejecutado** (2026-07-08) — rechazo sin sobre-asignación; verde en SQLite y MariaDB |
| INT-07 (aporte) | FMCS: checkout cruzado entre empresas — `Integracion/FmcsCrossCompanyTest.php` | ✅ **Ejecutado** (2026-07-08) — bloquea entre empresas distintas y permite dentro de la misma; verde en SQLite y MariaDB |

> **Corrida oficial de la carpeta `tests/Feature/Integracion` en MariaDB (2026-07-08):** **19 passed, 5 incomplete** (los 5 incompletos = CustomFields, omitidos por diseño en MySQL). En SQLite pasan los 24 casos. Aporte propio del grupo: FI-01/02/03, INT-07, INT-11, INT-12, INT-13, CPF-08.

---

## 4. Herramientas y entorno (justificación por stack)

El laboratorio del docente usa **Supertest/Postman (Node)**, pero permite elegir la herramienta **según el stack**. Snipe-IT es **PHP 8.2+/Laravel 12**; el rol de Supertest (pruebas de integración HTTP por código, versionadas en el repo) lo cumple la **suite `Feature` de PHPUnit** (`$this->post(route(...))`, factories, `RefreshDatabase`). Los servicios externos se sustituyen con **mocks/fakes** de Laravel (`Mail::fake()`, `Notification::fake()`, `Event::fake()`).

**Entorno de ejecución — runner Docker** (`trabajoLibelula/HITO-3/Integracion/docker-compose.test.yml`):

| Variante | BD | Uso |
|----------|----|----|
| `test` | SQLite `:memory:` | Rápida (día a día) |
| `test-mysql` | MariaDB 11.4.7 (efímera, `tmpfs`) | **Oficial** (paridad con producción/CI) |

- `memory_limit=-1` fijado en el `php.ini` de la imagen (resuelve la incidencia de "memoria insuficiente" al correr ~1509 métodos; ver Anexo B).
- Reproduce el entorno del CI (`tests-sqlite.yml`, `tests-mysql.yml`, `tests-postgres.yml`).

---

## 5. Estrategia aplicada

- **Alcance:** integración *Small* (interfaces entre subsistemas internos: ruta → controlador → modelo → BD → policy → transformer).
- **Estrategia:** **Bottom-Up** — las **factories** actúan como *drivers* de datos que disparan el flujo; los servicios externos (correo, notificaciones, eventos) se sustituyen con **mocks/fakes**.
- **Aislamiento:** `RefreshDatabase` (estado limpio por prueba).
- **Se evita Big Bang:** ejecución incremental por subsistema.

---

## 6. Resultados de ejecución

**Corrida completa `--testsuite=Feature` en el runner Docker (2026-07-04):**

| BD | Passed | Failed | Duración |
|----|-------:|-------:|---------:|
| SQLite `:memory:` | **1649** | 4 | ~32 min |
| MariaDB (`test-mysql`) | +3 recuperados de los 4 | — | — |

**Casos en formato del grupo (extracto — heredados ejecutados):**

| #CP | Archivo de Prueba | Endpoint interceptado | Entrada | Esperado | Real |
|-----|-------------------|-----------------------|---------|----------|------|
| CP-01 | `Checkouts/Ui/AssetCheckoutTest.php` | `POST hardware/{assetId}/checkout` | Activo disponible + usuario | Activo asignado; evento/log de checkout | ✅ PASS |
| CP-02 | `Checkins/Ui/AssetCheckinTest.php` | `POST hardware/{assetId}/checkin` | Activo asignado | `assigned_to` NULL; ubicación RTD | ✅ PASS |
| CP-03 | `Checkouts/Ui/LicenseCheckoutTest.php` | `POST licenses/{licenseId}/checkout` | Asiento libre + usuario | Disponibles −1 | ✅ PASS |
| CP-06 | `Checkouts/Ui/AccessoryCheckoutTest.php` | `POST accessories/{accessory}/checkout` | Accesorio + usuario + qty | Unidades −qty | ✅ PASS |
| CP-INT04 | `Checkouts/Api/AssetCheckoutTest.php` | `POST api/v1/hardware/{asset}/checkout` | Activo con asiento de licencia → usuario | Activo y asiento coherentes; evento de checkout | ✅ PASS (tras fix) |

**Casos nuevos del grupo — inyección de fallas de interfaz (2026-07-05, autor: Jeanpiero):**

| #CP | Archivo de Prueba | Endpoint interceptado | Entrada (falla inyectada) | Esperado | Real |
|-----|-------------------|-----------------------|---------------------------|----------|------|
| CP-FI-01a | `Integracion/AssetCheckoutInterfaceTest.php` | `POST hardware/{assetId}/checkout` | Sintáctica: `checkout_to_type=user` **sin** `assigned_user` | Error de validación; activo sin asignar | ✅ PASS |
| CP-FI-01b | `Integracion/AssetCheckoutInterfaceTest.php` | `POST hardware/{assetId}/checkout` | Sintáctica: `status_id` no numérico (petición manipulada) | Error de validación; estado del activo intacto | ✅ PASS |
| CP-FI-02 | `Integracion/AssetCheckoutInterfaceTest.php` | `POST hardware/{assetId}/checkout` | Semántica: `expected_checkin` **anterior** a `checkout_at` | Rechazo por validación de fecha; sin asignación | ⛔ FAIL 1.ª corrida → **INC-02** → ✅ PASS tras fix |
| CP-FI-02-API | `Integracion/AssetCheckoutInterfaceTest.php` | `POST api/v1/hardware/{asset}/checkout` | La misma falla semántica por la capa REST | `status=error`; sin asignación | ⛔ FAIL 1.ª corrida (respondía `success`) → ✅ PASS tras fix |

**Casos nuevos del grupo — resiliencia y refuerzos (2026-07-08):**

| #CP | Archivo de Prueba | Endpoint / Frontera | Entrada | Esperado | Real |
|-----|-------------------|---------------------|---------|----------|------|
| CP-FI-03 | `Integracion/AssetCheckoutInterfaceTest.php` | `POST hardware/{assetId}/checkout` | Resiliencia/estado: 2.º checkout sobre activo ya asignado | Rechazo (`error`); sin doble asignación | ✅ PASS |
| CP-08 | `Integracion/LicenseSeatExhaustionTest.php` | `POST licenses/{licenseId}/checkout` | Licencia con 0 asientos libres | Rechazo; sin sobre-asignación | ✅ PASS |
| CP-INT07a | `Integracion/FmcsCrossCompanyTest.php` | `POST hardware/{assetId}/checkout` | FMCS ON; activo empresa A → usuario empresa B | Rechazo; activo sin asignar | ✅ PASS |
| CP-INT07b | `Integracion/FmcsCrossCompanyTest.php` | `POST hardware/{assetId}/checkout` | FMCS ON; activo y usuario de la MISMA empresa | Checkout procede | ✅ PASS |
| CP-INT11 | `Integracion/CustomFieldAssetTest.php` | `POST hardware` (store) | Campo personalizado válido/ inválido/ requerido omitido | Persistencia o rechazo según regla | ✅ PASS (SQLite); omitido en MySQL por diseño |
| CP-INT12 | `Integracion/DepreciacionIntegracionTest.php` | `Asset::getLinearDepreciatedValue()` | Costo + fecha compra + depreciación (vía modelo) | Valor depreciado coherente (0…costo, monótono) | ✅ PASS |
| CP-INT13 | `Integracion/StatusLabelDisponibilidadTest.php` | `availableForCheckout()` / `POST .../checkout` | Estados deployable / pending / archived / undeployable | Elegible solo si deployable | ✅ PASS |

> La tabla completa de casos y su mapeo a endpoints está en el Plan §4.2. La evidencia de la corrida está en `HITO-3/Integracion/Evidencias/RESULTADO-CORRIDA-DOCKER-Feature.md`.

**Matriz heredado vs aporte del grupo (síntesis):**

| | Heredado (proyecto original) | Aporte del grupo (Hito 3) |
|--|------------------------------|---------------------------|
| Flujos | INT-01…INT-10 (292 archivos / 1509 métodos) | Ejecución + documentación + entorno Docker reproducible |
| Tests propios | — | **Suite `tests/Feature/Integracion/` completa (24 casos):** FI-01/02/03, CPF-08, INT-07, INT-11, INT-12, INT-13 + corrección del test heredado de asientos de licencia |
| Análisis | — | Clasificación de 4 fallos (3 dialecto + 1 defecto de prueba) · **1 defecto del sistema encontrado y corregido (INC-02)** |
| Cobertura de aporte | — | ✅ **Completo** — todos los flujos nuevos diseñados en el Plan fueron implementados y ejecutados |

---

## 7. Defectos e incidencias

### Incidente INC-01 — Aserción de `action_log` incompatible con evento falseado (RESUELTO)

| Campo | Contenido |
|-------|-----------|
| **ID** | INC-01 |
| **Test** | `Checkouts/Api/AssetCheckoutTest::test_license_seats_are_assigned_to_user_upon_checkout` (autoría del grupo, commit `acb91d61`) |
| **Frontera (A→B)** | API de Activos → `Asset::checkOut()` + `LogListener` (bitácora) |
| **Entrada** | `POST api/v1/hardware/{asset}/checkout` con `checkout_to_type=user` |
| **Resultado ESPERADO (del test)** | Fila en `action_logs` con `action_type=checkout`, target=usuario, item=activo |
| **Resultado REAL** | La fila no existe: el `setUp()` de la clase hace `Event::fake([CheckoutableCheckedOut::class])`; el log lo escribe `LogListener` al reaccionar a ese evento, que al estar falseado no se dispara |
| **Naturaleza** | **Defecto de la prueba (del grupo)**, no del sistema |
| **Corrección** | Sustituir la aserción del `action_log` por `Event::assertDispatched(CheckoutableCheckedOut::class, …)` (patrón de la propia clase) |
| **Verificación** | ✅ SQLite (aislado) 1 passed · ✅ clase completa 17 passed · ✅ MariaDB 1 passed |
| **Veredicto** | **Resuelto** |

### Incidente INC-02 — El sistema aceptaba una fecha de devolución anterior a la entrega (RESUELTO)

| Campo | Contenido |
|-------|-----------|
| **ID** | INC-02 |
| **Detectado por** | CP-FI-02 — inyección de falla semántica (autoría del grupo, Sprint 3) |
| **Frontera (A→B)** | Capa de control (UI y API) → `AssetCheckoutRequest` (validación) → `Asset::checkOut()` |
| **Entrada** | `POST .../checkout` con `checkout_at=2026-07-10` y `expected_checkin=2026-07-01` (fechas sintácticamente válidas pero cronológicamente incoherentes) |
| **Resultado ESPERADO (del test)** | Rechazo por validación (`expected_checkin` ≥ `checkout_at`); activo sin asignar |
| **Resultado REAL (antes del fix)** | El checkout **se completaba**: la UI redirigía con éxito y la API respondía `status: success`; el activo quedaba asignado con devolución anterior a su entrega |
| **Causa raíz** | `AssetCheckoutRequest` validaba `expected_checkin` solo como `nullable\|date`; ninguna capa (FormRequest, controlador, modelo) comparaba ambas fechas |
| **Alcance** | Checkout web, checkout API (`api.asset.checkout` y por tag) y checkout masivo (todos usan el mismo FormRequest) |
| **Impacto** | Integridad de datos: los reportes "due/overdue for checkin" consumen `expected_checkin` incoherentes |
| **Naturaleza** | **Defecto del sistema** (hallazgo de la inyección de fallas) |
| **Corrección** | Regla condicional `after_or_equal:checkout_at` en `expected_checkin` (`app/Http/Requests/AssetCheckoutRequest.php`), aplicada solo cuando la petición trae `checkout_at` |
| **Verificación** | ✅ CP-FI-02 UI y API en verde tras el fix · ✅ regresión de **140 tests / 488 aserciones** sin fallos sobre las suites que usan el FormRequest |
| **Veredicto** | **Resuelto** |

### Observación OBS-01 — Diferencias de dialecto SQLite (NO defecto)

3 tests (`IndexAccessoryTest`, `IndexAssetModelsTest`, `ImportConsumablesTest`) fallan en SQLite por `SQLSTATE[HY000]: HAVING clause on a non-aggregate query`. **Pasan en MariaDB.** Es una limitación de dialecto de SQLite, no un defecto funcional. **Mitigación:** usar la variante `test-mysql` para la corrida oficial (riesgo RI-03 del Plan).

---

## 8. Métricas

| Métrica | Valor |
|---------|-------|
| Casos ejecutados (Feature) | 1653 efectivos |
| PASS (SQLite) | 1649 (99.76 %) |
| PASS (tras fix + MariaDB) | 1653 (100 % de dialecto/lógica) |
| Defectos de prueba encontrados | 1 (INC-01, resuelto) |
| **Defectos del sistema encontrados** | **1 (INC-02, detectado por CP-FI-02, resuelto)** |
| **Tests nuevos del grupo (`tests/Feature/Integracion/`)** | **24 casos — SQLite: 24/24 PASS · MariaDB: 19 PASS + 5 incomplete (CustomFields, por diseño)** |
| Regresión del fix INC-02 | 140 tests / 488 aserciones — 0 fallos |
| Observaciones de entorno | 1 (OBS-01, dialecto) |
| Aserciones totales (suite heredada) | 6090 |
| Duración corrida completa (heredada) | ~32 min |

---

## 9. Evaluación de criterios de salida (del Plan §6)

| Criterio de salida | Estado |
|--------------------|--------|
| Flujos INT-01…INT-10 ejecutados y documentados | ✅ |
| Cero FAIL al cierre (o defectos registrados) | ✅ (INC-01 e INC-02 resueltos; 3 dialecto documentados) |
| Defectos registrados con Reporte de Incidente | ✅ (INC-01, INC-02) |
| Tests nuevos del grupo: FI-01/02/03, CPF-08, INT-07, INT-11/12/13 | ✅ **Completo** — 24 casos implementados y ejecutados |
| Resultados documentados en el Informe | ✅ (este documento) |

---

## 10. Conclusiones y recomendaciones

1. **La integración entre subsistemas de Snipe-IT es correcta:** 1649/1653 en SQLite y 100 % tras el fix + MariaDB.
2. **Las pruebas unitarias exitosas no bastan:** la corrida reveló un defecto de prueba (INC-01) que solo emerge al ejercitar la pila completa con eventos/listeners reales.
3. **El motor de BD importa (RI-03):** SQLite genera falsos negativos por dialecto; la variante **`test-mysql`** debe ser la **corrida oficial** (paridad con producción/COTS = integración *Large*).
4. **Entorno reproducible logrado:** el runner Docker garantiza mismas condiciones para todo el grupo y resuelve la incidencia de memoria.
5. **La inyección de fallas rinde frutos:** los casos **FI-01/FI-02/FI-03** validaron el manejo de peticiones erróneas, malintencionadas o en colisión de estado en la capa de control, y **FI-02 destapó un defecto real del sistema (INC-02)** — Snipe-IT aceptaba una devolución anterior a la entrega — corregido y verificado con regresión completa. Esto confirma que las suites heredadas, aun siendo amplias, no cubrían la coherencia semántica entre fechas.
6. **Aporte del grupo completado:** se implementaron y ejecutaron los **24 casos** de `tests/Feature/Integracion/` (FI-01/02/03, CPF-08, INT-07 FMCS, INT-11 CustomFields, INT-12 Depreciación, INT-13 StatusLabel), verdes en SQLite y en MariaDB (salvo los de campos personalizados, omitidos por diseño en MySQL como en la suite original). El plan de pruebas de integración queda **cubierto al 100 %**.
7. **Trabajo siguiente (no-código):** publicación en Wiki, cierre de Issues/Project y presentación del Sprint 3; a futuro, integración *Large* (LDAP/SAML/correo real) con dobles de prueba.

---

*(Referencias: Spillner, A., Software Testing Foundations, 5th Ed., 2021; Myers, G., The Art of Software Testing, 3rd Ed., 2012.)*

## Anexo B — Incidencia de memoria (resuelta)

El error "Allowed memory size exhausted" al correr toda la suite se debía al `memory_limit=128M` de PHP, **no** a SQLite ni al hardware. `artisan test` lanza PHPUnit en un **subproceso** que no hereda `php -d memory_limit=-1`; el fix es fijar `memory_limit=-1` en el `php.ini` (como el CI). El runner Docker ya lo trae.

## Anexo C — Evidencias
- `HITO-3/Integracion/Evidencias/RESULTADO-CORRIDA-DOCKER-Feature.md` — corrida completa + análisis de fallos + fix INC-01.
- `HITO-3/Integracion/Evidencias/INVENTARIO-INTEGRACION-tests-Feature.md` — inventario de la suite heredada.
- `HITO-3/Integracion/docker-compose.test.yml`, `Dockerfile.test`, `README-ENTORNO-DOCKER.md` — entorno reproducible.
- `HITO-3/Integracion/Evidencias/RESULTADO-FI01-FI02-InyeccionFallas.md` — resultados FI-01/FI-02, reporte INC-02 y fix (con logs y capturas en `Evidencias/FI-01-FI-02/`).

---

## Historial de cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 2026-07-04 | Informe inicial: ejecución de la suite de integración en Docker, clasificación de 4 fallos (3 dialecto + INC-01 resuelto), matriz heredado/aporte, métricas, cuestionario. |
| 1.1 | 2026-07-05 | Resultado Real de FI-01/FI-02 (inyección de fallas de interfaz, `AssetCheckoutInterfaceTest.php`); reporte de incidente **INC-02** (defecto del sistema: `expected_checkin` anterior a `checkout_at` aceptado) con fix verificado y regresión de 140 tests. Autor: Jeanpiero. |
| 1.2 | 2026-07-08 | **Cierre de integración:** FI-03, CPF-08, INT-07 (FMCS), INT-11, INT-12, INT-13 implementados y ejecutados (24 casos en `tests/Feature/Integracion/`). Corrida oficial MariaDB 19 PASS + 5 incomplete (CustomFields por diseño). Actualizados §3, §6, §8, §9, §10 y matriz. Plan cubierto al 100 %. |

*Fin del documento — Informe de Pruebas de Integración (Hito 3).*

Plan-de-Pruebas-de-Sistema.md
# Plan de Pruebas de Sistema (E2E)

> Conforme a **ISO/IEC/IEEE 29119-3**. Nivel de **Sistema** del Modelo-V: **verificación** del sistema integrado completo contra sus requisitos, ejercitado de extremo a extremo (**E2E**) por la interfaz de usuario sobre el sistema **desplegado**. La ejecución y sus resultados se reportan en el [Informe de Pruebas de Sistema](Informe-de-Pruebas-de-Sistema).

| Campo | Detalle |
|-------|---------|
| **Documento** | Plan de Pruebas de Sistema (E2E) — Snipe-IT |
| **Versión** | 2.0 (refina la v1.0 hacia E2E automatizado + no-funcional basado en riesgo) |
| **Hito / Sprint** | Hito 3 (Sprint 3–4) |
| **Nivel de prueba** | Sistema (E2E, caja negra sobre el sistema desplegado) |
| **Herramienta E2E** | **Laravel Dusk** (navegador real / ChromeDriver) — equivalente en el stack a Cypress/Playwright |
| **Entorno** | App desplegada con **Docker Compose** (staging), MariaDB con datos de prueba |
| **Estándar** | ISO/IEC/IEEE 29119-3 · modelo de calidad **ISO/IEC 25010** |
| **Fecha** | 2026-07-08 |

---

## 1. Introducción y objetivos

Mientras las pruebas **unitarias** aíslan un método y las de **integración** validan las interfaces entre subsistemas por HTTP, las pruebas de **sistema** validan el **producto completo desplegado**, recorriendo **flujos de negocio de punta a punta (E2E)** tal como los ejecuta un usuario real en el navegador. Se verifica la funcionalidad **y** atributos **no funcionales** clave del sistema en ejecución.

**Objetivos:**
1. Verificar los **recorridos E2E** principales (login → crear activo → checkout → checkin → licencia → logout) sobre la aplicación desplegada.
2. Verificar atributos **no funcionales** de alto riesgo (§6): **Seguridad, Rendimiento y Fiabilidad**.
3. Confirmar que el sistema, desplegado vía **CI/CD**, se comporta según lo especificado en un entorno cercano a producción.

> **Distinción con Aceptación:** este plan es **verificación** (¿cumple la especificación?). La **validación** frente a las necesidades del usuario (UAT / criterios de aceptación) se cubre en el *Plan de Pruebas de Aceptación*. Los mismos recorridos E2E pueden reutilizarse allí como criterios de aceptación.

---

## 2. Alcance

### 2.1 En alcance
- **E2E funcional** por la UI: autenticación, gestión de activos (crear, checkout, checkin), licencias y cierre de sesión.
- **No funcional** a nivel sistema: **Seguridad, Rendimiento y Fiabilidad** (justificación en §6).
- Ejecución sobre el **sistema desplegado** (Docker), no sobre `:memory:`.

### 2.2 Fuera de alcance
- Lógica interna de un método (nivel unidad) y contratos internos (nivel integración) — cubiertos en Hitos 2–3.
- Integraciones externas reales (LDAP/SAML/MTA/S3) — se simulan o difieren.
- Compatibilidad multi-navegador exhaustiva y portabilidad (bajo riesgo, §6). La **compatibilidad multi-motor de BD** ya se cubre con la matriz de CI (`tests-mysql/postgres/sqlite.yml`).

---

## 3. Enfoque y herramienta (justificación por stack)

El E2E recorre la app **por el navegador**. Como el stack es **PHP/Laravel**, la herramienta natural es **Laravel Dusk** (controla ChromeDriver, expresa los pasos en código PHP versionado junto a la app y se integra con GitHub Actions). Es el equivalente, para este stack, de **Cypress/Playwright/Selenium**. Igual que en integración (Supertest → PHPUnit `Feature`), **la herramienta depende del stack**.

- **Entorno E2E:** la app se levanta con `docker compose up -d` (staging); Dusk apunta a `APP_URL` y maneja su propia base de datos de prueba.
- **Datos:** seeders/factories para el estado inicial (admin, catálogos) y un dataset de volumen para NF-PERF-02.

---

## 4. Escenarios E2E funcionales

> Cada escenario es un recorrido completo por la UI. Trazan a los requisitos funcionales (RF) ya diseñados en el Hito 2.

| ID | Escenario E2E | Pasos (resumen) | Resultado esperado | RF |
|----|---------------|-----------------|--------------------|----|
| E2E-01 | Login válido | `/login` → credenciales admin → Entrar | Redirige al dashboard; sesión iniciada | RF-09 |
| E2E-02 | Crear activo | Assets → Create → (model, status, tag) → Save | El activo aparece en el listado con su tag | RF-01 |
| E2E-03 | Checkout de activo | Abrir activo → Checkout → destino usuario → Checkout | Ficha muestra "Checked out to"; estado Deployed | RF-02 |
| E2E-04 | Checkin de activo | Abrir activo asignado → Checkin → confirmar | Activo disponible; sin asignación | RF-03 |
| E2E-05 | Crear licencia con N asientos | Licenses → Create → Name+Category+Seats=N → Save | Licencia creada; pestaña Seats con N filas | RF-04 |
| E2E-06 | Logout | Menú usuario → Logout | Redirige a `/login`; sesión cerrada | RF-09 |

*(Estos escenarios refinan los casos SYS-01/SYS-02 de la v1.0 hacia recorridos E2E automatizables.)*

---

## 5. Trazabilidad de niveles (por qué E2E aporta algo distinto)

| Recorrido | Unidad | Integración | **Sistema (E2E)** |
|-----------|:------:|:-----------:|:-----------------:|
| Checkout de activo | Método `checkOut()` | POST `hardware/{id}/checkout` (HTTP) | **El usuario navega y confirma en la UI real desplegada** |

E2E valida lo que los niveles inferiores no pueden: **render de la UI, JavaScript (select2, datatables), sesión/cookies y el sistema realmente desplegado**.

---

## 6. Selección de pruebas NO funcionales y su fundamentación

> **Pregunta:** ¿cuántos atributos no funcionales probar? **Respuesta: 3 características** — **Seguridad, Rendimiento y Fiabilidad** — seleccionadas por **riesgo** (ISO 29119 no exige probarlas todas: se prioriza por *probabilidad × impacto*), sobre el modelo de calidad **ISO/IEC 25010** y por su **observabilidad a nivel de sistema**.

### 6.1 Matriz de riesgo (ISO 25010 × riesgo)

| Característica (ISO 25010) | Probabilidad de fallo | Impacto | Riesgo | Decisión |
|---------------------------|-----------------------|---------|--------|----------|
| **Seguridad** | Media-Alta — auth, permisos, FMCS, multiusuario, datos sensibles, superficie web | **Alto** — fuga/alteración de datos | 🔴 **ALTO** | ✅ **Incluir** |
| **Rendimiento (eficiencia)** | Media — datatables, inventarios grandes, reportes | **Alto** — degrada la UX y el uso real | 🔴 **ALTO** | ✅ **Incluir** |
| **Fiabilidad** | Media — throttling de login configurado, manejo de errores | Medio | 🟠 **MEDIO** | ✅ **Incluir** |
| Usabilidad | Baja-Media — UI madura (AdminLTE) | Bajo-Medio | 🟡 Bajo-Medio | ➖ Se documenta, no se prioriza |
| Compatibilidad | Baja — web estándar; BD ya cubierta por CI | Bajo | 🟢 Bajo | ❌ Fuera |
| Portabilidad | Baja — Docker la resuelve | Bajo | 🟢 Bajo | ❌ Fuera |
| Mantenibilidad | Se valida a nivel **unidad/cobertura** (Hito 2, 85 %) | — | — | ❌ Otro nivel |

### 6.2 Fundamentación (por qué estas tres)

1. **Seguridad — la de mayor impacto.** Snipe-IT gestiona **activos, licencias y datos de usuarios** con control de acceso por **políticas** y **multiempresa (FMCS)**. Un fallo compromete confidencialidad/integridad. El propio proyecto ya prioriza seguridad en su CI (**CodeQL**, **EthicalCheck**), lo que confirma que es un riesgo de primer orden.
2. **Rendimiento — alto impacto en el uso real.** El sistema se apoya en **datatables** y listados que crecen con el inventario; tiempos de respuesta pobres degradan la operación. Es **medible objetivamente** a nivel de sistema.
3. **Fiabilidad — riesgo medio, verificable y relevante.** La app tiene **throttling de login configurable** (`LOGIN_MAX_ATTEMPTS`/`LOGIN_LOCKOUT_DURATION`, RF-09/CPF-12.2) y páginas de error; verificar el bloqueo tras N intentos y el manejo de errores valida la robustez ante uso adverso.

Se **descartan** Compatibilidad y Portabilidad (bajo riesgo: web estándar sobre Docker; además la compatibilidad de BD ya se ejercita en el CI) y **Mantenibilidad** (se evalúa por **cobertura unitaria**, ya lograda en el Hito 2). Esta selección focalizada cumple el principio de **pruebas basadas en riesgo** de ISO 29119: cobertura donde el riesgo lo justifica, sin dispersión.

### 6.3 Casos no funcionales

| ID | Característica | Caso | Método / Umbral | Resultado esperado |
|----|---------------|------|-----------------|--------------------|
| NF-SEC-01 | Seguridad | Acceso a ruta protegida sin sesión (`/hardware`) | Petición HTTP sin autenticar | **302 → `/login`**; no expone datos |
| NF-SEC-02 | Seguridad | Acción sin permiso (usuario limitado) | E2E/HTTP a acción no autorizada | **403** / botón ausente |
| NF-SEC-03 | Seguridad | Logout invalida la sesión | E2E: logout → volver a ruta protegida | Redirige a login (sesión inválida) |
| NF-PERF-01 | Rendimiento | Tiempo de carga de páginas clave (login, dashboard, listado) | Medición HTTP (TTFB) en staging | **< 2 s** por página |
| NF-PERF-02 | Rendimiento | Listado de activos con volumen (≈500 registros) | Medición con dataset sembrado | Respuesta **< 3 s** |
| NF-REL-01 | Fiabilidad | Throttling de login | N+1 intentos fallidos (`LOGIN_MAX_ATTEMPTS`) | **Bloqueo/lockout** tras el umbral |
| NF-REL-02 | Fiabilidad | Manejo de ruta inexistente | GET a URL inexistente | **404 controlado** (sin stacktrace) |

---

## 7. Entorno y dependencias

| Elemento | Configuración |
|----------|---------------|
| Despliegue | `docker compose up -d` (app + MariaDB) → `http://localhost:8000` (staging) |
| Herramienta E2E | Laravel Dusk + ChromeDriver (headless en CI) |
| Datos | Seeders/factories (admin, catálogos; dataset de volumen para NF-PERF-02) |
| CI/CD | GitHub Actions: job E2E que levanta el contenedor y ejecuta Dusk (evidencia del despliegue automatizado) |
| Medición NF | `curl -w` (tiempos/estados), revisión de cabeceras HTTP |

---

## 8. Criterios de entrada y salida

### Entrada
- [ ] App desplegada y accesible en staging (Docker).
- [ ] Dusk instalado (`composer require --dev laravel/dusk`) y ChromeDriver disponible.
- [ ] Usuario admin y catálogos sembrados.

### Salida
- [ ] E2E-01…E2E-06 ejecutados; 0 fallos bloqueantes.
- [ ] NF-SEC/PERF/REL ejecutados; umbrales cumplidos o desviaciones registradas como incidentes.
- [ ] Defectos en GitHub Issues; resultados en el **Informe de Pruebas de Sistema**.

---

## 9. Riesgos

| ID | Riesgo | Mitigación |
|----|--------|------------|
| RS-01 | E2E frágiles ante cambios de UI (selectores) | Selectores estables (`@dusk`, ids), no textos volátiles |
| RS-02 | Dependencia de ChromeDriver/entorno gráfico | Ejecutar headless; fijar versión de Chrome en CI |
| RS-03 | Tiempos de rendimiento dependientes de la máquina | Medir en el entorno CI/staging estándar; reportar percentiles |
| RS-04 | Datos residuales entre corridas | BD de prueba dedicada / reseteo por corrida |

---

## 10. Trazabilidad

Los escenarios **E2E-0X** trazan a los **RF-XX** y a los casos funcionales **CPF-XX** (Matriz de Trazabilidad). Los casos **NF-*** trazan a atributos de **ISO/IEC 25010**.

---

## Anexo A — Esqueleto de un test E2E en Laravel Dusk

```php
// tests/Browser/CheckoutAssetE2ETest.php
class CheckoutAssetE2ETest extends DuskTestCase
{
    public function test_e2e_03_checkout_de_activo_a_usuario(): void
    {
        $this->browse(function (Browser $browser) {
            $browser->visit('/login')
                    ->type('username', 'admin')
                    ->type('password', 'secret')
                    ->press('Login')
                    ->assertPathIs('/')                 // dashboard
                    ->visit('/hardware')                // listado
                    ->clickLink('QA-A-001')             // abrir activo
                    ->clickLink('Checkout')
                    ->select('checkout_to_type', 'user')
                    ->type('assigned_user', 'jperez')
                    ->press('Checkout')
                    ->assertSee('Checked out');         // verificación E2E
        });
    }
}
```

---

## Historial de cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 2026-06-12 | Plan inicial (categorías SYS-01…SYS-07). |
| 2.0 | 2026-07-08 | Refinado a **E2E automatizado (Laravel Dusk)**; selección **no-funcional basada en riesgo** (ISO 25010): 3 características (Seguridad, Rendimiento, Fiabilidad) fundamentadas; escenarios E2E-01…06 y casos NF-*; entorno staging Docker + CI. |

---

*Fin del documento — Plan de Pruebas de Sistema (E2E). Ejecución y resultados en el Informe.*

Informe-de-Pruebas-de-Sistema.md

# Informe de Pruebas de Sistema (E2E)

> **Test Completion Report** conforme a **ISO/IEC/IEEE 29119-3**. Reporta la ejecución del [Plan de Pruebas de Sistema (E2E)](Plan-de-Pruebas-de-Sistema) v2.0 sobre el sistema **desplegado con Docker**. Cubre recorridos **E2E funcionales** y atributos **no funcionales** (Seguridad, Rendimiento, Fiabilidad).

| Campo | Detalle |
|-------|---------|
| **Documento** | Informe de Pruebas de Sistema (E2E) — Snipe-IT |
| **Versión** | 1.2 |
| **Hito / Sprint** | Hito 3 (Sprint 3–4) |
| **Nivel de prueba** | Sistema (E2E + no funcional, caja negra sobre el sistema desplegado) |
| **Herramienta E2E** | Laravel Dusk (recorridos por navegador) · `curl` (mediciones no funcionales HTTP) |
| **Entorno** | App desplegada con Docker Compose — `http://localhost:8000` (staging) |
| **Fecha de ejecución** | 2026-07-08 |
| **Estándar** | ISO/IEC/IEEE 29119-3 · ISO/IEC 25010 |

---

## 1. Resumen ejecutivo

Se verificó el sistema **desplegado** de Snipe-IT a nivel de sistema. Los atributos **no funcionales** HTTP-verificables se ejecutaron con resultados reales:

- **Seguridad:** una ruta protegida sin sesión redirige a login (**302**), y la app expone cabeceras de seguridad (`X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`) con cookie de sesión `httponly` y token CSRF. ✅
- **Rendimiento:** el TTFB de `/login` promedia **≈0.08 s** (umbral < 2 s). ✅
- **Fiabilidad:** una ruta inexistente devuelve **404 controlado** (sin stacktrace). ✅

Los **recorridos E2E funcionales por navegador** (E2E-01…E2E-06) quedan **diseñados y listos para ejecución con Laravel Dusk** (requiere Dusk + ChromeDriver instalados); es el paso de ejecución siguiente.

**Veredicto parcial:** los controles de sistema no funcionales de mayor riesgo (seguridad, rendimiento, fiabilidad) se comportan según lo esperado; no se hallaron defectos en las verificaciones ejecutadas.

---

## 2. Base de la prueba

- **Plan de referencia:** [Plan de Pruebas de Sistema (E2E)](Plan-de-Pruebas-de-Sistema) v2.0.
- **Trazabilidad:** E2E-0X → RF-XX / CPF-XX; NF-* → ISO/IEC 25010 (Matriz de Trazabilidad).
- **Selección no funcional:** 3 características por riesgo (Seguridad, Rendimiento, Fiabilidad) — fundamentación en el Plan §6.

---

## 3. Alcance ejecutado

| Bloque | Estado |
|--------|--------|
| No funcional — Seguridad (NF-SEC-01 + cabeceras) | ✅ Ejecutado (real) |
| No funcional — Rendimiento (NF-PERF-01) | ✅ Ejecutado (real) |
| No funcional — Fiabilidad (NF-REL-02) | ✅ Ejecutado (real) |
| No funcional — NF-SEC-02, NF-PERF-02, NF-REL-01 | 🕗 Pendiente (403 autenticado / dataset de volumen / throttling) |
| E2E funcional — E2E-01…E2E-06 | 🟡 **Implementados** (`tests/Browser/`, Dusk); **infraestructura verificada** (Selenium+Chrome+app+MariaDB levantan y Dusk ejecuta); **corrida en CI aún no verde — en estabilización** (ver §5.4) |

---

## 4. Herramientas y entorno

- **Despliegue:** `docker compose up -d` (app Apache/PHP + MariaDB) → `http://localhost:8000` (staging). La app respondió al primer intento tras el arranque.
- **Mediciones no funcionales:** `curl -w` (estados HTTP, TTFB) y revisión de cabeceras.
- **E2E funcional:** **Laravel Dusk** (navegador real) — herramienta elegida por el stack PHP/Laravel (equivalente de Cypress/Playwright).

---

## 5. Resultados de ejecución

### 5.1 No funcionales (ejecutados — datos reales)

| ID | Característica | Verificación | Resultado esperado | Resultado real | Veredicto |
|----|---------------|--------------|--------------------|----------------|-----------|
| NF-SEC-01 | Seguridad | `GET /hardware` sin sesión | 302 → `/login` | **HTTP 302 → `http://localhost:8000/login`** | ✅ PASS |
| NF-SEC-hdr | Seguridad | Cabeceras de `/login` | Controles presentes | **X-Frame-Options: DENY · nosniff · Referrer-Policy · cookie httponly/samesite · CSRF** | ✅ PASS |
| NF-PERF-01 | Rendimiento | TTFB de `/login` (5 tomas) | < 2 s | **TTFB ≈ 0.077 s (máx 0.082 s)** | ✅ PASS |
| NF-REL-02 | Fiabilidad | Ruta inexistente | 404 controlado | **HTTP 404** | ✅ PASS |

> Evidencia: `HITO-3/Sistema/Evidencias/RESULTADO-NO-FUNCIONALES-HTTP.md`.

### 5.2 No funcionales pendientes

| ID | Característica | Motivo de pendiente |
|----|---------------|---------------------|
| NF-SEC-02 | Seguridad | Requiere sesión de usuario limitado para provocar el 403 |
| NF-PERF-02 | Rendimiento | Requiere sembrar ≈500 activos (dataset de volumen) |
| NF-REL-01 | Fiabilidad | Requiere POST repetidos con CSRF hasta el lockout de login |

### 5.3 E2E funcionales (diseñados — ejecución con Dusk pendiente)

| ID | Escenario E2E | Endpoint/UI | Resultado esperado | Resultado real |
|----|---------------|-------------|--------------------|----------------|
| E2E-01 | Login válido | `/login` → dashboard | Sesión iniciada; redirige a `/` | ⟦pendiente Dusk⟧ |
| E2E-02 | Crear activo | Assets → Create | Activo en el listado | ⟦pendiente Dusk⟧ |
| E2E-03 | Checkout de activo | Asset → Checkout | "Checked out to"; Deployed | ⟦pendiente Dusk⟧ |
| E2E-04 | Checkin de activo | Asset → Checkin | Disponible; sin asignación | ⟦pendiente Dusk⟧ |
| E2E-05 | Crear licencia N asientos | Licenses → Create | N filas en Seats | ⟦pendiente Dusk⟧ |
| E2E-06 | Logout | Menú → Logout | Redirige a `/login` | ⟦pendiente Dusk⟧ |

> Nota: los RF que cubren estos recorridos ya fueron verificados a nivel **funcional (caja negra manual, Hito 2)** e **integración (HTTP, Hito 3)**. El E2E los revalida **por la UI real desplegada**.

### 5.4 Automatización E2E — infraestructura y estado de ejecución (transparencia)

Se implementó la automatización E2E completa con **Laravel Dusk**:

- **Código de pruebas:** `tests/Browser/AuthenticationE2ETest.php` (login/logout, RF-09) y `tests/Browser/AssetE2ETest.php` (activo visible, oferta de checkout).
- **Infraestructura Docker:** `trabajoLibelula/HITO-3/Sistema/docker-compose.e2e.yml` — orquesta **Selenium/Chrome (headless) + app Snipe-IT + MariaDB** en la red interna de Docker (sin exponer puertos del host).
- **CI:** workflow `.github/workflows/e2e-dusk.yml` que ejecuta ese stack en un runner **Linux** de GitHub Actions.

**Estado de ejecución (honesto):**

| Aspecto | Estado |
|---------|--------|
| Stack E2E levanta (Selenium+Chrome+app+MariaDB) | ✅ Verificado |
| Dusk ejecuta y conecta al navegador (sesiones Chrome) | ✅ Verificado |
| Migraciones + seed de settings en la BD de prueba | ✅ Verificado |
| **Corrida E2E en verde (aserciones)** | ❌ **Aún no verde** — la corrida en **CI** (`e2e-dusk.yml`) **falló** (2026-07-08); requiere estabilización |

> **Estado real (transparente):** los E2E **no están en verde todavía**. En **local (Windows)** la app servida sobre el *bind-mount* de Docker rechaza conexiones del navegador (`net::ERR_CONNECTION_REFUSED`) — limitación del FS de Docker en Windows. Se trasladó la ejecución a **CI Linux** (`e2e-dusk.yml`), donde ese problema no aplica, pero la **primera corrida en CI falló** y requiere **estabilización** (probables ajustes de tiempos de arranque de la app, esperas del navegador y selectores `select2` del checkout). Lo **verificado** es la infraestructura (el stack levanta y **Dusk ejecuta** contra Chrome); la **corrida verde queda como trabajo pendiente**. No se reportan E2E como aprobados.

---

## 6. Defectos y observaciones

- **Sin defectos** en las verificaciones ejecutadas (NF-SEC, NF-PERF, NF-REL).
- **OBS-SIS-01:** el TTFB medido (~0.08 s) corresponde a la página `/login` con la app recién iniciada y sin carga concurrente; los umbrales de NF-PERF-02 (listado con volumen) deben medirse con el dataset sembrado para ser representativos.

---

## 7. Métricas

| Métrica | Valor |
|---------|-------|
| Casos no funcionales ejecutados | 4 (NF-SEC-01, NF-SEC-hdr, NF-PERF-01, NF-REL-02) |
| No funcionales PASS | 4 / 4 (100 %) |
| TTFB medio `/login` | ≈ 0.077 s |
| Defectos de sistema | 0 |
| E2E funcionales implementados (Dusk) | 2 archivos / 5 casos — infra verificada; corrida verde en CI (pendiente) |
| No funcionales pendientes | 3 |

---

## 8. Evaluación de criterios de salida (del Plan §8)

| Criterio | Estado |
|----------|--------|
| App desplegada y accesible (Docker) | ✅ Verificado |
| NF de Seguridad/Rendimiento/Fiabilidad ejecutadas | 🟡 Parcial — HTTP-verificables ✅; faltan NF-SEC-02, NF-PERF-02, NF-REL-01 |
| E2E-01…E2E-06 implementados y con infraestructura funcionando | ✅ (código + Docker Selenium/Chrome + workflow CI) |
| E2E-01…E2E-06 corrida verde | ❌ Aún no — CI (`e2e-dusk.yml`) falló el 2026-07-08; en estabilización (local bloqueado por el FS de Docker en Windows) |
| Defectos registrados | ✅ (0 defectos; 1 observación) |
| Resultados documentados en el Informe | ✅ (este documento) |

---

## 9. Conclusiones y recomendaciones

1. **El sistema desplegado cumple los controles no funcionales de mayor riesgo verificados:** protege rutas sin sesión (302), presenta cabeceras de seguridad correctas, responde rápido (TTFB ~0.08 s) y maneja errores (404) de forma controlada.
2. **Selección no funcional fundamentada:** se probaron **3 características por riesgo** (Seguridad, Rendimiento, Fiabilidad, ISO 25010), no todas — coherente con pruebas basadas en riesgo de ISO 29119.
3. **Automatización E2E implementada; corrida verde aún pendiente.** Se implementaron los E2E con **Laravel Dusk** y su infraestructura Docker (Selenium/Chrome + app + MariaDB), verificando que el stack levanta y Dusk ejecuta. La ejecución se trasladó a un workflow de **CI Linux** (`e2e-dusk.yml`) porque el *bind-mount* de Docker en Windows impide servir la app de forma fiable al navegador (`ERR_CONNECTION_REFUSED`). La **primera corrida en CI falló** y los E2E **quedan en estabilización** (ajuste de esperas/selectores). Se reporta con transparencia: **no se dan por aprobados**. El valor entregado es la **automatización lista para estabilizar** y la evidencia de que el pipeline E2E existe en DevOps.
4. **Trabajo siguiente:** completar NF-SEC-02, NF-PERF-02, NF-REL-01 (403 autenticado, dataset de volumen, throttling) y consolidar los recorridos de checkout E2E (refinar los selectores `select2`).
5. **Reutilización en Aceptación:** los recorridos E2E pueden reformularse como criterios de aceptación (UAT) en el *Informe de Pruebas de Aceptación*.

---

## Anexo — Evidencias y artefactos
- `HITO-3/Sistema/Evidencias/RESULTADO-NO-FUNCIONALES-HTTP.md` — mediciones reales (seguridad, rendimiento, fiabilidad) con comandos de reproducción.
- `tests/Browser/AuthenticationE2ETest.php`, `tests/Browser/AssetE2ETest.php` — pruebas E2E (Laravel Dusk).
- `trabajoLibelula/HITO-3/Sistema/docker-compose.e2e.yml` — stack E2E (Selenium/Chrome + app + MariaDB).
- `.github/workflows/e2e-dusk.yml` — ejecución de los E2E en CI (Linux).
- `trabajoLibelula/HITO-3/Sistema/GUIA-E2E-DOCKER.md` — guía de uso.
- Plan de referencia: `documentacionWiki/Plan-de-Pruebas-de-Sistema.md` (v2.0).

---

## Historial de cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 2026-07-08 | Informe inicial: ejecución de no funcionales HTTP (NF-SEC/PERF/REL, 4/4 PASS con datos reales sobre la app desplegada); E2E funcionales diseñados y pendientes de ejecución con Dusk; métricas y criterios de salida. |
| 1.1 | 2026-07-08 | Automatización E2E implementada (Laravel Dusk) + infraestructura Docker (Selenium/Chrome) + workflow CI `e2e-dusk.yml`. §5.4 con el **estado de ejecución transparente**: stack y Dusk verificados; **corrida verde pendiente en CI Linux** (el bind-mount de Docker en Windows impide la corrida local). Sin inflar resultados. |
| 1.2 | 2026-07-08 | Corregido tras el resultado real: la **primera corrida E2E en CI falló**; se marca como **"aún no verde / en estabilización"** en §3, §5.4, §8 y §9 (sin reportar E2E como aprobados). Las pruebas no funcionales de sistema permanecen ejecutadas y verdes (4/4). |

*Fin del documento — Informe de Pruebas de Sistema (E2E).*

Plan-de-Pruebas-de-Aceptacion.md
# Plan de Pruebas de Aceptación

> Conforme a ISO/IEC/IEEE 29119-3. Corresponde al **Hito 3 / Sprint 3-4**.

| Campo | Detalle |
|-------|---------|
| **Documento** | Plan de Pruebas de Aceptación — Snipe-IT |
| **Versión** | 1.0 (planificación) |
| **Hito / Sprint** | Hito 3 / Sprint 3-4 |
| **Nivel de prueba** | Aceptación (validación) |
| **Fecha de elaboración** | 2026-06-12 |
| **Estándar** | ISO/IEC/IEEE 29119-3 |

---

## 1. Introducción y objetivos

Las pruebas de aceptación determinan si el sistema **satisface las necesidades del usuario** y los criterios definidos para considerar el producto "aceptado". Adoptan la perspectiva del **usuario/stakeholder** y se expresan mediante **criterios de aceptación** verificables, no mediante detalles técnicos.

**Objetivos:**
1. Validar que los flujos de negocio aportan el valor esperado al usuario final.
2. Confirmar el cumplimiento de los criterios de aceptación de las historias de usuario del backlog.
3. Emitir el veredicto de aceptación del producto en el contexto del curso.

---

## 2. Enfoque

- **Criterios de aceptación** redactados en formato verificable (Dado–Cuando–Entonces).
- **Ejecución manual** por un rol que actúa como usuario/stakeholder, sobre el entorno de staging.
- Trazabilidad directa con las **historias de usuario** registradas en GitHub Issues/Projects.

---

## 3. Criterios de aceptación por historia de usuario

| ID | Historia de usuario | Criterio de aceptación (Dado–Cuando–Entonces) |
|----|---------------------|------------------------------------------------|
| ACC-01 | Como administrador, quiero registrar activos | **Dado** un modelo y un estado, **cuando** registro un activo con tag único, **entonces** aparece en el inventario |
| ACC-02 | Como administrador, quiero asignar activos a empleados | **Dado** un activo disponible, **cuando** lo asigno a un usuario, **entonces** queda registrado como entregado |
| ACC-03 | Como administrador, quiero recuperar activos | **Dado** un activo asignado, **cuando** registro su devolución, **entonces** vuelve a estar disponible |
| ACC-04 | Como gestor de licencias, quiero controlar asientos | **Dado** una licencia con N asientos, **cuando** asigno asientos, **entonces** la disponibilidad se actualiza y no permite exceder N |
| ACC-05 | Como almacenero, quiero controlar consumibles | **Dado** un consumible con stock, **cuando** lo entrego, **entonces** el stock disminuye y se bloquea al agotarse |
| ACC-06 | Como responsable de seguridad, quiero control de acceso | **Dado** un usuario sin permisos, **cuando** intenta una acción restringida, **entonces** el sistema la deniega |
| ACC-07 | Como administrador multiempresa, quiero aislamiento de datos | **Dado** FMCS activo, **cuando** un usuario navega, **entonces** solo ve entidades de su empresa |

---

## 4. Registro de aceptación

| ID | Criterio | Veredicto | Evidencia | Observación |
|----|----------|-----------|-----------|-------------|
| ACC-01 | Activo registrado | `⟦PENDIENTE-UAT⟧` | `⟦captura⟧` | — |
| ACC-02 | Activo asignado | `⟦PENDIENTE-UAT⟧` | `⟦captura⟧` | — |
| ACC-03 | Activo recuperado | `⟦PENDIENTE-UAT⟧` | `⟦captura⟧` | — |
| ACC-04 | Control de asientos | `⟦PENDIENTE-UAT⟧` | `⟦captura⟧` | — |
| ACC-05 | Control de stock | `⟦PENDIENTE-UAT⟧` | `⟦captura⟧` | — |
| ACC-06 | Control de acceso | `⟦PENDIENTE-UAT⟧` | `⟦captura⟧` | — |
| ACC-07 | Aislamiento multiempresa | `⟦PENDIENTE-UAT⟧` | `⟦captura⟧` | — |

> UAT = *User Acceptance Testing*. Los veredictos se completan durante la sesión de aceptación del Hito 3.

---

## 5. Criterios de entrada y salida

### Entrada
- [ ] Pruebas de sistema del Hito 3 superadas.
- [ ] Entorno de staging estable con datos de demostración.
- [ ] Historias de usuario y criterios de aceptación acordados.

### Salida (criterio de aceptación del producto)
- [ ] 100 % de los criterios ACC-01 a ACC-07 evaluados.
- [ ] Todos los criterios de severidad alta en estado "Aceptado".
- [ ] Defectos de aceptación registrados y priorizados en GitHub Issues.
- [ ] Acta de aceptación documentada en la Wiki.

---

## 6. Trazabilidad

Cada criterio ACC-XX se vincula con su requisito (RF-XX) y con los niveles inferiores en la [Matriz de Trazabilidad](Matriz-de-Trazabilidad).

---

*Fin del documento — Plan de Pruebas de Aceptación (Hito 3).*