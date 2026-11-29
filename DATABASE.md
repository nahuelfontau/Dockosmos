# DATABASE.md — Modelo lógico de la base de datos

- **Estado:** borrador para revisión del responsable del producto
- **Fecha:** 2026-11-28
- **Versión del esquema:** 1 (`PRAGMA user_version = 1`)
- **Motor:** SQLite local mediante `expo-sqlite` (SDK 58), acceso directo sin ORM (ver "Decisiones relacionadas")
- **Basado en:** `PROJECT.md` (secciones 3.1 a 3.12), `DECISIONS/0014` a `0017` y las definiciones de la sesión del 2026-11-28

Este documento describe qué guarda la base, cómo se relacionan los datos y qué reglas se hacen cumplir en la base y cuáles en la aplicación. El SQL que figura al final fue **ejecutado y probado** en SQLite 3.45.1 (ver "Pruebas"); falta repetir esas pruebas con la versión de SQLite que incluye `expo-sqlite`.

---

## 1. Convenciones

| Tema | Regla |
|---|---|
| Identificadores | Clave primaria `id` de tipo `TEXT`, con un UUID generado por la aplicación. Evita colisiones si en el futuro se unen datos de distintos dispositivos (0016). La función que lo genera se define al implementar. |
| Fechas | `date` como texto `AAAA-MM-DD`, sin zona horaria. Es la fecha "de pared" de una clase. El docente nunca escribe este formato: la aplicación muestra y recibe fechas con selectores y las convierte. |
| Horarios | `start_time` y `end_time` como texto `HH:MM`, sin zona horaria. |
| Momentos de control | `created_at` y `updated_at` en todas las tablas: instante en UTC, texto ISO 8601 (`2027-03-01T12:00:00.000Z`). |
| Textos sin redactar | Siempre texto vacío (`''`), nunca `NULL`. Las columnas de texto opcionales se declaran `NOT NULL DEFAULT ''`. La aplicación recorta espacios y saltos de línea al guardar. |
| Textos obligatorios | Además de `NOT NULL`, no pueden ser `''` (`CHECK (columna <> '')`). |
| Nombres | Tablas y columnas en inglés, `snake_case`, tablas en singular. Lo que ve el docente sigue en español. |
| Claves foráneas | Se activan explícitamente con `PRAGMA foreign_keys = ON` en cada conexión. SQLite las trae desactivadas por defecto. |
| Orden pedagógico | No se guarda. Se calcula a partir de las fechas (0017). No hay columnas de posición ni de rango de fechas. |

## 2. Glosario

| Término del dominio | Nombre técnico | Notas |
|---|---|---|
| Institución | `institution` | |
| Curso | `course` | Se puede mantener de un año a otro (3.1); no tiene año ni ciclo lectivo. |
| Materia | `course.subject` | Texto libre dentro del curso. Se admiten varias materias por institución y la misma materia en distintas instituciones, por eso no hay unicidad. |
| Estudiante | `student` | Solo nombre y apellido. |
| Unidad | `unit` | |
| Secuencia | `sequence` | Agrupamiento opcional de clases dentro de una unidad. |
| Clase | `lesson` | |
| Asistencia | `attendance` | Una fila solo cuando hay una marca (presente o ausente). |
| Actividad evaluable | `assessment` | Trabajo práctico, evaluación u otra actividad. "Assessment" se eligió como término único que cubre ambos casos. |
| Calificación | `grade` | |
| Presente / Ausente | `present` / `absent` | Únicos valores de `attendance.status`. |
| Sin completar | (ausencia de fila) | No es un valor guardado: la aplicación lo deduce cuando no existe fila para esa clase y ese estudiante. |
| Clase vacía | los cuatro textos en `''` y sin unidad ni secuencia | Definición del 0017. Cuando una secuencia se queda sin clases, la regla de 3.11 busca una variante: clase de **su misma unidad**, con los cuatro textos en `''` y sin otra secuencia. |

## 3. Diagrama de relaciones

```mermaid
erDiagram
  institution ||--o{ course : "tiene"
  course ||--o{ student : "tiene"
  course ||--o{ unit : "tiene"
  course ||--o{ lesson : "tiene"
  course ||--o{ assessment : "tiene"
  unit ||--o{ sequence : "tiene"
  unit |o--o{ lesson : "agrupa (opcional)"
  sequence |o--o{ lesson : "agrupa (opcional)"
  lesson ||--o{ attendance : "registra"
  student ||--o{ attendance : "registra"
  assessment ||--o{ grade : "recibe"
  student ||--o{ grade : "recibe"
```

## 4. Tablas

### `institution`
`name` (obligatorio).

### `course`
`institution_id` (obligatorio), `name` o identificación (obligatorio), `subject` (obligatorio).

### `student`
`course_id` (obligatorio), `first_name` y `last_name` (obligatorios; por decisión del responsable, el apellido no puede quedar vacío). La nómina pertenece al curso y la comparten asistencia y calificaciones. El orden alfabético se calcula al mostrarla.

### `unit`
`course_id` (obligatorio), `name` (obligatorio).

### `sequence`
`unit_id` (obligatorio), `name` (obligatorio). Su curso se obtiene a través de su unidad, para no guardar el mismo dato dos veces.

### `lesson`
- `course_id` (obligatorio). La clase se crea al agendar, antes de asignarla a una unidad.
- `unit_id` y `sequence_id` (opcionales).
- `date`, `start_time`, `end_time` (obligatorios).
- **Agenda:** fecha, horario y asistencia. **Planificación:** `content`, `objective`, `activity` y `notes`, todos `NOT NULL DEFAULT ''`. **Pertenencia:** unidad y secuencia (0017).

### `attendance`
`course_id`, `lesson_id`, `student_id` y `status` (`present` o `absent`). Una sola marca por estudiante y clase. `course_id` no es un dato independiente: las claves foráneas compuestas obligan a que coincida con el de la clase y el del estudiante.

### `assessment`
`course_id` (obligatorio), `title` (obligatorio), `type` (texto libre, puede quedar vacío), `instructions` (consignas; es el único campo de texto de la actividad). Sin fecha, peso, estado de entrega ni vínculo con la planificación (fuera del MVP).

### `grade`
`course_id`, `assessment_id`, `student_id` y `value` (texto libre, nunca vacío). Una sola calificación por estudiante y actividad. Sin fila significa sin calificar.

## 5. Qué hace cumplir la base y qué la aplicación

### Lo hace cumplir la base de datos

- Integridad de todas las relaciones (claves foráneas).
- **Mismo curso:** la unidad de una clase, el estudiante y la clase de una asistencia, y el estudiante y la actividad de una calificación pertenecen siempre al mismo curso (claves foráneas compuestas con `course_id`).
- **Misma unidad:** si una clase tiene secuencia, esa secuencia pertenece a la unidad de la clase. Una clase con secuencia debe tener unidad (`CHECK`: la clave compuesta no controla nada cuando una de sus columnas es `NULL`).
- Fechas reales con formato `AAAA-MM-DD`, horas reales con formato `HH:MM`, y `end_time` posterior a `start_time`.
- Nombres y títulos obligatorios no vacíos; calificaciones no vacías; `status` solo `present` o `absent`.
- Una sola marca de asistencia y una sola calificación por estudiante y clase o actividad (`UNIQUE`).
- Los dos triggers de eliminación (sección 6).

### Lo hace cumplir la aplicación

- **Toda unidad y toda secuencia incluye al menos una clase** (0017). La base no puede controlarlo: para crear una unidad hay que aceptar primero su fila, y la clase se le asigna después. Se cumple dentro de la transacción de cada operación y se comprueba con las consultas de verificación 7 y 8 (sección 8), que deben devolver cero filas. Las pruebas automáticas de cada operación las ejecutan al terminar.
- Las operaciones de orden del MVP (correr lo planificado, intercambiar dos clases, desplazar hacia adelante al sumar clases): vista previa, confirmación y transacción (0017).
- La **advertencia previa a toda eliminación**, indicando qué se pierde (cantidad de clases, marcas, calificaciones, etc.).
- **Mover una clase a otra unidad:** en el mismo `UPDATE` hay que poner `sequence_id` en `NULL` (la clase sale de su secuencia y la aplicación lo avisa, 0017). Si solo se cambia `unit_id`, la base rechaza la operación: falla de forma segura, pero la pantalla debe mostrar un mensaje claro y no un error técnico.
- Recortar espacios de los textos al guardar para que un texto en blanco quede como `''`.
- Actualizar `updated_at` en cada modificación (los triggers lo hacen en las clases que sueltan).
- Activar `PRAGMA foreign_keys = ON` al abrir la base, y usar `withTransactionAsync` (no la variante exclusiva, que abre otra conexión sin ese ajuste y no funciona en la web).

## 6. Eliminaciones

| Se elimina | Qué pasa |
|---|---|
| Institución | Se eliminan sus cursos y todo lo que cuelga de ellos. |
| Curso | Se eliminan estudiantes, unidades, secuencias, clases, asistencia, actividades y calificaciones. |
| Estudiante | Se eliminan sus marcas de asistencia y sus calificaciones. |
| Clase | Se eliminan sus marcas de asistencia. |
| Actividad | Se eliminan sus calificaciones. |
| Unidad | Se eliminan sus secuencias. **Sus clases se conservan** con todos sus textos, sin unidad y sin secuencia (trigger `unit_release_lessons`). |
| Secuencia | **Sus clases se conservan** con sus textos y con su unidad, sin secuencia (trigger `sequence_release_lessons`). |

Los triggers existen porque `ON DELETE SET NULL` en una clave foránea compuesta pondría en `NULL` todas las columnas del par (y también `course_id`, que es obligatorio), y la base rechazaría el borrado.

Como no hay respaldo (0016), la protección es la advertencia de la aplicación antes de cualquier eliminación.

## 7. Índices

| Tabla | Índice | Para qué |
|---|---|---|
| `lesson` | `(date, start_time)` | Vistas diaria, semanal y mensual con clases de todos los cursos. |
| `lesson` | `(course_id, date, start_time)` | Clases de un curso en orden cronológico. |
| `lesson` | `(unit_id)` | Clases y rango de una unidad; trigger de la unidad. |
| `lesson` | `(sequence_id)` | Clases y rango de una secuencia; trigger de la secuencia. |
| `course` | `(institution_id)` | Cursos de una institución. |
| `student` | `(course_id)` | Nómina de un curso. |
| `unit` | `(course_id)` | Unidades de un curso. |
| `sequence` | `(unit_id)` | Secuencias de una unidad. |
| `attendance` | `(student_id)` | Asistencia de un estudiante y su porcentaje. |
| `assessment` | `(course_id)` | Actividades de un curso. |
| `grade` | `(student_id)` | Calificaciones de un estudiante. |

Con los volúmenes esperados (40 a 80 clases por curso y año) ninguna consulta necesita estos índices para ser rápida; se incluyen porque las pantallas principales y los triggers los usan, y porque agregar o quitar un índice es una migración sin riesgo para los datos.

## 8. Datos calculados (no se guardan)

Consultas de referencia, probadas sobre datos de ejemplo. Los parámetros se pasan con `?` o con parámetros con nombre, nunca armando el texto de la consulta (0014).

```sql
-- 1) Rango de fechas de cada secuencia
SELECT sequence_id, MIN(date) AS first_date, MAX(date) AS last_date
  FROM lesson
 WHERE sequence_id IS NOT NULL
 GROUP BY sequence_id;

-- 2) Rango de fechas de cada unidad
SELECT unit_id, MIN(date) AS first_date, MAX(date) AS last_date
  FROM lesson
 WHERE unit_id IS NOT NULL
 GROUP BY unit_id;

-- 3) Orden de las unidades de un curso (por la primera clase de cada una)
SELECT u.id, u.name, MIN(l.date || 'T' || l.start_time) AS first_lesson
  FROM unit u
  JOIN lesson l ON l.unit_id = u.id
 WHERE u.course_id = :course_id
 GROUP BY u.id
 ORDER BY first_lesson;

-- 4) Numeración de las clases dentro de su secuencia ("clase 2 de 3")
SELECT id, date,
       ROW_NUMBER() OVER (PARTITION BY sequence_id ORDER BY date, start_time) AS number_in_sequence,
       COUNT(*)     OVER (PARTITION BY sequence_id)                          AS total_in_sequence
  FROM lesson
 WHERE sequence_id IS NOT NULL
 ORDER BY sequence_id, date, start_time;

-- 5) Lista de asistencia de una clase: todos los estudiantes del curso;
--    "sin completar" es la ausencia de fila
SELECT s.id, s.last_name, s.first_name,
       COALESCE(a.status, 'unmarked') AS status
  FROM lesson l
  JOIN student s ON s.course_id = l.course_id
  LEFT JOIN attendance a ON a.lesson_id = l.id AND a.student_id = s.id
 WHERE l.id = :lesson_id
 ORDER BY s.last_name, s.first_name;

-- 6) Porcentaje de asistencia por estudiante (solo clases con presente o ausente)
SELECT student_id,
       SUM(status = 'present') AS presents,
       COUNT(*)                AS marked,
       ROUND(100.0 * SUM(status = 'present') / COUNT(*), 1) AS percentage
  FROM attendance
 WHERE course_id = :course_id
 GROUP BY student_id;

-- 7) Verificación de la regla de la aplicación: unidades sin clases (debe dar 0 filas)
SELECT u.id FROM unit u
 WHERE NOT EXISTS (SELECT 1 FROM lesson l WHERE l.unit_id = u.id);

-- 8) Verificación: secuencias sin clases (debe dar 0 filas)
SELECT s.id FROM sequence s
 WHERE NOT EXISTS (SELECT 1 FROM lesson l WHERE l.sequence_id = s.id);
```

Notas:

- La numeración usa funciones de ventana, disponibles desde SQLite 3.25. Hay que confirmar la versión de SQLite de `expo-sqlite` SDK 58.
- Si dos clases de un mismo curso tienen la misma fecha y hora de inicio, el orden entre ellas no está definido. Queda como punto abierto (sección 11).
- La consulta 5 muestra cómo se obtiene "Sin completar": estudiantes del curso unidos a las marcas existentes, y los que no tienen marca figuran como sin completar.

## 9. Esquema SQL (versión 1)

Este SQL es la **migración inicial**. Se ejecuta una sola vez cuando `PRAGMA user_version` vale 0 y, al terminar, se fija `PRAGMA user_version = 1` (técnica validada en el 0014). Cada cambio futuro es una migración nueva y numerada.

```sql
-- Planificador Docente - esquema de la base de datos, versión 1 (PRAGMA user_version = 1)
-- Requiere: PRAGMA foreign_keys = ON en cada conexión.

CREATE TABLE institution (
  id         TEXT PRIMARY KEY,
  name       TEXT NOT NULL CHECK (name <> ''),
  created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  updated_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now'))
);

CREATE TABLE course (
  id             TEXT PRIMARY KEY,
  institution_id TEXT NOT NULL REFERENCES institution (id) ON DELETE CASCADE,
  name           TEXT NOT NULL CHECK (name <> ''),
  subject        TEXT NOT NULL CHECK (subject <> ''),
  created_at     TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  updated_at     TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now'))
);

CREATE TABLE student (
  id         TEXT PRIMARY KEY,
  course_id  TEXT NOT NULL REFERENCES course (id) ON DELETE CASCADE,
  first_name TEXT NOT NULL CHECK (first_name <> ''),
  last_name  TEXT NOT NULL CHECK (last_name <> ''),
  created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  updated_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  UNIQUE (id, course_id)
);

CREATE TABLE unit (
  id         TEXT PRIMARY KEY,
  course_id  TEXT NOT NULL REFERENCES course (id) ON DELETE CASCADE,
  name       TEXT NOT NULL CHECK (name <> ''),
  created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  updated_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  UNIQUE (id, course_id)
);

CREATE TABLE sequence (
  id         TEXT PRIMARY KEY,
  unit_id    TEXT NOT NULL REFERENCES unit (id) ON DELETE CASCADE,
  name       TEXT NOT NULL CHECK (name <> ''),
  created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  updated_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  UNIQUE (id, unit_id)
);

CREATE TABLE lesson (
  id          TEXT PRIMARY KEY,
  course_id   TEXT NOT NULL REFERENCES course (id) ON DELETE CASCADE,
  unit_id     TEXT,
  sequence_id TEXT,
  date        TEXT NOT NULL
    CHECK (date GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]' AND date(date) IS date),
  start_time  TEXT NOT NULL
    CHECK (start_time GLOB '[0-9][0-9]:[0-9][0-9]' AND time(start_time) IS start_time || ':00'),
  end_time    TEXT NOT NULL
    CHECK (end_time GLOB '[0-9][0-9]:[0-9][0-9]' AND time(end_time) IS end_time || ':00'),
  content     TEXT NOT NULL DEFAULT '',
  objective   TEXT NOT NULL DEFAULT '',
  activity    TEXT NOT NULL DEFAULT '',
  notes       TEXT NOT NULL DEFAULT '',
  created_at  TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  updated_at  TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  UNIQUE (id, course_id),
  CHECK (end_time > start_time),
  CHECK (sequence_id IS NULL OR unit_id IS NOT NULL),
  FOREIGN KEY (unit_id, course_id)     REFERENCES unit (id, course_id),
  FOREIGN KEY (sequence_id, unit_id)   REFERENCES sequence (id, unit_id)
);

CREATE TABLE attendance (
  id         TEXT PRIMARY KEY,
  course_id  TEXT NOT NULL,
  lesson_id  TEXT NOT NULL,
  student_id TEXT NOT NULL,
  status     TEXT NOT NULL CHECK (status IN ('present', 'absent')),
  created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  updated_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  UNIQUE (lesson_id, student_id),
  FOREIGN KEY (lesson_id, course_id)  REFERENCES lesson (id, course_id)  ON DELETE CASCADE,
  FOREIGN KEY (student_id, course_id) REFERENCES student (id, course_id) ON DELETE CASCADE
);

CREATE TABLE assessment (
  id           TEXT PRIMARY KEY,
  course_id    TEXT NOT NULL REFERENCES course (id) ON DELETE CASCADE,
  title        TEXT NOT NULL CHECK (title <> ''),
  type         TEXT NOT NULL DEFAULT '',
  instructions TEXT NOT NULL DEFAULT '',
  created_at   TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  updated_at   TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  UNIQUE (id, course_id)
);

CREATE TABLE grade (
  id            TEXT PRIMARY KEY,
  course_id     TEXT NOT NULL,
  assessment_id TEXT NOT NULL,
  student_id    TEXT NOT NULL,
  value         TEXT NOT NULL CHECK (value <> ''),
  created_at    TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  updated_at    TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  UNIQUE (assessment_id, student_id),
  FOREIGN KEY (assessment_id, course_id) REFERENCES assessment (id, course_id) ON DELETE CASCADE,
  FOREIGN KEY (student_id, course_id)    REFERENCES student (id, course_id)    ON DELETE CASCADE
);

-- Triggers: al eliminar una secuencia o una unidad, sus clases se conservan (con sus textos)
-- y quedan sin secuencia / sin unidad. Las claves foráneas compuestas no pueden hacerlo solas.
CREATE TRIGGER sequence_release_lessons BEFORE DELETE ON sequence
BEGIN
  UPDATE lesson
     SET sequence_id = NULL,
         updated_at  = strftime('%Y-%m-%dT%H:%M:%fZ', 'now')
   WHERE sequence_id = OLD.id;
END;

CREATE TRIGGER unit_release_lessons BEFORE DELETE ON unit
BEGIN
  UPDATE lesson
     SET sequence_id = NULL,
         unit_id     = NULL,
         updated_at  = strftime('%Y-%m-%dT%H:%M:%fZ', 'now')
   WHERE unit_id = OLD.id;
END;

-- Índices (los lados lesson_id de attendance y assessment_id de grade ya están
-- cubiertos por sus restricciones UNIQUE).
CREATE INDEX lesson_date_idx         ON lesson (date, start_time);
CREATE INDEX lesson_course_date_idx  ON lesson (course_id, date, start_time);
CREATE INDEX lesson_unit_idx         ON lesson (unit_id);
CREATE INDEX lesson_sequence_idx     ON lesson (sequence_id);
CREATE INDEX course_institution_idx  ON course (institution_id);
CREATE INDEX student_course_idx      ON student (course_id);
CREATE INDEX unit_course_idx         ON unit (course_id);
CREATE INDEX sequence_unit_idx       ON sequence (unit_id);
CREATE INDEX attendance_student_idx  ON attendance (student_id);
CREATE INDEX assessment_course_idx   ON assessment (course_id);
CREATE INDEX grade_student_idx       ON grade (student_id);
```

## 10. Pruebas

El esquema se probó en SQLite 3.45.1 con un guion de 33 casos, todos aprobados. Cubre:

- Clave foránea inexistente (confirma que las claves foráneas están activas).
- Clase sin unidad ni secuencia; con secuencia de otra unidad; con secuencia sin unidad; con unidad de otro curso.
- Fechas y horas: fecha real bisiesta, 29 de febrero de un año no bisiesto, mes 13, hora 25:00, fin anterior al inicio, formato sin cero inicial.
- Textos: la clase vacía tiene los cuatro textos en `''`; `NULL` no permitido; nombre vacío no permitido.
- Asistencia: mismo curso, estudiante de otro curso, marca repetida, estado `unmarked` rechazado.
- Calificaciones: nota válida, repetida, de actividad de otro curso, vacía.
- Mover una clase a otra unidad: se rechaza si conserva la secuencia de la unidad anterior y se acepta si en el mismo `UPDATE` suelta la secuencia.
- Eliminaciones: estudiante, clase, secuencia, unidad (con el `updated_at` de las clases soltadas y sin tocar la asistencia de sus clases), curso completo e institución completa.
- `PRAGMA foreign_key_check` e `integrity_check` sin hallazgos.

**Hallazgo durante la prueba:** una primera versión de los controles de fecha usaba `=` y dejaba pasar `2027-13-01` y `25:00`. Cuando SQLite no puede interpretar una fecha devuelve `NULL`, y un `CHECK` solo rechaza cuando el resultado es falso, no cuando es `NULL`. La versión definitiva usa `IS`. Conviene mantener estas pruebas como pruebas automáticas del proyecto.

## 11. Puntos abiertos

1. **Orden de clases con igual fecha y hora de inicio:** definir un desempate o impedirlo.
2. **Versión de SQLite en `expo-sqlite` SDK 58:** repetir las pruebas con esa versión y confirmar que están disponibles las funciones usadas (funciones de ventana, `strftime`, `date`, `time`).
3. **`PRAGMA foreign_keys`:** comprobar con una prueba en el proyecto real que queda activo en cada conexión.
4. **Entrelazado en `withTransactionAsync`:** definir en `ARCHITECTURE.md` cómo se evita que otras consultas queden dentro de una transacción (o usar `withTransactionSync` en las operaciones chicas).
5. **Respaldo automático de Android (Auto Backup):** verificar en un celular si la base entra en el respaldo y decidir `android.allowBackup` al configurar el proyecto. Afecta la exactitud del 0016.
6. **Cifrado:** no se cifra en el MVP; se revisa antes de la primera versión usada por docentes reales. La base debe abrirse desde un único punto de entrada.
7. **Aspectos legales de datos personales:** revisar antes de publicar.

## 12. Decisiones relacionadas (registradas en `DECISIONS/`)

Registros de esta etapa:

- **0018 — Modelo lógico de la base de datos** (`0018-modelo-logico-de-la-base-de-datos.md`): todo lo descrito en este documento.
- **0019 — Acceso a la base de datos** (`0019-acceso-a-la-base-de-datos.md`): `expo-sqlite` directo, SQL propio, migraciones con `PRAGMA user_version` y capa de repositorio en TypeScript, sin ORM. Drizzle queda como posibilidad futura reversible (su versión 1.0 todavía está en candidata y modifica sus migraciones).
- **0020 — Cifrado de la base** (`0020-cifrado-de-la-base-en-el-mvp.md`): sin cifrado en el MVP, con revisión obligatoria antes de la primera versión con docentes reales y limitación de la web.
- **0021 — Respaldo y exportación** (`0021-respaldo-y-exportacion.md`): el MVP no incluye exportación; sí un aviso dentro de la aplicación de que los datos están solo en ese dispositivo; "exportar e importar copia" es la primera funcionalidad posterior. Actualiza el 0016.
