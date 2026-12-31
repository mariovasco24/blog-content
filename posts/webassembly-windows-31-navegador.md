# Windows 3.1 en el Navegador: Qué Es WebAssembly y Cuándo Usarlo

El 29 de diciembre de 2026, el desarrollador John Leitch publicó [Windows 3.1 funcionando dentro del navegador](https://hnshowcase.com/post/51104864/windows-3-1-ported-to-webassembly-no-emulator-or-vm). Según cuenta, no es un emulador: es una adaptación del sistema a WebAssembly.

Es un proyecto personal, sin relación con Microsoft, y una curiosidad más que una herramienta. Pero sirve para entender una tecnología que ya usan productos muy conocidos.

## Qué es WebAssembly

WebAssembly, o Wasm, es un formato que los navegadores ejecutan junto a JavaScript. No sueles escribirlo a mano: escribes en C, C++ o Rust, y un compilador genera un archivo `.wasm`.

La página lo carga y llama a sus funciones desde JavaScript. No reemplaza a JavaScript, lo acompaña.

## Ventajas

- **Aprovecha código existente.** Un programa escrito hace años en C++ puede llegar a la web sin rehacerlo entero.
- **Rinde bien en cálculos pesados**, como imágenes, video, audio o simulaciones.
- **Corre aislado.** El módulo solo accede a lo que la página le entrega.
- **Funciona en los navegadores actuales** sin instalar nada.

## Un ejemplo sencillo

Esta función en C suma dos números:

<pre class="code-block"><code>int suma(int a, int b) {&#10;    return a + b;&#10;}</code></pre>

La compilas con Clang:

<pre class="code-block"><code>clang --target=wasm32 -O2 -nostdlib \&#10;    -Wl,--no-entry -Wl,--export=suma -o suma.wasm suma.c</code></pre>

Y la usas desde JavaScript, con los archivos en un servidor web:

<pre class="code-block"><code>const { instance } = await WebAssembly.instantiateStreaming(fetch('suma.wasm'));&#10;console.log(instance.exports.suma(2, 3)); // 5</code></pre>

Para una suma no vale la pena, claro. La idea es la misma cuando la función procesa una foto de 20 megapíxeles.

## Quién ya lo usa

- **Figma:** contó que su tiempo de carga [mejoró más de tres veces](https://www.figma.com/blog/webassembly-cut-figmas-load-time-by-3x/) al pasar su código C++ a WebAssembly.
- **Adobe:** llevó [Photoshop a la web](https://web.dev/articles/ps-on-the-web) compilando el código C++ que ya tenía, en lugar de reescribirlo.
- **Google Sheets:** su motor de cálculo es ahora cerca del [doble de rápido que en JavaScript](https://web.dev/case-studies/google-sheets-wasmgc).

El caso de Google deja una lección. Su primera versión en WebAssembly era **dos veces más lenta** que la de JavaScript. La mejora llegó después de optimizar, no por cambiar de tecnología.

## Cuándo no usarlo

- **Para formularios, menús y páginas normales.** JavaScript es más simple y suficiente.
- **Si el problema está en la red o en las imágenes.** Wasm no acelera una API lenta.
- **Si tu código cambia mucho la página.** Tocar el contenido visible todavía pasa por JavaScript.
- **Si nadie del equipo conoce el lenguaje de origen.** Alguien tendrá que mantenerlo.

## Cómo empezar

- **Mide primero** qué función concreta es lenta.
- **Busca si ya existe una librería** compilada a WebAssembly para eso.
- **Haz una prueba pequeña** y compárala con tu versión en JavaScript.
- **Incluye el peso del archivo** en la comparación, porque el usuario tiene que descargarlo.

## Conclusión

Ver Windows 3.1 en una pestaña es divertido, pero lo útil es lo que demuestra: el navegador puede ejecutar programas que no nacieron para la web. Úsalo cuando tengas un cálculo pesado o código valioso que reutilizar. Para lo demás, JavaScript sigue siendo la mejor opción.
