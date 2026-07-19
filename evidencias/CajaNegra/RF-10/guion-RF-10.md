# Guion de ejecución manual — RF-10 (Registrar y editar un usuario)

> Checklist para la sesión de pruebas funcionales de caja negra del **RF-10** (casos CPF-13 y subcasos .1–.5).
> Diseño asociado: `Diseno-de-Casos-de-Pruebas-Funcionales.md` · Resultados a volcar en `Informe-de-Casos-de-Pruebas-Funcionales.md` (sección RF-10).

| Campo | Detalle |
|-------|---------|
| Requisito | RF-10 — Registrar y editar un usuario |
| Casos | CPF-13 (+ .1 .2 .3 .4 .5) |
| Ambiente | Nube (DigitalOcean) — http://159.223.135.124/ |
| Ejecutor | Usuario admin: `jhuamanicond` / `Hola12345` |
| Evidencia | Capturas en esta carpeta `trabajoLibelula/evidencias/CajaNegra/RF-10/` |
| Fecha de ejecución | 18/07/2026 |
| Responsable | Juan Sergio Zeballos Perez |

---

## A) Acceso

| Campo | Valor |
|---|---|
| URL | http://159.223.135.124/ |
| Usuario admin (ejecutor) | `jhuamanicond` |
| Contraseña | `Hola12345` |

> El admin (superusuario) cubre CPF-13, .1, .2, .4 y .5. Solo **CPF-13.3** usa el usuario limitado `alimitada`.

---

## B) Precondiciones y datos

> ✅ **Datos necesarios:**

| Recurso | Valor | Uso |
|---|---|---|
| Usuario admin activo | Superusuario con contraseña conocida | CPF-13, .1, .2, .4, .5 |
| Usuario limitado | `alimitada` / `Password123!` (sin Superuser/Admin) | CPF-13.3 (sin permiso de creación) |
| Usuario existente para editar | `jperez` (Juan Perez) | CPF-13.4 (edición) |

> Si no existen, créalos desde **People → Create New**:
> - **`alimitada`**: First Name `Ana`, Last Name `Limitada`, Username `alimitada`, Email `ana.limitada@qa.com`, Password / Confirm `Password123!`. **NO** marcar Superuser ni Admin.
> - **`jperez`**: First Name `Juan`, Last Name `Perez`, Username `jperez`, Email `juan.perez@qa.com`, Password / Confirm `Password123!`. Sin roles especiales.

---

## C) Ejecución paso a paso

Flujo de creación: **People → Create New → completar formulario → Save.**
Flujo de edición: **People → buscar usuario → clic en nombre → Update → modificar campos → Save.**
Verificación UI: tras crear/editar se muestra mensaje de éxito y el usuario aparece en el listado.

### CPF-13 — Alta de usuario válido
- **Acción:** People → **Create New** → completar:
  - First Name: `Jane`
  - Last Name: `Doe`
  - Username: `jdoe`
  - Email: `jane.doe@qa.com`
  - Password: `Password123!`
  - Confirm Password: `Password123!`
  - Activated: Sí (marcado)
  - **Save**
- **Esperado:** el usuario se crea, redirige con mensaje de éxito y aparece en el listado **People** con username `jdoe`
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-13.png`

### CPF-13.1 — Nombre ausente → rechazo
- **Acción:** People → **Create New** → dejar **First Name vacío**; completar los demás campos obligatorios (Username, Password, Confirm Password) → **Save**
- **Esperado:** **rechazo** con error de validación: *"The first name field is required"* (o similar); el usuario **no** se crea
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-13.1.png`

### CPF-13.2 — Contraseña sin confirmar → rechazo
- **Acción:** People → **Create New** → completar First Name, Username, Email; ingresar Password `Password123!` pero dejar **Confirm Password vacío o con valor diferente** → **Save**
- **Esperado:** **rechazo** con error de validación: *"The password confirmation does not match"* (o similar); el usuario **no** se crea
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-13.2.png`

### CPF-13.3 — Sin permiso de creación → 403
- **Acción:** cerrar sesión, entrar con `alimitada` / `Password123!`. Intentar acceder a `http://159.223.135.124/users/create` (URL directa de creación de usuarios)
- **Esperado:** acceso **prohibido (403)**; el botón "Create New" no está disponible para este usuario; no puede crear usuarios
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-13.3.png`

### CPF-13.4 — Edición de usuario
- **Usuario a editar:** `jperez` (Juan Perez)
- **Acción:** People → buscar `jperez` → clic en su nombre → **Update** → cambiar:
  - Job Title: `Analista QA`
  - Phone: `999888777`
  - **Save**
- **Esperado:** los cambios se guardan; mensaje de éxito; al volver a abrir el perfil de `jperez` se ven los nuevos valores (Job Title, Phone)
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-13.4.png`

### CPF-13.5 — No-admin intenta otorgar superusuario
- **Precondición:** crear un usuario **no-admin** (sin Superuser ni Admin) que tenga permiso de crear usuarios. O bien, estando logueado como admin, crear un usuario nuevo marcando **Superuser = NO** pero que tenga permiso de crear usuarios.
- **Acción:** con ese usuario no-admin, ir a People → **Create New** → completar datos válidos y marcar **Superuser = SÍ** → **Save**
- **Esperado:** el permiso de superusuario **no se concede** (el sistema lo ignora o lo revoca); el usuario creado no tiene privilegios de superusuario
- **Veredicto:** ☑ C ☐ NC ☐ B — Evidencia: `CPF-13.5.png`
- **Nota:** este caso verifica que un usuario sin permisos de admin no puede escalar privilegios. Si no es posible crear un usuario con permisos de creación pero sin Superuser, puede simularse modificando los permisos de `alimitada` para darle solo `users.create` sin Superuser/Admin.

---

## D) Verificación técnica (opcional, además de la captura)

```powershell
# Verificar que el usuario se creó correctamente
docker compose exec db mariadb -u snipeit -pchangeme1234 snipeit -e "SELECT id, username, first_name, last_name, email, activated, permissions FROM users WHERE username IN ('jdoe','jperez') ORDER BY id DESC LIMIT 5;"
```

```powershell
# Verificar que el usuario no-admin no pudo escalar a superuser
docker compose exec db mariadb -u snipeit -pchangeme1234 snipeit -e "SELECT id, username, permissions, superuser FROM users ORDER BY id DESC LIMIT 5;"
```

- CPF-13 OK → nueva fila en `users` con `username='jdoe'`, `activated=1`.
- CPF-13.1 OK → **no** hay nueva fila; el listado no muestra el usuario inválido.
- CPF-13.2 OK → **no** hay nueva fila; error de confirmación de contraseña.
- CPF-13.3 OK → `alimitada` no puede acceder a `/users/create`; 403.
- CPF-13.4 OK → `jperez` tiene `jobtitle='Analista QA'` y `phone='999888777'`.
- CPF-13.5 OK → el usuario creado por no-admin tiene `superuser=0` (o `permissions` sin flag de superusuario).

---

## E) Resumen de veredictos

| Caso | Condición | Veredicto | Evidencia | Defecto (Issue) |
|------|-----------|-----------|-----------|-----------------|
| CPF-13   | Alta de usuario válido | ☑ C ☐ NC ☐ B | `CPF-13.png`   | |
| CPF-13.1 | Nombre ausente → rechazo | ☑ C ☐ NC ☐ B | `CPF-13.1.png` | |
| CPF-13.2 | Contraseña sin confirmar → rechazo | ☑ C ☐ NC ☐ B | `CPF-13.2.png` | |
| CPF-13.3 | Sin permiso de creación → 403 | ☑ C ☐ NC ☐ B | `CPF-13.3.png` | |
| CPF-13.4 | Edición de usuario | ☑ C ☐ NC ☐ B | `CPF-13.4.png` | |
| CPF-13.5 | No-admin no escala a superusuario | ☑ C ☐ NC ☐ B | `CPF-13.5.png` | |

C = Conforme · NC = No conforme · B = Bloqueado

---

## F) Evidencias (capturas)

### CPF-13 — Alta de usuario válido
<img width="1920" height="1027" alt="CPF-13" src="https://github.com/user-attachments/assets/54fb7897-4764-414a-b673-254e68d84fdd" />

### CPF-13.1 — Nombre ausente → rechazo
<img width="1920" height="1028" alt="CPF-13 1" src="https://github.com/user-attachments/assets/ee1f6da0-db7c-4935-b8b3-d431c990c66b" />

### CPF-13.2 — Contraseña sin confirmar → rechazo
<img width="1920" height="1028" alt="CPF-13 2" src="https://github.com/user-attachments/assets/cab6e574-15b8-4d50-8b9a-5ef71c88c93d" />

### CPF-13.3 — Sin permiso → 403
<img width="1920" height="1025" alt="CPF-13 3" src="https://github.com/user-attachments/assets/40802c0e-3a20-4e46-a84b-7007bb792827" />

### CPF-13.4 — Edición de usuario
<img width="1920" height="1026" alt="CPF-13 4" src="https://github.com/user-attachments/assets/78ace769-5498-4b6c-a39b-acf18a3c4527" />

### CPF-13.5 — No-admin no escala a superusuario
<img width="1920" height="1035" alt="CPF-13 5" src="https://github.com/user-attachments/assets/6794b4b3-3900-4e42-989a-5f70a56f9d40" />

---

*Fin del guion RF-10. Volcar los veredictos en `Informe-de-Casos-de-Pruebas-Funcionales.md` (sección RF-10).*
