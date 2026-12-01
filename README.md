# deliverygo-usuarios-auth

Módulo **Usuarios y Autenticación** del TPO DeliveryGo (Aplicaciones Interactivas, UADE, 2C 2026). Grupo 02, Equipo 1 del ecosistema.

Centraliza la identidad de los usuarios de DeliveryGo: registro, inicio de sesión con JWT, perfil, rol y direcciones de entrega. Los demás módulos referencian al usuario por su id y consumen este servicio por API REST; ninguno accede a su base de datos.

## Estado

**Backend de los diez casos de uso implementado y verificado.** El servicio expone las dieciséis operaciones del contrato (los cinco CU CORE y los cinco de evolución), con JWT para el front, lecturas sin credencial para los otros módulos, validación en la frontera, formato de error común y correlación. Se comprueba con 92 pruebas automáticas (integración y unitarias); ver [VERIFICACION.md](doc/openapi/VERIFICACION.md).

La entrega Swagger está en [`doc/openapi/`](doc/openapi/README.md): [YAML completo](doc/openapi/deliverygo-usuarios.yaml), el [diseño de CU-06 a CU-10](doc/openapi/DISENO_CU_EVOLUCION.md), la trazabilidad y la verificación. La integración HTTP de bienvenida y recuperación se probó con Notificaciones aplicando el parche incluido para ese módulo; Catálogo se probó con JWT emitidos por Usuarios. Los resultados y bloqueos de los demás consumidores están en [Integración](doc/integracion/README.md). La firma asimétrica y la distribución de credenciales siguen requiriendo acuerdo entre equipos. La [entrega actual](doc/ENTREGA_FINAL.md) reúne trazabilidad, evidencia y diagramas; el PDF de la primera entrega se conserva como antecedente.

Entrega actual: [cierre del módulo — 16/11/2026](doc/ENTREGA_FINAL.md). El [paquete Swagger del 30/10/2026](entregables/G02_Usuarios_Swagger_2026-10-30.zip) es histórico y no incluye los cambios de noviembre.

## Tecnologías

- Java 25 y Maven
- Spring Boot (Web, Data JPA, Validation, Security)
- JWT para la sesión
- H2 en memoria como base propia del módulo y para las pruebas automáticas
- OpenAPI / Swagger UI para documentar los contratos
- Docker y Docker Compose opcionales para ejecutar el backend (Dockerfile multi-stage)
- Postman para probar los endpoints

## Casos de uso

CU-01 a CU-05 son los CORE; CU-06 a CU-10, los de evolución.

| ID | Caso de uso |
|---|---|
| CU-01 | Registrar usuario validando email único |
| CU-02 | Iniciar sesión y generar JWT |
| CU-03 | Consultar perfil de usuario |
| CU-04 | Modificar datos del perfil |
| CU-05 | Administrar direcciones: alta, modificación, baja y selección de predeterminada |
| CU-06 | Desactivar o reactivar usuario (ADMIN) |
| CU-07 | Asignar o modificar rol (ADMIN) |
| CU-08 | Recuperar o restablecer contraseña |
| CU-09 | Renovar o validar sesión/token |
| CU-10 | Consultar estado y rol de un usuario para otro módulo |

## Endpoints

Base URL: `/api/v1`. Son públicos el registro, el login y la recuperación de contraseña. El JWT (`Authorization: Bearer <token>`) es sólo para el front: sobre `/users/{id}` el token debe ser del usuario de la ruta, salvo la administración (ADMIN). Los demás módulos no usan JWT ni claves: leen el perfil, las direcciones y el estado y rol (`GET /users/{id}`, `/users/{id}/addresses`, `/users/{id}/access`) sin credencial. Ver [Integración entre módulos](#integración-entre-módulos).

| Método | Ruta | CU |
|---|---|---|
| POST | `/api/v1/auth/register` | CU-01 |
| POST | `/api/v1/auth/login` | CU-02 |
| GET | `/api/v1/users/{id}` | CU-03 |
| PUT | `/api/v1/users/{id}` | CU-04 |
| GET | `/api/v1/users/{id}/addresses` | CU-05 |
| POST | `/api/v1/users/{id}/addresses` | CU-05 |
| PUT | `/api/v1/users/{id}/addresses/{addressId}` | CU-05 |
| DELETE | `/api/v1/users/{id}/addresses/{addressId}` | CU-05 |
| PATCH | `/api/v1/users/{id}/addresses/{addressId}/default` | CU-05 |
| PUT | `/api/v1/users/{id}/status` | CU-06 |
| PUT | `/api/v1/users/{id}/role` | CU-07 |
| POST | `/api/v1/auth/password/forgot` | CU-08 |
| POST | `/api/v1/auth/password/reset` | CU-08 |
| POST | `/api/v1/auth/refresh` | CU-09 |
| GET | `/api/v1/auth/session` | CU-09 |
| GET | `/api/v1/users/{id}/access` | CU-10 |

Los errores siguen el formato normalizado del ecosistema: `timestamp`, `status`, `code`, `message`, `path`, `correlationId` (y `details` en `VALIDATION_ERROR`). Cada respuesta devuelve la cabecera `X-Correlation-Id`.

### Comprobar que el servicio está levantado

Además de las dieciséis operaciones de negocio, `GET /api/v1/status` es un chequeo público de vida del servicio. En otra terminal PowerShell, con el backend iniciado:

```powershell
Invoke-RestMethod -Method Get -Uri 'http://localhost:8089/api/v1/status'
```

La respuesta HTTP esperada es `200` con cuerpo `{"status":"ok"}` (PowerShell lo muestra como un objeto). No requiere JWT ni consulta la base de datos: confirma que el servicio responde, pero no verifica las integraciones externas. Si se cambió `SERVER_PORT`, ajustar el puerto de la URL.

## Integraciones

| ID | Módulo | Dirección | Estado |
|---|---|---|---|
| INT-01 | Notificaciones (bienvenida) | Saliente | Cliente HTTP real (`NOTIFICACIONES_MODO=http`); mock declarado por defecto |
| INT-06 | Notificaciones (recuperación de contraseña) | Saliente | Cliente HTTP real (`NOTIFICACIONES_MODO=http`); mock declarado por defecto |
| INT-02 | Portal Web | Entrante | API disponible; prueba desde el Portal final pendiente |
| INT-03 | Pedidos y Logística | Entrante | Lectura sin credencial disponible; ver la tabla de abajo |
| INT-04 | Catálogo | Entrante | Valida el JWT de Usuarios que llega desde el front; no consulta a Usuarios |
| INT-05 | Notificaciones, Pagos, Opiniones y Analítica | Entrante | Lectura sin credencial disponible; ver la tabla de abajo |

### Integración entre módulos

Entre módulos no hay JWT ni claves: ningún módulo necesita pedirle nada a Usuarios ni configurar un secreto para consultarlo, alcanza con hacer la request. El JWT es sólo la sesión del usuario que llega desde el front.

| Operación | Para qué | Credencial |
|---|---|---|
| `GET /api/v1/users/{id}` | Perfil: `id`, `nombre`, `apellido`, `email`, `telefono`, `rol`, `estado`, `fechaAlta`. Responde 200 también si la cuenta está `INACTIVO` | Ninguna |
| `GET /api/v1/users/{id}/access` | Sólo `usuarioId`, `estado` y `rol`, sin datos personales | Ninguna |
| `GET /api/v1/users/{id}/addresses` | Direcciones activas del usuario (Pedidos) | Ninguna |

Sin credencial sólo se lee: modificar, borrar o administrar responde 401. Si un módulo manda igual `X-Api-Key` o un `Authorization` vacío o viejo, se ignora y la lectura funciona. Con el JWT de una persona (el front) rigen las reglas del titular (RN-05). Usuarios también llama a Notificaciones sin credencial.

Estado de cada consumidor según su repositorio (revisado el 17/11/2026):

| Módulo | Qué consulta | Qué manda hoy | ¿Funciona sin cambios? |
|---|---|---|---|
| Notificaciones | `GET /users/{id}` (`id`, `nombre`, `email`, `estado`) | `X-Api-Key` | Sí, la clave se ignora. Su API todavía exige el JWT de un usuario para recibir nuestros envíos: tiene que aceptar llamadas sin credencial en `GET /templates` y `POST /notifications` |
| Analítica | `GET /users/{id}` (`id`, `estado`) | `X-Api-Key` | Sí, la clave se ignora |
| Pagos | `GET /users/{codigoUsuario}` | JWT de servicio opcional, vacío por defecto | No: espera `codigoUsuario` como UUID y nuestro id es numérico (`id`) |
| Pedidos | `GET /users/{id}` | Nada | No: espera `id` UUID y una lista `direccionesIds`; nuestro id es numérico y las direcciones están en `/users/{id}/addresses` |
| Logística | `GET /users/{id}` (`id`, `activo`, `rol`) | Nada (hoy usa un mock) | Al implementar el cliente: `activo` sale de `estado == "ACTIVO"` |

## Estructura del repositorio

```
doc/                     Documento de entrega y diagramas (fuentes .puml e imágenes)
doc/openapi/             Contrato OpenAPI, trazabilidad y verificación
doc/postman/             Colecciones, environment local y evidencia sin credenciales
doc/BACKLOG.md          Backlog de los diez casos de uso y su estado
doc/ACTA_DECISIONES.md  Acta de decisiones técnicas (DM y DC) y cambios del cierre
Dockerfile, compose.backend.yaml   Imagen y ejecución del backend con H2 en memoria
doc/integracion/         Guía entre módulos, hallazgos y parche para Notificaciones
entregables/              Paquete Swagger histórico de primera entrega
src/main/java/ar/edu/uade/api/deliverygo/usuarios/
  controller/  service/  repository/  domain/  dto/
  mapper/  exception/  config/  security/  integration/
src/test/java/ar/edu/uade/api/deliverygo/usuarios/   Pruebas de integración y unitarias
```

## Integrantes

Grupo 02 · Aplicaciones Interactivas · UADE · Prof. Alejandro Foglino: Camacho Lucas, Gorgal Carla Fátima, Hanine Santiago y Safadie Ezra. La participación de cada integrante se comprueba en el historial de commits y Pull Requests del repositorio.

### Evidencia de aportes de Carla Fátima Gorgal

Para acompañar la revisión de la entrega, esta selección enlaza cambios registrados con autoría `CarlaGorgal2002`. Los enlaces permiten revisar el contenido y las coautorías consignadas en cada commit; no representan un inventario de los aportes de todo el equipo ni una atribución exclusiva de todo el módulo.

| Trabajo registrado | Evidencia en el historial |
|---|---|
| Implementación de los nueve endpoints de CU-01 a CU-05, validaciones, JWT y pruebas | [2f75d4b](https://github.com/CarlaGorgal2002/deliverygo-usuarios-auth/commit/2f75d4b8a3cf2f1ae4415760b3aedf697e8e9ae4) |
| Implementación de CU-06 a CU-10: administración, recuperación de contraseña, sesión y consultas de módulos | [21b2d3e](https://github.com/CarlaGorgal2002/deliverygo-usuarios-auth/commit/21b2d3eca0d33d2c699e322d3d693ff882e618bd) |
| Entrega con Postman, diagramas y evidencia de integración | [97588f1](https://github.com/CarlaGorgal2002/deliverygo-usuarios-auth/commit/97588f17537da27020a226cc5d7dfe53963d35c1) |
| Revisión de los quince diagramas con capas y participantes de la plantilla | [36655ea](https://github.com/CarlaGorgal2002/deliverygo-usuarios-auth/commit/36655ea9fac56420be464d296f45332ed2f40432) |
| Consolidación del acta de decisiones técnicas | [ce9e64d](https://github.com/CarlaGorgal2002/deliverygo-usuarios-auth/commit/ce9e64da51e2c0dbb84e9b46d16ed4708d1882c8) |

El conteo de commits no mide por sí solo el alcance ni la calidad del trabajo: conviene evaluar los cambios, los casos de uso y sus pruebas. Las decisiones de estos commits son históricas; la configuración vigente y las modificaciones posteriores del equipo se describen en las demás secciones y en el historial completo.

## Limitaciones conocidas

- La firma del JWT es HS256 con un secreto compartido (`JWT_SECRET`). La firma asimétrica que menciona la clase 11 requiere acordar el algoritmo y la distribución de claves con los demás equipos.
- Un JWT emitido no se revoca: conserva su rol hasta vencer. El rol y el estado vigentes se consultan con CU-09 y CU-10.
- Las lecturas entre módulos no llevan credencial: cualquiera que llegue a la API puede leer el perfil, el email, el teléfono y las direcciones de un usuario si conoce su id. Es una decisión para simplificar la integración del TP; en un ambiente real esas rutas quedarían sólo en la red interna o detrás de un gateway.
- Notificaciones se llama de forma sincrónica y con timeout, después de guardar. Si el módulo falla, el envío se registra y se pierde: no hay cola ni reintento (los brokers quedan como evolución).
- H2 almacena los datos en memoria y Hibernate usa `ddl-auto=create-drop`: los datos no sobreviven al reinicio. En producción se requerirían una base persistente y migraciones (Flyway), como indica la clase 3.
- Las integraciones con Pedidos, Pagos, Logística, Opiniones y Analítica y el Portal dependen de los ajustes de esos equipos; el detalle está en [Integración](doc/integracion/README.md).

## Flujo de trabajo con Git

- `main`: versiones estables y entregas.
- `develop`: integración del equipo.
- `feature/<tema>` y `fix/<tema>`: se integran a `develop` por Pull Request con revisión de otro integrante.

## Instalación y ejecución

Requisitos: JDK 25 y Maven (ver el instructivo de la cátedra). La ejecución local usa H2 en memoria y no necesita Docker.

```bash
mvn spring-boot:run      # levanta el servicio en http://localhost:8089
mvn test                 # 92 pruebas automáticas; usan H2 en memoria, no necesitan Docker
```

También se puede levantar el backend en un contenedor con H2 dentro del mismo proceso (clase 13). Detener antes `mvn spring-boot:run`: ambos usan el puerto 8089. Ejecutar desde la raíz del repositorio:

```bash
docker compose -f compose.backend.yaml up -d --build
docker compose -f compose.backend.yaml logs -f backend
docker compose -f compose.backend.yaml down
```

La base H2 vive en la memoria del proceso: detener el servicio o el contenedor pierde los datos, aunque no se borren volúmenes de Docker. En cada arranque, Hibernate recrea las tablas (`ddl-auto=create-drop`) y la aplicación carga los roles, el usuario demo si está habilitado y el administrador si se configuró. Antes de una demo, volver a crear los usuarios y direcciones necesarios; los IDs de una ejecución anterior no deben reutilizarse como datos persistentes.

Configuración por variables de entorno (todas opcionales en desarrollo):

| Variable | Uso | Valor por defecto |
|---|---|---|
| `SERVER_PORT` | Puerto HTTP al ejecutar con Maven; el contenedor publica el puerto fijo de su archivo Compose | `8089` |
| `H2_CONSOLE_ENABLED` | Habilita la consola web de H2 para desarrollo local | `true` |
| `DEMO_USER_ENABLED` | Crea el usuario CLIENTE de demostración al arrancar | `true` |
| `JWT_SECRET` | Secreto de firma del JWT, mínimo 32 bytes en UTF-8 (32 caracteres si son ASCII) | Valor de desarrollo local; **no usarlo en ambientes compartidos** |
| `JWT_EXPIRATION_MINUTES` | Vigencia del token | `60` |
| `CORS_ALLOWED_ORIGINS` | Orígenes del Portal, separados por coma | `http://localhost:5173,http://localhost:5174` |
| `ADMIN_EMAIL` y `ADMIN_PASSWORD` | Primer administrador (CU-06 y CU-07); se definen juntos, la contraseña tiene entre 8 caracteres y 72 bytes | Sin ellos no se crea ningún administrador |
| `RECOVERY_TOKEN_MINUTES` | Vigencia del token de recuperación de contraseña | `30` |
| `MOCK_LOG_RECOVERY_TOKEN` | Sólo para demostrar CU-08 en local: el mock de Notificaciones escribe el token en el log | `false`; no activar en ambientes compartidos |
| `NOTIFICACIONES_MODO` | `mock` (sólo log) o `http` (API real de Notificaciones) | `mock` |
| `NOTIFICACIONES_URL` y `NOTIFICACIONES_TIMEOUT_MS` | URL base y tiempo de espera del cliente HTTP de Notificaciones. Si la URL apunta a este mismo servicio (mismo puerto en localhost), la app no arranca | `http://localhost:8089` y `2000` |
| `NOTIFICACIONES_PLANTILLA_BIENVENIDA` y `NOTIFICACIONES_PLANTILLA_RECUPERACION` | Nombres de las plantillas en Notificaciones | `USUARIO_BIENVENIDA_EMAIL` y `RECUPERACION_PASSWORD_EMAIL` |

La configuración vigente está en [`application.properties`](src/main/resources/application.properties); [`application.properties.example`](src/main/resources/application.properties.example) sirve como referencia. Las variables `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME` y `DB_PASSWORD` de la versión anterior no están conectadas a la configuración actual de H2.

Con Maven, definir las variables en la misma terminal antes de arrancar. Con Docker, `compose.backend.yaml` sólo pasa las variables listadas en su bloque `environment`; exportar otra variable en la terminal no basta para enviarla al contenedor. No se deben subir secretos reales al repositorio.

- Swagger UI: `http://localhost:8089/swagger-ui.html` (JSON en `/v3/api-docs`).
- Base de datos: H2 en memoria. La consola web está en `http://localhost:8089/h2-console` (JDBC URL `jdbc:h2:mem:deliverygo_usuarios`, usuario `sa`, sin contraseña); se desactiva con `H2_CONSOLE_ENABLED=false`. Al arrancar se crean los roles CLIENTE, COMERCIO, REPARTIDOR y ADMIN.
- INT-01 (bienvenida) e INT-06 (recuperación de contraseña) con Notificaciones usan por defecto un mock declarado que sólo escribe en el log; con `NOTIFICACIONES_MODO=http` llaman a la API real. Su falla nunca revierte el registro ni cambia la respuesta.
- Para probar la administración en local, definir antes de arrancar `ADMIN_EMAIL=admin@deliverygo.test` y `ADMIN_PASSWORD=<una contraseña propia>`. En Swagger UI, **Authorize** acepta el JWT (`bearerAuth`) de una persona; las consultas de módulos se prueban sin autorizar. Las contraseñas no se suben al repositorio.

## Datos de prueba

Al arrancar se crea un usuario de prueba común, con rol `CLIENTE`, sin direcciones: `cliente@deliverygo.test` / `ClienteDemo2026!` (nombre Cliente Demo). Es sólo para demos locales y se desactiva con `DEMO_USER_ENABLED=false`. Las pruebas automáticas no lo cargan.

Importar [la colección de Postman y el environment local](doc/postman/README.md). Los siguientes valores son públicos y exclusivos de desarrollo local; coinciden con `Local.postman_environment.json`.

En PowerShell, antes de iniciar Usuarios:

```powershell
$env:ADMIN_EMAIL = 'admin@deliverygo.test'
$env:ADMIN_PASSWORD = 'AdminDemo2026!'
# Opcional, sólo para ver el token de recuperación en el log del mock local:
$env:MOCK_LOG_RECOVERY_TOKEN = 'true'
mvn spring-boot:run
```

La colección crea sus propios usuarios con emails únicos, contraseña `ClaveDemo2026!` y contraseña nueva `NuevaClaveDemo2026!`. No usa IDs fijos. Cubre validaciones, acceso cruzado, administración, direcciones, sesión y permisos de módulos. El restablecimiento exitoso se prueba con el token recibido o automáticamente mediante la colección de integración con Notificaciones.

### Usuarios y otros módulos juntos

Ver [la guía de integración](doc/integracion/README.md): incluye comandos PowerShell para Usuarios en **8080**, Notificaciones en **8089** y Catálogo en **8082**, con el mismo secreto JWT. También incluye el parche necesario para el commit revisado de Notificaciones y las incompatibilidades de los otros consumidores.

Las pruebas de Notificaciones usan HTTP real entre los servicios y envío de correo **simulado** del módulo externo. El modo por defecto de Usuarios continúa siendo `mock`; el modo HTTP se activa con `NOTIFICACIONES_MODO=http`. No hay que cambiar los endpoints ni las entidades de Usuarios para ejecutar la demo.
