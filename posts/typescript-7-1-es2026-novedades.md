# TypeScript 7.1 y ES2026: Lo que Puedes Usar Hoy y lo que Debes Revisar Antes

TypeScript 7.1 ya es la versión estable. La 7.1.2 se publicó en npm el 17 de diciembre de 2026 y trae dos cosas que se notan en el día a día: revisa los tipos más rápido y reconoce las funciones nuevas de JavaScript del estándar ES2026.

Actualizar es sencillo. Usar bien lo nuevo tiene un detalle que conviene conocer antes.

## Menos espera al revisar tipos

El equipo de TypeScript [comparó la versión 7.1 RC con la 7](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/) en proyectos reales:

- **Documentación de MUI:** de 19,1 a 8,77 segundos.
- **VS Code:** de 19,4 a 14,9 segundos.
- **Sentry:** de 17,5 a 12,8 segundos.
- **Bluesky:** de 3,97 a 3,3 segundos.

La mejora va del 17% al 54% según el proyecto. Son mediciones del propio equipo, así que mide el tuyo antes de prometer números.

## Lo nuevo de ES2026 que vale la pena

- **`Map.getOrInsert()`** devuelve el valor de una clave y, si no existe, guarda el que le indiques. Reemplaza el clásico "si no está, créalo y después léelo".
- **`Math.sumPrecise()`** suma una lista sin acumular errores de redondeo. Sumar 0.1 + 0.2 + 0.3 con el operador normal da 0.6000000000000001.
- **`Error.isError()`** confirma si algo es un error de verdad. Es útil en un `catch`, donde puede llegar cualquier cosa.
- **`toBase64()` y `fromBase64()`** en `Uint8Array` convierten datos binarios sin funciones auxiliares.
- **`Array.fromAsync()`** arma un arreglo a partir de datos que llegan de forma asíncrona.

## El detalle: los tipos no son la función

Para que TypeScript reconozca estas funciones debes configurar `lib` o `target` en `es2026`. Pero eso solo agrega **los tipos**. TypeScript no incluye la función si el navegador o el servidor no la tiene.

El código puede compilar sin errores y fallar al ejecutarse. Por ejemplo, en Node.js 22 no existen `getOrInsert` ni `sumPrecise`, aunque TypeScript 7.1 los acepte.

En navegadores, `getOrInsert` está [disponible en los principales desde febrero de 2026](https://web-platform-dx.github.io/web-features-explorer/features/getorinsert): Chrome y Edge 145, Firefox 144 y Safari 26.2. Quien use una versión anterior necesita un polyfill.

## Cómo actualizar sin sorpresas

1. Instala la versión nueva en una rama aparte: `npm install -D typescript@latest`.
2. Ejecuta `npx tsc --noEmit` y compara el tiempo con el de antes.
3. Revisa los errores nuevos. La 7.1 es más estricta con algunos tipos condicionales y cambia tipos del DOM.
4. Cambia `lib` a `es2026` solo si tus navegadores y tu versión de Node.js tienen las funciones que vas a usar.
5. Prueba en el entorno más antiguo que soportas, no solo en tu computador.

## Conclusión

La velocidad es una buena razón para actualizar pronto. Las funciones nuevas pueden esperar a que confirmes dónde corre tu código.

TypeScript te dice si el código **está bien escrito**. Que funcione en el equipo de tus usuarios todavía te toca comprobarlo a ti.
