# Descripción del Proyecto

## 1. ¿Qué es Snipe-IT?

Snipe-IT es una aplicación web de código abierto diseñada para la gestión de activos de TI (IT Asset Management — ITAM). Desarrollada y mantenida por la empresa **Grokability, Inc.**, permite a las organizaciones llevar un control completo del ciclo de vida de sus activos tecnológicos: desde la adquisición y asignación hasta la depreciación y baja.

El sistema proporciona funcionalidades para administrar hardware, licencias de software, accesorios, consumibles y componentes, junto con la trazabilidad completa de quién posee cada activo, cuándo fue adquirido y cuál es su estado actual.

---

## 2. Objetivo del software

El objetivo principal de Snipe-IT es ofrecer una solución empresarial libre, gratuita y autoalojable que reemplace las hojas de cálculo y sistemas propietarios de gestión de inventario TI.

### Funciones principales

- **Rastreo de activos:** saber qué equipo tiene cada empleado en todo momento.
- **Gestión de depreciación:** calcular automáticamente la pérdida de valor de los activos según su vida útil.
- **Control de licencias:** asegurar cumplimiento de licenciamiento de software (compliance).
- **Auditorías:** registrar y verificar periódicamente la existencia y estado de los activos.
- **Generación de etiquetas:** producir códigos QR y de barras para identificación física.
- **Reportes:** generar informes detallados de actividad, depreciación, mantenimiento y estado general del inventario.

---

## 3. Tipo de sistema empresarial

Snipe-IT se clasifica como un sistema de información empresarial de tipo **EAM (Enterprise Asset Management)**, específicamente en la subcategoría **ITAM (IT Asset Management)**.

Se trata de una aplicación web de tipo cliente-servidor accesible a través de navegador, que opera bajo una arquitectura monolítica basada en el framework Laravel.

El sistema implementa un modelo **multi-tenant a nivel de compañías** mediante la funcionalidad de *Full Company Support*, permitiendo que múltiples organizaciones operen dentro de una misma instancia con aislamiento lógico de datos.

---

## 4. Licencia AGPL-3.0

Snipe-IT se distribuye bajo la licencia **GNU Affero General Public License v3.0 (AGPL-3.0-or-later)**, según se declara tanto en el archivo `LICENSE` del repositorio como en el campo `license` del archivo `composer.json`.

### Esta licencia garantiza:

- **Libertad de uso:** cualquier persona u organización puede utilizar el software sin restricciones.
- **Libertad de modificación:** el código fuente puede ser modificado y adaptado.
- **Copyleft de red:** si se modifica y se despliega como servicio web, las modificaciones deben ser compartidas bajo la misma licencia.
- **Distribución:** el software puede redistribuirse manteniendo la licencia original.

### Nota académica

La licencia AGPL-3.0 difiere de la MIT en que impone la obligación de compartir modificaciones cuando el software es usado como servicio en red, conforme a la cláusula 13 de interacción remota.

---

## 5. Comunidad open source

Snipe-IT cuenta con una comunidad activa y robusta:

- Más de **331 contribuidores** registrados en el repositorio oficial.
- Repositorio oficial en GitHub.
- Ciclo de releases frecuente y activo.
- Comunidad en Discord para soporte y discusión técnica.
- Traducciones multiidioma gestionadas a través de Crowdin.
- Ecosistema de integraciones con herramientas en Python, PowerShell, C#, Perl, y aplicaciones móviles para iOS y Android.
- Imagen oficial en Docker Hub con amplia adopción.

---

## 6. Importancia del proyecto académico

Este sistema constituye un caso de estudio adecuado para un proyecto de pruebas de software porque:

- tiene arquitectura empresarial real,
- presenta módulos bien diferenciados,
- posee infraestructura DevOps madura,
- utiliza tecnologías vigentes en la industria,
- y cuenta con una base sólida para diseñar pruebas unitarias, de integración y de regresión.