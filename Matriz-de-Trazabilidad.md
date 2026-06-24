# Matriz de Trazabilidad

> Conforme a ISO/IEC/IEEE 29119. Vincula **requisito → módulo → caso de prueba → nivel → evidencia → resultado**, garantizando cobertura bidireccional.

| Campo | Detalle |
|-------|---------|
| **Documento** | Matriz de Trazabilidad General — Snipe-IT |
| **Versión** | 2.1 (alineada al Diseño/Informe funcional v2.1: + RF-09 Login, RF-10 Usuarios, RF-11 Accesorios) |
| **Hito / Sprint** | Hito 2 / Sprint 2 |
| **Fecha de elaboración** | 2026-06-12 |
| **Última actualización** | 2026-06-24 (volcado de veredictos funcionales de QA) |

---

## 1. Propósito

Asegurar que **cada requisito funcional** está cubierto por al menos un caso de prueba (trazabilidad directa) y que **cada caso de prueba** responde a un requisito (trazabilidad inversa), enlazando el diseño con su evidencia de ejecución.

---

## 2. Catálogo de requisitos funcionales

| ID Req. | Requisito | Subsistema |
|---------|-----------|------------|
| RF-01 | Registrar activo con asset tag único | Activos |
| RF-02 | Checkout de activo a usuario | Activos/Checkout |
| RF-03 | Checkin de activo | Activos/Checkout |
| RF-04 | Crear licencia con N asientos | Licencias |
| RF-05 | Asignar asiento de licencia | Licencias |
| RF-06 | Descontar stock de consumible | Inventario |
| RF-07 | Impedir eliminación de categoría con items | Categorías |
| RF-08 | Reflejar disponibilidad según status label | Activos |
| RF-09 | Autenticar usuario (login / logout) | Autenticación |
| RF-10 | Registrar y editar usuario | Usuarios |
| RF-11 | Asignar y devolver accesorio (checkout/checkin) | Accesorios |

---

## 3. Matriz requisito → caso de prueba → nivel

| Req. | Módulo | Caso unitario (evidencia real) | Caso funcional | Caso integración | Resultado funcional (QA) |
|------|--------|-------------------------------|----------------|------------------|--------------------------|
| RF-01 | Asset | `AssetTest` (auto asset tag) | CPF-01, CPF-02 (+ subcasos) | INT-01 | **Conforme** |
| RF-02 | Asset/User | `AssetTest` (deployable) | CPF-03 (+ subcasos .1–.7) | INT-01 | **Conforme** |
| RF-03 | Asset | — | CPF-04 (+ subcasos .1–.3) | INT-02 | **Conforme** |
| RF-04 | License | `Models/LicenseTest` (seats) | CPF-06 (+ subcasos .1–.5) | INT-04 | **Conforme** |
| RF-05 | LicenseSeat | `Models/LicenseTest` (percentRemaining) | CPF-07 (+ .1), **CPF-08 (manual)** | INT-04 | **Conforme** ⁽¹⁾ |
| RF-06 | Consumable | `ConsumableTest` (percentRemaining) | CPF-09 (+ subcasos .1–.5) | INT-05 | **Conforme** |
| RF-07 | Category | `Category_AddedTest` (`is_deletable`, `item_count`) | CPF-10 (+ .1), CPF-11 | — | **Conforme** |
| RF-08 | Statuslabel/Asset | `StatuslabelTest` (altas) · brecha `getStatuslabelType()` | **CPF-05 (manual, + .1–.3)** | INT-01.2 | **Conforme** ⁽¹⁾ |
| RF-09 | Auth/User | `LoginTest` (Feature) | CPF-12 (+ subcasos .1–.4) | — | **No conforme** (CPF-12.2 → INC-RF09-001) |
| RF-10 | User | `UserTest` (model) · `Users/Ui/CreateUserTest`, `UpdateUserTest` | CPF-13 (+ subcasos .1–.5) | — | **Conforme** |
| RF-11 | Accessory | `AccessoryTest` (model) | CPF-14 (+ .1–.5), CPF-15 (+ .1) | — | **Conforme** |

> Leyenda de resultado: la columna refleja el **veredicto funcional de la ejecución manual en QA** registrado en el [Informe de Casos de Pruebas Funcionales](Informe-de-Casos-de-Pruebas-Funcionales) §4 y §6 (sesiones del 2026-06-21 al 2026-06-24). La cobertura **unitaria/integración (CI)** del módulo es independiente y figura como `⟦PENDIENTE-CI⟧` en [Cobertura y Estado Real](Cobertura-y-Estado-del-Proyecto) §3.
>
> ⁽¹⁾ **CPF-05** (disponibilidad por *status label* no desplegable) y **CPF-08** (agotamiento de asientos de licencia) **no cuentan con prueba funcional automatizada** en el repositorio: su verificación fue **manual exclusiva**, ejecutada y sustentada con evidencia. Se documenta en el [Informe de Casos de Pruebas Funcionales](Informe-de-Casos-de-Pruebas-Funcionales) §4 (RF-05, RF-08). La referencia unitaria de esas filas corresponde únicamente a la cobertura **unitaria** del módulo, no al comportamiento funcional específico.
>
> **Nota sobre subcasos:** el [Diseño de Casos de Pruebas Funcionales](Diseno-de-Casos-de-Pruebas-Funcionales) v2.1 desglosa los **15 casos principales** en **46 subcasos** `CPF-XX.n` (positivos, negativos y de valores límite). Esta matriz traza el caso principal; el detalle de subcasos y su evidencia se mantiene en el informe funcional.

---

## 4. Matriz módulo → cobertura unitaria existente (verificada)

| Módulo | Archivo de prueba | # Tests | Brecha priorizada |
|--------|-------------------|---------|-------------------|
| Asset | `AssetTest.php` | 20 | `availableForCheckout`, `assignedType` |
| AssetModel | `AssetModelTest.php` | 4 | `isDeletable`, scopes, hooks |
| User | `UserTest.php` | 25 | `isManagerOf`, `hasAccess`, `isDeletable` |
| License+Seat | `Models/LicenseTest.php` | 7 | `isExpired`, `adjustSeatCount`, scopes |
| Accessory | `AccessoryTest.php` | 7 | `isDeletable`, `totalCostSum` |
| Component | `ComponentTest.php` | 8 | `calculatedPurchaseCost`, hooks |
| Consumable | `ConsumableTest.php` | 3 | `numCheckedOut`, `isDeletable`, `getImageUrl` |
| Category | `CategoryTest.php` + `Category_AddedTest.php` | 17 | — (cubierto) |
| Company | `CompanyScopingTest.php` + `Models/Company/*` | 8 | `isDeletable` |
| Statuslabel | `StatuslabelTest.php` | 6 | `getStatuslabelType`, `getStatuslabelTypesForDB` |
| Depreciable | `DepreciableTest.php` | 30 | — (cubierto) |
| Checkout | `Models/CheckoutRequestTest.php` | 6 | `CheckoutAcceptance::isPending` |
| CustomField | `CustomFieldTest.php` | 9 | — |
| SnipeModel | `SnipeModelTest.php` | 9 | — |

---

## 5. Cobertura de requisitos (resumen)

| Indicador | Valor |
|-----------|-------|
| Requisitos definidos (alcance académico) | 11 (RF-01 a RF-11); los RF-09–RF-11 amplían el alcance de cara al usuario (login, usuarios, accesorios) respecto de los **5 subsistemas núcleo** delimitados en [Hito 1](Hito-1-Presentacion-del-Producto) §4 |
| Requisitos con al menos un caso diseñado | 11 (100 % del alcance definido) |
| Requisitos con caso unitario asociado | 9 de 11 (RF-03 sin prueba unitaria de modelo; RF-09 cubierto por Feature `LoginTest`, no por unitaria de modelo) |
| Requisitos con caso funcional | 11 (100 % del alcance definido) |
| Casos funcionales principales / subcasos | 15 / 46 (ver diseño funcional v2.1) |
| Casos funcionales con cobertura automatizada de referencia | 13 de 15 (CPF-05 y CPF-08 son verificación manual exclusiva) |
| Veredicto funcional en QA | 60 Conforme · 1 No conforme (CPF-12.2 → INC-RF09-001) · 0 Bloqueado |

> **Aclaración de alcance:** "100 %" se refiere a la cobertura de los **11 requisitos delimitados** para el proceso de pruebas académico, **no** a la totalidad funcional de Snipe-IT (que comprende ~20 subsistemas). La delimitación es deliberada y está justificada en [Hito 1](Hito-1-Presentacion-del-Producto) §2 y §4.

---

## 6. Trazabilidad documental

| Nivel | Diseño | Resultado |
|-------|--------|-----------|
| Unitario | [Plan de Pruebas Unitarias](Plan-de-Pruebas-Unitarias) | [Informe de Pruebas Unitarias](Informe-de-Pruebas-Unitarias) |
| Funcional | [Diseño de Casos Funcionales](Diseno-de-Casos-de-Pruebas-Funcionales) | [Informe de Casos Funcionales](Informe-de-Casos-de-Pruebas-Funcionales) |
| Integración | [Plan de Integración](Plan-de-Pruebas-de-Integracion) | (Hito 3) |
| Sistema/Aceptación | [Sistema](Plan-de-Pruebas-de-Sistema) / [Aceptación](Plan-de-Pruebas-de-Aceptacion) | (Hito 3) |

---

*Fin del documento — Matriz de Trazabilidad.*
