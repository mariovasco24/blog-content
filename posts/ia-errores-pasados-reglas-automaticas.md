# Convierte tus Errores Pasados en Reglas Automáticas con Ayuda de la IA

Casi todos los equipos corrigen el mismo tipo de error más de una vez. Alguien lo arregla, pasan unos meses y otra persona lo repite en otro archivo.

Boris Cherny, creador de Claude Code, contó una forma de cortar ese ciclo. Le pidió a la IA que [revisara los errores ya corregidos](https://thenewstack.io/claude-generated-ci-checks/) de su proyecto y escribiera reglas automáticas que los hubieran evitado.

## Qué resultado obtuvo

La meta era evitar cerca del 90 % de los errores pasados. Según Cherny, tras una noche de trabajo la IA llegó **entre el 30 y el 40 %**, y le cuesta acercarse a la meta.

Conviene leer esa cifra con cuidado. Es una estimación informal: no dijo cuántos errores revisó ni cómo los midió. Tampoco se sabe cuánto ayudarían las reglas con errores nuevos.

## Por qué la idea es buena

- **La regla trabaja siempre.** Revisa cada cambio, aunque nadie recuerde el error original.
- **No gasta IA en cada revisión.** La IA escribe la regla una vez y después corre como cualquier otra prueba.
- **Da siempre la misma respuesta**, algo que no puedes esperar de una revisión hecha por IA.
- **Enseña al equipo.** El mensaje explica qué hacer justo cuando hace falta.

## Un ejemplo sencillo

En JavaScript, `new Date('2027-01-15')` se interpreta en hora UTC. En Colombia, al mostrarla, aparece el 14 de enero. Es un error clásico y fácil de repetir.

Esta regla de ESLint lo detecta:

<pre class="code-block"><code>// eslint.config.js&#10;export default [{&#10;  rules: {&#10;    'no-restricted-syntax': ['error', {&#10;      selector: "NewExpression[callee.name='Date']" +&#10;        "[arguments.0.value=/^[0-9]{4}-[0-9]{2}-[0-9]{2}$/]",&#10;      message: 'Esta fecha se lee en UTC. Agrega la hora.'&#10;    }]&#10;  }&#10;}];</code></pre>

Desde ese momento, escribir la fecha sin hora marca un error antes de llegar a producción. Con `new Date('2027-01-15T00:00:00')` la regla no protesta y la fecha se muestra bien.

## Quién ya trabaja así

La idea no nació con la IA. En 2020, el equipo detrás de Semgrep descubrió que sus registros mostraban tokens de acceso. Además de corregirlo, [escribió una regla](https://semgrep.dev/blog/2020/fixing-leaky-logs-how-to-find-a-bug-and-ensure-it-never-returns/) que avisa si alguien crea otra columna sensible sin protegerla.

Lo nuevo es que la IA puede leer el historial completo y proponer muchas reglas de una vez.

## Cómo probarlo en tu proyecto

- **Reúne entre 10 y 20 errores ya corregidos**, con el cambio que los arregló.
- **Pide una regla por error** y que prefiera lo simple: tipos, reglas de lint o una prueba corta.
- **Comprueba que la regla falla con el código viejo** y pasa con el corregido. Si no, no sirve.
- **Empieza con avisos, no con bloqueos**, para ver cuántas falsas alarmas genera.
- **Borra las reglas que molesten.** Un equipo que ignora los avisos está peor que antes.

Un texto de ejemplo para la IA: "Revisa estos errores corregidos. Para cada uno, dime si una regla automática lo habría evitado, escribe la más simple y muéstrame que falla con el código anterior".

## Conclusión

Aunque solo evites una parte de los errores repetidos, el esfuerzo se hace una vez y el beneficio queda. No hace falta una herramienta nueva: basta tu historial, un linter y el hábito de preguntarte, después de cada arreglo, qué regla lo habría evitado.
