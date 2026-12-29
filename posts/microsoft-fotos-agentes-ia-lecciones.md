# Microsoft Rehízo la App Fotos con Agentes de IA: 5 Lecciones para tu Equipo

Microsoft reconstruyó la interfaz de Fotos, la aplicación que viene con Windows 11, con código escrito en su mayoría por agentes de IA. El 22 de diciembre de 2026 el equipo [contó cómo lo hizo](https://commandline.microsoft.com/photos-app-front-end-rebuilt-with-ai-agents/).

El dato que llama la atención es que el prototipo sumó **1.021 commits en cinco semanas**. Lo más útil está en lo que tuvieron que cambiar para que eso funcionara.

## Primero, el contexto

- La idea nació en un hackathon en marzo de 2026.
- El equipo pasó al código nuevo el 18 de marzo.
- La nueva galería quedó como opción por defecto en Windows 11 el 16 de noviembre.

El prototipo tomó cinco semanas. **Llegar a los usuarios tomó cerca de ocho meses.** Además, conservaron la plataforma de datos que ya tenían, así que no empezaron de cero.

## Lección 1: el límite es verificar, no escribir

Según el equipo, el código de los agentes avanza tan rápido como se pueda comprobar. Por eso los agentes abrían la aplicación con una biblioteca de fotos de prueba y tomaban capturas para revisar su propio trabajo.

## Lección 2: ir más rápido rompe la forma de trabajar

Más código trajo más cambios en conflicto y más fallas. La respuesta fue reorganizarse: cada persona quedó a cargo de un sistema completo de la aplicación, no de una pantalla.

## Lección 3: mejores controles, no instrucciones más largas

Cuando un agente se equivocaba, el equipo agregaba una herramienta o una revisión automática en lugar de escribir más indicaciones. También reunió unas 30 habilidades reutilizables y una base de conocimiento.

Uno de sus principios lo resume: lo que el agente no puede ver, no existe.

## Lección 4: revisores especializados

Antes de cada pull request, seis revisores automáticos trabajaban en paralelo. Cubrían accesibilidad, traducción, diseño, separación entre capas, mensajes y consultas SQL.

## Lección 5: desconfía de las mejoras pequeñas

Los agentes pueden presentar como mejora una simple variación en la medición. Su prueba de rendimiento, con unas 47.000 fotos, solo informa diferencias que superan ese ruido.

## Lo que el artículo no dice

Microsoft no publica cuántas personas participaron a tiempo completo ni cuánto costó. Tampoco da cifras de calidad que permitan comparar con el método anterior. Es el relato del propio equipo, así que tómalo como experiencia, no como prueba.

## Cómo aplicarlo en pequeño

1. Elige una parte de tu proyecto con pruebas confiables.
2. Dale al agente una forma de **ver el resultado**: ejecutar la aplicación, correr pruebas o tomar capturas.
3. Cuando repita un error, conviértelo en una regla automática.
4. Mantén los cambios pequeños para que una persona pueda revisarlos.

## Conclusión

La cifra de commits impresiona, pero no es la ventaja que vale la pena copiar. Lo valioso es el sistema de verificación que construyeron alrededor.

Si tu equipo quiere usar agentes, la primera pregunta no es qué modelo elegir. Es **cómo vas a saber que lo que entregan está bien**.
