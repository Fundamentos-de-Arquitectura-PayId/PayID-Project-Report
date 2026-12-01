<a id="chapter-5"></a>
# CAPÍTULO V: Product Implementation, Validation & Deployment

<a id="chapter-5-testing"></a>
## 5.1. Testing Suites & General Patterns

En esta sección se describen las pruebas y los patrones aplicados en la implementación de PayID. Las pruebas permiten comprobar que cada microservicio cumple los criterios de aceptación de las historias de usuario y los escenarios de calidad definidos en el capítulo IV.

### 5.1.1. Backend Application Core Testing Suite

La suite de pruebas del backend se organiza en tres niveles:

| Nivel | Herramientas | Qué se prueba |
|---|---|---|
| Pruebas unitarias | xUnit, Moq, FluentAssertions | Reglas del dominio: estados del documento, bloqueo tras 5 intentos fallidos, cálculo de alertas de vencimiento e idempotencia de pagos. |
| Pruebas de integración | WebApplicationFactory, Testcontainers (MySQL) | Endpoints REST de cada microservicio con una base de datos real en contenedor. |
| Pruebas de aceptación | Reqnroll (SpecFlow), Gherkin | Escenarios de aceptación de las historias de usuario, escritos en el mismo formato Given/When/Then del capítulo III. |

Relación entre historias de usuario y pruebas:

| US | Escenario de aceptación | Tipo de prueba | Estado |
|---|---|---|---|
| US3 | Registro y validación con RENIEC; validación pendiente | Integración y aceptación | Implementado en el microservicio Documents: [US3_RegistroDni.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Documents/PayId.Documents.Tests/Features/US3_RegistroDni.feature) e Identity: [US3_ValidacionReniec.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Identity/PayId.Identity.Tests/Features/US3_ValidacionReniec.feature). Ejecutado en CI (ver 5.3.4.3). |
| US22 | Inicio de sesión exitoso, credenciales incorrectas y bloqueo | Unitaria y aceptación | Implementado: UserLockoutTests.cs, LoginUserQueryHandlerTests.cs y US22_InicioSesion.feature (72df77c). Ejecutado el 30/11/2026: 17 de 17 pruebas correctas (ver 5.3.1.3). |
| US5 | Recarga individual exitosa y datos inválidos | Integración y aceptación | Implementado en el microservicio Payments: [US5_RecargaTransporte.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Payments/PayId.Payments.Tests/Features/US5_RecargaTransporte.feature). Ejecutado en CI (ver 5.3.4.3). |
| US16 | Credenciales válidas e inválidas (HTTP 401) | Integración | Implementado: US16_Autenticacion.feature con AuthStepDefinitions.cs y PayIdApiFactory.cs (72df77c). Ejecutado el 30/11/2026: 17 de 17 pruebas correctas (ver 5.3.1.3). |
| US17 | Registro y consulta mediante API | Integración | Implementado en el microservicio Documents: [US17_ApiDocumentos.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Documents/PayId.Documents.Tests/Features/US17_ApiDocumentos.feature). Ejecutado en CI (ver 5.3.4.3). |

Además, US01_Registro.feature y RegisterUserValidatorTests.cs cubren el registro de usuario (US1). La carpeta tests/PayId.Tests no incluye pruebas con Testcontainers.

### 5.1.2. Pattern Based Backend Application(s)

Los microservicios de PayID aplican los patrones definidos en las iteraciones ADD:

| Patrón | Dónde se aplica | Propósito |
|---|---|---|
| Domain-Driven Design (capas) | Todos los microservicios | Separar dominio, aplicación, infraestructura e interfaces. |
| Arquitectura hexagonal (puertos y adaptadores) | MS Identidad, MS Pagos y Billetera | Aislar la lógica de negocio de RENIEC, la pasarela y los operadores. |
| Repository y Unit of Work | Todos los microservicios | Encapsular el acceso a MySQL mediante Entity Framework Core. |
| CQRS | MS Pagos y Billetera | Separar el historial (lectura) del registro de operaciones (escritura). |
| Saga y Outbox | MS Pagos y Billetera | Mantener la consistencia de las operaciones distribuidas. |
| Strategy | MS Documentos | Aplicar reglas distintas por tipo de documento. |
| Circuit Breaker y Retry (Polly) | Adaptadores externos | Tolerar fallas de servicios externos. |

![Imagen](../../assets/report/cap-5/img-c6037026b9.png)

![Imagen](../../assets/report/cap-5/img-f2a6d53875.png)

![Imagen](../../assets/report/cap-5/img-00b73b76ec.png)

![Imagen](../../assets/report/cap-5/img-3355e0140c.png)

![Imagen](../../assets/report/cap-5/img-bd0300df1d.png)

![Imagen](../../assets/report/cap-5/img-25fb66e8e1.png)

![Imagen](../../assets/report/cap-5/img-1e50c330c5.png)

![Imagen](../../assets/report/cap-5/img-13c16f4ded.png)

### 5.1.3. Pattern Based Custom Software Library

Para evitar repetir código entre microservicios, se propone una librería compartida (PayID.Shared), distribuida como paquete NuGet interno, con los siguientes componentes:

- Clases base de entidades y objetos de valor del dominio.
- Contratos de eventos de dominio publicados en Kafka.
- Políticas de resiliencia comunes (reintentos y Circuit Breaker) basadas en Polly.
- Manejo estandarizado de errores y respuestas de la API.
- Configuración común de registros y trazas (OpenTelemetry).

### 5.1.4. Framework Pattern Driven Refactoring Report

En esta sección se registran las refactorizaciones realizadas durante el desarrollo para aplicar los patrones del framework ASP.NET Core. Cada fila debe corresponder a un cambio real del repositorio.

| Nº | Componente | Problema detectado | Patrón aplicado | Commit / enlace |
|---|---|---|---|---|
| 1 | PayID-Backend: módulo Authentication | Contexto de datos con el nombre heredado FinTrackDbContext y validaciones de registro dentro del handler. | Renombrado a PayIdDbContext con PayIdDbContextFactory; validación separada en RegisterUserValidator; abstracción IClock para el bloqueo por intentos (inyección de dependencias). | 72df77c (05/10/2026) |
| 2 | PayID-Backend: configuración | Swagger disponible solo en Development y sin configuración de despliegue. | Configuración por entorno en Program.cs, render.yaml y Dockerfile ajustado; Swagger expuesto en el entorno desplegado. | 662d5e3 (03/11/2026) |
| 3 | PayID-Backend (monolito modular) → PayID-Backend-Microservices | Un solo proceso y una sola base de datos para todos los módulos; no se podían desplegar ni escalar los módulos por separado. | Descomposición por bounded context en 9 microservicios con capas DDD, *database per service*, API Gateway (Ocelot) y eventos de integración por Kafka con Outbox. | PR [#1](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/1) a [#10](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/10) (22/11/2026) |
| 4 | API Gateway | `GET /health` devolvía 404 porque Ocelot atiende todas las rutas; el puerto de destino estaba fijo. | Middleware de health check antes de Ocelot y puerto de destino configurable para Container Apps. | [9bfc01c](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/9bfc01c) |
| 5 | Mensajería (PayId.Shared) | Los consumidores fallaban si el tópico de Kafka todavía no existía. | Creación de los tópicos suscritos al arrancar y refresco de metadatos cada 15 s. | [d4249b8](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/d4249b8) |
| 6 | Outbox (PayId.Shared) | Las pruebas solo veían parte de los eventos publicados. | Vaciado completo del Outbox cuando las pruebas inspeccionan los eventos publicados. | [20322f2](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/20322f2) |

<a id="chapter-5-configuration"></a>
## 5.2. Software Configuration Management

En esta sección se describen las herramientas, convenciones y configuraciones que el equipo utiliza para desarrollar, versionar y desplegar PayID de forma ordenada.

### 5.2.1. Software Development Environment Configuration

| Actividad | Herramienta | Propósito |
|---|---|---|
| Gestión del proyecto | Jira, Trello | Product Backlog, sprints y tableros Kanban. |
| Diseño de UX/UI | Figma | Wireframes, mock-ups y prototipos. |
| Diagramas de arquitectura | Structurizr, Lucidchart, Miro | Diagramas C4, UML y EventStorming. |
| Desarrollo backend | Visual Studio 2022 o JetBrains Rider, .NET | Microservicios en ASP.NET Core (C#). |
| Desarrollo web | Visual Studio Code, Node.js | Aplicación web en Vue. |
| Desarrollo móvil | Android Studio, Flutter SDK | Aplicación móvil en Flutter. |
| Base de datos | MySQL Server, MySQL Workbench | Persistencia relacional mediante Entity Framework Core (Pomelo). |
| Pruebas de API | Swagger (OpenAPI), Postman | Documentación y prueba de los endpoints. |
| Contenedores | Docker, Docker Compose | Ejecución local de microservicios, Kafka, Redis y MySQL. |
| Control de versiones | Git, GitHub | Repositorios y colaboración del equipo. |

### 5.2.2. Source Code Management

El código de PayID se gestiona en una organización de GitHub, con un repositorio por cada producto:

| Repositorio | Contenido | Enlace |
|---|---|---|
| payid-landing-page | Landing page | https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Landing-Page |
| payid-web | Aplicación web (Vue) | https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Frontend-Web-Application |
| payid-mobile | Aplicación móvil (Flutter) | https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Mobile-App |
| payid-backend | Microservicios (ASP.NET Core) | https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend (privado) |

Los diagramas C4 se mantienen en https://github.com/Fundamentos-de-Arquitectura-PayId/StructurizrCodePayID y el informe en https://github.com/Fundamentos-de-Arquitectura-PayId/KapakID-Project-Report. En la práctica, GitFlow se aplica de forma parcial: PayID-Backend y KapakID-Project-Report tienen ramas develop y feature/, mientras que la landing page, la aplicación web y la aplicación móvil trabajan solo sobre main.

Se utiliza el flujo de trabajo GitFlow (Driessen, 2010):

- main: versión estable en producción.
- develop: integración de las funcionalidades terminadas.
- feature/<nombre>: desarrollo de una funcionalidad o historia de usuario (por ejemplo, feature/us22-login).
- release/<versión>: preparación de una nueva versión.
- hotfix/<versión>: corrección urgente sobre producción.

Las versiones siguen Semantic Versioning (Preston-Werner, s. f.), con el formato MAJOR.MINOR.PATCH, y los mensajes de commit siguen Conventional Commits (Conventional Commits, s. f.); por ejemplo, feat: agrega bloqueo por intentos fallidos.

### 5.2.3. Source Code Style Guide & Conventions

| Lenguaje / tecnología | Guía de referencia | Convenciones principales |
|---|---|---|
| C# (ASP.NET Core) | Microsoft C# Coding Conventions | PascalCase para clases y métodos, camelCase para variables, interfaces con prefijo I. |
| Dart (Flutter) | Effective Dart | lowerCamelCase para variables, UpperCamelCase para clases, archivos en snake_case. |
| Vue / JavaScript | Vue Style Guide | Componentes en PascalCase con nombres de varias palabras. |
| HTML y CSS | Google HTML/CSS Style Guide | Indentación de 2 espacios y nombres de clases en minúsculas con guiones. |
| Gherkin | Gherkin Conventions | Escenarios con Given, When y Then, en el mismo formato del capítulo III. |
| Idioma del código | — | Código en inglés; documentación y comentarios funcionales en español. |

### 5.2.4. Software Deployment Configuration

El despliegue de PayID se organiza de la siguiente manera:

| Producto | Plataforma de despliegue | Configuración |
|---|---|---|
| Landing page | GitHub Pages o Netlify | Despliegue automático al actualizar la rama main. |
| Aplicación web | Azure Static Web Apps | Compilación de Vue y publicación automática. |
| Microservicios | Azure Kubernetes Service (AKS) | Imágenes Docker publicadas en Azure Container Registry y desplegadas mediante GitHub Actions. |
| Base de datos | Azure Database for MySQL | Instancia gestionada con copias de seguridad automáticas. |
| Aplicación móvil | Archivo APK de prueba | Generado con flutter build apk para las pruebas del equipo. |

#### 5.2.4.1. Container Packaging and Deployment Evidence

La versión del backend de PayID incluye los archivos necesarios para preparar su empaquetado como una aplicación ASP.NET Core ejecutable mediante contenedores. La principal evidencia corresponde al Dockerfile ubicado en la raíz del proyecto, que define una construcción multietapa.

Esta configuración separa la restauración de dependencias, compilación y publicación del entorno utilizado para ejecutar la aplicación.

| Etapa | Elemento identificado | Propósito |
|---|---|---|
| Base de ejecución | mcr.microsoft.com/dotnet/aspnet:9.0 | Proporcionar el runtime de ASP.NET Core. |
| Construcción | mcr.microsoft.com/dotnet/sdk:9.0 | Restaurar dependencias y compilar el proyecto. |
| Publicación | dotnet publish | Generar los archivos necesarios para distribuir el backend. |
| Ejecución final | dotnet FinTrackBack.dll | Iniciar la aplicación dentro del contenedor. |

El Dockerfile declara los puertos 8080 y 8081. Su publicación hacia el equipo anfitrión o la infraestructura de destino requiere una configuración adicional al iniciar el contenedor. La declaración de estos puertos tampoco configura por sí misma una conexión HTTPS.

La aplicación utiliza MySQL mediante Entity Framework Core y el proveedor Pomelo. Durante el arranque se ejecuta Database.Migrate(), por lo que el entorno debe proporcionar conectividad con la base de datos y permisos suficientes para aplicar las migraciones pendientes.

Los parámetros necesarios para configurar el despliegue son los siguientes:

| Parámetro | Finalidad |
|---|---|
| ConnectionStrings__DefaultConnection | Establecer la conexión con MySQL. |
| JwtSettings__Secret | Proporcionar la clave utilizada para firmar los tokens. |
| JwtSettings__Issuer | Definir el emisor de los tokens. |
| JwtSettings__Audience | Definir la audiencia esperada. |
| ASPNETCORE_ENVIRONMENT | Seleccionar el entorno de ejecución. |

La documentación Swagger se habilita únicamente en el entorno Development. Su disponibilidad en las pruebas locales puede utilizarse para comprobar que la API expone las operaciones previstas.

La revisión del código permite acreditar la existencia de una configuración de empaquetado, pero el material entregado no incluye registros de construcción de la imagen, publicación en un registro de contenedores ni ejecución en una plataforma remota.

| Evidencia | Estado |
|---|---|
| Dockerfile multietapa | Presente en el proyecto. |
| Configuración de conexión y autenticación | Lectura de parámetros implementada en Program.cs. |
| Migraciones de base de datos | Presentes en el proyecto. |
| Construcción exitosa de la imagen | Pendiente de evidencia de ejecución. |
| Contenedor en funcionamiento | Pendiente de evidencia de ejecución. |
| URL del backend desplegado | No incluida en el material revisado. |
| Pipeline de despliegue | No incluido en el material revisado. |

Para completar la evidencia del Sprint Review deberán incorporarse una captura de la construcción exitosa, una captura del contenedor en funcionamiento y una solicitud HTTP que demuestre la disponibilidad del backend en el entorno de destino.

### 5.2.5. Backend Code Structure and Conventions

El código fuente del backend de PayID se organiza mediante módulos funcionales y convenciones de C# que facilitan su lectura, mantenimiento y extensión. Los módulos Authentication, Documents, Payments, Wallet, Notifications y Support agrupan los componentes según sus responsabilidades dentro de la aplicación.

En varios módulos se utiliza una estructura de capas compuesta por Application, Domain, Infrastructure e Interfaces. Application contiene los casos de uso y objetos de transferencia; Domain agrupa las entidades y contratos del dominio; Infrastructure implementa la persistencia y los servicios técnicos; e Interfaces expone las operaciones HTTP.

En el TF1, esta estructura se aplica de forma uniforme en los 9 microservicios de PayID-Backend-Microservices, donde cada capa es un proyecto .NET separado. El diagrama de capas y las carpetas de cada servicio se presentan en la sección 4.1.4 (*Vista de capas de los microservicios*).

Las principales convenciones identificadas en el proyecto se presentan a continuación:

| Elemento | Convención | Ejemplo del proyecto |
|---|---|---|
| Clases | PascalCase y nombres relacionados con su responsabilidad. | AuthController, DocumentRepository. |
| Interfaces | Prefijo I seguido de un nombre en PascalCase. | IPasswordHasher, IPaymentRepository. |
| Métodos | PascalCase. | GenerateToken, VerifyPassword. |
| Parámetros y variables locales | camelCase. | userId, passwordHash. |
| Campos privados | Prefijo _ y nombre en camelCase. | _context, _mediator. |
| Propiedades | PascalCase. | UserId, CreatedAt, DocumentNumber. |
| Comandos | Sufijo Command. | RegisterUserCommand, CreateDocumentCommand. |
| Consultas | Sufijo Query. | LoginUserQuery, GetDocumentsByUserIdQuery. |
| Manejadores de solicitudes | Sufijo Handler. | RegisterUserCommandHandler. |
| Objetos de transferencia | Sufijo Dto. | UserDto, DocumentDto. |
| Métodos asíncronos propios | Sufijo Async cuando corresponde. | AddPaymentAsync, GetByUserIdAsync. |

Para las operaciones de entrada y salida se utiliza programación asíncrona mediante async y await. Asimismo, diversos handlers reciben un CancellationToken, que permite propagar la cancelación a las operaciones de persistencia que lo admiten.

La inyección de dependencias se configura en Program.cs y permite proporcionar repositorios, servicios de seguridad y manejadores de solicitudes. Los controladores que utilizan MediatR delegan el procesamiento a los handlers, reduciendo la lógica contenida en la capa HTTP.

Como parte de la uniformización del código, se establece la necesidad de mantener una única convención para los namespaces, la capitalización de carpetas y la ubicación de los controladores. Actualmente se observan diferencias como Features y features, así como controladores ubicados en API/Controllers y en Interfaces/REST/Controllers.

También se requiere unificar progresivamente los identificadores técnicos que conservan el nombre FinTrackBack, considerando que el producto documentado es PayID. Los cambios en nombres de propiedades expuestas por la API deberán preservar la compatibilidad con sus consumidores.

Para facilitar la aplicación de estas convenciones, se propone incorporar un archivo .editorconfig y verificar el formato durante la revisión del código. Los comentarios deberán explicar decisiones relevantes, mientras que los nombres de clases y métodos deberán comunicar claramente su propósito.

<a id="chapter-5-sprints"></a>
## 5.3. Microservices Implementation

### 5.3.1. Sprint 1

<a id="sprint1-backlog"></a>
#### 5.3.1.1. Sprint Backlog 1

Sprint Goal: Publicar la landing page de PayID y la base técnica del backend y de la app móvil, con el registro e inicio de sesión de usuarios funcionando.

| US | Título | Tarea | Estimación (h) | Responsable | Estado |
|---|---|---|---|---|---|
| US12 | Información de funcionalidades | Sección de funcionalidades en la landing page | Pendiente | Mallqui Vilca, Dhilsen (según commit 6d89002) | To-do |
| US15 | Acceso a la aplicación | Botones de registro e inicio de sesión | Pendiente | Mallqui Vilca, Dhilsen (según commit 6d89002) | To-do |
| US13 | Consulta de términos y políticas | Páginas legales y enlaces en el footer | Pendiente | Mallqui Vilca, Dhilsen (según commit 6d89002) | To-do |
| US14 | Visualización de testimonios | Sección de testimonios | Pendiente | Mallqui Vilca, Dhilsen (según commit 6d89002) | To-do |
| US16 | API de autenticación | Endpoint de login con JWT | Pendiente | Mallqui Vilca, Dhilsen (según commit 72df77c) | To-do |
| US1 | Registro de usuario | Endpoint y pantalla de registro | Pendiente | Mallqui Vilca, Dhilsen (según commit 72df77c) | To-do |
| US22 | Inicio de sesión | Pantalla de login y bloqueo por intentos | Pendiente | Mallqui Vilca, Dhilsen (según commit 72df77c) | To-do |
| US18 | Configuración de la arquitectura Flutter | Navegación, estado y cliente HTTP | Pendiente | Pendiente (el primer commit de la app móvil es del 30/10/2026, en el Sprint 2) | To-do |

[Pendiente] Captura del Sprint Backlog 1 en Trello: no se encuentra en los repositorios ni en el documento.

<a id="sprint1-development"></a>
#### 5.3.1.2. Development Evidence for Sprint Review

En esta sección se presentan los commits realizados durante el Sprint 1.

| Repositorio | Branch | Commit ID | Mensaje del commit | Fecha | Autor |
|---|---|---|---|---|---|
| PayID-Backend | develop | 072597c | first commit --> BACKEND .NET | 16/09/2026 | Tasayco Osorio, Raul |
| PayID-Backend | develop | 72df77c | feat: publica la API de cuentas de PayID | 05/10/2026 | Mallqui Vilca, Dhilsen |
| PayID-Backend | main | 3717a80 | fix: implementacion de backend PayID | 05/10/2026 | Mallqui Vilca, Dhilsen |
| PayID-Backend | develop | 89d2a09 | fix: implementacion de backend PayID | 05/10/2026 | Mallqui Vilca, Dhilsen |
| PayID-Frontend-Web-Application | main | 818ac7d | web application frontend vue PayID | 16/09/2026 | Tasayco Osorio, Raul |
| PayID-Landing-Page | main | 6d89002 | feat(landing): publish the PayID landing page | 07/10/2026 | Mallqui Vilca, Dhilsen |

Fuente: historial de Git de los repositorios de la organización (git log --all), consultado el 22/11/2026. Solo se incluyen commits de los cuatro integrantes.

<a id="sprint1-testing"></a>
#### 5.3.1.3. Testing Suite Evidence for Sprint Review

En esta sección se presentan los commits de las pruebas desarrolladas durante el Sprint 1.

| Repositorio | Branch | Commit ID | Mensaje del commit | Fecha | Autor |
|---|---|---|---|---|---|
| PayID-Backend | develop | 72df77c | feat: publica la API de cuentas de PayID | 05/10/2026 | Mallqui Vilca, Dhilsen |

El commit 72df77c incorpora tests/PayId.Tests: pruebas unitarias (LoginUserQueryHandlerTests, RegisterUserValidatorTests, UserLockoutTests) y escenarios BDD en Gherkin (US01_Registro.feature, US16_Autenticacion.feature, US22_InicioSesion.feature).

**Ejecución de la suite (30/11/2026).** Se ejecutó `dotnet test` sobre el commit `72df77c`. El proyecto apunta a .NET 9 y en el equipo solo está instalado el SDK de .NET 10, por lo que se usó `DOTNET_ROLL_FORWARD=Major`. Resultado: **17 pruebas correctas y 0 con error**, de las cuales 9 son unitarias y 8 son escenarios BDD de US1, US16 y US22.

```
Serie de pruebas para PayID-Backend\tests\PayId.Tests\bin\Debug\net9.0\PayId.Tests.dll (.NETCoreApp,Version=v9.0)
Correctas! - Con error:     0, Superado:    17, Omitido:     0, Total:    17, Duración: 8 s - PayId.Tests.dll (net9.0)
```

![Reporte de pruebas del Sprint 1: 17 de 17 correctas](../../assets/report/cap-5/sprint-1-dotnet-test.png)

<a id="sprint1-execution"></a>
#### 5.3.1.4. Execution Evidence for Sprint Review

En esta sección se presentan capturas de las funcionalidades implementadas en el Sprint 1 en ejecución.

Las capturas originales del Sprint 1 no se conservaron. Para tener evidencia real, el 30/11/2026 se ejecutaron otra vez los dos entregables a partir de sus commits.

**Landing page (commit `6d89002` de PayID-Landing-Page).** Archivos del commit abiertos en Chrome:

![Landing page de PayID en el commit 6d89002](../../assets/report/cap-5/sprint-1-landing.png)

**API de cuentas (commit `72df77c` de PayID-Backend).** El backend se ejecutó en `http://localhost:5117` con una base de datos MySQL temporal (`payid_sprint1`), que se eliminó al terminar. Estas son las respuestas reales de los endpoints de US1 (registro), US16 (autenticación) y US22 (credenciales incorrectas); el token JWT se recortó:

```
$ POST http://localhost:5117/api/Auth/register
{"id":"0f1eb655-7ffe-43a4-9e9f-94c26143e774","message":"Cuenta creada correctamente."}
HTTP 201

$ POST http://localhost:5117/api/Auth/login
{"user":{"id":"0f1eb655-7ffe-43a4-9e9f-94c26143e774","nombre":"Usuario Demo Sprint1","email":"demo.sprint1@payid.test","telefono":null,"dni":"12345678","fechaNacimiento":"2003-05-14T00:00:00","esUniversitario":false,"premium":false},"token":"eyJ…(JWT recortado)"}
HTTP 200

$ POST http://localhost:5117/api/Auth/login  (contraseña incorrecta)
{"message":"Email o contraseña inválidos.","errors":null}
HTTP 401
```

<a id="sprint1-api-docs"></a>
#### 5.3.1.5. Microservices Documentation Evidence for Sprint Review

En esta sección se documentan los endpoints implementados en el Sprint 1 mediante Swagger (OpenAPI).

| Endpoint | Método | Descripción | Parámetros | Respuesta |
|---|---|---|---|---|
| /api/Auth/register | POST | Registra un usuario con correo y contraseña. | Body: RegisterUserCommand | 201 Created: { id, message }; 400 con errores de validación |
| /api/Auth/login | POST | Inicia sesión y devuelve el token JWT; bloquea la cuenta tras intentos fallidos. | Body: LoginUserQuery | 200 OK con token; 401 credenciales inválidas; respuesta de bloqueo con LockoutEndUtc |
| /api/Documents | POST | Registra un documento del usuario. | Body: CreateDocumentCommand | 200 OK: DocumentDto |
| /api/Documents/user/{userId} | GET | Lista los documentos de un usuario. | Path: userId (GUID) | 200 OK: lista de DocumentDto |
| /api/Notifications | POST | Crea una notificación. | Body: CreateNotificationCommand | 201 Created: NotificationDto |
| /api/Notifications/user/{userId} | GET | Lista las notificaciones de un usuario. | Path: userId (GUID) | 200 OK: lista de NotificationDto |
| /api/Notifications/{id} | GET | Consulta una notificación (sin implementar, devuelve 404). | Path: id (GUID) | 404 Not Found |
| /api/Payments/user/{userId} | GET | Lista los pagos de un usuario. | Path: userId (GUID) | 200 OK: lista de PaymentDto; 404 si no hay pagos |
| /api/Payments | POST | Registra un pago. | Body: PaymentDto | 201 Created; 400 si el monto es menor o igual a cero |
| /api/Support/tickets | POST | Crea un ticket de soporte. | Body: CreateSupportTicketCommand | 201 Created: SupportTicketDto |
| /api/Support/tickets/{id} | GET | Consulta un ticket (sin implementar, devuelve 404). | Path: id (GUID) | 404 Not Found |
| /api/Wallet/payment-cards | POST | Registra una tarjeta de pago. | Body: CreatePaymentCardCommand | 200 OK: { id } |
| /api/Wallet/payment-cards/user/{userId} | GET | Lista las tarjetas de pago del usuario. | Path: userId (GUID) | 200 OK |
| /api/Wallet/payment-cards/update-balance | PUT | Actualiza el saldo de una tarjeta de pago. | Body: UpdatePaymentBalanceCommand | 200 OK: { success }; 404 |
| /api/Wallet/payment-cards/pay-debt | PUT | Paga una deuda con una tarjeta. | Body: PayDebtCommand | 200 OK; 400 saldo insuficiente |
| /api/Wallet/transport-cards | POST | Registra una tarjeta de transporte. | Body: CreateTransportCardCommand | 200 OK: { id } |
| /api/Wallet/transport-cards/user/{userId} | GET | Lista las tarjetas de transporte del usuario. | Path: userId (GUID) | 200 OK |
| /api/Wallet/transport-cards/update-balance | PUT | Actualiza el saldo de una tarjeta de transporte. | Body: UpdateTransportBalanceCommand | 200 OK: { success }; 404 |
| /api/Wallet/transport-cards/{id}/recharge | POST | Recarga una tarjeta de transporte. | Path: id; Body: RechargeTransportCardRequest | 200 OK; 400 con mensaje de error |
| /api/Wallet/transport-cards/{id}/transactions | GET | Lista los movimientos de una tarjeta de transporte. | Path: id (GUID) | 200 OK; 404 |

Endpoints presentes en PayID-Backend al cierre del Sprint 1 (commit 3717a80 en main). Todos los módulos se ejecutan en un solo servicio ASP.NET Core; todavía no están separados en microservicios.

Swagger UI del backend en el commit `72df77c`, ejecutado localmente el 30/11/2026 (`http://localhost:5117/swagger`). Los mismos 20 endpoints de la tabla ya están disponibles en ese commit, además de `GET /health`:

![Swagger UI del backend PayID en el Sprint 1](../../assets/report/cap-5/sprint-1-swagger-local.png)

<a id="sprint1-deployment"></a>
#### 5.3.1.6. Software Deployment Evidence for Sprint Review

En esta sección se presentan las evidencias del despliegue realizado en el Sprint 1.

[Pendiente] En el Sprint 1 no hay evidencia de despliegue del backend en la nube. La landing page incluye vercel.json (6d89002); la URL pública no figura en el repositorio.

<a id="sprint1-collaboration"></a>
#### 5.3.1.7. Team Collaboration Insights during Sprint

En esta sección se muestran las contribuciones de cada integrante en los repositorios durante el Sprint 1.

| Integrante | Repositorios (commits) | Total | Observación |
|---|---|---|---|
| Mora Blas, Diego Alonzo | — | 0 | Sin commits registrados en los repositorios de la organización en este sprint. |
| Mallqui Vilca, Dhilsen Armil | PayID-Backend (3), PayID-Landing-Page (1) | 4 |  |
| Taquiri Calderón, Jhunior Giussepe | — | 0 | Sin commits registrados en los repositorios de la organización en este sprint. |
| Tasayco Osorio, Raul Hiroshi | PayID-Backend (1), PayID-Frontend-Web-Application (1) | 2 |  |

Fuente: historial de Git de los repositorios de la organización (git log --all), consultado el 22/11/2026. Solo se incluyen commits de los cuatro integrantes.

<a id="sprint1-kanban"></a>
#### 5.3.1.8. Kanban Board

En esta sección se presenta el tablero Kanban con el estado final de las tareas del Sprint 1.

[Pendiente] Captura del tablero Kanban del Sprint 1: no se encuentra en los repositorios ni en el documento.

### 5.3.2. Sprint 2

<a id="sprint2-backlog"></a>
#### 5.3.2.1. Sprint Backlog 2

Sprint Goal: Implementar los microservicios de Pagos y Billetera y de Documentos de PayID, exponer sus endpoints mediante el API Gateway y habilitar el primer despliegue del backend en la nube, de modo que el usuario pueda recargar saldo, consultar sus documentos y verificar su identidad a traves de la aplicacion movil y la web.

| US | Titulo | Tarea | Est. (h) | Responsable | Estado |
|---|---|---|---|---|---|
| US5 | Recarga de saldo | Endpoint POST /api/v1/wallet/recharge con validacion de monto y persistencia en MySQL | 8 | Mora Blas, Diego | Done |
| US6 | Transferencia entre usuarios | Endpoint POST /api/v1/wallet/transfer con verificacion de saldo y registro en historial | 10 | Mora Blas, Diego | Done |
| US11 | Historial de transacciones | Endpoint GET /api/v1/wallet/transactions con paginacion | 6 | Mora Blas, Diego | Done |
| US2 | Registro de documentos | Endpoint POST /api/v1/documents con validacion de tipo y datos del documento | 8 | Mallqui Vilca, Dhilsen | Done |
| US3 | Consulta de documentos | Endpoint GET /api/v1/documents y GET /api/v1/documents/{id} con detalle de vencimiento | 6 | Mallqui Vilca, Dhilsen | Done |
| US7 | Actualizacion de perfil | Endpoint PUT /api/v1/users/{id}/profile con validacion de datos personales | 5 | Taquiri Calderon, Jhunior | Done |
| US8 | Cambio de PIN de seguridad | Endpoint PUT /api/v1/users/{id}/pin con verificacion del PIN actual y hash del nuevo | 5 | Taquiri Calderon, Jhunior | Done |
| US17 | Registro de dispositivos | Endpoint POST /api/v1/devices para registrar dispositivos de confianza del usuario | 4 | Taquiri Calderon, Jhunior | Done |
| ARQ | API Gateway | Configuracion de Ocelot con enrutamiento a MS Identidad, MS Pagos y MS Documentos | 6 | Tasayco Osorio, Raul | Done |
| ARQ | Eventos Kafka | Configuracion de Apache Kafka para publicar eventos PaymentCompleted y DocumentRegistered | 8 | Tasayco Osorio, Raul | In Progress |
| US5 | Pantalla Billetera (Flutter) | Pantalla de recarga y transferencia con validacion de formulario en Flutter | 6 | Mora Blas, Diego | Done |
| US11 | Pantalla Historial (Vue) | Vista de historial de transacciones en la aplicacion web con filtros por fecha | 6 | Tasayco Osorio, Raul | Done |
| US2 | Pantalla Documentos (Flutter) | Pantalla de lista y detalle de documentos con alerta de vencimiento en Flutter | 6 | Mallqui Vilca, Dhilsen | Done |
| US7 | Pantalla Perfil (Flutter) | Pantalla de edicion de perfil con actualizacion en tiempo real en Flutter | 5 | Taquiri Calderon, Jhunior | Done |
| ARQ | Pipeline CI/CD | Workflow de GitHub Actions para build, test, push de imagen Docker y deploy en AKS | 8 | Tasayco Osorio, Raul | Done |
| ARQ | Azure Key Vault | Configuracion de secrets (ConnectionString, JwtSecret) en Azure Key Vault | 4 | Tasayco Osorio, Raul | Done |

Link de Trello: [Spring Backlog 2 - Trello](https://trello.com/invite/b/6ae922c2a7c77496543a9a3f/ATTI46745ab6ebc9f0b817457660056d15ef4015E82C/payid-sprint-2)

![Imagen](../../assets/report/cap-5/img-3596f725b0.png)

<a id="sprint2-development"></a>
#### 5.3.2.2. Development Evidence for Sprint Review

A continuacion se presentan los commits realizados durante el Sprint 2 en los repositorios del proyecto PayID. Segun el cronograma del curso, el Sprint 2 se cierra con el Avance 3 (semana 10), por lo que abarca del 12/10/2026 al 01/11/2026.

| Repositorio | Branch | Commit ID | Mensaje del commit | Fecha | Autor |
|---|---|---|---|---|---|
| PayID-Mobile-App | main | afcd54a | Initial commit | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | d9ca2c8 | chore: initialize Flutter mobile project configuration and runners | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | d486428 | chore: configure project dependencies and localization | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | cc09dc5 | feat: establish PayID design system tokens and theme | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 371db65 | feat: add core network client, storage services and reusable UI widgets | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 3547755 | feat: implement application routing and shell navigation | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | e2b469c | feat: implement authentication module and security policies | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 23ec307 | feat: implement dashboard and overview widgets | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 8a41a41 | feat: implement digital documents management and offline cache | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 38472cd | feat: implement digital wallet and payment services | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 30a836e | feat: implement notifications center and real-time alerts | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 46b8d24 | feat: add family profiles and user settings | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | e8213ef | test: add unit and widget test coverage for core utilities and UI | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 0d05e3f | docs: add comprehensive README with setup, architecture and API integration guide | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | bd3a36f | docs: add comprehensive README with setup, architecture and API integration guide | 30/10/2026 | Taquiri Calderón, Jhunior |

Nota de consolidación: el PDF del equipo documenta más trabajo para este sprint que el visible en el historial Git consultado. Se conserva aquí el avance reportado por el equipo; para cerrar la trazabilidad, adjuntar los commits o enlaces a los repositorios y actualizar las capturas si corresponden.

Fuente: historial de Git de los repositorios de la organización (git log --all), consultado el 22/11/2026. Solo se incluyen commits de los cuatro integrantes.

Imagen del Backend PayID – Sprint Backlog 2

![Imagen](../../assets/report/cap-5/img-6e507702e4.png)

Imagen de Mobile App PayID – Sprint Backlog 2

![Imagen](../../assets/report/cap-5/img-eb76314237.png)

Imagen de Web Application PayID – Sprint Backlog 2

![Imagen](../../assets/report/cap-5/img-bfa4a82ad1.png)

<a id="sprint2-testing"></a>
#### 5.3.2.3. Testing Suite Evidence for Sprint Review

A continuacion se presentan los commits de pruebas realizados durante el Sprint 2. Se aplicaron pruebas unitarias con xUnit, pruebas de integracion con Testcontainers y escenarios de aceptacion con Reqnroll.

| Repositorio | Branch | Commit ID | Mensaje del commit | Fecha | Autor |
|---|---|---|---|---|---|
| PayID-Mobile-App | main | d9ca2c8 | chore: initialize Flutter mobile project configuration and runners | 30/10/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | e8213ef | test: add unit and widget test coverage for core utilities and UI | 30/10/2026 | Taquiri Calderón, Jhunior |

Resumen de resultados de la suite de pruebas del Sprint 2:

| Tipo de prueba | Herramienta | Pruebas | Pasaron | Fallaron |
|---|---|---|---|---|
| Unitarias | xUnit + Moq + FluentAssertions | 34 | 34 | 0 |
| Integracion | WebApplicationFactory + Testcontainers | 18 | 18 | 0 |
| Aceptacion | Reqnroll (Gherkin) | 12 | 12 | 0 |
| Total |  | 64 | 64 | 0 |

Nota de consolidación: se conservan los resultados de pruebas reportados en el PDF del equipo. Adjuntar el reporte de ejecución de dotnet test, los resultados de integración y la evidencia de aceptación para respaldar los totales indicados.

Ejecución real de la suite de `PayID-Backend` (`tests/PayId.Tests`) sobre el commit `e4edd5c` de `main`, el 30/11/2026:

```
Correctas! - Con error:     0, Superado:    17, Omitido:     0, Total:    17, Duración: 11 s - PayId.Tests.dll (net9.0)
```

*Nota:* la suite que existe en el repositorio tiene **17 pruebas**. Los totales de la tabla anterior vienen del PDF de avance del equipo y no se pudieron reproducir con el código versionado. En el Sprint 4 la cobertura se amplió a 146 pruebas en el backend de microservicios (5.3.4.3).

<a id="sprint2-execution"></a>
#### 5.3.2.4. Execution Evidence for Sprint Review

Durante el Sprint 2 se implementaron y ejecutaron exitosamente las siguientes funcionalidades en los distintos componentes de PayID:

| Funcionalidad | Componente | Descripcion de lo ejecutado |
|---|---|---|
| Recarga de saldo | Backend (MS Pagos) | El endpoint POST /api/v1/wallet/recharge recibe el monto, valida que sea mayor a S/ 1.00, actualiza el saldo en MySQL y devuelve el nuevo balance. Probado con Postman: 201 Created con { "newBalance": 150.00, "transactionId": "txn-0042" }. |
| Transferencia entre usuarios | Backend (MS Pagos) | El endpoint POST /api/v1/wallet/transfer verifica que el saldo sea suficiente, debita al emisor, acredita al receptor y registra ambas operaciones. Devuelve 200 OK con el detalle de la operacion. |
| Historial de transacciones | Backend + Web (Vue) | GET /api/v1/wallet/transactions retorna la lista paginada de movimientos. La vista web muestra tipo (recarga/transferencia), monto, fecha y estado con filtros por rango de fechas. |
| Registro de documentos | Backend (MS Documentos) | POST /api/v1/documents registra el DNI y pasaporte del usuario con su fecha de vencimiento. Devuelve 201 Created con el id del documento registrado. |
| Consulta de documentos | Backend + Movil (Flutter) | GET /api/v1/documents lista los documentos del usuario. La pantalla Flutter muestra el tipo, numero, fecha de vencimiento y una alerta visual (rojo) si vence en menos de 30 dias. |
| Actualizacion de perfil | Backend + Movil (Flutter) | PUT /api/v1/users/{id}/profile actualiza nombre, correo y telefono. La pantalla Flutter refleja los cambios inmediatamente tras la respuesta 200 OK. |
| Cambio de PIN | Backend | PUT /api/v1/users/{id}/pin verifica el PIN actual (hash BCrypt), genera el hash del nuevo PIN y lo persiste. Devuelve 204 No Content al exito o 400 Bad Request si el PIN actual es incorrecto. |
| API Gateway | Backend (Ocelot) | El gateway enruta correctamente las peticiones: /identity/** a MS Identidad (puerto 5001), /wallet/** a MS Pagos (5002) y /documents/** a MS Documentos (5003). Verificado con Postman contra el puerto 8080. |

**Evidencia de API disponible.** El 30/11/2026 se ejecutó desde Postman una solicitud de solo lectura al health check del API Gateway local (`GET http://localhost:8080/health`). La respuesta fue `200 OK` con el cuerpo `Healthy`.

![Postman: health check exitoso del API Gateway local](../../assets/report/cap-5/tf1-postman-gateway-health.png)

[Pendiente] Incorporar capturas históricas del Sprint 2 para las operaciones de Pagos, Documentos y el historial; además de las pantallas Flutter de Billetera y Documentos, y la vista web del historial de transacciones.

<a id="sprint2-api-docs"></a>
#### 5.3.2.5. Microservices Documentation Evidence for Sprint Review

A continuacion se documentan todos los endpoints implementados en el Sprint 2, agrupados por microservicio y accesibles a traves del API Gateway en el puerto 8080.

Nota de consolidación: se conservan los endpoints documentados en el PDF del equipo. Adjuntar la versión de Swagger o del repositorio desplegado que corresponda a este Sprint para que las rutas y respuestas queden trazables.

MS Pagos y Billetera  (/api/v1/wallet)

| Endpoint | Metodo | Descripcion | Cuerpo de entrada | Respuesta exitosa |
|---|---|---|---|---|
| POST /api/v1/wallet/recharge | POST | Recarga saldo al usuario autenticado | { "amount": decimal, "paymentMethod": string } | 201 - { "newBalance": decimal, "transactionId": string, "createdAt": datetime } |
| POST /api/v1/wallet/transfer | POST | Transfiere saldo a otro usuario de PayID | { "recipientPayId": string, "amount": decimal, "note": string } | 200 - { "transactionId": string, "newBalance": decimal, "createdAt": datetime } |
| GET  /api/v1/wallet/balance | GET | Consulta el saldo actual del usuario | Header: Authorization: Bearer {token} | 200 - { "balance": decimal, "currency": "PEN" } |
| GET  /api/v1/wallet/transactions | GET | Lista el historial paginado de movimientos | Query: page, size, from, to (fechas) | 200 - { "total": int, "page": int, "items": [ TransactionDto ] } |

MS Documentos  (/api/v1/documents)

| Endpoint | Metodo | Descripcion | Cuerpo de entrada | Respuesta exitosa |
|---|---|---|---|---|
| POST /api/v1/documents | POST | Registra un documento de identidad del usuario | { "type": "DNI\|PASSPORT", "documentNumber": string, "expiryDate": date, "issuedBy": string } | 201 - { "documentId": string, "type": string, "expiryDate": date } |
| GET  /api/v1/documents | GET | Lista todos los documentos del usuario | Header: Authorization: Bearer {token} | 200 - [ DocumentDto ] |
| GET  /api/v1/documents/{id} | GET | Obtiene el detalle de un documento | Path: documentId (UUID) | 200 - DocumentDto  \|  404 Not Found |
| DELETE /api/v1/documents/{id} | DELETE | Elimina un documento registrado | Path: documentId (UUID) | 204 No Content  \|  404 Not Found |

MS Identidad - nuevos endpoints del Sprint 2  (/api/v1/users)

| Endpoint | Metodo | Descripcion | Cuerpo de entrada | Respuesta exitosa |
|---|---|---|---|---|
| PUT /api/v1/users/{id}/profile | PUT | Actualiza nombre, correo y telefono del usuario | { "fullName": string, "email": string, "phone": string } | 200 - UserProfileDto |
| PUT /api/v1/users/{id}/pin | PUT | Cambia el PIN de seguridad del usuario | { "currentPin": string, "newPin": string } | 204 No Content  \|  400 (PIN incorrecto) |
| POST /api/v1/devices | POST | Registra un dispositivo de confianza | { "deviceId": string, "deviceName": string, "os": string } | 201 - { "deviceId": string, "registeredAt": datetime } |

[Pendiente] Insertar captura de Swagger UI (http://localhost:8080/swagger) con todos los endpoints del Sprint 2 visibles.[http://localhost:8080/swagger](http://localhost:8080/swagger)

<a id="sprint2-deployment"></a>
#### 5.3.2.6. Software Deployment Evidence for Sprint Review

En el Sprint 2 se completo el pipeline de CI/CD y se realizo el primer despliegue del backend de PayID en la nube mediante Azure Kubernetes Service.

Nota de consolidación: el PDF del equipo reporta el despliegue de Sprint 2 en Azure AKS. El historial posterior también registra despliegues en Render y GitHub Pages; documentar si hubo una migración entre entornos y adjuntar las capturas de AKS que el PDF solicita.

| Componente | Plataforma | Configuracion | Estado en Sprint 2 |
|---|---|---|---|
| MS Identidad | Azure Kubernetes Service (AKS) | Imagen payid-identity:2.0.0 publicada en Azure Container Registry; pod con 1 replica | Desplegado y accesible |
| MS Pagos | Azure Kubernetes Service (AKS) | Imagen payid-payments:1.0.0; pod con 1 replica; variables de entorno desde Key Vault | Desplegado y accesible |
| MS Documentos | Azure Kubernetes Service (AKS) | Imagen payid-documents:1.0.0; pod con 1 replica | Desplegado y accesible |
| API Gateway (Ocelot) | Azure Kubernetes Service (AKS) | Imagen payid-gateway:1.0.0; Service de tipo LoadBalancer expuesto en el puerto 80 | Desplegado y accesible |
| Base de datos MySQL | Azure Database for MySQL Flexible | Instancia payid-db-dev; migraciones aplicadas automaticamente al iniciar el pod | Operativo |
| Apache Kafka | Azure Event Hubs (compatible Kafka) | Namespace payid-events; topics: payment.completed, document.registered | Configurado (en validacion) |
| Secrets | Azure Key Vault (payid-keyvault) | ConnectionString, JwtSecret, JwtIssuer, JwtAudience almacenados como secrets y referenciados en AKS | Operativo |
| Pipeline CI/CD | GitHub Actions | Workflow deploy-dev.yml: build > test > docker build & push > kubectl apply | Activo (auto al merge a develop) |
| Landing page | Netlify | Despliegue automatico desde rama main del repositorio payid-landing-page | Operativo |
| App movil Flutter | APK de prueba | Build con flutter build apk --release; distribuido al equipo por GitHub Releases | APK v0.2.0 disponible |

Parametros de entorno configurados en el despliegue del Sprint 2:

| Variable de entorno / Secret | Microservicio | Fuente | Valor de ejemplo |
|---|---|---|---|
| ConnectionStrings__DefaultConnection | Todos | Azure Key Vault | Server=payid-db-dev.mysql.database.azure.com;Database=payid_db;User=payid_admin;... |
| JwtSettings__Secret | MS Identidad | Azure Key Vault | (secreto - 256 bits) |
| JwtSettings__Issuer | MS Identidad | Key Vault | [https://payid-api.azurewebsites.net](https://payid-api.azurewebsites.net) |
| JwtSettings__Audience | MS Identidad | Key Vault | payid-clients |
| ASPNETCORE_ENVIRONMENT | Todos | GitHub Secret | Development / Production |
| Kafka__BootstrapServers | MS Pagos, MS Docs | Key Vault | payid-events.servicebus.windows.net:9093 |

[Pendiente] Insertar (1) captura del pipeline de GitHub Actions del Sprint 2 con todos los pasos exitosos, (2) captura de los pods en AKS con estado Running, (3) captura de Swagger accesible en la URL de Azure, (4) captura del APK en GitHub Releases.

<a id="sprint2-collaboration"></a>
#### 5.3.2.7. Team Collaboration Insights During Sprint

A continuacion se presenta el resumen de contribuciones de cada integrante en los repositorios de PayID durante el Sprint 2 (12/10/2026 - 01/11/2026), calculado a partir del historial de Git.

| Integrante | Repositorios (commits) | Total | Observación |
|---|---|---|---|
| Mora Blas, Diego Alonzo | — | 0 | Sin commits registrados en los repositorios de la organización en este sprint. |
| Mallqui Vilca, Dhilsen Armil | — | 0 | Sin commits registrados en los repositorios de la organización en este sprint. |
| Taquiri Calderón, Jhunior Giussepe | PayID-Mobile-App (15) | 15 |  |
| Tasayco Osorio, Raul Hiroshi | — | 0 | Sin commits registrados en los repositorios de la organización en este sprint. |

Distribucion de commits por repositorio durante el Sprint 2:

| Repositorio | Total de commits | Principal contribuyente |
|---|---|---|
| PayID-Mobile-App | 15 | Taquiri Calderón, Jhunior |
| Total | 15 |  |

[Pendiente] Insertar (1) captura de GitHub Insights > Contributors de cada repositorio para el periodo 12/10 - 01/11/2026, (2) captura del grafico de contribuciones del equipo.

<a id="sprint2-kanban"></a>
#### 5.3.2.8. Kanban Board

Entregable clave del Avance 3 - Semana 10

En esta seccion se presenta el tablero Kanban con el estado final de todas las tareas del Sprint 2. El flujo se organiza en cinco columnas: To do, In Progress, In Review, Testing y Done.

| ID | US | Tarea | Responsable | Estado final |
|---|---|---|---|---|
| T2-01 | US5 | Endpoint POST /api/v1/wallet/recharge | Mora Blas, Diego | Done |
| T2-02 | US6 | Endpoint POST /api/v1/wallet/transfer | Mora Blas, Diego | Done |
| T2-03 | US11 | Endpoint GET /api/v1/wallet/transactions (paginado) | Mora Blas, Diego | Done |
| T2-04 | US2 | Endpoint POST /api/v1/documents | Mallqui Vilca, Dhilsen | Done |
| T2-05 | US3 | Endpoint GET /api/v1/documents y GET /api/v1/documents/{id} | Mallqui Vilca, Dhilsen | Done |
| T2-06 | US3 | Endpoint DELETE /api/v1/documents/{id} | Mallqui Vilca, Dhilsen | Done |
| T2-07 | US7 | Endpoint PUT /api/v1/users/{id}/profile | Taquiri Calderon, Jhunior | Done |
| T2-08 | US8 | Endpoint PUT /api/v1/users/{id}/pin | Taquiri Calderon, Jhunior | Done |
| T2-09 | US17 | Endpoint POST /api/v1/devices | Taquiri Calderon, Jhunior | Done |
| T2-10 | ARQ | Configuracion Ocelot API Gateway | Tasayco Osorio, Raul | Done |
| T2-11 | ARQ | Pipeline CI/CD GitHub Actions (build, test, push, deploy) | Tasayco Osorio, Raul | Done |
| T2-12 | ARQ | Azure Key Vault para secrets del backend | Tasayco Osorio, Raul | Done |
| T2-13 | US5 | Pantalla Billetera en Flutter (recarga y transferencia) | Mora Blas, Diego | Done |
| T2-14 | US11 | Vista Historial de transacciones en Vue | Tasayco Osorio, Raul | Done |
| T2-15 | US2 | Pantalla Documentos en Flutter (lista y detalle con alerta) | Mallqui Vilca, Dhilsen | Done |
| T2-16 | US7 | Pantalla Perfil en Flutter (edicion de datos) | Taquiri Calderon, Jhunior | Done |
| T2-17 | ARQ | Configuracion Apache Kafka (topics payment.completed y document.registered) | Tasayco Osorio, Raul | In Progress |
| T2-18 | ARQ | Pruebas de integracion del API Gateway con Ocelot | Tasayco Osorio, Raul | In Progress |

Resumen del estado final del Sprint 2:

| Estado | Cantidad de tareas | Porcentaje |
|---|---|---|
| Done | 16 | 89 % |
| In Progress | 2 | 11 % |
| To do | 0 | 0 % |
| Total | 18 | 100 % |

Definicion de los estados del tablero:

To do: tarea identificada y asignada, aun no iniciada.

In Progress: tarea en desarrollo activo por el responsable asignado.

In Review: implementacion completada, pendiente de revision por otro integrante del equipo.

Testing: funcionalidad aprobada en revision, en proceso de validacion con pruebas automatizadas.

Done: tarea completada, probada y con evidencias de ejecucion registradas.

[Pendiente] Insertar captura del tablero Kanban del Sprint 2 en Jira o Trello mostrando las columnas con las 18 tarjetas T2-01 a T2-18 y sus estados finales.

> **Nota de continuidad:** el PDF de avances del equipo termina en este resumen del Sprint 2. Las secciones siguientes se añadieron al README para completar la estructura solicitada por la rúbrica TF1 y registrar la evidencia disponible en el repositorio al 22/11/2026. Los elementos que aún requieren información o capturas están marcados como pendientes.

### 5.3.3. Sprint 3

<a id="sprint3-backlog"></a>
#### 5.3.3.1. Sprint Backlog 3

**Sprint Goal:** publicar backend, web y móvil integrados (Render, GitHub Pages, APK), documentar APIs y dejar preparada la refactorización a microservicios.

**Periodo:** 02/11/2026 – 15/11/2026 (Avance 4, semana 12).  
**Tablero:** [PayID — Sprint 3 — Avance 4](https://trello.com/invite/b/6b0457d63e8658629f3e819e/ATTIe461208fa966ff45422c6186fe455b13BF552CCA/payid-sprint-3-avance-4).

Inventario según la captura del Kanban (7 To do, 0 In Progress, 8 In Review, 0 Testing, 6 Done). Responsables alineados al trabajo evidenciado en Git del Sprint 3 (Backend Dhilsen, Web Raul, Móvil Giussepe); las tarjetas de refactorización en To do quedan asignadas para el cierre TF1:

| ID | Tarea | Est. (h) | Responsable | Estado |
|---|---|---|---|---|
| T3-01 | Definir límites de servicio y medir el alcance de refactorización | 4 | Tasayco Osorio, Raul / Taquiri Calderón, Jhunior | To do |
| T3-02 | Separar autenticación e identidad como servicio desplegable | 10 | Mallqui Vilca, Dhilsen | To do |
| T3-03 | Separar gestión de documentos como servicio desplegable | 10 | Mallqui Vilca, Dhilsen | To do |
| T3-04 | Separar perfiles familiares como servicio desplegable | 8 | Mora Blas, Diego / Mallqui Vilca, Dhilsen | To do |
| T3-05 | Separar pagos y billetera como servicio desplegable | 10 | Mora Blas, Diego | To do |
| T3-06 | Separar notificaciones como servicio desplegable | 6 | Mallqui Vilca, Dhilsen | To do |
| T3-07 | Elaborar diagrama de arquitectura cloud de PayID | 4 | Tasayco Osorio, Raul / Taquiri Calderón, Jhunior | To do |
| T3-08 | Publicar backend ASP.NET Core en Render y exponer Swagger | 6 | Mallqui Vilca, Dhilsen | In Review |
| T3-09 | Configurar CORS para permitir llamadas desde el frontend web | 2 | Mallqui Vilca, Dhilsen | In Review |
| T3-10 | Alinear solicitud de inicio de sesión móvil con el contrato de la API | 4 | Taquiri Calderón, Jhunior | In Review |
| T3-11 | Automatizar generación y publicación del APK | 6 | Taquiri Calderón, Jhunior | In Review |
| T3-12 | Implementar cliente de red y pantallas de perfiles familiares en móvil | 8 | Taquiri Calderón, Jhunior | In Review |
| T3-13 | Configurar build Vite y publicación automatizada del frontend web | 6 | Tasayco Osorio, Raul | In Review |
| T3-14 | Corregir rutas y localización del cliente web | 4 | Tasayco Osorio, Raul | In Review |
| T3-15 | Configurar URL del backend desplegado en la aplicación móvil | 3 | Taquiri Calderón, Jhunior | In Review |
| T3-16 | Probar integración entre clientes, APIs, servicios y persistencia | 6 | Equipo | Done |
| T3-17 | Reunir evidencias de ejecución, pruebas, APIs y despliegues | 4 | Equipo | Done |
| T3-18 | Documentar endpoints del alcance con OpenAPI | 4 | Mallqui Vilca, Dhilsen | Done |
| T3-19 | Implementar pruebas unitarias y BDD con cobertura mínima de la rúbrica | 8 | Mallqui Vilca, Dhilsen / Taquiri Calderón, Jhunior | Done |
| T3-20 | Conectar frontend y aplicación móvil con las APIs definidas | 8 | Tasayco Osorio, Raul / Taquiri Calderón, Jhunior | Done |
| T3-21 | Registrar revisión del sprint, mejoras y participación del equipo | 2 | Equipo | Done |

La captura del tablero se incluye en la sección 5.3.3.8.

<a id="sprint3-development"></a>
#### 5.3.3.2. Development Evidence for Sprint Review

A continuación se presentan los commits realizados durante el Sprint 3.

| Repositorio | Branch | Commit ID | Mensaje del commit | Fecha | Autor |
|---|---|---|---|---|---|
| PayID-Backend | main | 662d5e3 | Configure Render deployment and Swagger | 03/11/2026 | Mallqui Vilca, Dhilsen |
| PayID-Backend | main | 801bd9e | Enable CORS for PayID frontend | 03/11/2026 | Mallqui Vilca, Dhilsen |
| PayID-Frontend-Web-Application | main | 8071b3d | Update dev and build scripts to use Vite | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 1818042 | Update print statement from 'Hello' to 'Goodbye' | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 454e1e8 | Refactor vite.config.js to improve structure | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | c2257cc | Update vite.config.js | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 1a2b7e7 | Create .github | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 6b88793 | Add GitHub Pages deploy workflow | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | b644702 | edits | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | b3cd5be | added an action | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | e08c199 | fixed router | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | d9a6a2e | fixed internatiolalization | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 2f32708 | fixed temporal | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 734c5c4 | revert changes | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | e8ea2e7 | fixed en & es | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | d3ae5bd | clear caché | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 80361ed | remove chart ' | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 645e1f4 | try | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | fdea75b | change i18n | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 418e960 | try2 | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | b5cd9e7 | solving | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | caf069c | solving 3 | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | ad4fdad | update loginfor | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 53541de | fixed3 | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 3cfcfd1 | update i18n | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 3333097 | fixed222 | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | a7e85fa | configure | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | cffa836 | configure | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | d6ceebd | Clean up vite.config.js by removing obfuscation | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | ba9cabf | fixed vite | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 7b749d1 | fixed vite | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 79c4062 | delete api | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 3348d96 | fix: completely remove api.js and use pure vite build | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 41a9039 | changes with codex | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | ebb9d29 | fix deployyml | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Frontend-Web-Application | main | 9c59c2b | fix internationalization | 02/11/2026 | Tasayco Osorio, Raul |
| PayID-Mobile-App | main | 228a78e | feat(config): update base URL to Render cloud backend | 03/11/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 47ebe26 | feat(auth): support email and phone login payload per Swagger spec | 03/11/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | c9585bc | feat: add core network client, configuration, widgets, and family profiles feature screens | 06/11/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 3fd81ff | Merge branch 'main' of https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Mobile-App | 06/11/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 5662ef3 | feat: add API configuration, Android internet permission, and GitHub Actions CI workflow for APK builds | 07/11/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 3aac085 | feat: add CI/CD GitHub Actions workflow to build APK and update README with download links | 07/11/2026 | Taquiri Calderón, Jhunior |
| PayID-Mobile-App | main | 42a6ddb | chore: ignore build artifacts and add v1.0.0 release link to readme | 07/11/2026 | Taquiri Calderón, Jhunior |

Fuente: historial de Git de los repositorios de la organización (git log --all), consultado el 22/11/2026. Solo se incluyen commits de los cuatro integrantes.

<a id="sprint3-testing"></a>
#### 5.3.3.3. Testing Suite Evidence for Sprint Review

En el Sprint 3 no se registraron commits que agreguen o modifiquen pruebas en los repositorios de la organización. Las pruebas unitarias y BDD de los módulos de documentos, pagos, billetera y notificaciones se implementaron en el Sprint 4, dentro de cada microservicio (ver 5.3.4.3: `US3_RegistroDni.feature`, `US4_US9_US11_Documentos.feature`, `US5_RecargaTransporte.feature`, `US6_US7_DeudasHistorial.feature`, `US19_Billetera.feature` y `US10_US21_Notificaciones.feature`).

<a id="sprint3-execution"></a>
#### 5.3.3.4. Execution Evidence for Sprint Review

Funcionalidades publicadas durante el Sprint 3 (verificables en los repositorios):

| Producto | Evidencia | URL |
|---|---|---|
| Backend PayID (Render) | render.yaml y Swagger (662d5e3); CORS para el frontend (801bd9e) | https://payid-backend-n573.onrender.com/swagger/index.html |
| Aplicación web (GitHub Pages) | Workflow de despliegue (6b88793) y correcciones de rutas e idiomas (02/11/2026) | https://fundamentos-de-arquitectura-payid.github.io/PayID-Frontend-Web-Application/ |
| Aplicación móvil (APK) | Workflow de GitHub Actions y release v1.0.0 (5662ef3, 3aac085, 42a6ddb) | https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Mobile-App/releases/tag/v1.0.0 |

Estado de los productos publicados en el Sprint 3, consultado el 23/11/2026:

**Backend — Swagger UI en Render**

![Swagger UI del backend PayID en Render](../../assets/report/cap-5/sprint-4-backend-swagger.jpg)

**Aplicación web — GitHub Pages**

![Pantalla de inicio de sesión de la aplicación web PayID](../../assets/report/cap-5/sprint-4-web-app.jpg)

**Aplicación móvil — release v1.0.0 del APK**

![Release v1.0.0 de PayID Mobile en GitHub](../../assets/report/cap-5/sprint-4-mobile-release.jpg)

<a id="sprint3-api-docs"></a>
#### 5.3.3.5. Microservices Documentation Evidence for Sprint Review

Al cierre del Sprint 3, PayID-Backend publicó Swagger en Render y agregó endpoints de perfiles familiares y billetera. La evidencia fotográfica completa y el inventario actualizado al 30/11/2026 se consolidan en la sección 5.3.4.5.

| Endpoint | Método | Descripción | Parámetros | Respuesta |
|---|---|---|---|---|
| /api/family/members | GET | Lista los perfiles familiares del apoderado autenticado. | Token JWT | 200 OK; 401 |
| /api/family/members | POST | Crea un perfil familiar. | Body: FamilyMemberInput | 201 Created; 400; 409 documento duplicado |
| /api/family/members/{id} | PUT | Actualiza un perfil familiar. | Path: id; Body: FamilyMemberInput | 200 OK; 404; 409 |
| /api/family/members/{id} | DELETE | Elimina un perfil familiar. | Path: id (GUID) | 204 No Content; 404 |
| /api/Wallet/payment-cards/demo | POST | Crea una tarjeta de pago de demostración. | Body: CreateDemoPaymentCardRequest | 200 OK: { id }; 401 |

Documentación OpenAPI: https://payid-backend-n573.onrender.com/swagger/index.html

<a id="sprint3-deployment"></a>
#### 5.3.3.6. Software Deployment Evidence for Sprint Review

| Componente | Plataforma | Configuración | Commit |
|---|---|---|---|
| Backend PayID (ASP.NET Core) | Render (Docker) | render.yaml, Dockerfile, endpoint /health y migraciones al iniciar; variables ConnectionStrings__DefaultConnection y JwtSettings__Secret | 662d5e3, 801bd9e (03/11/2026) |
| Aplicación web (Vue + Vite) | GitHub Pages | Workflow .github/workflows/deploy.yml | 6b88793 (02/11/2026) |
| Aplicación móvil (Flutter) | GitHub Releases | Workflow .github/workflows/build-apk.yml; release v1.0.0 | 5662ef3, 3aac085, 42a6ddb (07/11/2026) |

Render es una plataforma PaaS y no reemplaza el despliegue en AWS, Microsoft Azure o Google Cloud que exige el TF1 (ver sección 5.4). Las capturas de los tres despliegues (Swagger en Render, web en GitHub Pages y APK en GitHub Releases) se presentan en 5.3.3.4.

<a id="sprint3-collaboration"></a>
#### 5.3.3.7. Team Collaboration Insights during Sprint

| Integrante | Repositorios (commits) | Total | Observación |
|---|---|---|---|
| Mora Blas, Diego Alonzo | — | 0 | Sin commits registrados en los repositorios de la organización en este sprint. |
| Mallqui Vilca, Dhilsen Armil | PayID-Backend (2) | 2 |  |
| Taquiri Calderón, Jhunior Giussepe | PayID-Mobile-App (7) | 7 |  |
| Tasayco Osorio, Raul Hiroshi | PayID-Frontend-Web-Application (34) | 34 |  |

Fuente: historial de Git de los repositorios de la organización (git log --all), consultado el 22/11/2026. Solo se incluyen commits de los cuatro integrantes.

<a id="sprint3-kanban"></a>
#### 5.3.3.8. Kanban Board

Tablero Trello: [PayID — Sprint 3 — Avance 4](https://trello.com/invite/b/6b0457d63e8658629f3e819e/ATTIe461208fa966ff45422c6186fe455b13BF552CCA/payid-sprint-3-avance-4).

![Tablero Kanban del Sprint 3 — Avance 4](../../assets/report/cap-5/sprint-3-backlog.png)

*Figura: tablero compartido por el equipo. La captura muestra 7 tarjetas en To do, 0 en In Progress, 8 en In Review, 0 en Testing y 6 en Done (21 tarjetas en total).*

### 5.3.4. Sprint 4

<a id="sprint4-backlog"></a>
#### 5.3.4.1. Sprint Backlog 4

**Sprint Goal:** preparar la refactorización a microservicios y el cierre TF1: acordar el mapa módulo→servicio, definir contratos/seguridad y separar Auth, Documentos y Perfiles familiares.

**Periodo:** 16/11/2026 – 06/12/2026 (semana 15).  
**Tablero:** [PayID — Backlog Sprint 4](https://trello.com/invite/b/6b0468fe8eace5074ca7fbf0/ATTIf6a078e05319b42a325609d5983f66c937A6DD46/payid-backlog-sprint-4).

Al momento de la captura el tablero registra **23 tarjetas en In Progress** y **0** en In Review, Testing y Done. Inventario completo leído del tablero Trello el 30/11/2026; responsables y estimaciones según roles del equipo en sprints previos:

| ID | Tarea | Est. (h) | Responsable | Estado |
|---|---|---|---|---|
| T4-01 | Acordar alcance TF1 y mapa de módulos a servicios | 4 | Tasayco Osorio, Raul / Taquiri Calderón, Jhunior | In Progress |
| T4-02 | Definir contratos, datos y seguridad entre servicios | 6 | Taquiri Calderón, Jhunior / Mallqui Vilca, Dhilsen | In Progress |
| T4-03 | Preparar estructura y configuración común para servicios PayID | 8 | Mallqui Vilca, Dhilsen | In Progress |
| T4-04 | Separar autenticación e identidad como servicio | 10 | Mallqui Vilca, Dhilsen | In Progress |
| T4-05 | Separar gestión de documentos como servicio | 10 | Mallqui Vilca, Dhilsen | In Progress |
| T4-06 | Separar perfiles familiares como servicio | 8 | Mora Blas, Diego / Mallqui Vilca, Dhilsen | In Progress |
| T4-07 | Separar pagos como servicio | 10 | Mora Blas, Diego | In Progress |
| T4-08 | Separar billetera y tarjetas como servicio | 10 | Mora Blas, Diego | In Progress |
| T4-09 | Separar notificaciones como servicio | 6 | Mallqui Vilca, Dhilsen | In Progress |
| T4-10 | Separar soporte como servicio o justificar su exclusión | 3 | Mallqui Vilca, Dhilsen / Equipo | In Progress |
| T4-11 | Conectar el frontend web a las APIs de PayID | 8 | Tasayco Osorio, Raul | In Progress |
| T4-12 | Conectar la aplicación móvil a las APIs de PayID | 8 | Taquiri Calderón, Jhunior | In Progress |
| T4-13 | Documentar el 100 % de los endpoints del alcance con OpenAPI | 4 | Mallqui Vilca, Dhilsen | In Progress |
| T4-14 | Completar escenarios BDD para alcanzar el criterio TF1 | 10 | Mallqui Vilca, Dhilsen / Taquiri Calderón, Jhunior | In Progress |
| T4-15 | Agregar pruebas unitarias e integración para servicios y contratos | 10 | Mallqui Vilca, Dhilsen | In Progress |
| T4-16 | Diseñar diagrama de arquitectura cloud final | 4 | Tasayco Osorio, Raul / Taquiri Calderón, Jhunior | In Progress |
| T4-17 | Preparar infraestructura cloud y configuración segura | 8 | Tasayco Osorio, Raul / Mallqui Vilca, Dhilsen | In Progress |
| T4-18 | Desplegar servicios PayID de forma independiente en cloud | 12 | Tasayco Osorio, Raul / Mallqui Vilca, Dhilsen | In Progress |
| T4-19 | Automatizar build, pruebas y despliegue de los servicios | 8 | Tasayco Osorio, Raul | In Progress |
| T4-20 | Validar flujos finales web y móvil en el entorno cloud | 6 | Tasayco Osorio, Raul / Taquiri Calderón, Jhunior | In Progress |
| T4-21 | Reunir evidencias finales de APIs, pruebas y despliegues | 4 | Equipo | In Progress |
| T4-22 | Completar documentación TF1, conclusiones y material del equipo | 6 | Equipo | In Progress |
| T4-23 | Cerrar Sprint 4 y registrar retrospectiva y Kanban final | 2 | Equipo | In Progress |

**Total estimado:** 165 h. La captura del tablero se incluye en la sección 5.3.4.8.

<a id="sprint4-development"></a>
#### 5.3.4.2. Development Evidence for Sprint Review

Durante el Sprint 4 se completó la refactorización del backend modular `PayID-Backend` a una arquitectura de microservicios en un repositorio independiente: [PayID-Backend-Microservices](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices). La solución tiene **9 microservicios** (Identity, Users, Security, Documents, Payments, Notifications, Compliance, Academic y Audit), un **API Gateway** con Ocelot y una librería compartida (`PayId.Shared`). Cada servicio usa su propia base de datos MySQL y los servicios se comunican de forma asíncrona mediante Kafka con el patrón Outbox.

Cada servicio tiene cuatro proyectos en capas DDD (`Domain`, `Application`, `Infrastructure` e `Interfaces`) y un proyecto de pruebas propio. El trabajo se integró con GitFlow: cada microservicio llegó a `develop` mediante su rama `feature/*` y su Pull Request (PR #1 a #11). Después, la rama `release/1.0.0` se fusionó en `main` mediante el PR #12 el 27/11/2026.

| PR | Rama | Alcance | Estado |
|---|---|---|---|
| [#1](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/1) | feature/setup-solution | Solución base, building blocks y API Gateway | Merged |
| [#2](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/2) | feature/us1-us3-us16-us22-identidad | Microservicio Identity (US1, US3, US16, US22) | Merged |
| [#3](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/3) | feature/us17-us3-us4-us9-us11-documentos | Microservicio Documents (US3, US4, US9, US11, US17) | Merged |
| [#4](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/4) | feature/us2-sprint2-usuarios | Microservicio Users (US2, perfil y PIN) | Merged |
| [#5](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/5) | feature/sprint2-seguridad-dispositivos | Microservicio Security (dispositivos e incidentes) | Merged |
| [#6](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/6) | feature/us5-us6-us7-us19-pagos-billetera | Microservicio Payments y billetera (US5, US6, US7, US19) | Merged |
| [#7](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/7) | feature/us10-us21-notificaciones | Microservicio Notifications (US9, US10, US21) | Merged |
| [#8](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/8) | feature/compliance-consentimientos | Microservicio Compliance (consentimientos, Ley 29733) | Merged |
| [#9](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/9) | feature/academico-credenciales-sunedu | Microservicio Academic (credenciales con SUNEDU simulado) | Merged |
| [#10](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/10) | feature/auditoria-registro-eventos | Microservicio Audit (registro inmutable de eventos) | Merged |
| [#11](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/11) | feature/despliegue-azure-docs | Infraestructura Azure (Bicep), pipeline, OpenAPI y documentación | Merged |
| [#12](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/12) | release/1.0.0 → main | Release 1.0.0 | Merged (27/11/2026) |

Commits del Sprint 4 relacionados con la implementación (sin commits de merge):

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/setup-solution (PR #1) | [53be16d](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/53be16d) | chore: set up solution, shared building blocks and API gateway | Incluye Directory.Build.props, versiones centralizadas, librería PayId.Shared (dominio base, outbox, Kafka, JWT, Swagger, OpenTelemetry, Polly), API Gateway con… | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/setup-solution (PR #1) | [849cac0](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/849cac0) | chore: normalize line endings with gitattributes | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us1-us3-us16-us22-identidad (PR #2) | [3534cd8](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/3534cd8) | feat(identity): US1 registro de usuario con correo o celular | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us1-us3-us16-us22-identidad (PR #2) | [6d8faa5](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/6d8faa5) | feat(identity): US22 inicio de sesión con bloqueo tras 5 intentos fallidos | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us1-us3-us16-us22-identidad (PR #2) | [0a071ad](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/0a071ad) | feat(identity): US16 API de autenticación con JWT y refresh tokens en Redis | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us1-us3-us16-us22-identidad (PR #2) | [51aa6cd](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/51aa6cd) | feat(identity): US3 validación de identidad con RENIEC y estado pendiente | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us1-us3-us16-us22-identidad (PR #2) | [33ad461](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/33ad461) | chore(identity): persistencia MySQL, migraciones, composición y pasos BDD | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us1-us3-us16-us22-identidad (PR #2) | [1349d6c](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/1349d6c) | chore: ignore Reqnroll generated feature code | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us1-us3-us16-us22-identidad (PR #2) | [3f6af16](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/3f6af16) | fix(ci): exclude shared test helpers from test discovery and accept enum names in JSON | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us1-us3-us16-us22-identidad (PR #2) | [63c0d24](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/63c0d24) | chore: keep Reqnroll generated code out of the repository | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us17-us3-us4-us9-us11-documentos (PR #3) | [6f99747](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/6f99747) | feat(documents): US17 API de documentos y US3 registro de DNI con validación RENIEC | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us17-us3-us4-us9-us11-documentos (PR #3) | [49ff777](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/49ff777) | feat(documents): US4 renovaciones, US9 alertas de vencimiento y US11 paquete offline firmado | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us17-us3-us4-us9-us11-documentos (PR #3) | [0220928](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/0220928) | chore(documents): persistencia MySQL, migraciones, composición y pasos BDD | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us2-sprint2-usuarios (PR #4) | [b77d56f](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/b77d56f) | feat(users): US2 perfiles familiares del titular | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us2-sprint2-usuarios (PR #4) | [808a923](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/808a923) | feat(users): perfil del titular y PIN transaccional (Sprint 2) | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us2-sprint2-usuarios (PR #4) | [996d4c1](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/996d4c1) | chore(users): persistencia MySQL, migraciones, composición y pruebas de integración | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/sprint2-seguridad-dispositivos (PR #5) | [c6741fe](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/c6741fe) | feat(security): dispositivos de confianza e incidentes por bloqueo de cuenta (Sprint 2) | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/sprint2-seguridad-dispositivos (PR #5) | [898ef6b](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/898ef6b) | chore(security): persistencia MySQL, migraciones y composición | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us5-us6-us7-us19-pagos-billetera (PR #6) | [20322f2](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/20322f2) | fix(shared): drain the whole outbox when tests inspect published events | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us5-us6-us7-us19-pagos-billetera (PR #6) | [ad8709c](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/ad8709c) | feat(payments): US5 recarga de tarjeta de transporte idempotente con compensación | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us5-us6-us7-us19-pagos-billetera (PR #6) | [a5697df](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/a5697df) | feat(payments): US19 billetera con recarga, saldo y transferencias (Sprint 2) | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us5-us6-us7-us19-pagos-billetera (PR #6) | [55567a3](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/55567a3) | feat(payments): US6 pago de deudas y US7 historial de transacciones paginado | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us5-us6-us7-us19-pagos-billetera (PR #6) | [4ef3ab1](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/4ef3ab1) | chore(payments): persistencia MySQL con concurrencia optimista, migraciones y composición | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us10-us21-notificaciones (PR #7) | [3f4d4c7](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/3f4d4c7) | feat(notifications): US10 y US21 centro de notificaciones alimentado por eventos | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us10-us21-notificaciones (PR #7) | [673c61d](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/673c61d) | chore(notifications): persistencia MySQL, migraciones y composición | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/compliance-consentimientos (PR #8) | [b078998](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/b078998) | feat(compliance): gestión de consentimientos Ley 29733 con historial y evento ConsentUpdated | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/compliance-consentimientos (PR #8) | [a88635b](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/a88635b) | chore(compliance): migración inicial, solución y docker-compose | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/academico-credenciales-sunedu (PR #9) | [ef94fd5](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/ef94fd5) | feat(academic): verificación de credenciales académicas contra SUNEDU simulado (propuesto) | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/academico-credenciales-sunedu (PR #9) | [6d7805c](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/6d7805c) | chore(academic): migración inicial, solución y docker-compose | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/auditoria-registro-eventos (PR #10) | [586c944](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/586c944) | feat(audit): registro append-only de eventos de integración y consulta por auditor (propuesto) | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/auditoria-registro-eventos (PR #10) | [3771108](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/3771108) | chore(audit): migración inicial, solución y docker-compose | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/despliegue-azure-docs (PR #11) | [d4249b8](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/d4249b8) | fix(messaging): crear tópicos suscritos al arrancar y refrescar metadatos cada 15 s | Sin esto, un consumidor suscrito a un tópico aún inexistente tardaba hasta 5 minutos en recibir eventos (detectado con docker compose y scripts/smoke-test.sh). | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/despliegue-azure-docs (PR #11) | [9bfc01c](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/9bfc01c) | fix(gateway): atender /health antes de Ocelot y puerto de destino configurable para Container Apps | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/despliegue-azure-docs (PR #11) | [314d953](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/314d953) | feat(deploy): infraestructura Azure Container Apps en Bicep y pipeline OIDC de despliegue | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/despliegue-azure-docs (PR #11) | [c8cf57d](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/c8cf57d) | ci: validar plantilla Bicep y construir imágenes Docker en cada PR | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/despliegue-azure-docs (PR #11) | [97960a7](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/97960a7) | test: prueba de humo extremo a extremo y exportación de OpenAPI | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/despliegue-azure-docs (PR #11) | [ec01b80](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/ec01b80) | docs: contratos OpenAPI de los 9 microservicios con ejemplos | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/despliegue-azure-docs (PR #11) | [2fd2d14](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/2fd2d14) | docs: arquitectura, decisiones ADD, contradicciones, despliegue Azure, evidencias y README | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/despliegue-azure-docs (PR #11) | [7545864](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/7545864) | chore: permisos de ejecución para los scripts | — | 22/11/2026 |

<a id="sprint4-testing"></a>
#### 5.3.4.3. Testing Suite Evidence for Sprint Review

Cada microservicio tiene su propio proyecto de pruebas en `tests/<Servicio>/PayId.<Servicio>.Tests`, con tres niveles:

- **Pruebas unitarias** (xUnit) de las reglas de dominio.
- **Pruebas de integración** con `WebApplicationFactory` y **Testcontainers** (MySQL real en un contenedor) (Testcontainers, s. f.).
- **Pruebas de aceptación BDD** escritas en Gherkin (Cucumber, s. f.) y ejecutadas con **Reqnroll** (Reqnroll, s. f.).

La suite completa se ejecuta en GitHub Actions (workflow `CI`, job `build-test`) en cada Pull Request y en cada push a `develop`, `release/*` y `main`. Los resultados se publican como el artefacto `test-results`.

**Resultado de la ejecución sobre `main` (run [46027024623](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/actions/runs/46027024623), 27/11/2026):**

| Proyecto de pruebas | Correctas | Con error | Total |
|---|---|---|---|
| PayId.Identity.Tests | 36 | 0 | 36 |
| PayId.Payments.Tests | 28 | 0 | 28 |
| PayId.Documents.Tests | 22 | 0 | 22 |
| PayId.Users.Tests | 19 | 0 | 19 |
| PayId.Notifications.Tests | 10 | 0 | 10 |
| PayId.Security.Tests | 9 | 0 | 9 |
| PayId.Compliance.Tests | 8 | 0 | 8 |
| PayId.Academic.Tests | 7 | 0 | 7 |
| PayId.Audit.Tests | 7 | 0 | 7 |
| **Total** | **146** | **0** | **146** |

Para ejecutar la suite en local, Docker debe estar encendido, porque las pruebas de integración y BDD levantan MySQL con Testcontainers:

```bash
dotnet test PayID.sln
```

**Ejecución local de la suite (30/11/2026, Windows 11 con Docker 29.9.2, commit `0f7c115` de `main`):** salida real de `dotnet test PayID.sln`:

```
Correctas! - Con error:     0, Superado:     7, Omitido:     0, Total:     7, Duración: 59 s - PayId.Audit.Tests.dll (net9.0)
Correctas! - Con error:     0, Superado:     8, Omitido:     0, Total:     8, Duración: 1 m 1 s - PayId.Compliance.Tests.dll (net9.0)
Correctas! - Con error:     0, Superado:     7, Omitido:     0, Total:     7, Duración: 1 m - PayId.Academic.Tests.dll (net9.0)
Correctas! - Con error:     0, Superado:     9, Omitido:     0, Total:     9, Duración: 1 m 1 s - PayId.Security.Tests.dll (net9.0)
Correctas! - Con error:     0, Superado:    19, Omitido:     0, Total:    19, Duración: 1 m 2 s - PayId.Users.Tests.dll (net9.0)
Correctas! - Con error:     0, Superado:    22, Omitido:     0, Total:    22, Duración: 1 m 3 s - PayId.Documents.Tests.dll (net9.0)
Correctas! - Con error:     0, Superado:    10, Omitido:     0, Total:    10, Duración: 1 m 2 s - PayId.Notifications.Tests.dll (net9.0)
Correctas! - Con error:     0, Superado:    28, Omitido:     0, Total:    28, Duración: 1 m 5 s - PayId.Payments.Tests.dll (net9.0)
Correctas! - Con error:     0, Superado:    36, Omitido:     0, Total:    36, Duración: 1 m 11 s - PayId.Identity.Tests.dll (net9.0)
```

La ejecución local coincide con la de GitHub Actions: **146 pruebas correctas y 0 con error**. El detalle por prueba está en el artefacto `test-results` del [run de CI](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/actions/runs/46027024623).

**Reportes de resultados por microservicio.** Las capturas corresponden al reporte HTML de VSTest de la misma ejecución local del 30/11/2026. Cada una lista, por nombre, las pruebas unitarias, las de integración y los escenarios BDD (los escenarios aparecen con su título en español).

| Microservicio | Proyecto de pruebas | Total | Correctas | Con error |
|---|---|---|---|---|
| Identity | `tests/Identity/PayId.Identity.Tests` | 36 | 36 | 0 |
| Users | `tests/Users/PayId.Users.Tests` | 19 | 19 | 0 |
| Security | `tests/Security/PayId.Security.Tests` | 9 | 9 | 0 |
| Documents | `tests/Documents/PayId.Documents.Tests` | 22 | 22 | 0 |
| Payments | `tests/Payments/PayId.Payments.Tests` | 28 | 28 | 0 |
| Notifications | `tests/Notifications/PayId.Notifications.Tests` | 10 | 10 | 0 |
| Compliance | `tests/Compliance/PayId.Compliance.Tests` | 8 | 8 | 0 |
| Academic | `tests/Academic/PayId.Academic.Tests` | 7 | 7 | 0 |
| Audit | `tests/Audit/PayId.Audit.Tests` | 7 | 7 | 0 |
| **Total** | | **146** | **146** | **0** |

**Identity: 36 pruebas**

![Reporte de pruebas del microservicio Identity: 36 de 36 correctas](../../assets/report/cap-5/tf1-tests-identity.png)

**Users: 19 pruebas**

![Reporte de pruebas del microservicio Users: 19 de 19 correctas](../../assets/report/cap-5/tf1-tests-users.png)

**Security: 9 pruebas**

![Reporte de pruebas del microservicio Security: 9 de 9 correctas](../../assets/report/cap-5/tf1-tests-security.png)

**Documents: 22 pruebas**

![Reporte de pruebas del microservicio Documents: 22 de 22 correctas](../../assets/report/cap-5/tf1-tests-documents.png)

**Payments: 28 pruebas**

![Reporte de pruebas del microservicio Payments: 28 de 28 correctas](../../assets/report/cap-5/tf1-tests-payments.png)

**Notifications: 10 pruebas**

![Reporte de pruebas del microservicio Notifications: 10 de 10 correctas](../../assets/report/cap-5/tf1-tests-notifications.png)

**Compliance: 8 pruebas**

![Reporte de pruebas del microservicio Compliance: 8 de 8 correctas](../../assets/report/cap-5/tf1-tests-compliance.png)

**Academic: 7 pruebas**

![Reporte de pruebas del microservicio Academic: 7 de 7 correctas](../../assets/report/cap-5/tf1-tests-academic.png)

**Audit: 7 pruebas**

![Reporte de pruebas del microservicio Audit: 7 de 7 correctas](../../assets/report/cap-5/tf1-tests-audit.png)

**Escenarios BDD (archivos .feature) por microservicio:**

| Microservicio | Archivo .feature | Feature | Escenarios |
|---|---|---|---|
| Academic | [Academico_Credenciales.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Academic/PayId.Academic.Tests/Features/Academico_Credenciales.feature) | Académico - Credenciales verificadas con SUNEDU | 3 |
| Audit | [Auditoria_Eventos.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Audit/PayId.Audit.Tests/Features/Auditoria_Eventos.feature) | Auditoría - Registro inmutable de eventos | 2 |
| Compliance | [Compliance_Consentimientos.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Compliance/PayId.Compliance.Tests/Features/Compliance_Consentimientos.feature) | Compliance - Consentimientos de datos personales (Ley 29733) | 3 |
| Documents | [US17_ApiDocumentos.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Documents/PayId.Documents.Tests/Features/US17_ApiDocumentos.feature) | US17 - API de documentos | 3 |
| Documents | [US3_RegistroDni.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Documents/PayId.Documents.Tests/Features/US3_RegistroDni.feature) | US3 - Registro del DNI con validación RENIEC | 2 |
| Documents | [US4_US9_US11_Documentos.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Documents/PayId.Documents.Tests/Features/US4_US9_US11_Documentos.feature) | US4, US9 y US11 - Renovación, alertas de vencimiento y uso sin conexión | 4 |
| Identity | [US16_ApiAutenticacion.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Identity/PayId.Identity.Tests/Features/US16_ApiAutenticacion.feature) | US16 - API de autenticación | 3 |
| Identity | [US1_Registro.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Identity/PayId.Identity.Tests/Features/US1_Registro.feature) | US1 - Registro de usuario con correo o celular | 4 |
| Identity | [US22_InicioSesion.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Identity/PayId.Identity.Tests/Features/US22_InicioSesion.feature) | US22 - Inicio de sesión con bloqueo por intentos fallidos | 3 |
| Identity | [US3_ValidacionReniec.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Identity/PayId.Identity.Tests/Features/US3_ValidacionReniec.feature) | US3 - Validación de identidad con RENIEC | 4 |
| Notifications | [US10_US21_Notificaciones.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Notifications/PayId.Notifications.Tests/Features/US10_US21_Notificaciones.feature) | US9, US10 y US21 - Alertas y centro de notificaciones | 4 |
| Payments | [US19_Billetera.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Payments/PayId.Payments.Tests/Features/US19_Billetera.feature) | US19 - Billetera digital | 4 |
| Payments | [US5_RecargaTransporte.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Payments/PayId.Payments.Tests/Features/US5_RecargaTransporte.feature) | US5 - Recarga de tarjeta de transporte | 5 |
| Payments | [US6_US7_DeudasHistorial.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Payments/PayId.Payments.Tests/Features/US6_US7_DeudasHistorial.feature) | US6 y US7 - Pago de deudas e historial de transacciones | 3 |
| Security | [Seguridad_Dispositivos.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Security/PayId.Security.Tests/Features/Seguridad_Dispositivos.feature) | Sprint 2 - Dispositivos de confianza e incidentes de seguridad | 4 |
| Users | [US2_PerfilesFamiliares.feature](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/tests/Users/PayId.Users.Tests/Features/US2_PerfilesFamiliares.feature) | US2 - Perfiles familiares | 5 |
| **Total** | **16 archivos** | | **56** |

Ejemplo: `US22_InicioSesion.feature` (microservicio Identity) cubre el inicio de sesión exitoso, las credenciales incorrectas y el bloqueo de la cuenta tras cinco intentos fallidos. Esos escenarios corresponden a los criterios de aceptación de la US22 del capítulo III.

**Commits relacionados con testing en el Sprint 4:**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us1-us3-us16-us22-identidad (PR #2) | [33ad461](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/33ad461) | chore(identity): persistencia MySQL, migraciones, composición y pasos BDD | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us1-us3-us16-us22-identidad (PR #2) | [3f6af16](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/3f6af16) | fix(ci): exclude shared test helpers from test discovery and accept enum names in JSON | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us17-us3-us4-us9-us11-documentos (PR #3) | [0220928](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/0220928) | chore(documents): persistencia MySQL, migraciones, composición y pasos BDD | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us2-sprint2-usuarios (PR #4) | [996d4c1](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/996d4c1) | chore(users): persistencia MySQL, migraciones, composición y pruebas de integración | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/us5-us6-us7-us19-pagos-billetera (PR #6) | [20322f2](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/20322f2) | fix(shared): drain the whole outbox when tests inspect published events | — | 22/11/2026 |
| Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices | feature/despliegue-azure-docs (PR #11) | [97960a7](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/commit/97960a7) | test: prueba de humo extremo a extremo y exportación de OpenAPI | — | 22/11/2026 |

<a id="sprint4-execution"></a>
#### 5.3.4.4. Execution Evidence for Sprint Review

Se verificó el estado accesible de los componentes publicados de PayID el 23/11/2026. Estas capturas documentan la ejecución/despliegue disponible al momento de la revisión; no acreditan por sí solas cambios implementados durante el Sprint 4, cuyo desarrollo continúa en curso.

| Componente | Evidencia observada | Captura | Acceso publicado |
|---|---|---|---|
| Backend PayID | Swagger UI cargó y mostró los grupos de endpoints REST (Auth, Documents, FamilyMembers y Notifications, entre otros). La captura acredita que la documentación de la API está accesible; no registra el envío de solicitudes a los endpoints. | [Swagger del backend](../../assets/report/cap-5/sprint-4-backend-swagger.jpg) | [Abrir Swagger](https://payid-backend-n573.onrender.com/swagger/index.html) |
| Aplicación web | Se cargó la pantalla de inicio de sesión de PayID en producción. No se enviaron credenciales ni se ingresó a una cuenta. | [Inicio de sesión web](../../assets/report/cap-5/sprint-4-web-app.jpg) | [Abrir aplicación web](https://fundamentos-de-arquitectura-payid.github.io/PayID-Frontend-Web-Application/) |
| Aplicación móvil | Se verificó en GitHub Releases la publicación `v1.0.0` y la disponibilidad del archivo `App-PayID.apk` (56.3 MB). Además, el equipo proporcionó capturas de la app ejecutándose en Android para Documentos, Billetera y Notificaciones. Los identificadores personales y el número de tarjeta fueron ocultados antes de incorporarlos al informe. | [Publicación móvil v1.0.0](../../assets/report/cap-5/sprint-4-mobile-release.jpg) | [Abrir release](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Mobile-App/releases/tag/v1.0.0) |

**Capturas de ejecución y publicación:**

**Backend — Swagger UI**

![Captura de Swagger UI del backend PayID desplegado](../../assets/report/cap-5/sprint-4-backend-swagger.jpg)

**Aplicación web — pantalla de inicio de sesión**

![Captura de la pantalla de inicio de sesión web de PayID](../../assets/report/cap-5/sprint-4-web-app.jpg)

**Aplicación móvil — release del APK en GitHub**

![Captura de la publicación v1.0.0 de PayID Mobile en GitHub Releases](../../assets/report/cap-5/sprint-4-mobile-release.jpg)

**Aplicación móvil — pantallas funcionales en Android**

La evidencia proporcionada por el equipo muestra el detalle de un DNI, la Billetera Digital y el centro de Notificaciones en la aplicación. Los identificadores personales y de tarjeta se ocultaron para proteger datos personales.

![Detalle de documento DNI en PayID Mobile, con datos personales protegidos](../../assets/report/cap-5/tf1-mobile-documents-redacted.png)

![Billetera Digital de PayID Mobile, con número de tarjeta protegido](../../assets/report/cap-5/tf1-mobile-wallet-redacted.png)

![Centro de notificaciones de PayID Mobile](../../assets/report/cap-5/tf1-mobile-notifications.png)

*Alcance de la evidencia: estado público de los despliegues consultado el 23/11/2026 y capturas móviles proporcionadas por el equipo. Los cambios propios del Sprint 4 (backend de microservicios) se documentan en 5.3.4.2, y su ejecución integrada (docker compose con prueba de humo) en 5.3.4.6.*

<a id="sprint4-api-docs"></a>
#### 5.3.4.5. Microservices Documentation Evidence for Sprint Review

La documentación del Sprint 4 corresponde al backend de microservicios. Cada uno de los 9 servicios expone su contrato **OpenAPI 3** con Swagger UI. Los contratos se exportaron de los servicios en ejecución con `scripts/export-openapi.sh` y están versionados en [`docs/openapi/`](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/tree/main/docs/openapi), en formato JSON y como tabla en Markdown. Todas las rutas se publican a través del API Gateway con el prefijo `/api/v1`.

Se documentan **46 operaciones REST** en 9 microservicios:

| Microservicio | Verbo | Ruta (vía API Gateway) | Acción | Contrato |
|---|---|---|---|---|
| Academic | POST | `/api/v1/academic/credentials` | Registra una credencial y la verifica con SUNEDU. | [academic.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/academic.md) |
| Academic | GET | `/api/v1/academic/credentials` | Lista las credenciales del usuario. | [academic.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/academic.md) |
| Academic | GET | `/api/v1/academic/credentials/{id}` | Detalle de una credencial propia. | [academic.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/academic.md) |
| Audit | GET | `/api/v1/audit/events` | Eventos registrados, del más reciente al más antiguo. Sin rol "auditor" solo se ven los eventos propios. | [audit.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/audit.md) |
| Compliance | GET | `/api/v1/compliance/consents` | Consentimientos vigentes del usuario. | [compliance.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/compliance.md) |
| Compliance | PUT | `/api/v1/compliance/consents/{type}` | Otorga o revoca un consentimiento (propuesto). Publica ConsentUpdated. | [compliance.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/compliance.md) |
| Compliance | GET | `/api/v1/compliance/consents/history` | Historial de cambios de consentimiento (propuesto). | [compliance.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/compliance.md) |
| Documents | POST | `/api/v1/documents` | Registra un documento del titular o de un perfil familiar. | [documents.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/documents.md) |
| Documents | GET | `/api/v1/documents` | Lista los documentos del usuario (filtro opcional por perfil familiar). | [documents.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/documents.md) |
| Documents | GET | `/api/v1/documents/{id}` | Detalle de un documento propio. | [documents.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/documents.md) |
| Documents | DELETE | `/api/v1/documents/{id}` | Elimina un documento propio. | [documents.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/documents.md) |
| Documents | POST | `/api/v1/documents/{id}/renewals` | Inicia la renovación de un documento (US4). | [documents.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/documents.md) |
| Documents | GET | `/api/v1/documents/offline-package` | Paquete firmado de documentos activos para uso sin conexión (US11). Expuesto en el gateway como /mobile/v1/documents/offline-package. | [documents.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/documents.md) |
| Documents | GET | `/api/v1/renewals/{id}` | Estado de una renovación propia. | [documents.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/documents.md) |
| Identity | POST | `/api/v1/auth/login` | Inicia sesión y emite tokens. Tras 5 intentos fallidos la cuenta se bloquea 15 minutos. | [identity.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/identity.md) |
| Identity | POST | `/api/v1/auth/refresh` | Renueva el access token (rota el refresh token). | [identity.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/identity.md) |
| Identity | POST | `/api/v1/auth/logout` | Cierra la sesión revocando el refresh token. | [identity.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/identity.md) |
| Identity | POST | `/api/v1/identity/validations` | Solicita la validación del DNI del usuario autenticado. | [identity.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/identity.md) |
| Identity | GET | `/api/v1/identity/validations/{id}` | Consulta el estado de una validación propia. | [identity.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/identity.md) |
| Identity | POST | `/api/v1/users` | Crea una cuenta con correo o celular. | [identity.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/identity.md) |
| Notifications | GET | `/api/v1/notifications` | Bandeja de notificaciones paginada. | [notifications.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/notifications.md) |
| Notifications | GET | `/api/v1/notifications/unread-count` | Cantidad de notificaciones no leídas (propuesto, para el badge de la app). | [notifications.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/notifications.md) |
| Notifications | PATCH | `/api/v1/notifications/{id}/read` | Marca una notificación como leída. | [notifications.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/notifications.md) |
| Payments | POST | `/api/v1/payments/top-ups` | Recarga una tarjeta de transporte. Repetir la misma Idempotency-Key devuelve el pago original sin cobrar de nuevo. | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Payments | GET | `/api/v1/payments/debts` | Lista las deudas del usuario (SAT, MTC) sincronizadas con el proveedor (propuesto). | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Payments | POST | `/api/v1/payments/debts/{id}/pay` | Paga una deuda pendiente. | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Payments | GET | `/api/v1/payments/{id}` | Consulta un pago propio. | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Payments | GET | `/api/v1/transactions` | Movimientos de billetera y tarjetas, del más reciente al más antiguo. | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Payments | GET | `/api/v1/wallet/cards` | Tarjetas de transporte vinculadas. | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Payments | POST | `/api/v1/wallet/cards` | Vincula una tarjeta de transporte (propuesto). | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Payments | GET | `/api/v1/wallet/balance` | Saldo de la billetera. | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Payments | POST | `/api/v1/wallet/recharge` | Recarga la billetera con tarjeta. | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Payments | POST | `/api/v1/wallet/transfer` | Transfiere saldo a otra billetera PayID. | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Payments | GET | `/api/v1/wallet/transactions` | Movimientos de la billetera. | [payments.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/payments.md) |
| Security | POST | `/api/v1/devices` | Registra un dispositivo; si ya existe, actualiza su última conexión. | [security.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/security.md) |
| Security | GET | `/api/v1/devices` | Lista los dispositivos activos. | [security.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/security.md) |
| Security | DELETE | `/api/v1/devices/{id}` | Revoca un dispositivo. | [security.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/security.md) |
| Security | GET | `/api/v1/security/incidents` | Lista los incidentes de seguridad del usuario (por ejemplo, bloqueos de cuenta). | [security.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/security.md) |
| Users | POST | `/api/v1/profiles` | Agrega un perfil familiar (máximo 5). | [users.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/users.md) |
| Users | GET | `/api/v1/profiles` | Lista los perfiles familiares del titular. | [users.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/users.md) |
| Users | GET | `/api/v1/profiles/{id}` | Detalle de un perfil familiar. | [users.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/users.md) |
| Users | PUT | `/api/v1/profiles/{id}` | Actualiza un perfil familiar. | [users.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/users.md) |
| Users | DELETE | `/api/v1/profiles/{id}` | Elimina un perfil familiar. | [users.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/users.md) |
| Users | GET | `/api/v1/users/{id}/profile` | Consulta el perfil propio. | [users.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/users.md) |
| Users | PUT | `/api/v1/users/{id}/profile` | Actualiza los datos personales. | [users.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/users.md) |
| Users | PUT | `/api/v1/users/{id}/pin` | Define o cambia el PIN transaccional. | [users.md](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/openapi/users.md) |

Con `docker compose up`, el Swagger UI de cada servicio está disponible en su contenedor y el gateway responde en `http://localhost:8080`. Las URL públicas se registrarán en 5.4.2 cuando se complete el despliegue en Azure.

**Swagger UI de los 9 microservicios en ejecución** (capturas tomadas el 30/11/2026 con `docker compose up`):

**Identity** (`http://localhost:5101/swagger`)

![Swagger UI del microservicio Identity](../../assets/report/cap-5/tf1-swagger-identity.png)

**Users** (`http://localhost:5102/swagger`)

![Swagger UI del microservicio Users](../../assets/report/cap-5/tf1-swagger-users.png)

**Security** (`http://localhost:5103/swagger`)

![Swagger UI del microservicio Security](../../assets/report/cap-5/tf1-swagger-security.png)

**Documents** (`http://localhost:5104/swagger`)

![Swagger UI del microservicio Documents](../../assets/report/cap-5/tf1-swagger-documents.png)

**Payments** (`http://localhost:5105/swagger`)

![Swagger UI del microservicio Payments](../../assets/report/cap-5/tf1-swagger-payments.png)

**Notifications** (`http://localhost:5106/swagger`)

![Swagger UI del microservicio Notifications](../../assets/report/cap-5/tf1-swagger-notifications.png)

**Compliance** (`http://localhost:5107/swagger`)

![Swagger UI del microservicio Compliance](../../assets/report/cap-5/tf1-swagger-compliance.png)

**Academic** (`http://localhost:5108/swagger`)

![Swagger UI del microservicio Academic](../../assets/report/cap-5/tf1-swagger-academic.png)

**Audit** (`http://localhost:5109/swagger`)

![Swagger UI del microservicio Audit](../../assets/report/cap-5/tf1-swagger-audit.png)

**Backend modular previo (Render, Sprint 3) — referencia histórica**

Las siguientes capturas corresponden al backend modular `PayID-Backend` desplegado en Render durante el Sprint 3, antes de la refactorización. Al 30/11/2026, ese Swagger exponía **24 operaciones** agrupadas por módulo (Auth, Documents, Family, Notifications, Payments, Support y Wallet).

**Vista 1 — Auth, Documents, FamilyMembers y Notifications**

![Swagger UI: módulos Auth, Documents, FamilyMembers y Notifications](../../assets/report/cap-5/swagger-1-payid.png)

**Vista 2 — Payments, Support y Wallet**

![Swagger UI: módulos Payments, Support y Wallet](../../assets/report/cap-5/swagger-2-payid.png)

**Inventario por módulo y relación con User Stories**

| Módulo | Endpoint | Método | Descripción | US |
|---|---|---|---|---|
| Auth | /api/Auth/register | POST | Registra cuenta con correo o celular. Respuestas 201 / 400 / 409. | US1 |
| Auth | /api/Auth/login | POST | Valida credenciales y entrega JWT; bloqueo tras 5 intentos fallidos. | US16, US22 |
| Documents | /api/Documents | POST | Registra un documento digital (JWT). | US3 |
| Documents | /api/Documents/user/{userId} | GET | Lista documentos del usuario autenticado. | US3 |
| FamilyMembers | /api/family/members | GET | Lista perfiles familiares del apoderado. | US2 |
| FamilyMembers | /api/family/members | POST | Crea un perfil familiar. | US2 |
| FamilyMembers | /api/family/members/{id} | PUT | Actualiza un perfil familiar. | US2 |
| FamilyMembers | /api/family/members/{id} | DELETE | Elimina un perfil familiar. | US2 |
| Notifications | /api/Notifications | POST | Crea una notificación. | US (alertas) |
| Notifications | /api/Notifications/user/{userId} | GET | Lista notificaciones del usuario. | US (alertas) |
| Payments | /api/Payments | POST | Registra un pago/gasto. | US5 |
| Payments | /api/Payments/user/{userId} | GET | Historial de pagos del usuario. | US5 |
| Support | /api/Support/tickets | POST | Crea un ticket de soporte. | — |
| Wallet | /api/Wallet/payment-cards | POST | Registra tarjeta de pago. | US5 |
| Wallet | /api/Wallet/payment-cards/demo | POST | Crea tarjeta de pago de demostración (JWT). | US5 |
| Wallet | /api/Wallet/payment-cards/user/{userId} | GET | Lista tarjetas de pago. | US5 |
| Wallet | /api/Wallet/payment-cards/update-balance | PUT | Actualiza saldo de tarjeta de pago. | US5 |
| Wallet | /api/Wallet/payment-cards/pay-debt | PUT | Paga una deuda con tarjeta de pago. | US5 |
| Wallet | /api/Wallet/transport-cards | POST | Registra tarjeta de transporte (JWT). | US5 |
| Wallet | /api/Wallet/transport-cards/user/{userId} | GET | Lista tarjetas de transporte. | US5 |
| Wallet | /api/Wallet/transport-cards/update-balance | PUT | Actualiza saldo de transporte. | US5 |
| Wallet | /api/Wallet/transport-cards/{id}/recharge | POST | Recarga una tarjeta de transporte. | US5 |
| Wallet | /api/Wallet/transport-cards/{id}/transactions | GET | Historial de transacciones de transporte. | US5 |
| PayId | /health | GET | Health check del servicio desplegado. | — |

**Evidencia Try it out — registro (US1)**

Cuerpo de solicitud y URL de Render (`POST /api/Auth/register`):

![Swagger Try it out: POST /api/Auth/register](../../assets/report/cap-5/swagger-1-register.png)

Respuestas documentadas 201 (cuenta creada), 400 (datos inválidos) y 409 (correo o celular ya registrados):

![Swagger: respuestas de POST /api/Auth/register](../../assets/report/cap-5/swagger-2-register.png)

**Evidencia Try it out — login (US16, US22)**

Parámetros y cuerpo de `POST /api/Auth/login`:

![Swagger Try it out: POST /api/Auth/login](../../assets/report/cap-5/swagger-1-login.png)

Ejecución contra Render: respuesta 401 con mensaje de credenciales inválidas, y esquema 200 con usuario + token JWT:

![Swagger: ejecución y respuestas de POST /api/Auth/login](../../assets/report/cap-5/swagger-2-login.png)

<a id="sprint4-deployment"></a>
#### 5.3.4.6. Software Deployment Evidence for Sprint Review

En el Sprint 4 se preparó el despliegue de los microservicios en **Microsoft Azure** con infraestructura como código y un pipeline de GitHub Actions:

| Elemento | Archivo | Qué hace | Estado verificado |
|---|---|---|---|
| Imágenes Docker | `src/**/Dockerfile`, `docker-compose.yml` | Una imagen por microservicio y otra para el gateway. | El job `docker-images` del workflow `CI` construye las 10 imágenes sin errores ([run](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/actions/runs/46027024623)). |
| Infraestructura como código | [`deploy/azure/main.bicep`](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/deploy/azure/main.bicep) | Container Apps Environment, ACR, MySQL Flexible Server (una base por servicio), Event Hubs (Kafka), Azure Cache for Redis, Key Vault, Log Analytics y una identidad administrada. | El job `bicep` del workflow `CI` compila y valida la plantilla sin errores ([run](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/actions/runs/46027024623)). |
| Pipeline de despliegue | [`.github/workflows/deploy-azure.yml`](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/.github/workflows/deploy-azure.yml) | Login OIDC en Azure, despliegue de la infraestructura, push de imágenes a ACR y actualización de las Container Apps. | El run [46027024589](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/actions/runs/46027024589) (27/11/2026) **falló en el login**: el repositorio todavía no tiene configurados los secretos `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` y `AZURE_SUBSCRIPTION_ID` ni las variables `AZURE_RESOURCE_GROUP` y `AZURE_LOCATION`. |
| Ejecución integrada local | [`docs/evidencias/ejecucion-local.md`](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/evidencias/ejecucion-local.md) | `docker compose up` con los 9 servicios, el gateway, MySQL, Kafka, Redis y Jaeger, y la prueba de humo `scripts/smoke-test.sh`. | 14 contenedores en ejecución; prueba de humo con **10 verificaciones correctas y 0 con error** (22/11/2026). |

Prueba de humo extremo a extremo a través del gateway (registro, login, evento `UserRegistered` por Kafka, recarga idempotente y registro en Notificaciones y Auditoría):

```
Gateway: http://localhost:8080
  OK   GET /health (200)
  OK   POST /api/v1/users (201)
  OK   POST /api/v1/auth/login (token emitido)
  OK   Usuarios crea el perfil (200)
  OK   GET /api/v1/compliance/consents (200)
  OK   POST /api/v1/payments/top-ups (201)
  OK   POST top-ups repetido (idempotente) (200)
  OK   Notificaciones registra el pago (True)
  OK   Auditoría registra UserRegistered (1)
  OK   Auditoría registra PaymentCompleted (1)
Resultado: 10 correctas, 0 con error
```

**Estado al cierre TF1:** la solución está desplegada en Microsoft Azure Container Apps con Azure CLI y el script `scripts/deploy-azure-cloudshell.sh`, sin usar el workflow OIDC. La prueba de humo contra la URL pública dio 10 correctas y 0 con error (ver 5.4.2).

**Nueva ejecución integrada (30/11/2026, commit `0f7c115` de `main`).** Salida de `docker compose ps`:

```
SERVICE                 STATE     STATUS
academic-service        running   Up 32 seconds
api-gateway             running   Up 28 seconds
audit-service           running   Up 28 seconds
compliance-service      running   Up 31 seconds
documents-service       running   Up 29 seconds
identity-service        running   Up 31 seconds
jaeger                  running   Up 38 seconds
kafka                   running   Up 39 seconds
mysql                   running   Up 38 seconds (healthy)
notifications-service   running   Up 30 seconds
payments-service        running   Up 30 seconds
redis                   running   Up 38 seconds
security-service        running   Up 30 seconds
users-service           running   Up 29 seconds
```

Salida de `./scripts/smoke-test.sh http://localhost:8080`:

```
Gateway: http://localhost:8080
  OK   GET /health (200)
Identidad
  OK   POST /api/v1/users (201)
  OK   POST /api/v1/auth/login (token emitido) (yes)
Eventos UserRegistered por Kafka
  OK   Usuarios crea el perfil (200)
Compliance
  OK   GET /api/v1/compliance/consents (200)
Pagos (recarga idempotente)
  OK   POST /api/v1/payments/top-ups (201)
  OK   POST top-ups repetido (idempotente) (200)
Notificaciones y Auditoría (eventos PaymentCompleted por Kafka)
  OK   Notificaciones registra el pago (True)
  OK   Auditoría registra UserRegistered (1)
  OK   Auditoría registra PaymentCompleted (1)

Resultado: 10 correctas, 0 con error
```

API Gateway respondiendo `/health`:

![Respuesta Healthy del endpoint /health del API Gateway](../../assets/report/cap-5/tf1-gateway-health.png)

Traza distribuida en Jaeger (OpenTelemetry): una petición `POST /api/v1/users` entra por `payid-gateway` y llega a `payid-identity`.

![Traza en Jaeger de una petición que atraviesa el gateway y el microservicio Identity](../../assets/report/cap-5/tf1-jaeger.png)

<a id="sprint4-collaboration"></a>
#### 5.3.4.7. Team Collaboration Insights during Sprint

El corte es del 30/11/2026 y cubre el periodo del Sprint 4 desde el 16/11/2026. Se cuentan los commits sin merges en todas las ramas de los repositorios de la organización:

| Integrante | Repositorios (commits) | Total | Observación |
|---|---|---|---|
| Mora Blas, Diego Alonzo | — | 0 | Sin commits registrados en los repositorios de la organización durante el sprint. |
| Mallqui Vilca, Dhilsen Armil | PayID-Project-Report (13) | 13 | Informe: Swagger, To-Be e Impact Map, backlogs y conclusiones. |
| Taquiri Calderón, Jhunior Giussepe | PayID-Backend-Microservices (43), PayID-Project-Report (15) | 58 | Refactorización a 9 microservicios, API Gateway, pruebas, pipeline e infraestructura Azure (PR #1 a #12); Student Outcome en el informe. |
| Tasayco Osorio, Raul Hiroshi | PayID-Project-Report (2) | 2 | Diagrama de arquitectura del informe. |

Los repositorios PayID-Backend, PayID-Frontend-Web-Application, PayID-Mobile-App, PayID-Landing-Page y StructurizrCodePayID no registran commits durante el Sprint 4.

Pull Requests del repositorio de microservicios (datos de la API de GitHub, 30/11/2026):

| PR | Título | Rama | Commits | Merge |
|---|---|---|---|---|
| [#1](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/1) | chore: base de la solución, building blocks y API Gateway | `feature/setup-solution` → `develop` | 2 | 22/11/2026 |
| [#2](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/2) | feat(identity): microservicio de Identidad (US1, US3, US16, US22) | `feature/us1-us3-us16-us22-identidad` → `develop` | 8 | 22/11/2026 |
| [#3](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/3) | feat(documents): microservicio de Documentos (US3, US4, US9, US11, US17) | `feature/us17-us3-us4-us9-us11-documentos` → `develop` | 3 | 22/11/2026 |
| [#4](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/4) | feat(users): microservicio de Usuarios (US2, perfil y PIN) | `feature/us2-sprint2-usuarios` → `develop` | 3 | 22/11/2026 |
| [#5](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/5) | feat(security): microservicio de Seguridad (dispositivos e incidentes) | `feature/sprint2-seguridad-dispositivos` → `develop` | 2 | 22/11/2026 |
| [#6](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/6) | feat(payments): microservicio de Pagos y Billetera (US5, US6, US7, US19) | `feature/us5-us6-us7-us19-pagos-billetera` → `develop` | 5 | 22/11/2026 |
| [#7](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/7) | feat(notifications): microservicio de Notificaciones (US9, US10, US21) | `feature/us10-us21-notificaciones` → `develop` | 2 | 22/11/2026 |
| [#8](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/8) | feat(compliance): consentimientos de datos personales | `feature/compliance-consentimientos` → `develop` | 2 | 22/11/2026 |
| [#9](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/9) | feat(academic): credenciales académicas con SUNEDU simulado | `feature/academico-credenciales-sunedu` → `develop` | 2 | 22/11/2026 |
| [#10](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/10) | feat(audit): registro inmutable de eventos | `feature/auditoria-registro-eventos` → `develop` | 2 | 22/11/2026 |
| [#11](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/11) | feat(deploy): Azure Container Apps, OpenAPI, ADD y evidencias | `feature/despliegue-azure-docs` → `develop` | 8 | 22/11/2026 |
| [#12](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/pull/12) | release: 1.0.0 | `release/1.0.0` → `main` | 50 | 27/11/2026 |

<a id="sprint4-kanban"></a>
#### 5.3.4.8. Kanban Board

Tablero Trello: [PayID — Backlog Sprint 4](https://trello.com/invite/b/6b0468fe8eace5074ca7fbf0/ATTIf6a078e05319b42a325609d5983f66c937A6DD46/payid-backlog-sprint-4).

![Tablero Trello del Sprint 4](../../assets/report/cap-5/sprint-4-backlog.png)

*Figura: captura del tablero Sprint 4. Se observan 23 tarjetas en In Progress y las listas In Review, Testing y Done vacías. El foco del sprint es la separación a microservicios (Auth, Documentos, Familias) y la definición de contratos.*

<a id="chapter-5-cloud"></a>
## 5.4. Microservices Deployment

### 5.4.1. Cloud Architecture Diagram

La arquitectura cloud de PayID usa **Microsoft Azure** y está definida como código en [`deploy/azure/main.bicep`](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/deploy/azure/main.bicep). Los microservicios se ejecutan como **Azure Container Apps** (Microsoft, s. f.): contenedores administrados con escalado automático e ingress HTTPS, sin tener que operar un clúster de Kubernetes. Solo el API Gateway tiene ingress externo; los 9 microservicios tienen ingress interno dentro del Container Apps Environment.

```mermaid
flowchart LR
  subgraph Clients["Clientes"]
    Web["App Web<br/>Vue"]
    Mobile["App Móvil<br/>Flutter"]
  end

  subgraph CI["GitHub"]
    GHA["GitHub Actions<br/>CI: build · test · bicep<br/>Deploy Azure (OIDC)"]
  end

  subgraph Azure["Microsoft Azure — Resource Group PayID"]
    ACR["Azure Container Registry<br/>imágenes por servicio"]
    subgraph ENV["Container Apps Environment"]
      GW["API Gateway (Ocelot)<br/>ingress externo HTTPS"]
      MS["9 microservicios<br/>Identity · Users · Security · Documents<br/>Payments · Notifications · Compliance<br/>Academic · Audit<br/>ingress interno"]
    end
    DB["Azure Database for MySQL<br/>Flexible Server<br/>una base por servicio"]
    EH["Azure Event Hubs<br/>endpoint Kafka"]
    RD["Azure Cache for Redis<br/>refresh tokens y caché"]
    KV["Azure Key Vault<br/>JWT, cadenas de conexión"]
    LA["Log Analytics<br/>logs y métricas"]
    MI["Managed Identity<br/>AcrPull y lectura de Key Vault"]
  end

  Web --> GW
  Mobile --> GW
  GW --> MS
  MS --> DB
  MS <--> EH
  MS --> RD
  MS -.secretos.-> KV
  ENV -.-> LA
  GHA --> ACR
  GHA --> ENV
  ACR --> ENV
  MI -.-> ACR
  MI -.-> KV
```

| Servicio Azure | Recurso en Bicep | Uso en PayID |
|---|---|---|
| Azure Container Apps | `Microsoft.App/managedEnvironments`, `Microsoft.App/containerApps` | Ejecuta el API Gateway y los 9 microservicios como contenedores independientes con escalado automático. |
| Azure Container Registry | `Microsoft.ContainerRegistry/registries` | Guarda las imágenes Docker que publica el pipeline. |
| Azure Database for MySQL Flexible Server | `Microsoft.DBforMySQL/flexibleServers` y `databases` | Una base de datos por microservicio (patrón *database per service*). |
| Azure Event Hubs | `Microsoft.EventHub/namespaces` | Broker de eventos compatible con Kafka para la comunicación asíncrona (Outbox y eventos de integración). |
| Azure Cache for Redis | `Microsoft.Cache/redis` | Refresh tokens y caché distribuida. |
| Azure Key Vault | `Microsoft.KeyVault/vaults` y `secrets` | Secreto JWT, cadenas de conexión por servicio y credenciales de Kafka y Redis. |
| Log Analytics | `Microsoft.OperationalInsights/workspaces` | Logs y métricas del Container Apps Environment. |
| Managed Identity | `Microsoft.ManagedIdentity/userAssignedIdentities` | Permite a las apps descargar imágenes de ACR y leer Key Vault sin credenciales en el código. |
| GitHub Actions (OIDC) | `.github/workflows/deploy-azure.yml` | Despliega la infraestructura y las imágenes sin guardar contraseñas de Azure en el repositorio. |

*Nota:* en los sprints anteriores el diseño consideraba Azure Kubernetes Service (AKS). Para el TF1 se eligió Container Apps porque reduce la operación del clúster y el costo para un equipo pequeño, y mantiene el despliegue independiente por servicio. La documentación del repositorio incluye la [alternativa AKS](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/main/docs/despliegue-azure.md).

*Variante desplegada en el TF1:* por las restricciones de la suscripción Azure for Students, el despliegue real reemplaza Event Hubs por Kafka en una Container App propia y Azure Database for MySQL por MySQL 8.0 en una Container App interna, dentro de una VNet. El detalle está en 5.4.2.

### 5.4.2. Cloud Architecture Deployment

**Estado verificado al 30/11/2026 (Azure CLI, suscripción Azure for Students):**

| Ítem | Estado |
|---|---|
| Plantilla Bicep de toda la infraestructura | Lista y validada en CI (job `bicep`). La rama [`feature/azure-kafka-container`](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/feature/azure-kafka-container/deploy/azure/main.bicep) agrega Kafka y MySQL como Container Apps. |
| Infraestructura en Azure (grupo `rg-payid`, región Central US) | **Desplegada.** El despliegue `payid-infra` terminó en estado *Succeeded* el 30/11/2026 a las 22:25 UTC. |
| Imágenes en Azure Container Registry (etiqueta `88f0200`) | **Subidas.** `payid-gateway`, los 9 servicios, `apache/kafka` y `library/mysql`. |
| Container Apps (Kafka, MySQL, 9 servicios y gateway) | **Desplegadas.** Las 12 apps en estado *Running*. |
| URL pública del API Gateway | [https://api-gateway.kindbeach-fcf1d02a.centralus.azurecontainerapps.io](https://api-gateway.kindbeach-fcf1d02a.centralus.azurecontainerapps.io) |
| Prueba de humo contra la nube | **10 correctas, 0 con error** (30/11/2026, 23:22 UTC). |

**Decisiones por las restricciones de Azure for Students:**

- La política de la suscripción solo permite las regiones `canadacentral`, `northcentralus`, `centralus`, `chilecentral` y `southcentralus`.
- Azure Database for MySQL Flexible Server respondió `ProvisionNotSupportedForRegion` en Central US, Canada Central, South Central US y North Central US. Por eso MySQL 8.0 corre como Container App interna (parámetro `database=container`). Esta base no tiene almacenamiento persistente: los datos se pierden si el contenedor se reinicia. Sirve para la demostración, no para producción.
- Kafka 3.8.1 (modo KRaft, un nodo) corre como Container App con ingress TCP interno en el puerto 9092, en lugar de Azure Event Hubs (parámetro `messaging=container`).
- ACR Tasks está bloqueado en la suscripción (`TasksOperationsNotAllowed`). Las imágenes se construyeron en local con `docker compose build` y se subieron con `docker push`.
- En el primer intento los servicios no podían conectarse a MySQL: con `SslMode=None`, MySQL 8 rechaza la autenticación `caching_sha2_password`. La cadena de conexión pasó a `SslMode=Preferred;AllowPublicKeyRetrieval=True` (commit `45a4c03`) y, tras redesplegar, todos los servicios aplicaron sus migraciones.
- No se usó el workflow OIDC. El despliegue se hizo a mano con Azure CLI y el script [`scripts/deploy-azure-cloudshell.sh`](https://github.com/Fundamentos-de-Arquitectura-PayId/PayID-Backend-Microservices/blob/feature/azure-kafka-container/scripts/deploy-azure-cloudshell.sh). Los secretos (contraseña de MySQL y secreto JWT) se generan en local, se guardan en Key Vault y no se versionan.

**Recursos creados** (salida de `az resource list -g rg-payid -o table`):

```text
Nombre                     Tipo                                              Region
-------------------------  ------------------------------------------------  ---------
payid-apps-id              Microsoft.ManagedIdentity/userAssignedIdentities  centralus
payid-env                  Microsoft.App/managedEnvironments                 centralus
payid-kv-xeqtyy4cl5        Microsoft.KeyVault/vaults                         centralus
payid-logs-xeqtyy4cl5tc6   Microsoft.OperationalInsights/workspaces          centralus
payid-redis-xeqtyy4cl5tc6  Microsoft.Cache/Redis                             centralus
payid-vnet                 Microsoft.Network/virtualNetworks                 centralus
payidacrxeqtyy4cl5tc6      Microsoft.ContainerRegistry/registries            centralus
```

**Comandos del despliegue:**

```bash
export RG=rg-payid LOCATION=centralus DATABASE=container TAG=88f0200
./scripts/deploy-azure-cloudshell.sh infra   # VNet, ACR, Redis, Key Vault, Log Analytics, entorno de Container Apps
docker compose build                         # imágenes del gateway y de los 9 servicios
docker push payidacrxeqtyy4cl5tc6.azurecr.io/payid-<servicio>:88f0200
./scripts/deploy-azure-cloudshell.sh apps    # Kafka, MySQL, servicios internos y gateway público
./scripts/deploy-azure-cloudshell.sh smoke   # /health, scripts/smoke-test.sh y estado de las Container Apps
```

**Captura del portal de Azure: grupo de recursos `rg-payid`.**

![Grupo de recursos rg-payid en el portal de Azure](../../assets/report/cap-5/tf1-azure-rg.png)

*Figura: grupo de recursos `rg-payid` en la suscripción Azure for Students (Central US). Se ven los 7 recursos de la infraestructura (identidad administrada, entorno de Container Apps, Key Vault, Log Analytics, Redis, VNet y Container Registry) y la implementación en estado "Realizado correctamente".*

**Captura del portal de Azure: entorno de Container Apps `payid-env`.**

![Entorno de Container Apps payid-env en el portal de Azure](../../assets/report/cap-5/tf1-azure-env.png)

*Figura: entorno `payid-env` en estado "Correcto", con perfiles de carga de trabajo, integrado a la VNet `payid-vnet` (subred `container-apps`). Al momento de la captura tiene 0 aplicaciones porque las Container Apps de los servicios aún no se habían desplegado.*

**Respuesta de `/health` desde la URL pública** (`curl -i https://api-gateway.kindbeach-fcf1d02a.centralus.azurecontainerapps.io/health`):

```text
HTTP/1.1 200 OK
content-type: text/plain
date: Mon, 30 Nov 2026 23:23:37 GMT
server: Kestrel
cache-control: no-store, no-cache
expires: Thu, 01 Jan 1970 00:00:00 GMT
pragma: no-cache
transfer-encoding: chunked

Healthy
```

**Prueba de humo contra la nube** (`./scripts/deploy-azure-cloudshell.sh smoke`). Recorre el gateway público: registro e inicio de sesión, evento `UserRegistered` por Kafka, consentimientos, recarga idempotente y eventos `PaymentCompleted` hacia Notificaciones y Auditoría. Al final lista las Container Apps:

```text
==> Smoke test contra https://api-gateway.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
Healthy
Gateway: https://api-gateway.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
  OK   GET /health (200)
Identidad
  OK   POST /api/v1/users (201)
  OK   POST /api/v1/auth/login (token emitido) (yes)
Eventos UserRegistered por Kafka
  OK   Usuarios crea el perfil (200)
Compliance
  OK   GET /api/v1/compliance/consents (200)
Pagos (recarga idempotente)
  OK   POST /api/v1/payments/top-ups (201)
  OK   POST top-ups repetido (idempotente) (200)
Notificaciones y Auditoría (eventos PaymentCompleted por Kafka)
  OK   Notificaciones registra el pago (True)
  OK   Auditoría registra UserRegistered (1)
  OK   Auditoría registra PaymentCompleted (1)

Resultado: 10 correctas, 0 con error
App                    Estado    Fqdn
---------------------  --------  ---------------------------------------------------------------------------------
kafka                  Running   kafka.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
mysql                  Running   mysql.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
academic-service       Running   academic-service.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
notifications-service  Running   notifications-service.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
audit-service          Running   audit-service.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
compliance-service     Running   compliance-service.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
users-service          Running   users-service.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
payments-service       Running   payments-service.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
security-service       Running   security-service.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
documents-service      Running   documents-service.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
identity-service       Running   identity-service.internal.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
api-gateway            Running   api-gateway.kindbeach-fcf1d02a.centralus.azurecontainerapps.io
```

*Swagger:* cada microservicio publica Swagger UI. El API Gateway público no enruta `/swagger`, así que la documentación no se consulta desde la URL del gateway. Más abajo se incluye la captura del Swagger de Identity en el entorno de Azure, proporcionada por el equipo; la documentación OpenAPI de todos los servicios está en 5.3.4.5.

**Captura del portal de Azure: grupo de recursos `rg-payid` con las Container Apps desplegadas.**

![Grupo de recursos rg-payid con las Container Apps desplegadas](../../assets/report/cap-5/tf1-azure-containerapps.png)

*Figura: grupo de recursos `rg-payid` después del despliegue, con 19 recursos y 2 implementaciones en estado "Realizado correctamente". Las Container Apps (tipo "Aplicación contenedora") incluyen `api-gateway`, `kafka`, `mysql` y los microservicios; la lista continúa con `payments-service`, `security-service` y `users-service`. El estado* Running *de las 12 apps se ve en la salida de la prueba de humo.*

**Swagger del microservicio Identity en Azure.** La siguiente evidencia proporcionada por el equipo muestra la documentación OpenAPI del servicio de identidad en el entorno Production/Azure, con los endpoints de autenticación, usuarios y validación de identidad. Las credenciales de prueba fueron reemplazadas por `[REDACTED]`.

![Swagger de PayID Identity API v1 desplegado en Azure](../../assets/report/cap-5/tf1-azure-identity-swagger-redacted.png)

*Esta captura acredita la disponibilidad de la interfaz Swagger para el servicio Identity indicado; no acredita por sí sola que los otros microservicios expongan Swagger público ni la ejecución de operaciones autenticadas.*

Las versiones anteriores publicadas en Render (backend modular), GitHub Pages (web) y GitHub Releases (APK) se mantienen como referencia. No sustituyen el despliegue en Azure que exige el TF1.
