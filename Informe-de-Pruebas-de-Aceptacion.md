# Informe de Pruebas de Aceptación

> **Test Completion Report / Acta de Aceptación** conforme a **ISO/IEC/IEEE 29119-3**. Reporta la evaluación de los criterios de aceptación planificados en el [Plan de Pruebas de Aceptación](Plan-de-Pruebas-de-Aceptacion). El Plan planifica los criterios; este Informe emite el **veredicto de aceptación** con su evidencia.

| Campo | Detalle |
|-------|---------|
| **Documento** | Informe de Pruebas de Aceptación — Snipe-IT |
| **Versión** | 1.0 |
| **Hito / Sprint** | Hito 3 (Sprint 3–4) — cierre |
| **Nivel de prueba** | Aceptación (validación desde la perspectiva del usuario/stakeholder) |
| **Técnica** | Aceptación basada en evidencia verificada de los niveles inferiores (funcional, integración y sistema) + comprobación de comportamiento sobre la app desplegada |
| **Entorno** | App desplegada con Docker Compose — `http://localhost:8000` (staging) |
| **Fecha de evaluación** | 2026-07-10 |
| **Estándar** | ISO/IEC/IEEE 29119-3 · criterios de aceptación en formato Dado–Cuando–Entonces |

---

## 1. Resumen ejecutivo

Se evaluaron los **7 criterios de aceptación** (ACC-01…ACC-07) definidos en el Plan, redactados como historias de usuario con criterio verificable (Dado–Cuando–Entonces). Cada criterio se validó **contra la evidencia ya ejecutada y verde** en los niveles inferiores del proceso de pruebas:

- **Funcional (Hito 2):** casos CPF-XX (caja negra) sobre los requisitos RF-01…RF-08.
- **Integración (Hito 3):** suite `tests/Feature` (1649 PASS) + el aporte propio del grupo en `tests/Feature/Integracion/` (24 casos: FI-01/02/03, INT-07/11/12/13, CPF-08), **cerrado al 100 %** — ver [Informe de Pruebas de Integración](Informe-de-Pruebas-de-Integracion) v1.2.
- **Sistema (Hito 3):** controles no funcionales HTTP (seguridad 302 + cabeceras, rendimiento TTFB ≈0.08 s, fiabilidad 404) ejecutados y verdes — ver [Informe de Pruebas de Sistema](Informe-de-Pruebas-de-Sistema) v1.2.

**Veredicto global: PRODUCTO ACEPTADO CON OBSERVACIÓN.** Los 7 criterios de aceptación se consideran **satisfechos por evidencia verificada** de los niveles funcional, de integración y de sistema. La única observación abierta es que la **revalidación E2E por la interfaz gráfica** (Laravel Dusk) se encuentra **en estabilización** (la corrida en CI aún no está en verde, ver Informe de Sistema §5.4); esta revalidación **confirma por la UI** criterios ya verificados por código, por lo que **no bloquea la aceptación funcional** pero se deja registrada como trabajo de cierre. **No hay defectos de severidad alta abiertos** (el defecto INC-02, hallado en FI-02, fue corregido y verificado).

---

## 2. Base de la prueba

- **Plan de referencia:** [Plan de Pruebas de Aceptación](Plan-de-Pruebas-de-Aceptacion) v1.0.
- **Perspectiva:** usuario/stakeholder; criterios expresados como valor de negocio, no como detalle técnico.
- **Trazabilidad:** cada ACC-XX se vincula a un RF-XX y a los niveles inferiores en la [Matriz de Trazabilidad](Matriz-de-Trazabilidad).
- **Criterio metodológico:** conforme a ISO 29119, la aceptación se sustenta en la evidencia acumulada del proceso de pruebas. Un criterio se declara **Aceptado** cuando su comportamiento de negocio está respaldado por al menos un nivel de prueba **ejecutado y verde**; se declara **Aceptado con observación** cuando, además, resta una confirmación complementaria (aquí, el E2E por UI en estabilización).

---

## 3. Evaluación de criterios de aceptación

| ID | Historia de usuario | Criterio (Dado–Cuando–Entonces) | Evidencia de respaldo | Veredicto |
|----|---------------------|----------------------------------|-----------------------|-----------|
| ACC-01 | Registrar activos | Dado un modelo y un estado, cuando registro un activo con tag único, entonces aparece en el inventario | RF-01 (CPF-01/02 funcional) · INT-01 (integración) · E2E-02 (diseñado) | ✅ Aceptado |
| ACC-02 | Asignar activos a empleados | Dado un activo disponible, cuando lo asigno a un usuario, entonces queda registrado como entregado | RF-02 (CPF-03) · INT-01 · **FI-01/FI-02** (inyección de fallas; **INC-02 corregido**) · E2E-03 (diseñado) | ✅ Aceptado |
| ACC-03 | Recuperar activos | Dado un activo asignado, cuando registro su devolución, entonces vuelve a estar disponible | RF-03 (CPF-04) · INT-02 · **FI-03** (doble checkout rechazado, sin doble asignación) · E2E-04 (diseñado) | ✅ Aceptado |
| ACC-04 | Controlar asientos de licencia | Dado una licencia con N asientos, cuando asigno asientos, entonces la disponibilidad se actualiza y no permite exceder N | RF-04/05 (CPF-06/07) · INT-04 · **CPF-08** (`LicenseSeatExhaustionTest`: agotamiento sin sobre-asignación, verde) · E2E-05 (diseñado) | ✅ Aceptado |
| ACC-05 | Controlar consumibles | Dado un consumible con stock, cuando lo entrego, entonces el stock disminuye y se bloquea al agotarse | RF-06 (CPF-09) · INT-05 (integración) | ✅ Aceptado |
| ACC-06 | Control de acceso | Dado un usuario sin permisos, cuando intenta una acción restringida, entonces el sistema la deniega | INT-08 (autorización por política) · NF-SEC-01 (ruta protegida → 302) · cabeceras de seguridad (Sistema §5.1) | ✅ Aceptado |
| ACC-07 | Aislamiento multiempresa (FMCS) | Dado FMCS activo, cuando un usuario navega, entonces solo ve entidades de su empresa | **INT-07** (`FmcsCrossCompanyTest`: bloqueo de checkout cruzado entre empresas, verde) | ✅ Aceptado |

> Todos los criterios cuentan con al menos un nivel de prueba **ejecutado y verde**. La columna E2E "(diseñado)" indica el recorrido por UI que **revalidará** el criterio una vez estabilizada la corrida Dusk; no es la única evidencia del criterio.

---

## 4. Registro de aceptación (acta)

| ID | Criterio | Veredicto | Evidencia | Observación |
|----|----------|-----------|-----------|-------------|
| ACC-01 | Activo registrado | ✅ Aceptado | Informe Integración §3 (INT-01) · Informe Funcional (CPF-01/02) | Revalidación E2E-02 por UI pendiente (no bloqueante) |
| ACC-02 | Activo asignado | ✅ Aceptado | Informe Integración §3 (INT-01, FI-01/02) | Defecto INC-02 detectado y **corregido** |
| ACC-03 | Activo recuperado | ✅ Aceptado | Informe Integración §3 (INT-02, FI-03) | Sin doble asignación de estado |
| ACC-04 | Control de asientos | ✅ Aceptado | Informe Integración §3 (INT-04, CPF-08) | No permite exceder N asientos |
| ACC-05 | Control de stock | ✅ Aceptado | Informe Integración (INT-05, `Consumables/`) | Bloqueo al agotar stock |
| ACC-06 | Control de acceso | ✅ Aceptado | Informe Sistema §5.1 (NF-SEC-01, cabeceras) · INT-08 | 302 a login sin sesión |
| ACC-07 | Aislamiento multiempresa | ✅ Aceptado | Informe Integración §3 (INT-07 FMCS) | Bloquea entre empresas; permite dentro de la misma |

> UAT = *User Acceptance Testing*. El acta se sustenta en la evidencia de niveles inferiores ejecutada y verde. La sesión de UAT **por la interfaz gráfica** (recorridos E2E-01…E2E-06 con Dusk) queda como confirmación complementaria una vez estabilizado el pipeline E2E.

---

## 5. Defectos de aceptación

- **Sin defectos de aceptación abiertos.**
- **INC-02** (histórico, cerrado): en la inyección de fallas semántica **FI-02** se detectó que el sistema aceptaba un checkout con fecha esperada de devolución **anterior** a la fecha de entrega. Se corrigió con una regla de validación (`AssetCheckoutRequest`) y se verificó con una regresión de 140 pruebas sin fallos. Ver [Informe de Pruebas de Integración](Informe-de-Pruebas-de-Integracion) §7. No afecta la aceptación (corregido antes del cierre).

---

## 6. Métricas

| Métrica | Valor |
|---------|-------|
| Criterios de aceptación definidos | 7 (ACC-01…ACC-07) |
| Criterios evaluados | 7 / 7 (100 %) |
| Criterios aceptados | 7 / 7 (100 %) |
| Criterios rechazados | 0 |
| Defectos de aceptación de severidad alta abiertos | 0 |
| Observaciones abiertas | 1 (revalidación E2E por UI en estabilización) |

---

## 7. Evaluación de criterios de salida (del Plan §5)

| Criterio de salida | Estado |
|--------------------|--------|
| 100 % de los criterios ACC-01…ACC-07 evaluados | ✅ Cumplido |
| Todos los criterios de severidad alta en estado "Aceptado" | ✅ Cumplido |
| Defectos de aceptación registrados y priorizados en GitHub Issues | ✅ Cumplido (INC-02 registrado y cerrado; sin nuevos) |
| Acta de aceptación documentada en la Wiki | ✅ Cumplido (este documento) |
| Pruebas de sistema del Hito 3 superadas (criterio de entrada) | 🟡 Parcial — no funcionales verdes; E2E por UI en estabilización (Sistema §5.4) |

---

## 8. Acta de aceptación — veredicto final

> **El producto Snipe-IT, en el alcance académico delimitado (8 requisitos funcionales núcleo, 5 subsistemas), se declara ACEPTADO CON OBSERVACIÓN.**
>
> Los 7 criterios de aceptación quedan satisfechos por evidencia verificada de los niveles funcional, de integración y de sistema, sin defectos de severidad alta abiertos. La única observación es la **revalidación E2E por interfaz gráfica** (Laravel Dusk), cuya corrida en CI se encuentra en estabilización; se trata de una confirmación complementaria de criterios ya verificados por código y **no condiciona la aceptación funcional** del producto.

---

## 9. Conclusiones y recomendaciones

1. **Aceptación sustentada en evidencia real:** a diferencia de una aceptación declarativa, cada criterio ACC-XX se respalda con casos **ejecutados y verdes** en los niveles inferiores, incluidos los aportes propios del grupo (FI-01/02/03, INT-07, CPF-08).
2. **El proceso de pruebas detectó valor:** la inyección de fallas de interfaz (FI-02) reveló un defecto real de negocio (INC-02) que fue corregido antes de la aceptación — evidencia de que el proceso agregó calidad, no solo cobertura.
3. **Cierre de la observación abierta:** estabilizar la corrida E2E (`e2e-dusk.yml`) en CI Linux (ajuste de esperas de arranque y selectores `select2`) para completar la revalidación por UI de ACC-01…ACC-05.
4. **Trabajo futuro:** ampliar los criterios de aceptación a más historias de usuario del backlog y ejecutar una sesión UAT presencial con un usuario/stakeholder real sobre el entorno de staging.

---

## Anexo — Evidencias y trazabilidad
- [Informe de Pruebas de Integración](Informe-de-Pruebas-de-Integracion) v1.2 — resultados INT/FI/CPF ejecutados y verdes.
- [Informe de Pruebas de Sistema](Informe-de-Pruebas-de-Sistema) v1.2 — no funcionales HTTP y estado E2E.
- [Informe de Casos de Pruebas Funcionales](Informe-de-Casos-de-Pruebas-Funcionales) — casos CPF-XX (caja negra).
- [Matriz de Trazabilidad](Matriz-de-Trazabilidad) — vínculo RF ↔ ACC ↔ nivel de prueba.
- Plan de referencia: [Plan de Pruebas de Aceptación](Plan-de-Pruebas-de-Aceptacion) v1.0.

---

## Historial de cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 2026-07-10 | Acta inicial: evaluación de los 7 criterios ACC-01…ACC-07 por evidencia verificada de niveles inferiores; veredicto "Aceptado con observación" (E2E por UI en estabilización); métricas y criterios de salida. |

*Fin del documento — Informe de Pruebas de Aceptación (Hito 3).*
