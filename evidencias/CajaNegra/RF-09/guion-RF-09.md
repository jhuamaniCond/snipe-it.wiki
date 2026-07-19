# Guion de ejecución manual — RF-09 (Autenticar a un usuario · login / logout)

> Checklist para la sesión de pruebas funcionales de caja negra del **RF-09** (casos CPF-12 y subcasos .1–.4).
> Diseño asociado: `Diseno-de-Casos-de-Pruebas-Funcionales.md` · Resultados a volcar en `Informe-de-Casos-de-Pruebas-Funcionales.md` (sección RF-09).

| Campo | Detalle |
|-------|---------|
| Requisito | RF-09 — Autenticar a un usuario (login / logout) |
| Casos | CPF-12 (+ .1 .2 .3 .4) |
| Ambiente | Nube (DigitalOcean) — http://159.223.135.124/ |
| Ejecutor | Usuario admin: `jhuamanicond` / `Hola12345` |
| Evidencia | Capturas en esta carpeta `trabajoLibelula/evidencias/CajaNegra/RF-09/` |
| Fecha de ejecución | 18/07/2026 |
| Responsable | Juan Sergio Zeballos Perez |

---

## A) Acceso

| Campo | Valor |
|---|---|
| URL | http://159.223.135.124/ |
| Usuario admin (ejecutor) | `jhuamanicond` |
| Contraseña | `Hola12345` |

> El admin (superusuario) cubre CPF-12, .1, .3 y .4. **CPF-12.2** usa el usuario limitado `alimitada` para forzar el throttling.

---

## B) Precondiciones y datos

> ✅ **Datos necesarios:**

| Recurso | Valor | Uso |
|---|---|---|
| Usuario admin activo | Superusuario con contraseña conocida | CPF-12 (login válido) |
| Usuario limitado | `alimitada` / `Password123!` (sin Superuser/Admin) | CPF-12.2 (throttling) |
| URL interna protegida | Ej: `http://159.223.135.124/hardware` | CPF-12.4 (acceso sin sesión) |

> Si no existe `alimitada`, créalo desde **People → Create New**:
> - First Name: `Ana`, Last Name: `Limitada`, Username: `alimitada`
> - Email: `ana.limitada@qa.com`, Password / Confirm: `Password123!`
> - **NO** marcar Superuser ni Admin. Permisos básicos o ninguno.

---

## C) Ejecución paso a paso

Flujo de login: **Ir a `/login` → ingresar credenciales → pulsar Login.**
Flujo de logout: **Estando autenticado → menú de usuario → botón Logout.**
Verificación UI: tras login exitoso se redirige al dashboard; tras logout se redirige a la pantalla de login.

### CPF-12 — Inicio de sesión con credenciales válidas
- **Usuario:** admin (superusuario)
- **Acción:** Ir a `http://159.223.135.124/login` → ingresar usuario y contraseña correctos → **Login**
- **Esperado:** el usuario queda **autenticado**, es redirigido al **dashboard** y se registra el inicio de sesión exitoso
- **Veredicto:** ☐ Conforme ☐ No conforme ☐ Bloqueado — Evidencia: `CPF-12.png`

### CPF-12.1 — Credenciales inválidas → rechazo
- **Acción:** estando en la pantalla de login, ingresar un usuario existente pero con **contraseña incorrecta** → **Login**
- **Esperado:** **rechazo** (no autentica), muestra mensaje de error y registra el intento fallido
- **Veredicto:** ☐ Conforme ☐ No conforme ☐ Bloqueado — Evidencia: `CPF-12.1.png`

### CPF-12.2 — Bloqueo por throttling (exceso de intentos)
- **Usuario:** `alimitada` / `Password123!`
- **Acción:** estando en la pantalla de login, ingresar **más de 15 intentos fallidos consecutivos** (por ejemplo, 20 intentos con contraseña incorrecta)
- **Esperado:** tras superar el límite de intentos, el sistema **bloquea temporalmente** nuevos intentos (throttling). Muestra mensaje de "demasiados intentos" o similar
- **Veredicto:** ☐ Conforme ☐ No conforme ☐ Bloqueado — Evidencia: `CPF-12.2.png`
- **Nota:** en la versión actual del repositorio, el test automatizado de throttling está suprimido (`markTestIncomplete`) por inestabilidad del Rate Limiter. Verificar manualmente.

### CPF-12.3 — Cierre de sesión (logout)
- **Precondición:** usuario autenticado (admin)
- **Acción:** hacer clic en el menú de usuario (esquina superior derecha) → **Logout**
- **Esperado:** la sesión se cierra; el usuario es redirigido a la pantalla de login; al intentar acceder a una página interna se exige login nuevamente
- **Veredicto:** ☐ Conforme ☐ No conforme ☐ Bloqueado — Evidencia: `CPF-12.3.png`

### CPF-12.4 — Acceso sin autenticar → redirección a login
- **Precondición:** sesión cerrada (sin autenticar)
- **Acción:** intentar acceder directamente a una página interna (ej: `http://159.223.135.124/hardware`)
- **Esperado:** el sistema **redirige** automáticamente a la pantalla de login (`/login`); no se muestra el contenido interno
- **Veredicto:** ☐ Conforme ☐ No conforme ☐ Bloqueado — Evidencia: `CPF-12.4.png`

---

## D) Verificación técnica (opcional, además de la captura)

```powershell
# Verificar intentos de login registrados
docker compose exec db mariadb -u snipeit -pchangeme1234 snipeit -e "SELECT id, user_id, username, action_type, created_at FROM login_logs ORDER BY id DESC LIMIT 10;"
```

```powershell
# Verificar throttling (si aplica)
docker compose exec db mariadb -u snipeit -pchangeme1234 snipeit -e "SELECT * FROM throttle ORDER BY id DESC LIMIT 10;"
```

- CPF-12 OK → fila en `login_logs` con `action_type='login'` (éxito).
- CPF-12.1 OK → fila en `login_logs` con `action_type='login-failed'`.
- CPF-12.2 OK → tras N intentos fallidos, el sistema bloquea; filas en `throttle`.
- CPF-12.3 OK → sesión destruida; al acceder a ruta interna redirige a `/login`.
- CPF-12.4 OK → redirección a `/login`; sin acceso a contenido interno.

---

## E) Resumen de veredictos

| Caso | Condición | Veredicto | Evidencia | Defecto (Issue) |
|------|-----------|-----------|-----------|-----------------|
| CPF-12   | Login con credenciales válidas | ☑ C ☐ NC ☐ B | `CPF-12.png`   | |
| CPF-12.1 | Credenciales inválidas → rechazo | ☑ C ☐ NC ☐ B | `CPF-12.1.png` | |
| CPF-12.2 | Bloqueo por throttling | ☐ C ☑ NC ☐ B | `CPF-12.2.png` | INC-RF09-001 |
| CPF-12.3 | Cierre de sesión (logout) | ☑ C ☐ NC ☐ B | `CPF-12.3.png` | |
| CPF-12.4 | Acceso sin autenticar → redirección | ☑ C ☐ NC ☐ B | `CPF-12.4.png` | |

C = Conforme · NC = No conforme · B = Bloqueado

---

## F) Evidencias (capturas)

### CPF-12 — Login exitoso
<img width="1917" height="1029" alt="CPF-12" src="https://github.com/user-attachments/assets/160061e5-4fc5-4baa-9f1f-1d6ea8b97872" />

### CPF-12.1 — Credenciales inválidas
<img width="1920" height="1028" alt="CPF-12 1" src="https://github.com/user-attachments/assets/86755045-4926-48cf-802b-f3a8f2e5278f" />

### CPF-12.2 — Throttling (No conforme)
<img width="1920" height="1030" alt="CPF-12 2" src="https://github.com/user-attachments/assets/b15c6b1e-c63f-43c1-9855-6161d2f9664d" />

### CPF-12.3 — Logout
<img width="1920" height="1028" alt="CPF-12 3" src="https://github.com/user-attachments/assets/85918d22-b015-41f1-9013-2d1f6abb4b2c" />

### CPF-12.4 — Acceso sin sesión → redirección a login
<img width="1920" height="1028" alt="CPF-12 4" src="https://github.com/user-attachments/assets/0e0790e1-5d88-4235-8b09-c5e62b5c8f7a" />

---

*Fin del guion RF-09. Volcar los veredictos en `Informe-de-Casos-de-Pruebas-Funcionales.md` (sección RF-09).*
