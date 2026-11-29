# 0020 — Cifrado de la base de datos: sin cifrado en el MVP, con revisión obligatoria

- **Estado:** aprobada
- **Fecha:** 2026-11-28
- **Relacionada con:** 0012 (un dispositivo por docente), 0015 (condición: analizar el cifrado antes de guardar nombres de estudiantes), 0016, 0019

## Contexto

El 0015 pidió analizar el cifrado de la base antes de guardar nombres de estudiantes en la app real. La base guarda nombres y apellidos, asistencia y calificaciones, en el dispositivo del propio docente (0012). No guarda DNI, domicilio, teléfono ni información familiar.

## Lo verificado (documentación oficial, noviembre de 2026)

- `expo-sqlite` SDK 58 admite SQLCipher en Android, iOS y macOS mediante una opción del plugin de configuración (`useSQLCipher`) y regenerando el proyecto nativo. No funciona en Expo Go. No figura la versión web, que usa un SQLite precompilado distinto.
- Si la app no incluye SQLCipher, la instrucción que establece la contraseña se ignora sin dar error y la base queda sin cifrar. Hay que verificarlo con una prueba.
- La contraseña debería guardarse con `expo-secure-store`, que está disponible en Android, iOS y tvOS, pero no en web. En la versión web no hay cifrado posible con este stack.
- Android tiene un respaldo automático (Auto Backup): las apps que apuntan a Android 6 o superior participan por defecto, y los datos se suben a Google Drive con cifrado de extremo a extremo en Android 9 o superior. Entre lo que incluye están los archivos de bases de datos creados con `SQLiteOpenHelper`. No se verificó todavía que el archivo de `expo-sqlite` entre en ese respaldo.
- `expo-secure-store` excluye sus datos del respaldo porque no se podrían descifrar tras restaurarlos. Una base cifrada restaurada sin su contraseña quedaría ilegible, así que con cifrado habría que desactivar o excluir el respaldo de la base.

## Decisión

**No se cifra la base en el MVP.** Se deja preparado y con una fecha de revisión:

- La base se abre desde **un único punto de entrada** (donde en el futuro iría la contraseña).
- **Revisión obligatoria del cifrado antes de la primera versión que use un docente real.** Hoy no hay usuarios con datos, que es el momento en que cifrar es más barato: una vez que existen bases sin cifrar en uso, hay que migrarlas.
- La limitación de la web (sin cifrado posible) queda documentada.
- Antes de publicar la app, revisar las obligaciones legales sobre datos personales (por ejemplo, la Ley 25.326 en Argentina). El responsable del producto debe consultarlo con quien corresponda; no es un análisis jurídico.

## Razones

- Los datos son pocos y de baja sensibilidad, y ya están protegidos por el bloqueo de pantalla y el aislamiento entre apps del sistema.
- Lo que SQLCipher agregaría es proteger el archivo ante alguien que lo extraiga con acceso privilegiado. Frente a eso, el costo es alto: dejar Expo Go y pasar a development builds (con el límite de compilaciones gratuitas de EAS, ver 0015), administrar una clave, sin protección posible en la web y con una interacción delicada con el respaldo.
- Dejarlo preparado evita reescrituras si se decide cifrar más adelante.

## Alternativas

- **SQLCipher desde el MVP en Android e iOS:** descartada por ahora, por el costo descrito; reevaluar antes de la primera versión con docentes reales.
- **Cifrar solo las columnas de nombres desde la aplicación:** descartada; complica el orden alfabético y las búsquedas, y reinventa lo que SQLCipher ya resuelve.

## Fuentes

- https://docs.expo.dev/versions/v58.0.0/sdk/sqlite/
- https://docs.expo.dev/versions/v58.0.0/sdk/securestore.md
- https://developer.android.com/identity/data/autobackup
