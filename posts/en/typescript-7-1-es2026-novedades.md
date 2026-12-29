# TypeScript 7.1 and ES2026: What You Can Use Today and What to Check First

TypeScript 7.1 is now the stable version. Release 7.1.2 reached npm on December 17, 2026, and it brings two things you will notice day to day: faster type checking and support for the new JavaScript features in the ES2026 standard.

Upgrading is simple. Using the new features well has one catch worth knowing first.

## Less waiting on type checks

The TypeScript team [compared the 7.1 RC with version 7](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/) on real projects:

- **MUI docs:** from 19.1 to 8.77 seconds.
- **VS Code:** from 19.4 to 14.9 seconds.
- **Sentry:** from 17.5 to 12.8 seconds.
- **Bluesky:** from 3.97 to 3.3 seconds.

The improvement ranges from 17% to 54% depending on the project. These are the team's own measurements, so time your project before promising numbers.

## The ES2026 additions worth your time

- **`Map.getOrInsert()`** returns the value for a key and, if it is missing, stores the one you provide. It replaces the classic "if it is not there, create it, then read it".
- **`Math.sumPrecise()`** adds up a list without accumulating rounding errors. Adding 0.1 + 0.2 + 0.3 with the regular operator gives 0.6000000000000001.
- **`Error.isError()`** confirms whether something is a real error. It helps inside a `catch`, where anything can arrive.
- **`toBase64()` and `fromBase64()`** on `Uint8Array` convert binary data without helper functions.
- **`Array.fromAsync()`** builds an array from data that arrives asynchronously.

## The catch: types are not the feature

For TypeScript to recognize these features, you need to set `lib` or `target` to `es2026`. But that only adds **the types**. TypeScript does not ship the feature itself if the browser or server lacks it.

Your code can compile cleanly and still fail when it runs. For example, Node.js 22 has neither `getOrInsert` nor `sumPrecise`, even though TypeScript 7.1 accepts them.

In browsers, `getOrInsert` has been [available in the major ones since February 2026](https://web-platform-dx.github.io/web-features-explorer/features/getorinsert): Chrome and Edge 145, Firefox 144 and Safari 26.2. Anyone on an older version needs a polyfill.

## How to upgrade without surprises

1. Install the new version on a separate branch: `npm install -D typescript@latest`.
2. Run `npx tsc --noEmit` and compare the time with your previous version.
3. Review any new errors. Version 7.1 is stricter with some conditional types and changes DOM types.
4. Set `lib` to `es2026` only if your target browsers and your Node.js version have the features you plan to use.
5. Test on the oldest environment you support, not just on your own computer.

## Conclusion

Speed is a good reason to upgrade soon. The new features can wait until you confirm where your code runs.

TypeScript tells you whether the code **is written correctly**. Whether it works on your users' devices is still yours to check.
