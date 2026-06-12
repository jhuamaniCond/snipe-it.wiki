# UNSA
**Universidad Nacional de San Agustín**
"AÑO DE LA RECUPERACIÓN Y CONSOLIDACIÓN DE LA ECONOMÍA PERUANA"

**FACULTAD DE INGENIERÍA DE PRODUCCIÓN Y SERVICIOS**
**ESCUELA PROFESIONAL DE INGENIERÍA DE SISTEMAS**

## Documento de Diseño de Casos de Pruebas

**ASIGNATURA:** Pruebas de Software
**DOCENTE:** Ing. Robert Edison Arisaca Mamani
**PRODUCTO:** Snipe-IT — Sistema de Gestión de Activos de TI
**SEMESTRE:** 2026-A

**INTEGRANTES:**
*   Huamani Condori, Jeanpiero Sixto (Scrum Master / QA Lead)
*   Turpo Huanca, Wilson Josue (DevOps Engineer / CI/CD Specialist)
*   Zeballos Perez, Juan Sergio (QA Automation Engineer 1)
*   Gallegos Condori, Anette Isabel (QA Automation Engineer 2)
*   Imca Moncca, Jherson David (QA Automation Engineer 3)
*   Payehuanca Riquelme, Jhastyn Jefferson (QA Analyst / Documentación Técnica)

---

### Historial de versiones
| Versión | Autor(es) | Descripción | Fecha |
|---|---|---|---|
| 1.0 | Jhastyn Payehuanca | Versión inicial del documento. Diseño de pruebas de Caja Negra (PE, AVL, Tablas de Decisión, Transición de Estados). | 2026-06-12 |

---

## 1. Introducción
### 1.1. Propósito
El propósito de este documento es definir y estructurar el diseño de casos de prueba para el sistema open-source Snipe-IT, con el fin de asegurar la calidad funcional del sistema mediante la aplicación de técnicas de prueba de caja negra. Se busca validar que las funcionalidades críticas (creación de entidades, asignación de estados y flujos de inventario) operen conforme a las reglas de negocio establecidas en el framework Laravel.

### 1.2. Alcance
El alcance de este documento se limita al diseño de casos de prueba utilizando exclusivamente técnicas de caja negra aplicadas a los módulos `Company`, `Consumable`, `Statuslabel` y el flujo de `Checkout/Checkin` de `Asset`. Se consideran únicamente cuatro tipos de pruebas: Partición de Equivalencia, Análisis de Valores Límite, Tablas de Decisión y Transición de Estados.

### 1.3. Referencias
*   Documentación oficial del sistema Snipe-IT (v7.x).
*   Código fuente del repositorio forkeado del equipo (`jhuamaniCond/snipe-it`).
*   ISO/IEC/IEEE 29119-3: Estándar internacional para pruebas de software.

---

## 2. Requisitos Funcionales a cubrir
A continuación, se detallan los requisitos funcionales cubiertos por el conjunto de pruebas elaborado:

| Cód. | Nombre | Descripción resumida | Prioridad |
|---|---|---|---|
| RF-001 | Gestión de Compañías | Creación y validación de nombres y correos en el formulario de `Company`. | Alta |
| RF-002 | Gestión de Consumibles | Creación y validación de límites numéricos (cantidades y costos) en `Consumables`. | Alta |
| RF-003 | Lógica de Estados | Combinación de booleanos (pending, archived, deployable) para asignar el tipo en `Statuslabel`. | Alta |
| RF-004 | Transaccionalidad de Activos | Control de estados y restricciones al realizar Checkout y Checkin de `Assets`. | Alta |

---

## 3. Metodología de diseño
### 3.1. Técnicas de Caja Negra utilizadas

#### 3.1.1. Partición de equivalencia
**Justificación:** Se utiliza la técnica de Partición de Equivalencia para validar las funcionalidades que involucran entradas estructuradas, como los formularios de creación de `Company` y `Consumable`. Esta técnica permite dividir los datos de entrada en clases válidas e inválidas, reduciendo la cantidad de casos necesarios para lograr una cobertura significativa.

#### 3.1.2. Análisis de Valores Límite
**Justificación:** El sistema Snipe-IT contiene múltiples campos con restricciones específicas en longitud y lógica numérica. Por ello, se aplica el Análisis de Valores Límite para validar que dichos campos cumplan con sus restricciones justo en los extremos permitidos de la base de datos.

#### 3.1.3. Tabla de Decisión
**Justificación:** Snipe-IT permite configuraciones avanzadas en los `Statuslabel` que dependen de múltiples condiciones booleanas interactuando entre sí. La Tabla de Decisión se aplica para modelar y verificar todas las combinaciones lógicas de los estados *pending*, *archived* y *deployable*.

#### 3.1.4. Transición de Estados
**Justificación:** En Snipe-IT, los activos (`Assets`) tienen estados definidos que controlan su ciclo de vida. La técnica de Transición de Estados se implementa para garantizar que los cambios ocurran correctamente ante acciones de Checkout y Checkin, asegurando la coherencia en el flujo de trabajo.

---

## 4. Casos de Prueba
### 4.1. Estructura de Casos de Prueba
Cada caso de prueba será descrito siguiendo una estructura estandarizada:
*   **ID Prueba:** Código identificador único del caso de prueba.
*   **Técnica:** Técnica de caja negra utilizada para diseñar el caso.
*   **Formulario / Campo:** Elemento exacto bajo prueba.
*   **Datos de Entrada:** Información o parámetros requeridos para ejecutar la prueba.
*   **Resultado Esperado:** Comportamiento esperado por el sistema.
*   **Resultado Obtenido y Estado:** [Por completar durante la ejecución].

### 4.2. Desarrollo de los Casos de prueba

#### Tabla 1: Partición de Equivalencia (PE) y Análisis de Valores Límite (AVL)
**Objetivo:** Formularios de creación de **Company** y **Consumables**
**Referencia de reglas:**
*   `Company` → `app/Models/Company.php` L37–42: `name: required|max:255|unique`, `email: email|max:150|nullable`
*   `Consumable` → `app/Models/Consumable.php` L47–56: `name: required|max:255`, `qty: required|integer|min:0|max:99999`, `min_amt: integer|min:0|max:99999|nullable`, `purchase_cost: numeric|nullable|gte:0`

| ID Prueba | Técnica | Formulario y Campo | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|---|---|---|---|---|---|---|
| FUNC-PE-01 | PE — Clase Válida | Company › `name` | `"Empresa Demo S.A."` (20 chars) | Registro creado exitosamente | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-02 | PE — Clase Inválida | Company › `name` | `""` (cadena vacía) | Error de validación: *"The name field is required"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-03 | AVL — Límite Superior Exacto | Company › `name` | Cadena de exactamente **255** caracteres alfanuméricos | Registro creado exitosamente | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-04 | AVL — Límite Superior +1 | Company › `name` | Cadena de **256** caracteres | Error de validación: *"The name may not be greater than 255 characters"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-05 | PE — Clase Inválida (duplicado) | Company › `name` | Nombre de una compañía ya existente en el sistema | Error de validación: *"The name has already been taken"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-06 | PE — Clase Válida | Company › `email` | `"contacto@empresa.com"` | Registro creado exitosamente | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-07 | PE — Clase Inválida | Company › `email` | `"no-es-un-email"` | Error de validación: *"The email must be a valid email address"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-08 | AVL — Límite Superior Exacto | Company › `email` | Dirección de email de exactamente **150** caracteres válidos | Registro creado exitosamente | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-09 | AVL — Límite Superior +1 | Company › `email` | Dirección de email de **151** caracteres | Error de validación por longitud máxima del campo `email` | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-10 | PE — Clase Válida | Consumable › `name` | `"Tóner HP 85A"` | Registro de consumible creado exitosamente | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-11 | PE — Clase Inválida | Consumable › `name` | `""` (cadena vacía) | Error de validación: *"The name field is required"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-12 | PE — Clase Válida | Consumable › `qty` | `100` (entero positivo dentro del rango) | Registro creado exitosamente con `qty = 100` | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-13 | AVL — Límite Inferior Exacto | Consumable › `qty` | `0` | Registro creado exitosamente con `qty = 0` (regla `min:0`) | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-14 | AVL — Límite Inferior -1 | Consumable › `qty` | `-1` | Error de validación: *"The qty must be at least 0"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-15 | AVL — Límite Superior Exacto | Consumable › `qty` | `99999` | Registro creado exitosamente con `qty = 99999` (regla `max:99999`) | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-16 | AVL — Límite Superior +1 | Consumable › `qty` | `100000` | Error de validación: *"The qty may not be greater than 99999"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-17 | PE — Clase Inválida | Consumable › `qty` | `"abc"` (texto no numérico) | Error de validación: *"The qty must be an integer"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-18 | PE — Clase Inválida | Consumable › `qty` | `""` (vacío) | Error de validación: *"The qty field is required"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-19 | AVL — Límite Inferior -1 | Consumable › `min_amt` | `-1` | Error de validación: *"The min amt must be at least 0"* (regla `min:0`) | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-20 | AVL — Límite Superior +1 | Consumable › `min_amt` | `100000` | Error de validación: *"The min amt may not be greater than 99999"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-21 | PE — Clase Inválida | Consumable › `purchase_cost` | `-0.01` (valor negativo) | Error de validación: *"The purchase cost must be greater than or equal to 0"* (regla `gte:0`) | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-22 | PE — Clase Inválida | Consumable › `category_id` | Campo no seleccionado (vacío) | Error de validación: *"The category id field is required"* | [Por completar por el equipo] | [Por completar por el equipo] |

#### Tabla 2: Tabla de Decisión (Decision Table)
**Objetivo:** Lógica de creación de **Status Label** — combinación de checkboxes `pending`, `archived`, `deployable`
**Referencia de lógica:** `app/Models/Statuslabel.php` L99–110 (`getStatuslabelType()`) y L117–158 (Scopes).
**Leyenda checkboxes:** `1` = Marcado, `0` = Desmarcado

| ID Prueba | Técnica | Combinación de Checkboxes (`pending` / `archived` / `deployable`) | Estado Final Esperado en Sistema | Resultado Obtenido | Estado |
|---|---|---|---|---|---|
| FUNC-TD-01 | Tabla de Decisión — Regla Válida | `pending=1` / `archived=0` / `deployable=0` | Status Label creado con tipo **`pending`**. El activo con este label NO puede hacer Checkout. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-02 | Tabla de Decisión — Regla Válida | `pending=0` / `archived=1` / `deployable=0` | Status Label creado con tipo **`archived`**. El activo con este label NO puede hacer Checkout ni Checkin. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-03 | Tabla de Decisión — Regla Válida | `pending=0` / `archived=0` / `deployable=1` | Status Label creado con tipo **`deployable`**. El activo con este label SÍ puede hacer Checkout. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-04 | Tabla de Decisión — Regla Válida | `pending=0` / `archived=0` / `deployable=0` | Status Label creado con tipo **`undeployable`**. El activo con este label NO puede hacer Checkout. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-05 | Tabla de Decisión — Combinación Ambigua | `pending=1` / `archived=0` / `deployable=1` | Sistema no cumple ninguna rama `if`/`elseif`; retorna tipo **`deployable`** (fallback). Verificar si el formulario previene esta combinación. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-06 | Tabla de Decisión — Combinación Ambigua | `pending=1` / `archived=1` / `deployable=0` | Sistema no cumple ninguna rama `if`; retorna tipo **`deployable`** (fallback). Verificar si el formulario previene esta combinación. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-07 | Tabla de Decisión — Combinación Ambigua | `pending=0` / `archived=1` / `deployable=1` | Sistema no cumple la segunda rama (`deployable` debe ser `0`); retorna tipo **`deployable`** (fallback). | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-08 | Tabla de Decisión — Todos Marcados | `pending=1` / `archived=1` / `deployable=1` | Sistema retorna tipo **`deployable`** (fallback). Comportamiento a confirmar: ¿El formulario bloquea esta selección? | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-09 | Tabla de Decisión — Ninguno Marcado | `pending=0` / `archived=0` / `deployable=0` | Status Label creado con tipo **`undeployable`** (todos los flags en `0` por defecto si `getStatuslabelTypesForDB` recibe valor no reconocido). | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-10 | Tabla de Decisión — Campo Nombre Vacío | `pending=1` / `archived=0` / `deployable=0` / `name=""` | Error de validación: *"The name field is required"*. El Status Label no se crea. | [Por completar por el equipo] | [Por completar por el equipo] |

#### Tabla 3: Transición de Estados (State Transition)
**Objetivo:** Flujo de inventario — **Checkout / Checkin de Assets**
**Referencia de lógica:**
*   `availableForCheckout()` → `Asset.php` L468–486: Requiere `assigned_to=null`, `deleted_at=null`, `status.archived=0`, `status.deployable=1`
*   `availableForCheckIn()` → `Asset.php` L488–502: Requiere `assigned_to≠null`; si `deleted_at≠null` siempre permite checkin; también requiere `status.archived=0 && status.deployable=1`

| ID Prueba | Técnica | Estado Actual del Activo | Acción (Checkout / Checkin) | Estado Final Esperado | Resultado Obtenido | Estado |
|---|---|---|---|---|---|---|
| FUNC-TE-01 | Transición Válida | Status: **Deployable** (`deployable=1`, `archived=0`) / Sin asignar (`assigned_to=null`) | **Checkout** → Asignar a un Usuario activo | Estado cambia a **Deployed** (`assigned_to=user_id` asignado). Botón "Checkin" habilitado. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-02 | Transición Válida | Status: **Deployed** (`assigned_to=user_id`) / Label Deployable | **Checkin** → Sin destino específico | Activo regresa a estado **Deployable** (`assigned_to=null`). Botón "Checkout" habilitado. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-03 | Transición Inválida | Status: **Deployable** / Sin asignar (`assigned_to=null`) | **Checkin** (intentar sobre activo no asignado) | Sistema bloquea la acción. `availableForCheckIn()` retorna `false` porque `assigned_to == ''`. Botón "Checkin" no visible o deshabilitado. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-04 | Transición Inválida | Status: **Archived** (`archived=1`, `deployable=0`) / Sin asignar | **Checkout** (intentar sobre activo archivado) | Sistema bloquea la acción. `availableForCheckout()` retorna `false` porque `status.archived=1`. Botón "Checkout" no visible. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-05 | Transición Inválida | Status: **Pending** (`pending=1`, `deployable=0`, `archived=0`) / Sin asignar | **Checkout** | Sistema bloquea la acción. `availableForCheckout()` retorna `false` porque `status.deployable=0`. Botón "Checkout" no visible. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-06 | Transición Inválida | Status: **Undeployable** (`deployable=0`, `archived=0`, `pending=0`) / Sin asignar | **Checkout** | Sistema bloquea la acción. `availableForCheckout()` retorna `false` porque `status.deployable=0`. Botón "Checkout" no visible. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-07 | Transición Válida (Soft-Deleted) | Activo en estado **Deployed** con `deleted_at ≠ null` (eliminado pero aún asignado) | **Checkin** | Sistema permite el Checkin. `availableForCheckIn()` retorna `true` por la condición especial de activos eliminados aún asignados (L494–496 de `Asset.php`). | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-08 | Transición Válida (Checkout a Ubicación) | Status: **Deployable** / Sin asignar | **Checkout** → Asignar a una **Location** | Activo queda asignado a la ubicación (`assigned_type=App\Models\Location`). `location_id` se actualiza. Botón "Checkin" habilitado. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-09 | Transición Válida (Checkout a Asset) | Status: **Deployable** / Sin asignar | **Checkout** → Asignar a otro **Asset** distinto | Activo queda asignado al asset destino (`assigned_type=App\Models\Asset`). Botón "Checkin" habilitado. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-10 | Transición Inválida (Auto-asignación) | Status: **Deployable** / Sin asignar | **Checkout** → Asignar el activo **a sí mismo** | Sistema lanza excepción `CheckoutNotAllowed`: *"You cannot check an asset out to itself"* (L528–530 de `Asset.php`). Operación rechazada. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-11 | Transición Inválida | Status: **Archived** (`archived=1`) / Asignado a usuario | **Checkin** | Sistema bloquea la acción. `availableForCheckIn()` retorna `false` porque `status.archived=1` (condición L499–501 no se cumple y `deleted_at=null`). | [Por completar por el equipo] | [Por completar por el equipo] |

---

## 5. Matriz de Trazabilidad
| Requisito Funcional | Casos de Prueba que lo verifican |
|---|---|
| RF-001 Gestión de Compañías | FUNC-PE-01 hasta FUNC-AVL-09 |
| RF-002 Gestión de Consumibles | FUNC-PE-10 hasta FUNC-PE-22 |
| RF-003 Lógica de Estados | FUNC-TD-01 hasta FUNC-TD-10 |
| RF-004 Transaccionalidad de Activos | FUNC-TE-01 hasta FUNC-TE-11 |

---

## 6. Conclusiones
La aplicación de técnicas de Caja Negra estructuradas según la norma ISO/IEC/IEEE 29119 permite diseñar un plan de validación eficiente orientado a descubrir defectos de interfaz y lógica de negocio en Snipe-IT . Al combinar la Partición de Equivalencia, el Análisis de Valores Límite, Tablas de Decisión y Transición de Estados, se optimiza la selección de escenarios, garantizando que los módulos asignados (`Company`, `Consumable`, `Statuslabel`, `Asset`) manejen correctamente datos válidos e inválidos. El presente documento queda como línea base para la ejecución de pruebas manuales y automatizadas en la interfaz web de la aplicación.