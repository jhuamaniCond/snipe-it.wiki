
## 3.1 Arquitectura MVC

Snipe-IT utiliza el patrón:

- Modelo
- Vista
- Controlador

### Flujo general

```text
Cliente → Middleware → Routes → Controllers → Models → Database
```

---

## 3.2 Componentes Arquitectónicos

### Modelos

Ubicación:

```text
app/Models/
```

Modelos principales:

- Asset
- User
- License
- Accessory
- Consumable
- Component

---

### Controladores

Ubicación:

```text
app/Http/Controllers/
```

Tipos:

- Web Controllers
- API Controllers

---

### Vistas

Ubicación:

```text
resources/views/
```

Tecnología:

- Blade Templates
- AdminLTE

---

### Middleware

Responsables de:

- Autenticación
- Seguridad
- CSRF
- Localización
- 2FA
- Permisos

---

### API REST

Prefijo principal:

```text
/api/v1/
```

Recursos:

- hardware
- users
- licenses
- accessories
- consumables
- components
- reports

---

## 3.3 Diagrama Arquitectónico

```mermaid
flowchart TD

A[Cliente Web/API]
--> B[Middleware]

B --> C[Routes Web]
B --> D[Routes API]

C --> E[Controllers]
D --> E

E --> F[Policies]
E --> G[Form Requests]

F --> H[Models]
G --> H

H --> I[(Database)]
```

---