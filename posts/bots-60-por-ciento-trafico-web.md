# El 60% del Tráfico HTML Viene de Bots: Qué Cambia para tu Sitio Web

De cada cinco páginas HTML que se piden en la red de Cloudflare, tres las pide un bot. Lo dice su [resumen de 2026](https://blog.cloudflare.com/radar-2026-year-in-review/), publicado el 16 de diciembre.

Antes de alarmarte, conviene leer bien el dato. Después, vale la pena revisar cómo está preparado tu sitio.

## Qué dice exactamente

- El **60%** se refiere solo a solicitudes de páginas HTML, no a todo el tráfico de internet.
- Son datos de la red de Cloudflare. Tu sitio puede tener una proporción muy distinta.
- En sitios con tráfico estable, las solicitudes humanas crecieron **27%** y las automáticas **94%**.

Es decir, las personas no se fueron. Los bots crecieron mucho más rápido.

## No todos los bots son iguales

Entre los bots que se identifican, Cloudflare distingue varios tipos:

- **Buscadores:** cerca del 19% de esas solicitudes en noviembre. Son los que hacen que te encuentren.
- **Entrenamiento de IA:** cerca del 18%. Recogen contenido para crear modelos.
- **Agentes de IA:** visitan una página porque una persona le preguntó algo a su asistente.

El último grupo es el más interesante. Detrás de esa visita hay alguien buscando una respuesta, aunque nunca vea tu diseño.

## Qué significa para ti

**Tus estadísticas pueden engañarte.** Si mides visitas con los registros del servidor, buena parte puede ser automática. No tomes decisiones sin separar ese tráfico.

**Pagas por servir a los bots.** Cada solicitud consume ancho de banda y, si la página se genera en el momento, también procesamiento.

**Tu contenido se lee sin tu interfaz.** Si el texto importante solo aparece después de ejecutar JavaScript, algunos bots podrían no verlo.

## Qué puedes hacer

1. **Mira tus registros.** Agrupa las solicitudes por agente de usuario y descubre quién te visita más.
2. **Usa caché** en las páginas que cambian poco. Es la forma más barata de absorber visitas automáticas.
3. **Decide tu política en `robots.txt`.** Puedes permitir buscadores y rechazar el entrenamiento de IA. Recuerda que [es una petición, no un control de acceso](https://www.rfc-editor.org/rfc/rfc9309.html): un bot puede ignorarla.
4. **Limita la frecuencia** en rutas costosas, como búsquedas o APIs.
5. **Entrega HTML con contenido real:** títulos claros, texto y descripciones, sin depender de JavaScript.

## Bloquear todo no es la respuesta

Cerrar la puerta a cualquier bot también te saca de los buscadores y de las respuestas de los asistentes. Para una tienda, un blog o un portafolio, eso puede costar más que el tráfico que ahorra.

Si vives de tu contenido, la decisión puede ser distinta. Lo importante es tomarla a propósito.

## Conclusión

Durante años diseñamos sitios pensando en una persona frente a una pantalla. Ahora muchas veces el primer lector es un programa.

No hace falta rehacer tu web. Empieza por algo simple: **averigua quién te visita y decide a quién quieres atender**.
