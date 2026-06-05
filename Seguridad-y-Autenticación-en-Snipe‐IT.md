# Documentación Técnica: Seguridad y Autenticación en Snipe-IT

## 1. Introducción
Este documento detalla la arquitectura de seguridad implementada para la gestión de usuarios y el proceso de autenticación en Snipe-IT. La robustez del sistema se basa en tres pilares: protección de datos en reposo, auditoría de accesos y mecanismos de defensa activa contra ataques de fuerza bruta.

---

## 2. Gestión de Usuarios y Seguridad de Datos

### 2.1 Protección de Credenciales
El modelo `User` implementa medidas estrictas para asegurar que la información sensible nunca sea expuesta o almacenada de forma insegura.

*   **Hashing Automático**: Snipe-IT utiliza `bcrypt` para el almacenamiento de contraseñas. A través de Eloquent, se asegura que cualquier valor asignado al campo `password` sea procesado por un algoritmo de hashing antes de persistir en la base de datos.
*   **Ofuscación en Salidas (Casting & Hidden)**: Atributos como `password`, `remember_token` y `permissions` están definidos en el array `$hidden` del modelo, lo que garantiza que no se incluyan en respuestas JSON o conversiones a array.

#### Ejemplo de validación en `UserTest.php`:
```php
/**
 * U-002: Password Is Hashed and Hidden
 */
public function testU_002_PasswordIsHashedAndHidden()
{
    $user = User::factory()->create(['password' => 'secret123']);
    $this->assertTrue(Hash::check('secret123', $user->password)); // Verifica hashing
    
    $array = $user->toArray();
    $this->assertArrayNotHasKey('password', $array); // Verifica exclusión en output
}
```

### 2.2 Integridad y Ciclo de Vida
El sistema utiliza **Soft Deletes** para prevenir la pérdida accidental de datos históricos. Al eliminar un usuario, el registro permanece en la base de datos con una marca de tiempo en `deleted_at`, permitiendo auditorías posteriores y restauraciones si es necesario.

---

## 3. Protocolo de Autenticación (Login)

### 3.1 Proceso de Verificación
El flujo de inicio de sesión sigue una lógica de validación jerárquica:
1.  **Saneamiento de Entrada**: Validación de presencia de `username` y `password`.
2.  **Verificación de Estado**: El usuario debe estar marcado como `activated=1` para acceder.
3.  **Registro de Auditoría**: Cada intento, exitoso o fallido, se registra en la tabla `login_attempts`.

### 3.2 Registro de Intentos de Acceso
Para fines forenses y de seguridad, se capturan metadatos críticos de cada solicitud de login:
*   **Identidad**: Nombre de usuario intentado.
*   **Origen**: Dirección IP remota (`remote_ip`).
*   **Entorno**: User-Agent del navegador.
*   **Resultado**: Flag booleano de éxito/fallo.

---

## 4. Mecanismos de Defensa: Throttling

### 4.1 Protección contra Fuerza Bruta
Snipe-IT implementa un sistema de **Throttling** dinámico. Cuando el sistema detecta múltiples fallos consecutivos desde una misma IP o para un mismo usuario, activa un bloqueo temporal.

*   **Lógica de Bloqueo**: Al superar el límite configurado (ej. 5 intentos), el controlador de autenticación arroja una excepción de validación y responde con un código `302` hacia el formulario de origen.
*   **Retroalimentación al Usuario**: El mensaje de error es dinámico e indica el tiempo de espera restante: *"Demasiados intentos de acceso. Por favor intente nuevamente en 60 segundos"*.

### 4.2 Estabilización de Pruebas (Cache Management)
Debido a que el throttling depende del estado de la caché, las pruebas automatizadas requieren una limpieza exhaustiva del entorno para evitar "falsos positivos" o bloqueos residuales de ejecuciones anteriores.

#### Implementación en `LoginTest.php`:
```php
protected function setUp(): void
{
    parent::setUp();
    // Limpieza crítica para asegurar un entorno de pruebas predecible
    Cache::flush();
}

/**
 * Verifica que el throttling sea respetado tras múltiples intentos fallidos.
 */
public function test_login_throttle_config_is_respected()
{
    // ... configuración de intentos fallidos ...
    $response->assertSessionHasErrors(['username']);
    $this->followRedirects($response)->assertSee(trans('auth.throttle', ['seconds' => 60]));
}
```

---

## 5. Conclusión
La arquitectura de seguridad de Snipe-IT está diseñada para ser proactiva. La combinación de hashing robusto, auditoría detallada de intentos y protección de caché asegura que el sistema sea resistente a vectores de ataque comunes, manteniendo al mismo tiempo una trazabilidad total de las interacciones de los usuarios.
