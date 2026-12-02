# search Specification

## Purpose

Permite buscar videos en YouTube desde una pantalla de inicio única y abrir un resultado para reproducirlo.

## Requirements

### Requirement: La búsqueda es la pantalla de inicio

La app SHALL abrir una pantalla de búsqueda al iniciar y SHALL mostrar el campo de búsqueda listo para recibir una consulta.

#### Scenario: Inicio sin búsqueda previa

- **WHEN** el usuario abre la app
- **THEN** ve el campo de búsqueda y puede escribir una consulta

#### Scenario: Inicio con búsqueda previa

- **WHEN** el usuario abre la app después de una sesión anterior
- **THEN** ve la última búsqueda y sus resultados, o el campo vacío si no hay historial

### Requirement: Búsqueda limitada a videos de YouTube

La app SHALL buscar únicamente en YouTube y SHALL presentar solo resultados de video; SHALL NOT ofrecer canales, listas remotas ni resultados de otros servicios.

#### Scenario: Consulta de búsqueda

- **WHEN** el usuario envía una consulta
- **THEN** la app muestra una lista de videos de YouTube

#### Scenario: Servicio no configurable

- **GIVEN** que la app está configurada para YouTube
- **WHEN** el usuario busca
- **THEN** no existe un selector de servicio ni resultados de otros servicios

### Requirement: Un resultado abre el detalle del video

La app SHALL abrir el detalle del video seleccionado al activar un resultado de búsqueda.

#### Scenario: Seleccionar un video

- **WHEN** el usuario selecciona un resultado
- **THEN** la app abre el detalle del video y prepara la reproducción

### Requirement: Estados de búsqueda

La app SHALL mostrar un estado vacío cuando una búsqueda no devuelva resultados y SHALL permitir reintentar cuando falle la consulta.

#### Scenario: Sin resultados

- **WHEN** la búsqueda termina sin videos
- **THEN** la app muestra un mensaje de que no hay resultados

#### Scenario: Error de red

- **WHEN** la búsqueda falla por un error de red
- **THEN** la app muestra el error y una acción para reintentar
