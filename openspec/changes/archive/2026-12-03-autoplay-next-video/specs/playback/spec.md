# Spec Delta

## Purpose

Permite que la reproducción continúe automáticamente con el siguiente resultado de búsqueda y, al terminar la cola, con videos relacionados, sin mostrar la UI de relacionados.

## ADDED Requirements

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
