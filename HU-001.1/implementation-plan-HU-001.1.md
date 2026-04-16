# Plan de Implementación Detallado - HU-001.1

**ID JIRA:** RAI-1.1
**Historia de Usuario:** Login de Administrador con Email y Contraseña
**Fecha de Creación:** 2024-12-25
**Estimación Total:** 46 horas (6 puntos de historia)
**Última Actualización:** 2024-12-25 (Ampliado con consideraciones backend, móviles y Flutter avanzado)

## Análisis de Brechas

✅ **Verificación Completada:** Este es un proyecto Flutter desde cero. No existe código fuente previo (`lib/` no existe). Todas las entidades y componentes del diseño técnico son completamente nuevos:

- `UserModel`, `AuthResponseModel`: Nuevos modelos de datos
- `AuthController`, `DashboardController`: Nuevos controladores GetX
- `AuthService`, `UserService`: Nuevos servicios
- `LoginPage`, `DashboardPage`: Nuevas pantallas
- Widgets personalizados: Todos nuevos

**Implicación:** El plan se ejecutará completamente según el diseño técnico sin modificaciones por código existente.

---

## 1. Preparación y Configuración

### Configuración del Proyecto

- [ ] Crear estructura de directorios Flutter con Clean Architecture móvil-optimizada
  - [ ] `lib/core/` (configuración central, rutas, temas, constants)
  - [ ] `lib/presentation/` (páginas, widgets, controladores)
  - [ ] `lib/data/` (servicios, modelos, datasources)
  - [ ] `lib/domain/` (entidades, repositorios, casos de uso)
  - [ ] `lib/shared/` (widgets reutilizables, utilidades móviles)
- [ ] Configurar `pubspec.yaml` con dependencias móviles específicas:
  - [ ] `get: ^4.6.5` (GetX para estado y navegación)
  - [ ] `supabase_flutter: ^2.0.0` (autenticación y base de datos)
  - [ ] `flutter_secure_storage: ^9.0.0` (almacenamiento seguro)
  - [ ] `shared_preferences: ^2.2.2` (preferencias locales)
  - [ ] `connectivity_plus: ^5.0.0` (detección de conectividad)
  - [ ] `cached_network_image: ^3.3.0` (cache de imágenes optimizado)
  - [ ] `flutter_screenutil: ^5.9.0` (responsive design móvil)
  - [ ] `device_info_plus: ^9.1.0` (información del dispositivo)
- [ ] Configurar variables de entorno para Supabase
- [ ] Crear rama de desarrollo: `git checkout -b feature/RAI-1.1-login-auth`

### Configuración Móvil Específica

- [ ] Configurar responsive design con ScreenUtil (Ref: L2-18 Responsive Móvil)
  - [ ] Definir breakpoints para phone, tablet, desktop
  - [ ] Configurar escalado automático de fuentes y espacios
  - [ ] Implementar detección de orientación de pantalla
- [ ] Configurar gestión de conectividad (Ref: L2-19 Conectividad Móvil)
  - [ ] Implementar detector de estado de red
  - [ ] Configurar estrategias offline-first
  - [ ] Implementar queue de sincronización para cuando vuelva conexión
- [ ] Configurar optimizaciones de performance móvil (Ref: L2-20 Performance Móvil)
  - [ ] Habilitar tree shaking y minificación
  - [ ] Configurar lazy loading de recursos
  - [ ] Implementar gestión eficiente de memoria

### Configuración de Supabase

- [ ] Configurar proyecto Supabase con autenticación por email/contraseña
- [ ] Crear tabla `admin_users` con políticas RLS según especificación
- [ ] Configurar variables de entorno (`SUPABASE_URL`, `SUPABASE_ANON_KEY`)
- [ ] Verificar conexión desde Flutter

### Configuración Backend y Base de Datos

- [ ] Configurar políticas RLS avanzadas para `admin_users` (Ref: L2-14 Seguridad Backend)
  - [ ] Política de lectura: usuarios solo ven su propio perfil
  - [ ] Política de actualización: usuarios solo actualizan su perfil
  - [ ] Política de inserción: solo super_admin puede crear usuarios
- [ ] Implementar funciones de base de datos para auditoría (Ref: L2-15 Funciones BD)
  - [ ] Función `update_last_login()` para actualizar timestamp de acceso
  - [ ] Trigger automático en tabla `admin_users` para auditoría
  - [ ] Función `check_user_active()` para validar estado de usuario
- [ ] Configurar índices de base de datos para optimización
  - [ ] Índice en `admin_users.email` para consultas rápidas
  - [ ] Índice en `admin_users.auth_user_id` para joins eficientes
- [ ] Configurar variables de entorno para diferentes ambientes
  - [ ] `SUPABASE_URL_DEV`, `SUPABASE_URL_STAGING`, `SUPABASE_URL_PROD`
  - [ ] `SUPABASE_SERVICE_ROLE_KEY` para operaciones administrativas

---

## 2. Diseño Detallado

### Análisis de Componentes UI

- [ ] Revisar mockups y design system para definir especificaciones exactas
- [ ] Documentar breakpoints responsive para diferentes tamaños de pantalla
- [ ] Definir animaciones y transiciones entre pantallas
- [ ] Establecer accesibilidad y soporte para lectores de pantalla

### Análisis de UX/UI Móvil Específico

- [ ] Definir patrones de interacción móvil (Ref: L2-21 UX Móvil)
  - [ ] Gestos de navegación (swipe, tap, long press)
  - [ ] Áreas de touch óptimas (mínimo 44px)
  - [ ] Feedback háptico para interacciones críticas
- [ ] Configurar adaptabilidad multiplataforma (Ref: L2-22 Platform Adaptive)
  - [ ] Comportamiento específico para iOS vs Android
  - [ ] Adaptación de Material Design 3 y Cupertino
  - [ ] Configuración de navegación nativa por plataforma
- [ ] Definir estrategias de carga y estados (Ref: L2-23 Estados Móvil)
  - [ ] Shimmer loading para mejor percepción de velocidad
  - [ ] Estados de error amigables con retry automático
  - [ ] Placeholder content para carga progresiva

---

## 3. Desarrollo de Componentes

### 3.1 Configuración Central

- [ ] Implementar `lib/core/config/environment.dart` para configuración de Supabase (Ref: L2-09 Configuración)
- [ ] Crear `lib/core/theme/app_theme.dart` con tema oscuro según design system (Ref: L2-10 Temas y Estilos)
- [ ] Implementar `lib/core/routes/app_routes.dart` con rutas y guards de autenticación (Ref: L2-11 Navegación)
- [ ] Configurar `lib/main.dart` con inicialización de GetX y Supabase (Ref: L2-12 Inicialización)

### 3.1.2 Configuración Flutter Avanzada

- [ ] Implementar `lib/core/config/flutter_config.dart` (Ref: L2-29 Flutter Config)
  - [ ] Configuración de performance flags específicos de Flutter
  - [ ] Configuración de memory management y garbage collection
  - [ ] Optimización de rendering pipeline
- [ ] Crear `lib/core/utils/flutter_utils.dart` (Ref: L2-30 Flutter Utils)
  - [ ] Utilidades para widget tree optimization
  - [ ] Helpers para const constructors automáticos
  - [ ] Utilities para debugging and profiling
- [ ] Implementar `lib/core/constants/flutter_constants.dart` (Ref: L2-31 Flutter Constants)
  - [ ] Constantes específicas de Flutter (durations, curves, sizes)
  - [ ] Keys globales para navegación y forms
  - [ ] Configuración de animation curves personalizadas

### 3.1.1 Configuración Móvil Avanzada

- [ ] Implementar `lib/core/config/mobile_config.dart` (Ref: L2-18 Responsive Móvil)
  - [ ] Configuración de ScreenUtil para responsive design
  - [ ] Detección automática de tipo de dispositivo (phone/tablet)
  - [ ] Configuración de orientación y safe areas
- [ ] Crear `lib/core/services/connectivity_service.dart` (Ref: L2-19 Conectividad Móvil)
  - [ ] Monitoreo en tiempo real de conectividad
  - [ ] Gestión de cola de sincronización offline
  - [ ] Estrategias de retry automático con backoff exponencial
- [ ] Implementar `lib/core/services/device_service.dart` (Ref: L2-24 Device Info)
  - [ ] Información de dispositivo para analytics
  - [ ] Detección de capacidades del dispositivo
  - [ ] Configuración de performance basada en hardware

### 3.2 Modelos de Datos

- [ ] Implementar `lib/data/models/user_model.dart` (Ref: L2-04 Modelos de Datos)
  - [ ] Propiedades: `id`, `email`, `fullName`, `role`, `isActive`, `lastLogin`, `createdAt`
  - [ ] Métodos: `fromJson()`, `toJson()`, `copyWith()`
  - [ ] Validaciones de datos
- [ ] Implementar `lib/data/models/auth_response_model.dart` (Ref: L2-04 Modelos de Datos)
  - [ ] Mapeo de respuesta de Supabase Auth
  - [ ] Manejo de errores de autenticación

### 3.3 Servicios de Datos

- [ ] Implementar `lib/data/services/auth_service.dart` (Ref: L2-06 Servicios)
  - [ ] Método `signInWithPassword(String email, String password)`
  - [ ] Método `signOut()`
  - [ ] Método `getCurrentUser()`
  - [ ] Método `getSession()`
  - [ ] Método `refreshSession()` para renovar tokens automáticamente
  - [ ] Manejo de excepciones de Supabase con códigos específicos
  - [ ] Implementar retry logic para fallos de red
- [ ] Implementar `lib/data/services/user_service.dart` (Ref: L2-06 Servicios)
  - [ ] Método `getCurrentUserProfile()`
  - [ ] Método `updateLastLogin()` llamando función de BD
  - [ ] Consulta a tabla `admin_users` con manejo de errores
  - [ ] Validación de estado de usuario activo
- [ ] Implementar `lib/data/services/secure_storage_service.dart` (Ref: L2-06 Servicios)
  - [ ] Métodos para tokens JWT: `saveTokens()`, `getAccessToken()`, `clearTokens()`
  - [ ] Método `getRefreshToken()` para renovación automática
  - [ ] Encriptación adicional de datos sensibles en almacenamiento local
- [ ] Implementar `lib/data/services/logging_service.dart` (Ref: L2-16 Logging)
  - [ ] Logging de eventos de autenticación (login, logout, errores)
  - [ ] Integración con Supabase Analytics para métricas
  - [ ] Configuración de niveles de log por ambiente

### 3.4 Controladores de Estado

- [ ] Implementar `lib/presentation/controllers/auth_controller.dart` (Ref: L2-07 Controladores)
  - [ ] Estados observables: `isLoading.obs`, `errorMessage.obs`, `currentUser.obs`, `obscurePassword.obs`
  - [ ] Método `login(String email, String password)` que orquesta la llamada a `AuthService` y `UserService`.
  - [ ] Lógica para mostrar `Snackbar` de bienvenida con el nombre del usuario (`currentUser.value.fullName`).
  - [ ] Método `logout()`
  - [ ] Método `checkAuthStatus()`
  - [ ] Validaciones de formulario
  - [ ] Navegación con GetX
- [ ] Implementar `lib/presentation/controllers/dashboard_controller.dart` (Ref: L2-07 Controladores)
  - [ ] Estados: `metrics.obs`, `selectedDate.obs`, `isLoadingDashboard.obs`
  - [ ] Método `loadDashboardData()`
  - [ ] Método `refreshMetrics()`

### 3.4.1 Gestión de Estado Flutter Avanzada

- [ ] Implementar `lib/core/state/app_state_manager.dart` (Ref: L2-32 State Management)
  - [ ] Gestión de estado global de la aplicación
  - [ ] Implementación de state persistence automático
  - [ ] Manejo de estados complejos con workers and ever
- [ ] Crear `lib/core/mixins/controller_mixin.dart` (Ref: L2-33 Controller Mixins)
  - [ ] Mixin para logging automático de cambios de estado
  - [ ] Mixin para manejo de errores estandarizado
  - [ ] Mixin para performance monitoring de controllers
- [ ] Implementar `lib/core/middlewares/auth_middleware.dart` (Ref: L2-34 GetX Middlewares)
  - [ ] Middleware para validación de autenticación en rutas
  - [ ] Redirección automática basada en estado de auth
  - [ ] Logging de navegación para analytics

### 3.5 Widgets Reutilizables

- [ ] Implementar `lib/presentation/widgets/common/custom_text_field.dart` (Ref: L2-08 Widgets)
  - [ ] Parámetros: `label`, `hintText`, `isPassword`, `validator`, `controller`
  - [ ] Aplicar estilos del design system
  - [ ] Soporte para validación
  - [ ] Optimización para teclados móviles (inputAction, keyboardType)
  - [ ] Soporte para autofill y password managers
- [ ] Implementar `lib/presentation/widgets/common/custom_button.dart` (Ref: L2-08 Widgets)
  - [ ] Estados: normal, cargando, deshabilitado
  - [ ] Parámetros: `text`, `onPressed`, `isLoading`, `width`, `height`
  - [ ] Aplicar estilos del design system
  - [ ] Feedback háptico en interacciones
  - [ ] Área de touch optimizada (mínimo 44px)
- [ ] Implementar `lib/presentation/widgets/common/loading_overlay.dart` (Ref: L2-08 Widgets)
  - [ ] Overlay con fondo semitransparente
  - [ ] Indicador de carga centrado
  - [ ] Shimmer loading para mejor UX
- [ ] Implementar `lib/presentation/widgets/dashboard/metric_card.dart` (Ref: L2-08 Widgets)
  - [ ] Parámetros: `title`, `value`, `subtitle`, `color`, `icon`
  - [ ] Diseño responsive con ScreenUtil
  - [ ] Animaciones de entrada y hover
- [ ] Implementar `lib/presentation/widgets/dashboard/calendar_widget.dart` (Ref: L2-08 Widgets)
  - [ ] Calendario con tema del design system
  - [ ] Selección de fecha reactiva
  - [ ] Gestos de navegación (swipe entre meses)

### 3.5.2 Widgets Flutter Avanzados

- [ ] Implementar `lib/presentation/widgets/common/animated_text_field.dart` (Ref: L2-35 Animated Widgets)
  - [ ] TextField con animaciones de focus/blur suaves
  - [ ] Animación de label flotante personalizada
  - [ ] Transiciones de color y tamaño con Custom Curves
- [ ] Crear `lib/presentation/widgets/common/hero_button.dart` (Ref: L2-36 Hero Animations)
  - [ ] Botón con Hero animation para transiciones entre pantallas
  - [ ] Implementación de shared element transitions
  - [ ] Optimización para performance en animaciones
- [ ] Implementar `lib/presentation/widgets/dashboard/animated_metric_card.dart` (Ref: L2-37 Custom Animations)
  - [ ] Tarjeta con animaciones de entrada escalonadas
  - [ ] Counter animation para números con Tween
  - [ ] Micro-interacciones con AnimationController
- [ ] Crear `lib/presentation/widgets/common/glassmorphism_container.dart` (Ref: L2-38 Custom Painters)
  - [ ] Contenedor con efecto glassmorphism usando CustomPainter
  - [ ] Backdrop filter optimizado para performance
  - [ ] Implementación de gradientes personalizados

### 3.5.1 Widgets Móviles Específicos

- [ ] Implementar `lib/shared/widgets/mobile/adaptive_widget.dart` (Ref: L2-22 Platform Adaptive)
  - [ ] Widget que se adapta automáticamente a iOS/Android
  - [ ] Parámetros: `iosChild`, `androidChild`, `fallback`
  - [ ] Detección automática de plataforma
- [ ] Implementar `lib/shared/widgets/mobile/connectivity_banner.dart` (Ref: L2-19 Conectividad Móvil)
  - [ ] Banner que aparece cuando no hay conexión
  - [ ] Animación de entrada/salida suave
  - [ ] Botón de retry manual
- [ ] Implementar `lib/shared/widgets/mobile/safe_area_wrapper.dart` (Ref: L2-25 Safe Areas)
  - [ ] Wrapper que maneja automáticamente safe areas
  - [ ] Soporte para notches y barras de estado
  - [ ] Configuración personalizable por pantalla

### 3.6 Páginas Principales

- [ ] Implementar `lib/presentation/pages/auth/login_page.dart` (Ref: L2-08 Páginas)
  - [ ] Formulario con validación
  - [ ] Integración con `AuthController`
  - [ ] Manejo de estados de carga y error
  - [ ] Diseño responsive con ScreenUtil
  - [ ] Aplicar especificaciones del design system
  - [ ] Optimización para diferentes tamaños de pantalla
  - [ ] Teclado que se ajusta automáticamente
  - [ ] Scroll automático cuando aparece teclado
- [ ] Implementar `lib/presentation/pages/dashboard/dashboard_page.dart` (Ref: L2-08 Páginas)
  - [ ] Layout inspirado en diseño de Talenzo
  - [ ] Integración con `DashboardController`
  - [ ] Widgets de métricas y calendario
  - [ ] Navegación y logout
  - [ ] Diseño responsive con breakpoints móviles
  - [ ] Lazy loading de widgets pesados
  - [ ] Gestión eficiente de memoria en listas

### 3.6.1 Páginas de Estado Móvil

- [ ] Implementar `lib/presentation/pages/common/offline_page.dart` (Ref: L2-19 Conectividad Móvil)
  - [ ] Página que se muestra cuando no hay conexión
  - [ ] Botón de retry con feedback visual
  - [ ] Información sobre datos en cache disponibles
- [ ] Implementar `lib/presentation/pages/common/error_page.dart` (Ref: L2-23 Estados Móvil)
  - [ ] Página de error genérica con ilustraciones
  - [ ] Botones de retry y navegación alternativa
  - [ ] Logging automático de errores para debugging

### 3.7 Bindings y Dependencias

- [ ] Implementar `lib/presentation/bindings/auth_binding.dart` (Ref: L2-13 Bindings)
  - [ ] Inyección de dependencias para `AuthController`
  - [ ] Configuración de servicios relacionados
- [ ] Implementar `lib/presentation/bindings/dashboard_binding.dart` (Ref: L2-13 Bindings)
  - [ ] Inyección de dependencias para `DashboardController`

---

## 4. Pruebas Unitarias

### 4.1 Pruebas de Modelos

- [ ] Escribir pruebas unitarias para `UserModel` (Ref: L3-05 Testing Estratégico)
  - [ ] Escenarios: serialización/deserialización JSON
  - [ ] Validación de campos requeridos
  - [ ] Método `copyWith()` funciona correctamente
- [ ] Escribir pruebas unitarias para `AuthResponseModel` (Ref: L3-05 Testing Estratégico)
  - [ ] Mapeo correcto de respuesta de Supabase
  - [ ] Manejo de respuestas de error

### 4.1.1 Pruebas Flutter Específicas

- [ ] Escribir golden tests para widgets (Ref: L3-14 Golden Tests)
  - [ ] Golden tests para `CustomTextField` en diferentes estados
  - [ ] Golden tests para `CustomButton` con variaciones
  - [ ] Golden tests para `MetricCard` con datos de prueba
  - [ ] Verificación de consistencia visual entre builds
- [ ] Escribir pruebas de performance de widgets (Ref: L3-15 Widget Performance)
  - [ ] Medir tiempo de build de widgets complejos
  - [ ] Verificar que widgets usen const constructors correctamente
  - [ ] Probar eficiencia de rebuilds con GetX
- [ ] Escribir pruebas de animaciones (Ref: L3-16 Animation Tests)
  - [ ] Probar duración y curves de animaciones personalizadas
  - [ ] Verificar que animaciones se completen correctamente
  - [ ] Probar performance de animaciones en dispositivos lentos

### 4.2 Pruebas de Servicios

- [ ] Escribir pruebas unitarias para `AuthService` (Ref: L3-05 Testing Estratégico)
  - [ ] Mock de Supabase client
  - [ ] Escenarios: login exitoso, credenciales inválidas, error de red
  - [ ] Verificar llamadas correctas a Supabase
  - [ ] Probar renovación automática de tokens
  - [ ] Verificar retry logic en fallos de conexión
- [ ] Escribir pruebas unitarias para `UserService` (Ref: L3-05 Testing Estratégico)
  - [ ] Mock de consultas a `admin_users`
  - [ ] Escenarios: usuario encontrado, usuario no encontrado
  - [ ] Probar actualización de `last_login` timestamp
  - [ ] Verificar validación de usuario activo
- [ ] Escribir pruebas unitarias para `LoggingService` (Ref: L3-05 Testing Estratégico)
  - [ ] Verificar logging de eventos de autenticación
  - [ ] Probar diferentes niveles de log por ambiente
  - [ ] Mock de Supabase Analytics

### 4.3 Pruebas de Integración Backend

- [ ] Escribir pruebas de integración con Supabase (Ref: L3-07 Testing Integración)
  - [ ] Probar flujo completo de autenticación con BD real
  - [ ] Verificar funcionamiento de políticas RLS
  - [ ] Probar triggers y funciones de base de datos
  - [ ] Validar índices y performance de consultas
- [ ] Escribir pruebas de seguridad (Ref: L3-08 Testing Seguridad)
  - [ ] Probar intentos de acceso no autorizados
  - [ ] Verificar encriptación de datos sensibles
  - [ ] Probar rate limiting y protección contra ataques
  - [ ] Validar expiración y renovación de tokens

### 4.4 Pruebas de Controladores

- [ ] Escribir pruebas unitarias para `AuthController` (Ref: L3-05 Testing Estratégico)
  - [ ] Mock de `AuthService` y `UserService`
  - [ ] Escenarios: login exitoso, credenciales inválidas, error de red
  - [ ] Verificar cambios de estado: `isLoading`, `errorMessage`, `currentUser`
  - [ ] Verificar navegación con GetX
- [ ] Escribir pruebas unitarias para `DashboardController` (Ref: L3-05 Testing Estratégico)
  - [ ] Escenarios: carga de datos exitosa, manejo de errores
  - [ ] Verificar actualización de métricas

### 4.5 Pruebas Móviles Específicas

- [ ] Escribir pruebas de widgets responsivos (Ref: L3-10 Testing Móvil)
  - [ ] Probar renderizado en diferentes tamaños de pantalla
  - [ ] Verificar escalado automático con ScreenUtil
  - [ ] Probar orientación portrait y landscape
- [ ] Escribir pruebas de conectividad (Ref: L3-11 Testing Conectividad)
  - [ ] Simular pérdida y recuperación de conexión
  - [ ] Probar cola de sincronización offline
  - [ ] Verificar comportamiento de retry automático
- [ ] Escribir pruebas de performance móvil (Ref: L3-12 Testing Performance Móvil)
  - [ ] Medir tiempo de renderizado de widgets
  - [ ] Probar uso de memoria en listas largas
  - [ ] Verificar lazy loading y garbage collection

---

## 5. Integración de Componentes

### 5.1 Integración de Autenticación

- [ ] Integrar `AuthController` con `AuthService` y `UserService`
- [ ] Verificar flujo completo: login → obtener perfil → actualizar last_login → navegar a dashboard
- [ ] Probar persistencia de sesión con `SecureStorageService`
- [ ] Verificar auto-logout por inactividad
- [ ] Integrar `LoggingService` para auditoría de eventos
- [ ] Probar renovación automática de tokens en background

### 5.2 Integración de UI y Estado

- [ ] Integrar `LoginPage` con `AuthController`
- [ ] Verificar actualización reactiva de UI con `Obx()`
- [ ] Probar validación de formularios
- [ ] Verificar indicadores de carga y mensajes de error

### 5.3 Integración de Navegación

- [ ] Probar guards de autenticación en rutas
- [ ] Verificar navegación: login exitoso → dashboard
- [ ] Probar logout: dashboard → login
- [ ] Verificar ruta inicial basada en estado de autenticación

---

## 6. Pruebas de Aceptación

### 6.1 Criterio de Aceptación Principal

- [ ] **Verificar AC: Autenticación exitosa con credenciales válidas** (Estrategia guiada por L3-05 Testing Estratégico)
  - [ ] **Dado** que el Administrador está en la pantalla de "Login"
  - [ ] **Cuando** ingresa un email y contraseña válidos asociados a un usuario "admin"
  - [ ] **Y** presiona el botón "Ingresar"
  - [ ] **Entonces** es redirigido a la pantalla del "Dashboard Principal" (`/dashboard`)
  - [ ] **Y** se establece una sesión de usuario válida

### 6.2 Pruebas de Flujo Completo

- [ ] Probar flujo completo con Supabase de prueba
- [ ] Verificar persistencia de sesión entre reinicios de app
- [ ] Probar comportamiento en diferentes tamaños de pantalla
- [ ] Verificar accesibilidad con lectores de pantalla

### 6.3 Pruebas de Carga y Performance Backend

- [ ] Ejecutar pruebas de carga en endpoints de autenticación (Ref: L3-09 Testing Performance)
  - [ ] Probar múltiples logins concurrentes
  - [ ] Verificar performance de consultas a `admin_users`
  - [ ] Medir tiempo de respuesta de funciones de BD
- [ ] Probar límites de rate limiting
- [ ] Verificar performance de renovación de tokens
- [ ] Monitorear uso de recursos en Supabase

### 6.4 Pruebas en Dispositivos Físicos

- [ ] Ejecutar pruebas en dispositivos reales (Ref: L3-13 Testing Dispositivos)
  - [ ] Probar en gama baja (Android 6.0+, 2GB RAM)
  - [ ] Probar en gama media (Android 9.0+, 4GB RAM)
  - [ ] Probar en gama alta (Android 12+, 8GB+ RAM)
  - [ ] Probar en iOS (iPhone 8+, iOS 14+)
- [ ] Probar conectividad real (Ref: L3-11 Testing Conectividad)
  - [ ] Probar con WiFi lento (2G simulation)
  - [ ] Probar con datos móviles limitados
  - [ ] Probar transiciones entre WiFi y datos móviles
- [ ] Probar performance en condiciones reales (Ref: L3-12 Testing Performance Móvil)
  - [ ] Medir consumo de batería durante uso normal
  - [ ] Probar con poca memoria disponible
  - [ ] Verificar comportamiento con múltiples apps abiertas

---

## 7. Documentación

### 7.1 Documentación de Código

- [ ] Añadir docstrings a todos los métodos públicos (Ref: L3-06 Documentación)
- [ ] Documentar parámetros y valores de retorno
- [ ] Añadir ejemplos de uso en comentarios

### 7.2 Documentación de Arquitectura

- [ ] Actualizar diagramas de arquitectura con componentes implementados
- [ ] Documentar patrones de estado y navegación utilizados
- [ ] Crear guía de integración con Supabase
- [ ] Documentar políticas RLS y funciones de base de datos (Ref: L3-06 Documentación)
- [ ] Crear diagramas de flujo de datos backend
- [ ] Documentar configuración de seguridad y tokens

### 7.3 Documentación de Testing

- [ ] Documentar estrategia de testing implementada
- [ ] Crear guía para ejecutar pruebas
- [ ] Documentar mocks y configuración de testing

---

## 8. Refinamiento y Revisión Final

### 8.1 Optimización y Limpieza

- [ ] Revisar y optimizar imports no utilizados
- [ ] Aplicar formato consistente con `dart format`
- [ ] Ejecutar análisis estático con `dart analyze`
- [ ] Optimizar rendimiento de widgets con `const` constructors

### 8.1.1 Optimización Flutter Específica

- [ ] Optimizar widget tree con Flutter Inspector (Ref: L2-39 Flutter Optimization)
  - [ ] Identificar widgets innecesarios en el tree
  - [ ] Optimizar uso de keys para evitar rebuilds
  - [ ] Verificar que no haya memory leaks en controllers
- [ ] Implementar lazy loading avanzado (Ref: L2-40 Lazy Loading)
  - [ ] Lazy loading de imágenes con fade-in animations
  - [ ] Lazy initialization de controllers pesados
  - [ ] Implementar pagination eficiente para listas
- [ ] Configurar tree shaking y code splitting (Ref: L2-41 Code Splitting)
  - [ ] Optimizar imports para reducir bundle size
  - [ ] Implementar deferred loading para pantallas secundarias
  - [ ] Configurar obfuscation para release builds

### 8.2 Revisión de Calidad

- [ ] Revisar adherencia al design system
- [ ] Verificar responsive design en diferentes dispositivos
- [ ] Probar flujo de usuario end-to-end
- [ ] Revisar manejo de errores y casos edge

### 8.3 Validación Final

- [ ] Ejecutar todas las pruebas: `flutter test`
- [ ] Verificar cobertura de pruebas > 80%
- [ ] Probar en dispositivos físicos (iOS/Android)
- [ ] Validar performance con Flutter Inspector

### 8.3.1 Validación Flutter Avanzada

- [ ] Ejecutar Flutter performance profiling (Ref: L2-42 Performance Profiling)
  - [ ] Analizar frame rendering times
  - [ ] Identificar jank y dropped frames
  - [ ] Verificar memory usage patterns
- [ ] Validar accesibilidad Flutter (Ref: L2-43 Accessibility)
  - [ ] Probar con TalkBack/VoiceOver
  - [ ] Verificar contrast ratios automáticamente
  - [ ] Validar navigation con keyboard
- [ ] Ejecutar integration tests end-to-end (Ref: L3-17 Integration Tests)
  - [ ] Probar flujo completo de login a dashboard
  - [ ] Verificar persistencia de estado entre restarts
  - [ ] Probar comportamiento con diferentes orientaciones

### 8.4 Preparación para Producción

- [ ] Configurar diferentes entornos (dev, staging, prod)
- [ ] Verificar configuración de release builds
- [ ] Documentar proceso de deployment
- [ ] Crear checklist de QA para testing manual

### 8.5 Configuración de Monitoreo y Alertas

- [ ] Configurar monitoreo de métricas de autenticación (Ref: L2-17 Monitoreo)
  - [ ] Alertas por fallos de login excesivos
  - [ ] Monitoreo de performance de consultas BD
  - [ ] Tracking de renovación de tokens
- [ ] Configurar logs centralizados para auditoría
- [ ] Implementar dashboards de métricas de seguridad
- [ ] Configurar alertas de eventos críticos (intentos de acceso no autorizados)

### 8.6 Preparación para Stores Móviles

- [ ] Configurar builds para App Store y Play Store (Ref: L2-26 Deployment Móvil)
  - [ ] Configurar certificados iOS y keystore Android
  - [ ] Preparar iconos adaptativos y splash screens
  - [ ] Configurar App Store Connect y Google Play Console
- [ ] Implementar crash reporting y analytics (Ref: L2-27 Analytics Móvil)
  - [ ] Integrar Firebase Crashlytics
  - [ ] Configurar eventos de analytics personalizados
  - [ ] Implementar feedback de usuarios in-app
- [ ] Configurar actualizaciones y versionado (Ref: L2-28 Updates Móvil)
  - [ ] Implementar check de versiones automático
  - [ ] Configurar actualizaciones incrementales
  - [ ] Preparar rollback strategy para problemas críticos

---

## Estimación Detallada por Fase

| Fase                             | Estimación   | Descripción                                                                 |
| -------------------------------- | ------------- | ---------------------------------------------------------------------------- |
| **1. Preparación**        | 5h            | Configuración inicial, dependencias, estructura, BD, móvil, Flutter config |
| **2. Diseño**             | 2h            | Análisis de componentes, especificaciones y UX móvil                       |
| **3. Desarrollo**          | 22h           | Implementación frontend, backend, móvil, widgets avanzados, animaciones    |
| **4. Pruebas Unitarias**   | 7h            | Testing modelos, servicios, controladores, backend, móvil, golden tests     |
| **5. Integración**        | 2h            | Integración de componentes y flujos completos                               |
| **6. Pruebas Aceptación** | 3h            | Validación criterios, carga, dispositivos físicos, accesibilidad           |
| **7. Documentación**      | 1.5h          | Docstrings, documentación técnica, backend y móvil                        |
| **8. Refinamiento**        | 3.5h          | Optimización Flutter, profiling, monitoreo, stores, validación             |
| **TOTAL**                  | **46h** | **≈ 6 puntos de historia**                                            |

---

## Referencias a Katas

Este plan hace referencia a las siguientes Katas RaiSE para implementación específica:

**Frontend (L2):**

- **L2-04**: Modelos de Datos
- **L2-06**: Servicios
- **L2-07**: Controladores
- **L2-08**: Widgets y Páginas
- **L2-09**: Configuración
- **L2-10**: Temas y Estilos
- **L2-11**: Navegación
- **L2-12**: Inicialización
- **L2-13**: Bindings

**Flutter Avanzado (L2):**

- **L2-29**: Flutter Config
- **L2-30**: Flutter Utils
- **L2-31**: Flutter Constants
- **L2-32**: State Management
- **L2-33**: Controller Mixins
- **L2-34**: GetX Middlewares
- **L2-35**: Animated Widgets
- **L2-36**: Hero Animations
- **L2-37**: Custom Animations
- **L2-38**: Custom Painters
- **L2-39**: Flutter Optimization
- **L2-40**: Lazy Loading
- **L2-41**: Code Splitting
- **L2-42**: Performance Profiling
- **L2-43**: Accessibility

**Backend (L2):**

- **L2-14**: Seguridad Backend
- **L2-15**: Funciones de Base de Datos
- **L2-16**: Logging y Auditoría
- **L2-17**: Monitoreo y Alertas

**Móvil (L2):**

- **L2-18**: Responsive Móvil
- **L2-19**: Conectividad Móvil
- **L2-20**: Performance Móvil
- **L2-21**: UX Móvil
- **L2-22**: Platform Adaptive
- **L2-23**: Estados Móvil
- **L2-24**: Device Info
- **L2-25**: Safe Areas
- **L2-26**: Deployment Móvil
- **L2-27**: Analytics Móvil
- **L2-28**: Updates Móvil

**Testing (L3):**

- **L3-05**: Testing Estratégico
- **L3-06**: Documentación
- **L3-07**: Testing de Integración
- **L3-08**: Testing de Seguridad
- **L3-09**: Testing de Performance
- **L3-10**: Testing Móvil
- **L3-11**: Testing Conectividad
- **L3-12**: Testing Performance Móvil
- **L3-13**: Testing Dispositivos

**Testing Flutter (L3):**

- **L3-14**: Golden Tests
- **L3-15**: Widget Performance
- **L3-16**: Animation Tests
- **L3-17**: Integration Tests

---

## Notas Importantes

1. **Dependencias Bloqueantes**: Configuración completa de Supabase (BD, RLS, funciones) debe completarse antes del desarrollo
2. **Orden de Implementación**: Seguir secuencia: Backend (BD, funciones, políticas) → Configuración Móvil → Modelos → Servicios → Controladores → UI
3. **Testing Continuo**: Ejecutar pruebas después de cada componente implementado, incluyendo pruebas de integración backend y dispositivos físicos
4. **Validación Temprana**: Probar integración con Supabase en etapas tempranas, especialmente políticas RLS
5. **Design System**: Consultar constantemente el documento de design system para consistencia visual
6. **Seguridad**: Validar todas las políticas RLS y funciones de BD antes de proceder con desarrollo frontend
7. **Monitoreo**: Configurar logging y monitoreo desde el inicio para facilitar debugging
8. **Performance**: Ejecutar pruebas de carga en backend antes de considerar la implementación completa
9. **Responsive Mobile-First**: Diseñar y desarrollar primero para móvil, luego adaptar para tablet/desktop
10. **Testing en Dispositivos Reales**: Probar en dispositivos físicos de diferentes gamas desde etapas tempranas
11. **Conectividad**: Implementar estrategias offline-first y manejo de conectividad intermitente
12. **Performance Móvil**: Optimizar para memoria limitada, CPU variable y consumo de batería
13. **Flutter Avanzado**: Implementar widgets animados, custom painters y optimizaciones específicas de Flutter
14. **Golden Tests**: Validar consistencia visual con golden tests para prevenir regresiones UI
15. **Performance Profiling**: Usar Flutter Inspector y profiling tools para optimizar rendering
16. **Accesibilidad**: Implementar soporte completo para lectores de pantalla y navegación por teclado
17. **Widget Tree Optimization**: Optimizar árbol de widgets para minimizar rebuilds innecesarios
18. **Custom Animations**: Implementar animaciones personalizadas con AnimationController y Tween
19. **Code Splitting**: Configurar lazy loading y tree shaking para optimizar bundle size

---

**Estado:** ✅ **Plan Aprobado y Listo para Implementación**
**Próximo Paso:** Ejecutar usando **Kata L1-03: Implementación de HU desde Plan**
