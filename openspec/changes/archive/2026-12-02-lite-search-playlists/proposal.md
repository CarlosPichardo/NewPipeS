# Proposal

## Why

NewPipeS se presenta como un cliente "super ligero" de solo búsqueda y visualización, pero el código sigue exponiendo la navegación completa de NewPipe: feed, suscripciones, descargas, historial, ajustes, comentarios, relacionados y selector de servicios. Eso contradice el objetivo del fork y hace que la experiencia en una TV Box sea innecesariamente compleja.

## What Changes

- La app arranca en una pantalla de búsqueda de YouTube; se eliminan el drawer, las pestañas de inicio y el selector de servicios.
- Se conservan la búsqueda de videos, el detalle del video, la reproducción y la pantalla completa.
- Se conservan la cola de reproducción y las listas de reproducción locales como única capa de organización.
- Se ocultan Suscripciones, Novedades, Descargas, Historial visible, Tendencias/kioscos, Ajustes, Acerca de, Donar, comentarios, relacionados, descarga, compartir, Kodi y los controles secundarios no esenciales del reproductor.
- La búsqueda se limita a resultados de video de YouTube; canales y listas remotas quedan fuera del alcance.
- La interfaz debe ser operable con control remoto/D-pad en Android TV y TV Box.
- **BREAKING**: la app deja de ofrecer las funciones de biblioteca, descargas y ajustes que hoy forman parte de NewPipe.
- Esta etapa recorta y oculta la interfaz; no elimina paquetes, dependencias ni código interno. La poda técnica queda para una etapa posterior.

## Capabilities

### New Capabilities

- `search`: búsqueda de videos en YouTube y presentación de resultados.
- `playback`: detalle del video, reproducción y controles esenciales.
- `library`: cola de reproducción y listas de reproducción locales.
- `app-shell`: arranque, navegación mínima, superficies ocultas y operación con D-pad/TV.

### Modified Capabilities

- Ninguna: el proyecto todavía no tiene specs.

## Impact

- `app`: `MainActivity`, `MainFragment`, `SearchFragment`, `VideoDetailFragment`, `BookmarkFragment`/listas, UI del reproductor, manifest y recursos.
- `shared`: no se modifica; las pantallas Compose de ajustes quedan inaccesibles.
- Servicios: YouTube queda fijo y se deja de exponer la selección de otros servicios.
- Build e instalación: APK debug `org.schabi.newpipe.debug`, compilado con Gradle e instalado por ADB en la TV Box.
- Dependencias: no se eliminan en esta etapa.
- Plataformas: solo Android; `desktopApp` e `iosApp` no se tocan.
