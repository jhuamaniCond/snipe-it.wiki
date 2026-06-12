# Matriz de Trazabilidad y Cobertura de Pruebas — Sprint 2

Este documento establece la correlación bidireccional entre los módulos del sistema Snipe-IT, los casos de prueba definidos en la planificación académica, los ingenieros de automatización responsables y su estado de ejecución final en el pipeline de CI/CD al cierre del Sprint 2.

---

## 1. Matriz de Cobertura Detallada (Suite Automatizada PHPUnit)

Esta tabla detalla los casos de prueba específicos que fueron codificados e integrados en la suite de ejecución principal, alcanzando una tasa de éxito del 100% en los componentes funcionales evaluados.

| Módulo Core | ID Caso | Descripción del Escenario de Prueba | Tipo de Prueba | Responsable de Automatización | Estado en CI/CD |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Category** | CAT-01 / 12 | `isDeletable()` respeta permisos e integridad referencial. | Caja Blanca / Negocio | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-02 / 11 | `itemCount()` retorna conteo correcto por tipo polimórfico. | Caja Blanca / Lógica | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-03 / 06 | `getEula()` retorna la EULA propia de la categoría. | Caja Blanca / Negocio | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-03 / 07 | `getEula()` aplica fallback a la EULA global del sistema. | Caja Blanca / Borde | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-03 / 08 | `getEula()` retorna null si no hay configuración local ni global. | Caja Blanca / Borde | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-04 / 02 | Una categoría puede tener múltiples assets asociados. | Integración / Relación | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-05 / 01 | Validación estructural falla ante campos requeridos vacíos. | Componente / Validación | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-05 / 03 | Validación falla si se ingresa un `category_type` inválido. | Componente / Borde | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-05 / 04 | Atributo `name` debe ser único dentro del mismo `category_type`. | Componente / Unicidad | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-05 / 05 | Se permite el mismo `name` en diferentes `category_type`. | Componente / Borde | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-05 / 09 | Atributo `checkin_email` se castea correctamente a booleano. | Caja Blanca / Cast | Jeanpiero Huamani | ✅ Pass |
| **Category** | CAT-05 / 10 | Scope de consulta `requiresAcceptance` filtra adecuadamente. | Caja Blanca / Scope | Jeanpiero Huamani | ✅ Pass |
| **Asset Model** | ASM-01 | Validaciones de campos obligatorios (`name`, `category_id`). | Componente / Validación | Juan Sergio Zeballos | ✅ Pass |
| **Asset Model** | ASM-02 | Verificación de Mass Assignment de atributos fillable. | Seguridad / Modelo | Juan Sergio Zeballos | ✅ Pass |
| **Asset Model** | ASM-03 | Consistencia de relaciones con Category, Manufacturer y Depreciation. | Integración / Relación | Juan Sergio Zeballos | ✅ Pass |
| **Asset Model** | ASM-04 | Precisión del cálculo aritmético en `percentRemaining()`. | Caja Blanca / Negocio | Juan Sergio Zeballos | ✅ Pass |
| **Asset Model** | ASM-05 | Validación contractual de `isDeletable()` con assets vinculados. | Integración / Modelo | Juan Sergio Zeballos | ✅ Pass |
| **Asset Model** | ASM-06 | Comportamiento de los scopes `inCategory` y `requestableModels`. | Caja Blanca / Scope | Juan Sergio Zeballos | ✅ Pass |
| **Asset Model** | ASM-07 | Verificación de casting estricto de `category_id` a entero. | Caja Blanca / Cast | Juan Sergio Zeballos | ✅ Pass |
| **Asset Model** | ASM-08 | Validación del ciclo de vida completo de borrado lógico (Soft Delete). | Persistencia / Modelo | Juan Sergio Zeballos | ✅ Pass |
| **Asset Model** | ASM-09 | El método Presenter retorna la instancia de presentación correcta. | Caja Blanca / Estructura | Juan Sergio Zeballos | ✅ Pass |
| **User** | USR-01 | Validaciones requeridas obligatorias (`first_name`, `username`). | Componente / Validación | Juan Sergio Zeballos | ✅ Pass |
| **User** | USR-02 | El password se encripta mediante hashing seguro al persistir. | Seguridad / Mutador | Juan Sergio Zeballos | ✅ Pass |
| **User** | USR-03 | Atributos sensibles ocultos de forma estricta en la serialización. | Seguridad / Estructura | Juan Sergio Zeballos | ✅ Pass |
| **User** | USR-04 | Consistencia de relaciones con Location, Company y Manager. | Integración / Relación | Juan Sergio Zeballos | ✅ Pass |
| **User** | USR-05 | Jerarquía lógica de supervisión `isManagerOf` (directa e indirecta). | Caja Blanca / Negocio | Juan Sergio Zeballos | ✅ Pass |
| **User** | USR-06 | Ciclo de vida y aislamiento del Soft Delete en el modelo de usuario. | Persistencia / Modelo | Juan Sergio Zeballos | ✅ Pass |
| **User** | USR-07 | Unicidad del `username` restringida únicamente a registros activos. | Componente / Unicidad | Juan Sergio Zeballos | ✅ Pass |
| **User** | USR-08 | Presencia contractual activa del Trait `HasApiTokens` de Passport. | Integración / API | Juan Sergio Zeballos | ✅ Pass |
| **User** | USR-09 | Comportamiento técnico de flags específicos (VIP, LDAP, Employee Num). | Caja Blanca / Modelo | Juan Sergio Zeballos | ✅ Pass |
| **Depreciable** | DEP-01 | Validación matemática del cálculo de depreciación lineal estándar. | Caja Blanca / Negocio | Wilson Josue Turpo | ✅ Pass |
| **Depreciable** | DEP-02 | Verificación exacta del porcentaje de depreciación acumulada en el tiempo. | Caja Blanca / Negocio | Wilson Josue Turpo | ✅ Pass |
| **Depreciable** | DEP-03 | Validación de consistencia de la vida útil configurada en el modelo. | Caja Blanca / Validación | Wilson Josue Turpo | ✅ Pass |
| **Depreciable** | DEP-04 | Consistencia de la relación directa hacia la entidad AssetModel. | Integración / Relación | Wilson Josue Turpo | ✅ Pass |
| **Depreciable** | DEP-05 | Simulación de comportamiento lógico ante activos completamente depreciados. | Caja Blanca / Borde | Wilson Josue Turpo | ✅ Pass |

---

## 2. Trazabilidad de Requerimientos y Estado de Módulos (Plan vs. Real)

Esta matriz resume el nivel de cumplimiento del alcance definido originalmente en la organización de responsabilidades académicas frente al estado técnico de entrega.

| Componente de Software | Responsable de la Gestión | Casos Planificados | Casos Ejecutados | Estado Técnico Actual | Cobertura Funcional |
| :--- | :--- | :---: | :---: | :--- | :---: |
| **Category** | Jeanpiero Huamani / Jherson Imca | 8 | 12 | ✅ **Aprobado sin observaciones lógicas** | 100% |
| **Asset Model** | Juan Sergio Zeballos Perez | 12 | 9 | ⚠️ **Aprobado con Refactor Crítico** (OBS-001) | 75% |
| **User** | Juan Sergio Zeballos Perez | 14 | 9 | ⚠️ **Aprobado con Refactor Crítico** (OBS-001) | 64% |
| **Depreciable** | Wilson Josue Turpo Huanca | 5 | 5 | ✅ **Aprobado e integrado en pipeline** | 100% |
| **License / Seats** | Anette Isabel Gallegos | 16 | 0 | 🔄 **En Progreso** (Planificado para Hito 3 transaccional) | 0% |
| **Checkout / In** | Anette Isabel Gallegos / Jeanpiero H. | 7 | 0 | 🔄 **En Progreso** (Dependiente de la base) | 0% |
| **Accessory / Component** | Jherson David Imca Moncca | 8 | 0 | ⚠️ **Deuda Técnica** (Documentado en Línea Base) | 0% |
| **Permisos / Cifrado** | Jherson David Imca Moncca | 5 | 0 | ⚠️ **Deuda Técnica** (Postergado por inestabilidad ENV-001) | 0% |
| **Company / Statuslabel** | Jhastyn Jefferson Payehuanca | N/A | N/A | 📊 **Línea Base Analizada** (Brechas lógicas expuestas) | Documentado |

---

## 3. Resumen Métrico de Control de Calidad

> [!NOTE]
> **Métricas Generales del Cierre del Sprint 2:**
> *   **Total de Casos de Prueba Planificados (Módulos Core del Sprint):** 39 casos (8 Category, 12 AssetModel, 14 User, 5 Depreciable).
> *   **Total de Casos de Prueba Automatizados e Integrados:** 35 casos funcionales.
> *   **Tasa de Éxito de la Suite Corriente (PHPUnit):** **100%** (35 tests pasados de 35 ejecutados).
> *   **Cobertura de Código Estática (Line/Branch Coverage):** **No cuantificada numéricamente** por bloqueo técnico en la librería `collision` (Excepción ENV-001). Se establece como KPI de remediación obligatoria alcanzar un mínimo de **85%** en el Hito 3.

---
**Matriz Consolidada y Verificada por:** Jhastyn Jefferson Payehuanca Riquelme — *QA Analyst*  
**Firma de Control Técnico:** Jeanpiero Sixto Huamani Condori — *QA Lead / Scrum Master*  
**Fecha de Emisión:** 2026-06-12