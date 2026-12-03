# Tasks

## 1. Cola desde la búsqueda

- [ ] 1.1 Hacer `onStreamSelected` protected en `BaseListFragment` y sobrescribirlo en `SearchFragment` para construir un `SinglePlayQueue` con los `StreamInfoItem` cargados y el índice del video seleccionado; verificar que la cola empieza en el video elegido y conserva el orden.
- [ ] 1.2 Abrir el detalle con `NavigationHelper.openVideoDetailFragment` pasando la cola; verificar que el video seleccionado se reproduce y que el botón de cola muestra los resultados.

## 2. Auto-cola de relacionados

- [ ] 2.1 Hacer que `PlayerHelper.isAutoQueueEnabled()` devuelva siempre `true`; verificar que al terminar el último elemento se agrega un relacionado y la reproducción continúa.
- [ ] 2.2 Verificar que la pestaña y la lista de relacionados siguen ocultas y que repeat all/repeat one conservan su comportamiento.

## 3. Verificación

- [ ] 3.1 Ejecutar `.\gradlew.bat :app:testDebugUnitTest` y `.\gradlew.bat :app:assembleRelease -DskipFormatKtlint` con JDK 21; verificar que ambos terminan correctamente.
- [ ] 3.2 Instalar el release y verificar en la TV Box: siguiente resultado, final de resultados con relacionados, lista local y parada cuando no hay relacionados.

## Workflow follow-up

- Validar el cambio con `openspec validate "autoplay-next-video" --type change --strict`.
- Archivar el cambio cuando la implementación esté verificada.
