# library Specification

## Purpose

Permite organizar la reproducción con una cola de reproducción y listas de reproducción locales.

## Requirements

### Requirement: Cola de reproducción

La app SHALL mantener una cola con el video actual y SHALL permitir verla, reordenarla, quitar elementos, activar shuffle y repetir.

#### Scenario: Abrir la cola

- **WHEN** el usuario activa la cola desde el reproductor
- **THEN** ve los videos en el orden actual

#### Scenario: Reordenar la cola

- **WHEN** el usuario mueve un elemento de la cola
- **THEN** el nuevo orden se conserva para la reproducción

#### Scenario: Quitar un elemento

- **WHEN** el usuario quita un video de la cola
- **THEN** el video deja de reproducirse en esa cola

#### Scenario: Shuffle y repeat

- **WHEN** el usuario activa shuffle o repeat
- **THEN** la reproducción respeta ese modo

### Requirement: Listas de reproducción locales

La app SHALL permitir crear, renombrar y eliminar listas locales, y agregar o quitar videos de ellas.

#### Scenario: Crear una lista

- **WHEN** el usuario crea una lista con un nombre
- **THEN** la lista aparece en la pantalla de listas

#### Scenario: Agregar un video a una lista

- **WHEN** el usuario elige "Añadir a" en un video
- **THEN** puede agregarlo a una lista local existente o crear una nueva

#### Scenario: Quitar un video de una lista

- **WHEN** el usuario quita un video de una lista local
- **THEN** el video deja de aparecer en esa lista

### Requirement: Acceso único a las listas locales

La app SHALL exponer un único acceso a las listas locales desde la navegación mínima y SHALL mostrar solo listas locales en esa pantalla.

#### Scenario: Abrir listas

- **WHEN** el usuario activa el acceso a listas
- **THEN** ve solo sus listas locales

#### Scenario: Listas remotas ausentes

- **WHEN** el usuario navega por la pantalla de listas
- **THEN** no encuentra listas remotas ni marcadores de otros servicios
