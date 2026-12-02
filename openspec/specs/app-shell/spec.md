# app-shell Specification

## Purpose

Define el arranque y la navegación mínima de la app, incluidas las superficies ocultas y la operación con control remoto en TV.

## Requirements

### Requirement: Navegación mínima

La app SHALL exponer solo dos destinos de navegación, búsqueda y listas; SHALL NOT mostrar drawer, pestañas de inicio, selector de servicios ni accesos a ajustes, acerca o donaciones.

#### Scenario: Navegar por la app

- **WHEN** el usuario está en la app
- **THEN** solo puede ir a búsqueda o listas, además del detalle y el reproductor

#### Scenario: Sin menús heredados

- **WHEN** el usuario busca menús o accesos directos
- **THEN** no encuentra Suscripciones, Novedades, Descargas, Historial, Tendencias, Ajustes, Acerca de, Donar ni selector de servicios

### Requirement: Arranque y retroceso

La app SHALL iniciar en búsqueda y SHALL volver a búsqueda al retroceder desde listas o desde el detalle; SHALL cerrar la app al retroceder desde búsqueda sin una pantalla anterior.

#### Scenario: Inicio de la app

- **WHEN** el usuario abre la app
- **THEN** la pantalla inicial es la búsqueda

#### Scenario: Retroceder desde el detalle

- **WHEN** el usuario presiona atrás en el detalle
- **THEN** vuelve a la búsqueda con la consulta y los resultados anteriores

#### Scenario: Retroceder desde listas

- **WHEN** el usuario presiona atrás en listas
- **THEN** vuelve a la búsqueda

#### Scenario: Retroceder desde búsqueda

- **WHEN** el usuario presiona atrás en búsqueda sin otra pantalla
- **THEN** la app se cierra

### Requirement: Operación con control remoto

Todos los elementos interactivos SHALL ser alcanzables y activables con un control remoto o D-pad, y el foco SHALL ser visible en búsqueda, resultados, listas, detalle y reproductor.

#### Scenario: Enfocar la búsqueda

- **WHEN** el usuario navega con el D-pad en la pantalla de búsqueda
- **THEN** el campo de búsqueda recibe el foco y puede abrir el teclado

#### Scenario: Recorrer resultados

- **WHEN** el usuario se mueve por los resultados con el D-pad
- **THEN** el foco se mueve de forma predecible y el elemento enfocado se distingue

#### Scenario: Controlar el reproductor

- **WHEN** el usuario navega por los controles del reproductor con el D-pad
- **THEN** puede activar play/pausa, avance y retroceso, pantalla completa, calidad y cola

#### Scenario: Retroceder con el control remoto

- **WHEN** el usuario presiona atrás en el control remoto
- **THEN** la app aplica el mismo comportamiento de retroceso definido para la navegación

### Requirement: TV Box y leanback

La app SHALL poder iniciarse desde el lanzador de Android TV y SHALL NOT depender de interacciones táctiles para completar búsqueda, reproducción o listas.

#### Scenario: Lanzar desde Android TV

- **WHEN** el usuario abre la app desde el lanzador de la TV Box
- **THEN** la app inicia en búsqueda y es operable con el control remoto

#### Scenario: Dispositivo sin pantalla táctil

- **GIVEN** un dispositivo sin pantalla táctil
- **WHEN** el usuario completa una búsqueda y reproduce un video
- **THEN** todas las acciones necesarias se pueden hacer con el control remoto
