# Plan de Implementación Detallado: HU-001.3 - Cierre de Sesión Seguro

**ID JIRA:** RAI-1.3
**Historia de Usuario:** Como un Administrador de RaiSE autenticado, quiero poder cerrar mi sesión de forma segura para proteger mi cuenta cuando me alejo de la consola.

---

## Fase 1: Preparación y Configuración

- [ ] Crear y cambiar a una nueva rama de feature: `feature/HU-001.3-logout-functionality`.
- [ ] Verificar que todas las dependencias necesarias (getx, dartz, etc.) estén actualizadas.
- [ ] Crear la estructura de archivos y directorios necesaria para los nuevos componentes si no existen.

## Fase 2: Desarrollo de Componentes (Backend/Capa de Datos)

- [ ] **AuthRemoteDataSource:**
  - [ ] Añadir el método `Future<void> signOut()` a la interfaz `AuthRemoteDataSource`.
  - [ ] En `AuthRemoteDataSourceImpl`, implementar `signOut` llamando a `Supabase.instance.client.auth.signOut()`. Añadir un `try-catch` para capturar explícitamente `AuthException` o `SocketException` de Supabase y relanzarlas para que la capa superior las maneje.
- [ ] **AuthRepository:**
  - [ ] Añadir el método `Future<Either<Failure, void>> signOut()` a la interfaz `AuthRepository`.
  - [ ] En `AuthRepositoryImpl`, implementar `signOut`. Al llamar al `DataSource`, envolver la llamada en un `try-catch`.
  - [ ] **En el `catch`**, registrar el error original para observabilidad (ej. `Logger.error(e)`) y luego devolver un `Left(Failure)` con un mensaje amigable para el usuario. (Ref: L2-05 Repositorios)
- [ ] **SignOutUseCase:**
  - [ ] Crear el archivo `signout_usecase.dart` en la capa de dominio.
  - [ ] Implementar la clase `SignOutUseCase` que llame al método `signOut` del `AuthRepository`. (Ref: L2-03 Casos de Uso)

## Fase 3: Desarrollo de Componentes (Frontend/Capa de Presentación)

- [ ] **AuthController:**
  - [ ] Inyectar `SignOutUseCase` en el `AuthController`.
  - [ ] Implementar el método `Future<void> signOut()`. Este método debe:
    - [ ] Establecer un estado de carga a `true`.
    - [ ] Llamar al `SignOutUseCase`.
    - [ ] Manejar el resultado: en caso de éxito, navegar al Login; en caso de error, mostrar un Snackbar.
    - [ ] Establecer el estado de carga a `false` al finalizar.
- [ ] **ProfileMenuWidget:**
  - [ ] Crear el archivo `profile_menu_widget.dart` bajo la carpeta de widgets del módulo de dashboard o en `/app/presentation/widgets/` si es global.
  - [ ] Implementar un widget que muestre información del usuario y un menú de opciones.
  - [ ] Añadir la opción "Cerrar Sesión" que, al ser presionada, llame a `Get.find<AuthController>().signOut()`. (Ref: L2-08 Componentes UI)
- [ ] **Integración en UI:**
  - [ ] Identificar el widget de layout principal (ej. `DashboardView` o `AppLayout`).
  - [ ] Añadir el `ProfileMenuWidget` a la `AppBar` de este layout, probablemente en la lista de `actions`.
- [ ] **Feedback de Carga:**
  - [ ] Crear o reutilizar un widget de overlay de carga (ej. `LoadingOverlayWidget`).
  - [ ] En el `AuthController`, al iniciar `signOut`, mostrar este overlay. Al finalizar (éxito o error), ocultarlo.

## Fase 4: Pruebas Unitarias

- [ ] **AuthRepositoryImpl:** Escribir pruebas para `signOut` que verifiquen que se llama al DataSource y que los errores se manejan correctamente. (Ref: L3-05)
- [ ] **SignOutUseCase:** Escribir pruebas que verifiquen que se llama al método del repositorio. (Ref: L3-05)
- [ ] **AuthController:** Escribir pruebas para `signOut` para verificar:
  - [ ] Se llama al `SignOutUseCase`.
  - [ ] El estado de carga se gestiona correctamente.
  - [ ] En caso de éxito, se llama al `NavigationService` para ir a `/login`.
  - [ ] En caso de error, se interactúa con `SnackbarUtils`. (Ref: L3-05)

## Fase 5: Pruebas de Widget

- [ ] **ProfileMenuWidget:** Escribir pruebas para verificar:
  - [ ] El widget se renderiza correctamente.
  - [ ] Al presionar el botón/menú, se invoca el método `signOut` de un `AuthController` mockeado. (Ref: L3-05)

## Fase 6: Pruebas de Aceptación (Integración)

- [ ] Verificar AC: Cierre de sesión exitoso.
  - [ ] **Prueba de Flujo Completo:** Simular login, navegar a una pantalla protegida, usar el `ProfileMenuWidget` para desloguearse y verificar que se redirige a la pantalla de Login. (Estrategia guiada por L3-05)
  - [ ] **Prueba de Seguridad de Ruta:** Después del logout, intentar navegar de nuevo a la ruta protegida y verificar que se permanece o se es redirigido de vuelta al Login.

## Fase 7: Documentación

- [ ] Añadir `docstrings` a todos los nuevos métodos y clases públicas (`SignOutUseCase`, `ProfileMenuWidget`, etc.).
- [ ] Actualizar el `README.md` del módulo de autenticación si es necesario.
- [ ] **Prueba de Seguridad de Ruta:** Tras un logout exitoso, el test debe verificar que:
  - [ ] Un intento de navegar a una ruta protegida (ej. `/dashboard`) redirige al usuario a `/login`.
  - [ ] Simular el botón "atrás" del sistema operativo no devuelve al usuario a la pantalla protegida.

## Fase 8: Refinamiento y Revisión Final

- [ ] Ejecutar `flutter format .` y `flutter analyze` para asegurar la calidad y estilo del código.
- [ ] Realizar una auto-revisión del Pull Request antes de solicitar la revisión de pares.
- [ ] Eliminar la rama de feature después de un merge exitoso.
