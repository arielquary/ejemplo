---
document_id: "TEC-RAC-FRONT-002"
title: "Diseño Técnico Frontend: Manejo de Errores de Autenticación"
project_name: "RaiSE Admin Console (Frontend)"
feature_us_ref: "HU-001.2"
version: "1.0"
date: "2024-12-29"
author: "Tech Lead Frontend RaiSE"
related_docs:
  - "01_ESTRUCTURA_Y_CAPAS.md"
  - "02_GESTION_DE_ESTADO_Y_FLUJO_DE_DATOS.md"
  - "HU-001.1"
  - "TEC-RAC-002"
status: "Draft"
---
# Diseño Técnico Frontend: Manejo de Errores de Autenticación

**Reglas de Cursor Relevantes:**

- `@rules/201-arquitectura-frontend-flutter.mdc`
- `@rules/205-gestion-estado-getx.mdc`
- `@rules/230-capa-servicios-http.mdc`
- `@rules/411-seguridad-cliente-flutter.mdc`
- `@rules/601-estrategia-pruebas-flutter.mdc`
- `@rules/220-convenciones-nomenclatura-dart.mdc`

## 1. Visión General y Objetivo

Implementar un sistema robusto de manejo de errores en la funcionalidad de autenticación de RaiSE Admin Console que proporcione feedback visual claro y específico al usuario cuando falla el proceso de login. La solución debe integrarse seamlessly with the existing Flutter/GetX architecture, showing user-friendly error messages via reactive Snackbars and maintaining the application state consistent during errors.

### Capacidades a Construir:

- Sistema de feedback visual automático para errores de login
- Clasificación inteligente de tipos de errores (credenciales, red, servidor)
- Limpieza automática de errores en nuevos intentos
- Estados de carga reactivos durante el proceso de autenticación

## 2. Solución Propuesta

The solution extends the existing `AuthController` with reactive GetX properties for error handling (`errorMessage.obs`, `hasError.obs`) and modifies the `LoginView` to observe these changes automatically. A system of typed exceptions is implemented that classifies Supabase errors and converts them into specific messages in Spanish. Errors are shown via consistent Snackbars that auto-hide and auto-clean up in new login attempts.

### Integración con Arquitectura Existente:

- **Extensión sin Breaking Changes**: Se extiende `AuthController` without modifying the existing API
- **Observers Reactivos**: Uso de `Obx()` for automatic reactivity of UI
- **Consistencia Visual**: Snackbars with uniform design following the app theme
- **Clean Architecture**: Maintaining established layer separation

## 3. Arquitectura y Desglose de Componentes (Flutter)

### Componentes Modificados:

* **`/lib/app/presentation/modules/auth/controllers/auth_controller.dart`**:

  - **Extensión**: Agregar propiedades reactivas `RxString errorMessage = ''.obs`, `RxBool hasError = false.obs`
  - **Nuevos Métodos**: `_handleError(String message)`, `clearError()`, `_setLoading(bool loading)`
  - **Modificación del método `login()`**: Implementar try-catch específicos para excepciones tipificadas
  - **Estado**: Gestión reactiva de errores, carga y autenticación
* **`/lib/app/presentation/modules/auth/views/login_view.dart`**:

  - **Extensión**: Agregar `_buildErrorObserver()` widget with `Obx()` for observing error changes
  - **Nuevo Método**: `_showErrorSnackbar(String message)` for showing consistent Snackbars
  - **Modificación del botón**: Make login button reactive with loading state (`Obx()`)
  - **Observer Integration**: Use `WidgetsBinding.addPostFrameCallback()` for showing Snackbars
* **`/lib/app/data/datasources/remote/auth_remote_data_source.dart`**:

  - **Extensión**: Integrate `ErrorClassifier.classifySupabaseError()` in `signIn()` method
  - **Try-Catch Enhancement**: Capture Supabase errors and rethrow typed exceptions
  - **Error Mapping**: Convert technical errors to domain exceptions

### Nuevos Componentes:

* **`/lib/app/core/exceptions/auth_exceptions.dart`**:

  - **AuthException (abstract)**: Base class for authentication exceptions
  - **CredentialsException**: For incorrect login credentials
  - **NetworkException**: For connectivity issues
  - **ServerException**: For server errors
  - **SessionExpiredException**: For expired sessions (future)
* **`/lib/app/core/utils/error_classifier.dart`**:

  - **ErrorClassifier**: Static class with `classifySupabaseError(dynamic error)` method
  - **Classification Algorithm**: Logic for categorizing Supabase Auth errors
  - **Smart Mapping**: Convert technical errors to typed exceptions
* **`/lib/app/core/ui/error_snackbar_specs.dart`**:

  - **ErrorSnackbarSpecs**: Design specifications for error Snackbars
  - **Design Constants**: Colors, duration, position, icons
  - **Consistency Helper**: Ensure uniform design throughout the app

### Flujo de Navegación:

- **Sin Cambios en Navegación**: La funcionalidad no modifica el flujo de navegación existente
- **Estado en Pantalla**: El usuario permanece en `LoginView` durante errores
- **Feedback Visual**: Snackbars se muestran sobre la pantalla actual sin navegación
- **Limpieza Automática**: Errores se limpian en nuevos intentos sin intervención manual

## 4. Interacción con Backend y Contratos de API

* **Endpoint:** `POST supabase.auth.signInWithPassword()`
  * **Servicio Frontend:** `AuthRemoteDataSource`
  * **Método del Servicio:** `signIn(String email, String password)`
  * **Descripción:** Autenticación de usuario con email y contraseña, with intelligent error handling
  * **Modelo de Datos (Request):**
    ```dart
    {
      email: String,
      password: String
    }
    ```
  * **Modelo de Datos (Response Exitosa):**
    ```dart
    AuthResponse {
      user: User?,
      session: Session?
    }
    ```
  * **Errores Esperados y Clasificación:**
    ```dart
    // Credenciales incorrectas → CredentialsException
    AuthException("Invalid login credentials")

    // Problemas de red → NetworkException  
    SocketException | TimeoutException | HttpException

    // Errores del servidor → ServerException
    AuthException("Email rate limit exceeded")
    ```

## 5. Gestión de Estado (GetX)

* **Controller:** `AuthController extends GetxController`
  * **Estado Gestionado:**
    * `RxBool isLoading = false.obs`: Controla loading indicator in button and UI
    * `RxString errorMessage = ''.obs`: Stores current error message to display
    * `RxBool hasError = false.obs`: Boolean flag to determine if there's an active error
    * `RxBool isAuthenticated = false.obs`: Authentication state (existing)
  * **Flujo de Actualización:**
    1. UI calls `controller.login(email, password)`
    2. Controller executes `clearError()` and `isLoading.value = true`
    3. Controller calls `LoginUseCase.execute()` which can throw typed exceptions
    4. In case of exception: Controller executes `_handleError(message)` which updates `errorMessage.obs` and `hasError.obs`
    5. Observer in UI (`Obx()`) detects change automatically
    6. UI executes `_showErrorSnackbar()` using `WidgetsBinding.addPostFrameCallback()`
    7. Controller always executes `isLoading.value = false` in `finally` block

### Controller Methods:

```dart
// Main method extended
Future<void> login(String email, String password) async {
  try {
    clearError();
    _setLoading(true);
    final user = await _loginUseCase.execute(email, password);
    // Success logic...
  } on CredentialsException catch (e) {
    _handleError(e.message);
  } on NetworkException catch (e) {
    _handleError(e.message);
  } catch (e) {
    _handleError('Unexpected error. Try again.');
  } finally {
    _setLoading(false);
  }
}

// State handling methods
void _handleError(String message) {
  errorMessage.value = message;
  hasError.value = true;
}

void clearError() {
  errorMessage.value = '';
  hasError.value = false;
}
```

## 6. Persistencia y Modelo de Datos Local

* **Datos a Persistir:** No se requiere persistencia adicional para esta funcionalidad
* **Estado Temporal:** Los errores son efímeros y se gestionan solo en memoria
* **Limpieza Automática:** Los errores se limpian automáticamente en nuevos intentos
* **Seguridad:** No se almacenan credenciales fallidas ni mensajes de error sensibles

## 7. Consideraciones de Seguridad (Cliente)

* **Manejo de Datos Sensibles:**
  - Los mensajes de error no exponen información sensible sobre la existencia de usuarios
  - No se revelan detalles técnicos específicos del backend en mensajes de usuario
  - Los errores detallados se logean solo en modo debug
* **Autenticación/Autorización:**
  - La funcionalidad opera en estado no autenticado (pantalla de login)
  - No se requiere autenticación biométrica para esta funcionalidad
  - Los errores no comprometen el estado de seguridad de la aplicación
* **Sanitización:**
  - Implementación de `SecurityPrinciples.sanitizeErrorMessage()` for cleaning sensitive information
  - Validación de longitud de mensajes para prevenir overflow
* **Logging Controlado:**
  ```dart
  // Solo en debug
  if (kDebugMode) {
    debugPrint('Auth error details: $detailedError');
  }
  ```

## 8. Estrategia de Manejo de Errores

* **Errores de Red/API:**
  - **NetworkException**: Se muestra Snackbar rojo con mensaje "Error de red. Por favor, verifica tu conexión."
  - **Duración**: 4 segundos con auto-ocultamiento
  - **Posición**: Parte inferior de la pantalla (`SnackPosition.BOTTOM`)
  - **Diseño**: Fondo rojo, texto blanco, ícono de error
* **Errores de Credenciales:**
  - **CredentialsException**: Se muestra Snackbar con mensaje "Credenciales inválidas."
  - **Comportamiento**: Mismo diseño visual que errores de red
  - **Seguridad**: Mensaje genérico que no revela si el email existe
* **Errores del Servidor:**
  - **ServerException**: Se muestra Snackbar con mensaje "Error del servidor. Intenta más tarde."
  - **Casos**: Rate limiting, errores 500, servicios no disponibles
* **Errores Inesperados:**
  - **Exception genérica**: Se muestra mensaje "Error inesperado. Intenta nuevamente."
  - **Logging**: Detalles técnicos se logean para debugging
* **Limpieza Automática:**
  - Los errores se limpian automáticamente al iniciar nuevo intento de login
  - No se acumulan múltiples Snackbars simultáneamente
  - Estado se restaura completamente en cada nuevo intento

### Implementación de Snackbars:

```dart
void _showErrorSnackbar(String message) {
  Get.snackbar(
    'Authentication Error',
    message,
    snackPosition: SnackPosition.BOTTOM,
    backgroundColor: Colors.red.shade400,
    colorText: Colors.white,
    duration: const Duration(seconds: 4),
    margin: const EdgeInsets.all(16),
    borderRadius: 8,
    icon: const Icon(Icons.error_outline, color: Colors.white),
    shouldIconPulse: false,
    barBlur: 20,
  );
}
```

## 9. Estrategia de Pruebas

* **Pruebas Unitarias (`test/app/presentation/modules/auth/controllers/`):**
  * `auth_controller_test.dart`:
    - Probar manejo de `CredentialsException` → verificar `errorMessage.obs` y `hasError.obs`
    - Probar manejo de `NetworkException` → verificar mensaje específico de red
    - Probar limpieza automática de errores en nuevos intentos
    - Probar estados de carga (`isLoading.obs`) durante errores
    - Mockear `LoginUseCase` para simular diferentes tipos de excepciones
* **Pruebas Unitarias (`test/app/core/utils/`):**
  * `error_classifier_test.dart`:
    - Probar clasificación de errores de Supabase Auth específicos
    - Probar manejo de `SocketException` → `NetworkException`
    - Probar casos edge y errores desconocidos → `ServerException`
* **Pruebas de Widget (`test/app/presentation/modules/auth/views/`):**
  * `login_view_test.dart`:
    - Verificar que observer (`Obx()`) detecta cambios en `errorMessage.obs`
    - Probar que botón de login se deshabilita cuando `isLoading.obs` es true
    - Verificar que Snackbar se muestra con diseño correcto cuando `hasError.obs` es true
    - Probar interacciones de usuario (tap en botón) con diferentes estados de error
    - Mockear `AuthController` para simular diferentes estados
* **Pruebas de Integración (`integration_test/`):**
  * `login_error_flow_test.dart`:
    - Flujo completo: Usuario ingresa credenciales incorrectas → ve Snackbar de error
    - Flujo de limpieza: Error se muestra → usuario intenta nuevamente → error se limpia
    - Flujo de red: Simular pérdida de conectividad → verificar mensaje de red
    - Verificar que estados de UI se mantienen consistentes durante todo el flujo

### Casos de Prueba Específicos:

```dart
// Ejemplo de prueba unitaria para AuthController
test('should handle CredentialsException and update error state', () async {
  // Arrange
  when(() => mockLoginUseCase.execute(any(), any()))
      .thenThrow(const CredentialsException());
  
  // Act
  await controller.login('test@example.com', 'wrongpassword');
  
  // Assert
  expect(controller.hasError.value, true);
  expect(controller.errorMessage.value, 'Credenciales inválidas.');
  expect(controller.isLoading.value, false);
});

// Ejemplo de prueba de widget para LoginView
testWidgets('should show error snackbar when hasError is true', (tester) async {
  // Arrange
  when(() => mockController.hasError).thenReturn(true.obs);
  when(() => mockController.errorMessage).thenReturn('Test error'.obs);
  
  // Act
  await tester.pumpWidget(createLoginView());
  await tester.pump();
  
  // Assert
  expect(find.text('Test error'), findsOneWidget);
  expect(find.byIcon(Icons.error_outline), findsOneWidget);
});
```

## 10. Alternativas Consideradas

* **Alternativa 1: Manejo de Errores con Dialogs**

  - **Descripción**: Usar `AlertDialog` en lugar de `Snackbar` para mostrar errores
  - **Razón de Rechazo**: Interrumpe más la experiencia del usuario, requiere acción manual para cerrar, no se alinea con mejores prácticas de UX móvil para errores no críticos
* **Alternativa 2: Estado de Error en Formulario**

  - **Descripción**: Mostrar errores directamente debajo de los campos de texto
  - **Razón de Rechazo**: Menos visible para errores de red/servidor, requiere modificaciones significativas al layout existente, no es consistente con errores globales
* **Alternativa 3: Manejo de Estado con Bloc**

  - **Descripción**: Usar BLoC pattern en lugar de GetX para manejo de errores
  - **Razón de Rechazo**: El proyecto ya utiliza GetX como patrón establecido, cambiar introduciría inconsistencias arquitectónicas y aumentaría complejidad
* **Alternativa 4: Retry Automático**

  - **Descripción**: Implementar reintentos automáticos para errores de red
  - **Razón de Rechazo**: Puede ser molesto para el usuario, consume recursos innecesariamente, mejor dejar control al usuario

## 11. Preguntas Abiertas y Riesgos

* **Pregunta: ¿Implementar analytics para tracking de errores?**

  - Evaluar si se requiere enviar métricas de errores de login para análisis de negocio
  - Considerar implicaciones de privacidad y GDPR
* **Pregunta: ¿Manejo específico para cuentas bloqueadas o suspendidas?**

  - Definir si Supabase retorna errores específicos para estos casos
  - Determinar mensajes y acciones apropiadas para el usuario
* **Pregunta: ¿Internacionalización de mensajes de error?**

  - Evaluar si se requiere soporte multi-idioma en el futuro
  - Considerar estructura de mensajes para fácil localización
* **Riesgo: Cambios en API de Supabase Auth**

  - Los mensajes de error de Supabase podrían cambiar, afectando la clasificación
  - **Mitigación**: Implementar tests robustos y monitoreo de errores no clasificados
* **Riesgo: Performance con múltiples observers**

  - Múltiples `Obx()` podrían impactar rendimiento si no se optimizan
  - **Mitigación**: Usar observers específicos y evitar reconstrucciones innecesarias
* **Riesgo: Inconsistencia visual entre plataformas**

  - Snackbars podrían verse diferentes en iOS vs Android
  - **Mitigación**: Testing exhaustivo en ambas plataformas y uso de diseño personalizado

---

**Documento preparado por:** Tech Lead Frontend RaiSE
**Fecha:** 2024-12-29
**Versión:** 1.0
**Estado:** Draft - Pendiente de revisión técnica
