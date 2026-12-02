# Tasks

## 1. Shell mínimo y arranque

- [x] 1.1 Quitar el drawer y las pestañas de inicio del host y eliminar la lógica de `ActionBarDrawerToggle`; verificar que `MainActivity` compila y que no hay forma de abrir Suscripciones, Novedades, Descargas, Historial, Tendencias, Ajustes, Acerca de, Donar ni el selector de servicios.
- [x] 1.2 Arrancar `SearchFragment` como raíz, ajustar el back stack y `onHomeButtonPressed` para volver a búsqueda o cerrar; verificar los escenarios de atrás desde búsqueda, listas y detalle.
- [x] 1.3 Fijar YouTube al iniciar y quitar el selector de servicio; verificar que la búsqueda siempre consulta YouTube y que no hay cambio de servicio en la UI.

## 2. Búsqueda

- [x] 2.1 Limitar los filtros y resultados a videos; verificar que una consulta no muestra canales ni listas remotas y que no hay filtros para esos tipos.
- [x] 2.2 Verificar los estados de búsqueda vacía, error de red y reintento; verificar que el mensaje y la acción de reintento aparecen en cada caso.
- [x] 2.3 Añadir la acción "Listas" al toolbar de búsqueda y conectarla con la pantalla de listas; verificar que abre y que atrás vuelve a la búsqueda.

## 3. Detalle y reproducción

- [x] 3.1 Ocultar las pestañas de comentarios y relacionados y conservar la descripción; verificar que el detalle no muestra tabs sociales y que la descripción sigue visible.
- [x] 3.2 Ocultar en el detalle segundo plano, popup, descarga, compartir, navegador y Kodi, conservando "Añadir a"; verificar que no aparecen y que añadir a lista sigue funcionando.
- [x] 3.3 Recortar el reproductor a play/pausa, avance/retroceso, progreso, pantalla completa, calidad y cola; verificar que los controles ocultos no reciben foco con D-pad.
- [x] 3.4 Verificar la continuidad con el mini reproductor al volver a búsqueda y al retomarlo; verificar que la reproducción no se corta.

## 4. Listas locales y cola

- [x] 4.1 Agregar un modo local a la pantalla de listas que filtre las listas remotas y oculte sus acciones; verificar con una base que tenga listas locales y remotas que solo se ven las locales.
- [x] 4.2 Conectar "Añadir a" y la pantalla de listas con las listas locales; verificar crear, renombrar, eliminar, agregar y quitar videos.
- [x] 4.3 Verificar la cola de reproducción: abrir, reordenar, quitar, shuffle y repeat; verificar que el orden y los modos se respetan.

## 5. TV Box y enlaces

- [x] 5.1 Revisar y ajustar el orden de foco de búsqueda, acción Listas, resultados, detalle y reproductor; verificar el recorrido completo con D-pad y foco visible.
- [x] 5.2 Verificar el arranque desde el lanzador de Android TV y un flujo completo sin pantalla táctil; verificar en TV Box o emulador de TV.
- [x] 5.3 Restringir `RouterActivity` a enlaces de video; verificar que un enlace de canal o lista no abre pantallas ocultas.

## 6. Build, instalación y verificación

- [x] 6.1 Ejecutar las pruebas unitarias y el build debug: `.\gradlew.bat :app:testDebugUnitTest` y `.\gradlew.bat :app:assembleDebug -DskipFormatKtlint`; verificar que ambos terminan sin errores.
- [x] 6.2 Conectar la TV Box por ADB y verificar `adb devices`; instalar `app\build\outputs\apk\debug\app-debug.apk` con `adb install -r`. Si hay conflicto de firma, desinstalar `org.schabi.newpipe.debug` (advertir pérdida de datos) y reinstalar.
- [x] 6.3 Ejecutar la prueba de aceptación en la TV Box: lanzar desde leanback, buscar, abrir un video, reproducir, pantalla completa, cambiar calidad, abrir cola, crear una lista y volver atrás; verificar cada paso.

## Workflow follow-up

- Validar el cambio con `openspec validate --change lite-search-playlists`.
- Archivar el cambio cuando la implementación esté verificada.
