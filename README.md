# Mis Finanzas — Android

App personal para registrar ingresos, gastos, balance y metas de ahorro en COP.
Los datos se guardan localmente en el dispositivo mediante el almacenamiento del WebView.
Incluye exportación e importación de respaldo JSON y modo claro/oscuro.

## Compilar el APK desde GitHub
1. Descomprime el ZIP en tu tablet.
2. En tu repositorio GitHub usa **Add file > Upload files** y sube el CONTENIDO de esta carpeta (no el ZIP como único archivo). Deben quedar `index.html`, `app/`, `build.gradle`, `settings.gradle`, `gradle.properties` y `.github/workflows/android.yml` en la raíz.
3. Confirma los cambios en la rama `main`.
4. Abre **Actions** y selecciona **Generar APK Android**.
5. Pulsa **Run workflow** si no se inicia automáticamente.
6. Cuando termine en verde, abre la ejecución y descarga el artefacto `Mis-Finanzas-APK`.
7. Descomprime ese artefacto y toca `app-debug.apk` para instalarlo.

El APK debug es para pruebas. No está firmado para distribución en Google Play.
