# Fin de Soporte en 2027: Qué Debes Actualizar y Cuándo

Un programa sin soporte sigue funcionando, y ese es el problema. Nada se rompe, nadie se queja, pero las nuevas fallas de seguridad ya no reciben corrección.

Estas son las fechas de 2027 que más pueden afectar a un equipo de desarrollo, casi todas tomadas de las páginas oficiales de cada proyecto.

## Lo que ya venció

- **PHP 8.2:** su soporte de seguridad [terminó el 31 de diciembre de 2026](https://www.esecurityplanet.com/vulnerabilities/news-php-82-end-of-support/).
- **PostgreSQL 14:** recibió su última versión el 12 de noviembre de 2026.
- **Node.js 20:** terminó el 30 de abril de 2026.

Si usas alguno de estos, empieza por aquí antes de mirar el resto del año.

## Primer semestre de 2027

- **12 de enero, Windows Server 2016:** termina el [soporte extendido](https://www.microsoft.com/en-us/windows-server/blog/2026/02/25/planning-ahead-for-windows-server-2016-end-of-support/). Microsoft ofrece actualizaciones de seguridad extendidas para quien necesite más tiempo.
- **31 de marzo, Ruby 3.3:** es la fecha prevista por el proyecto.
- **30 de abril, Node.js 22:** así aparece en el [calendario oficial](https://github.com/nodejs/Release). Node.js 24 llega hasta abril de 2028 y Node.js 26 hasta abril de 2029.

## Segundo semestre de 2027

- **Octubre, Python 3.11:** el proyecto [publica el mes](https://devguide.python.org/versions/) y puede ajustar la fecha.
- **11 de noviembre, PostgreSQL 15:** es la fecha de su [última versión](https://www.postgresql.org/support/versioning/).
- **31 de diciembre, PHP 8.3:** termina su [soporte de seguridad](https://www.php.net/supported-versions.php).

## Si usas AWS Lambda, mira otra fecha

La nube tiene su propio calendario. En [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html), el entorno de Node.js 22 queda obsoleto el 30 de mayo de 2027. Los de Python 3.11 y Java 8, 11 y 17 sobre Amazon Linux 2 siguen el 30 de junio.

El 31 de agosto llega el límite más incómodo: **ya no podrás actualizar funciones** que usen esos entornos. Si ese día necesitas corregir un error, primero tendrás que migrar.

## Un ejemplo sencillo de plan

Imagina una API con Node.js 22 y PostgreSQL 15. El orden sería este:

- **Enero:** anota las versiones que corren en producción, no las de tu computador.
- **Febrero:** pasa las pruebas automáticas a Node.js 24 y corrige lo que falle.
- **Marzo:** actualiza producción, con un mes de margen.
- **Segundo semestre:** ensaya el cambio de PostgreSQL con una copia de los datos y mide cuánto tarda.

Para ver qué tienes instalado bastan estos comandos:

<pre class="code-block"><code>node --version&#10;php --version&#10;python3 --version&#10;psql --version</code></pre>

El último muestra la versión del cliente. Para conocer la del servidor, ejecuta `SHOW server_version;` dentro de la base de datos.

## Consejos para que no te tome por sorpresa

- **Pon las fechas en el calendario del equipo**, con un aviso tres meses antes.
- **Revisa también las imágenes de Docker** y las máquinas de integración continua.
- **No saltes a la versión que está por vencer.** Si vas a migrar, elige una con varios años por delante.
- **Actualiza una cosa a la vez.** Si algo falla, sabrás qué lo causó.

## Conclusión

Las fechas de fin de soporte se conocen con años de anticipación. Dedicar una hora de enero a compararlas con lo que tienes en producción cuesta mucho menos que migrar con prisa después de una falla.
