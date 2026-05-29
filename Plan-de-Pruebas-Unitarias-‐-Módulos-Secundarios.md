# Plan de Pruebas Unitarias - Módulos Secundarios (Sprint 1)

## 1. Identificación de Métodos Críticos
Tras analizar el código fuente en `app/Models/` y auditar la suite de pruebas existente, se han identificado los siguientes métodos críticos. Cabe destacar que algunas reglas de negocio están siendo probadas a nivel de integración/API (`tests/Feature/`), pero carecen de pruebas unitarias aisladas (`tests/Unit/`), representando deuda técnica que este plan busca cubrir:

* **AccessoryModel (`Accessory.php`):**
    * `isDeletable()`: Regla de integridad crítica (depende de `checkouts_count === 0`). Actualmente sin cobertura en la suite unitaria.
    * `percentRemaining()`: Se auditará la cobertura existente para agregar escenarios de estrés o límites matemáticos.
* **ConsumableModel (`Consumable.php`):**
    * `isDeletable()`: Requiere validar la puerta de enlace (Gate). No testeado aisladamente.
    * Atributos dinámicos: Reglas de validación estricta para disparadores de `min_amt`.
* **ComponentModel (`Component.php`):**
    * `numCheckedOut()` y caché: Requiere validar la invalidación de la caché `sum_unconstrained_assets` al ejecutarse el método `booted()`.
* **DepartmentModel (`Department.php`):**
    * `isDeletable()`: Restricción crítica de borrado en cascada (usuarios asignados). El repositorio actual delega esta evaluación a los Feature Tests de la API (`DeleteDepartmentsTest`), por lo que se requiere construir su equivalente Unitario para aislar el Modelo.

---

## 2. Documentación de Casos de Prueba (15 TC)

Se han diseñado 15 casos de prueba enfocados en los métodos críticos descritos anteriormente:

| ID | Módulo | Método / Acción | Descripción del Caso de Prueba | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | `Accessory` | Creación | Crear un accesorio con los campos obligatorios del array `$rules`. | Retorna `true` y se registra en BD. |
| **TC-02** | `Accessory` | Validación | Intentar crear un accesorio sin el campo `name`. | Falla la validación; no se guarda. |
| **TC-03** | `Accessory` | `percentRemaining()` | Ejecutar método en un accesorio con stock parcial. | Retorna el porcentaje (ej. 50%) exacto. |
| **TC-04** | `Accessory` | `isDeletable()` | Intentar eliminar un accesorio que tiene asignaciones activas. | Retorna `false` y bloquea el SoftDelete. |
| **TC-05** | `Consumable` | Creación | Crear un consumible con cantidad mínima (`min_amt`) de alerta configurada. | Guarda correctamente con la alerta activada. |
| **TC-06** | `Consumable` | `numRemaining()` | Asignar un consumible y verificar que el stock restante baje en 1. | Stock total se reduce correctamente. |
| **TC-07** | `Consumable` | Asignación | Intentar asignar un consumible cuando `qty` (cantidad total) es 0. | Rechaza la acción; lanza error/excepción. |
| **TC-08** | `Consumable` | `isDeletable()` | Eliminar un consumible que no tiene usuarios asignados. | Retorna `true` y ejecuta el SoftDelete. |
| **TC-09** | `Component` | `unconstrainedAssets`| Asignar un componente a un Activo de una compañía diferente. | La relación ignora el Scope y retorna éxito. |
| **TC-10** | `Component` | `numCheckedOut()` | Asignar múltiples cantidades y forzar recalcular la caché (`$recalculate = true`). | Retorna la suma exacta asignada en la tabla pivote. |
| **TC-11** | `Component` | Validación | Intentar guardar `purchase_cost` con un valor negativo. | Falla la regla `gte:0` del modelo. |
| **TC-12** | `Component` | Relaciones | Invocar `$component->company()` en un registro válido. | Retorna la instancia de `Company` correcta. |
| **TC-13** | `Department` | Creación | Crear departamento validando la regla `is_unique_across_company_and_location`. | Retorna éxito solo si la combinación es única. |
| **TC-14** | `Department` | Relaciones | Asignar un `manager_id` (Usuario) válido al departamento. | Se establece la relación jerárquica en BD. |
| **TC-15** | `Department` | `isDeletable()` | Intentar eliminar un departamento que tiene usuarios (`users_count > 0`). | Retorna `false`; bloquea borrado para evitar huérfanos. |

---

## 3. Revisión de Tests Existentes y Matriz de Cobertura

Se ha realizado una revisión del repositorio oficial. Los archivos de pruebas unitarias para estos modelos existen y están ubicados en la raíz del directorio `tests/Unit/`. 

A continuación, se presenta la clasificación y la Matriz de Cobertura Inicial para el Sprint 1:

| Módulo (Modelo) | Archivo Encontrado | Cobertura Unitaria Detectada | Brechas de Cobertura (Deuda Técnica) |
| :--- | :--- | :--- | :--- |
| **Accessory** | `AccessoryTest.php` | Instanciación básica del modelo (Factories) y lógicas matemáticas base. | Reglas de bloqueo de borrado lógico (`isDeletable`). |
| **Consumable** | `ConsumableTest.php` | Creación simple y validación de tipos de datos matemáticos. | Concurrencia de stock al llegar a 0 y alertas del campo `min_amt`. |
| **Component** | `ComponentTest.php` | Relaciones estándar de Eloquent y verificación de asignación (Company Scope). | Tests sobre el método de limpieza de caché `booted()` y recálculos forzados. |
| **Department** | *(No en tests/Unit)* | Evalúa `isDeletable` pero únicamente en Feature Tests (`DeleteDepartmentsTest`). | Aislar y testear unitariamente validaciones estrictas de unicidad compuesta y borrado. |

**Conclusión del Sprint 1:** La base de pruebas unitarias existe pero es insuficiente para la lógica crítica de negocio. Durante el Sprint 2, el equipo utilizará PHPUnit para inyectar los 15 Casos de Prueba (TC) aquí documentados y subsanar esta deuda técnica.