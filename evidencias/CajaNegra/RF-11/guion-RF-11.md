# Guion de ejecución manual — RF-11 (Asignar y devolver un accesorio · checkout / checkin)

> Checklist para la sesión de pruebas funcionales de caja negra del **RF-11** (casos CPF-14, .1–.5 y CPF-15, .1).
> Diseño asociado: `Diseno-de-Casos-de-Pruebas-Funcionales.md` · Resultados a volcar en `Informe-de-Casos-de-Pruebas-Funcionales.md` (sección RF-11).

| Campo | Detalle |
|-------|---------|
| Requisito | RF-11 — Asignar y devolver un accesorio (checkout / checkin) |
| Casos | CPF-14 (+ .1 .2 .3 .4 .5) · CPF-15 (+ .1) |
| Ambiente | Nube (DigitalOcean) — http://159.223.135.124/ |
| Ejecutor | Usuario admin: `jhuamanicond` / `Hola12345` |
| Evidencia | Capturas en esta carpeta `trabajoLibelula/evidencias/CajaNegra/RF-11/` |
| Fecha de ejecución | 18/07/2026 |
| Responsable | Juan Sergio Zeballos Perez |

---

## A) Acceso

| Campo | Valor |
|---|---|
| URL | http://159.223.135.124/ |
| Usuario admin (ejecutor) | `jhuamanicond` |
| Contraseña | `Hola12345` |

> El admin (superusuario) cubre CPF-14, .1, .2, .3, .4 y CPF-15. Solo **CPF-14.5** y **CPF-15.1** usan el usuario limitado `alimitada`.

---

## B) Precondiciones y datos

> ✅ **Ya sembrado en BD** (sesión 2026-06-24):

| Recurso | Valor | Uso |
|---|---|---|
| Categoría | `Accesorios` (tipo accessory) | requisito de los accesorios |
| Accesorio con stock | `Mouse Logitech` — qty **5**, **1 ya entregado a jperez**, **4 disponibles** | CPF-14/.1/.2/.4/.5 y CPF-15 |
| Accesorio agotado | `Teclado QA` — qty **1**, **1 entregado**, **0 disponibles** | CPF-14.3 |
| Usuario destino | `jperez` (Juan Perez) | CPF-14 |
| Ubicación destino | `Oficina Lima` | CPF-14.1 |
| Activo destino | `QA-A-001` | CPF-14.2 |
| Usuario sin permiso | `alimitada` / `Password123!` (sin Superuser/Admin) | CPF-14.5, CPF-15.1 |

> Lista de accesorios: `http://159.223.135.124/accessories`.
> Si la BD se recrea, vuelve a sembrar con `seed_rf05_rf11.php` o crea a mano: Category `Accesorios` (tipo Accessory) → Accessory `Mouse Logitech` qty 5 → Accessory `Teclado QA` qty 1 (y entrega su única unidad para dejarlo en 0).

---

## C) Ejecución paso a paso

Flujo checkout: **Accessories → abrir el accesorio → botón `Checkout` → elegir destino + cantidad + nota → Checkout.**
Flujo checkin: **Accessories → abrir el accesorio → lista de “Checked Out” → botón `Checkin` en la fila del destino.**
Verificación UI: el contador **Remaining/Disponibles** del accesorio baja en la cantidad entregada y sube al hacer checkin; **History** registra `checkout`/`checkin`.

### CPF-14 — Checkout de accesorio a un usuario (unidades −cantidad)
- **Accesorio:** `Mouse Logitech` (4 disponibles)
- **Formulario:** Checkout to = **User** → `jperez`; Qty `1`; Note `CPF-14`
- **Esperado:** entrega registrada; **disponibles 4 → 3**; History muestra `checkout`
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-14.png`

### CPF-14.1 — Checkout a una ubicación
- **Accesorio:** `Mouse Logitech`
- **Formulario:** Checkout to = **Location** → `Oficina Lima`; Qty `1`; Note `CPF-14.1`
- **Esperado:** entrega a la ubicación; **disponibles −1**
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-14.1.png`

### CPF-14.2 — Checkout a un activo
- **Accesorio:** `Mouse Logitech`
- **Formulario:** Checkout to = **Asset** → `QA-A-001`; Qty `1`; Note `CPF-14.2`
- **Esperado:** entrega al activo; **disponibles −1**
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-14.2.png`

### CPF-14.3 — Sin unidades disponibles → rechazo
- **Accesorio:** `Teclado QA` (**0 disponibles**)
- **Acción:** intentar Checkout de `Teclado QA`
- **Esperado:** **rechazo** (no hay unidades disponibles); el botón Checkout no procede o muestra error; sin nueva entrega
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-14.3.png`

### CPF-14.4 — Destino ausente → error de validación
- **Accesorio:** `Mouse Logitech`
- **Acción:** pulsar Checkout **sin elegir destino** (dejar “Checkout to” vacío)
- **Esperado:** **error de validación** (destino obligatorio); no se entrega
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-14.4.png`

### CPF-14.5 — Sin permiso de checkout → 403
- **Acción:** cerrar sesión, entrar con `alimitada` / `Password123!`. Con esa cuenta el listado **Accessories aparece vacío/oculto** (ya no tiene permiso). Para forzar el **403 explícito**, abrir directamente la URL del formulario de checkout: `http://159.223.135.124/accessories/1/checkout` (Mouse Logitech = id 1).
- **Esperado:** página **403 / sin permiso** (o redirección con error); el botón Checkout no está disponible
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-14.5.png`
- **Nota:** que `alimitada` no vea accesorios en el listado **ya es evidencia** de la falta de permiso; el 403 al entrar a la URL directa lo confirma.

### CPF-15 — Checkin de accesorio (devuelve la unidad)
- **Accesorio:** `Mouse Logitech` → fila de **Juan Perez** ya entregada (precondición)
- **Acción:** Accessories → `Mouse Logitech` → en la fila de `jperez`, botón **Checkin** → confirmar
- **Esperado:** la unidad se devuelve; **disponibles +1**; History muestra `checkin`
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-15.png`

### CPF-15.1 — Checkin sin permiso → 403
- **Acción:** con `alimitada` / `Password123!`, intentar el checkin de una unidad de `Mouse Logitech`. URL directa: `http://159.223.135.124/accessories/1/checkin` (Mouse Logitech = id 1).
- **Esperado:** **403** / sin permiso; el botón Checkin no está disponible
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-15.1.png`

---

## D) Verificación técnica (opcional, además de la captura)

```powershell
# Unidades entregadas por accesorio (filas en accessories_checkout)
docker compose exec db mariadb -u snipeit -pchangeme1234 snipeit -e "SELECT a.name, a.qty, COUNT(ac.id) AS entregados, (a.qty - COUNT(ac.id)) AS disponibles FROM accessories a LEFT JOIN accessories_checkout ac ON ac.accessory_id=a.id WHERE a.deleted_at IS NULL GROUP BY a.id;"
```

```powershell
# Historial de accesorios
docker compose exec db mariadb -u snipeit -pchangeme1234 snipeit -e "SELECT action_type, item_id, target_id, target_type, note, created_at FROM action_logs WHERE item_type='App\\\\Models\\\\Accessory' ORDER BY id DESC LIMIT 10;"
```

- CPF-14/.1/.2 OK → nueva fila en `accessories_checkout`; `disponibles` baja.
- CPF-14.3/.4/.5 → **no** se crea fila; `disponibles` sin cambios.
- CPF-15 OK → desaparece la fila de jperez; `disponibles` sube; `checkin` en `action_logs`.

---

## E) Resumen de veredictos

| Caso | Destino / condición | Veredicto | Evidencia | Defecto (Issue) |
|------|---------------------|-----------|-----------|-----------------|
| CPF-14   | Mouse → usuario (disp. −1) | ☑ C ☐ NC ☐ B | `CPF-14.png`   | |
| CPF-14.1 | Mouse → ubicación          | ☑ C ☐ NC ☐ B | `CPF-14.1.png` | |
| CPF-14.2 | Mouse → activo             | ☑ C ☐ NC ☐ B | `CPF-14.2.png` | |
| CPF-14.3 | Teclado QA (0 disp.) → rechazo | ☑ C ☐ NC ☐ B | `CPF-14.3.png` | |
| CPF-14.4 | sin destino → validación   | ☑ C ☐ NC ☐ B | `CPF-14.4.png` | |
| CPF-14.5 | sin permiso → 403          | ☑ C ☐ NC ☐ B | `CPF-14.5.png` | |
| CPF-15   | checkin (disp. +1)         | ☑ C ☐ NC ☐ B | `CPF-15.png`   | |
| CPF-15.1 | checkin sin permiso → 403  | ☑ C ☐ NC ☐ B | `CPF-15.1.png` | |

C = Conforme · NC = No conforme · B = Bloqueado

---

## F) Evidencias (capturas)

### CPF-14 — Checkout a usuario
<img width="1920" height="1028" alt="CPF-14" src="https://github.com/user-attachments/assets/9b14fe82-3169-4d0b-bc29-a14f3dab4230" />

### CPF-14.1 — Checkout a ubicación
<img width="1907" height="1027" alt="CPF-14 1" src="https://github.com/user-attachments/assets/8ea67090-6b72-466d-b2fc-738dff9670a4" />

### CPF-14.2 — Checkout a activo
<img width="1920" height="1027" alt="CPF-14 2" src="https://github.com/user-attachments/assets/9980221c-19c7-4d3b-94ba-0785136612df" />

### CPF-14.3 — Sin unidades disponibles → rechazo
<img width="1920" height="1030" alt="CPF-14 3" src="https://github.com/user-attachments/assets/37e02ade-f407-44fe-a509-b3d1ad715623" />

### CPF-14.4 — Destino ausente → validación
<img width="1920" height="1023" alt="CPF-14 4" src="https://github.com/user-attachments/assets/86566c18-3b25-4b64-9fcc-0c90520eed92" />

### CPF-14.5 — Sin permiso → 403
<img width="1920" height="1027" alt="CPF-14 5" src="https://github.com/user-attachments/assets/7c6dd0b9-88d5-47e9-bf41-c3200b07308c" />

### CPF-15 — Checkin (devolución)
<img width="1920" height="1027" alt="CPF-15" src="https://github.com/user-attachments/assets/516496ab-9e0c-4043-b392-6be2a52f1eca" />

### CPF-15.1 — Checkin sin permiso → 403
<img width="1915" height="1026" alt="CPF-15 1" src="https://github.com/user-attachments/assets/9a0536c4-6227-47ea-b969-878a9b1214b7" />

---

*Fin del guion RF-11. Volcar los veredictos en `Informe-de-Casos-de-Pruebas-Funcionales.md` (sección RF-11).*
