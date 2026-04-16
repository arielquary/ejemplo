---
document_id: "TEC-RAC-FRONT-003"
title: "Diseño Técnico Frontend: Cierre de Sesión Seguro del Administrador"
project_name: "Raise Admin Console (Frontend)"
feature_us_ref: "HU-001.3"
version: "1.0"
date: "2024-07-06"
author: "Agente IA (Tech Lead Frontend)"
related_docs:
  - "diseño-tecnico-HU-001.3.md"
status: "Final"
---
# Diseño Técnico Frontend: Cierre de Sesión Seguro del Administrador

**Reglas de Cursor Relevantes:**

- La arquitectura de este documento se adhiere a los principios definidos en los documentos de `@/architecture`.

## 1. Visión General y Objetivo

El objetivo técnico es implementar una funcionalidad de cierre de sesión segura en la `AppBar` principal de la aplicación. La funcionalidad debe ser accesible desde cualquier pantalla una vez que el usuario esté autenticado. El proceso debe invalidar la sesión del usuario tanto en el servidor (Supabase) como en el cliente, y redirigir al usuario de forma segura a la pantalla de Login.

## 2. Solución Propuesta

Se desarrollará un widget reutilizable, `ProfileMenuWidget`, que se integrará en la `AppBar` principal. Este widget, al ser presionado, mostrará un menú emergente con la opción "Cerrar Sesión". La selección de esta opción activará el método `signOut()` en el `AuthController` existente. Este método orquestará la llamada al backend a través de las capas de Clean Architecture (UseCase, Repository, DataSource) y, en caso de éxito, gestionará la limpieza del estado local y la redirección a la pantalla de Login.

## 3. Arquitectura y Desglose de Componentes (Flutter)

* **Nuevas Pantallas (`/lib/app/presentation/modules/`):**

  * No se crearán nuevas pantallas. La funcionalidad se integra en el layout existente.
* **Nuevos Widgets Reutilizables (`/lib/app/presentation/widgets/`):**

  * `profile_menu_widget.dart`: Un widget que mostrará el avatar y nombre del usuario (o de la organización). Al hacer clic, desplegará un `PopupMenuButton` con las opciones de la cuenta, incluyendo "Cerrar Sesión". Este widget será el responsable de invocar a `AuthController.signOut()`.
* **Nuevos Casos de Uso (`/lib/app/domain/usecases/`):**

  * `signout_usecase.dart`: Encapsulará la lógica de negocio para el cierre de sesión, llamando al método correspondiente en `AuthRepository`.
* **Componentes Modificados:**

  * `auth_controller.dart`: Se añadirá el método `Future<void> signOut()`. Este método gestionará el estado de carga (`isLoading`) y orquestará la llamada al `SignOutUseCase`, manejando el éxito (redirección) o el fracaso (feedback al usuario).
  * `auth_repository.dart` / `auth_repository_impl.dart`: Se añadirá la firma y la implementación del método `Future<Either<Failure, void>> signOut()`.
  * `auth_remote_data_source.dart`: Se añadirá la firma y la implementación del método `Future<void> signOut()`, que llamará directamente a `Supabase.instance.client.auth.signOut()`.
  * `dashboard_view.dart` (o el widget de layout principal): Se modificará su `AppBar` para integrar el nuevo `ProfileMenuWidget` en la sección de acciones (`actions`).
* **Flujo de Navegación:**

  * Tras un cierre de sesión exitoso, la aplicación navegará desde cualquier pantalla a la ruta `/login`. Se utilizará `Get.offAllNamed(AppRoutes.LOGIN)` para limpiar la pila de navegación y evitar que el usuario pueda regresar a una pantalla protegida con el botón "atrás" del dispositivo.

## 4. Interacción con Backend y Contratos de API

* **Endpoint:** `supabase.auth.signOut()`
  * **Servicio Frontend:** `AuthRemoteDataSource`
  * **Método del Servicio:** `signOut()`
  * **Descripción:** Invalida el token de sesión actual en el servidor de Supabase. La librería cliente de Supabase maneja internamente la llamada al endpoint `POST /auth/v1/logout` con el token de sesión correcto.
  * **Modelo de Datos (Request):** N/A (manejado por el SDK de Supabase).
  * **Modelo de Datos (Response):** `void` en caso de éxito, o una `AuthException` en caso de error.

## 5. Gestión de Estado (GetX)

* **Controlador:** `AuthController`
  * **Estado Gestionado:**
    * `isLoading` (`RxBool`): Se reutilizará la variable existente para mostrar un indicador de carga durante el proceso de cierre de sesión.
    * `user` (`Rx<User?>`): La propiedad que contiene los datos del usuario se establecerá en `null` tras un cierre de sesión exitoso.
  * **Flujo de Actualización:**
    1. El `ProfileMenuWidget` llama a `Get.find<AuthController>().signOut()`.
    2. El método `signOut` en el `AuthController` establece `isLoading.value = true`.
    3. Se invoca al `SignOutUseCase`.
    4. Tras la respuesta del `UseCase`:
       * **Éxito:** Se llama a `Get.offAllNamed(AppRoutes.LOGIN)`, `isLoading.value = false`, `user.value = null`.
       * **Error:** Se muestra un `Snackbar` de error, `isLoading.value = false`.
    5. La UI reacciona a los cambios en `isLoading` (ej. mostrando un overlay de carga) y `user` (la redirección es manejada por el controlador).

## 6. Persistencia y Modelo de Datos Local

* **Datos a Eliminar:** El SDK de Supabase para Flutter se encarga automáticamente de eliminar la sesión del almacenamiento seguro (`flutter_secure_storage` o similar) cuando `signOut()` es llamado y tiene éxito. No se necesita lógica de persistencia manual.

## 7. Consideraciones de Seguridad (Cliente)

* La principal medida de seguridad es la invalidación del JWT en el servidor, lo que hace que el token sea inútil para futuras peticiones.
* Es crucial que `Get.offAllNamed` se utilice para la redirección para prevenir que el usuario navegue hacia atrás en la pila de rutas a una pantalla que requiere autenticación.

## 8. Estrategia de Manejo de Errores

* Si la llamada a `signOut()` falla (por ejemplo, por falta de conexión a internet), el `AuthRemoteDataSource` capturará la `Exception` y se propagará como un `Left(Failure)` a través del repositorio y el caso de uso.
* El `AuthController` recibirá este `Failure` y usará la utilidad `SnackbarUtils` existente para mostrar un mensaje de error claro al usuario (ej. "Error de red, no se pudo cerrar la sesión"). El usuario permanecerá logueado en el cliente para mantener la consistencia con el estado del servidor.

## 9. Estrategia de Pruebas

* **Pruebas Unitarias:**
  * `auth_controller_test.dart`: Verificar que `signOut()` llama al `SignOutUseCase` y que en caso de éxito invoca al `NavigationService` para redirigir, y en caso de error muestra el `Snackbar`.
  * `signout_usecase_test.dart`: Verificar que el caso de uso llama al método `signOut` del repositorio.
  * `auth_repository_impl_test.dart`: Verificar que el repositorio llama al método `signOut` de la fuente de datos.
* **Pruebas de Widget:**
  * `profile_menu_widget_test.dart`: Verificar que el widget se renderiza correctamente. Mockear `AuthController` y verificar que al pulsar "Cerrar Sesión" se llama al método `signOut()` del mock.
* **Pruebas de Integración:**
  * Crear una prueba que simule un flujo completo:
    1. Iniciar la app en la pantalla de Login.
    2. Simular un login exitoso.
    3. Verificar que se navega al Dashboard.
    4. Encontrar el `ProfileMenuWidget` y pulsar "Cerrar Sesión".
    5. Verificar que se navega de vuelta a la pantalla de Login.

## 10. Alternativas Consideradas

* **Logout solo en el cliente:** Se descartó por ser una práctica insegura. El token de sesión permanecería válido en el servidor hasta su expiración, creando una vulnerabilidad de seguridad.

## 11. Preguntas Abiertas y Riesgos

* **Pregunta:** ¿Hay algún otro estado o dato en caché en otros controladores (además de `AuthController`) que dependa del usuario y necesite ser purgado al cerrar sesión?
  * **Acción:** Se deberá realizar una revisión de los `GetxController` existentes para asegurar una limpieza de estado completa.
* **Riesgo:** Mínimo. La funcionalidad depende de un endpoint estándar de Supabase, que es altamente confiable.
