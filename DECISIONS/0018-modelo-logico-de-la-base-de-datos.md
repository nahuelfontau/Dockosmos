# 0018 — Modelo lógico de la base de datos

- **Estado:** aprobada
- **Fecha:** 2026-11-28
- **Relacionada con:** 0015 (stack), 0016 (sin respaldo), 0017 (orden pedagógico derivado de fechas); `DATABASE.md`; secciones 3.3 a 3.6, 3.8, 3.10 y 3.11 de `PROJECT.md`

## Contexto

El 0017 definió cómo se guarda el orden pedagógico, pero faltaba bajar el modelo conceptual a tablas, columnas, relaciones y reglas de consistencia. Se decidió pieza por pieza en la sesión del 2026-11-28 y se verificó ejecutando el esquema en SQLite 3.45.1 (33 casos de prueba, todos aprobados). El detalle y el SQL completo están en `DATABASE.md`; este registro explica las decisiones y sus razones.

## Decisión

Nueve tablas: `institution`, `course`, `student`, `unit`, `sequence`, `lesson`, `attendance`, `assessment` y `grade`, con estas reglas:

- **Identificadores:** UUID de texto generado por la aplicación en todas las tablas.
- **Fechas y horarios:** fecha como texto `AAAA-MM-DD` y horas como texto `HH:MM`, sin zona horaria. El docente nunca escribe ese formato. `created_at` y `updated_at` en todas las tablas, en UTC.
- **Nombres técnicos en inglés**, con glosario en `DATABASE.md`; la interfaz sigue en español. `snake_case` y tablas en singular.
- **Textos sin redactar:** siempre `''`, nunca `NULL`. Los campos obligatorios no pueden ser `''`. El apellido del estudiante es obligatorio (decisión del responsable).
- **Curso:** la materia es un texto libre del curso, sin restricciones de unicidad; el curso no tiene año ni ciclo lectivo.
- **Consistencia hecha cumplir por la base:** con claves foráneas compuestas que incluyen `course_id`, la unidad de una clase, el estudiante y la clase de una asistencia, y el estudiante y la actividad de una calificación pertenecen siempre al mismo curso. La secuencia de una clase pertenece a la unidad de la clase (con un `CHECK` que exige unidad si hay secuencia, porque una clave compuesta con una columna `NULL` no se controla).
- **Controles de formato:** `CHECK` de fecha real, hora real y fin posterior al inicio.
- **Eliminaciones:** `ON DELETE CASCADE` en las relaciones de pertenencia (institución, curso, estudiante, clase, actividad), con advertencia obligatoria de la aplicación. Al eliminar una unidad o una secuencia, **sus clases se conservan con sus textos** y quedan sin unidad o sin secuencia; lo hacen dos triggers, porque `ON DELETE SET NULL` en una clave compuesta pondría en `NULL` todas las columnas del par. Las secuencias de una unidad eliminada se eliminan con ella.
- **Asistencia:** una fila solo cuando el docente marca presente o ausente. **Sin completar es la ausencia de fila**; `status` solo admite `present` o `absent`. Una marca por estudiante y clase.
- **Calificación:** tabla propia, una fila por estudiante y actividad, valor de texto libre y nunca vacío. Sin fila significa sin calificar.
- **Índices:** once, listados en `DATABASE.md`.
- **Reglas que cumple la aplicación y no la base:** que toda unidad y toda secuencia incluya al menos una clase (la base no puede verificarlo porque la unidad se crea antes que su primera clase), las operaciones de orden con vista previa y transacción, soltar la secuencia al mover una clase de unidad, y la advertencia previa a toda eliminación. Se comprueban con consultas de verificación (deben dar cero filas) y pruebas automáticas.

## Razones

- **UUID:** evita colisiones de identificadores si en el futuro se unen datos de distintos dispositivos (0016).
- **Fecha y hora "de pared":** una clase es "el lunes a las 9", y no cambia con la zona horaria del celular. El texto `AAAA-MM-DD` se ordena cronológicamente, necesario porque el orden pedagógico se lee de las fechas (0017).
- **Texto vacío en lugar de `NULL`:** una sola manera de decir "sin redactar", imprescindible para reconocer una clase vacía (0017) y para intercambiar o correr textos entre clases.
- **Sin fila = sin completar / sin calificar:** evita crear y mantener sincronizadas miles de filas (28 estudiantes por 64 clases son 1.792 en un curso) y hace imposible guardar una ausencia por omisión.
- **Reglas en la base cuando es posible:** la consistencia queda garantizada sin depender de que cada pantalla se acuerde de cumplirla.
- **Cascada con advertencia:** lo que cuelga de un curso o de un estudiante no tiene sentido sin él. Como no hay respaldo (0016), la protección es la advertencia de la aplicación.
- **Clases conservadas al eliminar unidad o secuencia:** es coherente con lo ya aprobado (quitar una clase de una secuencia no la borra, 3.11) y protege la agenda y la asistencia.

## Alternativas consideradas

- **Enteros autoincrementales como clave:** descartada por los choques al unir datos de distintos dispositivos.
- **Instantes en UTC para fecha y hora de la clase:** descartada; obliga a convertir en cada lectura y escritura y genera errores de día.
- **`NULL` para textos sin redactar:** descartada por dos formas de estar vacío.
- **Una fila explícita "sin completar" por estudiante y clase:** descartada por el volumen y el riesgo de inconsistencia.
- **`ON DELETE RESTRICT`:** descartada; eliminar un curso obligaría a borrar a mano decenas de filas.
- **Soltar las clases desde el código de la aplicación en lugar de triggers:** posible, y fallaría de forma segura (la base rechazaría el borrado); se prefirió la base para tener la regla en un solo lugar.
- **Materia como tabla aparte, restricciones de unicidad en nombres:** descartadas; nada de lo aprobado las necesita y bloquearían casos reales (misma materia en distintas instituciones).

## Seguimiento

- Repetir las pruebas con la versión de SQLite que incluye `expo-sqlite` SDK 58 y confirmar que están disponibles las funciones usadas.
- Definir un desempate para clases con igual fecha y hora de inicio (punto abierto en `DATABASE.md`).
- Mantener las pruebas del esquema como pruebas automáticas del proyecto.
