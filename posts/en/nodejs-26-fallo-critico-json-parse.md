# Critical Flaw in Node.js 26: A Malicious JSON Can Take Over Your Server

If you use Node.js 26, check your version today. Node.js 26.15.1 came out on December 17, 2026 to fix a [critical flaw in `JSON.parse`](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability), the function almost every API uses to read what it receives.

An attacker can send deliberately malformed JSON and crash the process. Under certain conditions, they can also **run code on your server**.

## Who is affected

- **Affected:** every version 26 up to 26.15.0, and the version 27 alphas up to 27.0.0-alpha.0.3.0.
- **Not affected:** Node.js 24 and 22.
- **Fixed in:** 26.15.1 and 27.0.0-alpha.0.4.0.

The flaw is tracked as CVE-2026-143945.

## What happens inside

The problem is in V8, the JavaScript engine Node.js uses. When it rejects certain deeply nested, malformed documents, it throws the usual `SyntaxError` but leaves the process memory damaged.

That is what makes it misleading: your application seems to have handled the error and keeps running, even though it is no longer in a safe state.

## Why a try/catch does not protect you

The usual approach is to wrap `JSON.parse` in a `try/catch`. Here it **does not help**, because the damage happens before you catch the error. The JSON readers built into frameworks do not protect you either.

The Node.js team states that there is no workaround. Upgrading is the only fix.

## How serious it is in practice

The team reproduced a working attack against a minimal HTTP application on version 26.15.0. That attack had conditions:

- The application returned the JSON it received in its response.
- It was built for one exact Node.js binary.
- There was no reverse proxy in front. With nginx, that attack did not work.

Do not relax because of that. With nginx the application can still be crashed, and other ways to attack it may exist.

## What to do now

1. Run `node --version` on every server, not just on your computer.
2. If you see a version 26 lower than 26.15.1, upgrade.
3. **Restart every process.** One that has been running for weeks is still using the old version.
4. Rebuild your containers with an updated base image.
5. Check scheduled jobs, continuous integration servers and cloud functions too.

If you use Node.js 22 or 24, this flaw does not affect you. Still, confirm you have the [December 9 fixes](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases): 22.24.0 or 24.24.0. They include four high-severity flaws.

## Conclusion

Validating data and catching errors is still good practice, but it is not enough when the flaw sits underneath your code.

The defense that does work is less exciting: **knowing which version runs in each place and being able to update it quickly**. If you cannot answer that in five minutes today, you have found the next improvement for your project.
