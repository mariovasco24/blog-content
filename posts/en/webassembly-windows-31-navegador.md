# Windows 3.1 in the Browser: What WebAssembly Is and When to Use It

On December 29, 2026, developer John Leitch published [Windows 3.1 running inside the browser](https://hnshowcase.com/post/51104864/windows-3-1-ported-to-webassembly-no-emulator-or-vm). By his account it is not an emulator: it is a port of the system to WebAssembly.

It is a personal project, unrelated to Microsoft, and more a curiosity than a tool. But it helps to understand a technology that well-known products already use.

## What WebAssembly is

WebAssembly, or Wasm, is a format that browsers run alongside JavaScript. You don't usually write it by hand: you write in C, C++ or Rust, and a compiler generates a `.wasm` file.

The page loads it and calls its functions from JavaScript. It does not replace JavaScript, it works next to it.

## Advantages

- **It makes use of existing code.** A program written years ago in C++ can reach the web without being fully rebuilt.
- **It performs well in heavy calculations**, such as images, video, audio or simulations.
- **It runs isolated.** The module can only access what the page gives it.
- **It works in current browsers** without installing anything.

## A simple example

This C function adds two numbers:

<pre class="code-block"><code>int add(int a, int b) {&#10;    return a + b;&#10;}</code></pre>

You compile it with Clang:

<pre class="code-block"><code>clang --target=wasm32 -O2 -nostdlib \&#10;    -Wl,--no-entry -Wl,--export=add -o add.wasm add.c</code></pre>

And you use it from JavaScript, with the files on a web server:

<pre class="code-block"><code>const { instance } = await WebAssembly.instantiateStreaming(fetch('add.wasm'));&#10;console.log(instance.exports.add(2, 3)); // 5</code></pre>

It is not worth it for a sum, of course. The idea is the same when the function processes a 20 megapixel photo.

## Who already uses it

- **Figma:** it reported that its load time [improved more than three times](https://www.figma.com/blog/webassembly-cut-figmas-load-time-by-3x/) after moving its C++ code to WebAssembly.
- **Adobe:** it brought [Photoshop to the web](https://web.dev/articles/ps-on-the-web) by compiling the C++ code it already had instead of rewriting it.
- **Google Sheets:** its calculation engine is now about [twice as fast as in JavaScript](https://web.dev/case-studies/google-sheets-wasmgc).

Google's case holds a lesson. Its first WebAssembly version was **two times slower** than the JavaScript one. The improvement came from optimizing, not from switching technology.

## When not to use it

- **For forms, menus and normal pages.** JavaScript is simpler and good enough.
- **If the problem is the network or the images.** Wasm does not speed up a slow API.
- **If your code changes the page a lot.** Touching visible content still goes through JavaScript.
- **If nobody on the team knows the source language.** Someone will have to maintain it.

## How to start

- **Measure first** which specific function is slow.
- **Check whether a library already exists**, compiled to WebAssembly, for that job.
- **Build a small test** and compare it with your JavaScript version.
- **Include the file size** in the comparison, because the user has to download it.

## Conclusion

Seeing Windows 3.1 in a tab is fun, but the useful part is what it proves: the browser can run programs that were not born for the web. Use it when you have a heavy calculation or valuable code to reuse. For everything else, JavaScript is still the best option.
