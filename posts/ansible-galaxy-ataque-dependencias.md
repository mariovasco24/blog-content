# Ansible Galaxy Fuera de Línea tras un Ataque: Qué Revisar en tus Dependencias

Ansible Galaxy, el sitio donde miles de equipos descargan componentes para automatizar servidores, está fuera de línea desde el 26 de diciembre de 2026. Su equipo [confirmó un incidente de seguridad](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041) y sigue investigando.

Aunque no uses Ansible, el caso deja una pregunta útil: **¿sabes qué descarga tu proyecto y desde dónde?**

## Qué está confirmado

El equipo de Ansible confirmó tres cosas: hubo un incidente, rotó credenciales y cerró todas las sesiones de Galaxy. Cuando se escribió este artículo no había fecha de regreso.

## Qué dice quien lo descubrió

La empresa de seguridad Lava publicó [los detalles técnicos](https://lava.security/blog/ansible-galaxy-zero-day-breach). Son sus hallazgos, y el equipo de Ansible todavía no los ha detallado por su cuenta:

- El ataque ocurrió el 7 de diciembre y se descubrió 19 días después.
- El atacante subió un paquete preparado. Al generar su documentación, Galaxy **ejecutó el código que traía**.
- Ese proceso tenía acceso a credenciales de producción, y los resultados quedaron en un registro público.
- Quedaron expuestos 31 tokens de Galaxy y 62 de usuarios de GitHub, entre otros secretos.

Lava identificó seis paquetes maliciosos del atacante. **No informó que se hayan alterado paquetes legítimos**, pero advierte que fue posible.

## Si usas Ansible

1. Haz una lista de las colecciones descargadas desde el 7 de diciembre, incluidas las de integración continua y copias internas.
2. Conserva registros y archivos de esas instalaciones. No los borres.
3. Compara los archivos con copias o sumas de verificación guardadas antes, no con las de Galaxy.
4. Si alguna vez entraste a Galaxy con GitHub, revoca ese permiso en tu cuenta.
5. Cambia los tokens que uses para publicar.

## Si no usas Ansible

El mismo riesgo existe en npm, PyPI o cualquier registro de paquetes. Estas medidas ayudan en todos:

- **Guarda el archivo de bloqueo** en el repositorio e instala con él. En npm, eso es `npm ci`.
- **Verifica el contenido, no solo la versión.** Fijar un número no prueba que el archivo sea el mismo.
- **Da a tus procesos automáticos solo los permisos que necesitan.** Si algo falla, el daño es menor.
- **Ten una copia de lo esencial**, para poder publicar aunque el registro no esté disponible.

## La lección de fondo

El error de fondo es conocido: ejecutar contenido de desconocidos en un lugar con acceso a secretos.

Revisa si tu proyecto hace algo parecido. Un ejemplo común es un proceso de integración continua que compila el código de cualquier pull request y también puede leer las claves de producción.

## Conclusión

No puedes evitar que ataquen un registro del que dependes. Sí puedes decidir cuánto te afecta.

Empieza por la pregunta más simple: si mañana te dicen que un paquete fue alterado, **¿cuánto tardarías en saber si lo instalaste?**
