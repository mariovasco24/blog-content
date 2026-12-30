# CSS Ya Tiene random(): Valores al Azar sin JavaScript

Hasta hace poco, si querías confeti, estrellas o tarjetas con una inclinación distinta, tenías que calcular los números con JavaScript. Ahora CSS lo hace solo con la función `random()`.

Desde el 14 de diciembre de 2026 está [disponible en Chrome, Edge, Firefox y Safari](https://web-platform-dx.github.io/web-features-explorer/features/random-function). Es muy reciente, así que conviene usarla con un plan B.

## Cómo funciona

Le das un mínimo y un máximo, y el navegador elige un valor entre los dos:

- `random(10px, 100px)` devuelve una medida entre 10 y 100 píxeles.
- `random(0deg, 360deg)` devuelve un ángulo.
- `random(0px, 100px, 20px)` avanza de 20 en 20: puede dar 0, 20, 40, 60, 80 o 100.

Los valores deben ser del mismo tipo. No puedes mezclar grados con píxeles.

## Un ejemplo sencillo: confeti

Con esta regla, cada elemento con la clase `confeti` aparece en otro lugar, con otro giro y otro color:

<pre class="code-block"><code>.confeti {&#10;  position: absolute;&#10;  width: 12px;&#10;  height: 12px;&#10;  left: random(0%, 100%);&#10;  rotate: random(0deg, 360deg);&#10;  background: hsl(random(0, 360) 80% 60%);&#10;}</code></pre>

Antes necesitabas un ciclo en JavaScript que recorriera los elementos y les pusiera estilos uno por uno.

## El detalle que más confunde

Cada `random()` da un resultado independiente. Si lo usas para el ancho y para el alto, no obtienes un cuadrado, sino un rectángulo cualquiera.

Para compartir el valor, ponle un nombre y agrega `element-scoped`:

<pre class="code-block"><code>.estrella {&#10;  width: random(--lado element-scoped, 10px, 90px);&#10;  height: random(--lado element-scoped, 10px, 90px);&#10;}</code></pre>

Así cada estrella tiene un tamaño distinto, pero su ancho y su alto coinciden. La [documentación de MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) explica las demás opciones para compartir valores.

## Ventajas

- **Menos JavaScript** para efectos que son solo decorativos.
- **Funciona con elementos nuevos.** Si agregas más confeti a la página, recibe sus valores sin código adicional.
- **Todo el estilo queda en un solo lugar**, junto al resto de tu CSS.

## Cuándo no usarla

- **En textos y botones.** Un color al azar puede quedar ilegible sobre su fondo.
- **Para sorteos, códigos o seguridad.** Es una herramienta visual.
- **Si el diseño debe ser idéntico siempre**, como en pruebas que comparan capturas de pantalla.

## Cómo adoptarla sin romper nada

1. Escribe primero un valor fijo que se vea bien.
2. Pon la versión con `random()` dentro de `@supports (width: random(0px, 1px))`.
3. Limita los rangos para que cualquier resultado sea aceptable.
4. Si además hay movimiento, respeta `prefers-reduced-motion`.

## Conclusión

La función `random()` no va a cambiar cómo construyes una aplicación, pero elimina código que nunca debió estar en JavaScript.

Empieza por un detalle decorativo, con un valor fijo de respaldo. Si el navegador no la entiende, **nadie notará que faltaba algo**.
