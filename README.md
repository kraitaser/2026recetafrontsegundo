# 2026recetafrontsegundo – Frontend del Recetario

Aplicación web desarrollada con **Blazor Server (.NET 10)** que permite administrar un recetario: iniciar sesión, registrarse, gestionar categorías, ingredientes y recetas, y comentar recetas.

Consume la API REST del proyecto [`20263`](https://github.com/kraitaser/20263) (backend).

> **Estado:** proyecto en desarrollo; algunas funciones (como cerrar sesión) aún no están terminadas. Ver [Estado del proyecto y pendientes](#estado-del-proyecto-y-pendientes).

---

## Tabla de contenido

1. [Características](#características)
2. [Tecnologías](#tecnologías)
3. [Requisitos previos](#requisitos-previos)
4. [Instalación y configuración](#instalación-y-configuración)
5. [Ejecución](#ejecución)
6. [Ejecución con Docker](#ejecución-con-docker)
7. [Rutas de la aplicación](#rutas-de-la-aplicación)
8. [Cómo funciona](#cómo-funciona)
9. [Estado del proyecto y pendientes](#estado-del-proyecto-y-pendientes)
10. [Descripción de los archivos](#descripción-de-los-archivos)

---

## Características

- Registro e inicio de sesión con validación de formularios.
- Sesión basada en **token JWT**, guardado en el navegador y enviado en cada petición a la API.
- CRUD de **categorías**, **ingredientes** y **recetas**.
- Las recetas se arman seleccionando ingredientes (con cantidad y unidad) y categorías.
- **Comentarios** en las recetas (publicar requiere iniciar sesión).
- Mensajes de error claros cuando el backend no responde o rechaza una operación.
- Interfaz con Bootstrap y paleta de colores propia.

---

## Tecnologías

| Tecnología | Para qué sirve |
|---|---|
| **Blazor Server** (`InteractiveServer`) | Interfaz escrita en C# + HTML. El código se ejecuta en el servidor y los eventos del navegador viajan por **SignalR** |
| **HttpClient tipado** | `ApiClient` envía las peticiones HTTP al backend y deserializa el JSON |
| **JWT** (`System.IdentityModel.Tokens.Jwt`) | Se lee el token para conocer los *claims* del usuario |
| **JS Interop** | Permite a C# usar `localStorage` del navegador para guardar el token |
| **Redis** (`StackExchange.Redis`) | Almacena las claves de **Data Protection** para compartirlas entre instancias del servidor |
| **Bootstrap** | Estilos y diseño responsivo |
| **Docker** | Empaquetado y despliegue |

---

## Requisitos previos

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- **Una instancia de Redis** accesible (la aplicación no arranca sin ella)
- El **backend** [`20263`](https://github.com/kraitaser/20263) en ejecución (local o desplegado)
- Visual Studio 2026 o la CLI de `dotnet`

Redis local con Docker:

```bash
docker run -d --name redis -p 6379:6379 redis
```

---

## Instalación y configuración

1. Clona el repositorio:

   ```bash
   git clone https://github.com/kraitaser/2026recetafrontsegundo.git
   cd 2026recetafrontsegundo
   ```

2. Configura la URL del backend de **una** de estas formas:

   - Variable de entorno `API_URL` (tiene prioridad), o
   - `appsettings.json`:

     ```json
     {
       "Api": {
         "BaseUrl": "https://localhost:7031"
       }
     }
     ```

   Si la URL termina en `/api`, el frontend lo elimina automáticamente.

3. Define la variable de entorno de Redis:

   | Sistema | Comando |
   |---|---|
   | Linux / macOS | `export REDIS_CONNECTION_STRING="localhost:6379"` |
   | Windows (PowerShell) | `$env:REDIS_CONNECTION_STRING="localhost:6379"` |

   Acepta el formato `host:puerto` o una URI (`redis://` / `rediss://` con usuario y contraseña).

### Variables de entorno

| Variable | Obligatoria | Descripción |
|---|---|---|
| `REDIS_CONNECTION_STRING` | Sí | Conexión a Redis. Sin ella la aplicación lanza una excepción al iniciar |
| `API_URL` | No* | URL base del backend. *Si no se define, se usa `Api:BaseUrl` de `appsettings.json` |

---

## Ejecución

```bash
dotnet run --project 2026recetafrontsegundo/2026recetafrontsegundo.csproj --launch-profile https
```

| Perfil | URL |
|---|---|
| `http` | `http://localhost:5258` |
| `https` | `https://localhost:7205` |

Recuerda iniciar primero el backend. Si no está disponible verás el mensaje "No se puede conectar con el backend".

---

## Ejecución con Docker

```bash
docker build -t recetario-front .
docker run -p 8080:8080 \
  -e API_URL="https://tu-backend.com" \
  -e REDIS_CONNECTION_STRING="redis://usuario:clave@host:6379" \
  recetario-front
```

La imagen se construye en dos etapas (SDK para compilar y runtime de ASP.NET para ejecutar), usa el entorno `Production` y expone el puerto `8080`.

---

## Rutas de la aplicación

| Ruta | Página | Descripción |
|---|---|---|
| `/` | `CheckinPage` | Redirige a `/home` si hay sesión, o a `/login` si no |
| `/login` | `Login` | Inicio de sesión |
| `/signin` | `Signin` | Registro de usuario |
| `/home` | `Home` | Página principal tras iniciar sesión |
| `/categorias` | `Categorias` | CRUD de categorías |
| `/ingredientes` | `Ingredientes` | CRUD de ingredientes |
| `/recetas` | `Recetas` | CRUD de recetas y comentarios |
| `/logout` | `Logout` | Pendiente de implementar |
| `/counter`, `/weather` | — | Páginas de ejemplo de la plantilla de Blazor |

---

## Cómo funciona

### Arquitectura

```
Navegador ──(SignalR)──► Blazor Server ──(HTTP + JSON)──► Backend 20263 ──► Base de datos
   │                          │
   └─ localStorage: JWT       └─ Redis: claves de Data Protection
```

El código de las páginas se ejecuta **en el servidor del frontend**: es este servidor (no el navegador) quien llama a la API. El navegador solo conserva el token.

### Flujo de inicio de sesión

1. El usuario llena el formulario; `DataAnnotationsValidator` valida el email y que la contraseña tenga al menos 8 caracteres.
2. `AuthService.Login` envía `POST /api/Accounts/login` al backend.
3. El backend responde `{ token, expiration, userId }`.
4. `TokenService` guarda el token y su expiración en `localStorage` mediante JS Interop.
5. `AuthStateProvider` decodifica el JWT y notifica a Blazor quién es el usuario actual.
6. Se redirige a `/home`.

### Flujo de una operación CRUD (ejemplo: crear una receta)

1. El usuario completa el formulario en `/recetas` y se validan los datos localmente.
2. `SaveRecipe()` llama a `ApiClient.CreateRecetaAsync(...)`.
3. `ApiClient` lee el token, lo agrega como `Authorization: Bearer ...` y envía `POST /api/Recipes` con el JSON.
4. El backend valida, guarda en la base de datos y responde `201 Created`.
5. La página vuelve a pedir la lista (`LoadRecipes()`) y se actualiza la pantalla.

### Manejo de errores

- Si el backend responde con error, `ApiClient` lanza una `HttpRequestException` con el código y los detalles.
- Si responde `401`, el token se elimina.
- Cada página captura la excepción y muestra el mensaje en una alerta.

---

## Estado del proyecto y pendientes

- **Cerrar sesión** no está implementado (`AuthService.logout()` lanza `NotImplementedException` y `Logout.razor` está vacío).
- En `MainLayout`, el texto "Hola $user" es un marcador; los enlaces de registro, inicio y cierre de sesión se muestran siempre.
- `AuthorizationMessageHandler` está creado pero no registrado; el token lo agrega `ApiClient` manualmente.
- La casilla "Recuérdame" y el enlace "¿Olvidaste tu contraseña?" del login son solo visuales.
- Las páginas no están protegidas: se puede entrar a `/recetas`, `/categorias` o `/ingredientes` sin sesión.
- Quedan páginas de plantilla (`Counter`, `Weather`) sin uso.
- El token se guarda en `localStorage`, que es accesible desde JavaScript; considera una alternativa más segura (por ejemplo, almacenamiento protegido de Blazor).

---

## Descripción de los archivos

### Raíz del repositorio

`2026recetafrontsegundo.slnx`
- archivo de solución de Visual Studio

`README.md`
- este documento

`Dockerfile`
- construye la imagen en dos etapas (compilación con SDK 10 y ejecución con runtime ASP.NET 10), expone el puerto 8080

`.dockerignore`
- indica qué archivos se excluyen al construir la imagen

`.gitignore` / `.gitattributes`
- archivos que Git ignora y normalización de finales de línea

`.github/copilot-instructions.md`
- instrucciones de contexto para GitHub Copilot

`2026recetafrontsegundo.zip`
- copia comprimida del proyecto; no es necesaria para ejecutarlo y puede eliminarse del repositorio

### Carpeta `2026recetafrontsegundo/` (proyecto principal)

`2026recetafrontsegundo.csproj`
- define el framework (`net10.0`) y los paquetes: `Microsoft.AspNetCore.DataProtection.StackExchangeRedis` y `System.IdentityModel.Tokens.Jwt`

`Program.cs`
- punto de entrada; configura servicios y *pipeline*
- **Redis**: lee `REDIS_CONNECTION_STRING`, interpreta formato URI o `host:puerto`, y falla si no existe
- **Data Protection**: persiste las claves en Redis para compartirlas entre instancias; también configura el nombre de la cookie *antiforgery*
- **ForwardedHeaders**: respeta las cabeceras `X-Forwarded-*` cuando la app está detrás de un proxy (hosting en la nube)
- **`AddRazorComponents().AddInteractiveServerComponents()`**: activa Blazor Server
- **`AddHttpClient<ApiClient>`**: configura la URL base del backend (`API_URL` o `Api:BaseUrl`)
- registra `TokenService`, `AuthService` y `AuthStateProvider` con ciclo de vida *scoped* (uno por conexión de usuario)
- el *pipeline* incluye manejo de excepciones, página de no encontrado, antiforgery y archivos estáticos

`appsettings.json`
- contiene `Api:BaseUrl` (URL del backend), niveles de log y hosts permitidos

`appsettings.Development.json`
- configuración específica del entorno de desarrollo

`Properties/launchSettings.json`
- perfiles de ejecución: `http` (puerto 5258) y `https` (puertos 7205 y 5258), con apertura automática del navegador

#### `Services/` – Lógica de comunicación y sesión

`ApiClient.cs`
- cliente HTTP único para el backend
- `CreateRequestAsync` arma cada petición, agrega el encabezado `Accept: application/json` y el token Bearer
- `EnsureSuccessAsync` convierte las respuestas de error en excepciones y elimina el token ante un `401`
- métodos para cada recurso: categorías, ingredientes, recetas (`Get`, `GetByName`, `Create`, `Update`, `Delete`) y comentarios (`GetComentariosAsync`, `CreateComentarioAsync`)

`AuthService.cs`
- implementa `IAuthService`: `Login`, `Register` y `RenovarToken` contra `api/Accounts`
- al recibir la respuesta guarda el token mediante `TokenService`
- `logout` aún no está implementado

`TokenService.cs`
- implementa `ITokenService`: guardar, obtener y eliminar el token y su fecha de expiración en `localStorage` (vía JS Interop)
- `ObtenerToken` elimina automáticamente el token si ya expiró
- `EstaAutenticado` indica si hay un token válido

#### `Auth/`

`AuthStateProvider.cs`
- hereda de `AuthenticationStateProvider`; le dice a Blazor quién es el usuario actual
- lee el token, lo decodifica y construye un `ClaimsPrincipal`; si no hay token o es inválido devuelve un usuario anónimo
- `NotificarLogin` y `NotificarLogout` avisan a la interfaz del cambio de sesión

#### `Handlers/`

`AuthorizationMessageHandler.cs`
- `DelegatingHandler` que agrega el token Bearer a las peticiones salientes; actualmente no está registrado en `Program.cs`

#### `DTOs/` y `Models/` – Clases que reflejan el JSON del backend

`DTOs/IdentityDtos.cs`
- `CredencialesUsuario` (email y contraseña con validaciones en español) y `RespuestaAutenticacion` (token, expiración, id de usuario)

`Models/CrudModels.cs`
- DTOs de respuesta: `CategoriaDto`, `IngredienteDto`, `RecetaDto`, `RecetaIngredienteDto`, `ComentarioDto`
- DTOs de petición: `CategoriaRequest`, `IngredienteRequest`, `RecetaRequest`, `RecetaIngredienteRequest`, `ComentarioRequest`
- usan `[JsonPropertyName]` para relacionar los nombres en inglés del JSON con propiedades en español (`name` → `Nombre`)

#### `Components/` – Interfaz de usuario

`App.razor`
- documento HTML raíz: carga Bootstrap, `app.css`, `palette.css` y el script de Blazor; define el modo de renderizado `InteractiveServer`

`Routes.razor`
- define el enrutador: asocia cada URL con su página y usa `MainLayout` como diseño por defecto

`_Imports.razor`
- `using` globales para todos los componentes Razor

##### `Components/Layout/`

`MainLayout.razor`
- estructura general: barra lateral, barra superior (registro, inicio y cierre de sesión) y área de contenido (`@Body`)

`NavMenu.razor`
- menú lateral con enlaces a inicio, categorías, ingredientes y recetas

`ReconnectModal.razor` (+ `.css`, `.js`)
- ventana que aparece cuando se pierde la conexión SignalR con el servidor e intenta reconectar

`MainLayout.razor.css`, `NavMenu.razor.css`
- estilos con alcance exclusivo a su componente (*CSS isolation*)

##### `Components/Pages/`

`CheckinPage.razor` (`/`)
- comprueba si hay sesión y redirige a `/home` o `/login`

`Login.razor` (`/login`)
- formulario de inicio de sesión con validación, indicador de carga, animación de transición y mensajes de error según el tipo de fallo

`Signin.razor` (`/signin`)
- formulario de registro; maneja el caso "usuario ya registrado"

`Home.razor` (`/home`)
- página de destino tras iniciar sesión (aún con contenido provisional)

`Logout.razor` (`/logout`)
- placeholder vacío para cerrar sesión

`Categorias.razor`, `Ingredientes.razor`
- páginas CRUD: formulario de alta/edición (`editingId` decide entre POST y PUT), tabla con las acciones de editar y eliminar, y alerta de errores

`Recetas.razor`
- CRUD de recetas: carga categorías, ingredientes y recetas a la vez, permite elegir categorías, agregar ingredientes con cantidad y unidad, y gestionar comentarios (se necesita sesión para publicar)

`Interface.cs`
- interfaz vacía sin uso actual

`Error.razor`, `NotFound.razor`
- páginas de error y de ruta no encontrada

`Counter.razor`, `Weather.razor`
- páginas de ejemplo de la plantilla de Blazor, sin relación con el recetario

#### `wwwroot/` – Archivos estáticos

`app.css`
- estilos generales de la aplicación (formularios, tablas CRUD, login)

`palette.css`
- variables CSS con la paleta de colores (tonos lila, orquídea y menta)

`favicon.png`
- icono de la pestaña del navegador

`lib/bootstrap/`
- biblioteca Bootstrap (CSS y JS) incluida localmente