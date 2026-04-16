---
document_id: "TEC-RAC-FRONT-001"
title: "Diseño Técnico Frontend: Login de Administrador con Email y Contraseña"
project_name: "Raise Admin Console (Frontend)"
feature_us_ref: "[HU-001.1](../HU-001.1.md)"
version: "1.0"
date: "2024-12-25"
author: "Tech Lead Frontend"
related_docs:
  - "[01_ESTRUCTURA_Y_CAPAS.md](../../../.raise/docs/architecture/01_ESTRUCTURA_Y_CAPAS.md)"
  - "[02_GESTION_DE_ESTADO_Y_FLUJO_DE_DATOS.md](../../../.raise/docs/architecture/02_GESTION_DE_ESTADO_Y_FLUJO_DE_DATOS.md)"
  - "[design_system_v1.md](../../../.raise/docs/design/design_system_v1.md)"
  - "[hu001.md](./hu001.md)"
  - "[diseño-tecnico-HU-001.1.md](./diseño-tecnico-HU-001.1.md)"
status: "Draft"
---
# Diseño Técnico Frontend: Login de Administrador con Email y Contraseña

**Reglas de Cursor Relevantes:**

- `@rules/201-arquitectura-frontend-flutter.mdc`
- `@rules/205-gestion-estado-provider.mdc` (adaptado a GetX)
- `@rules/230-capa-servicios-http.mdc`
- `@rules/411-seguridad-cliente-flutter.mdc`
- `@rules/601-estrategia-pruebas-flutter.mdc`
- `@rules/220-convenciones-nomenclatura-dart.mdc`

**Sistema de Diseño:**

- `[design_system_v1.md](../../../.raise/docs/design/design_system_v1.md)` - Paleta de colores, tipografía y componentes

## 1. Visión General y Objetivo

Esta funcionalidad implementa la pantalla de autenticación principal de la Raise Admin Console, permitiendo a los administradores iniciar sesión con email y contraseña para acceder al dashboard administrativo. La solución se integra con Supabase Auth y establece la base para el control de acceso de toda la aplicación.

**Objetivo Técnico**: Crear una experiencia de login moderna, segura y responsive que redirija al usuario autenticado a un dashboard estilo "Talenzo" con métricas y información administrativa.

## 2. Solución Propuesta

La solución implementa una arquitectura Clean con GetX, creando:

- **LoginPage**: Pantalla principal de autenticación con formulario elegante
- **AuthController**: Gestor de estado reactivo para autenticación
- **AuthService**: Capa de servicios para comunicación con Supabase
- **User Model**: Modelo de datos para información del usuario
- **Dashboard de destino**: Pantalla moderna con métricas y widgets informativos

La navegación utiliza `Get.offNamed()` para reemplazar completamente la pantalla de login con el dashboard, evitando que el usuario pueda regresar al login una vez autenticado.

## 3. Arquitectura y Desglose de Componentes (Flutter)

### **Nuevas Pantallas (`/lib/presentation/pages/`):**

* **`auth/login_page.dart`**: Pantalla principal de autenticación. Stateless widget que extiende `GetView<AuthController>`. Contiene formulario con campos de email y contraseña, botón de login, indicadores de carga y manejo de errores.
* **`dashboard/dashboard_page.dart`**: Pantalla de destino post-autenticación. Stateless widget inspirado en el diseño de Talenzo mostrado en la imagen, con layout responsive que incluye métricas, calendario y widgets informativos.

### **Nuevos Widgets Reutilizables (`/lib/presentation/widgets/`):**

* **`common/custom_text_field.dart`**: Widget reutilizable para campos de entrada con validación siguiendo el design system.

  - **Estilo**: Fondo `--background-secondary` (#333333), bordes redondeados 12px
  - **Tipografía**: Body 1 (16px, Regular, Switzer)
  - **Colores**: Texto `--text-primary`, placeholder `--text-secondary`
  - **Parámetros**: `label`, `hintText`, `isPassword`, `validator`, `controller`, `keyboardType`
* **`common/custom_button.dart`**: Botón personalizado con estados de carga siguiendo especificaciones del design system.

  - **Primario**: Fondo `--accent-primary` (#d5ebff), texto `--text-accent` (#141414)
  - **Tipografía**: Botón (16px, SemiBold, Switzer, 0.5% letter-spacing)
  - **Bordes**: `border-radius` 12px, padding 16px vertical
  - **Parámetros**: `text`, `onPressed`, `isLoading`, `width`, `height`
* **`common/loading_overlay.dart`**: Overlay de carga con tema oscuro consistente.

  - **Fondo**: `--background-primary` con opacidad 0.8
  - **Indicador**: `CircularProgressIndicator` con color `--accent-primary`
* **`dashboard/metric_card.dart`**: Widget para mostrar métricas siguiendo el design system.

  - **Contenedor**: Fondo `--background-secondary`, `border-radius` 16px, padding 24px
  - **Tipografía**: H2 (24px, Bold) para valores, Body 2 (14px, Regular) para labels
  - **Parámetros**: `title`, `value`, `subtitle`, `color`, `icon`
* **`dashboard/calendar_widget.dart`**: Widget de calendario con estilo consistente.

  - **Tema**: Colores del design system, tipografía Body 2 para fechas
  - **Estados**: Día seleccionado con fondo `--accent-primary`

### **Nuevos Controladores (`/lib/presentation/controllers/`):**

* **`auth_controller.dart`**: Controlador principal de autenticación que extiende `GetxController`. Gestiona estado: `isLoading.obs`, `errorMessage.obs`, `currentUser.obs`. Métodos: `login()`, `logout()`. En el método `login`, además de autenticar, obtiene el perfil del usuario para mostrar un `Snackbar` de bienvenida personalizado.
* **`dashboard_controller.dart`**: Controlador para el dashboard que gestiona métricas y datos del usuario autenticado.

### **Nuevos Servicios (`/lib/data/services/`):**

* **`auth_service.dart`**: Servicio que encapsula la comunicación con Supabase Auth. Métodos: `signInWithPassword()`, `signOut()`, `getCurrentUser()`.
* **`user_service.dart`**: Servicio para obtener información extendida del perfil de usuario (`full_name`, `role`, etc.) desde la tabla `admin_users`, crucial para el mensaje de bienvenida.

### **Nuevos Modelos de Datos (`/lib/data/models/`):**

* **`user_model.dart`**: Modelo que representa al usuario autenticado. Propiedades: `id`, `email`, `fullName`, `role`, `isActive`, `lastLogin`, `createdAt`. Incluye métodos `fromJson()`, `toJson()`, `copyWith()`.
* **`auth_response_model.dart`**: Modelo para mapear la respuesta de autenticación de Supabase.

### **Componentes Modificados:**

* **`/lib/core/routes/app_routes.dart`**: Agregar rutas `/login` y `/dashboard`. Configurar guards de autenticación.
* **`/lib/main.dart`**: Configurar GetX, inicializar Supabase, establecer ruta inicial basada en estado de autenticación.

### **Flujo de Navegación:**

1. **Inicio de app**: Verificar estado de autenticación → `/login` o `/dashboard`
2. **Login exitoso**: `LoginPage` → `DashboardPage` (usando `Get.offNamed('/dashboard')`)
3. **Logout**: `DashboardPage` → `LoginPage` (usando `Get.offAllNamed('/login')`)
4. **Guards**: Middleware de autenticación para proteger rutas del dashboard

## 4. Interacción con Backend y Contratos de API

### **Supabase Auth API:**

* **Endpoint:** `POST supabase.auth.signInWithPassword()`

  * **Servicio Frontend:** `AuthService`
  * **Método del Servicio:** `signInWithPassword(String email, String password)`
  * **Descripción:** Autenticar usuario con credenciales de email y contraseña
  * **Modelo de Datos (Request):** Parámetros directos (email, password)
  * **Modelo de Datos (Response):** `AuthResponseModel`
* **Endpoint:** `GET supabase.from('admin_users').select()`

  * **Servicio Frontend:** `UserService`
  * **Método del Servicio:** `getCurrentUserProfile()`
  * **Descripción:** Obtener perfil extendido del usuario autenticado
  * **Modelo de Datos (Response):** `UserModel`
* **Endpoint:** `POST supabase.auth.signOut()`

  * **Servicio Frontend:** `AuthService`
  * **Método del Servicio:** `signOut()`
  * **Descripción:** Cerrar sesión del usuario actual

## 5. Gestión de Estado (GetX)

### **Controller:** `AuthController`

**Estado Gestionado:**

* **`RxBool isLoading`**: Controla la visualización del `CircularProgressIndicator` en el botón de login y overlay de carga.
* **`RxString errorMessage`**: Almacena mensajes de error para mostrar en la UI (SnackBar o widget de error).
* **`Rx<UserModel?> currentUser`**: Contiene la información del usuario autenticado o `null` si no hay sesión.
* **`RxBool obscurePassword`**: Controla la visibilidad de la contraseña en el campo de texto.

**Flujo de Actualización:**

1. UI llama a `controller.login(email, password)` desde el botón de login.
2. `AuthController.login()` actualiza `isLoading.value = true`.
3. El controlador llama a `AuthService.signInWithPassword()`.
4. Si es exitoso, llama a `UserService.getCurrentUserProfile()` para obtener los detalles del usuario.
5. Con los datos del usuario, actualiza `currentUser.value` y muestra un `Snackbar` de bienvenida (ej. "Bienvenido, Nombre Apellido").
6. Finalmente, navega con `Get.offNamed('/dashboard')` y establece `isLoading.value = false`.
7. Si hay error en cualquier paso: actualiza `errorMessage.value`, muestra feedback y establece `isLoading.value = false`.

### **Controller:** `DashboardController`

**Estado Gestionado:**

* **`RxList<MetricData> metrics`**: Lista de métricas para mostrar en cards del dashboard
* **`Rx<DateTime> selectedDate`**: Fecha seleccionada en el calendario
* **`RxBool isLoadingDashboard`**: Estado de carga para datos del dashboard

## 6. Persistencia y Modelo de Datos Local

### **Datos a Persistir:**

**Sensible (`flutter_secure_storage`):**

* JWT access token de Supabase
* JWT refresh token de Supabase
* Información de sesión encriptada

**No Sensible (`shared_preferences`):**

* Configuraciones de UI (tema, idioma)
* Email del último login (para autocompletado)
* Preferencias del dashboard

### **Implementación:**

```dart
class SecureStorageService {
  static const _accessTokenKey = 'access_token';
  static const _refreshTokenKey = 'refresh_token';
  
  Future<void> saveTokens(String accessToken, String refreshToken);
  Future<String?> getAccessToken();
  Future<void> clearTokens();
}
```

## 7. Consideraciones de Seguridad (Cliente)

### **Manejo de Datos Sensibles:**

* Contraseñas nunca se almacenan localmente
* Tokens JWT se guardan en `flutter_secure_storage`
* Campos de contraseña usan `obscureText: true`
* Auto-logout después de inactividad prolongada

### **Autenticación/Autorización:**

* Validación de sesión al iniciar la app
* Guards de navegación para rutas protegidas
* Refresh automático de tokens antes de expiración
* Limpieza de datos sensibles al hacer logout

### **Validaciones de Entrada:**

* Validación de formato de email
* Longitud mínima de contraseña
* Sanitización de inputs antes de envío

## 8. Estrategia de Manejo de Errores

### **Errores de Red/API:**

* **Sin conexión**: SnackBar con "Verifica tu conexión a internet"
* **Timeout**: SnackBar con "La solicitud tardó demasiado. Intenta nuevamente"
* **Credenciales inválidas**: Mensaje de error debajo del formulario
* **Servidor no disponible**: SnackBar con "Servicio temporalmente no disponible"

### **Errores de Validación de Formularios:**

* Validadores en `TextFormField` para mostrar errores inline
* Email: "Ingresa un email válido"
* Contraseña: "La contraseña debe tener al menos 6 caracteres"
* Campos vacíos: "Este campo es requerido"

### **Implementación:**

```dart
class ErrorHandler {
  static void showError(String message) {
    Get.snackbar(
      'Error',
      message,
      snackPosition: SnackPosition.BOTTOM,
      backgroundColor: Colors.red,
      colorText: Colors.white,
    );
  }
}
```

## 9. Estrategia de Pruebas

### **Pruebas Unitarias (`test/unit/`):**

* **`auth_controller_test.dart`**:

  - Probar `login()` con credenciales válidas e inválidas
  - Verificar actualización de estados (`isLoading`, `errorMessage`, `currentUser`)
  - Mockear `AuthService` para simular respuestas de API
  - Verificar navegación después de login exitoso
* **`auth_service_test.dart`**:

  - Probar `signInWithPassword()` con diferentes escenarios
  - Mockear cliente HTTP de Supabase
  - Verificar manejo de excepciones y mapeo de errores
* **`user_model_test.dart`**:

  - Probar serialización/deserialización JSON
  - Verificar método `copyWith()`
  - Validar propiedades del modelo

### **Pruebas de Widget (`test/widget/`):**

* **`login_page_test.dart`**:

  - Verificar renderizado del formulario
  - Probar interacciones (tap en botón, entrada de texto)
  - Verificar que se muestra indicador de carga cuando `isLoading = true`
  - Probar que se muestran mensajes de error cuando `errorMessage` no está vacío
  - Mockear `AuthController` para controlar estados
* **`custom_text_field_test.dart`**:

  - Probar validaciones
  - Verificar comportamiento de `obscureText`
  - Probar focus y cambios de estado
* **`dashboard_page_test.dart`**:

  - Verificar renderizado con datos de usuario
  - Probar widgets de métricas y calendario

### **Pruebas de Integración (`test/integration/`):**

* **`auth_flow_test.dart`**: Flujo completo de autenticación desde login hasta dashboard, usando una instancia de prueba de Supabase para validar la integración real.

### **Cobertura Objetivo:**

* Lógica de negocio: 95%
* Widgets: 80%
* Servicios: 90%

## 10. Alternativas Consideradas

### **GetX vs Riverpod vs Bloc:**

**Decisión**: GetX
**Razón de Rechazo de alternativas**: Riverpod tiene mayor curva de aprendizaje y Bloc requiere más boilerplate. GetX ofrece gestión integrada de estado, rutas y dependencias con menos código.

### **Supabase vs Firebase Auth:**

**Decisión**: Supabase
**Razón de Rechazo de Firebase**: Menor control sobre datos y políticas de seguridad. Supabase ofrece PostgreSQL con RLS nativo.

### **Navegación Tradicional vs GetX Navigation:**

**Decisión**: GetX Navigation
**Razón**: Integración perfecta con el controlador de estado, navegación más simple y manejo de rutas con menos boilerplate.

## 11. Preguntas Abiertas y Riesgos

### **Preguntas:**

* **¿Implementar "Remember Me"?** - Considerar checkbox para persistir sesión por más tiempo
* **¿Biometría?** - Evaluar Touch ID/Face ID para acceso rápido en futuras iteraciones
* **¿Timeout de sesión?** - Definir tiempo de inactividad antes de logout automático

### **Riesgos:**

* **Dependencia de Supabase**: Riesgo de caída del servicio - Mitigación: Implementar retry logic y cache offline básico
* **Cambios en API de Supabase**: Riesgo de breaking changes - Mitigación: Versioning y testing automatizado
* **Rendimiento en dispositivos antiguos**: Riesgo de lag en animaciones - Mitigación: Optimizar widgets y usar `const` constructors

## 12. Implementación UI/UX (Siguiendo Design System v1.0)

### **Especificaciones Visuales Detalladas:**

#### **LoginPage:**

```dart
// Colores del Design System
static const Color backgroundPrimary = Color(0xFF141414);
static const Color backgroundSecondary = Color(0xFF333333);
static const Color textPrimary = Color(0xFFFFFFFF);
static const Color textSecondary = Color(0xFFA9A9A9);
static const Color accentPrimary = Color(0xFFd5ebff);
static const Color textAccent = Color(0xFF141414);
```

**Estructura Visual:**

* **Fondo**: `--background-primary` (#141414) - Fondo sólido sin degradado
* **Contenedor del formulario**:
  - Fondo `--background-secondary` (#333333)
  - `border-radius`: 16px (siguiendo especificación de tarjetas)
  - `padding`: 24px (espaciado estándar de tarjetas)
  - Ancho máximo: 400px, centrado
* **Logo "Raise"**:
  - Tipografía H1 (32px, Bold, Switzer, -1% letter-spacing)
  - Color `--text-primary` (#FFFFFF)
* **Campos de entrada**:
  - Fondo `--background-secondary` con borde sutil
  - `border-radius`: 12px
  - Tipografía Body 1 (16px, Regular, Switzer)
  - Iconos de 24px en color `--text-secondary`
* **Botón de login**:
  - Fondo `--accent-primary` (#d5ebff)
  - Texto `--text-accent` (#141414)
  - Tipografía Botón (16px, SemiBold, Switzer, 0.5% letter-spacing)
  - `border-radius`: 12px, padding vertical 16px
* **Enlaces secundarios**:
  - Color `--text-secondary` (#A9A9A9)
  - Tipografía Body 2 (14px, Regular)

#### **DashboardPage (Siguiendo Design System):**

* **Layout principal**:
  - Fondo `--background-primary` (#141414)
  - Grid con espaciado base de 8px (sistema de grid del design system)
  - Padding de contenedores: 24px
* **Perfil de usuario**:
  - Tarjeta con fondo `--background-secondary`, `border-radius` 16px
  - Nombre: H1 (32px, Bold, Switzer)
  - Cargo: Body 2 (14px, Regular, `--text-secondary`)
* **Cards de métricas**:
  - Especificaciones exactas del `metric_card.dart`
  - Valores grandes: H2 (24px, Bold)
  - Labels: Body 2 (14px, Regular, `--text-secondary`)
* **Gráfico radial**:
  - Implementación siguiendo especificaciones del design system
  - Trazos activos: `--text-primary`, inactivos: `--border-primary`
* **Calendario**:
  - Tipografía Body 2 para fechas
  - Día seleccionado: fondo `--accent-primary`

### **Sistema de Espaciado (8px Grid):**

```dart
class AppSpacing {
  static const double xs = 4.0;    // 0.25rem - Espaciado mínimo
  static const double sm = 8.0;    // 0.5rem - Unidad base
  static const double md = 16.0;   // 1rem - Espaciado medio
  static const double lg = 24.0;   // 1.5rem - Padding de tarjetas/contenedores
  static const double xl = 32.0;   // 2rem - Espaciado grande
  static const double xxl = 48.0;  // 3rem - Espaciado extra grande
}
```

### **Tipografía Flutter (Switzer):**

```dart
class AppTextStyles {
  static const String fontFamily = 'Switzer';
  
  static const TextStyle display = TextStyle(
    fontFamily: fontFamily,
    fontSize: 48,
    fontWeight: FontWeight.bold,
    letterSpacing: -0.72, // -1.5%
  );
  
  static const TextStyle h1 = TextStyle(
    fontFamily: fontFamily,
    fontSize: 32,
    fontWeight: FontWeight.bold,
    letterSpacing: -0.32, // -1%
  );
  
  static const TextStyle h2 = TextStyle(
    fontFamily: fontFamily,
    fontSize: 24,
    fontWeight: FontWeight.bold,
    letterSpacing: -0.12, // -0.5%
  );
  
  static const TextStyle button = TextStyle(
    fontFamily: fontFamily,
    fontSize: 16,
    fontWeight: FontWeight.w600,
    letterSpacing: 0.08, // 0.5%
  );
}
```

### **Responsive Design (Breakpoints):**

```dart
class AppBreakpoints {
  static const double mobile = 768;
  static const double tablet = 1024;
  static const double desktop = 1440;
}
```

### **Animaciones y Transiciones:**

* **Duración estándar**: 300ms para transiciones UI
* **Curva**: `Curves.easeInOut` para suavidad
* **Login → Dashboard**: `Get.offNamed()` con transición fade
* **Estados de carga**: Animación del botón con `CircularProgressIndicator`
* **Micro-interacciones**: Hover effects en campos con cambio de opacidad

## 13. Cronograma de Implementación

### **Fase 1 (2 días)**: Estructura base

* Setup de proyecto y dependencias
* Modelos de datos y servicios base
* AuthController básico

### **Fase 2 (2 días)**: UI Core

* LoginPage con formulario funcional
* Widgets reutilizables
* Navegación básica

### **Fase 3 (1 día)**: Integración

* Conexión con Supabase
* Manejo de errores
* Persistencia de sesión

### **Fase 4 (1 día)**: Dashboard

* DashboardPage básico siguiendo design system
* Implementación de metric_card con especificaciones exactas
* Gráfico radial con animaciones
* Pulido visual según paleta de colores

### **Fase 5 (1 día)**: Testing y refinamiento

* Pruebas unitarias y de widget
* Validación de design system (colores, tipografía, espaciado)
* Optimizaciones de rendimiento
* Documentación de componentes

**Total: 7 días de desarrollo**

## 14. Implementación de Constantes del Design System

### **Archivo de Constantes (`/lib/core/theme/app_theme.dart`):**

```dart
import 'package:flutter/material.dart';

class AppColors {
  // Fondos
  static const Color backgroundPrimary = Color(0xFF141414);
  static const Color backgroundSecondary = Color(0xFF333333);
  
  // Texto
  static const Color textPrimary = Color(0xFFFFFFFF);
  static const Color textSecondary = Color(0xFFA9A9A9);
  static const Color textAccent = Color(0xFF141414);
  
  // Acentos
  static const Color accentPrimary = Color(0xFFd5ebff);
  
  // Bordes
  static const Color borderPrimary = Color(0xFF4F4F4F);
}

class AppTextStyles {
  static const String fontFamily = 'Switzer';
  
  static const TextStyle display = TextStyle(
    fontFamily: fontFamily,
    fontSize: 48,
    fontWeight: FontWeight.bold,
    letterSpacing: -0.72,
    color: AppColors.textPrimary,
  );
  
  static const TextStyle h1 = TextStyle(
    fontFamily: fontFamily,
    fontSize: 32,
    fontWeight: FontWeight.bold,
    letterSpacing: -0.32,
    color: AppColors.textPrimary,
  );
  
  static const TextStyle h2 = TextStyle(
    fontFamily: fontFamily,
    fontSize: 24,
    fontWeight: FontWeight.bold,
    letterSpacing: -0.12,
    color: AppColors.textPrimary,
  );
  
  static const TextStyle h3 = TextStyle(
    fontFamily: fontFamily,
    fontSize: 20,
    fontWeight: FontWeight.w600,
    letterSpacing: 0,
    color: AppColors.textPrimary,
  );
  
  static const TextStyle body1 = TextStyle(
    fontFamily: fontFamily,
    fontSize: 16,
    fontWeight: FontWeight.normal,
    letterSpacing: 0.04,
    color: AppColors.textPrimary,
  );
  
  static const TextStyle body2 = TextStyle(
    fontFamily: fontFamily,
    fontSize: 14,
    fontWeight: FontWeight.normal,
    letterSpacing: 0.035,
    color: AppColors.textSecondary,
  );
  
  static const TextStyle button = TextStyle(
    fontFamily: fontFamily,
    fontSize: 16,
    fontWeight: FontWeight.w600,
    letterSpacing: 0.08,
    color: AppColors.textAccent,
  );
  
  static const TextStyle caption = TextStyle(
    fontFamily: fontFamily,
    fontSize: 12,
    fontWeight: FontWeight.normal,
    letterSpacing: 0.06,
    color: AppColors.textSecondary,
  );
}

class AppSpacing {
  static const double xs = 4.0;
  static const double sm = 8.0;
  static const double md = 16.0;
  static const double lg = 24.0;
  static const double xl = 32.0;
  static const double xxl = 48.0;
}

class AppRadius {
  static const double small = 8.0;
  static const double medium = 12.0;
  static const double large = 16.0;
  static const double extraLarge = 24.0;
}
```

---

Este diseño técnico proporciona una hoja de ruta completa para implementar la funcionalidad de login con una experiencia de usuario moderna y una arquitectura sólida que servirá como base para el resto de la aplicación.
