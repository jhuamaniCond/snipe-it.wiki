# Informe de Ejecución de Pruebas Unitarias — Sprint 2

**Proyecto:** Snipe-IT (fork institucional) 
**Repositorio:** [jhuamaniCond/snipe-it](https://github.com/jhuamaniCond/snipe-it)  
**Versión del Informe:** 1.0  
**Fecha:** 2026-06-12  
**Responsable:** QA Lead 
**Estado General:** Aprobado con observaciones obligatorias

---

## 1. Introducción

El presente informe documenta la ejecución y resultados de las pruebas unitarias correspondientes al Sprint 2 del proyecto Snipe-IT. El objetivo principal de este ciclo de pruebas fue validar la lógica de negocio de los módulos **Category**, **Asset Model** y **User**, asegurando la integridad de las validaciones, relaciones, scopes y reglas de negocio implementadas en cada modelo.

Las pruebas fueron desarrolladas en dos ramas de trabajo paralelas:

| Rama | Módulos cubiertos | Responsabilidad |
|---|---|---|
| `pruebas-category` | Category | Tests de validación, EULA, scopes, permisos y conteo de ítems |
| `pruebas-asset-user` | Asset Model, User | Tests de validación, relaciones, soft delete, seguridad y jerarquía |

---

## 2. Estrategia de Pruebas

### 2.1 Herramientas y Stack Tecnológico

| Componente | Tecnología | Versión |
|---|---|---|
| Framework de Pruebas | PHPUnit | Integrado vía Laravel |
| Framework de Aplicación | Laravel | 11.x |
| Validación de Modelos | watson/validating | Integrado en modelos Eloquent |
| Contenedorización local | Docker + Docker Compose | Entorno reproducible |
| CI/CD | GitHub Actions | Pipelines automatizados |
| Base de Datos (CI) | MySQL 5.7 | Servicio en GitHub Actions |
| Versiones PHP probadas | PHP 8.2, 8.3, 8.4, 8.5 | Matriz de compatibilidad |

### 2.2 Metodología

- **Tipo de pruebas:** Unitarias y de integración a nivel de modelo (lógica de negocio).
- **Enfoque:** **Unitario y de Integración de Persistencia (Caja Blanca / Caja Gris).** Las pruebas han sido diseñadas con pleno conocimiento de la arquitectura interna de los modelos Eloquent, sus mutadores, relaciones de base de datos, validaciones estructurales y scopes de consulta. Se valida tanto el comportamiento funcional observable como la consistencia del estado de persistencia en la base de datos.
- **Gestión de datos:** Las pruebas utilizan `LazilyRefreshDatabase` para garantizar el aislamiento de datos entre ejecuciones. Se emplean Model Factories de Laravel para generar datos de prueba controlados.
- **Ejecución:** Las pruebas se ejecutan automáticamente en cada `push` y `pull_request` a través de tres pipelines de GitHub Actions (`tests-mysql.yml`, `tests-sqlite.yml`, `tests-postgres.yml`).

> [!IMPORTANT]
> **Sobre la cobertura de código (Code Coverage):** La cobertura de código **no ha sido cuantificada formalmente** en este Sprint debido a limitaciones en la configuración activa del pipeline (`coverage: none`). La obtención de métricas mediante PCOV o Xdebug constituye un vacío crítico de control para un enfoque de Caja Blanca.
> **KPI Obligatorio para el Hito 3:** Alcanzar una cobertura de código (branch/line coverage) mínima del **60%** para los módulos `Category`, `AssetModel` y `User`, automatizando la generación de reportes con la bandera `--coverage-html`.

### 2.3 Archivos de Prueba en Alcance

| Archivo | Ruta | Tests |
|---|---|---|
| `CategoryTest.php` | `tests/Unit/CategoryTest.php` | 2 |
| `Category_AddedTest.php` | `tests/Unit/Category_AddedTest.php` | 10 |
| `AssetModelTestImplementation.php` | `tests/Unit/AssetModelTestImplementation.php` | 9 |
| `UserTestImplementation.php` | `tests/Unit/UserTestImplementation.php` | 9 |

---

## 3. Resumen de Resultados

### 3.1 Resultado de Tests Funcionales

Los **tests funcionales de la suite principal** presentan una tasa de éxito del 100% (30/30). Sin embargo, la infraestructura del pipeline general en GitHub Actions se encuentra comprometida debido al fallo persistente del flujo automatizado **EthicalCheck-Workflow**, derivado de una dependencia rota de terceros (`apisec-inc/ethicalcheck-action`).

| Concepto | Estado |
|---|---|
| **Tests funcionales (PHPUnit)** | 30/30 — 100% de éxito |
| **Pipeline general (GitHub Actions)** | **Infraestructura No Limpia** (Flujo EthicalCheck fallido / Código Muerto) |

> [!WARNING]
> El 100% de éxito aplica **exclusivamente** a la ejecución de la lógica de negocio en PHPUnit. El estado del pipeline completo contiene errores de configuración que no deben ser omitidos ni confundidos con una entrega libre de incidencias operativas.

### 3.2 Resultados por Módulo

| Módulo | Total Tests | Exitosos | Fallidos | Tasa de Éxito |
|---|---|---|---|---|
| **Category** | 12 | 12 | 0 | 100% |
| **Asset Model** | 9 | 9 | 0 | 100% |
| **User** | 9 | 9 | 0 | 100% |
| **Total (funcionales)** | **30** | **30** | **0** | **100%** |

### 3.3 Desglose de Casos de Prueba — Category (12 tests)

| # | Caso de Prueba | Tipo | Resultado |
|---|---|---|---|
| 1 | Validación falla con campos vacíos | Validación | Pass |
| 2 | Una categoría puede tener assets asociados | Relación | Pass |
| 3 | Validación falla con `category_type` inválido | Validación / Borde | ✅ Pass |
| 4 | Nombre debe ser único dentro del mismo `category_type` | Validación / Unicidad | ✅ Pass |
| 5 | Mismo nombre permitido en distintos `category_type` | Validación / Borde | ✅ Pass |
| 6 | `getEula()` retorna EULA propia de la categoría | Lógica de negocio | ✅ Pass |
| 7 | `getEula()` fallback a EULA por defecto | Lógica de negocio | ✅ Pass|
| 8 | `getEula()` retorna null sin EULA local ni global | Lógica de negocio / Borde | ✅ Pass |
| 9 | Atributo `checkin_email` se castea a entero booleano | Cast / Modelo | ✅ Pass |
| 10 | Scope `requiresAcceptance` filtra correctamente | Scope | ✅ Pass |
| 11 | `itemCount()` retorna conteo correcto por tipo (accessory, consumable, component, license) | Lógica polimórfica | ✅ Pass |
| 12 | `isDeletable()` respeta permisos e integridad referencial | Permisos / Negocio | ✅ Pass |

### 3.4 Desglose de Casos de Prueba — Asset Model (9 tests)

| # | ID | Caso de Prueba | Tipo | Resultado |
|---|---|---|---|---|
| 1 | TC-ASM-01 | Validaciones requeridas (`name`, `category_id`) | Validación | ✅ Pass |
| 2 | TC-ASM-02 | Mass Assignment de atributos fillable | Seguridad | ✅ Pass |
| 3 | TC-ASM-03 | Relaciones: Category, Manufacturer, Depreciation | Relación | ✅ Pass |
| 4 | TC-ASM-04 | Cálculo de `percentRemaining()` | Lógica de negocio | ✅ Pass |
| 5 | TC-ASM-05 | `isDeletable()` con y sin assets vinculados | Integridad | ✅ Pass |
| 6 | TC-ASM-06 | Scopes `inCategory` y `requestableModels` | Scope | ✅ Pass |
| 7 | TC-ASM-07 | Casting de `category_id` a entero | Cast / Modelo | ✅ Pass |
| 8 | TC-ASM-08 | Ciclo de vida de Soft Delete | Persistencia | ✅ Pass |
| 9 | TC-ASM-09 | Presenter retorna instancia correcta | Presentación | ✅ Pass |

### 3.5 Desglose de Casos de Prueba — User (9 tests)

| # | ID | Caso de Prueba | Tipo | Resultado |
|---|---|---|---|---|
| 1 | TC-USR-01 | Validaciones requeridas (`first_name`, `username`) | Validación | ✅ Pass |
| 2 | TC-USR-02 | Password se hashea al guardar | Seguridad | ✅ Pass |
| 3 | TC-USR-03 | Atributos sensibles ocultos en serialización | Seguridad | ✅ Pass |
| 4 | TC-USR-04 | Relaciones: Location, Company, Manager | Relación | ✅ Pass |
| 5 | TC-USR-05 | Jerarquía `isManagerOf` (directa e indirecta) | Lógica de negocio | ✅ Pass |
| 6 | TC-USR-06 | Soft Delete de usuario | Persistencia | ✅ Pass |
| 7 | TC-USR-07 | Username único entre registros no eliminados | Validación / Unicidad | ✅ Pass |
| 8 | TC-USR-08 | Trait `HasApiTokens` de Passport presente | Integración | ✅ Pass |
| 9 | TC-USR-09 | Flags técnicos: VIP, LDAP Import, Employee Number | Modelo | ✅ Pass |

---

## 4. Evidencia de Ejecución

### 4.1 Pipeline CI/CD — GitHub Actions

La fuente de verdad absoluta para la validación del código son los entornos limpios del pipeline de GitHub Actions.

🔗 **Historial de ejecuciones:** [GitHub Actions — jhuamaniCond/snipe-it](https://github.com/jhuamaniCond/snipe-it/actions)

| Workflow | Archivo | Motor de BD | Estado |
|---|---|---|---|
| Tests in MySQL | `tests-mysql.yml` | MySQL 5.7 | ✅ Operativo |
| Tests in PostgreSQL | `tests-postgres.yml` | PostgreSQL | ✅ Operativo |
| Tests in SQLite | `tests-sqlite.yml` | SQLite | ✅ Operativo |
| EthicalCheck | `ethicalcheck.yml` | N/A | ❌ **Código Muerto** (Eliminación pendiente) |

### 4.2 Captura de Pantalla del Pipeline

📎 **Archivo:** `image_76ae9c.png`

> **Nota de Control:** La captura evidencia la correcta ejecución de las suites de PHPUnit sobre MySQL, Postgres y SQLite. Paralelamente, registra la falla del flujo `EthicalCheck` por desactualización de dependencias en el ecosistema de GitHub. Este error de configuración ha sido aislado y se ha determinado su remoción directa del repositorio.

### 4.3 Ramas y Commits Asociados

| Rama | Commit | Descripción |
|---|---|---|
| `pruebas-category` | `ee3274de3` | Inclusión de la suite extendida de Category |
| `pruebas-asset-user` | `26f18085f` | Casos de prueba e implementación para Asset Model y User |
| `master` | `7fe0b4ccd` | Desactivación paliativa de EthicalCheck por error en GitHub |

---

## 5. Análisis y Hallazgos

### 5.1 Hallazgos de Entorno e Infraestructura

| ID | Impacto | Descripción | Estado |
|---|---|---|---|
| **ENV-001** | 🔴 **CRÍTICO / BLOQUEANTE** | **Inestabilidad del entorno local Docker.** El comando estándar `php artisan test` colapsa con la excepción `Class "SebastianBergmann\Environment\Console" not found` debido a una desincronización entre `nunomaduro/collision` y la versión de la suite. Depender del desvío manual (`vendor/bin/phpunit`) representa un riesgo operativo inaceptable que destruye el feedback inmediato del desarrollador. **Se requiere** la unificación del entorno de ejecución como condición innegociable antes de finalizar el Hito 3. | ❌ Solución definitiva pendiente |
| **ENV-002** | 🟡 **Medio** | Ausencia de la variable `MYSQL_ROOT_PASSWORD` en el manifiesto `docker-compose.yml` Introduce alertas innecesarias en la inicialización de contenedores y contaminación de logs. | ⚠️ Pendiente |
| **ENV-003** | 🟡 **Medio** | Persistencia de código muerto. El archivo `ethicalcheck.yml` permanece en el directorio `.github/workflows/` generando ruido visual en el historial de Actions, a pesar de depender de una acción inexistente. | ⚠️ Requiere eliminación total |

> [!CAUTION]
> **Sobre ENV-001:** Un entorno local que no responde al comando estándar de la arquitectura de la aplicación (`php artisan test`) degrada la productividad y eleva el riesgo de regresiones inadvertidas. Confiar ciegamente en que "pasa en el CI" es una mala práctica de ingeniería. La unificación del comando es un entregable crítico obligatorio para la próxima iteración.

### 5.2 Observaciones Técnicas de Código

| ID | Severidad | Observación |
|---|---|---|
| **OBS-001** | 🟡 **Media — Riesgo de Flaky Tests** | Los archivos `AssetModelTestImplementation.php` y `UserTestImplementation.php` incluyen el trait `DatabaseTransactions` de forma redundante y conflictiva con `LazilyRefreshDatabase` del TestCase base. Esta coexistencia de manejadores de transacciones genera un comportamiento mutuamente excluyente que induce a la intermitencia de los tests. **Se requiere** remover el trait antes de cualquier operación de merge. |
| **OBS-002** | 🟢 **Menor** | El archivo `Category_AddedTest.php` viola las convenciones de nomenclatura de archivos PSR-4/PSR-12 (uso de guiones bajos). **Se requiere** renombrar a `CategoryExtendedTest.php` en el Hito 3. |
| **OBS-003** | ✅ **Fortaleza** | Los archivos de `pruebas-asset-user` integran bloques docblock con identificadores únicos de casos de prueba (TC-ASM-XX, TC-USR-XX) correlacionados con la Wiki. Se establece esta práctica como el estándar técnico innegociable del equipo para asegurar la trazabilidad. |

### 5.3 Cobertura Funcional Alcanzada

> [!WARNING]
> **Nota sobre Cobertura:** La matriz subsecuente describe la cobertura a nivel funcional de reglas de negocio evaluadas, **no la cobertura de código (lines/branches)**, la cual se mantiene sin cuantificar formalmente debido a la inactividad de PCOV en el pipeline principal. El compromiso ineludible para el Hito 3 es habilitar la bandera `--coverage-html`.

| Área de Cobertura Funcional | Category | Asset Model | User |
|---|---|---|---|
| Validaciones de campos requeridos | ✅ | ✅ | ✅ |
| Validaciones de unicidad | ✅ | — | ✅ |
| Relaciones Eloquent | ✅ | ✅ | ✅ |
| Scopes de consulta | ✅ | ✅ | — |
| Lógica de negocio (`getEula`, `percentRemaining`, `isManagerOf`) | ✅ | ✅ | ✅ |
| Seguridad (hashing, hidden attributes, mass assignment) | — | ✅ | ✅ |
| Soft Delete | — | ✅ | ✅ |
| Permisos (`isDeletable`) | ✅ | ✅ | — |
| Casting de atributos | ✅ | ✅ | — |
| Presenter | — | ✅ | — |
| Integración (Passport trait) | — | — | ✅ |
| **Cobertura de Código Estática (Líneas/Ramas)** | **No medida** | **No medida** | **No medida** |

---

## 6. Conclusión

La suite principal del Sprint 2 ha alcanzado un comportamiento funcional correcto, registrando un **100% de éxito en los 30 casos de prueba unitarios ejecutados** (12 Category, 9 Asset Model, 9 User). Los tres componentes del sistema demuestran estabilidad lógica en aislamiento.

Sin embargo, el proceso de entrega se encuentra condicionado por fallas de configuración en la infraestructura de CI/CD (ruido por código muerto en EthicalCheck) y una inestabilidad severa en el entorno local (Docker) que restringe la fluidez del desarrollo. 

### Acciones Requeridas e Innegociables para el Hito 3

> [!CAUTION]
> Las actividades listadas a continuación poseen carácter de **Obligatorias**. No constituyen sugerencias ni recomendaciones opcionales.

| # | Acción Técnica Requerida | Responsable | Prioridad |
|---|---|---|---|
| 1 | **Unificar Entorno de Ejecución:** Reparar las dependencias del contenedor de forma que el comando nativo `php artisan test` se ejecute limpiamente y sin excepciones de clases faltantes. Un entorno local roto es un bloqueante total para el Hito 3. | Equipo DevOps / Backend | 🔴 **Crítica** |
| 2 | **Eliminar `use DatabaseTransactions`** de las clases `AssetModelTestImplementation.php` y `UserTestImplementation.php` para suprimir el riesgo latente de *flaky tests* por conflicto con el TestCase base. | Equipo pruebas-asset-user | 🔴 **Crítica** |
| 3 | **Eliminar definitivamente el archivo `ethicalcheck.yml` del repositorio.** Erradicar el código muerto del pipeline para asegurar un historial de integración continua limpio y libre de ruido visual. | Equipo DevOps | 🔴 **Crítica** |
| 4 | **KPI de Cobertura:** Configurar de forma activa la extensión PCOV en el entorno y establecer como meta un umbral de cobertura de código (branch/line coverage) **≥ 60%** verificado formalmente mediante reportes HTML. | QA Lead + DevOps | 🟡 **Alta** |
| 5 | **Estandarizar docblocks** incorporando obligatoriamente los IDs de casos de prueba (TC-XXX-XX) en toda la suite de pruebas del proyecto para mantener una trazabilidad impecable. | Todo el equipo | 🟡 **Alta** |
| 6 | **Renombrar `Category_AddedTest.php`** a `CategoryExtendedTest.php` para cumplir de forma estricta con el estándar de nombres PSR-4. | Equipo pruebas-category | 🟢 Normal |
| 7 | **Agregar anotaciones `@group`** en las cabeceras de cada clase para segmentar y permitir ejecuciones aisladas por módulo (`@group category`, `@group user`, `@group asset`). | Todo el equipo | 🟢 Normal |

---

**Aprobado por:** QA Lead  
**Estado:** Aprobado con observaciones obligatorias y bloqueantes  
**Fecha de aprobación:** 2026-06-12  
**Próxima revisión:** Hito 3