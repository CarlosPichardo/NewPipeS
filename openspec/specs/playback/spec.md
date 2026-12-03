# playback Specification

## Purpose

Reproduce el video seleccionado y muestra su información esencial en pantalla, sin distracciones sociales ni acciones secundarias.

## Requirements

### Requirement: Detalle esencial del video

El detalle SHALL mostrar título, canal y descripción del video; SHALL NOT mostrar comentarios ni videos relacionados.

#### Scenario: Abrir un video

- **WHEN** el usuario selecciona un resultado
- **THEN** ve el título, el canal, la descripción y el reproductor

#### Scenario: Sin pestañas sociales

- **WHEN** el detalle está visible
- **THEN** no aparecen pestañas de comentarios ni de videos relacionados

### Requirement: Reproducción en pantalla

La app SHALL reproducir el video dentro de la app y SHALL ofrecer una vista de pantalla completa.

#### Scenario: Reproducir un video

- **WHEN** el usuario abre un video
- **THEN** la app muestra el reproductor y permite iniciar la reproducción

#### Scenario: Activar pantalla completa

- **WHEN** el usuario activa pantalla completa
- **THEN** el video ocupa la pantalla y los controles siguen disponibles

### Requirement: Controles esenciales del reproductor

El reproductor SHALL ofrecer play/pausa, avance y retroceso, barra de progreso, pantalla completa, selección de calidad y acceso a la cola; SHALL NOT mostrar descarga, compartir, Kodi, segundo plano, popup ni capítulos.

#### Scenario: Controles visibles

- **WHEN** el usuario toca o enfoca el reproductor
- **THEN** ve solo los controles esenciales

#### Scenario: Acciones secundarias ausentes

- **WHEN** el usuario busca acciones secundarias en el reproductor
- **THEN** no encuentra descarga, compartir, Kodi, segundo plano, popup ni capítulos

#### Scenario: Cambiar la calidad

- **WHEN** el usuario activa el selector de calidad
- **THEN** puede elegir una calidad disponible para el video

### Requirement: Continuidad de la reproducción

La app SHALL mantener la reproducción en curso al volver a la búsqueda y SHALL exponer un mini reproductor para retomarla.

#### Scenario: Volver a buscar

- **WHEN** el usuario vuelve a la búsqueda mientras un video se reproduce
- **THEN** la reproducción continúa y aparece el mini reproductor

#### Scenario: Retomar desde el mini reproductor

- **WHEN** el usuario activa el mini reproductor
- **THEN** vuelve al detalle del video en reproducción

### Requirement: Continuidad desde los resultados de búsqueda

Al abrir un video desde los resultados de búsqueda, la app SHALL usar los resultados actuales como cola de reproducción, comenzando por el video seleccionado; al terminar un video, el siguiente resultado SHALL reproducirse automáticamente.

#### Scenario: Siguiente resultado

- **WHEN** termina el video actual abierto desde la búsqueda y hay más resultados
- **THEN** la app reproduce el siguiente resultado sin intervención del usuario

#### Scenario: Orden de la cola

- **WHEN** el usuario abre un resultado intermedio
- **THEN** la cola comienza en ese resultado y conserva el orden de la búsqueda

### Requirement: Continuidad al final de la cola

Cuando termina el último elemento de la cola y repeat está desactivado, la app SHALL agregar y reproducir automáticamente un video relacionado que no esté ya en la cola; SHALL repetir el proceso mientras existan relacionados disponibles.

#### Scenario: Final de los resultados

- **WHEN** termina el último resultado de búsqueda y hay relacionados
- **THEN** la app reproduce un relacionado automáticamente

#### Scenario: Sin relacionados

- **WHEN** termina el último elemento y no hay relacionados disponibles
- **THEN** la reproducción se detiene

#### Scenario: Lista local

- **WHEN** termina un video de una lista local y hay otro elemento en la lista
- **THEN** la app reproduce el siguiente elemento de la lista

### Requirement: Relacionados solo para continuidad

La app SHALL NOT mostrar la pestaña ni la lista de videos relacionados; los relacionados SHALL usarse únicamente para la reproducción automática.

#### Scenario: Detalle sin relacionados

- **WHEN** el usuario abre el detalle de un video
- **THEN** no aparecen pestañas ni listas de relacionados

### Requirement: Repeat y shuffle sin regresiones

La app SHALL conservar el comportamiento actual de repeat y shuffle; la auto-cola de relacionados SHALL aplicar solo cuando repeat está desactivado.

#### Scenario: Repeat activo

- **WHEN** el usuario activa repeat all o repeat one
- **THEN** la reproducción respeta ese modo y no agrega relacionados
