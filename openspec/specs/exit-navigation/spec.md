# exit-navigation Specification

## Purpose

Permite salir de la app con una acción visible y usar el click derecho del mouse como retroceso en todas las pantallas.

## Requirements

### Requirement: Botón de salida en la raíz de búsqueda

La raíz de búsqueda SHALL mostrar un botón con flecha de salida y descripción accesible "Salir de la app"; al activarlo SHALL detener la reproducción activa y cerrar la app.

#### Scenario: Salir sin reproducción activa

- **WHEN** el usuario activa el botón de salida sin audio ni video reproduciéndose
- **THEN** la app se cierra y vuelve al launcher

#### Scenario: Salir con reproducción activa

- **WHEN** el usuario activa el botón de salida mientras hay un video o audio reproduciéndose
- **THEN** la reproducción se detiene, se libera el reproductor y la app se cierra

#### Scenario: Descripción accesible

- **WHEN** un lector de pantalla o el foco de TV enfoca el botón de salida
- **THEN** anuncia "Salir de la app"

### Requirement: Click derecho como BACK

El click derecho del mouse SHALL ejecutar el mismo retroceso contextual que el BACK del sistema.

#### Scenario: Teclado abierto

- **WHEN** el usuario hace click derecho mientras el teclado en pantalla está abierto
- **THEN** el teclado se cierra y la pantalla actual permanece visible

#### Scenario: Sugerencias de búsqueda abiertas

- **WHEN** el usuario hace click derecho con el panel de sugerencias visible
- **THEN** el panel de sugerencias se cierra

#### Scenario: Pantalla con historial

- **WHEN** el usuario hace click derecho en Listas o en Detalle
- **THEN** vuelve a la pantalla anterior

#### Scenario: Reproductor en pantalla completa

- **WHEN** el usuario hace click derecho con el reproductor en pantalla completa
- **THEN** sale de pantalla completa y mantiene la reproducción

### Requirement: Salida en la raíz con click derecho

En la raíz de búsqueda, cuando no hay una pantalla anterior, el click derecho SHALL detener la reproducción activa y cerrar la app.

#### Scenario: Click derecho en la raíz sin reproducción

- **WHEN** el usuario hace click derecho en la raíz de búsqueda sin reproducción activa
- **THEN** la app se cierra

#### Scenario: Click derecho en la raíz con reproducción

- **WHEN** el usuario hace click derecho en la raíz de búsqueda mientras se reproduce contenido
- **THEN** la reproducción se detiene y la app se cierra

### Requirement: Un solo BACK por click derecho

Un mismo click derecho SHALL producir una sola acción de retroceso, aunque el sistema lo entregue mediante más de un tipo de evento.

#### Scenario: Eventos duplicados del mouse

- **WHEN** el sistema entrega un click derecho mediante más de un tipo de evento (botón, evento táctil o `KEYCODE_BACK` sintetizado con source mouse)
- **THEN** la app ejecuta BACK una sola vez

### Requirement: Botón de salida solo en la raíz

El botón de salida SHALL mostrarse solo en la raíz de búsqueda; Listas y Detalle SHALL conservar su flecha de retroceso existente.

#### Scenario: Navegar a Listas

- **WHEN** el usuario abre Listas
- **THEN** ve la flecha de retroceso y no el botón de salida

#### Scenario: Navegar a Detalle

- **WHEN** el usuario abre el detalle de un video
- **THEN** ve la flecha de retroceso y no el botón de salida

### Requirement: BACK físico sin cambios

El BACK del control remoto o del teclado SHALL conservar su comportamiento actual y SHALL NOT verse afectado por la captura del click derecho.

#### Scenario: Back del control remoto

- **WHEN** el usuario presiona BACK en el control remoto
- **THEN** la app aplica el mismo retroceso contextual que antes de este cambio
