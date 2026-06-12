# Consolidación de Resultados y Cierre Técnico del Sprint 2

**Asignatura:** Pruebas de Software  
**Semestre Académico:** 2026-A  
**Docente:** Ing. Robert Edison Arisaca Mamani  
**Proyecto:** Snipe-IT — Sistema de Gestión de Activos de TI (Fork Institucional)  
**Responsable de Consolidación:** Jhastyn Jefferson Payehuanca Riquelme — Documentación / QA Analyst  
**Estado del Entregable:** Aprobado con acciones de remediación bloqueantes  

---

## 1. Resumen Ejecutivo del Ciclo de Pruebas

El Sprint 2 contempló el diseño, automatización y ejecución de pruebas de Caja Blanca y de persistencia sobre las reglas de negocio核心 (core) del sistema Snipe-IT. El objetivo primordial fue revertir la asimetría y el desequilibrio cualitativo identificado en la línea base del repositorio, inyectando pruebas unitarias y de integración de datos en los módulos de **Category, Asset Model, User y Depreciable**.

La suite funcional integrada alcanzó un **100% de éxito operativo (35/35 tests pasados)** en los entornos de integración continua (CI/CD), aislando la lógica de dominio de manera efectiva a nivel de servidor. No obstante, el ciclo técnico no se considera cerrado limpiamente debido a deudas de infraestructura local y ruido administrativo en los flujos automatizados de GitHub Actions.

---

## 2. Estado Detallado de la Suite de Pruebas (Auditoría ISO/IEC/IEEE 29119-3)

De acuerdo con las competencias del rol de QA Analyst, se presenta el estado métrico y de ejecución de los casos de prueba clasificados por su comportamiento en el pipeline:

### 2.1 Pruebas Unitarias y de Integración de Persistencia
*   **Planificadas vs. Ejecutadas:** Se integraron exitosamente **35 pruebas automatizadas** en PHPUnit.
*   **Resultados por Módulo:**
    *   `Category`: 12 tests ejecutados (100% de éxito).
    *   `Asset Model`: 9 tests ejecutados (100% de éxito).
    *   `User`: 9 tests ejecutados (100% de éxito).
    *   `Depreciable`: 5 tests ejecutados (100% de éxito).

### 2.2 Estado de Robustez y Control de Erreures

*   **Flaky Tests (Pruebas Intermitentes / Inestables):**  
    *   *Estado:* **Riesgo Identificado (Severidad Media — ID OBS-001)**.
    *   *Análisis Técnico:* Los archivos de prueba para `AssetModel` y `User` incluían concurrentemente los traits `DatabaseTransactions` y `LazilyRefreshDatabase`. Al operar de forma mutuamente excluyente sobre el ciclo de vida de la base de datos (truncados concurrentes versus rollbacks de transacciones), se introdujo un vector de intermitencia que provoca falsos positivos bajo ejecuciones masivas paralelas. Se decretó su remoción obligadora antes del cierre final.
*   **Skipped Tests (Pruebas Omitidas):**  
    *   *Estado:* **0% Omitidas.**
    *   *Análisis Técnico:* Ningún caso de prueba dentro del alcance funcional fue marcado con directivas de omisión (`$this->markTestSkipped()`). La totalidad de la lógica de negocio compiló y se ejecutó de forma contractual.
*   **Incomplete Tests / Infraestructura Rompible (Pruebas Incompletas):**  
    *   *Estado:* **Workflow EthicalCheck Declarado Incompleto / Muerto (ID ENV-003)**.
    *   *Análisis Técnico:* El pipeline automatizado en la nube `ethicalcheck.yml` colapsó debido a la desincorporación en el ecosistema de GitHub de la acción externa `apisec-inc/ethicalcheck-action`. El área de DevOps aplicó una desactivación paliativa en el commit `7fe0b4ccd` para evitar la contaminación con falsos negativos en el panel general de Actions. El archivo permanece como código muerto y su remoción física es mandatoria.

---

## 3. Consolidación de Métricas de Cobertura de Código

> [!WARNING]
> **Defecto Crítico de Control de Calidad (ID ENV-001):**
> La cobertura estática de código (líneas y ramas ejecutadas) **no ha sido cuantificada numéricamente (0% medido / "coverage: none")** en este Sprint. 

### Causa Raíz de la Incompatibilidad:
1.  **Crash en el Engine de Artisan:** Al ejecutar `php artisan test --coverage-html` en el entorno local de desarrollo, el CLI colapsa con la excepción fatal `Class "SebastianBergmann\Environment\Console" not found` en la línea 190 del componente `nunomaduro/collision`.
2.  **Transición del Framework:** El repositorio base se encuentra en una fase de transición hacia la arquitectura de Laravel 12, la cual exige versiones de PHPUnit donde la clase de consola de Sebastian Bergmann fue removida o refactorizada. Al retener dependencias heredadas incompatibles, el comando nativo aborta el proceso antes de inicializar la recolección estática.
3.  **Optimización del Pipeline CI/CD:** El entorno automatizado en la nube (GitHub Actions) fue configurado de forma explícita con la directiva `coverage: none` por el área de DevOps para acelerar los tiempos de compilación, dejando al equipo sin visibilidad numérica del porcentaje real de branch coverage.

### KPI de Remediación Obligatorio (Hito 3):
Restablecer el driver de cobertura (PCOV) en el entorno automatizado y unificar las dependencias locales para emitir reportes interactivos vía `--coverage-html`, fijando un umbral mínimo aprobatorio de **≥ 60% de branch/line coverage** sobre los modelos core.

---

## 4. Cierre Técnico y Recomendaciones Estratégicas

El balance técnico del Sprint 2 demuestra una paradoja común en proyectos de software de gran envergadura: **el producto web está sano y su lógica de negocio responde correctamente en aislamiento, pero la infraestructura de desarrollo y testing se encuentra degradada por deudas de configuración.** 

Que el sistema funcione perfectamente en el navegador pero explote al ejecutar Artisan confirma que las vías de ejecución web y CLI están desincronizadas debido al mapa de carga de clases de desarrollo (`require-dev`).

### Recomendaciones Innegociables para el Hito 3:

1.  **Unificación Absoluta del Entorno Local:** Sincronizar el `composer.json` y el `Dockerfile` de forma que la instrucción estándar de la arquitectura (`php artisan test`) funcione de manera nativa sin necesidad de desvíos o *workarounds* manuales (`vendor/bin/phpunit`).
2.  **Despliegue de un Entorno de QA Centralizado (Staging):** Configurar un servidor compartido neutral para la ejecución de pruebas de integración funcional y transaccional (licencias, checkouts). Confiar ciegamente en las laptops de los desarrolladores introduce fricción por diferencias de sistemas operativos (Windows vs Linux Docker); un entorno de staging unificado proveerá la **fuente de la verdad** definitiva para el equipo de QA.
3.  **Erradicación de Código Muerto:** Limpiar el pipeline de CI/CD eliminando físicamente el archivo `ethicalcheck.yml` para asegurar un historial de integración continua impecable y libre de ruido visual.
4.  **Institucionalización del Estándar Docblock:** Extender el uso obligatorio de identificadores de casos de prueba (`TC-ASM-XX`, `TC-USR-XX`) a la totalidad de los archivos de prueba para blindar la matriz de trazabilidad del proyecto.

---
<sub>**QA Analyst:** Jhastyn Payehuanca R. | **QA Lead / SM:** Jeanpiero Huamani C. | **Fecha:** 2026-06-12</sub>
---