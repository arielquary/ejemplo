---
document_id: "TEC-RAC-001"
title: "Diseño Técnico: Autenticación de Usuario con Email y Contraseña"
project_name: "Raise Admin Console"
feature_us_ref: "[HU-001.1](../HU-001.1.md)"
client: "Internal"
version: "1.0"
date: "2024-07-25"
author: "AI Solution Architect"
related_docs:
  - "[FID-001](../../features/FID-001.md)"
  - "[01_ESTRUCTURA_Y_CAPAS.md](../../../.raise/docs/architecture/01_ESTRUCTURA_Y_CAPAS.md)"
  - "[02_GESTION_DE_ESTADO_Y_FLUJO_DE_DATOS.md](../../../.raise/docs/architecture/02_GESTION_DE_ESTADO_Y_FLUJO_DE_DATOS.md)"
  - "[03_COMUNICACION_API_Y_SEGURIDAD_CLIENTE.md](../../../.raise/docs/architecture/03_COMUNICACION_API_Y_SEGURIDAD_CLIENTE.md)"
status: "Draft"
---
# Diseño Técnico: Autenticación de Usuario con Email y Contraseña

**Historia de Usuario Relacionada:** [HU-001.1](../HU-001.1.md)
**Documentos Relacionados:** `FID-001`, `01_ESTRUCTURA_Y_CAPAS.md`, `02_GESTION_DE_ESTADO_Y_FLUJO_DE_DATOS.md`

## 1. Visión General y Objetivo

El objetivo técnico es implementar un flujo de autenticación seguro que permita a los administradores iniciar sesión en la "Raise Admin Console" utilizando su correo electrónico y contraseña. Esta implementación servirá como la base para la gestión de sesiones y el acceso a las funcionalidades protegidas de la aplicación, utilizando Supabase como proveedor de Backend as a Service (BaaS).

## 2. Solución Propuesta

La solución se implementará en Flutter siguiendo los principios de **Clean Architecture** adaptados al proyecto y utilizando el framework **GetX** para la gestión de estado y la navegación. La comunicación con el backend se realizará a través del cliente oficial de Supabase para Dart/Flutter. El flujo de autenticación será manejado por un `AuthController` que orquestará la interacción entre la vista (`LoginPage`) y la lógica de negocio (`AuthRepository`).

## 3. Arquitectura y Desglose de Componentes

La arquitectura sigue una estructura en capas (Presentación, Dominio, Datos) para asegurar la separación de responsabilidades y la testabilidad, como se define en `01_ESTRUCTURA_Y_CAPAS.md`.

* **Componentes Nuevos (Capa de Presentación):**

  * `LoginPage (View)`: Una `GetView<AuthController>` que construye la UI del formulario de login. No contiene lógica de negocio, solo reacciona a los cambios de estado del controlador.
  * `AuthController (Controller)`: Un `GetxController` que gestiona el estado de la `LoginPage` (ej. `isLoading`, mensajes de error). Expone métodos para ser llamados desde la vista (ej. `login()`).
* **Componentes Nuevos (Capa de Dominio):**

  * `AuthRepository (Interface)`: Define el contrato para las operaciones de autenticación (ej. `Future<User> login(String email, String password)`).
  * `LoginUseCase (UseCase)`: Orquesta la lógica de negocio para el caso de uso de login, utilizando el `AuthRepository`.
* **Componentes Nuevos (Capa de Datos):**

  * `AuthRepositoryImpl (Implementation)`: Implementación del `AuthRepository`. Delega las llamadas a la fuente de datos remota.
  * `SupabaseAuthDataSource (DataSource)`: Encapsula la interacción directa con el cliente de Supabase (`Supabase.instance.client.auth`). Es la única parte del sistema que conoce los detalles de implementación de Supabase.
* **Servicios Externos:**

  * `Supabase Auth`: Servicio de autenticación gestionado que provee la funcionalidad de `signInWithPassword`.

### Diagrama de Componentes y Flujo

```mermaid
graph TD;
    subgraph "Capa de Presentación (UI)"
        LoginPage[LoginPage View] -- Llama a --> AuthController[AuthController];
        AuthController -- Observa estado --> LoginPage;
    end

    subgraph "Capa de Dominio (Lógica de Negocio)"
        AuthController -- Llama a --> LoginUseCase[LoginUseCase];
        LoginUseCase -- Depende de --> AuthRepository[AuthRepository Interface];
    end

    subgraph "Capa de Datos (Acceso a Datos)"
        AuthRepositoryImpl[AuthRepositoryImpl] -- Implementa --> AuthRepository;
        LoginUseCase --> AuthRepositoryImpl;
        AuthRepositoryImpl -- Llama a --> SupabaseAuthDataSource[SupabaseAuthDataSource];
        SupabaseAuthDataSource -- Usa --> SupabaseClient[Supabase Client];
    end
  
    SupabaseClient --> SupabaseService[Supabase Auth API];

    style LoginPage fill:#f9f,stroke:#333,stroke-width:2px
    style AuthController fill:#ccf,stroke:#333,stroke-width:2px
    style LoginUseCase fill:#bbf,stroke:#333,stroke-width:2px
    style AuthRepository fill:#bbf,stroke:#333,stroke-width:2px
    style AuthRepositoryImpl fill:#9cf,stroke:#333,stroke-width:2px
    style SupabaseAuthDataSource fill:#9cf,stroke:#333,stroke-width:2px

```

## 4. Flujo de Datos

1. El usuario introduce sus credenciales en la `LoginPage` y pulsa "Ingresar".
2. El evento `onPressed` del botón invoca el método `login(email, password)` en el `AuthController`.
3. El `AuthController` actualiza su estado a `isLoading = true` para mostrar un `CircularProgressIndicator` en la vista.
4. El `AuthController` invoca el `LoginUseCase`.
5. El `LoginUseCase` llama al método `login` del `AuthRepository`.
6. La implementación `AuthRepositoryImpl` delega la llamada al `SupabaseAuthDataSource`.
7. El `SupabaseAuthDataSource` ejecuta `supabase.auth.signInWithPassword(...)`.
8. La respuesta (éxito o error) se propaga hacia arriba a través de las capas.
9. El `AuthController` recibe el resultado:
   * **Éxito:** Guarda la sesión, establece `isLoading = false` y navega a la ruta `/home`.
   * **Error:** Captura la excepción, actualiza el estado con un mensaje de error, y establece `isLoading = false`.

## 5. Contrato(s) de API

No se crean nuevos endpoints de API en nuestro backend, se consume un servicio existente de Supabase.

* **Servicio:** `Supabase Auth`
* **Endpoint (Método del SDK):** `SupabaseClient.auth.signInWithPassword(email: '...', password: '...')`
  * **Descripción:** Autentica a un usuario existente utilizando su correo electrónico y contraseña.
  * **Cuerpo de la Solicitud (Parámetros):** `{ "email": "string", "password": "string" }`
  * **Cuerpo de la Respuesta (Éxito):** `AuthResponse` conteniendo el `Session` y `User`.
  * **Cuerpo de la Respuesta (Error):** Lanza una `AuthException`.

## 6. Cambios en el Modelo de Datos

El modelo de datos se define en la base de datos de Supabase. La tabla principal para esta historia es `admin_users`, que extiende la tabla `auth.users` de Supabase para almacenar metadatos específicos de la aplicación.

```sql
-- Tabla para perfiles de usuario, vinculada a auth.users
-- Esta tabla almacena información adicional que no está en la tabla de autenticación de Supabase.
CREATE TABLE admin_users (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    auth_user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE UNIQUE NOT NULL,
    email TEXT UNIQUE NOT NULL,
    full_name TEXT NOT NULL,
    role TEXT NOT NULL CHECK (role IN ('super_admin', 'admin', 'operator')),
    is_active BOOLEAN DEFAULT true,
    last_login TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Habilitar Row Level Security (RLS) para proteger los datos
ALTER TABLE admin_users ENABLE ROW LEVEL SECURITY;

-- Política RLS: Los usuarios solo pueden ver su propio perfil.
CREATE POLICY "Los usuarios pueden ver su propio perfil" 
  ON admin_users FOR SELECT 
  USING (auth.uid() = auth_user_id);

-- Política RLS: Los usuarios pueden actualizar su propio perfil.
CREATE POLICY "Los usuarios pueden actualizar su propio perfil"
  ON admin_users FOR UPDATE
  USING (auth.uid() = auth_user_id);
```

## 7. Algoritmos / Lógica Clave

* **Gestión de Estado Reactivo:** El `AuthController` utilizará `Obx` o `GetBuilder` de GetX para vincular el estado de la UI (`isLoading`, `errorMessage`) a variables observables (`.obs`).
* **Gestión de Sesión:** Tras un login exitoso, el objeto `Session` de Supabase se persistirá de forma segura utilizando el mecanismo por defecto del cliente de Supabase (`shared_preferences`). La sesión se cargará al inicio de la app para determinar si el usuario ya está autenticado.

## 8. Consideraciones de Seguridad

* **Transmisión de Datos:** El cliente de Supabase utiliza HTTPS por defecto, asegurando que las credenciales viajen cifradas.
* **Almacenamiento de Contraseñas:** Las contraseñas son hasheadas y salteadas de forma segura por Supabase. Nuestra aplicación nunca las almacena.
* **Almacenamiento de Tokens:** El token de sesión (JWT) es gestionado automáticamente por el cliente de Supabase, que lo almacena de forma segura en el dispositivo y lo refresca cuando es necesario.
* **Autorización:** El acceso a los datos está controlado por las políticas de RLS en la base de datos de Supabase, asegurando que un usuario solo pueda acceder a los recursos permitidos.

## 9. Estrategia de Manejo de Errores

* **Errores de Credenciales Inválidas (`InvalidGrantException`):** Se capturarán en el `AuthController` y se mostrará un mensaje genérico como "Email o contraseña incorrectos" en la `LoginPage`.
* **Errores de Red (`SocketException`):** Se mostrará un mensaje indicando un problema de conexión. Este flujo se detalla en `HU-001.2`.
* **Errores Inesperados del Servidor:** Se mostrará un mensaje de error genérico.

## 10. Alternativas Consideradas

* **Firebase Authentication:** Se consideró como alternativa a Supabase. Se eligió Supabase por su integración nativa con una base de datos Postgres y su sistema de RLS, que se alinea mejor con los requisitos del proyecto.
* **Backend Propio (Custom):** Desarrollar un servicio de autenticación propio fue descartado por el aumento de complejidad, tiempo y costes de mantenimiento, contrario a la filosofía de utilizar soluciones BaaS para acelerar el desarrollo.

## 11. Preguntas Abiertas y Riesgos

* **Riesgo:** Dependencia del servicio de Supabase. Una caída del servicio impactaría directamente en la capacidad de login. (Mitigación: Monitoreo y sistema de alertas).

## 13. Consideraciones para Estimación

* **Factores de Complejidad Clave:**
  * Configuración inicial del cliente de Supabase en el proyecto Flutter.
  * Implementación de las 3 capas (Presentación, Dominio, Datos) para la autenticación.
  * Creación de la UI reactiva con GetX.
* **Dependencias Críticas:**
  * El proyecto de Supabase debe estar creado y configurado con el proveedor de autenticación de Email/Password.
  * El script de la tabla `admin_users` debe ser ejecutado en la base de datos de Supabase.

## 14. Estrategia de Pruebas

* **Pruebas Unitarias:**
  * `AuthController`: Mockear `LoginUseCase` para verificar que los cambios de estado (`isLoading`, `errorMessage`) y las llamadas de navegación ocurren correctamente.
  * `LoginUseCase`: Mockear `AuthRepository` para verificar que la lógica de negocio se ejecuta como se espera.
  * `AuthRepositoryImpl`: Mockear `SupabaseAuthDataSource` para verificar que delega la llamada correctamente.
* **Pruebas de Widget:**
  * `LoginPage`: Verificar que el formulario se renderiza correctamente, que las validaciones se muestran y que los eventos de los botones se conectan al `AuthController`.
* **Pruebas de Integración:**
  * Probar el flujo completo desde la `LoginPage` hasta una instancia de prueba de Supabase para validar la autenticación de extremo a extremo.
