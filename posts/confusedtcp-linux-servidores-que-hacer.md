# ConfusedTCP: La Falla de Linux que Puede Tumbar tu Servidor

Si administras un servidor Linux, aunque sea uno pequeño en la nube, conviene revisar su kernel estos días. El 29 de diciembre de 2026 se publicó [ConfusedTCP](https://www.openwall.com/lists/oss-security/2026/12/29/9), una falla que permite a un atacante remoto dañar la memoria del sistema sin tener usuario ni contraseña.

Está registrada como CVE-2026-157840. Lo demostrado en condiciones parecidas a las reales es **hacer caer el servidor**.

## A quién afecta

- **Servidores con IPv4 e IPv6 activos** y un puerto TCP abierto, como una página web.
- **Kernels desde la versión 3.6**, de 2012, hasta que reciban la corrección.
- **Configuraciones normales.** Una de las rutas de ataque funciona con los valores de fábrica a partir del kernel 5.12.

## Qué pasa por dentro

Cuando un paquete es demasiado grande para la red, un equipo intermedio responde con un mensaje de error. El kernel usa ese aviso para ajustar el tamaño.

ConfusedTCP aprovecha un aviso falso. El kernel lo recibe por IPv4, pero lo aplica a una conexión IPv6, y termina leyendo memoria que no corresponde.

## Qué tan grave es en la práctica

El ataque no es instantáneo. En la prueba publicada, contra Ubuntu 24.04 con nginx, el servidor cayó después de 48 minutos, y esa ruta requiere unos 40 GB de tráfico.

También se logró ejecutar código, pero **solo en un laboratorio**, con una protección del kernel desactivada y datos entregados de antemano. Al cierre de este artículo no había ataques reales confirmados, y el investigador no había publicado su prueba.

## Qué versiones la corrigen

- **Kernel oficial:** 7.4, 7.3.11 y 6.18.71. El 30 de diciembre [se sumaron](https://corgea.com/research/confusedtcp-linux-kernel-icmp-ipv6-type-confusion-cve-2026-157840-december-2026) 6.12.124, 6.6.167 y 6.1.197.
- **Debian 12 y 13:** ya hay paquetes de seguridad, según su [página de seguimiento](https://security-tracker.debian.org/tracker/CVE-2026-157840).
- **Ubuntu:** el 31 de diciembre seguía como vulnerable, con prioridad alta y [correcciones en preparación](https://ubuntu.com/security/CVE-2026-157840) para las versiones más nuevas.
- **Red Hat:** la califica como [importante](https://access.redhat.com/security/cve/cve-2026-157840).

Este estado cambia rápido, así que consulta la página de tu distribución antes de decidir.

## Qué hacer paso a paso

Primero mira qué kernel está en uso:

<pre class="code-block"><code>uname -r</code></pre>

Ese número no siempre coincide con el del kernel oficial, porque cada distribución aplica sus propios parches. Compáralo con el aviso de la tuya. Después actualiza y **reinicia**, porque instalar el paquete sin reiniciar deja funcionando el kernel anterior.

Si todavía no hay corrección para tu sistema, el investigador propone bloquear los avisos falsos:

<pre class="code-block"><code>sudo iptables -I INPUT ! -i lo -p icmp \&#10;  --icmp-type destination-unreachable \&#10;  -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP</code></pre>

Ten en cuenta que esta regla se pierde al reiniciar y que no cubre los contenedores con dirección IPv4 propia. Pruébala antes en un servidor que no sea crítico.

## Consejos

- **Empieza por lo que está expuesto a internet.** Lo interno puede esperar un poco.
- **Si usas hosting administrado**, pregunta al proveedor si ya actualizó.
- **Activa las actualizaciones de seguridad automáticas** y programa una ventana para reinicios.

## Conclusión

ConfusedTCP no es motivo de pánico, pero sí de revisar hoy. Mira tu kernel, aplica la corrección cuando tu distribución la publique y reinicia. Son pocos minutos frente a un servidor caído sin explicación.
