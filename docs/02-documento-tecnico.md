# Documento técnico — Planning Poker con historial

> **Versión:** 1.0 · 28/09/2026
> **Documentos relacionados:** `01-documento-funcional.md` (qué hace la app — fuente de verdad de las reglas de negocio) · `03-plan-de-fases.md` (orden de construcción)
> Si este documento y el funcional se contradicen en una regla de negocio, **manda el funcional**.

---

## 1. Resumen de decisiones

| Área | Decisión | Motivo |
|---|---|---|
| Lenguaje / build | Java 21 + Maven | Experiencia previa del desarrollador. Java 21 es LTS. |
| Framework | Spring Boot **4.1.x** | Versión estable actual. La rama 3.5 dejó de tener soporte open source en junio de 2026. |
| Base de datos | H2 (modo archivo, compatibilidad PostgreSQL) en desarrollo → PostgreSQL al final (fase 12) | Arrancar sin Docker; migrar cuando la app ya funciona. |
| Acceso a datos | Spring Data JPA (Hibernate 7) + Flyway | JPA para CRUD; Flyway versiona el esquema desde el día uno y hace trivial la migración a Postgres. |
| Tiempo real | STOMP sobre WebSocket nativo (sin SockJS) | Topics por sala, modelo de mensajes ordenado. Todos los navegadores objetivo soportan WebSocket. |
| Estado de salas | En memoria (`ConcurrentHashMap`), una sola instancia | Un reinicio cierra las salas (aceptado). Redis no se justifica. |
| Auth organizador | OAuth2 Login (Google + Microsoft `common`) → JWT propio | JWT elegido como ejercicio de aprendizaje, aunque la sesión clásica alcanzaría. |
| Identidad de invitados | Token aleatorio en cookie `HttpOnly` por sala | Reconexión automática sin exponer el token a JavaScript. |
| Frontend | React + Vite + TypeScript + Tailwind CSS v4 + shadcn/ui | UI moderna con componentes prearmados. TypeScript da tipos similares a Java. |
| Origen front/back | Orígenes distintos, en local y en producción | Decisión del proyecto. Implica CORS y cuidar cookies (ver §6.3). |
| Expiración de salas | `@Scheduled` cada 30 s | Simple y suficiente para este volumen. |
| Exportación | Apache Commons CSV + OpenPDF 3.x | Livianas y con licencias libres (OpenPDF es LGPL/MPL, a diferencia de iText 7+ que es AGPL). |
| Tests | JUnit 5 + Spring Boot Test; Testcontainers desde la fase 12; Vitest en el front | Tests al cerrar cada fase. |
| Deploy | Railway (2 servicios: `server` y `client`) + Supabase (PostgreSQL) | Elección del proyecto. Ver costos y restricciones en §6. |

---

## 2. Versiones y herramientas

| Herramienta | Versión |
|---|---|
| JDK | 21 (Temurin recomendado) |
| Spring Boot | 4.1.x (última patch disponible al iniciar) |
| Maven | Wrapper incluido (`./mvnw`) |
| Node.js | LTS vigente (24.x) |
| React | 19 |
| Vite | Última estable (`npm create vite@latest`) |
| Tailwind CSS | 4.x |
| shadcn/ui | Última (CLI `npx shadcn@latest`) |
| OpenPDF | 3.x (`com.github.librepdf:openpdf`) |
| Apache Commons CSV | Última 1.x |

### Advertencias para quien genere código (incluido Claude Code)

- **Spring Boot 4 no es Spring Boot 3.** Cambió a Jackson 3 (paquete `tools.jackson.*`; las anotaciones siguen en `com.fasterxml.jackson.annotation`), a starters más modulares, a Spring Security 7 (solo DSL con lambdas, sin `.and()`) y a Hibernate 7. No copiar configuración de tutoriales de Boot 2/3 sin verificarla contra la documentación de 4.1.
- **OpenPDF 3.x** usa el paquete `org.openpdf.*`. Muchos ejemplos en internet usan `com.lowagie.*` (versiones viejas): no usarlos.
- **Tailwind v4** se configura en CSS (`@import "tailwindcss"`, `@theme`) y no usa `tailwind.config.js` por defecto. shadcn/ui en v4 define los colores en OKLCH.

---

## 3. Estructura del monorepo

```
planning-poker/
├── CLAUDE.md                  # Instrucciones para Claude Code
├── README.md                  # Cómo levantar el proyecto
├── .gitignore
├── docs/
│   ├── 01-documento-funcional.md
│   ├── 02-documento-tecnico.md
│   └── 03-plan-de-fases.md
├── server/                    # Spring Boot (Maven)
│   ├── pom.xml
│   ├── mvnw, .mvn/
│   ├── .env.example           # Variables de entorno de ejemplo (el .env real no se commitea)
│   └── src/
│       ├── main/java/com/tuusuario/planningpoker/...
│       ├── main/resources/
│       │   ├── application.yml
│       │   ├── application-dev.yml
│       │   ├── application-prod.yml
│       │   └── db/migration/V1__schema_inicial.sql
│       └── test/java/...
└── client/                    # React + Vite
    ├── package.json
    ├── vite.config.ts
    ├── components.json        # Config de shadcn/ui
    ├── .env.example
    └── src/...
```

> `com.tuusuario.planningpoker` es un placeholder: reemplazar por el groupId definitivo en la fase 1.

---

## 4. Backend

### 4.1 Dependencias

Generar el proyecto en [start.spring.io](https://start.spring.io) con: Spring Boot 4.1.x, Java 21, Maven, Jar, y las dependencias:

- Spring Web
- WebSocket
- Spring Security
- OAuth2 Client
- OAuth2 Resource Server (valida el JWT propio)
- Spring Data JPA
- Flyway Migration
- H2 Database
- PostgreSQL Driver (se usa recién en la fase 12, pero conviene tenerlo)
- Validation
- Spring Boot DevTools

Agregar a mano:

- `org.apache.commons:commons-csv`
- `com.github.librepdf:openpdf` (3.x)
- En tests: `spring-security-test` (si no viene) y, en la fase 12, Testcontainers PostgreSQL.

**Sin Lombok:** DTOs como `record`; entidades JPA con getters/setters escritos (o generados por el IDE). Menos "magia" mientras se aprende.

### 4.2 Paquetes (organizados por funcionalidad)

```
com.tuusuario.planningpoker
├── PlanningPokerApplication.java
├── config/          # SecurityConfig, WebSocketConfig, CorsConfig, ClockConfig, AppProperties
├── common/          # GlobalExceptionHandler, ApiException + códigos de error, utilidades
├── auth/            # OAuth2LoginSuccessHandler/FailureHandler, JwtService, LoginCodeStore,
│                    # AuthController (/api/auth/exchange, /api/me), MicrosoftIdTokenValidator
├── organizer/       # Organizer (entidad), OrganizerRepository, OrganizerService
├── team/            # Team, EstimationTemplate, repos, servicios, controllers, ScalePresets
├── session/         # VotingSession, Story, VotingRound, Vote (entidades), repos,
│                    # SessionService (historial), SessionPersistenceService (escrituras desde la sala)
├── room/            # Dominio en memoria: Room, Participant, RoomStatus, CurrentStory, RoundSummary
│   │                # RoomRegistry, RoomService, RoomCodeGenerator, GuestTokenService
│   │                # RoomController (REST organizador), PublicRoomController (REST invitados)
│   ├── ws/          # RoomMessageController (@MessageMapping), interceptores STOMP,
│   │                # RoomBroadcaster, mensajes (records)
│   └── expiration/  # RoomExpirationScheduler, RoomExpirationPolicy
└── export/          # ExportController, ExportQueryRepository, CsvExporter, PdfExporter, ExportRow
```

Regla: la clase `Room` (y todo `room/` salvo controllers y `ws/`) **no depende de Spring**. Es lógica pura, fácil de testear con tests unitarios.

### 4.3 Configuración y perfiles

`application.yml` (común):

```yaml
spring:
  profiles:
    default: dev                               # sin variable SPRING_PROFILES_ACTIVE, arranca en dev
  config:
    import: optional:file:.env[.properties]   # lee server/.env en local
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate                       # el esquema lo maneja Flyway, nunca Hibernate
    properties:
      hibernate:
        default_schema: app
        jdbc.time_zone: UTC
  flyway:
    schemas: app
    default-schema: app

server:
  forward-headers-strategy: framework          # necesario detrás del proxy de Railway (https correcto en redirects)

app:
  frontend-url: ${FRONTEND_URL}
  jwt:
    secret: ${JWT_SECRET}                       # mínimo 32 bytes, en Base64
    ttl: 8h
  rooms:
    max-open-per-organizer: 5
    max-participants: 50
    empty-timeout: 20m
    inactivity-timeout: 60m
    inactivity-warning-before: 5m
    guest-cookie-secure: false                  # true en prod
  export:
    max-sessions: 200
```

`application-dev.yml`:

```yaml
spring:
  datasource:
    url: jdbc:h2:file:./data/planningpoker;MODE=PostgreSQL;DATABASE_TO_LOWER=TRUE;DEFAULT_NULL_ORDERING=HIGH;AUTO_SERVER=TRUE
    username: sa
    password:
  h2:
    console:
      enabled: true      # /h2-console, solo en dev (requiere permitirlo en Security)
```

- `MODE=PostgreSQL` hace que H2 se comporte lo más parecido posible a Postgres.
- `AUTO_SERVER=TRUE` permite conectarse con **DBeaver** al archivo mientras la app corre.
- La carpeta `server/data/` va en `.gitignore`.

`application-prod.yml`:

```yaml
spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL}     # JDBC del Session pooler de Supabase, con sslmode=require
    hikari:
      maximum-pool-size: 5
app:
  rooms:
    guest-cookie-secure: true
```

Las propiedades `app.*` se leen con un `@ConfigurationProperties` tipado (`AppProperties`, un `record` con `Duration` para los tiempos).

**Variables de entorno del backend** (`server/.env.example`):

```
FRONTEND_URL=http://localhost:5173
JWT_SECRET=cambiar-por-un-valor-aleatorio-base64-de-32-bytes-o-mas
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
MICROSOFT_CLIENT_ID=
MICROSOFT_CLIENT_SECRET=
```

- El `.env` se lee como archivo de propiedades: sirve para los valores que se usan como `${VARIABLE}` en los `.yml`, pero **no activa perfiles**. En local el perfil es `dev` por `spring.profiles.default`; en Railway se define `SPRING_PROFILES_ACTIVE=prod` y `SPRING_DATASOURCE_URL` como variables de entorno reales del servicio.
- La ruta del `.env` y la del archivo H2 (`./data/...`) son relativas al directorio de trabajo: ejecutar la app **desde `server/`** (en IntelliJ, configurar el *working directory* de la run configuration en `server/`).

### 4.4 Modelo físico (Flyway `V1__schema_inicial.sql`)

SQL escrito para funcionar igual en H2 (modo PostgreSQL) y en PostgreSQL: `bigint generated by default as identity`, `varchar`, `boolean`, `timestamp with time zone`, sin funciones propias de Postgres. Todas las tablas en el esquema `app`.

```
organizer
  id                 bigint PK identity
  provider           varchar(20)  not null      -- GOOGLE | MICROSOFT
  provider_subject   varchar(255) not null      -- claim "sub" del ID token
  email              varchar(320) null
  display_name       varchar(100) not null
  created_at         timestamptz  not null
  last_login_at      timestamptz  not null
  UNIQUE (provider, provider_subject)

team
  id                 bigint PK identity
  organizer_id       bigint FK → organizer  not null
  name               varchar(60)  not null
  archived_at        timestamptz  null
  created_at         timestamptz  not null
  UNIQUE (organizer_id, name)                   -- la unicidad sin mayúsculas se valida en el servicio

estimation_template
  id                 bigint PK identity
  team_id            bigint FK → team  not null
  name               varchar(60)  not null
  scale_values       varchar(1000) not null     -- JSON array de strings, ej. ["1","2","3","5","8","?"]
  archived_at        timestamptz  null
  created_at         timestamptz  not null

voting_session
  id                     bigint PK identity
  organizer_id           bigint FK → organizer  not null
  team_id                bigint FK → team       not null
  template_id            bigint FK → estimation_template  null
  room_code              varchar(6)   not null
  title                  varchar(120) not null
  team_name_snapshot     varchar(60)  not null
  template_name_snapshot varchar(60)  null
  scale_snapshot         varchar(1000) not null -- JSON array
  status                 varchar(10)  not null  -- OPEN | CLOSED
  close_reason           varchar(20)  null      -- MANUAL | EMPTY_TIMEOUT | INACTIVITY_TIMEOUT | SERVER_RESTART
  created_at             timestamptz  not null
  closed_at              timestamptz  null
  INDEX (organizer_id, created_at)
  INDEX (organizer_id, team_id)

story
  id                 bigint PK identity
  session_id         bigint FK → voting_session  not null
  position           int          not null      -- 1, 2, 3… dentro de la sesión
  title              varchar(200) not null
  note               varchar(2000) null
  final_estimate     varchar(10)  null
  created_at         timestamptz  not null
  closed_at          timestamptz  null

voting_round
  id                 bigint PK identity
  story_id           bigint FK → story  not null
  round_number       int          not null
  revealed_at        timestamptz  not null
  UNIQUE (story_id, round_number)

vote
  id                 bigint PK identity
  round_id           bigint FK → voting_round  not null
  voter_name         varchar(100) not null      -- invitados ≤ 30; el organizador puede tener nombre más largo
  voter_role         varchar(10)  not null      -- ORGANIZER | GUEST
  vote_value         varchar(10)  null          -- null si es en blanco
  is_blank           boolean      not null
  voted_at           timestamptz  not null
  CHECK ((is_blank AND vote_value IS NULL) OR (NOT is_blank AND vote_value IS NOT NULL))

app_heartbeat
  id                 smallint PK
  last_beat_at       timestamptz not null       -- ver §6.2 (evita la pausa de Supabase)
```

Notas:

- `round` y `value` se evitan como nombres porque son palabras reservadas o funciones en SQL.
- `scale_values` / `scale_snapshot` se mapean a `List<String>` con un `AttributeConverter` que serializa a JSON.
- Equipos y plantillas nunca se borran físicamente (baja lógica con `archived_at`), así que las FK siempre son válidas. Los `*_snapshot` preservan los nombres del momento aunque luego cambien.
- Fechas en Java: `Instant`.

### 4.5 Estado de las salas en memoria

```
RoomRegistry: ConcurrentHashMap<String roomCode, Room>

Room
  code, sessionId, organizerId, title, teamName, scale (List<String>)
  status: WAITING | ACTIVE | CLOSED        -- WAITING hasta que se une el primer invitado
  createdAt, lastActivityAt, closingWarningSentAt (nullable)
  participants: Map<participantId, Participant>
  currentStory (nullable): storyId, title, note, roundNumber, revealed,
                           votes: Map<participantId, VoteChoice>, summary (al revelar)

Participant
  id (UUID), name, normalizedName, role: ORGANIZER | GUEST
  guestTokenHash (solo invitados), activeConnections (int), joinedAt
  connected = activeConnections > 0

VoteChoice: value (nullable) + blank (boolean)
```

- **Concurrencia:** cada método que modifica una `Room` es `synchronized` sobre esa sala. La mutación arma una "foto" inmutable del estado (`RoomSnapshot`) dentro del lock; el envío por WebSocket y las escrituras en la base se hacen **fuera** del lock con los datos ya capturados.
- **Reloj:** toda lógica que usa tiempo recibe un `java.time.Clock` (bean). En tests se usa un reloj fijo/controlable.
- **Nombre normalizado:** `trim` → colapsar espacios → quitar tildes (`Normalizer` NFD) → minúsculas. Se usa para detectar duplicados.
- **Código de sala:** 6 caracteres del alfabeto `ABCDEFGHJKMNPQRSTUVWXYZ23456789` con `SecureRandom`; se regenera si choca con una sala abierta.
- **Organizador como participante:** al crear la sala se agrega un `Participant` con rol `ORGANIZER` y el nombre de su cuenta, así su nombre queda reservado desde el inicio. Varias pestañas o dispositivos del organizador son el mismo participante (varias conexiones).

**Persistencia desde la sala** (`SessionPersistenceService`, transaccional):

| Evento | Escritura |
|---|---|
| Crear sala | `voting_session` con `status=OPEN` y snapshots |
| Crear historia | `story` (así la nota se puede editar por id) |
| Revelar | `voting_round` + sus `vote` en una transacción |
| Cerrar historia | `story.final_estimate`, `story.closed_at` |
| Cerrar sala | `voting_session.status=CLOSED`, `closed_at`, `close_reason` |
| Arranque de la app | Todas las `OPEN` → `CLOSED` con `SERVER_RESTART` (`ApplicationReadyEvent`) |

### 4.6 API REST

Base: `/api`. Formato JSON. Errores con `ProblemDetail` (RFC 9457, soportado nativamente por Spring) más una propiedad `code` (ver §4.10).

**Autenticación** (el flujo completo está en §4.8):

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | `/oauth2/authorization/google` · `/oauth2/authorization/microsoft` | — | Inicia el login (lo maneja Spring) |
| GET | `/login/oauth2/code/{registrationId}` | — | Callback del proveedor (lo maneja Spring) |
| POST | `/api/auth/exchange` | — | `{code}` → `{accessToken, expiresAt, organizer}` |
| GET | `/api/me` | JWT | Datos del organizador |

**Equipos y plantillas:**

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/teams?includeArchived=false` | Lista de equipos |
| POST | `/api/teams` | `{name}` |
| PATCH | `/api/teams/{id}` | `{name}` |
| POST | `/api/teams/{id}/archive` | Baja lógica |
| GET | `/api/teams/{teamId}/templates?includeArchived=false` | Plantillas del equipo |
| POST | `/api/teams/{teamId}/templates` | `{name, scaleValues[]}` |
| PUT | `/api/templates/{id}` | `{name, scaleValues[]}` |
| POST | `/api/templates/{id}/archive` | Baja lógica |
| GET | `/api/scale-presets` | Escalas predefinidas |

**Salas — organizador** (JWT):

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/rooms` | `{teamId, templateId, title?}` → `201 {code, sessionId}` · `409 ROOM_LIMIT_REACHED` |
| GET | `/api/rooms/open` | Salas abiertas del organizador (panel) |
| POST | `/api/rooms/{code}/close` | Cierre manual |

**Salas — públicas / invitados** (sin JWT; usan la cookie de invitado):

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/public/rooms/{code}` | `{code, title, teamName, organizerName, status}` · `404 ROOM_NOT_FOUND` · `410 ROOM_CLOSED` |
| POST | `/api/public/rooms/{code}/join` | `{name}` → `{participantId, name}` + `Set-Cookie` · `409 NAME_TAKEN` · `409 ROOM_FULL` |
| GET | `/api/public/rooms/{code}/me` | Si la cookie es válida → `{participantId, name}` (reconexión automática); si no, `404` |
| POST | `/api/public/rooms/{code}/leave` | Sale de la sala, libera el nombre y borra la cookie |

**Historial** (JWT):

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/sessions?teamId=&from=&to=&q=&page=&size=` | Lista paginada (default 20) |
| GET | `/api/sessions/{id}` | Detalle: historias, rondas, votos, resúmenes |
| PATCH | `/api/stories/{id}/note` | `{note}` — si la sala está abierta, además se difunde a los participantes |
| POST | `/api/sessions/{id}/replicate` | `{teamId?}` → crea sala nueva → `{code}` |
| POST | `/api/sessions/{id}/save-as-template` | `{teamId, name}` → plantilla creada |

**Exportación** (JWT):

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/exports` | `{format: "CSV" \| "PDF", sessionIds: [...]}` → archivo con `Content-Disposition` · `400 EXPORT_LIMIT_EXCEEDED` |

Todas las rutas con `{id}` validan que el recurso pertenezca al organizador del JWT (si no, `404`, para no revelar que existe).

### 4.7 WebSocket / STOMP

**Conexión**

- Endpoint: `/ws` (WebSocket nativo). `setAllowedOrigins(FRONTEND_URL)`.
- Límite de tamaño de mensaje: 16 KB.
- El cliente envía en el frame `CONNECT`:
  - `room: K7MQ2X` (siempre)
  - `Authorization: Bearer <jwt>` (solo el organizador)
- Un `HandshakeInterceptor` lee la cookie de invitado de esa sala y la guarda en los atributos de la sesión WebSocket.
- Un `ChannelInterceptor` en `CONNECT` resuelve la identidad:
  1. JWT válido y el organizador es dueño de la sala → `Principal` de organizador.
  2. Si no, token de invitado válido para esa sala → `Principal` de invitado (`participantId`).
  3. Si no → se rechaza la conexión.
- En `SUBSCRIBE` se valida que el usuario solo se suscriba a la sala que le corresponde.
- `SessionConnectedEvent` / `SessionDisconnectEvent` suman o restan `activeConnections` del participante y generan actividad.

**Destinos cliente → servidor** (`@MessageMapping`, prefijo `/app`):

| Destino | Payload | Quién |
|---|---|---|
| `/app/rooms/{code}/vote` | `{value: string \| null, blank: boolean}` | Cualquier participante |
| `/app/rooms/{code}/story.start` | `{title}` | Organizador |
| `/app/rooms/{code}/round.reveal` | `{}` | Organizador |
| `/app/rooms/{code}/round.revote` | `{}` | Organizador |
| `/app/rooms/{code}/story.close` | `{finalEstimate}` | Organizador |
| `/app/rooms/{code}/participant.kick` | `{participantId}` | Organizador |
| `/app/rooms/{code}/keep-alive` | `{}` | Cualquier participante |

(La nota se edita por REST — `PATCH /api/stories/{id}/note` — y el servidor difunde el cambio.)

**Destinos servidor → cliente**

- `/topic/rooms/{code}` — mensajes para toda la sala.
- `/user/queue/room-events` — mensajes para un participante puntual (expulsión, errores).

Todos los mensajes usan el sobre `{type, payload}`:

| `type` | Destino | `payload` |
|---|---|---|
| `STATE` | topic | Foto completa de la sala (ver abajo) |
| `CLOSING_WARNING` | topic | `{closesAt}` |
| `CLOSED` | topic | `{reason}` |
| `KICKED` | user | `{}` |
| `ERROR` | user | `{code, message}` |

**Siempre se envía la foto completa** de la sala en cada cambio (no deltas). Con ≤ 50 participantes pesa poco y evita desincronizaciones: el frontend simplemente reemplaza su estado.

```jsonc
// payload de STATE
{
  "code": "K7MQ2X",
  "title": "Squad Pagos — 28/09/2026",
  "status": "ACTIVE",
  "scale": ["1", "2", "3", "5", "8", "13", "?"],
  "organizer": { "participantId": "…", "name": "Ana Pérez", "connected": true },
  "participants": [
    { "participantId": "…", "name": "Juan", "role": "GUEST", "connected": false, "hasVoted": true,
      "vote": null }                                    // valor solo si la ronda está revelada
  ],
  "currentStory": {
    "storyId": 42, "title": "Login con Microsoft", "note": "…", "roundNumber": 2, "revealed": true,
    "summary": { "distribution": {"5": 3, "8": 1}, "average": 5.75, "consensus": false,
                 "suggestedEstimate": "5", "blankCount": 1 }
  },
  "closingWarningAt": null,
  "lastActivityAt": "2026-09-28T20:15:00Z"
}
```

**Regla de seguridad crítica:** mientras `revealed=false`, el campo `vote` de todos los participantes va en `null`. Cada cliente conoce su propio voto porque lo eligió localmente.

### 4.8 Autenticación y seguridad

**Flujo de login del organizador (con JWT y orígenes distintos)**

```
Front (app)                     Back (api)                        Google / Microsoft
    │ 1. click "Ingresar con Google"   │                                   │
    │ ── navegación a ───────────────▶ /oauth2/authorization/google        │
    │                                 │ ── redirect ─────────────────────▶ │ 2. login
    │                                 │ ◀── /login/oauth2/code/google ──── │
    │                                 │ 3. Spring valida el ID token
    │                                 │ 4. SuccessHandler: alta/actualiza Organizer,
    │                                 │    genera código de un solo uso (60 s)
    │ ◀── redirect a FRONTEND_URL/auth/callback?code=XYZ
    │ 5. POST /api/auth/exchange {code:"XYZ"}
    │ ◀── {accessToken (JWT 8 h), expiresAt, organizer}
    │ 6. guarda el JWT; desde ahora manda  Authorization: Bearer …
```

- El paso por un **código de un solo uso** evita poner el JWT en la URL (quedaría en el historial del navegador y en logs). Los códigos viven en memoria (`LoginCodeStore`) y expiran a los 60 s.
- El login contra Google/Microsoft es una navegación completa al dominio del backend, por lo que su cookie de sesión temporal es de primera parte y funciona aunque front y back estén en dominios distintos.

**JWT**

- Emisión con `NimbusJwtEncoder` y validación con `NimbusJwtDecoder` (vienen con OAuth2 Resource Server): no hace falta una librería JWT externa.
- HS256 con `JWT_SECRET`. Claims: `iss=planning-poker`, `sub=<organizerId>`, `name`, `email`, `iat`, `exp` (8 h).
- Sin refresh token: al vencer, el usuario vuelve a hacer login (con la sesión de Google/Microsoft ya abierta es un par de clics).
- En el frontend se guarda en `localStorage`. Contra: un ataque XSS podría leerlo; se mitiga con el escapado de React, no usando `dangerouslySetInnerHTML` y con una Content-Security-Policy en producción. Es un trade-off aceptado con fines de aprendizaje.

**Cadenas de filtros (`SecurityFilterChain`)**

1. `@Order(1)` — `/oauth2/**`, `/login/**`: `oauth2Login()` con success/failure handlers propios. Sesión `IF_REQUIRED` (Spring la necesita durante el intercambio OAuth).
2. `@Order(2)` — `/api/**`, `/ws/**`: `STATELESS`, CORS habilitado, CSRF deshabilitado (el organizador no usa cookies; la cookie de invitado es `SameSite=Lax`). `/api/auth/exchange`, `/api/public/**` y `/ws/**` públicos (el WebSocket se autentica a nivel STOMP); el resto de `/api/**` requiere JWT vía `oauth2ResourceServer().jwt()`.
3. Solo en `dev`: una cadena para `/h2-console/**` que la permita (y habilite frames del mismo origen).

**Google**

- Registro estándar (`spring.security.oauth2.client.registration.google`), scopes `openid, profile, email`.
- Redirect URI a registrar en Google Cloud Console: `http://localhost:8080/login/oauth2/code/google` (y la de producción en la fase 13).

**Microsoft (cuentas personales y de trabajo → tenant `common`)**

- En Microsoft Entra, registrar la app con "Cuentas de cualquier directorio organizativo y cuentas Microsoft personales".
- **No usar `issuer-uri`**: el documento de discovery de `common` trae un issuer con el placeholder `{tenantid}` y Spring falla al arrancar. Configurar los endpoints a mano:

```yaml
spring.security.oauth2.client:
  registration:
    microsoft:
      client-id: ${MICROSOFT_CLIENT_ID}
      client-secret: ${MICROSOFT_CLIENT_SECRET}
      client-name: Microsoft
      scope: openid, profile, email
      authorization-grant-type: authorization_code
      redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
  provider:
    microsoft:
      authorization-uri: https://login.microsoftonline.com/common/oauth2/v2.0/authorize
      token-uri: https://login.microsoftonline.com/common/oauth2/v2.0/token
      jwk-set-uri: https://login.microsoftonline.com/common/discovery/v2.0/keys
      user-info-uri: https://graph.microsoft.com/oidc/userinfo
      user-name-attribute: sub
```

- Como el `iss` del ID token varía según el tenant del usuario, agregar un validador propio (vía `OidcIdTokenDecoderFactory#setJwtValidatorFactory`) que verifique que `iss` tenga la forma `https://login.microsoftonline.com/{tid}/v2.0` y coincida con el claim `tid`.
- El claim `email` puede no venir en cuentas de Microsoft: usar `preferred_username` como alternativa. La identidad es siempre `(MICROSOFT, sub)`.
- **Riesgo:** los tenants corporativos (como el del banco) pueden exigir que un administrador apruebe apps externas. Si es así, los empleados verán un pedido de "aprobación del administrador" al entrar con su cuenta de trabajo. Las cuentas personales y Google no se ven afectadas.

**Cookie de invitado**

- Nombre `pp_guest_{CODE}`, valor = token aleatorio de 32 bytes (Base64URL, `SecureRandom`). En memoria solo se guarda su hash SHA-256.
- Atributos: `HttpOnly`, `SameSite=Lax`, `Path=/`, `Max-Age` 7 días, `Secure` en producción.
- Se envía en `POST /join` (set), en `GET /me`, en `POST /leave` y en el handshake de `/ws`. El frontend usa `fetch(..., { credentials: "include" })`.
- Ver §6.3: en producción requiere que front y back compartan dominio registrable.

**CORS**

- `allowedOrigins`: `FRONTEND_URL` (exacto, sin comodines).
- `allowedMethods`: GET, POST, PUT, PATCH, DELETE, OPTIONS.
- `allowedHeaders`: `Authorization`, `Content-Type`.
- `exposedHeaders`: `Content-Disposition` (para que el front lea el nombre del archivo exportado).
- `allowCredentials: true` (para la cookie de invitado).

**Otros**

- Bean Validation en todos los request (`@NotBlank`, `@Size`, etc.) y validación equivalente en los mensajes STOMP.
- Nunca loguear JWT, tokens de invitado ni secretos.

### 4.9 Expiración de salas

`RoomExpirationScheduler` con `@Scheduled(fixedDelay = 30s)` recorre las salas abiertas y delega la decisión en `RoomExpirationPolicy` (lógica pura, testeable con `Clock` fijo):

| Condición | Acción |
|---|---|
| `status=WAITING` y `now - createdAt ≥ 20 min` | Cerrar (`EMPTY_TIMEOUT`) |
| `status=ACTIVE`, `now - lastActivityAt ≥ 55 min` y sin aviso enviado | Enviar `CLOSING_WARNING` con `closesAt = lastActivityAt + 60 min` |
| `status=ACTIVE` y `now - lastActivityAt ≥ 60 min` | Cerrar (`INACTIVITY_TIMEOUT`) |

- Cualquier evento de actividad (lista en RF-10.3) actualiza `lastActivityAt` y limpia `closingWarningSentAt`; el siguiente `STATE` lleva `closingWarningAt: null` y el front oculta el aviso.
- La precisión real es ±30 s, suficiente para este caso.

### 4.10 Errores

`GlobalExceptionHandler` (`@RestControllerAdvice`) devuelve `ProblemDetail` con `code`. El frontend traduce el `code` a un mensaje en español.

| code | HTTP | Cuándo |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Campos inválidos (incluye detalle por campo) |
| `UNAUTHORIZED` | 401 | JWT ausente, inválido o vencido |
| `NOT_FOUND` | 404 | Recurso inexistente o de otro organizador |
| `ROOM_NOT_FOUND` | 404 | Código de sala inexistente |
| `ROOM_CLOSED` | 410 | Sala cerrada |
| `NAME_TAKEN` | 409 | Nombre en uso en la sala |
| `ROOM_FULL` | 409 | Sala con 50 participantes |
| `ROOM_LIMIT_REACHED` | 409 | Ya tiene 5 salas abiertas |
| `TEAM_ARCHIVED` | 409 | Equipo archivado usado para crear sala |
| `DUPLICATE_NAME` | 409 | Equipo/plantilla con nombre repetido |
| `EXPORT_LIMIT_EXCEEDED` | 400 | Más de 200 sesiones |
| `LOGIN_CODE_INVALID` | 400 | Código de login vencido o ya usado |
| `FORBIDDEN_ACTION` | 403 / `ERROR` STOMP | Acción reservada al organizador (revelar, crear historia, expulsar…) |
| `INVALID_STATE` | 409 / `ERROR` STOMP | Acción que no corresponde al estado actual (revelar sin historia activa, votar una ronda ya revelada, etc.) |

En STOMP los mismos `code` viajan en el mensaje `ERROR` a `/user/queue/room-events`.

### 4.11 Exportación

- `ExportQueryRepository`: una sola consulta (JPQL o SQL nativo) que une `voting_session → story → voting_round → vote`, filtra por organizador e ids, y devuelve `ExportRow` (record plano con las 10 columnas del RF-14.4), ordenada según RF-14.7.
- **CSV:** Commons CSV con separador `;`, encabezados en español, BOM (`\uFEFF`) al inicio, UTF-8, `Sí`/`No` para voto en blanco. Se escribe directo al `OutputStream` de la respuesta.
- **PDF:** OpenPDF 3.x, A4 horizontal, `PdfPTable` de 10 columnas con encabezado repetido en cada página (`setHeaderRows(1)`), filas alternadas en gris suave, encabezado con fondo naranja oscuro (§5.6) y texto blanco. Pie con "Página N" mediante `PdfPageEventHelper`. Las fuentes estándar (Helvetica) soportan tildes y ñ.
- Fechas formateadas en `America/Buenos_Aires`.

### 4.12 Estrategia de tests

Cada fase termina con sus tests en verde. Tipos de test:

| Tipo | Herramienta | Qué cubre |
|---|---|---|
| Unitario | JUnit 5 + AssertJ | `Room` (nombres, votos, revelado, expulsión, reconexión), `RoomExpirationPolicy` con `Clock` fijo, `JwtService`, normalización de nombres, resumen de ronda, exportadores (CSV se parsea de vuelta; PDF se valida que se genera y tiene páginas) |
| Slice JPA | `@DataJpaTest` | Migraciones Flyway + repositorios + consulta de export (H2; desde la fase 12, Postgres con Testcontainers) |
| Slice web | `@WebMvcTest` + `spring-security-test` (`jwt()`) | Controllers, validaciones, autorización por dueño |
| Integración | `@SpringBootTest` + `WebSocketStompClient` | Flujo completo: unirse, votar, revelar, desconexión, expulsión |
| Frontend | Vitest + React Testing Library | Reducer de la sala, formulario de ingreso, traducción de errores |

No se testea la integración real con Google/Microsoft (se simula el usuario autenticado).

---

## 5. Frontend

### 5.1 Librerías

| Librería | Para qué |
|---|---|
| React 19 + TypeScript (modo `strict`) | UI |
| Vite | Servidor de desarrollo y build |
| Tailwind CSS v4 + shadcn/ui | Estilos y componentes (Button, Card, Dialog, Input, Textarea, Select, Table, Checkbox, DropdownMenu, Badge, Tooltip, Skeleton, Sonner para avisos) |
| lucide-react | Íconos (default de shadcn) |
| React Router | Rutas |
| TanStack Query | Llamadas REST con caché, estados de carga y reintentos |
| @stomp/stompjs | Cliente STOMP |
| react-hook-form + zod | Formularios y validación (integrados con shadcn) |
| Vitest + React Testing Library | Tests |

### 5.2 Estructura

```
client/src/
├── main.tsx                  # Entry point: providers (QueryClient, Theme, Router)
├── App.tsx                   # Definición de rutas
├── index.css                 # Tailwind + tokens de color (claro/oscuro)
├── lib/
│   ├── api.ts                # fetch con base URL, token y manejo de errores ProblemDetail
│   ├── auth.ts               # guardar/leer/borrar JWT, expiración
│   ├── errors.ts             # code → mensaje en español
│   └── utils.ts              # cn() de shadcn, formateo de fechas
├── components/
│   ├── ui/                   # Generados por shadcn (no editar lógica a mano)
│   ├── layout/               # AppShell, Header, ThemeToggle, ProtectedRoute
│   └── poker/                # PokerCard, CardHand, ParticipantSeat
├── features/
│   ├── auth/                 # LoginPage, AuthCallbackPage, useAuth
│   ├── dashboard/            # DashboardPage, OpenRoomsList, CreateRoomDialog
│   ├── teams/                # TeamsPage, TeamForm, TemplateForm, ScaleEditor
│   ├── room/                 # RoomPage, JoinForm, VotingTable, OrganizerControls,
│   │                         # RoundSummary, ClosingWarningBanner, roomReducer, useRoomConnection
│   └── history/              # HistoryPage, HistoryFilters, SessionDetailPage, ExportBar
└── types/                    # Tipos de la API (espejo de los DTOs del backend)
```

### 5.3 Rutas

| Ruta | Página | Acceso |
|---|---|---|
| `/` | Inicio: explicación breve, "Ingresar con Google/Microsoft", campo para código de sala | Público |
| `/auth/callback` | Intercambia `code` por JWT y redirige a `/app` | Público |
| `/app` | Panel: salas abiertas + crear sala | Organizador |
| `/app/teams` | Equipos y plantillas | Organizador |
| `/app/history` | Historial con filtros, selección y exportación | Organizador |
| `/app/history/:sessionId` | Detalle de sesión, notas, replicar, guardar como plantilla | Organizador |
| `/r/:code` | Sala: si hay JWT del dueño → vista organizador; si hay cookie válida → reconexión; si no → formulario de nombre | Público |

### 5.4 Estado y comunicación

- **Datos REST** (equipos, historial, salas abiertas): TanStack Query. Nada de estado global manual.
- **Sala en vivo:** hook `useRoomConnection(code)` que abre el cliente STOMP, se suscribe a `/topic/rooms/{code}` y `/user/queue/room-events`, y despacha cada mensaje a un `useReducer` (`roomReducer`). El reducer reemplaza el estado con cada `STATE` y maneja `CLOSING_WARNING`, `CLOSED`, `KICKED`, `ERROR`.
- **Reconexión:** `@stomp/stompjs` reintenta solo (`reconnectDelay`). Mientras reconecta se muestra un indicador "Reconectando…".
- **401:** `api.ts` borra el token y redirige a `/` con el mensaje "Tu sesión venció".
- **Descargas:** como el export requiere el header `Authorization`, se hace `fetch` → `blob` → enlace temporal con el nombre de `Content-Disposition`.

Variables (`client/.env.example`):

```
VITE_API_URL=http://localhost:8080
VITE_WS_URL=ws://localhost:8080/ws
```

(Las variables `VITE_*` terminan en el JavaScript público: nunca poner secretos ahí.)

### 5.5 Pantalla de la sala

- **Encabezado:** título, equipo, código con botón "Copiar enlace", indicador de conexión, botón de tema.
- **Mesa (centro):** grilla de participantes. Cada lugar muestra nombre, estado (votó ✓ / pensando / desconectado, con ícono además de color) y, al revelar, su carta. El organizador se distingue con un badge.
- **Panel de la historia:** título, nota (solo lectura para invitados) y, tras revelar, el resumen (distribución en barras, promedio, consenso).
- **Controles del organizador:** crear historia, revelar, revotar, cerrar historia con selector de estimación final (preseleccionada la sugerida), editar nota, menú por participante con "Expulsar", "Cerrar sala" con confirmación.
- **Mano de cartas (abajo):** cartas de la escala + carta en blanco. En celular, fila con scroll horizontal fija abajo.
- **Avisos:** banner de cierre por inactividad con "Mantener activa"; pantallas completas para "Sala cerrada" y "Te retiraron de la sala".

### 5.6 Diseño visual

**Principios:** sobrio y elegante. Mucho espacio en blanco, un único color de acento (naranja), bordes finos, sombras suaves, esquinas redondeadas medias (`rounded-lg`/`rounded-xl`), sin gradientes ni decoraciones. Tipografía **Inter**, con números tabulares en las cartas.

**Paleta naranja** — basada en `#FA6400`, el naranja que se asocia a la marca Galicia (dato de referencia pública; si hay acceso al manual de marca interno del banco, validar el valor exacto ahí):

| Token | Hex | Uso |
|---|---|---|
| `orange-50` | `#FFF4EC` | Fondo de carta seleccionada (claro) |
| `orange-100` | `#FFE4D1` | Hover suave, badges |
| `orange-200` | `#FFC7A3` | Bordes de acento suaves |
| `orange-300` | `#FFA266` | Gráficos |
| `orange-400` | `#FF8233` | Gráficos, acento en modo oscuro |
| **`orange-500`** | **`#FA6400`** | **Color de marca:** borde de carta seleccionada, anillo de foco, isotipo, indicadores, títulos grandes |
| `orange-600` | `#C44B00` | **Botón primario** (con texto blanco) y enlaces sobre blanco |
| `orange-700` | `#A33E00` | Hover del botón primario |
| `orange-800` | `#7F3000` | Texto de acento sobre `orange-50` |
| `orange-900` | `#5C2300` | Fondo de acento en modo oscuro |

**Por qué el botón primario no usa `#FA6400`:** texto blanco sobre `#FA6400` tiene un contraste de ~3:1, que no alcanza el mínimo WCAG AA (4,5:1) para texto normal. `#C44B00` da ~4,8:1 y se sigue leyendo como el mismo naranja. `#FA6400` se usa donde no hay texto chico encima (bordes, foco, íconos, títulos grandes). Si se prioriza fidelidad total a la marca, se puede usar `#FA6400` en el botón con texto en negrita de 19 px o más.

**Neutros** (grises cálidos, combinan mejor con naranja que los grises azulados):

| Rol | Claro | Oscuro |
|---|---|---|
| Fondo | `#FFFFFF` | `#0C0A09` |
| Superficie (cards, paneles) | `#FAFAF9` | `#1C1917` |
| Borde | `#E7E5E4` | `#292524` |
| Texto principal | `#1C1917` | `#FAFAF9` |
| Texto secundario | `#57534E` | `#A8A29E` |
| Acento suave (hover, selección) | `orange-50` | `orange-900` |
| Primario (botón) | `orange-600` + texto blanco | `orange-600` + texto blanco |
| Anillo de foco | `orange-500` | `orange-400` |
| Destructivo | `#DC2626` | `#EF4444` |
| Éxito (consenso) | `#15803D` | `#22C55E` |

- Mapear estos valores a las variables de shadcn (`--background`, `--foreground`, `--card`, `--primary`, `--primary-foreground`, `--accent`, `--border`, `--ring`, `--destructive`, etc.) en `index.css`, convirtiendo a OKLCH.
- **Modo oscuro:** clase `dark` en `<html>`. Selector con tres opciones (claro / oscuro / sistema), guardado en `localStorage`, por defecto "sistema".
- El rojo destructivo se usa poco y siempre con ícono y texto, para no confundirlo con el naranja.

**Cartas de póker**

- Proporción 3:4, fondo de superficie, borde de 1 px, valor centrado grande y en semibold.
- Seleccionada: borde de 2 px `orange-500`, fondo `orange-50` (oscuro: `orange-900`) y leve elevación (`-translate-y-1` + sombra).
- Carta en blanco: borde punteado con el texto "En blanco".
- Revelado: giro de la carta (~300 ms). Respetar `prefers-reduced-motion` (sin animación).
- Hover y foco visibles; las cartas se pueden elegir con teclado.

**Marca:** la app tiene su propio nombre e isotipo simple (por ejemplo, una carta naranja estilizada). No usar el logo, el isotipo ni la tipografía del banco sin autorización del área de marca.

---

## 6. Entornos y despliegue

### 6.1 Local

| Servicio | URL |
|---|---|
| Backend | `http://localhost:8080` (`./mvnw spring-boot:run` con perfil `dev`) |
| Frontend | `http://localhost:5173` (`npm run dev`) |
| Consola H2 | `http://localhost:8080/h2-console` (o DBeaver contra el archivo en `server/data/`) |

En local, `localhost:5173` y `localhost:8080` son **orígenes distintos pero el mismo "sitio"** para el navegador, así que la cookie de invitado con `SameSite=Lax` funciona sin problemas.

### 6.2 Producción (fase 13)

- **Railway:** dos servicios del mismo repositorio, con *root directory* `server/` y `client/`.
  - `server`: build Maven, perfil `prod`.
  - `client`: build estático de Vite servido como sitio estático, con *fallback* a `index.html` para que funcionen rutas como `/r/K7MQ2X`.
- **Supabase (PostgreSQL):**
  - Usar la cadena **Session pooler** (puerto 5432, formato JDBC) con `sslmode=require`: la conexión directa es solo IPv6 y el *Transaction pooler* (6543) no es compatible con los prepared statements de Hibernate. Formato: `jdbc:postgresql://aws-X-REGION.pooler.supabase.com:5432/postgres?user=postgres.REF&password=...&sslmode=require`.
  - Crear las tablas en el esquema **`app`**, no en `public`: Supabase expone `public` como API REST pública.
  - Codificar en la URL los caracteres especiales de la contraseña (`&`, `#`, `?`, `%`, espacios).
  - **Pausa por inactividad:** los proyectos gratuitos se pausan tras 7 días con muy poca actividad. Como el equipo puede no usar la app durante una semana, el backend (perfil `prod`) ejecuta una vez por día una escritura en `app_heartbeat`.
  - El plan gratuito no tiene backups descargables: si los datos importan, hacer `pg_dump` periódico.
- **Costos reales:** Railway ya no tiene un plan gratuito que alcance para un backend Spring Boot encendido todo el día (el plan Free da USD 1 de crédito mensual). Lo realista es el plan **Hobby, USD 5/mes mínimo**, que incluye USD 5 de uso. Supabase Free alcanza para este volumen.

### 6.3 Decisión pendiente antes de la fase 13: dominio y cookies

`up.railway.app` está en la *Public Suffix List*. Eso significa que `client-xxx.up.railway.app` y `server-yyy.up.railway.app` son **sitios distintos** para el navegador, así que la cookie de invitado sería una cookie de terceros: con `SameSite=Lax` no se envía, y con `SameSite=None` Safari la bloquea por defecto. **La reconexión automática de invitados no funcionaría** con los dominios que da Railway por defecto.

Opciones:

| Opción | Cómo | Pros | Contras |
|---|---|---|---|
| **A (recomendada)** | Comprar un dominio propio y usar `app.midominio.com` (front) y `api.midominio.com` (back) como dominios custom en Railway | Mantiene la cookie `HttpOnly`; funciona en todos los navegadores | ~USD 10–15/año |
| B | Guardar el token de invitado en `localStorage` y enviarlo en el `CONNECT` de STOMP y en un header en REST | Gratis, funciona con dominios de Railway | Pierde la protección `HttpOnly` (decisión 6) |
| C | Servir el front desde el backend (mismo origen) | Gratis, sin CORS | Contradice la decisión de orígenes distintos |

El desarrollo (fases 1–12) no depende de esta decisión porque en local todo funciona. Si se elige B, el cambio está acotado a `GuestTokenService`, al handshake y a `lib/api.ts`.

---

## 7. Riesgos

| Riesgo | Mitigación |
|---|---|
| El tenant de Microsoft del banco exige aprobación de un administrador para apps externas | Probar temprano (fase 3) con una cuenta de trabajo. Si se bloquea, gestionar la aprobación con IT o usar Google/cuentas personales. |
| Diferencias H2 ↔ PostgreSQL | SQL portable en Flyway, `MODE=PostgreSQL`, y la fase 12 dedicada a migrar con tests contra Postgres real. |
| Tutoriales desactualizados (Spring Boot 3, OpenPDF viejo, Tailwind v3) | Advertencias en §2 y en `CLAUDE.md`. |
| Reinicio del servidor en medio de una sesión | Persistencia de cada ronda al revelar; cierre ordenado de sesiones al arrancar. |
| Pausa de Supabase | Heartbeat diario (§6.2). |
| Cookie de invitado bloqueada en producción | Decisión §6.3 antes de desplegar. |
