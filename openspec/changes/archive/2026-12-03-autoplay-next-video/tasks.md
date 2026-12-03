# Tasks

## 1. Cola desde la búsqueda

- [x] 1.1 Hacer `onStreamSelected` protected en `BaseListFragment` y sobrescribirlo en `SearchFragment` para construir un `SinglePlayQueue` con los `StreamInfoItem` cargados y el índice del video seleccionado; verificar que la cola empieza en el video elegido y conserva el orden.
- [x] 1.2 Abrir el detalle con `NavigationHelper.openVideoDetailFragment` pasando la cola; verificar que el video seleccionado se reproduce y que el botón de cola muestra los resultados.

## 2. Auto-cola de relacionados

- [x] 2.1 Hacer que `PlayerHelper.isAutoQueueEnabled()` devuelva siempre `true`; verificar que al terminar el último elemento se agrega un relacionado y la reproducción continúa.
- [x] 2.2 Verificar que la pestaña y la lista de relacionados siguen ocultas y que repeat all/repeat one conservan su comportamiento.

## 3. Verificación

- [x] 3.1 Ejecutar `.\gradlew.bat :app:testDebugUnitTest` y `.\gradlew.bat :app:assembleRelease -DskipFormatKtlint` con JDK 21; verificar que ambos terminan correctamente.
- [x] 3.2 Instalar el release en la Google TV (la TV Box estaba fuera de red) y verificar el avance al siguiente resultado, el final de la cola de búsqueda y el salto a un relacionado.

## Workflow follow-up

- Validar el cambio con `openspec validate "autoplay-next-video" --type change --strict`.
- Archivar el cambio cuando la implementación esté verificada.
