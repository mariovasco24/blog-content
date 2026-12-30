# Mejores Instrucciones Hacen que la IA Acierte Más, pero No que Escriba Mejor Código

Cuando un agente de IA falla en una tarea, solemos pensar que faltó explicarle mejor. Un estudio nuevo dice que eso es cierto a medias.

El estudio [Senior SWE-bench](https://arxiv.org/abs/2612.35119), publicado el 21 de diciembre de 2026, evalúa a los agentes como a un desarrollador con experiencia: con encargos cortos, sin decirles qué archivo tocar, y revisando también la **calidad** del código.

## Qué encontró

- El mejor agente resolvió bien el **60,7%** de las tareas si solo se mira que funcione.
- Al exigir también buena calidad, el mejor resultado bajó a **34,6%**.
- El orden cambia según lo que midas: quien más acierta no siempre es quien mejor escribe.

Los encargos eran breves a propósito. En promedio tenían cerca de una cuarta parte de la longitud habitual en otra prueba conocida, SWE-Bench Pro.

## El experimento más útil

Los autores agregaron orientación sobre cómo diagnosticar el problema o diseñar la solución. Lo probaron con cinco modelos en 30 tareas:

- Los aciertos subieron **24,6 puntos** en promedio.
- La calidad del código subió apenas **2,3 puntos**.

También probaron darle más esfuerzo de razonamiento al modelo. Los aciertos subieron unos 11,6 puntos y la calidad casi no se movió.

En resumen, explicar mejor ayuda a que **funcione**. No garantiza que sea fácil de mantener.

## Un ejemplo sencillo

Un encargo vago sería: "Arregla el error del carrito".

Uno con orientación sería: "El total del carrito sale mal cuando hay un cupón. Reproduce el caso con una prueba, revisa el orden en que se aplican el descuento y el impuesto, y corrige la causa sin cambiar la función pública".

El segundo no dice qué línea cambiar. Dice cómo investigar y qué límites respetar.

## Cómo aplicarlo

1. **Describe el síntoma y cómo reproducirlo**, no solo el deseo final.
2. **Sugiere un camino para investigar** antes de pedir la solución.
3. **Pide una prueba que falle primero** y que pase después del arreglo.
4. **Define los límites:** qué no debe cambiar y qué patrón del proyecto seguir.
5. **Revisa la calidad aparte.** Busca código duplicado, nombres confusos y cambios que nadie pidió.

El quinto paso es el que más se olvida. Si las pruebas pasan, es tentador aprobar sin leer.

## Con qué cuidado leer estos datos

La calidad la evaluaron en parte otros modelos de IA, y "buen código" siempre tiene algo de opinión. El experimento de orientación es pequeño, y entre modelos hubo diferencias grandes: en algunos la calidad incluso bajó.

La prueba tampoco mide algo muy propio de la experiencia: hacer preguntas cuando el encargo no está claro.

## Conclusión

Escribir mejores instrucciones vale la pena, porque el agente acierta más. Pero no reemplaza la revisión.

Usa las instrucciones para que el código funcione y **tu criterio para decidir si merece quedarse**.
