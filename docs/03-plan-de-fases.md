# Plan de fases — Planning Poker con historial

> **Versión:** 1.0 · 28/09/2026
> **Documentos relacionados:** `01-documento-funcional.md` (qué) · `02-documento-tecnico.md` (cómo)

---

## Estado

| Fase | Nombre | Estado |
|---|---|---|
| 0 | Preparación del entorno | ⬜ Pendiente |
| 1 | Esqueleto del monorepo | ⬜ Pendiente |
| 2 | Persistencia base | ⬜ Pendiente |
| 3 | Autenticación del organizador | ⬜ Pendiente |
| 4 | Equipos y plantillas | ⬜ Pendiente |
| 5 | Salas: dominio en memoria y REST | ⬜ Pendiente |
| 6 | Tiempo real con STOMP | ⬜ Pendiente |
| 7 | Frontend de la sala | ⬜ Pendiente |
| 8 | Expiración de salas | ⬜ Pendiente |
| 9 | Historial, notas y replicación | ⬜ Pendiente |
| 10 | Exportación CSV y PDF | ⬜ Pendiente |
| 11 | Pulido de UI y accesibilidad | ⬜ Pendiente |
| 12 | Migración a PostgreSQL (Docker + Testcontainers) | ⬜ Pendiente |
| 13 | Despliegue (Railway + Supabase) | ⬜ Pendiente |

Estados: ⬜ Pendiente · 🟨 En curso · ✅ Terminada. Actualizar esta tabla al cerrar cada fase.

---

## Cómo trabajar cada fase con Claude Code

1. **Sesión nueva por fase.** Arrancar con: *"Vamos a trabajar la fase N de docs/03-plan-de-fases.md"*. Claude Code lee `CLAUDE.md` y los documentos.
2. **Plan antes que código.** Pedir primero el plan de la fase (usar el modo plan): qué archivos crea o modifica y por qué. Revisarlo y corregirlo antes de aprobar.
3. **Entender, no solo recibir.** Al introducir algo nuevo (un hook de React, un filtro de Spring Security, un interceptor STOMP), pedir la explicación. Al terminar, pedir un resumen de qué hace cada archivo nuevo.
4. **Probar a mano** los criterios de aceptación, además de correr los tests.
5. **Commit al cerrar la fase** (o varios commits chicos durante). Formato sugerido: `feat(rooms): unirse a sala con nombre único`.
6. **Actualizar la tabla de estado** y, si se cambió alguna decisión, los documentos funcional o técnico. Los documentos tienen que reflejar lo que realmente se construyó.
7. Si surge algo que los documentos no cubren, **decidirlo explícitamente** y anotarlo; no dejar que se resuelva "de paso" en el código.

---

## Fase 0 — Preparación del entorno

**Objetivo:** tener todo instalado para empezar. La hacés vos, sin Claude Code.

- Instalar JDK 21 (Temurin), Node.js LTS (24.x), Git.
- IDE: IntelliJ IDEA Community para el backend (o VS Code con Extension Pack for Java) y VS Code para el frontend.
- Crear el repositorio en GitHub (vacío) y clonarlo.
- Copiar `CLAUDE.md` a la raíz y los tres documentos a `docs/`. Primer commit.
- Instalar Claude Code.

**Listo cuando:** `java -version` muestra 21, `node -v` muestra 24.x y el repo tiene la documentación commiteada.

---

## Fase 1 — Esqueleto del monorepo

**Objetivo:** backend y frontend levantan y se comunican.

**Incluye**
- `server/` generado con Spring Initializr (dependencias de §4.1 del técnico), groupId definitivo, perfiles `dev`/`prod`, lectura de `.env`, `.env.example`.
- Seguridad mínima provisoria: todo `/api/**` permitido (se cierra en la fase 3). CORS configurado para `FRONTEND_URL`.
- `GET /api/health` → `{status: "ok"}`.
- `client/` con Vite + React + TypeScript, Tailwind v4, shadcn/ui inicializado, alias `@/`.
- Tokens de color claro/oscuro de §5.6 en `index.css`, fuente Inter, `ThemeToggle` (claro/oscuro/sistema).
- Layout base (`AppShell` con header) y una página de inicio provisoria que muestra el resultado de `/api/health`.
- `.gitignore` raíz (incluye `server/data/`, `.env`, `node_modules/`, `target/`, `dist/`).
- `README.md` con cómo levantar cada parte.

**Criterios de aceptación**
- [ ] `./mvnw spring-boot:run` levanta en `:8080` con perfil `dev`.
- [ ] `npm run dev` levanta en `:5173` y muestra "Backend: ok" (llamada cross-origin funcionando).
- [ ] El botón de tema cambia entre claro y oscuro y se recuerda al recargar.
- [ ] Un botón de shadcn se ve con el naranja primario.

**Tests:** el test por defecto de contexto (`contextLoads`) pasa; `npm run build` compila sin errores.

**Vas a aprender:** estructura de un proyecto Spring Boot y de uno Vite/React, qué es CORS y por qué aparece con orígenes distintos, cómo funciona Tailwind v4 con variables CSS.

---

## Fase 2 — Persistencia base

**Objetivo:** esquema completo de la base y entidades JPA.

**Incluye**
- `V1__schema_inicial.sql` con todas las tablas de §4.4 en el esquema `app`.
- H2 en modo archivo con compatibilidad PostgreSQL.
- Entidades JPA: `Organizer`, `Team`, `EstimationTemplate`, `VotingSession`, `Story`, `VotingRound`, `Vote`. Enums para `provider`, `status`, `closeReason`, `voterRole`.
- `AttributeConverter` para `List<String>` ↔ JSON.
- Repositorios Spring Data.
- Bean `Clock` (UTC).

**Criterios de aceptación**
- [ ] La app arranca, Flyway aplica V1 y Hibernate valida el esquema (`ddl-auto=validate`) sin errores.
- [ ] Se ven las tablas desde DBeaver o la consola H2.

**Tests:** `@DataJpaTest` que guarda y recupera una sesión completa (organizador → equipo → plantilla → sesión → historia → ronda → votos) y verifica el converter de la escala.

**Vas a aprender:** migraciones versionadas con Flyway, mapeo de relaciones JPA (`@ManyToOne`, `@OneToMany`), por qué `ddl-auto=validate` y no `update`.

---

## Fase 3 — Autenticación del organizador

**Objetivo:** login con Google y Microsoft, JWT propio y rutas protegidas.

**Antes de empezar (manual):**
- Crear el cliente OAuth en Google Cloud Console con redirect `http://localhost:8080/login/oauth2/code/google`.
- Registrar la app en Microsoft Entra ("cuentas de cualquier directorio organizativo y cuentas Microsoft personales"), redirect `http://localhost:8080/login/oauth2/code/microsoft`, y crear un client secret.
- Cargar las credenciales en `server/.env`.

**Incluye**
- Las dos `SecurityFilterChain` de §4.8, configuración de Google y de Microsoft (`common`, endpoints manuales y validador de `iss`).
- `OAuth2LoginSuccessHandler`: alta/actualización del organizador, código de un solo uso, redirect al front. `FailureHandler` con redirect a `/?error=login`.
- `JwtService` (emitir con `NimbusJwtEncoder`), validación con Resource Server.
- `POST /api/auth/exchange`, `GET /api/me`.
- Front: botones de login en `/`, `/auth/callback`, guardado del token, `ProtectedRoute`, manejo global de 401, logout, nombre del organizador en el header.
- `/app` provisorio ("Hola, {nombre}").

**Criterios de aceptación**
- [ ] Login con Google funciona de punta a punta y crea el organizador en la base.
- [ ] Login con una cuenta Microsoft **personal** funciona.
- [ ] Login con una cuenta Microsoft **de trabajo** funciona (o se documenta si el tenant exige aprobación de administrador).
- [ ] Un segundo login con la misma cuenta no duplica el organizador.
- [ ] Sin token, `/app` redirige a `/`; con token vencido o inválido, la API responde 401 y el front vuelve al inicio.
- [ ] Un código de login no se puede usar dos veces.

**Tests:** unitarios de `JwtService` y `LoginCodeStore` (vencimiento, uso único); `@WebMvcTest` de `/api/me` con y sin JWT; test del validador de `iss` de Microsoft con tokens de ejemplo.

**Vas a aprender:** el flujo OAuth2 *authorization code*, qué es OIDC y el ID token, cómo se firma y valida un JWT, por qué dos cadenas de filtros, cómo proteger rutas en React.

**Supuestos a revisar:** S-01, S-14.

---

## Fase 4 — Equipos y plantillas

**Objetivo:** el organizador gestiona sus equipos y plantillas.

**Incluye**
- Endpoints de equipos, plantillas y `scale-presets` (§4.6), con validaciones (RF-02, RF-03) y verificación de dueño.
- `GlobalExceptionHandler` con `ProblemDetail` + `code` (§4.10).
- Front: página `/app/teams` con lista de equipos, crear/renombrar/archivar, plantillas por equipo con `ScaleEditor` (partir de un preset, agregar/quitar/reordenar valores).
- `lib/errors.ts` con los mensajes en español.

**Criterios de aceptación**
- [ ] CRUD completo desde la UI; los archivados se ocultan salvo que se pidan.
- [ ] No se puede crear un equipo con nombre repetido (sin distinguir mayúsculas); el error se muestra en el formulario.
- [ ] La escala valida 2–20 valores únicos de hasta 10 caracteres.
- [ ] Un organizador no puede ver ni modificar equipos de otro (responde 404).

**Tests:** `@WebMvcTest` de los controllers (validaciones, dueño); unitarios del servicio.

**Vas a aprender:** DTOs con `record`, Bean Validation, manejo centralizado de errores, TanStack Query (queries y mutations) y formularios con react-hook-form + zod.

---

## Fase 5 — Salas: dominio en memoria y REST

**Objetivo:** crear salas y que los invitados entren, todavía sin tiempo real.

**Incluye**
- Dominio puro: `Room`, `Participant`, normalización de nombres, `RoomCodeGenerator`, `RoomRegistry`.
- `RoomService`: crear sala (límite 5, persiste la sesión con snapshots), listar abiertas, cerrar manualmente.
- `GuestTokenService` y cookie de invitado (§4.8).
- Endpoints de §4.6 "Salas — organizador" y "Salas — públicas".
- Cierre de sesiones `OPEN` al arrancar (`SERVER_RESTART`).
- Front: `CreateRoomDialog` y `OpenRoomsList` en el panel (con el aviso del límite de 5); en `/r/:code`, el formulario de nombre con la advertencia de nombre duplicado y la detección de reconexión (`GET /me`). La mesa todavía es un placeholder con el nombre del participante.

**Criterios de aceptación**
- [ ] Crear hasta 5 salas; la sexta muestra el error y la lista de salas abiertas.
- [ ] Un invitado entra con un nombre; otro invitado con el mismo nombre (o `JOSE` vs `José`) ve la advertencia.
- [ ] El nombre del organizador no se puede usar.
- [ ] Recargar la página en el mismo navegador reconoce al invitado sin pedir el nombre.
- [ ] En otra ventana privada (simula otro dispositivo) se pide nombre y el original sigue bloqueado.
- [ ] "Salir de la sala" libera el nombre.
- [ ] Reiniciar el backend cierra las sesiones abiertas con motivo `SERVER_RESTART`.

**Tests:** unitarios exhaustivos de `Room` (duplicados, normalización, límite de 50, salida, reservas); `@WebMvcTest` de join (cookie seteada, 409s); test de límite de salas.

**Vas a aprender:** separar dominio de framework, concurrencia básica con `synchronized`, cookies `HttpOnly` y `SameSite`, `credentials: "include"` en `fetch`.

**Supuestos a revisar:** S-02, S-03, S-04.

---

## Fase 6 — Tiempo real con STOMP

**Objetivo:** la votación funciona en tiempo real (probada desde el backend).

**Incluye**
- `WebSocketConfig` (endpoint `/ws`, broker simple, prefijos), `HandshakeInterceptor` (cookie de invitado), `ChannelInterceptor` (CONNECT con JWT o cookie; validación de SUBSCRIBE).
- `RoomMessageController` con los destinos de §4.7 y verificación de rol.
- `RoomBroadcaster`: sobre `{type, payload}`, foto completa en cada cambio, votos ocultos hasta revelar.
- Seguimiento de conexiones (`SessionConnectedEvent` / `SessionDisconnectEvent`) y estado "organizador desconectado".
- Resumen de ronda (distribución, promedio, consenso, sugerida) al revelar.
- `SessionPersistenceService`: historia al crearla, ronda + votos al revelar, estimación final al cerrar historia.
- Expulsión (`KICKED` al usuario, invalidación de token, liberación de nombre).
- `PATCH /api/stories/{id}/note` con difusión a la sala si está abierta.

**Criterios de aceptación** (verificables con el test de integración)
- [ ] Dos invitados y el organizador conectados reciben el `STATE` al unirse cada uno.
- [ ] Un voto marca `hasVoted` para todos, sin exponer el valor.
- [ ] Un invitado no puede revelar (recibe `ERROR`).
- [ ] Al revelar, todos reciben los valores y el resumen; la ronda queda en la base.
- [ ] Un invitado que votó y se desconectó aparece como desconectado y su voto cuenta al revelar.
- [ ] Revotar abre la ronda 2 con votos vacíos; cerrar la historia guarda la estimación final.
- [ ] El expulsado recibe `KICKED`, se cierra su conexión y su nombre queda libre.

**Tests:** unitarios del resumen de ronda (con blancos, `?`, escalas no numéricas, empates); integración con `WebSocketStompClient` cubriendo los criterios.

**Vas a aprender:** WebSocket vs HTTP, el protocolo STOMP (CONNECT, SUBSCRIBE, SEND), brokers y destinos, cómo autenticar conexiones que no son HTTP.

**Supuestos a revisar:** S-05, S-06, S-07, S-08.

---

## Fase 7 — Frontend de la sala

**Objetivo:** la experiencia completa de votación en el navegador.

**Incluye**
- `useRoomConnection` + `roomReducer` (§5.4), indicador de reconexión.
- Pantalla de §5.5: mesa, `PokerCard`, `CardHand`, panel de historia, `RoundSummary`, controles del organizador, menú de expulsión, nota (editable para el organizador, lectura para invitados).
- Pantallas de "Sala cerrada" y "Te retiraron de la sala".
- Vista móvil (mano de cartas con scroll horizontal fija abajo).
- Animación de revelado con respeto a `prefers-reduced-motion`.

**Criterios de aceptación**
- [ ] Sesión completa de prueba con 3 navegadores (organizador + 2 invitados, uno en modo privado).
- [ ] Cortar el wifi de un invitado lo muestra desconectado; al volver se reconecta solo.
- [ ] Se puede votar cómodamente desde el celular (probar con el celular en la misma red usando la IP de la PC).
- [ ] Todo el flujo se puede hacer con teclado.

**Tests:** Vitest del `roomReducer` (cada tipo de mensaje) y del formulario de ingreso.

**Vas a aprender:** componentes, props y estado en React, `useReducer`, efectos y limpieza de conexiones (`useEffect`), diseño responsive con Tailwind.

**Supuestos a revisar:** S-10.

---

## Fase 8 — Expiración de salas

**Objetivo:** cierre automático por sala vacía e inactividad, con aviso previo.

**Incluye**
- `RoomExpirationPolicy` (pura) y `RoomExpirationScheduler` (§4.9).
- Registro de actividad en todos los eventos de RF-10.3.
- Destino `keep-alive`, mensajes `CLOSING_WARNING` y `CLOSED`.
- Front: `ClosingWarningBanner` con cuenta regresiva y "Mantener activa".
- Tiempos configurables por propiedades (para probar a mano con valores cortos, ej. 1 y 2 minutos).

**Criterios de aceptación**
- [ ] Con tiempos cortos configurados: la sala sin invitados se cierra sola; la sala inactiva muestra el aviso y luego se cierra.
- [ ] Votar o presionar "Mantener activa" oculta el aviso y reinicia el contador.
- [ ] Las sesiones cerradas quedan con el motivo correcto.

**Tests:** unitarios de la política con `Clock` controlado (cada fila de la tabla de §4.9 y los bordes exactos de 20/55/60 min).

**Vas a aprender:** tareas programadas en Spring, por qué inyectar el reloj hace testeable el tiempo.

**Supuestos a revisar:** S-09.

---

## Fase 9 — Historial, notas y replicación

**Objetivo:** consultar votaciones pasadas y reutilizar configuraciones.

**Incluye**
- `GET /api/sessions` (filtros y paginación), `GET /api/sessions/{id}`, `replicate`, `save-as-template`.
- Front: `/app/history` con filtros (equipo con archivados, fechas, texto), tabla paginada; `/app/history/:sessionId` con historias, rondas, votos, resumen, estimación final y nota editable; botones "Nueva votación con esta configuración" y "Guardar como plantilla".
- Panel `/app` terminado: salas abiertas + accesos rápidos.

**Criterios de aceptación**
- [ ] Filtrar por un equipo archivado muestra sus sesiones con el nombre que tenía entonces.
- [ ] Editar una nota desde el historial persiste y, si la sala sigue abierta, la ven los participantes.
- [ ] Replicar crea una sala con la misma escala aunque la plantilla original se haya modificado; respeta el límite de 5.
- [ ] Un organizador no puede ver sesiones de otro.

**Tests:** `@DataJpaTest` de la consulta con filtros; `@WebMvcTest` de dueño y paginación.

**Supuestos a revisar:** S-11.

---

## Fase 10 — Exportación CSV y PDF

**Objetivo:** exportar varias sesiones en una tabla.

**Incluye**
- `ExportQueryRepository`, `CsvExporter`, `PdfExporter`, `POST /api/exports` (§4.11).
- Front: casillas de selección en el historial, "Seleccionar todas las del filtro actual", barra con contador y botones "Exportar CSV" / "Exportar PDF", descarga vía `blob`.

**Criterios de aceptación**
- [ ] El CSV abre directo en Excel en español, con columnas separadas y tildes correctas.
- [ ] El PDF muestra la tabla en A4 horizontal, con encabezado repetido y número de página.
- [ ] Exportar sesiones de dos equipos distintos produce una sola tabla con ambos.
- [ ] Más de 200 sesiones → mensaje de error claro.

**Tests:** `CsvExporter` (parsear el resultado y comparar filas, BOM, separador); `PdfExporter` (genera bytes válidos y la cantidad de páginas esperada para N filas); consulta de export con orden correcto.

**Supuestos a revisar:** S-12, S-13.

---

## Fase 11 — Pulido de UI y accesibilidad

**Objetivo:** que se vea y se sienta terminado.

**Incluye**
- Estados vacíos (sin equipos, sin sesiones, sala sin historia), *skeletons* de carga, mensajes de error amables, toasts (Sonner) para acciones.
- Revisión de modo oscuro en todas las pantallas.
- Auditoría de contraste (AA) y navegación por teclado; `aria-label` en botones de solo ícono.
- Revisión responsive (360 px, tablet, escritorio).
- Página de inicio final con isotipo propio.

**Criterios de aceptación**
- [ ] Lighthouse (Accesibilidad) ≥ 90 en inicio, panel, sala e historial.
- [ ] Ninguna pantalla con scroll horizontal a 360 px.

---

## Fase 12 — Migración a PostgreSQL (Docker + Testcontainers)

**Objetivo:** que la app funcione sobre PostgreSQL real antes de desplegar.

**Incluye**
- Instalar Docker Desktop.
- `docker-compose.yml` en la raíz con un PostgreSQL local.
- Perfil `local-pg` (o `prod` con variables locales) apuntando a ese Postgres.
- Correr Flyway contra Postgres y corregir incompatibilidades si aparecen.
- Tests de integración y `@DataJpaTest` usando Testcontainers PostgreSQL (se mantiene H2 para el día a día si se quiere).

**Criterios de aceptación**
- [ ] `docker compose up -d` + backend con Postgres: todos los flujos funcionan.
- [ ] Todos los tests pasan contra Postgres con Testcontainers.

**Vas a aprender:** qué es un contenedor y una imagen, `docker compose`, por qué conviene testear contra la base real.

---

## Fase 13 — Despliegue (Railway + Supabase)

**Objetivo:** la app en internet para el equipo.

**Antes de empezar:** resolver la **decisión de dominio y cookies** (§6.3 del técnico). Recomendado: dominio propio con `app.` y `api.`.

**Incluye**
- Proyecto en Supabase; cadena JDBC del *Session pooler* con `sslmode=require`; esquema `app`.
- Railway: plan Hobby, dos servicios (`server/` y `client/`), dominios custom. En `server`, variables reales `SPRING_PROFILES_ACTIVE=prod`, `SPRING_DATASOURCE_URL` y las del `.env.example`.
- Redirect URIs de producción en Google y Microsoft (`https://api.<dominio>/login/oauth2/code/...`).
- `FRONTEND_URL`, `VITE_API_URL`, `VITE_WS_URL` de producción; cookie `Secure`.
- Heartbeat diario a `app_heartbeat` (evita la pausa de Supabase).
- Content-Security-Policy básica en el sitio del front.

**Criterios de aceptación** (smoke test en producción)
- [ ] Login con Google y Microsoft.
- [ ] Sala con 3 personas en redes distintas, incluido un iPhone con Safari (verifica la cookie de invitado).
- [ ] Reconexión automática de un invitado.
- [ ] Historial y exportación.
- [ ] Reiniciar el servicio `server` en Railway cierra las sesiones abiertas con motivo correcto.

**Vas a aprender:** variables de entorno por entorno, DNS y dominios, proxies inversos (`forward-headers-strategy`), diferencias entre desarrollo y producción.
