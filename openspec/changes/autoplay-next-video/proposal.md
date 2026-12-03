# Proposal

## Why

La reproducción se detiene al terminar cada video: al abrir un resultado de búsqueda se crea una cola de un solo elemento y la auto-cola de relacionados está desactivada. En una TV Box el usuario espera que el siguiente video empiece solo, sin volver al buscador.

## What Changes

- Al abrir un video desde los resultados de búsqueda, usar todos los resultados actuales como cola, comenzando por el video seleccionado.
- Mantener la cola de las listas locales y del reproductor sin cambios.
- Activar siempre la auto-cola de relacionados al llegar al final de la cola, para continuar indefinidamente mientras haya relacionados.
- No mostrar la pestaña ni la lista de relacionados: se usan únicamente para la continuidad de la reproducción.
- Respetar repeat/shuffle: la auto-cola aplica cuando repeat está desactivado; repeat all y repeat one conservan su comportamiento actual.
- Si no hay relacionados disponibles, la reproducción se detiene al final de la cola.

## Capabilities

### New Capabilities

- Ninguna.

### Modified Capabilities

- `playback`: continuidad automática entre el video actual y el siguiente.

## Impact

- `app`: `SearchFragment`, `BaseListFragment` y `PlayerHelper`.
- Sin cambios de UI, base de datos, dependencias ni ajustes visibles.
- Red: se reutiliza la lista de relacionados ya incluida en `StreamInfo`; no se agregan llamadas.
- Plataformas: Android TV y TV Box.
