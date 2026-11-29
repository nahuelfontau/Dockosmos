# 0019 — Acceso a la base de datos: `expo-sqlite` directo

- **Estado:** aprobada
- **Fecha:** 2026-11-28
- **Relacionada con:** 0014 (prueba de concepto), 0015 (aprobación del stack, que dejó esta decisión pendiente), 0018 (modelo lógico)

## Contexto

El 0015 aprobó SQLite local mediante `expo-sqlite` y dejó pendiente si se accedería a la base directamente o con una librería. Se comparó el acceso directo con Drizzle ORM, la librería más mencionada para este stack, contra las necesidades del modelo del 0018.

## Decisión

Se accede a la base con **`expo-sqlite` directamente**, con:

- SQL escrito a mano.
- Migraciones controladas por `PRAGMA user_version` (técnica validada en el 0014 y usada como ejemplo en la documentación oficial de Expo).
- Una **capa de repositorio** en TypeScript: funciones tipadas que concentran todas las consultas.
- **Un único punto de entrada** para abrir la base (ver 0020).
- Consultas con parámetros, nunca armando el texto de la consulta (0014).

## Reglas técnicas verificadas en la documentación de `expo-sqlite` SDK 58 (a respetar y probar)

- `PRAGMA foreign_keys = ON` debe ejecutarse explícitamente al abrir la base. La documentación no indica que venga activada. Comprobarlo con una prueba en el proyecto real.
- Para las operaciones que dependen de claves foráneas y cascadas se usa `withTransactionAsync`. `withExclusiveTransactionAsync` corre en una conexión nueva a la que no se aplican los ajustes (como las claves foráneas) y no funciona en la versión web.
- `withTransactionAsync` no es exclusiva: cualquier consulta que se ejecute mientras está abierta queda incluida en la transacción. Hay que evitar consultas concurrentes dentro de las operaciones atómicas (correr lo planificado, intercambiar, desplazar), o usar `withTransactionSync` en las operaciones chicas, a costa de bloquear brevemente la interfaz. Se define en `ARCHITECTURE.md`.

## Razones

- El modelo vive en SQL: triggers, claves foráneas compuestas y `CHECK` con funciones de fecha (0018). Un ORM los escondería o duplicaría el esquema en dos lugares.
- Menos piezas para aprender a la vez: el responsable ya está incorporando TypeScript y React Native.
- SQL es una habilidad transferible a Python y backend, y es defendible en el portfolio.
- Drizzle todavía no tiene versión 1.0 estable y su parte de migraciones, la más delicada para este proyecto, está cambiando (ver abajo).
- Reversible: la base es SQLite común, y se puede sumar un ORM más adelante sin tocar los datos.

## Alternativas

- **Drizzle ORM.** Al 2026-11-28, la última versión estable en npm es la 0.45.4 y la 1.0.0-rc.6 (20 de noviembre de 2026) anuncia cambios incompatibles en las migraciones, según su página oficial de lanzamientos. Descartada por ahora; reevaluar cuando salga la 1.0 estable.
- Otras librerías de acceso a datos: no se evaluaron; no hay una razón concreta para hacerlo hoy.

## Costos aceptados

- Los tipos de las filas se declaran a mano y TypeScript no verifica que coincidan con las columnas. Se compensa con pruebas de cada función del repositorio.
- Más código repetitivo que con un ORM.

## Fuentes

- https://docs.expo.dev/versions/v58.0.0/sdk/sqlite/
- https://orm.drizzle.team/docs/latest-releases
- https://www.npmjs.com/package/drizzle-orm
