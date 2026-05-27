
## 7.1 Autenticación

Riesgos:

- Escalamiento de privilegios
- Fallos LDAP
- Manejo de tokens
- 2FA

---

## 7.2 Inventario

Riesgos:

- Inconsistencia de stock
- Concurrencia
- Soft Deletes

---

## 7.3 Checkout / Checkin

Riesgos:

- Asignaciones duplicadas
- Integridad de estados
- Historial incorrecto

---

## 7.4 API REST

Riesgos:

- Validación insuficiente
- Rate limiting
- Autorización incorrecta
- Inyección SQL/XSS

---

## 7.5 Permisos

Riesgos:

- Acceso indebido
- Multi-tenant inseguro
- Herencia incorrecta de roles

---

## 7.6 Resumen de Riesgos

| Componente | Riesgo | Prioridad |
|---|---|---|
| Autenticación | 🔴 Alto | P1 |
| Checkout/Checkin | 🔴 Alto | P1 |
| Permisos | 🔴 Alto | P1 |
| API REST | 🟠 Medio-Alto | P2 |
| Inventario | 🟠 Medio-Alto | P2 |
| Reportes | 🟡 Medio | P3 |

---