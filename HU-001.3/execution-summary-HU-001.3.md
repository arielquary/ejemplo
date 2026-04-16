# Ejecución de HU-001.3: Cierre de Sesión Seguro (Registro de Trabajo)

**Protocolo:** L0-03: Meta-Kata del Protocolo de Ejecución y Colaboración
**Kata Objetivo:** Plan de Implementación HU-001.3 - Cierre de Sesión Seguro

---

## Fase 1: Planificación y Aprobación

A continuación se presenta el plan de trabajo detallado para la implementación de la HU-001.3.

**Checklist de Tareas Atómicas:**

### 1. Preparación del Entorno

- [ ] **Tarea 1.1:** Crear y cambiar a una nueva rama de feature: `feature/HU-001.3-logout-functionality`.

### 2. Desarrollo de la Capa de Datos (Data Layer)

- [ ] **Tarea 2.1:** Modificar la interfaz `AuthRemoteDataSource` (`/app/data/datasources/remote/auth_remote_data_source.dart`) para añadir el método `Future<void> signOut()`.
- [ ] **Tarea 2.2:** Implementar el método `signOut()` en `AuthRemoteDataSourceImpl`, llamando a Supabase y manejando excepciones específicas (`AuthException`, `SocketException`).
- [ ] **Tarea 2.3:** Modificar la interfaz `AuthRepository` (`/app/domain/repositories/auth_repository.dart`) para añadir `Future<Either<Failure, void>> signOut()`.
- [ ] **Tarea 2.4:** Implementar `signOut()` en `AuthRepositoryImpl` (`/app/data/repositories/auth_repository_impl.dart`), manejando los errores del DataSource y devolviendo un `Left(Failure)` apropiado.

### 3. Desarrollo de la Capa de Dominio (Domain Layer)

- [ ] **Tarea 3.1:** Crear el archivo y la clase para `SignOutUseCase`.

### 4. Desarrollo de la Capa de Presentación (Presentation Layer)

- [ ] **Tarea 4.1:** Inyectar `SignOutUseCase` en `AuthBinding` (`/app/presentation/modules/auth/bindings/auth_binding.dart`).
- [ ] **Tarea 4.2:** Implementar el método `signOut()` en `AuthController` (`/app/presentation/modules/auth/controllers/auth_controller.dart`), gestionando el estado de carga (`isLoading`) y la navegación post-cierre de sesión.
- [ ] **Tarea 4.3:** Crear el `ProfileMenuWidget` (en `/app/presentation/modules/dashboard/widgets/profile_menu_widget.dart`) basado en `vista.png`. Utilizará un `PopupMenuButton` que, al ser presionado, invocará `AuthController.signOut()`.
- [ ] **Tarea 4.4:** Integrar el `ProfileMenuWidget` en la `AppBar` de `DashboardView` (`/app/presentation/modules/dashboard/views/dashboard_view.dart`).

### 5. Pruebas

- [ ] **Tarea 5.1:** Escribir pruebas unitarias para `SignOutUseCase`.
- [ ] **Tarea 5.2:** Escribir pruebas unitarias para `AuthController`, verificando la llamada al `UseCase`, la gestión del estado de carga y la navegación en éxito/error.
- [ ] **Tarea 5.3:** Escribir pruebas de widget para `ProfileMenuWidget`, asegurando que se invoca el método `signOut` del `AuthController` mockeado al hacer tap.

### 6. Cierre

- [ ] **Tarea 6.1:** Ejecutar formateo y análisis estático (`flutter format .`, `flutter analyze`).
- [ ] **Tarea 6.2:** Notificar la finalización para la revisión del Pull Request.

---

**Aprobación del Plan:**

*El Orquestador Humano debe dar su aprobación explícita para comenzar la fase de ejecución.*

**[APROBADO]**

---

## Fase 2: Ejecución (Autonomía Supervisada)

- **Tarea 1.1:** Crear y cambiar a una nueva rama de feature: `feature/HU-001.3-logout-functionality`.

  - **Estado:** [COMPLETADA]
  - **Resultado:** Se creó y cambió a la rama `feature/HU-001.3-logout-functionality` exitosamente.
- **Tarea 2.1:** Modificar la interfaz `AuthRemoteDataSource`.

  - **Estado:** [COMPLETADA]
  - **Resultado:** El método `logout()` ya existía en la interfaz. No se requirieron cambios.
- **Tarea 2.2:** Implementar el método `signOut()` en `AuthRemoteDataSourceImpl` con manejo de errores.

  - **Estado:** [COMPLETADA]
  - **Resultado:** El método `logout()` ya estaba implementado y contenía el `try-catch` requerido para el manejo de excepciones de Supabase. No se requirieron cambios.
- **Tarea 2.3:** Modificar la interfaz `AuthRepository`.

  - **Estado:** [COMPLETADA]
  - **Resultado:** El método `logout()` ya existía en la interfaz. No se requirieron cambios.
- **Tarea 2.4:** Implementar `signOut()` en `AuthRepositoryImpl`.

  - **Estado:** [COMPLETADA]
  - **Resultado:** El método `logout()` ya estaba implementado y manejaba los errores del DataSource. No se requirieron cambios.
- **Tarea 3.1:** Crear el archivo y la clase para `SignOutUseCase`.

  - **Estado:** [COMPLETADA]
  - **Resultado:** Se creó el archivo `logout_usecase.dart` con la clase `LogoutUseCase` para mantener consistencia.
- **Tarea 4.1:** Inyectar `SignOutUseCase` en `AuthBinding` (`/app/presentation/modules/auth/bindings/auth_binding.dart`).
- **Tarea 4.2:** Implementar el método `signOut()` en `AuthController` (`/app/presentation/modules/auth/controllers/auth_controller.dart`), gestionando el estado de carga (`isLoading`) y la navegación post-cierre de sesión.
- **Tarea 4.3:** Crear el `ProfileMenuWidget` (en `/app/presentation/modules/dashboard/widgets/profile_menu_widget.dart`) basado en `vista.png`. Utilizará un `PopupMenuButton` que, al ser presionado, invocará `AuthController.signOut()`.
- **Tarea 4.4:** Integrar el `ProfileMenuWidget` en la `AppBar` de `DashboardView` (`/app/presentation/modules/dashboard/views/dashboard_view.dart`).
- **Tarea 4.1 a 4.4:**

  - **Estado:** [COMPLETADAS]
  - **Resultado:** Se modificó `AuthBinding` y `AuthController` para manejar el `LogoutUseCase`. Se creó y se integró el `ProfileMenuWidget` en la `DashboardView` para invocar la funcionalidad de cierre de sesión.

### 5. Pruebas

- **Tarea 5.1:** Escribir pruebas unitarias para `SignOutUseCase`.
- **Tarea 5.2:** Escribir pruebas unitarias para `AuthController`, verificando la llamada al `UseCase`, la gestión del estado de carga y la navegación en éxito/error.
- **Tarea 5.3:** Escribir pruebas de widget para `ProfileMenuWidget`, asegurando que se invoca el método `signOut` del `AuthController` mockeado al hacer tap.
- **Tarea 5.1 a 5.3:**
  - **Estado:** [COMPLETADAS]
  - **Resultado:** Se crearon y corrigieron las pruebas unitarias y de widget para toda la nueva funcionalidad (`LogoutUseCase`, `AuthController`, `ProfileMenuWidget`), asegurando que todas las pruebas del proyecto pasan.

### 6. Cierre

- **Tarea 6.1:** Ejecutar formateo y análisis estático (`flutter format .`, `flutter analyze`).
- **Tarea 6.2:** Notificar la finalización para la revisión del Pull Request.
- **Tarea 6.1 y 6.2:**
  - **Estado:** [COMPLETADAS]
  - **Resultado:** Se formateó todo el código y se corrigieron las advertencias del analizador. La implementación se da por finalizada y lista para revisión.

---

**FIN DE LA EJECUCIÓN**
