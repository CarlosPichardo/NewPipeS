# Tasks

## 1. Botón de salida

- [x] 1.1 Agregar el texto accesible "Salir de la app" y un `ImageButton` con `ic_arrow_back` al inicio de `toolbar_search_layout.xml`, ajustando el margen del campo de búsqueda; verificar que compila, que el botón solo aparece en la raíz de búsqueda y que recibe foco con D-pad.
- [x] 1.2 Implementar `exitApp()` en `MainActivity`: detener el reproductor con `PlayerHolder.getInstance().stopService()` y cerrar con `finishAndRemoveTask()`; verificar que no lanza errores si el reproductor no está activo.
- [x] 1.3 Conectar el botón de salida con `exitApp()`; verificar con reproducción activa que el audio se detiene y la app vuelve al launcher, y sin reproducción que cierra directamente.

## 2. Click derecho como BACK

- [x] 2.1 Capturar el botón secundario del mouse en `MainActivity` mediante `dispatchGenericMotionEvent`, el respaldo de `dispatchTouchEvent` y el `KEYCODE_BACK` con source mouse que sintetizan algunos firmwares, consumiendo press/release; verificar que el click derecho no abre menús contextuales.
- [x] 2.2 Agregar una guarda temporal para que un mismo click derecho ejecute BACK una sola vez aunque llegue como evento de botón, evento táctil o `KEYCODE_BACK` sintetizado; verificar con logs que solo hay una acción por click.
- [x] 2.3 Implementar el retroceso contextual del click derecho: cerrar teclado, cerrar sugerencias, salir de fullscreen, volver atrás o salir en la raíz; verificar cada caso en la app.
- [x] 2.4 En la raíz de búsqueda, hacer que el click derecho detenga la reproducción y cierre la app; verificar que el servicio y la notificación del reproductor se detienen antes de salir.

## 3. Verificación en dispositivos

- [x] 3.1 Ejecutar `.\gradlew.bat :app:testDebugUnitTest` y `.\gradlew.bat :app:assembleRelease -DskipFormatKtlint`; verificar que ambos terminan correctamente.
- [x] 3.2 Instalar el APK release firmado en la TV Box (`192.168.10.104:3222`) y en la Google TV (`192.168.10.102:5555`); verificar el botón de salida y el click derecho con un mouse físico.
- [x] 3.3 Verificar que BACK del control remoto, la rueda del mouse, la búsqueda, Listas y el reproductor siguen funcionando sin regresiones.

## Workflow follow-up

- Validar el cambio con `openspec validate "add-exit-and-mouse-back" --type change --strict`.
- Archivar el cambio cuando la implementación esté verificada.
