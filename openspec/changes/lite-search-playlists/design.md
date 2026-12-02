# Design

## Context

La app Android es un host de fragments: `MainActivity` contiene un drawer, `MainFragment` con pestañas de inicio y un mini reproductor en un bottom sheet. La búsqueda es un fragment que se abre desde el toolbar; el detalle (`VideoDetailFragment`) integra el reproductor, pestañas de comentarios/relacionados/descripción y controles inline. Las listas locales y remotas comparten `BookmarkFragment`. Ya existe soporte de Android TV (lanzador leanback, `FocusOverlayView` y manejo de D-pad en el reproductor).

Restricciones: mantener el extractor y el reproductor actuales, no agregar dependencias, no tocar `desktopApp` ni `iosApp`, y no podar código en esta etapa. Ver `proposal.md` para la motivación.

## Goals / Non-Goals

**Goals:**

- Dejar una shell de dos destinos: búsqueda y listas.
- Conservar búsqueda, detalle, reproducción, cola y listas locales.
- Ocultar las superficies heredadas sin borrar paquetes ni dependencias.
- Mantener la operación completa con control remoto en TV Box.

**Non-Goals:**

- Reescribir la UI en Compose.
- Eliminar código, recursos o dependencias para reducir el APK.
- Conservar suscripciones, feed, descargas, historial visible, ajustes, comentarios o relacionados.
- Soportar otros servicios además de YouTube.
- Cambiar el modelo de datos o migrar la base de datos.

## Decisions

### D1: Reutilizar los fragments existentes

Se reutilizan `SearchFragment`, `VideoDetailFragment`, el reproductor y la gestión de listas locales. No se crea una UI nueva ni se cambia el extractor. La alternativa de reescribir en Compose se descarta por alcance y riesgo: duplicaría búsqueda, reproducción y manejo de TV antes de validar el producto mínimo.

### D2: Búsqueda como raíz y listas como acción del toolbar

La app arranca directamente en `SearchFragment`; no hay drawer, pestañas de inicio ni barra inferior. El acceso a listas se agrega como acción del toolbar de búsqueda y abre la pantalla de listas locales. Se descarta una barra inferior porque el mini reproductor ocupa el borde inferior y porque agregar un host nuevo duplicaría el manejo de toolbar, back stack y foco. Se descarta mantener `MainFragment` porque su modelo de pestañas no incluye búsqueda y obligaría a conservar el arranque en Tendencias/Feed.

### D3: Ocultar y recortar, no podar

Las superficies no deseadas se quitan de la navegación y se ocultan con `GONE`, no con `INVISIBLE`, para que no queden focos muertos en TV. El código y las dependencias permanecen. La poda técnica se trata como una etapa posterior para no mezclar el cambio de producto con cirugía de build.

### D4: YouTube fijo y búsqueda limitada a videos

Al iniciar se fija el servicio YouTube y se elimina el selector. La búsqueda usa el filtro de videos y no ofrece resultados de canales ni listas remotas. Así se evita conservar `ChannelFragment` y `PlaylistFragment`, que no forman parte del mínimo. La alternativa multi-servicio o con resultados mixtos se descarta porque amplía la superficie y obliga a mantener pantallas adicionales.

### D5: Detalle con descripción, sin comentarios ni relacionados

`VideoDetailFragment` conserva título, canal, descripción y reproductor. Se fuerzan a ocultos los tabs de comentarios y relacionados; queda la descripción como único contenido del pager, por lo que la barra de tabs puede desaparecer. Se conserva “Añadir a” para listas locales y se ocultan los controles de segundo plano, popup, descarga, compartir, navegador y Kodi.

### D6: Reproductor con controles esenciales

El reproductor conserva play/pausa, avance/retroceso, barra de progreso, pantalla completa, selector de calidad y acceso a la cola. Se ocultan descarga, compartir, Kodi, segundo plano, popup, capítulos, velocidad y pistas de audio. La cola se mantiene porque es la capa de organización elegida. Los controles ocultos se marcan `GONE` y se revisa que el D-pad no los recorra.

### D7: Listas locales reutilizando `BookmarkFragment`

`BookmarkFragment` ya concentra la creación, renombrado, eliminación y orden de listas. Se le agrega un modo local que filtra las listas remotas y oculta sus acciones. Se descarta crear una pantalla nueva porque duplicaría consultas, adaptadores y diálogos ya existentes. El acceso se expone una sola vez desde el toolbar de búsqueda.

### D8: TV Box con la infraestructura existente

Se conserva el lanzador leanback, `DeviceUtils.isTv`, `FocusOverlayView` y el manejo de D-pad del reproductor. El trabajo nuevo es auditar el orden de foco en el campo de búsqueda, la acción de listas, los resultados, el detalle y el reproductor. No se introduce una navegación táctil obligatoria.

### D9: Enlaces externos solo para videos

`RouterActivity` sigue abriendo videos, pero los enlaces de canales o listas no deben abrir pantallas ocultas. Se restringen esos casos a ignorar el enlace o a abrir la búsqueda. Así la navegación externa respeta el alcance de solo videos.

### D10: Arranque y back stack

`MainActivity` inicia `SearchFragment` como raíz. Listas y detalle se apilan encima; atrás desde cualquiera de ellos vuelve a búsqueda, y atrás desde búsqueda cierra la app. El mini reproductor sigue viviendo en `fragment_player_holder` y se conserva al navegar. Se elimina la lógica de drawer y el supuesto de que `fragment_holder` contiene `MainFragment`.

## Risks / Trade-offs

- **`SearchFragment` depende del toolbar y del drawer de `MainActivity`** → simplificar `MainActivity`, revisar `onCreateOptionsMenu`, `updateDrawerNavigation` y `onHomeButtonPressed`, y probar el back stack.
- **Ocultar tabs o controles puede dejar espacios vacíos o focos muertos** → usar `GONE`, revisar el layout en TV y recorrer todos los controles con D-pad.
- **`BookmarkFragment` mezcla listas locales y remotas** → agregar un modo local, filtrar elementos remotos y ocultar sus diálogos; probar con una base que ya tenga listas remotas.
- **Los enlaces externos pueden abrir pantallas fuera del mínimo** → restringir `RouterActivity` a videos y probar enlaces de canal/lista.
- **El APK no se reduce en esta etapa** → comunicar que “ligero” es de producto/UI, no de tamaño; planificar la poda como cambio posterior.
- **Conflicto de firma o conexión ADB con la TV Box** → verificar `adb devices`; si la firma no coincide, desinstalar `org.schabi.newpipe.debug` (pierde datos) antes de instalar.

## Migration Plan

- Implementar en una rama y compilar el APK debug con `.\gradlew.bat :app:assembleDebug -DskipFormatKtlint`.
- Instalar en la TV Box con `adb install -r app\build\outputs\apk\debug\app-debug.apk`; si hay conflicto de firma, desinstalar el paquete debug y reinstalar.
- Verificar manualmente: lanzar desde el lanzador de Android TV, buscar con D-pad, abrir un video, reproducir, pantalla completa, calidad, cola, listas locales y comportamiento de atrás.
- Rollback: revertir el commit o reinstalar el APK anterior. No hay migración de base de datos; las funciones ocultas quedan dormidas.

## Open Questions

- La dirección ADB y la versión de Android de la TV Box se confirman al momento de instalar; no cambian el diseño.
