# Design

## Context

La app arranca en una raíz de búsqueda sin flecha de retroceso visible; Listas y Detalle usan la flecha de la ActionBar. El reproductor tiene un botón X que oculta el player, pero no equivale a BACK. El click derecho del mouse no está mapeado. Android entrega el click derecho como `ACTION_BUTTON_PRESS` con `BUTTON_SECONDARY` en `onGenericMotionEvent`; algunos equipos lo entregan como `ACTION_DOWN` con `BUTTON_SECONDARY`. En la TV Box de prueba, el firmware traduce el botón derecho a `BUTTON_BACK` y además sintetiza un `KeyEvent` BACK con source mouse; el BACK del control remoto sigue llegando con source de teclado. Ver `proposal.md` para la motivación y `specs/exit-navigation/spec.md` para el contrato.

## Goals / Non-Goals

**Goals:**

- Dar una salida visible desde la raíz de búsqueda.
- Detener la reproducción y liberar el reproductor al salir.
- Hacer que el click derecho se comporte como BACK en toda la app.
- Mantener el BACK físico/remoto existente.
- Evitar dobles acciones por eventos duplicados del mouse.

**Non-Goals:**

- Cambiar la navegación de Listas o Detalle.
- Agregar botones de retroceso en todas las pantallas.
- Cambiar el reproductor, la cola o las listas.
- Soportar botones laterales del mouse distintos del secundario.

## Decisions

### D1: Botón de salida en la raíz de búsqueda

Se agrega un `ImageButton` con `ic_arrow_back` al inicio de `toolbar_search_layout.xml`, con descripción accesible "Salir de la app". El campo de búsqueda se desplaza a la derecha para no quedar debajo. El botón solo existe dentro del contenedor de búsqueda, que ya se oculta en Listas y Detalle.

Se descarta usar la flecha de la ActionBar porque el contenedor de búsqueda personalizado ocupa el toolbar y podría solaparse; además, el botón necesita una acción explícita de salida, no de navegación.

### D2: Salir detiene la reproducción y cierra la tarea

La acción del botón llama a una función `exitApp()` que:

1. detiene el servicio del reproductor mediante `PlayerHolder.getInstance().stopService()`;
2. cierra la actividad con `finishAndRemoveTask()`.

Se descarta `finish()` solo porque puede dejar audio en segundo plano sin interfaz. Se descarta mover la tarea al fondo porque el requisito es salir y cerrar.

### D3: Click derecho capturado en `MainActivity`

La captura se hace en `dispatchGenericMotionEvent` para `ACTION_BUTTON_PRESS` con `BUTTON_SECONDARY` o `BUTTON_BACK`, en `dispatchTouchEvent` como respaldo para `ACTION_DOWN` con cualquiera de esos botones cuando el evento proviene de un mouse, y en `dispatchKeyEvent` para el `KEYCODE_BACK` que algunos firmwares sintetizan con source mouse. El BACK del control remoto (source de teclado) no se intercepta. Se consumen también los `ACTION_BUTTON_RELEASE` correspondientes para evitar menús contextuales.

Se elige la actividad y no el reproductor porque el comportamiento debe funcionar en búsqueda, listas, detalle y player. El listener de la rueda del mouse del reproductor no se toca.

### D4: Un solo BACK por click

Se agrega una marca de tiempo para ignorar un segundo click derecho dentro de una ventana corta (por ejemplo, 500 ms). Esto cubre equipos que entregan el mismo click como `ACTION_DOWN` y como `ACTION_BUTTON_PRESS`, y también el `KEYCODE_BACK` sintetizado que acompaña al botón del mouse.

### D5: Retroceso contextual compartido

El click derecho usa un helper que respeta el orden actual:

1. si el teclado en pantalla está visible, lo cierra y no navega;
2. si el fragmento actual maneja BACK (por ejemplo, sugerencias de búsqueda), lo delega;
3. si el player está expandido, usa el BACK existente del detalle (fullscreen, historial, colapsar);
4. si hay back stack, vuelve atrás;
5. si está en la raíz, detiene la reproducción y cierra la app.

El BACK físico/remoto sigue usando `onBackPressed()` sin pasar por la captura del mouse.

### D6: Detección del teclado

Para decidir si el teclado está visible se usan las insets de tipo IME (`WindowInsetsCompat.Type.ime()`). Si no están disponibles, se usa el foco actual y el teclado como respaldo. El objetivo es que el primer click derecho cierre el teclado y no cierre la app.

## Risks / Trade-offs

- **Doble BACK en equipos que ya mapean el click derecho a BACK** → la TV Box sintetiza un `KEYCODE_BACK` con source mouse; se intercepta y comparte la guarda temporal con el evento de botón. El BACK del remoto (source de teclado) queda intacto.
- **Doble BACK por eventos `ACTION_DOWN` + `ACTION_BUTTON_PRESS`** → debounce de 500 ms y consumo de press/release.
- **Detección de teclado poco fiable en TV** → probar con teclado abierto y cerrado; usar insets y foco como respaldo.
- **El botón solo está en búsqueda** → el usuario vuelve a la raíz con la flecha existente o con click derecho; no se duplica navegación.
- **Salir detiene audio que el usuario quería dejar en segundo plano** → es el comportamiento explícito elegido para "Salir".
- **Click derecho sobre el campo de búsqueda pierde el menú contextual** → aceptado por el requisito de que el click derecho sea BACK.

## Migration Plan

- Implementar y probar con mouse físico en la TV Box y en la Google TV.
- Compilar debug y release; instalar en ambos equipos.
- Verificar: botón sin reproducción, botón con reproducción, click derecho con teclado, sugerencias, Listas, Detalle, fullscreen y raíz.
- Rollback: revertir el commit o reinstalar el APK anterior. No hay migración de datos ni cambios de base de datos.

## Open Questions

Ninguna: el comportamiento y el alcance quedaron definidos.
