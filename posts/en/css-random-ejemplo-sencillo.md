# CSS Now Has random(): Random Values without JavaScript

Until recently, if you wanted confetti, stars or cards with a different tilt, you had to calculate the numbers with JavaScript. Now CSS does it on its own with the `random()` function.

Since December 14, 2026 it has been [available in Chrome, Edge, Firefox and Safari](https://web-platform-dx.github.io/web-features-explorer/features/random-function). It is very new, so use it with a plan B.

## How it works

You give it a minimum and a maximum, and the browser picks a value between them:

- `random(10px, 100px)` returns a size between 10 and 100 pixels.
- `random(0deg, 360deg)` returns an angle.
- `random(0px, 100px, 20px)` moves in steps of 20: it can give 0, 20, 40, 60, 80 or 100.

The values must be of the same type. You cannot mix degrees with pixels.

## A simple example: confetti

With this rule, every element with the `confetti` class shows up in a different place, with a different rotation and color:

<pre class="code-block"><code>.confetti {&#10;  position: absolute;&#10;  width: 12px;&#10;  height: 12px;&#10;  left: random(0%, 100%);&#10;  rotate: random(0deg, 360deg);&#10;  background: hsl(random(0, 360) 80% 60%);&#10;}</code></pre>

Before, you needed a JavaScript loop that went through the elements and styled them one by one.

## The detail that confuses people most

Each `random()` gives an independent result. If you use it for both width and height, you do not get a square but an arbitrary rectangle.

To share the value, give it a name and add `element-scoped`:

<pre class="code-block"><code>.star {&#10;  width: random(--side element-scoped, 10px, 90px);&#10;  height: random(--side element-scoped, 10px, 90px);&#10;}</code></pre>

Now each star has a different size, but its width and height match. The [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) explains the other ways to share values.

## Advantages

- **Less JavaScript** for effects that are purely decorative.
- **It works with new elements.** If you add more confetti to the page, it gets its values with no extra code.
- **All the styling stays in one place**, next to the rest of your CSS.

## When not to use it

- **On text and buttons.** A random color can be unreadable against its background.
- **For draws, codes or security.** It is a visual tool.
- **If the design must always be identical**, as in tests that compare screenshots.

## How to adopt it without breaking anything

1. Write a fixed value that looks good first.
2. Put the `random()` version inside `@supports (width: random(0px, 1px))`.
3. Keep the ranges narrow so that any result is acceptable.
4. If there is motion too, respect `prefers-reduced-motion`.

## Conclusion

The `random()` function will not change how you build an application, but it removes code that never belonged in JavaScript.

Start with a decorative detail and a fixed value as a fallback. If the browser does not understand it, **nobody will notice anything was missing**.
