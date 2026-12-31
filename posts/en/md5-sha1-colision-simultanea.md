# MD5 and SHA-1 Together Are Not Safe Either: What to Use Instead

For years a comforting idea went around: MD5 is broken and so is SHA-1, but if you use both at once, nobody can fool the two of them. A paper that circulated in late December 2026 shows that this confidence does not hold.

Researcher Kevin Dyer presents the [first simultaneous collisions for MD5 and SHA-1](https://kpdyer.com/publications/dualcoll.pdf): two different files that produce the same result in both functions.

## What a collision is

A hash function turns any file into a short fingerprint. Change a single letter and the fingerprint changes. That is why it is used to check that a file is the one you expected.

A collision happens when **two different files share the same fingerprint**. In that case, the check says they are equal even though they are not.

## What was achieved exactly

Dyer took SHA-1 collisions that were already public, such as the two PDFs from the SHAttered attack, and added data until they matched in MD5 as well. Each extension took **less than a minute on 16 processor cores**.

The paper's conclusion is direct: once the other function is broken, MD5 adds almost no resistance. The [code is open](https://github.com/kpdyer/dualcoll) and includes a verifier.

## What it does not mean

- **It does not recover passwords.** Finding two files that match is different from guessing the content behind a fingerprint.
- **It does not let someone imitate any file of yours.** The attacker needs to prepare both files.
- **It is not free for new cases.** A brand new collision still requires getting a SHA-1 one first, which is the expensive part.

## Where it does matter

The risk appears when someone can hand you a prepared file. For example, they send a harmless version for you to review and approve, and later swap it for another one with the same fingerprint.

That can affect systems that sign documents, store files by their hash or accept downloads by comparing only MD5 and SHA-1.

## A simple example

The solution is not to add more old functions, but to use a current one. In Node.js, computing SHA-256 takes a few lines:

<pre class="code-block"><code>import { createHash } from 'node:crypto';&#10;import { readFile } from 'node:fs/promises';&#10;&#10;const file = await readFile('installer.zip');&#10;const fingerprint = createHash('sha256').update(file).digest('hex');&#10;console.log(fingerprint);</code></pre>

From a Linux terminal you can do the same with `sha256sum installer.zip`.

## What to check in your projects

- **Search for `md5` and `sha1` in your code** and note what each one is used for.
- **First change whatever decides if something is trusted:** signatures, downloads and files uploaded by users.
- **Don't use SHA-256 alone for passwords.** Use a function designed for that, such as Argon2 or bcrypt.
- **Leave harmless uses for later**, such as a cache key built from data only you control.

NIST, the United States standards agency, has already asked organizations to [move away from SHA-1 by December 31, 2030](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm).

## Conclusion

Two broken locks do not make a good one. If any system of yours compares MD5 and SHA-1 to decide what to trust, switch it to SHA-256. It is usually a small change, and it is better to make it calmly.
