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
