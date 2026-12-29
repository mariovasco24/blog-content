# Fallo Crítico en Node.js 26: Un JSON Malicioso Puede Tomar tu Servidor

Si usas Node.js 26, revisa tu versión hoy. El 17 de diciembre de 2026 salió Node.js 26.15.1 para corregir una [falla crítica en `JSON.parse`](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability), la función que casi toda API usa para leer lo que recibe.

Un atacante puede enviar un JSON mal formado a propósito y tumbar el proceso. En ciertas condiciones, también puede **ejecutar código en tu servidor**.

## A quién afecta

- **Afectadas:** todas las versiones 26 hasta la 26.15.0, y las alfas de la 27 hasta la 27.0.0-alpha.0.3.0.
- **No afectadas:** Node.js 24 y 22.
- **Corregida en:** 26.15.1 y 27.0.0-alpha.0.4.0.

La falla está registrada como CVE-2026-143945.

## Qué pasa por dentro

El problema está en V8, el motor de JavaScript que usa Node.js. Al rechazar ciertos documentos muy anidados y mal formados, lanza el `SyntaxError` de siempre, pero deja la memoria del proceso dañada.

Por eso engaña: tu aplicación parece haber manejado el error y sigue funcionando, aunque ya no está en un estado seguro.

## Por qué un try/catch no te protege

Lo normal es envolver `JSON.parse` en un `try/catch`. Aquí **no sirve**, porque el daño ocurre antes de que captures el error. Tampoco protegen los lectores de JSON que traen los frameworks.

El equipo de Node.js aclara que no hay solución temporal. La única corrección es actualizar.

## Qué tan grave es en la práctica

El equipo reprodujo un ataque funcional contra una aplicación HTTP mínima con la versión 26.15.0. Ese ataque tenía condiciones:

- La aplicación devolvía en su respuesta el JSON que recibía.
- Estaba preparado para un ejecutable exacto de Node.js.
- No había un proxy inverso delante. Con nginx, ese ataque no funcionó.

No te confíes por eso. Con nginx la aplicación todavía se puede tumbar, y podrían existir otras formas de atacarla.

## Qué hacer ahora

1. Ejecuta `node --version` en cada servidor, no solo en tu computador.
2. Si ves una versión 26 menor que la 26.15.1, actualiza.
3. **Reinicia todos los procesos.** Uno que lleva semanas encendido sigue usando la versión anterior.
4. Reconstruye tus contenedores con una imagen base actualizada.
5. Revisa también las tareas programadas, los servidores de integración continua y las funciones en la nube.

Si usas Node.js 22 o 24, esta falla no te afecta. Aun así, confirma que tienes las [correcciones del 9 de diciembre](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases): 22.24.0 o 24.24.0. Incluyen cuatro fallas de gravedad alta.

## Conclusión

Validar los datos y capturar errores sigue siendo buena práctica, pero no alcanza cuando la falla está debajo de tu código.

La defensa que sí funciona es menos vistosa: **saber qué versión corre en cada lugar y poder actualizarla rápido**. Si hoy no puedes responder eso en cinco minutos, ahí tienes la próxima mejora para tu proyecto.
