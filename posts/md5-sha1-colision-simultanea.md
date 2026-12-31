# MD5 y SHA-1 Juntos Tampoco Son Seguros: Qué Usar en su Lugar

Durante años circuló una idea tranquilizadora: MD5 está roto y SHA-1 también, pero si usas los dos a la vez, nadie podrá engañar a ambos. Un trabajo difundido a finales de diciembre de 2026 muestra que esa confianza no se sostiene.

El investigador Kevin Dyer presenta las [primeras colisiones simultáneas de MD5 y SHA-1](https://kpdyer.com/publications/dualcoll.pdf): dos archivos distintos que producen el mismo resultado en las dos funciones.

## Qué es una colisión

Una función hash convierte cualquier archivo en una huella corta. Si cambias una sola letra, la huella cambia. Por eso se usa para comprobar que un archivo es el que esperabas.

Hay una colisión cuando **dos archivos diferentes comparten la misma huella**. En ese caso, la comprobación dice que son iguales aunque no lo sean.

## Qué se logró exactamente

Dyer tomó colisiones de SHA-1 que ya eran públicas, como los dos PDF del ataque SHAttered, y les añadió datos hasta que también coincidieron en MD5. Cada extensión tardó **menos de un minuto con 16 núcleos** de procesador.

La conclusión del trabajo es directa: cuando la otra función ya está rota, MD5 casi no añade resistencia. El [código es abierto](https://github.com/kpdyer/dualcoll) e incluye un verificador.

## Qué no significa

- **No recupera contraseñas.** Encontrar dos archivos que coinciden es distinto de adivinar el contenido a partir de una huella.
- **No permite imitar cualquier archivo tuyo.** El atacante necesita preparar los dos archivos.
- **No es gratis para casos nuevos.** Una colisión nueva desde cero todavía exige conseguir primero una de SHA-1, que es la parte costosa.

## Dónde sí importa

El riesgo aparece cuando alguien puede entregarte un archivo preparado. Por ejemplo, envía una versión inofensiva para que la revises y apruebes, y después la cambia por otra con la misma huella.

Eso puede afectar a sistemas que firman documentos, guardan archivos según su hash o aceptan descargas comparando solo MD5 y SHA-1.

## Un ejemplo sencillo

La solución no es sumar más funciones viejas, sino usar una actual. En Node.js, calcular SHA-256 toma pocas líneas:

<pre class="code-block"><code>import { createHash } from 'node:crypto';&#10;import { readFile } from 'node:fs/promises';&#10;&#10;const archivo = await readFile('instalador.zip');&#10;const huella = createHash('sha256').update(archivo).digest('hex');&#10;console.log(huella);</code></pre>

Desde la terminal de Linux puedes hacer lo mismo con `sha256sum instalador.zip`.

## Qué revisar en tus proyectos

- **Busca `md5` y `sha1` en tu código** y anota para qué se usa cada uno.
- **Cambia primero lo que decide si algo es confiable:** firmas, descargas y archivos subidos por usuarios.
- **Para contraseñas no uses SHA-256 solo.** Usa una función diseñada para eso, como Argon2 o bcrypt.
- **Deja para después los usos sin riesgo**, como una clave de caché con datos que solo tú controlas.

El NIST, el organismo de estándares de Estados Unidos, ya pidió [abandonar SHA-1 antes del 31 de diciembre de 2030](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm).

## Conclusión

Dos candados rotos no hacen uno bueno. Si algún sistema tuyo compara MD5 y SHA-1 para decidir en qué confiar, cámbialo por SHA-256. Suele ser un ajuste pequeño, y es mejor hacerlo con calma.
