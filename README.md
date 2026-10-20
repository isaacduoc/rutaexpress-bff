# RutaExpress — BFF (EP2)

Backend for Frontend del proyecto académico RutaExpress, desarrollado con Java 21 y Spring Boot.

## Función

El BFF centraliza el acceso del frontend Angular a los microservicios y aplica controles de seguridad basados en JWT y roles.

**Arquitectura:**

Angular → AWS API Gateway → BFF → Microservicios

## Tecnologías

- Java 21
- Spring Boot
- Spring Security
- OAuth2 Resource Server / JWT
- Microsoft Entra ID
- Maven
- Docker

## Funcionalidades

- Integración entre Angular y los microservicios.
- Validación de tokens JWT.
- Control de permisos según los roles.
- Acceso administrativo a RabbitMQ.
- Propagación de respuestas HTTP de los servicios internos.

## Administración de RabbitMQ

Las rutas administrativas están protegidas para el rol `Admin`.

Entre sus operaciones se encuentran:

- Crear, consultar y eliminar colas.
- Crear y eliminar exchanges.
- Crear y eliminar bindings.

Rutas disponibles bajo `/api/admin` y `/bff/v1/admin`.

## Seguridad

Durante la EP2 se comprobaron los siguientes escenarios:

| Escenario                        | Resultado           |
| -------------------------------- | ------------------- |
| Sin token                        | HTTP 401            |
| Admin autorizado                 | Operación permitida |
| Cliente sin permiso de Admin     | HTTP 403            |
| Petición administrativa inválida | HTTP 400            |

## Compilación

Desde la carpeta del proyecto, en Windows:

```powershell
.\mvnw.cmd -DskipTests clean package
```

El JAR se genera en `target/`.

La opción `-DskipTests` omite la ejecución de pruebas automatizadas.

## Docker

El proyecto incluye un `Dockerfile` para construir la imagen del BFF a partir del JAR compilado.

El despliegue completo utilizado en AWS se administra desde el repositorio principal de RutaExpress, mediante `infra/apps/compose.yml`.

Las contraseñas y credenciales deben proporcionarse mediante variables de entorno. No deben publicarse en GitHub.

## Puerto

Puerto interno del BFF: **8081**.

## Proyecto principal

https://github.com/isaacduoc/rutaexpress

Proyecto académico RutaExpress — Entrega Parcial 2.
