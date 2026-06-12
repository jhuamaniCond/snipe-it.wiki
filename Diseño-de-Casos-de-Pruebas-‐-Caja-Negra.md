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
| Versión | Autor(es) | Descripción 
|---|---|---|
| 1.0 | Jhastyn Payehuanca Riquelme | Versión inicial del documento. Diseño de pruebas de Caja Negra (PE, AVL, Tablas de Decisión, Transición de Estados).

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
**Justificación:** Se utiliza la técnica de Partición de Equivalencia para validar las funcionalidades que involucran entradas estructuradas, como los formularios de creación de `Company` y `Consumable`. Esta técnica permite dividir los datos de entrada en clases válidas (ej. correos bien formateados) e inválidas (ej. cadenas vacías o textos en campos enteros), reduciendo la cantidad de casos necesarios para lograr una cobertura significativa.

#### 3.1.2. Análisis de Valores Límite
**Justificación:** El sistema Snipe-IT contiene múltiples campos con restricciones específicas en longitud (ej. 255 caracteres en nombres) y lógica numérica (ej. cantidades máximas en inventario). Por ello, se aplica el Análisis de Valores Límite para validar que dichos campos cumplan con sus restricciones justo en los extremos permitidos de la base de datos.

#### 3.1.3. Tabla de Decisión
**Justificación:** Snipe-IT permite configuraciones avanzadas en los `Statuslabel` que dependen de múltiples condiciones booleanas (flags) interactuando entre sí. La Tabla de Decisión se aplica para modelar y verificar todas las combinaciones lógicas de los estados *pending*, *archived* y *deployable*, asegurando que el sistema resuelva correctamente el tipo final del estado sin ambigüedades.

#### 3.1.4. Transición de Estados
**Justificación:** En Snipe-IT, los activos (`Assets`) tienen estados definidos que controlan su ciclo de vida (ej. Disponible, Asignado, Archivado) . La técnica de Transición de Estados se implementa para garantizar que los cambios ocurran correctamente ante acciones de Checkout y Checkin. Se valida, por ejemplo, que el sistema bloquee el Checkin de un activo que ya se encuentra disponible en almacén.

---

## 4. Casos de Prueba 
### 4.1. Estructura de Casos de Prueba
Cada caso de prueba será descrito siguiendo una estructura estandarizada:
*   **ID Prueba:** Código identificador único del caso de prueba.
*   **Técnica:** Técnica de caja negra utilizada para diseñar el caso.
*   **Formulario / Campo:** Elemento exacto bajo prueba.
*   **Datos de Entrada:** Información o parámetros requeridos para ejecutar la prueba.
*   **Resultado Esperado:** Comportamiento esperado por el sistema.
*   **Resultado Obtenido y Estado:** [Por completar durante la fase de ejecución].

### 4.2. Desarrollo de los Casos de prueba

#### Catálogo 1: Formularios de Company y Consumables (PE y AVL)

| ID Prueba | Técnica | Formulario y Campo | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|---|---|---|---|---|---|---|
| FUNC-PE-01 | PE — Clase Válida | Company › `name` | `"Empresa Demo S.A."` | Registro creado exitosamente | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-02 | PE — Clase Inválida | Company › `name` | `""` (cadena vacía) | Error de validación: *"The name field is required"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-03 | AVL — Límite Superior Exacto | Company › `name` | Cadena de exactamente **255** caracteres | Registro creado exitosamente | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-04 | AVL — Límite Superior +1 | Company › `name` | Cadena de **256** caracteres | Error: *"The name may not be greater than 255 characters"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-05 | PE — Clase Inválida | Company › `email` | `"no-es-un-email"` | Error: *"The email must be a valid email address"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-06 | PE — Clase Válida | Consumable › `qty` | `100` | Registro creado con `qty = 100` | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-07 | AVL — Límite Inferior -1 | Consumable › `qty` | `-1` | Error: *"The qty must be at least 0"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-AVL-08 | AVL — Límite Superior +1 | Consumable › `qty` | `100000` | Error: *"The qty may not be greater than 99999"* | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-PE-09 | PE — Clase Inválida | Consumable › `purchase_cost` | `-0.01` | Error: *"The purchase cost must be greater than or equal to 0"* | [Por completar por el equipo] | [Por completar por el equipo] |

#### Catálogo 2: Lógica de Status Label (Tabla de Decisión)

| ID Prueba | Técnica | Combinación de Checkboxes (`pending` / `archived` / `deployable`) | Estado Final Esperado en Sistema | Resultado Obtenido | Estado |
|---|---|---|---|---|---|
| FUNC-TD-01 | Tabla de Decisión — Regla Válida | `pending=1` / `archived=0` / `deployable=0` | Status Label creado con tipo **`pending`**. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-02 | Tabla de Decisión — Regla Válida | `pending=0` / `archived=1` / `deployable=0` | Status Label creado con tipo **`archived`**. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-03 | Tabla de Decisión — Regla Válida | `pending=0` / `archived=0` / `deployable=1` | Status Label creado con tipo **`deployable`**. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-04 | Tabla de Decisión — Regla Válida | `pending=0` / `archived=0` / `deployable=0` | Status Label creado con tipo **`undeployable`**. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TD-05 | Tabla de Decisión — Todos Marcados | `pending=1` / `archived=1` / `deployable=1` | Sistema retorna tipo **`deployable`** (fallback o bloqueo de formulario). | [Por completar por el equipo] | [Por completar por el equipo] |

#### Catálogo 3: Flujo de Inventario - Checkout/Checkin (Transición de Estados)

| ID Prueba | Técnica | Estado Actual del Activo | Acción (Checkout / Checkin) | Estado Final Esperado | Resultado Obtenido | Estado |
|---|---|---|---|---|---|---|
| FUNC-TE-01 | Transición Válida | Status: **Deployable** / Sin asignar | **Checkout** a Usuario | Estado cambia a **Deployed**. Botón "Checkin" habilitado. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-02 | Transición Válida | Status: **Deployed** | **Checkin** | Activo regresa a **Deployable**. Botón "Checkout" habilitado. | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-03 | Transición Inválida | Status: **Deployable** / Sin asignar | **Checkin** | Sistema bloquea acción (activo no asignado). | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-04 | Transición Inválida | Status: **Archived** / Sin asignar | **Checkout** | Sistema bloquea acción (activo archivado no disponible). | [Por completar por el equipo] | [Por completar por el equipo] |
| FUNC-TE-05 | Transición Inválida | Status: **Deployable** / Sin asignar | **Checkout** a sí mismo | Sistema lanza error: no se puede asignar un activo a sí mismo. | [Por completar por el equipo] | [Por completar por el equipo] |

---

## 5. Matriz de Trazabilidad
| Requisito Funcional | Casos de Prueba que lo verifican |
|---|---|
| RF-001 Gestión de Compañías | FUNC-PE-01, FUNC-PE-02, FUNC-AVL-03, FUNC-AVL-04, FUNC-PE-05 |
| RF-002 Gestión de Consumibles | FUNC-PE-06, FUNC-AVL-07, FUNC-AVL-08, FUNC-PE-09 |
| RF-003 Lógica de Estados | FUNC-TD-01, FUNC-TD-02, FUNC-TD-03, FUNC-TD-04, FUNC-TD-05 |
| RF-004 Transaccionalidad de Activos | FUNC-TE-01, FUNC-TE-02, FUNC-TE-03, FUNC-TE-04, FUNC-TE-05 |

---

## 6. Conclusiones
La aplicación de técnicas de Caja Negra estructuradas según la norma ISO/IEC/IEEE 29119 permite diseñar un plan de validación eficiente orientado a descubrir defectos de interfaz y lógica de negocio en Snipe-IT. Al combinar la Partición de Equivalencia, el Análisis de Valores Límite, Tablas de Decisión y Transición de Estados, se optimiza la selección de escenarios, garantizando que los módulos asignados (`Company`, `Consumable`, `Statuslabel`, `Asset`) manejen correctamente datos válidos e inválidos. El presente documento queda como línea base para la ejecución de pruebas manuales y automatizadas en la interfaz web de la aplicación.