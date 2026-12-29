# Rust Explicado Sencillo: Ventajas, un Ejemplo y Quién Ya lo Usa

Rust es un lenguaje para crear programas rápidos sin una clase de errores que lleva décadas causando fallas de seguridad: los de memoria. Sigue muy activo. El 24 de diciembre de 2026 salió la [versión 1.101](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/).

Su idea central es simple: **es mejor que el compilador te detenga hoy a que el programa falle mañana en producción**.

## Las ventajas

- **Seguridad de memoria.** El compilador rechaza código que use datos que ya no existen o que dos partes del programa modifiquen a la vez sin control.
- **Velocidad.** Se compila a código nativo y no tiene recolector de basura, así que no hay pausas para limpiar memoria.
- **Errores visibles.** Si algo puede fallar o venir vacío, el tipo lo dice y tienes que decidir qué hacer.
- **Herramientas incluidas.** Cargo crea el proyecto, instala dependencias, compila y ejecuta las pruebas.

## Un ejemplo sencillo

En Rust cada dato tiene un solo dueño. Mira este programa:

<pre class="code-block"><code>fn main() {&#10;    let saludo = String::from("Hola");&#10;    let copia = saludo;&#10;    println!("{saludo} y {copia}");&#10;}</code></pre>

Parece correcto, pero no compila. Al escribir `let copia = saludo`, el texto cambió de dueño y `saludo` ya no se puede usar. El compilador muestra la línea exacta y sugiere cómo arreglarlo.

Si solo quieres leer el dato, lo prestas con el símbolo `&amp;`:

<pre class="code-block"><code>fn main() {&#10;    let saludo = String::from("Hola");&#10;    let copia = &amp;saludo;&#10;    println!("{saludo} y {copia}");&#10;}</code></pre>

Ahora sí imprime "Hola y Hola". Con esa regla, dueño o préstamo, Rust evita muchos errores antes de ejecutar el programa.

## Empresas que ya lo usan

- **Google, en Android.** En 2025 los errores de memoria [bajaron por primera vez del 20%](https://blog.google/security/rust-in-android-move-fast-fix-things/) de sus vulnerabilidades. Además, los cambios medianos y grandes en Rust se revierten unas 4 veces menos que los de C++.
- **Cloudflare.** En 2022 contó que Pingora, su proxy hecho en Rust, atendía más de un billón de solicitudes al día (un millón de millones) con [cerca de 70% menos CPU](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/) que el servicio anterior.
- **Amazon.** AWS Lambda funciona sobre [Firecracker](https://firecracker-microvm.github.io/), escrito en Rust, que arranca una máquina virtual pequeña en menos de 125 milisegundos.
- **Discord.** En 2020 [pasó de Go a Rust](https://discord.com/blog/why-discord-is-switching-from-go-to-rust) el servicio que registra qué mensajes has leído, y eliminó los picos de lentitud que aparecían cada dos minutos.

Son datos de las propias empresas y de casos muy exigentes. No significa que tu proyecto vaya a mejorar igual.

## Cuándo no conviene

- **Aprender toma tiempo.** Al comienzo vas a discutir bastante con el compilador.
- **Compilar puede ser lento** en proyectos grandes.
- **Para un sitio web o una API pequeña**, lo que tu equipo ya domina suele ser la mejor opción.

## Por dónde empezar

1. Instala Rust desde [rust-lang.org](https://www.rust-lang.org/).
2. Crea un proyecto con `cargo new hola` y ejecútalo con `cargo run`.
3. Escribe el ejemplo de arriba, provoca el error y lee el mensaje completo.
4. Haz una herramienta pequeña de consola antes de pensar en migrar algo.

## Conclusión

Rust no elimina todos los errores ni reemplaza a todos los lenguajes. Lo que hace es **mover los problemas al momento más barato para resolverlos**: antes de que el programa se ejecute.

Si trabajas en algo donde la velocidad y la seguridad pesan de verdad, vale la pena aprenderlo.
