# Diagnóstico Inicial del Repositorio Snipe-IT

**Autor:** Jhastyn Jefferson Payehuanca Riquelme

---

## 1. Contexto Arquitectónico

Snipe-IT es un sistema de gestión de inventario TI de código abierto construido sobre **Laravel** (PHP), empleando el patrón **MVC** con una capa de persistencia gestionada íntegramente por el ORM **Eloquent**. La capa de dominio se articula alrededor de modelos que extienden `SnipeModel` (subclase de `Illuminate\Database\Eloquent\Model`), los cuales encapsulan las reglas de validación mediante el trait `Watson\Validating\ValidatingTrait`, declaran relaciones Eloquent (`hasMany`, `belongsTo`, `belongsToMany`, `hasManyThrough`, `morphTo`) y exponen métodos de negocio críticos como `isDeletable()`, `availableForCheckout()` y `percentRemaining()`.

La validación de entrada HTTP se delega en **Form Requests** (`app/Http/Requests/`), manteniendo los controladores delgados. El control de acceso se implementa mediante la fachada `Gate` de Laravel, integrada directamente en los métodos de los modelos. La multitenancy se gestiona a través del sistema **Full Multiple Company Support (FMCS)**, implementado en `Company.php` con scopes Eloquent globales y una tabla pivote `company_user`.

---

## 2. Estado Base de las Pruebas (Línea Base)

El análisis de la suite oficial `tests/` reveló una **distribución estructuralmente desequilibrada** entre tipos de prueba. El directorio raíz presenta dos subdirectorios principales: `tests/Feature/` y `tests/Unit/`. La proporción entre ambos es marcadamente asimétrica: el directorio `Feature` agrupa **41 subdirectorios** con cobertura de flujos completos de HTTP (rutas, autenticación, importación, búsqueda, notificaciones), mientras que `Unit/` contiene únicamente **19 archivos** de prueba de modelo.

El problema no es meramente cuantitativo. La revisión de los archivos existentes en `tests/Unit/` evidencia que la gran mayoría de estos tests son **pruebas de integración disfrazadas de pruebas unitarias**: dependen de Factories (`::factory()->create()`), lo que implica una conexión activa a la base de datos en memoria (SQLite) y la hidratación completa de los modelos. Esto viola el principio de aislamiento que define a las pruebas unitarias según la literatura (Meszaros, *xUnit Test Patterns*, 2007).

El caso más ilustrativo es [`tests/Unit/DepreciationTest.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/tests/Unit/DepreciationTest.php): sus cuatro métodos de prueba invocan `Depreciation::factory()->create()`, `Asset::factory()->laptopMbp()->create()` y `License::factory()->photoshop()->create()`, lo que supone múltiples escrituras en base de datos por cada assertion. Esto convierte las pruebas en **integration tests** que verifican la consistencia de la base de datos, no el comportamiento lógico aislado del modelo.

Análogamente, [`tests/Unit/StatuslabelTest.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/tests/Unit/StatuslabelTest.php) contiene seis métodos cuya única assertion es `assertModelExists()` tras un `factory()->create()`. Ningún método verifica la lógica central del modelo: el comportamiento de `getStatuslabelType()` (que determina el tipo a partir de la combinación de flags booleanos `pending`, `archived`, `deployable`) carece por completo de cobertura unitaria.

El único archivo que aplica correctamente el patrón de instanciación en memoria sin base de datos es [`tests/Unit/ConsumableTest.php`](file:///d:/Jhast/4to/ps/prueba/snipe-it/tests/Unit/ConsumableTest.php), con tres tests que instancian `Consumable` directamente con `new Consumable([...])`. Sin embargo, este archivo cubre únicamente el método `percentRemaining()` en tres escenarios, dejando sin pruebas unitarias los métodos `isDeletable()`, `numRemaining()`, `numCheckedOut()` y los mutadores del modelo.

En consecuencia, modelos de alta criticidad de negocio como `Depreciation` (cálculo de valor depreciado), `Company` (lógica FMCS y autorización multitenant) y `Statuslabel` (determinación del tipo de estado) **no poseen pruebas unitarias aisladas** que verifiquen su comportamiento lógico independientemente de la base de datos.

---

## 3. Deuda Técnica Identificada

El análisis estático del código fuente en `app/Models/` identificó dos categorías de deuda técnica con impacto directo en la mantenibilidad y seguridad del sistema.

### 3.1 Inconsistencia lógica en `percentRemaining()`

El método `percentRemaining()` está implementado en cinco modelos: `Accessory`, `Consumable`, `Component`, `AssetModel` y `License`. La inspección comparativa entre `Accessory` y `Consumable` revela una **asimetría en el orden de evaluación de los casos límite** que produce comportamientos divergentes ante los mismos datos de entrada.

En [`Consumable::percentRemaining()`](file:///d:/Jhast/4to/ps/prueba/snipe-it/app/Models/Consumable.php#L167-L178) (líneas 167–178), la primera condición evaluada es si `consumables_users_count == 0`, retornando `100` antes de verificar si `qty` es cero. Esto significa que un consumible con `qty = 0` y `consumables_users_count = 0` retorna `100` (cien por ciento disponible), cuando la lectura lógica del estado sería `0` (no hay stock).

En contraste, [`Accessory::percentRemaining()`](file:///d:/Jhast/4to/ps/prueba/snipe-it/app/Models/Accessory.php#L282-L292) (líneas 282–292) evalúa primero si `qty == 0 || qty == ''`, retornando `0` antes de verificar si `checkouts_count == 0`. Ante los mismos datos (`qty = 0`, `checkouts = 0`), `Accessory` retorna `0` mientras que `Consumable` retorna `100`. Esta divergencia en la lógica de negocio para entidades semánticamente análogas constituye un defecto de consistencia que, al no estar cubierto por pruebas unitarias parametrizadas, puede propagarse silenciosamente.

### 3.2 Asimetría de seguridad en `isDeletable()`

El método `isDeletable()` actúa como guardián de autorización antes de permitir la eliminación de un registro. Su implementación varía significativamente entre modelos, configurando una **superficie de ataque inconsistente**.

La implementación correcta y más robusta, presente en modelos como `Company`, `Consumable`, `Statuslabel`, `Depreciation`, `Component`, `AssetModel`, `Department`, `Location`, `Manufacturer` y `Supplier`, incluye obligatoriamente la verificación del `Gate` como primera condición:

```php
// Ejemplo: Consumable.php (L146–151)
public function isDeletable()
{
    return Gate::allows('delete', $this)
        && ($this->numCheckedOut() === 0)
        && ($this->deleted_at == '');
}
```

Sin embargo, [`Accessory::isDeletable()`](file:///d:/Jhast/4to/ps/prueba/snipe-it/app/Models/Accessory.php#L136-L139) (línea 136–139) omite por completo la verificación de autorización vía `Gate`:

```php
// Accessory.php (L136–139) — sin verificación Gate
public function isDeletable()
{
    return $this->checkouts_count === 0;
}
```

Esta implementación delega íntegramente la responsabilidad de autorización a la capa del controlador o del policy, sin garantía contractual a nivel de modelo. Un consumidor del modelo que invoque `isDeletable()` directamente recibirá `true` si no hay checkouts activos, independientemente de si el usuario autenticado posee el permiso `delete`. Esta asimetría es verificable en la suite de pruebas: ningún test unitario existente en `tests/Unit/AccessoryTest.php` ni en `tests/Feature/Accessories/` verifica que un usuario sin permisos de eliminación obtenga `false` de `isDeletable()`.

---

## 4. Conclusión

El diagnóstico revela que la cobertura de pruebas unitarias aisladas en Snipe-IT es insuficiente para garantizar la regresión segura de la lógica de negocio crítica de sus modelos Eloquent. La estrategia del equipo para el presente ciclo de evaluación consiste en **inyectar pruebas unitarias verdaderamente aisladas** —utilizando instanciación directa con `new Model([...])` y mocks de dependencias externas mediante `Mockery` y la fachada `Gate::shouldReceive()`— con el objetivo de alcanzar una cobertura mínima del **85%** en las líneas de código correspondientes a los módulos asignados (`Company`, `Statuslabel`, `Consumable` y modelos relacionados). Esta estrategia permitirá detectar regresiones de comportamiento sin dependencia de base de datos, reduciendo el tiempo de ejecución del ciclo de pruebas y aumentando la precisión diagnóstica de cada fallo reportado.
