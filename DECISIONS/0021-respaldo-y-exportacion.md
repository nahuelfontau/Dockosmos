# 0021 — Respaldo y exportación: estimación y calendario

- **Estado:** aprobada
- **Fecha:** 2026-11-28
- **Relacionada con:** 0011 (alcance del MVP), 0012 (un dispositivo por docente), 0016 (limitación sin respaldo), 0018, 0020

## Contexto

El 0016 pidió estimar cuánto costaría una exportación o un respaldo simple, una vez diseñado el modelo de datos (`DATABASE.md`). La base es un único archivo SQLite, tiene versión (`PRAGMA user_version`) y se abre desde un único punto de entrada.

## Estimación (del asistente, no medida)

Herramientas del SDK 58 que se usarían: `expo-sqlite` incluye funciones para serializar la base o copiarla (a verificar al implementar), `expo-file-system` con las clases `File` y `Paths` y `expo-sharing` para guardar y compartir el archivo, y `expo-document-picker` (Android, iOS y web) para elegir un archivo.

| Pieza | Esfuerzo |
|---|---|
| Exportar: serializar la base, guardar el archivo, abrir el menú de compartir | chico |
| Importar: elegir el archivo, comprobar que es una base de esta app y que su versión no es más nueva que la de la app, guardar una copia de la base actual, reemplazarla y correr las migraciones si la copia es más vieja | mediano; es lo más delicado |
| Aviso y confirmación ("esto reemplaza todos tus datos") | chico |
| Web: otro camino de exportar e importar (descarga y selector del navegador) | mediano |
| Pruebas: éxito, archivo corrupto, archivo de otra app, versión más nueva, interrupción a mitad | mediano |

En total, entre una y tres sesiones de trabajo para Android, y más si se incluye la web. Consecuencia de privacidad: como la base no se cifra (0020), el archivo exportado contiene los nombres en claro y el docente decide a dónde lo envía.

## Decisión

- El MVP **mantiene el alcance del 0011: no incluye exportación, respaldo ni sincronización.**
- El MVP **suma un aviso dentro de la app** de que los datos están guardados solo en ese dispositivo (era un punto de seguimiento del 0016).
- **"Exportar e importar copia" es la primera funcionalidad posterior al MVP** y figura en el `ROADMAP.md`.
- Antes de afirmar algo sobre el respaldo automático de Android, se verifica en un celular si la base de `expo-sqlite` entra en el Auto Backup y se decide `android.allowBackup` al configurar el proyecto (ver 0020). Hasta entonces, la documentación para el usuario no promete ni niega que los datos se recuperen al cambiar de celular.

## Razones

- Respeta el alcance definido y reduce el riesgo con una medida de costo mínimo.
- Convertir la exportación en la primera funcionalidad posterior, con estimación y no como una idea sin fecha, reconoce que perder un ciclo lectivo cargado es la falla más costosa para un docente.

## Alternativas

- **Exportación simple dentro del MVP:** descartada por ahora; amplía el alcance de la primera versión, y lo caro es importar con seguridad.
- **Dejar la exportación sin fecha:** descartada; mantiene el riesgo sin un plan.

## Seguimiento

- Verificar el comportamiento del Auto Backup en un celular real.
- Escribir el texto del aviso dentro de la app al diseñar las pantallas.
