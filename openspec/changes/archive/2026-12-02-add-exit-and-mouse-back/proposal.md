# Proposal

## Why

En la pantalla de búsqueda no hay una acción visible para salir de la app, y el click derecho del mouse no está asociado a BACK. En una TV Box o Google TV con mouse, el usuario queda sin una forma evidente de cerrar la app o retroceder, aunque el control remoto sí puede hacerlo.

## What Changes

- Agregar un botón con flecha de salida en la raíz de búsqueda, con descripción accesible "Salir de la app".
- Al activar el botón, detener la reproducción si hay audio o video activo y cerrar la app.
- Asociar el click derecho del mouse al mismo comportamiento que BACK en toda la app:
  - cerrar teclado si está abierto;
  - cerrar el panel de sugerencias si está visible;
  - salir de pantalla completa si corresponde;
  - volver a la pantalla anterior;
  - en la raíz de búsqueda, detener la reproducción y cerrar la app.
- Mantener las flechas de BACK existentes en Listas y Detalle.
- Manejar las variantes de evento del click derecho (botón secundario, botón BACK de mouse y BACK sintetizado por el sistema) y evitar que un mismo click ejecute BACK dos veces.

## Capabilities

### New Capabilities

- `exit-navigation`: salida explícita de la app y navegación BACK mediante el click derecho del mouse.

### Modified Capabilities

- Ninguna: no hay specs principales archivadas todavía.

## Impact

- `app`: `MainActivity`, `SearchFragment`, `toolbar_search_layout.xml`, recursos de strings e iconos, y la integración con `PlayerHolder`/`PlayerService` para detener la reproducción.
- Navegación: BACK por hardware/control remoto se mantiene; el click derecho agrega un alias contextual.
- Plataformas: Android TV, Google TV y TV Box con mouse; también funciona con touch y control remoto.
- Sin cambios de base de datos, dependencias ni modelo de datos.
