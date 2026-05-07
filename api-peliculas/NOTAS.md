# NOTAS.md — Reflexión y Análisis

## Pregunta 1: ¿Por qué usamos `timingSafeEqual` en lugar de `===` para comparar las firmas?

Usar `===` para comparar strings en JavaScript (y en la mayoría de lenguajes) tiene un problema de seguridad conocido como **ataque de timing** (_timing attack_).

Cuando comparas dos cadenas con `===`, el operador devuelve `false` en cuanto encuentra el primer carácter distinto. Esto significa que la comparación tarda **más tiempo** cuanto más caracteres coinciden al principio. Un atacante podría medir con precisión el tiempo que tarda la respuesta del servidor para, carácter a carácter, ir adivinando la firma correcta.

`crypto.timingSafeEqual()` soluciona esto porque **siempre tarda exactamente el mismo tiempo** independientemente de cuántos caracteres coincidan. Compara los dos buffers en su totalidad antes de devolver el resultado, eliminando cualquier información que el atacante pudiera extraer midiendo tiempos de respuesta.

En resumen: con `===`, la firma puede ser adivinada por fuerza bruta inteligente. Con `timingSafeEqual`, no se filtra ninguna información temporal.

---

## Pregunta 2: ¿Qué ocurriría si n8n intenta enviar el mismo evento 3 veces? ¿Cómo lo resuelve la implementación?

Esto es un escenario muy habitual en sistemas distribuidos: n8n puede reintentar automáticamente el envío si el servidor tarda en responder o devuelve un error temporal (timeout, 5xx, etc.).

Sin protección, el mismo evento se procesaría 3 veces y se insertarían 3 películas duplicadas en la base de datos.

La implementación lo resuelve mediante **idempotencia** apoyada en la tabla `webhook_eventos` y el campo `event_id`:

1. Cada evento tiene un `event_id` único (generado en n8n a partir del título y el año).
2. Antes de procesar nada, el endpoint consulta si ese `event_id` ya existe en `webhook_eventos`.
3. Si ya existe, responde directamente con `{ ok: true, mensaje: "Evento ya procesado anteriormente" }` **sin tocar** la tabla `peliculas`.
4. La columna `event_id` tiene restricción `UNIQUE`, por lo que aunque dos peticiones llegasen simultáneamente, solo una podría insertar el registro; la segunda fallaría en la base de datos y no procesaría la película.

El resultado es que, sin importar cuántas veces llegue el mismo evento, la película se inserta **una sola vez**.

---

## Pregunta 3: ¿Qué ventaja tiene usar una transacción en el endpoint de `nueva_pelicula`?

Una transacción garantiza **atomicidad**: o todas las operaciones se completan con éxito, o ninguna tiene efecto. En este endpoint se realizan varias operaciones encadenadas:

1. Registrar el evento en `webhook_eventos`.
2. Buscar o crear el director en `directores`.
3. Buscar el género en `generos`.
4. Insertar la película en `peliculas`.
5. Marcar el evento como procesado (`procesado = true`).

Sin transacción, podría ocurrir el siguiente escenario problemático: el evento se registra en `webhook_eventos` (paso 1), pero la inserción de la película falla por cualquier motivo (un campo inválido, un error de red con la BD, etc.). En ese caso, el evento quedaría marcado como "existente" en la tabla de eventos, pero **sin película asociada**. La próxima vez que n8n reintente el envío, el sistema lo rechazaría como duplicado, dejando la película sin crearse nunca.

Con la transacción, si cualquiera de los pasos falla se ejecuta un `ROLLBACK` automático y **todo vuelve al estado anterior**: ni el evento queda registrado ni la película a medias. El sistema queda limpio y n8n puede reintentar con éxito en el siguiente ciclo.

En definitiva, la transacción protege la **consistencia** de los datos: el evento y la película se guardan juntos o no se guarda ninguno.
