# Plan de Implementación Detallado: HU-001.2 (v1.3 - Mobile Refined)

**ID JIRA:** RAI-1.2
**Historia de Usuario:** [HU-001.2](./hu001.2.md)
**Diseño Técnico Frontend:** [frontend-tech-design-HU-001.2.md](./frontend-tech-design-HU-001.2.md)

---

## 1. Fase de Preparación y Configuración

- [ ] Crear rama en Git: `feature/HU-001.2-error-handling`
- [ ] Revisar y confirmar dependencias (`get`, `supabase_flutter`) en `pubspec.yaml`.
- [ ] Validar que el entorno de Supabase esté accesible (ej. verificando que las credenciales del cliente en el código coincidan con las del dashboard de Supabase).

## 2. Fase de Desarrollo de Componentes

### 2.1. Sistema de Excepciones

- [ ] **Crear archivo `lib/app/core/exceptions/auth_exceptions.dart`**:
    - [ ] Definir la clase base abstracta `AuthException`. (Ref: L2-01)
    - [ ] Implementar las excepciones concretas: `CredentialsException`, `NetworkException`, y `ServerException`. (Ref: L2-02)

### 2.2. Clasificador de Errores

- [ ] **Crear archivo `lib/app/core/utils/error_classifier.dart`**:
    - [ ] Implementar la clase estática `ErrorClassifier` con el método `classifySupabaseError(dynamic error)`.
    - [ ] **Detalle de implementación:** El método debe inspeccionar el `error` de Supabase. Específicamente, buscar mensajes como `'Invalid login credentials'` en `error.message` para mapearlo a `CredentialsException`, y `SocketException` o `HandshakeException` para `NetworkException`.

### 2.3. Capa de Datos (DataSource)

- [ ] **Modificar `lib/app/data/datasources/remote/auth_remote_data_source.dart`**:
    - [ ] Refactorizar el método `signIn` para envolver la llamada a Supabase en un bloque `try-catch`.
    - [ ] Dentro del bloque `catch`, invocar `ErrorClassifier.classifySupabaseError` y relanzar la excepción tipificada correspondiente para desacoplar la capa de datos.

### 2.4. UI Utilities (Reutilización de Componentes)

- [ ] **Crear archivo `lib/app/core/ui/snackbar_utils.dart`**:
    - [ ] Crear una clase `SnackbarUtils` con un método estático `showError(String message)`.
    - [ ] Implementar la lógica para mostrar un `Get.snackbar` con el estilo visual de error especificado (fondo rojo, icono de error, etc.).
    - [ ] **Detalle de implementación:** Configurar `snackPosition: SnackPosition.BOTTOM` y un `margin` adecuado para evitar que tape elementos fijos de la UI. Añadir una llamada a `HapticFeedback.mediumImpact()` para proveer feedback táctil al usuario.

### 2.5. Capa de Presentación (Controller)

- [ ] **Modificar `lib/app/presentation/modules/auth/controllers/auth_controller.dart`**:
    - [ ] Añadir las propiedades reactivas: `final RxString errorMessage = ''.obs;` y `final RxBool hasError = false.obs;`.
    - [ ] En el método `onInit()`, registrar un `ever(hasError, ...)` que, cuando `hasError` sea `true`, llame a `SnackbarUtils.showError(errorMessage.value)`. Esto centraliza el manejo de efectos secundarios en el controller.
    - [ ] Crear el método privado `_handleError(String message)` para actualizar el estado de error y `clearError()` para limpiarlo.
    - [ ] Refactorizar el método `login()`:
        - [ ] **Como primera línea**, invocar `clearError()` para dar feedback instantáneo al usuario de que se está reintentando la acción.
        - [ ] Cambiar el manejo de `result.fold` a un bloque `try-catch` que capture las excepciones tipificadas (`CredentialsException`, `NetworkException`, etc.). (Ref: L2-07)
    - [ ] En el bloque `finally` del `try-catch`, asegurar que `isLoading.value` siempre se establezca en `false` para restaurar el estado de la UI.

### 2.6. Capa de Presentación (View)

- [ ] **Modificar `lib/app/presentation/modules/auth/views/login_view.dart`**:
    - [ ] **Eliminar cualquier lógica de la vista que muestre el Snackbar.** La vista ahora solo se preocupa de mostrar los widgets y delegar eventos. El `ever` en el controller se encargará del efecto secundario.
    - [ ] Refactorizar el botón de login en un método privado `_buildLoginButton()` que envuelva el botón en un `Obx` para observar `controller.isLoading` y mostrar el `CircularProgressIndicator` o el texto del botón de forma eficiente.

## 3. Fase de Pruebas Unitarias (Ref: L3-05)

### 3.1. Pruebas del Clasificador

- [ ] **Crear `test/app/core/utils/error_classifier_test.dart`**:
    - [ ] Probar que un `AuthException` de Supabase con el mensaje `'Invalid login credentials'` se clasifica como `CredentialsException`.
    - [ ] Probar que un `SocketException` se clasifica como `NetworkException`.
    - [ ] Probar que un error desconocido o genérico se clasifica como `ServerException`.

### 3.2. Pruebas del Controller

- [ ] **Crear/Modificar `test/app/presentation/modules/auth/controllers/auth_controller_test.dart`**:
    - [ ] Mockear `LoginUseCase`.
    - [ ] Probar que cuando el use case lanza `CredentialsException`, `errorMessage` y `hasError` se actualizan correctamente.
    - [ ] Probar que cuando el use case lanza `NetworkException`, `errorMessage` se actualiza con el mensaje de red.
    - [ ] Probar que el método `clearError()` reinicia los estados de error a sus valores iniciales.
    - [ ] Probar que `isLoading` se establece en `false` en el bloque `finally`, tanto en caso de éxito como de error.
    - [ ] Probar que `login()` llama a `clearError()` al inicio de su ejecución.

## 4. Fase de Pruebas de Widget (Ref: L3-05)

- [ ] **Crear/Modificar `test/app/presentation/modules/auth/views/login_view_test.dart`**:
    - [ ] Mockear `AuthController`. **No mockear `SnackbarUtils`**, en su lugar, verificar que el `ever` en el `onInit` del controller se configura correctamente.
    - [ ] Probar que el botón de login está deshabilitado y muestra un `CircularProgressIndicator` cuando `isLoading.value` es `true`.
    - [ ] **Prueba de performance:** Verificar que al cambiar `isLoading`, solo el widget del botón (`Obx`) se reconstruye, no toda la vista.
    - [ ] Probar que el botón está habilitado cuando `isLoading.value` es `false`.

## 5. Fase de Integración de Componentes

- [ ] Verificar que una `AuthException` de Supabase con credenciales incorrectas se propaga a través de `AuthRemoteDataSource`, `AuthRepository`, y `LoginUseCase` hasta ser capturada como `CredentialsException` en `AuthController`.
- [ ] Validar que el `ever` worker en `AuthController` detecta el cambio de estado (`hasError`) y dispara la llamada a `SnackbarUtils.showError`.

## 6. Fase de Pruebas de Aceptación (Estrategia guiada por L3-05)

- [ ] **Verificar AC: Error por Credenciales Incorrectas.** Simular un login con contraseña incorrecta y validar que el Snackbar "Credenciales inválidas." aparece y se siente una vibración.
- [ ] **Verificar AC: Error por Problemas de Red.** Simular un login sin conexión a internet y validar que el Snackbar "Error de red..." aparece.
- [ ] **Verificar AC: Limpieza Automática de Errores.** Generar un error, luego comenzar a escribir en los campos de texto o pulsar el botón de login de nuevo y verificar que el error visual desaparece inmediatamente.
- [ ] **Verificar AC: Comportamiento durante Estado de Carga.** Verificar que el botón se deshabilita y el indicador de carga aparece durante el intento de login, y que todo se restaura después del error.

## 7. Fase de Documentación

- [ ] Añadir docstrings a todos los nuevos métodos y clases públicas.
- [ ] Actualizar el `README.md` del módulo de autenticación si se realizan cambios significativos en su estructura o comportamiento.

## 8. Fase de Refinamiento y Revisión Final

- [ ] Revisar el código para eliminar cualquier `print` o `debugPrint` innecesario.
- [ ] Ejecutar el formateador y analizador de Dart (`flutter format .` y `flutter analyze`) para asegurar la calidad del código.
- [ ] Realizar una auto-revisión del Pull Request, comparando los cambios con este plan de implementación.
- [ ] Mezclar la rama `feature/HU-001.2-error-handling` a la rama principal después de la aprobación.
