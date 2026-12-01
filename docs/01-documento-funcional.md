# Documento funcional — Planning Poker con historial

> **Versión:** 1.0 · 28/09/2026
> **Estado:** aprobado para desarrollo. Los puntos de la sección 10 son supuestos que conviene validar antes de la fase en la que se implementan.
> **Documentos relacionados:** `02-documento-tecnico.md` (cómo se construye) · `03-plan-de-fases.md` (en qué orden)

---

## 1. Objetivo

Aplicación web de *planning poker* para equipos, inspirada en [planfree.dev](https://github.com/LukeGarrigan/planfree.dev). Un organizador crea una sala, comparte un enlace y los integrantes del equipo estiman historias de usuario votando en tiempo real.

El proyecto original es completamente efímero y nadie tiene cuenta. Esta versión agrega:

- **Cuenta para el organizador**, con login de Google o Microsoft.
- **Historial persistente** de todas sus votaciones, consultable en cualquier momento.
- **Equipos y plantillas** de configuración reutilizables.
- **Notas por historia.**
- **Exportación** del historial a CSV y PDF.
- **Cierre automático** de salas vacías o inactivas.

Uso previsto: interno, en equipos de trabajo (hasta ~100 usuarios en total). También funciona como proyecto de portfolio.

---

## 2. Roles

| Rol | Cómo accede | Qué puede hacer |
|---|---|---|
| **Organizador** | Login con Google o Microsoft (cuentas personales y de trabajo/escuela). No hay registro manual: la cuenta se crea sola en el primer login. | Gestionar equipos y plantillas, crear y cerrar salas, moderar la votación, votar, expulsar invitados, escribir notas, consultar y exportar su historial. |
| **Invitado** | Enlace o código de sala + un nombre. Sin cuenta. | Unirse a una sala abierta y votar. |

**Votante** = cualquier persona que emite un voto en una sala: los invitados y, si lo decide, el organizador.

---

## 3. Glosario

| Término | Definición |
|---|---|
| **Sala** | Espacio de votación en tiempo real, identificado por un código corto (ej. `K7MQ2X`). Existe mientras está abierta. |
| **Sesión de votación** | Registro persistente de una sala. Se crea al abrir la sala y queda en el historial cuando se cierra. |
| **Historia** | Ítem a estimar dentro de una sesión (ej. "Login con Microsoft"). Tiene una nota opcional y una estimación final. |
| **Ronda** | Una votación sobre una historia. Una historia puede tener varias rondas si el organizador decide revotar. |
| **Voto** | Valor elegido por un votante en una ronda. |
| **Voto en blanco** | Carta vacía. Queda registrado (se sabe quién votó en blanco) pero no cuenta para promedio ni consenso. |
| **Equipo** | Agrupador definido por el organizador (ej. "Squad Pagos"). |
| **Plantilla** | Configuración reutilizable de la estructura de votación (la escala de cartas), asociada a un equipo. |
| **Escala** | Lista ordenada de valores de las cartas (ej. Fibonacci `0, 1, 2, 3, 5, 8, 13, 21, ?`). |

---

## 4. Requerimientos funcionales

### RF-01 · Autenticación del organizador

- **RF-01.1** El organizador inicia sesión con Google o con Microsoft. Microsoft acepta cuentas personales y de trabajo/escuela.
- **RF-01.2** En el primer login la cuenta se crea automáticamente con el nombre y email que informa el proveedor.
- **RF-01.3** La identidad de una cuenta es *proveedor + identificador del proveedor*, no el email (el email puede cambiar o no venir informado).
- **RF-01.4** La sesión dura 8 horas. Al vencer, el organizador vuelve a iniciar sesión. *(supuesto S-01)*
- **RF-01.5** El organizador puede cerrar sesión.

### RF-02 · Equipos

- **RF-02.1** El organizador crea, renombra y archiva equipos. El nombre es único entre sus equipos (sin distinguir mayúsculas).
- **RF-02.2** Archivar es una baja lógica: el equipo no se puede usar para salas nuevas, pero sigue apareciendo en los filtros del historial marcado como "(archivado)".
- **RF-02.3** Las sesiones pasadas conservan el nombre que tenía el equipo en ese momento, aunque luego se renombre o archive (ver RF-12.5).

### RF-03 · Plantillas

- **RF-03.1** Cada equipo puede tener varias plantillas.
- **RF-03.2** Una plantilla tiene nombre y escala. La escala tiene entre 2 y 20 valores únicos, de hasta 10 caracteres cada uno (ej. `1`, `0.5`, `XL`, `?`).
- **RF-03.3** Al crear una plantilla se puede partir de una escala predefinida y editarla: Fibonacci (`0, 1, 2, 3, 5, 8, 13, 21, ?`), Fibonacci modificada (`0, ½, 1, 2, 3, 5, 8, 13, 20, 40, 100, ?`), Talles (`XS, S, M, L, XL, XXL, ?`) y Potencias de 2 (`1, 2, 4, 8, 16, 32, ?`).
- **RF-03.4** La carta en blanco está siempre disponible y no forma parte de la escala.
- **RF-03.5** Editar o archivar una plantilla no modifica las sesiones pasadas que la usaron.

### RF-04 · Creación de salas

- **RF-04.1** El organizador crea una sala eligiendo equipo, plantilla y un título opcional (por defecto: `<Equipo> — <dd/mm/aaaa>`).
- **RF-04.2** Se genera un código de 6 caracteres sin caracteres ambiguos (sin `0/O`, `1/I/L`) y un enlace para compartir.
- **RF-04.3** Un organizador puede tener **como máximo 5 salas abiertas** al mismo tiempo. Si intenta abrir una sexta, ve un mensaje que lo explica y la lista de sus salas abiertas para entrar a alguna o cerrarla.
- **RF-04.4** Al crearse, la sala queda "esperando invitados" y se registra la sesión en el historial.

### RF-05 · Panel del organizador

- **RF-05.1** Al iniciar sesión, el organizador ve sus salas abiertas con: título, equipo, código, cantidad de participantes conectados y última actividad.
- **RF-05.2** Desde el panel puede entrar a una sala, copiar su enlace o cerrarla.
- **RF-05.3** El organizador puede reconectarse a sus salas desde cualquier dispositivo, porque se identifica con su cuenta.

### RF-06 · Ingreso de invitados

- **RF-06.1** Un invitado entra con el enlace de la sala o escribiendo el código en la página de inicio.
- **RF-06.2** Si la sala no existe o ya se cerró, ve un mensaje claro y no puede ingresar.
- **RF-06.3** El invitado escribe un nombre de 2 a 30 caracteres. Se eliminan espacios al inicio y al final, y los espacios repetidos se reducen a uno.
- **RF-06.4** **Nombres duplicados:** si el nombre ya está en uso en la sala (por otro invitado, conectado o no, o por el organizador), se muestra la advertencia *"Ese nombre ya está en uso en esta sala. Elegí otro para entrar."* y no puede ingresar hasta elegir otro. La comparación no distingue mayúsculas ni tildes (`José` = `jose`). *(supuesto S-02)*
- **RF-06.5** Un nombre queda reservado hasta que la sala se cierre, el invitado salga voluntariamente (RF-06.8) o el organizador lo expulse (RF-08).
- **RF-06.6** **Reconexión automática:** si el invitado se desconecta (cierra la pestaña, pierde conexión) y vuelve a entrar desde el **mismo navegador y dispositivo**, se reconecta automáticamente con su nombre, sin volver a escribirlo.
- **RF-06.7** Si entra desde **otro dispositivo o navegador**, se lo trata como invitado nuevo. Su nombre original sigue reservado, por lo que deberá elegir otro.
- **RF-06.8** El invitado puede salir voluntariamente con "Salir de la sala": su nombre se libera y se descarta su voto de la ronda en curso si aún no se reveló. *(supuesto S-03)*
- **RF-06.9** Una sala admite hasta 50 participantes. *(supuesto S-04)*

### RF-07 · Dinámica de votación

- **RF-07.1** El organizador crea una historia escribiendo su título (hasta 200 caracteres). Esto inicia la ronda 1 de esa historia. Hay una sola historia activa a la vez.
- **RF-07.2** Los votantes ven las cartas de la escala más la carta en blanco, y eligen una. Pueden cambiar su voto hasta que se revele. *(supuesto S-05)*
- **RF-07.3** Antes de revelar, todos ven **quién ya votó** pero no **qué votó**. Los valores no revelados nunca se envían a otros participantes, ni siquiera ocultos.
- **RF-07.4** **Solo el organizador revela** las cartas. Puede revelar aunque no hayan votado todos. *(supuesto S-06)*
- **RF-07.5** El voto de un invitado que se desconectó después de votar **cuenta igual** al revelar.
- **RF-07.6** Al revelar se muestran todos los votos y un resumen:
  - distribución de votos por valor;
  - promedio, calculado solo sobre votos numéricos (excluye blancos y valores no numéricos como `?`); si no hay votos numéricos, no se muestra;
  - indicador de consenso: todos los votos no blancos son iguales.
- **RF-07.7** La ronda revelada se guarda en el historial en ese mismo momento (si luego la sala se cierra de forma inesperada, no se pierde).
- **RF-07.8** Después de revelar, el organizador decide el camino:
  - **Revotar:** se abre una nueva ronda de la misma historia con los votos en cero.
  - **Cerrar la historia:** elige la estimación final entre los valores de la escala. El sistema sugiere el valor más votado; ante empate, el mayor según el orden de la escala. *(supuesto S-07)*
- **RF-07.9** Con la historia cerrada, el organizador puede crear la siguiente.
- **RF-07.10** El organizador participa como votante con el nombre de su cuenta. Puede votar un valor, votar en blanco (se abstiene explícitamente) o no votar.
- **RF-07.11** Quien no votó en una ronda no genera registro de voto en esa ronda.

### RF-08 · Expulsión de invitados

- **RF-08.1** El organizador puede expulsar a cualquier invitado, esté conectado o no.
- **RF-08.2** El invitado expulsado ve el mensaje *"El organizador te retiró de la sala"* y pierde la conexión. Su reconexión automática queda invalidada.
- **RF-08.3** Su nombre se libera y su voto de la ronda en curso (no revelada) se descarta. Los votos ya revelados se conservan en el historial.
- **RF-08.4** Puede volver a entrar como invitado nuevo; no hay bloqueo permanente. *(supuesto S-08)*

### RF-09 · Organizador desconectado

- **RF-09.1** Si el organizador se desconecta, la sala sigue abierta.
- **RF-09.2** Los invitados ven el aviso *"El organizador está desconectado"* y pueden seguir votando la historia activa, pero nadie puede revelar ni crear historias hasta que vuelva.
- **RF-09.3** Las reglas de cierre automático (RF-10) siguen aplicando.

### RF-10 · Cierre de salas

- **RF-10.1** **Manual:** el organizador puede cerrar la sala en cualquier momento, con confirmación.
- **RF-10.2** **Sala vacía:** si pasan **20 minutos** desde la creación sin que se una ningún invitado, la sala se cierra. La presencia del organizador no cuenta como invitado.
- **RF-10.3** **Inactividad:** una vez que se unió al menos un invitado, si pasan **60 minutos sin actividad**, la sala se cierra. Cuenta como actividad cualquier evento de la sala:
  - un participante se une, se reconecta, se desconecta o sale;
  - alguien vota o cambia su voto;
  - el organizador crea una historia, revela, revota, cierra una historia, expulsa a alguien o edita una nota;
  - alguien presiona "Mantener activa".
- **RF-10.4** **Aviso previo:** a los 55 minutos sin actividad, todos los participantes ven *"La sala se cerrará en 5 minutos por inactividad"* con el botón **"Mantener activa"**, que puede presionar cualquier participante. *(supuesto S-09)* Cualquier actividad cancela el aviso y reinicia el contador.
- **RF-10.5** Las salas no tienen límite máximo de vida: mientras haya actividad, siguen abiertas.
- **RF-10.6** Al cerrarse una sala:
  - todos los conectados ven *"La sala fue cerrada"* con el motivo;
  - la ronda en curso, si no fue revelada, se descarta;
  - la sesión queda en el historial con fecha y motivo de cierre (manual, sala vacía, inactividad o reinicio del servidor).
- **RF-10.7** **Reinicio del servidor:** las salas abiertas se pierden (se acepta este comportamiento). Al volver a arrancar, las sesiones que figuraban abiertas se marcan como cerradas por "reinicio del servidor". Las rondas ya reveladas quedan en el historial.

### RF-11 · Notas por historia

- **RF-11.1** Cada historia puede tener una nota de texto plano de hasta 2000 caracteres.
- **RF-11.2** Solo el organizador crea y edita notas, durante la sala y después desde el historial, sin límite de tiempo.
- **RF-11.3** Durante la sala, los invitados ven la nota de la historia activa en modo solo lectura. *(supuesto S-10)*

### RF-12 · Historial

- **RF-12.1** El organizador ve la lista de sus sesiones, de la más reciente a la más antigua, paginada.
- **RF-12.2** Filtros: equipo (incluye archivados), rango de fechas y texto en el título.
- **RF-12.3** Cada fila muestra: fecha, título, equipo, cantidad de historias y estado (abierta / motivo de cierre).
- **RF-12.4** El detalle de una sesión muestra las historias en orden, cada una con sus rondas, el voto de cada votante, el resumen de cada ronda, la estimación final y la nota (editable).
- **RF-12.5** Cada sesión guarda una **copia de los datos del momento**: nombre del equipo, nombre de la plantilla y escala usada. Renombrar o archivar equipos y plantillas no altera el historial.
- **RF-12.6** Un organizador solo puede ver sus propias sesiones.
- **RF-12.7** En esta versión no se pueden eliminar sesiones del historial. *(supuesto S-11)*

### RF-13 · Replicar una votación y guardar plantillas

- **RF-13.1** Desde una sesión del historial, "Nueva votación con esta configuración" crea una sala nueva con el mismo equipo y la misma escala. Copia **solo la configuración**: no copia historias, votos, notas ni invitados.
- **RF-13.2** Se usa la escala guardada en la sesión, aunque la plantilla original se haya modificado o archivado.
- **RF-13.3** Si el equipo original está archivado, se pide elegir un equipo activo.
- **RF-13.4** Aplica el límite de 5 salas abiertas (RF-04.3).
- **RF-13.5** "Guardar como plantilla" crea una plantilla nueva con la escala de esa sesión, en el equipo que elija el organizador.

### RF-14 · Exportación

- **RF-14.1** En el historial, el organizador selecciona sesiones con casillas de verificación. Hay una opción "Seleccionar todas las del filtro actual". Los filtros (especialmente por equipo) facilitan elegir solo las de un equipo, pero se pueden mezclar equipos.
- **RF-14.2** Las sesiones seleccionadas se exportan **juntas en una sola tabla**, en CSV o en PDF.
- **RF-14.3** Granularidad: **una fila por voto**.
- **RF-14.4** Columnas, en este orden:

  | Columna | Contenido |
  |---|---|
  | Equipo | Nombre del equipo al momento de la sesión |
  | Sesión | Título de la sesión |
  | Fecha | Fecha y hora de inicio de la sesión (`dd/mm/aaaa HH:mm`, hora de Argentina) |
  | Historia | Título de la historia |
  | Nota | Nota de la historia (vacía si no tiene) |
  | Ronda | Número de ronda (1, 2, …) |
  | Votante | Nombre del votante (invitado u organizador) |
  | Valor | Valor votado (vacío si fue en blanco) |
  | Voto en blanco | `Sí` / `No` |
  | Estimación final | Estimación final de la historia (vacía si no se cerró) |

  *(Las columnas "Ronda" y "Estimación final" son un agregado a lo acordado; ver supuesto S-12.)*

- **RF-14.5** **CSV:** codificación UTF-8 con BOM y separador `;`, para que abra directamente en Excel configurado en español.
- **RF-14.6** **PDF:** tabla simple en A4 horizontal, con título "Historial de votaciones", fecha de generación y número de página. Si la tabla no entra en una página, continúa en las siguientes repitiendo el encabezado.
- **RF-14.7** Orden de las filas: fecha de sesión, orden de la historia, número de ronda, nombre del votante.
- **RF-14.8** Las historias sin rondas reveladas no generan filas (no tienen votos).
- **RF-14.9** Máximo 200 sesiones por exportación. *(supuesto S-13)*
- **RF-14.10** Nombre del archivo: `votaciones_AAAAMMDD_HHmm.csv` / `.pdf`.

---

## 5. Flujos principales

### Flujo A — El organizador conduce una votación

1. Inicia sesión con Google o Microsoft y llega a su panel.
2. Crea una sala eligiendo equipo y plantilla, y copia el enlace.
3. Comparte el enlace en la reunión. Los invitados se van uniendo y aparecen en la mesa.
4. Crea la primera historia. Todos votan; la mesa muestra quién ya votó.
5. Revela las cartas. Ve la distribución, el promedio y si hubo consenso.
6. Si no hubo acuerdo, revota. Si hubo, cierra la historia con la estimación final y, si hace falta, escribe una nota.
7. Repite con las siguientes historias y al final cierra la sala.
8. Más tarde, entra al historial, filtra por equipo, selecciona sesiones y exporta un CSV.

### Flujo B — Un invitado se une

1. Abre el enlace. Ve el título de la sala y un campo para su nombre.
2. Escribe "Juan". Si ya hay un "Juan" en la sala, ve la advertencia y elige otro nombre.
3. Entra a la mesa y vota cuando hay una historia activa.

### Flujo C — Un invitado pierde la conexión

1. Se le corta el wifi después de votar. En la mesa aparece como desconectado; su voto sigue contando.
2. Vuelve a abrir el enlace en el mismo navegador y queda reconectado como "Juan", sin escribir el nombre.
3. Si en cambio abre el enlace desde el celular, debe elegir otro nombre (por ejemplo, "Juan cel").

---

## 6. Reglas de negocio consolidadas

| # | Regla | Valor |
|---|---|---|
| RN-01 | Salas abiertas simultáneas por organizador | Máximo 5 |
| RN-02 | Cierre por sala sin invitados | 20 min desde la creación |
| RN-03 | Cierre por inactividad | 60 min sin eventos |
| RN-04 | Aviso previo al cierre por inactividad | 5 min antes (a los 55 min) |
| RN-05 | Vida máxima de una sala | Sin límite |
| RN-06 | Nombre de invitado | 2–30 caracteres, único en la sala, reservado hasta cierre, salida o expulsión |
| RN-07 | Participantes por sala | Máximo 50 |
| RN-08 | Quién revela | Solo el organizador |
| RN-09 | Voto de un desconectado | Cuenta |
| RN-10 | Voto en blanco | Se registra, no cuenta para promedio ni consenso |
| RN-11 | Título de historia | Hasta 200 caracteres |
| RN-12 | Nota de historia | Hasta 2000 caracteres, solo la edita el organizador, siempre editable |
| RN-13 | Escala | 2–20 valores únicos, de hasta 10 caracteres |
| RN-14 | Sesiones por exportación | Máximo 200 |
| RN-15 | Duración de la sesión del organizador | 8 horas |

---

## 7. Modelo conceptual de datos

```
Organizador 1───* Equipo 1───* Plantilla
     │                │
     │                └──────────┐
     1                           │ (referencia + copia de datos)
     *                           │
Sesión de votación ──────────────┘
     1
     *
  Historia (título, nota, estimación final)
     1
     *
   Ronda (número, fecha de revelado)
     1
     *
   Voto (nombre del votante, rol, valor, en blanco)
```

- Los invitados **no** se guardan como entidad: su nombre queda como texto dentro de cada voto.
- Las salas abiertas (quién está conectado, votos aún no revelados, nombres reservados) viven solo en memoria del servidor. Lo que se guarda en la base es la sesión, sus historias y las rondas reveladas.

---

## 8. Requerimientos no funcionales

| # | Requerimiento |
|---|---|
| RNF-01 | **Escala:** hasta ~100 organizadores/invitados en total y pocas salas simultáneas. No se requiere alta disponibilidad. |
| RNF-02 | **Tiempo real:** un cambio (voto, revelado, ingreso) se ve en todos los participantes en menos de 1 segundo en condiciones normales. |
| RNF-03 | **Idioma:** interfaz en español rioplatense (voseo: "Elegí", "Ingresá"). |
| RNF-04 | **Diseño:** sobrio y elegante, basado en naranja y blanco en línea con la identidad visual de Galicia, con modo claro y oscuro. Responsive: se debe poder votar cómodamente desde el celular. |
| RNF-05 | **Accesibilidad:** contraste mínimo WCAG AA en textos, navegación completa por teclado, la información nunca depende solo del color. |
| RNF-06 | **Seguridad:** cada organizador accede solo a sus datos; los votos no revelados nunca salen del servidor; los textos tienen límites de tamaño. |
| RNF-07 | **Fechas:** se guardan en UTC y se muestran y exportan en hora de Argentina (America/Buenos_Aires). |
| RNF-08 | **Navegadores:** últimas versiones de Chrome, Edge, Firefox y Safari (escritorio y móvil). |

---

## 9. Fuera de alcance (versión 1)

- Co-organizadores o transferencia de una sala a otro organizador.
- Cuentas para invitados.
- Conservar las salas abiertas ante un reinicio del servidor.
- Integración con Jira o Azure DevOps.
- Estadísticas avanzadas (tendencias por equipo, velocidad, etc.).
- Eliminar sesiones del historial.
- Temporizador de votación, chat o reacciones.
- Unificar en una sola cuenta el login de Google y el de Microsoft de la misma persona.
- Bloqueo permanente de invitados.
- Otros idiomas.

---

## 10. Supuestos a validar

Decisiones que se tomaron para completar el diseño y que no se definieron explícitamente. Se pueden cambiar; conviene revisarlas antes de la fase indicada.

| # | Supuesto | Fase |
|---|---|---|
| S-01 | La sesión del organizador dura 8 horas; al vencer, vuelve a hacer login (sin "recordarme"). | 3 |
| S-02 | La comparación de nombres ignora mayúsculas, tildes y espacios repetidos. | 5 |
| S-03 | Existe "Salir de la sala" y libera el nombre. Cerrar la pestaña **no** es salir. | 5 |
| S-04 | Máximo 50 participantes por sala. | 5 |
| S-05 | Se puede cambiar el voto hasta que se revele. | 6 |
| S-06 | El organizador puede revelar aunque no hayan votado todos. | 6 |
| S-07 | Al cerrar una historia se elige una estimación final; se sugiere la más votada (empate → mayor valor de la escala). | 6 |
| S-08 | La expulsión no bloquea: el expulsado puede volver a entrar como invitado nuevo. | 6 |
| S-09 | Cualquier participante (no solo el organizador) puede presionar "Mantener activa". | 8 |
| S-10 | Los invitados ven la nota de la historia activa (solo lectura). | 7 |
| S-11 | No se pueden eliminar sesiones del historial. | 9 |
| S-12 | El export incluye además "Ronda" y "Estimación final", necesarias porque una historia puede tener varias rondas. | 10 |
| S-13 | Máximo 200 sesiones por exportación. | 10 |
| S-14 | Si una persona entra con Google y con Microsoft, son dos cuentas distintas. | 3 |
