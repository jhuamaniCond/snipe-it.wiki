Descripción del Proyecto — Snipe-IT

Proyecto Académico: Proceso de Pruebas de Software aplicado a un Producto Open Source
Rol: Integrante 2 — Analista del Producto / Arquitectura
Versión del producto analizado: v8.5.1-pre (build 22844, rama master)
Framework: Laravel 12
Licencia: GNU Affero General Public License v3.0 (AGPL-3.0-or-later)

Tabla de Contenidos
Introducción del Sistema
Stack Tecnológico
Arquitectura del Sistema
Estructura del Repositorio
Módulos Principales del Sistema
Arquitectura DevOps
Componentes Críticos para Pruebas
Conclusión Técnica
1. Introducción del Sistema
1.1 ¿Qué es Snipe-IT?

Snipe-IT es una aplicación web de código abierto diseñada para la gestión de activos de TI (IT Asset Management — ITAM). Desarrollada y mantenida por la empresa Grokability, Inc., permite a las organizaciones llevar un control completo del ciclo de vida de sus activos tecnológicos: desde la adquisición y asignación hasta la depreciación y baja.

El sistema proporciona funcionalidades para administrar hardware, licencias de software, accesorios, consumibles y componentes, junto con la trazabilidad completa de quién posee cada activo, cuándo fue adquirido y cuál es su estado actual.

1.2 Objetivo del Software

El objetivo principal de Snipe-IT es ofrecer una solución empresarial libre, gratuita y autoalojable que reemplace las hojas de cálculo y sistemas propietarios de gestión de inventario TI.

Específicamente:

Rastreo de activos.
Gestión de depreciación.
Control de licencias.
Auditorías.
Generación de etiquetas.
Reportes.
1.3 Tipo de Sistema Empresarial

Snipe-IT se clasifica como un sistema de información empresarial de tipo EAM (Enterprise Asset Management), específicamente en la subcategoría de ITAM (IT Asset Management). Se trata de una aplicación web de tipo cliente-servidor accesible a través de navegador, que opera bajo una arquitectura monolítica basada en el framework Laravel.

El sistema implementa un modelo multi-tenant a nivel de compañías, permitiendo que múltiples organizaciones operen dentro de una misma instancia con aislamiento de datos a nivel lógico.

1.4 Licencia AGPL-3.0

Snipe-IT se distribuye bajo la licencia GNU Affero General Public License v3.0 (AGPL-3.0-or-later), según se declara en el archivo LICENSE del repositorio y en el campo license del archivo composer.json.

Esta licencia garantiza:

Libertad de uso.
Libertad de modificación.
Copyleft de red.
Distribución bajo la misma licencia.
1.5 Comunidad Open Source

Snipe-IT cuenta con una comunidad activa y robusta:

Contribuidores registrados en el repositorio oficial.
Repositorio oficial: github.com/grokability/snipe-it
Releases frecuentes.
Comunidad en Discord.
Traducciones mediante Crowdin.
Ecosistema de integraciones.
Imagen oficial en Docker Hub.
