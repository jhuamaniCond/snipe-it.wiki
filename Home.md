# Descripción del Proyecto — Snipe-IT

## Proyecto Académico: Proceso de Pruebas de Software aplicado a un Producto Open Source

- **Rol:** Integrante 2 — Analista del Producto / Arquitectura  
- **Versión del producto analizado:** v8.5.1-pre (build 22844, rama master)  
- **Framework:** Laravel 12  
- **Licencia:** GNU Affero General Public License v3.0 (AGPL-3.0-or-later)  

---

# Tabla de Contenidos

1. Introducción del Sistema  
2. Stack Tecnológico  
3. Arquitectura del Sistema  
4. Estructura del Repositorio  
5. Módulos Principales del Sistema  
6. Arquitectura DevOps  
7. Componentes Críticos para Pruebas  
8. Conclusión Técnica  

---

# 1. Introducción del Sistema

## 1.1 ¿Qué es Snipe-IT?

Snipe-IT es una aplicación web de código abierto diseñada para la gestión de activos de TI (IT Asset Management — ITAM). Desarrollada y mantenida por Grokability, Inc., permite administrar el ciclo de vida completo de los activos tecnológicos de una organización.

El sistema permite gestionar:

- Hardware (laptops, servidores, impresoras, monitores)
- Licencias de software
- Accesorios
- Consumibles
- Componentes internos
- Usuarios y asignaciones
- Auditorías y reportes

---

## 1.2 Objetivo del Software

El objetivo principal de Snipe-IT es proporcionar una solución empresarial open source y autoalojable para reemplazar métodos manuales de control de inventario TI.

### Funcionalidades principales

- Rastreo de activos
- Gestión de depreciación
- Control de licencias
- Auditorías
- Generación de códigos QR y barras
- Reportes operativos y financieros

---

## 1.3 Tipo de Sistema Empresarial

Snipe-IT es un sistema:

- Web cliente-servidor
- Multiusuario
- Multiempresa (multi-tenant lógico)
- Basado en arquitectura MVC
- Orientado a gestión empresarial ITAM

---

## 1.4 Licencia AGPL-3.0

La aplicación utiliza la licencia:

**GNU Affero General Public License v3.0**

### Características

- Libertad de uso
- Libertad de modificación
- Redistribución permitida
- Obligación de compartir modificaciones desplegadas como servicio

---

## 1.5 Comunidad Open Source

Características de la comunidad:

- Más de 331 contribuidores
- Releases frecuentes
- Comunidad Discord
- Integración con Crowdin
- Imágenes Docker oficiales
- Integraciones externas en varios lenguajes

---
# 2. Stack Tecnológico

## 2.1 Resumen General

| Capa | Tecnología | Detalle |
|---|---|---|
| Backend | PHP | 8.2+ |
| Framework | Laravel | 12 |
| Base de Datos | MySQL / MariaDB / PostgreSQL / SQLite | Multiplataforma |
| ORM | Eloquent ORM | Integrado |
| Frontend | Blade + AdminLTE | Bootstrap 3 |
| JavaScript | jQuery + plugins | UI dinámica |
| Build | Laravel Mix | Webpack |
| API | REST JSON | OAuth2 |
| Testing | PHPUnit | Automatizado |
| Contenedores | Docker | Docker Compose |
| CI/CD | GitHub Actions | Pipelines |

---

## 2.2 Dependencias Backend Principales

| Paquete | Propósito |
|---|---|
| laravel/framework | Core MVC |
| laravel/passport | OAuth2 |
| livewire/livewire | Componentes reactivos |
| doctrine/dbal | Migraciones |
| intervention/image | Procesamiento de imágenes |
| pragmarx/google2fa-laravel | 2FA |
| onelogin/php-saml | SAML/SSO |
| spatie/laravel-backup | Backups |
| tcpdf | PDF |
| bacon-qr-code | QR |
| guzzlehttp/guzzle | Cliente HTTP |

---

## 2.3 Dependencias Frontend

| Paquete | Función |
|---|---|
| bootstrap | Diseño responsivo |
| jquery | Manipulación DOM |
| select2 | Selectores avanzados |
| chart.js | Gráficos |
| bootstrap-table | Tablas dinámicas |
| fontawesome | Iconos |

---

## 2.4 Base de Datos

Motores soportados:

- MySQL
- MariaDB
- PostgreSQL
- SQLite

Características:

- 444 migraciones
- Factories para testing
- Seeders
- Soft Deletes
- Multi-company support

---

# 3. Arquitectura del Sistema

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
