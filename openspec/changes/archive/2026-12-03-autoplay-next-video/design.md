# Design

## Context

La búsqueda lite abre cada video con una cola de un solo elemento (`SinglePlayQueue`), por lo que el reproductor no tiene un siguiente al terminar. NewPipe ya soporta colas con varios elementos y una auto-cola de relacionados que se activa al llegar al último elemento, pero esa opción está desactivada por defecto y su interruptor vive en la pestaña de relacionados, que en este fork está oculta.

Las listas locales ya construyen una cola con todos sus elementos (`LocalPlaylistFragment.getPlayQueue()`), así que su avance automático se conserva.

## Goals / Non-Goals

**Goals:**

- Reproducir el siguiente resultado de búsqueda automáticamente.
- Continuar con relacionados al terminar la cola, sin mostrar la UI de relacionados.
- Mantener listas locales, cola, repeat y shuffle sin regresiones.
- No agregar ajustes ni llamadas de red adicionales.

**Non-Goals:**

- Mostrar la pestaña de relacionados o canales.
- Cambiar el orden de los resultados de búsqueda.
- Repetir en bucle la misma lista.
- Descargar o precargar videos fuera de la cola.

## Decisions

### D1: Cola construida con los resultados de búsqueda

`SearchFragment` toma todos los `StreamInfoItem` cargados en `infoListAdapter`, encuentra el índice del video seleccionado por identidad o URL y crea un `SinglePlayQueue` con esa lista y ese índice. Luego abre el detalle con `NavigationHelper.openVideoDetailFragment` pasando esa cola. Si el video no está en la lista, se usa una cola de un solo elemento como respaldo.

Se elige `SinglePlayQueue` porque ya acepta una lista de `StreamInfoItem` y un índice, y es el mismo tipo que usan las listas locales.

### D2: Auto-cola de relacionados siempre activa

`PlayerHelper.isAutoQueueEnabled()` devuelve `true` siempre. El reproductor ya implementa `maybeAutoQueueNextStream()`: cuando el elemento actual es el último de la cola, repeat está desactivado y hay relacionados, agrega el primer relacionado que no esté ya en la cola. Al empezar ese relacionado, el proceso se repite, manteniendo la reproducción continua.

No se muestra la pestaña de relacionados; solo se usa `StreamInfo.getRelatedItems()`, que ya viene en la información del video.

### D3: Repeat y shuffle sin cambios

La auto-cola solo se activa con `REPEAT_MODE_OFF`, igual que el comportamiento existente de NewPipe. Si el usuario activa repeat all, la cola se repite; si activa repeat one, se repite el video actual. Shuffle conserva su lógica.

### D4: Listas locales sin cambios

`LocalPlaylistFragment` ya entrega una cola con todos los elementos de la lista. No se modifica su construcción de cola; solo se beneficia de la auto-cola de relacionados al llegar al final.

## Risks / Trade-offs

- **La cola es una foto del momento** → si se cargan más resultados después de abrir el video, no se agregan solos; al llegar al final continúa con relacionados.
- **Relacionados ocultos** → se reproducen videos que no aparecen en la UI; es el comportamiento necesario para continuar sin exponer la pestaña.
- **Sin relacionados disponibles** → la reproducción se detiene; no se inventan videos.
- **Repeat one** → repite el mismo video, como configuración explícita del usuario.
- **Datos móviles** → la continuidad puede consumir datos; el alcance es TV Box/Android TV.

## Migration Plan

- Implementar y verificar con un video corto desde búsqueda.
- Verificar el paso al siguiente resultado y el salto a relacionados al final.
- Verificar una lista local y el repeat.
- Rollback: revertir el commit; no hay migración de datos.

## Open Questions

Ninguna: el usuario eligió resultados de búsqueda y luego relacionados.
