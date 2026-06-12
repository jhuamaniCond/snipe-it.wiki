# Plan de Pruebas de Integración — Sistema Snipe-IT

**Autor:** Jhastyn Jefferson Payehuanca Riquelme — Ingeniería de Sistemas, 7.° Semestre

## 1. Objetivo y Alcance

El presente plan define los escenarios de integración que verifican la **correctitud de los flujos transaccionales** y la **integridad de la persistencia relacional** en Snipe-IT. A diferencia de las pruebas unitarias, cuyo propósito es aislar la lógica de un método individual, las pruebas de integración de este plan validan que múltiples componentes del sistema —modelos Eloquent, controladores, eventos, políticas de autorización y la capa de base de datos— interactúan correctamente como una unidad funcional completa.

**Módulos bajo evaluación:**

| Módulo | Artefactos cubiertos |
|---|---|
| Gestión de Activos | `Asset`, `User`, `Location`, `Statuslabel`, `Actionlog` |
| Gestión de Licencias | `License`, `LicenseSeat`, `User`, `Asset` |
| Autenticación y Seguridad | `User`, tabla `login_attempts`, middleware de rate limiting |
| Campos Personalizados Cifrados | `CustomField`, `CustomFieldset`, `Asset`, `Crypt` facade |

**Fuera del alcance de este hito:** pruebas de carga, pruebas de extremo a extremo (E2E) con navegador, integración con servicios externos (LDAP, SSO, correo electrónico).

---

## 2. Estrategia de Integración

### 2.1 Enfoque: Bottom-Up

La estrategia adoptada es **Bottom-Up**: los módulos de mayor profundidad en la jerarquía de dependencias se verifican antes que los de mayor nivel. El orden de integración es:

```
Modelos Eloquent (base)
    ↓
Relaciones y eventos (License → LicenseSeat, Asset → Actionlog)
    ↓
Controladores API (flujos de negocio completos)
    ↓
Middleware y políticas de autorización
```

### 2.2 Stack tecnológico

| Componente | Tecnología | Justificación |
|---|---|---|
| Framework de pruebas | PHPUnit 11 (integrado en Laravel) | Framework estándar del repositorio; ya declarado en `composer.json` |
| Base de datos de prueba | SQLite **in-memory** (`:memory:`) | Aislamiento total entre ejecuciones; eliminación automática al finalizar cada test |
| Gestión del estado de BD | Trait `LazilyRefreshDatabase` | Declarado en [`tests/TestCase.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/tests/TestCase.php) L26; ejecuta migraciones solo cuando el test las necesita, evitando overhead en tests que no tocan la BD |
| Seed de datos | Eloquent **Factories** (`HasFactory`) | Generación determinista de entidades; ya implementadas para todos los modelos relevantes |
| Aislamiento de efectos secundarios | `Event::fake()`, `Notification::fake()` | Previene que eventos como `CheckoutableCheckedOut` disparen side effects reales (emails, logs externos) durante los tests |
| Autenticación en tests | Helper `actingAsForApi()` | Método personalizado del `TestCase` base del proyecto; autentica un usuario para requests de API sin pasar por el flujo HTTP de login |

---

## 3. Diseño de Escenarios de Integración

> [!NOTE]
> Los IDs de escenario siguen la nomenclatura `INT-[módulo]-[número]`. Las tablas describen el **diseño teórico** de cada escenario. La implementación se realizará en el Hito 3.

---

### 3.1 Flujo: Checkout y Checkin de Activos

**Módulos involucrados:** `Asset`, `User`, `Location`, `Statuslabel`, `Actionlog`, evento `CheckoutableCheckedOut`

**Referencia base en el repositorio:** [`tests/Feature/Checkouts/Api/AssetCheckoutTest.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/tests/Feature/Checkouts/Api/AssetCheckoutTest.php)

| ID | Escenario | Módulos involucrados | Resultado Esperado |
|---|---|---|---|
| INT-CO-01 | Checkout exitoso de un activo deployable a un usuario activo con permiso `checkoutAssets` | `Asset`, `User`, `Statuslabel`, `Actionlog` | `Asset.assigned_to` = `user.id`; `Asset.assigned_type` = `App\Models\User`; `last_checkout` actualizado; evento `CheckoutableCheckedOut` disparado; registro insertado en `action_logs` con `action_type='checkout'` |
| INT-CO-02 | Checkout exitoso a una **Location** | `Asset`, `Location`, `Actionlog` | `Asset.location_id` = `location.id`; `assigned_type` = `App\Models\Location`; registro en `action_logs` |
| INT-CO-03 | Checkout a otro **Asset** (activo asignado a activo) | `Asset` (origen y destino), `Actionlog` | `assigned_to` = ID del asset destino; `assigned_type` = `App\Models\Asset` |
| INT-CO-04 | Intento de Checkout de un activo **ya asignado** (no disponible) | `Asset`, `User` | Respuesta HTTP con `status=error`; `Asset.assigned_to` permanece sin cambios; cero registros nuevos en `action_logs` |
| INT-CO-05 | Intento de Checkout de un activo **a sí mismo** | `Asset` | Respuesta con `status=error`; excepción `CheckoutNotAllowed` capturada; cero cambios en BD |
| INT-CO-06 | Checkout **cross-company** bloqueado con FMCS activo | `Asset`, `User`, `Company`, `Setting` | Respuesta con `status=error` y mensaje `trans('general.error_user_company')`; `Asset.assigned_to` permanece `null`; `checkout_counter` no incrementado; cero registros en `action_logs` |
| INT-CO-07 | Checkin exitoso de un activo previamente asignado (Deployed → Deployable) | `Asset`, `User`, `Actionlog` | `Asset.assigned_to` = `null`; `Asset.assigned_type` = `null`; registro en `action_logs` con `action_type='checkin'`; activo nuevamente disponible para checkout (`availableForCheckout() = true`) |
| INT-CO-08 | Intento de Checkin de un activo **no asignado** | `Asset` | `availableForCheckIn()` retorna `false`; operación rechazada sin registros en `action_logs` |
| INT-CO-09 | Checkin de activo **soft-deleted** pero aún asignado | `Asset`, `User` | Checkin permitido (`deleted_at ≠ null` + `assigned_to ≠ null` cumple condición de `availableForCheckIn()` L494–496 de `Asset.php`); `assigned_to` limpiado |

---

### 3.2 Flujo: Asignación Automática de Seats de Licencia

**Módulos involucrados:** `License`, `LicenseSeat`, `User`, `Asset`, evento `CheckoutableCheckedOut`/`CheckoutableCheckedIn`

**Referencia base en el repositorio:** [`tests/Feature/Licenses/Api/LicenseCheckoutCheckinTest.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/tests/Feature/Licenses/Api/LicenseCheckoutCheckinTest.php)

| ID | Escenario | Módulos involucrados | Resultado Esperado |
|---|---|---|---|
| INT-LC-01 | Checkout de licencia con 1 seat libre a un usuario | `License`, `LicenseSeat`, `User` | `LicenseSeat.assigned_to` = `user.id`; evento `CheckoutableCheckedOut` disparado; respuesta `status=success` |
| INT-LC-02 | Checkout de licencia a un **Asset** (seat asignado a equipo) | `License`, `LicenseSeat`, `Asset` | `LicenseSeat.asset_id` = `asset.id`; `LicenseSeat.assigned_to` = `null`; evento `CheckoutableCheckedOut` disparado |
| INT-LC-03 | Checkout a un **seat específico** por ID (con 3 seats disponibles) | `License`, `LicenseSeat`, `User` | Solo el seat indicado queda con `assigned_to` asignado; los otros 2 seats permanecen con `assigned_to = null` |
| INT-LC-04 | Intento de Checkout cuando **todos los seats están ocupados** | `License`, `LicenseSeat`, `User` | Respuesta `status=error`; ningún `LicenseSeat` modificado; cero eventos dispatched |
| INT-LC-05 | Checkouts **secuenciales** (2 usuarios, 2 seats) — verificación de asignación sin colisión | `License`, `LicenseSeat`, `User` | Cada usuario recibe un seat distinto; `COUNT(DISTINCT assigned_to)` en `license_seats` = 2; evento `CheckoutableCheckedOut` disparado exactamente 2 veces |
| INT-LC-06 | Checkin de seat asignado con licencia `reassignable=true` | `License`, `LicenseSeat`, `User` | `LicenseSeat.assigned_to` = `null`; `LicenseSeat.unreassignable_seat` = `false`; evento `CheckoutableCheckedIn` disparado |
| INT-LC-07 | Checkin con licencia `reassignable=false` — seat queda bloqueado | `License`, `LicenseSeat`, `User` | `LicenseSeat.assigned_to` = `null`; `LicenseSeat.unreassignable_seat` = `true` (seat marcado como no reasignable) |
| INT-LC-08 | Checkin → Checkout completo (ciclo completo: seat se libera y se puede reasignar) | `License`, `LicenseSeat`, `User` | Tras checkin, `assigned_to = null`; nuevo checkout exitoso al mismo o distinto usuario; eventos `CheckoutableCheckedOut` y `CheckoutableCheckedIn` dispatched exactamente 1 vez cada uno |

---

### 3.3 Flujo: Autenticación, Throttling y Bloqueo por Fuerza Bruta

**Módulos involucrados:** Sistema de autenticación Laravel, `User`, tabla `login_attempts`, middleware de rate limiting

**Referencia base en el repositorio:** [`tests/Feature/Authentication/LoginTest.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/tests/Feature/Authentication/LoginTest.php), [`TwoFactorRateLimitTest.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/tests/Feature/Authentication/TwoFactorRateLimitTest.php)

| ID | Escenario | Módulos involucrados | Resultado Esperado |
|---|---|---|---|
| INT-AU-01 | Login **exitoso** con credenciales correctas | `User`, tabla `login_attempts` | Sesión iniciada; registro en `login_attempts` con `successful=1`, `remote_ip` y `user_agent` correctos; redirección al dashboard |
| INT-AU-02 | Login **fallido** con contraseña incorrecta | `User`, tabla `login_attempts` | Redirección a `/login`; registro en `login_attempts` con `successful=0`; ninguna sesión iniciada |
| INT-AU-03 | Login fallido con **usuario inexistente** | tabla `login_attempts` | Registro insertado en `login_attempts` con `successful=0`; ningún usuario afectado en BD |
| INT-AU-04 | **Throttling** por exceso de intentos fallidos desde la misma IP — bloqueo temporal | Sistema de rate limiting (`RateLimiter`), `config('auth.passwords.users.throttle')` | Tras `max_attempts` intentos, la siguiente respuesta devuelve HTTP 302 con sesión que contiene el error `trans('auth.throttle')`; el mensaje de bloqueo es visible al seguir el redirect |
| INT-AU-05 | Rate limiting en el endpoint **`/two-factor`** (2FA) | Middleware `ThrottleRequests`, `User` | Tras `auth.two_factor.max_attempts_per_min` intentos, el siguiente POST a `/two-factor` devuelve HTTP **429 Too Many Requests** |
| INT-AU-06 | Login exitoso **después** de que expira el período de throttle | Sistema de rate limiting, `User` | Tras el tiempo de lockout configurado, las credenciales correctas permiten el login; nueva sesión iniciada; `login_attempts.successful=1` |

---

### 3.4 Flujo: Persistencia Relacional y Permisos sobre Campos Cifrados

**Módulos involucrados:** `CustomField`, `CustomFieldset`, `Asset`, fachada `Crypt`, `Gate` (`assets.view.encrypted_custom_fields`)

**Referencia de lógica de cifrado:** [`app/Models/Asset.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/app/Models/Asset.php) L620–628 (`customFieldsForCheckinCheckout()`); [`app/Models/CustomFieldset.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/app/Models/CustomFieldset.php) L127–144; [`app/Models/CustomField.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/app/Models/CustomField.php) L443

| ID | Escenario | Módulos involucrados | Resultado Esperado |
|---|---|---|---|
| INT-CF-01 | Creación de un `CustomField` con `field_encrypted=1` y persistencia del valor en un Asset | `CustomField`, `CustomFieldset`, `Asset`, `Crypt` | El valor almacenado en la columna dinámica del asset está **cifrado** (no es texto plano); `Crypt::decrypt()` lo recupera correctamente |
| INT-CF-02 | Lectura del campo cifrado por un **usuario administrador** (con permiso `assets.view.encrypted_custom_fields`) | `CustomField`, `Asset`, `Gate` | El transformer devuelve el valor **descifrado** visible en el JSON de respuesta; `Gate::allows('assets.view.encrypted_custom_fields')` = `true` |
| INT-CF-03 | Intento de lectura del campo cifrado por un **usuario sin permiso** | `CustomField`, `Asset`, `Gate` | El transformer **oculta** el valor (retorna `null` o texto enmascarado); `Gate::allows(...)` = `false` |
| INT-CF-04 | Un campo cifrado **no aparece en los resultados de búsqueda** textual | `CustomField`, `Searchable` trait, `Asset` | La consulta de búsqueda filtra campos con `field_encrypted=0` (línea L872 del trait `Searchable.php`); el campo cifrado no genera hits de búsqueda |
| INT-CF-05 | Un campo cifrado **no se incluye en los emails** de checkout/checkin | `CustomField`, `CheckoutAssetMail`, `CheckinAssetMail` | El correo generado no contiene el valor del campo cifrado; condición `$field->field_encrypted == '1'` en `CheckoutAssetMail.php` L94 excluye el campo |
| INT-CF-06 | Intento de modificar `field_encrypted` vía **API** (`PATCH /api/v1/fields/{id}`) | `CustomField`, API `CustomFieldsController` | La API **descarta silenciosamente** el parámetro `field_encrypted` (línea L72 de `Api/CustomFieldsController.php`: `$request->except(['field_encrypted'])`); el flag no cambia en BD |

---

## 4. Criterios de Aceptación y Cronograma

### 4.1 Criterios de Aceptación

Un escenario se considera **aprobado** (PASS) cuando:

1. El test PHPUnit correspondiente finaliza con estado `OK` sin excepciones no controladas.
2. Las assertions sobre base de datos (`assertDatabaseHas`, `assertDatabaseMissing`) verifican el estado exacto descrito en la columna "Resultado Esperado".
3. Los eventos fakeados (`Event::fake()`) se dispatched el número exacto de veces indicado (`Event::assertDispatched(SomeEvent::class, N)`).
4. Los códigos de respuesta HTTP coinciden con los especificados en cada escenario.
5. No hay queries N+1 no intencionadas detectadas por el `QueryCountBenchmarkTest` existente en el repositorio.

Un escenario se considera **fallido** (FAIL) si cualquiera de las condiciones anteriores no se cumple, o si el test lanza una excepción no esperada.

### 4.2 Cronograma de Ejecución

| Actividad | Responsable | Hito |
|---|---|---|
| Diseño y planificación de escenarios (este documento) | Equipo completo | **Hito 2** ✅ |
| Implementación de los test cases en `tests/Feature/` | Equipo completo | Hito 3 |
| Ejecución de la suite y recolección de logs (`php artisan test --filter Integration`) | Equipo completo | Hito 3 |
| Análisis de fallos y correcciones | Equipo completo | Hito 3 |
| Reporte de resultados con capturas de consola y cobertura de código | Equipo completo | Hito 3 |.

### 4.3 Métricas Objetivo (Hito 3)

| Métrica | Valor Objetivo |
|---|---|
| Escenarios ejecutados | 32 (todos los diseñados en §3) |
| Tasa de éxito mínima | 85% (≥ 27 de 32 escenarios en PASS) |
| Cobertura de líneas en módulos bajo prueba | ≥ 85% (medido con Xdebug o PCOV) |
| Tiempo máximo de ejecución de la suite de integración | < 120 segundos (SQLite in-memory garantiza velocidad) |
