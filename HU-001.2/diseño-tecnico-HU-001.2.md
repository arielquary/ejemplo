---
document_id: "TEC-RAC-002"
title: "Diseño Técnico: Manejo de Errores de Autenticación"
project_name: "RaiSE Admin Console"
feature_us_ref: "HU-001.2"
client: "RaiSE"
version: "1.0"
date: "2024-12-29"
author: "Arquitecto de Soluciones RaiSE"
related_docs:
  - "HU-001.1"
  - "FID-001"
  - "TEC-RAC-001"
status: "Draft"
---
# Diseño Técnico: Manejo de Errores de Autenticación

**Funcionalidad/Historia de Usuario Relacionada:** [HU-001.2](./HU-001.2.md) - Manejo de Errores de Login
**Documentos Relacionados:** HU-001.1 (Login Básico), FID-001 (Autenticación), TEC-RAC-001 (Login Básico)

## 1. Visión General y Objetivo

Implementar un sistema robusto de manejo de errores para la funcionalidad de autenticación en RaiSE Admin Console, proporcionando feedback claro y específico al usuario cuando falla el proceso de login. El sistema debe seguir los principios de Clean Architecture establecidos en el proyecto, utilizando GetX para gestión reactiva del estado y Supabase como backend de autenticación.

### Objetivos Técnicos:

- Clasificar errores de autenticación de forma inteligente
- Proporcionar mensajes de error user-friendly en español
- Implementar feedback visual consistente mediante Snackbars
- Mantener el estado de la aplicación coherente durante errores
- Asegurar la limpieza automática de errores en nuevos intentos

## 2. Solución Propuesta

La solución implementa un sistema de excepciones tipificadas que intercepta errores de Supabase Auth, los clasifica según su tipo (credenciales, red, servidor) y los convierte en mensajes específicos para el usuario. El sistema utiliza GetX para gestión reactiva del estado, permitiendo que la UI observe automáticamente los cambios de error y muestre Snackbars de forma consistente.

### Componentes Principales:

1. **Sistema de Excepciones Tipificadas**: Jerarquía de excepciones personalizadas
2. **Clasificador de Errores**: Algoritmo inteligente para categorizar errores de Supabase
3. **Controller Reactivo**: Extensión del AuthController con manejo de errores
4. **UI Observadora**: LoginView con observers para mostrar errores automáticamente

## 3. Arquitectura y Desglose de Componentes

### Diagrama de Arquitectura Clean Architecture

```mermaid
graph TB
    subgraph "Presentation Layer"
        LV[LoginView<br/>GetView<AuthController>]
        SB[Snackbar System<br/>Get.snackbar()]
        OBS[Error Observer<br/>Obx()]
    end
  
    subgraph "Application Layer"
        AC[AuthController<br/>GetxController]
        EH[Error Handler<br/>_handleError()]
    end
  
    subgraph "Domain Layer"
        LUC[LoginUseCase<br/>execute()]
        AR[AuthRepository<br/>Interface]
        AE[AuthExceptions<br/>Hierarchy]
    end
  
    subgraph "Infrastructure Layer"
        ARI[AuthRepositoryImpl<br/>Implementation]
        ARDS[AuthRemoteDataSource<br/>Supabase Client]
        EC[ErrorClassifier<br/>classifySupabaseError()]
    end
  
    subgraph "External Services"
        SB_API[Supabase Auth API<br/>signInWithPassword()]
    end
  
    %% Flujo normal
    LV -->|login()| AC
    AC -->|execute()| LUC
    LUC -->|login()| AR
    AR -.->|implements| ARI
    ARI -->|signIn()| ARDS
    ARDS -->|auth.signIn()| SB_API
  
    %% Flujo de error
    SB_API -.->|AuthException| ARDS
    ARDS -->|classifyError()| EC
    EC -.->|throws| AE
    AE -.->|propagates| AC
    AC -->|_handleError()| EH
    EH -->|errorMessage.obs| OBS
    OBS -->|triggers| SB
  
    %% Estilos
    classDef presentation fill:#e1f5fe
    classDef application fill:#f3e5f5
    classDef domain fill:#e8f5e8
    classDef infrastructure fill:#fff3e0
    classDef external fill:#ffebee
  
    class LV,SB,OBS presentation
    class AC,EH application
    class LUC,AR,AE domain
    class ARI,ARDS,EC infrastructure
    class SB_API external
```

### Componentes Nuevos:

* **`AuthExceptions`** (lib/app/core/exceptions/auth_exceptions.dart): Jerarquía de excepciones personalizadas para clasificar errores de autenticación. Incluye CredentialsException, NetworkException, ServerException.
* **`ErrorClassifier`** (lib/app/core/utils/error_classifier.dart): Algoritmo inteligente para clasificar errores de Supabase y convertirlos en excepciones tipificadas.
* **`ErrorSnackbarSpecs`** (lib/app/core/ui/error_snackbar_specs.dart): Especificaciones de diseño para Snackbars de error consistentes.

### Componentes Modificados:

* **`AuthController`** (lib/app/presentation/modules/auth/controllers/auth_controller.dart): Extensión con propiedades reactivas para manejo de errores (errorMessage.obs, hasError.obs) y métodos para capturar excepciones tipificadas.
* **`LoginView`** (lib/app/presentation/modules/auth/views/login_view.dart): Integración de observers para detectar errores automáticamente y mostrar Snackbars con diseño consistente.
* **`AuthRemoteDataSource`** (lib/app/data/datasources/remote/auth_remote_data_source.dart): Integración del ErrorClassifier para interceptar y clasificar errores de Supabase antes de propagarlos.

### Servicios Externos:

* **`Supabase Auth API`** (supabase.auth.signInWithPassword): API de autenticación que puede fallar con diferentes tipos de errores que deben ser clasificados y manejados apropiadamente.

## 4. Flujo de Datos

### Flujo de Error Detallado

```mermaid
sequenceDiagram
    participant U as Usuario
    participant LV as LoginView
    participant AC as AuthController
    participant LUC as LoginUseCase
    participant AR as AuthRepository
    participant ARI as AuthRepositoryImpl
    participant ARDS as AuthRemoteDataSource
    participant EC as ErrorClassifier
    participant SB_API as Supabase Auth
    participant SB as Snackbar

    U->>LV: 1. Ingresa credenciales incorrectas
    LV->>AC: 2. login(email, password)
    AC->>AC: 3. clearError() + isLoading = true
    AC->>LUC: 4. execute(email, password)
    LUC->>AR: 5. login(email, password)
    AR->>ARI: 6. login(email, password)
    ARI->>ARDS: 7. signIn(email, password)
    ARDS->>SB_API: 8. auth.signInWithPassword()
  
    SB_API-->>ARDS: 9. AuthException("Invalid login credentials")
    ARDS->>EC: 10. classifySupabaseError(error)
    EC-->>ARDS: 11. CredentialsException()
    ARDS-->>ARI: 12. throw CredentialsException()
    ARI-->>AR: 13. throw CredentialsException()
    AR-->>LUC: 14. throw CredentialsException()
    LUC-->>AC: 15. throw CredentialsException()
  
    AC->>AC: 16. catch CredentialsException
    AC->>AC: 17. _handleError("Credenciales inválidas.")
    AC->>AC: 18. errorMessage.obs = "Credenciales inválidas."
    AC->>AC: 19. hasError.obs = true
    AC->>AC: 20. isLoading.obs = false
  
    LV->>LV: 21. Observer detecta cambio en errorMessage
    LV->>LV: 22. WidgetsBinding.addPostFrameCallback()
    LV->>SB: 23. _showErrorSnackbar(message)
    SB->>U: 24. Muestra Snackbar rojo con mensaje
```

### Flujo de Limpieza Automática

```mermaid
sequenceDiagram
    participant U as Usuario
    participant LV as LoginView
    participant AC as AuthController
    participant SB as Snackbar

    Note over U,SB: Estado inicial: Error mostrado previamente
    U->>LV: 1. Ingresa nuevas credenciales
    LV->>AC: 2. login(newEmail, newPassword)
    AC->>AC: 3. clearError() - Limpia estado anterior
    AC->>AC: 4. errorMessage.obs = ''
    AC->>AC: 5. hasError.obs = false
    LV->>LV: 6. Observer detecta limpieza
    LV->>SB: 7. Snackbar se oculta automáticamente
    Note over U,SB: Continúa flujo normal de login...
```

## 5. Contrato(s) de API

### Endpoint de Autenticación

* **Endpoint:** `POST supabase.auth.signInWithPassword()`
  * **Descripción:** Endpoint de Supabase para autenticación con email y contraseña
  * **Parámetros de la Solicitud:**
    ```typescript
    {
      email: string,
      password: string
    }
    ```
  * **Respuesta Exitosa:**
    ```typescript
    {
      user: User | null,
      session: Session | null
    }
    ```
  * **Respuestas de Error:**
    ```typescript
    // Credenciales incorrectas
    AuthException { message: "Invalid login credentials" }

    // Problemas de red
    SocketException | TimeoutException | HttpException

    // Errores del servidor
    AuthException { message: "Email rate limit exceeded" }
    ```

## 6. Cambios en el Modelo de Datos

### Nuevas Estructuras de Datos

* **AuthException Hierarchy:**

  ```dart
  abstract class AuthException implements Exception {
    final String message;
    final String? code;
    const AuthException(this.message, [this.code]);
  }

  class CredentialsException extends AuthException {
    const CredentialsException() : super('Credenciales inválidas.', 'INVALID_CREDENTIALS');
  }

  class NetworkException extends AuthException {
    const NetworkException() : super('Error de red. Por favor, verifica tu conexión.', 'NETWORK_ERROR');
  }

  class ServerException extends AuthException {
    const ServerException() : super('Error del servidor. Intenta más tarde.', 'SERVER_ERROR');
  }
  ```
* **Controller State Extensions:**

  ```dart
  // Nuevas propiedades reactivas en AuthController
  final RxString errorMessage = ''.obs;
  final RxBool hasError = false.obs;
  ```

### Sin Cambios en Base de Datos

No se requieren cambios en el esquema de base de datos ya que el manejo de errores es puramente del lado del cliente.

## 7. Algoritmos / Lógica Clave

### Algoritmo de Clasificación de Errores

```dart
class ErrorClassifier {
  static Exception classifySupabaseError(dynamic error) {
    // 1. Errores específicos de Supabase Auth
    if (error is AuthException) {
      switch (error.message) {
        case 'Invalid login credentials':
        case 'Email not confirmed':
        case 'Invalid email or password':
          return const CredentialsException();
        case 'Email rate limit exceeded':
        case 'Too many requests':
          return const ServerException();
        default:
          return const ServerException();
      }
    }
  
    // 2. Errores de conectividad
    if (error is SocketException || 
        error is TimeoutException ||
        error is HttpException) {
      return const NetworkException();
    }
  
    // 3. Error genérico del servidor
    return const ServerException();
  }
}
```

### Lógica de Manejo de Errores en Controller

```dart
Future<void> login(String email, String password) async {
  try {
    _clearError();              // Limpiar errores previos
    _setLoading(true);          // Activar estado de carga
  
    final user = await _loginUseCase.execute(email, password);
  
    if (user != null) {
      isAuthenticated.value = true;
      Get.offAllNamed(Routes.DASHBOARD);
    }
  
  } on CredentialsException catch (e) {
    _handleError(e.message);
  } on NetworkException catch (e) {
    _handleError(e.message);
  } on ServerException catch (e) {
    _handleError(e.message);
  } catch (e) {
    _handleError('Error inesperado. Intenta nuevamente.');
    debugPrint('Unexpected error: $e');
  } finally {
    _setLoading(false);         // Siempre restaurar estado
  }
}
```

## 8. Consideraciones de Seguridad

### Manejo Seguro de Errores

* **No Exposición de Información Sensible:** Los mensajes de error no revelan si un email específico existe en el sistema, manteniendo la privacidad de los usuarios.
* **Logging Controlado:** Los errores detallados se registran solo en modo debug, evitando la exposición de información sensible en producción.
* **Sanitización de Mensajes:** Implementación de funciones para remover información sensible de los mensajes de error antes de mostrarlos al usuario.
* **Validación de Longitud:** Prevención de overflow en mensajes largos que podrían causar problemas de UI.

### Implementación de Seguridad

```dart
class SecurityPrinciples {
  static const bool exposeUserExistence = false;
  static const bool logErrorsInProduction = false;
  
  static String sanitizeErrorMessage(String message) {
    return message.replaceAll(
      RegExp(r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}'), 
      '[EMAIL]'
    );
  }
}
```

## 9. Estrategia de Manejo de Errores

### Niveles de Manejo de Errores

1. **Nivel de Datos (AuthRemoteDataSource):**

   - Intercepta errores de Supabase
   - Clasifica errores usando ErrorClassifier
   - Lanza excepciones tipificadas
2. **Nivel de Aplicación (AuthController):**

   - Captura excepciones tipificadas
   - Convierte excepciones en mensajes user-friendly
   - Actualiza estado reactivo
3. **Nivel de Presentación (LoginView):**

   - Observa cambios en estado de error
   - Muestra Snackbars automáticamente
   - Maneja estados de carga y habilitación de botones

### Tipos de Errores Manejados

```dart
// Errores de credenciales
CredentialsException → "Credenciales inválidas."

// Errores de conectividad
NetworkException → "Error de red. Por favor, verifica tu conexión."

// Errores del servidor
ServerException → "Error del servidor. Intenta más tarde."

// Errores inesperados
Exception → "Error inesperado. Intenta nuevamente."
```

## 10. Alternativas Consideradas

### Alternativa 1: Manejo de Errores con Callbacks

**Descripción:** Usar callbacks tradicionales para manejar errores en lugar de excepciones tipificadas.
**Razón de Rechazo:** Menor legibilidad del código, dificultad para mantener estado consistente, y complejidad adicional en el flujo de datos.

### Alternativa 2: Mostrar Errores con Dialogs

**Descripción:** Usar AlertDialog en lugar de Snackbars para mostrar errores.
**Razón de Rechazo:** Interrumpe más la experiencia del usuario, requiere acción manual para cerrar, y no se alinea con las mejores prácticas de UX móvil.

### Alternativa 3: Manejo de Estado con Bloc

**Descripción:** Usar Bloc pattern en lugar de GetX para manejo de estado.
**Razón de Rechazo:** El proyecto ya utiliza GetX como patrón establecido, cambiar introduciría inconsistencias y aumentaría la complejidad.

## 11. Preguntas Abiertas y Riesgos

### Preguntas Abiertas:

* **¿Cómo manejar errores específicos de verificación de email?** - Pendiente definir si se requiere un tipo de excepción específico.
* **¿Implementar retry automático para errores de red?** - Evaluar si es necesario implementar lógica de reintentos.

### Riesgos:

* **Dependencia de la estabilidad de Supabase Auth:** Los cambios en los mensajes de error de Supabase podrían afectar la clasificación.
* **Rendimiento de observers:** Múltiples observers podrían impactar el rendimiento si no se optimizan correctamente.

## 12. Consideraciones para Estimación

### Factores de Complejidad Clave:

* **Implementación de jerarquía de excepciones:** Complejidad media, requiere diseño cuidadoso
* **Integración con GetX observers:** Complejidad baja, patrón ya establecido
* **Clasificador de errores:** Complejidad media, requiere análisis de diferentes tipos de errores de Supabase

### Incertidumbres Conocidas:

* **Variabilidad en mensajes de error de Supabase:** Posibles cambios en API externa
* **Comportamiento en diferentes plataformas:** Diferencias entre iOS, Android y Web

### Posibles Optimizaciones/Simplificaciones:

* **Usar mensajes genéricos inicialmente:** Reducir complejidad de clasificación
* **Implementar solo errores más comunes:** Posponer casos edge menos frecuentes

### Dependencias Críticas:

* **Estabilidad de Supabase SDK:** Versión específica debe ser probada
* **Configuración de GetX:** Dependencias ya establecidas en el proyecto

### Oportunidades de Reutilización:

* **Patrón de manejo de errores:** Reutilizable para otros módulos (registro, perfil, etc.)
* **Componentes de UI:** Snackbars y observers reutilizables en toda la aplicación

## 13. Estrategia de Pruebas

### Pruebas Unitarias

#### AuthController Tests

```dart
group('AuthController Error Handling', () {
  test('should handle CredentialsException correctly', () async {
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
});
```

#### ErrorClassifier Tests

```dart
group('ErrorClassifier', () {
  test('should classify Supabase auth errors correctly', () {
    // Arrange
    final supabaseError = AuthException('Invalid login credentials');
  
    // Act
    final result = ErrorClassifier.classifySupabaseError(supabaseError);
  
    // Assert
    expect(result, isA<CredentialsException>());
  });
});
```

### Pruebas de Widget

#### LoginView Tests

```dart
group('LoginView Error Display', () {
  testWidgets('should show error snackbar when hasError is true', (tester) async {
    // Arrange
    when(() => mockController.hasError).thenReturn(true.obs);
    when(() => mockController.errorMessage).thenReturn('Test error'.obs);
  
    // Act
    await tester.pumpWidget(testWidget);
    await tester.pump();
  
    // Assert
    expect(find.text('Test error'), findsOneWidget);
  });
});
```

### Pruebas de Integración

#### Flujo Completo de Error

```dart
group('Login Error Flow Integration', () {
  testWidgets('should show error snackbar for invalid credentials', (tester) async {
    // Arrange
    when(() => mockSupabaseClient.auth.signInWithPassword(any()))
        .thenThrow(AuthException('Invalid login credentials'));
  
    // Act
    await tester.enterText(emailField, 'test@example.com');
    await tester.enterText(passwordField, 'wrongpassword');
    await tester.tap(loginButton);
    await tester.pumpAndSettle();
  
    // Assert
    expect(find.text('Credenciales inválidas.'), findsOneWidget);
  });
});
```

### Cobertura de Pruebas Objetivo

* **Cobertura de Código:** Mínimo 90% para componentes críticos
* **Cobertura de Escenarios:** 100% de los criterios de aceptación
* **Cobertura de Excepciones:** Todos los tipos de excepciones tipificadas

---

**Documento preparado por:** Arquitecto de Soluciones RaiSE
**Fecha:** 2024-12-29
**Versión:** 1.0
**Estado:** Draft - Pendiente de revisión técnica
