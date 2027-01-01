# CSS Ya Sabe si un Video Está Sonando: :playing y :paused sin JavaScript

Resaltar la tarjeta del video que se está reproduciendo parecía fácil, pero pedía JavaScript: escuchar eventos, poner una clase y quitarla después. Ahora puedes hacerlo solo con CSS.

Los selectores de estado para audio y video [ya funcionan en los navegadores principales](https://web.dev/blog/web-platform-11-2026). Llegaron a Chrome y Edge con la versión 158, a Firefox con la 150 y estaban en Safari desde la 15.4.

## Qué selectores hay

- `:playing` cuando se está reproduciendo.
- `:paused` cuando está en pausa o todavía no empieza.
- `:buffering` cuando se detiene porque le faltan datos.
- `:stalled` cuando espera datos y no le llegan.
- `:seeking` cuando la persona salta a otro momento.
- `:muted` cuando está sin sonido.
- `:volume-locked` cuando el sistema no deja cambiar el volumen desde la página.

## Ventajas

- **Menos código.** Desaparecen los eventos que solo servían para poner y quitar clases.
- **Menos errores.** El estilo sigue al estado real del video, no a una clase que alguien olvidó actualizar.
- **Sirve para audio y video**, con las mismas reglas.

## Un ejemplo sencillo

Imagina una tarjeta con un video y un aviso de "Sin sonido":

<pre class="code-block"><code>&lt;div class="tarjeta"&gt;&#10;  &lt;video src="demo.mp4" controls muted&gt;&lt;/video&gt;&#10;  &lt;p class="aviso"&gt;Sin sonido&lt;/p&gt;&#10;&lt;/div&gt;</code></pre>

Con `:has()` la tarjeta reacciona a lo que pasa dentro:

<pre class="code-block"><code>.tarjeta { border: 3px solid gray; }&#10;.aviso { display: none; }&#10;&#10;.tarjeta:has(video:playing) { border-color: green; }&#10;.tarjeta:has(video:muted) .aviso { display: block; }</code></pre>

Al reproducir, el borde se pone verde. Al activar el sonido, el aviso desaparece. Si el video se pausa, el borde vuelve a gris.

## Un detalle que confunde

Un video que se detuvo para cargar **sigue contando como** `:playing`, porque la persona no lo pausó. Así lo explica la [documentación de MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:playing).

Si quieres mostrar un estilo distinto mientras carga, escribe la regla de `:buffering` después de la de `:playing`. Las dos se aplican a la vez y gana la última.

## Dónde te puede servir

- **Galerías y cursos:** destacar la lección que está sonando.
- **Portadas con video de fondo:** atenuar el texto mientras se reproduce.
- **Reproductores de audio:** animar un icono solo cuando hay música.

## Cuándo seguir con JavaScript

- **Para actuar, no solo para mostrar.** Pausar otros videos o guardar el progreso sigue siendo trabajo de JavaScript.
- **Si tu público usa navegadores antiguos.** El soporte completo es de noviembre de 2026.
- **Para reproductores incrustados**, como los de otras páginas dentro de un `iframe`. Tu CSS no puede ver lo que pasa ahí.

## Consejos

- **No juntes estos selectores con otros en la misma regla.** Si un navegador no conoce uno, ignora la regla entera.
- **Trátalo como una mejora.** La página debe entenderse aunque el borde nunca cambie.
- **No uses solo el color** para indicar el estado. Añade un texto o un icono.

## Conclusión

Es un cambio pequeño que quita código repetitivo. Busca en tu proyecto una clase como `is-playing`: si solo sirve para dar estilo, probablemente ya puedes reemplazarla por una línea de CSS.
