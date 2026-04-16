---
document_id: "TEC-RAC-003" 
title: "Diseño Técnico: Cierre de Sesión Seguro del Administrador"
project_name: "Raise Admin Console"
feature_us_ref: "HU-001.3"
client: "N/A"
version: "1.0"
date: "2024-07-06"
author: "Agente IA (Arquitecto de Soluciones)"
related_docs:
  - "HU-001.3"
status: "Final"
---
# Diseño Técnico: Cierre de Sesión Seguro del Administrador

**Funcionalidad/Historia de Usuario Relacionada:** [HU-001.3](HU-001.3.md)
**Documentos Relacionados:** [`00_ARQUITECTURA_FLUTTER_GENERAL.md`](../../../../.raise/docs/architecture/00_ARQUITECTURA_FLUTTER_GENERAL.md), [`01_ESTRUCTURA_Y_CAPAS.md`](../../../../.raise/docs/architecture/01_ESTRUCTURA_Y_CAPAS.md), [`02_GESTION_DE_ESTADO_Y_FLUJO_DE_DATOS.md`](../../../../.raise/docs/architecture/02_GESTION_DE_ESTADO_Y_FLUJO_DE_DATOS.md), [`03_COMUNICACION_API_Y_SEGURIDAD_CLIENTE.md`](../../../../.raise/docs/architecture/03_COMUNICACION_API_Y_SEGURIDAD_CLIENTE.md)

## 1. Visión General y Objetivo

El objetivo técnico de esta historia es implementar una funcionalidad de cierre de sesión robusta y segura. Esto implica no solo destruir la sesión local en el cliente Flutter, sino también invalidar el token de sesión del lado del servidor (Supabase), garantizando que el token ya no pueda ser utilizado para peticiones autenticadas y redirigiendo al usuario a la pantalla de login.

## 2. Solución Propuesta

Se creará un `ProfileMenuWidget` reutilizable que se integrará en la `AppBar` principal de la aplicación. Este widget contendrá la opción "Cerrar Sesión". Al ser presionada, esta opción invocará un nuevo método `signOut()` en el `AuthController` existente. Dicho método orquestará el flujo de cierre de sesión a través de las capas de la arquitectura (UseCase, Repositorio, DataSource) para finalmente llamar al endpoint `supabase.auth.signOut()`. Tras una respuesta exitosa, el `AuthController` utilizará el `NavigationService` para redirigir al usuario a la pantalla de Login.

## 3. Arquitectura y Desglose de Componentes

La solución se adhiere a la arquitectura por capas y principios de Clean Architecture definidos en la documentación del proyecto.

### Diagrama de Flujo de Cierre de Sesión (Sequence Diagram)

```mermaid
sequenceDiagram
    participant User as Usuario
    participant ProfileMenu as ProfileMenuWidget (UI)
    participant AuthCtrl as AuthController (GetX)
    participant SignOutUC as SignOutUseCase
    participant AuthRepo as AuthRepository
    participant AuthDS as AuthRemoteDataSource
    participant Supabase

    User->>ProfileMenu: 1. Clic en "Cerrar Sesión"
    ProfileMenu->>AuthCtrl: 2. Llama a signOut()
    AuthCtrl->>SignOutUC: 3. Ejecuta el caso de uso
    SignOutUC->>AuthRepo: 4. Llama a signOut()
    AuthRepo->>AuthDS: 5. Llama a signOut()
    AuthDS->>Supabase: 6. POST /auth/v1/logout
    Supabase-->>AuthDS: 7. Respuesta de éxito (204 No Content)
    AuthDS-->>AuthRepo: 8. Retorna `Right(unit)`
    AuthRepo-->>SignOutUC: 9. Retorna `Right(unit)`
    SignOutUC-->>AuthCtrl: 10. Retorna `Right(unit)`
    AuthCtrl->>AuthCtrl: 11. Redirige a /login
```

* **Componentes Nuevos:**
  * `ProfileMenuWidget`: Un widget de UI que mostrará las opciones del usuario, incluyendo "Cerrar Sesión". Será diseñado para ser reutilizable.
  * `SignOutUseCase`: Un caso de uso que encapsula la lógica de negocio de cerrar la sesión, siguiendo el patrón de Clean Architecture.
* **Componentes Modificados:**
  * `AuthController`: Se añadirá el método `signOut()` para orquestar el proceso.
  * `AuthRepository` (y su `AuthRepositoryImpl`): Se añadirá el método `signOut()` para abstraer la fuente de datos.
  * `AuthRemoteDataSource` (y su `AuthRemoteDataSourceImpl`): Se añadirá el método `signOut()` que realiza la llamada directa a Supabase.
  * `AppLayout` (o `AppBar` principal): Se modificará para incluir el nuevo `ProfileMenuWidget`.
  * `AppRoutes` y `AppPages`: Se asegurará que la ruta a la pantalla de Login esté correctamente definida.
* **Servicios Externos:**
  * `Supabase Auth`: Se utilizará su endpoint de `logout` para invalidar el token de sesión del usuario.

## 4. Flujo de Datos

El flujo es iniciado por un evento de UI (un clic). No hay transformación de datos compleja; es un flujo de control que propaga la solicitud de `signOut` a través de las capas hasta la API externa y maneja la respuesta para actualizar el estado de la UI (navegación).

## 5. Contrato(s) de API

* **Endpoint:** `POST /auth/v1/logout`
  * **Descripción:** Invalida el `access_token` del usuario actual. La petición debe incluir el `access_token` válido en la cabecera de `Authorization`.
  * **Cuerpo/Parámetros de la Solicitud:** Vacío.
  * **Cuerpo de la Respuesta:** Éxito: `204 No Content`. Error: JSON con detalles del error.

## 6. Cambios en el Modelo de Datos

No se requieren cambios en el modelo de datos ni en el esquema de la base de datos para esta funcionalidad.

## 7. Algoritmos / Lógica Clave

La lógica clave reside en el método `signOut` del `AuthController`.

1. Establecer el estado de carga a `true`.
2. Invocar el `SignOutUseCase`.
3. Utilizar `Either` para manejar el resultado:
   * **Éxito (`Right`):** Navegar a la pantalla de `Login` usando el `NavigationService`. Limpiar cualquier estado de usuario local.
   * **Error (`Left`):** Mostrar un `Snackbar` con el mensaje de error (ej., "No se pudo cerrar la sesión, verifica tu conexión").
4. Establecer el estado de carga a `false` en ambos casos.

## 8. Consideraciones de Seguridad

La medida de seguridad principal es la invalidación del JWT en el servidor de Supabase. Esto previene que un token comprometido pueda ser reutilizado. Adicionalmente, cualquier dato sensible del usuario que pudiera estar en memoria o almacenamiento local debe ser purgado.

## 9. Estrategia de Manejo de Errores

Si la llamada a `supabase.auth.signOut()` falla (por ejemplo, debido a falta de conexión), el `AuthRemoteDataSource` capturará la excepción y la propagará como un `Left(Failure)`. El `AuthController` recibirá este `Failure` y mostrará un mensaje de error no bloqueante al usuario a través de `SnackbarUtils`. El usuario **no** será deslogueado del cliente para mantener la consistencia con el estado del servidor.

## 10. Alternativas Consideradas

* **Alternativa 1:** Logout solo en el cliente (eliminar token localmente).
  * **Razón de Rechazo:** Es inseguro. El token permanecería válido en el servidor hasta su expiración, abriendo una ventana a posibles ataques de reutilización de token.
* **Alternativa 2:** Un botón de "Cerrar Sesión" directamente en el Dashboard.
  * **Razón de Rechazo:** Menos escalable y contrario a los patrones de UI comunes. Un menú de perfil es un contenedor más apropiado para acciones de cuenta como "Ajustes", "Perfil" y "Cerrar Sesión".

## 11. Preguntas Abiertas y Riesgos

* **Pregunta:** ¿Existe algún otro estado o dato en caché (además del token) que deba ser purgado del cliente al cerrar sesión? Se debe verificar si otros servicios o controladores mantienen estados que deban ser reseteados.
* **Riesgo:** Bajo. La principal dependencia es la disponibilidad del servicio de autenticación de Supabase.

## 13. Consideraciones para Estimación

* **Factores de Complejidad Clave:** La creación de un `ProfileMenuWidget` genérico y su correcta integración en la `AppBar` principal.
* **Incertidumbres Conocidas:** Ninguna. El proceso está bien definido por la arquitectura existente.
* **Dependencias Críticas:** La funcionalidad de login (`HU-001.1`) debe estar completamente funcional.
* **Oportunidades de Reutilización:** La lógica de manejo de errores y estado de carga del `AuthController` será reutilizada.

## 14. Estrategia de Pruebas

* **Pruebas de Widget:**
  * Verificar que `ProfileMenuWidget` renderiza correctamente.
  * Verificar que al hacer clic en "Cerrar Sesión" se invoca el método `signOut` del `AuthController` (usando un mock).
* **Pruebas de Integración:**
  * Simular un flujo completo de login y luego logout, verificando que el usuario es redirigido a la pantalla de Login y que las rutas protegidas ya no son accesibles.
* **Pruebas Unitarias:**
  * Probar el `SignOutUseCase` para asegurar que llama correctamente al método del repositorio.
  * Probar el `AuthRepositoryImpl` para asegurar que llama correctamente al método del `DataSource`.
  * Probar el `AuthController` para verificar que maneja correctamente los estados de éxito (navegación) y error (snackbar) al recibir la respuesta del `UseCase`.
