# Roadmap

**Última actualización:** 2026-11-28 · **Etapa actual:** MVP delimitado; stack aprobado (`DECISIONS/0015`); orden pedagógico definido (`DECISIONS/0017`); modelo de datos diseñado y probado (`DATABASE.md`, `DECISIONS/0018`); acceso a la base (`0019`), cifrado (`0020`) y respaldo (`0021`) decididos; sigue el diseño de la arquitectura (`ARCHITECTURE.md`)

## Prioridades

- [x] 1. Definir trabajos prácticos y evaluaciones (actividad evaluable única, calificación libre, sin vínculo con la planificación; estados de entrega fuera del MVP).
- [x] 2. Definir navegación y experiencia general (inicio en calendario semanal + lista jerárquica institución → curso).
- [x] 3. Delimitar el MVP (ver `PROJECT.md`, 3.12, y `DECISIONS/0011`).
- [x] 4. Investigar y validar el stack (local-first/offline, SQLite, PDF/DOCX, compatibilidad Expo/Web, sincronización futura). Completado: prueba de concepto (`DECISIONS/0014`) y aprobación (`DECISIONS/0015`).
- [ ] 5. Diseñar arquitectura y modelo de datos (`ARCHITECTURE.md`, `DATABASE.md`). Avance: modelo lógico completo y probado (`DATABASE.md`, `DECISIONS/0018`), acceso a la base (`DECISIONS/0019`), cifrado (`DECISIONS/0020`) y respaldo (`DECISIONS/0021`) definidos; falta `ARCHITECTURE.md`.
- [ ] 6. Preparar el roadmap de implementación.

## Próxima sesión

1. ~~Guardar el código de la prueba de concepto en el repositorio.~~ Hecho el 2026-11-25 en prototypes/poc-stack.
2. ~~Definir el modelo conceptual y el orden pedagógico.~~ Hecho el 2026-11-26 (`DECISIONS/0017`).
3. ~~Aprobar el 0017: confirmar la definición de "clase vacía" para las secuencias y decidir qué operaciones de orden entran al MVP.~~ Hecho el 2026-11-26: "intercambiar dos clases" y el desplazamiento al sumar clases entran al MVP; mover secuencias o unidades enteras queda para después.
4. ~~Diseñar el modelo lógico de la base de datos, decidir el acceso a la base, analizar el cifrado y revisar la limitación sin respaldo.~~ Hecho el 2026-11-28 (`DATABASE.md`, `DECISIONS/0018` a `0021`, 0016 actualizado).
5. Escribir `ARCHITECTURE.md`: capas (pantallas y repositorio), punto único de apertura de la base, manejo de transacciones (`withTransactionAsync` o `withTransactionSync`, evitando consultas entrelazadas), migraciones con `PRAGMA user_version`, estructura de carpetas, herramienta de pruebas para TypeScript y registro de versiones de Expo.
6. Comprobar en un proyecto real con `expo-sqlite` SDK 58: la versión de SQLite incluida y que el esquema de `DATABASE.md` pasa las mismas pruebas, que `PRAGMA foreign_keys = ON` queda activo en cada conexión, y si el Auto Backup de Android respalda la base (para decidir `android.allowBackup`).
7. Decidir cómo se desempatan clases de un mismo curso con igual fecha y hora de inicio (punto abierto de `DATABASE.md`).
8. Empezar con lo básico de TypeScript (el responsable ve cursos en paralelo).
9. Escribir un README.md propio (el actual es el inicial de GitHub).

## Detalles de UX para resolver al diseñar pantallas

- Flujo de primer uso (app sin datos).
- Cómo se ve la semana en un celular.
- Dónde se administran las instituciones.
- Cómo se asigna una clase a una unidad y secuencia al planificarla.
- Avisos del orden pedagógico: secuencias entrelazadas, clase que pasa a otra unidad (sale de su secuencia) y vista previa con confirmación al desplazar clases, secuencias o unidades.
- Qué pasa con el motivo de una suspensión anotado en observaciones: si se escribe antes de correr lo planificado, viaja con el texto.
- Texto y ubicación del aviso de que los datos están guardados solo en ese dispositivo (`DECISIONS/0021`).
- Advertencias previas a eliminar, con la cantidad de elementos que se pierden (clases, marcas de asistencia, calificaciones).
- Mensaje claro cuando se mueve una clase a otra unidad (sale de su secuencia).
- Cómo propone la app la fecha de una clase nueva: la siguiente según el ritmo del curso (si es semanal, la semana siguiente).

## Antes de la primera versión con docentes reales

- Revisar el cifrado de la base (`DECISIONS/0020`): hoy no se cifra, y en la versión web no es posible con este stack.
- Revisar los aspectos legales de los datos personales (por ejemplo, la Ley 25.326 en Argentina) con quien corresponda.
- Decidir la política de respaldo automático de Android (`android.allowBackup`) tras verificarlo en un celular.
- Definir la gestión y el respaldo de las credenciales de firma de la app y revisar los límites del plan gratuito de EAS (`DECISIONS/0015`).

## Fuera del MVP (por ahora)

- Planificación anual (redactada y adjunta). La carga de archivos PDF/DOCX se intentará en versiones futuras.
- Estados de entrega de las actividades, fecha de las actividades y ayudas de calificación.
- Historial anual y archivo de períodos anteriores.
- Cálculo de notas y promedios.
- Vínculo entre actividades evaluables y la planificación.
- Estados finos de entrega ("con demora", "para recuperar").
- Nómina compartida entre cursos.
- Estado "suspendida" para las clases (por ahora el docente corre lo planificado de forma manual).
- Correr lo planificado más de una clase por vez.
- Mover una secuencia o una unidad entera a un lugar cualquiera del calendario.
- Carga de la nómina pegando una lista de nombres.
- Calendario de feriados y borrado múltiple de clases.
- Sugerencias con IA.
- Sincronización entre dispositivos y en la nube / backend, respaldo y exportación de datos. "Exportar e importar copia" es la primera funcionalidad posterior al MVP (`DECISIONS/0021`).
