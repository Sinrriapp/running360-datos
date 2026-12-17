# Running 360: datos públicos de la app

Este repositorio lo lee la app Android de Running 360. No contiene claves ni datos personales.

- `eventos.json`: calendario de carreras, eventos y festivales de running. Se revisa todos los días y cada evento indica su fuente y fecha de verificación.
- `version.json`: última versión de la app. El botón **Actualizar** de la app lo consulta.
- `Running360.apk`: la app Android, firmada siempre con la misma clave para que cada versión se instale encima de la anterior.

El código de la app está en la rama `running360-apk` de un repositorio privado.
