# CLAUDE.md

Planning poker para equipos con cuentas de organizador, historial, plantillas por equipo, notas y exportación CSV/PDF. Inspirado en planfree.dev, reimplementado con Spring Boot + React. Monorepo: `server/` (backend) y `client/` (frontend).

## Documentación — leer antes de trabajar

- `docs/01-documento-funcional.md` — qué hace la app. **Fuente de verdad de las reglas de negocio.**
- `docs/02-documento-tecnico.md` — stack, arquitectura, modelo de datos, API, STOMP, seguridad, diseño visual.
- `docs/03-plan-de-fases.md` — orden de construcción y estado de cada fase.

## Forma de trabajo

1. Se trabaja **una fase por vez**, según `docs/03-plan-de-fases.md`. No adelantar trabajo de fases futuras.
2. Antes de escribir código, presentar un plan breve de la fase (archivos a crear o modificar y por qué) y esperar aprobación.
3. El desarrollador conoce Java y Spring, pero está aprendiendo React, Spring Security/OAuth2, WebSockets/STOMP y Docker. Al introducir un concepto nuevo de esas áreas, explicarlo en 2 a 4 frases. Al terminar, resumir qué hace cada archivo nuevo.
4. Si los documentos no cubren algo o se contradicen, **preguntar**. No inventar reglas de negocio.
5. No agregar dependencias que no estén en el documento técnico sin preguntar.
6. Una fase termina con los criterios de aceptación cumplidos y los tests en verde. Al cerrarla, actualizar la tabla de estado de `docs/03-plan-de-fases.md` y reflejar en los documentos cualquier decisión que haya cambiado.

## Convenciones

- Código (clases, métodos, variables, endpoints, tablas) en **inglés**. Textos de la interfaz en **español rioplatense** con voseo ("Elegí", "Ingresá").
- Backend: Java 21, **Spring Boot 4.1.x**. No copiar configuración de Boot 2/3 sin verificar (Jackson 3 usa `tools.jackson.*`; Spring Security 7 solo acepta DSL con lambdas; Hibernate 7).
- Sin Lombok. DTOs como `record`.
- El dominio de salas (`room/`, salvo controllers y `ws/`) no depende de Spring.
- Todo lo que dependa del tiempo recibe un `java.time.Clock` inyectado.
- El esquema de base lo maneja **Flyway** (`ddl-auto=validate`). SQL portable entre H2 (modo PostgreSQL) y PostgreSQL. Tablas en el esquema `app`.
- PDF: **OpenPDF 3.x** con imports `org.openpdf.*` (no `com.lowagie.*`).
- Frontend: TypeScript `strict`, componentes funcionales, Tailwind v4 (configuración en CSS), shadcn/ui en `src/components/ui/`. REST con TanStack Query; sala en vivo con `useReducer`.
- Colores: usar los tokens de `index.css` (§5.6 del técnico), nunca hex sueltos en componentes.

## Reglas de seguridad que no se negocian

- Los valores de votos no revelados **nunca** se envían a los clientes.
- Todo endpoint con id verifica que el recurso pertenezca al organizador autenticado (si no, 404).
- No commitear secretos: `.env` está en `.gitignore`; mantener `.env.example` actualizado.
- No loguear JWT, tokens de invitado ni secretos.

## Comandos

```bash
# Backend (desde server/ — el .env y la base H2 son rutas relativas a esa carpeta)
./mvnw spring-boot:run          # perfil dev por defecto (spring.profiles.default)
./mvnw test

# Frontend (desde client/)
npm run dev
npm run build
npm test
```
