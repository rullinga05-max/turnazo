Sos un desarrollador full-stack. Vas a construir desde cero, en un proyecto
nuevo, una app web completa llamada "Turnazo". Tiene que abrir y funcionar
100% local sin internet mientras la desarrollo (fuentes del sistema, nada
descargado, base de datos en un archivo local), pero la capa de base de
datos tiene que quedar armada de entrada para que más adelante, sin tocar
el resto del código, la pueda deployar en Vercel apuntando a una base
Turso (libSQL) en la nube. No hace falta que vos hagas el deploy ni
configures Vercel: solo dejá el código listo para eso.

Trabajá por etapas y al final de cada una mostrame qué quedó andando.

========================================================================

## EL PRODUCTO

========================================================================

Turnazo es "el organizador de turnos de tu grupo de amigos". La idea:

- Un grupo de amigos o conocidos arma un grupo. Cualquiera entra si conoce
  el nombre del grupo y su usuario, siempre que ya haya sido agregado por
  alguien de adentro.
- Cualquier integrante puede armar un "turno": fútbol 5 o pádel, con lugar,
  fecha, hora y cupo de jugadores.
- El resto del grupo ve el turno y se suma con un botón ("Me sumo"). Si el
  cupo se completa, los siguientes quedan en lista de espera y entran solos
  si alguien se baja.
- Cualquiera que se sumó se puede bajar después si no llega.
- Los turnos que ya pasaron quedan como historial, separados de los
  próximos.

Toda la UI y los textos van en español rioplatense, informal, tirando a
divertido. Nada corporativo.

========================================================================

## TECNOLOGÍAS Y ENTORNO

========================================================================

- Node.js 20 o superior. Next.js con App Router + React + TypeScript +
  Tailwind CSS (v4).
- **Toda** la escritura en la base se hace con Server Actions (funciones que
  corren en el servidor y se llaman directo desde los formularios). Nada de
  fetch a mano.
- Base de datos: usá el paquete `@libsql/client` (NO `node:sqlite`). Este
  cliente habla SQLite/SQL normal pero puede conectarse tanto a un
  **archivo local** como, el día de mañana, a una base **Turso** en la
  nube, sin cambiar una sola query. La conexión se arma así:
  - Lee dos variables de entorno: `DATABASE_URL` y `DATABASE_AUTH_TOKEN`.
  - En desarrollo local, `DATABASE_URL` va a valer `file:data/turnazo.db`
    (un archivo común y silvestre) y `DATABASE_AUTH_TOKEN` queda vacío. Con
    esto la app sigue abriendo sin internet, como pediste.
  - El día que la deployen, van a cambiar esas dos variables por la URL y
    el token de una base Turso (`libsql://...`), y no va a hacer falta
    tocar ni una línea de `lib/db.ts` ni de `lib/data.ts`.
  - Creá un archivo `.env.local` (para desarrollo) con esos dos valores por
    default, y un `.env.example` documentando qué variables hacen falta y
    para qué sirve cada una.
- Las tablas se crean solas al arrancar (migración en el primer arranque
  contra la base que esté configurada) y no hace falta instalar nada más.
- No hay contraseñas, ni mails, ni verificación, ni servicios externos de
  autenticación. La "sesión" es una cookie httpOnly que guarda el id del
  usuario.
- Tipografías del sistema a propósito.
- Si el template de Next.js avisa que su versión tiene breaking changes,
  leé la documentación que trae dentro de `node_modules/next/dist/docs/`
  antes de escribir código nuevo.

========================================================================

## QUÉ TIENE QUE SABER HACER (ETAPA LOCAL)

========================================================================

### 1. Pantalla de entrada (/login)

- "Armar un grupo": nombre del grupo + tu usuario. Crea el grupo y te deja
  adentro. Es el único "registro" que existe.
- "Entrar a un grupo": nombre del grupo + tu usuario. Solo funciona si esa
  persona ya fue agregada al grupo por alguien de adentro.
- Errores claros en la misma pantalla (grupo no existe, usuario no está
  anotado, ya existe un grupo con ese nombre, campos vacíos).

### 2. Sesión

- Al entrar o armar un grupo se guarda una cookie httpOnly (un año).
- Una ruta `/` actúa de puerta: sin sesión redirige a `/login`; con sesión,
  redirige a la vista del grupo del usuario.
- Un botón "Salir" borra la cookie y vuelve a `/login`.

### 3. Vista del grupo (/g/<id>)

- La URL del grupo usa un **id corto ofuscado** (aleatorio), NUNCA el nombre.
  Así el nombre del grupo no aparece en la barra de dirección.
- Se muestra el nombre del grupo, quién sos y cuánta gente hay.
- Dos listas: "Próximos turnos" (ordenados por fecha, el más cercano
  primero) y "Turnos pasados" (colapsada u en otra pestaña).
- Cada turno en la lista muestra: tipo (fútbol 5 / pádel), lugar, fecha y
  hora, organizador, y cuántos anotados hay sobre el cupo total (ej "7/10").
- Invitar a alguien: elegís el usuario de la persona y ya queda adentro.
  Se listan los que ya están en el grupo.

### 4. Armar un turno (/g/<id>/nuevo)

- Tipo de actividad: Fútbol 5 o Pádel (select).
- Lugar (texto libre, ej: "Cancha El Tanque").
- Fecha y hora.
- Cupo de jugadores (número; sugerí 10 como default si elige fútbol 5 y 4
  si elige pádel, pero que se pueda cambiar).
- Al crearlo, el organizador queda anotado automáticamente como el primer
  jugador confirmado.

### 5. Detalle de un turno (/g/<id>/t/<turnoId>)

- Tipo, lugar, fecha y hora, organizador, cupo total.
- Lista de anotados (confirmados) y, si hay, lista de espera aparte.
- Si no estás anotado y hay cupo: botón "Me sumo" (te agrega como
  confirmado).
- Si no estás anotado y el cupo está lleno: botón "Anotarme en lista de
  espera".
- Si ya estás anotado (confirmado o en espera): botón "Bajarme". Al bajarte
  un confirmado, el primero de la lista de espera pasa a confirmado
  automáticamente.
- El organizador no se puede bajar (o, si se baja, el turno queda sin dueño
  pero sigue existiendo — elegí la opción más simple y documentala).

### 6. Datos de ejemplo (seed)

- Si la base está vacía, sembrala en el primer arranque con un grupo de
  ejemplo, 6 o 7 personas, y 4 o 5 turnos (mezcla de fútbol 5 y pádel,
  algunos ya pasados y algunos futuros, alguno con cupo lleno y lista de
  espera) para que se vea con datos apenas abre la app.
- Documentá en el README cómo se borra el archivo local para volver a
  sembrar, y aclará ahí mismo, en dos o tres líneas, qué variables hay que
  cambiar el día de mañana para apuntar a Turso en vez del archivo local.

========================================================================

## ARQUITECTURA SUGERIDA

========================================================================

- Un solo módulo de base de datos genérico (`lib/db.ts`) que arma el
  cliente `@libsql/client` leyendo `DATABASE_URL` y `DATABASE_AUTH_TOKEN`
  de `process.env`, y expone `all()` y `run()`. Ahí mismo crea el esquema
  si no existe (4 tablas: grupos, miembros, turnos, anotados). La tabla
  `anotados` guarda el estado de cada persona en un turno (confirmado / en
  espera) y el orden en que se anotó, para poder correr la lista de espera
  cuando alguien se baja.
- Todo el SQL de la app vive en `lib/data.ts` (consultas y escrituras),
  escrito de forma agnóstica a si la base es local o Turso.
- Un módulo de sesión (`lib/session.ts`) que lee y escribe la cookie.
- Un archivo de Server Actions (`app/actions.ts`) que concentra TODO lo que
  escribe en la base, con validaciones del lado del servidor: el que manda
  un formulario tiene que ser miembro del grupo al que apunta, y los ids se
  validan contra la base (no confiar en lo que viene del HTML).
- Cada pantalla es una página del App Router.

========================================================================

## DISEÑO (importante, es un proyecto que se mira)

========================================================================

- Estética indie "candy arcade retro": fondo crema, bordes negros gordos,
  sombras duras (estilo neo-brutalismo), colores de cancha bien saturados
  (verde césped, naranja pelota, turquesa, amarillo, violeta).
- Un **logo** dibujado en SVG suelto dentro del código (una pelota de
  fútbol y una paleta de pádel cruzadas, estilo sello retro con rayos), que
  se reutiliza en cabeceras y como favicon. Nada de imágenes descargadas.
- Cards sólidas sobre un fondo con puntitos (el patrón de fondo nunca se ve
  a través de las cards: tiene que quedar detrás de todo).
- Un chip o etiqueta de color distinto para diferenciar fútbol 5 de pádel
  de un vistazo en las listas.
- Respetar accesibilidad: labels en todos los inputs, estados de foco
  visibles, `aria-live` donde hay carga asíncrona, y `prefers-reduced-motion`
  desactivando las animaciones.

========================================================================

## CRITERIOS DE ACEPTACIÓN (al final, verificá cada uno)

========================================================================

- [ ] `npm install && npm run dev` y la app abre en localhost sin configurar
  
      nada y sin internet (además del primer build), usando el archivo
      local por default.
- [ ] La conexión a la base sale de `DATABASE_URL` / `DATABASE_AUTH_TOKEN`
  
      y no hay ninguna otra parte del código con un path o una URL de base
      escrita a mano.
- [ ] Crear un grupo me deja adentro y me manda a su vista.
- [ ] Entrar con un grupo que existe y un usuario agregado funciona; con un
  
      usuario no agregado, da un error claro.
- [ ] La URL del grupo es `/g/<id>` con un id ilegible, nunca el nombre.
- [ ] Sin sesión, `/` me manda a `/login`.
- [ ] Puedo armar un turno de fútbol 5 o pádel con lugar, fecha, hora y
  
      cupo.
- [ ] Puedo sumarme a un turno con cupo libre y verme en la lista de
  
      confirmados.
- [ ] Si el cupo está lleno, me anoto en lista de espera y paso a
  
      confirmado automáticamente si alguien se baja.
- [ ] Me puedo bajar de un turno al que me anoté.
- [ ] Los turnos pasados se ven separados de los próximos.
- [ ] Puedo invitar a alguien y esa persona entra después con su usuario.
- [ ] "Salir" me vuelve a `/login` y no me deja ver el grupo.
- [ ] El seed puebla la app apenas abre, y borrar el archivo local la
  
      vuelve a sembrar.
- [ ] Todos los textos están en español rioplatense y la app se ve cuidada
  
      (diseño candy arcade, logo propio, sin emojis).

========================================================================

## FUERA DE ALCANCE (NO hacer en esta etapa)

========================================================================

- No configures ni conectes una base Turso real, ni crees cuenta en
  ningún servicio: eso lo hago yo después a mano. Tu trabajo termina en
  dejar el código leyendo las variables de entorno correctamente.
- Nada de Docker, Vercel, CI ni archivos de configuración de deploy
  (vercel.json y similares no hacen falta).
- Nada de mails, contraseñas, OAuth ni verificación.
- Nada de notificaciones push, recordatorios automáticos ni integraciones
  de calendario.
- Nada de pagos ni de dividir gastos de la cancha.
- Nada de editar ni borrar turnos ya creados (se arma, se anota gente y
  listo).
